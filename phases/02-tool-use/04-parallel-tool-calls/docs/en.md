# Parallel Tool Calls

> Run independent lookups together, keep each result tied to its call, and preserve the order of writes.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 2 · Lessons 1–3
**Time:** ~45 minutes

## Learning Objectives

- Run a turn's tool calls concurrently with threads or asyncio, and return results matched by call id, in the model's order.
- Isolate failures and enforce a deadline for the whole batch.
- Keep side-effecting tools sequential and ordered, while read-only tools run in parallel.
- Detect a model cramming several values into one argument, and fan it out into parallel calls.

## The Problem

A user asks for the weather in Pune, Oslo and Lima. Each lookup takes about 300 ms in the example. If you wait for one city before starting the next, the three waits add up to roughly 900 ms. If you start all three together, most of that time overlaps.

One assistant message can contain several calls. Your program needs to match each answer to its call even when Lima finishes first. It also needs to know which operations depend on each other. Two notes added to the same notebook have an order the user can see. The demo treats those writes differently from the weather lookups.

## The Concept

### What can run in parallel

| Calls in one turn | Run how |
|-------------------|---------|
| Several reads (weather, rates, search) | Concurrently |
| A read and a write | Reads concurrently, then the write |
| Several writes | One at a time, in the model's order |
| A call that needs another call's result | Not in the same turn: the model must wait for the first result |

A batch gives you candidate calls to schedule. Check their actual dependencies. If a user wants to update a record and then read the new value, finishing the write first matters even though the second tool only reads. Send a later call in a new turn when its arguments depend on the result of the first.

### Results must match ids

Each `tool` message carries the `tool_call_id` of the call it answers. Return the results in the order the model asked, even if they finished in a different order. Some providers reject a turn if any call has no result.

### Fan-out

Say a tool takes one city, but the model sends `city: "['Pune', 'Oslo', 'Lima']"`. The intent is clear: run the tool once per city. Splitting such a call into parallel sub-calls, and joining the results under the original id, is a lossless repair (Phase 3 · Lesson 5). It is only safe when the tool has no side effects.

## Build It

```bash
cd code
python3 main.py
```

```text
5 read-only calls at 0.3s each: sequential 1.52s, threads 0.31s, asyncio 0.31s

mixed batch (results in the order the model asked):
  c1 get_weather  -> Pune: 22C
  c2 get_weather  -> Oslo: 22C
  c3 get_weather  -> error: LookupError: unknown city 'Atlantis'
  c4 get_fx       -> 1 USD = 0.92 EUR
  c5 append_note  -> note 1 saved
  c6 get_weather  -> Lima: 22C
  c7 append_note  -> note 2 saved
ledger order: ['first', 'second']

one call with a list crammed into 'city' -> fan-out to 3 parallel calls in 0.31s: 'Pune: 22C\nOslo: 22C\nLima: 22C'
```

### Step 1: `run_one`

For a well-formed call, `run_one` attaches the call ID to either the tool's result or an error raised during execution. The Atlantis lookup can fail while the remaining six calls still return their own observations. Validate the call envelope and parse argument JSON before handing untrusted requests to this helper.

### Step 2: `run_parallel`

Send the `parallel_safe=True` calls to the thread pool. `cf.wait(..., timeout=deadline)` separates the completed reads from those still outstanding at the deadline. Assign the latter timeout results. This limits the wait used to *classify* reads. Leaving the pool's context manager still waits for running threads, so it doesn't guarantee that the function returns by that deadline.

Run the side-effecting calls sequentially after the reads. Look for `first` and `second` in the ledger to check the write order. Finally, use the original sequence of IDs to assemble the results the model receives. This ordering policy assumes the reads are independent of the writes. If a balance lookup needs to see a transfer you just made, wait for the transfer to finish before submitting the lookup.

### Step 3: `run_async`

For independent reads, the asyncio version wraps each blocking tool with `asyncio.to_thread` and `wait_for`. Then `gather` collects the results in the order the calls were submitted. A timeout stops awaiting the thread. It cannot interrupt the tool already running there.

The demo passes reads to this version. Unlike `run_parallel`, `run_async` schedules its entire input concurrently. Keep dependent reads and ordered writes out of that batch.

### Step 4: What llama3.2 actually did

```bash
python3 main.py --live
```

