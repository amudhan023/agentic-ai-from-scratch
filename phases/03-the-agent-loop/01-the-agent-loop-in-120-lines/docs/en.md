# The Agent Loop in 120 Lines

> An agent loop lets a model look something up, use the result in another tool, and answer when it has enough information.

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

How tall is Mount Everest in feet? Suppose your lookup tool knows the height in metres and your calculator knows the conversion.

A single model reply can give you a plausible number. To check where it came from, you'd like to see the height the lookup returned and the expression the calculator evaluated.

Phase 2 gave the model a way to request a tool. Here the second request depends on the first result. The model needs another turn after the lookup.

Your code runs the requested tool and adds its result to the conversation. It keeps doing this until the model answers or the run hits its step limit.

## The Concept

Follow the arrows once for the lookup and again for the calculation.

![The agent loop: the model thinks, a decision on whether it asked for tools, your code acts and observes, results are appended to a message buffer that only grows, and a step budget stops runaway loops](assets/agent-loop.svg)

### Think, act, observe

The model chooses what to do next. Your application owns the two steps that make the choice useful.

| Move | Who does it | What happens |
|------|-------------|--------------|
| **Think** | the model | Reads the whole message history. Then it either answers, or asks for one or more tools. |
| **Act** | your code | Finds each requested tool by name and runs it with the arguments the model gave. |
| **Observe** | your code | Adds each result to the history as a `tool` message, linked to the request by its call id. |

On the next turn, the transcript includes the earlier request and its result. The model can use the observed height in its calculation. You can inspect the same history to check whether it did.

Yao et al. called the pattern **ReAct** (2022). Alternating reasoning and action lets new evidence change the next decision.

### The five parts every loop needs

For this implementation, you need somewhere to keep the conversation, a way to run tools, and clear rules for ending a run.

1. **A message buffer that only grows.** The order is system, user, assistant, tool, assistant, tool, and so on. This history *is* the agent's working memory. The model has no other memory between turns.
2. **A tool registry.** This maps a name to a function. It also holds a JSON schema for each tool, so the model knows what it is allowed to call.
3. **A stop condition.** The most common one is "the model answered without asking for any tool." That answer is the final answer.
4. **A step budget.** Without a `max_steps` limit, a confused model can loop forever and burn through your tokens.
5. **An observation formatter.** Tool output must become a string, and that includes errors. Read the next section to see why this matters so much.

### Why errors are observations

A model may request an unknown tool, send invalid JSON, or supply a value of the wrong type.

If the application lets a bad argument end the run, the model never sees what failed. Return a short observation such as `"error: arguments were not valid JSON"` and the model can try a corrected call on its next turn.

The step budget still applies if the correction fails.

## Build It

Run the offline example in `code/main.py` and look for the point where the height changes units.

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

The lookup supplies the value in metres. The calculator returns a value in feet. Only then does the model give its final answer.

### Step 1: The tool registry

Register each tool once with `@registry.tool`. The decorator uses the signature for parameter names and types and the docstring for the description. The resulting JSON schema tells the model how to request the function.

```python
@registry.tool
def calculator(expression: str) -> float:
    """Evaluate an arithmetic expression like '2 * (3 + 4)'."""
```

The calculator parses an expression into a Python abstract syntax tree (AST). Its evaluator accepts numeric constants and selected arithmetic operators. Restricting the grammar matters because text from the model becomes input to a real function.

### Step 2: Calling tools safely

Follow a bad request through `ToolRegistry.call`. An unknown name, invalid JSON, or an exception from the tool becomes an `error: …` result. The loop can put that string in the history using the same path it uses for a successful calculation.

### Step 3: The loop itself

Here's where requests and results meet.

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

Save the assistant reply before looking for calls in it. A text-only reply ends this run. Otherwise execute each call, record its result, and ask the model again. The outer loop limits how many times you can do that.

Keep the original `tool_call_id` on every result. If one turn requests two tools, the ID tells the model which result belongs to which request.

### Step 4: The model is just a function

To `run_agent`, a model is a callable with the signature `llm(messages, schemas) -> message`. That small interface gives the tests and the live demo the same execution path.

- `scripted_llm(script)` replays a fixed list of assistant messages. It is deterministic and free, which makes it perfect for tests (see `code/test_main.py`).
- `openai_compatible_llm(base_url, model)` sends a real `POST /chat/completions` request using `urllib`. It works with Ollama, OpenAI, vLLM and LM Studio.

To try a real local model:

```bash
ollama pull llama3.2
AGENT_BASE_URL=http://localhost:11434/v1 AGENT_MODEL=llama3.2 python3 main.py
```

Passing in the model lets you switch from the scripted trace to a local server without changing how tools run.

### Step 5: Watch a small model fail

A smaller model may describe the request in its reply text. In the lesson author's run with `llama3.2` (3B), the reply was:

```text
think    {"name": "dictionary", "parameters": {"key": "Mount Everest height in feet", ...}}
stop: final_answer after 1 step(s)
```

Look for the actual `tool_calls` field. It's absent, so the loop accepts the text as a final answer. Even if the field had been present, the registry has no tool named `dictionary`.

Exercise 3 gives the model a chance to correct that format mistake.

### Run the tests

```bash
python3 -m unittest -v test_main
```

Six tests cover the happy path, observations being fed back in order, the step budget, every error path, schema generation, and calculator safety.

## Use It

When you read a framework trace, look for the point where a model reply leads to execution and where the result goes back to the model.

| Framework | Where the loop lives |
|-----------|----------------------|
| LangGraph | An `agent` node and a `tools` node with a conditional edge between them |
| OpenAI Agents SDK | `Runner.run()` loops until there is a final output or `max_turns` |
| Claude Agent SDK | The query loop runs tools and feeds results back until the turn ends |
| CrewAI / AutoGen | Each agent runs this loop; the framework passes messages between agents |

Once you can locate the loop, compare frameworks on features your application needs, such as saving a run or tracing a slow tool.

## Ship It

Load `outputs/skill-agent-loop.md` when building or reviewing another loop. Use its five-part checklist to follow one successful call and one failed call all the way back into the conversation.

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
