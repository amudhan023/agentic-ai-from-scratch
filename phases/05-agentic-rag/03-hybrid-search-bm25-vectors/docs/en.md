# Hybrid Search: BM25 + Vectors

> Search by the exact error code and by the meaning of the question, then combine the positions of the matching articles.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 5 · Lesson 1; Phase 4 · Lesson 4
**Time:** ~55 minutes

## Learning Objectives

- Implement BM25 from scratch and explain its three ingredients: inverse document frequency, saturating term frequency, and length normalisation.
- Explain which queries keyword search wins (identifiers, codes, names) and which vector search wins (paraphrases).
- Implement reciprocal rank fusion (RRF), and explain why it fuses ranks instead of scores.
- Avoid the most common hybrid bug: letting zero-score keyword "matches" vote in the fusion.

## The Problem

A support ticket can give you the exact code on a screen, or just a description of what went wrong.

- **Exact identifiers:** "what does ERR-4012 mean?", "KT-250 warranty".
- **Paraphrases:** "stop my membership", for a document that says "cancel a subscription".

A vector represents text by numbers that capture patterns in its meaning. That helps when a customer paraphrases an article. It can also put almost identical codes such as `ERR-4012` and `ERR-4021` close together even though a declined card and a timeout need different fixes.

A keyword index can distinguish those codes if its tokenizer keeps each one intact. It has a different weakness. A customer and an article can describe the same problem without sharing a keyword.

**Hybrid search** runs both searches. The remaining question is how to combine their rankings when their scores mean different things.

## The Concept

### BM25: one line per idea

BM25 gives each query term a contribution to the document's score, then adds the contributions. Three things determine how much a match counts.

| Ingredient | Formula piece | Effect |
|------------|---------------|--------|
| **IDF** | `log(1 + (N − df + 0.5) / (df + 0.5))` | Rare terms (ERR-4012) count far more than common ones (account) |
| **Saturating TF** | `f (k1 + 1) / (f + k1 · …)` | A term appearing 8 times counts more than once, but not 8 times more |
| **Length normalisation** | `1 − b + b · len / avg_len` | A long document doesn't win just by containing more words |

This implementation uses `k1 = 1.5` and `b = 0.75`. BM25 dates back to Robertson and colleagues in the 1990s and gives you a baseline you can run without a model.

### Why fuse ranks, not scores

The two sides score on different scales:

- BM25 scores are unbounded (here, between 0 and about 3.4).
- Cosine similarities live between −1 and 1.

A BM25 score of 3 and a cosine similarity of 0.8 answer different questions. Simply adding them lets the choice of scale change the ranking.

**Reciprocal rank fusion (RRF)** ignores scores (Cormack et al., 2009):

1. Each ranking gives a document `1 / (k + rank)`.
2. You sum the votes.
3. `k = 60` damps the gap between rank 1 and rank 2, so no single list dominates.

A document near the top of both lists earns votes from both searches.

### The zero-score trap

Here a BM25 score of zero means the document matched none of the query terms. Giving that document a position in the keyword list would add a vote with no supporting match.

For example, if no article matches any keyword, sorting all the zeroes still produces a first-place article. Its position reflects the order of tied items and can displace a genuine vector match.

Filter out zero-score results before reciprocal rank fusion.

## Build It

```bash
cd code
python3 main.py
```

```text
query                              kind                   bm25         vectors rrf, zeros kept             rrf
ERR-4021                           exact code           rank 1          rank 2          rank 1          rank 1
what does ERR-4012 mean            exact code           rank 1          rank 4          rank 2          rank 1
KT-250 warranty                    exact SKU            rank 1          rank 2          rank 1          rank 1
how do I get a refund              paraphrase        not found          rank 1          rank 2          rank 1
how long does delivery take        paraphrase        not found          rank 1          rank 2          rank 1
stop my membership                 paraphrase        not found          rank 1          rank 4          rank 1
I can't remember my credentials    paraphrase        not found          rank 1          rank 4          rank 1
download a receipt                 paraphrase        not found          rank 1          rank 5          rank 1
hit@1                                                      3/8             5/8             2/8             8/8
MRR                                                      0.375           0.781           0.525             1.0
```

The example searches ten support articles with eight queries. Compare how the rankings change between code lookups and paraphrases.

A caution about the offline "vectors" column. `concept_embed()` maps words to concepts through a hand-written synonym table, and turns every identifier into one shared `<code>` feature. It is built to caricature a dense embedder: good at paraphrase, unable to tell ERR-4012 from ERR-4021. So the clean 8/8 at the end shows the mechanism, not what to expect on real data. Real embedders are less tidy, and Step 5 lets you measure one.

What the table shows:

- **BM25** wins every identifier query and finds nothing for paraphrases. "how do I get a refund" finds nothing because the document says "refunds". Without stemming, `refund` and `refunds` are different terms.
- **Vectors** win every paraphrase. They put the right error code second or fourth.
- **RRF with zeros kept** is *worse than vectors alone*: 2/8. For paraphrases, BM25 ranked all ten documents in arbitrary order, and those ranks voted.
- **RRF** with zeros dropped gets 8/8. When BM25 has no matches, only the vector side votes.

### Step 1: `tokens()`

It lowercases the text and keeps `err-4012` and `kt-250` as single tokens (the regex `[a-z]+-?\d+` comes first).

A tokenizer that splits `ERR-4012` into `err` and `4012` makes every error code share the term `err`.

### Step 2: `BM25`

- `__init__` counts term frequencies per document, document lengths and document frequencies, and precomputes IDF.
- `score()` is the formula above, term by term.
- `search()` returns only documents with a positive score, unless `keep_zero=True`.

The tests check each ingredient: rare terms weigh more, term frequency saturates, longer documents are penalised.

### Step 3: `VectorSearch`

`VectorSearch` embeds each article once. For a search it embeds the query and sorts the articles by similarity. The constructor accepts the embedding and similarity functions, so the live run can swap them without changing the fusion step.

### Step 4: `rrf()`

It sums `1 / (k + rank)` per document across rankings.

One test gives two rankings with wildly different score scales and the same documents in opposite orders. It checks that the fused scores tie. Only ranks matter.

### Step 5: With a real embedding model

```bash
export AGENT_BASE_URL=http://localhost:11434/v1
export AGENT_EMBED_MODEL=nomic-embed-text
python3 main.py --live
```

Now the vectors column is a real model. Check these in order:

1. The three identifier queries. Does it rank ERR-4021 above ERR-4012 for the query "ERR-4021"?
2. The paraphrases.
3. Whether RRF still beats both sides, and by how much.

Expect something between the clean offline table and no improvement at all. The size of the gain depends on how differently the two sides fail on your queries.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are ten tests:

- tokenizing codes
- IDF
- TF saturation
- length normalisation
- dropping zeros
- the concept embedder's strengths and blind spot
- rank-only fusion
- fusion rewarding agreement
- the scoreboard
- where each side fails

## Use It

| Tool | Hybrid search |
|------|---------------|
| Elasticsearch / OpenSearch | BM25 by default; kNN vector fields; RRF and score-based hybrid queries |
| Weaviate, Qdrant, Milvus | Built-in hybrid queries (BM25 or sparse vectors + dense), with fusion options |
| Postgres | Full-text search (`tsvector`) plus `pgvector`, fused in SQL |
| LangChain | `EnsembleRetriever` (weighted RRF over several retrievers) |
| `rank_bm25` (Python) | BM25 implementations for small corpora |

## Ship It

`outputs/skill-hybrid-search.md` is a skill that adds hybrid retrieval to a RAG system. It covers:

- an identifier-preserving tokenizer
- BM25
- a dense retriever
- zero-score filtering
- RRF
- a labelled query set split by query kind, to show what each side contributes

## Exercises

1. **Easy.** Add a crude stemmer to `tokens()` (strip a trailing "s"). Which BM25 results change? Which new false matches appear?
2. **Medium.** Implement weighted score fusion: min-max normalise each side's scores to 0–1, then `0.5 · bm25 + 0.5 · vector`. Compare it with RRF on the eight queries. What happens to normalisation when BM25 returns a single document?
3. **Medium.** Vary `k` in RRF (1, 10, 60, 600). When does it matter? Construct a case where `k = 1` and `k = 60` give different top-1 results.
4. **Hard.** Run `--live`. Find a query where both sides rank the right document second but fusion puts it first. Then find one where fusion makes it worse. Explain each.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| BM25 | "Keyword search" | A ranking function combining IDF, saturating term frequency and length normalisation |
| Sparse retrieval | "Lexical search" | Matching on exact terms; vectors with one dimension per vocabulary term, mostly zeros |
| Dense retrieval | "Semantic search" | Matching on learned embeddings, where every dimension is used |
| Hybrid search | "Best of both" | Running sparse and dense retrieval and combining their results |
| Reciprocal rank fusion | "RRF" | Combining rankings by summing 1/(k + rank) per document, ignoring the raw scores |

## Further Reading

- [Robertson and Zaragoza, The Probabilistic Relevance Framework: BM25 and Beyond (2009)](https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf)
- [Cormack, Clarke and Buettcher, Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods (2009)](https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf)
- [Thakur et al., BEIR: A Heterogeneous Benchmark for Zero-shot Evaluation of Information Retrieval Models (2021)](https://arxiv.org/abs/2104.08663)
- [Anthropic, Introducing Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval) (contextual BM25 + embeddings)
