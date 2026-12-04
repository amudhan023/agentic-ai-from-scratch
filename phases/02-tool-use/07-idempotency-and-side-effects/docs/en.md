# Idempotency and Side Effects

> Design a write tool so a repeated delivery leaves the intended state intact.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 2 · Lessons 3 and 6; Phase 3 · Lessons 6 and 8
**Time:** ~40 minutes

## Learning Objectives

- Classify tools by effect: read, idempotent write, non-idempotent write, irreversible.
- Implement four tool designs that make repeats harmless: set instead of add, request ids, compare-and-set, and preview-then-commit.
- Simulate at-least-once delivery and measure the wrong outcomes each design produces.
- Replay a real model's calls and see which tool design survives it.

## The Problem

A customer wants two mugs. Your tool adds them to the cart, but the response is lost on the way back. The runner tries the call again. Both calls succeed, and the customer now has four mugs.

The same duplicate can arise after a crash between a write and a checkpoint, when a model repeats a call or when an evaluation runs a task twice. Phase 2 · Lesson 1 created two tickets that way. Phase 3 · Lessons 6 and 8 handle retries and resumption in the runner. Here we'll change what the tool accepts and remembers so the runner can safely repeat an operation.

## The Concept

### Effects

| Kind | Example | Safe to repeat? |
|------|---------|-----------------|
| Read | `get_order` | Yes |
| Idempotent write | `set_quantity("mug", 2)` | Yes: same final state |
| Non-idempotent write | `add_item("mug", 2)`, `send_email` | No: each call adds more |
| Irreversible | `charge_card`, `delete_account` | Depends on the API. A repeat-safe operation can still cause permanent loss |

### Four designs

| Design | How | Use for |
|--------|-----|---------|
| Set, don't add | Accept the target state (`qty=2`), not a change (`+1`) | Quantities, flags, fields |
| Request id | The caller sends an id; the tool stores id → result and replays it | Appends, sends, payments |
| Compare-and-set | The caller sends the version it read; the tool refuses if it changed | Concurrent edits |
| Preview, then commit | A dry run returns what *would* happen and a one-use token | Destructive or irreversible actions |

## Build It

```bash
cd code
python3 main.py
```

```text
100 carts, each call delivered twice 30% of the time:
  add_item       wrong carts  27/100   extra side effects 27
  set_quantity   wrong carts   0/100   extra side effects 0
  add_item_once  wrong carts   0/100   extra side effects 0

compare-and-set: {"error": "conflict", "message": "cart changed (version 5, you read 4); read it again", "retryable": true}
                 cart now has 2 mug

preview: {'would_remove': {'mug': 2, 'pan': 1}, 'confirm_token': '765dfb80', 'note': 'nothing changed yet; call commit(confirm_token) to apply'}
commit: cart cleared | again: {"error": "invalid_token", "message": "unknown or already used token"}
```

### Step 1: `Cart`

The `Cart` service gives all four designs the same starting point. Read its final quantities alongside its `log`. One tells you whether the customer got two mugs. The other tells you how many changes actually took place.

### Step 2: At-least-once delivery

`deliver` runs every call once. With probability 0.3 (the duplicate rate), it runs the call a second time. `storm` gives 100 customers a cart and the goal "2 mugs", once per design.

- With `add_item`, every duplicate becomes a wrong cart: 27 of 100, with 4 mugs instead of 2.
- `set_quantity` doesn't care how often it runs.
- `add_item_once` remembers the request id (`order-<n>`) and replays its first result.

The demo keeps those IDs in the cart’s in-memory `seen` dictionary. A service that survives restarts needs to persist the ID and the update together. Otherwise a crash after the cart changes can leave the next worker with no record of the first delivery. Scope the ID to the customer and operation, and reject a reused ID if its arguments have changed.

### Step 3: Compare-and-set

Suppose you read the cart and another customer update arrives before you write. Include the version you read in `set_if_version`. A mismatch produces a retryable `conflict`. Read the new cart and reconsider the update before sending a new version. Simply replaying the stale version will keep failing.

### Step 4: Preview, then commit

`preview_clear` changes nothing. It returns what would be removed, and a token tied to the current version. `commit(token)` works once, and only if the cart hasn't changed since the preview.

