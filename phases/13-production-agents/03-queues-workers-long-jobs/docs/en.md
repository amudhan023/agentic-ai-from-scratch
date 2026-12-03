# Queues, Workers & Long Jobs

> Let a worker claim a job for a limited time, then check that it still owns the job before accepting its result.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** 13.01 · From notebook to service; 13.02 · Durable execution
**Time:** ~50 minutes

## Learning Objectives

- Claim the next eligible job atomically and respect priority when several workers compete for it.
- Use leases and heartbeats to recover a dead worker's job and report progress on long runs.
- Reject a stale worker's result using a fencing token after another worker takes over.
- Retry temporary failures with exponential backoff and jitter, and send permanent or exhausted jobs to a dead-letter queue.

## The Problem

A 20-minute agent run can outlive the web process that accepted it. Keeping a thread pool inside the server, as in Lesson 1, also ties both kinds of work to the same machine.

- A deploy kills every run in progress.
- Traffic spikes compete with running agents for the same machine.
- A run that needs 20 minutes and three model retries has nowhere to wait between attempts.

Put pending runs in a queue and let a separate worker claim each job. The web process can now accept a task while workers are busy. That separation leaves three questions to answer.

1. What happens to a job whose worker died?
2. What if the worker didn't die, but froze for a minute, and wakes up after another worker has finished the job?
3. Which failures deserve another try?

Follow one job from its first claim to its final result to see who owns each decision.

## The Concept

### A job's life

Each database row records one job's current state. Retries and worker loss can send a job back around the loop.

| State | Meaning | Next |
|-------|---------|------|
| `queued` | Waiting, runnable from `available_at` | `leased` |
| `leased` | A worker holds it until `lease_until` | `done`, `queued` (retry), `dead`, or `leased` by someone else if the lease expires |
| `done` | Result stored | — |
| `dead` | Dead-letter queue: needs a human or a code fix | Requeue manually |

### The four mechanisms

Use these mechanisms together to recover unfinished work and protect the result.

| Mechanism | What it guarantees | Here |
|-----------|-------------------|------|
| Atomic lease | One worker per job at a time | `BEGIN IMMEDIATE` + `UPDATE ... WHERE id = ?` in one transaction |
| Lease + heartbeat | A dead worker's job comes back | `lease_until`, extended by `heartbeat()` every step |
| Fencing token | A late worker can't overwrite the real result | A new random `lease_token` per lease; `complete()` requires a match |
| Backoff + dead letter | Transient errors are retried, poison jobs stop | `available_at = now + base·2^(n-1)·jitter`; `dead` after `max_attempts` or a permanent error |

A lease expires after a deadline. A worker that merely stalled can wake up while its replacement is processing the job, so execution is at least once. Give each claim a fresh token and check it when storing the result. Then the old worker can't overwrite the new owner's completion.

The queue can guard its own result row. For a payment made during the job, the payment service still needs the idempotency key from Lesson 2.

### Retryable or permanent

Start by asking whether another attempt with the same input could succeed.

| Error | Retry? |
|-------|--------|
| Model API timeout, connection reset, 429, 5xx | Yes, with backoff |
| Invalid input, a bug in the code, 400, 401 | No: straight to dead letter |

Retrying a permanently invalid request uses worker time and can repeat effects the job already produced. Send it to the dead-letter queue for inspection.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: lease atomically

Select the job and record the claim inside one transaction. If those actions happen separately, two workers could both select the same queued row.

```python
db.execute("BEGIN IMMEDIATE")              # take the write lock before reading
row = db.execute("""SELECT id ... WHERE (status='queued' AND available_at <= ?)
                    OR (status='leased' AND lease_until < ?) ORDER BY priority DESC, id LIMIT 1""")
db.execute("UPDATE jobs SET status='leased', lease_token=?, lease_until=?, attempts=attempts+1 WHERE id=?")
db.execute("COMMIT")
```

In SQLite, `BEGIN IMMEDIATE` reserves the write lock before the selection. In PostgreSQL, a queue can claim an eligible row with `SELECT ... FOR UPDATE SKIP LOCKED`, allowing other workers to move on to different rows.

The selection includes two kinds of rows. A queued job is eligible once its scheduled time arrives. A leased job is eligible again after `lease_until`, even if its old worker never reported a failure.

### Step 2: heartbeat and fence

```python
def heartbeat(self, db, job, progress):
    cur = db.execute("UPDATE jobs SET lease_until=?, progress=? WHERE id=? AND lease_token=? AND status='leased'", ...)
    return cur.rowcount == 1                   # False: you lost the job

def complete(self, db, job, worker, result):
    cur = db.execute("UPDATE jobs SET status='done', result=? WHERE id=? AND lease_token=? AND status='leased'", ...)
```

Each update checks the job ID, current status and `lease_token`. A takeover changes the token, so an old worker's update affects zero rows. A failed heartbeat tells that worker to stop. A failed completion tells it the stored result belongs to a later claim.

### Step 3: fail with a decision

