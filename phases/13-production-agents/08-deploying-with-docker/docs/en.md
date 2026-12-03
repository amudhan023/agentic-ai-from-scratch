# Deploying with Docker

> A container is restarted, rescheduled and replaced as a matter of routine. Build the image so that's safe: settings from the environment, no secrets inside, a non-root user, and a process that hears `SIGTERM` and finishes what it started.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only); Docker optional for `--build`
**Prerequisites:** 13.01 · From notebook to service; Phase 12 · Sandboxing with containers
**Time:** ~45 minutes

## Learning Objectives

- Load all configuration from the environment, validate it at startup, fail fast with every problem listed, and redact secrets in logs.
- Write a Dockerfile, `.dockerignore` and `compose.yaml` for an agent service: pinned base, non-root user, exec-form `CMD`, health check, no baked-in secrets, and a grace period longer than the drain.
- Handle `SIGTERM`: stop accepting, report not-ready, finish in-flight runs within the grace period, then exit, and prove it against a real process.
- Lint deploy files for the mistakes that cause outages and leaks.

## The Problem

The agent service from Lesson 1 runs fine on your laptop. In production it runs in a container. The platform stops that container on every deploy, every scale-down and every node drain.

Things go wrong in ordinary ways:

- **`CMD python app.py` in shell form.** `/bin/sh` becomes PID 1, and depending on the shell and image, your app may never see `SIGTERM`. After the grace period the runtime sends `SIGKILL`. An agent halfway through a refund just stops.
- **`ENV OPENAI_API_KEY=...` in the Dockerfile.** The key is now in an image layer. Anyone who can pull the image can read it, forever.
- **`FROM python:latest`.** A rebuild next month gets a different Python. "Roll back to last week" then means an image you can't rebuild.
- **No `.env` in `.dockerignore`.** `COPY . .` copies your local secrets into the image.

Phase 12 used containers to *isolate code the agent runs*. This lesson is about a different container: the one the *agent service itself* runs in.

## The Concept

### What goes where

| Setting | Where | Why |
|---------|-------|-----|
| Code and dependencies | The image | Built once, identical in every environment |
| Model URL, model name, ports, limits | Environment variables | Differ per environment; no rebuild to change them |
| API keys | Injected at run time from a secrets store | Never in the image, the repo, or a log |
| Run state | A database or volume (Lessons 2–3) | The container's filesystem disappears with it |

### The stop sequence

This is what happens on every deploy:

```text
deploy ─▶ orchestrator stops routing to the old instance     (readiness probe fails)
       ─▶ SIGTERM to PID 1                                   (exec-form CMD, so that's your app)
       ─▶ app: draining = true, refuse new work (503), wait for in-flight runs
       ─▶ all done → exit 0      or      grace period over → SIGKILL
```

The app's drain time must be shorter than the platform's grace period. That setting is `stop_grace_period` in compose and `terminationGracePeriodSeconds` in Kubernetes. If it isn't shorter, the platform kills the process mid-drain.

Some runs are longer than any sensible grace period. Put those on a queue with durable execution (Lessons 2 and 3). Then a killed worker's job is picked up elsewhere.

### Exec form vs shell form

| | `CMD ["python", "app.py"]` | `CMD python app.py` |
|-|----------------------------|---------------------|
| PID 1 | python | `/bin/sh -c` |
| `SIGTERM` reaches the app | Yes | Depends on the shell; often not |
| Drain on deploy | Works | Often killed after the grace period |

## Build It

```bash
cd code
python3 main.py            # add --build to run `docker build` if Docker is installed
```

### Step 1: config that fails fast (`app.py`)

Why: a missing setting should stop the deploy at startup, not surface as a strange error an hour later.

```python
SPEC = {"AGENT_BASE_URL": (str, "REQUIRED"), "AGENT_MODEL": (str, "REQUIRED"), "AGENT_API_KEY": (str, ""),
        "PORT": (int, 8080), "SHUTDOWN_GRACE_SECONDS": (int, 25), ...}
```

- `load_config` collects *every* problem before it raises. A broken deploy shows all problems in one log line.
- The process then exits with code 78 (`EX_CONFIG`). That makes a config failure easy to tell apart from a crash.

### Step 2: the SIGTERM handler

The handler only sets an event. The main thread does the draining.

```python
signal.signal(signal.SIGTERM, on_term)       # sets an event
...
stop.wait()
clean = app.drain(cfg["SHUTDOWN_GRACE_SECONDS"])   # draining=True → 503s and readyz=503; wait for in_flight == 0
return 0 if clean else 1
```

Exit code 0 means the drain was clean. Exit code 1 means the grace period ran out first.

### Step 3: the deploy files (`deploy/`)

- **`Dockerfile`:**
  - a pinned `python:3.12.8-slim`
  - a `useradd` with uid 10001 and `USER agent`
  - `HEALTHCHECK` against `/healthz`
  - `STOPSIGNAL SIGTERM`
  - an exec-form `CMD`
