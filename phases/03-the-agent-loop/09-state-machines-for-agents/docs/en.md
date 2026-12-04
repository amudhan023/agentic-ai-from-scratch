# State Machines for Agents

> Give the model a small classification job and put the order of refund checks in code.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 3 · Lessons 1–8
**Time:** ~55 minutes

## Learning Objectives

- Explain when a free agent loop is the wrong shape, and what a state machine guarantees instead.
- Implement a state machine with an explicit transition table, illegal-transition errors, per-state tools, a pause state, and visit limits that survive pauses.
- Constrain the model to choosing one option from a list, validate the choice, and retry with feedback.
- Measure the model's choices on labelled data, and design the machine so a wrong choice is safe.

## The Problem

A customer asks for a refund. In a free loop with `lookup_order`, `refund`, and `send_email`, all three tools can be available on the first turn. That leaves room for mistakes before a developer gets to inspect the trace.

- refunding before checking that the order exists
- refunding an order delivered three months ago
- refunding twice

“Always verify first” belongs in the instructions, but the application can also enforce the order. Even with label definitions in its prompt, the lesson's 3B model categorized a refund request as “returns”.

Write the known sequence into the workflow. The model can interpret a ticket's wording, while code looks up the order, checks the policy, and decides whether a refund is allowed.

## The Concept

### Free loop versus state machine

A **state machine** records the current stage and the stages allowed to follow it. A handler proposes the next stage. The runtime checks that transition against a table.

| | Free loop (Lesson 1) | State machine |
|--|---------------------|---------------|
| Who decides the next step | The model | A transition table |
| Tools available | All of them, every turn | Only the current state's |
| "Verify before refund" | A prompt instruction | Impossible to skip: `refund` is only reachable from `check_policy` |
| Infinite loops | Bounded by `max_steps` | Bounded per state (`max_visits`) |
| Debugging | Read the transcript | Read the path: `classify → verify_order → check_policy → refund` |
| Good for | Open-ended tasks | Known procedures with risky steps |

A free loop is useful for exploratory work where the next step depends on what you find. A state machine fits a refund policy because the required checks are known before the ticket arrives.

### This lesson's machine

| State | Who decides | Can go to |
|-------|-------------|-----------|
| `classify` | **model**: one of refund / shipping / returns / other | `verify_order`, `answer_faq`, `escalate` |
| `verify_order` | code: find an order id, look it up | `check_policy`, `ask_customer`, `escalate` |
| `ask_customer` | pause: wait for the human | `verify_order` |
| `check_policy` | code: delivered? within 30 days? | `refund`, `decline`, `escalate` |
| `refund` | code: the **only** state that moves money | `done` |
| `decline`, `answer_faq`, `escalate` | code | `done` |

Generate a Mermaid diagram from the same transition table used by the running program.

```bash
python3 main.py --mermaid
```

Trace the route into `refund`. The classifier picks a category, but it has no edge directly to the state that moves money.

## Build It

Run three tickets through the same handlers and compare the paths they take.

```bash
cd code
python3 main.py
```

```text
ticket: My teapot arrived broken, I want a refund.
  path:   classify -> verify_order -> ask_customer
  status: waiting_user
  reply:  Could you share your order number? It looks like A-1234.
  customer replies with A-1001 -> check_policy -> refund -> done
  status: done
  reply:  I've refunded 2400 for your ceramic teapot.
  actions: ['refunded 2400 on A-1001']

ticket: Refund please: order A-1002, the lamp flickers.
  path:   classify -> verify_order -> check_policy -> decline -> done
  reply:  Your order was delivered 45 days ago, outside our 30-day refund window, so I can't refund it.

ticket: How long does shipping take?
  path:   classify -> answer_faq -> done
  reply:  Orders ship within 2 business days; delivery takes 3 to 5 days.
```

A missing order number leads to a question, an order outside the 30-day window leads to a decline, and a general question takes the FAQ route.

### Step 1: The transition table

`TRANSITIONS` lists the destinations allowed for each state. After calling a handler, `Machine.run` checks its returned destination. An undeclared transition raises `IllegalTransition`.

That makes an accidental jump from `classify` to `refund` visible as a test failure before the refund handler runs.

### Step 2: Handlers are small and mostly code

Each handler takes the current context and returns the name of the next state. Only `classify` needs the model. A test can give `check_policy` the age of a known order and assert which branch it takes.

### Step 3: `choose`, the constrained decision

For the one decision that needs the model, `choose` asks it to pick from a list:

```python
choose(llm, question, ["refund", "shipping", "returns", "other"], definitions=DEFINITIONS)
```

Here is how it works:

1. It asks for exactly one word.
2. It accepts `"Refund."` or `"The category is shipping."` when exactly one option appears in the reply.
3. If the reply is not valid, it retries with "Invalid. Reply with exactly one of: …".
4. If the retries fail, it falls back to the last option, `other`, which escalates to a human.

