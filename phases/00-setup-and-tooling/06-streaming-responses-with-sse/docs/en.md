# Stream LLM Responses with SSE

> Users notice how long they wait before the first words appear. Streaming can show those words early, but only if your code handles the network stream correctly.

**Type:** Build
**Languages:** Python 3.10+ (standard library only)
**Prerequisites:** Phase 0 · Calling an LLM over raw HTTP
**Time:** ~40 minutes

## What you'll learn

- Read the Server-Sent Events (SSE) format used by many LLM APIs.
- Build a parser that works even when the network splits data in the middle of a line or a UTF-8 character.
- Rebuild streamed text and tool calls from small pieces.
- Measure time to first token (TTFT) and understand when streaming helps an agent.

## Why streaming needs care

Imagine a local model takes three seconds to return a complete answer. Without streaming, the user sees nothing for all three seconds. With streaming, the first words may appear after half a second.

But a quick implementation can break on a real network:

- Splitting each network chunk on `\n` may work on localhost but fail in production. TCP does not promise that a chunk ends at a line boundary.
- Calling `chunk.decode("utf-8")` can fail if a multi-byte character, such as an emoji or `°`, is split between chunks.
- A tool call may arrive as fragments such as `{"ci`, `ty": "Bengal`, and `uru"}`. None of those fragments is valid JSON by itself.

The common mistake is treating a byte stream as if it were a list of complete messages. This lesson builds a parser that waits until it has enough data.

## Understand the SSE format

When you send `"stream": true`, the server responds with `Content-Type: text/event-stream`. A response might look like this:

```text
: keep-alive

data: {"choices":[{"delta":{"content":"Stream"}}]}

data: {"choices":[{"delta":{"content":"ing"}}]}

data: {"choices":[{"delta":{},"finish_reason":"stop"}]}

data: [DONE]
```

These are the main SSE rules:

| Rule | What your parser must do |
|------|--------------------------|
| Lines can end with `\n`, `\r\n`, or `\r` | Support all three, including `\r\n` split across chunks |
| A blank line ends an event | Keep collecting data until the blank line arrives |
| An event can contain several `data:` lines | Join those lines with `\n` |
| A line starting with `:` is a comment | Ignore it; servers often use comments as keep-alives |
| `event: name` sets the event type | Support named events, such as Anthropic's `content_block_delta` and `message_stop` |
| `[DONE]` | Treat it as the OpenAI-style end marker; it is not part of the SSE standard itself |

### A network stream contains bytes

The network sends bytes, not complete characters. For example, `✅` uses three bytes in UTF-8. A network chunk might end after the first byte.

Use Python's incremental decoder, `codecs.getincrementaldecoder("utf-8")`, to keep incomplete bytes until the next chunk arrives. Do the same for lines: keep text in a buffer until you receive a complete line ending.

### A response arrives as deltas

Each event contains a **delta**, which is the next piece of the response. You can join text deltas as they arrive.

Tool calls need more care. A tool call may arrive in several events:

```text
delta.tool_calls: [{index: 0, id: "call_9", function: {name: "get_weather", arguments: ""}}]
delta.tool_calls: [{index: 0, function: {arguments: "{\"ci"}}]
delta.tool_calls: [{index: 0, function: {arguments: "ty\": \"Bengal"}}]
...
```

The first fragment for an `index` contains the call id and function name. Later fragments add more argument text. If the model makes several tool calls, their fragments can be interleaved. Use `index` to keep each call separate.

Do not parse the arguments as JSON until the stream has finished. The fragments are incomplete until then.

### When should an agent stream?

| Situation | Stream it? |
|-----------|------------|
| Final answer shown to a person | Yes. Showing the first token early improves the experience. |
| Intermediate agent steps | Optional. Streaming status such as `calling search…` can help. |
| Tool call that your code will execute | Wait for the full arguments before running the tool. |
| Batch jobs and evals | Usually no. A normal response is simpler. |

## Build it

Run the demo from the lesson's `code` folder:

```bash
cd code
python3 main.py            # Uses a fake server that sends 37-byte chunks
python3 main.py --live     # Uses Ollama
```

### 1. Parse the stream

`SSEParser.feed(chunk)` adds decoded text to a buffer and processes only complete lines.

It handles five things:

1. All three line endings. If it sees a `\r`, it waits to check whether `\n` follows in the next chunk.
2. Multiple `data:` lines in one event.
3. Comment lines that start with `:`.
4. Event boundaries marked by a blank line.
5. UTF-8 characters split across byte chunks.

The tests feed the same stream in chunks of 1, 2, 3, 5, 7, and 13 bytes. Every chunk size must produce the same events.

### 2. Collect the response

`accumulate()` turns events into `(new_text, result_so_far)` pairs. It:

- Records **time to first token** when the first non-empty text arrives.
- Combines tool-call fragments by their `index`.
- Parses tool arguments only after the stream ends.

### 3. Read the HTTP response as it arrives

```python
while chunk := resp.read1(read_size):
    yield from parser.feed(chunk)
```

`read1` returns the bytes that have arrived so far. By contrast, `read(n)` can wait until it has `n` bytes. On a slow stream, that can delay output even when some data is already available.

