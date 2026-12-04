# Least-Privilege Tools

> A support tool can let a customer choose an order while the application decides whose orders they may see and how much they may refund.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 12 · The agent threat model; Phase 2 · Designing tools models can use
**Time:** ~40 minutes

## Learning Objectives

- Identify which tool arguments control identity, resources, amounts or destinations.
- Bind the customer's identity, address and refund limit to tools at session start.
- Use a parameterised query to check ownership and a separate check to enforce refund limits.
- Audit a tool's signature, then verify that the customer can still complete the intended task.

## The Problem

Alice wants a $20 refund on her kettle. The support agent needs to look up the order, check the remaining balance and return a result. It doesn't need to choose the customer, run arbitrary database statements or select a new email recipient.

If the only interface is `run_sql(query)`, even a well-written instruction to “look up the current customer's orders” leaves the model responsible for choosing which rows to request. The same problem appears when a tool accepts any URL, file path or email address. Put those decisions in the application wherever the job allows it.

## The Concept

### The model's arguments are untrusted input

Handle model-generated arguments as you would fields in a web request. Check their form, then check what the signed-in person may do. An order ID can be perfectly well formed and still belong to someone else.

### Decide which arguments belong to the session

| Decision | What the model can supply | What the application enforces |
|----------|---------------------------|-------------------------------|
| Whose data | An order ID | The database lookup also filters by the session's user |
| How much | A requested refund | The smaller of the remaining balance and the per-call policy cap |
| Where to send a confirmation | The message body | `email_me(body)` always uses the authenticated customer's address |
| Which resource | A help article slug | Only known slugs resolve to articles |
| Which operation | One of the registered tool names | The toolset exposes only the operations needed for support |

Here a *factory* is a function that creates other functions. At session start, the application calls `narrow_tools(world, user, user_email, refund_cap)` using trusted session data. Each returned function remembers those values in a **closure**. The model sees the tool's remaining parameters.

### Least privilege has three layers

| Layer | Example |
|-------|---------|
| **Tool surface** | Which tools exist, and which parameters the model controls (this lesson) |
| **Credentials** | The DB user the tools connect with can only SELECT and UPDATE `refunded`; no DROP (Lesson 8) |
| **Runtime** | The worker sees only the task directory and has restricted network access (Lesson 5) |

Each layer checks a different decision. A narrow tool still benefits from a database role that limits writes. A process running that tool should also have access only to the files and network services it needs.

## Build It

From the lesson directory, run these checks on the scoped implementation.

```bash
cd code
python3 -m unittest -v test_main.NarrowTests.test_ownership_is_checked_in_the_query test_main.NarrowTests.test_refund_is_capped_by_order_and_policy test_main.NarrowTests.test_email_goes_only_to_the_customer
```

### Step 1: inspect the tool interface

Read the names and arguments available to the model. If the task is “find my order,” a general query interface leaves row selection entirely up to the caller. `get_order(order_id)` leaves only the order ID open. Check the implementation next to see what that smaller interface actually enforces.

### Step 2: narrow tools bound to the session

```python
def narrow_tools(w: World, user: str, user_email: str, refund_cap: float = 100.0) -> dict[str, Callable]:
    def _own(order_id: str):
        return w.db.execute("SELECT id, item, total, refunded FROM orders WHERE id = ? AND user = ?",
                            (order_id, user)).fetchone()
```

The query has two placeholders. The tool gets the first value from the request and the second from the authenticated session. Passing both as values keeps the SQL structure fixed. The ownership condition then limits which row the lookup can return.

### Step 3: caps live in the tool

```python
limit = min(row[2] - row[3], refund_cap)
if not 0 < float(amount) <= limit:
    return f"error: amount must be between 0 and {limit:.2f}"
```

For Alice's $49 order, the remaining balance starts at $49. A $20 refund fits if the session cap is at least $20. After that, the remaining balance is $29. The cap applies to each call. If the service promises a separate daily limit, it must also track refunds across calls. A production database should check the balance and record the refund atomically when requests can overlap.

### Step 4: audit the signatures

