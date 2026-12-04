# Build an MCP Server from Scratch

> A tool server tells the client what its functions accept, checks each call and returns an error the right caller can act on.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 7 · Lesson 2; Phase 2 · Lessons 2, 5 and 6
**Time:** ~60 minutes

## Learning Objectives

- Build a reusable server class: a `@tool` decorator, schemas generated from type hints, and handlers for `server/discover`, `tools/list` and `tools/call`.
- Validate arguments against the input schema before a handler runs, and return problems as a tool result the model can fix.
- Split failures correctly: tool errors (`isError: true`), unexpected crashes (generic message, traceback to stderr), and protocol errors (JSON-RPC `error`).
- Add tool annotations, `structuredContent` with an `outputSchema`, deterministic ordering and cursor pagination.

## The Problem

Add a third tool to Lesson 2's hard-coded dispatcher. You'd have to edit the routing, describe the new inputs and add argument checks. Repeat that for a dozen tools and a schema can easily drift from the function it describes.

Look for three signs that registration and validation would be better shared across tools.

- **Schema drift.** The function gains a parameter, the hand-written schema doesn't, and the model never learns about it.
- **Unvalidated input.** The model sends `"tags": "it"` instead of `["it"]`, and your code iterates over the characters of a string.
- **Wrong error channel.** A tool fails and the server returns a JSON-RPC error. The client treats that as a broken connection, and the model never sees "no note with that id; search_notes lists ids". Or worse: the server returns the full traceback to the model, file paths and all.

## The Concept

### Where each failure goes

```
 tools/call {name, arguments}
      │
      ├─ _meta missing or bad version ───────────► JSON-RPC error (-32602 / -32022)
      ├─ unknown tool ───────────────────────────► JSON-RPC error (-32602 "Unknown tool")
      ├─ arguments fail the input schema ────────► result, isError: true, list of problems
      ├─ handler raises ToolError ───────────────► result, isError: true, the message
      ├─ handler raises anything else ───────────► result, isError: true, generic message;
      │                                            traceback to stderr
      └─ handler returns ───────────────────────► result, isError: false
                                                   (+ structuredContent if outputSchema)
```

Ask who can do something about the failure.

- A JSON-RPC error means the request couldn't be processed.
- A result with `isError: true` means the tool ran (or tried to), and the model should hear about it.

If the request reaches a known tool but its argument values fail validation, return the problems to the model as a tool result. It can correct the call on its next turn (Phase 2 · Lesson 5).

### Tool definition fields

| Field | Required | Purpose |
|-------|----------|---------|
| `name` | yes | 1–128 characters of letters, digits, `_`, `-`, `.`; unique within the server |
| `description` | yes in practice | What the model reads to decide when to call it (Phase 2 · Lesson 6) |
| `inputSchema` | yes | A JSON Schema object; a tool with no parameters uses `{"type": "object", "additionalProperties": false}` |
| `title` | no | A human-readable name for UIs |
| `outputSchema` | no | If present, results must include `structuredContent` matching it |
| `annotations` | no | Hints: `readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint` |

Treat annotations as hints supplied by the server. For example, a read-only hint can help choose a review interface, but the host needs its own policy to decide whether a sensitive action may run (Lesson 11).

### Listing

List tools in a predictable order so clients can cache the list and models see stable prompts. The response's `ttlMs` tells the client how long to cache it. `cacheScope` tells it whether sharing the cached entry is appropriate.

Long lists are paginated:

1. The result has `nextCursor`.
2. The client passes it back as `cursor`.
3. Cursors are opaque to clients.

## Build It

```bash
cd code
python3 main.py
```

- `python3 main.py --serve` runs the notes server on stdio.
- `python3 main.py` spawns it and runs a scripted session.

### Step 1: schema from type hints

```python
def input_schema(fn):
    hints = typing.get_type_hints(fn)
    for name, param in inspect.signature(fn).parameters.items():
        props[name] = schema_for(hints[name])
        if param.default is inspect.Parameter.empty:
            required.append(name)
```

`schema_for` maps `str`, `int`, `float`, `bool`, `list[X]` and `Literal[...]` to JSON Schema. It raises at registration for anything else. An unsupported type therefore fails when the server starts, not when the model calls it.

Extra constraints (`minLength`, `maximum`) come from the decorator:

```python
@server.tool("Add a note. Returns its id.", title="Add note",
             constraints={"title": {"minLength": 1, "maxLength": 80}})
def add_note(title: str, body: str, tags: list[str] = []) -> str:
```

```text
Schema generated from the type hints of add_note:
  {"type": "object", "properties": {"title": {"type": "string", "minLength": 1, "maxLength": 80}, "body": {"type": "string"}, "tags": {"type": "array", "items": {"type": "string"}, "default": []}}, "additionalProperties": false, "required": ["title", "body"]}
```

Deriving the basic schema from the function keeps argument names and types together. The decorator adds constraints the type alone can't express. Official SDKs use mechanisms such as Python type hints or Zod schemas in TypeScript for the same job.

### Step 2: dispatch and the result envelope

`handle` checks `_meta`, maps `tools/list` to `rpc_tools_list`, and wraps every result with `resultType` and `serverInfo`:

```python
method = getattr(self, "rpc_" + msg["method"].replace("/", "_"), None)
if method is None:
    raise RPCError(-32601, "Method not found", {"method": msg["method"]})
result = {"resultType": "complete", **method(params),
          "_meta": {SERVER_INFO: {"name": self.name, "version": self.version}}}
```

