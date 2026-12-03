# The Loop as a Graph

> An agent loop is a graph with two nodes and one conditional edge. Once you see that, adding a step is adding a node.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 3 · Lessons 1, 8 and 9
**Time:** ~55 minutes

## Learning Objectives

- Express the agent loop as a graph: shared state, nodes that return partial updates, and edges (fixed or conditional) that pick what runs next.
- Implement a graph runtime with reducers, compile-time wiring checks, super-steps with fan-out, a recursion limit, checkpoints and interrupts.
- Extend an agent by adding a node (a grounding check) without touching the loop.
- Map each piece to LangGraph's API, so the framework in Phase 9 reads as familiar code.

## The Problem

Every lesson in this phase added something to the loop: stop conditions, malformed-call handling, retries, streaming, interrupts, budgets. Each one went *inside* `run()`.

Keep going and `run()` becomes the function nobody wants to touch. It grows to 300 lines of interleaved concerns, and every new feature puts the others at risk.

Lesson 9 showed one way out: make the control flow explicit data. But a state machine's states are fixed and named in advance. Agents need something looser. For example: "after the model replies, go to tools if it called any, otherwise go to the checker. After the checker, go back to the model if the answer wasn't grounded."

That is a graph.

## The Concept

### Five ideas

A graph runtime needs only these pieces. The right-hand column shows the same idea in LangGraph, so the framework will look familiar later:

| Idea | In this lesson | In LangGraph |
|------|----------------|--------------|
| **State**: one dict shared by every node | `{"messages": [...], "retries": 0}` | `StateGraph(MyState)` with a `TypedDict` |
| **Nodes**: functions that return a *partial* update | `agent(state) -> {"messages": [reply]}` | `graph.add_node("agent", fn)` |
| **Reducers**: how an update merges into state | `messages` appends; everything else overwrites | `Annotated[list, add_messages]` |
| **Edges**: fixed or conditional | `add_edge("tools", "agent")`, `add_conditional_edges("agent", router, [...])` | same names |
| **Super-step**: run every active node, merge, follow edges | `Compiled.stream` | Pregel-style execution |

### The agent loop as a graph

Here is Lesson 1's loop, drawn as edges:

| From | Edge | To |
|------|------|----|
| start | fixed | `agent` |
| `agent` | conditional: tool calls? | `tools` |
| `agent` | conditional: no tool calls | `check` (or end, without the checker) |
| `tools` | fixed | `agent` |
| `check` | conditional: grounded, or out of retries | end |
| `check` | conditional: added feedback | `agent` |

Without `check`, this is exactly Lesson 1's loop. With it, you have added a guard **without editing either existing node**. That is the payoff of the graph shape: a new concern is a new node plus two edges, not another branch inside `run()`.

## Build It

Run the demo:

```bash
cd code
python3 main.py
```

```text
  agent  assistant Everest is about 800 feet taller than K2.
  check  user      Your answer uses numbers you did not get from a tool. Look them up or compute them, then a
  check  verified=False
  agent  assistant lookup({"topic": "Mount Everest height"})
  tools  tool      8849 metres
  agent  assistant lookup({"topic": "K2 height"})
  tools  tool      8611 metres
  agent  assistant calculator({"expression": "(8849 - 8611) * 3.28084"})
  tools  tool      780.8399
  agent  assistant Everest is 238 m taller than K2: about 780.84 feet.
  check  verified=True

10 checkpoints (one per super-step); verified=True
```

Read it from the top. The scripted model first answers from memory ("about 800 feet"). The `check` node sees numbers that no tool produced, and sends the model back with feedback. The second attempt looks things up and computes the answer, and this time the check passes.

### Step 1: `StateGraph` and `compile()`

`add_node`, `add_edge`, `add_conditional_edges` and `set_entry` only record the wiring. Nothing runs yet.

Then `compile()` checks the wiring before anything runs:

- the entry node exists
- every node has an outgoing edge
- every edge points at a real node
- every node is reachable

Why check at compile time? A typo in a node name should fail with a clear message right away, not halfway through a paid run.

### Step 2: Reducers

```python
StateGraph(reducers={"messages": append})
```

A node returns only what it changed. The runtime's `merge` then applies each key's reducer: `append` for messages, and last-write-wins for anything without one.

This is why nodes stay small. `tools` returns `{"messages": [results]}`. It does not need to know what else lives in the state.

### Step 3: Super-steps, fan-out and the recursion limit

`stream()` works in **super-steps**. In each one:

1. Every active node runs on the **same snapshot** of the state.
2. Their updates merge, in order.
3. The edges of all those nodes decide the next set of active nodes.

A router may return a list of nodes. That fans out into parallel branches. If two branches both lead to `join`, then `join` runs once.

`recursion_limit` (default 25) is the graph's version of `max_steps`. It turns an endless cycle into a clean error.

### Step 4: Checkpoints and interrupts

After each super-step, the runtime appends `(superstep, next_nodes, state)` to `checkpoints`.

`compile(interrupt_before=("tools",))` raises `Interrupted` before that node runs, and carries the state with it. Then `invoke(state, resume_at=["tools"])` continues from there. That is Lesson 8's approval flow, now as two lines of configuration.

