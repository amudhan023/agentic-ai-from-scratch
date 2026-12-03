# Parsing and Validating with Schemas

> Turn a parsed receipt into Python objects, then check whether the prices and quantities add up.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 1 · Lesson 6
**Time:** ~45 minutes

## Learning Objectives

- Write a JSON Schema validator for nested objects and arrays whose errors carry a path, like `$.items[1].qty`.
- Convert validated JSON into typed Python dataclasses using type hints (nested classes, lists, `Optional`, `Literal`).
- Check meaning that no schema can express, such as "the total equals the sum of the line items".
- Run a validate → feed errors back → retry loop, and measure first-try versus after-retry success on a real model.

## The Problem

A receipt lists two croissants. The model copies their combined price into the unit-price field. Every field has a plausible value, and the JSON can pass a schema check. Multiply the quantity by that unit price, though, and the total is wrong.

Your program needs a `Receipt` with typed `Item` objects, positive quantities and nonnegative prices. A schema checks individual fields. Python code can then compare the total with the sum of the line items. When a check fails, tell the model which field needs attention. Here's the kind of feedback it can use.

```text
$.date must match YYYY-MM-DD, got '03.11.2026'
```

## The Concept

### Three layers

| Layer | Catches | Tool |
|-------|---------|------|
| Shape | Wrong types, missing fields, extra fields, bad enums, bad formats, out-of-range numbers | JSON Schema validator |
| Types | Data that doesn't fit your program's classes | `from_dict` into dataclasses |
| Meaning | Values that are each fine but don't fit together | Plain Python rules |

Run these checks in order. By the time you multiply `qty` by `unit_price`, both values have the numeric types the calculation expects.

### Errors with paths

`$.items[1].qty: expected integer, got string` tells you and the model exactly where the problem is. In nested data, an error without a path is nearly useless.

### The repair loop

| Attempt | What the model sees |
|---------|---------------------|
| 1 | The receipt and the schema |
| 2 | Its reply, then "Your JSON has these problems: … Reply with corrected JSON only." |
| 3 | The same, with the new errors |
| Give up | Return no result, plus every attempt's errors, for logging or human review |

The example stops after three attempts. The caller gets either a usable receipt or a record of the failures, and can budget for at most three model calls.

## Build It

```bash
cd code
python3 main.py
```

```text
attempt 1: ["$.currency: must be one of ['INR', 'USD', 'EUR'], got '$'", '$.items[1].qty: expected integer, got string']
attempt 2: ['$.total: 13.0 does not equal the sum of qty x unit_price = 20.5']
attempt 3: valid

result: Receipt(store='Blue Bottle Coffee', currency='USD', items=[Item(name='Latte', qty=1, unit_price=5.5), Item(name='Croissant', qty=2, unit_price=3.75)], total=13.0, date='2026-11-03')
```

A scripted model makes one mistake at each layer:

1. **Attempt 1 fails the schema.** The currency is `$`, and a quantity is a string.
2. **Attempt 2 passes the schema but fails the rule.** The model wrote the croissants' line price (7.50) as the unit price.
3. **Attempt 3 is valid at every layer.**

### Step 1: `validate` with paths

This is a recursive validator. It supports:

- `type` (including type lists)
- `enum`, `minLength`, `pattern`
- `minimum` / `maximum`, `minItems`
- `items`, `required`, `additionalProperties`

Each recursive call extends the path. `is_type` treats `True` as a boolean only, never as an integer. It accepts any integer where a number is expected.

### Step 2: `from_dict` into dataclasses

It reads the dataclass's type hints and converts field by field:

- nested dataclasses
- `list[Item]`
- `Literal["INR", "USD", "EUR"]`
- `Optional[str]` (a missing field or `null` becomes `None`)
- `int` widened to `float` where a `float` is declared

If conversion fails, `TypeError` includes the field path. You get a typed object only when all its fields convert. Pydantic offers a more complete version of this step.

### Step 3: `check_rules`

For each item, multiply quantity by unit price. Round the sum to two decimal places and compare it with `r.total`. A difference larger than one cent produces an error at `$.total`. The function also checks each item’s quantity and includes its index if it is too small.

### Step 4: `parse_receipt`, the loop

Each attempt runs all three layers. If anything fails, the reply and the full error list go back to the model as the next user message. After three failures, the function returns `None` with every attempt's errors.

### Step 5: A real model

