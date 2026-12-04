# Secrets and Credentials

> Give the model a name for the credential and let trusted code supply its value only to the tool that needs it.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 0 · API keys, providers & rate limits; Phase 12 · Data exfiltration paths
**Time:** ~35 minutes

## Learning Objectives

- Trace where a credential might be copied when an application sends prompts, tool results or traces.
- Build a secret broker: the model uses handles, and real values are bound to a tool, an argument and a set of hosts.
- Scrub tool results for known secret values and credential patterns before they reach the model or the logs.
- Give subprocesses an allow-listed environment, and choose short-lived, narrowly scoped credentials for every tool.

## The Problem

Your support agent needs to read a profile from GitHub. The HTTP client needs a credential. The model only needs to choose the lookup and read the profile that comes back.

If you put the credential in the model’s instructions, the value travels with the request. Depending on your logging configuration, copies can also end up in traces or stored transcripts. Even an HTTP client that gets its credential separately can bring it back in a verbose error.

Keep the value in trusted application code. Let the model request the authorized lookup by name, then clean the result before returning it. That gives you two places to check: who can use the credential and what the rest of the agent can see afterward.

## The Concept

### Where secrets leak into the context

| Path | Example | Fix |
|------|---------|-----|
| Prompt | Token in the system prompt or a tool description | Handles, never values |
| Tool arguments | The model writes the token into a call | The broker fills it in after the model is done |
| Tool results | Error messages or diagnostic output containing credentials | Scrub results; allow-listed env for subprocesses |
| Files the agent reads | Old configs, notebooks, logs with keys | Scrub by pattern; deny rules for secret files (Lesson 6) |
| Traces and logs | Full request/response logging | Scrub before logging (Lesson 11) |

### The broker

The model knows the handle `{{secret:github_token}}`. It can put that handle in a request, but learning the name grants no extra permissions. A *broker* keeps the real value and checks the request against three restrictions before it uses the credential.

| Binding | How it applies to the profile lookup |
|---------|--------------------------------------|
| Tool | The configured HTTP client handles authenticated requests. |
| Argument | Only the client's `authorization` argument receives the credential. |
| Host | The client may send this credential to `api.github.com`. |

Follow the lookup from the prompt to the profile. The model supplies a handle. The broker looks up its configuration and checks the tool, argument and host. After those checks pass, the broker builds the arguments the HTTP client needs. That private copy belongs inside trusted code. The model and the trace should receive only the scrubbed result.

### The credential itself should be small

The broker controls where the application uses a credential. The issuing service controls which operations the credential can perform and how long it lasts. A profile lookup needs only the permissions for that lookup. Lesson 4 calls this *least privilege*.

| Instead of | Use |
|------------|-----|
| A personal access token with every scope | A GitHub App installation token for one repo, valid for an hour |
| Long-lived cloud keys | Role-based, short-lived credentials (AWS STS, GCP workload identity) |
| One API key shared by all users | Per-user OAuth tokens obtained through the app, scoped to what the agent needs |
| The admin DB user | A role that can run the queries the tools use, and nothing else |

## Build It

Start with the offline broker tests. The tools in this example use local fixtures, so you can inspect the authorization decisions without an account or a live token.

```bash
cd code
python3 -m unittest -v test_main
```

### Step 1: bind a secret

```python
Secret(f"Bearer {GITHUB_TOKEN}", tools={"http_request"}, arg="authorization", hosts={"api.github.com"})
```

Read this as configuration for the profile lookup. The HTTP client may receive the credential in its authorization field for the listed host. A separate service or operation can have its own credential with a different scope and expiry.

### Step 2: resolve handles, or refuse

```python
for name in HANDLE.findall(v):
    s = self._secrets.get(name)
    if tool not in s.tools:
        return {}, f"secret {name!r} can't be used with {tool}"
    if k != s.arg:
        return {}, f"secret {name!r} can only go in '{s.arg}', not '{k}'"
    host = re.sub(r"^https?://([^/:]+).*", r"\1", args.get("url", ""))
    if s.hosts and host not in s.hosts:
        return {}, f"secret {name!r} can't be sent to {host or 'that destination'}"
```

A missing handle or a failed binding stops the call before execution. The caller gets an error string that names the restriction. A valid request reaches the backend with the substituted arguments. Keep those arguments out of request traces and exception reports.

The example uses a small host check for fixed, scripted URLs. For a real HTTP client, use a trusted URL parser, require HTTPS and enforce the destination policy on redirects as well. Keep endpoint configuration under the application's control.

### Step 3: scrub every result

```python
result = tools[tool](**real_args)
clean, _ = scrub(result, [s.value for s in self._secrets.values()])
```

