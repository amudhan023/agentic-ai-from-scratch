# Tracing with OpenTelemetry

> Give one agent run a shared trace ID so you can follow a model request all the way to the service that answered a tool call.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only; optional `with_otel.py` needs `opentelemetry-sdk`)
**Prerequisites:** Phase 0 · Tracing from day one; Phase 11 · Trajectory evaluation; Phase 7 · Streamable HTTP transport
**Time:** ~50 minutes

## Learning Objectives

- Implement spans with trace, span and parent IDs, and a context that follows the call stack.
- Instrument an agent with GenAI semantic-convention attributes for agent, model and tool spans.
- Propagate a trace into another service with the W3C `traceparent` header, and record errors as span status.
- Export spans in the OTLP JSON shape, and run the same instrumentation on the real OpenTelemetry SDK.

## The Problem

A shopper reports that the agent couldn't find a price. The model, tool and price service each logged a line, but three processes handled many shoppers at the same time. Searching for “price” brings back pieces of everyone’s run.

To investigate this shopper's run, you need to answer three questions.

1. Which tool call belonged to that conversation?
2. Did the price service fail, or did the agent pass it a bad argument?
3. How many tokens did the whole run cost?

A *span* records one operation, including when it started and ended. Link each child span to the operation that called it, and give the whole tree one trace ID. Now you can follow the shopper's request across services.

## The Concept

| Piece | What it is |
|-------|------------|
| Trace | All spans for one request, sharing a 32-hex-character `trace_id` |
| Span | One operation: name, `span_id`, `parent_id`, start/end time, attributes, events, status |
| Context | "Which span is current", so new spans become its children (Python `contextvars`) |
| Kind | `INTERNAL` (agent logic), `CLIENT` (calling out, e.g. a model API), `SERVER` (handling a request) |
| Status | `UNSET`, `OK` or `ERROR` with a message; exceptions also become span events |
| Propagation | `traceparent: 00-<trace_id>-<span_id>-01` carries context to another process |
| Exporter | Sends finished spans somewhere: console, file, or an OTLP endpoint |

OpenTelemetry's GenAI semantic conventions give these attributes standard names. The example uses `opentelemetry-semantic-conventions` 0.66b2.

| Span | Name | Key attributes |
|------|------|----------------|
| Agent run | `invoke_agent {agent}` | `gen_ai.operation.name=invoke_agent`, `gen_ai.agent.name` |
| Model call | `chat {model}` | `gen_ai.operation.name=chat`, `gen_ai.provider.name`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, `gen_ai.response.finish_reasons` |
| Tool call | `execute_tool {tool}` | `gen_ai.operation.name=execute_tool`, `gen_ai.tool.name`, `gen_ai.tool.call.id` |

Two configuration choices affect the data you collect.

- Pin the conventions version. The GenAI names used here come from a version marked as in development.
- Choose whether to capture message content. Prompts and completions can contain personal data, so this example requires `TRACE_CAPTURE_CONTENT=1` to collect it.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: spans and context

```python
@contextmanager
def start_as_current_span(self, name, kind="INTERNAL", parent=None, **attributes):
    current = _current.get()
    if parent:                       # continuing a trace from another process
        trace_id, parent_id = parent
    elif current:                    # child of whatever span is current
        trace_id, parent_id = current.trace_id, current.span_id
    else:                            # a new trace
        trace_id, parent_id = secrets.token_hex(16), None
    ...
    token = _current.set(span)
    try:
        yield span
    except Exception as exc:
        span.record_exception(exc)
        raise
    finally:
        span.end_ns = time.time_ns()
        _current.reset(token)
```

The context manager makes the new span current while its block runs, then restores its parent on exit. A Python `ContextVar` lets nested calls find the active span, including when different `asyncio` tasks run on the same thread.

### Step 2: instrument the agent

1. `run_agent` opens the outer span, `invoke_agent shopper`. Calls made while it runs can use it as their parent.
2. Each call through `traced_llm` creates a `chat {model}` CLIENT span and records token usage.
3. A tool call gets an `execute_tool {name}` span. If the tool raises an exception, the agent records it on that span and gives the model an error observation so it can try again.

### Step 3: cross a process boundary

```python
out = tools[name](**args, traceparent=traceparent(tool_span))     # the agent side
...
with REMOTE.start_as_current_span(f"GET /price/{item}", kind="SERVER",
                                  parent=parse_traceparent(traceparent)): ...   # the service side
```

The price service has its own `Tracer`, just as it would in another process. The caller sends a W3C `traceparent` header. The service reads the shared trace ID and the caller's span ID before starting its server span. This same header can travel over HTTP, including MCP Streamable HTTP and A2A calls.

### Step 4: run it

