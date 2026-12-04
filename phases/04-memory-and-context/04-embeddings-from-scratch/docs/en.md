# Embeddings from Scratch

> Turn text into vectors, then use exact words, typos, and synonyms to see what each representation can retrieve.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 4 · Lesson 1
**Time:** ~60 minutes

## Learning Objectives

- Implement TF-IDF, hashed character n-grams, and co-occurrence vectors with the standard library.
- Rank documents with cosine similarity and explain what a score measures.
- Test where matching words, spelling fragments, or neighboring words helps retrieval.
- Compare the offline methods with a trained embedding model on the same labeled queries.

## The Problem

Someone searches your notes for “see a doctor”. The right note says, “The physician sees patients at the clinic on weekdays.” Once you remove common words, the important terms don't match exactly. How could you still bring that note to the top?

An **embedding** represents text as a vector of numbers. The search code in Lessons 5–7 ranks memories by comparing their vectors. Which memories appear depends on what the numbers represent.

Try three representations on six labeled queries. A miss on “restaurnt” tells you something different from a miss on “doctor”. Then try the same queries with a trained embedding model.

## The Concept

### Text as a direction

Think of a vector as a point measured along a set of axes. **Cosine similarity** compares the directions of two nonzero vectors. A score of 1 means identical directions and 0 means perpendicular directions. A score is evidence about the chosen representation, rather than a guarantee that two texts share a meaning. Scaling a vector leaves its cosine score unchanged.

| Embedder | Dimensions mean | Similar when |
|----------|-----------------|--------------|
| TF-IDF | One per vocabulary word | The texts share rare words |
| Char n-grams | Hash buckets of 3-letter pieces | The texts share spelling |
| PPMI | One per context word | The texts' words are used in similar contexts |
| Neural model | Learned, no individual meaning | The model learned they are used similarly, from billions of examples |

### TF-IDF

In TF-IDF, each word has its own axis. The code multiplies the count of that word in a document (term frequency) by a weight that grows as the word becomes rarer across the collection (inverse document frequency).

Here preprocessing drops “the” completely. Among the words that remain, one appearing in every document has an IDF of 1 under the demo's smoothed formula. A rare word such as “physician” gets a larger weight. Without a shared word, the dot product is zero.

### Hashed character n-grams

Pad a word with boundary markers and take overlapping three-character slices. For `<restaurant>`, the first three are `<re`, `res`, and `est`. The misspelling `restaurnt` still has many of those slices.

Hash each slice into one of 512 buckets and increment its count. This **hashing trick** works on a word the system has never seen, although unrelated fragments can land in the same bucket.

Character overlap is evidence about spelling. It gives you little reason to connect “cheap” with “inexpensive”.

### PPMI: meaning from neighbours

“You shall know a word by the company it keeps” (Firth, 1957). For **positive pointwise mutual information (PPMI)**, that company consists of nearby words in a training corpus.

1. Count how often each word appears within a few words of each other word.
2. Ask, with **pointwise mutual information**, whether a pair appears together more often than chance predicts.
3. Keep only the pairs that do. That is the **positive** part.
4. A word's vector is its row of PPMI scores.

“Car” and “automobile” can acquire similar vectors when both often occur near “engine”, “mechanic”, and “drive”. The implementation normalizes each known word's vector before averaging those vectors for a text.

Levy and Goldberg showed a connection between word2vec's skip-gram model with negative sampling and factorizing a shifted PMI matrix. This small example makes that context signal visible. Transformer embedding models can use more information, including how a word is used in a particular sentence.

## Build It

```bash
cd code
python3 main.py
```

For each of the six queries, check whether the expected document ranked first. The score beside it measures similarity under that embedder.

```text
query                  hard part              tf-idf    char 3-grams            ppmi
python loops           exact words          ok  0.63        ok  0.58        ok  0.97
restaurnt              typo                MISS 0.00        ok  0.58       MISS 0.00
dog training           word form+syn       MISS 0.00        ok  0.29        ok  0.81
automobile service     synonym             MISS 0.00       MISS 0.08        ok  0.31
see a doctor           synonym             MISS 0.00        ok  0.11        ok  0.57
inexpensive airfare    two synonyms        MISS 0.00       MISS 0.12        ok  0.76
right doc first                                  1/6             4/6             5/6

ppmi nearest neighbours:
  car      automobile 0.68, engines 0.66, replaces 0.66
  doctor   physician 0.67, clinic 0.65, nurse 0.61
  cheap    inexpensive 0.76, airfare 0.74, trip 0.70
  airfare  cheap 0.74, flights 0.70, inexpensive 0.55
```

Read the columns by the kind of evidence they use.

- **TF-IDF** only finds the query that shares words with its document.
- **Char 3-grams** fix the typo and `training`/`train`. "see a doctor" is marked ok, but for the wrong reason: `see` shares pieces with `sees` in "The physician sees patients". A score of 0.11 is a weak signal. With more documents it would lose.
- **PPMI** finds all three synonym queries. It misses the typo, because `restaurnt` is not a word it has ever seen.

On this small test, the methods succeed on different queries. Combining word-based and vector retrieval is one motivation for hybrid search in Phase 5.

