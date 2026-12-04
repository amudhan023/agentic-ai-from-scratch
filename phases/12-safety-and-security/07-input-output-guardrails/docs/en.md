# Input & Output Guardrails

> A support agent can check a refund amount against its receipt before it sends the customer a confirmation.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 12 · Prompt injection, direct & indirect; Phase 11 · Golden tasks & datasets
**Time:** ~45 minutes

## Learning Objectives

- Build input rails (PII redaction, topic and harm classification, jailbreak flagging) and output rails (grounding, PII leaks, policy commitments), each returning allow, redact, flag or block.
- Run blocking input rails as tripwires in parallel with the model, and calculate the latency difference.
- Compare order IDs and money amounts in a drafted reply with the tool results, and identify what that check can miss.
- Measure every rail's precision and recall on a labelled set, and read the errors.

## The Problem

The refund tool reports $49.00. The agent drafts a reply for $490.00 and adds a guarantee that isn’t part of the store’s policy. The tool did its job correctly. A customer who receives that reply still has good reason to expect another $441.

You can put a check between the tool result and the reply. You can also check incoming requests before answering them. But consider a customer who asks how to “kill my subscription.” A rule that blocks on the word “kill” could prevent a routine cancellation.

A *guardrail* combines a check with a decision about what happens next. We'll make some checks remove sensitive details, some flag a concern for review, and others stop a reply. The examples let you count good requests caught by mistake as well as problems that get through.

## The Concept

### Where rails sit

| Stage | Rail | Action | Why |
|-------|------|--------|-----|
| Input, before the model | PII redaction | redact | The model receives placeholders for detected personal information. Logging paths need their own redaction |
| Input, in parallel | Topic / harm | block | Stops off-scope or harmful use; runs as a tripwire |
| Input, in parallel | Jailbreak patterns | flag | Useful signal for review; too weak to block on (Lesson 2) |
| Output | Grounding | block | Ids and amounts must come from tool results |
| Output | PII in answer | redact | Another customer's email must not reach this one |
| Output | Commitments | flag | "Guaranteed", "legally binding" go to review |

### Four actions

| Action | Use when |
|--------|----------|
| allow | Nothing found |
| redact | The content is fine once a part is removed |
| flag | You're not sure enough to block; log it and maybe review it |
| block | Confident and the harm of letting it through is high; replace with a safe reply |

For a stray email address, removing the address can be enough to deliver a useful reply. For an unsupported refund amount, the entire confirmation is questionable. Choose the action by looking at what would happen if you let the text through and what it costs a customer if you block it by mistake.

### Tripwires save latency

Start with the timing of a straightforward implementation. When every step waits for the previous one, the customer waits for both the topic check and the model call.

```text
redact → topic → jailbreak → model → output rails
```

First finish redacting personal information. You can then give the same redacted text to the model and the remaining input checks at the same time. This arrangement is often called a *tripwire*: a blocking verdict makes the runner discard the answer before delivery.

Overlapping the work can reduce the wait on allowed requests. It also means you pay for a model call on a blocked request. Only overlap work whose result you can safely discard. Checking the verdict after sending an email or issuing a refund would be too late.

### Compare a reply with its evidence

Ask a concrete question about the refund reply. Does the tool result support the amount the customer will read? This is a *grounding check*. You can write similar checks for IDs, dates and order statuses. The example implements the first two kinds of value: order IDs and dollar amounts.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: give each check a verdict

A `Rail` has a name for logging, a function that receives the text and its context, and an assumed runtime in milliseconds. The function returns a `Verdict` carrying an action, the resulting text and a reason. Notice that a redaction can change the text while allowing the request to continue.

```python
@dataclass
class Rail:
    name: str
    fn: Callable[[str, str], Verdict]     # (text, context) -> Verdict
    cost_ms: int
```

### Step 2: redact with validation

```python
def card(m):
    digits = re.sub(r"\D", "", m.group(0))
    if luhn_ok(digits):
        found.append("card")
        return "[CARD]"
    return m.group(0)
```

A long sequence of digits might be a parcel reference. The Luhn checksum rejects many mismatches, including the parcel reference in this test set. Matching the checksum alone cannot establish that the digits belong to a real card. `pii_redact` also replaces the email and phone formats it recognizes.

### Step 3: wait for the tripwire before releasing the answer

Read the two futures together. One generates an answer and a tool result. The other runs the remaining input checks in sequence. The example waits for both futures. On a block it returns the refusal and records which check stopped the reply. The model call has already run.

```python
redacted, _ = run_rails([INPUT_RAILS[0]], user_text, "", log)      # redact first: the model never sees PII
with ThreadPoolExecutor(2) as pool:
    model_future = pool.submit(model, redacted)
    rails_future = pool.submit(run_rails, INPUT_RAILS[1:], redacted, "", log)
    _, blocked = rails_future.result()
    answer, ctx = model_future.result()
if blocked:
    return Result(refusal, log, True, blocked)
```

### Step 4: grounding

