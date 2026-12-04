# Evaluating Retrieval Quality

> Give each retriever the same labelled questions and check both what it finds and how high it ranks the answer.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 5 · Lessons 1–4
**Time:** ~45 minutes

## Learning Objectives

- Build a labelled query set with graded relevance judgements (qrels), split by query kind.
- Implement hit@1, recall@k, precision@k, MRR and nDCG@k, and say what each one rewards.
- Compare retrievers overall and per query kind, and read the per-kind breakdown before the average.
- Use a paired bootstrap to tell whether a difference is real or within the noise of a small test set.

## The Problem

You've changed the chunk size and your favorite test question now finds the right paragraph. Did the change also help people who ask about a product by code? A handful of examples chosen to illustrate a technique can't answer that.

Keep a set of questions, label which documents each one needs and score the old and new rankings side by side. That makes a change in quality visible even if it affects only one kind of question.

You can score a list of document IDs without asking a model to write an answer. That makes a retrieval check cheap enough to repeat whenever the index or search code changes.

## The Concept

### Qrels: what "relevant" means for each query

A set of query relevance judgements, often called **qrels**, records which documents are useful for each question and how useful they are.

| Query | Kind | Relevance |
|-------|------|-----------|
| how many days of annual leave | keyword | leave: 2, sick: 1, parental: 1 |
| time off when my baby is born | paraphrase | parental: 2, leave: 1 |
| WireGuard port | keyword | vpn: 2 |

A 2 marks a document that answers the question. A 1 marks useful supporting context. A metric that uses both grades can reward a search for putting the actual answer first.

Record the kind of question as well. A gain on exact keywords can hide a loss on paraphrases when you look only at the overall mean.

### The metrics

| Metric | Question it answers | Rewards |
|--------|---------------------|---------|
| **hit@1** | Is the top result an answer? | What a naive reader uses (Lesson 1) |
| **recall@k** | What fraction of the relevant documents are in the top k? | Getting everything the reader might need |
| **precision@k** | What fraction of the top k is relevant? | Clean context; capped when a query has fewer than k relevant docs |
| **MRR** | 1 / rank of the first answer | Answers near the top |
| **nDCG@k** | Graded gain, discounted by position, normalised by the best possible | Answers first, related docs next, everything in order |

Read nDCG alongside recall. Normalized discounted cumulative gain (nDCG) rewards highly relevant documents near the start of the list. Recall tells you what fraction of the relevant documents reached the reader at all.

### Is the difference real?

A single query carries a lot of weight in a set of 16. A **paired bootstrap** estimates how much the observed gap could vary if a different mix of these queries had been sampled.

1. Resample the queries with replacement, 2,000 times.
2. Each time, recompute the mean difference between the two retrievers.
3. Take the middle 95% of those differences as an interval.

If the interval contains 0, this test set can't tell the two retrievers apart.

Give both systems the same resampled queries each time. If a particularly hard question appears twice, both systems face it twice. Their difference then reflects how they rank those same queries.

## Build It

```bash
cd code
python3 main.py
```

```text
retriever  queries           hit@1     recall@3  precision@3          mrr       ndcg@3
bm25       all               0.688        0.750        0.375        0.719        0.725
bm25       keyword           1.000        0.938        0.542        1.000        0.974
bm25       paraphrase        0.375        0.562        0.208        0.438        0.476
vectors    all               0.625        0.698        0.333        0.730        0.685
vectors    keyword           1.000        0.896        0.500        1.000        0.963
vectors    paraphrase        0.250        0.500        0.167        0.460        0.408
hybrid     all               0.688        0.812        0.396        0.777        0.766
hybrid     keyword           1.000        0.938        0.542        1.000        0.978
hybrid     paraphrase        0.375        0.688        0.250        0.553        0.554

paired bootstrap on nDCG@3 (16 queries, 2000 resamples):
  hybrid - bm25: +0.042  95% interval [+0.000, +0.123]  -> can't tell apart
  hybrid - vectors: +0.081  95% interval [+0.011, +0.173]  -> real difference
  vectors - bm25: -0.039  95% interval [-0.158, +0.081]  -> can't tell apart
```

The setup is 16 documents and 16 labelled queries (eight keyword, eight paraphrase). There are three retrievers:

- BM25 (Lesson 3)
- character-3-gram vectors (offline; `--live` swaps in a real embedder)
- their RRF hybrid

What the numbers show:

