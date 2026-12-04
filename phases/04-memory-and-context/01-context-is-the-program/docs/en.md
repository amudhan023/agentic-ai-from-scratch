# Context is the Program

> A saved fact helps on the next turn only if the request includes both the fact and the information needed to use it.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 1 · Lesson 2; Phase 3 · Lesson 11
**Time:** ~40 minutes

## Learning Objectives

- Trace how a fact travels from an earlier conversation into the model's next request.
- Build a prompt from named sections, each with its own priority and position.
- Predict what a tighter token budget will remove and how that changes the evidence available.
- Compare the same question across several prompt layouts with a live model.

## The Problem

Priya asks a shop assistant to choose between the Nordic and Copper kettles. Last week she told it about her nickel allergy. The shop also has a product sheet listing what each kettle is made of. Which pieces of information does the assistant need today?

The model answering this request has no direct access to last week's chat or the shop's database. Your application has to supply the allergy and the materials. Either fact alone leaves a gap in the recommendation.

The same thing happens within a single run. In Phase 3 · Lesson 11, shortening a long tool response saved input tokens. If the cut removes the one line about the kettle lining, the model can no longer check that detail.

Think about memory a request at a time. What should the application put in front of the model *this time*?

## The Concept

### Memory is a write path and a read path

| Step | Where it happens | This phase |
|------|------------------|------------|
| **Write** | After a turn: decide what is worth keeping, and store it | Lessons 6, 7, 8, 10 |
| **Store** | Outside the model: a list, a file, a vector store, a database | Lessons 4, 5, 10 |
| **Read** | Before a call: pick what is relevant and put it into the context | Lessons 5, 6, 7 |
| **Fit** | Before a call: make everything fit the budget | Lessons 1, 2, 3, 9 |
| **Protect** | Everywhere: keep wrong or hostile content out | Lesson 11 |

This is **context engineering**. Your application chooses what to store after an interaction, what to retrieve for a particular question, and how to fit it into the model's input.

### Sections, priorities, positions

Give each part of the request a name. If a tight budget removes a section, you'll know whether you lost a customer constraint, a product fact, or just a page of catalogue descriptions.

| Section | Job | If dropped |
|---------|-----|-----------|
| Instructions | Who the agent is, the rules | Behaviour drifts |
| Memory | Facts about this user or task from earlier | Personalisation and safety constraints vanish |
| Retrieved facts | Documents relevant to this question | The model guesses |
| History | The conversation so far | It repeats itself and loses the thread |
| Filler | Everything that "might be useful" | Usually nothing |
| Task | The current request | There is no request |

A section has two independent settings.

- **Priority** decides what survives when the budget is tight.
- **Order** decides where the section sits in the prompt.

For example, a user question can have top priority and still appear last. You need to keep it even when the budget shrinks, and you want the supporting information in place before the question.

### Position matters too

Position can affect whether a model uses a fact that *is* present. In long-context retrieval experiments, Liu et al. found that models often used information at either end more reliably than information in the middle. Moving a section lets you test that effect without changing its contents.

## Build It

```bash
cd code
python3 main.py
```

```text
no memory                          ~1062 tokens  dropped=-  answers=['nordic']
memory, early                      ~1094 tokens  dropped=-  answers=['copper, says why']
memory, last (near the question)   ~1094 tokens  dropped=-  answers=['copper, says why']
tight budget (catalogue dropped)   ~ 122 tokens  dropped=['Catalogue']  answers=['copper, says why']
very tight budget                  ~  72 tokens  dropped=['Catalogue', 'Product facts']  answers=['nordic']
```

`scripted()` makes the offline comparison repeatable. It recommends based on particular phrases in the messages. Compare these two rows to separate missing information from a failure to use information.

- **No memory.** The allergy is not in the window, so the "model" recommends the best seller.
- **Very tight budget.** The memory survives (priority 90), but the product facts (priority 80) are dropped. The model knows she is allergic to nickel, but not which kettle contains nickel. Keeping the memory was not enough. It needed the fact that makes the memory useful.

### Step 1: `Section` and `ContextBuilder`

`add(name, text, priority, order, role)` records a section only when it contains text. A customer with no saved profile doesn't get an empty memory heading.

