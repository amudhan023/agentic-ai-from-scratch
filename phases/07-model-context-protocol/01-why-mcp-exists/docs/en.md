# Why MCP Exists

> Give each service one Model Context Protocol server so several agent applications can discover and call its tools through the same interface.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 2 · Lessons 2, 3 and 10
**Time:** ~35 minutes

## Learning Objectives

- Explain the N × M integration problem and why it grows faster than either side.
- Name MCP's three roles (host, client, server) and its three server primitives (tools, resources, prompts), and who controls each.
- Build an in-process MCP-shaped server and client and connect three hosts with different tool-call formats to the same servers.
- Separate what MCP standardises (discovery, invocation, errors) from what it leaves to the host (the model, the prompt, approval UI).

## The Problem

Your agent already calls tools, and you know how to wrap a tool schema for a model provider (Phase 2 · Lessons 2, 3 and 10). What happens when a second application wants the same calendar tool?

Consider three applications, each acting as a host.

- a chat app
- an IDE plugin
- a CLI agent

Each host needs the weather, calendar and ticket services. Follow what it takes to call the same three services from each application.

- one takes positional arguments and returns a tuple
- one takes a request dict and returns a status code
- one is keyword-only and raises on failure

Each host also has its own tool-call format.

Without a shared interface, each host needs code to parse its model's call, speak each service's API and translate the result back. Count the host–service pairs.

| Hosts | Services | Adapters |
|-------|----------|----------|
| 3 | 3 | 9 |
| 30 | 400 | 12,000 |

Add a tool to the ticket service and you'll need to update each host that wants it. The Model Context Protocol (MCP) moves the service-specific translation to one place.

## The Concept

![Without a protocol three hosts need nine adapters to three services; with MCP each host has one client and each service one server, six pieces in all](assets/n-times-m.svg)

The Language Server Protocol (LSP) solves a similar problem for editors that need to support many programming languages. MCP takes inspiration from LSP and uses JSON-RPC 2.0 to carry its messages.

### Three roles

| Role | What it is | Example |
|------|-----------|---------|
| Host | The application the user runs; owns the model, the conversation, and the approval UI | A chat app, an IDE, a CLI agent |
| Client | A connector inside the host; one client talks to one server | The host's MCP client code |
| Server | A program that exposes capabilities over MCP | A weather, files or tickets server |

### Three server primitives

A primitive is something the server offers through the protocol. Decide which kind to use by asking who should choose when it runs.

| Primitive | Controlled by | Used for |
|-----------|--------------|----------|
| Tools | The model | Actions and lookups the model chooses to call (`get_forecast`, `close_ticket`) |
| Resources | The application | Data the host attaches as context (a file, a record, a schema) |
| Prompts | The user | Templates the user picks, often as slash commands |

### What MCP does and does not decide

**MCP standardises:**

- how a host discovers what a server offers (`tools/list`)
- how it invokes something (`tools/call`)
- the shape of results and errors
- versioning and transports

**MCP leaves to the host:**

- which model to use
- how tools are presented to the model
- whether a call needs the user's approval
- what the agent loop looks like

MCP is not an agent framework and not a model API.

### Which revision this course teaches

The examples use MCP revision **2026-07-28**. A request in this revision carries enough information to process it on its own.

- there is no connection handshake
- every request carries the protocol version and the client's capabilities in `params._meta`

Older revisions (2025-11-25 and earlier) started each connection with an `initialize` handshake. You'll meet it again in Lesson 5, because clients still need to talk to older servers.

## Build It

```bash
cd code
python3 main.py
```

```text
Integration glue: hosts x services vs hosts + services
 hosts  services  without  with MCP
     3         3        9         6
     3        10       30        13
    10        50      500        60
    30       400    12000       430
```

Everything runs in-process:

- the servers are plain objects whose `handle` method takes a JSON-RPC message dict and returns one
- each host's "model" is a scripted tool call in that host's format

Lesson 2 puts the same messages on a real wire.

### Step 1: three services, three native APIs

Each service has a realistic shape you would find behind a real service:

- `WeatherAPI.forecast` takes positional arguments and returns a tuple.
- `CalendarAPI.handle` takes a request dict and returns a status code.
- `TicketsAPI.search` is keyword-only.

Without a protocol, every host has to learn all three.

### Step 2: wrap each service once as a server

A server exposes tool definitions (name, description, JSON Schema for the input). It handles two methods, `tools/list` and `tools/call`:

```python
def handle(self, msg):
    method, params = msg["method"], msg.get("params", {})
    if method == "tools/list":
        result = {"resultType": "complete", "tools": [d for d, _ in self.tools.values()],
                  "ttlMs": 300000, "cacheScope": "public"}
    elif method == "tools/call":
        ...
        result = handler(**params.get("arguments", {}))
```

Keep the translation beside the service. A host that calls the weather tool needn't know that the underlying API returns a tuple, or how the ticket service represents status.

Every result has the same shape:

- `content`: a list of text or other blocks
- `isError`: whether the tool failed
- `resultType`: the kind of result

`ttlMs` and `cacheScope` tell clients how long they may cache the tool list.

### Step 3: one client per host

The client does three things:

1. It asks each server for its tools.
2. It remembers which server owns which tool.
3. It routes calls to the right server.

