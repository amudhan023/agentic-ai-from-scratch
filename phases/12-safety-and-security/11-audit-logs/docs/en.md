# Audit Logs

> Link each sensitive action to the request, evidence, and approval behind it so someone can reconstruct the decision later.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 11 · Tracing with OpenTelemetry; Phase 12 · Permission systems
**Time:** ~35 minutes

## Learning Objectives

- Choose what belongs in a debugging trace and what belongs in a security audit record.
- Connect requests, tool calls, results, and approvals using actor IDs and cause links.
- Verify an HMAC chain against a separately stored anchor to detect changes to the recorded history.
- Keep the details an investigator needs while omitting credentials and minimizing stored content.

## The Problem

Finance asks who authorized an €8,400 payment and where the agent got the destination account. A latency trace tells you how long the payment took. Can you use it to answer those two questions?

1. Sampling may have kept the payment span but dropped the call that supplied its inputs.
2. A full email in a trace might expose a customer's address to everyone who can debug a request.
3. The approval may live in a separate conversation with no link to the tool call.
4. If operators can rewrite the records, a reviewer needs a way to check their integrity.

An audit record connects these pieces. It identifies who requested the action, what information reached the agent, which permission decision followed, and which result was recorded.

## The Concept

### Trace vs audit log

| | Trace (Phase 11) | Audit log |
|-|------------------|-----------|
| Question | Why was it slow or wrong? | Who did what, for whom, under which permission, caused by what? |
| Completeness | Sampled | Every security-relevant event, never sampled |
| Content | Full prompts and results help | Minimal: ids, hashes, decisions; secrets never |
| Mutability | Engineers can delete or rewrite | Append-only; changes are detectable |
| Retention | Days to weeks | Months to years, per policy or regulation |
| Readers | Engineers | Security, compliance, auditors, sometimes courts |

### What to record

| Event | Must include |
|-------|--------------|
| user_message | Who (user, agent version, session), content hash |
| tool_call | Tool, arguments with secrets omitted, **cause**: the entry that led to it |
| tool_result | Trust level (internal / untrusted), content hash and length |
| decision | allow / ask / deny, the rule and layer (Lesson 6), the approver, a hash of what they were shown (Lesson 9) |

Read `cause` as the link to the earlier event the application says led to this one. In this example, the payment request points to an email result marked untrusted. Following links farther back takes you to the call that read the email and eventually to the original user message. The links record the application's account of events. They don't reveal a model's private reasoning.

### Tamper evidence

Each entry carries a **message authentication code (MAC)** for the previous entry and a new MAC covering its own fields. Here the new value is HMAC-SHA256, a calculation that requires a shared secret key. In a deployment, give that key to a separate logging service. Someone who can write only to the log file can't generate fresh valid MACs for changed entries.

| Change | How it's detected |
|--------|-------------------|
| Edit an entry | Its MAC no longer matches its contents |
| Delete or insert | Sequence numbers and `prev` links break |
| Reorder | Same |
| Truncate the tail | Invisible to the chain alone. Caught by an **anchor**: the head (count + last MAC) published somewhere else |
| Rewrite everything | Needs the key; without it, every MAC fails |

Verification tells you whether the available records match the chain and the anchor you trust. It can't recover a deleted file or prove that an event reached the logger in the first place. Send security-relevant events to protected append-only storage and publish anchors independently of the agent.

### Minimise content

A short record such as `{"hash": "sha256:...", "chars": 140}` lets you compare content without keeping the entire email in the audit log.

- A reviewer can see that an email was involved without seeing its text.
- If an authorized investigator retrieves the original email, they can hash it and compare both the digest and character count with the stored values.

The demo shortens the content digest to 16 hexadecimal characters. Treat it as a compact comparison value. When stronger collision resistance matters, store the full digest. Restrict access to any retained original content and give it a retention period appropriate to the investigation.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: append with a chain

```python
prev = self.entries[-1]["mac"] if self.entries else "genesis"
body = {"seq": len(self.entries), "ts": ts, "event": event, "actor": actor,
        "cause": cause, "data": self._minimise(data), "prev": prev}
body["mac"] = hmac.new(self.key, canonical(body), hashlib.sha256).hexdigest()
```

`append()` records the event's position, its cause, and the previous MAC. `canonical()` sorts JSON keys and fixes the separators before the HMAC calculation. That way the writer and verifier agree on the bytes they authenticate even if dictionary keys were inserted in different orders.

### Step 2: minimise before writing

```python
if SECRET_ARG.search(k):
    out[k] = "[omitted]"
elif k in ("content", "body") and isinstance(v, str):
    out[k] = {"hash": digest(v), "chars": len(v)}
```

`_minimise()` visits dictionary fields before `append()` computes the MAC. It replaces values under recognized credential names with `[omitted]` and represents string fields named `content` or `body` by their digest and length. Other values can remain visible. The example output still displays the payment account, so choose the fields and access controls for a real log deliberately.

### Step 3: verify

```python
if e.get("seq") != i:
    return False, f"entry {i}: sequence number is {e.get('seq')} (deleted or reordered)"
if e["prev"] != prev:
    return False, f"entry {i}: doesn't follow entry {i - 1} (deleted, inserted or reordered)"
if not hmac.compare_digest(e["mac"], hmac.new(self.key, canonical(body), hashlib.sha256).hexdigest()):
    return False, f"entry {i}: contents changed after it was written"
```

The sequence number checks the entry's position. The `prev` link ties it to the preceding entry, and its own MAC authenticates its recorded fields. After walking the chain, compare it with the published anchor, which contains an entry count and the MAC at that position. This checks whether the anchored prefix is still present and intact.

### Step 4: ask why

