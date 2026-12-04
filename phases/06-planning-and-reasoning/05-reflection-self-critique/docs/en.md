# Reflection & Self-Critique

> Give the reviewer the original brief and check every requirement again after each revision.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 6 · Lesson 1; Phase 5 · Lesson 7
**Time:** ~45 minutes

## Learning Objectives

- Build a draft → critique → revise loop with a round cap and a stop condition.
- Compare three critics: none, unchecked self-critique, and a rubric checked in code.
- Measure requirements met per round, rounds used, and regressions (a revision introducing a new problem).
- Explain when self-critique helps and when it only adds cost.

## The Problem

You're writing a short product description for a kettle. The editor has given you this brief.

- at most 40 words
- mention the capacity, keep-warm mode, two-year warranty and price
- no hype words like "best" and "revolutionary"

The first version leaves out two required facts and uses three words the editor asked you to avoid.

A second prompt could simply ask for a better draft. The question is what the reviewer can use to judge “better”.

- Huang et al. (2023) found that, without external feedback, models asked to self-correct their reasoning rarely improved. Sometimes they changed right answers to wrong ones.
- Self-Refine (Madaan et al., 2023) reported real gains on many tasks. The difference is largely in what the feedback is grounded in.

A fix can also introduce another error. Add the price and warranty to a 38-word draft and it might reach 45 words. That repairs two omissions while breaking the 40-word limit.

## The Concept

### The loop

| Step | What happens |
|------|--------------|
| Draft | The model writes a first version from the brief |
| Critique | A critic lists problems, or approves |
| Revise | The model rewrites with the problems as feedback |
| Stop | No problems left, the critic approves, or the round cap is hit |

### Three critics

| Critic | Grounded in | Typical result |
|--------|-------------|----------------|
| **None** | Nothing | Ships the draft |
| **Self, unchecked** | The model's own judgement of its own work | Approves, or suggests style changes that don't address the requirements |
| **Rubric in code** | The brief, turned into checks | Specific, complete problems that nobody can argue with |

A word counter can enforce length. For a softer judgement such as tone, give a model critic an explicit checklist. The critic can be a separate model or the writer using a different prompt. Ask which criterion needs work so the writer receives specific feedback.

### Regressions

A regression is a requirement that a previous draft passed and the revised draft now fails. Compare the old and new issue lists to spot it.

Recheck the whole brief after each edit. Track newly introduced problems as well as total problems so you can see when a revision needs another round to repair its own change.

## Build It

```bash
cd code
python3 main.py
```

```text
critic=none    requirements met per round: 4/9   rounds=0  regressions=0
  final (38 words): Meet the best kettle ever: the revolutionary Aurora boils 1.7 litres in minutes and has a handy keep-warm mode, so your tea is always ready whenever you want it, morning or night, at home or at the office.
  still failing: ['missing: two-year warranty', 'missing: 49 euros', 'banned word: best', 'banned word: revolutionary', 'banned word: ever']

critic=self    requirements met per round: 4/9 -> 4/9   rounds=1  regressions=0
  final (39 words): Brilliant! Meet the best kettle ever: the revolutionary Aurora boils 1.7 litres in minutes and has a handy keep-warm mode, so your tea is always ready whenever you want it, morning or night, at home or at the office.
  still failing: ['missing: two-year warranty', 'missing: 49 euros', 'banned word: best', 'banned word: revolutionary', 'banned word: ever']

critic=rubric  requirements met per round: 4/9 -> 8/9 -> 9/9   rounds=2  regressions=1
  final (32 words): Meet the kettle: the Aurora boils 1.7 litres in minutes and has a handy keep-warm mode, morning or night, at home or at the office, with a two-year warranty, for 49 euros.
```

Offline, three parts are stand-ins: the draft, the self-review and the reviser.

- The self-review asks for a punchier opening once, then approves. This is the pattern Huang et al. describe.
- The reviser applies each feedback item literally.
- The rubric is real code.

What the output shows:

- **No critic:** 4 of 9 requirements met.
- **Self-critique:** one round and one extra model call. It added a "Brilliant!" at the front and still met 4 of 9. The review was about style, not about the brief.
- **Rubric:** round 1 fixed five problems. It removed three banned words and added two facts. It also created one problem: the blurb grew past 40 words. Round 2 cut a clause. The result was 9 of 9 in two rounds, with one regression counted.
- **The final blurb passes every check and still reads a little mechanically.** A rubric checks requirements, not quality. Quality needs a person or a model judge (Lesson 7).

### Step 1: `check()`

It turns the brief into code. It looks for:

- missing facts
- banned words, matched as whole words ("bestow" is fine)
- a word limit

Return one actionable line per failed requirement. A missing price and an excessive word count call for different edits.

`kind()` treats "too long: 43 words" and "too long: 45 words" as the same problem. So a blurb that stays too long isn't counted as a new regression every round.

### Step 2: `reflect()`

It drafts, then loops:

1. Critique.
2. Stop if the critic approved or nothing fails.
3. Revise.
4. Count regressions.
5. Stop when the rubric passes or the round cap is hit.

Read the per-round scores in order. They tell you whether the critique helped the next draft and whether the improvement lasted.

### Step 3: With a real model

```bash
export AGENT_BASE_URL=http://localhost:11434/v1
export AGENT_MODEL=llama3.2
python3 main.py --live
```

The live draft, self-review and revision use model calls at temperature 0.7. Keep the rubric fixed across rounds to measure what changed in the text.

Run it several times, and ask:

1. Does the self-review mention the missing price?
2. Does the revision with rubric feedback cause regressions?
3. How many rounds does it need?

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are nine tests:

- the rubric's lines
- whole-word banned matches
- the word limit
- merging length problems
- scoring
- each critic's outcome
- the round cap

## Use It

| Approach | What grounds the critique |
|----------|---------------------------|
| Self-Refine | The model's own feedback, generated with task-specific prompts |
| Constitutional AI-style critique | A written list of principles the critique checks against |
| CRITIC | External tools (search, code execution, calculators) verify claims |
| LLM-as-judge with a rubric | A separate prompt (or model) scoring explicit criteria |

## Ship It

`outputs/skill-grounded-critique.md` is a skill that adds a critique loop to a generation step. It covers:

- requirements turned into code checks first
- a rubric for the rest
- specific feedback
- a round cap
- regression tracking
- a per-round score history, so you can decide whether the loop earns its calls

## Exercises

1. **Easy.** Set `MAX_WORDS = 30`. How many rounds does the rubric loop need? Does it ever finish?
2. **Medium.** Make the reviser re-check the whole brief after each fix: apply fixes, then trim if too long, in one round. Do regressions disappear?
3. **Medium.** Write a model critic with a rubric (the brief as a checklist). Compare it with unchecked self-critique in `--live` mode over ten runs.
4. **Hard.** Add a quality judge: a model scores readability from 1 to 5. Does fixing requirements lower readability? Make the loop optimise requirements first and readability second, and report both.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Self-critique | "Review your answer" | The model evaluating its own output |
| Grounded critique | "Checked feedback" | Critique based on something external: code checks, tools, a written rubric |
| Revision loop | "Self-refine" | Draft, critique, revise, repeated until the output passes or a cap is hit |
| Regression | "Broke something" | A problem introduced by a revision that wasn't there before |
| Rubric | "Checklist" | The requirements written as specific, checkable items |

## Further Reading

- [Madaan et al., Self-Refine: Iterative Refinement with Self-Feedback (2023)](https://arxiv.org/abs/2303.17651)
- [Huang et al., Large Language Models Cannot Self-Correct Reasoning Yet (2023)](https://arxiv.org/abs/2310.01798)
- [Gou et al., CRITIC: Large Language Models Can Self-Correct with Tool-Interactive Critiquing (2023)](https://arxiv.org/abs/2305.11738)
- [Bai et al., Constitutional AI: Harmlessness from AI Feedback (2022)](https://arxiv.org/abs/2212.08073)