Every request carries the protocol metadata:

```python
params = {**params, "_meta": {"io.modelcontextprotocol/protocolVersion": PROTOCOL_VERSION,
                              "io.modelcontextprotocol/clientCapabilities": {}}}
```

Each host still translates a tool definition into its model's format and parses the model's call. It uses that same translation for every service.

```python
def to_openai(tool):
    return {"type": "function", "function": {"name": tool["name"], "description": tool["description"],
                                             "parameters": tool["inputSchema"]}}

def to_anthropic(tool):
    return {"name": tool["name"], "description": tool["description"], "input_schema": tool["inputSchema"]}
```

### Step 4: three hosts, same servers

```text
[chat-app] discovered 4 tools: get_forecast, list_events, search_tickets, close_ticket
  first tool in this host's format: {"type": "function", "function": {"name": "get_forecast", "description": "Today's foreca...
  scripted model asks for get_forecast({"city": "Lisbon"})
  result: Lisbon: 21°C, sunny
  wire: -> weather: tools/call {"name": "get_forecast", "arguments": {"city": "Lisbon"}}

[ide] discovered 4 tools: get_forecast, list_events, search_tickets, close_ticket
  first tool in this host's format: {"name": "get_forecast", "description": "Today's forecast for a city.", "input_schema": ...
  scripted model asks for search_tickets({"text": "vpn"})
  result: T-2: VPN drops
  wire: -> tickets: tools/call {"name": "search_tickets", "arguments": {"text": "vpn"}}
```

The model call arrived in three different shapes. By the time it hits the wire, it is always `tools/call` with `name` and `arguments`.

### Step 5: a service adds a tool

```text
A service adds a tool (tickets gets 'reopen_ticket')
  tools each host sees after re-listing: [5, 5, 5]
  host code edits without a protocol: 3  with MCP: 0
```

The server changed. Every host picked up the new tool by listing again.

The client still needs to refresh its list, and the new tool must fit the supported protocol. Under those conditions, you can add the capability without shipping a host-specific adapter.

### Step 6: errors in one shape

```text
Errors come back in one shape, whichever host asked
  tool-level failure: ERROR: no open ticket T-9
  protocol error:     Unknown tool: delete_everything
```

MCP separates two kinds of failure:

| Kind | What happened | What comes back | Who handles it |
|------|---------------|-----------------|----------------|
| Tool-level failure | The tool ran and failed | A normal result with `isError: true` | The model, as an observation it can react to (Phase 2 · Lesson 5) |
| Protocol error | The server couldn't process the request at all (unknown tool, unknown method) | A JSON-RPC error | The client, in code |

Lesson 3 builds both properly.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Host | MCP support |
|------|------------|
| Claude apps, Claude Code | Connect local (stdio) and remote (HTTP) MCP servers |
| VS Code, Cursor, other IDEs | Agent modes that load MCP servers from a config file |
| OpenAI and Google agent SDKs | MCP server connectors alongside native function tools |
| Official SDKs | TypeScript, Python, and other languages, for writing servers and clients |

When evaluating an integration, check whether the service already publishes an MCP server and whether your host supports its features.

The next lesson follows a request across a real process boundary. You'll be able to distinguish an error in a service adapter from an error in the exchange between client and server.

## Ship It

`outputs/skill-mcp-integration-audit.md` is a skill that audits an agent product's integrations. It:

- counts the bespoke host × service adapters
- identifies which should become MCP servers and which hosts need an MCP client
- decides what stays outside MCP (model choice, approval UI, loop design)

## Exercises

1. **Easy.** Add a fourth host format (any provider you know) with a `to_x` function and a scripted call. How many lines did it take? How many would it have taken without the shared servers?
2. **Medium.** Add a `notes` server with two tools. Which code changed: servers, clients, or both?
3. **Medium.** Make two servers expose a tool with the same name (`search`). What does `MiniClient.route` do? Write down two ways a host could handle the collision (Lesson 9 comes back to this).
4. **Hard.** Write the "without a protocol" version for real: one adapter function per (host, service) pair, each parsing the host's call and calling the native API. Compare line counts with the MCP version at 3 × 3 and estimate at 10 × 50.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| MCP | "USB-C for AI tools" | An open protocol, JSON-RPC 2.0 based, for hosts to discover and use tools, resources and prompts from servers |
| Host | "The app" | The user-facing application that owns the model, conversation and approval UI |
| Client | "Connector" | Code inside the host that talks to one MCP server |
| Server | "An MCP" | A program exposing tools, resources and/or prompts over MCP |
| N × M problem | "Integration hell" | Each host needs bespoke glue for each service; a shared protocol makes it N + M |
| Primitive | "MCP feature" | One of tools (model-controlled), resources (application-controlled), prompts (user-controlled) |

## Further Reading

- [Model Context Protocol specification, 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28)
- [MCP architecture overview](https://modelcontextprotocol.io/docs/learn/architecture)
- [Anthropic, Introducing the Model Context Protocol (2024)](https://www.anthropic.com/news/model-context-protocol)
- [Language Server Protocol](https://microsoft.github.io/language-server-protocol/)
- [JSON-RPC 2.0 specification](https://www.jsonrpc.org/specification)
