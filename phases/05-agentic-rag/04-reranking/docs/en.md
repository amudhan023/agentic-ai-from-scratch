# Reranking

> Start with a shortlist of passages, then score each passage alongside the question to decide which one the reader should see first.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 5 · Lessons 1 and 3
**Time:** ~40 minutes

## Learning Objectives

- Explain two-stage retrieval: a fast first stage for recall, a slower pair-wise reranker for precision.
- Implement a reranker that scores (query, chunk) pairs together, offline and with a model as a relevance grader.
- Measure precision at 1, the recall ceiling of the first stage, and the number of reranker calls for different candidate pool sizes.
- Choose the candidate pool size from measurements, knowing that a larger pool raises the ceiling and also adds distractors.

## The Problem

Suppose you need to find a warranty policy for a kettle. A vector retriever can precompute a vector for every policy and compare them all with a single query vector. That's efficient, but two policies can look very similar in this representation.

Look at “Claims for a faulty toaster need the order number” next to “To make a warranty claim, send the order number and a photo of the fault”. The first passage sounds relevant, but its product is different. A shared phrase such as “order number” isn't enough to choose the answer.

When several products use similar wording, finding the right policy somewhere in the first ten results may be easy. Putting it first is a separate job. That's the passage the reader in Lesson 1 is likely to use.

## The Concept

### Two stages

| Stage | Reads | Speed | Job |
|-------|-------|-------|-----|
| **Retrieve** (bi-encoder, BM25, hybrid) | Query and chunks separately, compared as vectors | Milliseconds over millions | Get the right chunk *somewhere* in the top N (recall) |
| **Rerank** (cross-encoder, LLM grader) | Each (query, chunk) pair together | One model call per pair | Put the right chunk *first* (precision) |

Two kinds of models can score a question and passage together.

- A **cross-encoder** is a model that takes the query and the passage in one input and outputs a relevance score. Because it sees both at once, it can use word order, negation, and which words actually answer the question.
- An **LLM grader** does the same with a prompt ("score 0–10").

Each candidate needs its own score. A service may batch several pairs in one request, but increasing the pool still increases the work.

### The recall ceiling

Check the shortlist before you tune the reranker. For these single-answer queries, the fraction with a correct top result can never exceed the fraction whose shortlist contained the answer in the first place.

### The pool size trade-off

| Pool N | Recall ceiling | Reranker calls | Distractors in the pool |
|--------|----------------|----------------|-------------------------|
| Small | Lower | Few | Few |
| Large | Higher | Many | Many |

A larger pool may finally include the passage you need. It may also add a near-duplicate that scores higher. Measure both effects over the same queries.

## Build It

```bash
cd code
python3 main.py
```

```text
setting                    precision@1  right chunk in candidates  reranker calls
stage 1 only                       4/8                          -               0
rerank top 3                       6/8                        7/8              24
rerank top 8                       5/8                        8/8              64
rerank all                         5/8                        8/8             320

'what do I need for a claim on a faulty kettle'  (answer: w3)
  stage 1 order: d3d, d2d, d1d, d4d, d0d, d5d, w3, r1
  reranked:      d3d (6.27), d2d (6.27), d1d (6.27), d4d (6.27), d0d (6.27), d5d (6.21), w3 (1.5), r1 (0.0)
```

The setup is sixteen policy chunks plus 24 near-duplicates about other products, and eight questions. Stage 1 is a character 3-gram embedder. The offline reranker, `pair_score()`, is a careful lexical scorer. It reads the pair and scores three things: coverage of the query's words, exact two-word phrases in order, and how close the matches are.

What the table shows:

- **Reranking the top 3** lifts precision from 4/8 to 6/8, at 24 calls.
- **The recall ceiling.** For the faulty-kettle question, the right chunk `w3` is 7th in stage 1. Reranking the top 3 can't reach it, so the ceiling is 7/8.
- **More candidates, more mistakes.** With 8 candidates, `w3` is in the pool. But the offline reranker still prefers six "Claims for a faulty <product> need the order number" chunks. They match "claim, faulty, need" word for word, while `w3` says "make a warranty claim" and "fault". Precision drops to 5/8. Reranking everything costs 320 calls and gets no better.

