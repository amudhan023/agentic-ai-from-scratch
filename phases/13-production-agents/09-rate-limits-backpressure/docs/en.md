# Rate Limits & Backpressure

> Check your request and token allowances before calling the provider, and tell callers when the queue has no room for more work.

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

A customer imports 300 support tickets in 30 seconds. Each ticket needs one model call. Your provider allows 60 requests and 40,000 tokens per minute. What happens to the last ticket?

The answer depends on the burst allowance as well as the refill rate. This simulator starts with room for 60 requests. After that it earns one more request per second. Sending all 300 as quickly as possible creates many rejected calls without bringing that last slot any closer.

You have two decisions to make for each ticket.

1. **Toward the provider:** how do you stay inside the limits without wasting calls?
2. **Toward your own callers:** what do you say when the work can't start for minutes?

Rate limiting decides when your client may call the provider. Backpressure lets the client pass a capacity problem back to whoever is sending it work.

## The Concept

### Limits are buckets that refill

A single call can fit within the request allowance and still exceed the token allowance. Check both.

| Limit | What it counts | In this lesson |
|-------|----------------|----------------|
| RPM | Requests per minute | 60 |
| TPM | Tokens per minute | 40,000 |

Picture two buckets of credits, each with a maximum capacity and a steady refill rate. A request needs one credit from the request bucket and enough credits from the token bucket for its token count.

| Bucket | Capacity | Refill |
|--------|----------|--------|
| Provider request bucket | 60 | 1 per second |
| Provider token bucket | 40,000 | ~667 per second |
| Client-side bucket | Mirrors both | Mirrors both |

If either bucket is short, the simulated provider returns `429 Too Many Requests` and a `Retry-After` delay. A real provider may also include that header.

The client can model the same buckets and wait locally for enough credits. In this example it knows both limits and every request's token count and has exclusive use of the quota. Those assumptions explain why it can avoid every 429 in the simulation.

### Adaptive concurrency (AIMD)

When limits are uncertain or shared with other callers, adjust concurrency in response to what you observe. The example uses additive increase, multiplicative decrease (AIMD).

- On success, raise concurrency a little.
- On a `429`, cut it in half.

TCP congestion control uses the same idea. Grow the sending window gradually while things work and shrink it quickly when the recipient signals trouble.

### Backpressure

Your outgoing rate limiter controls calls to the provider. Your incoming queue determines what happens to users when work arrives faster than that.

If each new request joins an unlimited queue, the server can keep saying “accepted” long after it can offer a reasonable completion time.

Set a capacity for the waiting queue and make its two outcomes explicit.

| Queue | What the caller sees |
|-------|----------------------|
| Unbounded | Waits for minutes, maybe forever |
| Bounded (here: 20) | A fast answer in seconds, or an immediate `429` from your own API when the queue is full |

A caller that gets a prompt refusal can retry later, reduce its batch or tell the user when to return.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: a bucket

The provider and the local limiter both need a small object that represents remaining capacity.

Read the four operations on `Bucket` together.

- `can(n)`: is there room for `n` units?
- `take(n)`: remove `n` units.
- `refill(dt)`: add back what `dt` seconds earned, up to capacity.
- `wait_for(n)`: how long until `n` units are available.

### Step 2: the token-bucket client

The token-bucket client checks the first waiting request against both buckets. If one lacks credits, it leaves the request in the queue until capacity returns. Only eligible requests reach the provider.

### Step 3: the adaptive client

The adaptive client doesn't keep an exact copy of the provider's balances. It uses success and rejection to adjust how many requests may be in flight together.

```python
# on 429: cut concurrency in half
concurrency = max(1.0, concurrency / 2)
# on success: grow slowly
concurrency = min(concurrency + 1 / concurrency, 50)
```

### Step 4: a queue with a limit

Keep this admission check near the caller so a busy service can reply while a retry is still useful.

If the waiting queue has room, accept the job. If it's full, refuse the new arrival immediately. The refusal is called *load shedding*.

### Output

The simulator advances its clock in 100 ms increments. Each strategy sees the same arrivals and the same provider limits.

First compare the strategies with a queue large enough for all 300 tickets.

```text
strategy       done   calls    429s  shed  p50 wait  p95 wait  all done
naive           300  223882  223582     0     77.0s    199.1s    242.1s
backoff         300   24980   24680     0     77.8s    199.0s    242.5s
token bucket    300     300       0     0     77.0s    199.1s    242.1s
adaptive        300     356      56     0     77.5s    199.2s    242.1s

lower bound: requests 240s, tokens 209s, so ~240s
```

The arriving workload contains 179,479 tokens in total over the first 30 seconds. It takes longer for the provider to accept and finish those calls.

Compare the total calls and completion time separately.

1. All four strategies complete 300 tickets in about 242 seconds. Sending more calls couldn't make the buckets refill faster.
2. The naive client makes 223,882 calls, of which 223,582 get a 429. Backoff cuts that to 24,980 calls and 24,680 rejections. The token-bucket client makes 300 calls with no rejections. The adaptive client gets 56 rejections across 356 calls while adjusting its concurrency.
3. Subtract the initial burst credit when calculating the lower bound. After the first 60 requests, the remaining 240 need 240 seconds of refill. The tokens beyond the initial 40,000 need about 209 seconds. Both limits must hold, so the larger bound applies, before the last call's two-second service time.

Keep the outgoing token buckets the same and change only how many jobs may wait.

```text
setup          done   calls    429s  shed   p50 wait  p95 wait  all done
token bucket    300     300       0     0      77.0s    199.1s    242.1s
queue ≤ 60      149     149       0   151       9.6s     61.9s     91.1s
queue ≤ 20      109     109       0   191       2.0s     21.9s     51.1s
```

Read the lower wait times alongside the number of refused tickets.

1. Bounding the queue changes which callers wait and which get an immediate refusal. The provider's capacity stays the same.
2. With room for 20 waiting tickets, 109 tickets finish with a median wait of 2.0s. The other 191 are refused on arrival.
3. An unbounded queue finishes all 300, but the median caller waits 77s and the longest wait exceeds 199s.
4. Choose a queue size that fits your caller. An interactive user may prefer a prompt busy response. A batch import can often tolerate a longer wait if the caller can track its progress.

### A bug worth remembering

The first version attributed the delay to the token limit. Calculating both bounds shows why the request limit dominates for this workload. A batch of longer tickets could change which bucket empties first.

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

Ten workers that each assume they own the entire quota can collectively oversubscribe the account by a factor of ten. Share the accounting or allocate a share of the budget to each worker.

## Ship It

Use `outputs/skill-rate-limit-plan.md` to record the account limits, where the shared budget lives, your retry policy, the queue capacity and the answer a caller receives when it's full.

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