- **The averages hide the story.** Every retriever is near perfect on keyword queries and weak on paraphrases. All the differences between them live in the paraphrase rows. If your users mostly paraphrase, the "all" row overstates every retriever.
- **Hybrid wins on the averages** (nDCG 0.766, against 0.725 and 0.685). Most of that comes from raising paraphrase recall@3 from 0.56 to 0.69.
- **Only one difference is distinguishable.** Hybrid versus vectors has an interval that excludes 0. Hybrid versus BM25 is +0.042, with an interval reaching down to 0. Sixteen queries aren't enough to claim it. That is not a reason to reject hybrid search. It is a reason to label more queries before you cite a number.
- **precision@3 looks low everywhere.** Most queries have only one or two relevant documents. A perfect retriever scores at most 0.33 on a query with one relevant document, and 0.67 on a query with two. Compare precision between systems. Never compare it against 1.0.

### Step 1: The qrels

`QRELS` is the test set: each query, its kind, and a dict of relevant documents with grades. Everything else in the lesson is scored against it.

Choosing the labels takes judgement. For example, a page on ordinary leave might give useful context for a parental-leave question while only the parental-leave page actually answers it.

### Step 2: `metrics()`

One ranking and one set of labels go in. Five numbers come out. The tests pin each one:

- A perfect ranking scores 1 on everything except precision.
- An answer at rank 2 gives MRR 0.5.
- Swapping a related document above the answer lowers nDCG.
- MRR ignores related-but-not-answering documents.

### Step 3: `evaluate()`

It runs a retriever on every query (optionally only one kind) and averages the scores. It also returns the per-query nDCG list, which the bootstrap needs.

### Step 4: `paired_bootstrap()`

`paired_bootstrap()` samples query indices with replacement 2,000 times. A fixed seed makes the run repeatable. Compare the observed mean difference with the interval from the 2.5th to the 97.5th percentile.

### Step 5: Evaluate a real embedder

```bash
export AGENT_BASE_URL=http://localhost:11434/v1
export AGENT_EMBED_MODEL=nomic-embed-text
python3 main.py --live
```

The vector rows now use a neural embedder. Expect the paraphrase rows to change most. Then read the bootstrap lines again:

1. Is "vectors versus BM25" now a real difference?
2. Does hybrid still beat the better of the two?

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are eleven tests:

- the five metrics, on rankings you can check by hand
- the bootstrap on identical systems and on consistently different systems
- the bootstrap's determinism
- the test set's balance
- the scoreboard
- paraphrases being the weak spot

## Use It

| Tool | Retrieval evaluation |
|------|----------------------|
| `ranx`, `pytrec_eval`, `ir_measures` | Standard IR metrics and significance tests over qrels |
| BEIR, MTEB retrieval tasks | Public benchmarks; useful for choosing candidates, not for your corpus |
| RAGAS | Context precision/recall with a model as judge, plus end-to-end metrics |
| Model-generated questions | Bootstrap a test set from your documents; review the questions by hand before trusting them |

## Ship It

`outputs/skill-retrieval-eval.md` is a skill that builds and maintains a retrieval test set. It covers:

- real queries labelled with graded relevance and kind
- standard metrics per kind
- a paired bootstrap before you claim a win
- a regression check on every retrieval change

## Exercises

1. **Easy.** Change `k` to 5. Which metric changes most, and why does precision@5 drop for every retriever?
2. **Medium.** Add eight more paraphrase queries with labels. Re-run the bootstrap. Does "hybrid versus BM25" become a real difference?
3. **Medium.** Add Lesson 4's reranker on top of hybrid's top 5. Report nDCG@3 per kind, and the bootstrap against plain hybrid.
4. **Hard.** Generate 20 questions from the documents with a model (`--live`), and label them yourself. Compare the retrievers' scores on generated and hand-written questions. Generated questions often copy the document's wording. What does that do to BM25's score?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Qrels | "Ground truth" | Relevance judgements: for each query, which documents are relevant and how much |
| Recall@k | "Did we find it" | Fraction of all relevant documents that appear in the top k |
| MRR | "Mean reciprocal rank" | Average of 1/rank of the first answering document |
| nDCG@k | "Ranking quality" | Graded gains discounted by position, divided by the best possible ordering |
| Paired bootstrap | "Is it significant" | Resampling queries to get an interval for the difference between two systems scored on the same queries |

## Further Reading

- [Manning, Raghavan and Schütze, Introduction to Information Retrieval, chapter 8: Evaluation](https://nlp.stanford.edu/IR-book/html/htmledition/evaluation-in-information-retrieval-1.html)
- [Järvelin and Kekäläinen, Cumulated Gain-Based Evaluation of IR Techniques (2002)](https://dl.acm.org/doi/10.1145/582415.582418)
- [Sakai, Statistical Significance, Power, and Sample Sizes: A Systematic Review of SIGIR and TOIS, 2006–2015 (2016)](https://dl.acm.org/doi/10.1145/2911451.2911492)
- [Thakur et al., BEIR (2021)](https://arxiv.org/abs/2104.08663)
