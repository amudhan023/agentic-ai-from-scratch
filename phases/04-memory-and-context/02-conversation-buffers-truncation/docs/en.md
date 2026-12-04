# Conversation Buffers & Truncation

> Keep recent messages within budget while preserving the tool requests and results that belong together.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 4 · Lesson 1; Phase 2 · Lesson 3
**Time:** ~40 minutes

## Learning Objectives

- Compare keeping every message, slicing the latest messages, trimming at a safe boundary, and using a token budget.
- Group an assistant's tool request with all of its results before cutting history.
- Build a token window that reserves space for pinned messages and marks a gap in the conversation.
- Check the shortened history for missing tool calls, missing results, and forgotten user facts.

## The Problem

Arjun gives you his name and trip budget at the start of a planning chat. Several weather lookups later, he asks what you remember. Sending every message preserves his details, but the input gets more expensive as the trip plan grows (Phase 3 · Lesson 11).

You might try `history[-12:]` to keep the bill down. Check two things before sending that shortened history.

1. **It forgets the user.** People give their name, goal and constraints in the first message. A sliding window drops exactly that message first.
2. **It breaks the request.** If the slice starts on a tool result, the result answers a tool call that is no longer there. OpenAI-compatible APIs reject that with an HTTP 400 error. Some local servers accept it silently, and the model reads a weather report that answers nothing.

## The Concept

### Four strategies

| Strategy | Keeps | Cost | Fails by |
|----------|-------|------|----------|
| Keep all | Everything | Grows every turn | Running out of window and money |
| Last N (naive) | System + last N messages | Flat | Forgetting the start; orphaning tool results |
| Last N (safe) | System + last N, never starting on a tool result | Flat | Forgetting the start |
| Token window | System + pinned messages + newest whole units that fit | Flat, in tokens | Forgetting the middle (on purpose) |

### Messages come in units

Start by deciding what must stay together. For the message format in this lesson, treat each of the following as one **unit**.

| Unit | Messages | Rule |
|------|----------|------|
| Plain turn | one `user` or `assistant` message | Can be dropped alone |
| Tool exchange | one `assistant` message with `tool_calls`, then one `tool` message per call | Keep all of it or none of it |

In this chat format, each tool result refers to the assistant's request through `tool_call_id`. If the slice starts on the weather forecast but loses the call that requested it, the history no longer forms a valid request.

### Count in tokens, not messages

A weather tool could return one line or several pages. Both look like one message to a count-based policy. A token estimate lets you make a choice based on the space each unit actually needs.

### Pin, then fill from the newest

Reserve space for the parts you need, then work back from the latest conversation.

1. **Pin** the system prompt and the first user message. They hold who the agent is and what the user wants.
2. **Fill** from the newest unit backwards, until the next unit would not fit.
3. **Mark** the gap with a short message ("[14 earlier messages were removed to save space]"). The model then knows the history is incomplete, and does not invent what was in it.

## Build It

```bash
cd code
python3 main.py
```

```text
conversation: 36 messages, ~1072 tokens

keep all            36 msgs  ~ 1072 tokens  valid
                   answer: You're Arjun, and your budget is 1,500 euros.
last 13 (naive)     14 msgs  ~  408 tokens  INVALID: message 1: tool result call_7 has no matching tool call
                   answer: Sorry, I don't have your name or budget in this conversation. Could you remind me?
last 13 (safe)      13 msgs  ~  382 tokens  valid
                   answer: Sorry, I don't have your name or budget in this conversation. Could you remind me?
token window 600    20 msgs  ~  582 tokens  valid
                   answer: You're Arjun, and your budget is 1,500 euros.
```

The scripted model answers even the invalid histories so you can inspect their contents. Read the validity column separately. A provider that validates tool-call history can reject a request before generating any reply.

### Step 1: `groups()` and `validate()`

`groups()` places consecutive tool results in the same unit as the preceding assistant call. If the input is well formed, keeping or dropping that whole unit preserves the relationship.

