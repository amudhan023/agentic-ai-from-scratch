# Semantic & Procedural Memory

> Keep one current value and its source for each fact, and load the steps of a procedure only when the task needs them.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 4 · Lessons 1 and 6
**Time:** ~50 minutes

## Learning Objectives

- Implement a fact store keyed by (subject, attribute), with a source and a time on every fact, and explicit rules for when a new value replaces an old one.
- Explain why a fact store looks facts up by key, while episodic memory searches by similarity.
- Implement procedural memory with progressive disclosure: an index of one-line descriptions always in the prompt, full bodies loaded only for the task at hand.
- Measure the token cost of loading every procedure versus disclosing them on demand.

## The Problem

Priya said she was vegetarian in January. In March she says she is now vegan. If you search her old conversations for “diet,” both messages might score well. That's helpful if you're asking what changed. For tonight's recipe you need the current answer.

The source matters too. Priya told you she lives in Mumbai. A background job infers Pune from a delivery address. Making whichever message arrived last the new fact would discard the stronger evidence.

A recipe also needs instructions. The agent might know how to export a report, refund an order or triage an incident, but including all those steps in a dinner request makes the right procedure harder to find. We'll hand it the relevant facts and a short index of procedures, then load the recipe instructions.

## The Concept

### Look up a fact by subject and attribute

| Field | Example | Why |
|-------|---------|-----|
| `subject` | priya | Who or what the fact is about |
| `attribute` | diet | Which property; together with subject, the key |
| `value` | vegan | The current value |
| `source` | user_stated | How we know: decides what can overwrite it |
| `at` | t=5 | When we learned it |
| `history` | vegetarian (t=1) | Previous values, kept for audit and "you used to..." |

Use the pair `(priya, diet)` to find the record whenever the diet changes. You can read its current value for the recipe and inspect its history to see which earlier value it replaced. This gives the structured summary from Lesson 3 a life beyond one session.

### Rules for change

Every write returns one of four results, and the rules are explicit:

| Result | When |
|--------|------|
| `added` | No fact with this key yet |
| `same` | Same value; refresh the time, keep the stronger source |
| `rejected` | The new source is weaker than the stored one (an inference cannot overwrite what the user said) |
| `superseded` | Otherwise: the new value wins, and the old one moves to history |

For these personal preferences the example ranks `user_stated > tool_verified > inferred`. That explains why a guess about a delivery address cannot change Priya’s city. Pick the source order for the kind of fact you store and test what happens when sources disagree.

### Procedural memory: progressive disclosure

| Part | Always in the prompt? | Size |
|------|----------------------|------|
| Index: name + one-line description of every procedure | Yes | One line each |
| Body: the full steps of one procedure | Only when the task triggers it | As long as it needs to be |

This is how Claude's Agent Skills work. The model always sees each skill's name and description, and reads the full `SKILL.md` only when a task needs it. The `outputs/` artifact of every lesson in this course is a skill built this way.

In this example a word in the request selects a procedure. Other options include comparing the request with embeddings of procedure descriptions (Lesson 5) or letting the model request a named procedure from a tool.

### Where procedures come from

A procedure can start as an observation in an episode. In Lesson 6 one export succeeded after the agent switched to v2. When repeated runs confirm that behavior, write the version choice into `export_report` so future callers don't have to rediscover it.

## Build It

```bash
cd code
python3 main.py
```

```text
semantic memory, write log:
  added      priya.diet = 'vegetarian' (user_stated, t=1)
  added      priya.city = 'Mumbai' (user_stated, t=2)
  rejected   priya.city = 'Pune' (inferred, t=3)
  added      priya.allergy = 'nickel' (user_stated, t=3)
  superseded priya.diet = 'vegan' (user_stated, t=5)
  same       priya.diet = 'vegan' (inferred, t=6)
  added      priya.phone = '+91 98200 00000' (tool_verified, t=6)

current facts about priya:
  allergy  nickel           user_stated   t=3
  city     Mumbai           user_stated   t=2
  diet     vegan            user_stated   t=6; was vegetarian (user_stated, t=1)
  phone    +91 98200 00000  tool_verified t=6

procedural memory for task: 'Can you suggest a dinner recipe for me?'
  selected: ['recommend_recipe']
  all bodies, always:          ~ 267 tokens
  index + selected body only:  ~ 131 tokens
```

The demo then prints the full system prompt the model would receive: the four current facts, the six-line procedure index, and the body of `recommend_recipe`.

Read the write log line by line:

- The inferred city "Pune" was **rejected**. Priya said Mumbai herself.
- Her diet was **superseded** when she said "vegan", and the old value went to history.
- A later inference that she is vegan was **same**. It agrees, so it only refreshes the time.

