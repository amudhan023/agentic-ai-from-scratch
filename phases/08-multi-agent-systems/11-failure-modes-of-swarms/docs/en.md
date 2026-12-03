# Failure Modes of Swarms

> When agents work together, the runner needs to track who owns each task, where claims came from and when the work should stop.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 8 · Lessons 2 to 8
**Time:** ~45 minutes

## Learning Objectives

- Reproduce six multi-agent failure modes deterministically: delegation loops, duplicate work, runaway spawning, error cascades, false completion and deadlock.
- Add one runtime guard per failure: hop limits, task claims, a global budget, source requirements at handoffs, acceptance checks, and wait timeouts.
- Explain why these guards belong in the runtime rather than in prompts.
- Map failures you see in traces to the guard that would have stopped them.

## The Problem

A writer waits for review notes. A reviewer waits for a draft. Both agents are following their instructions, but the document never gets written. Cemri et al. (2025) studied multi-agent traces and grouped failures under three themes.

1. Poor specification and system design.
2. Misalignment between agents.
3. Weak verification and termination.

Look for a decision the runtime can enforce. A task can have one owner, a delegation can have a hop limit, and completion can require a passing check. Those rules still work when agents disagree about who should act next.

## The Concept

| Failure | What it looks like | Guard | Where it lives |
|---------|-------------------|-------|----------------|
| Delegation loop | A → B → C → A → … | Hop count on each task; escalate when exceeded | Task envelope |
| Duplicate work | Two agents take the same subtask | Claim (lock or lease) before starting | Task board |
| Runaway spawning | Each agent spawns helpers, which spawn helpers | Global call/token budget per request | Runtime |
| Error cascade | One unsupported claim gets built on by every later agent | Facts must carry a source to cross a handoff | Handoff validation |
| False completion | "All done!" with acceptance criteria unmet | Verify against acceptance checks before ending | Orchestrator |
| Deadlock | A waits for B while B waits for A | Wait timeouts with a fallback; dependency cycle checks | Runtime |

Earlier lessons showed more of the same family:

- Ping-pong handoffs (Lesson 3)
- Lost updates (Lesson 5)
- Conformity and correlated errors (Lesson 6)
- Poison messages (Lesson 8)

Put the check where the system takes the action. For example, increment the hop count when dispatching, where every transfer has to pass through the same code.

## Build It

```bash
cd code
python3 main.py
```

Each scenario runs the same scripted behavior twice. Compare the first trace with the guarded run to see which decision changed.

### Step 1: delegation loops

```python
if g.max_hops is not None and len(path) > g.max_hops:
    return f"stopped after {g.max_hops} hops; returned to the user: 'no agent claims this task' ..."
```

```text
delegation loop
  no guard:   50 delegations and counting: planner -> researcher -> analyst -> planner -> researcher -> analyst -> planner ...
  guarded:    stopped after 4 hops; returned to the user: 'no agent claims this task' (planner -> researcher -> analyst -> planner ...)
  guard used: {'max_hops': 4}
```

The task carries its hop count from agent to agent. When it reaches the limit, the runner reports that no agent claimed the task, giving someone a concrete routing problem to fix.

### Step 2: duplicate work

```text
duplicate work
  no guard:   4 pieces of work, 2 duplicated, covered ['pricing', 'security']
  guarded:    4 pieces of work, 0 duplicated, covered ['integrations', 'pricing', 'security', 'support']
  guard used: {'claim_tasks': True}
```

Both workers picked the first items in the same list. They spent the same effort but covered only half as much work. Require an atomic claim before a worker starts so no other worker can take that item.

- Here the claim is a lock.
- In a distributed system, use a lease with an expiry, so a crashed worker's claims are released.

### Step 3: runaway spawning

```text
runaway spawning
  no guard:   63 model calls for one request
  guarded:    20 calls, then the budget of 20 refused 21 more; partial result returned
  guard used: {'budget': 20}
```

If each agent splits its job in two, five more levels turn one call into 63. Give the whole request one shared budget (Lesson 4). When it runs out, return the completed parts and identify what remains.

### Step 4: error cascades

