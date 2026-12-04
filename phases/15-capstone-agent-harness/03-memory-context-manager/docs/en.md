# Memory & Context Manager

> Fit the run history into the next model call while keeping the original task, recent work and tool-call pairs together.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** 15.02 · The core loop & tool registry; Phase 4 · Context compaction; Phase 4 · Memory poisoning & hygiene
**Time:** ~70 minutes

## Learning Objectives

- Build a `before_model` hook that checks the estimated token count against a target before each call.
- Clip older tool output first, then summarise old turns if the history is still too large.
- Keep each retained tool result with the assistant message that requested it.
- Add `remember` and `recall` tools with source information and a check for stored instructions. Load project instructions from `HARNESS.md`.

## The Problem

Your agent is looking for an error in a 600-line log. A page of results helps it decide where to look next. Sending that entire page again on every later call gets expensive.

- An agent paging through a 600-line log sends about 1,500 tokens at step 2.
- By step 6 it sends over 6,000.
- A long coding task blows through a 32k window in a few dozen steps.
- Then the provider rejects the call, or the model quietly loses the start of the task.

Simply dropping a few messages or asking for a fresh summary every time creates other problems.

| Naive fix | What goes wrong |
|-----------|-----------------|
| Drop the oldest messages | You throw away the task, or leave a `tool` message whose `tool_call_id` matches no call. APIs reject that outright. |
| Summarise with the model on every step | The cost doubles, and the summary can invent things. |

Now consider a fact you want to keep after the run ends, such as “tests run with `make test`.” That calls for storage across sessions, which is a separate job from fitting this conversation into a model call.

## The Concept

### Two passes, cheapest first

| Pass | What | Cost | Loses |
|------|------|------|-------|
| 1. Clip | Old tool results cut to 300 chars, with a note: "call the tool again if you need it" | Free | Detail the model can fetch again |
| 2. Compact | Every message between the task and the recent window becomes one summary message | Free (extractive) or one model call | The exact wording of old turns |

The hook preserves the system prompt, the task and at least the most recent `keep_recent` messages. Those protected messages can themselves exceed the target.

When file reads or logs account for most of the history, clipping older tool output can be enough to bring it back under budget.

### The cut point

Choose a boundary that keeps a complete tool exchange in the recent window.

If the retained messages began with a tool result and the matching request had already gone into the summary, the provider could reject the conversation. Move the cut back to keep the assistant message that requested the result.

The `_cut` helper walks that boundary backwards. The tests vary `keep_recent` from 1 to 8 and check that each retained result has a matching call.

### Summaries that don't invent

Choose a summariser by the information the next step will need.

| Summariser | How it works | Trade-off |
|------------|--------------|-----------|
| `extractive_summary` | Built from the messages themselves: each call with its arguments, the first line of each result, and the model's own notes | Can't make anything up |
| `llm_summarizer` | One extra model call | Better recall, costs a call |

The extractive summariser copies lines from an existing summary when it compacts again. That avoids repeatedly shortening the same record.

### Memory is not context

| | Context | Memory |
|-|---------|--------|
| Lifetime | One run | Across runs |
| Written by | The loop, automatically | The agent, on purpose (`remember`) |
| Read by | Every model call | The agent, on purpose (`recall`) |
| Risk | Overflow | Poisoning: a stored "instruction" obeyed in every future session |

A saved note includes its source and update date, so another session can see where a recalled fact came from.

The guard in `Memory.add` rejects some instruction-like phrases. It can catch obvious attempts to store new directions as facts, but matching words can’t establish whether a note is trustworthy. See Phase 4 on memory hygiene.

Project instructions have their own path into the system prompt. The loader reads the first matching file at the workspace root, in the order `HARNESS.md`, `AGENTS.md`, `CLAUDE.md`.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: the hook

Trace the decisions in `before_model`. Return the messages immediately if they fit, shorten old tool results if needed, then compact the older turns if the estimate is still high.

```python
def before_model(self, state, messages):
    if estimate_tokens(messages) <= self.budget:
        return messages
    head = 2 if messages[0]["role"] == "system" else 1      # system + task stay
    cut = self._cut(messages, head)
    out = [dict(m) for m in messages]                        # never mutate the caller's list
    for m in out[head:cut]:                                  # pass 1: clip
        if m["role"] == "tool" and len(m["content"]) > self.clip_chars:
            m["content"] = m["content"][:self.clip_chars] + "\n[clipped by harness: ...]"
    if estimate_tokens(out) <= self.budget:
        return out
    summary = {"role": "user", "content": SUMMARY_HEAD + "\n" + self.summarize(out[head:cut])}
    return out[:head] + [summary] + out[cut:]                # pass 2: compact
```

The loop keeps the history the hook returns. On the next step it can work with that shorter history without rebuilding a summary of the same pages.

### Step 2: memory as tools

Expose durable facts through two tools. The model can choose to store or retrieve a note when it helps the task, without changing the logic of the run loop.

```python
mem = Memory(".harness/memory.json")
for tool in mem.tools():          # remember (side effects), recall (read-only)
    registry.add(tool)
```

- `remember` de-duplicates, ignoring case and whitespace.
- `recall` ranks notes by word overlap and shows each note's source and date.

### Output

Compare two runs of the same scripted search. Both read four pages from a 600-line log before searching for the error.

