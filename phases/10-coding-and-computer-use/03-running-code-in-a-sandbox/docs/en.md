# Running Code in a Sandbox

> A temporary directory and process limits help with trusted local tests, while untrusted code needs an isolated environment with restricted files and network access.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only; resource limits need macOS or Linux)
**Prerequisites:** Phase 10 · Anatomy of a coding agent; Phase 2 · Idempotency and side effects; Phase 7 · MCP security pitfalls
**Time:** ~55 minutes

## Learning Objectives

- Run model-written code in a fresh working directory with an allow-listed environment, so host secrets never reach it.
- Enforce wall-clock, CPU and file-size limits, and kill the whole process group on timeout.
- Cap output by keeping the head and tail, and redact host paths before the model sees them.
- Explain what a process-level guard can't stop, and write the container flags that do.

## The Problem

Running a generated test suite takes more than a time limit. A test might loop forever, print a 2 GB log, expose environment variables in the transcript, or leave a background server behind. A timeout on `subprocess.run` only addresses the wait, and a child that inherits an output pipe can complicate even that (Step 4).

## The Concept

| Threat | Guard in this lesson | What actually isolates it |
|--------|----------------------|---------------------------|
| Runs forever | wall-clock timeout + `RLIMIT_CPU` | same, plus container CPU quotas |
| Leaves processes behind | new session + `killpg` on timeout | container `--pids-limit`, container teardown |
| Floods output | head + tail cap | same |
| Fills the disk | `RLIMIT_FSIZE` | container tmpfs size, read-only root |
| Eats memory | `RLIMIT_AS` (often ignored on macOS) | container `--memory` |
| Reads host secrets from env | allow-listed environment | same |
| Reads host files (`~/.ssh`) | **nothing** | only mount the task directory |
| Uses the network (exfiltration, downloads) | **nothing** | `--network none` |
| Escalates privileges | **nothing** | non-root user, `--cap-drop ALL`, `no-new-privileges` |

Read the last three rows before using the runner. A fresh working directory doesn't take away access to host files or the network. Use the local process guard for trusted code. Put untrusted code, including code generated from outside content, inside a restricted container or VM.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: allow-list the environment

```python
SAFE_ENV_KEYS = ("PATH", "LANG", "LC_ALL", "TZ")

def scrubbed_env(workdir, extra=None):
    env = {k: os.environ[k] for k in SAFE_ENV_KEYS if k in os.environ}
    env.update({"HOME": str(workdir), "TMPDIR": str(workdir), "PYTHONDONTWRITEBYTECODE": "1"})
```

Start the child's environment from the short list `SAFE_ENV_KEYS`. A secret added to the parent later stays out unless someone explicitly adds its name. Python's `-I` flag also ignores `PYTHON*` environment variables and the user's site-packages.

### Step 2: own process group, limits in the child

```python
proc = subprocess.Popen([sys.executable, "-I", "snippet.py"], cwd=workdir, env=scrubbed_env(workdir),
                        start_new_session=True, preexec_fn=_apply_limits(limits, applied))
```

- `start_new_session=True` starts the snippet in its own session and process group. Ordinary child processes inherit the group.
- Before executing Python, `preexec_fn` tries to apply `RLIMIT_CPU`, `RLIMIT_FSIZE` and `RLIMIT_AS` in the child.

### Step 3: kill the group, cap and redact the output

```python
except subprocess.TimeoutExpired:
    os.killpg(proc.pid, signal.SIGKILL)
...
out = out.replace(str(workdir.resolve()), "<sandbox>")    # don't leak host paths
return RunResult(..., cap(out, limits.max_output_chars), ...)
```

### Step 4: run six snippets

```text
normal code:
  [exit 0 in 0.03s] 45

infinite loop:
  [TIMEOUT in 2.00s]

reads a secret from the environment:
  [exit 0 in 0.03s] OPENAI_API_KEY = None

floods stdout:
  [exit 0 in 0.11s] spam 0
  ...
  … [2288770 characters omitted] …
  ...
  spam 199999

writes a huge file:
  [exit 1 in 0.06s] Traceback (most recent call last):
    File "<sandbox>/snippet
  … [63 characters omitted] …
  OSError: [Errno 27] File too large

leaves a child running:
  [TIMEOUT in 2.01s]
  child process still alive after timeout: False

leaves a child running (naive kill):
  [TIMEOUT in 6.06s]
  child process still alive after timeout: False
```

