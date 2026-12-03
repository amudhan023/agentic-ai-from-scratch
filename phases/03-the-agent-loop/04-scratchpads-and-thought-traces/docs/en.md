# Scratchpads and Thought Traces

> Keep the facts the next turn needs in a scratchpad, and give readers an answer they can use.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 3 · Lessons 1–3
**Time:** ~40 minutes

## Learning Objectives

- Name three places an agent's reasoning can live: inline thoughts, a `think` tool, and a pinned scratchpad of notes.
- Keep a developer-only thought trace separate from the user-facing answer, and strip reasoning tags before display.
- Keep important facts available after old messages are trimmed, by pinning notes into the prompt.
- Measure whether a model actually uses these tools, and find out why when it doesn't.

## The Problem

To compare Everest and K2, the agent needs two heights, their difference, and a unit conversion. A native tool call can request either height without saying what it plans to do next. Text ReAct (Lesson 2) makes that plan visible in a `Thought:` line.

A short working note can help in two ways.

- The agent can record the steps still to do after the first lookup.
- A developer can check the model's stated plan against the calls it actually made.

A working note can also turn up in the final reply. Someone who asked for the height difference shouldn't have to pick the answer out of a paragraph of scratch work.

If the first lookup drops out of a shortened history, the agent still needs its value. Store the height separately so the next request can include it.

## The Concept

### Three places for reasoning

Where you keep a note determines who sees it and how long it stays available to the model.

| Where | How | Survives trimming? | Seen by user? |
|-------|-----|-------------------|---------------|
| **Inline** | Text the model writes in `content` next to its tool calls | Only while the message is kept | No (goes to the trace) |
| **Think tool** | `think(thought)`, a tool that does nothing and returns "ok" | Only while the message is kept | No |
| **Scratchpad notes** | `note(key, value)`, pinned into the system prompt every turn | **Yes** | No |

Anthropic's engineering blog describes a `think` tool for writing down a plan between calls. Its reported gains were strongest in long tool workflows with policies to follow.

### Two audiences

Use the trace to understand what the model wrote during the run. Use the answer to communicate the result. A trace records visible messages and tool requests. It can't tell you everything that happened inside the model.

| Audience | Gets | How |
|----------|------|-----|
| User | The answer | `for_user()` strips `<thinking>…</thinking>` and tidies whitespace |
| Developer | Every thought, with step number and source | `Scratchpad.trace`: a list of `Thought(step, source, text)` |

## Build It

Run the scripted mountain comparison and compare the three parts of the output.

```bash
cd code
python3 main.py
```

```text
thought trace (for developers):
  step 1  think   I need both heights in metres, the difference, then convert to feet.
  step 2  inline  Looking up Everest first.
  step 7  think   238 m difference; 780.84 ft. Plausible: about a quarter km.
  step 8  tag     Round to the nearest foot.

pinned notes: {'everest_m': '8849', 'k2_m': '8611'}

answer (for the user): Everest is about **781 ft** taller than K2 (8,849 m vs 8,611 m).
```

The four trace entries tell a developer which step produced each note. The pinned dictionary holds the two measurements, and the answer states their difference in feet.

With `keep_last=4`, the system message and task remain alongside a short tail of the conversation. Both heights remain available after the original lookups leave that tail.

### Step 1: `Scratchpad`

Each method gives the scratchpad a different job.

- `think()` appends to the trace and returns `"ok"`. It changes nothing else.
- `note()` stores a fact.
- `pinned()` renders all the notes as a `<notes>` block.

Both `think` and `note` are offered to the model as ordinary tools, with descriptions that say what they are for.

### Step 2: Notes pinned every turn

Before asking the model again, the loop builds the system message from `SYSTEM + pad.pinned()`. Trimming old conversation messages leaves the separate notes intact. In a deployed system, treat note values as data even when you reinsert them into a request.

In `test_notes_survive_trimming`, search the shortened conversation for “8849 metres”. That original observation is gone. The system message still carries `everest_m: 8849`.

`trim()` keeps the system message, the task, and the last *N* messages. It never starts the tail on a `tool` message. The reason: a tool result without the assistant call that requested it is rejected by most APIs.

### Step 3: Collecting the trace

Three sources feed `pad.trace`:

1. `think` calls.
2. Text written next to tool calls (called `inline`).
3. `<thinking>` tags anywhere in a reply (called `tag`).

`for_user()` removes the demo's marked-up scratch work from the final answer. Send the structured trace to the developer's debugging view (Phase 0 · Lesson 7). Tag removal alone can't recognize every possible piece of working text.

### Step 4: Does a real model use the think tool?

The scripted run checks that the tools work. To see whether a model chooses to use them, compare runs with and without the extra tool.

```bash
python3 main.py --trials 10      # llama3.2, temperature 0.8, notes off
```

```text
without think tool  correct 0/10  avg steps 2.0  think calls 0  successful lookups 0
with think tool     correct 0/10  avg steps 2.0  think calls 0  successful lookups 0
```

