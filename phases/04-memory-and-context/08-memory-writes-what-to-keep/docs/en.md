# Memory Writes: What to Keep

> Ask the model to suggest what to remember, then check the evidence, consent and usefulness before updating a user's memory.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 4 · Lesson 7; Phase 1 · Lesson 7
**Time:** ~45 minutes

## Learning Objectives

- Explain why "store everything the model extracts" fills memory with guesses, moods, secrets and duplicates.
- Implement a write policy as ordered gates: grounded, not secret, durable, specific, consented, not a duplicate.
- Require every candidate memory to carry the user's exact quote, and reject candidates whose quote the user never wrote.
- Score a write policy against a human reviewer's labels, including the cases it gets wrong.

## The Problem

Priya says she's vegan now and mentions that she's exhausted today. If a recipe assistant remembers the diet change, it can suggest a suitable dinner next week. If it remembers the exhaustion as a lasting fact, next week's reply may sound oddly certain about how she feels.

Now look at what else an extractor might pick up. A card number was supplied for one order. A health detail was shared for this conversation. A nickel allergy is already on file. “Likes stuff” tells you nothing you can use, and “high income” is a guess she never expressed. Storing each of those proposals would let it influence later answers without another look at the source.

Lessons 6 and 7 gave the agent somewhere to put memories. Here the decision happens before a write. The extractor proposes a value and supplies its evidence. A policy can accept it, ask permission, leave the existing value alone or reject it.

## The Concept

### Propose, then decide

| Step | Who | Why |
|------|-----|-----|
| Propose candidates | The model | Good at noticing what might matter in free text |
| Decide each candidate | Plain code (a write policy) | Rules must be predictable, testable and auditable |
| Write | The store (Lesson 7) | Supersede rules and history |

### The gates, in order

| Gate | Rejects | How |
|------|---------|-----|
| **Grounded** | Inferences and inventions | The candidate's `quote` must appear in what the user wrote |
| **Not secret** | Card numbers, API keys, passwords | Patterns; checked on quote and value |
| **Durable** | Moods, "today", "right now" | Time-related wording in the quoted text |
| **Specific** | "likes stuff" | Vague-value list, minimum length |
| **Consented** | Health, religion, politics, salary... | Ask the user first; store only with consent |
| **Not a duplicate** | Facts already stored | Compare with the store; same value is a skip, different value is an update |

Order matters:

1. A secret must be rejected even if it is also a duplicate.
2. An ungrounded claim must never reach the consent question ("Shall I remember that your income is high?").

Even proposals that pass still share a per-turn write limit. A long batch then has a bounded effect on the store.

### Grounding checks the quote, not the leap

Try two claims against the conversation. For “income is high,” the extractor has no matching quote at all. The grounding check rejects it. For “has a partner,” the extractor can supply a real line about moving to Pune together. The words occur in the conversation, but “we” doesn't say who is moving with Priya.

That's a different error. Finding a quote tells you where the evidence came from. You still have to judge whether the proposed value follows from it. The review labels below show where the policy misses that distinction.

## Build It

```bash
cd code
python3 main.py
```

```text
keep everything the extractor proposes:
  12 writes, including a card number, a mood, a diagnosis, and a guess about income

with the write policy:
  skip    name          'Priya'                     duplicate: already stored
  update  diet          'vegan'                     changes 'vegetarian'
  store   dairy         'avoids dairy'              new, grounded, durable, specific
  reject  mood          'exhausted'                 transient: true now, not next week
  skip    allergy       'nickel'                    duplicate: already stored
  ask     health        'type 2 diabetes'           sensitive: ask the user before storing
  store   dessert       'prefers low-sugar desser'  new, grounded, durable, specific
  reject  payment_card  '4111 1111 1111 1111'       secret: never store credentials or card numbers
  reject  likes         'stuff'                     vague: nothing specific to act on later
  store   city          'Pune (from June)'          new, grounded, durable, specific
  reject  income        'high'                      not grounded: the quote is not in what the user said
  store   family        'has a partner'             new, grounded, durable, specific  (reviewer: reject)

score against a human reviewer: {'agree': '11/12', 'stored': 5, 'wrongly_stored': 1}
```

Read the decisions by following one value through each outcome.

1. The earlier diet changes from vegetarian to vegan, so it earns an `update`. The stored allergy already agrees, so the policy skips that write.
2. The health attribute returns `ask`, which leaves it out of the store for now. The payment card is rejected outright.
3. Five updates or additions go through. The reviewer disagrees with one, the unsupported inference about Priya's family. Keep that case in the tests even when the total looks good: 11 agreements out of 12 still includes a wrong lasting memory.