Classify the error while the worker still knows which operation failed. The queue can then set the next eligible time, or keep the failed job for inspection.

```python
except Exception as e:
    q.fail(db, job, name, f"{type(e).__name__}: {e}", retryable=isinstance(e, (TimeoutError, ConnectionError)))
```

### Output

Watch the three workers claim seven jobs. Worker names and timing can vary. The order of events for each job explains the mechanism.

```text
7 jobs, 3 workers, lease 0.6s, finished in 2.3s

job 3 (flaky)
    w1: leased (attempt 1)
    w1: failed: TimeoutError: model API timed out -> retry in 0.16s
    w3: leased (attempt 2)
    w3: failed: TimeoutError: model API timed out -> retry in 0.26s
    w3: leased (attempt 3)
    w3: completed
job 4 (poison)
    w1: leased (attempt 1)
    w1: failed: ValueError: ticket text is not valid UTF-8 (permanent error) -> dead-letter queue
job 5 (crash)
    w1: leased (attempt 1)
    w3: lease expired, taken over
    w3: completed
job 6 (stall)
    w2: leased (attempt 1)
    w3: lease expired, taken over
    w2: completion REFUSED (stale lease token)
    w3: completed
job 7 (ok, priority 5)
    w1: leased (attempt 1)
    w1: completed

final: {'dead': 1, 'done': 6}
first-attempt lease order: [7, 1, 2, 3, 4, 5, 6] (the priority-5 job jumps the line)
```

Compare the outcomes for each kind of job.

- **Job 3 (flaky).** Two timeouts, each retried with a longer delay (0.16s, then 0.26s). The third attempt works.
- **Job 4 (poison).** A permanent error. It goes straight to the dead-letter queue after one attempt.
- **Job 5 (crash).** The worker died. Its lease expired, `w3` took over and finished.
- **Job 6 (stall).** The important one. Worker `w2` froze past its lease. `w3` took the job and finished it. Then `w2` woke up and tried to complete it with its old token, and the database refused. Without the fencing token, the stale worker's result would have overwritten the real one.
- **Job 7 (priority 5).** It was leased first, ahead of jobs 1 to 6.

Two details make this demonstration repeatable.

1. Marking the poison job permanent keeps it from running three times with the same invalid input.
2. The stall test waits for another worker to take over before waking the first worker. If it woke early, its original token could still be current and the test would exercise a different case.

### Run the tests

```bash
python3 -m unittest -v
```

One test runs five worker threads against 30 jobs and checks that none gets two initial claims. The stall case separately checks what happens after a takeover.

## Use It

| Concern | Here | Production |
|---------|------|------------|
| Queue | SQLite table | Postgres (`SKIP LOCKED`; pgmq, Graphile Worker, Oban), Redis (BullMQ, RQ), SQS, Cloud Tasks |
| Lease | `lease_until` | SQS visibility timeout, BullMQ lock duration |
| Heartbeat | `heartbeat()` | `ChangeMessageVisibility`, Temporal activity heartbeats |
| Dead letter | `status = 'dead'` | SQS dead-letter queues, BullMQ failed jobs |
| Fencing | `lease_token` | Fencing tokens in lock services; optimistic concurrency on a version column |

## Ship It

Use `outputs/skill-agent-job-queue.md` to choose lease and heartbeat times, classify errors, set backoff and dead-letter rules, and decide how callers will see progress.

## Exercises

1. **Easy.** Make a worker stop as soon as `heartbeat()` returns `False`, instead of finishing work whose result will be refused. Measure the wasted time saved in the stall case.
2. **Medium.** Add a `requeue_dead(job_id)` admin function and a `GET /v1/jobs/dead` endpoint showing the error for each dead job.
3. **Medium.** Add per-tenant fairness: one tenant enqueues 100 jobs and another enqueues 2. Change the lease query so the second tenant's jobs don't wait behind all 100.
4. **Hard.** Combine this lesson with Lesson 2: each job is a journaled agent run, so a job taken over after a crash resumes from its journal instead of starting again. Show the refund still happens once.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Lease | "Lock with a timeout" | A worker's claim on a job until a deadline, renewable by heartbeat |
| Heartbeat | "Still alive" | A periodic lease extension, often carrying progress |
| Fencing token | "Lease version" | A value that changes on every lease, so writes from an old holder can be refused |
| Backoff with jitter | "Retry later" | Delays that grow exponentially, randomised so retries don't arrive together |
| Dead-letter queue | "DLQ" | Where jobs go when retrying won't help |
| At-least-once | "Might run twice" | Every job runs, possibly more than once; results must be fenced and effects idempotent |

## Further Reading

- [Martin Kleppmann, How to do distributed locking (fencing tokens)](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
- [AWS Architecture Blog, Exponential backoff and jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- [Amazon SQS, Visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)
- [PostgreSQL, SELECT ... FOR UPDATE SKIP LOCKED](https://www.postgresql.org/docs/current/sql-select.html#SQL-FOR-UPDATE-SHARE)
