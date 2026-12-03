# Streaming UIs for Agents

> A UI can show progress during a tool call and pick up where it left off if the connection drops.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 0 · Streaming responses with SSE; Phase 3 · Streaming an agent's steps; 13.01 · From notebook to service
**Time:** ~45 minutes

## Learning Objectives

- Design an event protocol for agent runs (`run.started`, `step.started`, `tool.started`, `tool.finished`, `text.delta`, `run.completed`) that a UI can render without knowing the agent's internals.
- Serve it as server-sent events from an append-only event log, with ids, `retry`, and keep-alive comments.
- Resume after a dropped connection with `Last-Event-ID`: no duplicates, no gaps.
- Measure what streaming changes: time until the user sees progress, compared with total run time.

## The Problem

A customer asks about an order. The model requests a search, then waits for the order service. You could stream every word the model writes and still leave the customer watching a spinner through the longest part of the run.

The UI needs a way to say that the search has started, even before there are any words to show.

Now consider what happens to that progress when the connection drops.

- A user on a train goes through a tunnel.
- A proxy kills idle connections after 60 seconds.
- A laptop goes to sleep.

The search may still be running on the server. When the customer returns, the page needs to catch up without starting a second search.

## The Concept

### Stream events, not tokens

Give a change in the run a name and a small payload. For instance, a tool-start event opens a row in the UI. A tool-finish event fills in its result and elapsed time.

| Event | Carries | The UI shows |
|-------|---------|--------------|
| `run.started` | task | The task, a working indicator |
| `step.started` | step number | A new row in the step list |
| `tool.started` | tool, arguments | "… searching orders" |
| `tool.finished` | ok, duration, a short preview | "✓ search_orders 400 ms: ..." |
| `text.delta` | a few words | The answer, growing |
| `run.completed` / `run.failed` | steps / error | Done, or a clear error |

This table is a contract between the agent and the UI. The screen can keep using it when you change the order service or switch models. You'll use the same idea for hooks in Phase 15.

### Why keep an event log

Give each run its own append-only log. When the agent has news, it adds an event with the next ID. Each connected client can then read the same history at its own pace.

1. **Resume.** A reconnecting client sends `Last-Event-ID: 6` and gets events 7 onwards.
2. **Late joiners.** A second tab, or a page reload, gets the whole run so far.
3. **Decoupling.** The agent never waits on a slow client. It appends and moves on.

### SSE details that matter

Server-sent events (SSE) carry these updates from the server to the browser over one HTTP response. Here’s how to read a frame from that stream.

| Line | Purpose |
|------|---------|
| `id: 7` | Lets the browser's `EventSource` send `Last-Event-ID` automatically on reconnect |
| `event: tool.finished` | The event type the client listens for |
| `data: {...}` | JSON on one line |
| `retry: 1000` | How long the browser waits before reconnecting |
| `: keep-alive` | A comment every few seconds, so idle proxies don't close the connection |

## Build It

```bash
cd code
python3 main.py
```

### Step 1: the log

Start in `RunEvents.emit`. The ID records the event's position in this run. After appending the event, the log wakes readers that were waiting for work.

```python
class RunEvents:
    def emit(self, type_, **data):
        with self.cond:
            self.events.append({"id": len(self.events) + 1, "type": type_, ...})
            self.cond.notify_all()

    def after(self, last_id, timeout):          # block until there's something after last_id
```

### Step 2: the stream

On connection, the handler reads the last ID the client received. It asks the log for later events and writes them in order. During an idle interval it can send a comment as a keep-alive.

```python
last = int(self.headers.get("Last-Event-ID") or 0)
while True:
    events, closed = run.after(last, timeout=2.0)
    if not events and not closed:
        self.wfile.write(b": keep-alive\n\n")
    for e in events:
        self.wfile.write(sse(e))
        last = e["id"]
    if closed and last >= len(run.events):
        return
```

If a write fails because the customer closed the page, only that handler stops. The agent still appends events that the next handler can read.

### Step 3: a client that drops once

The demo disconnects on purpose after the sixth event. Watch which ID the server sends first when the client reconnects with `Last-Event-ID: 6`.

### Output

The times at the left are measured from the start of this example run.

```text
   0.01s  ▶ Why did order 991's refund fail?
   0.01s    … search_orders({"order_id": "991"})
   0.41s    ✓ search_orders 400 ms: order 991: refund REJECTED by bank, code 51 (insufficient fu
   0.41s    … lookup_code({"code": "51"})
   0.41s    (connection dropped after event 6; reconnecting with Last-Event-ID: 6)
   0.71s    ✓ lookup_code 300 ms: code 51: the merchant account had insufficient funds at the
   0.71s    first words of the answer on screen
   1.34s  ■ done in 3 steps

  events received: 40 of 40; duplicates: 0; gaps: []
  streamed: first tool shown at 0 ms, first answer words at 0.71 s; without streaming, nothing until 1.33 s
```

Compare the timestamps with the event IDs.

1. **The first line appears at once.** The user sees the task and the first tool call at 0.01s, not at the end.
2. **The connection drops after event 6.** The client reconnects with `Last-Event-ID: 6`.
3. **Nothing is lost.** 40 of 40 events arrived, with no duplicates and no gaps.
4. **Without streaming,** the screen would stay empty until 1.33s.

Streaming changes how soon progress becomes visible. To measure how long the work itself took, use the completion event.

### Run the tests

```bash
python3 -m unittest -v
```

The tests stream over real HTTP. They cover:

- a full run
- a drop and resume
- a reconnect after the run has finished
- the screen built from the events

## Use It

| Concern | Here | Production |
|---------|------|------------|
| Transport | SSE over `http.server` | SSE (`EventSource` in browsers), or WebSockets when the client also sends (approvals, Lesson 3) |
| Event log | A list in memory | Redis Streams, Postgres, or the durable journal (Phase 13, Lesson 2) |
| Event types | Your own | Protocols like AG-UI define standard agent event types; vendor SDKs stream their own run events |
| Proxies | `X-Accel-Buffering: no`, keep-alive comments | Disable response buffering on the proxy or CDN for the stream route |

## Ship It

Use `outputs/skill-agent-event-stream.md` to specify the events for your own run. For each event, record what it carries, how the screen changes and how a returning client can recover it.

## Exercises

1. **Easy.** Add a `tool.progress` event for long tools (for example "page 3 of 10") and render it as a progress bar.
2. **Medium.** Batch `text.delta` events: send one every 50 ms with all the words since the last, instead of one per word. Measure the event count and how smooth it looks.
3. **Medium.** Open the stream in a browser with `EventSource` (serve a small HTML page), kill the server's connection mid-run, and watch the browser reconnect with `Last-Event-ID` by itself.
4. **Hard.** Keep the event log in SQLite so a client can resume even after the *server* restarts, and combine it with the durable runs from Phase 13 so the run itself also resumes.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Server-sent events | "SSE" | A one-way stream of text events over a normal HTTP response |
| Event log | "Run events" | An append-only, ordered list of a run's events with ids |
| `Last-Event-ID` | "Resume" | The header a reconnecting client sends so the server can continue after that event |
| Keep-alive comment | "Heartbeat" | An SSE comment line sent so idle connections stay open |
| Time to first progress | "Perceived latency" | How long until the user sees the agent doing something |

## Further Reading

- [WHATWG HTML Standard, Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html)
- [MDN, Using server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)
- [AG-UI protocol](https://docs.ag-ui.com/)
- [OpenAI Agents SDK, Streaming](https://openai.github.io/openai-agents-python/streaming/)
