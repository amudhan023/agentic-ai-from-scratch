# Handling Malformed Actions

> Fix a tool request when its meaning is clear, and tell the model exactly what to correct when it isn't.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 3 · Lessons 1–4
**Time:** ~40 minutes

## Learning Objectives

- Classify the ways a model's tool call can be malformed: broken JSON, wrong shape, missing or extra arguments, wrong types, bad enum values, unknown tools, and calls written as text.
- Implement a repair layer that fixes only lossless problems (code fences, trailing text, trailing commas, Python-style quotes, numeric strings) and never runs model output as code.
- Validate arguments against the tool's JSON Schema, and turn every rejection into an error message the model can act on.
- Measure what a real model actually sends, instead of guessing.

## The Problem

A conversion fails and the model receives `"error: invalid arguments"`. It still has to guess whether it sent the wrong number, unit, or field name.

Now consider a valid `{"topic": "K2 height"}` object inside a Markdown fence. Removing the fence preserves exactly what the tool needs.

These cases call for different responses.

- **Too strict.** You reject calls that were obviously fine. This burns steps and tokens.
- **Too lenient.** You "fix" a call into something the model did not mean. For example, you guess that `look_up` means `lookup`, drop an argument you do not recognise, or round `"about 8611"` to `8611`.

If the validator guesses which unit the caller meant, it can return a perfectly plausible number in the wrong units.

You'll build a small catalogue of errors and use it to count which ones appear in real requests.

## The Concept

### The malformation catalogue

Read each row as a decision at the tool boundary. Is there one clear interpretation of the input?

| Problem | Example | Lossless to fix? | What we do |
|---------|---------|------------------|------------|
| Code fence | ` ```json {"topic": "K2"} ``` ` | Yes | Strip and run |
| Leading or trailing text | `Sure: {"topic": "K2"} I will now…` | Yes | Take the first JSON object |
| Trailing comma | `{"topic": "K2",}` | Yes | Remove it |
| Python literal | `{'topic': 'K2', 'exact': True}` | Yes | `ast.literal_eval`, which never runs code |
| Number as string | `{"value": "8611"}` for a `number` | Yes, if it parses exactly | Coerce |
| Not JSON | `topic=K2` | No | Reject with an example |
| Wrong shape | `["K2"]` | No | Reject: must be an object |
| Missing argument | no `unit_from` | No | Reject, name the argument |
| Extra argument | `"lang": "en"` | No (it may carry meaning) | Reject, list the allowed ones |
| Bad enum value | `"unit_from": "metres"` | No | Reject, list the valid values |
| Near-miss tool name | `look_up` | No | Reject with "Did you mean 'lookup'?" |
| Invented tool | `Evaluate` | No | Reject with the list of tools |
| Call written as text | `{"name": "lookup", "parameters": {…}}` in `content` | Yes, if it parses | Rewrite as a real tool call |

Repair surface details that leave the values intact. When a choice would change the tool, fields, or units, ask for a corrected request.

### Rejections are instructions

A good rejection gives the model enough information to correct the next call. Compare what you could do with these two replies.

```text
error: invalid arguments
error: invalid arguments for convert: 'unit_from' must be one of ['m', 'ft', 'km', 'mi'], got 'metres'.
       Example: {"value": 100, "unit_from": "m", "unit_to": "ft"}
```

The second error points to `unit_from`, gives its allowed values, and supplies a complete example. A caller can keep the valid fields and replace the one that failed.

## Build It

Run the catalogue. The event labels show which repairs happened before a tool ran or why the runner declined the call.

```bash
cd code
python3 main.py
```

```text
valid call            [-                           ] run lookup({"topic": "K2 height"})
code fence            [code_fence                  ] run lookup({"topic": "K2 height"})
trailing text         [trailing_text               ] run lookup({"topic": "K2 height"})
trailing comma        [trailing_comma              ] run lookup({"topic": "K2 height"})
single quotes         [python_literal              ] run lookup({"topic": "K2 height"})
number as string      [coerced                     ] run convert({"value": 8611.0, "unit_from": "m", "unit_to": "ft"})
not JSON at all       [bad_json                    ] error: arguments are not valid JSON. Send arguments as a JSON object, …
array, not object     [schema                      ] error: invalid arguments for lookup: arguments must be a JSON object, …
missing argument      [schema                      ] error: invalid arguments for convert: missing required argument 'unit_from'. …
extra argument        [schema                      ] error: invalid arguments for lookup: unexpected argument 'lang'; …
bad enum value        [schema                      ] error: invalid arguments for convert: 'unit_from' must be one of […], …
near-miss tool name   [unknown_tool                ] error: unknown tool 'look_up'. Did you mean 'lookup'? …
invented tool         [unknown_tool                ] error: unknown tool 'Evaluate'. Available: ['calculator', 'convert', 'lookup']
```

Read down to “number as string”. Those six requests reached a tool. The seven below it came back with a correction the caller could make.

### Step 1: `repair_json`

`repair_json` starts with strict `json.loads`. A valid object can move straight on to schema validation.

If that fails, it tries these fixes in order:

1. Strip code fences.
2. Skip leading text.
3. Decode only the first JSON value (`raw_decode`).
4. Remove trailing commas.
5. Try `ast.literal_eval`, for single quotes and `True`/`None`.

The last fallback uses `literal_eval` for Python literals. A function call fails that check. Each successful repair also emits an event, which lets you count how often a model needs that fallback.

### Step 2: `validate`

`validate` checks the schema features used by these tools. It verifies required fields, unexpected properties, value types, and allowed enum values.

