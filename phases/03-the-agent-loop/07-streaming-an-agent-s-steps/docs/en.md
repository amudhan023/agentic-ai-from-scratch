# Streaming an Agent's Steps

> Stream the loop's tool calls and results alongside text so a reader can follow the work before the answer arrives.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 3 · Lesson 1; Phase 0 · Lesson 6
**Time:** ~45 minutes

## Learning Objectives

- Turn the agent loop into a generator of typed events (`step_start`, `text`, `tool_call`, `tool_result`, `final`, `error`).
- Merge streamed tool-call fragments into complete calls.
- Render one event stream in several ways: a terminal view, Server-Sent Events for a browser, and timing metrics.
- Support cancellation (the consumer stops reading) and turn stream failures into events instead of tracebacks.

## The Problem

A user watches a blank screen while the agent looks up two heights. Streaming the answer one token at a time (Phase 0 · Lesson 6) won't explain that wait. The model may be requesting a tool without producing any answer text yet.

Several people need to know what's happening during that gap.

- A user staring at a spinner for 12 seconds assumes the app is broken.
- A developer debugging a run cannot see *where* it is.
- A UI cannot show "Looking up K2's height…" followed by the result, because it never hears about either.

Have the loop emit an event at each change. A terminal can print the event, a browser can update the current step, and a timing report can record the delay.

## The Concept

### The event vocabulary

Give each event a type so consumers can tell a text fragment from the beginning or end of a tool call.

| Event | When | Data |
|-------|------|------|
| `run_start` | Once, first | the task |
| `step_start` | Before each model call | step number |
| `text` | Each text fragment from the model | `delta` |
| `tool_call` | When a complete tool call is assembled | id, name, arguments |
| `tool_result` | After the tool runs | id, name, output, ms |
| `step_end` | After a step's tools finish | |
| `final` | The model answered | answer, steps |
| `error` | Stream failed, or budget spent | message |

The `t` field measures seconds since the run began. Subtract two event times to measure the interval between them.

### One producer, many consumers

The producer only needs to describe what happened. Each consumer decides how much of that description to display or keep.

| Consumer | What it does with the events |
|----------|------------------------------|
| Terminal | Prints text as it arrives, plus a line for each tool call and result |
| Browser | Receives them as Server-Sent Events (`event: tool_call`, `data: {...}`) |
| Metrics | Time to first event, first tool call, first text, final |
| Logs | Appends each event as one JSON line |

## Build It

Run the demo and watch where the first visible event falls relative to the first word of the answer.

```bash
cd code
python3 main.py
```

```text
[  0.00s] step 1
          Let me look up both heights.
[  0.44s]   -> lookup({"topic": "Mount Everest height"})
[  0.44s]   <- 8849 metres  (0.1 ms)

[  0.44s] step 2
[  0.61s]   -> lookup({"topic": "K2 height"})
[  0.61s]   <- 8611 metres  (0.0 ms)

[  0.61s] step 3
[  0.79s]   -> calculator({"expression": "(8849 - 8611) * 3.28084"})
[  0.79s]   <- 780.8399  (0.4 ms)

[  0.79s] step 4
          Mount Everest (8,849 m) is 238 m taller than K2 (8,611 m), which is about 781 feet.
[  1.54s] done in 4 step(s)

timings: {'first_event': 0.0, 'first_tool_call': 0.438, 'first_text': 0.045, 'final': 1.539}
events: 39
```

The scripted model waits 40 ms between fragments so the separate updates are visible.

### Step 1: `run_stream` is Lesson 1's loop as a generator

Lesson 1 appended each reply and result to `messages`. Here `run_stream` still maintains that history, but it's a generator. A consumer can read events with a loop as execution advances.

Two timing rules matter:

- Text deltas are yielded the moment they arrive.
- Tool calls are yielded only once they are complete. A half-received call cannot be run, so there is no point in announcing it early.

### Step 2: Merging tool-call fragments

A streaming response can split a single tool request across several updates. The early fragment identifies the call by index, ID, and name. Later fragments can add more argument text.

`merge_tool_deltas` appends each fragment to the buffer for its index. That matters when updates for two calls arrive interleaved. The scripted demo splits arguments into three fragments to exercise the join.

A server can also deliver the whole call at once, as Ollama did in the recorded `llama3.2` run. The merger handles a single complete fragment using the same path.

### Step 3: Consumers

Follow one event through these consumers.

- `render_terminal(events)` prints the view above.
- `to_sse(event)` produces `event: <type>\ndata: <json>\n\n`. A browser `EventSource` dispatches it by type, so `source.addEventListener("tool_call", ...)` just works. Newlines inside the data are JSON-escaped, so one event is always exactly one `data:` line.
- `timings(events)` records when each event type first appeared.