### Step 1: `words()` and `cosine()`

`words()` lowercases English text, extracts alphabetic tokens, and removes the demo's stop words. `cosine()` accepts sparse dictionaries and dense lists. If either vector has zero length, it returns 0 to avoid dividing by zero.

### Step 2: `TfIdf`

When you construct `TfIdf`, it counts how many documents contain each word. At query time `embed()` uses those saved frequencies to compute a sparse map of word to weight.

If you refit TF-IDF after adding documents, the rarity weights can change. A fixed pretrained encoder can embed a new document without refitting to the collection.

### Step 3: `char_ngrams()`

`char_ngrams()` visits the padded word one character at a time. Each three-character piece adds one count at `crc32(piece) % 512`.

Python can randomize its built-in string hashes between processes. `crc32` gives the same piece the same bucket on a later run, so an embedded query can be compared with vectors you saved yesterday.

### Step 4: `PPMI`

Count `(word, context)` pairs within a window of four words, then compute `log(P(w,c) / (P(w) P(c)))`. A positive result means the pair appeared together more often than independent frequencies would predict.

The 21 sentences in `TRAIN` deliberately give some synonyms similar neighbors. Remove those sentences in Exercise 2 to see precisely which retrievals depended on them.

### Step 5: Test a real embedding model

```bash
export AGENT_BASE_URL=http://localhost:11434/v1   # Ollama serves OpenAI-compatible /embeddings
export AGENT_EMBED_MODEL=nomic-embed-text         # ollama pull nomic-embed-text
python3 main.py --live
```

The fourth column keeps the documents and queries fixed. Predict separately how a trained model will handle misspellings and how it will handle synonyms.

Compare the winning score with the runner-up. A nonzero similarity can occur even between unrelated texts, and scores from different models need different interpretations. Use a larger labeled set, as in Exercise 4, before choosing a model for your own notes.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are ten tests:

- tokenising
- cosine on both vector types
- IDF weighting
- TF-IDF's blindness to synonyms
- n-gram typo tolerance and stability
- PPMI neighbours
- PPMI failing without shared contexts
- ranking order
- the exact scoreboard

## Use It

| Tool | What it gives you |
|------|-------------------|
| OpenAI, Voyage, Cohere, Google embedding APIs | `POST /embeddings` style endpoints returning dense vectors |
| Ollama (`nomic-embed-text`, `mxbai-embed-large`) | Local embedding models over the same OpenAI-compatible endpoint |
| sentence-transformers | Run open embedding models in Python |
| scikit-learn `TfidfVectorizer`, `HashingVectorizer` | Production versions of Steps 2 and 3 |
| MTEB leaderboard | Benchmarks for choosing a model; still test on your own data |

Keep the representation consistent from indexing through retrieval.

1. Embed queries and documents with the **same** model.
2. Store which model made each vector.
3. Re-embed everything when you change the model.

## Ship It

Use `outputs/skill-embedding-eval.md` to turn retrieval misses in your own documents into labeled cases. Include misspellings, related word forms, and synonyms. Compare top hits and their margins over the runner-up.

## Exercises

1. **Easy.** Change `char_ngrams` to use 4-grams, then 2-grams. Which queries change? Why do very short n-grams make everything look similar?
2. **Medium.** Delete the `automobile` and `physician` sentences from `TRAIN`. Which queries does PPMI miss now? What does that tell you about where an embedding model's knowledge comes from?
3. **Medium.** Combine two embedders: score = 0.5 x n-gram cosine + 0.5 x PPMI cosine. Does it get 6/6? Is the weighted sum of cosines a sensible thing to compute?
4. **Hard.** Write 30 queries for your own notes or documents (10 exact, 10 typos or word forms, 10 paraphrases). Run all four embedders. Report hit rate at 1 and at 3 for each category.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Embedding | "AI vectors" | A function from text to a fixed-length list of numbers, chosen so that similar texts get similar vectors |
| Cosine similarity | "Similarity score" | The cosine of the angle between two vectors; ignores their length |
| TF-IDF | "Keyword search" | Word counts weighted by how rare each word is across the collection |
| Hashing trick | "Feature hashing" | Mapping features into a fixed number of buckets with a hash function, so no vocabulary is needed |
| PPMI | "Co-occurrence" | Positive pointwise mutual information: how much more often two words appear together than chance predicts |

## Further Reading

- [Mikolov et al., Efficient Estimation of Word Representations in Vector Space (2013)](https://arxiv.org/abs/1301.3781), word2vec
- [Levy and Goldberg, Neural Word Embedding as Implicit Matrix Factorization (2014)](https://papers.nips.cc/paper/2014/hash/feab05aa91085b7a8012516bc3533958-Abstract.html)
- [Reimers and Gurevych, Sentence-BERT (2019)](https://arxiv.org/abs/1908.10084)
- [Muennighoff et al., MTEB: Massive Text Embedding Benchmark (2022)](https://arxiv.org/abs/2210.07316)
- [Jurafsky and Martin, Speech and Language Processing, chapter on vector semantics](https://web.stanford.edu/~jurafsky/slp3/)
