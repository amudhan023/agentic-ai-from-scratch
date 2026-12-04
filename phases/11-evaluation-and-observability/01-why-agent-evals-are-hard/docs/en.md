# Why Agent Evals Are Hard

> Run the same tasks several times to see how much a score can change before you decide whether a new agent is better.

**Type:** Learn
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 10 · Build a mini coding agent; Phase 1 · Sampling: temperature, top-p, determinism
**Time:** ~35 minutes

## Learning Objectives

- Show, with simulated agents whose true success rate is known, how much one eval run varies.
- Compute a 95% confidence interval for a success rate, and decide how many trials a task needs.
- Distinguish pass@k (succeeds at least once in k tries) from pass^k (succeeds every time in k tries).
- Compare two agents with a paired bootstrap over tasks, and explain why final-answer and trajectory grading disagree.

## The Problem

Suppose you're deciding whether to ship a prompt change.

On 50 tasks, the old prompt scored 66% and the new one scores 62%. That looks like a reason to revert. A teammate tries the new prompt again and gets 70%. Which result should guide the release?

Each run draws another model response. A different tool result can also send the next step down a different path. One attempt per task gives you little evidence about how much of that four-point drop the prompt caused.

Decide what a successful run looks like, too.

- The agent got the right total but looked up the prices in a different order than the reference. Pass or fail?
- It got the right answer by guessing instead of using tools. Pass or fail?

Write down the decision before choosing a score. A customer who needs a reliable answer on the first try has a different requirement from a developer who can test five generated solutions.

## The Concept

| Problem | Why it happens | What to do |
|---------|----------------|------------|
| Scores vary run to run | Sampling, tool variability, path dependence | Multiple trials per task; report intervals, not points |
| Small differences look real | 50 tasks is a small sample | Paired comparison over the same tasks, with an interval on the difference |
| "Works sometimes" ≠ "works" | One success hides unreliability | Report pass^k alongside pass@1 |
| Many correct paths | Agents can reach the goal in different orders | Grade outcomes (final state/answer) plus *constraints* on the path, not exact paths |
| Correct answer, wrong process | Guessing, skipping required steps | Check required tool calls and forbidden actions (Lesson 3) |

Let n be the number of trials on one task and c the number that succeeded. C(n, k) counts the ways to choose k of those trials. The estimates below use 1 ≤ k ≤ n.

| Metric | Formula | Question it answers |
|--------|---------|---------------------|
| pass@1 | c / n | How often does one attempt work? |
| pass@k | 1 − C(n−c, k) / C(n, k) | If I can try k times and pick a winner, how often do I succeed? |
| pass^k | C(c, k) / C(n, k) | If a user tries k times, how often does it work *every* time? |

Choose the metric that fits the user's options.

- **pass@k** suits workflows where you can verify and retry, like code with tests.
- **pass^k** suits customer-facing agents, where every conversation has to work.

## Build It

```bash
cd code
python3 main.py
```

Each simulated agent has a success probability for each task. The program can average those probabilities to get the true success rate, then draw individual attempts to see how well a small sample estimates it.

```text
true success rates (known only because the agents are simulated): A 64.4%, B 67.5%
```

### Step 1: the same eval, five times

```text
1. One run per task, repeated five times (same agent, same tasks):
   A scored 70%, 64%, 70%, 62%, 62%   (spread 62%–70%)
```

The prompt, tasks and agent stayed the same. Sampling alone moved the score across eight percentage points.

### Step 2: confidence intervals

```python
def wilson(successes, n, z=1.96):
    p = successes / n
    centre = (p + z * z / (2 * n)) / (1 + z * z / n)
    half = z * math.sqrt(p * (1 - p) / n + z * z / (4 * n * n)) / (1 + z * z / n)
```

```text
2. More trials shrink the uncertainty:
    1 trial(s) x 50 tasks: 66.0%  95% interval 52.2%–77.6%  (width 25.4%)
    3 trial(s) x 50 tasks: 62.7%  95% interval 54.7%–70.0%  (width 15.3%)
   10 trial(s) x 50 tasks: 62.2%  95% interval 57.9%–66.3%  (width 8.5%)
```

Look at the *width* as you go from one trial to ten. The program uses the Wilson interval because it handles extreme scores well.

A simple normal approximation, `p ± 1.96·√(p(1−p)/n)`, can cross below zero or collapse to a single point when every trial has the same outcome.

This pooled interval treats attempts as independent observations with a common success rate. Repeating easy and hard tasks gives you more observations on those same tasks. It doesn't give you more independent examples of what users might ask. Step 4 keeps trials from each task together when estimating the uncertainty in a comparison.

### Step 3: pass@k vs pass^k

