# Structured Output & JSON Mode

> Check a model's JSON at three levels. Can you parse it, does it fit the schema, and did it capture what the customer said?

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 1 · Lessons 1–5
**Time:** ~50 minutes

## Learning Objectives

- Compare three ways of getting JSON from a model: prompt-only, JSON mode, and schema-constrained output.
- Extract JSON from replies that wrap it in prose or code fences, and validate it against a JSON Schema.
- Measure each method on the same task: strict parse rate, schema validity, and field accuracy.
- Know the limits: servers support only part of JSON Schema, and no mode can make the *values* correct.

## The Problem

Tom writes about a late order. Your support agent needs to turn his email into a record with an order ID, an issue type and a refund flag. A person can read a perfectly good JSON object inside a Markdown fence. A program that calls `json.loads` on the entire reply will reject it.

Even a reply that parses can contain an unknown issue type. A reply that passes the schema can still say Tom asked for a refund when he only asked for a delivery date. We'll use the same emails in three output modes so you can see which mistakes each mode catches. A token limit can also cut the object off before its closing brace.

## The Concept

### Three levels of enforcement

| Mode | How | Guarantees | Doesn't guarantee |
|------|-----|------------|-------------------|
| Prompt only | "Reply with JSON only" | Nothing | Syntax, shape, values |
| JSON mode | `format: "json"` (Ollama), `response_format: {"type": "json_object"}` (OpenAI) | Syntactically valid JSON | The right keys, types or values |
| Schema mode | `format: <schema>` (Ollama), `response_format: {"type": "json_schema", ...}` (OpenAI) | JSON matching your schema | That the values are *true* |

Think back to sampling in Lesson 3. Before choosing a token, a server that supports constrained decoding removes choices that would make the output impossible to complete according to the grammar. A schema lets you narrow those choices further.

If the server enforces `enum: [damaged, late, wrong_item, other]`, the completed `issue` must be one of those values. Choosing which one fits Tom’s email is still an extraction task.

### Always validate anyway

Even in schema mode, you validate on your side. Three reasons:

1. Providers support different subsets of JSON Schema.
2. You might switch to a model or endpoint without schema mode.
3. A truncated reply is invalid in any mode.

## Build It

```bash
cd code
python3 main.py
```

```text
clean       strict=True  parsed=True  valid=True  fields=4/4  []
chatty      strict=False parsed=True  valid=True  fields=4/4  []
wrong enum  strict=True  parsed=True  valid=False fields=2/4  ["'issue' must be one of ['damaged', 'late', 'wrong_item', 'other'], got 'delayed'", "'wants_refund' should be boolean, got str"]
bad id      strict=True  parsed=True  valid=False fields=3/4  ["'order_id' must match ^A-[0-9]{4}$, got '2044'", "unexpected 'mood'"]
truncated   strict=False parsed=False valid=False fields=0/4  ['no JSON object found']
```

These are five replies to the same email. Together they show the four ways JSON goes wrong: wrapped in chatter, wrong value, wrong shape, and cut off.

### Step 1: The task and schema

The task: extract four fields from six customer emails that have known correct answers.

| Field | Type |
|-------|------|
| `name` | string |
| `order_id` | `A-1234` or `null` |
| `issue` | one of four values |
| `wants_refund` | boolean |

The schema uses `required`, `additionalProperties: false`, a type list (`["string", "null"]`), `enum` and `pattern`.

### Step 2: `extract_json`

Separate strict parsing from recovery so the score tells you when your parser needed help. `extract_json` first tries the whole reply and then looks for an object inside it:

1. Strict `json.loads`.
2. The contents of a code fence, with or without a `json` tag.
3. The first `{...}` object found anywhere, using `raw_decode` so trailing text is ignored.

An object cut off halfway still fails. Lesson 7 feeds specific errors back for another attempt.

### Step 3: `validate`

This is a small validator for the schema features used here. It returns a list of specific errors, such as `'order_id' must match ^A-[0-9]{4}$, got '2044'`. That list is exactly what you'd feed back to a model for a retry.

One Python trap it handles: `True` is an `int` in Python. So a boolean must never pass as a number, and a number must never pass as a boolean.

### Step 4: Measure the three modes

```bash
python3 main.py --live 3       # 6 emails x 3 runs per mode, llama3.2, temperature 0.7
```

