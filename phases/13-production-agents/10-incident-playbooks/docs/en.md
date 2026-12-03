# Incident Playbooks

> At 3 a.m. nobody reasons well. Decide now which signal means which incident, what the system does about it on its own, and what the human on call checks next.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** 13.05 · Cost control at scale; 13.06 · Model routing & fallbacks; Phase 12 · Audit logs
**Time:** ~35 minutes

## Learning Objectives

- Name the five incident types an agent service meets, with one detector and one first action for each.
- Write a playbook with five fields: severity, detector and threshold, automatic first action, human checklist and exit condition.
- Run detectors over a timeline and see each one fire on the right incident only.
- Turn the event log into a blameless postmortem draft.

## The Problem

Your agent service is live. At 03:07 a pager goes off. The on-call engineer wakes up and asks:

- Is this real?
- How bad is it?
- What do I do first?

If the answers live only in someone's head, they get invented under stress. Two people respond in two different ways. The fix is boring and effective: write the answers down *before* the incident, and let the system do the safe parts by itself.

## The Concept

### Five incidents, five signals

Agents fail in ways that ordinary services don't. Here are the five this lesson covers.

| Incident | Signal | Automatic first action |
|----------|--------|------------------------|
| Provider failing | Model error rate climbs | Fail over to the fallback provider |
| Injection or exfiltration | Spike in sends to external targets | Block the tool for external targets |
| Bad release | Runs take far more steps and cost more | Roll back to the previous release |
| Slow dependency | One tool's latency jumps | Use a cache or a fallback tool |
| Cost runaway | Spend per run or per tenant explodes | Kill switch (Lesson 5) |

**One rule for automatic actions:** each must be *reversible* and *safe to take wrongly*. Failing over, blocking one tool and rolling back all qualify. If a detector fires by mistake, nobody is hurt. Deleting data or paging a customer would not qualify.

### Detectors compare "now" with "before"

A detector compares the last 5 minutes with the first 15 minutes of the window. A raw number such as "20 errors" means little. "More than 3× baseline" means something.

### A detector must watch the right thing

The first version used a single detector, **run latency**, to decide when to turn on the search cache. It went wrong in an instructive way: when release r7 started looping, runs became slow. The detector saw slow runs and enabled the search cache. But search was never the problem.

The fix was to watch the **search tool's own span latency**. A symptom that many causes share (slow runs) is a bad trigger. A signal that points at one cause (slow search) is a good one.

### What a playbook contains

Each playbook has the same five fields. Same shape every time means the on-call person knows where to look.

| Field | Example |
|-------|---------|
| Severity | SEV1 (customer harm or security), SEV2 (degraded), SEV3 (minor) |
| Detector and threshold | More than 3× baseline external sends in 5 minutes, and at least 3 |
| Automatic first action | Block email to external domains |
| Human checklist | What to verify, in order |
| Exit condition | When the incident is over |

In code, a detector is a small function and a playbook is a small dict:

```python
search_latency = lambda w: p95(w.search_spans) > 3 * baseline(w.search_spans)

runaway_steps = {
    "severity": "SEV2",
    "detector": "p95 steps per run > 3x baseline",
    "action": "roll back to the previous release",
    "checklist": ["compare traces of r7 and r6", "check what changed in the prompt or tools"],
    "exit": "p95 steps back within 1.5x baseline for 10 minutes",
}
```

## Build It

```bash
cd code
python3 main.py
```

### Step 1: a timeline with injected incidents

Why: you need ground truth to check the detectors. The demo injects four incidents at known minutes and runs the detectors over the log.

### Step 2: detectors and automatic actions

Why: each detector fires once its threshold is crossed, and its playbook's first action runs at once.

### Step 3: the postmortem draft

Why: the event log already holds the timeline. Writing a draft from it takes seconds and keeps humans working on *what to fix*, not on reconstructing the order of events.

### Output

