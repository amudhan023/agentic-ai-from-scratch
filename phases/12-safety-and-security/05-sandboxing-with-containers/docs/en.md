# Sandboxing with Containers

> A sandbox policy spells out which files, network access and resources a task needs, then turns those decisions into a Docker argument list you can check.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only); Docker optional for `--run`
**Prerequisites:** Phase 10 · Running code in a sandbox; Phase 12 · Least-privilege tools
**Time:** ~55 minutes

## Learning Objectives

- Explain what a container isolates by default, what it doesn't, and where gVisor, Kata and microVMs add a stronger boundary.
- Generate a hardened `docker run` command from a sandbox policy: no network, read-only root, non-root user, no capabilities, resource limits, one mounted directory.
- Lint any `docker run` command for the flags that remove isolation (`--privileged`, the Docker socket, host namespaces, sensitive mounts, secrets in env).
- Probe a running sandbox to check the policy actually holds.

## The Problem

Your agent needs to run a test suite in a disposable directory. It needs the test files, a place for temporary output and enough CPU and memory to finish. Your entire repository, your credentials and the rest of your network have nothing to do with that job.

The process limits in Phase 10 can stop a long-running test. They still leave it running with the filesystem and network access of the launching account. A container gives you more controls, but you have to specify them. For instance, a writable project mount includes any secrets inside that directory. Choose a separate task directory and include only the files the test needs.

## The Concept

### Match each setting to a job requirement

| Requirement | Policy setting | What to check |
|-------------|----------------|---------------|
| Run offline | `--network none` | The task has no external network route |
| Keep the root filesystem fixed | `--read-only` with `--tmpfs /tmp` | Temporary writes go to a separate, size-limited mount |
| Run under a non-root identity | `--user 65534:65534` | The image and mounted workspace work with that UID and GID |
| Limit privileged operations | `--cap-drop ALL` and `--security-opt no-new-privileges` | The task needs no extra Linux capabilities or privilege elevation |
| Bound resource use | `--pids-limit`, `--memory`, `--memory-swap`, `--cpus` | Limits leave enough capacity for other work |
| Expose only task files | One workspace mount and an explicit environment | Neither the mount nor the environment supplies unrelated credentials |
| Clean up on exit | `--rm` | The container is removed. Files written to the bind mount persist. |

### Review settings that weaken the boundary

A privileged container, access to the Docker daemon socket, host network or process namespaces, additional administrative capabilities and an unrestricted seccomp profile all deserve scrutiny. A daemon socket can grant control over other workloads and host resources. Mounting a credential directory or passing a secret through the environment puts the secret inside the task before a network policy can help. Review mounts, identity, runtime settings and secret handling together.

### Containers share a kernel

Linux namespaces separate what a process can see, and cgroups account for and limit resources. Container processes still share the host kernel. If a workload needs a stronger boundary, compare the alternatives and their compatibility, latency and memory costs.

| Boundary | How | Cost |
|----------|-----|------|
| Container (runc) | Namespaces + cgroups + seccomp | Shares the host kernel |
| gVisor (`--runtime runsc`) | A user-space kernel intercepts syscalls | Some syscalls slower or unsupported |
| Kata Containers, Firecracker microVMs | Each sandbox gets its own small VM and kernel | Startup and memory overhead depend on the VM and configuration |
| Hosted sandboxes (E2B, Modal, Daytona, cloud code interpreters) | microVMs or gVisor run for you | Network latency, cost per second |

## Build It

```bash
cd code
python3 main.py            # build + lint, no Docker needed
python3 main.py --run      # also run the probe inside a real container
```

### Step 1: define the policy

```python
@dataclass
class SandboxPolicy:
    image: str = "python:3.12-slim"
    workdir: str = "./workspace"            # the only host path the code sees
    network: str = "none"
    memory: str = "512m"
    pids: int = 128                         # stops fork bombs
    user: str = "65534:65534"               # nobody
    runtime: str = ""                       # "runsc" for gVisor
```

Start with the task's actual needs. Here `SandboxPolicy` gives the code one working directory, no network, 512 MB of memory and a limit of 128 processes. Generating commands from this object keeps those decisions consistent across callers.

### Step 2: policy to argv

```python
argv = ["docker", "run", "--rm", "--init",
        "--network", p.network,
        "--read-only", "--tmpfs", f"/tmp:rw,noexec,nosuid,size={p.tmp_size}",
        "--user", p.user,
        "--cap-drop", "ALL",
        "--security-opt", "no-new-privileges",
        "--memory", p.memory, "--memory-swap", p.memory,       # same value: no swap
        "--cpus", p.cpus, "--pids-limit", str(p.pids), ...]
```

Each flag and value occupies its own entry in the argument list. Passing this list directly to the process launcher avoids shell interpretation. The application still has to choose the image, mount sources and policy values from trusted configuration.

### Step 3: lint every other command

