# File Read, Edit & Search Tools

> Give an agent a small, current view of a file and enough information to choose exactly one safe edit.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 10 · Anatomy of a coding agent; Phase 2 · Designing tools models can use; Phase 2 · Tool results that fit the context
**Time:** ~55 minutes

## Learning Objectives

- Implement `read_file` with line numbers, paging, long-line truncation and binary detection.
- Implement a `search` that skips vendored directories, caps results and reports how many it hid.
- Implement exact-match `edit_file` with uniqueness checks, a read-before-edit guard, diffs and undo.
- Write failure messages that tell the model the next action, and recognise the short-`old` pitfall.

## The Problem

A developer can scroll through a 4,000-line file and see nearby context before changing one line. A model sees only the text its tools return. Reading everything can fill its context, while writing back a whole file can erase someone else's work.

Make reads small and searchable. Before applying a change, check that the agent has read the current version and that its target text occurs exactly once. When a check fails, tell the agent what it needs to read or change.

## The Concept

| Tool | Design choice | Why |
|------|---------------|-----|
| `read_file` | Line numbers, `offset` + `limit` (400 lines max), "N more lines, call with offset=…" | The model can cite lines and page instead of flooding its context |
| | Lines over 300 chars truncated; binary files refused | Minified JS and images waste thousands of tokens |
| `search` | Regex, glob filter, skip `.git`, `node_modules`, `__pycache__`… | Vendored code is noise |
| | Cap at 30 hits, then "… N more matches. Narrow the pattern" | The model learns its search was too broad |
| `edit_file` | Replace an exact string that must be unique (or `replace_all`) | Small, reviewable edits; no whole-file rewrites |
| | Refuse unless the file was read, and unchanged since | Prevents edits based on stale or imagined content |
| | Return a unified diff | The model and the human see exactly what changed |
| `create_file` | Refuse to overwrite unless asked | Prevents accidental clobbering |
| `undo_edit` | Keep previous versions per file | Cheap recovery from a bad edit |

Compare the information each error gives the caller. A useful failure message points to the next safe step.

| Bad | Good |
|-----|------|
| `not found` | ``error: `old` was not found in shop/pricing.py. Line 1 matches if you ignore indentation: 'def calc_total(items):'. Copy whitespace exactly.`` |
| `ambiguous` | ``error: `old` appears 2 times in shop/cart.py (lines 1, 5). Include more surrounding lines to make it unique, or pass replace_all=true.`` |
| `no such file` | `error: shop/carts.py does not exist. Did you mean: shop/cart.py?` |

## Build It

```bash
cd code
python3 main.py
```

Work through the rename from `calc_total` to `order_total`. The script searches the package, reads the affected text and triggers the edit checks before completing the change.

### Step 1: paged reads

```python
chunk = lines[offset - 1: offset - 1 + limit]
out = [f"{i:>5}\t{line[:MAX_LINE]}{' …[line truncated]' if len(line) > MAX_LINE else ''}" for i, line in ...]
if end < len(lines):
    out.append(f"… {len(lines) - end} more lines. Call read_file with offset={end + 1} to continue.")
```

Reading a file also stores its content hash. Before applying a replacement, `edit_file` recomputes the hash to catch changes made since that read.

### Step 2: the read-before-edit guard

```python
if path not in self.seen:
    return f"error: read {path} before editing it."
if self.seen[path] != _digest(text):
    return f"error: {path} changed since you last read it. Read it again before editing."
```

With these two checks, a newly opened file and a file another process has just changed both need a fresh read. Claude Code's `Edit` tool uses the same precautions.

### Step 3: unique match, with hints

When `old` has no exact match, `_hint` looks for evidence that whitespace or the chosen context caused the mismatch.

1. Does it match with indentation ignored?
2. If not, which line is closest, using `difflib`?

When `old` matches more than once, the error lists the line numbers.

### Step 4: run it

