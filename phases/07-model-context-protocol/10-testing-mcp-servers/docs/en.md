# Testing MCP Servers

> Test the contract a host sees by checking messages, response shapes and tool-list changes as well as the tool's answer.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 7 · Lessons 2 and 3; Phase 2 · Lesson 11
**Time:** ~40 minutes

## Learning Objectives

- Build a black-box conformance harness that tests any stdio MCP server command against protocol rules.
- Generate seeded, schema-guided fuzz arguments that mimic a confused model, and check the server never crashes, hangs or returns malformed results.
- Diff tool-list snapshots between releases and flag breaking changes.
- Recognise the most common server bugs from the harness output.

## The Problem

Suppose your calculator returns the right sum in its unit test, yet the host waits until its deadline for that result. A server has to do more than compute a value. Check the boundary around the handler for these failures.

- It prints a startup banner to stdout, and strict clients drop it (Lesson 2).
- It returns the request id `4242` as the string `"4242"`, and the client never matches the response.
- It crashes on `{"a": "1"}` because nobody validated types, and models do send strings for integers.
- It has a non-daemon thread, so it never exits when the host closes it, and zombie processes pile up.
- A release makes an optional parameter required, and every agent prompt that worked yesterday now gets errors.

Drive the process the way a host would and inspect its actual messages. That gives you evidence about the protocol and shutdown behaviour that a direct function call can't supply.

## The Concept

```
 conformance harness (black box)                 any stdio server command
 ┌──────────────────────────────────┐   stdin   ┌────────────────────┐
 │ protocol checks: discover, ids,  │ ────────► │                    │
 │   error codes, _meta, versions   │           │   server under     │
 │ listing checks: order, cache     │ ◄──────── │   test             │
 │   fields, names, schemas         │   stdout  │                    │
 │ seeded fuzzing from inputSchema  │           └────────────────────┘
 │ hygiene: stdout, latency, exit   │
 └──────────────────────────────────┘
 snapshot diff: tools/list (release N) vs tools/list (release N+1) -> BREAKING / ok / review
```

| Layer | What it catches | Speed |
|-------|----------------|-------|
| Unit tests on handlers | Wrong answers, bad edge cases | Milliseconds |
| Conformance harness | Protocol violations, crashes, hygiene | Seconds |
| Seeded fuzzing | Inputs nobody thought of; crashes on wrong types | Seconds, reproducible |
| Snapshot diff | Breaking changes to the tool contract | Milliseconds |
| Evals with a real model | Whether models use the tools well (Phase 11) | Minutes, costs money |

### Fuzzing for MCP

Use the tool's `inputSchema` to generate recognizable arguments. Include the kinds of ordinary input mistakes a model might make.

- strings for numbers
- missing or extra fields
- very long or empty strings
- values outside an enum
- nulls

Keep the seed with each run so you can reproduce the same test inputs when checking a fix.

### Breaking changes

Start with a call a client could make against the previous release. If the same valid call now fails or has a different contract, existing callers need a migration.

| Change | Verdict |
|--------|---------|
| Removing a tool or parameter | Breaking |
| Making a parameter required | Breaking |
| Narrowing a type or enum | Breaking |
| Adding an optional parameter or a new tool | Safe |
| Changing a description | Safe for the protocol, but can change model behaviour, so review it |

## Build It

```bash
cd code
python3 main.py
```

The two bundled servers, `good` and `buggy`, let you compare an implementation that satisfies the checks with one that has eleven documented mistakes. Look for the `# bug:` comments in the fixture when you investigate a failed check.

### Step 1: drive the process like a host

`Proc` starts the fixture process and gives one thread responsibility for reading stdout. That thread separates JSON-RPC messages from other output and reports end-of-stream promptly, so waiting tests can distinguish an exit from a timeout.

### Step 2: protocol checks

```python
r = p.request("server/discover", mid=4242)
check("response id echoes request id (type too)", isinstance(r, dict) and r.get("id") == 4242 and type(r["id"]) is int, ...)
check("unknown method -> -32601", err_code(p.request("bogus/method")) == -32601)
check("missing _meta -> -32602", err_code(p.request("tools/list", meta=False)) == -32602)
```

Compare each response with one rule. A failure should identify both the expected behaviour and the observed response so the maintainer knows which part of the contract to inspect.

### Step 3: schema-guided fuzzing

Look at how `fuzz_value()` uses a seeded random generator to choose test values. Ordinary strings such as an empty value, a person's name or a name in another script exercise different cases in a text field. A value with the wrong type should produce a controlled validation error.

The fixture receives 40 schema-guided calls. Each reply should have a `content` list and a boolean `isError`. Recording process exits separately keeps the report from treating a missing response as a successful validation.

### Step 4: the report

