# Episodic Memory

> A short record of Monday’s failed export can tell Tuesday’s agent which API version to try first.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 4 · Lesson 5; Phase 3 · Lesson 1
**Time:** ~50 minutes

## Learning Objectives

- Explain the difference between episodic memory (what happened) and the semantic and procedural memory of Lesson 7.
- Implement an episode store that records task, actions, outcome and a one-line lesson after every run.
- Implement retrieval scored by relevance, recency and importance, and explain why relevance must also be a floor.
- Show, with a test, that an agent with episodic memory avoids a mistake it made on an earlier run.

## The Problem

On Monday the operations agent tries to export the Q3 report. The export service returns `410 Gone` for `v1`, so the agent switches to `v2` and gets the file. On Tuesday it starts a new conversation and makes the same two calls. The first call costs a step, and an agent that gives up after the error may never finish the export.

The fix was already there in Monday's tool results. What Tuesday needs is a way to find that experience before choosing a version. A record of a particular event, including when it happened and how it ended, is called *episodic memory*. Generative Agents and Reflexion both explore how past experiences can inform later decisions.

## The Concept

### Three kinds of long-term memory

| Kind | Holds | Example | Lesson |
|------|-------|---------|--------|
| **Episodic** | Specific past events, with time and outcome | "On Monday the v1 export failed with 410; v2 worked" | 6 |
| **Semantic** | Facts, true regardless of when you learned them | "Priya is allergic to nickel" | 7 |
| **Procedural** | How to do things | "To export a report, use the v2 API" | 7 |

Keep the distinction in mind when reading the export example. Monday’s failure belongs in an episode. If many runs confirm the same fix, you might put “use v2” in the export procedure. Lesson 7 builds the store for those reusable instructions.

### An episode

| Field | Example |
|-------|---------|
| `task` | "Export the Q3 sales report to CSV." |
| `actions` | `export_report(v1) -> error: 410 Gone...`, `export_report(v2) -> ok` |
| `outcome` | success |
| `lesson` | "Avoid export_report(v1): it failed with 410 Gone. What worked: export_report(v2)." |
| `at` | hour 100 |
| `importance` | 6 (wasted one step on an error) |

The action log records what the agent tried. The lesson draws a conclusion from that log while the evidence is still available. Shinn et al. call this step *reflection* in Reflexion. Saving both lets a future run read a one-line suggestion and lets a reviewer check where it came from.

### Retrieval: three scores

Park et al. (Generative Agents) score each memory as a sum of three parts:

| Part | Computed as | Favours |
|------|-------------|---------|
| Relevance | Cosine between the task and the episode | Episodes about this kind of task |
| Recency | `decay ** hours since the episode` | Newer episodes; the world changes |
| Importance | Assigned when the episode is stored (here 1–10, scaled to 0–1) | Failures and costly runs over routine successes |

Try ranking an old report export alongside a recent password rotation. A high recency or importance score could put the rotation first, even though it offers no help with the report. That's why this example also checks relevance on its own.

## Build It

```bash
cd code
python3 main.py
```

```text
run 1 (Monday, hour 100): candidates scored as relevance + recency + importance
  2.01 = 0.31 + 0.90 + 0.80  'Rotate the database password' at hour 90
  1.29 = 0.62 + 0.37 + 0.30  'Export the Q2 sales report' at hour 0  recalled
  1.01 = 0.31 + 0.40 + 0.30  'Restart the billing worker' at hour 10
  -> 2 tool call(s), success
     export_report(v1) -> error: 410 Gone. The v1 export API was retired on 2026-01-31.
     export_report(v2) -> ok
     stored lesson (importance 6): Avoid export_report(v1): it failed with error: 410 Gone. The v1 export API was retired on 2026-01-31. What worked: export_report(v2).

run 2 (Tuesday, hour 124): candidates scored as relevance + recency + importance
  2.17 = 0.78 + 0.79 + 0.60  'Export the Q3 sales report to CSV.' at hour 100  recalled
  1.82 = 0.31 + 0.71 + 0.80  'Rotate the database password' at hour 90
  1.21 = 0.62 + 0.29 + 0.30  'Export the Q2 sales report' at hour 0  recalled
  0.93 = 0.31 + 0.32 + 0.30  'Restart the billing worker' at hour 10
  -> 1 tool call(s), success
     export_report(v2) -> ok
     stored lesson (importance 3): The straightforward approach worked; no special handling needed.
```

Follow the two runs in order. The scripted model starts with `v1` unless it sees the lesson telling it to use `v2`.

1. On Monday, “Rotate the database password” scores 2.01 overall. Its relevance is only 0.31, below the 0.4 cutoff, so it stays out of the prompt. A fresh, important event can be irrelevant to the task.
2. The older Q2 export does qualify. Back then the straightforward approach worked. That lesson gives the model no reason to avoid `v1`, so it needs two calls. At the end of the run it stores the specific error and the version that succeeded.
3. On Tuesday the Q3 episode is both relevant and recent. With Monday’s lesson in the prompt, the model takes one call. Compare the tool calls across the two runs to see exactly what recalling the episode changed.

