# Pydantic AI Typed Agents

> A typed refund agent checks both the shape of an answer and whether the refund makes sense for the order.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only; optional `with_pydantic_ai.py` needs `pydantic-ai-slim`)
**Prerequisites:** Phase 9 · The same loop, ten frameworks; Phase 1 · Parsing and validating with schemas; Phase 2 · Tool errors as observations
**Time:** ~45 minutes

## Learning Objectives

- Implement dependency injection through a `RunContext`, so tools get a database or client without globals.
- Deliver structured output through a `final_result` tool and validate it field by field.
- Use `ModelRetry` from tools and output validators to make the model correct itself, with a bounded retry count.
- Enforce a request budget with usage limits, and test it all with a function standing in for the model.

## The Problem

A refund of $120 can be perfectly valid JSON and still be wrong for a $79 order. Other mistakes show up earlier, such as a missing field or a string where the backend expects a number. The agent needs to distinguish these cases before the result reaches the backend.

Return specific validation errors to the model so it can correct the answer. Limit retries so an impossible request can't keep the runner busy indefinitely.

## The Concept

| Pydantic AI | What it does | Our version |
|-------------|--------------|-------------|
| `Agent(model, deps_type=, output_type=)` | A typed agent: deps in, output out | `Agent` |
| `RunContext[Deps]` | Passed to tools and validators; holds deps and retry count | `RunContext` |
| `@agent.tool` / `@agent.tool_plain` | Tools with or without the context | same |
| `output_type=SomeModel` | Exposed as a `final_result` tool; the arguments are validated | `final_result` + `validate()` |
| `ModelRetry("…")` | Sends a message back to the model and lets it try again | same |
| `@agent.output_validator` | Business rules on the validated output | same |
| `retries` (default 1) | Max retries per tool and for output before giving up | same |
| `UsageLimits(request_limit=50)` | Bounds model requests per run | same |
| `FunctionModel`, `TestModel` | Offline models for tests | `scripted_llm` |

### The retry loop for output

Follow one response through the runner. Its next action depends on what the model supplied and which checks pass.

| Model sends | Check | Result |
|-------------|-------|--------|
| Plain text | `output_type` isn't `str` | Retry: "please include your response in a tool call" |
| `final_result` with bad types | Schema validation | Retry with every field error listed |
| `final_result` that breaks a rule | Output validator raises `ModelRetry` | Retry with your message |
| Valid `final_result` | All checks pass | Return the typed object |

## Build It

```bash
cd code
python3 main.py
```

### Step 1: deps through the context

```python
@agent.tool
def get_order(ctx: RunContext[Deps], order_id: str) -> dict:
    """Look up an order by id."""
    if order_id not in ctx.deps.orders:
        raise ModelRetry(f"No order {order_id!r}. Order ids look like 'A-1001'.")
    return ctx.deps.orders[order_id]
```

The schema builder skips `ctx`. Only `order_id` is exposed to the model. The application supplies the services used to look up that order.

- In tests, `deps` is a dict.
- In production, it's your database client.
- Either way, there are no globals.

### Step 2: validate everything, report everything

`validate()` checks:

- required fields
- types (int is allowed for float, like Pydantic's lax mode)
- `ge` / `le` constraints
- unexpected fields

Collect the field errors before returning them. For example, the same reply might omit one field and use the wrong type for another.

```text
4 validation error(s) for RefundDecision: order_id: Input should be a valid string, got 7; refund: Input should be a valid boolean, got 'yes'; amount: Field required; unexpected fields: ['extra']
```

With both errors in one message, the model can fix them in one turn. Reporting them one at a time can cost an extra call per field.

### Step 3: output is a tool

```python
schemas.append({"type": "function", "function": {
    "name": "final_result", "description": "The final response which ends this conversation",
    "parameters": schema_for(self.output_type)}})
```

A `final_result` call proposes the final answer. Before returning it, the runner passes the arguments through `validate()`, then applies the output validators to the resulting object.

### Step 4: bounded retries

```python
def retry(key, call_id, msg):
    retries[key] = retries.get(key, 0) + 1
    if retries[key] > self.retries:
        raise UnexpectedModelBehavior(f"Exceeded maximum retries ({self.retries}) for {key}: {msg}")
```

Track the remaining retries separately for each tool and for the final output. A search that fails repeatedly can't consume the refund validator's retries.

### Step 5: run it

```text
tools offered: ['get_order', 'final_result']
model -> get_order({"order_id": "A-1001"})
      <- {"item": "headphones", "total": 79.0}
model -> final_result({"order_id": "A-1001", "refund": true, "amount": 120, "reason": "broken"})
      <- amount 120.0 exceeds order total 79.0
model -> final_result({"order_id": "A-1001", "refund": true, "amount": 79, "reason": "arrived broken"})

output: RefundDecision(order_id='A-1001', refund=True, amount=79.0, reason='arrived broken')
requests: 3, tool calls: 1
```

Read the reason attached to the $120 refund. Its amount had the right type, but exceeded the order total. That message gave the model enough information to propose a valid amount on its next turn.

### Step 6: the real library

`with_pydantic_ai.py` builds the same agent on `pydantic-ai-slim` 2.71.0. It uses `FunctionModel`, which lets a Python function play the model:

```text
tools offered: ['get_order'] + output tool: ['final_result']
model was told: amount 120.0 exceeds order total 79.0

output: RefundDecision(order_id='A-1001', refund=True, amount=79.0, reason='arrived broken')
requests: 3, tool calls: 1
```

Both versions produced the same result in three requests and one function tool call. Pydantic AI lists output tools separately. From the model's side, `final_result` is another tool it can call.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Need | Pydantic AI |
|------|-------------|
| Typed output | `output_type=YourModel` (also unions, lists, `NativeOutput`, `PromptedOutput` for other output modes) |
| Business rules | `@agent.output_validator` raising `ModelRetry` |
| Tool input problems | Raise `ModelRetry` in the tool |
| More attempts | `retries=2`, or `retries={"tools": 3, "output": 1}` for separate limits (2.71) |
| Budgets | `usage_limits=UsageLimits(request_limit=…, …)` |
| Unit tests | `TestModel` (auto-generates valid calls) or `FunctionModel` (you script it) |
| Tracing | Logfire / OpenTelemetry integration (Phase 11) |
| Multi-agent | Call another agent inside a tool (delegation), or use the graph library |

## Ship It

`outputs/skill-typed-agent-contract.md` is a skill for designing a typed agent contract. It covers:

1. The deps type.
2. The output model with constraints.
3. Business-rule validators that raise `ModelRetry` with fix-it messages.
4. Retry and usage limits.
5. A `FunctionModel` test for each failure path.

## Exercises

1. **Easy.** Add `le=1000` to `amount` and send a $5,000 refund. Read the retry message.
2. **Medium.** Make the output a union: `RefundDecision | Escalation`. How should the tools and `final_result` change?
3. **Medium.** Give `get_order` its own retry limit of 3 while output stays at 1.
4. **Hard.** Write a `TestModel`-style model for `main.py`. It reads the tool schemas and generates valid arguments automatically. Use it to smoke-test any agent without writing a script.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Dependency injection | "deps" | Passing services to tools through a context object instead of globals |
| RunContext | "ctx" | Per-run object with deps, retry count and messages |
| Output tool | "Structured output" | A `final_result` tool whose arguments are the typed answer |
| ModelRetry | "Self-correction" | An exception that becomes a message to the model and another attempt |
| Output validator | "Business rule" | A check that runs after schema validation and can raise ModelRetry |
| Usage limits | "Budget" | Caps on requests (and tokens) per run |

## Further Reading

- [Pydantic AI documentation](https://ai.pydantic.dev/)
- [Pydantic AI: agents](https://ai.pydantic.dev/agents/)
- [Pydantic AI: output](https://ai.pydantic.dev/output/)
- [Pydantic AI: dependencies](https://ai.pydantic.dev/dependencies/)
- [Pydantic AI: testing](https://ai.pydantic.dev/testing/)
