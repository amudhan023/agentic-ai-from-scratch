# Handoffs Between Agents

> A handoff moves an ongoing conversation to another agent, along with the facts that agent needs to help the user.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 8 · Lessons 1 and 2; Phase 3 · Lesson 9
**Time:** ~50 minutes

## Learning Objectives

- Implement handoffs as transfer tools that switch the active agent in one conversation.
- Compare three things a handoff can carry (the full history, a free-text summary, a structured payload) on questions re-asked, tokens read, and facts lost.
- Guard handoffs: allowed transitions, a required reason and payload, ping-pong detection and a handoff limit, with escalation to a human.
- Choose between handoffs and orchestrator–worker for a given problem.

## The Problem

A customer asks about a duplicate charge and an app crash. Triage sends them to billing, billing issues a refund, and tech support takes over the crash report. Unlike a worker returning a result to a manager, tech support now speaks directly to the customer.

What should travel with that transfer? Missing the account number means asking the customer again. Sending forty minutes of unrelated chat can bury the app version. The runner also needs a way to stop billing and tech support from sending the same customer back and forth.

## The Concept

```
 user ──► triage ──transfer_to_billing(reason, payload)──► billing ──transfer_to_tech(...)──► tech ──► user
            │                                                │                                  │
            └── sees whole conversation                      └── sees: handoff context          └── sees: handoff context
                                                                 + everything since it took over      + everything since
```

### Handoffs versus orchestrator–worker

| | Orchestrator–worker | Handoffs |
|---|---|---|
| Who talks to the user | The orchestrator | Whichever agent is active |
| Control returns | Always, to the orchestrator | Only if someone hands back |
| Good for | Splitting work into parallel subtasks | Conversations that move between domains |
| Main risk | Bad plans, lost results | Lost context, ping-pong, dead ends |

### What travels with a handoff

| Policy | The next agent sees | Strength | Weakness |
|--------|--------------------|----------|----------|
| Full history | Everything so far | Nothing is lost | Grows with the conversation; carries noise, other agents' reasoning, and anything private to them |
| Summary | A sentence or two written by the previous agent | Small | Whatever the summariser left out is gone |
| Structured payload | Fields the receiving agent needs, checked before the transfer | Small, and complete by construction | You have to design the schema; facts outside it are lost |

### Guards

Validate the proposed transfer just as you would another tool call (Phase 2 · Lesson 3). Before changing the active agent, check the following.

- Is this transition allowed?
- Is there a reason?
- Does the payload have the required fields?

Track the route as well as the current transfer. Set a limit on handoffs and look for repeated transitions such as A → B → A → B. If either guard trips, give a human the conversation and its history.

## Build It

```bash
cd code
python3 main.py
```

The demo uses a small scripted policy for each specialist. From the messages it sees, the policy can ask the user a question, call a tool, transfer, or reply. The policies stay fixed across all three runs so you can isolate the effect of changing the handoff context.

### Step 1: the transfer is a tool call

```python
return {"handoff": "tech", "reason": "billing resolved; app crash remains",
        "summary": "Refunded the duplicate charge. The app still crashes.",
        "payload": {"customer_id": cid, "issues": ["tech"], "done": ["refunded duplicate 49.00"],
                    "app_version": ...}}
```

With a live model the transfer looks like a function call, such as `transfer_to_tech(reason, ...)`. The runner validates and logs the request before changing `convo.active`.

### Step 2: what the next agent sees

```python
def context_for(convo, policy, incoming, since):
    if policy == "full" or incoming is None:
        return list(convo.history)
    if policy == "summary":
        head = [Msg("handoff", incoming.to, f"Summary from previous agent: {incoming.summary}")]
    else:
        head = [Msg("handoff", incoming.to, f"Handoff payload: {json.dumps(incoming.payload, sort_keys=True)}")]
    return head + convo.history[since:]
```

The `since` index marks the turn where this agent took over. Its view includes the incoming handoff plus the user's replies and its own tool results from that point forward.

### Step 3: run the same conversation three ways

```text
Handoff carries: full
  [triage] -> transfer_to_billing('customer reports billing, tech issue(s)')
  [billing] refund({'customer_id': 'C-1042', 'amount': 49.0}) -> refunded 49.00 to C-1042
  [billing] -> transfer_to_tech('billing resolved; app crash remains')
  [tech] says: Known crash in 4.2.0 on login; fixed in 4.2.1. Please update to 4.2.1. Your refund for the duplicate charge is already done.
  refunds: [('C-1042', 49.0)]; questions back to the user: 0

Handoff carries: summary
  [triage] -> transfer_to_billing('customer reports billing, tech issue(s)')
  [billing] asks the user again: Could you give me your customer ID? It starts with C-.  -> C-1042
  [billing] refund({'customer_id': 'C-1042', 'amount': 49.0}) -> refunded 49.00 to C-1042
  [billing] -> transfer_to_tech('billing resolved; app crash remains')
  [tech] asks the user again: Which customer ID is this for?  -> C-1042
  [tech] asks the user again: Which app version are you on? (Settings > About)  -> 4.2.0
  [tech] says: Known crash in 4.2.0 on login; fixed in 4.2.1. Please update to 4.2.1.
  refunds: [('C-1042', 49.0)]; questions back to the user: 3

Handoff carries: structured
  [triage] -> transfer_to_billing('customer reports billing, tech issue(s)')
  [billing] refund({'customer_id': 'C-1042', 'amount': 49.0}) -> refunded 49.00 to C-1042
  [billing] -> transfer_to_tech('billing resolved; app crash remains')
  [tech] says: Known crash in 4.2.0 on login; fixed in 4.2.1. Please update to 4.2.1. Your refund for the duplicate charge is already done.
  refunds: [('C-1042', 49.0)]; questions back to the user: 0
```

