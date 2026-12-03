# Tool Errors as Observations

> A model can recover from a tool error only if the observation gives it enough information to choose its next call.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 2 · Lessons 1–3; Phase 3 · Lesson 1
**Time:** ~40 minutes

## Learning Objectives

- Raise typed tool errors (not found, invalid input, rate limited) with a hint and optional details.
- Render the same error four ways (traceback, terse, rule, exact) and compare what each tells the model.
- Measure how often a real model's *next* call recovers from each style.
- Know when a better error message isn't enough, and the tool should handle the input itself.

## The Problem

A customer gives the order number as 1001, while your lookup expects A-1001. If the lookup fails, the next model turn needs to know whether to try again, change the argument or ask the customer. Compare three ways of reporting the same failure.

The first is a traceback:

```text
Traceback (most recent call last):
  File "/home/you/agent/main.py", line 177, in failing_observation
    TOOLS[name](**args)
    ~~~~~~~~~~~^^^^^^^^
  File "/home/you/agent/main.py", line 79, in lookup_order
    raise NotFound(f"no order with id {order_id!r}", hint="Order ids look like 'A-1001' (letter A, dash, 4 digits).",
                   **extra)
main.NotFound: no order with id '1001'
```

The second is terse:

```text
error: not found
```

The third is structured:

```json
{"error": "not_found", "tool": "lookup_order", "message": "no order with id '1001'", "retryable": false,
 "hint": "Order ids look like 'A-1001' (letter A, dash, 4 digits).", "did_you_mean": {"order_id": "A-1001"}}
```

The traceback helps a developer locate code. The short message only says the lookup failed. The structured version says what the input looked like and supplies a possible correction. We'll compare the model's *next call* to see whether it uses that information.

## The Concept

### A tool error has four parts

| Part | Example | Why the model needs it |
|------|---------|------------------------|
| Kind | `not_found`, `invalid_input`, `rate_limited` | Different kinds need different fixes |
| Message | `no order with id '1001'` | What happened, with the bad value quoted |
| Retryable | `true` only for transient errors | Whether sending the same call again can help |
| Hint / did_you_mean | "ids look like A-1001" / `{"order_id": "A-1001"}` | What to send instead |

### Four styles in this lesson

| Style | Contains |
|-------|----------|
| traceback | Python's full stack trace |
| terse | `error: not found` |
| rule | Kind, message, retryable, and a general hint |
| exact | The same, plus `did_you_mean`: the corrected value, when the tool can work it out |

## Build It

```bash
cd code
python3 main.py              # the four styles for each failure
python3 main.py --live 3     # does llama3.2's next call recover?
```

### Step 1: Typed errors

`ToolError` carries a `kind`, `retryable`, a `hint` and `details`. `NotFound`, `InvalidInput` and `RateLimited` set their kind and retryability once. So a tool only has to raise the right class with a message.

### Step 2: Tools that know the fix

Each tool fails realistically, and several can compute the correct value:

- `lookup_order` finds the order whose digits match `1001`.
- `get_weather` knows Bombay is now Mumbai.
- `convert` maps "EURO" to "EUR".
- `book_room` resolves "this Friday" to `2026-11-27` using `resolve_weekday`.

That value goes into `details["did_you_mean"]`. Only the `exact` style shows it.

### Step 3: Measure the next call

Start each trial just after the same failed call, then change only the error style. A "Continue" user turn keeps the tools visible to llama3.2, as in Phase 3 · Lesson 4. Score the next tool name and arguments. A polite explanation by itself doesn't recover the lookup.

```text
scenario             traceback       terse        rule       exact
wrong id format            0/3         0/3         0/3         0/3
renamed city               0/3         0/3         0/3         3/3
bad currency code          3/3         3/3         3/3         3/3
vague date                 0/3         0/3         0/3         0/3
rate limited               3/3         3/3         3/3         3/3
total                     6/15        6/15        6/15        9/15
```

An earlier run had a single "actionable" style, before the rule/exact split. It put the replacement city in its hint ("'Bombay' is now called 'Mumbai'"). It scored the same 9/15, with the same 3/3 on the renamed city.

