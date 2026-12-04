# Corrective RAG Loops

> Inspect the retrieved passages before drafting an answer so you can keep useful details, try another search, or tell the reader you've run out of sources.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 5 · Lessons 4, 5 and 7
**Time:** ~50 minutes

## Learning Objectives

- Implement a retrieval evaluator that grades retrieved chunks as correct, ambiguous or incorrect.
- Implement the corrective actions: knowledge refinement (drop superseded versions, keep relevant sentences), query rewriting, and falling back to another source.
- Build the loop with explicit budgets and a "not found" exit, and log every action.
- Set grading thresholds from cases, including a question the corpus can't answer.

## The Problem

A sentence checker can catch a wrong number in a draft. If the search found the wrong policy entirely, you can save the work of drafting and revising by examining the search results first.

A pipeline that always uses the top chunk treats these cases alike.

| Question | Plain RAG's top chunk |
|----------|-----------------------|
| How many days to return unused items? | The superseded 2024 policy (14 days) |
| How long does the fast option take to arrive? | The leave policy |
| Which port is the VPN on? | The leave policy; the answer is in the IT wiki, a different source |
| What is the parental leave policy? | The annual leave policy; parental leave isn't documented anywhere |

Corrective RAG (CRAG, Yan et al., 2024) adds a retrieval evaluator. Its judgement tells the program which action to try next, such as cleaning up the current results or looking in another source.

## The Concept

### Grade, then act

| Verdict | When | Action |
|---------|------|--------|
| **Correct** | Best chunk covers ≥ 60% of the question's terms | Refine and answer |
| **Ambiguous** | Between 40% and 60% | Refine what you have, and also search again |
| **Incorrect** | Below 40% | Discard it; rewrite the query and search again; then try the next source |

The example counts how many question terms the best chunk covers. CRAG uses a trained evaluator, and a reranker or model judge could also supply a score. In each case, choose thresholds that turn the score into a decision.

### Knowledge refinement

An otherwise useful policy chunk can contain obsolete or unrelated sentences. Refine the results before they take up space in the reader's prompt.

1. If a chunk is marked `superseded` and a current one is also present, drop the superseded one.
2. Split chunks into sentences ("knowledge strips" in CRAG).
3. Keep the strips that are about the question.

Keeping the relevant sentences gives the reader fewer unrelated details to confuse and the checker fewer claims to inspect.

### Budgets and the exit

| Budget | Here |
|--------|------|
| Rewrites per source | 1 |
| Sources | handbook, then IT wiki |
| Exit | "not found" after every source has been tried |

Follow the parental leave question to the end. If neither source documents the answer, the correct outcome is a clear “not found”. A search budget makes that outcome possible.

## Build It

```bash
cd code
python3 main.py
```

```text
Q: How many days of paid leave do full-time employees get?
  handbook: search 'How many days of paid leave do full-time employees get?' -> ['hb-leave', 'hb-refund-2024'] graded correct
  evidence: ['[hb-leave] Full-time employees get 25 days of paid leave per year.']
  corrective: answered, right   plain RAG top chunk: right ([hb-leave] Full-time employees get 25 days o...)

Q: How many days do I have to return unused items for a full refund?
  handbook: search 'How many days do I have to return unused items for a full refund?' -> ['hb-refund-2024', 'hb-refund-2026'] graded correct
  evidence: ['[hb-refund-2026] Unused items can be returned within 30 days for a full refund.']
  corrective: answered, right   plain RAG top chunk: wrong ([hb-refund-2024] Unused items can be returne...)

Q: How long does the fast option take to arrive?
  handbook: search 'How long does the fast option take to arrive?' -> ['hb-leave', 'hb-refund-2024'] graded incorrect
    rewrite -> 'express delivery business days'
  handbook: search 'express delivery business days' -> ['hb-shipping', 'hb-leave'] graded correct
  evidence: ['[hb-shipping] Express delivery takes 1 business day and costs 9 euros.', '[hb-shipping] Standard delivery takes 3 to 5 business days.']
  corrective: answered, right   plain RAG top chunk: wrong ([hb-leave] Full-time employees get 25 days o...)

Q: Which port is the VPN on?
  handbook: search 'Which port is the VPN on?' -> ['hb-leave', 'hb-refund-2024'] graded incorrect
    rewrite -> 'VPN port'
  handbook: search 'VPN port' -> ['hb-leave', 'hb-refund-2024'] graded incorrect
    nothing usable in handbook; next source
  it-wiki: search 'Which port is the VPN on?' -> ['it-vpn', 'it-printer'] graded correct
  evidence: ['[it-vpn] The office VPN uses WireGuard on port 51820.']
  corrective: answered, right   plain RAG top chunk: wrong ([hb-leave] Full-time employees get 25 days o...)

Q: What is the parental leave policy?
  handbook: search 'What is the parental leave policy?' -> ['hb-leave', 'hb-refund-2024'] graded incorrect
    rewrite -> 'parental leave policy'
  handbook: search 'parental leave policy' -> ['hb-leave', 'hb-refund-2024'] graded incorrect
    nothing usable in handbook; next source
  it-wiki: search 'What is the parental leave policy?' -> ['it-vpn', 'it-printer'] graded incorrect
    rewrite -> 'parental leave policy'
  it-wiki: search 'parental leave policy' -> ['it-vpn', 'it-printer'] graded incorrect
    nothing usable in it-wiki; next source
  evidence: -
  corrective: not found, right   plain RAG top chunk: wrong ([hb-leave] Full-time employees get 25 days o...)
```

