# The Core Loop & Tool Registry

> Let the loop decide when to take another step, the registry handle tool calls, and hooks inspect or change what happens between them.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** 15.01 · Why build a harness; Phase 3 · The agent loop in 120 lines
**Time:** ~70 minutes

## Learning Objectives

- Build a tool registry that infers schemas from Python functions, validates arguments, and turns every failure into an observation.
- Build workspace file tools with a path jail, paging, and read-before-edit.
- Write the harness loop with five hook points, a shared token budget, and six stop reasons.
- Show that the loop survives an unknown tool, broken JSON, a missing argument, a path escape, and a repeating model.

## The Problem

Your inventory agent requests a tool you don’t have. Where should you turn that mistake into a useful reply? In 15.01, an unknown tool or malformed JSON stopped the whole run, while fifty identical file listings passed without comment.

An argument error and a repeating run need different fixes. Giving each fix a place makes the loop easier to extend.

Use three pieces with distinct responsibilities.

- **The loop** owns the order of operations and the stop conditions.
- **The registry** owns everything about calling a tool.
- **Everything else** (context, permissions, tracing) gets a **hook**: a defined place in the step where it's called.

This separation lets lessons 15.03 through 15.07 add context, permissions and tracing around the same loop.

## The Concept

![One step of the loop: messages, before_model, the model call, after_model, then for each tool call before_tool, registry.call, after_tool and append; plus the stop reasons](assets/hook-points.svg)

### The five hook points

| Hook | Called | Can | Used by |
|------|--------|-----|---------|
| `before_model(state, messages)` | Before each model call | Rewrite history | Context manager (15.03) |
| `after_model(state, reply)` | After each reply | Observe | Tracer (15.07), CLI printer |
| `before_tool(state, name, args)` | Before each tool call | Block it: the returned string becomes the observation | Permissions (15.06), subagent depth (15.05) |
| `after_tool(state, name, args, result)` | After each call | Rewrite the result | Tracer, redaction |
| `on_end(state, result)` | When the run ends | Observe | Tracer |

Two details matter when you combine several hooks.

- Any hook can raise `StopRun(reason)` to end the run cleanly.
- Hooks run in list order, and the first `before_tool` that blocks wins. That's why the tracer goes first: it should see calls even when permissions block them.

### Stop reasons

Read the reason stored on the run before treating its last message as a result. The table covers the built-in cases and a hook-requested stop.

| Reason | When |
|--------|------|
| `final_answer` | The model replied without tool calls |
| `max_steps` | The step limit was reached |
| `budget` | The shared token budget ran out (subagents draw on it too, from 15.05) |
| `repeated_call` | The same tool with the same arguments, three times |
| `model_error` | The model call failed: HTTP error, timeout, bad reply |
| anything | A hook raised `StopRun` |

With the default limit of three identical calls, the second successful occurrence gets a note in its observation. That gives the model a chance to change course before the next occurrence ends the run.

### What the registry guarantees

For the failure cases below, the registry returns an error observation. The next model call can then use the explanation to choose a different tool or correct an argument.

| Failure | Observation the model gets |
|---------|----------------------------|
| Unknown tool | `error: unknown tool 'grep'. Available: ...` |
| Invalid JSON | `error: arguments were not valid JSON (Expecting ',' delimiter): ...` |
| Missing, unknown or wrong-type argument | `error: missing required argument(s): path` |
| Tool raises | `error: ValueError: '../../../etc/passwd' is outside the workspace` |
| Huge output | Head and tail kept, `[... 12,345 characters cut ...]` in between |

## Build It

```bash
cd code
python3 main.py          # scripted
python3 main.py --real   # with AGENT_BASE_URL / AGENT_MODEL
```

### Step 1: tools and schemas (`harness/tools.py`)

A tool description is part of the model’s input. Infer the JSON Schema from the Python function so a change to a parameter also changes the description of how to call it.

Along with its name, description, schema and callable, a `Tool` carries three pieces of information other parts of the harness will need.

- `read_only`: plan mode and explorers rely on it.
- `source`: `builtin`, `mcp:<server>`, or `subagent`.
- `match_arg`: the argument that permission rules match against.

