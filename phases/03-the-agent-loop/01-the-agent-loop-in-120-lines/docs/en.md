# The Agent Loop in 120 Lines

> An agent is a model in a while-loop with a toolbox. Everything else is scaffolding around that loop.

**Type:** Build
**Languages:** Python (stdlib only)
**Prerequisites:** Phase 2 · Tool Use & Function Calling
**Time:** ~60 minutes

## Learning Objectives

- Name the three moves of every agent turn (think, act, observe) and what breaks when one is missing.
- Implement a complete agent loop with a tool registry, step budget, and stop conditions using only the standard library.
- Turn every tool failure into an observation the model can recover from, instead of an exception that kills the run.
- Swap a scripted model for a real one (Ollama, OpenAI, or any OpenAI-compatible server) without touching the loop.

## The Problem

Let's start with a small question: "How tall is Mount Everest in feet?"

If you ask a plain language model, you get a confident sentence back. It might be right. It might also be off by a few hundred feet, because the model has to do the metre-to-feet conversion in its head. It cannot look anything up, and it cannot check its own arithmetic. All it can do is produce text.

In Phase 2 you fixed part of this. Tool calling lets the model *ask* for an action, for example "please run the calculator with this expression." But one tool call is still not an agent. Real tasks need several steps. Look something up. Compute with the result. Notice the answer looks strange. Try again.

So something has to sit between the model and the tools. It runs the tool the model asked for, hands the result back, and gives the model another turn. It repeats this until the job is done or the budget runs out.

That "something" is the agent loop. The core logic is about 40 lines, and every agent product you have used runs a version of it. Coding agents, research agents and browser agents all do.

## The Concept

Here is the whole idea in one picture. Read it from the model at the top, down through your code, and back up again.

![The agent loop: the model thinks, a decision on whether it asked for tools, your code acts and observes, results are appended to a message buffer that only grows, and a step budget stops runaway loops](assets/agent-loop.svg)

### Think, act, observe

Every turn of the loop has three moves. Two of them are done by your code, not by the model, and that surprises many people the first time.

| Move | Who does it | What happens |
|------|-------------|--------------|
| **Think** | the model | Reads the whole message history. Then it either answers, or asks for one or more tools. |
| **Act** | your code | Finds each requested tool by name and runs it with the arguments the model gave. |
| **Observe** | your code | Adds each result to the history as a `tool` message, linked to the request by its call id. |

After "observe", the loop goes back to "think". Now the model can see its own earlier reasoning *and* real results. Its next decision is based on facts, not on memory.

This pattern has a name: **ReAct** (Yao et al., 2022). The idea is to mix reasoning and actions, so each step can react to what the last step revealed.

### The five parts every loop needs

When you build one, you will find that every working loop has the same five parts. Here they are, with the reason each one exists:

1. **A message buffer that only grows.** The order is system, user, assistant, tool, assistant, tool, and so on. This history *is* the agent's working memory. The model has no other memory between turns.
2. **A tool registry.** This maps a name to a function. It also holds a JSON schema for each tool, so the model knows what it is allowed to call.
3. **A stop condition.** The most common one is "the model answered without asking for any tool." That answer is the final answer.
4. **A step budget.** Without a `max_steps` limit, a confused model can loop forever and burn through your tokens.
5. **An observation formatter.** Tool output must become a string, and that includes errors. Read the next section to see why this matters so much.

### Why errors are observations

Models make bad calls all the time. They use a wrong tool name, send broken JSON, or pass an argument of the wrong type.

Suppose your loop raises an exception when this happens. The run is over, and the user sees a stack trace. Now suppose your loop returns the string `"error: arguments were not valid JSON"` instead. In most cases the model reads it and fixes the call on the next turn.

So the rule is simple: treat every failure as information for the model, not as a crash.

## Build It

Everything lives in `code/main.py`. Run it first, then we will walk through how it works.

```bash
cd code
python3 main.py
```

```text
user      How tall is Mount Everest in feet?
  think    I need the height first.
  act      -> lookup({"topic": "Mount Everest height"})
  observe  <- 8849 metres
  think    Now convert metres to feet.
  act      -> calculator({"expression": "8849 * 3.28084"})
  observe  <- 29032.153159999998
  think    Mount Everest is 8,849 m, about 29,032 ft tall.

stop: final_answer after 3 step(s)
```

Look at the shape of that output. The agent did not guess. It looked up the height, then used a calculator for the conversion, then answered. That think, act, observe rhythm is exactly what we are about to build.

### Step 1: The tool registry

First, the model needs to know what tools exist. Writing a JSON schema by hand for each tool is boring and easy to get wrong. So the `@registry.tool` decorator reads the function's signature and docstring and builds the schema for us. Python type hints become JSON Schema types.

```python
@registry.tool
def calculator(expression: str) -> float:
    """Evaluate an arithmetic expression like '2 * (3 + 4)'."""
```

One design choice is worth noticing. The calculator walks the Python AST and only allows numbers and arithmetic operators. It never calls `eval()`. The reason is that tool arguments come from the model, and the model can be tricked by text it reads. Always treat them as untrusted input.

### Step 2: Calling tools safely

