# Chain-of-Thought for Actions

> Before booking, check both the train the model selected and the constraints that selection must satisfy.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 3 · Lessons 2 and 4
**Time:** ~40 minutes

## Learning Objectives

- Add a "Thought:" line before every tool call through the system prompt, and parse it out of the model's messages.
- Check the thought against the action (does the reasoning name the thing the call acts on?) and the action against the task's constraints, in code.
- Keep thoughts out of the user's reply, and measure what they cost.
- Run a live experiment comparing acting directly with thinking first, instead of assuming the answer.

## The Problem

A traveler asks you to book the cheapest Lyon–Paris train that arrives before 10:00.

Of the three trains in the results, T3 has the lowest fare at 39 euros. It arrives at 10:25. If you sort by price and immediately call `book()`, you'll get a cheap ticket that misses the deadline. First filter for arrivals before 10:00, then compare fares.

Can asking the model to name its constraints and choice help? There are three things to consider.

1. **Chain-of-thought prompting** (Wei et al., 2022) showed that writing out intermediate steps improves multi-step reasoning. ReAct (Phase 3 · Lesson 2) applied this to agents: a thought before each action.
2. **The catch, part one.** The thought is text. The action is a separate output. Nothing forces them to agree.
3. **The catch, part two.** Thinking costs tokens and latency on every step. Whether it pays off depends on your model and your task. You find out by measuring.

## The Concept

### Act, or think then act

| Style | Before each tool call the model writes | Typical failure |
|-------|----------------------------------------|-----------------|
| **Act** | Nothing | Applies the obvious criterion, drops the others |
| **Think** | `Thought: <constraints>; <candidates>; <choice and why>` | Slower; and the action can still differ from the thought |

Here the prompted line is a visible summary of the proposed action. It gives your code something to compare with the tool arguments. Lesson 9 covers models that also do internal reasoning.

### Three checks, in code

| Check | Question | Catches |
|-------|----------|---------|
| **Constraint check** | Does the booked train meet the constraints? | Ignored constraints |
| **Correctness** | Is it the best train that meets them? | Valid but suboptimal choices |
| **Consistency** | Does the last thought name the train that was booked? | Right reasoning, wrong action |

To check consistency, extract the last train ID from the model's summary and compare it with the ID passed to the booking tool.

This is a cheap approximation. A summary ending in “not T3” still ends in T3 as far as the pattern matcher is concerned.

### Thoughts are for the agent and for you

Keep action summaries in the trace (Phase 0 · Lesson 7), where you can compare them with the booking arguments. Give the traveler the booking result. The demo's `leaked` flag looks for the literal marker “Thought:” in the final reply.

## Build It

```bash
cd code
python3 main.py
```

```text
style: act
  task 1: booked T3 (best T2)  correct=False  meets constraints=False  thought matches action=None  thought chars=0  thoughts leaked to user=False
  task 2: booked T5 (best T5)  correct=True  meets constraints=True  thought matches action=None  thought chars=0  thoughts leaked to user=False
  task 3: booked T8 (best T7)  correct=False  meets constraints=False  thought matches action=None  thought chars=0  thoughts leaked to user=False

style: think
  task 1: booked T2 (best T2)  correct=True  meets constraints=True  thought matches action=True  thought chars=116  thoughts leaked to user=False
  task 2: booked T5 (best T5)  correct=True  meets constraints=True  thought matches action=True  thought chars=78  thoughts leaked to user=False
  task 3: booked T6 (best T7)  correct=False  meets constraints=True  thought matches action=False  thought chars=113  thoughts leaked to user=False
```

`STAND_INS` contains hand-written conversations chosen to exercise each possible outcome. You can use them to check your validation logic. Measuring a particular model requires the live run.

What the output shows:

- **Act** books the cheapest train and ignores the constraints on tasks 1 and 3. The constraint check catches both.
- **Think** gets tasks 1 and 2 right. It costs about 100 characters of thought per booking.
- **Task 3 with think is the interesting case.** The thought correctly narrows the choice to T6 and T7, and picks T7. Then the call books T6.
  - T6 meets every constraint, so the constraint check passes it.
  - Only the consistency check sees that the action didn't follow the reasoning.
  - Without that check, the visible reasoning would make the wrong booking look justified.

