# Trust and Explainability

> Trust isn't a tone of voice. It's three things a user can check: where each claim came from, how often answers like this one turn out right, and what the agent actually did to get there.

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

An agent answers: "Unused items can be returned within 30 days for a full refund [policy#returns]."

It cites a real source. It says it's 95% sure. Both the citation and the number look trustworthy. The claim is still wrong: the policy gives 30 days only for *damaged* items, and 14 for unused ones.

Users can't check everything, so they rely on signals: citations, confidence and explanations. Each signal is only worth something if it's honest.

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

The first version of the verifier compared a claim with the whole passage. That let a wrong claim through:

1. The claim was "Unused items … 30 days".
2. "unused" and "returned" are in one sentence of the policy.
3. "30" is in the *next* sentence.
4. Every piece was in the source, so the claim passed. But the claim wasn't in the source.

Checking against the best-matching *single sentence* catches it.

The checker here is lexical: it compares words and numbers. That's a cheap stand-in. Production systems use an entailment (NLI) model or an LLM judge (Phase 11) for the semantic part. Keep a strict numeric check like this one in front of it, because numbers are where wrong claims do the most damage.

### Calibration

Calibration asks: when the agent says 90%, is it right 90% of the time?

| Term | Meaning |
|------|---------|
| Reliability table | For each band of stated confidence: how often the answers were actually right |
| ECE | Expected calibration error: the average gap between stated confidence and accuracy, weighted by how many answers fall in each band |
| Histogram binning | Replace each band's stated confidence with the accuracy observed in it on held-out data |

Calibrate on one set of answers and measure on another. Otherwise you're grading your own homework.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: verify each claim

Why: a citation is a promise. This step checks it, one claim at a time, before the user sees it.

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

Why: stated confidence is not a probability until it has been checked against real outcomes.

```python
table = fit_binning(train)              # band -> observed accuracy, from answers we've graded
p = calibrate(stated, table)            # what "95%" has actually meant
```

The answers are simulated (seeded) for an overconfident agent. On a real system you'd grade a sample of real answers: by people, against ground truth, or with a careful judge (Phase 11).

### Step 3: the card

Why: this is where the signals reach the user. The card:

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

How to read Part 1:

1. **Two claims are supported.** Each matched one sentence, with all numbers present.
2. **The "unused items, 30 days" claim is contradicted.** The matching sentence says 14 days.
3. **The loyalty-shipping claim is unsupported.** Only 40% of its key words appear anywhere in the source.
4. **The last claim is unsupported.** It had no citation at all.

How to read Part 2:

1. **The agent is overconfident in every band.** When it said 95%, it was right 83% of the time. When it said 70%, it was right 39% of the time.
2. **Calibration cut the error from 0.187 to 0.054** on held-out answers.
3. **The mapping is what makes the words honest.** A stated 0.93+ now means about 89%.

How to read Part 3:

1. **The contradicted claim never reaches the user.** The "Not shown" line is there for reviewers and logs. In a product, it belongs in the step view (14.02), not in the answer.
2. **"How I got this" comes from the trace.** It lists the three steps the agent took, in order.
3. **The second question abstains.** Its only claim had no source, and "70% sure" has historically meant about 50%. The agent hands it to a person.

One more thing to notice. The calibration mapping isn't monotonic:

- 0.97+ maps to 85%, below 0.93+'s 89%.
- 0.85+ (67%) is barely above 0.75+ (66%).

That's what about 80 answers per band does. Isotonic regression enforces monotonicity (exercise 2). More graded answers also shrink the noise.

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

`outputs/skill-trustworthy-answers.md` is a skill for making an agent's answers checkable: citation and verification rules, a calibration plan with held-out grading, confidence wording, abstention thresholds, and trace-based explanations.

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
