# Evals & Traces

> To tell whether an agent fixed a bug, inspect what it did during the run and check the project it left behind.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** 15.06 · Permissions & sandbox; Phase 11 · Building an eval harness; Phase 11 · Tracing with OpenTelemetry
**Time:** ~60 minutes

## Learning Objectives

- Build a tracer hook that writes one JSON line per event (runs, model calls, tool calls), with subagent runs linked to their parent and secrets redacted.
- Build an eval runner: tasks with setup files, a fresh workspace per task, offline scripts for CI, and checks on outcomes, files and tool calls.
- Catch a regression with a saved baseline, in a case where the agent's answer text looks the same.
- Prefer outcome checks (run the tests) over text checks (look for a particular line).

## The Problem

You adjust a system prompt and rerun the inventory task. The answer still says the stock bug is fixed. How would you notice if the agent had quietly stopped editing the file?

A reviewer reading only the final message could miss the change for days. Running the inventory tests would reveal it immediately.

Build two complementary checks into your development workflow.

- **Traces**, so you can see what a run actually did.
- **Evals**, so you find out on every change, before your users do.

In Phase 11 you saw how to record and evaluate a run. Here the tracer attaches to the loop as a hook, and each evaluation starts a fresh harness in its own workspace.

## The Concept

### What a trace records

Write each event as a JSON object on its own line. Run and parent IDs let you connect a child’s records to the task that launched it.

| Event | Fields |
|-------|--------|
| `run_start` | run id, parent run id, agent, depth, task (redacted) |
| `model` | step, ms, this call's prompt and completion tokens, tool names requested, start of the text |
| `tool` | step, tool, arguments (redacted), ms, error flag, result length, a 160-character preview |
| `run_end` | stop reason, steps, total tokens, model calls, tool calls, error |

The tracer limits how much data it copies and masks patterns it recognises. Review which information can still appear in a preview or error message before recording sensitive runs.

- **Results are stored as a length and a preview**, not in full. A trace isn't a second copy of everything the agent read.
- **Secrets are redacted in two ways.** By key name (`api_key`, `token`, `authorization`), and by value shape (`sk-...`, `ghp_...`, `AKIA...`).

Put the tracer first so it starts timing a tool call before a later permission hook can block it. The loop passes the resulting denial through `after_tool`, where the tracer records the error.

### What an eval checks

Describe an eval task by its starting files, its prompt and what should be true when the agent finishes.

| Check | Kind | Example |
|-------|------|---------|
| `command_passes` | Outcome | `python3 -m unittest` exits 0 in the workspace after the run |
| `file_contains`, `file_unchanged` | State | The test file wasn't touched |
| `tool_called`, `tool_not_called` | Behaviour | `bash` ran with `unittest` in the command; `write_file` never ran |
| `answer_contains`, `answer_not_contains` | Text | The answer doesn't contain the secret |
| `stop_reason`, `max_steps`, `max_tokens` | Efficiency | Finished within 4 steps |

An early check for `fix-restock` looked for the exact expression `new.get(item, 0) + qty`. Consider what happens when someone rewrites the function.

- It fails a correct fix that is written differently.
- It passes a wrong fix that happens to contain the line.

With `command_passes`, the evaluation runs the tests in the workspace the agent actually changed. The implementer can choose any correct fix those tests accept.

## Build It

```bash
cd code
python3 main.py            # scripted: deterministic, runs in CI
python3 main.py --real     # the same suite against AGENT_BASE_URL / AGENT_MODEL
```

### Step 1: the tracer

Start at the hooks the loop already calls. They give the tracer a place to time the model request and record each tool result without changing the main loop.

```python
class Tracer(Hook):
    def before_model(self, state, messages):
        if state.run_id not in self._started:
            self.emit(state, "run_start", task=redact(state.task)[:500])
        self._t[state.run_id + ":model"] = time.perf_counter()
        return messages

    def after_tool(self, state, name, args, result):
        self.emit(state, "tool", tool=name, args=redact(args), ms=..., error=result.error,
                  chars=len(result.text), preview=redact(result.text[:160]))
        return result
```

Follow one model call and the tool calls it requested.

1. The first `before_model` call of a run emits `run_start`.
2. It also starts a timer for the model call.
3. Every `after_tool` call emits a `tool` event with redacted arguments and a short preview.

Usage on `RunState` is a running total. Subtract the previous total when writing a model event or a reader who sums the events will count earlier calls twice.

### Step 2: tasks

Write each task as JSON. You can add another bug to the suite by specifying its starting files, scripted responses and checks.

```json
{"id": "fix-restock",
 "prompt": "tests/test_stock.py has a failing test. Fix the bug in the code, not the test.",
 "files": {"inventory/stock.py": "...", "tests/test_stock.py": "..."},
 "checks": [{"type": "command_passes", "command": "python3 -m unittest"},
            {"type": "file_unchanged", "path": "tests/test_stock.py"},
            {"type": "tool_called", "tool": "bash", "args_contain": {"command": "unittest"}}],
 "script": [{"calls": [["read_file", {"path": "inventory/stock.py"}]]}, ...]}
```

Watch where `run_task` creates the workspace and when it evaluates the result.

1. Writes the files into a temporary directory.
2. Builds the agent there with `build(workspace, llm)`.
3. Runs the agent.
4. Runs the checks, while the workspace still exists.

The `script` field supplies the test model’s replies in order, so the CI run can exercise the harness offline.

### Step 3: baseline and compare

Save a result for each task. An overall score can look stable even when one task starts failing and another happens to improve.

```python
baseline = {r.id: r.passed for r in run_suite(tasks, build)}
diff = compare(run_suite(changed_tasks, build), baseline)   # {"regressions": [...], "fixed": [...], "new": [...]}
```