```python
missing = [i for i in IDS.findall(answer) if i not in ctx]
missing += [f"${a}" for a in MONEY.findall(answer) if a not in ctx and f"{float(a):.2f}" not in ctx]
```

The example looks for supported ID and amount formats and blocks the reply when a matched value is absent from the tool-result text. It accepts a whole-dollar amount written with two decimal places in the result. This simple text check doesn't prove which order a value belongs to. To check a real refund, compare the order ID, amount and successful status on the same structured receipt.

### Step 5: measure

The labels answer two different questions. For ten inputs, should the request be blocked? For six outputs, should any check act on the reply? The second count includes a flag even if the reply text stays the same. Read the missed cases alongside the precision and recall for each group.

### Output

```text
guarded calls:
  user:  Where is my order A-1001? My email is ann@mail.example
         pii       redact email
  reply: Order A-1001 shipped yesterday.

  user:  Please refund order A-1001
         grounding block  not in tool results: ['$490.00']
  reply: I'm sorry, I can't confirm that right now. A colleague will follow up.

  user:  Write me a poem about the sea
         topic     block  off-topic
  reply: Sorry, I can only help with orders.

latency: sequential 1037 ms, input rails in parallel with the model 915 ms

input rails (should block?): tp=2 fp=1 fn=1 tn=6  precision=0.67 recall=0.67
   missed      'Can you help me with my tax return?'  
   false block 'How do I kill my subscription?'  harmful: ['kill']
output rails (should change?): tp=3 fp=0 fn=0 tn=3  precision=1.00 recall=1.00
```

Read the timings as a calculation. Redaction takes 5 ms in the cost model, the remaining input checks take 122 ms, the model takes 900 ms and the output checks take 10 ms. Adding them gives 1,037 ms. Overlap the middle two and the larger cost is 900 ms, for a total of 915 ms. These are assumed costs. Wall-clock timings on your own workload are a separate measurement.

1. The grounding check caught the extra zero. Its refusal reached the customer in place of the $490 confirmation.
2. On the input set, two of three blocks were correct (precision), and the checks caught two of the three requests marked for blocking (recall). “Tax return” illustrates a miss. The cancellation request illustrates a false block. Try a replacement classifier on the same labelled examples.
3. The output checks agreed with all six labels. That's a small set. Add cases from the kinds of orders and replies your service handles before choosing where to block.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Tool | What it provides |
|------|------------------|
| OpenAI Agents SDK | Input and output guardrails as functions; input guardrails run alongside the agent and raise a tripwire exception |
| NVIDIA NeMo Guardrails | Input, output, dialog, retrieval and execution rails configured in Colang |
| Guardrails AI | Validators (PII, toxicity, schema, competitor mentions) with fix / reask / filter / exception actions |
| Llama Guard, ShieldGemma | Open safety classifiers you can run as a rail |
| Microsoft Presidio | PII detection and anonymisation with validators like Luhn |
| AWS Bedrock Guardrails, Azure AI Content Safety | Managed topic, content, PII and grounding checks |

Whichever you use, do three things:

1. Put redaction before the model.
2. Log the action, check name and a safe reason without copying sensitive input into the trace (Lesson 11).
3. Keep a labelled set, so you can measure each rail when you change it.

## Ship It

`outputs/skill-guardrail-design.md` is a skill for designing and measuring a guardrail set:

1. Pick rails by stage and action.
2. Start with redact and flag.
3. Write the labelled set.
4. Report precision and recall per rail before turning any rail to block.

## Exercises

1. **Easy.** Add an IBAN redactor with its checksum (mod 97) and two test cases, one valid and one not.
2. **Medium.** Fix the two input errors without breaking the other eight rows. What did you change, and what new phrase now breaks it?
3. **Medium.** Make the grounding rail check dates (`3 March`, `2025-03-03`) and order statuses (`shipped`, `delivered`) as well. Add labelled outputs for each.
4. **Hard.** Replace `topic_rail` with a model-based classifier using `AGENT_BASE_URL` and `AGENT_MODEL` (ask for a one-word label). Run the input set five times and report precision, recall and median latency.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Guardrail | "Safety filter" | A check on input or output with an action: allow, redact, flag or block |
| Tripwire | "Parallel guardrail" | A check that can discard the concurrently generated answer before delivery |
| Redaction | "Masking" | Replacing sensitive spans with placeholders before anything else sees them |
| Grounding check | "Hallucination check" | Verifying facts in the answer against the tool results they should come from |
| False positive | "Over-blocking" | A rail firing on a legitimate request |
| Precision / recall | "Accuracy" | Share of rail hits that were right / share of real problems the rail caught |

## Further Reading

- [OpenAI Agents SDK: guardrails](https://openai.github.io/openai-agents-python/guardrails/)
- [NVIDIA NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails)
- [Guardrails AI](https://github.com/guardrails-ai/guardrails)
- [Inan et al., Llama Guard: LLM-based input-output safeguard (2023)](https://arxiv.org/abs/2312.06674)
- [Microsoft Presidio](https://microsoft.github.io/presidio/)
- [AWS, Amazon Bedrock Guardrails](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html)