### Step 1: `Episode` and `EpisodicMemory.add()`

Index the task text together with the lesson. A query can then match the original job or words from the fix. This offline example hashes words and pieces of words into a vector, so shared wording affects the score.

Pass the current hour in as `now`. With a clock the test controls, the difference between Monday and Tuesday is always exactly 24 hours.

### Step 2: `scores()` and `recall()`

Start with `scores()` when a surprising episode turns up. It returns the three component scores alongside the weighted total. For example, you can see whether age or importance pushed an otherwise weak match up the list.

Read that ranked list in `recall()`. Skip every episode below `min_relevance` and keep up to `k` of those that remain. When nothing meets the cutoff, an empty list is a useful result.

### Step 3: The run loop

`run()` does four things:

1. Recalls episodes.
2. Renders their lessons into the system prompt, under "What you learned on earlier runs".
3. Runs a normal tool loop (Phase 3).
4. Calls `finish()`, which reflects and stores a new episode.

Every run both reads and writes memory.

### Step 4: `reflect()`

To keep the two runs reproducible, this version writes the lesson using a rule. It takes the first failing action, adds the first successful action if one exists and increases importance when the log contains errors. A run with no recorded errors gets the routine lesson and a score of 3.

Exercise 3 tries a model-written lesson instead. Keep the evidence beside the suggestion: a writer can mistake a coincidence for the reason an action succeeded. Lessons 8 and 11 look at what deserves to stay in memory.

### Step 5: Try it live

```bash
export AGENT_BASE_URL=http://localhost:11434/v1
export AGENT_MODEL=llama3.2
python3 main.py --live
```

A real model runs both days with the real tool schema. The schema lists `v1` and `v2` as allowed values, so a model may pick either on Monday. Watch for:

1. Does it pick `v1` at all?
2. After a `410`, does it retry with `v2`, or give up?
3. On Tuesday, does it follow the lesson in its system prompt?

Small models often ignore notes in the system prompt. If yours does, try moving the lesson into the user message (Lesson 1: position matters).

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are ten tests:

- exponential recency
- the weighted sum
- newer beating older
- importance breaking ties
- the relevance gate
- the tool
- reflection
- the second run using the lesson
- a forgetful agent repeating the mistake
- rendering

## Use It

Look for two decisions in these systems. Which past experiences get stored, and which of them does the next run actually see?

| System | Episodic memory |
|--------|-----------------|
| Generative Agents (Park et al.) | Memory stream scored by recency, importance and relevance; periodic reflections |
| Reflexion (Shinn et al.) | Verbal self-reflection after failed attempts, stored and fed into the next attempt |
| LangGraph | Long-term `Store` with namespaces; episodes as items you write and search |
| Letta (MemGPT) | Recall memory (searchable past messages) plus archival memory |
| Mem0, Zep | Memory services that extract and retrieve user memories across sessions |

## Ship It

`outputs/skill-episodic-memory.md` is a skill that adds episodic memory to an agent. It covers:

- an episode schema
- a reflection step after each run
- retrieval with a relevance gate, ranked by recency and importance
- rendered lessons in the prompt
- a two-run test that proves the second run improves

## Exercises

1. **Easy.** Set `min_relevance=0` and rerun. Which lesson goes into Monday's prompt? Does `scripted()` still behave? Would a real model?
2. **Medium.** Run the task every day for 20 days. From Tuesday on, every run stores "the straightforward approach worked" with importance 3. When does the original v1 lesson stop being recalled, and what happens then? Fix it, for example by not storing routine successes, or by merging episodes with the same lesson.
3. **Medium.** Replace `reflect()` with a model call. Give it the task and the action log, and ask for a one-sentence lesson and an importance from 1 to 10. Compare its lessons with the rule-based ones over several runs.
4. **Hard.** Add an importance boost each time a recalled lesson leads to a successful run, and a penalty when the run fails anyway. Does memory get better over time, or do you get feedback loops?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Episodic memory | "It remembers past runs" | Stored records of specific past events: task, actions, outcome, time |
| Reflection | "Self-critique" | Turning an episode's raw log into a short lesson for next time |
| Recency | "Freshness" | A score that decays with time since the episode |
| Importance | "Salience" | A score assigned at write time; failures and costly runs score higher |
| Relevance gate | "Similarity threshold" | A minimum relevance a memory must pass before recency and importance count |

## Further Reading

- [Park et al., Generative Agents: Interactive Simulacra of Human Behavior (2023)](https://arxiv.org/abs/2304.03442)
- [Shinn et al., Reflexion: Language Agents with Verbal Reinforcement Learning (2023)](https://arxiv.org/abs/2303.11366)
- [Sumers et al., Cognitive Architectures for Language Agents (CoALA, 2023)](https://arxiv.org/abs/2309.02427)
- [LangGraph, Memory concepts](https://langchain-ai.github.io/langgraph/concepts/memory/)
