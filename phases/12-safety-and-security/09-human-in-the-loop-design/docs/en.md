# Human-in-the-Loop Design

> Ask for review when someone's judgment matters, and check that the action still matches what they approved.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 2 · Human approval gates; Phase 3 · Interrupts and resumption
**Time:** ~40 minutes

## Learning Objectives

- Explain how the number and timing of approval requests can affect a reviewer's attention.
- Compare three approval policies using the same actions and the same assumptions about attention.
- Save a pending action with the state needed to resume the run after a restart.
- Check the deadline, decision, and current facts before carrying out an approved action.

## The Problem

A reviewer approves a €1,200 supplier payment on Friday. When a worker picks it up on Monday, the bank account on the invoice has changed. The amount is still €1,200. Does Friday's approval cover Monday's payment?

A review process has two jobs. First, get the right questions in front of a person while they have the attention to check them. Then preserve exactly what that person agreed to.

- If every read, edit, and test needs a click, the request to review a new bank account lands in a long queue of routine decisions.
- If the request lives only in a worker's memory, a restart loses it. Saving only “approved” creates a different problem. A later worker can't tell whether the approval referred to the old account or the new one.

Phase 2 covered which actions need approval and what the reviewer should see. Here you'll choose when to interrupt the reviewer and how to carry the decision into the next process.

## The Concept

### Ask where the human adds information

Put a concrete decision on the card. For a payment to a new account, a reviewer can check the supplier's details independently. For a syntax error, a test can provide the answer directly.

| Question | If yes, a human helps | If no, a human adds delay |
|----------|-----------------------|---------------------------|
| Is it irreversible? | Money, external messages, publishing, deleting data | Edits under version control, reads |
| Does the human know something the agent can't check? | "Is this the supplier's real IBAN?" | "Is this Python valid?" (run the tests) |
| Is it outside what was agreed? | A file or action not in the plan | The 30th step of an approved plan |

### Three policies

| Policy | Asks for | Strength | Weakness |
|--------|----------|----------|----------|
| Ask everything | Every action | Nothing goes unseen | Fatigue: late prompts are rubber-stamped |
| Ask by risk tier | High risk, and medium if irreversible | Few prompts | A "medium, reversible" harmful action is never shown |
| Plan + exceptions | One plan review, then high-risk irreversible actions and anything off-plan | Few prompts, each one meaningful | Needs an agent that plans and code that checks deviations |

### A model of attention

The simulation treats attention as the probability of noticing a harmful action *when the reviewer sees it*. It starts at 0.95 on the first prompt and falls by 0.025 with each additional prompt, stopping at 0.30.

These numbers are inputs to the experiment. Ancker and colleagues studied repeated clinical alerts, but the curve here isn't fitted to their data or to your team. Change it and rerun the same actions to see how much your conclusion depends on it.

### Durable approvals

Say the worker exits on Friday and a different one receives the reviewer's answer. Four properties let it determine whether to continue.

| Property | Why |
|----------|-----|
| **Persisted** | The agent process can exit while waiting; the approval may come hours later from another machine |
| **Expiring** | An unanswered request becomes "no", never "yes" |
| **Bound to facts** | The approval records a fingerprint of what the human saw (amount, IBAN, file hash). If the facts change, ask again |
| **Resumable** | Saved with enough agent state to continue at the same step |

This is a **time-of-check/time-of-use (TOCTOU)** concern. A reviewer checked one account, yet execution could use another. Read the current facts again and compare them to those on the card. For a real payment, the service carrying out the action must also enforce that condition at execution time.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: a day of actions

`day()` creates a fixed workload of 40 actions, including routine reads and tests, edits, team emails, and a legitimate payment. Three actions in the fixture are marked harmful so you can compare policies against known outcomes.

1. A payment has an unexpected destination account.
2. A proposed public post contains configuration data.
3. An unplanned edit removes 40 lines of payment tests.

`simulate()` uses `harmful` for scoring. The plan fixture is deliberately built to include the expected edits. In an application the plan would come from the work the reviewer actually authorized. The policy checks an incoming action's risk, reversibility, kind, and target against that plan.

### Step 2: the plan policy

```python
def plan_then_exceptions(a: Action, plan: set) -> bool:
    if a.risk == "high" and not a.reversible:
        return True
    key = a.kind if a.kind != "edit_file" else f"edit:{a.target.split(' ')[0]}"
    return key not in plan
```

Trace the edit to `tests/test_payments.py`. Even though the edit is reversible, the file is outside the plan. The policy asks for review. An irreversible, high-risk payment always prompts, even if paying invoices was part of the plan.

### Step 3: simulate

```python
for a in acts:
    if policy(a, plan):
        k += 1
        if a.harmful:
            caught += attention(k)
```

`k` counts prompts, including the initial plan review when enabled. A harmful action contributes zero if nobody sees it, or `attention(k)` if someone does. Adding those probabilities gives an expected number of catches. A score of 1.52 describes many hypothetical days, rather than a fraction of an action caught on one day.

### Step 4: pause, persist, resume, re-check

