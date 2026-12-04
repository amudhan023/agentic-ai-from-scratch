# Model Routing & Fallbacks

> When a model call fails, its error helps you decide whether to wait, try another provider or fix the request.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 1 · Model selection for agent work; Phase 3 · Retries, backoff & recovery
**Time:** ~45 minutes

## Learning Objectives

- Retry the right errors (429, 5xx, timeouts) with backoff that honours `Retry-After`, and never retry 400/401/403.
- Fail over along a chain of providers, and use a circuit breaker so a broken provider is skipped instead of retried.
- Route easy tasks to a cheaper model, and use a cascade (validate, then escalate) to win back the accuracy routing loses.
- Compare five strategies on one seeded workload with a provider outage: success, correct answers, latency and cost.

## The Problem

Your agent depends on provider A. For three minutes, every model call to A gets an error. Consider what a user sees when the agent keeps trying.

- A request with no retry fails immediately.
- A request that uses all its retries during the outage fails after a longer wait.

On a healthy day, about 60% of requests are simple lookups. They still go to the large model, even when a cheaper one could answer them.

Separate the decisions you want the agent to make.

- **Availability** needs fallbacks and circuit breakers.
- **Cost** needs routing, plus a check that routing didn't make answers worse.

## The Concept

### Retry, fail over, or give up

Start with the response from the provider. A retry can help when capacity becomes available. Sending the same malformed request again rarely helps.

| Error | Meaning | Action |
|-------|---------|--------|
| 429 | Rate limited | Wait `Retry-After`, then retry the same provider |
| 500, 502, 503, 504, timeout | Server or network trouble | Retry with backoff, a few times; then fail over |
| 400 | Your request is wrong | Don't retry anywhere: fix the request |
| 401, 403 | Credentials or permissions | Don't retry; alert |

### Circuit breaker

A circuit breaker remembers recent failures for a provider. Once they reach a threshold, it temporarily diverts traffic away from that provider. These names describe the usual states.

```text
closed ──3 failures in a row──▶ open (skip the provider for 30 s) ──timer──▶ half-open (one probe)
   ▲                                                                              │
   └──────────────────────────────── probe succeeds ──────────────────────────────┘
```

- **Closed.** Send traffic normally and count consecutive failures.
- **Open.** For the next 30 seconds, skip this provider.
- **Half-open.** Try the provider again after the cooldown to see whether it has recovered.

While the breaker is open, the next request can go straight to a fallback. The demo processes requests sequentially. A production implementation with concurrent callers needs to coordinate which request may probe after the cooldown.

### Routing and cascades

A router makes a choice before the first model call. A cascade makes another choice after seeing the small model's answer.

| Technique | Decides from | Risk |
|-----------|--------------|------|
| Router | The task, before calling: length, keywords, a classifier, the user's plan | Sends a hard task to a weak model |
| Cascade | The answer, after calling: schema check, citations present, self-consistency, a verifier | Costs an extra call when it escalates |

The example sends a task to the small model when it is short and lacks listed words such as “refund” or “contract.” A short request can still require careful reasoning, so this rule sometimes chooses poorly.

After a small-model response, the simulated validator catches 75% of wrong answers and escalates them. That rate is an input to the experiment. A real validator needs to be measured on your tasks.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: retries that know which errors are worth retrying

Count retries separately from the first attempt. A temporary provider failure can justify a short wait. A bad request or an authorization failure needs attention before you send it again.

```python
except CallError as e:
    breaker.record(False, w.now)
    if e.status in (400, 401, 403):
        return None                                        # never retry these
    if attempt < self.retries:
        w.now += max(e.retry_after_ms, 250 * 2 ** attempt)
```

Compare the provider's requested delay with the client's exponential backoff and take the longer wait. The code stops retrying the *current provider* for 400, 401 and 403. Its outer chain treats an empty result as a reason to try the next entry. To enforce the table's terminal-error policy across the whole chain, carry that reason back to the caller.

### Step 2: the chain

Read the chain from left to right. The default begins with the large model at A. A fallback adds the large model at B, and routing can prepend A's small model for an easy-looking task.

