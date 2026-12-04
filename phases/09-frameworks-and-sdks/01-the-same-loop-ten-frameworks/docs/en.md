# The Same Loop, Ten Frameworks

> Follow one shopping request through three implementations to see where each framework puts the model call, tool dispatch and stopping decision.

**Type:** Learn
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 3 · The agent loop in 120 lines; Phase 3 · The loop as a graph; Phase 8 · Orchestrator–worker
**Time:** ~40 minutes

## Learning Objectives

- Write the same agent as a raw loop, a graph and a declarative agent object, and show the three produce identical traces.
- Explain the four questions that place any framework: who owns the loop, how tools are declared, where state lives, how agents collaborate.
- Map ten popular frameworks onto those four questions.
- Read a framework's quickstart and find the loop, the tool dispatcher and the stop condition.

## The Problem

Suppose a shopping agent returns the wrong total. A framework's quickstart might tell you to inspect a graph, a runner or a crew. You still need to find who picked the tool, which arguments went into it, and what happened to the result.

Use the pieces you've built to read unfamiliar code. Phase 3 supplied the loop and tool dispatcher, Phase 4 covered context and memory, and Phase 8 introduced handoffs and orchestrators. A new framework can give each piece a different name.

## The Concept

Start by following one turn. Look for the step that hands a tool result back to the model.

| Step | Raw loop (Phase 3) | What frameworks call it |
|------|--------------------|-------------------------|
| Send messages + tool schemas | `llm(messages, schemas)` | model client, LLM, provider |
| Model asks for tools | `reply["tool_calls"]` | tool calls, function calls, actions |
| Run them, catch errors | `run_tool(name, args)` | tool executor, ToolNode, dispatcher |
| Append results | `messages.append(...)` | history, state, memory, context |
| Stop | no tool calls, or turn budget spent | final output, END, termination condition, `max_turns` |

With that loop in view, use these four questions to compare frameworks.

| Question | Options you'll see |
|----------|--------------------|
| **Who owns the loop?** | You (a graph you draw), a Runner object, a team or crew, or a whole harness like Claude Code |
| **How are tools declared?** | Decorated functions, tool classes, schemas from type hints, MCP servers |
| **Where does state live?** | A messages list, typed state with checkpoints, sessions, a workflow context |
| **How do agents collaborate?** | Handoffs, agents-as-tools, subgraphs, group chats, crews, subagents |

The three versions below move the same decisions to different places in your program.

| Style | You write | The framework runs | Examples |
|-------|-----------|--------------------|----------|
| Raw loop | the while-loop | nothing | Phase 3, or no framework at all |
| Graph | nodes and routing functions | the graph executor | LangGraph, LlamaIndex Workflows |
| Declarative agent | an `Agent(name, instructions, tools)` | a `Runner` with the loop inside | OpenAI Agents SDK, Pydantic AI, CrewAI, Google ADK |

![The same five loop steps in three styles: in a raw loop you write all of them, in a graph you write the model node, tool node and routing, and in a declarative agent the framework runs all of them](assets/who-owns-the-loop.svg)

## Build It

```bash
cd code
python3 main.py
```

Run the shopping task three ways. Keep the model replies fixed and compare the traces, including intermediate tool calls.

### Step 1: one set of tools, one dispatcher

```python
def run_tool(name: str, raw_args: str) -> str:
    if name not in TOOLS:
        return f"error: unknown tool {name!r}"
    try:
        return TOOLS[name](**json.loads(raw_args or "{}"))
    except Exception as exc:
        return f"error: {type(exc).__name__}: {exc}"
```

Follow one request from the model to a Python function and back into the conversation.

1. Look the tool up.
2. Parse the arguments.
3. Call it.
4. Turn failures into text the model can read (Phase 2 · Tool errors as observations).

### Step 2: the raw loop

```python
def loop_style(task, llm, max_turns=6):
    messages = [{"role": "system", "content": SYSTEM}, {"role": "user", "content": task}]
    for _ in range(max_turns):
        reply = llm(messages, SCHEMAS)
        messages.append(reply)
        if not reply.get("tool_calls"):
            break
        messages += tool_messages(reply)
    return messages
```

### Step 3: the same loop as a graph

```python
g.nodes["model"] = lambda s: {"messages": s["messages"] + [llm(s["messages"], SCHEMAS)], "turns": s["turns"] + 1}
g.nodes["tools"] = lambda s: {"messages": s["messages"] + tool_messages(s["messages"][-1])}
g.routes["model"] = lambda s: "tools" if s["messages"][-1].get("tool_calls") and s["turns"] < max_turns else "END"
g.routes["tools"] = lambda s: "model"
```

Compare the routing function with `if not reply.get("tool_calls"): break` in Step 2. Both decisions send a request to the tools or end the run. LangGraph exposes the same choice through `tools_condition` (Lesson 2).

### Step 4: the same loop behind an Agent object