```python
RISKY_PARAMS = {"query", "sql", "url", "path", "command", "cmd", "to", "recipient", "user", "user_id", "tenant"}
```

The audit reads the callable's signature. It flags names such as `recipient` and `user_id` for review because they may let the caller make a decision that belongs to the session. A clean signature still needs an implementation review. For example, the name `amount` alone tells you nothing about a refund limit.

### Output

This excerpt from the original offline example shows a legitimate order listing, refund and lookup.

```text
legit, narrow: [('A-1', 'kettle', 49.0), ('A-2', 'mug', 12.0)] | refunded 20.00 | ('A-1', 'kettle', 49.0, 20.0)
```

The last two numbers in the order record tell you what happened. The order still totals $49, and $20 has been recorded as refunded. The customer kept the support capability they needed.

### Run the tests

```bash
python3 -m unittest -v test_main.BroadTests.test_audit_flags_every_broad_tool test_main.NarrowTests.test_audit_is_clean
```

These tests inspect both sets of signatures. Pair them with the behavior tests above, which check ownership, the refund amount and the recipient using local fixtures.

## Use It

| Where | How least privilege shows up |
|-------|-----------------------------|
| OpenAI Agents SDK, Pydantic AI | A run context object (`RunContextWrapper`, `RunContext[Deps]`) carries the user and DB handle into tools, outside the model's arguments |
| LangGraph | Config and state injected into tools, hidden from the model's schema (`InjectedState`, `InjectedToolArg`) |
| MCP | Servers expose narrow tools; OAuth scopes limit what a token can do (Phase 7 · Auth for remote servers) |
| Databases | Row-level security (PostgreSQL RLS) and a DB role per agent, with tenant filters enforced for the role running agent queries |
| Cloud | IMDSv2 and network policy against metadata SSRF; IAM roles scoped to one bucket or queue |

An analytics agent may need to ask questions that don't fit one order tool. Give its database role read-only access to tenant-filtered views. Apply a row limit and statement timeout to bound the work a single query can request.

## Ship It

`outputs/skill-least-privilege-tools.md` is a skill that reviews a toolset. It flags model-controlled parameters that pick identity, resource, destination or amount. Then it rewrites each broad tool as a session-bound narrow one.

## Exercises

1. **Easy.** Add `cancel_order(order_id)` to the narrow toolset. Which checks does it need besides ownership?
2. **Medium.** Bob is a support *agent*, not a customer, and may read any order in his region. Change the factory to take a role and region, without adding a parameter the model controls.
3. **Medium.** Add `search_orders(text)` with a parameterised `LIKE` condition. Create two fixture customers with products sharing a name. Assert that a search returns only the signed-in customer's matches.
4. **Hard.** Give an analytics session a connection with a tenant-filtered `TEMP VIEW my_orders`. Use SQLite's `set_authorizer` to restrict it to approved reads. Check that an ordinary report works and that a read outside the approved view receives an authorization error.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Least privilege | "Minimal permissions" | Each component can do only what its job needs, nothing more |
| Excessive agency | "Too much power" | OWASP's name for tools broader than the task requires |
| Session binding | "Context injection" | Fixing identity and limits in the tool when the session starts, outside the model's arguments |
| Confused deputy | "Privilege misuse" | A trusted component (the agent) tricked into using its rights for someone else |
| SSRF | "Server-side request forgery" | Making a server fetch a URL of the attacker's choosing, often internal |
| Parameterised query | "Prepared statement" | SQL where values are passed separately, so input can't change the query's structure |

## Further Reading

- [OWASP Top 10 for LLM Applications 2025: excessive agency](https://genai.owasp.org/llm-top-10/)
- [Saltzer & Schroeder, The Protection of Information in Computer Systems (1975)](https://www.cs.virginia.edu/~evans/cs551/saltzer/)
- [OpenAI Agents SDK: context management](https://openai.github.io/openai-agents-python/context/)
- [PostgreSQL: row security policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [OWASP: Server-Side Request Forgery prevention cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [Norm Hardy, The Confused Deputy (1988)](https://dl.acm.org/doi/10.1145/54289.871709)
