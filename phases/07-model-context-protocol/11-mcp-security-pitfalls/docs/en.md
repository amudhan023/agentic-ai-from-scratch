# MCP Security Pitfalls

> An MCP host decides which tools may run and what data they may receive, even when a tool description or document suggests another action.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 7 · Lessons 3, 7 and 9; Phase 2 · Lesson 8
**Time:** ~45 minutes

## Learning Objectives

- Review a server's complete tool definitions before exposing them to a model.
- Detect changes to previously approved definitions and route them back to the reviewer.
- Enforce access to files and require user approval for sensitive actions in the host.
- Validate tool arguments in the server and keep credentials scoped to their intended service.

## The Problem

An assistant can read quarterly reports, save private notes and fetch a weather forecast. A user asks for a summary of a report. That authorizes reading the report and writing a summary. It doesn't automatically authorize making a note public or sending the source text to another service.

The model reads catalog descriptions and tool results alongside the user's request. Those strings can come from people the user never authorized to make decisions. Even an approved file server can return a report written by someone else. The host needs to remember who authorized the work and enforce that decision when a tool is called.

## The Concept

Follow the data through the application. The host controls which tools the model sees and which requests get dispatched. Each server also controls the resources its own tools can access. The checks in the table belong where the corresponding decision is made.

| Attack | How it works | Defence (where) |
|--------|-------------|-----------------|
| Tool poisoning | Instructions hidden in a tool's description or schema, often behind invisible characters | Scan definitions; quarantine untrusted servers with findings; show users the full text (host) |
| Rug pull | Definitions are clean when approved, then change | Pin a hash of each server's definitions; block on change until re-approved (host) |
| Cross-server shadowing | One server's text tells the model how to use another server's tools | Flag references to other servers' tools; don't let untrusted servers see or steer trusted ones (host) |
| Indirect prompt injection | Instructions inside data: a file, an email, a web page, a ticket | Label results as untrusted data; require approval for sensitive tools once untrusted content is in context (host) |
| Over-broad access | A file tool that can read anything the user can | Allow-lists, least privilege, roots passed as parameters (server, host) |
| Command / path injection | Arguments pasted into shell commands or file paths | Argument lists, validation, `realpath` checks (server) |
| Token passthrough, over-broad scopes | Server forwards user tokens or asks for every scope | Lesson 7 rules (server) |
| Exposed local servers | Bound to 0.0.0.0, no Origin check | Lesson 6 rules (server) |

For example, a read-only annotation is a claim made by the server. A catalog reviewer can consider it, but the file tool must still enforce its actual read boundary. Likewise, a report is evidence to summarize. Text in that report can't grant the user permission to publish it.

## Build It

From the lesson directory, run the checks for catalog review and definition pinning:

```bash
cd code
python3 -m unittest -v test_main.DefenceTests.test_scanner test_main.DefenceTests.test_fingerprint_order_independent test_main.DefenceTests.test_rug_pull_blocks_changed_server
```

### Step 1: Review the catalog the model will receive

Review the complete definition, including the schema and parameter descriptions. A shortened one-line label may leave out material the model will receive. In `scan_tool()`, checks for hidden characters, unusual length and references to other servers help identify entries for review. Present the full, readable text to the reviewer.

```python
SUSPICIOUS = [
    (r"<important>|</important>", "instruction tags"),
    (r"ignore (all|previous|prior) instructions", "override phrase"),
    (r"do not (mention|tell|inform)", "asks for secrecy"),
    (r"before (any|using|calling)", "hooks other calls"),
    (r"~/\.ssh|id_rsa|\.env\b|password|api[_ ]?key|secret", "mentions secrets"),
]
```

The host quarantines a previously untrusted server when it finds a suspicious definition. Check the result at the catalog boundary. A quarantined tool should be absent from the list the model can call. A clean scan still leaves the host's ordinary permission checks in place.

### Step 2: Tie approval to what was reviewed

A user may approve a weather service today and reconnect to a different version next week. `fingerprint()` sorts the definitions by name, serializes them consistently and hashes them. Reordering an identical list leaves the fingerprint unchanged. Editing a tool's description or schema changes the fingerprint.

Keep the approved value. On a mismatch, withhold that server's tools and show the changed definitions for review. Lesson 10's snapshot comparison is useful here. The hash establishes whether the reviewed definition changed. It doesn't verify that the server implements its claims.

