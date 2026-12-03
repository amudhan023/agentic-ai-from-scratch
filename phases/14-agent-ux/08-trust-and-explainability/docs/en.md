# Trust and Explainability

> Help people check an answer by showing the sentence behind each claim, measuring how often similar answers are right and recording the steps the agent took.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 5 · Naive RAG and where it breaks; Phase 11 · LLM-as-judge, carefully; 14.02 · Showing the work: step views
**Time:** ~35 minutes

## Learning Objectives

- Attach a source to every claim, and verify each claim against the **single sentence** that should support it, before showing it.
- Measure whether an agent's stated confidence means anything (a reliability table and expected calibration error), and correct it with histogram binning on held-out data.
- Turn calibrated confidence into words, and abstain (hand over to a person) below a threshold.
- Explain the answer from the run's trace: the steps it actually took, not a story written afterwards.

## The Problem

Suppose a support agent tells a customer that unused items qualify for a full refund within 30 days. It cites the returns policy and reports 95% confidence.

Open the policy and you’ll find two deadlines. Damaged items get 30 days. Unused items get 14. The citation points to the right document, yet the advice could still cost the customer a refund.

Give the reader three ways to inspect advice like this.

- **A citation is only useful if the source says the claim.**
- **"95% sure" is only useful if answers marked 95% are right about 95% of the time.**
- **An explanation is only useful if it describes what the agent actually did.**

## The Concept

### Three checkable signals

| Signal | Honest when | Here |
|--------|-------------|------|
| Citation | The cited passage supports the claim | Sentence-level check: key-word overlap with one sentence, and every number in the claim present in that sentence |
| Confidence | Stated confidence matches observed accuracy | Reliability table, ECE, histogram-binning calibration |
| Explanation | It comes from the trace, not from the model narrating afterwards | "How I got this" built from recorded steps |

### Why sentence-level

The first verifier pooled words from the entire policy passage. Here’s how that let the agent attach the wrong deadline to unused items.

1. The claim was "Unused items … 30 days".
2. "unused" and "returned" are in one sentence of the policy.
3. "30" is in the *next* sentence.
4. Every piece was in the source, so the claim passed. But the claim wasn't in the source.

Choose one sentence as evidence for this claim. The sentence about unused goods supports 14 days, so it fails the check for 30.

The example uses word overlap and matching numbers. That’s inexpensive, but matching words can still have a different meaning in context. A production verifier might also use natural language inference (NLI) or an LLM judge (Phase 11). Keep an explicit check for quantities that must agree.

### Calibration

If you take a group of answers scored around 90%, roughly nine in ten should be right. Calibration measures how closely confidence scores line up with those observed results.

| Term | Meaning |
|------|---------|
| Reliability table | For each band of stated confidence: how often the answers were actually right |
| ECE | Expected calibration error: the average gap between stated confidence and accuracy, weighted by how many answers fall in each band |
| Histogram binning | Replace each band's stated confidence with the accuracy observed in it on held-out data |

Use one sample to fit the mapping and a separate, held-out sample to measure its error. Reusing the fitting sample would hide how well the mapping transfers.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: verify each claim

Start with one claim and its cited passage. Pick a candidate sentence before looking for numbers, so a number from an unrelated policy rule can’t supply the evidence.

```python
best = max(re.split(r"(?<=[.!?])\s+", passage), key=lambda s: len(words(claim) & words(s)))
overlap = len(words(claim) & words(best)) / len(words(claim))
if overlap < 0.5:                       return "unsupported"
if numbers(claim) - numbers(best):      return "contradicted"
return "supported"
```

1. Split the passage into sentences. Pick the one that shares the most words with the claim.
2. If less than half of the claim's words appear there, the claim is **unsupported**.
3. If the claim has a number that the sentence lacks, it is **contradicted**.
4. Otherwise it is **supported**.

### Step 2: calibrate

Group the scored answers by confidence and calculate the fraction correct in each group. That observed fraction becomes the estimate for a new answer in the same band.

```python
table = fit_binning(train)              # band -> observed accuracy, from answers we've graded
p = calibrate(stated, table)            # what "95%" has actually meant
```

Here a fixed random seed makes the overconfident agent reproducible. For a deployed agent, collect grades on real answers using human review, known answers or a judge you’ve evaluated (Phase 11).

### Step 3: the card

Once you’ve checked the evidence and adjusted the score, decide what the customer sees. In this example the answer card does four things.

1. Shows only supported claims, each with its source.
2. Phrases the calibrated confidence in words ("very likely", "likely", "uncertain").
3. Abstains below 60%.
4. Lists the steps from the trace.

### Output

