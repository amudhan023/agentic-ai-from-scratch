# Streamable HTTP Transport

> A client posts one request to an MCP endpoint and receives either one JSON response or a stream of progress events followed by the result.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 7 · Lessons 2 and 5
**Time:** ~50 minutes

## Learning Objectives

- Implement an MCP endpoint that accepts POST and answers each request with `application/json` or a `text/event-stream` carrying progress notifications then the final response.
- Mirror `MCP-Protocol-Version`, `Mcp-Method`, `Mcp-Name` and `x-mcp-header` parameters into headers, with the Base64 sentinel for unsafe values, and reject mismatches with -32020.
- Return the right HTTP status for each case: 202, 400, 403, 404, 405.
- Cancel a request by closing its stream, and run the same server as several stateless instances behind round-robin.

## The Problem

A local editor can launch a child process and talk over stdio. That setup becomes awkward when several editors need the same centrally managed service.

- a company's ticket system
- a SaaS product
- a shared database server

Give the service a URL so clients can reach it over HTTP. Your usual gateways, proxies and load balancers are now part of the path between host and server.

Follow a request through a gateway and you'll run into three questions.

1. **Routing costs a parse.** A load balancer that wants to send expensive `tools/call` traffic to bigger machines would have to parse every JSON body.
2. **Header and body can disagree.** A gateway that routes on a header while the server acts on the body can be tricked. The header says `search_docs`, the body says `run_query`. This is request smuggling.
3. **Sessions pin clients.** The older HTTP shape had sessions. They tied every client to one server instance and broke when that instance restarted.

In the revision used here, a gateway can route on selected headers. The endpoint checks that they agree with the body, and each request supplies its own protocol context.

## The Concept

```
 client                                   MCP endpoint  POST https://example.com/mcp
   │  POST  headers: MCP-Protocol-Version, Mcp-Method, Mcp-Name, [Mcp-Param-*]
   │        body:    one JSON-RPC request
   │ ───────────────────────────────────────────────►
   │  200 application/json  {result}                     short work
   │  200 text/event-stream                              long work:
   │      data: notifications/progress                     progress for THIS request
   │      data: notifications/progress
   │      data: {result}                                   then the response; stream ends
   │ ◄───────────────────────────────────────────────
```

### What the server answers

These are the exact cases the server below implements (revision 2026-07-28):

| Request | Server answers |
|---------|----------------|
| JSON-RPC request, all good | 200, `application/json` or `text/event-stream` (client must accept both) |
| JSON-RPC notification | 202, no body |
| Required header missing, or header ≠ body | 400, error -32020 (HeaderMismatch) |
| Version not supported | 400, error -32022 with `supported` list |
| Method not implemented | 404, error -32601 |
| GET or DELETE (old clients opening a stream or ending a session) | 405 |
| `Origin` present and not allowed | 403 |
| `Mcp-Session-Id` or `Last-Event-ID` header | Ignored |

### Mirrored headers

The client puts selected fields in both the JSON body and the HTTP headers. A gateway can choose a destination without decoding the body, while the server can verify that both descriptions agree.

| Header | Copies |
|--------|--------|
| `MCP-Protocol-Version` | The protocol version in `_meta` |
| `Mcp-Method` | The method |
| `Mcp-Name` | The tool or prompt name, or the resource URI |
| `Mcp-Param-<Name>` | A tool parameter marked with `"x-mcp-header": "<Name>"` |

For example, `"x-mcp-header": "Region"` on a parameter means clients send its value as `Mcp-Param-Region`.

Two rules keep this safe:

1. **Encode unsafe values.** A value that isn't plain visible ASCII is sent as `=?base64?<UTF-8 bytes in Base64>?=`. That covers non-ASCII text, newlines, leading or trailing spaces, and text that itself looks like the sentinel.
2. **Compare every header with the body.** The server decodes each mirrored header and checks it against the body. If they disagree, it rejects the request. So a gateway and the server can never act on different values.

