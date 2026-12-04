# Debate and Critique

> A second opinion helps when it brings independent evidence or catches mistakes that the first agent tends to miss.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 6 · Lessons 5 and 7; Phase 8 · Lesson 1
**Time:** ~45 minutes

## Learning Objectives

- Implement voting, multi-round debate, critique and tool-checked verification over the same agents.
- Compare them fairly with common random numbers, so differences come from the strategy, not luck.
- Show how correlated errors (copies of one model sharing a mistake) limit voting and debate.
- Measure what a critic without tools fixes and what it breaks, and when it's worth having.

## The Problem

An agent gives the wrong total for an order. Would a vote catch it? That depends on whether the other agents made the same arithmetic mistake. A critic could flag the answer, but a false alarm could also send a correct answer back for a worse revision. A calculator can check the arithmetic directly.

Phase 6 introduced self-critique (Lesson 5) and verification (Lesson 7). Here you can compare voting, debate, critique and a tool check on the same set of initial answers.

## The Concept

| Strategy | What it adds | Helps when | Fails when |
|----------|-------------|------------|-----------|
| Vote (self-consistency) | More samples | Wrong answers scatter | Wrong answers coincide (shared misconception) |
| Debate | Agents see each other's answers and arguments | Someone has a better, checkable argument | Nobody does: agents converge on the majority, right or wrong |
| Critic without tools | A second opinion | It catches far more errors than it raises false alarms | False alarms make the proposer change right answers |
| Checker with a tool | Evidence: recompute, run tests, look up the source | The answer can be checked | Nothing can be checked |

**Correlated errors** are mistakes that tend to happen together. If two voters make the same wrong calculation, they can outvote the one who got it right. Different prompts, models or tools may change the pattern. Measure whether they actually do on your tasks.

## Build It

```bash
cd code
python3 main.py
```

The demo draws answers from a seeded simulation. Use its numbers to study how the stated assumptions affect the strategies. To evaluate a model, you'll need results from that model.

The setup:

- Each agent answers an order-total question (price × quantity, minus a discount) correctly 60% of the time.
- When wrong, it makes one of a few specific mistakes.
- The "same-model" team shares a favourite mistake: forgetting the discount.
- The "diverse" team's models each have a different mistake.

### Step 1: agents and common random numbers

```python
def solve(profile, q, key):
    rng = random.Random(repr(key))
    if rng.random() < profile.p_correct:
        return q.answer
    ...
```

The key `(i, a, 0)` gives agent `a` the same starting answer to question `i` across strategies. This technique is called *common random numbers*. Both teams even get the same questions right. When they miss, what differs is how often they give the same wrong answer.

### Step 2: the strategies

```python
def vote(i, q, team):
    return plurality([solve(p, q, (i, a, 0)) for a, p in enumerate(team)]), len(team)

def debate(i, q, team, rounds=2, p_conform=0.7):
    # each round, an agent nobody agrees with switches to the others' most common answer
    # with probability p_conform; otherwise it keeps its own

def critique(i, q, team, catch=0.5, false_alarm=0.15, max_redos=2):
    # a critic objects to wrong answers 50% of the time and to right ones 15% of the time;
    # on an objection the proposer answers again

def verified(i, q, team, max_redos=2):
    # code recomputes the total; wrong answers are redone
```

### Step 3: results

```text
  strategy                             same-model     diverse  model calls
  single agent                                60% (one agent)          1.0
  vote of 3 (self-consistency)                68%         72%          3.0
  debate: 3 agents, 2 rounds                  68%         72%          9.0
  critic without tools, up to 2 redos         66% (one agent)          2.6
  checker with a tool, up to 2 redos          92% (one agent)          1.6
```

Four things to read off this table:

1. Voting helped, and helped more with a diverse team.
2. Debate matched voting at three times the calls.
3. A critic without tools barely beat one agent.
4. A checker that could recompute the total beat everything. It also used the fewest calls of any multi-step strategy, because it only calls the model again when the answer is actually wrong.

### Step 4: why correlation matters

