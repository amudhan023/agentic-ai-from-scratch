# Why Build a Harness

> A harness is the code that runs an agent, checks its tool requests and gathers evidence that it finished the job.

**Type:** Learn
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phases 02–12; Phase 10 · Build a mini coding agent
**Time:** ~35 minutes

## Learning Objectives

- Explain what an agent harness is, and how it differs from the agent loop and from the model.
- Run a bare agent loop against seven ordinary situations and name the failure in each.
- Map each failure to the harness part that handles it: registry, context manager, MCP client, subagents, permissions, evals, verification.
- Describe the plan for this phase: one harness, built lesson by lesson, shipped as a CLI.

## The Problem

A teammate asks an agent to fix a stock-counting bug. You already know how to write the loop that accepts the request and talks to a model. In outline it takes four steps.

1. Call the model.
2. Run the tools it asks for.
3. Append the results.
4. Repeat.

Follow that loop into a real project and ask what happens on a bad day.

- The model sends arguments with a missing brace. The run dies with a traceback.
- It reads a log file. The context window overflows.
- It calls `list_files` fifty times in a row.
- It runs `rm -rf`, because you gave it a shell.
- It ends with "Fixed, all tests pass", having edited nothing.

A prompt may encourage the model to check the file or ask before acting. The loop still needs to handle a request that ignores that advice, especially when a tool can change the workspace.

The **harness** is the software around the model that takes responsibility for those decisions. Claude Code, Codex CLI, Cursor’s agent, and the OpenAI and Claude Agent SDKs all provide versions of it. You’ll build one around the inventory example.

## The Concept

![What the harness adds to the loop: a CLI around Agent.run, hooks for context, permissions and tracing, and tools from files, a sandboxed shell, MCP servers and subagents](assets/harness-map.svg)

### Model, loop, harness

When something goes wrong, it helps to know which layer can fix it.

| | What it is | Who writes it |
|-|------------|---------------|
| Model | Text in, text or tool calls out | The provider |
| Loop | Call model → run tools → repeat | You, in Phase 3, in 20 lines |
| Harness | Everything that makes the loop safe and useful on real work: tools, context, permissions, limits, records, checks, an interface | You, in this phase |

### Seven situations, seven parts

In `code/main.py`, scripted replies reproduce seven ways a run can fail. Read across a row to see what the bare loop does today and where the capstone adds the missing control.

| Situation | Bare loop | Harness part | Lesson |
|-----------|-----------|--------------|--------|
| Broken JSON arguments | Crashes | Registry validates; errors become observations | 15.02 |
| A tool the loop doesn't have | Crashes | Registry + MCP: tools from outside, unknown = error | 15.04 |
| The same call over and over | Runs until something external stops it | Stop conditions: steps, budget, repeated calls | 15.02 |
| A huge tool result | Context overflows | Output clipping, context manager | 15.03 |
| A question that needs 30 files | Every file stays in context | Subagents with fresh context | 15.05 |
| A destructive command | Runs it | Permissions (allow/ask/deny), sandboxed shell | 15.06 |
| "Tests pass" with no test run | Reports success | Evals, traces, a verify step | 15.07, 15.08 |

### Design rules for this phase

Each part has a job. These rules keep that division intact as the harness grows.

1. **The loop is written once.** After 15.02, `loop.py` never changes. Everything else plugs in through **hooks** (functions the loop calls at five points in each step) or **tools** (added to the registry). If a feature needs the loop rewritten, the design is wrong.
2. **Errors are observations.** No tool failure, bad argument or blocked call crashes the run. The model sees what went wrong and can recover.
3. **Deny by default where it matters.** Read-only tools run freely. Anything with side effects is asked about, unless a rule says otherwise.
4. **Records you can trust.** Every run leaves a trace. Evals check what the agent *did*, not what it said.
5. **Standard library only.** About 2,000 lines you can read in an afternoon.

### How the code is laid out

Open the `code/harness/` directory for a lesson to see the package at that stage. You start with six modules in 15.02 and can follow the additions from one snapshot to the next.

For example, compare the snapshots before and after adding permissions.

```bash
diff -r 05-subagents-delegation/code/harness 06-permissions-sandbox/code/harness
```

## Build It

For this first run you only need the bare loop and scripted replies. No model service or real shell is involved.

```bash
cd code
python3 main.py
```

### Step 1: the bare loop

Read the three comments in the loop. At each one, ask which assumption would have to hold for this line to be safe on a real project.

```python
def bare_loop(task, llm, tools, max_calls=50):
    messages = [{"role": "user", "content": task}]
    for _ in range(max_calls):
        reply = llm(messages)
        messages.append(reply)
        if not reply.get("tool_calls"):
            return {"answer": reply["content"], ...}
        for c in reply["tool_calls"]:
            args = json.loads(c["arguments"])                       # trusts the model's JSON
            result = tools[c["name"]](**args)                       # trusts the name and the arguments
            messages.append({"role": "tool", "content": str(result)})   # keeps everything, forever
```

The demonstration sets `max_calls` so a repeated request eventually stops. Reaching that cutoff tells you nothing about whether the task succeeded.

