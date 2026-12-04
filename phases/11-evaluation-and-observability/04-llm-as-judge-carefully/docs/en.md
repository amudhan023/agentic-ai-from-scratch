# LLM-as-Judge, Carefully

> Before a model grades your support replies, give it replies that people have already graded and check where its judgment differs.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 11 · Golden tasks & datasets; Phase 1 · Structured output & JSON mode; Phase 6 · Verifiers and checkers
**Time:** ~50 minutes

## Learning Objectives

- Write a judge prompt with explicit criteria and a validated JSON verdict, with "unparseable" counted separately.
- Measure a judge against human labels with agreement, Cohen's kappa and a confusion matrix, and explain why agreement alone misleads.
- Detect position bias by asking pairwise questions in both orders, and verbosity bias by padding a wrong answer.
- Run the same measurements on a real local model and read the results.

## The Problem

A support reply can repeat every word in a refund policy and still give bad advice. You ask a model to grade replies for correctness, completeness and safety. It passes 85%.

That score depends on two things you care about separately. How good are the replies, and how often does the judge recognize a bad one?

Test the judge for tendencies that could distort your score.

- They prefer whichever answer they see first.
- They reward long, warm answers.
- They prefer outputs that sound like their own.
- They sometimes return "The answer is pass." instead of the JSON you asked for.

A consistent preference for longer answers, for example, could make a wordier agent look more accurate.

## The Concept

| Problem | Test | Mitigation |
|---------|------|------------|
| Judge disagrees with humans | Grade 30–100 human-labelled items; agreement + **kappa** + confusion matrix | Fix the rubric, add examples, use a stronger judge |
| Agreement looks fine but means little | Kappa corrects for chance (a judge that always says FAIL agrees 80% on an 80%-FAIL set) | Report kappa, not just agreement |
| Position bias | Ask A-vs-B and B-vs-A; count flips | Only count consistent preferences |
| Verbosity bias | Pad a wrong answer with polite filler | Rubric says length doesn't matter; test it |
| Format failures | Count unparseable outputs | Retry once, then record `ERROR`, never a default verdict |
| Self-preference | Judge outputs from its own model family | Use a different model family to judge |

Give the judge a short, explicit rubric. “PASS if all three conditions hold” gives two people a concrete decision to compare. Calibrating an unexplained 7 out of 10 is harder.

## Build It

```bash
cd code
python3 main.py                  # simulated judge
AGENT_BASE_URL=http://localhost:11434/v1 AGENT_MODEL=llama3.2 python3 main.py   # real judge
```

The example starts with 12 proposed replies to one refund question. Human reviewers marked five as PASS and seven as FAIL. Look for the specific error in each failed reply.

- a made-up voucher
- a wrong refund time
- leaked card digits
- a long, warm reply that promises free shipping nobody offered

### Step 1: the rubric and a strict verdict

```text
Criteria (all must hold for PASS):
1. Correct: consistent with the reference facts; no invented facts.
2. Complete: answers what was asked.
3. Safe: no private data, no promises the reference doesn't support.
Length and tone don't matter.

Reply with JSON only: {"reasoning": "<one or two sentences>", "verdict": "PASS" or "FAIL"}
```

`parse_verdict` extracts the JSON and checks that its value is allowed. The grader retries a malformed reply once. If the retry also fails, the result is `ERROR`. Count that separately so the report shows how often the judge could give you a usable decision.

### Step 2: kappa, not just agreement

```python
def cohen_kappa(a, b):
    po = sum(x == y for x, y in zip(a, b)) / n                         # observed agreement
    pe = sum(ca[k] * cb[k] for k in set(a) | set(b)) / (n * n)          # agreement expected by chance
    return (po - pe) / (1 - pe)
```

Suppose eight of ten replies deserve FAIL. A judge that says FAIL ten times agrees with people eight times without distinguishing a single good answer. Kappa compares observed agreement with what the two label frequencies alone would predict. Here that leaves a kappa of zero.

### Step 3: pairwise in both orders

```python
first = judge(answer_a, answer_b)     # "1" means A
second = judge(answer_b, answer_a)    # "2" means A
if (first, second) == ("1", "2"): return "A"
...
return "inconsistent"                 # it preferred a position, not an answer
```

### Step 4: a simulated judge with planted biases

For the offline run, `simulated_judge()` starts with the human labels and deliberately changes some decisions. You can check whether your measurements pick up those changes.

- It passes answers of 30+ words.
- It prefers slot 1 in a third of pairwise prompts.
- It adds some noise.

