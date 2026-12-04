# Replanning on Surprise

> When a release step fails, use what the tool tells you to plan the remaining work from the release's current state.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 6 · Lesson 2; Phase 3 · Lesson 6
**Time:** ~45 minutes

## Learning Objectives

- Keep an explicit belief (the facts the agent thinks are true) separate from the world, and update it from every observation, including errors.
- Detect surprises by comparing a step's result with what the plan expected.
- Implement three responses: stop, restart from the original belief, and replan from the updated belief while keeping finished work.
- Handle transient failures (retry) differently from lasting ones (replan), and avoid repeating side effects.

## The Problem

Your plan passed the checks from Lesson 2. By the time it runs, a token may have expired or a teammate may have bumped the version. Compare the plan's assumptions with these observations.

| Surprise | What the plan assumed | What happened |
|----------|-----------------------|---------------|
| **Flaky** | Tests pass | A test timed out once |
| **Expired** | The registry token is valid | `publish` needs a fresh token |
| **Drift** | The version needs bumping | Someone already bumped it to 1.5.0 |

An executor that only follows its original list will stop at the first unexpected result.

Starting the whole plan again loses useful information. The tests might already have passed, or version 1.5.0 might already exist. Repeating a successful bump could skip a release number and produce 1.6.0.

## The Concept

### Belief and world

| | Belief | World |
|---|--------|-------|
| Owned by | The agent | Reality (the tools) |
| Starts as | Assumptions (`token_valid`) | Whatever is true |
| Updated by | Observations | Actions |

The planner chooses steps from its current **belief**, the facts it thinks hold. A tool response is evidence about the actual world. Use it to update the belief before asking for another plan.

### Turning observations into facts

| Observation | Belief update |
|-------------|---------------|
| `ok: build` | add the tool's effects (`built`) |
| `error: publish needs ['token_valid']` | remove `token_valid` |
| `error: version is already 1.5.0` | add `version_bumped` |

An error naming the missing `token_valid` fact tells the agent which assumption to remove. A generic “failed” gives it little to update. This builds on the tool errors from Phase 2 · Lesson 5.

### Three responses

| Strategy | On a surprise | Problem |
|----------|---------------|---------|
| **Stop** | Report and stop | Safe, but never finishes when anything is unexpected |
| **Restart** | Plan again from the original belief | Repeats finished steps and the same mistake |
| **Replan** | Update the belief, plan the rest from the current state | Needs good observations; costs a planner call per surprise |

Decide whether repeating the same operation could reasonably succeed before spending another planner call.

- **Transient** (a timeout, a flaky test): retry once, as in Phase 3 · Lesson 6.
- **Lasting** (expired credentials, a changed world): replan.

An expired credential needs a state change. A single test timeout may clear on retry. Record which case you saw and keep both retries and replans bounded.

## Build It

```bash
cd code
python3 main.py
```

```text
initial plan: ['run_tests', 'bump_version', 'write_changelog', 'build', 'publish', 'notify']

surprise                      stop                 restart                  replan
none          ok  6 steps 0 recov.    ok  6 steps 0 recov.    ok  6 steps 0 recov.
flaky       FAIL  1 steps 0 recov.    ok  7 steps 1 recov.    ok  7 steps 1 recov.
expired     FAIL  5 steps 0 recov.  FAIL 13 steps 4 recov.    ok  8 steps 1 recov.
drift       FAIL  2 steps 0 recov.  FAIL 10 steps 4 recov.    ok  6 steps 1 recov.
all three   FAIL  1 steps 0 recov.  FAIL  9 steps 4 recov.    ok  9 steps 3 recov.

replan, all three surprises:
  run_tests -> error: 1 test failed (test_upload timed out)
  run_tests -> ok: run_tests
  bump_version -> error: version is already 1.5.0; bumping again would skip a release
  write_changelog -> ok: write_changelog
  build -> ok: build
  publish -> error: publish needs ['token_valid']
  refresh_token -> ok: refresh_token
  publish -> ok: publish
  notify -> ok: notify
  released version 1.5.0
```

The offline `forward_planner()` searches forward using the facts you give it. All three recovery policies use it, so differences reflect how they update those facts. The “recov.” column counts retries and replans.

What the table shows:

- **Stop** finishes only when nothing goes wrong.
- **Restart** handles the flaky test, because the retry does the work. It fails the lasting surprises. It replans from the original belief, so it assumes the token is valid again, rebuilds, republishes, fails again, and runs out of its recovery budget after 13 steps.
- **Replan** handles all of them.

With all three surprises, replan does this:

1. Retries the test.
2. Learns the version is already bumped, and skips the bump.
3. Learns the token is invalid, and adds `refresh_token`, which wasn't in the original plan.
4. Finishes: 9 steps, version 1.5.0, exactly one bump attempt.

### Step 1: `World`

This is the release world, with surprises switched on per run.

`bump_version` refuses to bump twice, the way an idempotent release tool should (Phase 2 · Lesson 7). Without that guard, drift would silently ship 1.6.0.

### Step 2: `update_belief()`

It has three rules:

1. Success adds the tool's effects.
2. "needs [...]" removes those facts.
3. "already" adds `version_bumped`.

Keep the mapping close to the tool's documented error format. A specific “already bumped” response lets you add the completed fact without repeating the bump.

### Step 3: `run()`

It executes the plan one step at a time.

1. On success, update the belief and continue.
2. On an error, stop if the strategy is `stop` or the budget is spent.
3. Otherwise retry `run_tests` once as a transient failure.
4. For anything else, set the belief (updated for `replan`, original for `restart`). Then ask the planner for a new plan from the current history.

### Step 4: A real model replanning

```bash
export AGENT_BASE_URL=http://localhost:11434/v1
export AGENT_MODEL=llama3.2
python3 main.py --live
```

`live_planner()` gets:

- the goal
- the tools, with what each needs and gives
- the current belief
- everything that has happened

It returns the next steps.

Watch the "all three" case and ask:

1. Does it add `refresh_token` after the publish error?
2. Does it try `bump_version` again after being told it's already 1.5.0?
3. Does it re-run steps that already succeeded?

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are ten tests:

- the three belief rules
- plans from the initial and the updated belief
- no-surprise runs
- stop failing
- restart's wasted steps
- replan handling everything with a single bump
- the world's double-bump guard

## Use It

| Tool | Replanning |
|------|------------|
| LangGraph plan-and-execute | A replanner node after each step decides: finish, or revise the remaining plan |
| Classical planning | Execution monitoring and plan repair (e.g. replanning when preconditions fail) |
| Coding agents | Re-read files and test output, update the TODO list, continue |
| Workflow engines (Temporal, Airflow) | Retries for transient errors; compensation steps for lasting ones |

## Ship It

`outputs/skill-replanning.md` is a skill that adds replanning to a plan-and-execute agent. It covers:

- an explicit belief
- observation-to-fact rules
- transient-versus-lasting error classification
- replanning from the current state, with history
- recovery budgets
- idempotency guards on steps that must not repeat

## Exercises

1. **Easy.** Make `run_tests` flaky twice in a row. What happens with one retry? Should the retry count be configurable per tool?
2. **Medium.** Add a surprise where `build` succeeds but produces the wrong version (an observation that says "ok" but isn't). How would the agent notice? Add a check step.
3. **Medium.** Pass only the last error to `live_planner()` instead of the full history. Does the model repeat earlier mistakes?
4. **Hard.** Add compensation: if publishing fails after *this* run bumped the version, and the run gives up, revert the bump. Which steps need a compensating action, and which are safe to leave?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Belief | "What the agent thinks" | The set of facts the planner assumes are true |
| Surprise | "Unexpected result" | An observation that contradicts what the plan expected |
| Replanning | "Adapt the plan" | Planning the remaining steps from the updated belief and current state |
| Transient failure | "Flaky" | A failure likely to pass on retry (timeout, contention) |
| Plan repair | "Fix the rest of the plan" | Changing only what's needed, keeping completed steps |

## Further Reading

- [Wang et al., Describe, Explain, Plan and Select: Interactive Planning with LLMs (DEPS, 2023)](https://arxiv.org/abs/2302.01560)
- [Sun et al., AdaPlanner: Adaptive Planning from Feedback with Language Models (2023)](https://arxiv.org/abs/2305.16653)
- [Ghallab, Nau and Traverso, Automated Planning: Theory and Practice (2004)](https://www.sciencedirect.com/book/9781558608566/automated-planning)
- [LangGraph, Plan-and-Execute tutorial](https://langchain-ai.github.io/langgraph/tutorials/plan-and-execute/plan-and-execute/)
