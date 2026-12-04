# Online Metrics & Feedback

> Compare a small rollout with the existing version using what users do, how the service performs and how much traffic you've observed.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 11 · Why agent evals are hard; Phase 11 · Tracing with OpenTelemetry
**Time:** ~40 minutes

## Learning Objectives

- Choose production metrics for an agent: explicit feedback, implicit signals, reliability, latency percentiles and cost.
- Explain why thumbs-up/down data is sparse and biased, and what to use instead.
- Compare a canary version against the baseline with a two-proportion test plus a minimum effect size, and estimate how much traffic detection needs.
- Build a human review queue that covers both flagged and unrated conversations.

## The Problem

You give a new support agent 10% of traffic. After five days, about 55% of the ratings are still thumbs-down and the tool-error rate looks steady. When everyone moves to the new version, the human support queue fills up.

A handoff to support is a signal even if the user never leaves a rating. During the small rollout, you also need enough conversations to tell a change in that signal from ordinary variation.

## The Concept

| Metric | Type | Why it matters | Pitfall |
|--------|------|----------------|---------|
| Thumbs up/down | Explicit | Direct user judgement | Few users rate; unhappy users rate more |
| Escalation rate | Implicit | The agent gave up or the user demanded a human | Some escalations are correct |
| Rephrase rate | Implicit | "That didn't answer my question" | Needs similarity detection in real logs |
| Tool error rate | Reliability | Broken integrations | Errors the agent recovered from still count |
| p50 / p95 latency | Experience | Typical and worst-case wait | Averages hide the tail |
| Cost per conversation | Business | Runaway loops show up here first | Compare per successful conversation |

A *canary* is the share of traffic that tries the new version first. Compare it with users on the existing version over the same period. The example alerts when both conditions hold.

1. The canary is worse by at least a meaningful amount (effect size).
2. The difference is unlikely to be noise (a two-proportion z-test; p < 0.01 here).

The first condition sets the smallest difference worth responding to. The second asks whether sampling variation could plausibly explain the observed difference. With very little traffic, a large apparent change can disappear on the next day.

## Build It

```bash
cd code
python3 main.py
```

The script creates 4,000 simulated conversations over ten days. From day six, about 10% of traffic goes to v2. The simulation gives v2 about twice the chance of a bad conversation, most of which escalate. A fixed seed lets you inspect the same rollout again.

### Step 1: metrics per version

```text
metric (days 6-10)                v1          v2
conversations                  1,803         197
feedback_coverage               7.1%        5.6%
thumbs_down_of_rated           55.5%       54.5%
escalation_rate                 7.7%       11.2%
rephrase_rate                   3.3%        4.1%
tool_error_rate                 2.8%        2.6%
p50_latency_ms                 1,456       1,655
p95_latency_ms                 2,979       3,681
cost_per_conversation        $0.0119     $0.0115
```

Check the denominators before interpreting the percentages.

1. Only about 6–7% of users left a rating. In this simulation unhappy users rate more often, so about 55% of ratings were negative even though roughly 11% of conversations went badly. Only 11 ratings came from v2.
2. Behavioral signals cover more conversations. The escalation rate rose by 3.5 percentage points, more users rephrased their requests and the 95th-percentile latency rose by 700 ms.

### Step 2: when does the alarm fire?

```python
def canary_check(events, metric="escalated", min_effect=0.03, alpha=0.01):
    ...
    if r2 - r1 >= min_effect and p < alpha:
        return Alert(metric, r1, r2, p)
```

```text
when would the canary alarm have fired? (escalation, needs +3 points and p < 0.01)
  through day  6:  38 v2 conversations -> no alert
  through day  7:  77 v2 conversations -> no alert
  through day  8: 116 v2 conversations -> no alert
  through day  9: 155 v2 conversations -> no alert
  through day 10: 197 v2 conversations -> no alert
```

The rule stays quiet even though you know v2 is worse. With roughly 200 v2 conversations, the observed change from 7.7% to 11.2% doesn't meet the p < 0.01 threshold.