### Cancellation

In this revision, the client cancels an ongoing HTTP exchange by closing its response stream. The separate stdio `notifications/cancelled` message isn't part of this path.

- The server stops and sends nothing more for that request.
- If a stream breaks by accident, the request is lost. The client re-issues it with a new id.

### No sessions

Any instance can process the next request when it has the same configuration and access to the same application data. The protocol details arrive on the request (Lesson 2).

Long-lived change notifications use a separate `subscriptions/listen` request, whose response stream stays open. This lesson doesn't build it.

### Security basics

1. **Validate `Origin`.** This stops DNS rebinding: a web page in the user's browser making requests to a server on localhost.
2. **Bind local servers to `127.0.0.1`,** not `0.0.0.0`.
3. **Authenticate remote servers.** Lesson 7 covers this.

## Build It

```bash
cd code
python3 main.py
```

The example starts two servers on randomly assigned localhost ports. The client alternates between them so you can see what each instance needs. To run one server on a known port, use `python3 main.py --serve 8765`.

### Step 1: one POST, headers mirroring the body

```text
One request = one POST. Headers mirror the body for routers and gateways:
  Content-Type: application/json
  Accept: application/json, text/event-stream
  MCP-Protocol-Version: 2026-07-28
  Mcp-Method: tools/call
  Mcp-Name: search_docs
  -> 200 application/json: docs://guides/setup
```

`headers_for` builds these from the message. `Mcp-Name` comes from:

- `params.name` for `tools/call` and `prompts/get`
- `params.uri` for `resources/read`

### Step 2: encoding unsafe values

```python
SAFE = re.compile(r"^[\x21-\x7e]([\x20-\x7e]*[\x21-\x7e])?$")

def encode_header_value(value):
    ...
    if SAFE.match(value) and not looks_like_sentinel:
        return value
    return "=?base64?" + base64.b64encode(value.encode("utf-8")).decode() + "?="
```

```text
Header value encoding
  'get_weather'            -> get_weather
  'docs://guides/café'     -> =?base64?ZG9jczovL2d1aWRlcy9jYWbDqQ==?=
  ' padded '               -> =?base64?IHBhZGRlZCA=?=
  'line1\nline2'           -> =?base64?bGluZTEKbGluZTI=?=
  '=?base64?literal?='     -> =?base64?PT9iYXNlNjQ/bGl0ZXJhbD89?=
  resources/read docs://guides/café -> Coffee machine on floor 2.
  run_query mirrors x-mcp-header: Mcp-Param-Region: eu-west-1
```

Two things to notice:

- A raw newline in a header value would let a caller inject extra headers. Encoding makes that impossible.
- The last encoded row shows why literal sentinel-looking text is encoded too. Otherwise the server would decode a value the client never encoded.

### Step 3: JSON or a stream

The server decides per request. `count_slowly` with a `progressToken` and an `Accept` header that includes `text/event-stream` gets a stream:

```python
self.send_header("Content-Type", "text/event-stream")
self.send_header("X-Accel-Buffering", "no")   # tell nginx-style proxies not to buffer
...
self.wfile.write(b"event: message\ndata: " + json.dumps(msg).encode() + b"\n\n")
```

```text
Streaming: the server picks SSE for a long call and sends progress first
  -> 200 text/event-stream
     notifications/progress: 1
     notifications/progress: 2
     notifications/progress: 3
     response: counted to 3
```

Read `data:` lines until the blank line that completes an SSE event. The final event carries the result for the original request.

Everything on this stream belongs to this one request. The server never sends its own requests here. It uses `input_required` results instead (Lesson 8).

### Step 4: closing the stream cancels

```text
Cancellation: close the stream
  read 2 progress events, closed the response
  servers: streams completed=1, cancelled=1
```

1. The client stops after two events and closes the response.
2. The server's next write fails with a broken pipe.
3. The server treats that as the cancel and stops counting.

