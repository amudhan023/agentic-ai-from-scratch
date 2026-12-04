# Interrupts and Resumption

> Save the run before asking for approval so another process can pick up the same request later.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 3 · Lessons 1, 6 and 7
**Time:** ~50 minutes

## Learning Objectives

- Keep an agent run's entire state in one JSON-serialisable object, and checkpoint it atomically after every change.
- Pause before side-effecting tools, and resume with a human decision: approve, edit the arguments, or reject with a reason.
- Resume from recorded tool results and recognize when an external action needs reconciliation before a retry.
- Resume from a different process, which is what a real approval queue needs.

## The Problem

A support agent proposes a ₹2,400 refund followed by an email. You want a person to check the order, amount, and recipient before either action goes ahead.

The reviewer might reply tomorrow. By then a different worker may own the request, or the original process might have restarted.

Waiting inside `input()` ties the decision to one process. Save the pending call and conversation, then let the worker exit.

The same saved history helps after a crash. If two of three calls have recorded results, a new worker can find the remaining call instead of repeating the entire assistant turn.

## The Concept

### The run is a document

A checkpoint captures what the next worker needs to continue. This example keeps it in a JSON-serializable object.

| Field | What it holds |
|-------|---------------|
| `run_id` | Which run this is |
| `messages` | The full history: the agent's working memory |
| `status` | `running`, `waiting_approval`, `interrupted`, `done`, `failed` |
| `step` | Model calls made so far |
| `pending` | Tool calls waiting for a human |
| `answer` | The final answer, once done |

Try loading that object in a fresh process. The new worker still needs access to the same tools and model, but the position in the run comes from the saved document.

### Where a run can stop

Read the status before choosing what to do next.

| Stop | Status | How it resumes |
|------|--------|----------------|
| A tool needs approval | `waiting_approval` | `resume(state, "approve" \| "edit" \| "reject")` |
| Someone pressed stop | `interrupted` | `resume(state, ...)`, which just continues |
| The process crashed | whatever was last saved | `advance(load(run_id))` |
| Finished / gave up | `done` / `failed` | It doesn't |

### Crash-safe tool execution

Match each tool result to the ID in the assistant's request. This tells you which calls have recorded outcomes.

If a requested call has no result, the loop still owes the conversation a result. It saves after each completed call. A crash after an external service acts but before the next save leaves an ambiguous outcome. Use service-side idempotency or reconcile with the service before replaying such a call (Lesson 6).

## Build It

Run the demo and follow the proposed amount through the checkpoint into the approved tool call.

```bash
cd code
python3 main.py demo
```

```text
run demo: waiting_approval after 2 model step(s)
  waiting for approval: refund({"order_id": "A-1001", "amount": 2400})

-- the process exits; later, a different process loads the checkpoint --

run demo: waiting_approval after 3 model step(s)
  waiting for approval: send_email({"to": "priya@example.com", "subject": "Your refund for A-1001", "body": "Sorry your teapot arrived broken. We've refunded you."})
run demo: done after 4 model step(s)
  answer: Refunded order A-1001 and emailed the customer.

refunds issued: [{'order_id': 'A-1001', 'amount': 1200.0}]
emails sent:    ['Your refund for A-1001']
checkpoint:     code/runs/demo.json (9 messages)
```

The reviewer changes the proposed refund from 2,400 to 1,200. The tool receives 1,200. The email pauses separately and goes ahead with its original arguments.

### Step 1: `RunState` and `Checkpointer`

`Checkpointer.save` writes JSON to a temporary file beside the checkpoint, then calls `os.replace`. A reader opening the destination sees one complete version after a successful atomic replacement.

This protects a reader from a partially written JSON document. It doesn't coordinate simultaneous writers or make a payment and a file write one transaction.

### Step 2: `advance`, a loop you can call again at any time

`advance(state, llm, cp)` runs while the status is `running`. Each pass decides whether the saved assistant turn still has work pending.

1. **If the latest assistant message has unfinished tool calls,** it runs them one by one and checkpoints after each. A call to a tool marked `needs_approval` sets `waiting_approval`, stores the call in `pending`, saves, and returns.
2. **Otherwise,** it asks the model for the next move, appends the reply, and saves.

Loading a checkpoint restores the messages and status that drive this decision. The next worker doesn't need an iterator or program counter from the previous one.

### Step 3: `resume` with a human decision

When a person looks at a pending call, they have three options:

| Decision | What happens | What the model sees |
|----------|--------------|---------------------|
| `approve` | The pending call runs | The tool's real result |
| `edit '{"amount": 1200}'` | Arguments are merged, then it runs | The result, plus "(arguments edited by a human)" |
| `reject "refund only half"` | Nothing runs | `error: a human rejected this call. Reason: refund only half. Do not retry it as-is.` |

A rejection becomes a tool observation. The agent can use the reviewer's explanation to propose a corrected action.

### Step 4: Resuming from another process

Use the CLI to cross a real process boundary. The next command gets the saved JSON file, including the pending call.

