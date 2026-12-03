# Naive RAG and Where It Breaks

> A citation tells you which chunk the reader used. Check that chunk to see whether it could actually answer the question.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 4 · Lessons 4 and 5
**Time:** ~45 minutes

## Learning Objectives

- Build a complete retrieval-augmented generation (RAG) pipeline: chunk, embed, retrieve top-k, build the prompt, answer with citations.
- Name the five classic failures of naive RAG: outdated documents, answers split across chunks, multi-hop questions, vocabulary mismatch, and questions with no answer.
- Tell retrieval failures from reading failures by checking what was retrieved, not just what was answered.
- Use these failures as the map for the rest of Phase 5: each later lesson fixes one of them.

## The Problem

Someone asks how many days of paid leave they get. The answer lives in your company handbook. Retrieval-augmented generation (RAG) gives a model access to that handbook in three steps (Lewis et al., 2020).

1. Find the relevant text.
2. Put it in the prompt.
3. Ask the model to answer from those passages and cite its source.

You can use the same approach with private documents such as refund policies, on-call schedules and travel rules.

The leave question works because one passage contains the whole answer. Now try a refund question when two versions of the policy are still online.

Both versions mention returns. The earlier one can match the question more closely, even if its deadline has expired.

Run the same pipeline on six questions. For each wrong answer, look first at what the search returned and then at what the reader did with it.

## The Concept

### The five steps

| Step | Naive version | What can go wrong |
|------|---------------|-------------------|
| **Chunk** | Cut every document into 120-character pieces | Facts cut in half |
| **Embed** | One vector per chunk (Phase 4 · Lesson 4) | Different words for the same thing don't match |
| **Retrieve** | Top-2 chunks by cosine similarity | Old and new versions look the same; the second fact for a multi-hop question is never fetched |
| **Stuff** | Paste the chunks into the prompt with ids | Irrelevant chunks look as authoritative as relevant ones |
| **Answer** | The model answers from the context | It answers even when the context doesn't contain the answer |

### Two kinds of failure

| Kind | Symptom | Where to look |
|------|---------|---------------|
| **Retrieval failure** | The right text never reached the model | The `retrieved` list: the right document is missing |
| **Reading failure** | The right text was there, the answer is still wrong | The prompt: conflicting, cut or noisy context |

Keep the retrieved chunks alongside the answer. If the answer ends halfway through someone's name, reading the source chunk tells you whether to change the splitting rule or look more closely at the reader.

### The map of Phase 5

| Failure | Fixed in |
|---------|----------|
| Split across chunks | Lesson 2: chunking strategies |
| Vocabulary mismatch | Lesson 3: hybrid search; Lesson 5: query rewriting |
| Irrelevant chunks ranked high | Lesson 4: reranking |
| Multi-hop questions | Lesson 5: decomposition; Lesson 6: retrieval as a tool; Lesson 9: graphs |
| Outdated documents, no answer | Lessons 7 and 8: self-correcting and corrective RAG |
| Not knowing any of this | Lesson 10: evaluating retrieval |

## Build It

```bash
cd code
python3 main.py
```

```text
8 documents -> 16 chunks of 120 characters

[control] How many days of paid leave do full-time employees get?
  retrieved: leave.md#0 0.595, refunds-2026.md#0 0.193   right doc in top-2: True
  answer:    Full-time employees get 25 days of paid leave per year. [leave.md#0]
  correct:   True

[outdated doc] How many days do I have to return an unused item for a full refund?
  retrieved: refunds-2024.md#0 0.546, refunds-2026.md#0 0.512   right doc in top-2: True
  answer:    Customers may return unused items within 14 days for a full refund. [refunds-2024.md#0]
  correct:   False

[split across chunks] Who is the deputy of the payments team lead?
  retrieved: teams.md#0 0.64, oncall.md#1 0.545   right doc in top-2: True
  answer:    Dana Okafor leads the payments team; her deputy is Luis Fe [teams.md#0]
  correct:   False

[multi-hop] Who is the deputy of the on-call escalation contact for payments?
  retrieved: oncall.md#0 0.547, oncall.md#1 0.524   right doc in top-2: False
  answer:    The escalation contact [oncall.md#0]
  correct:   False

[vocabulary mismatch] How long does the fast option take to arrive?
  retrieved: warranty.md#1 0.358, leave.md#1 0.305   right doc in top-2: False
  answer:    a photo of the fault. [warranty.md#1]
  correct:   False

[not in the corpus] Do you offer a student discount?
  retrieved: oncall.md#0 0.172, warranty.md#0 0.109   right doc in top-2: n/a
  answer:    On-call. [oncall.md#0]
  correct:   False

1/6 correct
```

![The five naive RAG steps with the failure each can cause, grouped into retrieval failures and reading failures, and the result of the six test questions: one correct](assets/naive-rag.svg)

In offline mode, `extractive_reader()` picks a sentence by counting words it shares with the question. It always picks one when it has text to read. That lets you trace a wrong answer all the way back to the evidence it saw.