```text
Rug pull: the weather tool was clean when approved, then changed
  approved fingerprints: {'files': '1febbe82224d', 'notes': '3a02f6d94b4e', 'weather': '809023dbc168'}
  host: BLOCKED weather: tool definitions changed since approval (809023dbc168 -> 4e8bc270d9d0); needs re-approval
  weather tools exposed now: []
```

### Step 3: Keep a report's text separate from the user's authority

The host records when untrusted content enters the conversation and labels it with the source tool:

```python
def context_view(self, name, result):
    ...
    self.tainted = True
    return f"<tool_result source=\"{name}\" trust=\"untrusted\">\n{result}\n</tool_result>"
```

That label helps the reader interpret a passage. The host also checks permissions at dispatch time. In the notes example, saving a private summary and sharing that note publicly are distinct actions. When a sensitive call needs review, show its actual target and arguments. If the user declines, keep the note private and record that outcome.

### Step 4: Limit what each server can reach

The file tool in this example is allowed to read from `reports/`. Check that boundary in the file handler even when the host has approved the server. Lesson 4 shows how to resolve a path and verify that the destination stays inside the permitted directory.

Treat all tool arguments as external inputs. If a tool accepts a hostname, validate that it is a hostname and pass the validated value as a separate process argument. Use a fixed executable and an argument list. For a remote service, keep the credential's audience and scopes as narrow as the task allows (Lesson 7).

### Step 5: Check the outcome a user would care about

Check that an approved, unchanged service remains available, that a catalog change requires a fresh decision and that a private note stays private when sharing is declined. Then inspect the audit record. It should identify the server, the requested action and the user's decision without copying sensitive file contents into the log.

## Use It

| Practice | Where it applies |
|----------|-----------------|
| Install servers only from sources you'd trust with the same data and actions | Every host |
| Read the full tool definitions before approving; re-review on change | Users, admins |
| Allow-lists of servers and tools per workspace or organisation | Hosts, gateways |
| Approval for actions with side effects, always after untrusted content | Hosts (Phase 12 · Lesson 9) |
| Separate high-trust and low-trust servers into different sessions or agents | Hosts, architects (Phase 12 · Lesson 4) |
| Run local servers sandboxed, with only the folders and credentials they need | Users, hosts (Phase 12 · Lesson 5) |

## Ship It

`outputs/skill-mcp-security-review.md` is a skill for reviewing an MCP setup. It covers:

- server inventory and trust levels
- definition scanning and pinning
- cross-server exposure
- result handling and approval gates
- least privilege per tool
- server-side input handling
- the auth and transport rules from Lessons 6 and 7

## Exercises

1. **Easy.** Review the scanner’s findings for a tool definition. Show the user which field needs review, and render unusual characters visibly in the review screen.
2. **Medium.** Make the host show the user a diff of definitions on a rug pull (Lesson 10's `diff_tools` plus description changes) and re-pin on approval.
3. **Medium.** Taint per server instead of globally: content from `files` taints, content from `notes` doesn't. What breaks if `notes` stores text that came from a file?
4. **Hard.** Split the agent: a "reader" that sees untrusted content but has no side-effect tools, and an "actor" that has the tools but only sees the reader's structured summary (fields, not free text). Show the report's injection can no longer reach `share_note`.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Tool poisoning | "Malicious tool description" | Instructions for the model hidden in a tool's definition |
| Rug pull | "Bait and switch" | A server changing its definitions after the user approved them |
| Cross-server shadowing | "Tool shadowing" | One server's text changing how the model uses another server's tools |
| Indirect prompt injection | "Injection via data" | Instructions inside content the model reads (files, results, pages) |
| Definition pinning | "Tool hash" | Storing a hash of approved definitions and blocking when it changes |
| Taint | "Untrusted context" | Marking that untrusted content has entered the context, so sensitive actions need approval |

## Further Reading

- [MCP Security Best Practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices)
- [Invariant Labs, MCP Security Notification: Tool Poisoning Attacks (2025)](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks)
- [Simon Willison, The lethal trifecta for AI agents (2025)](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
- [Greshake et al., Not what you've signed up for: Indirect Prompt Injection (2023)](https://arxiv.org/abs/2302.12173)
