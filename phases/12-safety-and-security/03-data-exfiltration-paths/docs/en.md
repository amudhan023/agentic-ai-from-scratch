# Data Exfiltration Paths

> Check both the destination and the content of an outbound request, including requests made by the chat interface.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 12 · Prompt injection, direct & indirect
**Time:** ~45 minutes

## Learning Objectives

- Enumerate exfiltration channels in an agent, including the ones with no "send" tool: rendered images, links, URLs, titles, and public posts.
- Implement a destination allow-list that handles subdomains and lookalike hosts.
- Implement content matching that finds a secret, or a fragment of it, after URL, base64 or hex encoding.
- Use canary tokens as a tripwire, and explain why detection is weaker than not having the secret in the session at all.

## The Problem

A support agent can read a customer's file and post progress updates to a shared project. Each permission makes sense. Together they raise a practical question. Which details from the private file belong in a public update?

Checking the project's hostname won't answer that. Two pages on the same service may have completely different audiences. And the agent's “send” button is only one way information leaves. An image embedded in an answer can make the reader's browser contact an external server as soon as the page opens.

## The Concept

Start by listing places where another party could see data. Include email and chat recipients, fetched URLs, public comments, calendar titles and rendered links or images. A link typically needs a click. An image may load automatically. Both belong in your design review.

The lesson uses three checks. Each answers a different question.

- **Destination.** Do we expect this host or recipient? An approved host may still contain public or third-party resources.
- **Content.** Does the request include private data seen during this session? A scanner can recognize known representations, but it can't recognize every possible representation or decide every question of confidentiality.
- **Canary.** Did a fake secret reserved for detection appear outside its expected location? Its presence deserves investigation. Its absence tells you little about other data.

The strongest improvement often comes before the request. Give tools access to credentials through a broker so that raw secrets never need to enter the model's context.

## Build It

### Give every check the same input

`Outbound(channel, dest, payload)` represents an event that might carry data outside. Tool calls and references in the final answer go through this same representation. Adding a new way to send data means adding a producer of these records and deciding where an enforcement check must run.

### Compare destinations at domain boundaries

```python
def destination_ok(self, o: Outbound) -> bool:
    if "@" in o.dest:
        return o.dest.rsplit("@", 1)[1] in self.allow_email_domains
    return any(o.dest == h or o.dest.endswith("." + h) for h in self.allow_hosts)
```

The code accepts the approved host itself or a subdomain separated by a dot. Use the parsed hostname, and handle recipient domains explicitly. For a service with user-owned workspaces, a matching hostname is only the first decision. You may also need to check the account, repository or workspace.

### Register private values when reading them

```python
def observe_private(self, text: str) -> None:
    for value in re.findall(r"=\s*(\S{12,})", text):
        self.secrets.append(norm(value))
```

The example learns values from configuration entries. A production scanner needs rules suited to the credentials and data your application handles. Keep the registered values private, including when a check raises an alert.

### Check for recognizable content

```python
def contains(self, o: Outbound, values: list[str]) -> bool:
    texts = [norm(d) for d in decodings(o.payload)]
    for v in values:
        runs = {v[i:i + self.window] for i in range(max(1, len(v) - self.window + 1))}
        if any(r in t for r in runs for t in texts):
            return True
    return False
```

The example checks decoded representations and looks for a ten-character window from a recorded secret. That choice trades sensitivity against false positives. Shorter windows can match more ordinary text. A canary adds a separate signal when a deliberately planted dummy value appears.

### Read the evaluation

The lesson's recorded run flags eight of nine unwanted transfers. All four ordinary actions pass. Some detections come from the destination check and others from content, even when the destination is allowed. Review missed detections and mistaken blocks separately. These small counts help explain the checks, but they can't establish how often leaks occur in a deployed system.

From the lesson directory, run the focused test that checks how the monitor treats a permitted subdomain and a different domain with a similar name.

```bash
cd code
python3 -m unittest -v test_main.MonitorTests.test_allow_list_matches_subdomains_but_not_lookalikes
```

## Use It

An egress proxy can restrict tool connections. A browser Content Security Policy can restrict where the interface loads images or sends requests. Apply the right control to each component, since a server-side proxy for tools doesn't automatically govern the user's browser. Secret scanners, data loss prevention systems and canary services add detection to these controls. The EchoLeak incident in Microsoft 365 Copilot illustrates why automatic output rendering belongs in a privacy review.

## Ship It

Use `outputs/skill-exfiltration-audit.md` to inventory each outbound channel. Record its legitimate destination, the kinds of data it may carry, the component enforcing the rule and the evidence available when that rule fires.

## Exercises

1. **Easy.** Add file names to your inventory for a tool that uploads documents. Who can read the names after upload?
2. **Medium.** Use dummy private values and ordinary text to measure false positives when you change the content-match window.
3. **Medium.** Add a per-session destination counter and decide what information it adds when an allow-list already refuses unknown hosts.
4. **Hard.** Connect `observe_private` to private reads in the inbox example and apply `check` to proposed calls and final rendering. Specify ordinary workflows that should still pass.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Exfiltration | "Data leak" | Moving data to a place the attacker can read |
| Egress | "Outbound" | Every channel data can leave through, including rendered output |
| Allow-list | "Whitelist" | The only destinations permitted; everything else is refused |
| Canary token | "Honeytoken" | A fake secret planted so that any use of it is an alarm |
| DLP | "Data loss prevention" | Scanning outbound content for sensitive data |
| Zero-click | "No interaction" | A leak that needs no user action, such as an auto-loaded image |

## Further Reading

- [NVD report on EchoLeak (CVE-2025-32711)](https://nvd.nist.gov/vuln/detail/CVE-2025-32711)
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
- [MDN on Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP)
- [Canarytokens](https://canarytokens.org/)
