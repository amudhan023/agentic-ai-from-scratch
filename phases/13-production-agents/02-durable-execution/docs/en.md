# Durable Execution

> A process can die between any two lines. Write the agent so that dying is boring: the next process picks up the journal and carries on, and nothing in the world happens twice.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** 13.01 · From notebook to service; Phase 3 · The agent loop in 120 lines
**Time:** ~55 minutes

## Learning Objectives

- Record every model call and tool call as a step in a journal, and replay completed steps instead of running them again.
- Explain the gap between "the side effect happened" and "the journal recorded it", and close it with idempotency keys derived from the step.
- Detect non-determinism: on replay, the code must ask for the same steps in the same order.
- Crash real worker processes at chosen points and show what each design does to refunds, emails and model calls.

## The Problem

Picture an agent that refunds an order and then emails the customer. Halfway through, the container is evicted. Maybe the deploy from Lesson 1 ran past its grace period. Maybe the machine ran out of memory.

The orchestrator restarts the job from the beginning. Now:

1. The agent looks up the order.
2. It sees the order still needs a refund. (Either it doesn't check, or the model decides differently this time.)
3. It refunds again.

Long agent runs make this likely, not rare. They take minutes. They call many slow external APIs. They run on infrastructure that restarts things on purpose.

Retrying the whole run is only safe if every step is safe to repeat. "Refund 40 EUR" is not.

## The Concept

### The journal

The idea is simple: write down each step's result as you go. After a restart, don't redo what is already written down. Read it back.

| Step | Recorded | On replay |
|------|----------|-----------|
| Model call | The decision (tool + args, or answer) | Returned from the journal: no new model call, and the same decision as last time |
| Tool call | The result | Returned from the journal: the tool isn't called |

Recording the model's decisions matters as much as recording tool results. A fresh model call after a restart can choose differently. Then the journal no longer matches the path the code takes.

So replay means this: return recorded answers until the journal runs out, then continue live.

### The gap

The journal has one weak spot. Look at the order of events:

```text
fn(...)            <- the payment API has charged
   ... crash here ...
journal.write(...) <- never happens
```

The side effect happened, but the journal never heard about it. After a restart the journal doesn't have the step, so it runs again.

Two protections cover this, and each one covers a different case.

| Protection | Covers |
|------------|--------|
| Journal | Every completed, recorded step |
| Idempotency key = `run_id:step_number`, passed to the external API | The gap: the API sees the same key again and returns the first result |

If the external API doesn't accept a key (the email API in this lesson doesn't), you only get **at-least-once** delivery for that step. The demo shows exactly that. It is also why you should prefer APIs that accept idempotency keys for anything that matters.

### Determinism

On replay, the step at position *n* must have the same name and the same inputs as when it was recorded.

Suppose someone changes the code between the crash and the restart. Now the journal and the code disagree. Continuing would mix two different programs. So the journal raises `NonDeterminism` and stops. Temporal and other workflow engines enforce the same rule.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: `Journal.step`

Every call goes through one function. It either replays from the journal or runs live and records the result.

```python
def step(self, name, fn, inputs):
    self.seq += 1
    row = db.execute("SELECT name, input_hash, output FROM journal WHERE run_id=? AND seq=?", ...)
    if row:
        if (row.name, row.input_hash) != (name, hash(inputs)):
            raise NonDeterminism(...)
        return json.loads(row.output)              # replay
    key = f"{self.run_id}:{self.seq}"              # same key on every retry of this step
    out = fn(key)
    db.execute("INSERT INTO journal ...", ...)     # then commit
    return out
```

Notice the key. It is built from the run id and the step number, so a retry of the same step always sends the same key.

### Step 2: wrap the loop's two kinds of call

```python
decision = journal.step("model", lambda key: model(messages), {"n": len(messages)})
...
out = journal.step(decision["tool"], lambda key: tool(**args, key=key), args)
```

The agent loop is the same loop as before. Only the two kinds of call are wrapped.

### Step 3: crash for real

To test crash safety, you have to actually crash. `crash_point(label)` calls `os._exit(137)` when the `CRASH_AT` variable matches. That is no exception and no `finally`, just like a `SIGKILL`.

Each attempt runs as a separate Python process. They all share one SQLite file. That file holds the journal and also the stand-ins for the payment and email systems, so the demo can count what really happened "in the world".

### Output

