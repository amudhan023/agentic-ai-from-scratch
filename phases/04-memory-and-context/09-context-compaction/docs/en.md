# Context Compaction

> Before shortening a long tool history, identify the exact facts the agent will need to finish its job.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 4 · Lessons 2 and 3; Phase 3 · Lessons 4 and 11
**Time:** ~45 minutes

## Learning Objectives

- Implement two compaction strategies for agent runs: clearing old tool results, and replacing the middle of the history with a handoff note.
- Keep a compacted history valid: no tool results without their calls, the task pinned, recent steps verbatim.
- Measure size, validity and recall of needed facts for each strategy, and explain why "it fits" is not success.
- Decide when to compact automatically, and in what order.

## The Problem

A nightly import fails. The agent reads a 40-line config, checks a log with 60 lines of filler, opens ten source files with 45 lines each and searches five packages. After 20 steps the recorded history takes roughly 14,600 tokens. The demo's context window holds 8,000.

To continue, the agent needs a few details buried near the beginning. The database uses port `5433`. The failure is at `dates.py:88`, where the code expects `'%d/%m/%Y'` and the data uses ISO dates. Dropping the early turns would clear space and remove the evidence for the fix.

*Compaction* means shortening the history that goes into the next model call. With big tool outputs you can reclaim thousands of tokens at once. We'll check what survives by looking for those three details after each change.

## The Concept

### Two tools

| Strategy | What it does | Model calls | Keeps |
|----------|--------------|-------------|-------|
| **Clear old tool results** | Replaces the content of old tool results with a stub: `[cleared: read_file({"path": "config.yaml"}) returned 2652 characters. Call the tool again if you need it.]` | 0 | Every call (what was done), the newest results |
| **Handoff note** | Replaces everything between the task and the last few steps with one note: goal, actions, notes, open items | 1 | Whatever the note writer chose to write down |

After clearing, the model can see which call read `config.yaml` and request it again. The file's contents may have changed by then. This is similar to clearing old tool results with Anthropic's server-side context editing.

Think of a handoff as a note to the next engineer on call. It should say what the agent was trying to do, what it found and where to continue. A command such as Claude Code’s `/compact` serves a similar purpose.

### What must survive any compaction

| Keep | Why |
|------|-----|
| System prompt and task | Pinned: who the agent is, what it is doing |
| Whole units only | A tool result without its call is an invalid request (Lesson 2) |
| The last few steps verbatim | The model is in the middle of something |
| Specific values | Ports, file:line, formats, ids, exactly as found; paraphrased values are wrong values |

### The order matters

A writer working from the full history can inspect the config for the port. Give it a cleared history and it sees a stub in place of that early result. Values may still be available elsewhere, for example in the arguments to the agent’s `note` tool from Phase 3 · Lesson 4. Decide when to write the handoff with those evidence sources in mind.

## Build It

```bash
cd code
python3 main.py
```

```text
recorded run: 42 messages; window 8000 tokens; needed later: ['db port', 'failing line', 'bad format']

no compaction             42 msgs  ~14591 tokens  OVER WINDOW valid=True  recall=['db port', 'failing line', 'bad format']
clear old tool results    42 msgs  ~ 3294 tokens  fits        valid=True  recall=[]
handoff note               9 msgs  ~ 2174 tokens  fits        valid=True  recall=['failing line', 'bad format']
clear, then note           9 msgs  ~ 2245 tokens  fits        valid=True  recall=['failing line', 'bad format']

automatic at 70% of the window, clear_first=True: cleared old tool results -> ~3294 tokens; recall=[]

automatic at 70% of the window, clear_first=False: compacted with a handoff note -> ~2174 tokens; recall=['failing line', 'bad format']
```

![Tokens in context for four strategies against an 8,000-token window, and which of three needed facts survive each: no compaction overflows, clearing keeps none, the handoff note keeps two](assets/compaction.svg)

Start at the baseline. The unmodified 42-message run is valid but exceeds the window. Each compacted version fits. Now compare the recall column.

1. Clearing long results cuts the estimated token count by 77%. The recall checker finds none of its three target strings in message *content*. It doesn't inspect tool-call arguments. The saved `note()` arguments still contain the failing line and format, even though that row prints an empty list.
2. The offline handoff writer copies those arguments into the note text, so the check now finds two facts. For the config result it copies only the first nonempty line, `db:`, which leaves out the port below it.
3. With a 70% threshold and clearing first, the cleared history already fits. The automatic policy stops without writing a handoff. In this run, a perfectly valid prompt still leaves the agent without the port in the original config output.

### Step 1: `recorded_run()`