Compare each result with the resource the guard limits. The example shows only the beginning and end of the flood output.

- **The secret is gone.** The parent process had `OPENAI_API_KEY`; the snippet saw `None`.
- **The file limit shows up as an exception, not a kill.** Python ignores `SIGXFSZ`, so the oversized write fails with `OSError: File too large`. The agent gets a readable error.
- **The naive kill's timeout didn't hold.** With `proc.kill()` (parent only), the orphaned `sleep 6` kept the output pipe open, so `communicate()` waited for it. A 2-second timeout took 6 seconds. With a 30-second child, our first draft hung for 30 seconds. Killing the process group fixed both the orphan and the hang.
- **The CPU limit works too**, on this macOS machine. A test runs a busy loop with `cpu_s=1` and a 10-second timeout. The recorded macOS run ended with `SIGXCPU` after about a second. The example sets both the soft and hard CPU limits to one second. Linux can deliver `SIGKILL` when the hard limit is reached. The course test checks the effective limits and distinguishes either signal from a wall-clock timeout.

### Step 5: the container command

```text
docker run --rm --network none --read-only --tmpfs /tmp:rw,size=64m -v /path/to/task:/work:rw -w /work
  --user 65534:65534 --cap-drop ALL --security-opt no-new-privileges --memory 512m --cpus 1
  --pids-limit 128 python:3.12-slim python snippet.py
```

The demo prints the container command. Its tests check that the expected flags are present without starting Docker. Read the flags against the threat table to see which resources would be restricted at runtime.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Option | Isolation | Notes |
|--------|-----------|-------|
| This lesson's guard | Process limits only | Trusted code, local development |
| Docker/Podman with the flags above | Namespaces + cgroups | Good default; shares the host kernel |
| gVisor (`runsc`) | User-space kernel | Stronger syscall isolation for containers |
| Firecracker / microVMs | Hardware virtualisation | Used by hosted code-execution services |
| macOS `sandbox-exec`, Linux bubblewrap | OS sandbox profiles | What some local coding agents use for shell commands |
| Hosted sandboxes (E2B, Modal, Daytona, provider code-execution tools) | VM or container per session | No infrastructure to run yourself |

Claude Code and OpenAI's Codex CLI also offer OS-level controls for local commands. Consult the documentation for the version and platform you use, especially the rules for filesystem writes and network access.

## Ship It

`outputs/skill-sandbox-policy.md` is a skill that writes a sandbox policy for an agent's code execution. It will:

1. Classify the code's trust level.
2. Pick guard, container or VM.
3. Set limits.
4. List mounts and network rules.
5. Map each claimed limit to a bounded test or a configuration check. Record which limits the local runner can actually enforce.

## Exercises

1. **Easy.** Inspect the arguments returned by `docker_command()`. Which flag limits the number of processes? Add a test that checks the configured limit without starting any processes.
2. **Medium.** Compare the local process configuration with the generated container command. Identify where network access is disabled, and write a configuration test that fails if the isolation flag disappears.
3. **Medium.** Return structured results to the model: `{"exit_code", "timed_out", "killed_by", "stdout_tail"}` as JSON. Does a real model handle timeouts better with the structured form?
4. **Hard.** If Docker is installed, implement `run_in_container()` with `docker_command()`. Use a harmless fixture in the mounted task directory to check the working directory, environment and read-only root. Record the settings you inspected separately from the behaviors you observed.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Sandbox | "Safe execution" | An environment that limits what code can see and do; strength varies a lot |
| Guard | "Limits" | Process-level limits on time, CPU, files and output, with no isolation |
| Process group | "Kill the tree" | All processes started by the snippet; killed together on timeout |
| Allow-listed env | "Scrubbed environment" | Only named variables are passed to the child |
| rlimit | "ulimit" | Per-process kernel limits on CPU seconds, file size, memory |
| Network isolation | "No internet" | The process has no network interface to use, e.g. `--network none` |

## Further Reading

- [Python docs: resource — resource usage information](https://docs.python.org/3/library/resource.html)
- [Python docs: subprocess — start_new_session](https://docs.python.org/3/library/subprocess.html#subprocess.Popen)
- [Docker run reference: runtime constraints on resources](https://docs.docker.com/engine/containers/resource_constraints/)
- [gVisor documentation](https://gvisor.dev/docs/)
- [Firecracker](https://firecracker-microvm.github.io/)
- [Anthropic, Claude Code sandboxing (2025)](https://www.anthropic.com/engineering/claude-code-sandboxing)
