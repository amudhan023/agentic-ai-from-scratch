# Retries, Backoff & Recovery

> Retry what might work next time. Never blindly retry what already changed the world. Tell the model about everything else.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 3 · Lessons 1 and 5; Phase 0 · Lesson 4
**Time:** ~45 minutes

## Learning Objectives

- Classify failures as transient (retry) or permanent (don't), for both model calls and tool calls.
- Implement a model fallback chain: retry transient errors with jittered backoff, then move to the next model on permanent ones.
- Explain why side-effecting tools must not be retried blindly, and make retries safe with idempotency keys.
- Implement a circuit breaker that stops hammering a dead tool and tells the model to work around it.

## The Problem

In Phase 0 · Lesson 4 you retried HTTP calls to a model provider. That was one kind of call with one kind of failure. An agent has many more things that can fail, and they do not all deserve the same treatment. Look at five cases:

- The model API returns 503 twice, then works. **Retry.**
- The model you configured does not exist (404). Retrying will never help. **Switch to another model.**
- A weather API times out. **Retry.** Reading the weather twice is harmless.
- A payment API times out. Here is the hard one: **did the charge go through?** You do not know. A retry might charge the customer twice.
- A search API has been down for ten minutes. Every agent step that calls it waits for a timeout, fails, and tries again on the next step. The run crawls, and nothing improves.

Retrying everything is wrong. Retrying nothing is also wrong. Each layer of the agent needs its own rule, and this lesson gives you one for each.

## The Concept

### Four layers, four rules

Start with the whole table. Then we will look at the two ideas that need more explanation: idempotency keys and circuit breakers.

| Layer | Failure | Rule |
|-------|---------|------|
| Model call | Transient (429, 5xx, connection reset) | Retry with full-jitter backoff |
| Model call | Permanent (400, 401, 404 model not found) | Don't retry. Fall back to the next model |
| Tool call, idempotent | Transient | Retry |
| Tool call, side effect | Transient | Retry **only** with an idempotency key; otherwise report "may or may not have taken effect" |
| Tool, repeatedly failing | Many transients in a row | Circuit breaker: fail fast for a cooldown, then try once |
| Anything left | Permanent or exhausted | An observation the model can reason about |

The last row ties back to Lesson 1. When every retry is used up, the failure still becomes an observation. The loop never crashes.

### Idempotency keys

An operation is **idempotent** if doing it twice has the same effect as doing it once. Reading is idempotent. Charging a card is not.

An **idempotency key** makes a side effect safe to repeat. The server (or your tool wrapper) remembers each result by its key. If the same key arrives again, it returns the saved result and does not act a second time. Stripe works this way: you send an `Idempotency-Key` header with the charge.

In an agent, the tool call's own id makes a natural key. If the run crashes and resumes (Lesson 8), the same assistant message gets replayed. Same call id, same key, no second charge.

### The circuit breaker

Think of the breaker in your house. When something keeps failing, it cuts the power so the damage stops. A software circuit breaker does the same for a failing tool. It has three states:

| State | Behaviour | Moves to |
|-------|-----------|----------|
| closed | Calls go through; failures are counted | open, after N failures in a row |
| open | Calls fail fast, without calling the tool | half-open, after a cooldown |
| half-open | One trial call | closed if it works, open if it fails |

The fast failure is also an observation. The model reads: "search is temporarily unavailable; continue without it or tell the user." That is much better than every step waiting 30 seconds for a timeout. It also gives the model a chance to plan around the missing tool.

## Build It

Run the demo. It has four parts, one for each layer:

```bash
cd code
python3 main.py
```

```text
1) model layer: primary returns 503 twice, then a permanent 400; the fallback answers
   answered by: backup
2) tool layer: a read-only API that fails twice, then works
   -> Pune: 21C, clear
3) a payment tool is not idempotent: no blind retries
   -> error: pay failed after 1 attempt(s): 503 service unavailable. It may or may not have taken effect; check before retrying.
   with an idempotency key it may retry, and a replay is deduplicated:
   -> charged 500
   -> charged 500 (charges made: [500])
4) circuit breaker on a dead search API
   call 1: error: search failed after 1 attempt(s): 503 service unavailable.  [closed]
   call 2: error: search failed after 1 attempt(s): 503 service unavailable.  [closed]
   call 3: error: search failed after 1 attempt(s): 503 service unavailable.  [open]
   call 4: error: search is temporarily unavailable (circuit open after 3 failure  [open]
   call 5: error: search is temporarily unavailable (circuit open after 3 failure  [open]
   after 31s cooldown: [half-open] -> one trial call: error: search failed after 1 attempt(s): [open]

log (7 lines, 0.98s of backoff, none of it real):
   primary: transient (503 service unavailable); retry 1 in 0.16s
   primary: transient (503 service unavailable); retry 2 in 0.15s
   primary: giving up (Permanent: 400 bad request); falling back
   weather: transient (503 service unavailable); retry 1 in 0.33s
   weather: transient (503 service unavailable); retry 2 in 0.07s
   pay: transient (503 service unavailable); retry 1 in 0.27s
   pay: idempotency key order-42 seen; returning the saved result
```

Two things to notice. In part 3, the payment tool made exactly one charge (`charges made: [500]`), even though it was called twice. And in part 4, calls 4 and 5 never touched the tool at all.

The whole demo runs instantly. The backoff sleeps go to a fake clock, so "0.98s of backoff" never really happened.

### Step 1: Classify

Everything starts with two exception types: `Transient` and `Permanent`. The function `classify_http(status)` maps status codes to them:

- **Transient:** 408, 409, 425, 429, any 5xx, and connection failures (status 0).
- **Permanent:** everything else.

Tools raise one or the other. The real model client converts `HTTPError` and `URLError` into the same two types, so the retry code never needs to know about HTTP.

### Step 2: `retry` and `with_fallback`

`retry(fn, attempts, clock, log, label)` retries `Transient` errors only. Between attempts it sleeps for `backoff(attempt)`.

That function returns a random time between 0 and `min(cap, base · 2^attempt)`. This is called **full jitter**. Why random? If a hundred clients all fail at once and all wait exactly 2 seconds, they all come back at the same moment and knock the server over again. Random waits spread them out.

A `Permanent` error is not caught at all. It propagates at once.

`with_fallback([(name, llm), ...])` wraps several models into a single `llm` function. Each model gets its own retries. A permanent error, or retries running out, moves on to the next model. The reply records which model answered in `_model`, and the loop strips that field before it stores the message.

### Step 3: `ToolRunner`

Each `Tool` declares whether it is `idempotent`, and how many `retries` it gets. Then `ToolRunner.run(name, args, key)` applies these rules in order:

1. If `key` was seen before, return the saved result. No second side effect.
2. If the tool's breaker is open, fail fast with an observation.
3. Retry only if the tool is idempotent **or** a key was given.
4. A non-idempotent tool that failed without a key gets the warning: "It may or may not have taken effect; check before retrying."
5. Permanent errors do not trip the breaker. They are the caller's fault (a bad argument, for example), not a sign that the tool is down.

`run_agent` gives every call to a non-idempotent tool the key `"<tool>:<tool_call_id>"`. A replayed assistant message therefore cannot charge twice. The test `test_agent_replay_does_not_double_charge` checks exactly this.

### Step 4: A real fallback

Now try it against a real model. The chain is a model that does not exist (`llama9`), then `llama3.2`:

```bash
python3 main.py --live
```

```text
llama9: giving up (Permanent: HTTP 404: {"error":{"message":"model 'llama9' not found","type":"api_error","param":null,"code":null}}); falling back
answered by llama3.2 in 0.74s: 'Hello from the digital world.'
```

The 404 was classified as permanent, so no retries were wasted. There was one request to `llama9`, then straight to the fallback.

This matters more than it looks. A typo in a model name is one of the most common production incidents. A fallback chain turns that outage into a single log line.

One more honest detail. An earlier run of the same command took 16.8 s, because it was queued behind other jobs on the same Ollama server. Time your fallbacks under realistic load, not on an idle machine.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are fourteen tests. They cover:

- status classification and capped full-jitter backoff
- retries without real sleeping, and no retries on permanent errors
- the fallback chain
- retried idempotent tools, and unretried side effects
- key deduplication
- the breaker lifecycle, fast failure while open, and permanent errors not tripping it
- no double charge on replay
- a clean stop when every model fails

## Use It

You rarely write all of this yourself in production. Here is what exists:

| Tool | What it gives you |
|------|-------------------|
| `tenacity` | Retry decorators with backoff, jitter and per-exception rules |
| OpenAI / Anthropic SDKs | Built-in retries for 429 and 5xx (`max_retries`), honouring `Retry-After` |
| LiteLLM Router | Model fallback chains, retries and cooldowns across providers |
| LangGraph | `RetryPolicy` per node; checkpoints make resumed runs skip completed nodes |
| Stripe and most payment APIs | `Idempotency-Key` header for safe retries of charges |
| `pybreaker`, `circuitbreaker` | Circuit breaker implementations for Python |

The hard part is not the retry loop. It is deciding, tool by tool, which calls are safe to repeat. No library can decide that for you.

## Ship It

`outputs/skill-agent-resilience.md` is a skill that reviews an agent's failure handling layer by layer. It classifies each tool as idempotent or not, adds keys where needed, adds a fallback chain and breakers, and writes tests with a fake clock.

## Exercises

1. **Easy.** Honour a `Retry-After` value: let `Transient` carry an optional `retry_after` and sleep at least that long.
2. **Medium.** Make the breaker's failure threshold a rate (for example, 50% of the last 10 calls) instead of a streak. Which tests change?
3. **Medium.** Persist `ToolRunner.done` (the idempotency store) to a JSON file, so a crashed and resumed process (Lesson 8) still deduplicates.
4. **Hard.** Add a "cheap then strong" fallback: try a small model first, and fall back to a larger one when the small one's reply fails validation (Lesson 5), not just when it errors. Measure how often it falls back on 10 live tasks.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Transient error | "Flaky" | A failure that may succeed if retried: timeouts, 429, 5xx |
| Permanent error | "Hard failure" | A failure that won't change on retry: bad request, auth, not found |
| Full jitter | "Random backoff" | Sleeping a random time between 0 and an exponentially growing cap |
| Idempotent | "Safe to retry" | Doing it twice has the same effect as doing it once |
| Idempotency key | "Dedup key" | An id that lets the receiver recognise and skip a repeated request |
| Circuit breaker | "Fail fast" | Stops calling a failing dependency for a cooldown, then tests it once |
| Fallback chain | "Model failover" | An ordered list of models to try when the previous one fails |

## Further Reading

- [AWS Architecture Blog, *Exponential Backoff and Jitter*](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- [Stripe, Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [Martin Fowler, *CircuitBreaker*](https://martinfowler.com/bliki/CircuitBreaker.html)
- [LiteLLM, Router: fallbacks and retries](https://docs.litellm.ai/docs/routing)
