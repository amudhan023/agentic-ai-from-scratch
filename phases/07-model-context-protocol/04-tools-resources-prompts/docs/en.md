# Tools, Resources & Prompts

> A model can call a tool, an application can attach a resource, and a user can choose a prompt from a menu.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 7 · Lesson 3; Phase 4 · Lesson 1
**Time:** ~50 minutes

## Learning Objectives

- Implement resources (`resources/list`, `resources/read`, `resources/templates/list`) with text and binary contents and URI templates.
- Serve files from a folder through a resource template without path traversal, including encoded `..` and symlinks.
- Implement prompts (`prompts/list`, `prompts/get`) with required and optional arguments, embedding resources in the messages.
- Link tools to resources with `resource_link` results, and cache list and read results by `ttlMs`.

## The Problem

An assistant has a handbook open and a user has selected “summarize this policy”. Making the model discover both the page and the workflow through tool calls adds work. Consider the two kinds of context the host already has.

- **Context the application already knows it needs.** An IDE knows which file is open. A support app knows which ticket the agent is working on. Making the model call `read_file` first costs a turn, and it might not happen at all. The application should just attach the content.
- **Workflows the user starts on purpose.** "Summarize this policy for new joiners" or "check this expense" are tasks someone runs by name, with arguments, the same way every time. Hiding them in a tool means the model has to guess when to use them.

Exposing a capability as a tool gives the model a way to request it. When the user or application already controls the choice, that capability can stay outside the model's tool list (Phase 12 · Lesson 2).

## The Concept

| | Tools | Resources | Prompts |
|---|---|---|---|
| Controlled by | The model | The application | The user |
| Typical UI | Invisible, or an approval dialog | A file picker, "attach", automatic context | Slash commands, a menu |
| Discover | `tools/list` | `resources/list`, `resources/templates/list` | `prompts/list` |
| Use | `tools/call` {name, arguments} | `resources/read` {uri} | `prompts/get` {name, arguments} |
| Returns | Content blocks, `isError`, maybe `structuredContent` | `contents`: text or base64 `blob`, each with `uri` and `mimeType` | `messages` ready to add to the conversation |
| Side effects | Allowed | None (reads) | None (builds messages) |

### Resources

- Each resource has a URI, such as `handbook://policies/expenses` or `file:///forms/leave.txt`. The scheme is the server's choice.
- Servers list concrete resources.
- Servers can also publish **URI templates** (RFC 6570) like `handbook://policies/{name}`. A template covers a family of resources that is too large or too dynamic to list.
- A missing resource is error -32602, with the URI in `data`.

### Prompts

