# Testing Tools in Isolation

> Test a tool directly for correctness, then use model trials to check whether it chooses and calls the tool correctly.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 2 · Lessons 2–6; Phase 0 · Lesson 8
**Time:** ~40 minutes

## Learning Objectives

- Write five kinds of tool test: examples, contract checks, seeded fuzzing, a fake HTTP backend, and a model-in-the-loop selection eval.
- Use fuzzing to find crashes a model will eventually trigger, and require that a tool either returns a valid result or raises a typed error.
- Test network failure modes (500s, bad JSON, impossible values, timeouts) against a real local server, with no internet.
- Judge a model's arguments by running them through the real tool, not by matching text.

## The Problem

A timer request for two hours returns two and a half. Where did the extra half hour come from? The model may have supplied the wrong argument, or the duration parser may have misread a correct argument. Running the whole agent again leaves those explanations tangled together.

Call the function with known examples first. You can test a duration with an extra character, a rates service returning a 500 and a response containing malformed JSON without spending tokens. Once those cases have predictable results or useful errors, a model trial can answer a narrower question about tool choice and arguments.

## The Concept

### Five kinds of test

| Test | Question | Needs a model? |
|------|----------|----------------|
| Unit (examples) | Does `parse_duration("1h30m")` return 5400? | No |
| Contract | Can a model use this tool: type hints, a docstring saying when to use it, every parameter described? | No |
| Fuzz | On thousands of odd inputs, does it ever crash or return nonsense? | No |
| Fake backend | Does it turn every upstream failure into a typed error? | No |
| Selection eval | Given real requests, does the model choose this tool, with correct arguments? | **Yes** |

Put the example, contract, fuzz and fake-backend tests in the offline suite from Phase 0 · Lesson 8. Run the selection evaluation when you change something the model sees, such as the descriptions, schemas or model version.

### The fuzzing rule

For any input, a tool must do one of two things:

1. Return a valid result.
2. Raise a typed `ToolError` with a message for the model.

For the duration tool, a valid result is a duration in seconds that satisfies the bounds. A negative number returned without an exception is still a failing case. This is why the test checks the value as well as catching unexpected exceptions.

## Build It

```bash
cd code
python3 main.py
```

```text
parse_duration_naive contract problems: ["parameter 'text' is not described in the docstring"]
                     fuzz (500 inputs): ValueError x261 e.g. 'm300', bad result int x42 e.g. '-5 '
parse_duration       contract problems: none
                     fuzz (500 inputs): no crashes

fake rates service:
  EUR   -> 0.92
  XYZ   -> invalid_input: unknown currency 'XYZ'
  ERR   -> upstream_error: rates service returned HTTP 500
  BAD   -> upstream_error: rates service returned invalid JSON
  NEG   -> upstream_error: rates service returned an unusable rate: -1
  SLW   -> upstream_error: rates service unreachable: timed out
  euro  -> invalid_input: currency code must be 3 letters, got 'euro'
```

### Step 1: Two versions of one tool

- `parse_duration_naive` handles the happy path (`1h30m`, `45m`, `90s`). It falls back to `int(text)` for everything else.
- `parse_duration` reads more units (`45 min`, `2 hours`, `1.5h`) and rejects anything it can't read completely. It caps durations at 30 days. Every time it refuses, it raises `InvalidInput` with a hint.

### Step 2: Contract checks

`contract_problems` inspects a function without calling it. It asks three things:

- Is the first docstring line long enough to tell a model when to use the tool?
- Does every parameter have a type hint?
- Is every parameter described?

The naive tool has an undocumented parameter. The function can still work in Python, but the generated schema gives the model little help with that argument. Lessons 2 and 6 show where those descriptions end up.

### Step 3: Seeded fuzzing

`random_inputs` mixes plausible fragments with random printable characters. The fragments include `1h`, `45 min`, `-5`, `ninety`, `12:30`, `999999999h` and an Arabic-Indic digit. The seed is fixed, so failures reproduce. `fuzz` applies the rule above.

In 500 inputs, the naive tool:

- crashed 261 times (`int("m300")`)
- returned 42 impossible results: negative durations, because `int("-5 ")` happily parses

The fixed tool had no failures, across five different seeds in the tests.

### Step 4: A fake backend

