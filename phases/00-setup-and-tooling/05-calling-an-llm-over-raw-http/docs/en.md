# Call an LLM with Raw HTTP

> Every model SDK eventually sends an HTTP request. Build that request yourself once, and it becomes much easier to understand what an SDK is doing when something goes wrong.

**Type:** Build
**Languages:** Python 3.10+ (standard library only)
**Prerequisites:** Phase 0 · API keys, providers, and rate limits
**Time:** ~45 minutes

## What you'll learn

- Send a chat request with tools using Python's built-in `urllib` library.
- Understand both the OpenAI-compatible and Anthropic Messages request formats.
- Convert chat history and tool results between those formats.
- Convert provider responses into one internal `Reply` object.
- Turn HTTP errors into one `APIError` type, including the `Retry-After` value.

## Why raw HTTP is useful

You may have used an SDK call such as `client.chat.completions.create(...)`. It is convenient, but when a request fails, the error can be hard to understand.

For example:

- The API says message roles must alternate, but you do not know which messages caused the problem.
- Anthropic expects `max_tokens`, a separate `system` field, and tool results inside a user message. Your OpenAI-style history does not match that format.
- A trace contains a `tool_use` block, but you are not sure what the model received.

These problems become clearer when you understand the actual HTTP request. At the end of the day, the SDK sends a JSON body to an endpoint. This lesson builds that request directly for two common API formats.

## Understand the two formats

![Two lanes: an OpenAI-compatible request and response and an Anthropic Messages request and response, both normalised into one Reply with text, tool_calls, stop, input_tokens and output_tokens](assets/wire-formats.svg)

### OpenAI-compatible and Anthropic Messages

| | OpenAI-compatible | Anthropic Messages |
|--|-------------------|--------------------|
| Endpoint | `POST {base}/chat/completions` | `POST {base}/messages` |
| Authentication | `Authorization: Bearer <key>` | `x-api-key: <key>` and `anthropic-version: 2023-06-01` |
| System prompt | Message with `role: "system"` | Top-level `system` field |
| `max_tokens` | Optional | Required |
| Tool definition | `{"type": "function", "function": {name, description, parameters}}` | `{name, description, input_schema}` |
| Tool call from model | `message.tool_calls[]`; arguments are a JSON string | `tool_use` content block; `input` is a JSON object |
| Tool result sent back | `role: "tool"` message with `tool_call_id` | `tool_result` block inside a user message |
| Stop reason | `finish_reason`: `stop`, `length`, or `tool_calls` | `stop_reason`: `end_turn`, `max_tokens`, or `tool_use` |
| Token usage | `prompt_tokens`, `completion_tokens` | `input_tokens`, `output_tokens` |

Providers that commonly support the OpenAI-compatible format include OpenAI, Ollama, Groq, vLLM, LM Studio, and OpenRouter. Gemini and Anthropic also offer compatibility endpoints.

The Anthropic Messages format is Claude's native API. Use it when you need Anthropic-specific features.

### Convert provider responses at the boundary

Your agent should not need to know which provider format was used. Convert the response into one internal object named `Reply` as soon as it arrives.

`Reply` contains the information the agent needs: text, tool calls, stop reason, and token usage. This follows the boundary-validation idea from Lesson 02: handle provider-specific data at the edge, then keep the rest of your code consistent.

## Build it

Run the example from the lesson's `code` folder:

```bash
cd code
python3 main.py            # Starts a local fake server for both formats
python3 main.py --live     # Uses Ollama or another AGENT_BASE_URL
```

### 1. Send the HTTP request

`post_json` uses about 20 lines of `urllib` code to send a JSON request.

The error handling is the important part. Both APIs return an error body shaped like `{"error": {"message": ...}}`. The function reads that message and the `Retry-After` response header, then raises one `APIError(status, message, retry_after)` type.

A connection-refused error becomes `APIError` with `status=0` instead of leaking a raw `URLError` to the rest of your application. The caller can handle one error type for HTTP errors and connection failures.

### 2. Build an OpenAI-compatible request

The conversation history can be sent in the same format it already uses. Tool definitions are wrapped like this:

```json
{"type": "function", "function": {"name": "...", "description": "...", "parameters": {}}}
```

There is one detail to watch when reading the response: tool-call `arguments` is a **string containing JSON**. Your code must parse it with `json.loads`. The JSON itself may be invalid, so do not assume parsing will always work. Phase 2 looks at how to handle that safely.

### 3. Convert the conversation for Anthropic

`to_anthropic_messages` converts the common internal history into Anthropic's format. It makes three important changes:

1. It removes `system` messages from the conversation and puts their content in the top-level `system` field.
2. It converts assistant `tool_calls` into `tool_use` content blocks.
3. It converts tool results into `tool_result` blocks inside a **user** message. If there are several tool results in a row, it combines them into one user message.

