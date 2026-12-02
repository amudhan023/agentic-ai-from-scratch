# Rate Limits & Backpressure

> You can't go faster than your provider's limits. You can stop wasting calls hitting them, and you can tell your own callers "not now" while that's still a useful answer.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 0 · API keys, providers & rate limits; 13.06 · Model routing & fallbacks
**Time:** ~40 minutes

## Learning Objectives

- Model provider limits (requests and tokens per minute) as token buckets, including `429` responses with `Retry-After`.
- Compare four client strategies: naive, backoff, token bucket and adaptive concurrency.
- Explain why no client can finish sooner than the limits allow.
- Add a bounded queue and shed load early, so callers get a fast answer instead of a long wait.

## The Problem

A customer imports 300 support tickets. Your agent makes one model call per ticket. Your provider allows 60 requests and 40,000 tokens per minute.

You can do the maths on a napkin: 300 requests at 60 a minute is five minutes, at best. But the code that fires all 300 at once does not take five minutes. It takes longer, and it burns a huge number of failed calls on the way.

Two separate questions come out of this:

1. **Toward the provider:** how do you stay inside the limits without wasting calls?
2. **Toward your own callers:** what do you say when the work can't start for minutes?

The first is rate limiting. The second is backpressure. This lesson builds both, and measures them.

## The Concept

### Limits are buckets that refill

Providers usually enforce two limits at once, and you must respect both.

| Limit | What it counts | In this lesson |
|-------|----------------|----------------|
| RPM | Requests per minute | 60 |
| TPM | Tokens per minute | 40,000 |

Each limit behaves like a **token bucket**. The bucket holds a maximum amount. It refills at a steady rate. A call takes from it. If the bucket is empty, the call is refused.

| Bucket | Capacity | Refill |
|--------|----------|--------|
| Provider request bucket | 60 | 1 per second |
| Provider token bucket | 40,000 | ~667 per second |
| Client-side bucket | Mirrors both | Mirrors both |

When the provider refuses, it returns `429 Too Many Requests`, often with a `Retry-After` header that says how long to wait.

The idea behind the best client: keep a copy of the provider's buckets *on your side*. Check them before you call. Then you never send a request that was going to fail.

### Adaptive concurrency (AIMD)

What if you don't know the limits exactly, or other clients share them? Then you can *learn* a safe rate. The rule is called **AIMD**: additive increase, multiplicative decrease.

- On success, raise concurrency a little.
- On a `429`, cut it in half.

It is the same idea TCP uses to share a network link.

### Backpressure

Rate limiting protects the provider. **Backpressure** protects *you* and your callers.

If the work arrives faster than the limits allow, a queue grows. An unbounded queue just hides the problem. Callers wait minutes and then time out anyway.

A bounded queue changes the answer:

| Queue | What the caller sees |
|-------|----------------------|
| Unbounded | Waits for minutes, maybe forever |
| Bounded (here: 20) | A fast answer in seconds, or an immediate `429` from your own API when the queue is full |

An immediate "not now, try again in a minute" is more useful than a silent wait that ends in a timeout.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: a bucket

Why: both the provider and your client need the same small tool. Build it once.

The `Bucket` class has four methods:

- `can(n)`: is there room for `n` units?
- `take(n)`: remove `n` units.
- `refill(dt)`: add back what `dt` seconds earned, up to capacity.
- `wait_for(n)`: how long until `n` units are available.

### Step 2: the token-bucket client

Why: it checks *both* buckets before it sends. If either is short, it waits instead of calling. No call is wasted on a `429`.

### Step 3: the adaptive client

Why: when you can't see the limits, learn them from the responses.

```python
# on 429: cut concurrency in half
concurrency = max(1.0, concurrency / 2)
# on success: grow slowly
concurrency = min(concurrency + 1 / concurrency, 50)
```

### Step 4: a queue with a limit

Why: so callers get a quick "no" instead of a long wait.

The queue accepts work up to a fixed size. Anything past that is **shed**: refused at once.

### Output

The time steps are 100 ms. Everything is simulated; the provider is a model of the limits above.

First, the four client strategies on the same 300 calls.

