# The Loop as a Graph

> Draw the agent and its tools as connected steps, then add a checker that can send a doubtful answer back for another try.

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

Your loop already knows how to ask a model, execute a tool, and collect its result. Now you want to verify a numerical answer before anyone sees it.

If every new check goes inside `run()`, changing the verifier also means navigating the branches for tools, retries, and completion.

Use a graph to describe which operation follows which. After a model reply, a request goes to the tool runner and a proposed answer goes to the checker. A failed check can route back to the model with feedback.

## The Concept

### Five ideas

In a graph, nodes do the work and edges describe where execution can go. The table maps the terms in this small runtime to LangGraph's vocabulary.

| Idea | In this lesson | In LangGraph |
|------|----------------|--------------|
| **State**: one dict shared by every node | `{"messages": [...], "retries": 0}` | `StateGraph(MyState)` with a `TypedDict` |
| **Nodes**: functions that return a *partial* update | `agent(state) -> {"messages": [reply]}` | `graph.add_node("agent", fn)` |
| **Reducers**: how an update merges into state | `messages` appends; everything else overwrites | `Annotated[list, add_messages]` |
| **Edges**: fixed or conditional | `add_edge("tools", "agent")`, `add_conditional_edges("agent", router, [...])` | same names |
| **Super-step**: run every active node, merge, follow edges | `Compiled.stream` | Pregel-style execution |

### The agent loop as a graph

Trace a tool request once around Lesson 1's loop.

| From | Edge | To |
|------|------|----|
| start | fixed | `agent` |
| `agent` | conditional: tool calls? | `tools` |
| `agent` | conditional: no tool calls | `check` (or end, without the checker) |
| `tools` | fixed | `agent` |
| `check` | conditional: grounded, or out of retries | end |
| `check` | conditional: added feedback | `agent` |

Adding `check` gives a proposed answer its own destination. The agent and tool nodes can keep the same interfaces while the edges describe the new route.

## Build It

Run the script and look at the evidence available the first and second times the checker runs.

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

The first answer, “about 800 feet”, arrives before any lookup. The checker sends feedback. On the next attempt the agent looks up the heights and runs the calculation, leaving tool results for the checker to compare.

### Step 1: `StateGraph` and `compile()`

`add_node`, `add_edge`, `add_conditional_edges`, and `set_entry` describe the graph. At this point no model request has been made.

`compile()` catches several wiring errors while they are still cheap to fix.

- the entry node exists
- every node has an outgoing edge
- every edge points at a real node
- every node is reachable

Compile before the first model call so a misspelled node name fails in setup.

### Step 2: Reducers

```python
StateGraph(reducers={"messages": append})
```

Each node returns a partial update. `merge` looks up a reducer for each changed key. For `messages`, `append` keeps earlier history. For a key with no reducer, the new value replaces the old one.

The tool node can therefore return just its result messages. It doesn't need to copy unrelated state or decide how to combine histories.

### Step 3: Super-steps, fan-out and the recursion limit

`stream()` works in **super-steps**. In each one:

1. Every active node runs on the **same snapshot** of the state.
2. Their updates merge, in order.
3. The edges of all those nodes decide the next set of active nodes.

A router can return several names to schedule several branches in the next super-step. In this demo the handlers execute sequentially against one shared input snapshot. Their updates merge in order, and a shared destination such as `join` appears only once in the next active list.

`recursion_limit` (default 25) is the graph's version of `max_steps`. It turns an endless cycle into a clean error.

### Step 4: Checkpoints and interrupts

After each super-step, `checkpoints` records the step number, next nodes, and a copy of the state. This example keeps those snapshots in memory.

With `compile(interrupt_before=("tools",))`, the runtime raises `Interrupted` before executing the tool node. After reviewing the pending calls, `invoke(state, resume_at=["tools"])` continues from that point. Persist the snapshot separately if the review crosses a process restart.

### Step 5: The `check` node, and a bug the live run found

The demo's `check` looks for numeric evidence in the conversation. A prefix match between a number in the answer and one in a tool result is a quick heuristic. It can't prove the answer is correct or that the number describes the same quantity.

Against `llama3.2`, the first version of this check **passed an answer that was written from memory**:

```text
  agent  assistant lookup({"topic":"K2 height in feet"})
  tools  tool      no entry for 'K2 height in feet'
  agent  assistant I was unable to find the height of K2 in feet. However, I can tell you that K2 is approxim
  check  verified=True
```

The earlier check counted the digit in the mountain name “K2” in both the answer and an error message. Neither occurrence was a measured height.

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

With that test fixed, the checker requested another attempt. The retry fed remembered heights with thousands separators to the calculator, which rejected the expression.

The model could have retried the lookup with “K2 height”. The recorded trace shows that it never did.

The final state records `verified=False`. A caller can show that uncertainty, send the case to a reviewer, or request another attempt under a new policy.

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

Compare the following LangGraph example with the graph you just ran. Find the nodes first, then follow the conditional edges.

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

Use `outputs/skill-loop-to-graph.md` to split a large loop into nodes that return partial updates. Its review also checks graph wiring and the limit on repeated super-steps.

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