### Step 4: What the model actually did

Here is what the calls behind the table show.

1. **The default reaction to any error was to send the same call again.** After "wrong id format", every style got `lookup_order({"order_id": "1001"})` again. After "vague date", every style got `book_room({"date": "this Friday"})` again.
2. **That's why "rate limited" scored 3/3 everywhere.** Retrying the same call *is* the fix there, so even a traceback "worked". Don't read a pass as proof that the model understood.
3. **"Bad currency code" scored 3/3 everywhere because the model already knew the answer.** It sent `EUR` without needing the hint.
4. **The exact value helped once: the renamed city.** With `did_you_mean: {"city": "Mumbai"}`, the model switched to Mumbai 3/3. The general rule alone never got it there.
5. **The exact value didn't help for the order id or the date**, even though `A-1001` and `2026-11-27` were right there in the error. The model kept the user's own wording. We have no confident explanation for why the city was different. What matters is the measurement.

### Step 5: What to do with that

When your service can determine the intended value, the `exact` style lets you include it. In these trials it tied or improved on the other styles. A suggestion should come from the data the service has, such as a known city alias.

But for llama3.2, better messages fixed only one case in five. When a tool can work out the right value without ambiguity, consider letting the tool *accept* it. For example, `book_room("this Friday")` could resolve the date itself and say so in its result ("booked 2026-11-27, this Friday"). That is tool design, and Lesson 6 covers it.

Run the same comparison on the model you deploy. Its handling of retries and suggested values can change the result.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are ten tests:

- the traceback and terse styles
- rule versus exact output
- the retryable flag
- every scenario failing first
- computed suggestions
- weekday resolution
- rate limit, then success
- the recovery checks (including the live repeated calls)
- the conversation shape

## Use It

| Where | Error convention |
|-------|------------------|
| MCP | Tool results with `isError: true` and a text content block the model reads |
| Anthropic | `tool_result` with `is_error: true` |
| OpenAI Agents SDK | `failure_error_function` controls the text the model gets when a tool raises |
| LangChain / LangGraph | `ToolException`, `handle_tool_error` to turn exceptions into messages |

Most frameworks let you control the error *text*. Use that. Send a structured, specific message, never a raw traceback. A traceback also leaks file paths and internals.

## Ship It

`outputs/skill-tool-error-messages.md` is a skill that rewrites a project's tool errors into typed, model-facing observations. Each one has a kind, a retryable flag, a hint and a computed `did_you_mean`. The skill also measures recovery on the real model.

## Exercises

1. **Easy.** Add a `PermissionDenied` error kind (not retryable) and a tool that raises it. What hint would help?
2. **Medium.** Make `book_room` accept "this Friday" by resolving it itself, and return "booked 2026-11-27 (this Friday)". Re-run the scenario. What does the model say to the user now?
3. **Medium.** Remove the "Continue" user turn from `conversation()`. How do the scores change? (Hint: Phase 1 · Lesson 4.)
4. **Hard.** Run the same table against a hosted model by pointing `next_call` at its API. Does the exact style beat the rule style there?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Tool error observation | "Error message" | The text the model gets back when a tool fails |
| Retryable | "Transient" | Sending the same call again might succeed |
| Hint | "Error help" | A general rule for fixing the input |
| did_you_mean | "Suggestion" | The exact corrected value, computed by the tool |
| Recovery | "Self-correction" | The model's next call fixes the problem |

## Further Reading

- [Anthropic, Tool use: handling errors with `is_error`](https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/implement-tool-use#handling-tool-use-and-tool-result-content-blocks)
- [Model Context Protocol, Tools: error handling](https://modelcontextprotocol.io/docs/concepts/tools#error-handling-2)
- [Anthropic Engineering, *Writing effective tools for agents*](https://www.anthropic.com/engineering/writing-tools-for-agents)
- [OpenAI Agents SDK, Handling errors in function tools](https://openai.github.io/openai-agents-python/tools/#handling-errors-in-function-tools)