```text
> search(pattern='calc_total\\(')
  shop/cart.py:5: total = calc_total(cart)
  shop/pricing.py:1: def calc_total(items):
  shop/report.py:5: return [calc_total(o) for o in orders]

> edit_file(path='shop/cart.py', old='calc_total(cart)', new='order_total(cart)')
  error: read shop/cart.py before editing it.

> edit_file(path='shop/cart.py', old='calc_total', new='order_total')
  error: `old` appears 2 times in shop/cart.py (lines 1, 5). Include more surrounding lines to make it unique, or pass replace_all=true.

> edit_file(path='shop/cart.py', old='calc_total', new='order_total', replace_all=True)
  edited shop/cart.py (2 replacement(s))
  --- a/shop/cart.py
  +++ b/shop/cart.py
  @@ -1,2 +1,2 @@
  -from shop.pricing import calc_total
  +from shop.pricing import order_total
  ...

> edit_file(path='shop/pricing.py', old='def calc_total(items):\n  return', new='def order_total(items):\n    return')
  error: `old` was not found in shop/pricing.py. Line 1 matches if you ignore indentation: 'def calc_total(items):'. Copy whitespace exactly.

> search(pattern='calc_total')
  no matches for 'calc_total' in *
```

(Output trimmed; run it for the full session.)

Search again after the replacement. The original spelling also appears under `node_modules/lib/index.js`, which the search excludes. The project source changed and that dependency kept its original contents.

### Step 5: a pitfall we hit while writing the tests

One test expected the fragment `old="  return sum"` to fail against a line indented by four spaces. It succeeded. An exact substring can start at the third space, partway through a line. Replacing that substring left `  return 0(i['price'] …`, breaking the code.

Give the matcher enough text to identify the change you intend.

- Include whole lines in `old`, from the first character of the line.
- Include a line of context above or below when the text is common.
- Read the diff in the tool's response.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Agent | Read | Search | Edit |
|-------|------|--------|------|
| Claude Code | `Read` with line numbers, offset/limit | `Grep` (ripgrep), `Glob` | `Edit` exact unique replace, `replace_all`; must read first |
| SWE-agent | a windowed file viewer with scroll commands | `search_dir`, `search_file`, `find_file` | edit a line range, with a linter check |
| Aider | whole files added to the chat | repo map (Lesson 5) | search/replace blocks or unified diffs |
| OpenAI Codex CLI | shell commands | shell (`rg`) | `apply_patch` with a patch format |

Two broad edit styles exist:

- **Exact replace** (this lesson, Claude Code).
- **Patch/diff** formats (Aider's diffs, Codex's `apply_patch`).

For either style, verify the patch applies to the intended text and report an ambiguous or missing target before writing.

## Ship It

`outputs/skill-file-tool-design.md` is a checklist for designing or reviewing file tools for an agent. It covers:

- paging
- caps with counts
- skip lists
- exact-and-unique edits
- read-before-edit
- diffs
- undo
- failure messages that name the next action

## Exercises

1. **Easy.** Add a `context` parameter to `search` that shows N lines around each hit.
2. **Medium.** Add a `view_range` edit mode: replace lines 10–14 with new text. What guard does it need that exact replace doesn't? (Hint: the line numbers must come from a fresh read.)
3. **Medium.** After every edit to a `.py` file, run `python -m py_compile` and append the result to the tool output. Make a syntax-breaking edit and see the message.
4. **Hard.** Implement `apply_patch` for unified diffs with fuzzy context matching. Compare its failure rate with exact replace on 20 edits from a real model.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Paging | "Read more" | Returning a slice of the file plus how to get the next slice |
| Exact replace | "str_replace" | Edit by replacing a literal string that must occur exactly once |
| Read-before-edit | "Stale edit protection" | Refusing to edit a file not read, or changed since it was read |
| Result cap | "Truncation" | Showing the first N results and saying how many were hidden |
| Skip list | "Ignore patterns" | Directories search never enters: VCS, dependencies, build output |
| Actionable error | "Helpful failure" | An error that tells the model what to do next |

## Further Reading

- [Anthropic, Text editor tool](https://docs.claude.com/en/docs/agents-and-tools/tool-use/text-editor-tool)
- [Yang et al., SWE-agent: Agent-computer interfaces (2024)](https://arxiv.org/abs/2405.15793), section on the file viewer and editor design
- [Aider: edit formats](https://aider.chat/docs/more/edit-formats.html)
- [ripgrep: how it decides what to search](https://github.com/BurntSushi/ripgrep/blob/master/GUIDE.md)
