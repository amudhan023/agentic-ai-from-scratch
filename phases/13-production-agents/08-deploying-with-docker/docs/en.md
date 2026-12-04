# Deploying with Docker

> Package the service so it gets its settings at startup and can finish in-flight work when the platform asks it to stop.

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

A new version of your service is ready. When the platform replaces the old container, it may still be answering a user. The same thing can happen during a scale-down or when a machine is drained.

Four ordinary build choices affect what happens next.

- With a shell-form `CMD python app.py`, the shell runs as PID 1. Depending on the shell and image, it may not forward `SIGTERM` to Python. The runtime can eventually send `SIGKILL` while a refund is in progress.
- A key set with `ENV OPENAI_API_KEY=...` in the Dockerfile travels with the image. A later change to the Dockerfile doesn't remove the key from images already built.
- `FROM python:latest` can select a different base on the next build. Record which image you shipped if you need to reproduce a release.
- If `.dockerignore` omits a local `.env` file, a broad `COPY . .` can put its contents in the image.

Here you're packaging the agent service itself. Phase 12 used a separate container for code that the agent runs.

## The Concept

### What goes where

| Setting | Where | Why |
|---------|-------|-----|
| Code and dependencies | The image | Built once, identical in every environment |
| Model URL, model name, ports, limits | Environment variables | Differ per environment; no rebuild to change them |
| API keys | Injected at run time from a secrets store | Never in the image, the repo, or a log |
| Run state | A database or volume (Lessons 2–3) | The container's filesystem disappears with it |

### The stop sequence

Follow one old instance through a replacement. Readiness tells the platform where to send new requests while the instance finishes the ones it already accepted.

```text
deploy ─▶ orchestrator stops routing to the old instance     (readiness probe fails)
       ─▶ SIGTERM to PID 1                                   (exec-form CMD, so that's your app)
       ─▶ app: draining = true, refuse new work (503), wait for in-flight runs
       ─▶ all done → exit 0      or      grace period over → SIGKILL
```

Give the app time to drain before the platform forces it to exit. In Compose the outer limit is `stop_grace_period`. In Kubernetes it's `terminationGracePeriodSeconds`. Leave a margin over the app's own drain timeout.

Some jobs outlast any reasonable shutdown window. Move those to a durable queue as in Lessons 2 and 3, so a replacement worker can recover them.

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

Read the environment once at startup. If a setting is missing or malformed, the deploy should fail while its cause is still clear.

```python
SPEC = {"AGENT_BASE_URL": (str, "REQUIRED"), "AGENT_MODEL": (str, "REQUIRED"), "AGENT_API_KEY": (str, ""),
        "PORT": (int, 8080), "SHUTDOWN_GRACE_SECONDS": (int, 25), ...}
```

- `load_config` collects validation errors, so you can fix all the reported settings before trying again.
- The app exits with code 78 (`EX_CONFIG`) on a configuration failure and redacts secrets when logging a valid configuration.

### Step 2: the SIGTERM handler

The signal handler wakes the main thread by setting an event. The main thread changes readiness and waits for outstanding work.

```python
signal.signal(signal.SIGTERM, on_term)       # sets an event
...
stop.wait()
clean = app.drain(cfg["SHUTDOWN_GRACE_SECONDS"])   # draining=True → 503s and readyz=503; wait for in_flight == 0
return 0 if clean else 1
```

In the drill, exit code 0 means the in-flight requests finished during the drain. Exit code 1 means the application reached its own drain deadline first.

### Step 3: the deploy files (`deploy/`)

- **Dockerfile.** The sample names the `python:3.12.8-slim` base, creates UID 10001, switches to `USER agent`, probes `/healthz`, declares `STOPSIGNAL SIGTERM` and starts Python with an exec-form `CMD`. A version tag identifies the intended Python release. A digest also pins the exact image contents.
- **.dockerignore.** Exclude `.env*`, `.git`, key files, databases and caches before Docker sends the build context.
- **compose.yaml.** Required settings use `${VAR:?}`. The 30-second `stop_grace_period` leaves time beyond the app's 25-second drain. The service uses a read-only filesystem, drops capabilities, enables `no-new-privileges` and sets CPU and memory limits.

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

Read the configuration report, file checks and signal drill as three separate tests.

1. A valid configuration masks the API key as `***`. Each invalid configuration lists all its detected problems.
2. The three deploy files pass the lesson's rules. Running the linter on `Dockerfile.bad` produces four errors and three warnings.
3. The drill starts a real Python process, sends `SIGTERM` during a two-second request and polls readiness. With five seconds to drain, the request completes and the process exits 0. With one second, the connection drops. In both cases `/readyz` returns 503 during the drain.

The author ran this drill directly against the process on a machine without Docker. The recorded output covers linting and signals. Exercise 1 builds the image and checks the container's behavior with `docker stop`.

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

Use `outputs/skill-agent-container-review.md` to trace a service from image build through shutdown. It includes config, secrets, process identity, signals, probes, grace periods and runtime hardening.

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
