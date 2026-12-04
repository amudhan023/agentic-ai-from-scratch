# Plan-and-Execute

> For a predictable job such as a release, write down the proposed steps and check their dependencies before running the first tool.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 3 · Lessons 2 and 9; Phase 1 · Lesson 7
**Time:** ~55 minutes

## Learning Objectives

- Implement plan-and-execute: a planner call that returns a JSON plan, validation, and an executor that runs it without further model calls.
- Validate a plan with a dry run: simulate each step's preconditions and effects to catch unknown tools, wrong order and missed goals before acting.
- Feed validation problems back to the planner for one repair, with a safe stop if it fails again.
- Compare model calls and behaviour with a ReAct agent that chooses one step at a time.

## The Problem

A six-step release takes seven model calls in the ReAct loop from Phase 3 · Lesson 2. The model reads the growing history before each action and again before replying. You see the publish action only when the loop gets to it.

For this release you already know the usual order: test, bump the version, write the changelog, build, publish and announce. That lets you move some decisions ahead of execution.

1. The model writes that sequence once.
2. Code checks it before anything irreversible happens.
3. A person can approve it.
4. Execution needs no more model calls.

Valid JSON only tells you that you can read the plan. A perfectly readable plan can still publish before a build exists. Check that each step can run in the proposed order.

## The Concept

### Three parts

| Part | Who | Output |
|------|-----|--------|
| **Planner** | One model call | `[{"tool": "run_tests"}, {"tool": "bump_version"}, ...]` |
| **Validator** | Code | Problems, or "reaches the goal" |
| **Executor** | Code (or a small model per step, when steps need judgement) | The results |

### The dry run

Read each row as a small agreement. If the facts in the middle column hold, a successful tool call adds the fact on the right.

| Tool | Needs | Gives |
|------|-------|-------|
| `run_tests` | nothing | tests_pass |
| `bump_version` | tests_pass | version_bumped |
| `write_changelog` | version_bumped | changelog |
| `build` | tests_pass, version_bumped | built |
| `publish` | built, changelog | published |
| `notify` | published | announced |

Walk through the proposed list with a set of facts on paper. Before adding a step's effects, check that its required facts are already in the set. Because this dry run never calls the tools, it can find these problems before a release changes anything.

- unknown tools
- steps in the wrong order
- plans that never reach the goal
- plans that are too long

Classical AI planning calls these requirements and results preconditions and effects. STRIPS uses them to describe actions. Here they let code check a plan the model has already written.

### When each wins

| | Plan-and-execute | ReAct |
|---|------------------|-------|
| Model calls | 1 (+ repairs) | 1 per step + 1 |
| Plan visible before acting | Yes: can be validated and approved | No |
| Adapts to surprises | No: needs replanning (Lesson 8) | Yes, every step |
| Best for | Predictable, multi-step, costly-to-undo tasks | Exploratory tasks where each result changes the next step |

## Build It

```bash
cd code
python3 main.py
```

```text
dry run of the first plan:
  x step 4: publish needs ['changelog'], which no earlier step provides

plan-and-execute: ok=True  model calls=2  version=1.5.0
  plan: ['run_tests', 'bump_version', 'write_changelog', 'build', 'publish', 'notify']
  ran:  ['run_tests', 'bump_version', 'write_changelog', 'build', 'publish', 'notify']

react (offline policy): ok=True  model calls=7  version=1.5.0
  ran:  ['run_tests', 'bump_version', 'write_changelog', 'build', 'publish', 'notify']
```

Compare the two proposed plans. The first tries to publish before the changelog exists. The planner receives that specific error and supplies the second, corrected plan. For comparison, the offline ReAct policy chooses one available action at a time.

What the output shows:

- **The dry run caught the ordering mistake before anything ran.** Executed as written, the first plan would have stopped at `publish`, after building a release with no changelog.
- **Plan-and-execute used 2 model calls** (the plan, plus one repair). ReAct used 7: one per step, plus one to decide it was done. Both shipped 1.5.0.
- **ReAct needed no repair**, because it looked at the state before each step. That is its real advantage. On a task with surprises, it matters (Lesson 8).

### Step 1: The world