Next comes `ToolRegistry.call`. It handles three kinds of failure: an unknown tool name, arguments that are not valid JSON, and an exception raised inside the tool. All three come back as an `error: …` string. Nothing escapes as an exception. This is the "errors are observations" rule from above, written as code.

### Step 3: The loop itself

Now the part you came for. This is the whole agent:

```python
for step in range(1, max_steps + 1):
    reply = llm(messages, tools.schemas)            # think
    messages.append(reply)
    calls = reply.get("tool_calls") or []
    if not calls:                                   # stop: no action requested
        return Result(reply.get("content") or "", "final_answer", step, messages)
    for call in calls:                              # act, then observe
        fn = call["function"]
        observation = tools.call(fn["name"], fn.get("arguments", "{}"))
        messages.append({"role": "tool", "tool_call_id": call["id"], "content": observation})
return Result("", "max_steps", max_steps, messages)  # stop: budget spent
```

Read it top to bottom as a story. Ask the model. Save its reply. If it asked for no tools, we are done. If it did, run each tool and save each result. Then go around again. If we run out of steps, stop anyway.

Pay attention to `tool_call_id`. A model can request several tools in one turn. The id is how each result is matched back to the request that caused it.

### Step 4: The model is just a function

Notice that `run_agent` never asks where the replies come from. It accepts any callable with the shape `llm(messages, schemas) -> message`. That gives us two kinds of model:

- `scripted_llm(script)` replays a fixed list of assistant messages. It is deterministic and free, which makes it perfect for tests (see `code/test_main.py`).
- `openai_compatible_llm(base_url, model)` sends a real `POST /chat/completions` request using `urllib`. It works with Ollama, OpenAI, vLLM and LM Studio.

To try a real local model:

```bash
ollama pull llama3.2
AGENT_BASE_URL=http://localhost:11434/v1 AGENT_MODEL=llama3.2 python3 main.py
```

The loop code did not change at all. That is the payoff of passing the model in as a parameter.

### Step 5: Watch a small model fail

Be ready for this one, because it happens a lot. Small local models sometimes write the tool call *as plain text* instead of using the `tool_calls` field. When we ran this lesson against `llama3.2` (3B), the reply was:

```text
think    {"name": "dictionary", "parameters": {"key": "Mount Everest height in feet", ...}}
stop: final_answer after 1 step(s)
```

Two things went wrong. The model invented a tool called `dictionary`, and it wrote the call in the text. Our loop did exactly what we told it to do: there were no `tool_calls`, so it treated the reply as the final answer and stopped.

This is one of the most common real-world agent failures. Exercise 3 asks you to handle it.

### Run the tests

```bash
python3 -m unittest -v test_main
```

Six tests cover the happy path, observations being fed back in order, the step budget, every error path, schema generation, and calculator safety.

## Use It

Once you have written this loop yourself, the frameworks in Phase 9 stop looking like magic. Each one wraps the same loop in its own way:

| Framework | Where the loop lives |
|-----------|----------------------|
| LangGraph | An `agent` node and a `tools` node with a conditional edge between them |
| OpenAI Agents SDK | `Runner.run()` loops until there is a final output or `max_turns` |
| Claude Agent SDK | The query loop runs tools and feeds results back until the turn ends |
| CrewAI / AutoGen | Each agent runs this loop; the framework passes messages between agents |

Choosing a framework then becomes a practical question. Do you need checkpointing? Tracing? A nicer API? It is no longer a question about what happens inside.

## Ship It

`outputs/skill-agent-loop.md` is a skill your coding agent can load. It explains the loop and helps generate a correct, tested implementation in any language. The five parts and the "errors are observations" rule are already built in.

## Exercises

1. **Easy.** Add a `max_tool_calls_per_step` limit. When the model asks for more calls than allowed, what should the loop tell it about the calls it skipped?
2. **Medium.** Add a `finish(answer)` tool, and stop when the model calls it, instead of stopping when there are no tool calls. Which design ends a run too early by mistake more often? Explain why.
3. **Medium.** Detect a tool call written as JSON inside `content` (see Step 5). Feed back an observation such as `"error: call tools with tool_calls, not text"` and give the model another turn. Test it with a scripted reply.
4. **Hard.** Record wall-clock time and token usage for each step in `Result`, and print a cost table at the end. Which step was the most expensive in your Ollama run?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Agent | "Autonomous AI" | A loop. The model thinks, asks for tools, sees the results, and repeats until it stops. |
| ReAct | "Reason and act" | Mixing reasoning with tool calls, so each step reacts to real observations. |
| Observation | "Tool result" | The string form of a tool's output (or error), added to the history as a `tool` message. |
| Stop condition | "When it's done" | A reply with no tool calls, a `finish` tool, a step budget, or a guardrail. |
| Step budget | "Max iterations" | A hard limit on turns. It turns an infinite loop into a clean `max_steps` stop. |

## Further Reading

- [Yao et al., *ReAct: Synergizing Reasoning and Acting in Language Models* (2022)](https://arxiv.org/abs/2210.03629)
- [Anthropic, *Building Effective Agents* (2024)](https://www.anthropic.com/research/building-effective-agents)
- [OpenAI, Function calling guide](https://platform.openai.com/docs/guides/function-calling)
- [Ollama, OpenAI compatibility](https://github.com/ollama/ollama/blob/main/docs/openai.md)