```bash
python3 main.py --live 3     # 5 receipts x 3 runs, llama3.2, JSON mode, temperature 0.7
```

```text
  valid but wrong: Receipt(store='Bäckerei Münler', currency='EUR', items=[Item(name='Brezel', qty=3, unit_price=1.2), Item(name='Kaffee', qty=1, unit_price=2.8)], total=6.4, date='2026-11-03')
valid on first try: 9/15   valid within 3 attempts: 15/15   correct vs gold: 14/15   avg attempts 1.40
first-attempt errors:
    3  $.date: must match ^[0-9]{4}-[0-9]{2}-[0-9]{2}$, got '03.11.2026'
    2  $.date: must match ^[0-9]{4}-[0-9]{2}-[0-9]{2}$, got '11/04/2026'
    1  $.type: not allowed
```

An earlier run of the same command gave 10/15 on the first try, 15/15 within three, and 14/15 correct.

Compare the first attempt with the final result, then compare that result with the original receipt.

1. **The repair loop turned 9/15 into 15/15.** Every first-try failure was fixed by feeding the specific error back. The cost was 1.4 calls per receipt on average.
2. **Most failures were dates copied as written.** The German receipt's `03.11.2026` and the American `11/04/2026` were passed through. They should have become `2026-11-03` and `2026-11-04`. The error message quotes both the pattern and the bad value, and that was enough to fix them.
3. **One reply copied the schema's own `"type"` key** into the data. `additionalProperties: false` caught it.
4. **All the rules passed, and the result was still wrong.** The extracted name contained "Münler" where the receipt said "Müller". The model mangled the name while copying it. No check knew the right name, so nothing failed. Validation catches inconsistency, not every error. Only the gold answer (or a human) caught this one.

One more note. In the live run, every total matched its items on the first try, so the sum rule never fired. It did fire in the scripted demo. Keep it anyway: with prices like 0.15 each × 12, it is an easy rule to break.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are eleven tests:

- a valid receipt
- errors with paths
- types, including bool/int/float edge cases
- `minItems`
- nested dataclass conversion
- conversion errors with paths
- int-to-float widening
- the sum rule
- the repair loop feeding errors back
- giving up after three attempts
- the live "Münler" receipt passing every check while failing the gold comparison

## Use It

| Library | Does what this lesson does |
|---------|----------------------------|
| Pydantic | Shape, types and custom validators (`@field_validator`, `@model_validator` for cross-field rules); `ValidationError.errors()` with locations |
| Instructor | Wraps a model call with a Pydantic model; retries with the validation errors (`max_retries`) |
| `jsonschema` | Full JSON Schema validation with error paths (`error.json_path`) |
| OpenAI Agents SDK / PydanticAI | Structured `output_type`s validated with Pydantic, retried on failure |

## Ship It

`outputs/skill-validate-and-repair.md` is a skill that adds the three validation layers and a bounded repair loop to any code that turns model output into data. It gives path-qualified error messages, and it reports first-try versus repaired success.

## Exercises

1. **Easy.** Add `"maxItems": 20` support to `validate`, and a rule that `date` is not in the future.
2. **Medium.** Make the repair message include only the *new* errors since the last attempt. Does it need fewer retries?
3. **Medium.** Add a rule that the store name must appear in the receipt text (case-insensitive). Does it catch "Münler"? What does it break?
4. **Hard.** Port `Receipt` and the rules to Pydantic, and run the same live measurement with Instructor-style retries. Compare first-try and after-retry numbers.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| JSON path | "Where the error is" | A location like `$.items[1].qty` inside nested JSON |
| Parsing into types | "Deserialising" | Turning a dict into typed objects, checking each field's type |
| Cross-field rule | "Business logic" | A check involving several fields at once, which a schema can't express |
| Repair loop | "Retry with feedback" | Sending validation errors back so the model corrects its own output |
| Valid but wrong | "Passes checks" | Output consistent with every rule and still incorrect |

## Further Reading

- [Pydantic, Validators](https://docs.pydantic.dev/latest/concepts/validators/)
- [Instructor, Retrying with validation errors](https://python.useinstructor.com/concepts/retrying/)
- [python-jsonschema, Handling validation errors](https://python-jsonschema.readthedocs.io/en/stable/errors/)
- [JSON Schema, Understanding JSON Schema](https://json-schema.org/understanding-json-schema/)
