# Add Tracing from the Start

> When an agent gives a wrong answer, the final response rarely tells you what happened along the way. Tracing records each model and tool call so you can find the problem.

**Type:** Build
**Languages:** Python 3.10+ (standard library only)
**Prerequisites:** Phase 0 · Python and TypeScript for agents
**Time:** ~35 minutes

## What you'll learn

- Understand traces and spans, and why they are especially useful for agents.
- Build a tracer with nested spans that works across threads and asyncio tasks using `contextvars`.
- Record model and tool calls with OpenTelemetry GenAI attribute names (`gen_ai.*`).
- Export traces as JSONL, remove secrets, and display a waterfall showing time and token usage.

## Why agents need traces

An agent gives a support customer the wrong answer. Where did things go wrong? The model may have misunderstood the question. Retrieval may have returned the wrong document. Or a tool may have failed, and the agent may have continued without handling the error properly.

The final answer does not show which step caused the problem.

Agent runs can also be long. A coding agent might make more than 50 model calls and 100 tool calls for one task. Debugging that with `print()` statements quickly becomes difficult. Adding logs after a production problem happens is too late; the details of that run may already be gone.

A simple habit helps: wrap every model call and tool call in a **span** from the beginning.

Later lessons use these traces too:

- Phase 11 evals score agent *trajectories*. A trajectory is the sequence of steps recorded in a trace.
- When a loop gets stuck in Phase 3, the first useful question is often: "Can we look at the trace?"

## Understand traces and spans

| Concept | Meaning | Example in an agent |
|---------|---------|---------------------|
| **Trace** | All recorded work for one request, linked by a `trace_id` | One complete agent run |
| **Span** | One timed operation with a name, start and end times, status, and attributes | A model call or tool call |
| **Parent** | The span that was active when another span started | The agent run contains its model-call spans |
| **Attributes** | Key/value details about a span | Model name, token count, tool name, arguments |
| **Events** | Notes recorded at a particular time inside a span | An exception or retry |

### Use standard GenAI attribute names

OpenTelemetry defines standard attribute names for generative AI operations. Using them makes it easier to send your traces to tools such as Jaeger, Grafana, Langfuse, and Arize Phoenix without renaming every field.

| Attribute | Example |
|-----------|---------|
| `gen_ai.operation.name` | `chat`, `execute_tool`, `invoke_agent` |
| `gen_ai.request.model` | `llama3.2` |
| `gen_ai.usage.input_tokens` / `gen_ai.usage.output_tokens` | `412` / `28` |
| `gen_ai.response.finish_reasons` | `["tool_calls"]` |
| `gen_ai.tool.name` / `gen_ai.tool.call.id` | `lookup_order` / `call_2` |
| `gen_ai.agent.name` | `support-bot` |

These semantic conventions are still marked as development status, so names may change. Keep the attribute names in one place in your code to make future updates easier.

### Keep track of the current parent span

When a new span starts, the tracer needs to know which span should be its parent. You do not want to pass that parent manually through every function.

Python's `contextvars.ContextVar` can hold the current span. It behaves differently for async tasks and threads:

- **asyncio tasks** copy the current context when they are created. Each task can keep the correct parent span.
- **New threads** start with an empty context. A span created in a normal thread may become a separate root trace. Use `contextvars.copy_context().run(fn)` to pass the current context into the thread.

The tests in this lesson check this thread behavior so it is clear when context needs to be copied.

### Two rules for safe tracing

1. **Record errors and re-raise them.** Mark the span as `error`, add an `exception` event, and let the exception continue to the caller. Do not hide failures just to keep the trace clean.
2. **Remove secrets before exporting.** Traces may contain prompts, tool arguments, and request headers. Use the redactor from Lesson 04 before writing trace data to a file or sending it to a backend.

## Build it

Run the example from the lesson's `code` folder:

```bash
cd code
python3 main.py                      # Trace a scripted support agent
python3 main.py traces/run.jsonl      # Render a saved trace again
```

### 1. Create spans with `Tracer.span()`

Here is how a span looks in code:

```python
with tracer.span("chat llama3.2", {"gen_ai.operation.name": "chat"}) as s:
    ...
```

When this block starts, the tracer:

1. Creates a span whose parent is the span that is currently active.
2. Makes the new span the current span.
3. Restores the previous span when the block ends.

The previous span is restored even if an exception occurs. The tracer records the exception and then re-raises it.

### 2. Add spans to the agent