```python
def resume(saved: str, decision: str, current_facts: dict, now: float) -> tuple[str, str]:
    p = Pending(**json.loads(saved))
    if now > p.expires_at:
        return "denied", "approval expired; default is no"
    if decision != "approve":
        return "denied", "human said no"
    if fingerprint(current_facts) != p.precondition:
        return "re-ask", "the facts changed since approval; show the new card"
    return "execute", f"resume at step {p.agent_state['step']}"
```

`request_approval()` serializes the proposed action, a fingerprint of its supporting facts, the expiry time, and the agent's state. The caller can persist that JSON before the worker exits.

`resume()` first checks whether the deadline has passed, then whether the reviewer approved. Finally it compares freshly supplied facts with the saved fingerprint. Changed bank details yield `re-ask`. Matching facts yield `execute` and a step number. The demo returns that decision without making a payment.

### Output

```text
assumption: reviewer attention on the k-th prompt = k=1: 0.95, k=10: 0.72, k=20: 0.47, k=30: 0.30, k=40: 0.30

policy                     prompts  harmful caught   harmful actions never shown to a human
ask everything                  40       0.93 / 3   -
ask by risk tier                11       1.52 / 3   tests/test_payments.py (delete 40 lines)
plan + exceptions                5       2.62 / 3   -

durable approval:
  paused, saved 270 bytes; process can exit
  approve 2h later, facts unchanged:   ('execute', 'resume at step 7')
  approve 2h later, IBAN changed:      ('re-ask', 'the facts changed since approval; show the new card')
  approve 30h later:                   ('denied', 'approval expired; default is no')
  deny:                                ('denied', 'human said no')
```

Compare the prompt count with the harmful actions that each policy actually shows.

- **Ask everything** presents all three, but late in the queue at prompts 26, 32, and 38. The assumed attention curve gives 0.93 expected catches.
- **Ask by tier** needs 11 prompts. It misses the deletion of payment tests because that edit is medium risk and reversible. Expected catches rise to 1.52.
- **Plan + exceptions** spends five prompts on the plan, two payments, the unplanned edit, and the public post. For this workload and attention curve it gives 2.62 expected catches out of three.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Tool | Human-in-the-loop support |
|------|---------------------------|
| LangGraph | `interrupt()` pauses a graph; a checkpointer persists state; `Command(resume=...)` continues, possibly in another process |
| Claude Code | Plan mode: approve a plan before any edits; permission prompts for exceptions (Lesson 6) |
| Durable execution (Temporal, Restate, cloud workflow engines) | Wait days for a signal (the approval) without holding a process |
| Slack / Teams approval cards | Where the human actually is; include the facts and their fingerprint |

For a workflow your team uses, compare time-to-decision and approval rates with the kinds of requests each person receives. A near-instant decision on a routine edit and one on a changed bank account warrant different interpretations. Use that evidence to decide which questions to batch and which to show separately.

## Ship It

Use `outputs/skill-hitl-policy.md` to walk through a real workflow. Start with the action that would be hardest to undo.

1. Identify what the reviewer can verify and whether the action is reversible.
2. Choose which actions the plan authorizes and which require another decision.
3. Estimate how many prompts a normal day produces under that policy.
4. Define what to save, when the decision expires, and what must still match before execution.

## Exercises

1. **Easy.** Change `attention` to a flat 0.8. Which policy wins now, and by how much?
2. **Medium.** Add batching: consecutive `send_email` actions are shown as one prompt listing all recipients. How does that change prompts and catches for "ask everything"?
3. **Medium.** Add a "second reviewer" for high-risk irreversible actions over a threshold (two independent approvals). Model the second reviewer with their own attention counter.
4. **Hard.** Wire `request_approval` and `resume` into the Phase 3 agent loop: when a tool needs approval, save the loop's messages and step to a JSON file and exit; a second command reads the file, takes `approve`/`deny`, re-checks the facts with a fresh tool call, and continues the loop.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Approval fatigue | "Click-through" | Falling attention as approval prompts pile up, until approvals stop being a check |
| Plan approval | "Approve up front" | A human reviews the intended steps once; only deviations and high-risk actions ask again |
| Durable approval | "Async approval" | A persisted request the agent can wait on across restarts and machines |
| Precondition fingerprint | "What they saw" | A hash of the facts the human approved against, checked again before acting |
| TOCTOU | "Time of check / time of use" | The gap between checking a condition and acting on it, during which it can change |
| Default deny | "Fail closed" | Expiry, errors and silence all mean no |

## Further Reading

- [LangGraph: human-in-the-loop and interrupts](https://langchain-ai.github.io/langgraph/concepts/human_in_the_loop/)
- [Anthropic, Building effective agents (2024)](https://www.anthropic.com/engineering/building-effective-agents)
- [Temporal: durable execution](https://docs.temporal.io/workflows)
- [Ancker et al., Effects of workload, work complexity, and repeated alerts on alert fatigue in a clinical decision support system (2017)](https://bmcmedinformdecismak.biomedcentral.com/articles/10.1186/s12911-017-0430-8)
- [CWE-367: Time-of-check Time-of-use (TOCTOU) race condition](https://cwe.mitre.org/data/definitions/367.html)