- **`.dockerignore`:** excludes `.env*`, `.git`, keys, databases and caches.
- **`compose.yaml`:**
  - `${VAR:?}` for the required settings
  - `stop_grace_period: 30s`, longer than the 25s drain
  - a read-only filesystem
  - all capabilities dropped, and `no-new-privileges`
  - CPU and memory limits

### Output

```text
1. config from the environment

  valid                    ok: {'AGENT_BASE_URL': 'https://api.example.com/v1', 'AGENT_MODEL': 'm', 'AGENT_API_KEY': '***', 'PORT': 8080, ...}
  missing model, bad port  refused to start: AGENT_MODEL is required; PORT must be int, got 'eighty'
  URL without scheme       refused to start: AGENT_BASE_URL must start with http:// or https://

2. deploy files

  deploy/Dockerfile: clean
  deploy/.dockerignore: clean
  deploy/compose.yaml: clean
  deploy/Dockerfile.bad: 7 finding(s)
    ERROR unpinned base image `python:latest`: pin a version tag (and ideally a digest)
    ERROR no non-root USER: the agent (and any code it runs) would run as root
    ERROR `OPENAI_API_KEY` set in the image: secrets baked into layers are readable by anyone with the image
    ERROR shell-form CMD: /bin/sh is PID 1 and SIGTERM may never reach the app, so it can't drain
    WARN  no HEALTHCHECK
    WARN  `COPY . ...` copies the whole context: make sure .dockerignore excludes .env, .git and data
    WARN  `pip install` without --no-cache-dir keeps the download cache in the image

3. SIGTERM while a 2-second run is in flight (app.py as a real process)

  grace 5s: request -> 200 done, /readyz while draining -> 503, exit 0 after 2.3s, last log: drained
  grace 1s: request -> failed: RemoteDisconnected, /readyz while draining -> 503, exit 1 after 1.2s, last log: grace.expired

--build: docker is not installed here; nothing was built
```

How to read it:

1. **Config.** The API key shows as `***`. Both bad configs are refused with every problem named.
2. **Deploy files.** The three real files are clean. `Dockerfile.bad` is a deliberately broken file, and the linter finds all 7 problems (4 errors, 3 warnings).
3. **The SIGTERM drill** runs `app.py` as a real process and sends it a real signal.
   - With a 5-second grace, the 2-second run finished and the process exited 0.
   - With a 1-second grace, the run was cut off and the client saw the connection drop. That is what a too-short grace period does to an agent mid-task.
   - In both cases `/readyz` returned 503 while draining.

Docker was not available on the machine that produced this output. The image was never built or run. Exercise 1 is to build it and repeat the drill with `docker stop`.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Concern | Here | Production |
|---------|------|------------|
| Config | `load_config` from env | The same, plus a settings library (pydantic-settings); config maps |
| Secrets | Env at run time, redacted in logs | Kubernetes Secrets, cloud secret managers, Docker/compose secrets mounted as files |
| Probes | `HEALTHCHECK`, `/readyz` | Kubernetes liveness, readiness and startup probes |
| Grace period | `stop_grace_period: 30s` | `terminationGracePeriodSeconds`, plus a `preStop` delay so routing updates first |
| Image checks | `lint_dockerfile` | hadolint, Docker Scout or Trivy for vulnerabilities, image signing |

## Ship It

`outputs/skill-agent-container-review.md` is a skill for reviewing an agent service's container setup: image, config, secrets, signals, probes, grace period and runtime hardening.

## Exercises

1. **Easy.** With Docker installed, run `python3 main.py --build`, start the container with compose, send a long request, run `docker compose stop`, and check that the logs show `drained`. Then change `CMD` to shell form and repeat.
2. **Medium.** Add a `preStop`-style delay: on `SIGTERM`, keep serving for 3 seconds with `/readyz` returning 503, so the load balancer stops routing before you start refusing.
3. **Medium.** Add a multi-stage build for a service with dependencies: install wheels in a builder stage, copy only the virtual environment into the runtime stage, and compare image sizes.
4. **Hard.** Read secrets from files (`/run/secrets/agent_api_key`) instead of environment variables, falling back to the environment for local development. Why do many platforms prefer files for secrets?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Twelve-factor config | "Env vars" | Configuration that lives in the environment, not in the code or the image |
| PID 1 | "The main process" | The first process in a container; it receives the stop signal |
| Exec form | "JSON CMD" | `CMD ["prog", "arg"]`: runs the program directly, without a shell in between |
| Grace period | "Shutdown timeout" | How long the platform waits after `SIGTERM` before `SIGKILL` |
| Drain | "Graceful shutdown" | Stop taking work, finish current work, then exit |

## Further Reading

- [Docker, Dockerfile reference: CMD and the exec form](https://docs.docker.com/reference/dockerfile/#cmd)
- [Docker, Build best practices](https://docs.docker.com/build/building/best-practices/)
- [Kubernetes, Pod termination](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination)
- [The Twelve-Factor App, Config](https://12factor.net/config)
- [hadolint, a Dockerfile linter](https://github.com/hadolint/hadolint)