```python
FACT = re.compile(r"\[fact: (.*?)(?: \| source: (.*?))?\]")
...
if m.group(2):
    kept.append(m.group(0))
else:
    log.append(f"blocked unsourced fact before {to}: '{m.group(1)}'")
```

```text
error cascade
  no guard:   final report states: ['export usage grew 40%', 'competitor X charges 30 EUR per seat', 'price at 25 EUR to undercut X']
  guarded:    final report states: ['export usage grew 40%']; blocked unsourced fact before analyst: 'competitor X charges 30 EUR per seat'
  guard used: {'require_sources': True}
```

Here is how it went wrong without the guard:

1. The researcher invented a competitor's price.
2. The analyst, reasonably trusting its colleague, built a pricing recommendation on it.

Each later report repeated the invented price. By the end the recommendation appeared to have several sources even though they all depended on one unsupported claim. The source check at the first handoff kept that claim and the dependent recommendation out of the result.

### Step 5: false completion

```text
false completion
  no guard:   agent said 'Release prepared. All done!' and the run ended; tests were never checked
  guarded:    agent said 'done'; verifier found ['tests pass']; task reopened
  guard used: {'verify_done': True}
```

Check “done” against the acceptance criteria you agreed on before starting (Phase 6 · Lesson 7). The orchestrator has to verify the deliverable itself.

### Step 6: deadlock

```text
deadlock
  no guard:   writer and reviewer each waiting for the other (killed by the demo after 0.3 s)
  guarded:    writer timed out; sent a first draft without notes; reviewer reviewed the draft
  guard used: {'wait_timeout': 0.2}
```

The writer and reviewer each need something the other hasn't produced. A timeout lets the writer make a first draft without notes. The role linter from Lesson 10 can catch that circular dependency earlier.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Guard | Common implementations |
|-------|-----------------------|
| Hop and depth limits | Recursion limits in graph runtimes (for example LangGraph's `recursion_limit`); max handoffs |
| Budgets | Max turns, max tokens or cost per run in agent SDKs; your own counter otherwise |
| Claims and leases | Database row locks, queue visibility timeouts, a task board with owners |
| Source requirements | Structured outputs with a required `sources` field, checked at handoffs |
| Acceptance checks | Tests, validators, a verifier agent with tools |
| Timeouts | On every wait: tool calls, messages, human approvals |

Keep the trace (Phase 11). The final answer might look reasonable even if the team tried the same job repeatedly or accepted an unsupported claim along the way.

## Ship It

`outputs/skill-swarm-failure-review.md` is a skill for reviewing a multi-agent system for group failures. It covers:

- a checklist of the failure modes
- the guard for each
- where in the runtime each guard goes
- how to spot each failure in a trace

## Exercises

1. **Easy.** Set `max_hops` to 2. What does the user see? Is that better or worse than 4 for this team?
2. **Medium.** Turn the task claim into a lease that expires after 10 seconds. Write a test where a worker crashes after claiming, and show the subtask is still done.
3. **Medium.** Make the runaway guard smarter: each spawned agent gets half its parent's remaining budget. How many levels can it now go, and what does the partial result cover?
4. **Hard.** Write a trace analyser that takes a list of events (`delegate`, `claim`, `spawn`, `handoff`, `done`, `wait`) and reports which of the six failures occurred, with the event ids that show it.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Delegation loop | "Going in circles" | A task passed between agents without anyone taking ownership |
| Lease | "Claim with expiry" | Exclusive ownership of a task that lapses if the owner disappears |
| Runaway spawning | "Agent explosion" | Sub-agents creating sub-agents until cost or limits blow up |
| Error cascade | "Hallucination propagation" | An unsupported claim built upon by later agents until it looks established |
| False completion | "Premature done" | Ending a task on an agent's claim without checking acceptance criteria |
| Deadlock | "Waiting on each other" | Agents each blocked on output only the other can produce |

## Further Reading

- [Cemri et al., Why Do Multi-Agent LLM Systems Fail? (2025)](https://arxiv.org/abs/2503.13657)
- [Anthropic, How we built our multi-agent research system (2025)](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Cognition, Don't Build Multi-Agents (2025)](https://cognition.ai/blog/dont-build-multi-agents)
- [Martin Kleppmann, How to do distributed locking (2016)](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