```text
mode     strict JSON extractable schema-valid fields right
prompt          5/18       18/18        15/18       65/72
         e.g. '``` {   "name": "Tom",   "order_id": "A-2044",   "issue": "late",   "wants_refund": true } ```'
json           18/18       18/18        15/18       66/72
         e.g. '{"name": "Tom", "order_id": "A-2044", "issue": "late", "wants_refund": true}'
schema         18/18       18/18        18/18       71/72
         e.g. '{"name": "Tom", "order_id": "A-2044", "issue": "late", "wants_refund": true}'
```

Here is what the table says:

1. **Prompt only: 13 of 18 replies were not strict JSON.** Most were JSON wrapped in a code fence. `extract_json` recovered all of them, so "extractable" is 18/18. But code that calls `json.loads` directly would have failed 72% of the time.
2. **JSON mode fixed syntax, not shape.** All 18 parsed strictly, but 3 were still schema-invalid. In a follow-up run, every error was the same: `issue` set to `"none"` or `null` on the product question (Sofia's email). The right answer there is `"other"`.
3. **Schema mode: 18/18 valid**, with the best field accuracy (71/72).
4. **The remaining error is about meaning.** In every mode, the model said Tom `wants_refund: true`. His email says "Just tell me when it's coming." The schema allows `true`, so constrained decoding can't help. Getting values right is still the model's job, and checking them is yours (Lesson 7).

### Step 5: Check which constraints the server supports

The implementation uses the anchored pattern `^A-[0-9]{4}$` for an order ID. During development, the lesson authors also encountered a server-side failure with a different pattern. A server failure needs a different response from a record with a bad order ID. Record the former as a service error. Return the latter as a field error the caller can correct.

Schema support varies for patterns, formats, `anyOf`, recursive definitions and string lengths. Check your working schema with a valid example and an invalid one on the endpoint you plan to use. Keep the same checks in the application so it can reject invalid data even if the server accepts it.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are eight tests:

- extraction from strict, fenced, unlabelled-fence and embedded JSON
- truncated and missing JSON
- the gold answers validating
- specific error messages
- `null` only where declared (including the live `issue: null`)
- bool/string confusion
- missing keys
- scoring

## Use It

Look for two features in your stack. One constrains generation on the server. The other validates the value your application actually receives.

| Provider / library | Schema-constrained output |
|--------------------|---------------------------|
| OpenAI | `response_format: {"type": "json_schema", "json_schema": {..., "strict": true}}`; strict tools too |
| Anthropic | Tool use with an `input_schema` (and structured outputs on newer models) |
| Ollama | `format: <JSON Schema>` on `/api/chat` and `/api/generate` |
| vLLM / llama.cpp | Guided decoding with JSON Schema, regex or grammars (GBNF) |
| Pydantic + Instructor / Outlines | Build the schema from a Python class; validate and retry; constrained generation for local models |

## Ship It

`outputs/skill-structured-output.md` is a skill that does four things:

1. It picks the strongest structured-output mode a provider supports.
2. It writes the schema.
3. It checks that the schema actually works on that server.
4. It adds client-side extraction and validation with specific error messages.

## Exercises

1. **Easy.** Set `max_tokens` to 15 in schema mode. What does the reply look like, and what does `score()` say?
2. **Medium.** Add `"confidence": {"type": "number"}` to the schema. Do the model's confidences line up with its errors (Tom's refund)?
3. **Medium.** Run the three modes at temperature 0. Which differences shrink, and which stay?
4. **Hard.** Implement a tiny constrained decoder for the `issue` field only. Use Lesson 4's raw mode, prefill everything up to `"issue": "`, and pick the enum value whose tokens have the highest total logprob (Lesson 1). Compare with schema mode.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| JSON mode | "Force JSON" | The server guarantees syntactically valid JSON, not a particular shape |
| Structured outputs | "Schema mode" | Generation constrained so the output matches a JSON Schema |
| Constrained decoding | "Grammar sampling" | Removing tokens that would break the schema or grammar at each step |
| Schema-valid | "Correct JSON" | Matches the schema's keys, types, enums and patterns; says nothing about truth |
| Field accuracy | "Got it right" | Each extracted value equals the known correct answer |

## Further Reading

- [OpenAI, Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [Ollama, Structured outputs](https://ollama.com/blog/structured-outputs)
- [JSON Schema, Understanding JSON Schema](https://json-schema.org/understanding-json-schema/)
- [Willard & Louf, *Efficient Guided Generation for Large Language Models* (2023), the Outlines paper](https://arxiv.org/abs/2307.09702)
