# What Does an LLM Actually Return?

> A model response is more than text. It also tells you why generation stopped, how many tokens were used, and sometimes which tokens the model considered. Your agent should check these details.

**Type:** Learn
**Languages:** Python 3.10+ (standard library only)
**Prerequisites:** Phase 0 · Lessons 3 and 5
**Time:** ~45 minutes

## What you'll learn

- Read responses from OpenAI-compatible, Anthropic, and Ollama-native APIs.
- Convert their different response formats into one `Completion` object.
- Detect incomplete responses by checking the stop reason.
- Read token log-probabilities and understand what they can and cannot tell you.

## Why the response is more than text

Many examples use one line and stop there:

```python
response.choices[0].message.content
```

That gives you the text, but it hides important information:

- **Did the model finish?** If it hit `max_tokens`, the response may stop in the middle of a sentence or JSON object. The text can look normal even though it is incomplete.
- **Does the model want to call a tool?** When the stop reason is `tool_calls`, the text may be empty or `null`. The tool request is stored in another field.
- **How many tokens did it use?** The response includes input and output token counts. You need them to track usage and cost.
- **How certain did the model seem?** Log-probabilities show which tokens it preferred and which alternatives were close.

Providers use different field names for the same information. For example, a token-limit stop may appear as `finish_reason: "length"`, `stop_reason: "max_tokens"`, or `done_reason: "length"`.

## Find the fields in each API

| Meaning | OpenAI-compatible | Anthropic | Ollama native |
|---------|-------------------|-----------|---------------|
| Text | `choices[0].message.content` | Text blocks in `content[]` | `message.content` |
| Tool calls | `choices[0].message.tool_calls` | `tool_use` blocks in `content[]` | `message.tool_calls` |
| Stop reason | `finish_reason` | `stop_reason` | `done_reason` |
| Input tokens | `usage.prompt_tokens` | `usage.input_tokens` | `prompt_eval_count` |
| Output tokens | `usage.completion_tokens` | `usage.output_tokens` | `eval_count` |
| Timing | Not returned here | Not returned here | `total_duration`, `eval_duration` (nanoseconds) |
| Token probabilities | `choices[0].logprobs.content` | Not returned | Available through `/v1` with `logprobs: true` |

### Use one set of stop reasons

Your agent should not need to understand every provider's wording. Convert the provider's stop reason into one of four internal values:

| Normalized value | Meaning | What your agent should do |
|------------------|---------|--------------------------|
| `stop` | The model finished normally (`stop`, `end_turn`, `stop_sequence`) | Use the response |
| `length` | The model reached its token limit (`length`, `max_tokens`) | Treat it as incomplete; continue or retry with more output tokens |
| `tool_calls` | The model requested a tool (`tool_calls`, `tool_use`) | Validate and run the requested tools |
| `content_filter` | A safety filter blocked the response | Do not retry blindly; handle the block |

### Understand log-probabilities

At each generation step, the model assigns probabilities to possible next tokens and chooses one. Log-probabilities help you inspect that choice:

- `logprob` is the natural logarithm of the probability for the chosen token.
- `exp(logprob)` converts it back to a normal probability.
- `top_logprobs` lists other likely tokens the model could have chosen.

This can show where the model had several plausible choices. It is useful for understanding model behavior, but it is **not a measure of truth**. A model can be very confident and still be wrong.

## Build it

Run the example from the lesson's `code` folder:

```bash
cd code
python3 main.py
```

Example output:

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

### 1. Normalize responses into one object

`Completion` stores the fields your agent needs:

- Response text.
- A normalized stop reason.
- Input and output token counts.
- Tool calls.
- Token probabilities, when available.
- Model name.
- Response time in seconds, when available.

`truncated` is a property that returns `True` when `stop_reason == "length"`.

### 2. Parse each provider's response

The lesson has three parser functions: `from_openai`, `from_anthropic`, and `from_ollama`. `STOP_MAP` converts provider-specific stop reasons into the normalized values.

`parse()` chooses a parser by looking at the response shape:

- `choices` means an OpenAI-compatible response.
- `type: "message"` means an Anthropic response.
- `message` together with `done` means an Ollama-native response.

