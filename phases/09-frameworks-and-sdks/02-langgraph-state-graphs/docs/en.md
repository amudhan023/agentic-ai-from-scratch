# LangGraph: State Graphs

> A state graph can save where a refund request stopped and resume at the approval step when a person is ready.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only; optional `with_langgraph.py` needs `langgraph`)
**Prerequisites:** Phase 9 · The same loop, ten frameworks; Phase 3 · The loop as a graph; Phase 3 · Interrupts and resumption
**Time:** ~60 minutes

## Learning Objectives

- Implement a state graph with nodes, reducers, conditional edges and a recursion limit.
- Explain why reducers exist and what goes wrong without one.
- Add a checkpointer and use `interrupt_before` to pause an agent for human approval, then resume it from a fresh process.
- Port the same agent to the real `langgraph` library and match its behaviour.

## The Problem

A customer wants a refund that needs a person's approval. If your loop blocks on `input()`, the running process has to stay alive while the reviewer is away. A restart would lose both the conversation and the pending action.

Save the current state and the name of the next step after each transition. Now the graph can pause before a refund, wait hours, and resume from that point. To resume in another process or on another machine, both runs need access to the saved checkpoint.

## The Concept

| Part | What it is | In this lesson |
|------|------------|----------------|
| **State** | A dict every node reads | `{"messages": [...]}` |
| **Node** | A function `state -> partial update` | `model`, `tools` |
| **Reducer** | How an update merges into a key | `operator.add` appends messages; default overwrites |
| **Edge** | What runs next, fixed or computed | `tools_condition` routes to `tools` or `END` |
| **Checkpointer** | Saves state + next node after each step, per thread | `MemorySaver` |
| **Interrupt** | Stop before a node, return, resume later | `interrupt_before=("tools",)` |

Read the arrows as decisions about which function runs next.

| From | To | When |
|------|----|------|
| `START` | `model` | always |
| `model` | `tools` | the last message has tool calls |
| `model` | `END` | it doesn't |
| `tools` | `model` | always |

What if `tools` returns `{"messages": [tool_result]}`? Assigning that list would erase earlier turns. A **reducer** tells the graph how to combine updates for a particular key. For the conversation, append the new messages.

- In real LangGraph you attach it with `Annotated[list, operator.add]` or the built-in `add_messages`.
- When two nodes run in parallel in the same step, reducers are also how their updates combine.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: merge updates with reducers

```python
def _merge(self, state, update):
    merged = dict(state)
    for key, value in (update or {}).items():
        reducer = self.graph.reducers.get(key)
        merged[key] = reducer(merged[key], value) if reducer and key in merged else value
    return merged
```

### Step 2: run until END, with a budget

```python
while node != END:
    if node in self.interrupt_before and not resuming:
        return state                                  # paused
    if step >= limit:
        raise GraphRecursionError(...)
    state = self._merge(state, self.graph.nodes[node](state))
    step += 1
    node = self.graph.edges[node](state)
    self._save(thread, Checkpoint(step, state, node))
```

Each checkpoint records both the updated state and the next node to run. The local demo allows 25 steps before it raises an error.

LangGraph raises `GraphRecursionError` when the run reaches `recursion_limit`. Version 1.2.24 defaults to 10,007 steps, while older versions used 25. Choose a limit explicitly so a version change doesn't silently change your budget.

### Step 3: resume

Call `invoke(None, config)` with the same thread identifier. The runner loads that thread's latest checkpoint and starts at its saved `next` node. A fresh graph object can resume if it uses the same checkpoint store, as the test demonstrates.

### Step 4: the agent

```python
g = StateGraph(reducers={"messages": operator.add})
g.add_node("model", model).add_node("tools", tools)
g.add_edge(START, "model")
g.add_conditional_edges("model", tools_condition)
g.add_edge("tools", "model")
agent = g.compile(checkpointer, interrupt_before=("tools",))
```

### Step 5: run it

```text
paused before 'tools': lookup_order({"order_id": "A-1001"})
  human: approve
paused before 'tools': issue_refund({"order_id": "A-1001", "amount": 79.0})
  human: approve
answer: Done: I refunded $79.00 for your headphones (order A-1001).

checkpoints saved for thread 'customer-42': 5
  step 1: 2 messages, next -> tools
  step 2: 3 messages, next -> model
  step 3: 4 messages, next -> tools
  step 4: 5 messages, next -> model
  step 5: 6 messages, next -> __end__
```