Read the summary run from the customer's point of view. The summaries sound reasonable, yet the customer has to repeat information three times because the customer ID and app version fell out. Tech support also misses the completed refund. The structured handoff includes fields for those facts.

### Step 4: what it costs as conversations grow

```text
Summary (tokens the specialists read: this conversation / with 15 earlier small-talk turns)
  policy      handoffs  re-asked  specialist tokens
  full               2         0       162 /    909
  summary            2         3       202 /    202
  structured         2         0        99 /     99
```

- Add 15 earlier turns of unrelated chat and the full-history specialists read more than five times as much. All of it is irrelevant to billing or tech.
- The summary run reads more than the structured one even here, because every repeated question is another turn.

### Step 5: guards

```python
path = [a for a, _ in convo.handoffs] + [convo.active, to]
if len(path) >= 4 and path[-1] == path[-3] and path[-2] == path[-4]:
    return f"ping-pong between {path[-2]} and {path[-1]}"
```

```text
A ping-pong between two specialists
  [triage] -> transfer_to_billing('customer reports billing, tech issue(s)')
  [billing] -> transfer_to_tech('sounds technical')
  [tech] -> transfer_to_billing('sounds like billing')
  [billing] handoff to tech blocked: ping-pong between billing and tech; escalating to a human
  handoffs before the guard stopped it: [('triage', 'billing'), ('billing', 'tech'), ('tech', 'billing')]

A handoff without the required payload
  [triage] handoff to billing blocked: payload missing ['customer_id', 'done']; escalating to a human
```

An invoice page that shows an error plausibly belongs to either team. Here the repeated route triggers escalation after one round trip, so the customer reaches someone who can resolve ownership.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Framework | Handoffs |
|-----------|----------|
| OpenAI Agents SDK | `handoffs=[agent, ...]` on an agent; each becomes a `transfer_to_<name>` tool; an input filter decides what history the next agent gets |
| LangGraph | A tool returns `Command(goto=agent, update=state)`; the graph's state is what travels |
| Swarm-style designs | Agents return the next agent from a function call |
| Contact-centre platforms | Warm transfer with a case record: the structured payload, in human form |

## Ship It

`outputs/skill-agent-handoff-design.md` is a skill for designing handoffs. It covers:

- the agent graph and allowed transitions
- a payload schema per receiving agent
- what history to keep or drop
- guards (reason, payload validation, ping-pong, limits) and the human escalation path
- how to measure re-asked questions

## Exercises

1. **Easy.** Add `transfer_to_triage` from tech when the issue isn't technical. What should the payload contain so triage doesn't re-ask?
2. **Medium.** Make the summary policy's summaries better: have billing's summary include every ID it saw. How many re-asks are left? Why is "write better summaries" fragile compared with a schema?
3. **Medium.** Add a privacy rule: the billing agent's tool results include a card's last four digits, and the tech agent must never see them. Which policies leak them?
4. **Hard.** Replace the scripted policies with model calls that get the context and a `transfer_to_*` tool list (Phase 2 · Lesson 10). Measure re-asked questions per policy over 20 generated conversations.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Handoff | "Transfer" | Switching which agent is active in a conversation, via a tool call |
| Handoff payload | "Context transfer" | The data the next agent receives; full history, a summary, or structured fields |
| Input filter | "History trimming" | A function deciding which messages the receiving agent sees |
| Ping-pong | "Handoff loop" | Two agents transferring the same conversation back and forth |
| Warm transfer | "Escalation with notes" | Handing over with a record of what's known and done, so nothing is re-asked |

## Further Reading

- [OpenAI Agents SDK, Handoffs](https://openai.github.io/openai-agents-python/handoffs/)
- [LangGraph, Multi-agent systems and handoffs](https://langchain-ai.github.io/langgraph/concepts/multi_agent/)
- [OpenAI, Orchestrating Agents: Routines and Handoffs (cookbook)](https://cookbook.openai.com/examples/orchestrating_agents)
- [Anthropic, Building effective agents: routing](https://www.anthropic.com/engineering/building-effective-agents)
