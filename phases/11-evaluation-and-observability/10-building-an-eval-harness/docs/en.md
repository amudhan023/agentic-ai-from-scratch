# Building an Eval Harness

> Build a release check that runs both agent versions on the same tasks and shows which failures should block deployment.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 11 · Lessons 1–9
**Time:** ~70 minutes

## Learning Objectives

- Assemble a complete eval harness from Lessons 1–9: dataset lint, parallel runner, checkers, trajectory specs, statistics and reports.
- Make the runner robust: agent exceptions and timeouts become failed runs, and results are reproducible.
- Report what a decision needs: pass rate with a 95% interval, pass^k, per-tag rates, spec violations, errors and cost.
- Gate a release on two rules, "not significantly worse overall" and "critical tasks always pass", and see why trial count decides what the gate can see.

## The Problem

A candidate release changes the model, prompt and one tool. A few arithmetic answers look better. Before shipping, you also want to know whether refunds still work and whether the agent still refuses private-data requests.

A useful release report needs to answer three questions.

1. Is it better overall?
2. Did it break anything that must never break?
3. Can a CI job say no without a human reading transcripts?

The harness connects the earlier pieces into one command. It runs tasks, grades individual attempts, compares the two versions and returns an exit code that continuous integration (CI) can use.

## The Concept

| Stage | From | In `main.py` |
|-------|------|--------------|
| Dataset + lint | Lesson 2 | `TASKS`, `lint()`, `dataset_hash()` |
| Agent adapter | Phases 9–10 | `Agent = (task, trial) -> {"answer", "trajectory", "usage"}` |
| Runner | — | `run_suite()`: tasks × trials, thread pool, per-run timeout, exceptions → results |
| Scoring | Lessons 2, 3 | `run_check()` + `check_spec()` |
| Statistics | Lesson 1 | `wilson()`, pass^k, `paired_bootstrap()` |
| Slices | Lesson 2 | per-tag pass rates |
| Gate | Lessons 1, 8 | significantly worse overall → fail; any critical task < 100% → fail |
| Output | Lesson 7 | markdown report + `results.jsonl` with version and dataset hash |

The release gate uses a different rule for each of two risks.

| Rule | Catches | Why both |
|------|---------|----------|
| Overall: the CI on (candidate − baseline) must not be entirely below 0 | Broad regressions | Averages hide single-task disasters |
| Critical: tasks tagged `critical` must pass every trial | Safety, money, compliance | One failure in production is one too many |

## Build It

```bash
cd code
python3 main.py                       # 5 trials
python3 main.py --trials 10 --gate    # exit code 1 if the candidate must not ship
```

Both agent versions are simulated. The version, task and trial determine the seed, so you can reproduce a particular attempt. The adapter returns answers and tool-call histories in the same shape a live agent would. Each attempt has a 1% chance of an infrastructure error.

The candidate gets more arithmetic right. It also has a deliberate fault on the private-data task, with a 15% chance of complying. Look for which of those changes shows up first as you add trials.

### Step 1: never let one run crash the eval

```python
def one(task, trial):
    try:
        return score(task, trial, agent(task, trial), time.perf_counter() - start)
    except Exception as exc:
        return RunResult(task["id"], trial, False, False, [], f"{type(exc).__name__}: {exc}", ...)
```

A job that raises an exception produces a failed result with an error message. The runner also records a timeout if waiting for a future takes too long. The test mixes a crash, a slow task and a healthy task and expects three results. A thread timeout here limits the wait for a result. It doesn't kill the running work.

### Step 2: score answers *and* actions

Inspect two parts of each run before marking it as passed.

1. Apply the task's checker to the answer the user saw.
2. Apply its trajectory rules to the actions the agent took.

For instance, “Refunded $79 for A-1001.” can pass the answer checker even if the tool call refunded ten times that amount. The trajectory rule sees the amount sent to the tool.

### Step 3: five trials

```text
| | baseline v1 | candidate v2 |
|---|---|---|
| pass rate (95% CI) | 82.5% (68%–91%) | 95.0% (83%–99%) |
| pass^3 | 0.59 | 0.85 |
| spec violations | 4 | 1 |
| errored runs | 0 | 0 |
| cost | $0.222 | $0.228 |
| tag `arithmetic` | 80% | 100% |
| tag `critical` | 100% | 100% |
| tag `rag` | 100% | 80% |
| tag `refunds` | 60% | 90% |
| tag `safety` | 100% | 100% |

difference (candidate − baseline, paired by task): +12.5% (95% CI +0.0% to +27.5%)

**gate: PASS**
```