`World` holds the version, a set of facts, and a log. `execute()` refuses a tool whose preconditions aren't met. A real release pipeline does the same: you can't publish without an artifact.

### Step 2: `parse_plan()` and `dry_run()`

- `parse_plan()` finds the first JSON list in the reply. It accepts steps written as `{"tool": ...}` or as plain strings.
- `dry_run()` returns a list of human-readable problems. The planner reads them on the repair attempt, so each one names the step and says what is missing.

### Step 3: `plan_and_execute()`

The flow:

1. Plan.
2. Validate.
3. Repair at most once.
4. Run.

The dry run can only check facts it knows about. If the real tool fails anyway, stop and report its result. Lesson 8 uses that observation to plan the remaining work.

For a release requiring human approval (Phase 2 · Lesson 8), show the validated sequence before the executor starts. That gives the reviewer a concrete set of actions to approve.

### Step 4: A real planner

```bash
export AGENT_BASE_URL=http://localhost:11434/v1
export AGENT_MODEL=llama3.2
python3 main.py --live
```

The model gets the task, and each tool's needs and gives. Check three things:

1. Does its first plan pass the dry run?
2. If not, which mistake is it: wrong order, a missing step, or an invented tool?
3. Does the repair fix exactly what the feedback named?

The ReAct row keeps its offline policy even in this experiment. Use it to compare call counts.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are seven tests:

- preconditions being enforced
- the version bump
- lenient plan parsing
- every kind of dry-run problem
- repair, then run
- giving up after the repair budget
- ReAct's call count

## Use It

| Tool | Plan-and-execute |
|------|------------------|
| LangGraph | Plan-and-execute tutorial (planner node, executor node, replanner) |
| LLMCompiler | Planner emits a DAG of tool calls executed in parallel |
| ReWOO | Plan with placeholders for observations, executed without intermediate model calls |
| Claude Code, Cursor | "Plan mode": the agent proposes a plan for approval before editing |

## Ship It

`outputs/skill-plan-and-execute.md` is a skill that converts a multi-step agent task to plan-and-execute. It covers:

- tool preconditions and effects
- a JSON plan format
- a dry-run validator
- one repair with feedback
- optional human approval
- the call-count comparison with ReAct

## Exercises

1. **Easy.** Give the planner a plan with a duplicate step (`run_tests` twice). Should the dry run reject it? Add a rule if you think so.
2. **Medium.** Add arguments to the plan (`{"tool": "notify", "channel": "#releases"}`) and validate them against a schema per tool (Phase 1 · Lesson 7).
3. **Medium.** Make `run_tests` fail on the first execution. What does plan-and-execute do? What does ReAct do? Count the calls for each.
4. **Hard.** Implement ReWOO-style placeholders: a plan step can use the output of an earlier step (`{"tool": "notify", "message": "#E3"}` meaning the result of step 3). Validate that every placeholder refers to an earlier step.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Plan-and-execute | "Plan first" | One model call writes the full sequence of steps; code executes it |
| Dry run | "Simulate the plan" | Checking a plan against preconditions and effects without running any tool |
| Precondition / effect | "Requires / provides" | Facts a tool needs before it can run, and facts it makes true |
| Plan repair | "Fix the plan" | Sending the validator's problems back to the planner for a corrected plan |
| ReAct | "Think, act, observe" | Choosing each step with a model call after seeing the previous result |

## Further Reading

- [Wang et al., Plan-and-Solve Prompting (2023)](https://arxiv.org/abs/2305.04091)
- [Xu et al., ReWOO: Decoupling Reasoning from Observations for Efficient Augmented Language Models (2023)](https://arxiv.org/abs/2305.18323)
- [Kim et al., An LLM Compiler for Parallel Function Calling (2023)](https://arxiv.org/abs/2312.04511)
- [Fikes and Nilsson, STRIPS: A New Approach to the Application of Theorem Proving to Problem Solving (1971)](https://ai.stanford.edu/~nilsson/OnlinePubs-Nils/PublishedPapers/strips.pdf)
- [LangGraph, Plan-and-Execute tutorial](https://langchain-ai.github.io/langgraph/tutorials/plan-and-execute/plan-and-execute/)