`llama3.2` never called `think`. And every single run took **exactly 2 steps**: one tool call, then an answer from memory. The tool call was often the calculator with words inside it, like `"Mount Everest height in feet - K2 height in feet"`. An earlier batch scored 1/10 with the tool and 0/10 without, with the same pattern.

The two-step pattern pointed to the chat template installed for this experiment. It rendered the tool list beside the last user message. A tool result ended the next request, so the schemas disappeared just when the model needed a second tool. Spending the first turn on `think` would have left neither height available.

### Step 5: Keep the tools visible

`keep_tools_visible(llm)` adds a short user turn after a tool result so the template renders the schemas again. The wrapper changes the outgoing request and leaves the saved transcript intact.

```bash
python3 main.py --trials 10 --reprompt
```

```text
without think tool  correct 0/10  avg steps 10.0  think calls 0  successful lookups 1
with think tool     correct 0/10  avg steps 10.0  think calls 0  successful lookups 2
```

The repeated calls show that the model could see the tools again. All runs reached the 10-step limit without using `think` or completing the comparison. Read the requested topic in the next trace.

```text
  lookup {"topic":"Mount Everest height vs K2 height"}
    <- no entry for 'Mount Everest height vs K2 height'. Try e.g. '
  lookup {"topic":"height of Mount Everest vs K2"}
  ...
  lookup {"topic":"K2 height"}
    <- 8611 metres
  lookup {"topic":"height of Mount Everest vs K2"}
```

Our `lookup` tool only matches exact topics. The model kept asking for both mountains in one query, and it kept repeating itself. Once, it followed the tool's hint (`Try e.g. 'K2 height'`) and got a real result. Then it went back to the combined query.

Three separate decisions affected this run.

1. **The think tool's value depends on the model.** This 3B model never used it in more than 30 runs where it was offered.
2. **A chat template can hide the tools after the first call.** Check yours before you blame the model.
3. **Fixing visibility exposed the next bottleneck:** a brittle exact-match tool, and a loop that repeats itself (these are Lesson 12's patterns). Every fix needs its own measurement.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are nine tests. They cover trace sources, clean answers, the think tool changing nothing, notes surviving trimming, trimming never starting on a tool result, disabled tools not being offered, `think` as an unknown tool when disabled, `keep_tools_visible` not touching the real history, and the answer checker.

## Use It

Compare where these systems put working notes and what a developer is allowed to inspect.

| Feature | Where you'll see it |
|---------|---------------------|
| Extended thinking | Claude models: reasoning blocks returned separately from the answer, with a token budget |
| Reasoning models | OpenAI o-series and GPT-5 reasoning: reasoning happens before the reply; summaries are optional |
| `<think>` tags | DeepSeek-R1, Qwen3 and other open models write reasoning in tags you strip before display |
| Think tool | Anthropic's documented pattern: a no-op tool for reasoning between tool calls |
| Scratchpad / memory tools | LangGraph state keys, OpenAI Agents SDK context, Claude memory tool |

If your provider exposes a reasoning summary or usage count, keep it separate from the final answer and account for its tokens. Use the calls and observations to verify the steps you can see.

## Ship It

Use `outputs/skill-agent-scratchpad.md` to add pinned facts, separate developer traces from answers, and inspect whether your chat template still presents the tools after a tool result.

## Exercises

1. **Easy.** Make `lookup` forgiving. Match when all the words of a stored topic appear in the request (`"height of K2"` contains `k2` and `height`). Re-run `--trials 10 --reprompt`. Does accuracy change?
2. **Medium.** Add a `plan(steps)` tool that stores a checklist in the scratchpad, and a `check(step)` tool. Pin the checklist with `[x]` and `[ ]` marks.
3. **Medium.** Add Lesson 12's watchdog to this loop. Does a nudge after repeated lookups help `llama3.2` find the right topic?
4. **Hard.** Run the trials against a hosted model with native reasoning (set `AGENT_BASE_URL` and `AGENT_MODEL`). Does it call `think`? Does `keep_tools_visible` matter for it?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Scratchpad | "Agent memory" | Notes the agent writes and reads back, kept outside the message history |
| Thought trace | "Reasoning log" | Every recorded thought, with step and source, for developers only |
| Think tool | "Reasoning tool" | A no-op tool whose call gives the model a place to reason between actions |
| Pinned context | "Sticky notes" | Content put back into the prompt every turn, so trimming cannot remove it |
| Chat template | "Prompt format" | How messages and tools become the model's token sequence; it decides what the model actually sees |

## Further Reading

- [Anthropic, *The "think" tool: enabling Claude to stop and think in complex tool use situations*](https://www.anthropic.com/engineering/claude-think-tool)
- [Anthropic, Extended thinking](https://docs.anthropic.com/en/docs/build-with-claude/extended-thinking)
- [Nye et al., *Show Your Work: Scratchpads for Intermediate Computation with Language Models* (2021)](https://arxiv.org/abs/2112.00114)
- [Ollama, Modelfile `TEMPLATE` reference](https://github.com/ollama/ollama/blob/main/docs/modelfile.md#template)
