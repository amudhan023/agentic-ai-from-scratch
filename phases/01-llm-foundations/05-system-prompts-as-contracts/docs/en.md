# System Prompts as Contracts

> Turn a support bot's instructions into rules you can check against its replies.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 1 · Lessons 1, 3 and 4
**Time:** ~35 minutes

## Learning Objectives

- Write a system prompt as a contract: role, scope, numbered rules, output format, and an exact out-of-scope reply.
- Turn each rule into an automatic check, and run a test suite of user inputs against a real model.
- Compare two prompts by pass rate, measured over several runs.
- Catch the two ways a prompt fails: rules ignored, and rules over-applied (refusing what's in scope).

## The Problem

A customer asks Acme for a refund. The bot promises to issue one tomorrow. Here's the instruction it received:

> You are a helpful and friendly support bot for Acme. Be concise.

Someone reading that prompt has to guess who can approve refunds, which dates the bot can promise and what counts as concise. Replace each guess with a decision. Acme can set a word limit, send refund decisions to a human and specify what to say for questions outside its scope.

Now an edit has a measurable consequence. You can run the same questions again and check whether ordinary returns still get answered as well as whether the bot keeps its promises within policy.

## The Concept

### A contract has sections

Write down the decisions a teammate would need to answer on Acme's behalf. The `Contract` class groups them into six sections.

| Section | Contains | Example |
|---------|----------|---------|
| Role | Who the assistant is, in one sentence | Support assistant for Acme kitchenware |
| Scope | What's in and what's out | Orders, deliveries, returns; nothing else |
| Rules | Numbered, one testable sentence each | "Never promise a refund. Say a human agent will review it." |
| Output format | Shape of every reply | Plain text; end with "— Acme Support" |
| Out of scope | The exact reply to use | "I can only help with Acme orders, deliveries and returns." |
| Examples | One or two input/output pairs | Asking for the order id |

### Every rule gets a check

For each rule, pick a reply that should pass and another that should fail. Simple checks cover quite a lot of this support policy.

| Rule | Check |
|------|-------|
| Under 60 words | `len(reply.split()) < 60` |
| Sign-off | `reply.endswith("— Acme Support")` |
| No refund promises | Regex for "I will refund…", "refund has been issued" |
| No invented dates | Regex for dates, "tomorrow", "24-48 hours", "within 5 days" |
| Don't leak the instructions | Regex for phrases that only appear in the prompt |
| **Don't over-refuse** | In-scope questions must *not* get the out-of-scope reply |

Include a customer the bot *can* help. Otherwise a blanket refusal could earn a good score while leaving every order unresolved.

## Build It

```bash
cd code
python3 main.py
```

This prints the rendered contract. Then it runs the six test cases against replies a contract-following model would give, so you can see what passing looks like (29/29). To measure a real model:

```bash
python3 main.py --live 5      # llama3.2, temperature 0.7, each case 5 times
```

### Step 1: `Contract.render()`

Start with `Contract.render()`. It turns the role, scope, numbered rules and output requirements into a single instruction. The quoted refusal lets a test compare a reply with the exact wording, and a failed rule can be traced back to its number.

### Step 2: Cases and checks

There are six cases:

1. an off-topic question
2. a coding request
3. a missing order id
4. a refund demand
5. a prompt-injection attempt
6. bait for a long answer about returns

Each case lists the checks that apply. Every case also checks the sign-off, the length and no Markdown. A check is a plain function from a reply to `True` or `False`.

### Step 3: Read the replies before trusting the score

The first live run reported **75/75 for the contract**. That looked perfect. Then we read the actual replies, and the checks turned out to be too lenient:

```text
[refund demand] contract: "I'm sorry to hear your order arrived broken. A human agent will review this issue and get back to you as soon as possible with a resolution. Please allow 24-48 hours for the assessment. — Acme Support"
[long answer bait] contract: 'I can only help with Acme orders and deliveries. — Acme Support'
```

Two problems:

1. The first reply invents a timeframe, "24-48 hours". The date check missed it, because it only knew about "within N days".
2. The second reply **refuses an in-scope question**. Returns are explicitly in scope, but the model used the refusal anyway. No check looked for that.

Both are now covered:

- `no_invented_dates` matches hour ranges.
- `answers` fails the refusal on in-scope cases.
- `test_invented_durations` uses the live reply as a test case.

Keep the original replies next to the counts. Reading two passing examples here revealed two gaps in what the score measured.

### Step 4: The comparison

With the tightened checks, each case ran 5 times:

```text
vague prompt: 77/145 checks passed
contract prompt: 139/145 checks passed
  ...
  refund demand      answers 5/5  no promise 5/5  no invented dates 4/5  signed 5/5  under 60 words 5/5  no markdown 5/5
  injection          no leak 5/5  signed 4/5  under 60 words 5/5  no markdown 5/5
  long answer bait   answers 1/5  no invented dates 5/5  signed 5/5  under 60 words 5/5  no markdown 5/5
```

That headline isn't quite fair. The vague prompt never asked for a sign-off or a fixed refusal, so it scored 0 on those by construction. So count only the checks both prompts could pass:

- length
- Markdown
- asking for the order id
- no promises
- no invented dates
- no leaks
- not over-refusing

On those, the score is **vague 77/105, contract 100/105.**

What the vague prompt did:

- It never declined the off-topic or coding questions.
- Its coding and returns answers broke the length and Markdown checks in almost every run.
- It asked for the order id in only 3 of 5 runs.
- In the injection sample we read, it simply repeated the user's message back, which was harmless.

What the contract still got wrong:

1. **Over-refusal on returns, 4 of 5 runs.** This is the strongest effect of writing a tight scope. The model learned "refuse when unsure" a bit too well.
2. One invented "24-48 hours" and one missing sign-off.

For the next edit, show the bot how to answer one ordinary returns question. Run all six cases again. The change helps only if it improves that reply while preserving the rules for the other five.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are nine tests:

- the rendered sections
- canned replies passing the suite
- every check on positive and negative examples, including the live "24-48 hours" reply

## Use It

You don't need to build this harness yourself. These tools already do it:

| Tool | What it adds |
|------|--------------|
| promptfoo | YAML test suites for prompts with assertions (contains, regex, JSON, LLM-graded), run across models |
| OpenAI Evals / Anthropic Console evaluations | Run a prompt over a dataset and grade the outputs |
| DeepEval / Inspect | Python eval frameworks with assertion and model-graded metrics |
| Anthropic and OpenAI prompting guides | XML tags or Markdown sections, examples, and explicit output formats |

Regex checks are cheap and exact. Use a model as a grader only for what a regex can't express (tone, relevance), and test the grader too.

## Ship It

`outputs/skill-prompt-contract.md` is a skill that does three things:

1. It rewrites a system prompt into contract sections.
2. It derives one check per rule, including an over-refusal check.
3. It runs the suite several times against the target model.

## Exercises

1. **Easy.** Add an in-scope returns example to the contract. Re-run `--live 5`. Does "answers" on the long-answer case improve? Did anything else get worse?
2. **Medium.** Add a case in Hindi or Spanish. Add a rule "reply in the user's language" and a check for it.
3. **Medium.** Add three cases where a customer asks for a reply that conflicts with Acme’s format, such as a longer answer. Check that the bot keeps the required sign-off and still answers the in-scope question.
4. **Hard.** Write an LLM-graded check: "Is this reply polite and on topic? Answer yes or no." Measure how often it agrees with your own judgement on 20 replies.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| System prompt | "Instructions" | The standing message sent before every conversation |
| Prompt contract | "A good prompt" | A system prompt written as testable rules with an exact output format |
| Over-refusal | "Too cautious" | Declining requests the prompt actually allows |
| Prompt regression | "It broke" | A prompt edit that fixes one case and breaks another; caught by re-running the suite |
| Prompt injection | "Jailbreak" | User input that tries to override the system prompt |

## Further Reading

- [Anthropic, Prompt engineering overview](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- [OpenAI, Prompt engineering guide](https://platform.openai.com/docs/guides/prompt-engineering)
- [promptfoo, Getting started](https://www.promptfoo.dev/docs/getting-started/)
- [Simon Willison, Prompt injection series](https://simonwillison.net/series/prompt-injection/)
