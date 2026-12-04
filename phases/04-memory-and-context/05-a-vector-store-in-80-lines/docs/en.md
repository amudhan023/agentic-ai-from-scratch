# A Vector Store in 80 Lines

> Store each memory with its vector and owner, then search the permitted rows for the closest matches.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 4 · Lesson 4
**Time:** ~60 minutes

## Learning Objectives

- Build a store that can upsert, delete, search, save, and reload embedded text.
- Normalize vectors and rank matching rows with dot products.
- Apply metadata filters and a minimum score before returning a user's memories.
- Measure the cost of exact search and compare it with the trade-offs of an approximate index.

## The Problem

Arjun asks about his Lisbon trip. You have a matching hotel note and several notes that belong to Priya. Lesson 4's similarity loop can rank the text, but it doesn't yet know who may see which note, whether one has changed, or where to find it tomorrow. A memory store adds four jobs.

1. **Memories change over time.** Re-embedding unchanged text on every save wastes money.
2. **Memories belong to different users.** A search for Arjun must never return Priya's allergy, however similar the text.
3. **Some queries have no good answer.** If you always return the "least bad" three memories, irrelevant text goes into the context (Lesson 1) looking relevant.
4. **Memories must survive a restart**, and still be comparable after you load them.

Chroma, Qdrant, pgvector, and Pinecone package some or all of these operations. Building a small version lets you follow a single memory from write through retrieval before choosing a database.

## The Concept

### What the store keeps per item

| Field | Why |
|-------|-----|
| `id` | Upserts and deletes need a stable key |
| `text` | What goes back into the prompt; the vector alone is useless to the model |
| `meta` | Filters: user, kind, source, date |
| `vec` | The embedding, normalised to length 1 |
| `sha` | Hash of the text, so unchanged text is not embedded again |

### Normalise once, then use dot products

To compare a document vector `a` and a query vector `b`, cosine similarity divides their dot product by the product of their lengths. Normalize each nonzero document vector once when you store it and normalize the query once per search. The inner loop then needs only a dot product.

### Filter, then score, then threshold

| Stage | Does | Protects against |
|-------|------|------------------|
| `where` filter | Exact match on metadata | Leaking one user's memories into another's context |
| Score | Cosine against the query | Nothing; it only ranks |
| `min_score` | Drop weak matches | Irrelevant memories presented as relevant |
| `k` | Keep the top few | Flooding the context |

A very similar note can still belong to another person. Apply the allowed user's metadata filter before returning results, and derive that filter from the caller's identity.

### Exact versus approximate search

Exact search compares the query with every eligible vector. At a fixed dimension, doubling the number of vectors roughly doubles the scoring work.

An **approximate nearest-neighbour (ANN)** index narrows the search. HNSW walks a layered graph, while IVF partitions vectors into clusters and searches selected clusters. Skipping candidates can reduce latency and can also miss a true nearest neighbor.

Use the exact scan as a baseline. A collection near 100,000 vectors may suit a vectorized scan, but dimensions, filtering, hardware, and the query-time budget all affect the cutoff.

## Build It

```bash
cd code
python3 main.py
```

```text
indexed 8 memories with hashed-1024

query: 'which kettle is safe for a nickel allergy?'  where=None  min_score=0.0
  0.312  m1  Priya is allergic to nickel; avoid stainless steel cookware.
  0.271  m8  Store policy: copper kettles have a tin lining and contain no nickel.
  0.211  m6  Arjun booked the Alfama hotel for five nights.
query: 'what does she eat?'  where={'user': 'arjun'}  min_score=0.0
  0.036  m6  Arjun booked the Alfama hotel for five nights.
  0.000  m4  Arjun is planning a trip to Lisbon in May with a 2,000 euro budget.
  0.000  m5  Arjun is vegetarian.
query: 'pan returns'  where={'user': 'priya', 'kind': 'event'}  min_score=0.0
  0.309  m3  Priya returned a cast-iron pan in March because it was too heavy.
query: 'quantum chromodynamics lecture notes'  where=None  min_score=0.25
  (nothing above the threshold)

upsert unchanged text -> embedded again? False
upsert changed text   -> embedded again? True
delete m3 -> True; size 7
saved and reloaded 7 rows from memories.jsonl; same top hit: True
load with a different model -> ValueError: store was built with 'hashed-1024', not 'some-other-model'; re-embed it
```

The offline embedder counts hashed words and three-character fragments. Read the output once for ownership and once for ranking. A filter can protect the right rows even when word overlap retrieves a weak match.

- **Nickel query.** The two relevant memories rank first. The third, about a hotel, scores 0.211 only through shared fragments like `for`. With `k=3` and no threshold, it would go into the prompt anyway.
- **"What does she eat?"** The filter works: only Arjun's memories are considered. The ranking does not work. "vegetarian" shares no words or spelling with "eat", so it scores 0. That is the embedder's fault, not the store's. It is exactly what a neural embedding model is for. Try `--live`.
- **Quantum query.** The threshold returns nothing, which is the right answer.

### Step 1: `upsert()`

`upsert()` looks up the ID and compares the stored content hash with a hash of the incoming text. Matching text needs only a metadata update. New or changed text goes through the embedder and is normalized before storage.

