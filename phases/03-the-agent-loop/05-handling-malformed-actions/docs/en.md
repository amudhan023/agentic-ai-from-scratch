# Handling Malformed Actions

> Repair what can't change the meaning. Reject the rest with an error that says exactly what to send instead.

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

In Lesson 1, every tool failure became an observation. That keeps the loop alive, which is good. But `"error: invalid arguments"` is a thin observation. Which argument? What should it look like?

Some failures should not be failures at all. Take `{"topic": "K2 height"}` wrapped in a Markdown code fence. The request is perfectly clear. Bouncing it back is a waste.

There are two ways to get this wrong:

- **Too strict.** You reject calls that were obviously fine. This burns steps and tokens.
- **Too lenient.** You "fix" a call into something the model did not mean. For example, you guess that `look_up` means `lookup`, drop an argument you do not recognise, or round `"about 8611"` to `8611`.

A lenient parser that guesses is a bug generator. It produces wrong answers that look right.

This lesson draws the line between the two. Then it measures where the calls of a real model actually fall.

## The Concept

### The malformation catalogue

Here are the common ways a tool call goes wrong. For each one, the question is the same: can we fix it without changing what the model meant?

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

Here is the rule of thumb: **if two people would agree on what the model meant, repair it. Otherwise, ask.**

### Rejections are instructions

A rejection is the only teaching signal the model gets in the middle of a run. So its quality matters. Compare these two:

```text
error: invalid arguments
error: invalid arguments for convert: 'unit_from' must be one of ['m', 'ft', 'km', 'mi'], got 'metres'.
       Example: {"value": 100, "unit_from": "m", "unit_to": "ft"}
```

The second one names the argument, lists the allowed values, and shows a valid call. A model has a real chance of fixing its mistake with that message.

## Build It

Run the demo. Each line is one kind of bad call from the catalogue, and what the layer did with it:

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

The first six lines ran. The last seven were rejected, each with a message that says what to fix.

### Step 1: `repair_json`

This function tries strict `json.loads` first. A well-formed call pays nothing for the repair layer.

If that fails, it tries these fixes in order:

1. Strip code fences.
2. Skip leading text.
3. Decode only the first JSON value (`raw_decode`).
4. Remove trailing commas.
5. Try `ast.literal_eval`, for single quotes and `True`/`None`.

Step 5 is safe because `literal_eval` only accepts literals. It never runs code. `__import__('os')` is rejected, and a test checks that. Each repair is recorded, so you can see how often your model needs it.

### Step 2: `validate`

This is a small subset of JSON Schema: `required`, `properties`, `additionalProperties: false`, `type` and `enum`.

Coercion is deliberately narrow. `"8611"` becomes `8611.0`, but `"about 8611"` is rejected. Also, `True` is not accepted as a number, even though Python treats `bool` as a kind of `int`.

### Step 3: `check_call` and the loop

`check_call` combines the repair and the validation. It returns one of two things: arguments that are ready to run, or an error that names the problem and shows an example call.

For unknown tools, `difflib` suggests the closest name. This is a hint only. The code never renames the tool automatically.

Inside the loop, a call written as text is **rescued**. That means it is rewritten into a real `tool_calls` entry with an id, so the history stays well-formed for the next request. A correction budget (`max_corrections`) stops a model that keeps sending junk.

### Step 4: Measure a real model

Now the important question: how often does a real model need all this? Let's find out with 4 tasks, 5 runs each:

```bash
python3 main.py --survey 5      # 4 tasks x 5 runs against llama3.2, temperature 0.8
```

This is what `llama3.2` sent while this lesson was being written:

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

Only 2 of the 20 calls were valid as sent. The calls themselves show why:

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

The last finding is the most important one. Good error messages are necessary, but they are not enough. Whether the model acts on them depends on the model and on what it can see.

Lesson 11 found a likely cause here. The `llama3.2` chat template only shows the tool definitions next to the last *user* message. So after a tool result, the model no longer sees any tools. Strong hosted models usually fix the call on the next turn. Exercise 2 tests another idea.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are twelve tests. They cover every repair, the `literal_eval` safety check, the limits of coercion, the expected outcome of all 13 catalogue cases, near-miss hints, text-call rescue with a well-formed history, and the correction budget.

## Use It

Real systems attack the same problem from several sides:

| Tool | What it does about malformed calls |
|------|-----------------------------------|
| OpenAI / Anthropic strict tool schemas | Constrained decoding: the API guarantees arguments match the schema, so most of this table cannot happen |
| Ollama `format` / llama.cpp grammars | The same idea for local models, using JSON Schema or a GBNF grammar |
| Pydantic `model_validate_json` | Validation with readable errors; feed `e.errors()` back to the model |
| Instructor | Wraps a model call in validate → feed errors back → retry |
| `json-repair` (PyPI) | Aggressive JSON repair. Useful, but it guesses more than this lesson allows |

If your provider offers constrained decoding, it is the best fix. Keep the validation layer anyway. Schemas cannot express every rule (for example, "amount must not exceed the order total"), and one day you will switch models.

## Ship It

`outputs/skill-tool-call-hardening.md` is a skill that audits a project's tool-call handling against the catalogue above. It adds a repair-and-validate layer with specific errors, and a survey script that measures malformations on your model.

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
