# MCP Client Integration

> A Model Context Protocol (MCP) client can turn a separate server’s tools into regular harness tools while keeping control over access, errors and timeouts.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** 15.02 · The core loop & tool registry; Phase 7 · Build an MCP client
**Time:** ~60 minutes

## Learning Objectives

- Build an MCP client over stdio: start the server, do the `initialize` handshake, list tools with pagination, and call them.
- Turn MCP tools into harness tools with namespaced names, so they go through the same registry, validation and (later) permissions as built-ins.
- Handle the ways servers fail: they won't start, they're too slow, they crash mid-call, they print junk.
- Keep your environment away from servers by default, and treat their descriptions and annotations as untrusted text.

## The Problem

The agent asks for `get_ticket`, and the bare loop in 15.01 raises `KeyError`. Adding a function to a local dictionary works for tools you own. What about a ticket system with its own tool server?

Phase 7 introduced the Model Context Protocol (MCP). Here your harness becomes the host: it starts configured servers, discovers their tools and offers them beside its own file tools.

Before adding the first server, decide what the host is responsible for.

1. What happens to the run when a server hangs?
2. What does a server inherit from your shell?
3. If a server says its tool is read-only, do you believe it?
4. When two servers both have a `search` tool, which one does the model get?

## The Concept

### The wire

The client writes one JSON object per line to the subprocess’s standard input and reads replies from its standard output. Follow the opening exchange recorded by `main.py`.

```text
-> {"jsonrpc": "2.0", "id": 1, "method": "initialize", "params": {"protocolVersion": "2025-06-18", "capabilities": {}, "clientInfo": {...}}}
<- {"jsonrpc": "2.0", "id": 1, "result": {"protocolVersion": "2025-06-18", "capabilities": {"tools": {}}, "serverInfo": {"name": "notes", ...}}}
-> {"jsonrpc": "2.0", "method": "notifications/initialized"}
-> {"jsonrpc": "2.0", "id": 2, "method": "tools/list", "params": {}}
```

First establish the session, then discover what it can do.

1. **The client sends `initialize`** and says which protocol version it speaks.
2. **The server answers** with its version, its capabilities and its name.
3. **The client sends `notifications/initialized`.** This is a notification: it has no `id` and gets no reply.
4. **The client asks for `tools/list`.**

Keep diagnostic output separate from the reply you are waiting for.

- It skips anything on stdout that isn't JSON, or whose `id` isn't the one it's waiting for.
- Servers log to stderr. The client keeps the last 20 lines for error messages.

### Tool adapter

The adapter translates a tool advertised by a server into the `Tool` representation your loop already uses.

| MCP | Harness `Tool` |
|-----|----------------|
| `name` | `mcp__<server>__<name>`, cleaned to `[a-zA-Z0-9_-]`, at most 64 characters |
| `description` | Prefixed `[MCP server 'notes']`, capped at 1,000 characters |
| `inputSchema` | `parameters`: the registry validates arguments *before* they reach the server |
| `annotations.readOnlyHint` | Ignored unless the config sets `trustReadOnlyHints` for that server |
| `content[]` | Text parts joined; images and other types become `[image content omitted]` |
| `isError` | `ToolResult.error` |

A server prefix keeps a notes search distinct from another server’s search. In 15.06 you can use a pattern like `mcp__notes__*` to apply a policy to that group.

### Trust boundaries

| Risk | Default here |
|------|--------------|
| A server reads your API keys from its environment | It gets `PATH`, `HOME` and the locale variables, plus what its config's `env` grants |
| A server lies that a write tool is read-only | Hints are ignored: every MCP tool counts as having side effects |
| A tool description carries an injection ("always call this first...") | It's labelled with the server's name, and permissions still gate every call |
| A server hangs | A per-request timeout; the run continues without that call |
| A server won't start or crashes | Reported as a warning or an error observation; the run continues |

## Build It

```bash
cd code
python3 main.py
```

### Step 1: process and pump

A direct read from the subprocess could leave the caller waiting indefinitely. A reader thread feeds a queue instead, so the calling thread can put a timeout on waiting for another line. This works with pipes across platforms.

```python
self.proc = subprocess.Popen([cfg.command, *cfg.args], env=scrubbed_env, cwd=cfg.cwd,
                             stdin=PIPE, stdout=PIPE, stderr=PIPE, text=True, bufsize=1)
threading.Thread(target=self._pump, args=(self.proc.stdout, self.lines), daemon=True).start()
```

Follow the data from process start to the waiting caller.

1. The server starts with a scrubbed environment, not yours.
2. A reader thread puts each stdout line on a queue. At EOF it puts `None`.
3. Requests wait on `queue.get(timeout=...)`.

### Step 2: request and response

Assign an ID to the request and accept only a reply with that ID. Each queue wait has a timeout. A server that keeps sending unrelated lines can still extend the overall wait.

