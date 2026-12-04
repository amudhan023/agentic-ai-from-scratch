# Files as Long-Term Memory

> Let one session leave a short index and progress notes that a fresh session can find, inspect and update.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 4 · Lessons 1 and 9; Phase 2 · Lessons 5 and 6
**Time:** ~40 minutes

## Learning Objectives

- Implement memory file tools (view, create, str_replace, insert, delete) scoped to one directory.
- Defend them: reject paths that escape the directory (including through symlinks), limit file types, cap file and directory size, and require edits to match exactly once.
- Load a short index file into every system prompt, so a new session knows what memory exists.
- Show two sessions with no shared context continuing the same task through files.

## The Problem

Your coding agent has found the failing date parser. Tomorrow’s session will start with an empty conversation. What could you leave on disk so that the next run knows where to look and what still needs doing?

A small folder works for this handoff. You can open a Markdown progress note in an editor, review its changes in Git and correct it by hand. An index says which file to open. Coding tools use related patterns with `CLAUDE.md`, `AGENTS.md` and progress files that survive compaction (Lesson 9). Anthropic’s memory tool also uses a file-oriented `/memories` interface.

For an agent, the folder needs a boundary. It should be able to edit its progress note without gaining general access to the rest of the machine. We'll keep these operations inside a dedicated directory and make an ambiguous edit return an error.

## The Concept

### The layout

| File | Holds | Loaded |
|------|-------|--------|
| `MEMORY.md` | A short index: one line per file, what it holds | Into every system prompt, truncated |
| `progress.md` | The current task: done, in progress, next | When the agent views it |
| `decisions.md` | Decisions and why | When needed |
| Topic files | Anything else worth keeping | When needed |

Keep the index short enough to include on every request that begins a session. It gives the agent enough information to choose a file without loading all the notes. Lesson 7 uses this same *progressive disclosure* for procedure bodies.

### The tools

| Tool | Arguments | Rule |
|------|-----------|------|
| `view` | path | A directory lists files with sizes; a file shows numbered lines |
| `create` | path, text | Creates or overwrites; size checked first |
| `str_replace` | path, old, new | `old` must appear **exactly once** |
| `insert` | path, line, text | After line `line` (0 = top) |
| `delete` | path | Never the root |

Consider a note with four bullet points. A request to replace the bullet marker could touch the wrong item. Requiring one match lets the tool ask for a longer piece of text, such as the heading and the full task line. Claude Code and Anthropic's text editor use this kind of targeted edit.

### The defences

| Threat | Defence |
|--------|---------|
| `../../etc/passwd`, `/etc/passwd` | Resolve the path, require it to be inside the root |
| A symlink inside the root pointing outside | Resolve *after* following links, then check |
| Writing scripts or binaries | Check supplied suffixes against `.md`, `.txt`, `.json` |
| Memory growing for ever | Per-file and total size caps, with an error that says what to do |
| Exceptions killing the loop | Every tool returns a string; errors are observations (Phase 2 · Lesson 5) |

## Build It

```bash
cd code
python3 main.py
```

```text
session 1:
  view(/memories) -> (empty)
  create(/memories/progress.md) -> ok: wrote progress.md (238 chars)
  create(/memories/decisions.md) -> ok: wrote decisions.md (95 chars)
  create(/memories/MEMORY.md) -> ok: wrote MEMORY.md (105 chars)
  final: Stopping for today. Progress is in /memories/progress.md.

files left behind:
  MEMORY.md  (105 chars)
  decisions.md  (95 chars)
  progress.md  (238 chars)

session 2 starts with a fresh context; its system prompt contains:

   (loaded automatically)
  # Memory index
  - progress.md: current task, what is done, what is next
  - decisions.md: decisions and why

session 2:
  view(/memories/progress.md) ->    1  # Date-parsing bug (import job)
  str_replace(/memories/progress.md) -> ok: edited progress.md
  str_replace(/memories/progress.md) -> error: the text to replace must appear exactly once; found 4 times. In
  view(../../etc/passwd) -> error: path escapes the memory directory: '../../etc/passwd'
  final: Resumed from memory: fixing dates.py:88 with date.fromisoformat next, then running the tests. progress.md is updated.
```

Read the output as a handoff between two separate conversations.

1. The first session writes `progress.md`, records why decisions were made in `decisions.md`, and names both in `MEMORY.md`. The second session starts with the index alone. Its first tool call reads the progress file.
2. `resume()` looks for the date-parser task in the returned text. When it finds the expected next item, it proposes moving it to “In progress (session 2).” Remove that item from the first session’s file and the scripted branch instead asks what to work on.
3. Two later calls fail deliberately. One replacement matches four places. The other requests a path outside the memory directory. Each returns an error string so the loop can continue. Open the printed progress file to confirm which edit actually happened.