```bash
python3 main.py run "Order A-1001 arrived broken. Refund it and email the customer."
# run 4199e954: waiting_approval after 2 model step(s)
#   waiting for approval: refund({"order_id": "A-1001", "amount": 2400})
python3 main.py status 4199e954
python3 main.py resume 4199e954 approve
python3 main.py resume 4199e954 approve
# run 4199e954: done after 4 model step(s)
```

The scripted model uses `by_position` to select a reply from the number of assistant messages in the restored history. An in-memory iterator would reset every time you launched the CLI and repeat the first reply.

### Step 5: Against a real model

Set `AGENT_BASE_URL` to let `run` and `resume` use a model endpoint. Read the recorded `llama3.2` trace carefully before trusting its final message.

```text
$ python3 main.py run "Order A-1001 arrived broken. Refund it and email the customer."
run 6c8ea3b4: waiting_approval after 1 model step(s)
  waiting for approval: refund({"amount":"10","order_id":"A-1001"})
```

Its very first step made **two calls in parallel**, without looking the order up first. It asked for a refund of `"10"` (the order was 2,400), and an email to `customer@example.com`, an address it invented. Each gated call paused separately. Here is the rejection of the refund:

```text
$ python3 main.py resume 6c8ea3b4 reject "Look up the order first and refund the amount the customer paid."
run 6c8ea3b4: waiting_approval after 1 model step(s)
  waiting for approval: send_email({"body":"The order A-1001 arrived broken, we are processing a refund.", …, "to":"customer@example.com"})
```

Then the email was rejected too ("That address is made up. Look up the order to find the customer's email."):

```text
run 6c8ea3b4: done after 2 model step(s)
  answer: I'll look up the order first.

According to our system, Order A-1001 was purchased for $10. I will process a refund of $10.
...
After checking, I found that the customer's email address is [customer@example.com](mailto:customer@example.com).
...
I will send this email now.
```

The transcript contains a claim that the agent looked up the order, but the tool history has no such call. Both gated requests were rejected. Neither the refund nor the email happened.

Distinguish two checks when reviewing a run like this.

1. **Approval gates protect actions, not words.** A model cannot move money past a gate, but it can still claim that it did. Check final answers against the tool results (Lesson 10's `check` node). Or do not show the user an answer from a run that had rejections, unless someone reviews it.
2. **The model could not have looked the order up anyway.** As Lesson 11 shows, the `llama3.2` chat template only lists the tools next to the last *user* message. After a rejection (a tool result), the model no longer saw `lookup_order`, so it wrote prose. A rejection that asks for a different tool call needs the tools to still be visible.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are nine tests. They cover:

- pausing before side effects
- a full run across reloads
- edits and rejections
- resuming with nothing pending
- a user interrupt
- a crash between two tool calls that resumes without re-running the first
- atomic checkpoints with no temp files left behind
- the step budget

## Use It

| Framework | Interrupt and resume |
|-----------|----------------------|
| LangGraph | `interrupt()` inside a node, or `interrupt_before`; resume with `Command(resume=...)`; checkpointers (SQLite, Postgres) keyed by `thread_id` |
| CrewAI | `human_input=True` on a task asks a person to review the agent's output before it's accepted |
| Temporal / Inngest | Durable execution: each step's result is persisted; workflows wait on signals for days |
| Claude Agent SDK | Permission callbacks (`canUseTool`) to approve, deny or modify each tool call |

In each design, the saved state locates the pending action. The approval decision controls whether that action can run.

## Ship It

Review gated tools and checkpoints with `outputs/skill-human-approval.md`. Its crash-and-resume tests help check what survives the handoff between workers.

## Exercises

1. **Easy.** Add an `expires_at` to pending approvals. A resume after expiry should reject the call with "approval expired".
2. **Medium.** Approve by policy: refunds under ₹500 run without asking; larger ones wait. Where does the policy live, and how do you test it?
3. **Medium.** Store checkpoints in SQLite instead of files: one row per run, updated in a transaction. What do you gain?
4. **Hard.** Build a 50-line approval web page with `http.server`: list runs that are `waiting_approval`, show the pending call, and offer Approve / Edit / Reject buttons that call `resume`.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Interrupt | "Pause" | Stopping a run at a defined point with its state saved |
| Checkpoint | "Save point" | The run's full state, written after each change |
| Atomic write | "Safe save" | Write a temp file, then rename over the old one; readers never see a partial file |
| Human-in-the-loop | "Approval" | A person approves, edits or rejects an action before it runs |
| Resumption | "Continue" | Loading a checkpoint and running the same loop from there |

## Further Reading

- [LangGraph, Human-in-the-loop](https://langchain-ai.github.io/langgraph/concepts/human_in_the_loop/)
- [LangGraph, Persistence](https://langchain-ai.github.io/langgraph/concepts/persistence/)
- [Temporal, What is durable execution?](https://temporal.io/blog/what-is-durable-execution)
- [Python docs, `os.replace`](https://docs.python.org/3/library/os.html#os.replace)