`FakeRates` is a real `ThreadingHTTPServer` on a random local port. It returns scripted responses per currency code:

- a good rate
- a 404
- a 500
- malformed JSON
- a negative rate
- a 2-second delay

`get_rate` maps each one to `InvalidInput` (the caller's fault) or `Upstream` (the service's fault). That is exactly the retryable / not-retryable split from Lesson 5 and Phase 3 · Lesson 6. The tests even point it at a closed port.

### Step 5: Selection eval, the part that needs a model

```bash
python3 main.py --live
```

Ten requests, four tools, llama3.2 at temperature 0:

```text
ARG   How many seconds is 1h30m?               -> parse_duration({"text": "{\"value\": \"1h30m\"}"})
ok    What's the euro exchange rate today?     -> get_rate({"code": "EUR"})
ARG   Convert 45 minutes to seconds.           -> parse_duration({"text": "{'type': 'string', 'description': 'the duration'}")
ARG   What is 2 hours in seconds?              -> parse_duration({"text": "2h30m"})
...
right tool 10/10, right tool and argument 7/10
```

The model chose the right tool every time. All three argument failures were on `parse_duration`:

1. The value was wrapped in a JSON object.
2. The schema's own text was copied in (Lesson 7 saw this habit too).
3. "2 hours" was changed to `"2h30m"`.

**The first version of this eval reported 10/10 for arguments.** It checked whether the expected text appeared somewhere in the arguments. But `"2"` is in `"2h30m"`, and `"1h30m"` is inside `{"value": "1h30m"}`.

Use `seconds_is(7200)` for the two-hour request. It passes the supplied value to `parse_duration` and checks the resulting number of seconds. Now a different spelling of the right duration can pass, while a perfectly readable duration with the wrong value fails.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are thirteen tests, all without a model:

- examples and typed refusals
- contracts for both tools
- serialisation
- reproducible fuzz inputs
- fuzzing finding the naive bugs, and passing the fixed tool on five seeds
- the fake backend's success and every failure mode
- a timeout
- an unreachable service
- argument checks that reject the live "2h30m"

## Use It

| Tool | For |
|------|-----|
| `pytest` / `unittest` | Unit, contract and fake-backend tests |
| Hypothesis | Property-based testing: generates and *shrinks* failing inputs to the smallest case |
| `responses`, `respx`, VCR.py | Faking or recording HTTP for tools that call APIs |
| MCP Inspector | Calling an MCP server's tools by hand, without a model |
| promptfoo, Inspect, Braintrust | Running tool-selection evals across models and prompt versions |

## Ship It

`outputs/skill-tool-test-suite.md` is a skill that writes a complete test suite for an agent's tools. It covers examples, contract checks, seeded fuzzing under the "valid result or typed error" rule, and a local fake backend for every upstream failure. It adds a selection eval that judges arguments with the real tool.

## Exercises

1. **Easy.** Add `"1d"` (days) to `UNITS`. Which existing test would have caught it if you'd broken the 30-day cap?
2. **Medium.** Rewrite the fuzzer with Hypothesis (`@given(st.text())`). What's the smallest failing input it finds for the naive tool?
3. **Medium.** Add a fake-backend case that returns a 200 with an HTML error page. What does `get_rate` raise?
4. **Hard.** Run the selection eval at temperature 0.7, five times. Which requests are stable, and which flip between right and wrong arguments?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Contract test | "Schema check" | Checking that a tool's signature and docs give a model what it needs |
| Fuzzing | "Random testing" | Running a function on many generated inputs to find crashes |
| Typed refusal | "Validation error" | A `ToolError` with a kind and a message, instead of a crash |
| Fake backend | "Mock server" | A local server that behaves like the real API, including its failures |
| Selection eval | "Tool-use eval" | Real requests to a real model, checking tool choice and arguments |

## Further Reading

- [Hypothesis documentation](https://hypothesis.readthedocs.io/)
- [Python docs, `http.server`](https://docs.python.org/3/library/http.server.html)
- [Model Context Protocol, Inspector](https://modelcontextprotocol.io/docs/tools/inspector)
- [Anthropic Engineering, *Writing effective tools for agents*: evaluating your tools](https://www.anthropic.com/engineering/writing-tools-for-agents)