Follow a section through `build()` in the order the code handles it.

1. Sort the sections by priority.
2. Pop the lowest until the total fits the budget.
3. Re-sort the survivors by order.
4. Make the messages: system sections become one system message with `## Name` headers, and user sections become the user message.

The report records the section names that survived, the ones removed, and their estimated size. That estimate uses the section text. It doesn't count generated headings, message formatting, or the model's actual tokenization.

### Step 2: One request, five contexts

`assemble()` keeps Priya's question fixed across five variants. At budget 200, look at the final prompt. The builder removes 60 lines of catalogue descriptions but keeps the product materials and the customer profile together.

### Step 3: Whole-section dropping is crude

Because a section is the unit of selection, you can predict what goes by comparing priorities. You can't keep one material detail from a section the builder has already removed.

At budget 90 the customer profile survives while the product sheet doesn't. The answer now depends on knowledge the prompt no longer supplies. Lessons 2, 3, and 9 explore smaller cuts, summaries, and compaction.

### Step 4: Measure with a real model

```bash
export AGENT_BASE_URL=http://localhost:11434/v1   # any OpenAI-compatible endpoint
export AGENT_MODEL=llama3.2
python3 main.py --live 3
```

The live comparison sends each layout three times at temperature 0.7. `judge()` uses kettle names and the word “nickel” as a rough score, so read the answers as well. Before running it, make a prediction for each change.

1. How often does "no memory" pick the Copper kettle anyway?
2. Does "memory, last" beat "memory, early"? With about 1,100 tokens, "lost in the middle" may not show at all. Try a catalogue ten times longer.
3. In "very tight budget", does the model guess that stainless steel contains nickel from its training, or does it need the product facts?

If two identical requests get different results, record both. If the model ignores a fact, check that the builder included it before changing where it sits.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are nine tests:

- the token estimate
- drop order
- layout by order
- empty sections
- which sections each budget drops
- memory position
- the scripted answer changing with the context

## Use It

| Tool | Where context assembly lives |
|------|------------------------------|
| LangChain | `ChatPromptTemplate` with `MessagesPlaceholder` for history and memory |
| LlamaIndex | `ChatMemoryBuffer` plus a retriever, combined by a chat engine |
| OpenAI Agents SDK | `instructions` (can be a function of the run context) plus `Session` history |
| Claude Code | `CLAUDE.md` files and auto-compaction decide what each request contains |
| Letta (MemGPT) | Explicit "core memory" blocks in the prompt, edited by the agent through tools |

In a framework, start at the point where the outgoing messages are assembled. For the kettle question, inspect whether both the profile and the product materials made it through, then check their order.

## Ship It

Use `outputs/skill-context-audit.md` to record the size, position, and priority of each section in an existing agent. Try a tighter budget and check whether related facts still reach the same request.

## Exercises

1. **Easy.** Add a "Recent orders" section with priority 85. At budget 90, which sections survive now?
2. **Medium.** Make the builder truncate the lowest-priority section to fit, instead of dropping it whole. Keep the head of the text and add a `[... truncated ...]` marker.
3. **Medium.** Give sections a `requires` field (`Customer memory` requires `Product facts`), so a section is dropped when something it depends on is dropped. Does that fix the last row, or make it worse?
4. **Hard.** Run `--live 10` with the catalogue repeated 10, 50 and 200 times, with the memory at order 10, 50 and 90. Plot how often the answer is "copper, says why". Do you see a "lost in the middle" curve with your model?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Context window | "What the model remembers" | The tokens sent in this one call, and nothing else |
| Context engineering | "Prompt engineering, but more" | Deciding what goes into the window, in what order, and what is dropped, for every call |
| Memory | "The agent remembers" | Text your code stored earlier and put back into the window |
| Priority | "Importance" | Which section survives when the budget is tight |
| Lost in the middle | "Long context is unreliable" | Facts in the middle of a long context are used less reliably than at the edges |

## Further Reading

- [Liu et al., Lost in the Middle: How Language Models Use Long Contexts (2023)](https://arxiv.org/abs/2307.03172)
- [Anthropic, Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Packer et al., MemGPT: Towards LLMs as Operating Systems (2023)](https://arxiv.org/abs/2310.08560)