### Step 1: `resolve()`

Start with the memory directory's resolved location. Each tool that accepts a path maps the requested name back to a place under that directory.

1. Strips an optional `/memories` prefix.
2. Rejects other absolute paths.
3. Joins the path with the root.
4. Calls `Path.resolve()`, which follows symlinks and removes `..`.
5. Checks that the result *is* the root, or has the root among its parents.

Containment is a property of the resolved location. Checking only how the name is spelled would miss a link whose destination is elsewhere. The demo assumes it controls the directory. Shared or untrusted storage also needs operating-system access controls.

### Step 2: The tools

Before creating, inserting or replacing text, `check_size()` checks both the new file length and the total contents of the directory, measured in characters. For an overwrite it subtracts the old length first. Rewriting a long note as a shorter one can therefore free up room.

A request goes through `call()`, which looks up the name among the five tools. It reports an unknown tool or a `ValueError`, `TypeError` or `OSError` as a string the agent can read. That gives the next turn a chance to narrow an edit or choose a permitted file.

### Step 3: The index in the prompt

`index_text()` returns the first 40 lines of `MEMORY.md`, with a marker if there are more.

The system prompt tells the agent to:

1. Read what is relevant at the start.
2. Write progress before it stops.
3. Keep the index short.

Writing the file is only half the handoff. The next agent needs an instruction to consult the index and read the relevant note before choosing its next action.

### Step 4: Try a real model in session 2

```bash
export AGENT_BASE_URL=http://localhost:11434/v1
export AGENT_MODEL=llama3.2
python3 main.py --live
```

Session 1 is still scripted, so the files are the same. Session 2 is a real model with the five tool schemas and the index in its prompt. Watch for three things:

1. Does it view `progress.md` before acting?
2. Do its `str_replace` calls quote enough context to match once?
3. Does it update the file before it stops?

Use the printed memory-directory path to inspect the final files. Check the actual text in `progress.md` alongside the model’s closing message.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are ten tests:

- four escaping paths
- a symlink pointing out
- file types
- size caps, including overwrite
- refusing to delete the root
- exactly-once replacement
- insert and line numbers
- bad arguments as observations
- index truncation
- two sessions resuming through files

## Use It

Compare two responsibilities when you use file memory in another agent. The harness decides what to load at startup. The storage implementation decides where and how the agent can write.

| Tool | File memory |
|------|-------------|
| Claude Code | `CLAUDE.md` (project, user and local), loaded at session start; `#` to add a memory |
| Anthropic memory tool | A client-side `/memories` directory with `view`, `create`, `str_replace`, `insert`, `delete`, `rename`; you implement the storage |
| Codex, Cursor, others | `AGENTS.md` and rules files read at session start |
| Long-running agent harnesses | A progress file and git history as the hand-off between context windows |

## Ship It

`outputs/skill-file-memory.md` is a skill that gives an agent a safe memory directory. It covers:

- tool definitions
- path and symlink checks
- type and size limits
- exactly-once edits
- an index loaded into every prompt
- a two-session resume test

## Exercises

1. **Easy.** Add `rename(old_path, new_path)`. Which checks does it need on *both* paths?
2. **Medium.** Make every write append a line to `/memories/.log` (time, tool, path), and make that file read-only to the model. How do you stop `create` overwriting it?
3. **Medium.** Session 1 writes 30 files. Make `MEMORY.md` update itself: after each write, regenerate it from the first heading of every file. What does the model lose compared with writing the index itself?
4. **Hard.** Run two agents on the same memory directory at once. Construct a sequence where one agent's `str_replace` silently discards the other's write. Add a version check (like `if_version` in a database) to prevent it.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| File memory | "CLAUDE.md", "notes" | Markdown files the agent reads and edits with tools, persisting between sessions |
| Memory index | "Table of contents" | A short file, loaded into every prompt, saying what each memory file holds |
| Path traversal | "../ attack" | Using `..`, absolute paths or symlinks to reach files outside the allowed directory |
| Exactly-once edit | "str_replace" | An edit that fails unless the text to replace appears exactly one time |
| Progress file | "Handoff file" | A file recording done, in progress and next, so a fresh context can continue |

## Further Reading

- [Anthropic, Memory tool (docs)](https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/memory-tool)
- [Anthropic, Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Claude Code, Manage Claude's memory](https://docs.anthropic.com/en/docs/claude-code/memory)
- [AGENTS.md](https://agents.md/)
- [OWASP, Path Traversal](https://owasp.org/www-community/attacks/Path_Traversal)