In this example the six full procedures take about 267 tokens. The six-line index plus the selected recipe steps take about 131. Adding another procedure costs one index line on unrelated tasks. Its full text costs tokens only when that procedure is selected.

### Step 1: `FactStore.write()`

Normalize the subject and attribute to lowercase so two spellings of the same key reach the same record. Compare its current value and source with the incoming pair. An agreeing update can refresh the timestamp and strengthen the source. A different value from a strong enough source moves the previous value to history.

Every outcome goes in the write log, including a rejected guess. If someone asks why the city still says Mumbai, you can point to the original source and what happened to the proposed change.

### Step 2: `FactStore.render()`

To build the prompt, supply the subjects involved in this conversation. The store looks up their current facts and lists each value and source under “Known facts.” No similarity ranking is needed.

Scan those lines as if you were about to send the recipe request. Priya’s diet and allergy affect the suggestion. Her phone number doesn't. Exercise 1 narrows the render step so it can select attributes as well as subjects.

### Step 3: `ProcedureStore`

First read the index the model will see, with one description per procedure. Then follow `select()`: it splits the request into lowercase words and selects each procedure whose triggers overlap those words. More than one body can match.

Compare `render(task)` with `render(task, disclose=False)`. The first prints the index followed by the selected bodies. The second prints all bodies. The token estimates in the demo measure those exact strings.

### Step 4: Ask a real model

```bash
export AGENT_BASE_URL=http://localhost:11434/v1
export AGENT_MODEL=llama3.2
python3 main.py --live
```

This sends the assembled prompt and prints the answer. Check it against the procedure:

1. Does the recipe respect "vegan", not the old "vegetarian"?
2. Does it say which constraint it respects (step 2 of the procedure)?
3. Does it mention cookware, and if so, avoid nickel?

Then delete the procedure body from the prompt and compare.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are ten tests:

- added, same and superseded with history
- a weaker source rejected
- a stronger or equal source winning
- a same-value write upgrading the source
- rendering only the requested subjects
- trigger selection
- index always, bodies only when selected
- the token saving
- replacing a procedure by name
- the full prompt

## Use It

When comparing a memory system with this demo, check where current facts live and how the agent discovers procedures it can load.

| System | Semantic memory | Procedural memory |
|--------|-----------------|-------------------|
| LangGraph / LangMem | Profile documents and collections in the `Store`, updated by a memory manager | Prompt optimisation that rewrites instructions from feedback |
| Letta (MemGPT) | Editable "core memory" blocks (e.g. `human`, `persona`) | Tool rules and the system prompt |
| Mem0 | Extracted facts with add/update/delete decisions | Not its focus |
| Claude Agent Skills | (CLAUDE.md for project facts, Lesson 10) | Skills: name and description always loaded, `SKILL.md` body on demand |
| ChatGPT memory | Saved facts about the user, editable in settings | Custom instructions |

## Ship It

`outputs/skill-fact-and-procedure-memory.md` is a skill that sets up:

- a keyed fact store with source ranks and supersede rules
- an audit log
- a procedure library with an always-visible index and bodies loaded on demand

## Exercises

1. **Easy.** Give `render()` an `attributes` argument, and let each procedure declare which attributes it needs (`recommend_recipe` needs diet and allergy). Rebuild the prompt. Is the phone number gone?
2. **Medium.** Priya really did move to Pune, and says so a month later. Trace what `write()` does. Now an inference says she lives in Delhi. What should happen? Add an expiry for inferred facts.
3. **Medium.** Replace trigger words with an embedding search over procedure descriptions (Lesson 5). Which tasks does each method get wrong?
4. **Hard.** Write `distill(episodes)`. When the same lesson appears in three or more successful episodes of one task, add it as a step to that task's procedure (or create one). How do you stop one bad lesson from becoming a permanent rule?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Semantic memory | "Facts about the user" | Stored facts, independent of when they were learned, looked up by key |
| Procedural memory | "Skills", "playbooks" | Stored knowledge of how to do things: steps, rules, tool usage |
| Supersede | "Update" | Replace a fact's value and move the old value to history |
| Source rank | "Trust level" | An ordering of how facts were learned, used to decide what may overwrite what |
| Progressive disclosure | "Load on demand" | Always show a short index; load the full content only when it is needed |

## Further Reading

- [Sumers et al., Cognitive Architectures for Language Agents (CoALA, 2023)](https://arxiv.org/abs/2309.02427)
- [Anthropic, Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
- [LangMem, Core concepts: semantic, episodic and procedural memory](https://langchain-ai.github.io/langmem/concepts/conceptual_guide/)
- [Wang et al., Voyager: An Open-Ended Embodied Agent with Large Language Models (2023)](https://arxiv.org/abs/2305.16291), a growing library of skills as code