```python
chain = ["a-large"] + (["b-large"] if self.fallback else [])
if self.route and looks_easy(task):
    chain = ["a-small"] + chain
for model in chain:
    ok = self.call_with_retries(w, model, hard)
    if ok is None:
        continue                                           # failed: next model
    if model == "a-small" and self.cascade and not validate(w, ok):
        continue                                           # answer looks wrong: escalate
    return model, ok
```

### Output

Read this as a comparison on one seeded simulation. The providers, prices, accuracy rates and three-minute outage are all part of the example.

```text
300 requests, 10 simulated minutes, provider A down from 3:00 to 6:00 (all numbers simulated)

  strategy                    success correct  p50 ms  p95 ms    cost calls  answered by
  1 a-large only                  65%     61%    1544    2360   195.0   300  a-large 195, failed 105
  2 + retries                     70%     66%    1650    2605   210.0   497  a-large 210, failed 90
  3 + fallback, breaker          100%     95%    1934    2838   309.0   332  a-large 210, b-large 90
  4 + route easy to small        100%     94%    1582    2753   197.7   332  a-large 89, a-small 121, b-large 90
  5 + cascade on bad answer      100%     96%    1604    2765   200.4   336  a-large 96, a-small 118, b-large 86

  circuit breaker trips in strategy 3: {'A': 6, 'B': 0}
```

Follow what changes each time the strategy adds another decision.

1. With one provider, roughly a third of requests fail over the simulated workload.
2. Retrying buys five percentage points of success at the cost of 197 extra calls. Many retries take place while A is still down.
3. The fallback and breaker produce a response for every request. B costs more and takes longer. The breaker trips six times on A, and the strategy needs 32 extra calls.
4. Routing easy-looking work to the small model cuts cost by about a third. Accuracy falls by one percentage point because some of those tasks needed the larger model.
5. Checking the small model's answers recovers accuracy in this run. The cascade adds four calls and about 1% to the cost of routing alone.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Concern | Here | Production |
|---------|------|------------|
| Fallback chains | `chain` list | LLM gateways: LiteLLM router fallbacks, OpenRouter, Portkey; cloud model gateways |
| Circuit breakers | `Breaker` | Gateway cooldowns, resilience libraries (e.g. `pybreaker`), service mesh outlier detection |
| Routing | `looks_easy` | A trained classifier on your own traffic; RouteLLM-style routers; per-plan model choice |
| Cascades | `validate` + escalate | Schema validation (Phase 1), verifiers (Phase 6), LLM-as-judge checks (Phase 11) |

Test each route with the Phase 11 eval suite before you depend on it in an outage. A fallback model may format tool calls differently or refuse a request that the primary model accepts.

## Ship It

Use `outputs/skill-model-routing-plan.md` to specify the error policy, provider order, breaker settings, routing criteria, answer check and evals for each path.

## Exercises

1. **Easy.** Add a *latency* breaker: open when p95 latency over the last 20 calls exceeds 2× normal, even if calls succeed.
2. **Medium.** Replace `looks_easy` with a router trained on outcomes: log (task features, small model correct?) and choose the threshold that keeps correctness within 1 point of the large-only baseline.
3. **Medium.** Make fallback mid-run safe: an agent run that started on a-large switches to b-large at step 4. What has to be translated (tool-call format, system prompt), and what must stay the same?
4. **Hard.** Add hedged requests: if a-large hasn't answered after its p90 latency, send the same request to b-large and take whichever answers first. Measure the p95 improvement against the extra cost.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Fallback | "Backup model" | Another model or provider tried when the first fails |
| Circuit breaker | "Stop calling it" | A switch that skips a failing dependency for a while, then probes it |
| Router | "Model selection" | Choosing a model per request, before calling it |
| Cascade | "Escalation" | Try a cheap model, check its answer, escalate to a stronger one if the check fails |
| Retryable error | "Transient failure" | An error a later identical request might not get (429, 5xx, timeouts) |

## Further Reading

- [Michael Nygard, Release It! (circuit breakers), via Martin Fowler's summary](https://martinfowler.com/bliki/CircuitBreaker.html)
- [Chen et al., FrugalGPT: How to use LLMs while reducing cost and improving performance (2023)](https://arxiv.org/abs/2305.05176)
- [Ong et al., RouteLLM: Learning to route LLMs with preference data (2024)](https://arxiv.org/abs/2406.18665)
- [LiteLLM, Router: load balancing and fallbacks](https://docs.litellm.ai/docs/routing)