On these five examples, plain RAG finds the right top chunk once. The corrective version reaches the expected outcome in all five, including saying when the answer is absent. Inspect which action made a difference for each question.

- **Refund.** Graded correct. Refinement dropped the superseded 2024 policy, because the 2026 one was also retrieved.
- **Fast option.** Graded incorrect. One rewrite fixed it, and refinement kept only the two delivery sentences. The rewrite is a hand-written stand-in (`REWRITES`). Live mode asks a model.
- **VPN.** Incorrect in the handbook, even after a rewrite. The IT wiki had the answer. Note the wasted rewrite: the question was fine, it was just in the wrong source. Routing by topic would save that call (Exercise 2).
- **Parental leave.** "Leave" matches the annual leave policy, so it covers one of three terms (0.33). In the first version of this lesson the lower threshold was 0.3. That graded it *ambiguous*, and the loop answered a parental-leave question with the annual-leave policy. Raising the lower threshold to 0.4 made it *incorrect* everywhere, and the loop now ends with "not found". Set thresholds from questions like this one, not from the easy ones.

### Step 1: `relevance()` and `grade()`

`relevance()` is the fraction of the question's terms that appear in a text. The terms are stemmed, and stop words are removed.

`grade()` takes the best chunk's relevance and applies the two thresholds. The tests pin both thresholds.

### Step 2: `refine()`

1. Drops superseded chunks, but only when a current one is present. If the superseded chunk is all you have, say so in the answer instead of hiding it.
2. Splits the rest into sentences.
3. Keeps sentences with relevance of at least 0.5.

### Step 3: `corrective_rag()`

For each source in order:

1. Search and grade.
2. If the result is usable, refine it.
3. If it is correct, stop.
4. Otherwise rewrite and retry, within the budget.
5. Then move on to the next source.

Read `log` to reconstruct the decision. It shows whether the system changed its query, tried the next source, or stopped because it found usable evidence.

### Step 4: With a real model rewriting

```bash
export AGENT_BASE_URL=http://localhost:11434/v1
export AGENT_MODEL=llama3.2
python3 main.py --live
```

Only the rewrites change. Check two things:

1. Does the model's rewrite of "fast option" contain words the handbook uses?
2. For the parental leave question, does the rewrite drift toward something the corpus *does* contain ("leave policy")? If it does, does the grader still refuse it?

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are nine tests:

- term extraction
- relevance
- both thresholds
- refinement in three situations
- every case ending right, while plain RAG is right once
- the fallback being logged
- the rewrite budget

## Use It

| Tool | Corrective retrieval |
|------|----------------------|
| CRAG (Yan et al.) | Trained retrieval evaluator; web search as the fallback source; decompose-then-recompose refinement |
| LangGraph | Corrective RAG and adaptive RAG tutorials: grade documents, rewrite, web search nodes |
| LlamaIndex | `CorrectiveRAGPack`; retriever routers across sources |
| Search APIs | Tavily, Brave, Bing as a fallback source (with your own trust rules for web text) |

If you use the web as a fallback, label the external source in the answer. Treat its text as untrusted (Phase 4 · Lesson 11) and keep your own policy authoritative.

## Ship It

`outputs/skill-corrective-rag.md` is a skill that adds a corrective loop in front of generation. It covers:

- a retrieval evaluator with thresholds set from hard cases
- refinement
- a rewrite budget
- an ordered list of sources
- a "not found" exit
- an action log

## Exercises

1. **Easy.** Set `max_rewrites=0`. Which cases change outcome? What does the log look like for the VPN question?
2. **Medium.** Add a router before the loop that picks the source from the question (IT words go to the IT wiki first). How many searches and rewrites does it save across the five cases?
3. **Medium.** Replace `relevance()` with Lesson 4's `pair_score()` divided by 10. Re-tune the two thresholds so all five cases still end right.
4. **Hard.** Add a third source, a "web" stand-in containing a public article about parental leave law. What should the loop do now for the parental leave question? Write the answer template that makes clear it came from outside the company handbook.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Corrective RAG (CRAG) | "RAG that checks itself" | Grading retrieved documents and taking corrective actions before generating |
| Retrieval evaluator | "Document grader" | A scorer whose verdict (correct, ambiguous, incorrect) decides the next action |
| Knowledge refinement | "Context filtering" | Dropping superseded and irrelevant parts of retrieved text before it reaches the prompt |
| Fallback source | "Web search" | Another index or search tried when the first source has nothing good |
| Not-found exit | "I don't know" | The loop's explicit end when every source and rewrite has failed |

## Further Reading

- [Yan et al., Corrective Retrieval Augmented Generation (2024)](https://arxiv.org/abs/2401.15884)
- [Jeong et al., Adaptive-RAG: Learning to Adapt Retrieval-Augmented LLMs through Question Complexity (2024)](https://arxiv.org/abs/2403.14403)
- [LangGraph, Corrective RAG tutorial](https://langchain-ai.github.io/langgraph/tutorials/rag/langgraph_crag/)
- [Asai et al., Self-RAG (2023)](https://arxiv.org/abs/2310.11511)
