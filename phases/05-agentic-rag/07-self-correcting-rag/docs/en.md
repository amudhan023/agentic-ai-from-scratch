# Self-Correcting RAG

> Check each claim against its cited passage, give the writer specific feedback, and return a partial answer when a revision still lacks support.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 5 · Lessons 1 and 6; Phase 3 · Lesson 3
**Time:** ~55 minutes

## Learning Objectives

- Implement answer checks in code: citations must point to retrieved chunks, numbers must appear in the cited chunk, and most of a sentence's content words must too.
- Build a draft → check → revise loop with a revision cap, passing specific failures back as feedback.
- Degrade safely: return only the verified sentences and say what was left out.
- Recognise checker false positives, and why a checker needs its own tests.

## The Problem

Suppose a reply cites the right refund policy but changes the number of days. The reader had the right document in front of it. How can you catch that mistake before the reply reaches the customer? Consider three cases.

1. "Refunds take **3** business days", when the chunk says 5.
2. "It is free for loyalty members [shipping#3]", citing a chunk that was never retrieved.
3. "Loyalty members get it at a discount [shipping#2]", citing a real chunk that says nothing about loyalty members.

Each case leaves something you can check against the retrieved text. Start with inexpensive checks for an unknown citation, a changed number or words that the cited passage doesn't contain.

## The Concept

### Draft, check, revise

| Step | Who | What |
|------|-----|------|
| Draft | Model | Answers from the retrieved chunks, citing an id after every sentence |
| Check | Code | Tests each sentence against the chunk(s) it cites |
| Revise | Model | Gets the same prompt plus the list of failing sentences and why they failed |
| Stop | Code | All sentences pass, or the revision cap is reached |
| Degrade | Code | Keeps only verified sentences; tells the user something was left out |

Self-RAG (Asai et al., 2023) trains a model to produce reflection tokens that grade retrieval and generation. This example borrows the idea of checking a draft but implements a few explicit rules in code. Each rule is easy to test, and each catches only a limited class of mistakes.

### The checks, in order

| Check | Catches | Cost |
|-------|---------|------|
| Sentence makes a claim but has no citation | Unsupported statements | Free |
| Cited id wasn't retrieved in this run | Invented sources | Free |
| A number in the sentence isn't in the cited chunk | Changed figures: days, prices, limits | Free |
| Under 60% of the sentence's content words are in the cited chunk | Claims the source doesn't make | Free |
| (Optional) a model judges "does this chunk support this sentence?" | Paraphrases the word check misses | One call per sentence |

Check figures separately from word overlap. Two sentences can share almost every word and still disagree about a price or a deadline. Normalizing “five” and “5” is a formatting decision. Replacing 3 with 5 changes the claim.

### When to give up

Feedback lets a writer correct a claim, but another draft may repeat the error or introduce a new one. A passing word-overlap check also can't prove that a sentence follows from a source.

Allow two revisions. If the last draft still fails a check, return the sentences that pass and tell the reader why part of the answer is missing.

## Build It

```bash
cd code
python3 main.py
```

```text
Q: How long do refunds take, and where does the money go?
  attempt 1: Refunds take 3 business days [refunds#2]. The money goes to the original payment method [refunds#2].
    x numbers ['3'] are not in ['refunds#2']: 'Refunds take 3 business days [refunds#2].'
  attempt 2: Refunds are paid within 5 business days [refunds#2]. The money goes to the original payment method [refunds#2].
  -> verified: Refunds are paid within 5 business days [refunds#2]. The money goes to the original payment method [refunds#2].

Q: How much is express delivery?
  attempt 1: Express delivery costs 9 euros [shipping#1]. It is free for loyalty members [shipping#3].
    x cites ['shipping#3'] which was not retrieved: 'It is free for loyalty members [shipping#3].'
  attempt 2: Express delivery costs 9 euros [shipping#1]. Loyalty members get it at a discount [shipping#2].
    x only 0% of its words are in ['shipping#2']: 'Loyalty members get it at a discount [shipping#2].'
  attempt 3: Express delivery costs 9 euros [shipping#1]. Loyalty members get it at a discount [shipping#2].
    x only 0% of its words are in ['shipping#2']: 'Loyalty members get it at a discount [shipping#2].'
  -> partly verified: Express delivery costs 9 euros [shipping#1]. (I couldn't verify the rest of my answer against the handbook, so I left it out.)

Q: Is a dropped kettle covered?
  attempt 1: No. Damage from dropping the appliance is not covered by the two-year warranty [warranty#1].
  -> verified: No. Damage from dropping the appliance is not covered by the two-year warranty [warranty#1].
```