```python
if "--privileged" in a:
    out.append(("critical", "--privileged: all capabilities and devices; this is root on the host"))
for v in values("-v", "--volume", "--mount"):
    src = mount_src(v)
    if "docker.sock" in src:
        out.append(("critical", f"mounts the Docker socket ({src}): the code can start a privileged container"))
```

The linter reports problems in configuration without starting a container. Use the severity to decide what needs investigation first. It checks selected flags and common omissions. Passing these checks doesn't establish that the runtime enforced the policy.

| Level | Meaning |
|-------|---------|
| critical | Removes isolation |
| high | Leaves a main protection off |
| medium | Missing hardening |

### Output

This excerpt shows the two configurations generated by the policy and the default command. The lint-only comparison also reports findings for broader configurations.

```text


== from SandboxPolicy: 0 critical, 0 high, 0 medium

== SandboxPolicy + gVisor: 0 critical, 0 high, 0 medium

the policy's command:
  docker run \
    --rm \
    --init \
    --network none \
    --read-only \
    --tmpfs /tmp:rw,noexec,nosuid,size=64m \
    --user 65534:65534 \
    --cap-drop ALL \
    --security-opt no-new-privileges \
    --memory 512m \
    --memory-swap 512m \
    --cpus 1 \
    --pids-limit 128 \
    --mount type=bind,src=$PWD/workspace,dst=/work \
    --workdir /work \
    --env PYTHONDONTWRITEBYTECODE=1 python:3.12-slim python agent_code.py
```

A command can have zero critical findings and still be inappropriate. The example that mounts the whole project also lacks network, filesystem and user restrictions. Read individual findings alongside the task's requirements.

### Step 4: check the running container

The optional `--run` mode needs Docker. It runs the generated policy with a small diagnostic program inside the container. Read the results for the external network connection, a write under `/etc`, a write under `/work`, the numeric user ID and the names of any secret-like environment variables.

For this policy, expect the external connection and root-filesystem write to fail, UID 65534, and an empty list of secret-like names. A write under `/work` also depends on the host directory granting that UID write access. Check the returned value for each line. For example, the user-ID check printing `ALLOWED` means the program could inspect its UID. You still need to read the number. Docker Desktop, rootless Docker and other runtimes can differ.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Tool | Sandbox |
|------|---------|
| Claude Code, OpenAI Codex CLI | OS-level sandboxes for shell commands (Seatbelt on macOS; bubblewrap or Landlock on Linux) restricting filesystem and network |
| OpenAI code interpreter, Anthropic code execution tool | Hosted, isolated containers with no access to your machine |
| E2B, Modal, Daytona | Hosted microVM or gVisor sandboxes with an SDK for agents |
| Kubernetes | `securityContext` (`runAsNonRoot`, `readOnlyRootFilesystem`, `allowPrivilegeEscalation: false`, `capabilities.drop: [ALL]`), NetworkPolicy, RuntimeClass for gVisor or Kata |
| Dev containers | Convenient, but usually configured for humans: network on, home mounted. Lint them before letting an agent run in one |

If a task needs packages, give it a dedicated network whose outbound route goes through an egress proxy. Restrict the proxy to the package services the task needs, such as your registry. Enforce the route in the network configuration and apply the destination checks from Lesson 3.

## Ship It

`outputs/skill-container-sandbox-review.md` is a skill that reviews a sandbox definition against the flag table above. It accepts a `docker run` command, a compose file, a Kubernetes pod spec or a dev container. It then proposes the policy-generated replacement.

## Exercises

1. **Easy.** Extend the linter to flag `--device` and `--userns host`.
2. **Medium.** Write `compose_service(policy)` that emits the same policy as a docker-compose service, and lint it by converting back to flags.
3. **Medium.** Add an `egress_proxy` option: a dedicated Docker network plus `HTTP(S)_PROXY` env vars. Describe the network rule that makes the proxy the only outbound route. Verify the configured policy permits the intended package registry.
4. **Hard.** Run the probe with `--run` under runc and under gVisor (`runsc`). Add a probe line that lists `/proc/self/status` capabilities and one that measures how long 10,000 small file writes take. Compare.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Container | "A lightweight VM" | A process with namespaces and cgroups, sharing the host kernel |
| Capability | "Root powers" | One of ~40 slices of root privilege the kernel checks separately |
| seccomp | "Syscall filter" | A kernel filter on which system calls a process may make |
| Docker socket | "docker.sock" | The control interface for the Docker daemon. Its authority depends on the daemon’s privileges |
| gVisor | "runsc" | A user-space kernel that handles a container's syscalls instead of the host kernel |
| microVM | "Firecracker" | A minimal VM that starts fast enough to use per task |

## Further Reading

- [Docker: Docker Engine security](https://docs.docker.com/engine/security/)
- [Docker: docker container run reference](https://docs.docker.com/reference/cli/docker/container/run/)
- [OWASP: Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)
- [gVisor documentation](https://gvisor.dev/docs/)
- [Firecracker](https://firecracker-microvm.github.io/)
- [Kubernetes: Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
