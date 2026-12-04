# Supervisor Hierarchies

> Team leads can shrink the top supervisor's reading list and handle local decisions, but each level adds calls and time.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 8 · Lessons 1 and 2; Phase 3 · Lesson 11
**Time:** ~50 minutes

## Learning Objectives

- Build a two-level hierarchy (top supervisor, team leads, workers) and compare it with one flat supervisor on routing, calls, supervisor context and depth.
- Explain why depth costs latency: each level adds model calls on the critical path.
- Propagate budgets down the tree, with a reserve at the top for overruns.
- Escalate failures up the tree to the level that can decide, instead of retrying forever at the bottom.

## The Problem

Your project has three research, three engineering and three operations specialists. With one supervisor, all nine reports compete for space in the same window. With leads, each team reads its own detail and sends one summary upward.

Look at what happens when tests need another run or a deployment keeps failing. A lead needs enough budget to handle routine work and a route to someone who can spend more or hold the release.

## The Concept

![A flat supervisor reading nine worker reports, next to a two-level tree where a top supervisor reads three lead summaries and each lead manages three workers](assets/hierarchies.svg)

| | Flat | Two levels |
|---|---|---|
| Top context | Every worker's report | One summary per team |
| Calls | plan + workers + synthesis | plus a plan and a summary per lead |
| Depth (sequential calls) | 3 | 5 |
| Routing | One choice among all workers | Team, then worker: two smaller choices |
| Budgets | One pool | Allocated per team, with a reserve at the top |
| Failures | Handled where they happen, or lost | Escalated to the lowest level that can decide |

### Depth is latency

If workers take the same amount of time and can all start together, their stage takes roughly one worker call. Decisions at different levels still have to happen in order.

1. The top plans.
2. The leads plan.
3. The workers work.
4. The leads summarise.
5. The top writes.

Adding a level puts one planning call on the way down and one reporting call on the way up.

### The escalation rule

A lead decides within its own authority and budget. It sends the top supervisor a short escalation when it needs a decision such as one of these.

- a request for more budget
- a failure it can't route around
- a conflict between teams

Include enough evidence for the supervisor to make the decision without rereading the whole worker transcript.

## Build It

```bash
cd code
python3 main.py
```

The router scores word overlap just as it did in Lesson 1. Worker reports come from a script. To compare delays, the demo assumes two seconds per model call and adds the stages that must wait on one another.

### Step 1: flat versus two levels

```python
def two_level(subtasks):
    teams = {t: spec["desc"] for t, spec in TEAMS.items()}
    for text, gold in subtasks:
        team = pick(text, teams)
        got = pick(text, TEAMS[team]["workers"])
    ...
    top_context = LEAD_SUMMARY_TOKENS * len(by_team) + ...
```

```text
Routing 12 subtasks to 9 workers
  design                      right  calls  top context  depth  latency
  flat: 1 supervisor          12/12     14         9451      3       6s
  two levels: top + 3 leads   12/12     20         1118      5      10s
  team leads' contexts: {'research': 3700, 'engineering': 3400, 'operations': 2200}
```

How to read the table:

- Both designs routed every subtask correctly. Nine well-described workers aren't too many to choose between. Lesson 1 showed that the routing benefit appears when descriptions overlap and the count grows.
- What changed is the context. The top supervisor reads 1,118 tokens instead of 9,451, and no lead reads more than 3,700.
- The price is six more calls and two more sequential steps.

### Step 2: budgets flow down

```python
plan = {"research": 10, "engineering": 17, "operations": total - reserve - 27}
...
if lead.spent + cost > lead.budget:
    need = lead.spent + cost - lead.budget
    if need <= pool:
        pool -= need
        lead.budget += need
```

Follow the 45-call budget. The supervisor holds back six calls and divides the rest among the teams. When a lead requests more, the supervisor can draw on that reserve or reduce the scope.

### Step 3: problems escalate up