Coercion is deliberately narrow. `"8611"` becomes `8611.0`, but `"about 8611"` is rejected. Also, `True` is not accepted as a number, even though Python treats `bool` as a kind of `int`.

### Step 3: `check_call` and the loop

`check_call` joins the stages. It either returns a checked argument object the runner can use or returns a specific error and an example.

`difflib` can suggest `lookup` for a misspelled name. The model still has to request the suggested tool explicitly.

A recognized request written as text gets a proper `tool_calls` entry and an ID. Otherwise its tool result would have no matching request in the next conversation. `max_corrections` limits repeated attempts.

### Step 4: Measure a real model

Try four tasks five times each and count the valid, repaired, and rejected calls.

```bash
python3 main.py --survey 5      # 4 tasks x 5 runs against llama3.2, temperature 0.8
```

The lesson author recorded this batch with `llama3.2`.

```text
20 runs, 20 tool calls (0 of them rescued from text)
     2  valid as sent
     5  repaired, then run
    13  rejected
why calls were rejected (one call can have several problems):
    14  schema: unexpected argument X
     4  schema: X must be one of [X, X, X, X]
     3  schema: X must be number
     1  schema: X must be string
stop reasons: {'final_answer': 20}
```

Two calls passed unchanged. Look at which part of the schema each of these examples violates or satisfies.

```text
How tall is K2 in feet?      lookup {"topic":"K2 height","unit_from":"feet"}
Convert 42.195 km to miles.  convert {"value":"42.195","unit_from":"km","unit_to":"mi"}
What is 17% of 2,340?        calculator {"expression":"{\"type\":\"string\",\"value\":\"(2340 * 0.17)\"}"}
```

Four findings come out of this:

1. **Arguments bleed between tools.** `unit_from` belongs to `convert`, but the model put it on `lookup`. Small models see all the schemas at once and mix them up. Showing fewer tools per step (Lesson 9) helps.
2. **Numbers arrive as strings.** All 5 repairs were `"42.195"`-style coercions. That one repair more than tripled the calls that ran (from 2 to 7).
3. **The model echoed the schema format** into the calculator's expression.
4. **It never retried.** Every run ended in `final_answer`. After a rejection, `llama3.2` answered from memory instead of fixing its call. Our error messages were specific and correct, and it still did not use them.

Returning an error creates a chance to recover. The survey also checks whether the model took that opportunity on its next turn.

Lesson 11 points to a possible explanation for this particular model. Its template displayed the schemas with the last user message. On a turn ending in a tool result, the model could lose that tool list. Exercise 2 explores how the next request might help.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are twelve tests. They cover every repair, the `literal_eval` safety check, the limits of coercion, the expected outcome of all 13 catalogue cases, near-miss hints, text-call rescue with a well-formed history, and the correction budget.

## Use It

At deployment time you can intervene both while the model generates a call and before your code executes it.

| Tool | What it does about malformed calls |
|------|-----------------------------------|
| OpenAI / Anthropic strict tool schemas | Constrained decoding: the API guarantees arguments match the schema, so most of this table cannot happen |
| Ollama `format` / llama.cpp grammars | The same idea for local models, using JSON Schema or a GBNF grammar |
| Pydantic `model_validate_json` | Validation with readable errors; feed `e.errors()` back to the model |
| Instructor | Wraps a model call in validate → feed errors back → retry |
| `json-repair` (PyPI) | Aggressive JSON repair. Useful, but it guesses more than this lesson allows |

Constrained decoding can enforce the supported parts of a schema during generation. Keep the application checks too. A value can be a valid number and still exceed the amount left on an order.

## Ship It

Apply `outputs/skill-tool-call-hardening.md` to review a runner against the catalogue. Its survey helps you decide which clearly defined repairs will actually help your model.

## Exercises

1. **Easy.** Add `integer` coercion. `"3"` becomes `3` for `integer` arguments, but `"3.5"` is rejected. Add a test for each case.
2. **Medium.** Add a policy option that drops unexpected arguments and says so in the observation (`note: ignored unknown argument 'unit_from'`). Re-run the survey. Do more runs end with an answer that came from a tool? Is dropping the argument lossless in the K2 example?
3. **Medium.** Pass only the tools that are relevant to the task (for example, no `convert` for arithmetic questions). Does argument bleed go down?
4. **Hard.** Use Ollama's `format` parameter (JSON Schema) to constrain a ReAct-style call (Lesson 2). Compare its malformation rate with the native tool-calling survey.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Malformed action | "Bad tool call" | A tool request that cannot be run as-is: bad JSON, wrong arguments, unknown tool |
| Lossless repair | "Fixing the JSON" | A change that everyone would agree keeps the model's intent, like stripping a code fence |
| Coercion | "Type casting" | Converting `"8611"` to `8611` when the schema says number and the string parses exactly |
| Rescue | "Parsing the text" | Turning a tool call written in `content` into a real `tool_calls` entry |
| Constrained decoding | "Structured outputs" | Making the model's sampler unable to produce output that breaks a schema or grammar |

## Further Reading

- [JSON Schema reference](https://json-schema.org/understanding-json-schema/reference)
- [OpenAI, Structured Outputs and strict function calling](https://platform.openai.com/docs/guides/structured-outputs)
- [Anthropic, Tool use: how to implement tool use](https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/implement-tool-use)
- [Ollama, Structured outputs](https://ollama.com/blog/structured-outputs)
- [Python docs, `ast.literal_eval`](https://docs.python.org/3/library/ast.html#ast.literal_eval)