```text
good server: 18/18 checks pass
  PASS  server/discover lists the current version
  PASS  results carry resultType
  PASS  response id echoes request id (type too)
  PASS  unknown method -> -32601
  PASS  missing _meta -> -32602
  PASS  unsupported version -> -32022 with supported list
  PASS  malformed JSON -> -32700, server keeps going
  PASS  notifications get no reply
  PASS  tools/list order is stable
  PASS  tools/list has ttlMs and cacheScope
  PASS  tool names valid, inputSchema is an object
  PASS  unknown tool -> -32602
  PASS  fuzz: 40 schema-guided calls, no crash or hang
  PASS  fuzz: every reply well-formed
  PASS  wrong argument type -> isError result
  PASS  tools/list under 100 ms
  PASS  stdout carries only JSON-RPC
  PASS  exits within 2s when stdin closes
```

```text
buggy server: 6/18 checks pass
  PASS  server/discover lists the current version
  FAIL  results carry resultType
  FAIL  response id echoes request id (type too)  (sent 4242, got '4242')
  PASS  unknown method -> -32601
  FAIL  missing _meta -> -32602
  FAIL  unsupported version -> -32022 with supported list
  FAIL  malformed JSON -> -32700, server keeps going  (no reply within 1s)
  PASS  notifications get no reply
  FAIL  tools/list order is stable
  FAIL  tools/list has ttlMs and cacheScope
  PASS  tool names valid, inputSchema is an object
  FAIL  unknown tool -> -32602
  FAIL  fuzz: 40 schema-guided calls, no crash or hang  (9 crashed the server, 0 hung)
  PASS  fuzz: every reply well-formed
  FAIL  wrong argument type -> isError result  (no reply)
  PASS  tools/list under 100 ms
  FAIL  stdout carries only JSON-RPC  (junk: 'buggy-server v0.1 starting')
  FAIL  exits within 2s when stdin closes
```

Use the report to decide which part of the server needs a fix.

- **The banner and the shutdown hang** are one-line fixes.
- **"No reply within 1s" for malformed JSON** means a client would wait for its timeout on every bad line.
- **Nine of forty fuzzed calls killed the process.** In a host, each one takes the server's tools away until it restarts (Lesson 9).

### Step 5: snapshot diff

Save the previous release's `tools/list` output. Comparing it in CI catches compatibility changes even when both the old and the new handler pass their own unit tests.

```text
Snapshot diff between releases
  BREAKING tool removed: tag
  ok       tool added: farewell
  ok       add: optional parameter 'c' added
  BREAKING greet: 'lang' is now required
  BREAKING greet: 'lang' no longer accepts ['hi']
  review   greet: description changed (models may behave differently)
```

- A BREAKING line should fail the build. The exception is a release that is meant to break things. Then it needs a new tool name or a deprecation period.
- The "review" line is a reminder that a description is a prompt. "Always use French unless told otherwise" will change what models do, even though no schema changed.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Tool | Role |
|------|------|
| MCP Inspector | Interactive: connect, list, call, and watch the JSON-RPC traffic |
| SDK in-memory transports | Fast tests of a server without spawning a process |
| This harness (or a conformance suite) in CI | Every server, every commit, black-box |
| Property-based testing libraries (Hypothesis and similar) | Richer fuzzing from schemas |
| Model evals (Phase 11) | Whether real models pick and use the tools correctly |

## Ship It

`outputs/skill-mcp-server-testing.md` is a skill for testing an MCP server before release. It covers:

- a conformance checklist
- seeded schema-guided fuzzing
- hygiene checks (stdout, shutdown, latency)
- a tool-list snapshot with breaking-change rules
- where each layer runs in CI

## Exercises

1. **Easy.** Fix three of the buggy server's bugs and re-run. Which checks flip to PASS?
2. **Medium.** Add a check that `structuredContent`, when present, matches the tool's `outputSchema` (Lesson 3).
3. **Medium.** Group the fixture's validation results by field and expected type. Which handler changes make invalid fields consistently produce a well-formed error result?
4. **Hard.** Port the harness to Streamable HTTP (Lesson 6): add header checks (-32020 on mismatch), status codes, and an Origin check. Which stdio checks no longer apply?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Conformance test | "Protocol test" | A black-box check that a server follows the protocol's rules |
| Schema-guided fuzzing | "Fuzz the tools" | Generating mostly-valid and deliberately wrong arguments from `inputSchema`, with a seed |
| Snapshot test | "Golden file" | Saving `tools/list` output and diffing it against the next release |
| Breaking change | "Broke the API" | A change that makes a previously valid call fail or behave differently |
| Hygiene checks | "Ops checks" | Clean stdout, exit on stdin close, reasonable latency |

## Further Reading

- [MCP Inspector](https://github.com/modelcontextprotocol/inspector)
- [MCP specification 2026-07-28: Base protocol](https://modelcontextprotocol.io/specification/2026-07-28/basic)
- [Hypothesis: property-based testing for Python](https://hypothesis.readthedocs.io/)
- [Semantic Versioning](https://semver.org/)
- [Google, OSS-Fuzz documentation](https://google.github.io/oss-fuzz/)