```python
@registry.tool(read_only=True)
def read_file(path: str, offset: int = 1, limit: int = 200) -> str:
    """Read a text file with line numbers.

    path: file relative to the workspace root
    """
```

Look at where `schema_from_function` gets each piece of the schema.

1. Parameters without defaults are required.
2. Annotations become JSON types, including string annotations from `from __future__ import annotations`.
3. `name: text` lines in the docstring become descriptions.

### Step 2: call safely

Follow a call through the registry before it reaches a Python function. Every registered tool gets the same argument checks here. Its implementation still owns checks specific to the operation.

```python
def call(self, name, args) -> ToolResult:
    tool = self.tools.get(name)
    if tool is None:
        return ToolResult(f"error: unknown tool {name!r}. Available: ...", True)
    parsed, err = parse_args(args)
    if err is None:
        err = validate(parsed, tool.parameters)
    if err:
        return ToolResult(f"error: {err}", True)
    try:
        out = tool.fn(parsed)
    except Exception as e:
        return ToolResult(f"error: {type(e).__name__}: {e}", True)
    return ToolResult(self.clip(out))
```

These checks cover top-level required and unknown keys, types and enum values. Rejecting a bad argument here gives the model a chance to correct it before a tool opens or changes a file.

### Step 3: workspace tools (`harness/builtin_tools.py`)

Now look inside the file tools. Even a request with the right argument types needs a valid workspace path and an edit that matches the file.

1. **Path jail.** Every path goes through `Workspace.resolve`. It resolves first, then checks the result is inside the root. Resolving first defeats both `../` and symlinks that point out.
2. **Paging.** `read_file` numbers lines and takes `offset` and `limit`, so a long file never arrives whole.
3. **Read before edit.** `edit_file` replaces one exact, unique snippet, and only in a file the agent has read in this run. Phase 10 used the same rule, for the same reason: the model edits what it has seen, not what it imagines.

### Step 4: the loop (`harness/loop.py`)

Follow one model response down the loop. Each `for h in self.hooks` gives another component a chance to observe the step or influence what happens next.

```python
while state.step < self.max_steps:
    if self.budget.exhausted:
        reason = "budget"; break
    state.step += 1
    for h in self.hooks:
        messages = h.before_model(state, messages)
    reply = self.llm(messages, self.tools.schemas())
    self._count(state, messages, reply)          # provider usage if reported, else an estimate
    for h in self.hooks:
        h.after_model(state, reply)
    messages.append(reply)
    if not reply.get("tool_calls"):
        reason, answer = "final_answer", reply["content"]; break
    for c in reply["tool_calls"]:
        messages.append(self._act(state, c, seen))   # before_tool -> registry.call -> after_tool
    if any(n >= self.repeat_limit for n in seen.values()):
        reason = "repeated_call"; break
```

The parent and child can charge the same `Budget` object in 15.05. When available, the code uses the provider’s `usage` fields. Otherwise it estimates one token for every four characters.

### Output

Watch the scripted model recover from four bad requests and then inspect the inventory code.

```text
5 tools: list_files, read_file, search, write_file, edit_file

task: What does restock() in this project do, and is there anything wrong with it?
  think   Let me grep for it.
  error   grep({"pattern": "restock"}) -> error: unknown tool 'grep'. Available: edit_file, list_files, read_file, search, write_file
  error   search({}) -> error: arguments were not valid JSON (Expecting ',' delimiter): {"pattern": "def restock"
  error   read_file({}) -> error: missing required argument(s): path
  error   read_file({"path": "../../../etc/passwd"}) -> error: ValueError: '../../../etc/passwd' is outside the workspace
  ok      search({"pattern": "def restock"}) -> inventory/stock.py:4: def restock(levels: dict, item: str, qty: int) -> dict:
  ok      read_file({"path": "inventory/stock.py"}) -> 1  """Stock levels for a small shop. Levels are plain dicts: {item: quantity}."""

answer: restock() returns a copy of the levels with `new[item] = qty` (inventory/stock.py:9). That replaces the existing quantity instead of adding to it, so restocking 2 apples onto 3 gives 2, not 5.
stop: final_answer after 7 steps · 6 tool calls · ~1,346 tokens

stop reasons, one run each:
  final_answer   after 1 step(s)
  max_steps      after 3 step(s)
  repeated_call  after 3 step(s)
  budget         after 4 step(s)
  model_error    after 1 step(s)   (scripted model ran out of replies)
```