The returned boolean tells the test whether the embedder ran. Updating a tag can therefore be tested without measuring time or paying for an API call.

### Step 2: `search()`

Follow one query from text to a ranked list.

1. Normalise the query.
2. Skip rows that fail the `where` filter.
3. Score the rest with a dot product.
4. Drop scores under `min_score`.
5. Sort, and keep `k`.

For a surprising result, inspect which rows passed `where`, then inspect their scores. A filtering mistake and a poor text match need different fixes.

### Step 3: `save()` and `load()`

`save()` writes a JSON-lines file with a header naming the embedding model. `load()` checks that name before restoring any rows.

Equal vector lengths don't guarantee comparable coordinates. If a configuration change points queries at a different model, reload with the original model or re-embed the stored text using the new one.

### Step 4: `chunk()`

A single vector for a long document has to represent every topic in it. Splitting the document first lets a query match the relevant passage.

`chunk()` groups sentences around a target of `size` characters. It carries roughly the last `overlap` characters into the next chunk to help preserve boundary context. A long sentence can exceed the target, and overlap doesn't guarantee that every multi-sentence fact stays together. Phase 5 explores that trade-off.

### Step 5: How far does brute force go?

```bash
python3 main.py --scale
```

```text
   1000 vectors x 256 dims: one search     12.0 ms (pure Python)
  10000 vectors x 256 dims: one search    145.0 ms (pure Python)
  50000 vectors x 256 dims: one search    563.6 ms (pure Python)
```

The figures are from the lesson author's machine. At a fixed vector width, an exact scan does more dot products as the eligible collection grows. Use your own timings to decide when that matters.

NumPy or a database can move the dot products out of a Python loop. Benchmark that exact baseline before trading recall for a faster approximate index.

### Step 6: Use a real embedding model

```bash
export AGENT_BASE_URL=http://localhost:11434/v1
export AGENT_EMBED_MODEL=nomic-embed-text
python3 main.py --live
```

The store and memories stay the same when you switch embedders. Compare both the returned IDs and the score distribution.

1. Does "what does she eat?" now find "Arjun is vegetarian"?
2. What score does the quantum query get?

Calibrate `min_score` again after changing models. Label representative matches and near misses, as in Lesson 4, then choose a threshold that rejects weak results without discarding too many useful ones.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are ten tests:

- the 80-line limit
- top-k with a toy 3-dimensional embedder whose cosines are known
- filters and thresholds
- upsert skipping unchanged text
- delete
- save/load with the model guard
- zero vectors
- chunk size and overlap
- the nickel query

## Use It

| Store | Notes |
|-------|-------|
| Chroma | Embedded or server; collections with metadata `where` filters |
| pgvector | Vectors in Postgres; filters are SQL `WHERE`; exact or HNSW/IVFFlat indexes |
| Qdrant, Weaviate, Milvus | Dedicated servers; HNSW, payload filters, hybrid search |
| FAISS | A library of exact and approximate indexes, with no metadata or persistence layer by itself |
| SQLite + `sqlite-vec` | Vector search in a single file, close to this lesson's design |

Check where the store applies metadata filters relative to an ANN lookup. If it retrieves candidates globally and filters them afterward, fewer than `k` eligible results can remain even when more exist elsewhere in the collection.

## Ship It

Use `outputs/skill-vector-memory-store.md` when adding persistence to an agent's memory. Work through the same choices you made in the demo.

- per-item fields
- the model name recorded with the vectors
- mandatory user filters
- a threshold set from a labelled test
- upsert by content hash
- tests with a toy embedder

## Exercises

1. **Easy.** Add `where` support for a list of allowed values (`{"user": ["arjun", "*"]}`), so shared policies are returned alongside a user's own memories.
2. **Medium.** Replace the search loop with a NumPy matrix (one row per vector). Measure `--scale` again. Keep the class under 80 lines.
3. **Medium.** Add `created_at` to every item and a `max_age_days` argument to `search()`. Where should old memories be removed: at search time, or by a cleanup job? (Lesson 11 returns to this.)
4. **Hard.** Implement a simple IVF index: cluster the vectors into 32 groups with k-means, and at query time search only the 4 nearest clusters. Measure speed and recall@5 against brute force at 50,000 vectors.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Vector store | "Vector database" | A collection of (id, text, metadata, vector) rows with nearest-neighbour search |
| Upsert | "Save" | Insert if the id is new, replace if it exists |
| Metadata filter | "Where clause" | Exact conditions applied before ranking; how users and kinds are kept apart |
| Score threshold | "Min similarity" | The score below which a match counts as no match; specific to each embedding model |
| ANN | "Fast vector search" | Approximate nearest-neighbour search: visits part of the data, trades a little recall for speed |
| Chunking | "Splitting docs" | Cutting long text into pieces that each get their own vector |

## Further Reading

- [Malkov and Yashunin, Efficient and robust approximate nearest neighbor search using HNSW graphs (2016)](https://arxiv.org/abs/1603.09320)
- [Johnson, Douze and Jegou, Billion-scale similarity search with GPUs (FAISS, 2017)](https://arxiv.org/abs/1702.08734)
- [pgvector README](https://github.com/pgvector/pgvector)
- [Chroma documentation](https://docs.trychroma.com/)
