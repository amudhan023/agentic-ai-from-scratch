# Orchestrator–Worker

> An orchestrator splits a task into independent jobs, sends each to a worker, and combines the results into one answer.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 3 · The Agent Loop, Phase 8 · Lesson 1 (When one agent is not enough)
**Time:** ~55 minutes

## Learning Objectives

- Implement the orchestrator–worker pattern in three phases: plan (fan-out), parallel work, and synthesis (fan-in).
- Make the orchestrator's plan machine-checkable: JSON, validated, with one repair attempt and a safe fallback.
- Isolate worker failures so one crash or timeout degrades the answer instead of killing the run.
- Measure the cost of coordination in model calls and tokens, and decide when it's worth paying.

## The Problem

Suppose you need a comparison of two frameworks and a list of risks. In one conversation the second investigation has to wait for the first, and its context already contains the first framework's research.

Give one agent the job of planning, let specialists investigate in separate windows, then have an editor assemble what they found. The plan tells each specialist what to cover so both workers don't spend their time answering the same question.

## The Concept

![The orchestrator turns a task into a validated JSON plan, three workers run in parallel with fresh contexts (one fails), and a synthesizer combines the findings; five model calls instead of one](assets/orchestrator-worker.svg)

### Three phases

| Phase | Who | Input | Output |
|-------|-----|-------|--------|
| **Plan** | Orchestrator | The user's task | A JSON list of independent subtasks, each with a role |
| **Work** | Workers, in parallel | One subtask each, in a fresh context | Findings |
| **Synthesize** | Synthesizer | Task + every worker's findings (and failures) | The final answer |

Give each worker just its assignment and enough background to complete it. Because workers never wait for one another's messages, they can run concurrently.

### The plan is a contract

A model writes the plan, but code dispatches the jobs. Check these conditions before starting any worker.

- JSON only, shaped like `{"subtasks": [{"role": ..., "task": ...}]}`
- every role comes from a fixed list (`researcher`, `analyst`, `critic`)
- between 1 and `max_workers` subtasks

If the plan fails a check, send the reason back to the planner. For example, “unknown role 'poet'” tells it which field to fix. Allow one repair attempt. After a second invalid plan, send the task to one worker so the run can continue.

### Failures are findings

If a worker crashes, times out or produces unusable output, mark its contribution as missing. The orchestrator passes an error such as `FAILED: …` to the synthesizer. The final answer should tell the reader which part of the analysis is missing.

### Coordination has a price

For three workers, budget five model calls. One writes the plan, three do the work and one combines the findings. The workers also read instructions, and the final call reads their reports. Pay this cost when the jobs can proceed independently and a shorter wait or a smaller context helps.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: Parse and validate the plan

Start at `parse_plan`. It extracts the JSON object even if the response begins with “Here is the plan.” It then checks each role and task. On failure it raises `PlanError` with the reason the planner needs for its retry.

### Step 2: Orchestrate

`orchestrate(task, llm)` runs the three phases:

```python
plan = parse_plan(call(planner, prompt), max_workers)       # 1. plan (+1 repair, then fallback)

with ThreadPoolExecutor(max_workers=max_workers) as pool:   # 2. fan out
    futures = [pool.submit(work, s) for s in plan]
    results = [fut.result(timeout=worker_timeout) ...]      #    plan order is preserved

answer = call(SYNTHESIZER, f"Task: {task}\n\nFindings:\n{findings}")   # 3. fan in
```

- `work()` wraps each worker in `try/except` and returns a `WorkerResult` with either `output` or `error`.
- Results stay in plan order, so the synthesizer reads them in the sequence the orchestrator intended.

### Step 3: Count the cost

Follow the calls through `call()`. The wrapper counts calls and characters. Dividing the character count by four gives a rough token estimate for comparing these runs.

```text
cost: 5 model calls, ~598 tokens (1 plan + 3 workers + 1 synthesis)
```

### Step 4: Run it on a real model

```bash
AGENT_BASE_URL=http://localhost:11434/v1 AGENT_MODEL=llama3.2 python3 main.py
```

The following output comes from the original lesson's laptop run with Ollama.

```text
workers:
  [analyst   ] FAILED (timed out after 60.0s)
  [researcher] ok in 19.85s
  [critic    ] ok in 33.22s

cost: 5 model calls, ~4151 tokens (1 plan + 3 workers + 1 synthesis)
```

The thread pool submitted three jobs concurrently, but Ollama served them one at a time on this machine. The analyst timed out in the queue. The synthesizer still returned the findings it had and explained the gap.

Check the cost alongside the answer. The run used about 4,150 tokens, compared with a few hundred for a direct question, and the small model's answer was vaguer than the scripted one.

### Run the tests

```bash
python3 -m unittest -v test_main
```

Seven tests cover:

- JSON-in-prose
- every plan rejection reason
- the plan size limit
- the full run
- an isolated worker failure (and that the synthesizer is told)
- repair-then-fallback
- real parallelism with order preserved

## Use It

| Framework | Orchestrator–worker looks like |
|-----------|--------------------------------|
| LangGraph | The `Send` API fans out to worker nodes, and a reducer collects results |
| OpenAI Agents SDK | A manager agent calls worker agents as tools (`agent.as_tool()`) |
| Claude Agent SDK | A lead agent delegates to subagents, each with its own context window |
| CrewAI | `Process.hierarchical` with a manager LLM assigning tasks to the crew |

Anthropic describes using this pattern for broad research questions. It reports gains on those questions along with substantially higher token use. Compare both measures when you try it on your own workload.

## Ship It

`outputs/skill-orchestrator-worker.md` is a skill that helps your coding agent decide *whether* a task needs orchestrator–worker. It then scaffolds the pattern with a validated plan, isolated workers, and cost accounting.

## Exercises

1. **Easy.** Add a fourth role, `coder`, and a demo task that uses it. What changes in the planner prompt?
2. **Medium.** Start each worker's timeout when it actually *starts* running, not when the orchestrator begins waiting. (Hint: record a start time inside `work()`.) Re-run against Ollama and compare.
3. **Medium.** Give each worker the agent loop from Phase 3 · Lesson 1 and a `lookup` tool, so workers can act, not just think.
4. **Hard.** Add a budget: stop launching workers and go straight to synthesis once the estimated tokens pass a limit. How does the synthesizer explain the missing work?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Orchestrator | "Manager agent" | Plans and delegates; its output is a machine-checked plan |
| Worker | "Sub-agent" | Runs one subtask in its own fresh context, independent of other workers |
| Fan-out / fan-in | "Parallelize" | Split into independent subtasks, then merge the results |
| Synthesizer | "Writer" | The final call that sees every result and failure and writes the answer |
| Coordination cost | "Overhead" | The extra calls and tokens spent planning and merging instead of working |

## Further Reading

- [Anthropic, *How we built our multi-agent research system*](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Anthropic, *Building Effective Agents*: orchestrator-workers workflow](https://www.anthropic.com/research/building-effective-agents)
- [LangGraph, Map-reduce with the Send API](https://langchain-ai.github.io/langgraph/how-tos/map-reduce/)
- [OpenAI Agents SDK, Agents as tools](https://openai.github.io/openai-agents-python/tools/#agents-as-tools)
