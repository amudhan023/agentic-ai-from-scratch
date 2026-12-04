# Showing the Work: Step Views

> Give reviewers a short account of what changed, with the original tool calls available when they need to check a detail.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** 14.01 · Streaming UIs for agents; Phase 11 · Trajectory evaluation; 15.07 · Evals & traces
**Time:** ~40 minutes

## Learning Objectives

- Turn a raw trace of tool calls into a step view: plain-language rows, durations and outcomes.
- Group repetitive read-only calls, and fold retries into the row that finally succeeded, with a note.
- Never hide what matters: side effects get their own marked rows, and failures stay visible.
- Render it for a terminal and as HTML, escaping all trace text, which is untrusted.

## The Problem

A teammate asks whether the agent posted to a team channel. The answer is somewhere in thirteen JSON objects, along with file reads, escaped regular expressions and three attempts to run the same command.

A final “Done” message makes the question just as hard to answer. Build a step view that gives the message its own row and lets the reviewer open it.

Design the rows around two questions.

1. **What did it change?** They ask this before trusting the result.
2. **Where did it go wrong?** They ask this when the result is wrong.

A reviewer should be able to answer both from the top level, then inspect the underlying call when a detail matters.

## The Concept

### Compression rules

Some repetitions are safe to fold together. Others matter individually. Reading three files might fit on one line, but a reviewer needs to know about each message the agent sent.

| Rule | Why |
|------|-----|
| One plain-language line per tool ("Edited inventory/stock.py") | Users read sentences, not JSON |
| Group consecutive successful read-only calls of one kind ("Read 3 files") | Reading is rarely the interesting part |
| Fold identical retries into one row with a note ("failed 2×, then succeeded") | The outcome matters most, but flaky steps stay visible |
| **Never group side effects** (edits, commands, messages, payments) | Each one is something the user may need to check or undo |
| **Never group failures** with successes | A failed read in the middle of a group is exactly what someone debugging needs |
| A subagent is one row with its summary; its steps are nested | The top level stays short; the detail is still there |
| Raw arguments and output behind "details" | Experts can verify; everyone else isn't overwhelmed |

### Untrusted text

A file name, tool result or chat message can contain characters that the browser treats as HTML. They belong to the trace and should appear as literal text in the view.

Escape those strings when inserting them into the HTML, including strings hidden in expandable details.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: labels

Start with the information a person would recognise, such as the file an edit changed. The label function for each tool extracts a short description and a detail from the call.

```python
LABELS = {
    "search":   lambda a, o: (f"Searched for “{a['pattern']}”", o.splitlines()[0][:70]),
    "edit_file": lambda a, o: (f"Edited {a['path']}", f"− {a['old'].strip()}   + {a['new'].strip()}"),
    "bash":     lambda a, o: (f"Ran `{a['command']}`", o.strip().splitlines()[-1][:70]),
    ...
}
```

For an unfamiliar tool, `label` falls back to a generic label with its name. An MCP tool can appear in the view even before you add a formatter for it.

### Step 2: fold, group, nest

Next, `build_view` walks the calls in order. Adjacency matters here: an intervening failure or edit can change what a run of similar calls means.

1. Identical consecutive calls become one row with a retry note.
2. Consecutive successful read-only calls of the same tool become one group row.
3. Everything else gets a separate row. For a subagent, the same function builds the nested rows.

The demo assumes that consecutive calls with the same tool and arguments are retries. In a real trace, two identical messages could both have been sent successfully. Use an explicit retry identifier and the recorded outcomes before folding side effects together.

### Step 3: render

Both renderers use the same rows, so a retry folded in the terminal stays folded in the browser.

- The text renderer marks side effects with "● changed something".
- The HTML renderer uses `<details>`, so every row expands to its raw calls. It passes every string through `html.escape`.

### Output

