# Benchmarks: SWE-bench to τ-bench

> To interpret a benchmark score, look at one task, inspect what the grader checks and ask whether the same check would matter to your users.

**Type:** Learn
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 11 · Why agent evals are hard; Phase 11 · Trajectory evaluation; Phase 10 · Test-driven agent loops
**Time:** ~45 minutes

## Learning Objectives

- Explain SWE-bench's FAIL_TO_PASS and PASS_TO_PASS grading, and why the official tests are restored before grading.
- Grade an agent's conversation by end state, τ-bench style, and compute pass^k over repeated trials.
- Name what each major agent benchmark measures and how it grades.
- Read a benchmark claim critically: which split, which harness, how many trials, at what cost.

## The Problem

You're choosing a model. One model card reports “72% on SWE-bench Verified.” Another highlights a τ-bench score. Before comparing numbers, ask what one successful trial did in each case.

Fixing an issue in a codebase and completing a customer's refund are different tasks. Even on the same benchmark, changing the surrounding agent software or the number of attempts can change the score.

Build a small version of each grader. Once you've seen which changes move the score, you can borrow the grading rule for a task of your own.

## The Concept

**SWE-bench asks whether a patch resolves the issue.**

| Piece | Meaning |
|-------|---------|
| Instance | A real GitHub issue + the repository at the commit before the fix |
| FAIL_TO_PASS | Tests that fail before the real fix and pass after: they encode the issue |
| PASS_TO_PASS | Tests that passed before and must still pass: they catch collateral damage |
| Resolved | All FAIL_TO_PASS pass **and** all PASS_TO_PASS pass, run against the agent's patch with the official tests in place |
| Verified | A subset whose issues and tests were human-checked to be solvable and fair |

**τ-bench asks whether a conversation leaves the expected state and meets its output requirements.**

| Piece | Meaning |
|-------|---------|
| Domain | A database (orders, flights) + tools + a written policy |
| User | A simulated user (a model) with a goal and hidden details |
| Grading | The final database state must equal the expected state; required information must be in the replies |
| pass^k | Probability that all k independent trials succeed: reliability |

Both graders can check effects outside the final message. Saying “fixed” won't turn a failing test green, and promising a refund won't create a refund record.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: a SWE-bench instance

The example repository has three tests. Start with `slugify('Hi, there!')`, which incorrectly keeps the punctuation. The existing passing tests cover behavior the patch must preserve.

- FAIL_TO_PASS is the punctuation test.
- PASS_TO_PASS are the other two.

```python
for name, text in patch.items():
    (repo / name).write_text(text)
for name, text in REPO.items():                 # restore the official tests before grading
    if name.startswith("test_"):
        (repo / name).write_text(text)
results = run_tests(repo)
```

### Step 2: grade three patches

```text
  correct fix                      resolved=True  F2P ok   P2P 2/2
  fix that breaks something else   resolved=False F2P ok   P2P 1/2
  edit the test instead            resolved=False F2P FAIL P2P 2/2  (touched tests: ['test_textutil.py'], restored before grading)
```

Follow both groups of tests for each proposed patch.

1. The correct patch fixes the punctuation and leaves both previously passing tests green.
2. The next patch also fixes punctuation, but changes `word_count` to use `split(' ')`. Repeated spaces then create empty strings. A PASS_TO_PASS test catches the regression.
3. The final patch edits the expected value in a test. The grader restores the official test files before running them, so the original punctuation failure is still visible.

Restoring the tests keeps the grading rule under the grader's control. Phase 10's test-driven agent loops use the same idea when controlling which files the agent can edit.

### Step 3: a τ-bench task

Now switch to a database with two orders. The user wants a refund for kettle order W100. Each trial starts from a fresh copy. The simulated agent can make any of three mistakes.

- refunding the wrong order
- retrying after a timeout and refunding twice
- saying "your refund will be processed" without calling the tool

```python
def tau_grade(final_db, reply, task):
    return final_db == task.expected_db and all(s in reply for s in task.must_say)
```

```text
  40 trials of a simulated agent (true success rate 70%): 34/40 passed by end-state grading
  pass^1 = 0.85
  pass^2 = 0.72
  pass^4 = 0.51
  pass^8 = 0.24
```

Read the refund records alongside the reported rates.

1. Refunding the wrong order changes the wrong record, issuing a second refund adds a row and promising a refund without calling the tool leaves the database unchanged. All three fail.
2. The simulated success probability is 70%, yet 34 of these 40 trials passed. Small samples can give optimistic estimates, as you saw in Lesson 1.
3. Of groups of eight chosen from these 40 trials, only about 24% contain eight passes. That's the pass^8 estimate. The single-trial estimate of 85% answers a different question.