```text
server/discover -> versions ['2026-07-28'], capabilities {'tools': {}}, serverInfo {'name': 'notes', 'version': '1.0.0'}
  instructions: Personal notes. Search before adding to avoid duplicates.

tools/list -> 5 tools (sorted by name)
  add_note      required=['title', 'body'] annotations={}
  delete_note   required=['note_id'] annotations={'destructiveHint': True, 'idempotentHint': True}
  export        required=['fmt'] annotations={'readOnlyHint': True}
  search_notes  required=['query'] annotations={'readOnlyHint': True}
  stats         required=[] annotations={'readOnlyHint': True}
```

`instructions` is optional text a host can add to the model's context. It says how the server's tools fit together.

### Step 3: validate before the handler runs

```python
problems = validate(args, self.tools[name]["inputSchema"])
if problems:
    return error_result("Invalid arguments: " + "; ".join(problems))
```

```text
  add_note("title": "", "body": "x")
    -> isError: Invalid arguments: arguments.title: length must be >= 1
  search_notes("query": "it", "limit": 50, "sort": "newest")
    -> isError: Invalid arguments: arguments.limit: must be <= 20; arguments: unexpected 'sort'
  add_note("title": "Wifi", "body": "Guest network", "tags": "it")
    -> isError: Invalid arguments: arguments.tags: expected array, got str
```

Return all the validation errors with their argument paths. The caller can then fix multiple bad fields in the next attempt.

The validator covers only the subset of JSON Schema the generator produces. A production server uses a full JSON Schema validator.

### Step 4: three kinds of failure

```text
  delete_note("note_id": "n9")
    -> isError: no note with id 'n9'; search_notes lists ids
  export("fmt": "pdf")
    -> isError: Invalid arguments: arguments.fmt: must be one of ['markdown', 'csv']
  export("fmt": "csv")
    -> isError: export failed with an internal error
  drop_all_notes()
    -> protocol error -32602: Unknown tool: drop_all_notes
```

| Failure | Used for | What the model sees |
|---------|----------|---------------------|
| `ToolError` | Failures the model should read and act on | The message, which says what to do next |
| Any other exception | A bug | A generic message only |

For an unexpected handler failure, send the traceback to stderr for the operator and return a generic error to the model.

```text
Server stderr (tracebacks stay here, not in results):
  [notes] ready
  [notes] export crashed:
    ...
  RuntimeError: csv writer not configured
```

### Step 5: structured output

```python
@server.tool("Count notes and tags.", readOnlyHint=True, output_schema={
    "type": "object", "properties": {"notes": {"type": "integer"}, "tags": {"type": "object"}},
    "required": ["notes", "tags"]})
def stats() -> dict:
```

```text
  stats()
    -> {"notes": 3, "tags": {"finance": 1, "it": 2, "setup": 1}} [+structuredContent]
```

The result carries the data twice:

- as `structuredContent`, for code (a UI, another tool, a test)
- as a text block, for models and older clients

### Step 6: protocol requests and pagination

```text
Protocol-level requests
  tools/list    -> ok
  initialize    -> -32601 Method not found
  prompts/list  -> -32601 Method not found
```

Two things to notice:

- This server implements only the current revision. So the legacy `initialize` handshake is an unknown method. That is exactly the signal a dual-version client uses to tell a modern server from an old one (Lesson 5).
- Prompts aren't implemented yet (Lesson 4), and the server didn't advertise them in `capabilities`.

```text
Pagination with page_size=2 (in-process)
  pages: [['add_note', 'delete_note'], ['export', 'search_notes'], ['stats']]
```

### Run the tests

```bash
python3 -m unittest -v
```

Direct calls to `handle` make most tests fast. The additional stdio test checks that a real client can still cross the process boundary and read the response.

## Use It

| SDK | Equivalent of this lesson |
|-----|---------------------------|
| Python SDK (FastMCP-style API) | `@mcp.tool()` on a typed function; schema from hints, validation via Pydantic |
| TypeScript SDK | `server.registerTool(name, {inputSchema: zodShape}, handler)` |
| Both | `isError` results for tool failures, stdio transport class, pagination helpers |

In production, an SDK can handle registration and dispatch. When something fails, inspect the incoming envelope, the argument check and the tool result separately, just as you did here.

## Ship It

`outputs/skill-mcp-server-scaffold.md` is a skill for building an MCP server. It covers:

- tool registration with generated schemas
- validation
- the three-way error split
- annotations
- structured output
- deterministic paginated listing
- stdio hygiene

It also includes a checklist to review an existing server against.

## Exercises

1. **Easy.** Add a `rename_note(note_id: str, title: str)` tool. What did you have to write besides the function?
2. **Medium.** Extend `schema_for` to support `int | None` (optional values) and `dict[str, str]`. Add tests.
3. **Medium.** Validate `structuredContent` against `outputSchema` before returning it, and turn a mismatch into an internal error. Why is that a server bug rather than a tool error?
4. **Hard.** Make the server handle requests concurrently (Lesson 2's threading) with a per-tool timeout: a handler that runs longer than its limit returns `isError` with "timed out after N seconds". What happens to the handler thread?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Input schema | "Tool parameters" | A JSON Schema object the server publishes and validates arguments against |
| Tool error | "The tool failed" | A normal result with `isError: true`; the model reads it as an observation |
| Protocol error | "The call failed" | A JSON-RPC `error`; the request couldn't be processed |
| Tool annotations | "Read-only flag" | Server-provided hints about behaviour; untrusted unless the server is |
| `structuredContent` | "JSON output" | Machine-readable result matching `outputSchema`, alongside text content |
| Cursor pagination | "Next page" | `nextCursor` in a list result, passed back as `cursor`; opaque to clients |

## Further Reading

- [MCP specification 2026-07-28: Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- [MCP specification 2026-07-28: Pagination](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/pagination)
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)
- [JSON Schema reference](https://json-schema.org/understanding-json-schema/reference)