Read the error lines alongside the final stop reason.

1. **Four errors, no crash.** Unknown tool, broken JSON, missing argument and a path escape each came back as an `error:` line. The model read them and moved on.
2. **The path jail held.** `../../../etc/passwd` was refused with `is outside the workspace`.
3. **The run still finished.** After the four errors, the model searched, read the file, and found the real bug: `restock()` replaces the quantity instead of adding to it.
4. **The stop line is a record.** `final_answer after 7 steps · 6 tool calls · ~1,346 tokens` says why it ended and what it cost.
5. **The second block shows every stop reason once.** Each one comes from a separate scripted run.

#### With a real model

In the original `--real` run against llama3.2 (3B, via Ollama), the model listed the files once and answered without opening `stock.py`. Compare its response with the implementation.

```text
  ok      list_files({"pattern": "*.py"}) -> inventory/__init__.py

answer: The `restock()` function in the provided project is used to update the quantity of an item in the inventory. ...
2.  No validation for negative quantities: The function allows any value to be passed as the new quantity, ...
stop: final_answer after 2 steps · 1 tool calls · ~880 tokens
```

The file already rejects non-positive quantities. Its actual defect is that restocking replaces the quantity when it should add to it.

The loop can record a final answer even if the model skipped a necessary read. In 15.07, evals check the outcome. In 15.08, the harness runs its own verification command.

### Run the tests

```bash
python3 -m unittest -v
```

The 16 tests exercise the following behaviours.

- schema inference;
- every failure the registry turns into an observation;
- clipping;
- the path jail, including a symlink escape;
- paging, and read-before-edit;
- matching tool-call ids;
- every stop reason;
- a shared budget that uses reported usage;
- hooks that block and stop;
- continuing a conversation from history.

## Use It

| Concern | Here | Production equivalents |
|---------|------|------------------------|
| Schema from a function | `schema_from_function` | OpenAI Agents SDK `@function_tool`, Pydantic AI tools, LangChain `@tool` |
| Errors as observations | `ToolRegistry.call` | Most SDKs return tool errors to the model by default; check yours |
| Hook points | `Hook` | Claude Code hooks (`PreToolUse`, `PostToolUse`), LangGraph nodes, SDK lifecycle hooks |
| Stop conditions | `max_steps`, `Budget`, `repeat_limit` | `max_turns` in the Agents SDKs, recursion limits in LangGraph |

## Ship It

Use `outputs/skill-harness-core.md` to review another loop. Look for the place that owns each stop condition and trace a failing tool call until you can see the observation the model receives.

## Exercises

1. **Easy.** Add a `stop_reason` of `empty_reply` for a reply with no content and no tool calls. Should it stop or retry once?
2. **Medium.** Run independent tool calls from one reply in parallel with a thread pool, but keep the results in the original order. Which hooks need to be thread-safe?
3. **Medium.** `validate` checks only the top level of a schema. Extend it to nested objects and arrays of objects, then write a test with an MCP-style schema that has a nested `filter` object.
4. **Hard.** Add retries for `model_error` with exponential backoff, but only for errors worth retrying (429, 5xx, timeouts), never for 400 or 401. Put it where it belongs. Is that the loop, `llm.py`, or a wrapper LLM?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Tool registry | "The tools list" | Name → tool, with schemas for the model and one safe way to call |
| Hook | "Middleware" | A function the loop calls at a fixed point, able to rewrite, block, record or stop |
| Path jail | "Sandboxing paths" | Resolving every path and refusing anything outside the workspace root |
| Stop reason | "Why it ended" | The recorded cause of the end of a run, from a fixed set |
| Budget | "Token limit" | A shared counter that ends the run when spent, across subagents too |

## Further Reading

- [JSON Schema reference](https://json-schema.org/understanding-json-schema/reference)
- [OpenAI, Function calling guide](https://platform.openai.com/docs/guides/function-calling)
- [Anthropic, Tool use overview](https://docs.anthropic.com/en/docs/build-with-claude/tool-use/overview)
- [Claude Code hooks](https://docs.anthropic.com/en/docs/claude-code/hooks)