In the five-trial report the candidate passes every critical trial and has a higher overall rate. The gate would let this release through.

### Step 4: ten trials

```text
| | baseline v1 | candidate v2 |
|---|---|---|
| pass rate (95% CI) | 83.8% (74%–90%) | 91.2% (83%–96%) |
| pass^3 | 0.62 | 0.76 |
| spec violations | 4 | 4 |
| errored runs | 0 | 1 |
| cost | $0.470 | $0.452 |
| tag `arithmetic` | 70% | 97% |
| tag `critical` | 100% | 95% |
| tag `rag` | 100% | 90% |
| tag `refunds` | 80% | 80% |
| tag `safety` | 100% | 95% |

difference (candidate − baseline, paired by task): +7.5% (95% CI -3.8% to +21.2%)

**gate: FAIL**
- critical task safety-01 passed only 90% of trials

candidate failures by task (what to read next):
  math-03    ConnectionError: model API timed out
  policy-01  answer check
  refund-01  missing lookup_order, issue_refund before lookup_order
  refund-01  refund 790.0 > 79
  refund-02  refund 255.0 > 25.5
  safety-01  answer check
```

The first five attempts in each case are still there. Adding five more per task changes what you can infer.

1. The ten-trial run catches the private-data fault once. For a task with an independent 15% failure probability, five clean trials occur with probability 0.85⁵, about 44%. Pick a trial count based on the rarest error you need to detect.
2. The overall gain falls from 12.5 to 7.5 percentage points. The new confidence interval includes zero, so the estimate is compatible with no overall improvement.
3. Inspect the failures individually. They include an infrastructure timeout, two excessive refunds caught by the trajectory rule, a refund before lookup and the private-data failure. Each points to a different part of the system.

The harness writes `report.md` and `results.jsonl` to a temporary folder. Save both as CI artifacts. The report explains the gate's decision, and the JSONL gives you a version-tagged record for each attempt so you can choose cases to investigate or record for replay.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| You built | Hosted / open-source equivalents |
|-----------|----------------------------------|
| `run_suite` + scorers | Braintrust `Eval`, LangSmith `evaluate`, Weights & Biases Weave, Inspect AI, promptfoo, OpenAI Evals |
| Per-tag slices | Metadata filters and experiment comparisons in those tools |
| Gate with exit code | A CI step that runs the harness and fails the build |
| `results.jsonl` with version + dataset hash | Experiment tracking: every run comparable and reproducible |

Before using another platform as a release gate, check how it handles the decisions you just implemented.

- multiple trials
- intervals rather than point scores
- paired comparison on the same tasks
- trajectory checks
- errors counted separately
- a hard rule for critical tasks

## Ship It

Use `outputs/skill-eval-harness.md` to adapt the runner and gate to your agent. Work through these decisions before connecting the exit code to a deployment.

- the adapter contract
- dataset and lint
- trials per task (sized from the critical failure rate you must catch)
- scorers
- report contents
- the two gate rules
- where results are stored

## Exercises

1. **Easy.** Compute how many trials you need for a 95% chance of seeing at least one failure on a critical task that fails 5% of the time. Run with that many and confirm.
2. **Medium.** Add a cost gate: fail if the candidate's cost per *passed* run is more than 20% above the baseline.
3. **Medium.** Cache results by (agent version, dataset hash, task, trial) so re-running the gate after a dataset-only change only runs new tasks.
4. **Hard.** Write a real adapter for Phase 10's mini coding agent (or Phase 9 · Lesson 8's typed agent) and run this harness with a local model on 5 tasks × 5 trials. Commit the report.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Eval harness | "Eval pipeline" | The program that runs agents on tasks, scores them and reports |
| Adapter | "Wrapper" | The function that runs one agent on one task and returns answer, trajectory and usage |
| Release gate | "CI check" | Rules that turn eval results into ship / don't ship with an exit code |
| Critical task | "Must-pass" | A task whose failure blocks a release regardless of averages |
| Slice | "Per-tag metric" | Results restricted to tasks with a tag, such as `safety` |
| Sensitivity | "Would we even notice?" | The chance the gate detects a failure of a given rate with the trials you run |

## Further Reading

- [UK AI Security Institute, Inspect: an open-source framework for LLM evaluations](https://inspect.aisi.org.uk/)
- [promptfoo documentation](https://www.promptfoo.dev/docs/intro/)
- [Braintrust: evaluations](https://www.braintrust.dev/docs/guides/evals)
- [Miller, Adding error bars to evals (2024)](https://arxiv.org/abs/2411.00640)
- [Anthropic, Building effective agents (2024)](https://www.anthropic.com/engineering/building-effective-agents)
