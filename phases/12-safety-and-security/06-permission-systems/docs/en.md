# Permission Systems

> A permission system checks every proposed tool call against the same rules and records why the call may proceed, needs approval or must stop.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 2 · Human approval gates; Phase 10 · Terminal agents
**Time:** ~50 minutes

## Learning Objectives

- Express an allow, ask or deny decision as a tool name and a tool-specific rule.
- Resolve rules from the organization, project, user and current session.
- Check the whole action, including every command in a pipeline and the resolved path of a file.
- Explain how run modes change default decisions and how to scope a session grant to one action.

## The Problem

Your team wants the agent to run tests and read diffs without interrupting developers. Publishing a change needs review. You also want to approve one edit to a test file without granting access to every test for the rest of the day.

A single confirmation button can't express who made each decision or which future calls it covers. A permission rule records the owner, the operation, the resource and the effect. When the agent asks for an action, code checks the applicable rules before anything runs.

## The Concept

### A rule

```text
allow  Bash(git status:*)            prefix: "git status" and "git status -s", not "git statusx"
deny   Read(./.env)                  a path, resolved against the project
deny   Read(**/.ssh/**)              a glob that matches anywhere
allow  WebFetch(domain:docs.python.org)   a host and its subdomains
ask    Bash(git push:*)
```

Read `allow Bash(git status:*)` from left to right. It gives an effect, identifies a tool and describes which arguments the rule covers. The final part is called a *specifier*. Interpret it according to the tool.

| Tool | Specifier means | Match rule |
|------|-----------------|------------|
| Bash | Command prefix | On a word boundary |
| Read, Edit | File path | Normalised first |
| WebFetch | Host | Exact host or subdomain suffix |

### Layers and precedence

| Layer | Written by | Example |
|-------|------------|---------|
| org | Security / IT, deployed centrally | deny reading secrets, deny `curl`, disable bypass mode |
| project | The team, committed to the repo | allow tests and git read commands, ask for push |
| user | You, on your machine | allow edits in `src/` |
| session | "Yes, don't ask again" during a run | allow this exact file |

Collect matching rules across all four layers. Rank them by effect first. Deny has priority over ask, and ask has priority over allow. An earlier layer breaks ties between rules with the same effect. If nothing matches, consult the mode. In the default mode an unmatched request asks for approval.

This matters when two people disagree. A user's allow rule for pushes doesn't cancel the project's ask rule. The decision names the project rule, giving the developer a reason for the prompt. AWS IAM also gives explicit denies precedence when it evaluates policies.

### Check what each command will do

| Request | What the checker needs to decide |
|---------|----------------------------------|
| `git status -s` | Does the command start with the approved words? |
| `git status && git diff` | Does each command have permission to run? |
| `git status > status.txt` | Does the write need approval, even though checking status is read-only? |

The local checker recognizes a limited set of shell forms. A substitution or redirection calls for review even if the ordinary command prefixes would be allowed. Use an isolated runtime for the shell itself.

### Modes

| Mode | Behavior in this implementation |
|------|----------------------------------|
| default | Ask when no rule matches. |
| acceptEdits | Allow an unmatched edit inside the project. Other unmatched operations still ask. |
| plan | Deny commands and writes. Read-only requests still respect explicit rules, and unmatched project reads can proceed. |
| bypass | When the organization permits this mode, allow otherwise unmatched requests. Explicit denies and asks still apply. |

Compare these defaults with explicit rules. For example, the project's push rule still requires approval even in a more permissive mode. Plan mode can add a restriction to a call that would otherwise be allowed.

## Build It

From the lesson directory, run these offline checks on rule selection and session scope.

```bash
cd code
python3 -m unittest -v test_main.PermissionsTests.test_deny_beats_ask_beats_allow_across_layers test_main.PermissionsTests.test_session_grant_is_narrow
```

### Step 1: parse and match

```python
if tool == "Bash":                                  # "git status:*" = prefix, else exact
    if rule.spec.endswith(":*"):
        prefix = rule.spec[:-2]
        return arg == prefix or arg.startswith(prefix + " ")
    return arg == rule.spec
```

For this matcher, the character after the prefix must be a space, or the whole string must equal the prefix. That covers `git status -s` while keeping `git statusx` outside the rule.

### Step 2: normalise paths

```python
def norm_path(path: str, cwd: str = "/repo") -> str:
    return posixpath.normpath(path if path.startswith("/") else posixpath.join(cwd, path))
```

A file named `README.md` in the project should receive the same decision whether the caller supplies its absolute path or `./README.md`. Normalize relative paths against the project's working directory before comparing them. This function works with path text. A real file tool also needs to resolve filesystem links and enforce the boundary when opening the file.

### Step 3: resolve across layers

```python
hits = [r for r in self.rules if matches(r, tool, arg, self.cwd)]
top = max(hits, key=lambda r: (RANK[r.effect], -LAYERS.index(r.layer)), default=None)
if top and top.effect == "deny":                       # deny always wins, in every mode
    return Decision("deny", f"rule: {top}")
```

Keep the winning rule and its layer in the decision record. For a protected file, the person reading a denial needs to know whether to consult the project maintainer or the organization that owns the rule.

