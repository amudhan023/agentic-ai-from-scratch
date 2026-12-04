# Subagents & Delegation

> A subagent can read several files in its own conversation and send a short, self-contained finding back to the parent.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** 15.02 · The core loop & tool registry; Phase 8 · Orchestrator–worker
**Time:** ~60 minutes

## Learning Objectives

- Build a `task` tool that runs a fresh agent and returns only its final answer.
- Define profiles: a description the parent reads, a system prompt, a read-only-by-default toolset, a step limit, and an optional model.
- Enforce limits: a depth limit, a shared token budget, the same permission hooks, and an honest `read_only` flag on `task`.
- Measure what delegation changes: the parent's context per call, and the total tokens spent.

## The Problem

You want to know which functions in `inventory/` change an argument in place. The answer might be a few lines, but finding it means reading several files.

Follow those file contents through a run with a single agent.

1. The agent lists the folder.
2. It reads four files.
3. Those files stay in context, and get re-sent on every later call.
4. By the time it starts the real job, a third of its context is finished files.

Phase 8 introduced the orchestrator–worker pattern. In this harness, the parent can hand off a focused lookup through one deliberately small interface.

- The parent calls one tool, `task`.
- It chooses from worker profiles you define ahead of time.
- Your code sets the tools, depth and budget available to each worker.
- The parent gets a short report and can carry on without keeping all the files the worker read.

## The Concept

### Parent and child

| | Parent | Child |
|-|--------|-------|
| Context | Its whole history | The system prompt plus the `prompt` argument. Nothing else. |
| Tools | All of them | The profile's toolset, and never `task` |
| Model | The configured one | The configured one, or the profile's (for example a cheaper one) |
| Steps | `max_steps` | `max_steps`, or the profile's smaller limit |
| Budget | Shared | Shared |
| Hooks | All of them | Whatever `child_hooks(profile)` returns. In 15.08 that is the tracer, a context manager and the same permissions. |
| Result | | `[explorer subagent: final_answer after 6 step(s), ~3,546 tokens]` followed by the answer |

The child gets its own system prompt and the task brief. Include the directory, the question and the kind of evidence the parent wants back. A reference like “that other file” only works if the brief names the file.

- The `task` tool's description says so.
- The child's system prompt says the parent sees only its final answer.

### Profiles

A profile describes the work a child can do and limits the tools it receives. Here’s how the built-in explorer is defined.

```python
Profile("explorer",
        "Searches and reads the workspace to answer a focused question. Read-only. ...",
        "You are an explorer subagent. ... Report concrete facts with file:line references, in under 120 words.")
```

Read the profile twice, first as the parent choosing a worker and then as the harness starting it.

1. **The description becomes part of the `task` tool's description.** That is how the parent model knows when to use it.
2. **`tools=None` means every read-only tool.** You name tools only when you want fewer, or when you want one with side effects.
3. **`task` is read-only only if every profile's toolset is read-only.** Plan mode (15.06) trusts that flag, so it has to be honest.

### Limits

| Limit | How it works |
|-------|--------------|
| No recursion | `task` is removed from child toolsets. The `Delegator` hook also blocks `task` at depth ≥ `max_depth`. |
| Shared budget | One `Budget` object. The child's tokens count against the parent's cap. |
| No escaping permissions | Pass the parent's `Permissions` in `child_hooks`. 15.08's `app.build` does this. |
| A failed child | It comes back as an error result with its stop reason and its partial answer. |

## Build It

```bash
cd code
python3 main.py
```

### Step 1: the Delegator is the tool and the hook

Before invoking the child, record who asked for it. The hook has access to the caller’s run ID and depth. The tool can pass both along when it builds the child and the tracer in 15.07 can link the two runs.

```python
def run(self, args):
    profile = self.profiles[args["agent"]]
    parent = self.caller
    child = Agent(profile.llm or self.llm, self.toolset(profile), system=profile.system + CHILD_RULES,
                  hooks=self.child_hooks(profile), max_steps=profile.max_steps, budget=self.budget,
                  name=profile.name)
    r = child.run(args["prompt"], depth=parent.depth + 1, parent_id=parent.run_id)
    head = f"[{profile.name} subagent: {r.stop_reason} after {r.steps} step(s), ~{r.usage.tokens:,} tokens]"
    return ToolResult(f"{head}\n{r.answer}", error=not r.ok)
```

Follow a call to `task` from its arguments back to the parent.

1. Look up the profile by the `agent` argument.
2. Build a new `Agent` with the profile's tools, prompt, limits and model.
3. Run it on the `prompt` argument, one level deeper than the parent.
4. Return one header line plus the final answer. The child's history is dropped.

