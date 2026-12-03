# Retries, Backoff & Recovery

> Before retrying a failed request, check what could already have happened at the other end.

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

A weather lookup times out and a payment request times out. The error can look identical in your logs, but a second lookup is harmless while a second payment might move money twice. Phase 0 · Lesson 4 covered retries for model requests. An agent also needs a policy for its tools.

- The model API returns 503 twice, then works. **Retry.**
- The model you configured does not exist (404). Retrying will never help. **Switch to another model.**
- A weather API times out. **Retry.** Reading the weather twice is harmless.
- A payment API times out. Here is the hard one: **did the charge go through?** You do not know. A retry might charge the customer twice.
- A search API has been down for ten minutes. Every agent step that calls it waits for a timeout, fails, and tries again on the next step. The run crawls, and nothing improves.

For each failure, ask whether waiting could help and whether repeating the operation could change its effect.

## The Concept

### Four layers, four rules

Use this table to choose the next step. The code keeps retry decisions for a model separate from decisions about a tool.

| Layer | Failure | Rule |
|-------|---------|------|
| Model call | Transient (429, 5xx, connection reset) | Retry with full-jitter backoff |
| Model call | Permanent (400, 401, 404 model not found) | Don't retry. Fall back to the next model |
| Tool call, idempotent | Transient | Retry |
| Tool call, side effect | Transient | Retry **only** with an idempotency key; otherwise report "may or may not have taken effect" |
| Tool, repeatedly failing | Many transients in a row | Circuit breaker: fail fast for a cooldown, then try once |
| Anything left | Permanent or exhausted | An observation the model can reason about |

An exhausted tool request produces an observation for the next turn. If every model in the fallback chain fails, the runner stops with an explanation because there is no model left to read an observation.

### Idempotency keys

An operation is **idempotent** when repeating it has the same intended effect as doing it once. Reading a weather report qualifies. Submitting a new charge twice can produce two charges.

An **idempotency key** identifies one intended operation across attempts. For example, Stripe accepts an `Idempotency-Key` header so the payment service can recognize a repeated request and return the earlier result.

A persisted tool-call ID is a useful source for that key when replaying a run (Lesson 8). The service performing the side effect needs to honor it. A local cache that records success after a response can't resolve a lost response on its own.

### The circuit breaker

A **circuit breaker** tracks recent failures for a tool. After enough failures, it declines calls locally for a while so the rest of the run can proceed. Follow one tool through its three states.

| State | Behaviour | Moves to |
|-------|-----------|----------|
| closed | Calls go through; failures are counted | open, after N failures in a row |
| open | Calls fail fast, without calling the tool | half-open, after a cooldown |
| half-open | One trial call | closed if it works, open if it fails |

When the breaker is open, the loop gets an immediate observation explaining that search is temporarily unavailable. The model can continue with the information it has or explain the limitation to the user.

## Build It

Run the demo and follow the calls that actually reach the simulated provider.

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

Part 3 returns the saved payment result on the second call. The list still contains a single charge of 500. In part 4, the open breaker handles calls 4 and 5 locally.

The demo advances a fake clock during retry delays. The 0.98 s in the log records simulated waiting time.

### Step 1: Classify

`classify_http(status)` groups failures into `Transient` and `Permanent`. A temporary failure may clear before the next request. Repeating the same invalid request usually gets the same error.

- **Transient:** 408, 409, 425, 429, any 5xx, and connection failures (status 0).
- **Permanent:** everything else.

Tools raise one or the other. The real model client converts `HTTPError` and `URLError` into the same two types, so the retry code never needs to know about HTTP.

### Step 2: `retry` and `with_fallback`

`retry(fn, attempts, clock, log, label)` catches a `Transient` failure, records it, and waits for `backoff(attempt)` if another attempt remains.

**Full jitter** picks a random delay between zero and `min(cap, base · 2^attempt)`. If many clients encounter the same outage, their retries spread across that interval.

A `Permanent` exception leaves this retry loop immediately.

`with_fallback([(name, llm), ...])` wraps several models into a single `llm` function. Each model gets its own retries. A permanent error, or retries running out, moves on to the next model. The reply records which model answered in `_model`, and the loop strips that field before it stores the message.

### Step 3: `ToolRunner`

Each `Tool` declares whether it is `idempotent`, and how many `retries` it gets. Then `ToolRunner.run(name, args, key)` applies these rules in order:

1. If `key` was seen before, return the saved result. No second side effect.
2. If the tool's breaker is open, fail fast with an observation.
3. Retry only if the tool is idempotent **or** a key was given.
4. A non-idempotent tool that failed without a key gets the warning: "It may or may not have taken effect; check before retrying."
5. Permanent errors do not trip the breaker. They are the caller's fault (a bad argument, for example), not a sign that the tool is down.

`run_agent` builds the key `"<tool>:<tool_call_id>"` for a side effect. The demo's `done` dictionary can replay a recorded success while the same runner is alive, as `test_agent_replay_does_not_double_charge` checks. It lives in memory and the wrapper doesn't forward the key to a remote payment service. A real payment integration needs a durable key at the service before retrying an ambiguous failure.

### Step 4: A real fallback

Configure `llama9` as an unavailable primary model and `llama3.2` as its fallback.

```bash
python3 main.py --live
```

```text
llama9: giving up (Permanent: HTTP 404: {"error":{"message":"model 'llama9' not found","type":"api_error","param":null,"code":null}}); falling back
answered by llama3.2 in 0.74s: 'Hello from the digital world.'
```

The primary returned 404, so its retry loop ended on the first request. The wrapper then tried the second model.

Logging which model answered lets you identify a bad name in the primary configuration even when the caller receives a successful fallback reply.

A recorded run on a busy Ollama server took 16.8 s. Include queueing time when measuring how long a fallback will leave users waiting.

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

These libraries supply several of the pieces. Check which layer each one covers.

| Tool | What it gives you |
|------|-------------------|
| `tenacity` | Retry decorators with backoff, jitter and per-exception rules |
| OpenAI / Anthropic SDKs | Built-in retries for 429 and 5xx (`max_retries`), honouring `Retry-After` |
| LiteLLM Router | Model fallback chains, retries and cooldowns across providers |
| LangGraph | `RetryPolicy` per node; checkpoints make resumed runs skip completed nodes |
| Stripe and most payment APIs | `Idempotency-Key` header for safe retries of charges |
| `pybreaker`, `circuitbreaker` | Circuit breaker implementations for Python |

Decide which requests are safe to replay from your service's documented behavior. A retry library can schedule attempts, but it can't determine whether a charge succeeded after the connection broke.

## Ship It

Use `outputs/skill-agent-resilience.md` to review tool-by-tool retry rules, model fallbacks, circuit breakers, and tests that exercise delays with a fake clock.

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