### Step 5: The `check` node, and a bug the live run found

`check` is a heuristic. An answer counts as grounded if at least one of its numbers starts like a number that a tool returned.

Against `llama3.2`, the first version of this check **passed an answer that was written from memory**:

```text
  agent  assistant lookup({"topic":"K2 height in feet"})
  tools  tool      no entry for 'K2 height in feet'
  agent  assistant I was unable to find the height of K2 in feet. However, I can tell you that K2 is approxim
  check  verified=True
```

The "2" in "**K2**" in the answer matched the "K2" in the tool's error message. A digit inside a word counted as evidence.

The fix has two parts: ignore digits that are part of a word, and ignore numbers shorter than 3 digits. This case is now a regression test (`test_digits_inside_words_are_not_evidence`). With the fix, the same live run goes like this:

```text
  agent  assistant lookup({"topic":"K2 height in feet"})
  tools  tool      no entry for 'K2 height in feet'
  agent  assistant I was unable to find the height of K2 in feet. However, I can tell you that K2 is approxim
  check  user      Your answer uses numbers you did not get from a tool. Look them up or compute them, then a
  check  verified=False
  agent  assistant calculator({"expression":"(29,029 - 28,251)"})
  tools  tool      error: SyntaxError: leading zeros in decimal integer literals are not permitted; use an 0o
  agent  assistant It seems that the calculator tool is unable to calculate the difference in height between
  check  verified=False

8 checkpoints (one per super-step); verified=False
```

This time the checker caught the answer from memory. Then the model's retry computed with *remembered* heights, written with thousands separators, and the calculator rejected them. The run ended marked as unverified.

Notice what the model never did: it did not try `lookup` again with a simpler topic like "K2 height". So the run did not succeed.

But `verified=False` is the honest outcome. It sits in the final state, and the caller can act on it: show a warning, escalate, or retry with a stronger model. A silent wrong answer would be worse.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are twelve tests. They cover:

- wiring errors
- reducers
- undeclared router targets
- the recursion limit
- fan-out with a shared snapshot and a single join
- interrupt and resume
- checkpoints
- the check node's retry and retry limit
- the live regression
- the plain Lesson 1 loop

## Use It

Here is the same agent in LangGraph:

```python
from langgraph.graph import StateGraph, START, END, MessagesState
from langgraph.prebuilt import ToolNode, tools_condition

g = StateGraph(MessagesState)
g.add_node("agent", call_model)
g.add_node("tools", ToolNode(tools))
g.add_edge(START, "agent")
g.add_conditional_edges("agent", tools_condition)   # -> "tools" or END
g.add_edge("tools", "agent")
app = g.compile(checkpointer=memory, interrupt_before=["tools"])
```

Each piece of this lesson has a direct match:

| This lesson | LangGraph |
|-------------|-----------|
| `reducers={"messages": append}` | `MessagesState` (uses `add_messages`, which also replaces by message id) |
| `checkpoints` list | `checkpointer=` (in-memory, SQLite, Postgres), keyed by `thread_id` |
| `Interrupted` + `resume_at` | `interrupt_before` / `interrupt()` + `Command(resume=...)` |
| `recursion_limit` | `config={"recursion_limit": 25}` |
| `to_mermaid` | `app.get_graph().draw_mermaid()` |

## Ship It

`outputs/skill-loop-to-graph.md` is a skill that refactors a monolithic agent loop into graph nodes. It finds the concerns tangled inside `run()`, gives each one a node that returns a partial update, wires the edges, and adds the compile-time and recursion-limit tests.

## Exercises

1. **Easy.** Add a `budget` key and a node that stops the graph when a token budget (Lesson 11) is spent.
2. **Medium.** Make `tools` run each tool call as a separate parallel branch (a router that returns one node per call). What has to change in the reducer?
3. **Medium.** Persist `checkpoints` to a JSON file per `thread_id`, and resume a run from the last checkpoint in a new process.
4. **Hard.** Replace the number heuristic in `check` with an LLM judge that answers `grounded` or `ungrounded` using `choose()` from Lesson 9. Measure both checkers on 10 live runs. Which one makes more mistakes, and what kind?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Graph | "Workflow" | Nodes plus edges over a shared state; the agent loop is the simplest cycle |
| Node | "Step" | A function from the state to a partial update |
| Reducer | "Merge function" | How a key combines old and new values: append, add, overwrite |
| Conditional edge | "Router" | A function of the state that names the next node(s) |
| Super-step | "Tick" | One round: run every active node on the same snapshot, merge, follow edges |
| Recursion limit | "Max steps" | The cap on super-steps that turns a cycle into a clean error |

## Further Reading

- [LangGraph, Low-level concepts](https://langchain-ai.github.io/langgraph/concepts/low_level/)
- [LangGraph, Persistence and checkpointers](https://langchain-ai.github.io/langgraph/concepts/persistence/)
- [Malewicz et al., *Pregel: A System for Large-Scale Graph Processing* (2010)](https://research.google/pubs/pregel-a-system-for-large-scale-graph-processing/)
- [Anthropic, *Building Effective Agents*](https://www.anthropic.com/research/building-effective-agents)