The delegator also accumulates the child’s usage in `parent.meta["subagent_tokens"]`. This lets a run summary report the cost of work done out of sight of the parent.

### Step 2: the toolset

Build the child’s registry from its profile. Exclude `task` even when building a custom toolset, so the child cannot create another worker.

```python
def toolset(self, profile):
    if profile.tools is None:
        keep = lambda t: t.read_only and t.name != "task"
    else:
        keep = lambda t: t.name in profile.tools and t.name != "task"
    return self.registry.subset(keep)
```

If the explorer asks for an edit, its registry treats the request like any other unknown tool. The tool simply isn’t available in that run.

### Output

```text
  alone       main agent's context per call: [36, 82, 262, 615, 920, 1226, 1285]
              last call 1,285 tokens · total spent ~4,554 tokens (incl. subagents) · final_answer
  delegating  main agent's context per call: [36, 161, 219]
              last call 219 tokens · total spent ~4,081 tokens (incl. subagents) · final_answer

the task result the main agent got back:
  [explorer subagent: final_answer after 6 step(s), ~3,546 tokens]
  inventory/orders.py:6 add_line() appends to order['lines'] and returns the same dict, so it modifies its argument. ...
```

Compare the parent’s last input size first, then compare the totals across both agents.

1. **Alone, the context only grows.** Seven calls, ending at 1,285 tokens.
2. **Delegating, it stays small.** Three calls, ending at 219 tokens.
3. **The total drops only a little**, from ~4,554 to ~4,081. That isn't guaranteed. The child re-sends its own growing context too, and a subagent that does little work costs *more* than doing it inline.
4. **What delegation reliably buys is a clean parent context.** How much it saves in tokens depends on how much the parent does afterwards (exercise 4).
5. **The result is short.** One header line plus a few sentences with `file:line` references.

The second run shows what happens when a worker reaches the limits of its profile or budget.

```text
  explorer's tools: list_files, read_file, search
  it tried edit_file and task -> final_answer; tools it called: ['edit_file', 'task']
    [explorer subagent: final_answer after 2 step(s), ~208 tokens]
    I couldn't edit or delegate.

  shared budget of 1,500 tokens: [explorer subagent: budget after 4 step(s), ~1,805 tokens]
```

Watch where each limit takes effect.

1. **The explorer has three tools**, all read-only.
2. **It asked for `edit_file` and `task`.** Neither is in its registry, so both came back as "unknown tool" observations. It then answered honestly.
3. **The budget run went past 1,500 tokens** (it ended at ~1,805). The budget is checked *between* model calls, not inside one. A single call can overshoot. It stops the run at the next check.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Concern | Here | Elsewhere |
|---------|------|-----------|
| The tool | `task(agent, prompt)` | Claude Code's Task tool and custom subagents; OpenAI Agents SDK agents-as-tools |
| Worker types | `Profile(name, description, system, tools, max_steps, llm)` | Claude Code subagent files |
| Who has control | The parent keeps control | Agents SDK handoffs *transfer* control instead |
| Parallel workers | One at a time here | Phase 8 · Parallel fan-out, fan-in |

## Ship It

Use `outputs/skill-subagent-design.md` to decide when a lookup is large enough to delegate. Specify a brief the child can understand on its own, the tools it needs and the budget it shares with the parent.

## Exercises

1. **Easy.** Add a `tester` profile that can run `bash` only. What does that do to `task.read_only`, and to plan mode?
2. **Medium.** Run several `task` calls from one model reply in parallel threads, capped at three. What happens to the shared budget and to the trace order?
3. **Medium.** Give the explorer a cheaper model with `Profile.llm`. Measure quality against cost on five questions about this repo.
4. **Hard.** Write the break-even formula. The parent makes P more calls after delegating, and the child reads F tokens over S steps. Check it against the numbers above.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Subagent | "Child agent" | An agent run started by a tool call, with its own context, that returns only its answer |
| Profile | "Agent type" | A subagent's description, prompt, tools, limits and model |
| Brief | "The prompt" | The complete instructions a subagent gets. It sees nothing else. |
| Context isolation | "Fresh context" | The child's reads never enter the parent's history |
| Depth limit | "No recursion" | How many levels of subagents may exist. It is 1 here. |

## Further Reading

- [Anthropic, How we built our multi-agent research system](https://www.anthropic.com/engineering/built-multi-agent-research-system)
- [Claude Code, Subagents](https://docs.anthropic.com/en/docs/claude-code/sub-agents)
- [OpenAI Agents SDK, Multi-agent orchestration](https://openai.github.io/openai-agents-python/multi_agent/)
- [Cognition, Don't build multi-agents](https://cognition.ai/blog/dont-build-multi-agents)
