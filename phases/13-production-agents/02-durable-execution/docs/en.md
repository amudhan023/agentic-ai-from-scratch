# Durable Execution

> Save each completed step so a restarted agent can resume, and give repeatable payment requests a stable key to prevent duplicate refunds.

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

Your agent refunds an order, then emails the customer. The container stops halfway through. The platform can start a replacement process, but how does that process know whether the money already moved?

Consider what happens if the replacement starts from the original request with no saved history.

1. It looks up the order again.
2. Its conversation contains no tool result for the earlier payment.
3. The model asks for a refund, and the payment tool can issue it a second time.

A longer run spends more time waiting on external services and has more places where it can be interrupted. Even a routine deploy can restart the process.

Reading an order twice is usually harmless. Sending 40 EUR twice is a different outcome. Plan recovery at the step that changes the outside world.

## The Concept

### The journal

Keep a *journal*, a persistent record of step results. Before calling a function, look up that step in the run's journal. When a matching result already exists, return it to the caller.

| Step | Recorded | On replay |
|------|----------|-----------|
| Model call | The decision (tool + args, or answer) | Returned from the journal: no new model call, and the same decision as last time |
| Tool call | The result | Returned from the journal: the tool isn't called |

Journal the model decision too. If you call the model again after a restart, it can choose a different tool or amount, even when the earlier tool results were saved.

Replay the recorded part of the run first. The first step without a saved result is where live execution resumes.

### The gap

A payment service and a local journal can each succeed at a different moment. Consider a crash between these lines.

```text
fn(...)            <- the payment API has charged
   ... crash here ...
journal.write(...) <- never happens
```

The customer already has the money. The empty journal entry tells the replacement worker only that it lacks a recorded result. It can't tell whether the payment service received the request.

Look at what each of these mechanisms can recover.

| Protection | Covers |
|------------|--------|
| Journal | Every completed, recorded step |
| Idempotency key = `run_id:step_number`, passed to the external API | The gap: the API sees the same key again and returns the first result |

The example payment API recognizes duplicate keys. The email service ignores them. After a crash in that gap the worker may send the email again. That's *at-least-once* delivery, and it matters when choosing a provider for an irreversible action.

### Determinism

On replay, check the requested step name and recorded inputs at position *n* before using the old result.

If the workflow changed after the crash, the old result may belong to a different operation. The journal raises `NonDeterminism` when its recorded checks differ. This demo represents model inputs with the message count, so it won't catch every possible prompt edit. Workflow engines such as Temporal also require replay-compatible workflow changes.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: `Journal.step`

`Journal.step` advances the sequence number and looks for a saved row. A matching row supplies the result immediately. Otherwise the wrapper calls the function and writes its result.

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

The run ID and step number form the idempotency key. Even if two different worker processes execute step four, the payment service sees the same identifier for that refund.

### Step 2: wrap the loop's two kinds of call

```python
decision = journal.step("model", lambda key: model(messages), {"n": len(messages)})
...
out = journal.step(decision["tool"], lambda key: tool(**args, key=key), args)
```

Both the model decision and the selected tool go through the wrapper. The loop can build its messages from returned results in exactly the same way during replay and during a new run.

### Step 3: crash for real

`crash_point(label)` calls `os._exit(137)` when its label matches `CRASH_AT`. The worker stops without running cleanup. That exposes a failure an ordinary caught exception could hide.

Each attempt starts a fresh Python process. They share a SQLite file containing the journal and the simulated payment and email records. After a restart you can count what happened outside the worker's memory.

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

Compare the side-effect counts for the same task at four different crash points.

1. **Naive.** Two refunds, and 6 model calls for a task that needs 4. The restart did everything again.
2. **Durable, crash after the journal write.** One refund, one email, and 4 model calls in total across both processes. The restart did not call the model again for steps it had already done.
3. **Durable, crash in the gap.** The refund step ran again. But it used the same key (`run-991:4`), so the payment API returned the first refund. Still one refund.
4. **Durable, gap after the email.** Two emails. The email API ignores keys, so the journal can't help in the gap. This is at-least-once delivery, made visible.

The naive path includes its own crash point. Without that, the unjournaled example would finish normally and the comparison wouldn't test recovery at all.

### Run the tests

```bash
python3 -m unittest -v
```

The last test launches all four cases in subprocesses, so a clean result doesn't depend on an old worker retaining state in memory.

## Use It

| Concern | Here | Production |
|---------|------|------------|
| Journal | SQLite table, `(run_id, seq)` | Temporal event history, DBOS, Restate, AWS Step Functions, Inngest |
| Determinism check | Name + input hash per position | Temporal's non-determinism errors on replay |
| Side effects | Idempotency key `run:seq` | Stripe-style `Idempotency-Key`, outbox pattern |
| Agent frameworks | Wrap model and tool calls | LangGraph checkpointers, OpenAI Agents SDK with Temporal, Pydantic AI durable execution |

When choosing a workflow engine, follow a model call across a restart. Find out whether it returns the saved decision or calls the model again. A different decision can change which tool the agent calls next.

## Ship It

Use `outputs/skill-durable-agent-review.md` to walk through each side-effecting tool. Check a crash before the call, during it and after it returns. Mark the steps where a retry can still repeat the effect.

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