```text
trace a2390d54962de6143c8f38ca9c89ec13 (10 spans, 2 services):

invoke_agent shopper                       48.7 ms
  chat llama3.2                              12.5 ms  model=llama3.2, input_tokens=312, output_tokens=41
  execute_tool price                          3.5 ms  name=price
    GET /price/notebook                         3.3 ms
  execute_tool price                          3.8 ms  name=price  ERROR KeyError: "no price for 'pens'"
    GET /price/pens                             3.8 ms    ERROR KeyError: "no price for 'pens'"
  chat llama3.2                              12.5 ms  model=llama3.2, input_tokens=401, output_tokens=22
  execute_tool price                          3.7 ms  name=price
    GET /price/pen                              3.6 ms
  chat llama3.2                              12.5 ms  model=llama3.2, input_tokens=455, output_tokens=15

tokens: 1168 in / 78 out · spans with errors: ['execute_tool price', 'GET /price/pens']
OTLP-shaped JSON: 9,646 bytes written
```

Follow the failing branch in the tree and then look at the model's next turn.

1. The agent asked for `pens` (plural).
2. The price service had no such item.
3. The agent retried with `pen` on its next turn.
4. The whole run used 1,168 input tokens.

The token counts in this example come from the scripted model. On a live run, look for the usage returned by the model provider.

### Step 5: the real SDK

To see what changes when you adopt the SDK, open `with_otel.py`. It keeps `run_agent` and `traced_llm` and supplies an adapter for `opentelemetry-sdk` 1.45.2. An in-memory exporter collects the spans, and the service reads the header with `TraceContextTextMapPropagator`.

```text
10 spans, trace ids: ['938d60a7a62aa9a2ed5fe5e1706e1e9a']
invoke_agent shopper                 INTERNAL status=UNSET
  chat llama3.2                        CLIENT   status=UNSET input_tokens=312
  execute_tool price                   INTERNAL status=UNSET
    GET /price/notebook                  SERVER   status=UNSET
  execute_tool price                   INTERNAL status=ERROR
    GET /price/pens                      SERVER   status=ERROR
  ...
```

Check the IDs first. Both simulated services contributed spans to one trace. Also notice the server span's `ERROR` status. By default the SDK's `start_as_current_span` records an exception that escapes the block and sets the error status.

For a deployed service, send the spans with an OpenTelemetry Protocol (OTLP) exporter. An OTLP backend such as Jaeger, Grafana Tempo, Honeycomb, Langfuse or Phoenix can then display the tree.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Tool | Relationship to OpenTelemetry |
|------|-------------------------------|
| OpenTelemetry SDK + OTLP exporter | The standard; vendor-neutral |
| OpenLLMetry, OpenInference | Auto-instrumentation libraries that emit GenAI spans for popular SDKs and frameworks |
| Langfuse, Arize Phoenix, LangSmith, Braintrust, Honeycomb, Datadog | Backends that accept OTLP traces (many also have their own SDKs) |
| Framework tracing (Agents SDK, LangGraph, Pydantic AI/Logfire) | Built-in tracing, often exportable to OTLP |

Keep span creation in the agent and choose the exporter when you configure the service. That lets you send the same instrumentation to a different backend.

## Ship It

Use `outputs/skill-agent-tracing.md` to decide how someone on call will find and read a run. It covers the following pieces.

- span names and GenAI attributes for agent, model and tool spans
- error status
- `traceparent` propagation to tools and services
- a content-capture policy
- an exporter choice

## Exercises

1. **Easy.** Add `gen_ai.conversation.id` to the agent span, and print total tokens per conversation from the exported JSON.
2. **Medium.** Add a `retrieval` span (`gen_ai.operation.name=retrieval`) around a fake search tool, with the number of documents returned as an attribute.
3. **Medium.** Write a tiny HTTP price service with `http.server` that reads the `traceparent` header, and make `price()` call it with `urllib`. Check that the trace ID matches across processes.
4. **Hard.** Point `with_otel.py` at a real backend: add `opentelemetry-exporter-otlp`, run Jaeger or Phoenix locally in Docker, and send the trace. Then trace Phase 10's mini coding agent the same way.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Trace | "A request's journey" | All spans sharing one trace ID |
| Span | "A step" | One timed operation with attributes, events and status |
| Context propagation | "Passing the trace along" | Carrying trace and span IDs across function, async and process boundaries |
| traceparent | "Trace header" | The W3C header that carries trace context between services |
| Semantic conventions | "Standard attribute names" | Agreed names, like `gen_ai.usage.input_tokens`, so tools understand your data |
| OTLP | "The OpenTelemetry protocol" | The wire format for sending telemetry to collectors and backends |

## Further Reading

- [OpenTelemetry: semantic conventions for generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [OpenTelemetry: GenAI agent and framework spans](https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans/)
- [W3C Trace Context](https://www.w3.org/TR/trace-context/)
- [OpenTelemetry Python documentation](https://opentelemetry.io/docs/languages/python/)
- [OTLP specification](https://opentelemetry.io/docs/specs/otlp/)