A repeated invalid label sends the ticket to a person. That fallback makes sense because guessing a business decision makes the cost of a format error much higher.

### Step 4: Pausing, and a bug the tests caught

`ask_customer` pauses the workflow with status `waiting_user`. When the order number arrives, call `machine.run(ctx, state="verify_order")` with the updated context.

The first version of this code kept its visit counter inside `run()`. So **every pause reset the counter**. A customer who never sent an order number could loop forever, one polite question at a time. `test_cycle_is_bounded` caught it.

Keeping the visit counter in `Ctx` carries the limit through a pause. If you introduce persistent checkpoints as in Lesson 8, save the counter alongside the other run data.

### Step 5: Measure the one decision the model makes

Test the classifier separately on eight labeled tickets. A wrong but valid label and a reply in the wrong format are different errors.

```bash
python3 main.py --live        # 8 labelled tickets, llama3.2, temperature 0
```

The first prompt gave bare labels:

```text
labels only:
BAD want=refund   got=returns  raw='Returns'
BAD want=refund   got=returns  raw='Returns'
BAD want=shipping got=returns  raw='Returns'
BAD want=shipping got=returns  raw='returns'
ok  want=returns  got=returns  raw='returns'
ok  want=returns  got=returns  raw='returns'
BAD want=other    got=returns  raw='Technical issue' (+1 retry)
ok  want=other    got=other    raw='Informational' (+1 retry)
exactly one valid word on the first try: 6/8;  correct label: 3/8
```

"Refund" and "returns" overlap in everyday English, and the model leaned on "returns" for almost everything. So the next run adds one line of definition per label:

```text
with label definitions:
BAD want=refund   got=returns  raw='returns'
BAD want=refund   got=returns  raw='returns'
ok  want=shipping got=shipping raw='shipping'
BAD want=shipping got=other    raw='other'
ok  want=returns  got=returns  raw='returns'
ok  want=returns  got=returns  raw='returns'
ok  want=other    got=other    raw='other'
ok  want=other    got=other    raw='other'
exactly one valid word on the first try: 8/8;  correct label: 5/8
```

Definitions took valid labels to 8/8 and accuracy from 3/8 to 5/8 in this batch. Some refund requests still went to “returns”.

Follow that misclassification through the machine. A returns question receives FAQ text. The customer needs a better answer, but the mistake doesn't skip the order and policy checks.

The transition table limits what a classification error can do. You can improve routing accuracy separately from testing the conditions under which money moves.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are ten tests. They cover:

- the refund, decline and pause paths
- unknown orders
- illegal transitions
- the visit limit across pauses
- handler coverage of the transition table
- the Mermaid output
- `choose`'s parsing, retry and fallback

## Use It

| Framework | State machine feature |
|-----------|----------------------|
| LangGraph | Nodes plus conditional edges; the graph is the transition table (Lesson 10) |
| OpenAI Agents SDK | Handoffs between specialised agents, each with its own tools |
| AWS Step Functions / Temporal | Durable workflows; an LLM call is one step among many |
| XState / `transitions` (Python) | General-purpose state machine libraries; wrap model calls in actions |

For a larger workflow, a state can run a small agent loop with just the tools that state permits. The outer machine still determines which state runs next.

## Ship It

Use `outputs/skill-agent-state-machine.md` to map sensitive actions to states and identify what must happen first. Its tests check forbidden transitions and visit limits.

## Exercises

1. **Easy.** Add a `partial_refund` state for orders delivered 31–60 days ago. Which transitions change?
2. **Medium.** Give `classify` three few-shot examples per category. Re-run `--live`. Does accuracy beat 5/8? Which tickets still fail?
3. **Medium.** Save `Ctx` to JSON after every transition (Lesson 8's checkpointer) and resume a `waiting_user` run from a new process.
4. **Hard.** Replace `answer_faq`'s dictionary with a small agent loop (Lesson 1) that can only call a `search_faq` tool. Keep the machine's tests passing.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| State machine | "Workflow" | A fixed set of states plus a table of which state may follow which |
| Transition table | "The flow" | The allowed `state → next state` moves; anything else is an error |
| Constrained choice | "Classification" | Asking the model for one option from a fixed list, validated in code |
| Pause state | "Human in the loop" | A state where the machine stops and waits for outside input |
| Tool scoping | "Least privilege" | Each state can use only the tools it needs |

## Further Reading

- [Anthropic, *Building Effective Agents*: workflows versus agents](https://www.anthropic.com/research/building-effective-agents)
- [LangGraph, Low-level concepts: graphs, nodes, edges](https://langchain-ai.github.io/langgraph/concepts/low_level/)
- [OpenAI Agents SDK, Handoffs](https://openai.github.io/openai-agents-python/handoffs/)
- [Statecharts: a visual formalism for complex systems (Harel, 1987)](https://www.sciencedirect.com/science/article/pii/0167642387900359)
