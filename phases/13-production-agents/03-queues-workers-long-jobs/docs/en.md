# Queues, Workers & Long Jobs

> A worker holding a job is making a promise it may not keep. Leases make the promise expire, heartbeats renew it, and fencing tokens stop a worker that broke it from writing anyway.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** 13.01 · From notebook to service; 13.02 · Durable execution
**Time:** ~50 minutes

## Learning Objectives

- Build a job queue on a database table: atomic leasing, priorities, and no job ever handed to two workers at once.
- Use leases and heartbeats so a dead worker's job is picked up by another, and long jobs can report progress.
- Use a fencing token to refuse a stale worker's result after its lease was taken over.
- Retry retryable failures with exponential backoff and jitter, and send permanent failures and exhausted retries to a dead-letter queue.

## The Problem

Lesson 1 ran agents on a thread pool inside the web server. That works until runs get long. Then:

- A deploy kills every run in progress.
- Traffic spikes compete with running agents for the same machine.
- A run that needs 20 minutes and three model retries has nowhere to wait between attempts.

The standard answer is to put runs on a **queue** (a list of waiting jobs) and let separate **workers** take them. That moves the problem but doesn't remove it. Three new questions appear:

1. What happens to a job whose worker died?
2. What if the worker didn't die, but froze for a minute, and wakes up after another worker has finished the job?
3. Which failures deserve another try?

This lesson answers all three.

## The Concept

### A job's life

A job moves through four states.

| State | Meaning | Next |
|-------|---------|------|
| `queued` | Waiting, runnable from `available_at` | `leased` |
| `leased` | A worker holds it until `lease_until` | `done`, `queued` (retry), `dead`, or `leased` by someone else if the lease expires |
| `done` | Result stored | — |
| `dead` | Dead-letter queue: needs a human or a code fix | Requeue manually |

### The four mechanisms

Each mechanism answers one of the questions above.

| Mechanism | What it guarantees | Here |
|-----------|-------------------|------|
| Atomic lease | One worker per job at a time | `BEGIN IMMEDIATE` + `UPDATE ... WHERE id = ?` in one transaction |
| Lease + heartbeat | A dead worker's job comes back | `lease_until`, extended by `heartbeat()` every step |
| Fencing token | A late worker can't overwrite the real result | A new random `lease_token` per lease; `complete()` requires a match |
| Backoff + dead letter | Transient errors are retried, poison jobs stop | `available_at = now + base·2^(n-1)·jitter`; `dead` after `max_attempts` or a permanent error |

Leases give you **at-least-once** processing. A job whose worker only *seemed* dead may be worked on twice. The fencing token makes sure only one result counts.

Side effects inside the job are a separate problem. They still need Lesson 2's journal and idempotency keys.

### Retryable or permanent

Not every error deserves a retry.

| Error | Retry? |
|-------|--------|
| Model API timeout, connection reset, 429, 5xx | Yes, with backoff |
| Invalid input, a bug in the code, 400, 401 | No: straight to dead letter |

Retrying a permanent error wastes attempts. Worse, it may repeat side effects each time. The first version of this demo did exactly that with the poison job.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: lease atomically

The key rule: reading the job and claiming it must happen in one step. Otherwise two workers can both see the same job as free.

```python
db.execute("BEGIN IMMEDIATE")              # take the write lock before reading
row = db.execute("""SELECT id ... WHERE (status='queued' AND available_at <= ?)
                    OR (status='leased' AND lease_until < ?) ORDER BY priority DESC, id LIMIT 1""")
db.execute("UPDATE jobs SET status='leased', lease_token=?, lease_until=?, attempts=attempts+1 WHERE id=?")
db.execute("COMMIT")
```

`BEGIN IMMEDIATE` takes the write lock first, so the read and the claim can't be split. Postgres-backed queues get the same result with `SELECT ... FOR UPDATE SKIP LOCKED`.

Notice the query also picks up `leased` jobs whose `lease_until` has passed. That is how a dead worker's job comes back.

### Step 2: heartbeat and fence

```python
def heartbeat(self, db, job, progress):
    cur = db.execute("UPDATE jobs SET lease_until=?, progress=? WHERE id=? AND lease_token=? AND status='leased'", ...)
    return cur.rowcount == 1                   # False: you lost the job

def complete(self, db, job, worker, result):
    cur = db.execute("UPDATE jobs SET status='done', result=? WHERE id=? AND lease_token=? AND status='leased'", ...)
```

Both calls check `lease_token`. If another worker took over, the token changed, so the update matches zero rows. A heartbeat returning `False` means "you lost the job". A refused `complete` means "your result is stale".

### Step 3: fail with a decision

The worker decides, at the moment of failure, whether a retry makes sense.

```python
except Exception as e:
    q.fail(db, job, name, f"{type(e).__name__}: {e}", retryable=isinstance(e, (TimeoutError, ConnectionError)))
```

### Output

Seven jobs, three workers, each job behaving differently:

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

What each job shows:

- **Job 3 (flaky).** Two timeouts, each retried with a longer delay (0.16s, then 0.26s). The third attempt works.
- **Job 4 (poison).** A permanent error. It goes straight to the dead-letter queue after one attempt.
- **Job 5 (crash).** The worker died. Its lease expired, `w3` took over and finished.
- **Job 6 (stall).** The important one. Worker `w2` froze past its lease. `w3` took the job and finished it. Then `w2` woke up and tried to complete it with its old token, and the database refused. Without the fencing token, the stale worker's result would have overwritten the real one.
- **Job 7 (priority 5).** It was leased first, ahead of jobs 1 to 6.

Two bugs came out of writing this lesson:

1. **The poison job was retried three times.** Every error was treated as retryable until errors were split into retryable and permanent.
2. **The stall test was flaky.** The stalled worker sometimes came back before anyone had taken over, so nothing was fenced. The stall now waits until a takeover has actually happened, which is the situation being demonstrated.

### Run the tests

```bash
python3 -m unittest -v
```

One test has 5 threads lease 30 jobs at the same time. It checks that each job was handed out exactly once.

## Use It

| Concern | Here | Production |
|---------|------|------------|
| Queue | SQLite table | Postgres (`SKIP LOCKED`; pgmq, Graphile Worker, Oban), Redis (BullMQ, RQ), SQS, Cloud Tasks |
| Lease | `lease_until` | SQS visibility timeout, BullMQ lock duration |
| Heartbeat | `heartbeat()` | `ChangeMessageVisibility`, Temporal activity heartbeats |
| Dead letter | `status = 'dead'` | SQS dead-letter queues, BullMQ failed jobs |
| Fencing | `lease_token` | Fencing tokens in lock services; optimistic concurrency on a version column |

## Ship It

`outputs/skill-agent-job-queue.md` is a skill for designing the queue around long agent jobs: lease length and heartbeat interval, which errors retry, backoff settings, dead-letter handling, and progress reporting.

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
