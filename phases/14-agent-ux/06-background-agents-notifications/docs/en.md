# Background Agents & Notifications

> A background agent's best feature is that you can forget about it. Its worst is a phone buzzing every time it makes progress. Notify when a person is needed, summarise the rest, and respect the night.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** 13.03 · Queues, workers & long jobs; 14.03 · Approvals & undo
**Time:** ~40 minutes

## Learning Objectives

- Model a background run's states (progress, needs input, done, failed) and decide for each whether it deserves a notification.
- Build a notification policy: push now, digest, defer to the morning, or app-only, with deduplication and quiet hours that a real deadline can override.
- Deliver notifications to other systems as webhooks signed with HMAC over a timestamp and the body, with retries and backoff.
- Verify webhooks on the receiving side: reject tampered bodies and old replays, and acknowledge duplicates without processing them twice.

## The Problem

Background agents run while you do something else. Examples: a refactor that takes an hour, a nightly dependency update, a report every Monday.

Two failure modes are common:

- **Too quiet.** The agent has been waiting since 9:20 for an approval nobody saw, and the task that was due today isn't done.
- **Too loud.** A push for every progress update, every completed run and every retry. Within a week people mute it. Then they miss the approval.

The same applies to machines. Say your agent tells another system "refund approved" by webhook. That system needs to know three things:

1. The message really came from you.
2. It wasn't changed on the way.
3. It isn't a replay of yesterday's message.

## The Concept

### Which states notify

Each run state gets a default. The reason matters more than the rule.

| State | Default | Why |
|-------|---------|-----|
| progress | In the app only | Nobody needs to act |
| needs_input | Push now; in quiet hours, defer unless there's a deadline today | Someone is blocking the agent |
| failed | Push now; in quiet hours, defer to the morning | Someone should look, but rarely at midnight |
| done | Digest, sent after 15 minutes without new completions | Good news can wait and be grouped |

Deduplicate on (run, state). Retries and at-least-once delivery from queues (Phase 13) will produce repeats.

### Signed webhooks

The sender signs every request. The receiver checks it.

```text
signature = "v1=" + HMAC_SHA256(secret, f"{timestamp}." + body)
headers:   X-Event-Id, X-Timestamp, X-Signature
```

The receiver runs five checks:

| Receiver check | Stops |
|----------------|-------|
| Recompute the HMAC with constant-time compare | Forged or tampered requests |
| Timestamp within ±5 minutes | A captured request replayed later |
| Event id already seen → 200, don't process | Duplicate processing when the sender retries |
| 5xx from the receiver → the sender retries with backoff | Lost notifications during a receiver outage |
| 4xx from the receiver → the sender stops | Retrying something that will never be accepted |

## Build It

```bash
cd code
python3 main.py
```

### Step 1: the policy

Why: one function decides, for every event, whether to push, hold, group or drop it. Here is the `needs_input` branch:

```python
if state == "needs_input":
    if in_quiet(m) and not deadline_today:
        self.deferred.append((next_morning(m), ...))
        return "deferred to 08:00 (quiet hours, no deadline)"
    self.sent.append((m, "push", ...))
```

`tick(m)` does two timed jobs:

1. It releases deferred notifications in the morning.
2. It sends the digest once completions have stopped for 15 minutes.

### Step 2: sign and deliver

Why: the signature proves who sent the request. The retry loop survives a receiver that is briefly down.

```python
sig = "v1=" + hmac.new(SECRET, f"{ts}.".encode() + body, hashlib.sha256).hexdigest()
for attempt in range(1, max_attempts + 1):
    ...
    except HTTPError as e:
        if e.code < 500:
            return e.code, attempt          # 4xx: retrying won't help
        time.sleep(base * 2 ** (attempt - 1))
```

Signing the timestamp together with the body means an attacker can't take an old signature and attach a fresh timestamp.

The backoff doubles each time: `base`, then `2 × base`, then `4 × base`. That gives a struggling receiver room to recover.

### Output

Part 1 is the policy. Each line is an event and what the policy did with it.

