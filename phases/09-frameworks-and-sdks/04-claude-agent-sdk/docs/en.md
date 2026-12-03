# Claude Agent SDK

> With the Claude Agent SDK, your program receives a stream from Claude Code and sets the permissions for the tools it can use.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only; optional `with_claude_agent_sdk.py` needs `claude-agent-sdk` and Claude Code)
**Prerequisites:** Phase 9 · The same loop, ten frameworks; Phase 2 · Human approval gates; Phase 7 · Build an MCP server from scratch
**Time:** ~50 minutes

## Learning Objectives

- Explain what changes when the framework is a full harness rather than a loop library.
- Implement layered permissions: hooks, deny and allow rules, permission modes and a `can_use_tool` callback.
- Add an in-process custom tool exposed as `mcp__<server>__<tool>`.
- Stream a run as typed messages (`system` init, `assistant`, `user` tool results, `result`) and resume a session by id.

## The Problem

A repository agent needs to read the README, make an edit and sometimes run a shell command. Feeding it a filename is easy. Confining it to the right files, applying changes precisely, handling timeouts and preventing unintended side effects takes more work. Phase 10 builds those pieces.

Here Claude Code supplies the harness, including `Read`, `Write`, `Edit`, `Glob`, `Grep`, `Bash`, sessions and context compaction. Decide which operations can proceed automatically, which need approval and which the runtime should always refuse.

## The Concept

Start at `query(prompt, options)`. Your program reads the returned message stream. The SDK starts the Claude Code CLI as a subprocess and communicates over standard input and output. Its tools use the working directory you specify with `cwd`.

The stream has four message types:

| Message | When | Carries |
|---------|------|---------|
| `system` (subtype `init`) | First | session id, available tools, MCP servers |
| `assistant` | Each model turn | text blocks and `tool_use` blocks |
| `user` | After tools run | `tool_result` blocks, including denials |
| `result` | Last | `success` or an error subtype, turn count, cost, session id |

Trace a tool request through the local permission checks in order. An earlier decision can settle it before the callback runs.

| Order | Layer | Example | Can do |
|-------|-------|---------|--------|
| 1 | `PreToolUse` hook | block `rm -rf` in `Bash` | deny (or rewrite input) |
| 2 | `disallowed_tools` | `["WebFetch"]` | deny |
| 3 | `allowed_tools` | `["Read", "Glob", "Grep"]` | allow without asking |
| 4 | `permission_mode` | `acceptEdits`, `plan`, `bypassPermissions` | allow edits, allow nothing but reads, allow all |
| 5 | `can_use_tool` callback | ask a human in your UI | allow or deny |

The real SDK also processes hooks first, gives deny rules precedence over allows, and consults the callback last. Check the ordering for your SDK version. A `CanUseToolShadowedWarning` means another rule has already decided a request you expected the callback to handle.

Declare a tool with `@tool`, then register it using `create_sdk_mcp_server`. That MCP server lives in your Python process. In `allowed_tools` use the complete name the agent sees, `mcp__<server>__<tool>`.

## Build It

```bash
cd code
python3 main.py
```

The temporary workspace contains a `README.md` and a `build/` directory. One request asks for a version edit, a word count and cleanup. These steps let you see several permission decisions in a single run.

### Step 1: built-in tools in a jail

```python
def path(self, p):
    full = (self.root / p).resolve()
    if full != self.root and self.root not in full.parents:
        raise PermissionError(f"{p!r} is outside the workspace")
    return full
```

Before replacing anything, `Edit` requires `old_string` to occur exactly once. A second match leaves the intended change ambiguous. Phase 10 · Lesson 2 explores this rule in more detail.

### Step 2: decide, layer by layer

```python
def decide(options, name, args):
    denied = run_hooks(options, "PreToolUse", {"tool_name": name, "tool_input": args})
    if denied: return False, ..., "PreToolUse hook"
    if name in options.disallowed_tools: return False, ..., "disallowed_tools"
    if name in options.allowed_tools: return True, "", "allowed_tools"
    # permission_mode, then can_use_tool, else deny
```

Log the deciding layer with the result. A hook denial sends you back to the policy, while a user's denial records a choice made during this run.

### Step 3: a custom tool

```python
@tool("word_count", "Count the words in a file in the workspace.", {"file_path": "string"})
def word_count(args):
    return {"content": [{"type": "text", "text": str(n)}], "is_error": n < 0}

mcp_servers={"docs": create_sdk_mcp_server("docs", [word_count])}
```

### Step 4: stream the run

```text
[init] session c4f723e6… tools: Read, Write, Edit, Glob, Grep, Bash, mcp__docs__word_count
[assistant] Let me find the README.
[tool_use] Glob {"pattern": "*.md"}
[result] (allowed_tools) README.md
[tool_use] Read {"file_path": "README.md"}
[result] (allowed_tools)    1	# Shop
[tool_use] Edit {"file_path": "README.md", "old_string": "version 1.0", "new_string": "version 1.1"}
[result] (can_use_tool) edited README.md
[tool_use] mcp__docs__word_count {"file_path": "README.md"}
[tool_use] Bash {"command": "rm -rf build"}
[result] (allowed_tools) 10
[result] (PreToolUse hook) ERROR Permission denied (PreToolUse hook): destructive command blocked: rm -rf build
[assistant] Bumped README to version 1.1 (10 words). I didn't delete build/: that was blocked.
[result] success after 5 turns

asked the human about: ['Edit']
README now: 'This is version 1.1 of the shop service.'
build/ still exists: True
```