### 4. Test against a deliberately awkward server

A simple fake server might send perfectly sized messages and hide bugs. This lesson's server is designed to test the difficult cases:

- It sends data in 37-byte chunks.
- It uses `\r\n` for some events.
- It sends a keep-alive comment.
- It includes `°` and `✅` characters.
- It splits tool arguments across several events.

Here is sample output:

```text
[text] streaming from fake server (37-byte chunks)
  Streaming feels fast because the first words arrive in ~100ms, not after the whole reply. ✅
   time to first token: 0.25s   total: 1.63s   chunks: 18   finish: stop   usage: {'prompt_tokens': 42, ...}

[tool call] arguments arrive in fragments
   finish: tool_calls   rebuilt tool calls: [{'id': 'call_9', 'name': 'get_weather', 'arguments': {'city': 'Bengaluru', 'unit': '°C'}}]
```

The parser rebuilds the tool call even though its arguments arrived in several pieces.

### 5. Compare with a real local model

Here is an example from `llama3.2` running through Ollama:

```text
time to first token: 0.49s   total: 3.16s   chunks: 64   finish: stop
```

The first text appeared after about half a second. The complete response took just over three seconds. That is the user experience improvement streaming is meant to provide.

The tool-call example also shows why you must validate model output. It was run four times while this lesson was being written:

```text
run 1: finish: stop         text: {"name": "get_weather", "parameters": {"city": "Bengaluru", "unit": """}}
run 2: finish: tool_calls   arguments: {'unit': '', 'city': 'Bengaluru'}
run 3: finish: tool_calls   arguments: {'city': 'Bengaluru', 'unit': ''}
run 4: finish: tool_calls   arguments: {'unit': 'None', 'city': 'Bengaluru'}
```

There are two issues:

1. **Run 1:** The model wrote a tool call as plain text instead of returning a structured `tool_calls` response. The text also contains broken JSON. This is the same kind of failure you will see in Phase 3, Lesson 1.
2. **Runs 2–4:** The model returned a structured tool call, but the optional `unit` field contained invalid values such as an empty string or `'None'`. An enum in the tool schema, as shown in Phase 2, Lesson 2, can restrict the allowed values.

Small local models are useful for learning, but your agent still needs to handle malformed output.

One final detail: token `usage` appears at the end because the request sets `stream_options: {"include_usage": true}`. Without that option, a streamed response may not include token usage.

### Run the tests

```bash
python3 -m unittest -v test_main
```

## Use streaming in real projects

- **OpenAI SDK:** Setting `stream=True` returns an iterator of parsed chunks. The chunks contain the same deltas used in this lesson.
- **Anthropic SDK:** `client.messages.stream(...)` uses named SSE events such as `message_start`, `content_block_delta`, and `message_stop`. Tool arguments arrive through `input_json_delta` events. The parser idea is the same; the event names differ.
- **Vercel AI SDK** and many agent interfaces stream data to the browser over SSE. The browser's `EventSource` can parse the format. If you use `fetch` with a stream reader, you need the same buffering and decoding logic shown here.
- **Reverse proxies:** Make sure they do not buffer the response. With nginx, `X-Accel-Buffering: no` can disable buffering for the response. Otherwise, the proxy may hold the chunks and send them all at the end.

## Take it further

`outputs/skill-streaming-review.md` contains instructions for a coding agent to review streaming code. It looks for common mistakes: splitting each chunk into lines, decoding UTF-8 without an incremental decoder, parsing tool arguments too early, forgetting `include_usage`, and proxy buffering.

It also adds a test that feeds the stream one byte at a time.

## Exercises

1. **Easy.** Show a live tokens-per-second counter while the response is streaming.
2. **Medium.** Add cancellation. Stop reading when the text contains a marker such as `STOP`, then close the connection. Does the server stop generating?
3. **Medium.** Add support for Anthropic's stream format. Handle `event:` names, `content_block_delta` events with `text_delta` and `input_json_delta`, and `message_delta` for the stop reason.
4. **Hard.** Detect the first real-model failure while the stream is still arriving. If content starts with `{"name":`, buffer it instead of showing it as an answer. At the end, either convert it into a real tool call after schema validation or return an error observation to the agent.

## Key terms

| Term | In simple words |
|------|-----------------|
| SSE | Server-Sent Events: a text stream with fields such as `data:` and events separated by blank lines |
| Delta | One new piece of a response, delivered in an event |
| TTFT | Time to first token: how long the user waits before seeing the first output |
| Incremental decoder | A decoder that keeps incomplete UTF-8 bytes until the rest of a character arrives |
| `include_usage` | A stream option that asks for a final chunk containing token usage |

## Further reading

- [WHATWG HTML spec: Parsing a server-sent event stream](https://html.spec.whatwg.org/multipage/server-sent-events.html#parsing-an-event-stream)
- [OpenAI: Streaming API responses](https://platform.openai.com/docs/api-reference/chat-streaming)
- [Anthropic: Streaming messages](https://docs.anthropic.com/en/docs/build-with-claude/streaming)
- [MDN: Using server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)