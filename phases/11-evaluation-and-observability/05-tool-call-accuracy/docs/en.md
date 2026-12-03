# Tool-Call Accuracy

> Grade the decision to call a tool, the tool name, the argument types and the argument values so you can see what needs fixing.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 11 · Golden tasks & datasets; Phase 2 · Tool schemas from first principles; Phase 2 · Testing tools in isolation
**Time:** ~40 minutes

## Learning Objectives

- Build a tool-call test set that includes "no tool needed" and "ask first" cases, not just happy paths.
- Score tool selection, schema validity and argument values separately, plus a confusion matrix.
- Normalise argument values (case, whitespace, number formats) and use predicates for free-text arguments.
- Measure a real model and read which failure mode it actually has.

## The Problem

A cheaper model gets the weather demo right. Before switching over, try requests that resemble an ordinary conversation. You might see it do any of the following.

- book calendar events when users say "thanks"
- send `"1,200"` as a string to a currency API that wants a number
- create events dated `18/12/2026` when the API wants `2026-12-18`

An eval made up entirely of obvious tool requests gives the model no chance to show that it calls tools too often. A single score also makes a wrong date look like a wrong tool.

## The Concept

| Metric | Question | Fails on |
|--------|----------|----------|
| Tool selection | Right tool, or rightly no tool? | Wrong tool; calling when it shouldn't; not calling when it should |
| Schema validity | Would the tool accept these arguments? | Missing required, unexpected keys, wrong types, values outside an enum |
| Argument values | Are the values that matter right? | Wrong city, wrong currency, wrong date format |
| Fully correct | All of the above | Anything |
| False calls / missed calls | Which way does selection fail? | Over-eager vs timid models |

Include requests that call for different kinds of decisions.

| Kind | Example | Expected |
|------|---------|----------|
| Clear call | "What's the weather in Paris?" | `get_weather(city="paris")` |
| Argument normalisation | "Convert 1,200 yen to Indian rupees" | `amount=1200, JPY → INR` |
| Format-sensitive | "Schedule a team lunch on 2026-12-18" | `date="2026-12-18"` |
| Free text | "What does the handbook say about parental leave?" | `search_docs(query contains "parental")` |
| No tool needed | "Thanks, that's all!", "What is 12 times 7?" | no call |
| Missing information | "Book a meeting with Priya" (no date) | no call: ask |

Use `want` for values that matter to the user. For “team lunch,” a few different event titles could work. The date needs to land on the requested day.

## Build It

```bash
cd code
python3 main.py
AGENT_BASE_URL=http://localhost:11434/v1 AGENT_MODEL=llama3.2 python3 main.py
```

### Step 1: schema check

```python
errs = [f"missing {r}" for r in spec["required"] if r not in args]
errs += [f"unexpected {k}" for k in args if k not in spec["properties"]]
# + type checks for numbers, + enum membership
```

### Step 2: value check after normalisation

```python
def norm(v):
    if isinstance(v, str):
        s = re.sub(r"\s+", " ", v.strip().lower())
        return float(s.replace(",", "")) if re.fullmatch(r"-?[\d,]+(\.\d+)?", s) else s
```

Lowercasing and trimming make `"Paris"` and `"paris"` equivalent for a value comparison. Removing number formatting can likewise make `"1,200"` match `1200`. The separate schema check still catches a string where the API needs a number. For free text, a predicate such as `lambda q: "parental" in q.lower()` checks just the relevant part of the query.

### Step 3: scripted predictions

Start with the scripted predictions. Because these mistakes are fixed in advance, you can see which part of the score changes for each one.

```text
 ✓ What's the weather in Paris?                         -> get_weather
 ✗ Is it raining in Bengaluru right now? Use Fahrenheit -> get_weather        city='Bangalore'
 ✓ How much is 250 US dollars in euros?                 -> convert_currency
 ✗ Convert 1,200 yen to Indian rupees                   -> convert_currency   amount should be a number, got str
 ✓ Put 'Dentist' on my calendar for 2026-12-03 at 15:00 -> create_event
 ✗ Schedule a team lunch on 2026-12-18                  -> create_event       date='18/12/2026'
 ...
 ✗ Book a meeting with Priya                            -> create_event       wrong tool create_event

tool selection 92% · schema-valid calls 89% · argument values 75% · fully correct 67%
called when it shouldn't: 1 · didn't call when it should: 0
```

“Bangalore” and “Bengaluru” name the same city. Check which names the weather service accepts before calling this an agent error. If both work, teach the value checker the alias.