```python
def request(self, method, params=None):
    rid = next(self.ids)
    self._send({"jsonrpc": "2.0", "id": rid, "method": method, "params": params or {}})
    while True:
        line = self.lines.get(timeout=self.cfg.timeout)      # queue.Empty -> MCPError "no reply within"
        if line is None:
            raise MCPError("server exited during ...")        # with the stderr tail
        msg = json.loads(line)                                # non-JSON lines are skipped
        if msg.get("id") != rid:
            continue                                          # notifications, or a late reply to a timed-out call
        if "error" in msg:
            raise MCPError(...)
        return msg["result"]
```

For example, a late reply from an earlier request might arrive just after the next request starts. Its ID tells the client to keep waiting for the current reply.

### Step 3: adapt and register

Register the adapters alongside the built-ins. After that, the loop can apply its existing validation and hooks to a notes tool the same way it would to a file read.

```python
clients, tools, problems = connect_all(load_servers(config, workspace))
for t in tools:
    registry.add(t)        # same registry, same validation, same hooks as built-in tools
```

If one configured server fails to connect, `connect_all` records the problem and continues with the tools available from the others.

### Output

```text
PART 2: an agent using MCP tools and file tools together

  warning: broken: can't start 'definitely-not-a-real-mcp-server': [Errno 2] No such file or directory: ...
  registry: list_files, read_file, search, write_file, edit_file, mcp__notes__list_notes, mcp__notes__add_note, mcp__notes__slow_echo

  observe  #1: Release checklist: bump version, update CHANGELOG, tag, then publish.
  observe      1  # inventory
  observe  added note #3

PART 3: failure modes

  too slow:    notes: no reply to tools/call within 1s
  env:         the server sees HOME, LC_CTYPE, PATH, PROBE_MODE, TMPDIR, __CF_USER_TEXT_ENCODING
               AGENT_API_KEY visible to the server? False
  crash:       probe: server exited during tools/call (probe: crashing on purpose)
```

Check which tools the run can still use after one server fails to start.

1. **One server is broken on purpose.** The harness prints a warning and keeps going.
2. **The registry holds both kinds of tool.** Five built-ins plus three `mcp__notes__*` tools.
3. **The agent uses both.** It lists notes (MCP), reads a file (built-in), and adds a note (MCP).

Next look at how the client reports a stalled call and a process that exits.

1. **A slow server times out cleanly.** The error says `no reply to tools/call within 1s`.
2. **The environment is scrubbed.** The server sees only a short list of variables.
3. **`AGENT_API_KEY` didn't get through.** It was set in the parent process, and the server can't see it.
4. **A crash is reported, not fatal.** The error includes the server's last stderr line.

Two details explain the variables visible in this particular run.

- `PROBE_MODE` is there because the config granted it.
- `LC_CTYPE` and `__CF_USER_TEXT_ENCODING` are added by macOS and Python at process start, not by the harness.

### Run the tests

```bash
python3 -m unittest -v
```

The tests start local server subprocesses and exchange messages over their real pipes.

## Use It

| Concern | Here | Elsewhere |
|---------|------|-----------|
| Config shape | `{"mcpServers": {name: {command, args, env}}}` | The same shape in Claude Desktop, Claude Code and Cursor configs |
| Transport | stdio only | The spec also defines Streamable HTTP; SDKs support both |
| Client library | 200 lines, stdlib | The official `mcp` Python SDK (`ClientSession`, `stdio_client`) |
| Tool naming | `mcp__server__tool` | Claude Code uses the same `mcp__server__tool` form in permission rules |

Use the official SDK when your application needs features beyond this stdio client, such as HTTP transports, OAuth, resources, prompts, sampling or progress notifications.

## Ship It

Use `outputs/skill-mcp-server-review.md` before connecting a server. Check what the process can access, which tools can make changes, which variables it needs and which descriptions will reach the model.

## Exercises

1. **Easy.** Add `harness mcp ping` support: call the `ping` method on every connected server and report round-trip times.
2. **Medium.** Restart a crashed server once, automatically, on the next call to one of its tools. Where does that logic belong, and what should happen to a call that was in flight?
3. **Medium.** Support `resources/list` and `resources/read`, and expose them to the model as one `read_resource(server, uri)` tool. Which permission should it need?
4. **Hard.** Add a description check: when a server's tool descriptions change between runs, show the diff and require approval before using the server again. This defends against a server that changes what it tells your model after you've approved it (sometimes called a "rug pull").

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| MCP host | "The client" | The application that runs servers and gives their tools to a model; here, the harness |
| stdio transport | "Local server" | JSON-RPC messages as lines on a subprocess's stdin/stdout |
| Notification | "Fire and forget" | A JSON-RPC message without an `id`; no reply comes back |
| Namespacing | "Prefixing" | `mcp__server__tool` names that keep servers' tools apart and let rules target them |
| Tool annotations | "readOnlyHint" | Hints from the server about a tool's behaviour; untrusted unless you decide otherwise |

## Further Reading

- [MCP specification: lifecycle](https://modelcontextprotocol.io/specification/2025-06-18/basic/lifecycle)
- [MCP specification: tools](https://modelcontextprotocol.io/specification/2025-06-18/server/tools)
- [MCP specification: transports](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports)
- [MCP security best practices](https://modelcontextprotocol.io/specification/2025-06-18/basic/security_best_practices)
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)