```text
  09:02  R1 progress    -> in app only
  09:10  R1 done        -> added to digest
  09:14  R2 done        -> added to digest
  09:14  R2 done        -> dropped (duplicate)
  09:20  R3 needs_input -> push now
  11:05  R4 failed      -> push now
  23:40  R5 failed      -> deferred to 08:00
  23:50  R6 needs_input -> push now
  23:55  R7 needs_input -> deferred to 08:00 (quiet hours, no deadline)

  what reached the person:
  09:20  [push] R3 needs your input: approve refund of 340 EUR for order 2290
  09:29  [email digest] 2 tasks finished: R1: refactor PR #412 opened; R2: weekly report drafted
  11:05  [push] R4 failed: migration check failed: 3 tests red
  23:50  [push] R6 needs your input: approve vendor payment (deadline today)
  08:00  [push] R5 failed: nightly dependency update failed (held overnight)
  08:00  [push] R7 needs your input: review the draft blog post (held overnight)

  9 events -> 6 notifications
```

Part 2 sends a signed webhook to another system, then attacks it.

```text
PART 2: a signed webhook to another system

  delivery: HTTP 204 after 3 attempts
  sent again (same event id): HTTP 200
  tampered in transit:      HTTP 400
  captured and replayed an hour later: HTTP 400

  receiver log:
    503 (receiver temporarily down)
    503 (receiver temporarily down)
    204 accepted evt_001: refund of 340 EUR approved by Sam
    200 duplicate: acknowledged, not processed again
    400 rejected: bad signature
    400 rejected: timestamp outside tolerance (possible replay)
```

How to read Part 1:

1. **Nine events became six notifications.**
2. **The progress event stayed in the app.** R1's progress at 09:02 never pushed.
3. **The two "done" events became one digest** at 09:29, 15 minutes after the last completion. The duplicate R2 event was dropped.
4. **R3 and R4 pushed at once.** Daytime, someone is needed.
5. **R5 and R7 waited until 08:00.** They arrived in quiet hours with no deadline.
6. **Only one push happened at night: R6, the vendor payment with a deadline.** That's the one case where waking someone is right.

How to read Part 2:

1. **The receiver was down twice (503, 503).** The sender retried and got `204` on attempt 3.
2. **Sending the same event id again got `200`.** The receiver acknowledged it and did not process it twice.
3. **The tampered body got `400`:** the signature no longer matched.
4. **The replay an hour later got `400`:** the timestamp was outside the ±5 minute window.

One bug is worth knowing about. The first version answered the duplicate with `400`. That's wrong. If the first `204` had been lost in transit, the sender would have treated the retry's `400` as a failure. A duplicate is a success that already happened, so it gets a `200`.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Concern | Here | Elsewhere |
|---------|------|-----------|
| Policy | `Policy` | Notification services with digests and preferences (Knock, Novu, Courier); per-user settings |
| Push / email | A list | APNs/FCM, email providers, Slack or Teams messages |
| Webhook signing | HMAC over timestamp + body | Stripe and GitHub sign webhooks the same way; the Standard Webhooks spec |
| Delivery | Retries with backoff | A queue with retries and a dead-letter queue (Phase 13, Lesson 3) |

## Ship It

`outputs/skill-agent-notification-policy.md` is a skill for designing how a background agent notifies people and systems: the state table, channels, quiet hours and exceptions, digests, deduplication, and webhook signing and verification.

## Exercises

1. **Easy.** Let each user set their own quiet hours and time zone. Test someone in Tokyo and someone in London.
2. **Medium.** Escalate unanswered approvals: if `needs_input` isn't answered within 2 hours, notify a backup person, and record who finally approved.
3. **Medium.** Add a Slack-style surface that shows the approval card from 14.03 in the notification itself, with Approve and Decline buttons that call back with a signed request.
4. **Hard.** Rotate the webhook secret without downtime: sign with both the old and new secrets during a transition window (two signatures in the header), and make the receiver accept either.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Background agent | "Async agent" | An agent run that continues without anyone watching |
| Notification policy | "Alert rules" | Which states notify whom, through which channel, and when |
| Digest | "Summary email" | Several low-priority updates grouped into one notification |
| Quiet hours | "Do not disturb" | Times when only urgent notifications go out |
| Webhook signature | "HMAC header" | A keyed hash that proves the sender and that the body wasn't changed |
| Replay attack | "Resending a captured request" | Sending a valid old request again; blocked by timestamps and event ids |

## Further Reading

- [Standard Webhooks specification](https://www.standardwebhooks.com/)
- [Stripe, Verify webhook signatures](https://docs.stripe.com/webhooks#verify-events)
- [GitHub, Validating webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries)
- [Google Material Design, Notifications](https://m3.material.io/foundations/content-design/notifications)