A quiet alert tells you what this rollout could detect. It gives you much less information about smaller or rarer regressions.

### Step 3: size the canary for the regression you care about

```text
how big must the canary be? first day the alert fires, by canary share:
   10% canary ( 197 v2 conversations in 5 days): no alert within 5 days
   30% canary ( 578 v2 conversations in 5 days): alert on day 7
   50% canary ( 987 v2 conversations in 5 days): alert on day 7
```

In this seeded example, giving v2 30% of traffic triggers the alert on the second day of the rollout. For a rollout of your own, work backwards from the difference you care about.

1. Decide the smallest regression you must catch, and how fast.
2. Size the canary and its duration to match.
3. Or accept explicitly that you won't catch it.

### Step 4: who reads what

```text
human review queue: 20 conversations (15 from the canary, 5 unrated)
```

The review budget is 20 conversations. The selection code uses it in two steps.

1. Reserve up to three quarters of the places for v2 conversations with a thumbs-down or an escalation.
2. Fill the remaining places with a random sample of unrated, non-escalated conversations.

A queue made solely from complaints can help explain known failures. Sampling some quiet conversations also gives reviewers a chance to find failures that nobody reported.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Practice | Why |
|----------|-----|
| Alert on behavioural metrics (escalation, rephrase, abandonment), not just ratings | They cover every conversation |
| Size canaries from the effect you must detect | Small canaries can only see large regressions |
| Use percentiles for latency | p95 is what unhappy users experience |
| Track cost per conversation per version | Loops and verbose prompts show up as cost first |
| Feed reviewed failures back into the golden dataset (Lesson 2) | Online failures become offline tests |
| Tag traces with version, so every metric splits by version | Comparisons need clean cohorts |

In Langfuse, LangSmith, Arize Phoenix, Braintrust, Datadog LLM Observability or Helicone, use the trace from Lesson 6 to associate feedback and timing with the right conversation. Evaluate a sample of production traffic and compare the rollout windows for both versions.

## Ship It

Use `outputs/skill-online-agent-metrics.md` to work out what to watch during a rollout and which conversations someone should read.

- choosing metrics per category
- alert rules with effect size and significance
- canary sizing
- the human review queue design

## Exercises

1. **Easy.** Add an alert on p95 latency (more than 20% higher than baseline). Does it fire for the 10% canary?
2. **Medium.** Compute the minimum detectable escalation difference for a 10% canary over 5 days at p < 0.01 with 80% power, using the normal approximation. Check it by simulation.
3. **Medium.** Add a "cost per *resolved* conversation" metric (not escalated, not rephrased). Which version is cheaper by that measure?
4. **Hard.** Implement sequential testing: check the canary every day, but correct for repeated looks (for example with a stricter alpha per look). How much later does it alert, and how many false alarms does it avoid on a simulation where v2 is *not* worse?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Explicit feedback | "Ratings" | Thumbs, stars or comments users give on purpose |
| Implicit feedback | "Behavioural signals" | What users do: escalate, rephrase, abandon, copy the answer |
| Canary | "Gradual rollout" | Sending a share of real traffic to a new version and comparing |
| Effect size | "How much worse" | The size of the difference, separate from whether it's significant |
| Statistical power | "Can we even see it?" | The chance a test detects a real difference of a given size |
| Selection bias | "Who rates" | Feedback comes from an unrepresentative subset of users |

## Further Reading

- [Kohavi, Tang & Xu, Trustworthy Online Controlled Experiments (2020)](https://experimentguide.com/)
- [Google SRE book, Monitoring distributed systems (the four golden signals)](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Google SRE workbook, Canarying releases](https://sre.google/workbook/canarying-releases/)
- [Langfuse: scores and user feedback](https://langfuse.com/docs/scores/overview)
- [Hamel Husain, A field guide to rapidly improving AI products (2025)](https://hamel.dev/blog/posts/field-guide/)