Read the run in four parts:

- Reads ran freely.
- The edit went to the human callback.
- The custom tool was pre-approved.
- The hook stopped the destructive command.

The runner returns the refusal as a tool result. The model can then explain which work it completed and which step the policy blocked.

### Step 5: resume a session

Take the final `session_id` and pass it as `Options(resume=sid)` to continue with the earlier conversation. Claude Code stores session data on disk under its config directory. Use `fork_session` when you need a separate continuation from that history.

### Step 6: the real SDK

`with_claude_agent_sdk.py` sets up the same policy on `claude-agent-sdk` 0.2.187:

```python
ClaudeAgentOptions(
    allowed_tools=...,
    permission_mode="default",
    can_use_tool=...,
    hooks={"PreToolUse": [HookMatcher(matcher="Bash", hooks=[...])]},
    mcp_servers={"docs": create_sdk_mcp_server(...)},
)
```

A full run starts Claude Code and costs tokens, so it isn't part of this lesson's offline output. Its `--check` mode calls the pieces we wrote, without a model:

```text
word_count: {'content': [{'type': 'text', 'text': '10'}]}
hook on 'rm -rf build': {'hookSpecificOutput': {'hookEventName': 'PreToolUse', 'permissionDecision': 'deny', 'permissionDecisionReason': 'destructive command blocked: rm -rf build'}}
hook on 'ls': {}
options built: ClaudeAgentOptions ['Read', 'Glob', 'Grep', 'mcp__docs__word_count']
```

Read the real hook's return value. `PreToolUse` returns `hookSpecificOutput` with `permissionDecision: "deny"` and a reason to block the action. An empty dictionary lets the remaining checks decide.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Need | Claude Agent SDK |
|------|------------------|
| One-shot task | `query(prompt=..., options=...)` |
| Multi-turn conversation in one process | `ClaudeSDKClient` |
| Read-only exploration | `permission_mode="plan"` or `allowed_tools` with only read tools |
| Trusted automation in a sandbox | `permission_mode="acceptEdits"`, or `bypassPermissions` only inside a container |
| Block patterns | `PreToolUse` hooks |
| Audit every action | `PostToolUse` hooks |
| Ask a human | `can_use_tool` |
| Your own tools | `@tool` + `create_sdk_mcp_server`, or any external MCP server |
| Specialist subagents | `agents={...}` with `AgentDefinition` |
| Budgets | `max_turns`, `max_budget_usd` |

**When to pick it.** Choose the Agent SDK when your agent's job looks like Claude Code's: working in files and a shell, with strong built-in tools. Choose a loop library (Lessons 3 and 8) when your tools are business APIs and you want full control of every model call.

## Ship It

`outputs/skill-claude-agent-sdk-permissions.md` is a skill for writing a permission policy for a Claude Agent SDK app. It walks you through:

1. Classifying every tool as free, ask or never.
2. Choosing a permission mode.
3. Writing `PreToolUse` hooks for dangerous patterns.
4. Adding a `PostToolUse` audit log.
5. Testing the policy without a model.

## Exercises

1. **Easy.** Add a `PostToolUse` hook that appends every tool call and result to `audit.jsonl`.
2. **Medium.** Make a `PreToolUse` hook *rewrite* input instead of denying: turn `rm -rf build` into `mv build build.trash`. What new risks does input rewriting create?
3. **Medium.** Run the demo with `permission_mode="plan"`. Which steps fail, and how should the model's prompt change for a plan-only run?
4. **Hard.** Using the real SDK and your own account, run `with_claude_agent_sdk.py` without `--check`. Compare the real message stream with ours: which message types and fields did we leave out?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Harness | "The agent" | Loop, tools, context management and permissions packaged as one runtime |
| Permission mode | "Auto-approve" | A run-wide default: ask, accept edits, plan only, or bypass |
| Hook | "Callback" | Your function run at a lifecycle event, such as before or after a tool |
| `can_use_tool` | "Approval prompt" | The callback asked when no rule or mode decided |
| SDK MCP server | "Custom tools" | An MCP server running inside your process, exposed as `mcp__server__tool` |
| Session | "Conversation" | A stored transcript you can resume or fork by id |

## Further Reading

- [Claude Agent SDK overview](https://docs.claude.com/en/api/agent-sdk/overview)
- [Agent SDK: handling permissions](https://docs.claude.com/en/api/agent-sdk/permissions)
- [Agent SDK: custom tools](https://docs.claude.com/en/api/agent-sdk/custom-tools)
- [Claude Code hooks reference](https://docs.claude.com/en/docs/claude-code/hooks)
- [Anthropic, Building agents with the Claude Agent SDK (2025)](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk)