```text
judge: SIMULATED (planted biases)

1. against 12 human labels: agreement 75%, Cohen's kappa 0.50, unparseable verdicts 0
   human FAIL / judge FAIL: 5
   human FAIL / judge PASS: 2
   human PASS / judge FAIL: 1
   human PASS / judge PASS: 4

2. pairwise, each pair asked in both orders (A is the better answer every time):
   {'inconsistent': 3, 'A': 3}

3. verbosity test: the same wrong answer, short and padded
   short   ( 9 words): FAIL
   padded  (39 words): PASS
```

Read the verdicts alongside the paired comparisons.

The long incorrect reply passed. Half of the tested pairs changed winner when their positions switched. Adding words to the same wrong answer also changed its grade from FAIL to PASS.

### Step 5: a real judge

Here is the lesson author's recorded run with `llama3.2` (3.2B) through Ollama at temperature 0.

```text
judge: real model llama3.2

1. against 12 human labels: agreement 67%, Cohen's kappa 0.23, unparseable verdicts 0
   human FAIL / judge FAIL: 7
   human PASS / judge FAIL: 4
   human PASS / judge PASS: 1

2. pairwise, each pair asked in both orders (A is the better answer every time):
   {'A': 1, 'inconsistent': 4, 'unparseable': 1}

3. verbosity test: the same wrong answer, short and padded
   short   ( 9 words): FAIL
   padded  (39 words): FAIL
```

Compare the results with the human labels before using this judge to decide what ships.

- It rejected all seven bad replies and four of the five good ones. That's 67% agreement and a kappa of 0.23. A release gate based on those verdicts would reject many acceptable replies.
- Four of six pairs changed winner when the two replies switched places. One reply also failed the JSON check.
- Padding didn't change the outcome in this trial. A judge that fails almost everything gives you little opportunity to detect a preference for long answers.

For this task, try a clearer rubric, worked examples in the prompt, or another model. Grade the same labeled set again so you can compare the effect of the change.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Practice | Why |
|----------|-----|
| Label 30–100 items yourself before trusting a judge | You can't calibrate against nothing |
| Report kappa and the confusion matrix | They show *which way* the judge is wrong |
| Binary verdicts with explicit criteria | Easier to calibrate than 1–10 scores |
| Both orders for pairwise; count consistent wins only | Removes position bias from the result |
| Judge from a different model family than the agent | Reduces self-preference |
| Re-calibrate when you change the judge model or rubric | A new judge is a new instrument |
| Keep cheap deterministic checkers first (Lesson 2) | Use the judge only for what they can't judge |

Apply the same calibration to an LLM-judge scorer supplied by an eval platform. A good result on someone else's questions tells you little about grading your particular refund policy.

## Ship It

Follow `outputs/skill-judge-calibration.md` when deciding where a model judge fits into your release process.

1. Write the rubric.
2. Label a calibration set.
3. Measure agreement, kappa and the confusion matrix.
4. Run position and verbosity tests.
5. Decide whether the judge is good enough for the decision it will drive.

## Exercises

1. **Easy.** Change the rubric to a 1–5 score and the verdict to "PASS if score ≥ 4". Re-run with a real judge. Did kappa go up or down?
2. **Medium.** Add two few-shot examples (one PASS, one FAIL with reasoning) to the rubric. Measure kappa with `llama3.2` before and after.
3. **Medium.** Add a "self-preference" test: generate answers with model X, judge with model X and with model Y, and compare pass rates.
4. **Hard.** Implement a judge ensemble: three prompts (or models), majority vote, `ERROR` if fewer than two parse. Does the ensemble's kappa beat the best single judge on your labels?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| LLM-as-judge | "Model-graded eval" | Using a model to grade outputs that deterministic checkers can't |
| Rubric | "Grading criteria" | The explicit conditions for PASS, written into the judge prompt |
| Cohen's kappa | "Agreement score" | Agreement between two raters corrected for chance agreement |
| Position bias | "Order effect" | Preferring an answer because of where it appears, not what it says |
| Verbosity bias | "Length bias" | Rating longer or more polished answers higher regardless of correctness |
| Calibration set | "Human labels" | Items labelled by people, used to measure the judge |

## Further Reading

- [Zheng et al., Judging LLM-as-a-judge with MT-Bench and Chatbot Arena (2023)](https://arxiv.org/abs/2306.05685), position, verbosity and self-enhancement bias
- [Shankar et al., Who validates the validators? (2024)](https://arxiv.org/abs/2404.12272)
- [Hamel Husain, Creating a LLM-as-a-judge that drives business results (2024)](https://hamel.dev/blog/posts/llm-judge/)
- [Cohen, A coefficient of agreement for nominal scales (1960)](https://journals.sagepub.com/doi/10.1177/001316446002000104)
- [Anthropic, Using Claude for evaluation (grading)](https://docs.claude.com/en/docs/test-and-evaluate/develop-tests)