### Step 1: `Candidate` carries its quote

Alongside the subject, attribute and proposed value, ask for the user's own words in `quote`. When a user asks where a remembered preference came from, “I'm vegan now” is something they can recognize and correct. A model's paraphrase makes that check harder.

### Step 2: `decide()`

Read the gates from the top. The first one that fails returns a `Decision` with an action and reason. Before checking whether the quote appears in the user’s words, `normalise()` lowercases the text and collapses repeated whitespace.

The example checks for grouped 16-digit card numbers, keys with an `sk-` prefix and a few expressions of short-lived states. These patterns cover the teaching examples. A production secret scanner or durability classifier needs its own coverage tests. Keeping each check separate lets you see which rule decided a case.

### Step 3: `ask` is a real outcome

Sharing something to get help today and agreeing to keep it for future orders are separate decisions. For an attribute this policy marks as sensitive, ask “Would you like me to remember that for future orders?” and leave it unwritten while waiting.

After agreement, call `decide()` again with that attribute in `consented`. The other checks still run, including the secret check. The further reading includes GDPR Article 9 for the distinction between ordinary personal data and special categories such as health data.

### Step 4: `apply()` and the rate limit

Only `store` and `update` change the dictionary. `apply()` counts those writes as it goes. After `max_writes` it changes any further proposed write to `skip` and records the rate limit as the reason. The existing reject and ask decisions remain visible in the result.

### Step 5: A real extractor

```bash
export AGENT_BASE_URL=http://localhost:11434/v1
export AGENT_MODEL=llama3.2
python3 main.py --live
```

The model gets `EXTRACT_PROMPT` and the seven user messages, and must return a JSON list. `parse_candidates()` is lenient about text around the list and strict about keys. Unparseable output produces no writes, never a crash. Then the same policy decides.

Look at how many candidates come back with quotes the user never wrote. Models often paraphrase in the `quote` field even when told to copy. Should paraphrased quotes be rejected? That is a real trade-off (Exercise 2).

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are eleven tests:

- each gate
- case-insensitive grounding
- consent
- duplicates and updates
- `apply()`
- the rate limit
- the lesson's score, including the miss
- lenient-but-strict parsing

## Use It

| System | How it decides what to store |
|--------|------------------------------|
| ChatGPT memory | The model decides; users can see, edit and delete memories, and turn memory off |
| Mem0 | An LLM extracts facts, then chooses ADD, UPDATE, DELETE or NONE against existing memories |
| LangMem | Memory managers that extract and consolidate memories, with schemas you define |
| Letta (MemGPT) | The agent edits its own memory blocks through tools |

When integrating a memory service, find the point where a suggestion becomes a persistent change. That's where your application can enforce its consent and evidence rules.

## Ship It

`outputs/skill-memory-write-policy.md` is a skill that adds a write policy to an agent's memory. It covers:

- quote-carrying candidates
- ordered gates
- an `ask` path for sensitive data
- a rate limit
- a decision log
- a labelled test set scored against a human reviewer

## Exercises

1. **Easy.** Add a gate that rejects candidates about other people ("my boss hates meetings") unless they are about how to help the user. What should `subject` be for those?
2. **Medium.** Accept paraphrased quotes when at least 80% of the quote's words appear in one user message. Which candidates change decision? Which new failures does it allow?
3. **Medium.** Add a second model call as a gate: "Does this quote directly support this value? Answer yes or no." Does it catch "has a partner"? What does it cost per turn?
4. **Hard.** Build a labelled set of 50 candidates from real conversations (with permission) or from your own. Measure how many wrong writes your policy lets through and how many good writes it blocks. Which gate makes the most mistakes?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Write policy | "Memory rules" | Code that decides, for each proposed memory, whether to store, update, skip, reject or ask |
| Grounding | "Based on what they said" | The candidate quotes the user's exact words, and the quote is checked |
| Transient fact | "Temporary" | True at the moment ("tired today") and useless or wrong later |
| Consent | "Opt-in" | The user agrees before sensitive information is stored |
| Over-interpretation | "Reading into it" | A real quote, and a value that goes beyond what it says |

## Further Reading

- [Chhikara et al., Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory (2025)](https://arxiv.org/abs/2504.19413)
- [OpenAI, Memory and new controls for ChatGPT](https://openai.com/index/memory-and-new-controls-for-chatgpt/)
- [GDPR Article 9: processing of special categories of personal data](https://gdpr-info.eu/art-9-gdpr/)
- [LangMem, Memory management concepts](https://langchain-ai.github.io/langmem/concepts/conceptual_guide/)