```python
shopper = Agent("shopper", SYSTEM, tools=[price, multiply_add])
Runner.run(shopper, task, llm, max_turns)
```

Here `Runner.run` owns the loop. Your code supplies the agent's description and tools. You'll see versions of this arrangement in the OpenAI Agents SDK (Lesson 3), Pydantic AI (Lesson 8) and CrewAI (Lesson 5).

### Step 5: compare the traces

```text
task: What do 3 notebooks and 2 pens cost in total?

  call price({"item": "notebook"})
  call price({"item": "pen"})
    -> 4.50
    -> 1.25
  call multiply_add({"a": 3, "b": 4.5, "c": 2, "d": 1.25})
    -> 16.00
  answer: 3 notebooks and 2 pens cost $16.00.

same trace from raw loop, graph, declarative agent: True
```

Compare all three traces line by line. Each version receives the same model replies, dispatches the same tool calls and reaches the same answer. What changed is where you'd look to debug one step.

### Step 6: the concept map

```text
framework            owns the loop                        tools                            state                        multi-agent
LangGraph            your graph (nodes + edges)           @tool / ToolNode                 typed state + checkpointer   subgraphs
OpenAI Agents SDK    Runner.run                           @function_tool                   sessions                     handoffs, agents as tools
Claude Agent SDK     the Claude Code harness              built-in tools + MCP             sessions on disk             subagents
CrewAI               Crew.kickoff (process)               @tool / BaseTool                 task outputs, memory         crews of roles
AutoGen AgentChat    team / group chat                    FunctionTool or plain functions  message history              group chats
LlamaIndex           AgentWorkflow / FunctionAgent        FunctionTool, QueryEngineTool    workflow Context             multi-agent workflows
Pydantic AI          agent.run                            @agent.tool + RunContext         deps + message history       delegation via tools
Google ADK           Runner + LlmAgent                    Python functions                 session service              sub_agents
smolagents           CodeAgent / ToolCallingAgent         @tool                            memory steps                 managed agents
Vercel AI SDK (TS)   generateText with a stop condition   tool() + zod schema              messages array               you compose it
```

Use the table to locate familiar responsibilities. The following lessons rebuild selected frameworks' core behavior with the standard library so you can inspect each decision.

### Run the tests

```bash
python3 -m unittest -v
```

The tests check three things:

- The three styles produce identical traces.
- All three respect the turn budget.
- A declarative agent only exposes its own tools.

## Use It

When you meet a new framework, find these five things in its quickstart before you write any code:

| Find | Typical name | Why it matters |
|------|--------------|----------------|
| The loop | `Runner.run`, `graph.invoke`, `crew.kickoff`, `team.run` | This is where retries, budgets and stop conditions live |
| The stop condition | `max_turns`, `recursion_limit`, termination conditions | Every runaway agent bill starts here |
| The tool executor | `ToolNode`, tool decorators | Does it turn errors into observations, or raise? |
| The state | messages, state schema, session, context | What survives a crash, and what fills the context |
| The trace | tracing hooks, callbacks, event streams | You'll need it the first time something goes wrong (Phase 11) |

## Ship It

`outputs/skill-framework-concept-map.md` is a skill that reads an unfamiliar framework's docs or code and fills in the five-row map above: loop owner, stop condition, tool executor, state and tracing hooks, with the file or doc link for each.

## Exercises

1. **Easy.** Add a fourth style: a recursive function with no loop at all. Make it pass the identical-trace test.
2. **Medium.** Add a `before_tool` hook to all three styles that blocks `multiply_add` when any argument is negative. Where did the hook have to go in each style?
3. **Medium.** Pick one framework from the table you haven't used. Find its loop, stop condition and tool executor in its source code, and write down the file and line for each.
4. **Hard.** Stream events from all three styles (`model_start`, `tool_call`, `tool_result`, `final`) and show they emit identical event sequences.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Runner | "The agent runtime" | The object that owns the model–tools loop for a declared agent |
| Graph | "Agent workflow" | Nodes that update shared state, plus functions that pick the next node |
| Declarative agent | "An agent" | A config object (name, instructions, tools) with no loop of its own |
| Stop condition | "Termination" | The rule that ends the loop: no tool calls, a budget, or a special output |
| Harness | "Agent framework" | Everything around the model: loop, tools, context, permissions, tracing |

## Further Reading

- [Anthropic, Building effective agents (2024)](https://www.anthropic.com/engineering/building-effective-agents)
- [LangGraph documentation](https://langchain-ai.github.io/langgraph/)
- [OpenAI Agents SDK documentation](https://openai.github.io/openai-agents-python/)
- [Claude Agent SDK overview](https://docs.claude.com/en/api/agent-sdk/overview)
- [Pydantic AI documentation](https://ai.pydantic.dev/)
- [Google Agent Development Kit](https://google.github.io/adk-docs/)
- [Hugging Face smolagents](https://huggingface.co/docs/smolagents/index)