### Step 5: validation

```text
Validation (status, JSON-RPC code)
  valid request                                    200 -
  missing MCP-Protocol-Version                     400 -32020
  Mcp-Name says search_docs, body says run_query   400 -32020
  Mcp-Param-Region header differs from body        400 -32020
  version the server doesn't support               400 -32022
  unknown method                                   404 -32601
  legacy GET stream                                405 -
  Origin: https://evil.example                     403 -32600
  Origin: http://localhost:3000                    200 -
  legacy Mcp-Session-Id header                     200 -
  notification                                     202 -
```

How to read the table:

- **Compare the header with the parsed request.** If they identify different operations, reject the request before dispatch. The gateway and the endpoint need to agree on what the client asked to run.
- **Order matters.** Headers are checked before the version. So a client can't get past a mismatch by also sending an odd version.
- **The errors are distinct on purpose.** The recognisable JSON-RPC errors in 400 and 404 bodies are what lets a dual-era client tell a modern server from a legacy one (Lesson 5).

### Step 6: stateless scaling

```text
No sessions: 8 requests round-robin across two instances
  8/8 succeeded; instance-a handled 4, instance-b handled 4
```

Watch the second request go to a different instance. It can answer immediately because it has no connection-specific session to recover.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Where | What it means for you |
|-------|----------------------|
| Hosted MCP servers from SaaS vendors | A URL you add to a host; the host's client does this lesson's client side |
| SDK HTTP server helpers | Mount the MCP endpoint in your existing web app (FastAPI, Express, others) |
| API gateways and load balancers | Route, rate-limit and log by `Mcp-Method` / `Mcp-Name` without parsing bodies |
| Reverse proxies | Must not buffer `text/event-stream`; check timeouts for long streams |

## Ship It

`outputs/skill-mcp-http-endpoint-review.md` is a skill for reviewing a Streamable HTTP MCP endpoint. It covers:

- methods and status codes
- mirrored header validation and encoding
- SSE behaviour
- cancellation
- statelessness
- Origin checks and binding
- proxy settings

## Exercises

1. **Easy.** Send a request whose `Mcp-Method` header is `tools/list` but whose body is `tools/call`. Which check catches it?
2. **Medium.** Add a server-side timeout: if a streamed `count_slowly` runs longer than 1 second, send a final error response on the stream and close it.
3. **Medium.** Put a tiny "gateway" in front of the two instances that routes `tools/call` for `run_query` to instance B only, using headers alone. Check that the endpoint enforces the same header-to-body agreement as the gateway before dispatch.
4. **Hard.** Implement `subscriptions/listen`: a request whose SSE response stays open and emits `notifications/tools/list_changed` when a tool is added, with periodic `:` comment lines as keep-alives. How does a client know it should re-list?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Streamable HTTP | "Remote MCP" | MCP over one POST endpoint; each response is JSON or a request-scoped SSE stream |
| MCP endpoint | "The server URL" | The single path (such as `/mcp`) that accepts POST |
| SSE | "Server-sent events" | `text/event-stream`: `data:` lines, events separated by blank lines |
| Mirrored headers | "MCP headers" | `MCP-Protocol-Version`, `Mcp-Method`, `Mcp-Name`, `Mcp-Param-*`, copied from the body and checked against it |
| Base64 sentinel | "Encoded header" | `=?base64?…?=` for header values that aren't plain visible ASCII |
| DNS rebinding | "Localhost attack" | A web page reaching a local server through a domain that resolves to 127.0.0.1; stopped by Origin checks |

## Further Reading

- [MCP specification 2026-07-28: Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http)
- [MCP 2026-07-28 changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- [WHATWG HTML: Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html)
- [RFC 9110: HTTP Semantics, field values](https://datatracker.ietf.org/doc/html/rfc9110#name-field-values)
- [OWASP, HTTP Request Smuggling](https://owasp.org/www-community/attacks/HTTP_Request_Smuggling)