If the response does not match a known format, the parser raises an error. It does not guess.

Two details are easy to miss:

1. OpenAI-compatible `content` can be `null` when the model only requests tools. The parser uses `or ""` so it can still process the tool calls.
2. Anthropic separates text and tool calls into different content blocks. The parser joins the text blocks and collects the tool calls.

### 3. Inspect token probabilities

`confidence()` prints each chosen token with its probability and the strongest alternative. `pct()` uses three significant figures so a small value such as 0.00691% does not get rounded to `0%`.

### 4. Inspect a real response

Run:

```bash
python3 main.py --live
```

Here is example output from a real request:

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

Here are four things to notice:

1. **The first token had the most uncertainty.** The model chose `The` with 88.9% probability. `Can` was the main alternative at 10.7%. After that, the choices were much less uncertain. The classic wrong answer, `Sydney`, had a probability of about 0.007%.
2. **The output count is larger than the visible word count.** The eight output tokens include the end-of-turn token. You are billed for it even though it is not displayed.
3. **The truncated answer looks reasonable.** `The capital of Australia` does not contain an obvious error. Only `stop_reason=length` tells you that generation stopped because it hit the limit. A truncated JSON response would be invalid; truncated prose may simply be incomplete.
4. **The input token count is higher than the question's word count.** The chat template from Lesson 04 adds message headers and other information around your prompt.

An earlier run at temperature 0 gave the first token a probability of 89.1% instead of 88.9%. Even with deterministic settings, small differences can happen on real hardware. Lesson 03 looks at this in more detail.

### Run the tests

```bash
python3 -m unittest -v test_main
```

The nine tests cover each provider's response format, stop-reason mapping, unknown stop reasons, `null` content with tool calls, unknown response shapes, converting log-probabilities to probabilities, and formatting small percentages.

## Use these libraries in real projects

Several libraries already normalize provider responses:

| Library | What it gives you |
|---------|-------------------|
| LiteLLM | OpenAI-shaped responses across 100+ providers, including normalized stop reasons and usage |
| LangChain | An `AIMessage` with `response_metadata` and `usage_metadata` |
| Vercel AI SDK | Normalized `finishReason` and `usage` across providers |
| OpenAI and Anthropic SDKs | Typed response objects with provider-specific stop-reason fields |

Whichever library you use, find where it stores the stop reason and token usage. Check both on every model call.

## Take it further

`outputs/skill-response-inspector.md` contains instructions for a coding agent to review code that calls LLM APIs. It looks for ignored stop reasons, unchecked truncation, `null` content with tool calls, and discarded usage. It can then add a normalized response type.

## Exercises

1. **Easy.** Add a `cost` property to `Completion` using the model price table from Lesson 08.
2. **Medium.** When `truncated` is true, send a follow-up prompt asking the model to continue from where it stopped, then join the parts. Test with `max_tokens=4`.
3. **Medium.** Find a question where the first token from `llama3.2` has less than 60% probability. At temperature 0.8, does the answer change across runs?
4. **Hard.** Parse a streamed response from Phase 0, Lesson 6 into the same `Completion` object. Include the final usage chunk.

## Key terms

| Term | In simple words |
|------|-----------------|
| Stop reason | Why generation ended: normal completion, token limit, tool request, or content filter |
| Truncation | The response stopped at `max_tokens`, so the content is incomplete even if it looks finished |
| Usage | The input and output token counts reported for a model call |
| Log-probability | The natural log of the probability assigned to the token the model chose |
| Top log-probabilities | The most likely alternative tokens at a position, with their log-probabilities |

## Further reading

- [OpenAI API reference: Chat completion object](https://platform.openai.com/docs/api-reference/chat/object)
- [Anthropic: Messages API stop reasons](https://docs.anthropic.com/en/api/handling-stop-reasons)
- [Ollama API: Generate a chat completion](https://github.com/ollama/ollama/blob/main/docs/api.md#generate-a-chat-completion)
- [OpenAI Cookbook: Using log-probabilities](https://cookbook.openai.com/examples/using_logprobs)