```text
PART 1: verifying citations

  supported    Damaged items can be returned within 30 days.  [policy#returns]  (100% key-word overlap with one sentence, numbers match)
  contradicted Unused items can be returned within 30 days for a full refund.  [policy#returns]  (30 not in the matching sentence: "Customers may return unused items within 14 days of delivery")
  supported    Your kettle was delivered on 18 November and marked damaged.  [order#1042]  (100% key-word overlap with one sentence, numbers match)
  unsupported  Express shipping is free for loyalty members.  [policy#shipping]  (only 40% of the claim's key words appear in any sentence of policy#shipping)
  unsupported  Refunds reach your card in 2 days.  [None]  (no citation)

PART 2: is the agent's stated confidence believable? (simulated answers)

  stated        n avg stated actually right
  0.00-0.65    72        60%            24%
  0.65-0.75    87        70%            39%
  0.75-0.85    89        80%            63%
  0.85-0.93    86        90%            78%
  0.93-0.97    89        95%            83%
  0.97-1.00    77        99%            94%

  expected calibration error on held-out answers: stated 0.187 -> calibrated 0.054
  mapping learned on the first 500: 0.00+ -> 38%, 0.65+ -> 50%, 0.75+ -> 66%, 0.85+ -> 67%, 0.93+ -> 89%, 0.97+ -> 85%

PART 3: the answer card

Q: Can I still return my broken kettle?
A (very likely, ~89% by past accuracy at this stated confidence):
  Damaged items can be returned within 30 days. [1]
  Your kettle was delivered on 18 November and marked damaged. [2]
  Sources: [1] policy#returns  [2] order#1042
  Not shown (failed verification): "Unused items can be returned within 30 days for a full refund." (contradicted: ...)
  How I got this: read order 1042 (delivered 18 Nov, damaged) → searched the returns policy → matched 'damaged' rule (30 days)

Q: Will my refund arrive before Friday?
I'm not confident enough to answer this (estimated 50% chance of being right). I've passed it to a person.
```

Compare each claim with the single policy sentence selected for it.

1. **Two claims are supported.** Each matched one sentence, with all numbers present.
2. **The "unused items, 30 days" claim is contradicted.** The matching sentence says 14 days.
3. **The loyalty-shipping claim is unsupported.** Only 40% of its key words appear in the best-matching sentence.
4. **The last claim is unsupported.** It had no citation at all.

Read across each band to compare the stated score with the fraction of answers that were right.

1. **The agent is overconfident in every band.** When it said 95%, it was right 83% of the time. When it said 70%, it was right 39% of the time.
2. **Calibration cut the error from 0.187 to 0.054** on held-out answers.
3. **The mapping is what makes the words honest.** A stated 0.93+ now means about 89%.

Finally, look at what the customer gets after both checks.

1. **The contradicted claim never reaches the user.** The "Not shown" line is there for reviewers and logs. In a product, it belongs in the step view (14.02), not in the answer.
2. **"How I got this" comes from the trace.** It lists the three steps the agent took, in order.
3. **The second question abstains.** Its only claim had no source, and "70% sure" has historically meant about 50%. The agent hands it to a person.

Look closely at the two highest confidence bands. The observed accuracy doesn’t rise with every increase in the stated score.

- 0.97+ maps to 85%, below 0.93+'s 89%.
- 0.85+ (67%) is barely above 0.75+ (66%).

With about 80 answers per band, a few grades can shift a percentage noticeably. More grades reduce that sampling noise. Isotonic regression, which you can try in exercise 2, fits a mapping whose values never decrease.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Concern | Here | Production |
|---------|------|------------|
| Citations | Claims with source ids | Citation features in model APIs; RAG pipelines that return passages with ids (Phase 5) |
| Claim checking | Sentence-level lexical + numbers | NLI models, LLM judges, RAG faithfulness metrics (RAGAS, TruLens) |
| Calibration | Histogram binning | Isotonic regression, Platt scaling; confidence from self-consistency (agreement across samples) |
| Abstention | A threshold | Selective prediction: answer only above a confidence that meets a target accuracy |
| Explanations | From the trace | Step views (14.02) and audit logs (Phase 12) |

## Ship It

Use `outputs/skill-trustworthy-answers.md` to decide what counts as support for a claim, how to grade held-out answers and when to hand the question to a person. The trace can then explain how the agent reached the displayed result.

## Exercises

1. **Easy.** Show the supporting sentence on hover for each citation, and highlight the words that matched.
2. **Medium.** Replace histogram binning with isotonic regression (pool adjacent violators) and compare ECE on the held-out half. Is the mapping monotonic now?
3. **Medium.** Choose the abstain threshold from a target: "answers we show must be right at least 85% of the time". What share of questions does the agent then answer?
4. **Hard.** Replace the lexical checker with an LLM judge that returns supported, contradicted or unsupported for (claim, sentence) pairs. Measure its agreement with your own labels on 50 pairs before trusting it, and keep the numeric check in front of it.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Grounded claim | "Cited" | A claim supported by a specific passage the user can open |
| Contradicted claim | "Hallucinated detail" | A claim whose cited passage says something different, often a number |
| Calibration | "Confidence that means something" | Stated confidence matching observed accuracy |
| ECE | "Calibration error" | The weighted average gap between confidence and accuracy across bands |
| Abstention | "I don't know" | Declining to answer below a confidence threshold, and handing over |

## Further Reading

- [Guo et al., On calibration of modern neural networks (2017)](https://arxiv.org/abs/1706.04599)
- [Kadavath et al., Language models (mostly) know what they know (2022)](https://arxiv.org/abs/2207.05221)
- [Anthropic, Citations](https://docs.anthropic.com/en/docs/build-with-claude/citations)
- [Google PAIR, People + AI Guidebook: Explainability and trust](https://pair.withgoogle.com/chapter/explainability-trust/)
- [RAGAS, Faithfulness](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/faithfulness/)
