# Model Routing & Fallbacks

> Retrying a provider that's down only waits for the outage more slowly. Fail over to a different one, stop calling the broken one for a while, and send easy work to a cheaper model.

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

Your agent calls one model at one provider. Provider A has a three-minute outage.

- Every request in those three minutes fails.
- The ones you retry fail more slowly.

Outside the outage, things are fine, with one exception. About 60% of your requests are simple lookups, and you pay the large-model price for every one.

These are two different problems, and each needs its own tool:

- **Availability** needs fallbacks and circuit breakers.
- **Cost** needs routing, plus a check that routing didn't make answers worse.

## The Concept

### Retry, fail over, or give up

The error code tells you what to do.

| Error | Meaning | Action |
|-------|---------|--------|
| 429 | Rate limited | Wait `Retry-After`, then retry the same provider |
| 500, 502, 503, 504, timeout | Server or network trouble | Retry with backoff, a few times; then fail over |
| 400 | Your request is wrong | Don't retry anywhere: fix the request |
| 401, 403 | Credentials or permissions | Don't retry; alert |

### Circuit breaker

A circuit breaker stops you from calling a provider that is known to be broken. It has three states.

```text
closed ──3 failures in a row──▶ open (skip the provider for 30 s) ──timer──▶ half-open (one probe)
   ▲                                                                              │
   └──────────────────────────────── probe succeeds ──────────────────────────────┘
```

- **Closed:** normal. Calls go through.
- **Open:** the provider is skipped for 30 seconds.
- **Half-open:** one probe call goes out. If it works, the breaker closes again.

While a breaker is open, requests go straight to the fallback. No retries or backoff are spent on a provider that is known to be down.

### Routing and cascades

Both save money. They decide at different moments.

| Technique | Decides from | Risk |
|-----------|--------------|------|
| Router | The task, before calling: length, keywords, a classifier, the user's plan | Sends a hard task to a weak model |
| Cascade | The answer, after calling: schema check, citations present, self-consistency, a verifier | Costs an extra call when it escalates |

The router here is deliberately crude: a short task with no risky words goes to the small model. It misroutes some hard tasks that *look* easy.

The cascade fixes part of that. Its validator catches 75% of the small model's wrong answers and escalates them.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: retries that know which errors are worth retrying

Why this matters: a retry of a 400 can never work, and a retry of a 401 hides a real problem.

```python
except CallError as e:
    breaker.record(False, w.now)
    if e.status in (400, 401, 403):
        return None                                        # never retry these
    if attempt < self.retries:
        w.now += max(e.retry_after_ms, 250 * 2 ** attempt)
```

The wait is the larger of two values: the server's `Retry-After` and an exponential backoff.

### Step 2: the chain

The chain is the ordered list of models to try. Routing puts the small model first. Each failure moves on to the next.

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

Every number is simulated, and the models are made up. The point is the *shape* of the results.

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

How to read it, row by row:

1. **One provider.** The outage costs a third of all requests.
2. **Retries.** 197 extra calls buy 5 points of success. During an outage, retries mostly just wait.
3. **Fallback and a breaker.** 100% success. Cost rises because B is pricier, and p50 latency rises because B is slower. The breaker tripped 6 times on A, so only 32 extra calls were made instead of hundreds of doomed retries.
4. **Routing.** Cost falls by about a third. Correctness drops a point: misrouted hard tasks that the small model got wrong.
5. **The cascade.** Correctness goes back above row 3. The price is 4 extra calls and about 1% more cost than row 4.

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

**Fallbacks change behaviour.** Provider B's model formats tool calls differently, refuses different things, and needs its own prompt testing. Run your eval suite (Phase 11) against every model in every chain before you rely on it.

## Ship It

`outputs/skill-model-routing-plan.md` is a skill for designing a routing and fallback plan for an agent: the error policy, the chain, breaker settings, the routing rule, the cascade check, and the evals each path needs.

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