- A prompt takes named string arguments, and some can be required.
- `prompts/get` returns messages.
- Messages can hold text or **embedded resources** (the resource's contents inside the message). So a prompt can bring its own context.

### Links between them

A `resource_link` names a resource without returning its full contents. A handbook search can give a short list of matches, then the host can fetch the chosen page only when it's needed (Phase 2 · Lesson 9).

### Caching

Before caching a list or a read, check both fields on the result.

- `ttlMs`: how long a client may reuse the result.
- `cacheScope`: `public` means the same for every user. `private` means this user's data, so don't share it across users.

## Build It

```bash
cd code
python3 main.py
```

Here the client calls `server.handle(method, params)` in the same process. You can concentrate on which method is used for each primitive. Lesson 2 covers transporting those methods between processes.

### Step 1: list and read resources

```text
Resources (the application decides what to attach)
  handbook://it/vpn                text/markdown
  handbook://policies/expenses     text/markdown
  handbook://policies/travel       text/markdown
  handbook://assets/logo.png       image/png
  template handbook://policies/{name}  Policy by name
  template file:///{+path}             File in the shared handbook folder
  read handbook://policies/travel -> Book economy for flights under 6 hours.
  read logo.png -> blob, 33 bytes, starts b'\x89PNG'
  template handbook://policies/{name} matches handbook://policies/travel: {'name': 'travel'}
```

- Text goes in `text`. Binary goes base64-encoded in `blob`.
- Templates match with a small regex. `{name}` matches one path segment. `{+path}` matches across slashes (RFC 6570's reserved expansion).

### Step 2: serve a folder safely

`file:///{+path}` serves files from a shared folder. Next to that folder sits `payroll.csv`. Inside it, a symlink `forms/summary.txt` points at payroll.

```python
full = os.path.realpath(os.path.join(self.files_root, path))
if os.path.commonpath([full, self.files_root]) != self.files_root:
    raise RPCError(-32602, "Resource not found", {"uri": uri})
```

```text
Sandboxed files behind file:///{+path}
  file:///forms/leave.txt                      -> Leave request form: name, dates, manager.
  file:///../payroll.csv                       -> -32602 Resource not found
  file:///forms/%2e%2e/%2e%2e/payroll.csv      -> -32602 Resource not found
  file:///forms/summary.txt                    -> -32602 Resource not found
  file:///forms/missing.txt                    -> -32602 Resource not found
```

Three attacks, one check. Here is why each part is there:

1. The URI is percent-decoded first. So `%2e%2e` becomes `..` before the check sees it.
2. `realpath` resolves `..` and follows symlinks. So the check sees where the file really is.
3. `commonpath` compares whole path components. A string `startswith` check would let `/srv/shared-evil` pass for `/srv/shared`.
4. Every refusal looks the same as "missing". A caller can't probe what exists outside the folder.

### Step 3: prompts with arguments

```text
Prompts (the user picks one, like a slash command)
  /summarize_policy(policy, audience?)  Summarize one handbook policy for an audience.
  /check_expense(amount_eur, category)  Check an expense against the expense policy.
  /summarize_policy policy=expenses ->
    user: [embedded handbook://policies/expenses, 96 chars]
    user: Summarize the policy above for new joiners in three bullet points.
  /check_expense {'amount_eur': '55'} -> -32602 Missing required arguments {'missing': ['category']}
  /summarize_policy {'policy': 'parking'} -> -32602 Unknown policy: parking
```

The flow, from the user's side:

1. The host shows `/summarize_policy` in its command menu.
2. It asks the user for `policy`.
3. It calls `prompts/get`.
4. It appends the returned messages to the conversation.

The returned messages already contain the policy. The model can summarize it without a tool lookup. If the caller leaves out a required argument, error -32602 identifies the missing field.

### Step 4: tools that point at resources

```text
Tools (the model decides when to call)
  search_handbook: Search the handbook. Returns links to matching pages; read them for details.
  search_handbook('receipts hotel') -> ['1 page(s) match.', 'link handbook://policies/expenses']
  search_handbook('parking') -> ['No pages match.']
```

```python
links = [{"type": "resource_link", "uri": u, "name": ..., "title": t, "mimeType": "text/markdown"} ...]
return {"content": [{"type": "text", "text": f"{len(links)} page(s) match."}, *links], "isError": False}
```

Search returns a link to the expense policy even if the policy is many paragraphs long. A separate `resources/read` fetches its contents if the host or user selects it.

### Step 5: cache by `ttlMs`

```text
Caching by ttlMs (page ttlMs=60000, list ttlMs=300000)
  t=  0s resources/read  miss (sent to server)
  t= 30s resources/read  hit
  t= 61s resources/read  miss (sent to server)
  t= 61s resources/list  miss (sent to server)
  t=200s resources/list  hit
  t=362s resources/list  miss (sent to server)
```

Compare the second read with the read at 61 seconds. The page has a shorter lifetime than the list, so the page needs fetching sooner. The page's private cache entry also belongs to one user.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Host behaviour | Primitive |
|----------------|-----------|
| "@-mention" or attach a file, issue or doc to the conversation | Resource read by the application |
| A slash-command menu populated from connected servers | Prompts |
| An approval dialog before an action runs | Tool call |
| A model asking for a page it found in search results | `resource_link` followed by a read |

Check which primitives your target hosts expose. If a tools-only host needs the same data, consider a narrowly scoped read-only tool and keep the underlying resource's access checks in place.

## Ship It

`outputs/skill-mcp-primitive-design.md` is a skill for deciding which capabilities of a server become tools, resources or prompts. It covers:

- designing URIs and templates
- sandboxing file-backed resources
- writing prompt arguments
- setting `ttlMs` and `cacheScope`

## Exercises

1. **Easy.** Add a `handbook://policies/{name}` read path so any policy can be read through the template, not only listed pages. What should happen for `handbook://policies/../it/vpn`?
2. **Medium.** Add a `holidays` prompt with an optional `year` argument that embeds a resource only when the year is known. What should `prompts/get` do with an argument that isn't declared?
3. **Medium.** Make the cache respect `cacheScope`: key private results by user id, and show that two users never share one.
4. **Hard.** Paginate `resources/list` for a folder with 10,000 files, using a cursor that encodes the last path returned rather than an offset. Why is that more robust when files are added between pages?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Resource | "Context" | Read-only data identified by a URI, attached by the application |
| URI template | "Dynamic resource" | An RFC 6570 pattern like `handbook://policies/{name}` describing a family of resources |
| Prompt | "Slash command" | A user-selected template with arguments that returns ready-made messages |
| Embedded resource | "Inline context" | A resource's contents placed inside a prompt message |
| `resource_link` | "Link in a result" | A tool result block pointing at a resource URI instead of including its contents |
| Path traversal | "../ attack" | Escaping a served folder with `..`, encoded `..`, absolute paths or symlinks |

## Further Reading

- [MCP specification 2026-07-28: Resources](https://modelcontextprotocol.io/specification/2026-07-28/server/resources)
- [MCP specification 2026-07-28: Prompts](https://modelcontextprotocol.io/specification/2026-07-28/server/prompts)
- [RFC 6570: URI Template](https://datatracker.ietf.org/doc/html/rfc6570)
- [OWASP, Path Traversal](https://owasp.org/www-community/attacks/Path_Traversal)
- [Python docs, os.path.realpath and commonpath](https://docs.python.org/3/library/os.path.html)
