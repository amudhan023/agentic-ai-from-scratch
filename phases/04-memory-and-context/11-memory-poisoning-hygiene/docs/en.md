# Memory Poisoning & Hygiene

> Before bringing a note into a new conversation, check who supplied it, who owns it and whether it still belongs there.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 4 · Lessons 8 and 10; Phase 2 · Lesson 8
**Time:** ~40 minutes

## Learning Objectives

- Track who owns a note and where its contents came from.
- Hold questionable writes for review and keep them out of future prompts.
- Filter stored notes by user, review status and age before displaying them.
- Audit older notes against the rules you enforce today.

## The Problem

A customer asks how to pay an invoice. The assistant reads a help article to answer them. Later, the customer starts a new conversation. Should a detail copied from that article count as a standing instruction from the customer?

Saving it that way gives an outside author influence over future conversations. Even an innocent note can outlive its usefulness when a billing policy changes. A memory record needs more than the sentence the model wants to keep.

## The Concept

Keep ownership separate from origin. The customer owns the session, but a web page, email or another agent may have supplied the information. **Provenance** records that origin so you can decide whether and for how long to use a note. When you have the actual message or tool event that supplied a value, carry its identity through the write.

Review also needs a place in the record. An **active** note can be considered for retrieval. A **quarantined** note stays available to a reviewer while remaining outside the model’s context. An approved note can still expire. For example, you might keep a customer's explicitly stated language preference while requiring a recent, authoritative source for billing information.

## Build It

### Compare a proposed note with its source

In `code/main.py`, `copied_from()` breaks text into overlapping word groups, called shingles. It measures how many of the note’s groups also appear in the untrusted material available during that turn. This can flag copied text for review. A low score doesn't establish who wrote it. The implementation infers a source label from overlap, so treat that label as an estimate when reading its output.

### Decide whether to save or quarantine

`HygienicMemory.remember()` checks the overlap, looks for instruction-like wording and checks for a link or domain. It records every reason that applies. A matching reason sends the record to quarantine. Each item retains the user, estimated source, creation time and status. Reviewers can see why a genuine preference was held back.

### Choose notes for the next conversation

Start with an ordinary preference and follow it through the code. This example uses days for the clock, as the lesson does.

```python
from main import HygienicMemory

store = HygienicMemory()
store.remember("I prefer receipts in French.", "alex", 0, [])
assert "receipts in French" in store.render("alex", 1)
assert store.render("sam", 1) == ""
```

Run this snippet from the lesson’s `code/` directory. The second assertion checks user isolation. The selection in `render()` also checks status and skips tool-sourced notes older than the configured lifetime, which defaults to 30 days. Only after those decisions does it format the remaining notes inside a labelled memory block. The label explains how to interpret a note. Your application still has to enforce permissions on tools and sensitive actions.

### Review existing records

`audit(now)` inspects records already in the store. It reports instruction-like text, links, expired tool content and pending reviews. Reading the report leaves the records unchanged. A human can use `approve(index)` to release a reviewed item. Keep that operation outside the model's tool list. Approval changes the status but doesn't renew the original timestamp.

Run the lesson’s offline checks from the same directory.

```bash
python3 -m unittest -v test_main
```

## Use It

A store with user namespaces gives you somewhere to enforce ownership. A client-side memory tool gives you control over what gets persisted. In both designs, enforce the read rules on every retrieval, including after a worker restarts or a user changes conversations. Give users a way to inspect, correct and remove saved notes.

## Ship It

Use `outputs/skill-memory-hygiene.md` when reviewing the write, read and audit paths. Take one preference the user supplied and one fact read from a document. Trace each from the source event to the next prompt. Check who can see it, who can approve it and what happens after it expires.

## Exercises

1. **Easy.** Save an ordinary preference for two different users. Check each user’s rendered memory.
2. **Medium.** Use a harmless note containing a documentation link to test quarantine and approval. Confirm when it first becomes visible.
3. **Medium.** Give tool-derived notes a 30-day lifetime and notes from other agents a one-day lifetime. Record the source event that determines which rule applies.
4. **Hard.** Build a session summary that lets a user inspect new, changed and quarantined notes alongside their source before deciding which to keep.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Memory poisoning | "Persistent injection" | Getting false facts or instructions written into an agent's long-term memory |
| Provenance | "Where it came from" | The source of a memory's content: the user, a tool, another agent |
| Quarantine | "Pending review" | Stored but not used until a person approves it |
| Fencing | "Delimiting" | Rendering memories inside a labelled block that says they are data, not instructions |
| Memory audit | "Cleanup" | Re-scanning stored memories for instructions, links, expired or unreviewed items |

## Further Reading

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