The third rule is easy to miss. Sending two user messages in a row can cause the role-alternation error described earlier.

### 4. Run the same agent against both formats

`weather_round_trip` demonstrates a complete tool exchange. The agent asks for the weather, the application runs the requested tool, and then sends the result back to the model.

The same agent function works with both formats:

```text
[openai] same agent code, different wire format
  stop=tool_calls tools=[('get_weather', {'city': 'Bengaluru'})]  tokens in/out=61/17
  stop=stop       text="It's 27°C."
  last message sent: {"role": "tool", "tool_call_id": "call_1", "content": "{\"temp_c\": 27}"}

[anthropic] same agent code, different wire format
  stop=tool_calls tools=[('get_weather', {'city': 'Bengaluru'})]  tokens in/out=58/21
  stop=stop       text="It's 27°C."
  last message sent: {"role": "user", "content": [{"type": "tool_result", "tool_use_id": "toolu_1", ...}]}
```

Both providers complete the same task. The difference is how the tool result is sent back: OpenAI-compatible APIs use a `tool` message, while Anthropic uses a `user` message containing a `tool_result` block.

### 5. Handle errors consistently

Here are three example errors:

```text
status=401 retry_after=None  invalid api key
status=429 retry_after=7.0  rate limit exceeded
status=0   retry_after=None  connection failed: [Errno 61] Connection refused
```

You can pass `APIError` to the `with_retries` function from Lesson 04. That code already knows which status codes can be retried and how long to wait.

### 6. Try a real local model

If Ollama is running, `--live` sends the same exchange to `llama3.2` through its OpenAI-compatible endpoint. This is an example from a real run:

```text
stop=tool_calls tools=[('get_weather', {'city': 'Bengaluru'})]  tokens in/out=155/20
stop=stop       text='The current temperature in Bengaluru is 27 degrees Celsius.'
```

This is a complete tool-using exchange. The HTTP transport is small, and it does not need an SDK.

### Run the tests

```bash
python3 -m unittest -v test_main
```

The fake provider is a real `ThreadingHTTPServer` running on a random local port. The tests therefore use actual sockets, headers, and HTTP status codes rather than replacing the network layer with mocks.

One test caught a useful issue while this lesson was being built. urllib sent the `Anthropic-version` header with a capital A. HTTP header names are case-insensitive, but the fake server stored them in a case-sensitive dictionary. Always compare HTTP header names without relying on letter case.

## Where you'll see this in real projects

- The **OpenAI SDK** call `client.chat.completions.create(model=..., messages=..., tools=...)` builds the request from Step 2. You can point its `base_url` at Ollama or Groq.
- The **Anthropic SDK** call `client.messages.create(model=..., system=..., max_tokens=..., tools=...)` builds the request from Step 3. Its response content is made of typed blocks.
- **LiteLLM** and the **Vercel AI SDK** convert between provider formats for many providers.
- When an SDK error is confusing, enable its HTTP logging (for example, `OPENAI_LOG=debug` or `httpx` logging) and inspect the request body. You now know what to look for.

## Take it further

`outputs/skill-wire-debugger.md` contains instructions for a coding agent to investigate a failed model request. It reconstructs the HTTP body, checks it against the format rules in this lesson, and suggests a correction.

## Exercises

1. **Easy.** Add `temperature` and stop sequences to both request builders. Where does each provider expect these fields?
2. **Medium.** Add a third format: Ollama's native `/api/chat` API from Lesson 03. How does it return tool calls and token usage?
3. **Medium.** Update `to_anthropic_messages` to support an image in a user message. Convert an OpenAI `image_url` block into an Anthropic `image` block with a base64 `source`.
4. **Hard.** Use this lesson's `LLM` class in the agent loop from Phase 3, Lesson 1 instead of `openai_compatible_llm`. Wrap each call with Lesson 04's `with_retries`. Test with Ollama and, if you have a key, Anthropic.

## Key terms

| Term | In simple words |
|------|-----------------|
| Wire format | The exact HTTP headers and JSON body sent to a model provider |
| Content block | A typed part of an Anthropic message, such as `text`, `tool_use`, `tool_result`, or `image` |
| `finish_reason` / `stop_reason` | The reason the model stopped: it finished, reached a token limit, or wants to call a tool |
| `tool_call_id` / `tool_use_id` | An identifier that connects a tool result to the call that requested it |
| Normalization | Converting provider-specific responses into one internal format |

## Further reading

- [OpenAI API reference: Chat Completions](https://platform.openai.com/docs/api-reference/chat/create)
- [Anthropic API reference: Messages](https://docs.anthropic.com/en/api/messages)
- [Anthropic: Tool use and handling tool results](https://docs.anthropic.com/en/docs/build-with-claude/tool-use/overview)
- [Ollama: OpenAI compatibility](https://github.com/ollama/ollama/blob/main/docs/openai.md)