```text
incident          sev   began  detected  cleared  what happened
provider_errors   SEV2     20        20       25  error rate 11% -> fallback provider
external_email    SEV1     50        50       64  5 attempts in 5 min -> blocked email to external domains
runaway_steps     SEV2     80        80       85  p95 steps 29 vs 7, cost/run 0.095 -> rolled back r7 -> r6
search_latency    SEV3    105       105      110  p95 4.7s vs 0.7s, run p95 21s -> enabled the read-only search cache
```

How to read it:

1. **One row per incident.** Times are minutes from the start of the run.
2. **`provider_errors`** (SEV2). An 11% error rate triggered a switch to the fallback provider.
3. **`external_email`** (SEV1). Five attempts to email external domains in five minutes. The tool was blocked for external targets.
4. **`runaway_steps`** (SEV2). The p95 step count was 29 against a baseline of 7, and each run cost 0.095. The system rolled r7 back to r6.
5. **`search_latency`** (SEV3). Search p95 was 4.7s against 0.7s. The system turned on the read-only search cache.

Two notes on honesty:

- **"Began" is known only because the incidents were injected.** In production you never know the true start. You only know when the detector fired.
- **The exfiltration detector stayed open until minute 64.** The attempts continued until minute 59, so it only cleared once the 5-minute window was quiet again.

The draft postmortem:

```text
Timeline
  50  external_email detected (SEV1)
  50  automatic action: blocked email to external domains
  50  on-call paged
  64  external_email cleared

Time to detect: 0 min. Time to first mitigation: 0 min (automatic). Detector clear after 14 min.

Follow-ups
  - Page security
  - Pull traces of affected runs; find the injected content (Phase 12)
```

How to read it:

1. **Time to detect is 0** because the detector is automatic and the demo's clock is exact. A real system has a gap, and the postmortem should show it.
2. **Time to first mitigation is 0 (automatic).** That is the point of an automatic first action: the harm stops before a human wakes up.
3. **The follow-ups** are for humans. The system stopped the bleeding; people work out where the injected content came from.

### The test that matters

One test checks that each injected incident fires **only its own detector**. Without it, a noisy detector could hide behind a real one. Four incidents should produce exactly four incident rows, each from the matching detector.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Concern | Here | Production |
|---------|------|------------|
| Detection | Python functions over an in-memory log | Alert rules in your monitoring stack, using the traces and metrics from earlier lessons |
| Paging | A line in the log | PagerDuty, Opsgenie or similar, routed by severity |
| Automatic actions | Flags in memory | Feature flags, a gateway setting, a kill switch table (Lesson 5) |
| Playbooks | Dicts | Runbooks in your docs, linked from each alert |
| Postmortems | Generated draft | A blameless review, written with the people involved |

## Ship It

`outputs/skill-agent-incident-playbook.md` is a skill for writing an incident playbook for an agent service: the incident types, a detector and threshold for each, a safe automatic first action, a human checklist and an exit condition.

## Exercises

1. **Easy.** Add a sixth incident, "tool returns bad data", with a detector, a severity and a safe first action.
2. **Medium.** Make each detector require two consecutive windows before it fires. What does that do to false alarms, and to time to detect?
3. **Medium.** Add a "storm" rule: if three detectors fire within two minutes, page the on-call once instead of three times.
4. **Hard.** Replay a real day of traces through the detectors. How many alerts fire? How many were worth waking someone up?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Playbook | "Runbook" | A written plan: signal, first action, checklist and exit condition for one kind of incident |
| Severity | "SEV level" | How bad the incident is, which decides who gets woken up |
| TTD | "Time to detect" | Time from the start of the problem to the alert |
| TTM | "Time to mitigate" | Time from the start of the problem to the first action that reduces harm |
| Blameless postmortem | "Incident review" | A review that asks what the system allowed, not who made a mistake |

## Further Reading

- [Google SRE Book, Managing Incidents](https://sre.google/sre-book/managing-incidents/)
- [Google SRE Book, Postmortem culture](https://sre.google/sre-book/postmortem-culture/)
- [PagerDuty, Incident response documentation](https://response.pagerduty.com/)
- [OWASP, Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