To see the raw SSE output:

```bash
python3 main.py --sse | head -6
```

```text
event: run_start
data: {"type":"run_start","step":0,"data":{"task":"How much taller is Mount Everest than K2, in feet?"},"t":0.0}

event: step_start
data: {"type":"step_start","step":1,"data":{},"t":0.0}
```

### Step 4: Cancellation and failure

When a consumer stops reading, it can call `gen.close()` to terminate the suspended generator.

Python raises `GeneratorExit` at the suspended `yield`. The loop then ends before starting another model request. `test_consumer_can_cancel` closes the generator after the first tool result and checks that the model was called once.

A stream failure has its own terminal event. A browser that sees `error` can report the interrupted connection and stop waiting for a final answer.

### Step 5: Against a real model

Compare the time to the first event with the time to the completed answer in the recorded local run.

```bash
python3 main.py --live
```

```text
[  0.00s] step 1
[  2.01s]   -> lookup({"topic":"K2 height in feet"})
[  2.01s]   <- no entry for 'K2 height in feet'  (0.0 ms)

[  2.01s] step 2
          I was unable to find the height of K2 in feet. However, I can tell you that K2 is approximately 28,251 feet (8,611 meters) tall.
...
So, Mount Everest is approximately 778 feet taller than K2.
[ 11.90s] done in 2 step(s)

timings: {'first_event': 0.0, 'first_tool_call': 2.012, 'first_text': 2.617, 'final': 11.903}
events: 119
```

The finished answer arrived at 11.9 s. An event consumer could already see the tool request at 2.0 s and the beginning of the answer at 2.6 s.

The first step contained a tool request and no answer text. Reporting the request gave the reader evidence of progress before the first text fragment.

The event stream also exposes an incorrect answer. The lookup for “K2 height in feet” returned no entry. About ten seconds later the model answered 778 ft from memory, while the recorded heights give 781 ft.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are ten tests. They cover event order, text deltas rebuilding the answer, fragment merging across interleaved calls, real tool results, cancellation, stream failures as events, the max-steps event, timestamps from an injected clock, SSE framing, and the terminal renderer.

## Use It

In a framework's streaming interface, look for lifecycle events as well as answer-text deltas.

| Framework | Agent event stream |
|-----------|--------------------|
| OpenAI Agents SDK | `Runner.run_streamed()` → `stream_events()` with raw response, run item and agent-updated events |
| LangGraph | `graph.stream(..., stream_mode="updates" \| "messages" \| "custom")` and `astream_events` |
| Claude Agent SDK | `query()` yields typed messages: assistant text, tool use, tool result, final result |
| Vercel AI SDK | `streamText` with tool calls; the UI protocol streams text and tool parts to React |

Choose the event types your reader needs. The answer pane might use text deltas while a progress indicator consumes tool and step events.

## Ship It

Use `outputs/skill-agent-event-stream.md` when adding events to another loop. Check fragment assembly, server-sent event (SSE) framing, and what happens when the consumer disconnects.

## Exercises

1. **Easy.** Add a `usage` event after each model call, with the step's token counts (Lesson 11).
2. **Medium.** Write a 30-line HTML page that opens an `EventSource` to a tiny `http.server` endpoint serving `--sse` output, and renders tool calls as cards.
3. **Medium.** Run tools in a thread pool and yield `tool_result` events as each finishes, rather than in call order. What does the `id` field make possible?
4. **Hard.** Make `run_stream` resumable: write every event to a JSONL file, and on restart replay the file to rebuild the messages, then continue from the last `step_end` (Lesson 8).

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Event stream | "Streaming the agent" | The loop yielding typed records of each move as it happens |
| Delta | "Chunk" | One fragment of text or tool-call arguments from a streaming API |
| SSE | "Server push" | Server-Sent Events: `event:` and `data:` lines over one HTTP response |
| Time to first event | "Responsiveness" | How long until the user sees anything at all |
| Cancellation | "Stop button" | The consumer stops reading, and the producer stops working |

## Further Reading

- [MDN, Using server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)
- [OpenAI, Streaming function calls](https://platform.openai.com/docs/guides/function-calling#streaming)
- [OpenAI Agents SDK, Streaming](https://openai.github.io/openai-agents-python/streaming/)
- [LangGraph, Streaming](https://langchain-ai.github.io/langgraph/concepts/streaming/)
- [Python docs, Generator `close()`](https://docs.python.org/3/reference/expressions.html#generator.close)