```text
What's the weather in Pune, Oslo and Lima?
  model asked for 1 call(s): get_weather({"city": "['Pune', 'Oslo', 'Lima']"})
  as asked, sequential 0.30s -> ["['Pune', 'Oslo', 'Lima']: 22C"]
  fan-out + parallel   0.31s -> ['Pune: 22C | Oslo: 22C | Lima: 22C']
Give me the USD exchange rates for EUR, INR and GBP.
  model asked for 1 call(s): get_fx({"code": "['EUR', 'INR', 'GBP']"})
  as asked, sequential 0.31s -> ["1 USD = 1.0 ['EUR', 'INR', 'GBP']"]
  fan-out + parallel   0.31s -> ['1 USD = 0.92 EUR | 1 USD = 84.1 INR | 1 USD = 0.79 GBP']
What's the weather in Tokyo, and the USD to EUR rate?
  model asked for 2 call(s): get_weather({"city": "Tokyo"}), get_fx({"code": "EUR"})
  as asked, sequential 0.60s -> ['Tokyo: 23C', '1 USD = 0.92 EUR']
  fan-out + parallel   0.30s -> ['Tokyo: 23C', '1 USD = 0.92 EUR']
Compare the weather in Delhi and Mumbai.
  model asked for 1 call(s): get_weather({"city": "['Delhi', 'Mumbai']"})
  as asked, sequential 0.31s -> ["['Delhi', 'Mumbai']: 27C"]
  fan-out + parallel   0.31s -> ['Delhi: 23C | Mumbai: 24C']
```

What this shows:

1. **When the calls were to different tools, the model made real parallel calls.** Running them together halved the time (0.60 s → 0.30 s).
2. **When it needed the same tool several times, it never made several calls.** In three of four prompts it stuffed a Python-style list into a string argument. Every tool description says "ONE city" or "ONE currency code", and it did it anyway.
3. **The tools silently returned nonsense.** `get_weather` happily reported weather for a city called `['Pune', 'Oslo', 'Lima']`. There was no error, so nothing warned the model or you. A tool that accepts any string has to watch for this.
4. **Fan-out fixed all three.** It makes one sub-call per item, runs them in parallel, and joins the results under the model's original call id. So the model gets exactly one result for each call it made.

Fan-out only applies to `parallel_safe` tools. Splitting `append_note(text="['a', 'b']")` into two writes would guess the intent and double the side effect, so it is left alone.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are nine tests:

- parallel equals sequential, but faster
- results in the model's order
- isolated failures
- ordered side effects
- the batch deadline
- the asyncio variant
- list detection (list strings are never evaluated as code)
- fan-out splitting and regrouping
- side-effect tools never fanned out

## Use It

| API / framework | Parallel tool calls |
|-----------------|---------------------|
| OpenAI | Several `tool_calls` per message; `parallel_tool_calls: false` turns it off |
| Anthropic | Several `tool_use` blocks per message; all `tool_result`s go back in one user message; `disable_parallel_tool_use` |
| LangGraph `ToolNode` | Runs a message's tool calls concurrently |
| OpenAI Agents SDK | Runs function tools from one turn concurrently |

If a tool is usually called for many items, also consider a batch version that takes a list (`get_weather(cities: list[str])`). Lesson 6 covers that design choice.

## Ship It

`outputs/skill-parallel-tool-execution.md` is a skill that adds concurrent execution to an agent's tool step. It:

1. Classifies tools as parallel-safe or not.
2. Runs reads concurrently with a deadline.
3. Keeps writes ordered.
4. Returns results by id, in order.
5. Adds fan-out for list-crammed arguments.

## Exercises

1. **Easy.** Set `max_workers=2` and run 5 calls. Predict the time, then measure it.
2. **Medium.** Instead of fan-out, make `get_weather` reject list-looking strings with "call get_weather once per city". Run the live prompts with a second round trip. Does llama3.2 make separate calls after the error?
3. **Medium.** Add a batch tool `get_weather_many(cities: list[str])` next to `get_weather`. Which one does llama3.2 pick for "Pune, Oslo and Lima"?
4. **Hard.** Give side-effecting tools a `resource` key (for example, the record they write). Run writes to *different* resources in parallel, and keep writes to the same resource ordered.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Parallel tool calls | "Multiple tool calls" | Several tool calls in one assistant turn, meant to be independent |
| Parallel-safe | "Read-only" | A tool whose concurrent execution can't change the outcome |
| Batch deadline | "Timeout" | A time limit for collecting results from a group. A running thread can outlive the wait |
| Fan-out | "Splitting" | Turning one call with a list of values into one call per value |
| Call id | "tool_call_id" | The id linking each result to the call it answers |

## Further Reading

- [OpenAI, Function calling: parallel function calling](https://platform.openai.com/docs/guides/function-calling#parallel-function-calling)
- [Anthropic, Parallel tool use](https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/implement-tool-use#parallel-tool-use)
- [Python docs, `concurrent.futures.wait`](https://docs.python.org/3/library/concurrent.futures.html#concurrent.futures.wait)
- [Python docs, `asyncio.gather`](https://docs.python.org/3/library/asyncio-task.html#asyncio.gather)
