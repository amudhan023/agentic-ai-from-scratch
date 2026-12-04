# Query Rewriting & Decomposition

> Rewrite a question when its wording hides the topic, and split it into searches when one lookup supplies a fact the next lookup needs.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 5 · Lessons 1 and 3
**Time:** ~45 minutes

## Learning Objectives

- Implement four query transformations: rewriting, multi-query with rank fusion, HyDE (search with a hypothetical answer), and decomposition into dependent steps.
- Explain which failure each one targets: chatty phrasing, vocabulary mismatch, and multi-hop questions.
- Implement sequential decomposition where a step's answer is substituted into the next step's query.
- Compare strategies fairly, and recognise that no single one wins everywhere.

## The Problem

A customer asks for a replacement in their own words. Try using their whole message as a search query.

> "hey so my kettle smashed when it fell off the counter, will you replace it for free?"

The handbook describes the same event as “The warranty does not cover damage from dropping the appliance.” Translating the customer's wording into policy terms can bring the two passages closer.

Now try “Who stands in for the payments escalation contact?” Rewording it helps only so far. You need two facts.

1. Who the escalation contact is. That is Dana Okafor, in the on-call doc.
2. Who Dana's deputy is. That is Luis Ferreira, in the teams doc.

Once the first search gives you a person's name, you can search for that person's deputy.

Better embeddings (Phase 4 · Lesson 4) or hybrid search (Lesson 3) can help with a mismatch in vocabulary. For the deputy question, put a step between the two searches so the second query can use the first answer.

## The Concept

### Four transformations

| Strategy | The model writes | Retrieval | Targets |
|----------|------------------|-----------|---------|
| **Rewrite** | One short query in the documents' vocabulary | One search | Chatty questions, vocabulary mismatch |
| **Multi-query** | Several phrasings | One search each, fused with RRF | Vocabulary mismatch, by covering more wordings |
| **HyDE** | A hypothetical answer passage | Search with the passage, not the question | Answers that look unlike questions (Gao et al., 2022) |
| **Decompose** | A list of steps, later ones with an `{answer}` slot | One search per step, in order | Multi-hop questions |

With a model writing the transformations, even the one-query rewrite adds a model call. Count both that time and any extra searches when you compare the strategies.

### HyDE, the counter-intuitive one

Look at the words in the question and the words in a passage that could answer it.

- Question: "how long does the fast option take?"
- Answer: "Express delivery takes 1 business day"

HyDE generates a possible passage, such as “Express delivery takes one business day and costs extra”, and searches with that text. The guess may contain an invented charge. Only the retrieved source can support a claim about the actual price.

### Decomposition is sequential

| Step | Query | Top chunk | Answer |
|------|-------|-----------|--------|
| 1 | Who is the escalation contact for the payments team? | "The escalation contact for the payments team is Dana Okafor." | Dana Okafor |
| 2 | Who is the deputy of **{answer}**? → of Dana Okafor | "...the deputy of Dana Okafor is Luis Ferreira." | Luis Ferreira |

Write a template for step 2 in advance, leaving a slot for the name. Fill it only after reading the first result. Lesson 6 gives an agent the same ability to choose its next search from what it just learned.

## Build It

```bash
cd code
python3 main.py
```

```text
case                                            plain      rewrite  multi-query         hyde    decompose
chatty question                                     -        found            -        found            -
vocabulary                                          -        found        found        found        found
multi-hop                                           -        found            -        found        found

decomposing: Who stands in for the payments escalation contact?
  step: 'Who is the escalation contact for the payments team?'
    top chunk: 'The escalation contact for the payments team is Dana Okafor.'
    answer so far: Dana Okafor
  step: 'Who is the deputy of Dana Okafor?'
    top chunk: 'Dana Okafor leads the payments team, and the deputy of Dana Okafor is Luis Ferreira.'
    answer so far: Luis Ferreira
```

The `found` result checks whether one of the first two retrieved sentences contains the expected answer. The search uses Lesson 1's hashed embedder on sentence chunks from Lesson 2.

**Read this before you trust the table.** Offline, each strategy's model output is a hand-written stand-in in `STAND_INS`. For each question there is one plausible rewrite, one set of variants, one hypothetical answer and one decomposition. They let you see the mechanics deterministically. They are not recorded model outputs, and different wording would move individual cells. With `--live`, a real model writes them.

What holds regardless of the exact wording:

- **Plain** finds none of the three.
- **Rewrite** and **HyDE** fix the chatty question. They replace "smashed" and "fell off the counter" with the words the policy uses.
- **Multi-query** misses the chatty question. One variant ("kettle accidental damage warranty") ranked the right sentence first. But three of the four searches returned the generic "All kettles and toasters carry a two-year warranty", and two returned "Orders over 50 euros ship free". After fusion, those two outvote the one good hit. Fusion rewards agreement, and here the searches agreed on the wrong thing.
- **Decompose** is the only strategy built for the multi-hop case. Rewrite and HyDE also find it here, but only because their wording happened to include "deputy" and "payments", the words of the second hop. In a larger corpus with several deputies, only the step that substitutes "Dana Okafor" is reliable.
- **Decompose** does nothing for single-hop questions. There is one step, and it is a mild rewrite.

### Step 1: `ask()` and the stand-ins

Every strategy calls `ask(llm, kind, question)` with an instruction per kind.

- `offline_llm()` looks up the stand-in.
- `live_llm()` sends the instruction to `AGENT_MODEL`.

Swapping one for the other is the only difference between the two modes.

### Step 2: `rewrite()`, `multi_query()`, `hyde()`

Follow the text each function sends to search. The difference is what the model was asked to write.

- `multi_query()` always includes the original question among its searches, then fuses with RRF and keeps the top 2.
- `hyde()` embeds the hypothetical answer and nothing else.

### Step 3: `decompose()`

It runs the steps in order. After each search:

1. It takes the first person's name in the top chunk as that step's answer.
2. It substitutes that name for `{answer}` in the next step.

The offline run extracts a name with a regular expression so you'll get the same follow-up query each time. Exercise 3 asks a model to read each step's chunks and extract the answer.

### Step 4: With a real model

```bash
export AGENT_BASE_URL=http://localhost:11434/v1
export AGENT_MODEL=llama3.2
python3 main.py --live
```

The model now writes every rewrite, variant list, hypothetical answer and step list. Read what it wrote, not just the table. Two things to check:

1. Does the decomposition use `{answer}` as instructed?
2. Does HyDE invent details, like a price or a day count? Those details are harmless for retrieval. They are dangerous if they leak into the final answer.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are six tests:

- the fallback
- a stand-in for every strategy and question
- fusion deduplication
- answer substitution in decomposition
- plain search finding nothing
- the scoreboard

## Use It

| Tool | Query transformations |
|------|-----------------------|
| LangChain | `MultiQueryRetriever`; HyDE via `HypotheticalDocumentEmbedder`; query-analysis guides |
| LlamaIndex | `HyDEQueryTransform`, `SubQuestionQueryEngine`, `MultiStepQueryEngine` |
| DSPy | Learned query-generation modules, optimised on your examples |
| Search engines | Query expansion and spelling correction have done this for decades, without LLMs |

## Ship It

`outputs/skill-query-transformation.md` is a skill that adds query transformation before retrieval. It tells you to:

1. Classify the question.
2. Choose rewrite, multi-query, HyDE or decomposition.
3. Keep the original query in the mix.
4. Cap the extra calls.
5. Measure each strategy per question type.

## Exercises

1. **Easy.** Remove the original question from `multi_query()`'s searches. Does the chatty case change? Why might keeping it still be the safer default?
2. **Medium.** Add a router: one model call that labels a question as `simple`, `chatty` or `multi-hop`, then picks plain, rewrite or decompose. What does a wrong label cost?
3. **Medium.** Make `decompose()` answer each step with the reader instead of the name regex, so it works for answers that aren't names ("how many days of leave does the payments lead get?").
4. **Hard.** Add a second deputy to the corpus ("the deputy of Mina Shah is Tom Berg", for the infra team). Which strategies still find Luis for the multi-hop question? Write a test that fails for rewrite and passes for decompose.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Query rewriting | "Query expansion" | A model turning the user's question into a better search query |
| Multi-query | "Query fan-out" | Searching several phrasings and fusing the results |
| HyDE | "Hypothetical document embeddings" | Embedding a model-written guess at the answer and searching with it |
| Query decomposition | "Sub-questions" | Splitting a question into simpler steps, answered in order |
| Multi-hop | "Needs reasoning" | Needs facts from several places, where finding one depends on another |

## Further Reading

- [Gao et al., Precise Zero-Shot Dense Retrieval without Relevance Labels (HyDE, 2022)](https://arxiv.org/abs/2212.10496)
- [Ma et al., Query Rewriting for Retrieval-Augmented Large Language Models (2023)](https://arxiv.org/abs/2305.14283)
- [Press et al., Measuring and Narrowing the Compositionality Gap in Language Models (Self-Ask, 2022)](https://arxiv.org/abs/2210.03350)
- [Trivedi et al., Interleaving Retrieval with Chain-of-Thought Reasoning for Knowledge-Intensive Multi-Step Questions (IRCoT, 2022)](https://arxiv.org/abs/2212.10509)