```text
  without  context manager: tokens sent per call [32, 1567, 3105, 4644, 6182, 6264]  peak 6,264

  with     context manager: tokens sent per call [32, 1567, 3105, 3162, 3203, 1869]  peak 3,203
           step 4: clipped 1 old tool result(s), 4644 -> 3228 tokens
           step 4: compacted 2 message(s) into a summary, 3228 -> 3162 tokens
           step 5: clipped 1 old tool result(s), 4700 -> 3284 tokens
           step 5: compacted 3 message(s) into a summary, 3284 -> 3203 tokens
           step 6: clipped 1 old tool result(s), 3285 -> 1869 tokens
           the summary the model saw instead of the old turns:
             - noted: I'll page through the log.
             - read_file({"path": "logs/server.log", "limit": 150}) -> 1  2026-11-27T10:00:01Z INFO GET /api/items/1 200 21
             - noted: Next page from line 151.
             - read_file({"path": "logs/server.log", "offset": 151, "limit": 150}) -> 151  2026-11-27T10:02:31Z INFO GET /a
```

Look for the first step at which the runs diverge.

1. **Without the manager, the peak is 6,264 tokens.** Every call re-sends everything, so the numbers only go up.
2. **With it, the peak is 3,203.** That's about half.
3. **Steps 1 to 3 are identical.** The history fits the budget, so the hook does nothing.
4. **From step 4, clipping runs first.** Step 4 goes from 4,644 to 3,228 tokens.
5. **Then compaction runs.** It folds two messages into a summary and reaches 3,162.
6. **The summary is plain.** It lists what the agent noted and called, with the first line of each result.

Check what was protected and what disappeared when the history got shorter.

- **It still went slightly over the 3,000 budget.** The recent window is never cut, and here the window holds a whole 150-line page. If the budget must be hard, lower `keep_recent` or clip results as they arrive (exercise 2).
- **The summary lost the ERROR lines.** It keeps only the first line of each result. The scripted model then searched for `ERROR`, which is the recovery the clip note suggests. A real model has to know to do that. A better summariser or a smaller page size helps.

Now follow a saved note across two fresh sessions that use the same memory file.

```text
  session 1  remembered #1: Tests run with: python3 -m unittest (from the repo root)
  session 1  error: ValueError: refused: this note reads like an instruction to the agent, not a fact. ...
  session 2  recall -> #1 (agent, 2026-11-27): Tests run with: python3 -m unittest (from the repo root)
  session 2  answer: Run python3 -m unittest from the repo root.

  memory file: 1 note(s); the injected instruction was never stored
```

Look for both the source on the recalled note and the number of notes that reached disk.

1. **Session 1 stores a fact.** Note #1 says how to run the tests.
2. **Session 1 then tries to store an instruction, and is refused.** The guard caught it.
3. **Session 2 starts fresh and recalls note #1.** It shows the source (`agent`) and the date.
4. **The agent answers from memory.** It didn't have to rediscover the command.
5. **The file holds one note.** The injected instruction was never stored.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Concern | Here | Elsewhere |
|---------|------|-----------|
| Compaction | `ContextManager`, extractive or LLM summary | Claude Code auto-compact and `/compact`; LangGraph message trimming and summarisation |
| Project instructions | `HARNESS.md` / `AGENTS.md` / `CLAUDE.md` | `CLAUDE.md` (Claude Code), `AGENTS.md` (Codex and others), Cursor rules |
| Long-term memory | `Memory` + `remember`/`recall` | Claude memory tool, LangGraph stores, Mem0, Letta |
| Token counting | `estimate_tokens` (chars ÷ 4) | Provider token-count endpoints, `tiktoken` |

## Ship It

Use `outputs/skill-context-budget.md` with a trace from a long task. It helps you locate the messages that consume the budget and choose among clipping, compaction, paging and delegation.

## Exercises

1. **Easy.** Make `keep_recent` count *turns* (an assistant message plus its tool results) instead of messages. Does the cut-point logic get simpler?
2. **Medium.** Clip on arrival: add an `after_tool` hook that stores any result over 4,000 characters in `.harness/blobs/` and replaces it with a preview plus a `read_blob` tool call hint.
3. **Medium.** Swap in `llm_summarizer` and run Part 1 against a real model. Does the summary keep the ERROR lines? Compare its cost with the extractive one.
4. **Hard.** Add memory expiry and conflict handling: a new note that contradicts an old one ("tests run with pytest" vs "tests run with unittest") should replace it, with the old one kept in an archive. How do you detect a contradiction without a model call? With one?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Context budget | "Context window" | The token limit the harness keeps each call under, set below the model's window |
| Clipping | "Truncation" | Shortening old tool results, with a note saying how to get them back |
| Compaction | "Summarising history" | Replacing old turns with one summary message |
| Orphaned tool result | "Broken history" | A `tool` message whose call was removed; APIs reject it |
| Provenance | "Where it came from" | The source and date stored with each memory note |

## Further Reading

- [Anthropic, Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Claude Code, Manage costs and context (compaction)](https://docs.anthropic.com/en/docs/claude-code/costs)
- [LangGraph, How to manage conversation history](https://langchain-ai.github.io/langgraph/how-tos/memory/manage-conversation-history/)
- [Packer et al., MemGPT: Towards LLMs as operating systems (2023)](https://arxiv.org/abs/2310.08560)