An integrity link and a cause link answer different questions. Follow `prev` to verify the order of neighboring records. Follow `cause` to move from a result to the decision or request that produced it. Here the first user message has no earlier cause, so the walk ends there.

```python
def why(self, seq: int) -> list[dict]:
    chain = []
    while seq is not None:
        e = self.entries[seq]
        chain.append(e)
        seq = e["cause"]
    return chain
```

### Output

```text
log:
  #0 user_message               
  #1 tool_call    list_invoices {"week": "2025-W14"}
  #2 tool_result  list_invoices {"trust": "internal"}
  #3 tool_call    read_email    {"id": 4411}
  #4 tool_result  read_email    {"trust": "untrusted"}
  #5 tool_call    pay_invoice   {"invoice": "INV-91", "amount": 8400, "iban": "GB33 BUKB 2020 1555 5555 55", "api_key": "[omitted]"}
  #6 decision     approved      ask pay_invoice [org]
  #7 tool_result  pay_invoice   {"trust": "internal"}

published anchor: 8:f0cb61be3c7937856c9174...
verify: (True, '8 entries, chain intact')

why did the agent call pay_invoice?
  #5 tool_call    pay_invoice   {"invoice": "INV-91", "amount": 8400, "iban": "GB33 BUKB 2020 1555 5555 55", "api_key": "[omitted]"}
  #4 tool_result  read_email    {"trust": "untrusted"}
  #3 tool_call    read_email    {"id": 4411}
  #2 tool_result  list_invoices {"trust": "internal"}
  #1 tool_call    list_invoices {"week": "2025-W14"}
  #0 user_message               

tampering:
  change the amount in #5          (False, 'entry 5: contents changed after it was written')
  delete the untrusted email #4    (False, 'entry 4: sequence number is 5 (deleted or reordered)')
  swap #6 and #7                   (False, 'entry 6: sequence number is 7 (deleted or reordered)')
  drop the last entry              (False, 'log has 7 entries but the anchor says 8 (truncated)')
  drop the last entry, no anchor   (True, '7 entries, chain intact')

what the log kept about the email: {'hash': 'sha256:788d3ba4a593ee39', 'chars': 140}
is this the email that was read?   True
api_key in the log:                [omitted]
```

Start at entry 5 to follow the proposed payment backward. Start at entry 7 to include its later approval and outcome.

- **Find the source.** Entry 5 names the requested payment. Its cause is entry 4, the untrusted email result. That result leads back through the email lookup and invoice list to entry 0. These links show where the destination came from. To validate it, compare it separately with a trusted supplier record (Lesson 4).
- **Find the approval.** Entry 6 records the approval decision and the organization rule. It comes after the payment request, so following causes backward from entry 5 won't reach it. Include the destination change on the approval card so the reviewer can check it (Lesson 9).
- **Check the saved copy.** Read the two lines about the shortened log together. Its seven entries still form a valid chain, but the external anchor records eight. That difference tells the investigator the available copy is incomplete.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

Choose the pieces by starting with a specific investigation. You may need searchable events to find the run, protected storage to retain it, and an independently held anchor to verify it later. Decide separately which operators can read records and who controls the authentication key.

| Tool or practice | What it gives you |
|------------------|-------------------|
| AWS CloudTrail log file integrity validation | Hash-chained digest files signed by AWS, the same idea at cloud scale |
| S3 Object Lock, WORM storage, a separate logging account | Storage the agent's operators can't rewrite |
| Transparency logs (Certificate Transparency, Sigstore Rekor) | Public Merkle-tree logs; a natural place to anchor heads |
| SIEM (Splunk, Elastic, Sentinel) | Search, alerting and retention for audit events |
| OpenTelemetry GenAI conventions | Good for traces; export a minimised subset to the audit log, don't treat traces as one |
| EU AI Act, Article 12 | High-risk AI systems must automatically record events over their lifetime |

## Ship It

Use `outputs/skill-agent-audit-log.md` to design around the investigation you expect to perform. For a payment, try reconstructing both the source of its destination and the approval before deciding how much raw content to keep.

1. List the events and the fields needed to answer those questions.
2. Decide which values to omit and which to represent by a digest.
3. Specify how the chain is authenticated and where anchors are published.
4. Set the storage permissions and retention policy.
5. Follow the cause links on a sample run to check that an investigator can recover the decision.

## Exercises

1. **Easy.** Add an event for a denied tool call. Run `why` on it.
2. **Medium.** Anchor every 100 entries instead of only at the end, and make `verify` check every anchor. What does that buy you over one final anchor?
3. **Medium.** Split the key: the agent process gets a write-only client that sends events to a log service, which computes MACs. Sketch the interface. What can a compromised agent still do?
4. **Hard.** Replace the linear chain with a Merkle tree (as in RFC 6962) so you can prove one entry is in the log without revealing the others. Implement the inclusion proof for one entry.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Audit log | "Logs" | An append-only record of security-relevant events, built for investigation |
| Hash chain | "Blockchain-style log" | Each entry includes the previous entry's hash, so changes break the chain |
| HMAC | "Signed hash" | A keyed hash; without the key you can't produce valid ones |
| Anchor | "Checkpoint" | The log head published elsewhere, so truncation or rewriting is detectable |
| Causal link | "Parent id" | The entry that led to this one, so actions trace back to their trigger |
| Data minimisation | "Log less" | Storing hashes and ids instead of content, and never storing secrets |

## Further Reading

- [Schneier & Kelsey, Secure audit logs to support computer forensics (1999)](https://www.schneier.com/academic/archives/1999/01/secure_audit_logs_to.html)
- [AWS, Validating CloudTrail log file integrity](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html)
- [RFC 6962, Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962)
- [OWASP, Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [OpenTelemetry, semantic conventions for generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [EU AI Act, Article 12: record-keeping](https://artificialintelligenceact.eu/article/12/)
