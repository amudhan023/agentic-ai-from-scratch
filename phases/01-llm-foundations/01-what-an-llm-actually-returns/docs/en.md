# What an LLM Actually Returns

> You don't get "text" back. You get text, a reason it stopped, a token bill, and, if you ask, the probability of every token. An agent needs all of it.

**Type:** Learn
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 0 · Lessons 3 and 5
**Time:** ~45 minutes

## Learning Objectives

- Read a raw chat-completion response from OpenAI-compatible, Anthropic and Ollama-native APIs, and name every field an agent cares about.
- Normalise the three shapes into one `Completion`, including their different names for the same stop reasons.
- Detect a truncated reply from its stop reason, instead of trusting text that merely looks finished.
- Read token log-probabilities, and explain what they say (and don't say) about how sure the model was.

## The Problem

Most tutorials do this and move on:

```python
response.choices[0].message.content
```

That one line throws away four facts your agent needs:

- **Did it finish?** A reply cut off by `max_tokens` can end mid-sentence or, worse, mid-JSON. The text alone often looks fine.
- **Did it want a tool?** When the stop reason is `tool_calls`, `content` is often empty or `null`. The real answer is somewhere else.
- **What did it cost?** Token counts come back on every call. If you ignore them, you can't budget (Phase 3 · Lesson 11).
- **How sure was it?** Log-probabilities show when the model was choosing between "Canberra" and "Sydney".

It gets worse, because every provider spells these fields differently. The same idea appears as `finish_reason: "length"`, `stop_reason: "max_tokens"` and `done_reason: "length"`.

## The Concept

### The fields that matter

Here is where each fact lives in each API:

| Meaning | OpenAI-compatible | Anthropic | Ollama native |
|---------|-------------------|-----------|---------------|
| Text | `choices[0].message.content` | `content[]` blocks of `type: "text"` | `message.content` |
| Tool calls | `choices[0].message.tool_calls` | `content[]` blocks of `type: "tool_use"` | `message.tool_calls` |
| Why it stopped | `finish_reason` | `stop_reason` | `done_reason` |
| Input tokens | `usage.prompt_tokens` | `usage.input_tokens` | `prompt_eval_count` |
| Output tokens | `usage.completion_tokens` | `usage.output_tokens` | `eval_count` |
| Timing | (not returned) | (not returned) | `total_duration`, `eval_duration` (nanoseconds) |
| Token probabilities | `choices[0].logprobs.content` | (not returned) | via `/v1` with `logprobs: true` |

### Stop reasons, normalised

Your agent should only ever see four stop reasons. Map every provider's words onto these:

| Normalised | Means | What the agent should do |
|------------|-------|--------------------------|
| `stop` | Finished naturally (`stop`, `end_turn`, `stop_sequence`) | Use the reply |
| `length` | Hit the token limit (`length`, `max_tokens`) | Treat as incomplete: continue, or retry with more room |
| `tool_calls` | Wants tools (`tool_calls`, `tool_use`) | Run them (Phase 2) |
| `content_filter` | Blocked by a safety filter | Don't retry blindly. Surface it |

### Log-probabilities

At every position, the model produces a probability for every token in its vocabulary. Then it picks one. Here is how to read the numbers:

- `logprob` is the natural log of the chosen token's probability.
- `exp(logprob)` turns it back into a normal probability.
- `top_logprobs` lists the runners-up.

They show where the model hesitated, which helps you spot guesses. But they are **not** a measure of truth. A model can be 100% sure of a wrong answer.

## Build It

```bash
cd code
python3 main.py
```

```text
openai-compatible (Ollama /v1)
  text='Hi! How'
  stop_reason=length truncated=True tokens in/out=27/3 tool_calls=0
    'Hi'            65.7%   runner-up 'Hello' 33.4%
    '!'             67.1%   runner-up ' there' 29.3%
anthropic messages
  text='Let me check.'
  stop_reason=tool_calls truncated=False tokens in/out=412/38 tool_calls=1
ollama native /api/chat
  text='{ "city": "Paris", "country": "France" }'
  stop_reason=stop truncated=False tokens in/out=32/15 tool_calls=0 seconds=1.06
```

### Step 1: One shape for all providers

`Completion` holds these fields:

- the text
- a normalised stop reason
- input and output tokens
- tool calls
- per-token probabilities
- the model name
- seconds, when available

`truncated` is a property: `stop_reason == "length"`.

### Step 2: Three parsers and a detector

`from_openai`, `from_anthropic` and `from_ollama` each read one shape. `STOP_MAP` translates every provider's stop-reason words.

`parse()` picks the parser from the response's keys: `choices`, or `type: "message"`, or `message` plus `done`. If it sees a shape it doesn't know, it refuses. It does not guess.

Two details trip people up:

1. OpenAI-style `content` is `null` when the model only calls tools. So the parser uses `or ""`.
2. Anthropic splits text and tool calls into separate content blocks. The parser joins the text and collects the tool calls.

### Step 3: Confidence from logprobs

`confidence()` lists each chosen token with its probability and the strongest alternative. `pct()` prints three significant figures, so a 0.00691% runner-up doesn't round to "0%".

### Step 4: A real response

```bash
python3 main.py --live
```

```text
raw response keys: ['choices', 'created', 'id', 'model', 'object', 'system_fingerprint', 'usage'] | choice keys: ['finish_reason', 'index', 'logprobs', 'message']
finished normally
  text='The capital of Australia is Canberra.'
  stop_reason=stop truncated=False tokens in/out=38/8 tool_calls=0
    'The'           88.9%   runner-up 'Can' 10.7%
    ' capital'       100%   runner-up ' city' 0.00242%
    ' of'            100%   runner-up ' city' 0.00925%
    ' Australia'     100%   runner-up 'Australia' 9.42e-05%
    ' is'            100%   runner-up ',' 0.00016%
    ' Canberra'      100%   runner-up ' Sydney' 0.00691%
    '.'              100%   runner-up ',' 0.00776%

cut off by max_tokens=4
  text='The capital of Australia'
  stop_reason=length truncated=True tokens in/out=38/4 tool_calls=0
```

Four things to notice:

1. **The only real decision was the first token.** "The" got 88.9%. "Can" (the start of "Canberra…") got 10.7%. After that, the model was effectively certain. "Sydney", the classic wrong answer, got 0.007%.
2. **8 output tokens, but only 7 visible.** The usage count includes the end-of-turn token. You pay for it and never see it.
3. **The truncated reply looks valid.** "The capital of Australia" has no error marker. Only `stop_reason=length` tells you it is incomplete. For JSON, a cut-off reply is invalid JSON. For prose, it is silently wrong.
4. **38 input tokens for a 12-word question.** The chat template (Lesson 4) adds headers and a system preamble around your message.

An earlier run of the same request, also at temperature 0, gave "The" 89.1%. So even "deterministic" settings wobble a little on real hardware. Lesson 3 measures it.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are nine tests:

- each provider's shape
- stop-reason normalisation
- unknown stop reasons passing through
- `null` content with tool calls
- refusing unknown shapes
- logprobs to probabilities
- small-percentage formatting

## Use It

Libraries already do some of this normalisation for you:

| Library | Normalised response |
|---------|---------------------|
| LiteLLM | Returns OpenAI-shaped responses for 100+ providers, mapping stop reasons and usage |
| LangChain | `AIMessage` with `response_metadata` (stop reason, usage) and `usage_metadata` |
| Vercel AI SDK | `finishReason` and `usage` normalised across providers |
| OpenAI / Anthropic SDKs | Typed response objects. `stop_reason` / `finish_reason` as enums |

Whatever you use, find where it keeps the stop reason and the usage. Then check both on every call.

## Ship It

`outputs/skill-response-inspector.md` is a skill that audits code which calls LLM APIs. It looks for:

- ignored stop reasons
- unchecked truncation
- `null` content with tool calls
- discarded usage

Then it adds a normalised response type.

## Exercises

1. **Easy.** Add a `cost` property to `Completion` using a price table (Lesson 8).
2. **Medium.** When `truncated` is true, automatically send a follow-up ("Continue exactly where you stopped") and join the parts. Test it with `max_tokens=4`.
3. **Medium.** Find a question where llama3.2's first token is below 60% probability. Does the answer change across runs at temperature 0.8?
4. **Hard.** Parse a streamed response (Phase 0 · Lesson 6) into the same `Completion`, including the final usage chunk.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Stop reason | "finish_reason" | Why generation ended: natural stop, token limit, tool call, or filter |
| Truncation | "It got cut off" | Generation hit `max_tokens`. The text is incomplete even if it looks whole |
| Usage | "Token count" | Input and output tokens the provider billed for this call |
| Logprob | "Confidence" | Log of the probability the model gave the token it chose |
| Top logprobs | "Alternatives" | The most likely tokens at a position, with their logprobs |

## Further Reading

- [OpenAI API reference, Chat completion object](https://platform.openai.com/docs/api-reference/chat/object)
- [Anthropic, Messages API: stop reasons](https://docs.anthropic.com/en/api/handling-stop-reasons)
- [Ollama API, Generate a chat completion](https://github.com/ollama/ollama/blob/main/docs/api.md#generate-a-chat-completion)
- [OpenAI Cookbook, Using logprobs](https://cookbook.openai.com/examples/using_logprobs)
