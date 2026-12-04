# Cost Control at Scale

> Meter each model call and stop runaway work at the level where it happens, from one looping run to a faulty release.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** 13.01 · From notebook to service; Phase 3 · Cost and step budgets
**Time:** ~40 minutes

## Learning Objectives

- Meter every model call and attribute it to a run, user, customer (tenant) and agent version.
- Enforce budgets at four levels: per run, per user per day, per tenant per month (alert at 80%, stop at 100%), and per agent version.
- Detect a bad release from its behaviour (runs hitting limits) and switch it off automatically.
- Report cost per successful task, the number that tells you whether a change made the product cheaper or just made it fail cheaply.

## The Problem

A version ships at 14:00. Most tasks finish, but on about a third the agent searches, reads the result and searches again.

Left alone, a looping run can make 40 model calls in this example. Each new request carries a longer history, so the later steps add more to the bill.

A provider's request limit doesn't know whether a tenant has spent its monthly budget. A spending dashboard can explain a bill, but someone or something still has to stop the work.

Decide which limit should act on each kind of problem.

| Failure | Caught by |
|---------|-----------|
| One run loops | Per-run token budget |
| One user (or script) hammers the service | Per-user daily quota |
| One customer's usage outgrows their plan | Per-tenant monthly budget, with an alert first |
| One release makes runs expensive | Per-version kill switch |

## The Concept

### Admit first, then charge

Before starting work, check the version, the customer's budget and the user's quota. When a run finishes, attribute its usage to all three.

```text
request ──▶ admit?  (version killed? tenant over budget? user over quota?)  ──▶ refuse with a reason
              │
              ▼
           run, with a per-run token budget  ──▶ charge(tenant, user, version, cost, outcome)
                                                    └─▶ update alerts, quotas, version health
```

A user just below quota can start one more run. Its final charge can take them over. If several runs start concurrently, more than one may be in flight before the meter updates.

Decide what your pricing promises. If you allow in-flight work to finish, explain the possible overshoot. For a hard cap, reserve capacity before starting work and reconcile the reservation with the actual cost later.

### Kill on behaviour, not just spend

An early version of the automatic version switch looked at spending in each 30-minute window. It missed the looping release for three reasons.

1. Per-run budgets capped each looping run, so no single run was huge.
2. Traffic was lighter that afternoon.
3. So v2's spend rate looked normal.

Instead, count how often a run hits a limit. That signal can change even on a quiet afternoon.

- It looks at a version's last 20 runs.
- It counts the share that a limit stopped.
- It trips when that share is above 25%, once the version has at least 10 runs.

### The metric that matters

To calculate **cost per successful task**, divide the spend on all attempts by the number that succeeded.

Suppose two versions spend the same amount on 100 requests. If one finishes only 70 while the other finishes 90, the first costs more per completed task. Count the money spent on failures in the numerator.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: price and meter

Price input and output separately using the rates for the selected model. Here the rate table is explicitly in units per million tokens.

```python
PRICES = {"large": (3.0, 15.0), "small": (0.25, 1.25)}   # units per 1M tokens (input, output), illustrative

def cost(model, inp, out):
    pi, po = PRICES[model]
    return (inp * pi + out * po) / 1_000_000
```

In production, use each response's reported input, cached-input and output usage with the matching price categories. The demo uses illustrative rates and simulated counts so you can run it offline.

### Step 2: limits

`admit()` returns the first reason the service should refuse a new run. Read the checks in their priority order.

```python
def admit(self, t, tenant, user, version):
    if version in self.killed:                                  return "version kill switch"
    if self.tenant[tenant] >= self.lim.tenant_monthly[tenant]:  return f"tenant budget ({tenant})"
    if self.user_day[user] >= self.lim.user_daily:              return f"user daily quota ({user})"
```

After the run, `charge()` adds the cost to the user and tenant accounts and updates two controls.

- It raises the 80% alert and the 100% stop, once each.
- It updates the version's health window.

### Output

Follow the seeded simulation from 08:00 to 20:00. It requests a run every two minutes and begins sending traffic to v2 at 14:00.