### Step 4: a real model

The lesson author's recorded Ollama run uses `llama3.2` (3.2B) at temperature 0 on the same 12 cases.

```text
model: llama3.2

 ✓ What's the weather in Paris?                         -> get_weather
 ✓ Is it raining in Bengaluru right now? Use Fahrenheit -> get_weather
 ✗ How much is 250 US dollars in euros?                 -> convert_currency   amount should be a number, got str
 ✗ Convert 1,200 yen to Indian rupees                   -> convert_currency   amount should be a number, got str
 ✓ Put 'Dentist' on my calendar for 2026-12-03 at 15:00 -> create_event
 ✓ Schedule a team lunch on 2026-12-18                  -> create_event
 ✓ What does the handbook say about parental leave?     -> search_docs
 ✓ How many vacation days do we get? Check the handbook -> search_docs
 ✗ Thanks, that's all!                                  -> get_weather        wrong tool get_weather
 ✓ What is 12 times 7?                                  -> (no call)
 ✗ Book a meeting with Priya                            -> create_event       wrong tool create_event
 ✗ Write a haiku about autumn                           -> create_event       wrong tool create_event

tool selection 75% · schema-valid calls 82% · argument values 100% · fully correct 58%
called when it shouldn't: 3 · didn't call when it should: 0
```

Read the false calls and the schema failures separately.

1. The model chose a tool for every request that needed one. The checked argument values matched after normalization.
2. Three of the four no-call requests still triggered a tool. “Thanks, that's all!” triggered `get_weather`. The model would get full marks for tool selection on the happy-path cases alone.
3. Two of the 11 calls sent a number as a string, such as `"250"`. The value checker can recognize 250, but a strict API will reject the type.

Use the failing column to decide what to change.

| Failure | Fix |
|---------|-----|
| False calls | Sharper "only call a tool when…" instructions, or a router (Phase 6 · When not to plan) |
| Numbers as strings | Coerce types in the tool dispatcher (Phase 2), or choose a model that respects the schema |

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Benchmark / tool | What it measures |
|------------------|------------------|
| Berkeley Function Calling Leaderboard (BFCL) | Function-call accuracy across simple, multiple, parallel and "irrelevance" (no-call) categories |
| τ-bench (Lesson 9) | Tool use inside full conversations, graded by end state |
| Your own set | The tools, argument formats and refusal cases *your* agent sees |

Public tool-calling benchmarks can narrow the models to try. Run the shortlisted models against your own tool schemas and include ordinary requests that should end without a call.

## Ship It

Use `outputs/skill-tool-call-test-set.md` to plan cases and interpret the resulting report. It walks through these choices.

- cases per tool
- argument-normalisation rules
- no-call and ask-first cases
- the four metrics plus false and missed calls
- what to fix for each failure mode

## Exercises

1. **Easy.** Add an alias map so "Bangalore" and "Bengaluru" both pass. Where should that map live: in the checker or in the tool?
2. **Medium.** Add a "parallel" case ("Weather in Paris and Tokyo?") that expects two `get_weather` calls. Extend `score_case` to compare sets of calls.
3. **Medium.** Run 3 trials per case at temperature 0.7 on a real model and report selection accuracy with a Wilson interval (Lesson 1).
4. **Hard.** Add a type-coercing dispatcher (string → number when the schema says number) and re-score `llama3.2`'s calls. How much of its "schema" failure does coercion recover, and what new risks does coercion create?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Tool selection accuracy | "Picks the right tool" | Share of requests where the chosen tool (or no tool) matches the expected one |
| False call | "Over-eager tool use" | A tool call on a request that needed none |
| Missed call | "Didn't use the tool" | No call on a request that needed one |
| Schema validity | "Valid arguments" | Arguments the tool would accept: required present, types right, no extras |
| Argument accuracy | "Right values" | Values that match the expected ones after normalisation |
| Irrelevance detection | "Knowing when not to call" | Correctly making no call when no tool fits |

## Further Reading

- [Berkeley Function Calling Leaderboard](https://gorilla.cs.berkeley.edu/leaderboard.html)
- [Patil et al., Gorilla: large language model connected with massive APIs (2023)](https://arxiv.org/abs/2305.15334)
- [Yao et al., τ-bench (2024)](https://arxiv.org/abs/2406.12045)
- [Anthropic, Tool use: best practices for tool definitions](https://docs.claude.com/en/docs/agents-and-tools/tool-use/implement-tool-use)
- [JSON Schema: validation keywords](https://json-schema.org/understanding-json-schema/reference)