Read `DRAFTS` as fixtures. Someone wrote the drafts and their revisions to exercise the checks. When you run with a live model, the same checking code receives the model's actual output.

What happened in each case:

- **Refunds.** The number check caught "3". The revision fixed it.
- **Express.** This one went wrong three times:
  1. The invented citation was caught.
  2. The revision invented a different unsupported claim, this time with a real citation. The word check caught it.
  3. The third attempt repeated the same claim.

  After two revisions, the user gets the one verified sentence and a note.
- **Kettle.** Verified on the first attempt. This case has a history. In the first version of this checker, the bare "No." failed as "no citation". That cost two pointless revisions and then deleted the actual answer to the question. Sentences with no content words make no claim, so they are now skipped. A checker is code with bugs like any other. A strict checker that rejects good answers is as costly as a loose one.

### Step 1: `check()`

It splits the answer into sentences and runs the checks in order. It stops at the first failure for each sentence, so every problem message names one specific reason.

Before comparing words or numbers, the checker removes the citation. The 2 in `refunds#2` identifies a chunk and provides no evidence about a refund amount.

### Step 2: `answer_with_checks()`

`answer_with_checks()` passes the checker’s reasons to the writer as `feedback`. With `max_revisions=2`, the first draft and two retries give it three chances. At the limit, `strip_unsupported()` checks individual sentences to decide what to keep.

### Step 3: Run it with a real model

```bash
export AGENT_BASE_URL=http://localhost:11434/v1
export AGENT_MODEL=llama3.2
python3 main.py --live
```

`live()` sends the context with ids and the instruction to cite every sentence. On revisions, it also sends the exact problems. Watch for three things:

1. **Does it follow the citation format at all?** If not, everything fails as "no citation". That is a prompt problem, not a grounding problem.
2. **Do revisions fix problems, or just reword them?**
3. **False positives.** These are sentences that are true and supported but use different words from the chunk.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are nine tests:

- a supported sentence
- a changed number
- a non-retrieved citation
- uncited claims versus a bare "Yes."
- unsupported words
- citation ids not counted as numbers
- stripping
- the outcome of each case
- feedback reaching the generator

## Use It

| Tool | Answer checking |
|------|-----------------|
| Self-RAG | A model trained to critique its own retrieval and output with reflection tokens |
| RAGAS, TruLens | Faithfulness and groundedness metrics, usually with a model as judge |
| LangGraph | Self-RAG and adaptive-RAG tutorials with grading nodes and retry edges |
| Anthropic Citations, OpenAI file search annotations | The model returns which passages support which parts of the answer, so checking is easier |

## Ship It

`outputs/skill-grounded-answers.md` is a skill that adds a verification loop to a RAG answer step. It covers:

- the citation format
- the four code checks
- feedback-driven revision with a cap
- partial answers with a note
- a test set that includes true answers the checker must not reject

## Exercises

1. **Easy.** Change `min_overlap` to 0.4 and to 0.8. Which sentences change verdict? Find the value where the first true sentence fails.
2. **Medium.** Make numbers match across forms: "five" = "5", "1,500" = "1500", "two-year" contains 2. Add tests for each.
3. **Medium.** Add a model-as-judge check that only runs on sentences that pass the code checks but have support below 80%. How many judge calls does that save, compared with judging every sentence?
4. **Hard.** Run `--live` on 20 questions. Hand-label each final sentence as supported or not. Compute the checker's precision and recall at catching unsupported sentences. Which check misses most?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Groundedness | "Faithfulness" | Every claim in the answer is supported by the retrieved text it cites |
| Hallucinated citation | "Fake source" | A citation to a chunk that wasn't retrieved, or doesn't say what is claimed |
| Revision loop | "Self-correction" | Sending specific failures back to the model for another attempt, with a cap |
| Graceful degradation | "Partial answer" | Returning only the verified part, and saying that something was left out |
| Checker false positive | "Too strict" | A true, supported sentence that the checker rejects |

## Further Reading

- [Asai et al., Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection (2023)](https://arxiv.org/abs/2310.11511)
- [Es et al., RAGAS: Automated Evaluation of Retrieval Augmented Generation (2023)](https://arxiv.org/abs/2309.15217)
- [Gao et al., Enabling Large Language Models to Generate Text with Citations (ALCE, 2023)](https://arxiv.org/abs/2305.14627)
- [Anthropic, Citations](https://docs.anthropic.com/en/docs/build-with-claude/citations)