A preview token identifies the particular cart state that was shown. If you add a human approval step, show that preview and use its token only once the person agrees. Lesson 8 builds the policy that decides when approval is required.

### Step 5: A real model's calls, replayed

```bash
python3 main.py --live 3
```

llama3.2 gets "The cart already has 1 mug. Make sure it has exactly 2 mugs." It gets either an add-only tool or a set tool. Its calls are applied once, then replayed once:

```text
  add only [('add_item', {'item': '{"type":"string","description":"mug"}', 'qty': '2'})]
           after the call: {'mug': 1, '{"type":"string","description":"mug"}': 2}   after one replay: {'mug': 1, '{"type":"string","description":"mug"}': 4}
add only: clean arguments 0/3, replay changed the cart 2/3

  set      [('set_quantity', {'item': '{"type":"string","description":"mug"}', 'qty': '2'})]
           after the call: {'mug': 1, '{"type":"string","description":"mug"}': 2}   after one replay: {'mug': 1, '{"type":"string","description":"mug"}': 2}
set: clean arguments 0/3, replay changed the cart 0/3
```

What this shows:

1. **The replay changed the cart in 2 of 3 add-only runs, and in 0 of 3 set runs.** In the third add-only run, the argument was unusable, so neither the call nor the replay did anything.
2. **The arguments were never right.** In every run, llama3.2 put schema text into `item`. We tried several fixes, all at temperature 0:
   - example values in the descriptions
   - renaming `item` to `product`
   - a system prompt
   - four phrasings of the task

   Every one still got schema text in the item argument. The same model produced clean arguments for the tools in Lessons 3 and 6. We don't know what triggers it here.
3. **That is a second lesson about writes.** The cart accepted a product called `{"type":"string","description":"mug"}`. A write tool should reject values that can't be real. Check the product against the catalogue and return a `not_found` error (Lesson 5). Idempotency stops a write from being doubled. Validation stops a wrong write from happening at all.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are nine tests:

- add is not idempotent
- set is idempotent (and only logs real changes)
- request ids replay results
- compare-and-set
- preview, then a single commit
- commit after a change is a conflict
- at-least-once delivery
- the storm numbers
- tolerant application of the model's real arguments

## Use It

| Where | Idempotency feature |
|-------|---------------------|
| Stripe and most payment APIs | `Idempotency-Key` header; repeated requests return the first result |
| HTTP | `PUT` and `DELETE` are defined as idempotent; `POST` isn't |
| Databases | `INSERT ... ON CONFLICT DO NOTHING`; optimistic locking with a version column |
| Terraform, Kubernetes | Declare the desired state; apply converges to it however often it runs |
| MCP tool annotations | `idempotentHint`, `destructiveHint` tell clients how careful to be |

## Ship It

`outputs/skill-safe-write-tools.md` is a skill that audits an agent's write tools. It classifies each tool by effect, and converts them to idempotent designs (set over add, request ids, compare-and-set, preview-then-commit). It adds tests for duplicate delivery.

## Exercises

1. **Easy.** Make `send_email(to, body, request_id)` idempotent. What should the second call return?
2. **Medium.** Make the request id store expire after 24 hours. What can go wrong if it expires too soon? Too late?
3. **Medium.** Add catalogue validation to `add_item` and `set_quantity` (`mug`, `pan`, `kettle`). Re-run `--live`. What does the model do after a `not_found` error?
4. **Hard.** Run two "agents" (threads) that each read the cart and set `mug = current + 1`, with and without compare-and-set. How often is an update lost without it?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Idempotent | "Safe to retry" | Doing it twice has the same effect as doing it once |
| At-least-once delivery | "Retries" | Every call runs, and some run more than once |
| Request id | "Idempotency key" | A caller-chosen id the tool uses to recognise a repeat |
| Compare-and-set | "Optimistic locking" | Apply a change only if the state is still the version you read |
| Preview / dry run | "Plan" | Show what an action would do without doing it |

## Further Reading

- [Stripe, Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [Brandur Leach, *Implementing Stripe-like Idempotency Keys in Postgres*](https://brandur.org/idempotency-keys)
- [MDN, Idempotent HTTP methods](https://developer.mozilla.org/en-US/docs/Glossary/Idempotent)
- [Model Context Protocol, Tool annotations](https://modelcontextprotocol.io/docs/concepts/tools#tool-annotations)