```text
Budgets flow down, problems escalate up
  top: budget 45 calls -> research 10, engineering 17, operations 12, reserve 6
  research: web_researcher done (3 calls, team spent 3/10)
  research: paper_reader done (4 calls, team spent 7/10)
  research: data_analyst done (3 calls, team spent 10/10)
  engineering: backend_dev done (6 calls, team spent 6/17)
  engineering: frontend_dev done (5 calls, team spent 11/17)
  engineering: needs 3 more calls for tester; top grants it from reserve (3 left)
  engineering: tester done (9 calls, team spent 20/20)
  operations: deployer failed (attempt 1/2)
  operations: deployer failed (attempt 2/2)
  operations: escalates to top: 'deployer keeps failing; staging untested'
  top: decision: hold the release, page the on-call engineer
  operations: monitor done (2 calls, team spent 6/12)
  top: spent 36 of 45 calls; unused reserve 3
```

Two things happened:

- The tester's flaky suite needed reruns, and the reserve covered it.
- The deployer failed twice. The operations lead retried once (its authority), then escalated with one sentence.

Holding a release is a decision for the top, which sees the whole project.

### Step 4: the same run without slack

```text
The same run without a reserve
  top: budget 45 calls -> research 10, engineering 17, operations 18, reserve 0
  engineering: backend_dev done (6 calls, team spent 6/17)
  engineering: frontend_dev done (5 calls, team spent 11/17)
  engineering: needs 3 more calls for tester; reserve has 0; top decides: skip tester
  operations: deployer failed (attempt 1/2)
  operations: deployer failed (attempt 2/2)
  operations: escalates to top: 'deployer keeps failing; staging untested'
  top: decision: hold the release, page the on-call engineer
  operations: monitor done (2 calls, team spent 6/18)
  top: spent 27 of 45 calls; unused reserve 0
```

Look at the unused operations allocation. Twelve calls remained there while engineering couldn't rerun its tests. A reserve gives the supervisor room to move. Another option is to let leads return unused calls.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Framework | Hierarchies |
|-----------|------------|
| LangGraph | A supervisor graph whose nodes are themselves supervisor graphs (subgraphs) |
| CrewAI | Hierarchical process with a manager agent delegating to crew members |
| AutoGen / AG2 | Nested group chats, with a chat manager per group |
| Claude Code and similar | A main agent spawning sub-agents, which return summaries to it |

Keep an eye on each extra level. Summarizing again creates another chance to omit a finding, and another pair of sequential calls makes the user wait longer. Many systems stop at one or two levels.

## Ship It

`outputs/skill-agent-hierarchy-design.md` is a skill for deciding whether and how to add levels. It covers:

- grouping workers into teams
- what leads summarise upward
- budget allocation with a reserve
- escalation rules per level
- measuring top-level context, calls and critical-path latency

## Exercises

1. **Easy.** Add three more workers to each team and re-run. At what worker count does flat routing start making mistakes with this stand-in?
2. **Medium.** Let leads return unused budget when their team finishes, and give it to the next team that asks. Re-run the no-reserve case.
3. **Medium.** Make the operations lead's escalation include the deploy log (500 tokens) instead of one sentence. How does the top context change if all three teams escalate like that?
4. **Hard.** Add a third level (an "export feature" lead under engineering) and compute depth, calls and latency. Write a rule for when a new level pays for itself.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Supervisor | "Manager agent" | An agent that delegates work and integrates results |
| Team lead | "Sub-supervisor" | A middle-level supervisor that owns a group of workers and reports up |
| Depth | "Levels" | The number of sequential model calls on the critical path |
| Budget propagation | "Delegated budget" | Splitting a total budget across teams, with a reserve held above |
| Escalation | "Kick it upstairs" | Passing a decision to the lowest level that has the authority and context to make it |

## Further Reading

- [LangGraph, Hierarchical agent teams](https://langchain-ai.github.io/langgraph/tutorials/multi_agent/hierarchical_agent_teams/)
- [CrewAI, Hierarchical process](https://docs.crewai.com/concepts/processes)
- [Anthropic, How we built our multi-agent research system (2025)](https://www.anthropic.com/engineering/multi-agent-research-system)