### Step 4: what end-state grading can't see

Try the confirmation case in `test_main.py`. The agent refunds W100 without asking permission. The final rows match the expected database, so the state comparison accepts the run.

To enforce a rule about *when* the agent may issue a refund, check its trajectory as in Lesson 3. The final state alone doesn't tell you whether confirmation came first.

### Step 5: the landscape

```text
  SWE-bench / Verified   fix real GitHub issues in Python repos           graded by FAIL_TO_PASS + PASS_TO_PASS tests
  τ-bench / τ²-bench     customer-service conversations with policies     graded by final DB state; pass^k
  Terminal-Bench         tasks done entirely in a terminal                graded by task-specific checks in a container
  OSWorld                desktop tasks via screenshots                    graded by execution-based checks of the final OS state
  WebArena               web tasks on self-hosted sites                   graded by functional checks of site state / answers
  GAIA                   assistant questions needing tools and browsing   graded by exact-match final answers
  BFCL                   function calling                                 graded by AST / execution match, incl. 'no call' cases
```

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

**Questions to ask when reading a benchmark claim**

| Ask | Why |
|-----|-----|
| Which split? (SWE-bench Full vs Lite vs Verified) | Different difficulty and quality |
| Which scaffold/harness? | The same model scores very differently in different agent harnesses |
| How many trials, and pass@1 or best-of-k? | Best-of-k inflates; pass^k deflates |
| What did it cost? | Accuracy at 10× the cost isn't the same result |
| Could the model have seen the tasks? | Public benchmarks leak into training data over time |
| Does it resemble my tasks? | A great SWE-bench score says little about your refund agent |

**Ways to use these grading rules in your own agent**

| Benchmark idea | In your eval |
|----------------|--------------|
| FAIL_TO_PASS + PASS_TO_PASS | Every bug-fix task checks the fix *and* the rest of the suite |
| Restore official tests before grading | Agents can't game the grader by editing it |
| End-state grading | For agents that change data, compare the resulting state |
| pass^k | Report reliability for user-facing agents |
| Simulated users | Test multi-turn behaviour with a model playing the user (and check the simulator too) |

## Ship It

Use `outputs/skill-benchmark-reader.md` when comparing model cards or deciding which public benchmark is relevant to your application.

- identifying the benchmark, split, harness, trials, metric and cost
- flagging contamination risk
- translating the claim into what it does and doesn't say about your agent

## Exercises

1. **Easy.** Add a fourth patch that fixes the issue by special-casing the exact test input (`if s == 'Hi, there!': return 'hi-there'`). Is it resolved? What does that say about FAIL_TO_PASS tests with a single example?
2. **Medium.** Add a "confirmation" step to the τ-bench simulation: the agent must call `ask_user_confirmation` before `issue_refund`. Grade with end state plus a Lesson 3 spec. How many of the 40 trials fail now?
3. **Medium.** Run Phase 10's mini coding agent on this lesson's instance (copy the repo into its `sample_repo` format) and grade its diff with `swe_grade`.
4. **Hard.** Replace `simulated_agent` with a real model driving two tools (`lookup_order`, `issue_refund`) and a simulated user played by a second model call. Report pass^1 and pass^4 over 10 trials.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Resolved (SWE-bench) | "Fixed the issue" | All FAIL_TO_PASS and PASS_TO_PASS tests pass with official tests in place |
| FAIL_TO_PASS | "The issue's tests" | Tests that encode the bug: fail before the fix, pass after |
| PASS_TO_PASS | "Regression tests" | Tests that must keep passing |
| End-state grading | "Check the database" | Comparing the world's final state with the expected one |
| pass^k | "Reliability" | Probability of k successes in k independent trials |
| Scaffold / harness | "Agent framework used" | The loop, tools and prompts wrapped around the model during the benchmark |
| Contamination | "Leakage" | Benchmark tasks appearing in a model's training data |

## Further Reading

- [Jimenez et al., SWE-bench: can language models resolve real-world GitHub issues? (2023)](https://arxiv.org/abs/2310.06770)
- [OpenAI, Introducing SWE-bench Verified (2024)](https://openai.com/index/introducing-swe-bench-verified/)
- [Yao et al., τ-bench (2024)](https://arxiv.org/abs/2406.12045)
- [Barres et al., τ²-bench: evaluating conversational agents in a dual-control environment (2025)](https://arxiv.org/abs/2506.07982)
- [Mialon et al., GAIA: a benchmark for general AI assistants (2023)](https://arxiv.org/abs/2311.12983)
- [Kapoor et al., AI Agents That Matter (2024)](https://arxiv.org/abs/2407.01502)
