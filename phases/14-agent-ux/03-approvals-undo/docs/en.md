# Approvals & Undo

> Ask before what can't be taken back. Make everything else easy to take back. And be honest about which is which.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 2 · Human approval gates; Phase 12 · Human-in-the-loop design; 14.02 · Showing the work: step views
**Time:** ~40 minutes

## Learning Objectives

- Classify every agent action by how it can be undone: reversible, compensable or irreversible.
- Design approval cards that show the exact effect (a diff, an amount and recipient, the message text) and what undo will be possible.
- Implement undo: checkpoints for files, compensating actions for payments, and an honest "can't undo" for messages.
- Detect undo conflicts, so restoring the agent's "before" doesn't destroy a person's later work.

## The Problem

Phase 12 showed that people approve whatever they're asked to approve, once they're asked often enough. So you ask less. You ask only for actions that matter.

That creates a new duty. The actions you *don't* ask about must be safe to get wrong. In practice, that means they must be undoable.

But undo is not one thing. Look at three actions:

- **A file edit can be put back exactly.**
- **A refund can't be "un-happened".** It can be reversed with a new transaction, for a while.
- **An email that has gone can't be recalled at all.**

A UI with one "Undo" button for all three is lying about two of them.

## The Concept

### Undo classes

Sort every action into one of three classes. The class tells you what undo looks like and whether to ask first.

| Class | Example | Undo | Approval |
|-------|---------|------|----------|
| Reversible | Edit a file in a workspace | Restore a checkpoint taken before the edit | Not needed; shown in the step view, undoable |
| Compensable | Refund, create a ticket, schedule a meeting | A compensating action (reverse the refund, close the ticket), usually within a window | Ask when the amount or audience matters |
| Irreversible | Send an email or message, delete remote data, publish | None; at best a correction | Always ask first |

The approval rule follows from the undo class: the less undoable an action, the more it needs a person *before* it happens.

### A good approval card

The card is the last thing a person sees before the action runs. It should answer four questions.

| Shows | Example |
|-------|---------|
| The action and its exact effect | `refund 40.00 EUR to the card used for order 991` |
| Who or what is affected | `to: ana@example.com` |
| The risk, in words | `leaves the company; can't be recalled` |
| What undo will be possible | `CANNOT be undone once done` |

Show the real arguments, not the model's description of them. Phase 12 showed what goes wrong when a card summarises instead.

### Undo with conflicts

Undo restores the state from *before the agent's change*. That is risky if someone has edited the file since.

Say the agent edits `notes.md`, then a person adds a line by hand. If undo restores the agent's "before", the person's line is gone.

So undo works like this:

1. At edit time, record a hash of the agent's version.
2. At undo time, compare the file's current hash with it.
3. If they differ, refuse to restore and show what changed since.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: checkpoint, then edit

Why: a reversible action needs its "before" saved first. The undo function also guards against conflicts.

```python
before = p.read_text()
p.write_text(after)

def undo():
    if sha(p.read_text()) != after_hash:
        return "CONFLICT: ... not restored. Their changes since:\n" + diff(after, current)
    p.write_text(before)
```

### Step 2: compensate

Why: a refund can't be deleted from history. So undo adds a *new* record that cancels it.

```python
self.w.refunds.append({"id": rid, "order": order, "amount": amount})

def undo():
    self.w.refunds.append({"order": order, "amount": -amount, "reverses": rid})   # a new record, never a deletion
```

A reversal is a new ledger entry. The history still shows both the refund and its reversal, as an audit log (Phase 12) should.

### Step 3: undo the run, newest first

Why: later actions can depend on earlier ones, so you unwind in reverse order, like an editor's undo stack.

- Each log entry carries its own undo function, or `None`.
- `undo_all` walks the log backwards.
- It skips entries already undone.
- For compensable entries, it checks the reversal window.

### Output

First the approval cards. Edits needed none, because they're undoable.