Compare strategies against one fixed sequence of 20 calls and results. `NEEDED` maps each named fact to an exact string. `recall()` searches message content for those strings. This is a repeatable check of what appears in the text; it doesn’t test whether a model would interpret or use it correctly.

### Step 2: `clear_tool_results()`

Keep the newest `keep_last` results untouched. For each older result longer than 80 characters, substitute a short message naming the call and giving the original result length. The assistant call and its ID still match the result, so the model can identify what it read.

The function builds a new history and copies each message it changes. Keep the original in the trace if you need to investigate what happened later.

### Step 3: `compact()`

1. Split the history into units.
2. Keep the first two units (system and task).
3. Pass the middle to a summarizer.
4. Insert the note as one user message.
5. Keep the last `keep_units` units verbatim.

Keeping the call and its results together avoids cutting a valid exchange in half. The demo also checks the output structure so you can test this separately from the token estimate.

### Step 4: The note writers

`offline_note()` is deterministic. It writes the goal, one line per action with the first line of its result, and every `note()`. It reads only what is in the messages it gets, like a model would.

`llm_note()` asks a real model, with instructions to copy every specific value exactly:

```bash
export AGENT_BASE_URL=http://localhost:11434/v1
export AGENT_MODEL=llama3.2
python3 main.py --live
```

In the "handoff note" row and in `clear_first=False`, the live writer sees the full results, so it can find the port in the config file. Does it?

Look at the "clear, then note" row too. No writer can recover what clearing removed.

Then read the note itself and look for values copied wrongly. `5432` instead of `5433` is an easy slip: 5432 is the PostgreSQL default, and the config file mentions both.

### Step 5: `auto_compact()`

This is what a loop runs before each model call:

- Under the threshold: nothing happens.
- Over it, with `clear_first=True`: it clears, and writes a note only if the history is still too big.
- Over it, with `clear_first=False`: it writes a note straight away.

If later steps will depend on a value you can't easily fetch again, give the writer the full result before clearing it. Compare the handoff with the source to see whether it captured that value.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are twelve tests:

- the recorded run
- validity
- clearing: what is kept, no mutation, short results untouched, total loss of needed facts
- compaction: shape, validity, what the note keeps and loses, nothing to compact
- the live note prompt
- automatic compaction in both orders

## Use It

| Tool | Compaction |
|------|------------|
| Claude Code | Auto-compact near the context limit; `/compact [instructions]` to compact by hand and say what to keep |
| Anthropic API | Context editing: clear old tool results server-side when a threshold is crossed |
| OpenAI Codex CLI | `/compact` summarises the conversation to free context |
| LangGraph | `SummarizationNode` / custom nodes that trim or summarise message state |
| OpenHands | Condensers that summarise or drop old events |

The best results come from agents that write things down as they go: notes, a progress file, a TODO list (Lesson 10). Compaction then has less to rescue.

## Ship It

`outputs/skill-context-compaction.md` is a skill that adds compaction to an agent loop. It covers:

- a threshold
- a handoff-note prompt that copies values exactly
- clearing only after the note is written
- unit-safe splitting
- a recall test with planted facts

## Exercises

1. **Easy.** Add a `note()` call for the port at step 1 of `recorded_run()`. Which strategies now recall all three facts?
2. **Medium.** Make `offline_note()` keep any result line that contains a digit and a colon or an `=`. Does it find the port? How long is the note now?
3. **Medium.** Implement the production order: `auto_compact` writes the note from the full history, then clears every tool result older than the note. Measure tokens and recall.
4. **Hard.** Run `--live` five times. For each run, check every value in the note against the recorded run. Count values copied exactly, values changed (5433 to 5432), and values invented. What does that tell you about trusting a note without checking it?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Compaction | "Summarise the context" | Shrinking a run's history while keeping it valid and keeping what the run still needs |
| Tool-result clearing | "Context editing" | Replacing old tool outputs with short stubs, keeping the calls |
| Handoff note | "Summary" | A note written for the agent that continues: goal, actions, exact values, open items |
| Threshold | "Auto-compact" | The fraction of the window at which the loop compacts before the next call |
| Recall of needed facts | "Did it remember" | Whether the specific values the run still depends on are in the compacted context |

## Further Reading

- [Anthropic, Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Anthropic, Context editing (docs)](https://docs.anthropic.com/en/docs/build-with-claude/context-editing)
- [Claude Code, Managing costs and context: compaction](https://docs.anthropic.com/en/docs/claude-code/costs)
- [Packer et al., MemGPT: Towards LLMs as Operating Systems (2023)](https://arxiv.org/abs/2310.08560)