### Step 1: `run()`

This is a normal tool loop (search, book, reply). It also does four extra things:

1. Collects every `Thought:` line.
2. Records what was booked.
3. At the moment of `book()`, compares the last thought's last train id with the booked id.
4. Scores the booking against the constraints, and against `best()`, the correct answer computed in code.

### Step 2: The prompts

`SYSTEM["think"]` asks for one line starting with "Thought:" before every tool call. The line must name the constraints and the chosen id. The prompt also tells the model not to put thoughts in the reply.

Naming the ID gives the checker a specific choice to compare against the call. A general statement such as “I'll book the best option” wouldn't let it do that.

### Step 3: Run the experiment

```bash
export AGENT_BASE_URL=http://localhost:11434/v1
export AGENT_MODEL=llama3.2
python3 main.py --live 5
```

This runs both styles on three tasks, five runs each, at temperature 0.7. Per style, count:

- correct bookings
- constraint violations
- inconsistent thoughts
- thought length
- leaks

Predict before you look:

1. Does thinking help your model on task 1?
2. On task 2, where there's nothing to reason about, does it just cost tokens?

Use the counters to distinguish a missing summary from one that ended up in the reply. These are separate failures even when the booking itself is correct.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are seven tests:

- the best train for each task
- the constraint check
- act ignoring constraints
- think catching the slip
- thoughts costing characters without leaking
- leak detection
- an unknown train being invalid

## Use It

| Tool | Reasoning before actions |
|------|--------------------------|
| ReAct prompting | `Thought: / Action: / Observation:` in text (Phase 3 · Lesson 2) |
| Native tool calling | Reasoning in the assistant `content` alongside `tool_calls`, as here |
| Anthropic extended thinking, OpenAI reasoning models | The model reasons internally before tool calls; you see a summary or nothing (Lesson 9) |
| Structured output | A `reason` field in the tool arguments, validated by schema |

## Ship It

`outputs/skill-reasoned-actions.md` is a skill that adds visible reasoning to an agent's tool calls. It covers:

- a prompt contract
- thought parsing
- thought–action consistency and constraint checks in code
- thoughts kept in traces and out of replies
- an act-versus-think experiment

## Exercises

1. **Easy.** Add a fourth task with no valid train (arrive before 06:00). What should the agent do? Add a check for "booked something when nothing was valid".
2. **Medium.** Move the reasoning into the tool call: add a required `reason` argument to `book`. Is the consistency check easier or harder to write?
3. **Medium.** Make the consistency check stricter: every train id the thought rules out must not be the one booked. Which thought phrasings break it?
4. **Hard.** Run `--live 20` and compute, per style, the accuracy with a 95% interval (the bootstrap from Phase 5 · Lesson 10 works on 0/1 outcomes too). Is the difference real for your model?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Chain-of-thought | "Let it think" | Prompting the model to write intermediate reasoning before its answer or action |
| Thought–action consistency | "Does it do what it says" | Whether the visible reasoning names the same choice the tool call makes |
| Constraint check | "Validation" | Code that tests the action against the task's requirements |
| Thought leak | "Showing its work to the user" | Internal reasoning appearing in the user-facing reply |
| Reasoning cost | "Thinking tokens" | Extra output tokens and latency spent on thoughts, on every step |

## Further Reading

- [Wei et al., Chain-of-Thought Prompting Elicits Reasoning in Large Language Models (2022)](https://arxiv.org/abs/2201.11903)
- [Yao et al., ReAct: Synergizing Reasoning and Acting in Language Models (2022)](https://arxiv.org/abs/2210.03629)
- [Turpin et al., Language Models Don't Always Say What They Think (2023)](https://arxiv.org/abs/2305.04388)
- [Lanham et al., Measuring Faithfulness in Chain-of-Thought Reasoning (2023)](https://arxiv.org/abs/2307.13702)
