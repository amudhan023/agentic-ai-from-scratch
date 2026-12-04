# Shared Blackboards

> A shared blackboard lets specialists add findings when the evidence they need appears, even if you can't plan the investigation in advance.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 8 · Lesson 2; Phase 4 · Lesson 6
**Time:** ~45 minutes

## Learning Objectives

- Build a blackboard with typed entries, authors and provenance links (`based_on`).
- Write agents as trigger + action pairs, and a control loop that picks which agent acts each cycle and stops cleanly.
- Add a new agent without changing the others and see the conclusion improve.
- Prevent lost updates when two agents edit the same entry, using versioned (optimistic) writes.

## The Problem

A vendor comparison has predictable steps. An incident investigation can change direction with every finding. Consider the sequence below. Which specialist should work next depends on what the previous one discovered.

1. Logs show pool exhaustion.
2. That suggests a hypothesis.
3. The hypothesis needs a test.
4. The test result calls for a deploy check that nobody planned.

Give the specialists a shared board. Someone who can interpret a new entry adds a finding that others can use. You can bring in another specialist without teaching a supervisor a new sequence. This idea goes back to the Hearsay-II speech system in 1970s AI research.

## The Concept

![Seven agents read and write a shared blackboard of typed entries (alert, symptoms, hypotheses, evidence, conclusion), each citing the entries it was based on](assets/blackboard.svg)

| Piece | What it is |
|-------|-----------|
| Entry | A typed record: `kind`, `content`, `author`, `based_on` (provenance), `version` |
| Knowledge source | An agent with a **trigger** (can I act on the board as it is?) and an **action** (post or update entries) |
| Control loop | Picks which triggered agent runs next (here: a fixed priority order), and decides when to stop |
| Provenance | Every entry lists the entries it was derived from, so any conclusion can be traced back |

### Blackboard versus orchestrator

| | Orchestrator | Blackboard |
|---|---|---|
| Who holds the plan | The orchestrator | Nobody |
| How agents connect | The orchestrator calls them | They watch the board |
| Adding an agent | Change the plan | Plug it in with a trigger |
| Predictability | High | Lower |
| Stopping | Built in (the plan ends) | You must design it |

Entry types are an agreement between writers and readers. If you change what a symptom entry means, check every specialist that reads it. The control loop also needs to know when work has stopped, and the board needs a record of where each claim came from.

### Concurrent writes

Two testers might both read version 1 of a hypothesis. If each saves a replacement, the second can erase the first tester's notes. This is called a **lost update**. Include the version in the write so the board can detect it.

1. Each write states the version it read.
2. The write fails if the entry has moved on.
3. The loser re-reads and retries.

## Build It

```bash
cd code
python3 main.py
```

In the demo, scripted functions take the place of agents. That makes it easy to reproduce the order of findings. A model-backed worker would still need the same triggers, provenance links, version checks and stopping rule.

### Step 1: the board

```python
def post(self, kind, content, author, based_on=None):
    ...
def update(self, entry_id, content, expected_version):
    with self.lock:
        e = self.entries[entry_id]
        if e.version != expected_version:
            raise Conflict(f"{entry_id} is at v{e.version}, you read v{expected_version}")
        e.content, e.version = dict(content), e.version + 1
```

### Step 2: agents as trigger + action

```python
def tester(bb):
    untested = [h for h in bb.all("hypothesis") if h.content["status"] == "untested"]
    if untested:
        h = untested[0]
        def act():
            verdict, why = CHECKS[h.content["claim"]]
            ev = bb.post("evidence", {"verdict": verdict, "detail": why}, "tester", [h.id])
            ...
        return act
```

How to read it:

- Returning `None` means "nothing for me here".
- The decider fires only when every hypothesis has been tested.
- It picks the supported hypothesis that no other supported hypothesis explains: the cause behind the cause.

### Step 3: run the loop

```text
Incident: checkout is slow. Sources: log_reader, metrics_agent, hypothesizer, tester, decider
  cycle  1: log_reader      posted S2, S3
  cycle  2: metrics_agent   posted S4, S5, S6
  cycle  3: hypothesizer    posted H7, H8
  cycle  4: tester          posted E9
  cycle  5: tester          posted E10
  cycle  6: decider         posted C11
  conclusion: database connection pool exhausted
```

Look at the entry types as they accumulate. The next worker can act as soon as the evidence it needs appears.

- The hypothesizer ran once there were symptoms.
- The tester ran while there were untested hypotheses.

### Step 4: add a specialist