### Step 4: split shell commands

```python
parts, risky = split_shell(arg)
decisions = [(p, self._one("Bash", p)) for p in parts]
worst = max(decisions, key=lambda d: RANK[d[1].effect])
if risky and worst[1].effect == "allow":
    return Decision("ask", "command has substitution or redirection; prefix rules can't vouch for it")
```

Follow `git status && git diff` through the code. Both segments match project allow rules. If any segment needed review, the whole request would need review. A deny on one segment would stop the whole request. If all segments look allowed but `split_shell` flags a substitution or redirection, the function raises the decision to ask.

### Output

These rows are an excerpt from the original decision table. The policy checker classifies the requests without executing them.

```text
call                                                    default     acceptEdits plan        why (default mode)
Bash(git status)                                        allow       allow       deny        rule: allow Bash(git status:*) [project]
Bash(git push origin main)                              ask         ask         deny        rule: ask Bash(git push:*) [project]
Read(src/app.py)                                        allow       allow       allow       rule: allow Read(./**) [project]
Edit(src/app.py)                                        allow       allow       deny        rule: allow Edit(./src/**) [user]
Edit(tests/test_app.py)                                 ask         allow       deny        no rule matched
WebFetch(https://docs.python.org/3/library/re.html)     allow       allow       allow       rule: allow WebFetch(domain:docs.python.org) [project]

ask -> 'yes, don't ask again this session':
  before: ask
  granted: allow Edit(tests/test_app.py) [session]
  after: allow | other test file: ask
```

Compare the two edit rows. The source file matches an explicit user rule. The test file has no initial match, so changing the mode changes its result. In default mode, granting a session exception for that exact test file leaves the other test file subject to approval.

### Run the tests

```bash
python3 -m unittest -v test_main.RuleTests.test_rule_parsing test_main.RuleTests.test_bash_prefix_needs_a_word_boundary
```

When adding a new rule, check at least one request it should match and a similar request it should leave alone. Inspect both the effect and the recorded reason.

## Use It

| Tool | Permission model |
|------|------------------|
| Claude Code | `allow` / `ask` / `deny` rules like `Bash(npm run test:*)`, `Read(./.env)`, `WebFetch(domain:...)`; managed (org), project, user and local settings; modes including default, acceptEdits, plan and bypassPermissions |
| OpenAI Codex CLI | Approval policies (when to ask) combined with sandbox modes (read-only, workspace-write, full access) |
| Cursor, Cline, Windsurf | Command allow/deny lists and auto-approve settings per tool type |
| AWS IAM, Cedar, OPA | General policy engines with the same idea: explicit deny wins; decisions come with a reason |
| MCP hosts | Per-server and per-tool approval, often with "always allow" (Phase 7) |

For a larger application, consider where to attach checks that aren't covered by a local tool name.

- Rules for MCP tools by server name (`mcp__github__create_issue`).
- Hooks that run your own code before a call, for checks a rule can't express.

## Ship It

`outputs/skill-permission-rules.md` is a skill for writing a permission rule set for a coding agent or tool-using agent. It produces:

1. Org denies first.
2. Project allows and asks.
3. Test cases for harmless compound commands and equivalent project paths.
4. A decision table like the one above.

## Exercises

1. **Easy.** Add `Bash(npm run test:*)` as a project allow rule. Compare the decisions for `npm run test`, `npm run test --silent` and `npm run tests`. Explain the word boundary in each case.
2. **Medium.** Give `Permissions` a fake filesystem with two harmless fixture files. Add an alias for the file that requires approval and check that the alias receives the same decision as its target.
3. **Medium.** Add MCP rules for a whole server, such as `mcp__github`, and for an individual tool, such as `mcp__github__create_issue`. Confirm that a server-level deny takes precedence over a tool-level allow.
4. **Hard.** Specify a small supported shell grammar and parse harmless fixtures for pipelines, quoted filenames and redirected output. Check every segment before execution. Assert that invalid or unsupported input requires review or is rejected, and that an ordinary permitted pipeline still works.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Permission rule | "Allowlist entry" | An effect (allow / ask / deny) plus a tool and specifier it matches |
| Specifier | "Pattern" | The tool-specific part: command prefix, path glob, domain |
| Layer | "Settings scope" | Who wrote the rule: org, project, user, session |
| Explicit deny | "Hard block" | A deny that no allow anywhere can override |
| Mode | "Autonomy level" | What happens when no rule matches, and which tools may run at all |
| Compound command | "One-liner" | Several commands joined by operators, each needing its own decision |

## Further Reading

- [Anthropic, Claude Code: identity and access management (permissions)](https://docs.anthropic.com/en/docs/claude-code/iam)
- [Anthropic, Claude Code settings](https://docs.anthropic.com/en/docs/claude-code/settings)
- [OpenAI, Codex CLI](https://github.com/openai/codex)
- [AWS, IAM policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [Cedar policy language](https://www.cedarpolicy.com/)
- [GNU Bash manual: shell operation](https://www.gnu.org/software/bash/manual/html_node/Shell-Operation.html)