For the demo, every tool batch pauses. In a refund service you might place the interrupt only on the refund path (Exercise 1). LangGraph also lets a tool node call `interrupt()` with the actual approval question.

### Step 6: the real library

`with_langgraph.py` builds the same agent with `langgraph`. The shape is nearly identical:

- a `TypedDict` state with `Annotated[list, operator.add]`
- `add_node`, `add_edge`, `add_conditional_edges`
- `compile(checkpointer=InMemorySaver(), interrupt_before=["tools"])`
- the config key moves to `{"configurable": {"thread_id": ...}}`

Run with `langgraph` 1.2.24:

```text
paused before ('tools',): lookup_order({"order_id": "A-1001"})
paused before ('tools',): issue_refund({"order_id": "A-1001", "amount": 79.0})
answer: Done: I refunded $79.00 for your headphones (order A-1001).
checkpoints saved: 7
```

Both implementations pause before the tool batch and finish with the same answer. Check these differences when comparing their checkpoint histories.

- LangGraph saves two more checkpoints than ours. Step −1 holds the raw input, and step 0 holds the state after `START` applied it.
- Its `get_state(cfg).next` is a tuple, because several nodes can run in the same step.

### Run the tests

```bash
python3 -m unittest -v
```

The tests cover:

- reducers and routing
- the recursion limit
- rejecting a node with no outgoing edge
- approval gating (no refund until the second approval)
- resuming from a new graph object

## Use It

| Our version | LangGraph | Notes |
|-------------|-----------|-------|
| `StateGraph(reducers=...)` | `StateGraph(StateTypedDict)` with `Annotated` reducers | `add_messages` also merges by message id |
| `tools_condition` | `langgraph.prebuilt.tools_condition` | Same routing rule |
| hand-written `tools` node | `ToolNode(tools)` | Runs calls, catches errors |
| `MemorySaver` | `InMemorySaver`, SQLite and Postgres savers | Pick a durable one for production |
| `interrupt_before` | `interrupt_before`, `interrupt_after`, `interrupt()` + `Command(resume=...)` | `interrupt()` pauses inside a node with a payload |
| `recursion_limit` | `recursion_limit` in config | Default 10,007 in 1.2.24 (25 in older releases): set it explicitly |
| one node per step | supersteps: parallel nodes per step | Reducers combine their updates |

When to reach for LangGraph:

- You need durable state.
- You need human-in-the-loop pauses.
- You want explicit control over a multi-step workflow.

For a short single-agent task, count the graph features you'll actually use. The Phase 3 loop takes less code to follow when you don't need saved state or branching.

## Ship It

`outputs/skill-langgraph-design.md` is a skill for designing a LangGraph agent. Before you write code, it has you:

1. List the state keys and their reducers.
2. Draw nodes and edges as a table.
3. Pick where to interrupt.
4. Choose a checkpointer.
5. Set the recursion limit.

## Exercises

1. **Easy.** Make `interrupt_before` pause only when the pending call is `issue_refund`. (Hint: split `tools` into `safe_tools` and `refund_tool` nodes and route between them.)
2. **Medium.** Add an `interrupt_after` option and use it to let a human edit the model's message before tools run.
3. **Medium.** Write a `JsonFileSaver` that appends checkpoints to a file per thread, then kill the process between approvals and resume.
4. **Hard.** Support parallel branches: let an edge return a list of nodes, run them in the same step, and merge their updates with the reducers. Show what happens to `messages` without a reducer.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| State graph | "Agent workflow" | Nodes that return partial state, plus edges that choose the next node |
| Reducer | "Annotated state" | A function that merges a node's update into one state key |
| Conditional edge | "Router" | A function from state to the next node name |
| Checkpointer | "Persistence" | Storage for the state and next node after each step, per thread |
| Thread | "Conversation id" | The key that groups one run's checkpoints |
| Interrupt | "Human in the loop" | Stopping before (or inside) a node so a person can look, then resuming |

## Further Reading

- [LangGraph documentation](https://langchain-ai.github.io/langgraph/)
- [LangGraph concepts: low-level (state, reducers, edges)](https://langchain-ai.github.io/langgraph/concepts/low_level/)
- [LangGraph concepts: persistence](https://langchain-ai.github.io/langgraph/concepts/persistence/)
- [LangGraph concepts: human-in-the-loop](https://langchain-ai.github.io/langgraph/concepts/human_in_the_loop/)
- [Malewicz et al., Pregel: a system for large-scale graph processing (2010)](https://dl.acm.org/doi/10.1145/1807167.1807184), the model behind LangGraph's supersteps