Read the last row alongside the kettle example. A score based on matching words can favor a passage about the wrong appliance. In Step 4 you'll see whether a model distinguishes the products.

### Step 1: `stage1()`

`VECS` holds the chunk vectors. On each search, `stage1()` embeds the question, compares it with those vectors using cosine similarity and returns the first `n` candidates.

### Step 2: `pair_score()`

It stems both texts lightly, then combines `0.6 × coverage + 0.3 × phrase + 0.1 × proximity`, scaled to 0–10.

All three signals depend on the words in this particular pair. The tests isolate the signals so you can see which one changes a score.

### Step 3: `rerank()` and `evaluate()`

- `rerank()` sorts candidates by the scorer. It never adds or removes any (a test checks this).
- `evaluate(n)` reports three numbers: precision at 1, whether the right chunk was in the candidates (the ceiling), and reranker calls.

### Step 4: A model as the reranker

```bash
export AGENT_BASE_URL=http://localhost:11434/v1
export AGENT_MODEL=llama3.2
python3 main.py --live
```

`llm_scorer()` asks for a single integer from 0 to 10 and treats unparseable replies as 0. Look for three things:

1. The faulty-kettle question. Does the model score `w3` above the toaster chunks?
2. "Rerank top 8" against "rerank top 3". With a better reranker, does the larger pool finally pay off?
3. The cost column. 64 calls per eight questions means eight model calls for every question your users ask.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are seven tests:

- stage 1 returns distinct candidates
- stemming
- each part of the pair score
- reranking only reorders
- the scoreboard
- the recall ceiling
- near-duplicates fooling the offline reranker

## Use It

| Tool | Reranking |
|------|-----------|
| Cohere Rerank, Voyage rerank, Jina reranker | Hosted cross-encoder reranking APIs |
| sentence-transformers `CrossEncoder` | Run open cross-encoders (e.g. MS MARCO MiniLM, BGE reranker) locally |
| LangChain | `ContextualCompressionRetriever` with a cross-encoder or LLM reranker |
| LlamaIndex | Node postprocessors: `SentenceTransformerRerank`, `LLMRerank` |

If you already have a shortlist, a dedicated cross-encoder can usually score its pairs more cheaply than a general LLM. A prompted LLM lets you experiment with the grading instructions.

## Ship It

`outputs/skill-reranking.md` is a skill that adds a reranking stage. It tells you to:

1. Choose a reranker.
2. Measure the recall ceiling and precision at several pool sizes.
3. Set the pool size and a minimum score.
4. Budget the extra calls.

## Exercises

1. **Easy.** Print stage 1's rank of the right chunk for all eight questions. What pool size gives a recall ceiling of 8/8?
2. **Medium.** Make `pair_score()` give a bonus when nouns in the query (kettle, toaster) appear in the chunk, and a penalty when a different product noun does. Does "rerank top 8" beat "rerank top 3" now?
3. **Medium.** Add a minimum reranker score: if the best candidate scores under 3, return "no relevant chunk". Which questions does that affect? Connect this to Lesson 1's "not in the corpus" failure.
4. **Hard.** Implement listwise reranking with a model: send all eight candidates in one prompt and ask for the ids in order. Compare quality, calls and tokens with pointwise grading.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Reranker | "Second pass" | A scorer that reorders first-stage candidates by reading each query–chunk pair |
| Bi-encoder | "Embedding search" | Encodes query and chunk separately into vectors; fast, can't compare them word by word |
| Cross-encoder | "Reranking model" | Encodes the query and chunk together and outputs one relevance score |
| Recall ceiling | "It wasn't in the results" | The best precision any reranker can reach: whether the answer was in the candidate pool |
| Candidate pool | "Top-N" | The first-stage results passed to the reranker |

## Further Reading

- [Nogueira and Cho, Passage Re-ranking with BERT (2019)](https://arxiv.org/abs/1901.04085)
- [Sun et al., Is ChatGPT Good at Search? Investigating Large Language Models as Re-Ranking Agents (2023)](https://arxiv.org/abs/2304.09542)
- [sentence-transformers, Cross-Encoders](https://www.sbert.net/examples/applications/cross-encoder/README.html)
- [Pinecone, Rerankers and Two-Stage Retrieval](https://www.pinecone.io/learn/series/rag/rerankers/)
