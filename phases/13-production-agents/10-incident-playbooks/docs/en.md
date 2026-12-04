# Incident Playbooks

> Write down the signal, first response and recovery check for an incident before someone has to decide what to do during an outage.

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

The pager goes off at 03:07. An on-call engineer who didn't write the agent opens the alert. They need three answers quickly.

- Is this real?
- How bad is it?
- What do I do first?

A playbook puts those answers beside the alert. It tells the system which immediate action is safe to take and tells the person on call which evidence to check before deciding what happens next.

## The Concept

### Five incidents, five signals

Use a signal that points to the problem you can act on. The table covers five situations. The runnable example injects the first four, while Lesson 5 demonstrates the separate spending kill switch.

| Incident | Signal | Automatic first action |
|----------|--------|------------------------|
| Provider failing | Model error rate climbs | Fail over to the fallback provider |
| Injection or exfiltration | Spike in sends to external targets | Block the tool for external targets |
| Bad release | Runs take far more steps and cost more | Roll back to the previous release |
| Slow dependency | One tool's latency jumps | Use a cache or a fallback tool |
| Cost runaway | Spend per run or per tenant explodes | Kill switch (Lesson 5) |

Choose automatic actions you can reverse and whose impact you understand if the detector is wrong. Switching providers can change cost or answer quality, for example, and blocking external email can delay legitimate messages. Keep destructive actions and customer notifications under human review.

### Detectors compare "now" with "before"

The demo establishes a baseline from the first 15 minutes and examines the most recent five minutes on each tick. “20 errors” is hard to interpret without traffic volume. A change in the error rate, compared with that baseline, gives the on-call engineer something to investigate.

### A detector must watch the right thing

An early search detector watched total run latency. When release r7 began looping, runs got slower and the detector enabled the search cache. The extra time came from additional agent steps, so that response addressed the wrong cause.

Measure the search tool's own span duration. That isolates the part of a run the cache can speed up. A separate step-count detector can then handle the looping release.

### What a playbook contains

Use the same five fields for each playbook so the person reading a new alert can find the first action and exit condition quickly.

| Field | Example |
|-------|---------|
| Severity | SEV1 (customer harm or security), SEV2 (degraded), SEV3 (minor) |
| Detector and threshold | More than 3× baseline external sends in 5 minutes, and at least 3 |
| Automatic first action | Block email to external domains |
| Human checklist | What to verify, in order |
| Exit condition | When the incident is over |

In the example, a small function checks the evidence and a dictionary holds the response. Here is the intended relationship between the search check and its playbook.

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

Generate a timeline where you know when the four simulated incidents begin. That gives you something to compare with the time each detector first raised its alert.

### Step 2: detectors and automatic actions

On each simulated minute, evaluate the current window. If a detector first crosses its threshold, open an incident, save its evidence and apply the playbook's first action. Once the signal clears, record the resolution time.

### Step 3: the postmortem draft

Use the saved evidence, actions and timestamps to draft a postmortem. The people who handled the incident can then add its cause, customer impact and follow-up work.

### Output

```text
incident          sev   began  detected  cleared  what happened
provider_errors   SEV2     20        20       25  error rate 11% -> fallback provider
external_email    SEV1     50        50       64  5 attempts in 5 min -> blocked email to external domains
runaway_steps     SEV2     80        80       85  p95 steps 29 vs 7, cost/run 0.095 -> rolled back r7 -> r6
search_latency    SEV3    105       105      110  p95 4.7s vs 0.7s, run p95 21s -> enabled the read-only search cache
```

Look for the measured signal that justified each action in the timeline.

1. Each row describes one incident. Its times are minutes from the beginning of the simulation.
2. An 11% provider error rate triggers `provider_errors` (SEV2) and switches traffic to the fallback provider.
3. Five external email attempts in five minutes trigger `external_email` (SEV1). The service blocks email to external domains.
4. On release r7, p95 steps reach 29 against a baseline of seven and average cost per run reaches 0.095. The `runaway_steps` playbook (SEV2) restores r6.
5. Search p95 rises from 0.7s to 4.7s. The `search_latency` playbook (SEV3) enables the read-only search cache.

The timeline distinguishes observations from facts supplied by the simulation.

- “Began” comes from the known injection time. During a real incident, record the earliest evidence and any uncertainty about the onset.
- Blocking external sends didn't stop attempts immediately. They continued until minute 59. The detector cleared at minute 64, once its five-minute window no longer included those attempts.

Read the generated draft for the external-email incident.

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

Notice which timestamps the draft can explain on its own and where a human investigation still matters.

1. The simulated onset and first detection share the same minute, so the draft reports zero time to detect. Use actual timestamps or an explicitly estimated onset when reconstructing a production incident.
2. The detector and the first mitigation also share a tick. Blocking future external sends doesn't tell you whether an earlier send succeeded.
3. The follow-ups assign that investigation to people. They can inspect the affected traces and audit logs, establish the impact and decide what repair or notification is needed.

### The test that matters

Check that each injected incident triggers only its matching detector. Counting four alerts alone could hide one missed incident and an unrelated false alarm.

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

Use `outputs/skill-agent-incident-playbook.md` to write a response for your own service. Name the incident, the signal and threshold, the automatic first action, the human checks and the condition for closing it.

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
