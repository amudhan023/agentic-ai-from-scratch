# Anatomy of a Coding Agent

> A coding agent can claim a fix only after its harness sees a passing test run against the latest edit.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 3 · The agent loop in 120 lines; Phase 2 · Human approval gates; Phase 9 · Claude Agent SDK
**Time:** ~45 minutes

## Learning Objectives

- Name the six parts of a coding agent and point to each in about 150 lines of code.
- Build a minimal agent that reproduces a failing test, reads code, edits it with approval, and re-runs the tests.
- Verify completion in code: a passing test run *after* the last edit, not the model saying "done".
- Map each part to how real coding agents implement it.

## The Problem

You ask an agent to fix a failing test. It reads the file, changes a line and tells you the tests should pass. Before accepting the fix, look at the order of events. Did any test actually run? Was that before or after the change?

Have the harness record edits and test results. Then a reader can distinguish a verified repair from a plausible explanation, even when the model's closing messages sound identical.

## The Concept

![The model inside a loop surrounded by tools, context, permissions and verification, and three runs showing the verification rule: only tests after the last edit count](assets/coding-agent.svg)

| # | Part | Job | In `main.py` | Later lesson |
|---|------|-----|--------------|--------------|
| 1 | Model | Decide the next action | `llm(messages, SCHEMAS)` | — |
| 2 | Tools | Explore, read, edit, run | `list_files`, `read_file`, `edit_file`, `run_tests` | 2, 3, 9 |
| 3 | Loop | Act, observe, repeat, with a step budget | `run(..., max_steps=12)` | 4, 10 |
| 4 | Context | What the model knows about the repo and the rules | `SYSTEM` with the file list | 5, 6 |
| 5 | Permissions | Which actions need a human | `approve("edit", ...)` | 3, 9 |
| 6 | Verification | Evidence the task is done | last test run after last edit passed | 4 |

Every successful edit invalidates the last test result. To mark the run verified, the harness checks both conditions below.

- the most recent `run_tests` came *after* the most recent successful edit
- that run reported PASSED

## Build It

```bash
cd code
python3 main.py
```

Start with the temporary three-file repository made by `make_repo()`. Its `mean()` in `stats.py` divides by `len(xs) - 1`. An arithmetic mean needs the number of values themselves as the divisor.

### Step 1: tools with a jail

```python
def _path(self, rel):
    p = (self.root / rel).resolve()
    if self.root.resolve() not in (p, *p.parents):
        raise PermissionError(f"{rel} is outside the repo")
    return p
```

Follow the information that each tool gives back to the model.

- `read_file` adds line numbers, so the model can talk about line 3.
- `edit_file` replaces exactly one occurrence of `old` and refuses otherwise (Lesson 2 explains why).
- `run_tests` returns PASSED or FAILED plus the last lines of output.

### Step 2: permissions in the tool, not the prompt

```python
if not self.approve("edit", f"{path}: {old!r} -> {new!r}"):
    return "error: the user declined this edit"
```

The prompt describes the editing policy. The approval check enforces it before writing. If the user declines the edit, the tool returns that decision as an observation so the model can choose a permitted next step or explain why it stopped.

### Step 3: the loop tracks verification

```python
if name == "edit_file" and out.startswith("edited"):
    last_tests = ""                              # an edit invalidates earlier test results
if name == "run_tests":
    last_tests = out
...
verified = last_tests.startswith("PASSED")
```

### Step 4: run it

```text
  [approve edit] stats.py: '(len(xs) - 1)' -> 'len(xs)' -> yes

  6 verification               run_tests()
                               -> FAILED
  2 tools/read                 read_file(path='stats.py')
                               ->   1| def mean(xs):
  5 permission + 2 tools/edit  edit_file(path='stats.py', old='(len(xs) - 1)', new='len(xs)')
                               -> edited stats.py
  6 verification               run_tests()
                               -> PASSED

answer: Fixed mean(): it divided by len(xs) - 1. Tests pass.
verified by a passing test run after the last edit: True · steps: 5
```

Look at the first test run in the trace. It records the failing behavior before the scripted agent edits anything. The later run checks the repaired version against the same test.

### Run the tests

```bash
python3 -m unittest -v
```

Try to distinguish these cases by the agent's final message alone. Then compare the value of `verified` that the tests require.

- The model edits, then declares victory without running tests. The answer says "Fixed it!" and `verified` is `False`.
- The model edits the README after the tests passed. `verified` is also `False`.

## Use It

| Part | Claude Code / Agent SDK | Aider | SWE-agent / OpenHands |
|------|-------------------------|-------|-----------------------|
| Tools | Read, Edit, Write, Glob, Grep, Bash | edit formats applied to files | a custom agent-computer interface: viewer, search, edit commands |
| Context | CLAUDE.md, file reads on demand, compaction | a repository map of key symbols | file viewer windows, search results |
| Permissions | permission modes, allow rules, hooks | asks before applying or running | runs inside a sandbox |
| Verification | runs tests via Bash when told to; hooks can enforce it | optional lint/test after edits | task-specific test runs |

To compare coding agents, locate each of the six parts in its harness. Pay particular attention to which constraints the code enforces and which rely on the model following instructions.

## Ship It

`outputs/skill-coding-agent-anatomy.md` is a skill for reviewing a coding agent setup. It will:

1. Find each of the six parts.
2. Check that verification is enforced in code.
3. List gaps such as no path jail, no step budget, or edits without approval.

## Exercises

1. **Easy.** Add a `grep` tool and change the script to find `mean` before reading the file.
2. **Medium.** Make `run()` refuse to finish (return an observation "Run the tests first") when the model answers without verification, up to two times.
3. **Medium.** Point `main.py` at a local coding model. How often does it run the tests before editing? After editing?
4. **Hard.** Add a second bug in another file. Measure steps, tokens and verification across 10 runs with a real model.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Coding agent | "AI that writes code" | A tool loop over explore/read/edit/run tools in a repository |
| Verification | "Tests pass" | Evidence checked by the harness that the change works, collected after the last edit |
| Path jail | "Sandboxed file access" | Refusing any path that resolves outside the repository root |
| Reproduce first | "Run the failing test" | Confirming the bug before changing code, so the fix can be confirmed too |
| Agent-computer interface | "Tools for the agent" | The commands and output formats designed for a model to operate a computer |

## Further Reading

- [Yang et al., SWE-agent: Agent-computer interfaces enable automated software engineering (2024)](https://arxiv.org/abs/2405.15793)
- [Anthropic, Claude Code best practices for agentic coding (2025)](https://www.anthropic.com/engineering/claude-code-best-practices)
- [Aider documentation](https://aider.chat/docs/)
- [OpenHands](https://github.com/All-Hands-AI/OpenHands)
- [Jimenez et al., SWE-bench (2023)](https://arxiv.org/abs/2310.06770)