```text
NAIVE: crash right after the refund, then rerun from the start
  attempt 1 (crash at after:refund):
    !! process killed at after:refund
  attempt 2 (the platform restarts the job):
    finished: Refunded 40 EUR for order 991 and emailed the customer.
  in the world: {'refunds': 2, 'emails': 1, 'model_calls': 6}

DURABLE: crash after the refund was journaled
  attempt 1 (crash at journaled:refund):
    !! process killed at journaled:refund
  attempt 2 (the platform restarts the job):
    finished: Refunded 40 EUR for order 991 and emailed the customer. (replayed 4 steps, executed 3)
  in the world: {'refunds': 1, 'emails': 1, 'model_calls': 4}

DURABLE: crash in the gap (refund done, journal not written yet)
  attempt 1 (crash at after:refund):
    !! process killed at after:refund
  attempt 2 (the platform restarts the job):
    finished: Refunded 40 EUR for order 991 and emailed the customer. (replayed 3 steps, executed 4)
  in the world: {'refunds': 1, 'emails': 1, 'model_calls': 4}

DURABLE: crash in the gap after the email (email API has no idempotency keys)
  attempt 1 (crash at after:email):
    !! process killed at after:email
  attempt 2 (the platform restarts the job):
    finished: Refunded 40 EUR for order 991 and emailed the customer. (replayed 5 steps, executed 2)
  in the world: {'refunds': 1, 'emails': 2, 'model_calls': 4}
```

Read the four scenarios in order:

1. **Naive.** Two refunds, and 6 model calls for a task that needs 4. The restart did everything again.
2. **Durable, crash after the journal write.** One refund, one email, and 4 model calls in total across both processes. The restart did not call the model again for steps it had already done.
3. **Durable, crash in the gap.** The refund step ran again. But it used the same key (`run-991:4`), so the payment API returned the first refund. Still one refund.
4. **Durable, gap after the email.** Two emails. The email API ignores keys, so the journal can't help in the gap. This is at-least-once delivery, made visible.

One honest note about how the demo was fixed. The first version of the naive scenario showed no crash at all, because the crash point was only called inside the journal. The demo now calls it in both paths.

### Run the tests

```bash
python3 -m unittest -v
```

The last test runs all four scenarios as real subprocesses.

## Use It

| Concern | Here | Production |
|---------|------|------------|
| Journal | SQLite table, `(run_id, seq)` | Temporal event history, DBOS, Restate, AWS Step Functions, Inngest |
| Determinism check | Name + input hash per position | Temporal's non-determinism errors on replay |
| Side effects | Idempotency key `run:seq` | Stripe-style `Idempotency-Key`, outbox pattern |
| Agent frameworks | Wrap model and tool calls | LangGraph checkpointers, OpenAI Agents SDK with Temporal, Pydantic AI durable execution |

One check before you rely on a framework: find out how it records model calls. If it records only tool results, a restart calls the model again, and the model may take a different path.

## Ship It

`outputs/skill-durable-agent-review.md` is a skill for reviewing an agent for crash safety. For every side-effecting tool it asks what happens if the process dies before, during and after the call, and it lists which steps are at-least-once.

## Exercises

1. **Easy.** Add a `journal show run-991` command that prints each step's name, a short output, and whether it was replayed or executed in the last attempt.
2. **Medium.** Make the email step exactly-once with the **outbox pattern**: the step writes "email pending" to the database in the same transaction as the journal entry, and a separate sender delivers outbox rows and marks them sent.
3. **Medium.** Change the scripted model between attempt 1 and attempt 2 so that it asks for a different refund amount. Confirm that `NonDeterminism` stops the run, and write down how you would migrate an in-flight run to new code.
4. **Hard.** Add a timer step, `journal.sleep("wait-for-approval", hours=24)`, that records a wake-up time instead of sleeping, and a scheduler that resumes runs whose time has come. That's how durable agents wait for humans.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Durable execution | "Resumable runs" | Running code so that a restart continues from recorded progress instead of starting again |
| Journal | "Event history" | The ordered record of each step's result for a run |
| Replay | "Resume" | Re-running the code with recorded results returned instead of re-executed |
| Idempotency key | "Dedup key" | An identifier an external API uses to recognise a repeat of the same request |
| At-least-once | "Might duplicate" | A step that may run more than once after a crash |
| Non-determinism | "The code changed" | Replayed code asking for different steps than the journal recorded |

## Further Reading

- [Temporal, Workflow execution and determinism](https://docs.temporal.io/workflows)
- [DBOS, Durable execution](https://docs.dbos.dev/)
- [LangGraph, Persistence and checkpointers](https://langchain-ai.github.io/langgraph/concepts/persistence/)
- [Stripe, Designing robust and predictable APIs with idempotency](https://stripe.com/blog/idempotency)
- [microservices.io, Transactional outbox pattern](https://microservices.io/patterns/data/transactional-outbox.html)