`run_agent` creates three kinds of spans:

- One `invoke_agent` span for the complete run.
- One `chat ...` span for each model call, including token usage.
- One `execute_tool ...` span for each tool call, including the tool name, call id, and arguments.

The demo intentionally calls `lookup_order` with an order that does not exist. The span records the error, and the agent loop continues.

There is an important detail in the implementation. An earlier version tried to turn keyword arguments such as `gen_ai_usage_input_tokens=` into dotted attribute names automatically. It produced `gen.ai.usage_input_tokens`, which was wrong. The summary then reported **zero model calls**.

Underscores can be part of attribute names, so converting them automatically is unsafe. The tracer now receives the exact dotted names in a dictionary. For instrumentation, explicit names are safer than clever shortcuts.

### 3. Read the waterfall

The demo renders the spans as a timeline:

```text
session                                595ms |████████████████████████████|
  invoke_agent support-bot             595ms |███████████████████████████ |
    chat scripted-model                123ms |█████                       | 412→28 tok
    execute_tool search_docs            55ms |     ███                    |
    chat scripted-model                105ms |        █████               | 530→31 tok
    execute_tool lookup_order           31ms |             █              | ERROR 'order A-1009 not found'
    chat scripted-model                 95ms |              █████         | 601→30 tok
    execute_tool lookup_order           32ms |                   █        |
    chat scripted-model                154ms |                    ███████ | 688→42 tok

4 model calls (477ms, 2231→131 tokens), 3 tool calls (118ms), errors: ['execute_tool lookup_order']
```

This view helps answer three questions:

1. **Where did the time go?** Model calls used 477 ms. Tool calls used 118 ms.
2. **How is token usage changing?** Input tokens grew from 412 to 688 as the conversation history got longer. Phase 4 explores how that growth affects cost.
3. **What failed?** One `lookup_order` call failed. The agent then tried again with a different order id.

### 4. Export the trace

`export_jsonl` writes one JSON span per line. It calls `scrub()` before writing the data, so secrets are removed.

The demo deliberately adds a fake API key to a span attribute. The exported file contains `[REDACTED]`, and the program prints `redacted in file: True`.

JSONL is easy to append to and search. You can also load it into pandas or DuckDB with very little code.

### Run the tests

```bash
python3 -m unittest -v test_main
```

## Use tracing in real projects

- **OpenTelemetry SDK** (`opentelemetry-sdk`) provides the same `with tracer.start_as_current_span(...)` pattern, plus exporters that send traces to backends over OTLP.
- **OpenLLMetry** and **OpenInference** can automatically instrument OpenAI, Anthropic, and LangChain calls with `gen_ai.*` attributes.
- **Langfuse**, **Arize Phoenix**, **LangSmith**, and **Braintrust** provide trace viewers for LLM applications. Most support OTLP.
- The **OpenAI Agents SDK** and **Claude Agent SDK** include tracing for agent runs. You will compare their traces with your own in Phase 9.

## Take it further

`outputs/skill-trace-reader.md` contains instructions for a coding agent to inspect a JSONL trace and explain where time and tokens went. It looks for slow spans, failed tools, growing token counts, retry loops, and repeated operations that may be suspicious.

## Exercises

1. **Easy.** Add `gen_ai.usage.cost_usd` to each chat span using a model price table. Include the total cost in the summary.
2. **Medium.** Make spans created inside a `ThreadPoolExecutor` use the correct parent. Wrap the submitted function with `contextvars.copy_context().run`.
3. **Medium.** Add a `--slowest N` option when rendering a saved trace. Print the N slowest spans and their attributes.
4. **Hard.** Add this tracer to the agent loop from Phase 3, Lesson 1, then run it against Ollama. Compare a successful trace with one where the model writes its tool call as plain text.

## Key terms

| Term | In simple words |
|------|-----------------|
| Trace | All spans recorded for one request, connected by a shared `trace_id` |
| Span | One timed operation, with details, status, and a parent |
| Context propagation | Keeping track of the current span across async tasks and threads |
| GenAI semantic conventions | OpenTelemetry's standard attribute names for model and agent operations |
| Waterfall | A timeline that shows spans as bars, nested under their parent spans |

## Further reading

- [OpenTelemetry: Semantic conventions for generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [OpenTelemetry: Traces concepts](https://opentelemetry.io/docs/concepts/signals/traces/)
- [Python docs: `contextvars`](https://docs.python.org/3/library/contextvars.html)
- [Anthropic: Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)