```text
raw trace: 13 tool calls  ->  step view: 6 rows (3 that changed something)

 1. ✓ Searched for “def restock”  (12ms)
       inventory/stock.py:4: def restock(levels, item, qty)
 2. ✓ Asked the explorer subagent: Find the tests for restock and what they expect  (2.4s)
       tests/test_stock.py:8 expects restock({'apples': 3}, 'apples', 2) == {'apples': 5}
        1. ✓ Listed files matching test_*.py  (4ms)
              1 found
        2. ✓ Read tests/test_stock.py  (3ms)
        3. ✓ Searched for “restock\(”  (9ms)
              3 matches
 3. ✓ Read 3 files  (7ms)
       inventory/stock.py, inventory/__init__.py, HARNESS.md
 4. ✓ Edited inventory/stock.py  (5ms)  ● changed something
       − new[item] = qty   + new[item] = new.get(item, 0) + qty
 5. ✓ Ran `python3 -m unittest`  (60.6s)  ● changed something
       OK
       ⚠ failed 2×, then succeeded (error: timed out after 30s and was killed)
 6. ✓ Posted to #inventory-team  (180ms)  ● changed something
       Fixed restock(): it replaced stock instead of adding. <b>Tests pass.</
```

Read the example as if you were checking the change before sharing it.

1. **13 calls became 6 rows.** Three of the rows changed something.
2. **Row 2 is a subagent.** Its three steps are nested under it. The top level stays short.
3. **Row 3 is a group.** Three file reads became one row.
4. **Rows 4 to 6 are what a reviewer checks:** the diff, the test run, and a message that went to other people.
5. **Row 5 explains where a minute went.** Two test runs timed out before one passed. In the raw trace that was three identical-looking JSON objects.
6. **The `<b>` in row 6 is the message's own text.** In the HTML view it is shown as text, not rendered as bold. A test checks that a `<script>` tag in a message comes out escaped.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Concern | Here | Elsewhere |
|---------|------|-----------|
| Step list | `build_view` | Coding agents show tool steps that expand to diffs and commands; chat UIs show "thought for N s" with steps behind it |
| Live updates | Static | Feed 14.01's events into the same row model as they arrive |
| Grouping | Rules | Some products also summarise long phases with a model; keep the raw rows available |
| Escaping | `html.escape` | Your UI framework's default escaping. Never use `innerHTML` with trace text |

## Ship It

Use `outputs/skill-step-view-design.md` to choose labels for your tools and decide which calls can share a row. Include what the reviewer can expand and how the renderer will escape trace text.

## Exercises

1. **Easy.** Add labels for `remember`, `recall` and MCP tools (`mcp__server__tool` → "Used <tool> from <server>").
2. **Medium.** Make the view live: consume 14.01's event stream, and update rows as `tool.started` and `tool.finished` arrive, including a "running…" state.
3. **Medium.** Add a "what changed" summary at the top: every side-effect row, in one list, with links to its details.
4. **Hard.** Ask five people to answer "what did the agent change?" and "why did it take a minute?" from the raw trace, then from the step view. Time them, and write down what they still got wrong.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Step view | "Activity log" | A readable list of what an agent did, built from its trace |
| Side effect | "An action" | A step that changed something outside the agent: files, messages, money |
| Folding | "Collapsing retries" | Showing repeated identical calls as one row with a note |
| Progressive disclosure | "Details on click" | A short summary first; the raw data behind it |
| Untrusted text | "User content" | Anything from tools, files or the web; always escaped when displayed |

## Further Reading

- [Nielsen Norman Group, Progressive disclosure](https://www.nngroup.com/articles/progressive-disclosure/)
- [Google PAIR, People + AI Guidebook: Explainability and trust](https://pair.withgoogle.com/chapter/explainability-trust/)
- [OWASP, Cross-site scripting prevention cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [Microsoft, Guidelines for human-AI interaction](https://www.microsoft.com/en-us/research/project/guidelines-for-human-ai-interaction/)
