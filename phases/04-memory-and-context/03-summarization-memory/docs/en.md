# Summarization Memory

> Fold older messages into a running summary, then test whether it remembers the latest version of each fact.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 4 · Lessons 1–2
**Time:** ~45 minutes

## Learning Objectives

- Build a buffer that combines recent messages with a summary of older turns.
- Compare free-text notes with named fields that hold one current value each.
- Detect a fact lost during compression and an outdated fact left alongside its replacement.
- Test how well a live summarizer carries known facts through repeated updates.

## The Problem

Arjun sets a travel budget of 1,500 euros, chooses a hotel, and later raises the budget to 2,000 euros. After 40 turns, how should the assistant answer a question about the trip without resending the entire conversation?

Pinning Arjun's opening message remembers the original amount. It misses the later change, his dietary preference, and the hotel decision.

Keep a short summary next to the recent messages. When the buffer grows too large, fold the older turns into that summary. The next call still has a record of decisions made outside the recent window.

Every fold rewrites the record. A fluent summary can quietly drop the hotel or list both budgets. To catch that, test it with a conversation whose answers you already know.

## The Concept

### The summary buffer

| Part | Holds | Size |
|------|-------|------|
| System prompt | Instructions + the current summary | Grows with the summary |
| Recent messages | The last few turns, verbatim | At least `keep_recent` messages |
| Folded messages | Gone from the prompt; only the summary remembers them | 0 |

When the estimated size passes `max_tokens` and enough recent messages are available, the buffer sends the previous summary and older messages to the summarizer. It keeps the newest `keep_recent` messages verbatim. A model-backed summarizer costs one additional model call per fold.

### How running summaries fail

| Failure | Cause | Symptom |
|---------|-------|---------|
| **Squeeze-out** | The summary has a size limit (explicit, or the model just writes short) | Early facts disappear after enough folds |
| **Stale facts** | The summarizer appends instead of updating | "Budget 1,500" and "budget 2,000" both in the summary; the model picks one |
| **Drift** | Each rewrite paraphrases the last one | Details blur: "Alfama hotel" becomes "a hotel in the old town" |
| **Invention** | The summarizer fills gaps | Facts the user never said |

### Free text versus structure

- A **free-text** summary is flexible and easy to start with.
- A **structured** summary keeps named slots (name, budget, diet, decisions, things to avoid), each with one current value. A new value replaces the old one, so updates can't pile up, and a missing slot is visible. The cost: you must choose the slots in advance, and anything that fits no slot is lost.

Choose the representation to match the question you'll ask later. For a current budget, a field with one value makes updates straightforward. A note can hold a one-off detail that doesn't fit the schema.

## Build It

```bash
cd code
python3 main.py
```

Five of the 40 turns contain information the assistant should remember.

| Turn | Fact |
|------|------|
| 0 | name and budget |
| 5 | diet |
| 12 | hotel |
| 20 | budget changed to 2,000 |
| 28 | afraid of heights |

The other turns add enough small talk to push those facts out of the recent window. The final check searches the actual context that the model would receive.

```text
token window (no summary)   ~ 303 tokens  folds=0   kept=[]  lost=['name', 'budget', 'diet', 'hotel', 'avoid']  stale_budget=False
notes summary, 200 chars    ~ 160 tokens  folds=8   kept=['budget', 'diet', 'hotel', 'avoid']  lost=['name']  stale_budget=False
notes summary, 600 chars    ~ 219 tokens  folds=8   kept=['name', 'budget', 'diet', 'hotel', 'avoid']  lost=[]  stale_budget=True
structured summary          ~ 260 tokens  folds=7   kept=['name', 'budget', 'diet', 'hotel', 'avoid']  lost=[]  stale_budget=False
```

Both offline summarizers follow deterministic rules. Compare which facts survive and whether the old 1,500-euro budget appears next to the new value.

- **Token window:** every planted fact was more than 300 tokens ago. All gone.
- **Notes, 200 chars:** the name was squeezed out by later notes. The stale budget was squeezed out too, which is luck, not design.
- **Notes, 600 chars:** everything kept, including the old budget of 1,500 euros next to the new one. Ask "what's my budget?" and the model has to guess which line wins.
- **Structured:** all five facts, and only the current budget.