```text
approval cards the person saw (edits didn't need one: they're undoable):

  ┌ refund · risk: money moves
  │ refund 40.00 EUR to the card used for order 991
  └ undo: can be reversed for 30 days (a reversal is recorded)   -> approved

  ┌ send_email · risk: leaves the company; can't be recalled
  │ to: ana@example.com
  │ Your refund of 40.00 EUR for order 991 is on its way.
  └ undo: CANNOT be undone once done   -> approved
```

Then a person edits `notes.md` by hand, and clicks "undo this run".

```text
meanwhile, a person edits notes.md by hand after the agent did

the person clicks 'undo this run':

  #4 emailed ana@example.com: can't be undone (already delivered). Offer: send a correction.
  #3 refunded 40.00 EUR for 991: recorded reversal of refund #1 (-40.00 EUR)
  #2 edited notes.md: CONFLICT: notes.md changed after the agent's edit; not restored. Their changes since:
        --- a/notes.md
        +++ b/notes.md
        @@ -2,0 +3 @@
        +checked by Sam
  #1 edited pricing.py: restored pricing.py

after undo: pricing.py FREE_ABOVE line = 'FREE_ABOVE = 50'; refund ledger = [40.0, -40.0]; emails sent = 1
```

How to read it:

1. **The order is newest first:** #4, #3, #2, #1.
2. **#4, the email:** can't be undone. The best the system can do is offer a correction.
3. **#3, the refund:** a reversal was recorded. The ledger now holds both `40.0` and `-40.0`.
4. **#2, the edit:** refused. The person's line "checked by Sam" would have been lost, so the system shows it as a diff instead.
5. **#1, the edit:** restored cleanly. `FREE_ABOVE` is back to 50.

Each line is a different kind of honest: restored, reversed (with both entries kept), refused because of someone else's work, and impossible.

One bug is worth knowing about. The first draft of the conflict message promised "shown as a diff" without showing one. It now shows the diff.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Concern | Here | Elsewhere |
|---------|------|-----------|
| File checkpoints | Old content in memory | Git commits or stashes per step; coding agents that offer checkpoint and rewind |
| Compensation | A reversal function per action | The saga pattern: every step registers its compensating step |
| Approval UI | Text cards | Interrupts in LangGraph and the Agents SDKs, surfaced as UI cards (14.01's event stream) |
| Undo window | `reversal_window_s` | Payment providers' refund windows; "undo send" delays in email clients |

**A short delay turns some irreversible actions into reversible ones.** Queue the email for 30 seconds before sending, and show "Undo" during that time. Exercise 2 builds it.

## Ship It

`outputs/skill-approvals-and-undo.md` is a skill for classifying an agent's actions by undo class, deciding which need approval, designing the cards, and specifying undo, including conflicts and windows.

## Exercises

1. **Easy.** Add `delete_file` as a reversible action: move the file to a trash folder, and have undo move it back.
2. **Medium.** Add a send delay: emails wait 30 seconds in an outbox, and undo during that time cancels them. What should the approval card say now?
3. **Medium.** Let a person approve "this kind of action for this run" once: refunds under 20 EUR for the rest of the run, for example. Log every action approved this way.
4. **Hard.** Make undo per step instead of per run, with dependencies. Undoing the refund should warn that the email (which mentions the refund) is now wrong, and offer a correction.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Reversible action | "Undoable" | Its effect can be removed exactly, from a checkpoint |
| Compensating action | "Reversal" | A new action that cancels the effect of an earlier one, which stays in the history |
| Irreversible action | "Point of no return" | Its effect can't be removed: messages, deletions, publications |
| Approval card | "Confirmation dialog" | What a person sees before an action: the exact effect, the risk, and the undo |
| Undo conflict | "Someone else changed it" | The state has moved on since the agent's action, so restoring would lose work |

## Further Reading

- [Garcia-Molina & Salem, Sagas (1987)](https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf)
- [microservices.io, Saga pattern](https://microservices.io/patterns/data/saga.html)
- [Nielsen Norman Group, Confirmation dialogs can prevent user errors (if not overused)](https://www.nngroup.com/articles/confirmation-dialog/)
- [LangGraph, Human-in-the-loop](https://langchain-ai.github.io/langgraph/concepts/human_in_the_loop/)