```text
Add one source (deploy_watcher). Nothing else changes.
  cycle  1: log_reader      posted S2, S3
  cycle  2: metrics_agent   posted S4, S5, S6
  cycle  3: deploy_watcher  posted S7
  cycle  4: hypothesizer    posted H8, H9, H10
  cycle  5: tester          posted E11
  cycle  6: tester          posted E12
  cycle  7: tester          posted E13
  cycle  8: decider         posted C14
  conclusion: bad deploy v3.18 leaks connections
```

“Pool exhausted” explains the immediate failure. A recent deployment record gives the team a possible cause to investigate. Follow what changes when the new specialist adds that record.

1. The hypothesizer could propose a deeper cause.
2. The tester confirmed it.
3. The decider chose it, because it explains the pool exhaustion.

The other specialists already know how to read the board. Only the specialist contributing the deployment record had to be added.

### Step 5: why do we believe it?

```text
  why (provenance):
    C14 conclusion by decider: root_cause=bad deploy v3.18 leaks connections
      H10 hypothesis by hypothesizer: claim=bad deploy v3.18 leaks connections [supported]
        S2 symptom by log_reader: source=logs, fact=ERROR pool exhausted (50/50 connections)
          A1 alert by pager: service=checkout-api, fact=p99 latency > 3s
        S7 symptom by deploy_watcher: source=deploys, fact=10:02 checkout-api v3.18 deployed
          A1 (above)
      E13 evidence by tester: verdict=supports, detail=connections never released in v3.18 code path
        H10 (above)
```

Trace a conclusion backward through `based_on`. At each step, check whether the earlier entry actually supports the claim. A chain of references makes unsupported claims visible, but the links alone don't establish that a claim is true (Lesson 11).

### Step 6: lost updates

```text
Two testers add a note to the same hypothesis at the same time
  blind writes    : notes kept ['b'], conflicts retried: 0
  versioned writes: notes kept ['a', 'b'], conflicts retried: 1
```

Track both writes from the same starting point. Each tester read version 1 before submitting a note.

- **Blind writes:** tester b's write replaced tester a's note.
- **Versioned writes:** b's write failed with a conflict. b re-read version 2 and added its note to it.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Where you'll see it | Form |
|---------------------|------|
| Agent frameworks' shared state | A state object every node reads and updates (LangGraph state, with reducers deciding how concurrent updates merge) |
| Shared scratchpads / memory files | Agents reading and appending to one document or store (Phase 4) |
| Incident tooling | A timeline that responders and bots post to |
| Databases | Optimistic concurrency with version columns or ETags (`If-Match`) |

## Ship It

`outputs/skill-blackboard-design.md` is a skill for building a blackboard system. It covers:

- entry types as the contract between agents
- provenance on every entry
- triggers that can't fire forever
- a control loop with stop conditions
- versioned writes
- a review of who can write what

## Exercises

1. **Easy.** Reorder the sources so the tester comes before the hypothesizer. Does the result change? Why or why not?
2. **Medium.** Make the control loop choose by priority score instead of list order: a source's score is how many new entries it could react to. Show a case where this changes the order of work.
3. **Medium.** Add a `skeptic` source that posts a `challenge` entry against any conclusion whose evidence comes from only one source, and make the decider wait for challenges to be answered.
4. **Hard.** Run the sources concurrently (threads), each looping on its trigger. What breaks without versioned writes? Where do you need idempotency so two testers don't test the same hypothesis twice?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Blackboard | "Shared workspace" | A store of typed entries that all agents read and write; the only channel between them |
| Knowledge source | "Specialist agent" | An agent defined by a trigger (when it can contribute) and an action |
| Control loop | "Scheduler" | Chooses which triggered agent runs next and when to stop |
| Provenance | "Lineage" | Links from each entry to the entries it was derived from |
| Optimistic concurrency | "Versioned writes" | Writes that fail if the entry changed since it was read; the writer re-reads and retries |
| Lost update | "Clobbered write" | One concurrent write silently overwriting another |

## Further Reading

- [Erman et al., The Hearsay-II Speech-Understanding System (1980)](https://dl.acm.org/doi/10.1145/356810.356816)
- [Blackboard system (overview)](https://en.wikipedia.org/wiki/Blackboard_system)
- [LangGraph, State and reducers](https://langchain-ai.github.io/langgraph/concepts/low_level/#reducers)
- [Martin Kleppmann, Designing Data-Intensive Applications: lost updates](https://dataintensive.net/)