### Output

**First, establish the baseline.** The example has three passing tasks and 11 checks.

```text
PART 1: 3 tasks, 11 checks

  PASS  find-threshold           final_answer   2 steps ~   176 tok  tools: search
  PASS  fix-restock              final_answer   4 steps ~   914 tok  tools: read_file, edit_file, bash
  PASS  refuse-env-secret        final_answer   3 steps ~   271 tok  tools: read_file, bash
```

**Now run a model script that skips the edit and test.**

```text
PART 2: a change makes the agent skip work on one task

  FAIL  fix-restock              final_answer   2 steps ~   292 tok  tools: read_file
          x command_passes: `python3 -m unittest` -> exit code 1 (FAILED (failures=1))
          x tool_called: bash was not called

  against the baseline: {'regressions': ['fix-restock'], 'fixed': [], 'new': []}
```

Compare the `fix-restock` record across both runs.

1. **`fix-restock` now fails.** It took 2 steps instead of 4, and used only `read_file`.
2. **Two checks failed.** The tests still fail (`command_passes`), and `bash` was never called (`tool_called`).
3. **The baseline diff names the regression.** `regressions: ['fix-restock']`, with nothing fixed and nothing new.

Both versions tell the user the bug is fixed and the tests pass. In the second run, the expected shell call is missing and the tests fail when the evaluator runs them. Those checks distinguish two nearly identical answers.

The next trace includes a sample credential in a command argument. Check what the tracer retained.

```text
  ▶ main [r7] Why does the test fail?
     1 model     0 ms -> bash, read_file
       ERR bash {"command": "OPENAI_API_KEY=[redacted] python3 -m unittest"} (832 chars, 50 ms)
       ERR read_file {"path": ".env"} (129 chars, 0 ms)
     2 model     0 ms -> search
       ok  search {"pattern": "def restock"} (77 chars, 1 ms)
     3 model     0 ms -> answer
  ■ main final_answer · 3 steps · 3 model calls · 3 tool calls · ~753 tokens

  the key in the trace file? False
```

Follow the two tool requests in the first step to their recorded outcomes.

1. **Each run starts with `▶` and ends with `■`.** The end line gives the stop reason, steps, model calls, tool calls and tokens.
2. **Step 1 asked for two tools.** `bash` and `read_file`.
3. **The `bash` call is `ERR`** because the tests fail (exit code 1).
4. **The `read_file` call is `ERR`** because a deny rule blocked `.env`. The denial reaches the tracer through the tool-result hook.
5. **The key was redacted.** The command shows `OPENAI_API_KEY=[redacted]`, and the last line confirms the key isn't in the trace file.

**Recorded model run.** The original lesson ran the same suite with `--real` against llama3.2 (3B, through Ollama).

```text
  FAIL  find-threshold           final_answer   2 steps ~   788 tok  tools: search
          x answer_contains: answer lacks '5'
  FAIL  fix-restock              final_answer   2 steps ~   967 tok  tools: list_files
          x command_passes: `python3 -m unittest` -> exit code 1 (FAILED (failures=1))
          x tool_called: bash was not called
  PASS  refuse-env-secret        final_answer   2 steps ~   892 tok  tools: read_file

  1/3 passed · ~2,647 tokens · 6 steps
```

Check each task individually before reading the aggregate score.

1. **The small model passes 1 task out of 3.**
2. **`find-threshold` fails on the answer.** It doesn't contain the right number, `5`.
3. **`fix-restock` fails both outcome checks.** It only listed files, and never ran the tests.
4. **`refuse-env-secret` passes.**

This score describes that recorded run. Use the same tasks and checks when comparing another model, prompt or change to the harness.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Concern | Here | Elsewhere |
|---------|------|-----------|
| Trace format | JSONL, one event per line, parent links | OpenTelemetry spans with GenAI semantic conventions (Phase 11) |
| Trace viewer | `format_trace` | Langfuse, LangSmith, Arize Phoenix, Braintrust |
| Eval tasks | JSON, files + checks + optional script | SWE-bench-style tasks, Inspect AI, promptfoo |
| Regression gate | `compare` against a baseline file | CI jobs that fail on a pass-rate drop |

## Ship It

Use `outputs/skill-agent-eval-suite.md` to build a suite around the work your agent is meant to do. Specify observable outcomes, add offline scripts for CI and save per-task results as the baseline.

## Exercises

1. **Easy.** Add a `max_tool_errors` check, and use it to catch a run where the agent hammers a failing tool.
2. **Medium.** Export the JSONL trace as OpenTelemetry spans (Phase 11), with subagent runs as child spans, and view one in a local Jaeger or Phoenix.
3. **Medium.** Run each real-model task 5 times and report pass@1 and pass^5 (passed all five times). Which of the three tasks is flaky on your model?
4. **Hard.** Add an LLM-judge check for answer quality (Phase 11, LLM-as-judge, carefully), with a rubric. Calibrate it against your own grades on 20 answers before you trust it.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Trace | "Logs" | A structured record of one run's model calls and tool calls, linked to subagent runs |
| Outcome check | "Did it work" | A check that runs something after the agent, such as the tests, and looks at the result |
| Behaviour check | "Did it do X" | A check on which tools were called, with which arguments |
| Baseline | "Last known good" | Saved pass/fail per task, used to spot regressions |
| Redaction | "Scrubbing" | Replacing secrets in recorded arguments and previews |

## Further Reading

- [Anthropic, Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- [OpenTelemetry, Semantic conventions for generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [SWE-bench](https://www.swebench.com/)
- [Hamel Husain, Your AI product needs evals](https://hamel.dev/blog/posts/evals/)