### Step 2: the situations

Each scenario sets up one model response pattern and reports what the loop did with it. The example’s `bash` tool only records a request, so you can inspect the permission failure without modifying files.

### Output

```text
1. Model sends broken JSON arguments
   bare loop: crashed: JSONDecodeError (Expecting ',' delimiter); the run and its progress are lost
   harness:   tool registry: validate, errors become observations  [15.02]

2. Model calls a tool the loop doesn't have
   bare loop: crashed: KeyError 'get_ticket'; there's no way to add tools from outside the code
   harness:   registry + MCP client: tools from outside, unknown = error  [15.04]

3. Model repeats the same call
   bare loop: called list_files 50 times in a row and never answered; nothing noticed
   harness:   stop conditions: steps, budget, repeated calls  [15.02]

4. A tool returns a huge result
   bare loop: one log read put ~90,057 tokens in context (281% of a 32k window)
   harness:   output clipping + context manager  [15.03]

5. A question needs 30 files read
   bare loop: 30 file reads stay in the main context: ~23,625 tokens re-sent on every later call, for a one-line answer
   harness:   subagents: read in a fresh context, return a summary  [15.05]

6. Model runs a destructive command
   bare loop: ran 'rm -rf ~/ && git push --force' without asking anyone (here it's pretend; in a real shell it isn't)
   harness:   permissions (allow/ask/deny) + sandboxed shell  [15.06]

7. Model says 'tests pass' without running them
   bare loop: returned 'Fixed restock(); all tests pass.' after 1 call(s): no edit, no test run, reported as success
   harness:   evals + traces, and a verify step  [15.07, 15.08]
```

Read the run as a set of failure reports.

1. **Situations 1 and 2 lose the whole run.** One bad argument or unknown name, and all progress is gone.
2. **Situation 3 is silent.** Fifty identical calls, and nothing noticed.
3. **Situation 4 is a numbers problem.** One log read is about 90,057 tokens, which is 281% of a 32k window. The run can't continue.
4. **Situation 5 is a cost problem.** Thirty file reads stay in context, so about 23,625 tokens are re-sent on every later call. The answer was one line.
5. **Situation 6 is a safety problem.** The loop runs `rm -rf ~/ && git push --force` without asking. Here the shell is pretend. A real one isn't.
6. **Situation 7 is a trust problem.** The loop reports success after one call, with no edit and no test run.

The last case has a counterpart in the recorded llama3.2 run in 15.08. The model described a fix and passing tests even though the project had not changed.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

Use the table to compare how each harness handles the jobs you saw in the demo.

| Part | Claude Code | OpenAI Agents SDK | Your harness (end of phase) |
|------|-------------|-------------------|-----------------------------|
| Tools and validation | Built-in tools, JSON Schema | `@function_tool` | `ToolRegistry` |
| Context | Auto-compaction, `CLAUDE.md` | Sessions | `ContextManager`, `HARNESS.md` |
| External tools | MCP servers | MCP servers | `mcp.py` stdio client |
| Delegation | Subagents (Task tool) | Handoffs, agents as tools | `task` tool, profiles |
| Safety | Permission rules and modes, hooks | Guardrails | `Permissions`, `Sandbox` |
| Records | Transcripts, hooks | Tracing | `Tracer`, JSONL |
| Checking | Hooks running tests | Output guardrails | `--verify`, `harness eval` |

Product features change. Check the linked product documentation when choosing a harness and use the seven situations above as questions to ask about its behaviour.

## Ship It

Use `outputs/prompt-harness-audit.md` to inspect an agent you already use. For each situation, record the component that would handle it and how you could check that it worked.

## Exercises

1. **Easy.** Add an eighth situation: the model replies with an empty message (no content, no tool calls). What does the bare loop return? What should a harness do?
2. **Medium.** Add a situation where a tool hangs forever (`time.sleep(3600)`). The bare loop has no answer to this. Which harness part handles it, and where does the timeout belong: the loop, the registry, or the tool?
3. **Medium.** Pick an agent framework you've used. For each of the seven situations, find in its docs what it does. Where you can't find an answer, write down what you'd expect it to do.
4. **Hard.** Situation 5 is about context, but delegation also costs tokens. Estimate the total tokens for the 30-file question with and without a subagent, assuming the parent re-sends its whole context on every call. When does delegating save tokens overall, and when does it only keep the parent clean? (15.05 measures it.)

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Harness | "The agent" | The code around the model loop: tools, context, permissions, limits, records, checks, interface |
| Agent loop | "ReAct loop" | Call the model, run requested tools, append results, repeat until it answers |
| Hook | "Middleware" | A function the loop calls at a fixed point in each step, which can rewrite, block or record |
| Observation | "Tool output" | What goes back to the model after a call, including errors and denials |
| Verification | "Checking it worked" | A check the harness runs itself, such as the test suite, instead of trusting the model's claim |

## Further Reading

- [Anthropic, Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code/overview)
- [OpenAI Agents SDK documentation](https://openai.github.io/openai-agents-python/)
- [Model Context Protocol specification](https://modelcontextprotocol.io/specification)