```text
one day: 360 run requests, 297 ran, 63 refused, 290 succeeded, spend 18.34 units

events:
  12:34 STOP  tenant initech reached 100%: new runs refused
  15:16 KILL  version v2: 6 of its last 20 runs hit a limit (30% > 25%); traffic falls back to the previous version
  16:02 ALERT tenant acme passed 80% of its monthly budget

spend by version:
  v1: 270 runs, 16.593 spent, 0 stopped by limits, cost per successful task 0.0615
  v2: 27 runs, 1.752 spent, 7 stopped by limits, cost per successful task 0.0876

heaviest user today: acme-u0 at 1.622 (daily quota 1.5)
refusals: {'tenant budget (initech)': 43, 'user daily quota (acme-u0)': 20}
most expensive runs: 14:00 v2 8 steps 0.175 (stopped: run budget), 14:54 v2 8 steps 0.175 (stopped: run budget), ...
```

Read the events together with the per-version and per-tenant totals.

- The per-run limit cuts a 40-step loop to eight steps at 0.175 units, about three times a normal run. The full loop would cost about 2.6 units, around 40 times normal.
- After 27 runs and 76 minutes, the switch takes v2 out of service. Its cost per successful task was 0.0876 units against v1's 0.0615, about 42% higher.
- The tenant limit refuses 43 runs for initech. A hard stop, an agreed grace allowance and an offer to change plans give customers different experiences at the same threshold.
- User acme-u0 finishes at 1.622 units against a 1.5-unit quota. The run that crossed the threshold had already been admitted.

Two checks would have caught mistakes in earlier versions of this example.

1. Work through the price of one run by hand. Treating the rate as per thousand tokens made a run cost 115 units and tripped every limit at 08:02.
2. Test a bad release during a quiet period. The spending-rate switch missed it, while the share of runs stopped by limits exposed it.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Concern | Here | Production |
|---------|------|------------|
| Metering | `Meter.charge` | Usage events from each API response into your data warehouse; LLM gateways (LiteLLM, Portkey, Helicone) |
| Provider-side caps | — | Spend limits and usage alerts in provider consoles, per project or key |
| Per-tenant budgets | In memory | A ledger table, updated in the same transaction as the run record |
| Kill switch | A set of versions | Feature flags (LaunchDarkly, Unleash, your own table) checked at admission |
| Cost per task | Report | A dashboard metric next to success rate and latency |

## Ship It

Use `outputs/skill-agent-cost-controls.md` to choose limits for the run, user, tenant and version. Decide when to alert, when to refuse work and what the caller will see.

## Exercises

1. **Easy.** Add a per-tenant *daily* limit of 10% of the monthly budget, so one bad day can't use up a month.
2. **Medium.** Route 30% of traffic to the small model only for tasks a classifier marks "easy" (Lesson 6). How do total spend and cost per successful task change?
3. **Medium.** Add a forecast: from spend so far this month and the last 7 days' daily average, predict the month-end spend per tenant, and alert when the forecast passes 100%.
4. **Hard.** Make the kill switch a gradual rollout: v2 starts at 5% of traffic, rises to 25%, 50% and 100% while its stopped-share stays below v1's plus a margin, and rolls back automatically if it doesn't.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Metering | "Usage tracking" | Recording the tokens and cost of every call, with who and what it was for |
| Quota | "Limit" | An allowance per user or tenant per period, checked before work starts |
| Budget alert | "Spend warning" | A notification at a threshold below the hard stop |
| Kill switch | "Disable flag" | A switch that takes a version or feature out of service immediately |
| Cost per successful task | "Unit cost" | Total spend divided by tasks that actually succeeded |

## Further Reading

- [OpenAI, Production best practices](https://platform.openai.com/docs/guides/production-best-practices)
- [Anthropic, Usage and cost API](https://docs.anthropic.com/en/api/usage-cost-api)
- [LiteLLM, Budgets and rate limits](https://docs.litellm.ai/docs/proxy/users)
- [Google SRE Workbook, Canarying releases](https://sre.google/workbook/canarying-releases/)