Compare the citations with the retrieved IDs in each example.

- **Outdated doc.** Both refund policies were retrieved. The 2024 one, marked "superseded", ranked first and won. Retrieval was fine; the context contradicted itself.
- **Split across chunks.** The right chunk was retrieved, and it ends with "Luis Fe". The rest of the name is in the next chunk, which wasn't retrieved.
- **Multi-hop.** The answer needs two facts: the escalation contact is Dana (on-call doc), and Dana's deputy is Luis (teams doc). The question looks like the on-call doc, so both slots went to it.
- **Vocabulary mismatch.** "fast option" and "arrive" share nothing with "Express delivery takes 1 business day". The shipping doc wasn't even in the top 2.
- **Not in the corpus.** There is no student discount. Top-k always returns k chunks, so the reader got two irrelevant ones and answered "On-call."

### Step 1: `chunk()` and `build_index()`

`chunk()` cuts fixed 120-character windows and gives them ids like `teams.md#0`. It is fast and deterministic, and blind to sentences and names. Lesson 2 replaces it.

### Step 2: `retrieve()`

It does three things:

1. Embeds the question.
2. Scores every chunk by dot product (the vectors are normalised).
3. Returns the top `k` with their scores.

The index stores the vector on each chunk. You only need to embed the new question when you search again.

### Step 3: `prompt()`

Every chunk is labelled with its id. The model is told to answer only from the context and to cite ids.

Follow the citation to inspect the passage that supplied the answer. In the refund example, it points straight to the older policy.

### Step 4: `run_case()`

It checks two things separately:

1. Was the right document in the top-k? (**retrieval**)
2. Does the answer contain the expected string? (**answer**)

A document-level hit can hide a missing passage. In the split-name case, retrieval found the right document but left part of the name behind. For the refund question, the reader had both policies and chose the old one. The multi-hop and vocabulary cases missed a required document altogether.

### Step 5: Run it with real models

```bash
export AGENT_BASE_URL=http://localhost:11434/v1
export AGENT_EMBED_MODEL=nomic-embed-text
export AGENT_MODEL=llama3.2
python3 main.py --live
```

A neural embedding model may fix the vocabulary case (Phase 4 · Lesson 4). A real model may notice "superseded" and prefer the 2026 policy, or say it doesn't know the student discount.

Predict each case before you run it. Look at `retrieved` before you look at the answer.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are ten tests:

- fixed-size chunking
- chunk ids
- retrieval order
- the prompt
- the reader's citation
- one test per failure, each pinning down *why* it fails

## Use It

| Tool | Naive RAG in a few lines |
|------|--------------------------|
| LangChain | `RecursiveCharacterTextSplitter` + a vector store + `create_retrieval_chain` |
| LlamaIndex | `VectorStoreIndex.from_documents(docs).as_query_engine()` |
| OpenAI | File search tool over a vector store |
| Anthropic | Contextual Retrieval write-up; Citations in the Messages API |

These tools handle parts of the pipeline for you. Log their retrieved passages as well as their answers so you can investigate the same failure cases in an application.

## Ship It

`outputs/skill-rag-failure-triage.md` is a skill that triages a misbehaving RAG system. It tells you to:

1. Log retrieval.
2. Classify each bad answer as a retrieval or reading failure.
3. Assign it to one of the five failure types.
4. Point to the fix.

## Exercises

1. **Easy.** Set `k=4`. Which cases change? Which new problems does a bigger k create?
2. **Medium.** Delete `refunds-2024.md`. Does the outdated case pass now? Why is "delete old documents" not always possible, and what metadata would let you filter them instead?
3. **Medium.** Make `extractive_reader()` answer "I don't know" when the best sentence shares fewer than two words with the question. Which cases improve, and does the control still pass?
4. **Hard.** Write ten more questions for this corpus, at least one per failure type. Run them offline and live. Tabulate retrieval hit and answer correctness. Which failure is most common with real models?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| RAG | "Chat with your docs" | Retrieve relevant text and put it in the prompt so the model answers from it |
| Chunk | "A piece of the document" | The unit you embed and retrieve; its boundaries decide what facts stay together |
| Top-k | "The best matches" | The k highest-scoring chunks, returned even when none is relevant |
| Multi-hop question | "A hard question" | A question whose answer needs two or more facts from different places |
| Retrieval vs reading failure | "Bad answer" | Whether the right text never arrived, or arrived and was misused |

## Further Reading

- [Lewis et al., Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (2020)](https://arxiv.org/abs/2005.11401)
- [Barnett et al., Seven Failure Points When Engineering a Retrieval Augmented Generation System (2024)](https://arxiv.org/abs/2401.05856)
- [Gao et al., Retrieval-Augmented Generation for Large Language Models: A Survey (2023)](https://arxiv.org/abs/2312.10997)
- [Anthropic, Introducing Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval)