### Step 1: `SummaryBuffer`

`add()` appends a message and checks the size. On a fold it replaces the older portion with the new summary. `context()` then places the summary under a heading in the system message, followed by the recent conversation.

This example cuts between messages in a tool-free chat. For a tool-using agent, choose the fold boundary between complete request/result units as in Lesson 2. The budget triggers compression; a long summary or pinned tail can still exceed it.

### Step 2: The notes summarizer

`notes_summarizer(max_chars)` saves user sentences with hints such as “budget”, “prefer”, or “afraid”. Once the notes exceed the character limit, it drops the oldest. The 600-character version has room for both budget statements because appending the new sentence never changes the old one.

### Step 3: The structured summarizer

`structured_summarizer()` extracts fields with regular expressions. The later budget replaces the earlier value in the same field. A model could extract JSON instead (Phase 1 · Lessons 6 and 7), while your application still owns the merge rule.

### Step 4: The LLM summarizer

`llm_summarizer(llm)` accepts the same two inputs as its offline counterparts. Its prompt asks for short bullets, durable facts, and a replacement whenever the user changes a value. That last instruction is something to test.

```bash
export AGENT_BASE_URL=http://localhost:11434/v1
export AGENT_MODEL=llama3.2
python3 main.py --live
```

Run the script several times and inspect the final summary alongside the recall counts. A substring match can pass even if the surrounding sentence misrepresents what the user meant.

- drift ("a hotel in the old town")
- invention (facts that were never said)
- the number of folds. Each one is a model call you pay for.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are eleven tests:

- no fold under budget
- folding keeps recent messages and stays near the budget
- the summary landing in the system prompt
- the summarizer receiving the previous summary
- slot replacement
- the notes cap
- small talk ignored
- the LLM prompt
- the three lesson outcomes

## Use It

| Tool | Summary memory |
|------|----------------|
| LangChain | `ConversationSummaryBufferMemory` (legacy); in LangGraph, a summarization node over the message state |
| LlamaIndex | `ChatSummaryMemoryBuffer` |
| Letta (MemGPT) | Evicted messages are summarised recursively; facts go to editable memory blocks |
| Claude Code | `/compact` and auto-compaction summarise the session (Lesson 9) |

When testing a framework's summary node, place a fact early, correct it later, and check both values after several folds. `recall()` demonstrates the two questions to ask. Did the new value survive? Did the old one disappear?

## Ship It

Use `outputs/skill-summary-memory.md` to choose a summary format, define what an update replaces, and build a recall test from a conversation with known facts.

## Exercises

1. **Easy.** Set `keep_recent=0`. What does the model see right after a fold? Why is that a bad idea for the next reply?
2. **Medium.** Add a `decisions` slot that keeps a list (append, not replace). Which facts belong in list slots, and which in single-value slots?
3. **Medium.** Make the notes summarizer remove a note when a newer note contains the same keyword (`budget`). Does it now handle the update? What false merges can you construct?
4. **Hard.** Run the LLM summarizer 10 times. For each planted fact, count how often it survives, and how often the final summary contains something never said. Then switch to a prompt that asks for JSON with fixed slots and compare.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Running summary | "Summary memory" | A summary rewritten each time old messages are folded into it |
| Fold | "Summarise the history" | One summarizer call: previous summary + oldest messages in, new summary out |
| Squeeze-out | "It forgot" | A fact removed because later content filled the summary's size limit |
| Stale fact | "It got confused" | An old value kept in the summary after the user changed it |
| Planted fact | "Test data" | A fact placed in a test conversation so you can check whether memory kept it |

## Further Reading

- [Packer et al., MemGPT: Towards LLMs as Operating Systems (2023)](https://arxiv.org/abs/2310.08560), recursive summarisation of evicted messages
- [Wang et al., Recursively Summarizing Enables Long-Term Dialogue Memory in Large Language Models (2023)](https://arxiv.org/abs/2308.15022)
- [LlamaIndex, Chat memory](https://docs.llamaindex.ai/en/stable/module_guides/deploying/agents/memory/)
