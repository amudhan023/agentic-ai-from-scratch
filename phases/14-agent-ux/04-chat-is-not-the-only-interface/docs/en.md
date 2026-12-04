# Chat Is Not the Only Interface

> A refund agent can serve a conversation, a form, a ticket queue and a spreadsheet through the same input and output contract.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 1 · Parsing and validating with schemas; 14.03 · Approvals & undo
**Time:** ~35 minutes

## Learning Objectives

- Give an agent a typed contract (structured input, structured output) so it can sit behind any interface.
- Build four surfaces around one core: chat, a form generated from the schema, an event-triggered suggestion, and a batch job.
- Compare them on what they cost the user: turns, clarifying questions, and where errors are caught.
- Choose a surface by the shape of the job, not by habit.

## The Problem

Give a support team a refund agent with a chat box. Watch how much of their day they spend getting information into it.

1. Support staff use it 200 times a day. Every time, they type "refund order 1042, damaged, 39.90". When they forget a detail, the agent asks for it.
2. Finance sends a spreadsheet of 50 refunds. Someone pastes them in one at a time.
3. New tickets sit in a queue until someone opens the chat and asks the agent about each one.
4. Someone explores an odd case, and chat works well.

All four people need the same refund rules. What changes is how the information arrives and what the person needs to do next.

## The Concept

### Match the surface to the job

A surface is the part of the application a person or another system interacts with. Start with the work already in front of that user.

| Job | Best surface | Why |
|-----|--------------|-----|
| Explore, ask, unclear goal | Chat | The goal emerges in conversation |
| A known task with known inputs | Form (generated from the schema) | No clarifying questions; errors caught before the run |
| Work that arrives by itself (tickets, alerts, PRs) | Event-triggered suggestion | The agent drafts; a person reviews (accept, edit, reject) |
| Many similar items | Batch | One upload, per-row results, bad rows don't block good ones |
| Inside another tool (editor, inbox, CRM) | Inline | Shows up where the work already is |

### One contract

Each surface collects the fields described by the same input schema. Once it has valid values it can pass them to the refund function and display the returned `Decision`.

```python
SCHEMA = {"order_id": {"type": "string", "pattern": "^\\d{3,6}$"},
          "reason":   {"type": "string", "enum": ["damaged", "late", "wrong_item", "changed_mind"]},
          "amount":   {"type": "number", "min": 0.01, "max": 500}, ...}

def core(req: dict) -> Decision        # decision, amount, reply_draft, needs_human
```

Write the field requirements once. Each interface can then use them for a slightly different job.

1. It generates the form.
2. It validates each batch row.
3. It tells the chat surface what to ask for.
4. It documents the agent.

The shared return type matters too. A form can display a decision immediately, while a ticket system can save it as a draft for review.

## Build It

```bash
cd code
python3 main.py
```

The example uses fixed refund rules, so you can enter the same request through different interfaces and compare what it takes to get a decision.

### Output

With chat, watch which details are still missing after the first message.

```text
1. CHAT: free text, the agent has to ask

  user:  Hi, my kettle arrived broken, I want a refund
  agent: Could you tell me the order number and the amount (eur)?
  user:  it's order 1042
  agent: Could you tell me the amount (eur)?
  user:  it was 39.90 eur
  agent: We've refunded 39.90 EUR for order 1042. Sorry about that.
  -> approve 39.90 EUR after 3 user turns, 2 clarifying questions
```

In the form, the field labels tell the user what to supply up front.

```text
2. FORM: generated from the same schema

  Order number *         [____________]
  Reason *               ( ) damaged  ( ) late  ( ) wrong_item  ( ) changed_mind
  Amount (EUR) *         [______]  0.01–500
  Customer's message     [____________]

  submitted with amount 'forty': ['Amount (EUR) must be a number']
  submitted correctly: {'decision': 'approve', 'amount': 39.9, 'reply_draft': "We've refunded 39.90 EUR for order 1042. Sorry about that.", 'needs_human': False}
  -> 1 submission, 0 clarifying questions; errors caught before the agent ran
```

In the ticket queue, a reviewer sees a proposed decision as soon as a ticket arrives.

```text
3. EVENT: a new ticket arrives; the agent drafts, a person reviews

  T-88: suggested partial  -> edited   sent: Sorry for the delay! We've refunded 15.00 EUR.
  T-89: suggested escalate -> accepted sent: We're reviewing your refund for order 2211 and will reply within a day.
  T-90: suggested approve  -> accepted sent: We've refunded 25.00 EUR for order 2212. Sorry about that.
```

For finance, each CSV row gets its own result. Check what happens after the first invalid row.

```text
4. BATCH: a CSV from the finance team

  row 1: 1050  approve   12.00 EUR
  row 2: 1051  partial   16.00 EUR
  row 3: abc   error     Order number doesn't look right
  row 4: 1053  reject    0.00 EUR
  row 5: 1054  error     Amount (EUR) must be between 0.01 and 500
```

Count how many times someone had to intervene and where each interface caught a mistake.

1. **Chat took three turns** to collect three facts, and the agent asked two questions.
2. **The form took one submission.** It caught "forty" before any model call.
3. **The event surface turned a queue into review work.** The person changed one draft and accepted two. The accept, edit and reject rate is the metric that tells you how good the drafts are.
4. **The batch finished every good row** and reported every bad one, instead of stopping at row 3.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Surface | Here | Elsewhere |
|---------|------|-----------|
| Chat | `chat()` with slot filling | Chat UIs; still the right default for open-ended help |
| Form | `render_form()` from the schema | JSON Schema form libraries (react-jsonschema-form and similar) |
| Event | `on_ticket()` | Webhooks from your helpdesk or Git host; review queues |
| Batch | `batch()` over CSV | Provider batch APIs (cheaper, slower) for large offline jobs |
| Inline | — | Editor and inbox extensions; MCP tools exposed to other agents |

You could also expose the core as an MCP tool (Phase 7). Another agent would supply the same fields and receive the same decision.

## Ship It

Use `outputs/skill-choose-agent-surface.md` to map each job to an interface. Record the shared contract, where each surface reports errors and what you would measure to tell whether it helps.

## Exercises

1. **Easy.** Make the chat surface use the schema's enum: when the reason is missing, offer the four options as buttons instead of a free-text question.
2. **Medium.** Pre-fill the form from free text: run `extract` on a pasted message and show the form with the found fields filled in, for the person to confirm. That combines chat's flexibility with the form's checking.
3. **Medium.** Track the event surface's accept, edit and reject rates per decision type, and show which decisions people correct most.
4. **Hard.** Add an inline surface: a small HTTP endpoint a browser extension could call from the helpdesk page, returning the draft and a confidence score. What should happen when the confidence is low?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Surface | "The UI" | One way people (or systems) reach the agent: chat, form, event, batch, inline |
| Contract | "The API" | The agent's typed input and output, shared by every surface |
| Slot filling | "Asking follow-ups" | Collecting required fields through conversation |
| Suggestion | "Draft for review" | Agent output a person accepts, edits or rejects before it takes effect |
| Accept rate | "Draft quality" | The share of suggestions sent unchanged; a direct quality metric |

## Further Reading

- [Amelia Wattenberger, Why chatbots are not the future of interfaces](https://wattenberger.com/thoughts/boo-chatbots)
- [Google PAIR, People + AI Guidebook: Mental models](https://pair.withgoogle.com/chapter/mental-models/)
- [JSON Schema](https://json-schema.org/)
- [OpenAI, Batch API](https://platform.openai.com/docs/guides/batch)