`validate()` tracks pending call IDs. A result with no pending ID, a new turn before all pending calls have results, or pending IDs at the end all produce a specific diagnostic. This narrows down the cause of an otherwise opaque HTTP 400.

### Step 2: The naive slice

With `last_n_naive()`, keeping the system prompt and the last 13 messages leaves the result for `call_7` at the front of the tail. Its request has fallen out. In this conversation, 12 happens to give a valid boundary.

Add one more message to the conversation and that boundary moves. A passing test at a single value of `n` won't establish that a plain slice is safe.

### Step 3: The safe slice

`last_n_safe()` drops tool results from the front of the slice until it reaches a complete unit. That fixes the protocol error. Arjun's name still falls outside the retained history, so his next question remains hard to answer.

### Step 4: The token window

`token_window()` keeps the system message and, by default, the first user message. It reserves space for a cut marker and packs complete units from newest to oldest until the next one won't fit.

At a budget of 600 estimated tokens, this example retains 20 of 36 messages, including Arjun's introduction. `test_token_window_fits_pins_and_marks` checks four budgets. If the pinned content alone exceeds a limit, the demo still retains it. A production policy needs a decision for that case.

### Step 5: Try it on a real model

```bash
export AGENT_BASE_URL=http://localhost:11434/v1
export AGENT_MODEL=llama3.2
python3 main.py --live
```

Each buffer goes to the endpoint as built. Compare the provider's response to the validator's prediction, then check what the answer remembers.

1. Does your server return an error for the naive history? Hosted APIs do. Some local servers don't.
2. When the model has no name in its window, does it say so, or make one up?

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are ten tests:

- unit grouping
- validation in both directions
- the naive slice orphaning a result
- the safe slice staying valid for every `n`
- the token window at four budgets
- forgetting without the pin
- no marker when nothing is cut
- scripted recall

## Use It

| Tool | Buffer strategy |
|------|-----------------|
| LangChain | `trim_messages(strategy="last", max_tokens=..., start_on="human", include_system=True)` |
| LlamaIndex | `ChatMemoryBuffer.from_defaults(token_limit=...)` |
| OpenAI Agents SDK | `Session` stores the full history; trimming it is up to you (a custom session or a wrapper) |
| Anthropic API | Context editing can clear old tool results server-side; you still decide what you send |

Check a framework's units and defaults before trusting its trim settings. A configuration can stay under its size limit while cutting a weather exchange in half or dropping a user's earlier constraint.

## Ship It

Use `outputs/skill-history-buffer.md` to review how a buffer groups tool messages, pins required information, and marks a cut. Run its validator over several cut positions to catch boundaries a single example can miss.

## Exercises

1. **Easy.** Find every `n` from 1 to 35 for which `last_n_naive` produces an invalid history. Is there a pattern?
2. **Medium.** Pin any user message that contains "my name is", "I'm allergic", or "budget", not just the first one. What happens to the budget if the user mentions their budget in every message?
3. **Medium.** Make one tool result 3,000 characters long. What does `token_window(budget=600)` keep now? Combine it with `trim_observation` from Phase 3 · Lesson 11.
4. **Hard.** Add a strategy that keeps the newest units and, for each dropped tool exchange, a one-line stub ("called weather(Lisbon): 21C"). Compare token cost and recall with the plain token window.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Buffer | "Chat memory" | The list of past messages your code chooses to send again |
| Sliding window | "Last N messages" | Keep the newest N messages; the oldest fall off first |
| Unit | "A turn" | The smallest piece of history that can be dropped without breaking the request |
| Orphaned tool result | "Bad request" | A `tool` message whose `tool_call_id` matches no call in the request |
| Pinned message | "Sticky" | A message the buffer never drops, whatever the budget |

## Further Reading

- [OpenAI, Function calling guide](https://platform.openai.com/docs/guides/function-calling)
- [LangChain, How to trim messages](https://python.langchain.com/docs/how_to/trim_messages/)
- [Liu et al., Lost in the Middle (2023)](https://arxiv.org/abs/2307.03172)