First, replace any complete secret value the broker knows with `[REDACTED]`. Then check for the recognizable credential formats in `PATTERNS`. The second pass can catch a value that appeared in a file or response even though this broker didn't supply it.

Treat the cleaned result as the first version eligible for the trace or the next model message. Pattern matching alone can't guarantee that every credential or complete private key has been removed. Prefer returning the fields the caller needs and sanitizing failures at the source as well.

### Step 4: allow-list the child environment

```python
SAFE_ENV = ("PATH", "LANG", "LC_ALL", "TZ")

def child_env(parent: dict[str, str]) -> dict[str, str]:
    env = {k: parent[k] for k in SAFE_ENV if k in parent}
    env["HOME"] = "/tmp/agent-home"
    return env
```

Build a fresh child environment from the settings this process needs. `child_env` copies allow-listed entries that are present and supplies a separate home path. If the parent later gains a new credential variable, it stays out of the child by default. The filesystem permissions for that home directory are a separate responsibility.

### Read the demo output

These selected lines show the successful lookup, a cleaned error response and a cleaned file result.

```text
  use the token for its job      http_request ->  {"login": "ram", "repos": 42}
  API echoes the token back      http_request ->  500 error. request headers: {'Authorization': '[REDACTED]'}
  file with someone else's key   read_file    ->  aws: /   key: [REDACTED] /   region: eu-west-1
```

1. The scripted HTTP lookup returns the profile. The credential was available where the lookup needed it.
2. An error from the same client goes through the scrubber too. The reply retains the status and header name for diagnosis, while the header value is replaced.
3. The file result contains a different credential format. Its value is replaced even though it wasn't one of the broker's own values. The demo also checks each configured binding and shows that the child receives only its environment settings and assigned home directory.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Tool or practice | What it gives you |
|------------------|-------------------|
| HashiCorp Vault, cloud secret managers | Central storage, audit, and dynamic secrets created per use with a short TTL |
| AWS STS, GCP workload identity, Azure managed identity | Short-lived cloud credentials with no long-lived key to leak |
| GitHub Apps | Installation tokens scoped to chosen repos and permissions, valid for an hour |
| OAuth for MCP and tool platforms | Per-user tokens obtained by the host and used by the server; the model never handles them (Phase 7 · Auth for remote servers) |
| gitleaks, trufflehog, GitHub secret scanning | Credential patterns for `scrub`, and scanning of repos and logs |
| Coding agents | Run commands with a filtered environment and deny reads of `.env` and key files by default or by rule |

One rule for after the fact: if a key ever appears in a transcript or trace, treat it as leaked and rotate it. Scrubbing later doesn't un-send it to the model provider or your log pipeline.

## Ship It

`outputs/skill-secrets-review.md` is a skill for reviewing how an agent handles credentials. It walks through five steps:

1. Find every place a value could enter the context.
2. Replace values with brokered handles.
3. Bind each secret to a tool, argument and host.
4. Scrub results and logs.
5. Shrink each credential's scope and lifetime.

## Exercises

1. **Easy.** Add redaction coverage for Stripe-style `sk_live_` and `rk_live_` values using synthetic fixtures. Decide how your policy handles test credentials and add a separate case for that decision.
2. **Medium.** Give the HTTP tool a structured error containing a status, a request ID and private diagnostic fields. Return only the status and request ID. Test that the model-facing reply and the logged event follow the same rule.
3. **Medium.** Add a TTL: each `Secret` gets `expires_at`, and the broker mints a fresh value through a `refresh()` callback when it has expired. Test with a fake clock.
4. **Hard.** Launch a child process with `child_env` and a synthetic parent environment containing an extra dummy setting. Have the child report only whether its variable names match the expected set. Cover an absent optional setting and a newly added parent variable.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Secret handle | "Placeholder" | A name the model uses instead of a credential value |
| Secret broker | "Credential proxy" | Code that substitutes real values into tool calls under binding rules |
| Binding | "Scope" | The tool, argument and destination a secret may be used with |
| Scrubbing | "Redaction" | Removing secret values and credential patterns from text before anyone reads it |
| Short-lived credential | "Ephemeral token" | A credential that expires in minutes or hours, so a leak has a deadline |
| Rotation | "Revoke and reissue" | Replacing a credential after it may have leaked |

## Further Reading

- [OWASP, Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [HashiCorp Vault: dynamic secrets](https://developer.hashicorp.com/vault/tutorials/db-credentials/database-secrets)
- [GitHub: generating an installation access token for a GitHub App](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app)
- [AWS: temporary security credentials in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html)
- [gitleaks](https://github.com/gitleaks/gitleaks)
- [Model Context Protocol: authorization](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization)