```text
strategy       done   calls    429s  shed  p50 wait  p95 wait  all done
naive           300  223882  223582     0     77.0s    199.1s    242.1s
backoff         300   24980   24680     0     77.8s    199.0s    242.5s
token bucket    300     300       0     0     77.0s    199.1s    242.1s
adaptive        300     356      56     0     77.5s    199.2s    242.1s

lower bound: requests 240s, tokens 209s, so ~240s
```

(In the first 30 seconds the clients sent 179,479 tokens' worth of calls.)

How to read it:

1. **Everyone finishes at about 242s.** All four complete all 300 tickets, and none beats the lower bound. The limits decide the speed.
2. **The waste is very different.**
   - `naive` made 223,882 calls. 223,582 of them were `429`s.
   - `backoff` made 24,980 calls. Still 24,680 failures.
   - `token bucket` made exactly 300 calls. No `429`s.
   - `adaptive` made 356 calls. 56 were `429`s while it learned the rate.
3. **The lower bound** is the larger of two numbers: 240s to fit 300 requests at 60 a minute, and 209s to fit the tokens. Requests are the tight limit, so ~240s.

Now the same token-bucket client, with a bounded queue in front.

```text
setup          done   calls    429s  shed   p50 wait  p95 wait  all done
token bucket    300     300       0     0      77.0s    199.1s    242.1s
queue ≤ 60      149     149       0   151       9.6s     61.9s     91.1s
queue ≤ 20      109     109       0   191       2.0s     21.9s     51.1s
```

How to read it:

1. **Backpressure doesn't make the provider faster.** It changes who waits.
2. **With a queue of 20,** 109 tickets are accepted and finish with a median wait of 2.0s. The other 191 get an immediate refusal.
3. **The unbounded client** accepts all 300, but the median caller waits 77s and the slowest waits over 199s.
4. Which is better depends on the caller. For an interactive user, a fast "busy" wins. For a batch import, a long queue is fine, so use a larger limit or none.

### A bug worth remembering

The first version of this demo claimed that *tokens* were the binding limit. The numbers say otherwise: requests need 240s, tokens only 209s. Always compute both limits before you decide which one is the bottleneck.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Concern | Here | Production |
|---------|------|------------|
| Provider limits | Simulated buckets | Read the real limits from the provider docs and from `x-ratelimit-*` response headers |
| Client bucket | One in-process `Bucket` | **Shared across all workers**, for example in Redis, or a gateway that owns the limit |
| Retry timing | Simulated `Retry-After` | Honour the header; add jitter so clients don't retry together |
| Backpressure | Bounded queue | Queue length limit plus `429` or `503` with `Retry-After` from your own API |

The shared bucket matters most. Ten workers that each keep a private bucket will together send ten times the limit. The limit belongs to the *account*, not to one process.

## Ship It

`outputs/skill-rate-limit-plan.md` is a skill for planning an agent's rate-limit handling: the limits to respect, where the shared bucket lives, the retry policy, the queue bound and what callers see when it's full.

## Exercises

1. **Easy.** Change the provider limit to 120 requests per minute. Which limit is binding now, and what is the new lower bound?
2. **Medium.** Add jitter to the backoff client. Does it reduce the number of wasted calls?
3. **Medium.** Make the queue prioritise interactive requests over batch ones. What happens to the batch p95 wait?
4. **Hard.** Share one bucket across three simulated workers. Show that three private buckets exceed the limit, and one shared bucket does not.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| RPM / TPM | "Rate limits" | Requests per minute and tokens per minute, both enforced at once |
| Token bucket | "Rate limiter" | A bucket with a capacity that refills at a steady rate; a call takes from it |
| `Retry-After` | "Wait header" | The provider telling you how long to wait before the next try |
| AIMD | "Adaptive rate" | Raise the rate slowly on success, cut it in half on failure |
| Backpressure | "Pushing back" | Telling callers to slow down or go away when you can't keep up |
| Thundering herd | "Retry storm" | Many clients retrying at the same moment and overloading the service again |

## Further Reading

- [OpenAI, Rate limits](https://platform.openai.com/docs/guides/rate-limits)
- [Anthropic, Rate limits](https://docs.anthropic.com/en/api/rate-limits)
- [AWS Builders' Library, Timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [Netflix Tech Blog, Performance under load](https://netflixtechblog.com/performance-under-load-3e6fa9a60581)