```text
3. pass@k vs pass^k on one task with a 70% success rate (10 trials, 7 successes):
   k=1: pass@1 = 0.70   pass^1 = 0.70
   k=3: pass@3 = 0.99   pass^3 = 0.29
   k=5: pass@5 = 1.00   pass^5 = 0.08
```

Choose three of those ten attempts. Almost every group of three contains a success, yet only about 29% contain three successes. Report which question you asked when you quote either number.

### Step 4: is B better than A?

```python
def paired_bootstrap(a, b, rng, iters=4000):
    diffs = [b[i] - a[i] for i in range(n)]
    boots = sorted(mean(diffs[rng.randrange(n)] for _ in range(n)) for _ in range(iters))
```

To compare A and B, keep the task identity intact throughout the calculation.

1. For each task, subtract A's mean success rate from B's.
2. Draw a new list of task differences with replacement, keeping its length the same, and take its mean. Repeat this 4,000 times.
3. Read off the 2.5th and 97.5th percentiles of those means.

```text
4. Is B better than A? 50 tasks, 1 trial each, then 5 trials each:
   1 trial(s): A 66.0%, B 62.0%, difference -4.0% (95% CI -20.0% to +12.0%) -> can't tell
   5 trial(s): A 60.0%, B 68.8%, difference +8.8% (95% CI +1.2% to +16.4%) -> B is better
```

The first interval includes zero, so a four-point drop gives little reason to revert. With five trials per task the interval sits above zero. That supports an improvement on tasks like these, though the observed gain of 8.8 percentage points exceeds the simulated gain of 3.1 points.

### Step 5: what counts as a pass

```text
5. Grading 3 runs (2 correct, 1 wrong): exact-trajectory match passes 1, final-answer check passes 2
```

Both correct runs needed the prices of pens and notebooks. Switching the two lookups made no difference to the total, yet the exact-sequence check rejected the second run. Lesson 3 shows how to write down the parts of the path you care about.

- required calls
- forbidden calls
- order only where order matters

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Rule of thumb | Why |
|---------------|-----|
| ≥ 3 trials per task for anything you'll decide on; 5–10 for small task sets | Single runs are noise-dominated |
| Report score ± interval, and n tasks × k trials | A point estimate invites over-reading |
| Compare agents paired, on the same tasks and trials | Removes task-difficulty variance from the comparison |
| Report pass^k for user-facing agents | Users experience every failure, not the best of k |
| Fix seeds and temperatures where you can, but don't rely on them | Providers don't guarantee determinism; tools vary anyway |
| Grade outcomes, constrain process | Many correct paths exist; a few wrong ones matter |

## Ship It

Use `outputs/skill-eval-design-questions.md` while planning the evaluation. Answer these questions before collecting runs.

- What decision does the eval inform?
- Which metric answers that question (pass@1, pass@k, pass^k)?
- How many tasks and trials do you need for the difference you care about?
- How will passes be graded?

## Exercises

1. **Easy.** Change `make_agents` so B is truly 10 points better. How many trials do you need before the 1-trial comparison reliably says "B is better"?
2. **Medium.** Implement a sample-size helper: given a baseline rate and the smallest difference you care about, estimate the number of tasks × trials needed for the bootstrap interval to exclude zero 80% of the time. Check it by simulation.
3. **Medium.** Add a third grading mode to step 5: "required calls" (both `price` lookups must appear, in any order). How does it grade the three runs?
4. **Hard.** Replace the simulation with real runs: use Phase 10's mini agent on `sample_repo` with a local model, 5 trials. Report pass@1 with a Wilson interval and pass^5.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Trial | "A run" | One attempt by the agent at one task |
| Confidence interval | "Error bars" | A range likely to contain the true rate, given the sample |
| pass@k | "Best of k" | Probability that at least one of k attempts succeeds |
| pass^k | "Reliability" | Probability that all k attempts succeed |
| Paired comparison | "A/B on the same tasks" | Comparing two agents task by task, which removes task-difficulty noise |
| Bootstrap | "Resampling" | Estimating uncertainty by recomputing a statistic on resampled data |

## Further Reading

- [Chen et al., Evaluating large language models trained on code (2021)](https://arxiv.org/abs/2107.03374), the unbiased pass@k estimator
- [Yao et al., τ-bench: a benchmark for tool-agent-user interaction (2024)](https://arxiv.org/abs/2406.12045), pass^k
- [Miller, Adding error bars to evals: a statistical approach to language model evaluations (2024)](https://arxiv.org/abs/2411.00640)
- [Kapoor et al., AI Agents That Matter (2024)](https://arxiv.org/abs/2407.01502)
- [Wilson, Probable inference, the law of succession, and statistical inference (1927)](https://www.jstor.org/stable/2276774)
