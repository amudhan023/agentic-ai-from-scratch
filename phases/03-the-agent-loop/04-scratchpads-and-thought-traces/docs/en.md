# Scratchpads and Thought Traces

> Reasoning is for the agent and for you. The user gets the answer. Decide where each thought lives, and check the model can actually use it.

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

In ReAct (Lesson 2), every step starts with a written `Thought:`. Native tool calling does not require one. A model can jump straight from the question to a tool call with no visible reasoning.

That is efficient, but you lose two things:

- **The model loses a place to plan.** For example: "I need both heights, then the difference, then feet."
- **You lose the record of *why* it did what it did.** You need that record most when something goes wrong.

The opposite failure is just as common. Reasoning leaks into the answer. The user asks a simple question and gets back: "<thinking>Round to the nearest foot.</thinking> Everest is about 781 ft taller".

Long runs add a third problem. Lesson 11 trims old messages to save tokens. Say the Everest height was looked up at step 2, and step 2 has since been trimmed. The agent has now forgotten the number. It will look it up again, or worse, guess.

So we have three questions to answer. Where do thoughts go? Who gets to see them? And how do we keep the important facts alive?

## The Concept

### Three places for reasoning

An agent can keep its reasoning in three different places. They differ in one important way: whether the reasoning survives when old messages are trimmed.

| Where | How | Survives trimming? | Seen by user? |
|-------|-----|-------------------|---------------|
| **Inline** | Text the model writes in `content` next to its tool calls | Only while the message is kept | No (goes to the trace) |
| **Think tool** | `think(thought)`, a tool that does nothing and returns "ok" | Only while the message is kept | No |
| **Scratchpad notes** | `note(key, value)`, pinned into the system prompt every turn | **Yes** | No |

The `think` tool idea comes from Anthropic's engineering blog. The idea: give the model an explicit, cheap place to stop and reason between tool calls. It helped most in long tool chains where the model had policies to follow.

### Two audiences

The same reasoning has two possible readers, and they should see different things.

| Audience | Gets | How |
|----------|------|-----|
| User | The answer | `for_user()` strips `<thinking>…</thinking>` and tidies whitespace |
| Developer | Every thought, with step number and source | `Scratchpad.trace`: a list of `Thought(step, source, text)` |

## Build It

Run the demo first:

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

Three things are visible here. The developer sees four thoughts, each tagged with a step and a source. The pinned notes hold both heights. And the user sees only a clean answer.

The demo runs with `keep_last=4`, so the model sees only the last four messages. Even so, both heights stay in view, because they are pinned as notes.

### Step 1: `Scratchpad`

The `Scratchpad` class has three small methods:

- `think()` appends to the trace and returns `"ok"`. It changes nothing else.
- `note()` stores a fact.
- `pinned()` renders all the notes as a `<notes>` block.

Both `think` and `note` are offered to the model as ordinary tools, with descriptions that say what they are for.

### Step 2: Notes pinned every turn

Before each model call, the loop rebuilds the system message as `SYSTEM + pad.pinned()`. You can trim the message history however you like, because the notes are re-rendered from the scratchpad on every turn.

`test_notes_survive_trimming` proves it. In the trimmed view, the looked-up text "8849 metres" is gone, but `everest_m: 8849` is still in the system prompt.

`trim()` keeps the system message, the task, and the last *N* messages. It never starts the tail on a `tool` message. The reason: a tool result without the assistant call that requested it is rejected by most APIs.

### Step 3: Collecting the trace

Three sources feed `pad.trace`:

1. `think` calls.
2. Text written next to tool calls (called `inline`).
3. `<thinking>` tags anywhere in a reply (called `tag`).

The final answer then passes through `for_user()`. The trace is for logs, tracing (Phase 0 · Lesson 7) and debugging. It never goes to the user.

### Step 4: Does a real model use the think tool?

The mechanics are code, so tests can prove they work. Whether a *model* makes good use of them is a different question. Let's measure it:

```bash
python3 main.py --trials 10      # llama3.2, temperature 0.8, notes off
```

```text
without think tool  correct 0/10  avg steps 2.0  think calls 0  successful lookups 0
with think tool     correct 0/10  avg steps 2.0  think calls 0  successful lookups 0
```

`llama3.2` never called `think`. And every single run took **exactly 2 steps**: one tool call, then an answer from memory. The tool call was often the calculator with words inside it, like `"Mount Everest height in feet - K2 height in feet"`. An earlier batch scored 1/10 with the tool and 0/10 without, with the same pattern.

"Exactly 2 steps every time" is a clue, not a coincidence. Lesson 11 found the cause in the `llama3.2` chat template. The template lists the tools only next to the **last user message**. After the first tool result, the last message is a tool message, so the model sees no tools at all. Every run gets one turn in which tools are visible. If the model spent that turn on `think`, it would never call a real tool.

### Step 5: Keep the tools visible

`keep_tools_visible(llm)` wraps the model. When the last message is a tool result, it adds one user turn: "Continue: call another tool, or give the final answer." This is added to **the request only**, not to the stored history.

```bash
python3 main.py --trials 10 --reprompt
```

```text
without think tool  correct 0/10  avg steps 10.0  think calls 0  successful lookups 1
with think tool     correct 0/10  avg steps 10.0  think calls 0  successful lookups 2
```

The fix worked mechanically. The model kept calling tools, and every run used its whole 10-step budget. But it still never called `think`, and it still never got the answer. A transcript shows why:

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

Put the findings together. They stack on top of each other:

1. **The think tool's value depends on the model.** This 3B model never used it in more than 30 runs where it was offered.
2. **A chat template can hide the tools after the first call.** Check yours before you blame the model.
3. **Fixing visibility exposed the next bottleneck:** a brittle exact-match tool, and a loop that repeats itself (these are Lesson 12's patterns). Every fix needs its own measurement.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are nine tests. They cover trace sources, clean answers, the think tool changing nothing, notes surviving trimming, trimming never starting on a tool result, disabled tools not being offered, `think` as an unknown tool when disabled, `keep_tools_visible` not touching the real history, and the answer checker.

## Use It

You will see the same ideas under different names in production systems:

| Feature | Where you'll see it |
|---------|---------------------|
| Extended thinking | Claude models: reasoning blocks returned separately from the answer, with a token budget |
| Reasoning models | OpenAI o-series and GPT-5 reasoning: reasoning happens before the reply; summaries are optional |
| `<think>` tags | DeepSeek-R1, Qwen3 and other open models write reasoning in tags you strip before display |
| Think tool | Anthropic's documented pattern: a no-op tool for reasoning between tool calls |
| Scratchpad / memory tools | LangGraph state keys, OpenAI Agents SDK context, Claude memory tool |

If a model has built-in reasoning, you mostly need the *trace* half of this lesson. Log the reasoning separately. Never show raw reasoning to users. And budget its tokens.

## Ship It

`outputs/skill-agent-scratchpad.md` is a skill that adds a scratchpad to an agent. It covers pinned notes, a developer-only thought trace, answer cleaning, and a check of how the chat template renders tools.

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