```text
Why the same-model team gains less: how often are two wrong answers identical?
  same-model: 38/62 times (61%)
  diverse   : 0/62 times (0%)
```

Watch what happens when two voters miss. On the same-model team their wrong answers often match, giving the error a majority. On the diverse team in this run, the wrong answers never match. A tie leaves the first agent's answer in place.

### Step 5: debate without new information

```text
Debate vs vote, same first answers (same-model team)
  lone dissenters conform with p=0.0: 68.5%  (vote: 68.5%)
  lone dissenters conform with p=0.7: 67.5%  (vote: 68.5%)
  lone dissenters conform with p=1.0: 68.5%  (vote: 68.5%)
```

The simulated debaters can adopt an answer they've heard. They can't supply a new derivation or check a price. They spend three times the calls on a result much like voting, and sometimes copy an error. If you're evaluating real debate, look for rounds where new reasoning or evidence changes a decision.

### Step 6: what a critic breaks

```text
A critic without tools, and what it breaks
  catches 50% of errors, objects to 15% of right answers: fixed 33, broke 13
  catches 50% of errors, objects to 40% of right answers: fixed 33, broke 45
  catches 90% of errors, objects to 5% of right answers: fixed 72, broke 5
```

Every false objection gives the proposer another chance to miss. It answers correctly only 60% of the time in this setup. With a 40% false-alarm rate the critic spoils more answers than it repairs. On labelled examples, count both genuine catches and correct answers sent back unnecessarily (Phase 6 · Lesson 5).

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Situation | Use |
|-----------|-----|
| The answer can be checked by code, tests or a source | A checker with a tool. Always first |
| Short answers, independent mistakes likely | Vote over samples, ideally from different models or prompts |
| Open-ended reasoning where arguments can be compared | Debate, but measure it against a vote of the same size |
| Writing, plans, designs | A critic with a rubric, measured for false alarms (Phase 6 · Lesson 5) |
| High-stakes judgement | A human, with the agents' arguments laid out |

## Ship It

`outputs/skill-multi-agent-checking.md` is a skill for choosing and tuning a checking strategy. It covers:

- looking for a tool-based check first
- measuring error correlation between candidate agents
- comparing debate against an equal-size vote
- measuring a critic's catch and false-alarm rates
- setting redo limits

## Exercises

1. **Easy.** Give the diverse team's model C a 75% success rate. How do vote and debate change? Who should be first in the tie-break order?
2. **Medium.** Add a "debate with evidence" variant: a dissenting agent may run the checker once and share the result. How many rounds does it need, and how many calls?
3. **Medium.** Make the critic's false-alarm rate depend on the answer (it objects more to large totals). Which questions does critique now hurt most?
4. **Hard.** Replace the simulated agents with a real model at temperature 0.7 on 50 arithmetic word problems. Measure how often two wrong answers are identical. Does a different system prompt per agent lower it?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Self-consistency | "Majority vote" | Sampling several answers and taking the most common |
| Multi-agent debate | "Agents argue" | Agents see each other's answers over rounds and revise |
| Correlated errors | "Groupthink" | Agents making the same mistake on the same input, so they outvote the right answer |
| Conformity | "Sycophancy to peers" | Switching to the majority without new evidence |
| False alarm | "Over-correction" | A critic objecting to a right answer, which can make it wrong |
| Common random numbers | "Paired comparison" | Running strategies on identical random draws so differences are due to the strategy |

## Further Reading

- [Du et al., Improving Factuality and Reasoning in Language Models through Multiagent Debate (2023)](https://arxiv.org/abs/2305.14325)
- [Wang et al., Self-Consistency Improves Chain of Thought Reasoning (2022)](https://arxiv.org/abs/2203.11171)
- [Huang et al., Large Language Models Cannot Self-Correct Reasoning Yet (2023)](https://arxiv.org/abs/2310.01798)
- [Smit et al., Should we be going MAD? A Look at Multi-Agent Debate Strategies for LLMs (2023)](https://arxiv.org/abs/2311.17371)
- [Irving, Christiano and Amodei, AI safety via debate (2018)](https://arxiv.org/abs/1805.00899)
