# Debugging a Stuck Loop

> A stuck agent doesn't crash. It politely does the same useless thing until the budget runs out. Name the pattern, then intervene.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 3 · Lessons 1–11
**Time:** ~45 minutes

## Learning Objectives

- Recognise the five shapes of a stuck or broken run: repeated calls, oscillation, error streaks, no progress, and premature stops.
- Implement detectors that read a transcript and report what's wrong, at which step, with a suggested fix.
- Read traces in more than one format (native tool calls and text ReAct) with one set of detectors.
- Build a watchdog that intervenes during a run: a specific nudge first, then a forced answer.

## The Problem

In Lesson 2, a live run asked `llama3.2` how many times taller the Eiffel Tower is than the Statue of Liberty. It ran until `max_steps` without an answer. Nothing crashed and nothing logged an error. The step budget did its job and stopped it.

But `stop: max_steps` only tells you *that* the run failed. It does not tell you *why*.

You can read the trace by hand and find out. In a long run, that takes a while. So you want the computer to read it and say something like: "steps 2–5 alternate between `round(1.062295)` (error) and `1.062295` (echo)".

You also want the loop itself to notice, so it can step in before step 6 instead of after.

## The Concept

### The five patterns

Stuck runs are not random. Most of them fit one of five shapes:

| Pattern | What it looks like | Usual cause | Intervention |
|---------|-------------------|-------------|--------------|
| **Repeated call** | Same tool, same arguments, 3+ times | Model expects a different result; or forgot it already asked | "The result won't change. Use it, or answer." |
| **Oscillation** | A, B, A, B | Trying a fix, undoing it, trying again | Show both results; ask it to decide |
| **Error streak** | Every call fails, 3+ steps in a row | Model doesn't understand the tool's contract | Point at the error: it says what *is* allowed |
| **No progress** | The same successful result keeps coming back | Re-fetching what it already has | "You already have that. Answer." |
| **Premature stop** | Final "answer" is a tool call written as text | Model wrote the call in `content` (Lesson 5) | Not stuck: rescue the call |

The last one is not really a loop. It is on the list because it also looks like "the agent did nothing useful", and the same tooling can find it.

### Detect, nudge, then force

A watchdog runs the detectors after every step. When one fires, it escalates in two stages:

1. **First detection: nudge.** Append a *specific* message as a user message. Specific matters. "You repeated `calculator(round(...))` and it failed the same way" works better than "please try something else".
2. **After a nudge: count strikes.** Each step that repeats an earlier call, or fails outright, is a strike. Past `patience` strikes, **take the tools away**. Make one last model call with no tools, asking for the answer.

The forced answer may be partial or unverified. It is still better than `max_steps` with nothing. And the run records that the answer was forced, so nobody mistakes it for a normal finish.

## Build It

Run the demo:

```bash
cd code
python3 main.py
```

It uses a scripted model that keeps calling `round()`, which the calculator doesn't support. First, the run without a watchdog:

```text
without watchdog:
  -> calculator({"expression": "round(330 / 93, 2)"})
  <- error: ValueError: only numbers and + - * / are allowed
  ... the same call 5 more times ...
  stop: max_steps after 6 steps; interventions: -

diagnosis:
  step  3  error_streak    3 steps in a row failed; most common: 'error: ValueError: only numbers and + - * / are allowed' x3
           fix: The model doesn't understand the tool's contract. Make the error say what IS allowed, with an example.
  step  4  repeated_call   calculator({"expression": "round(330 / 93, 2)"}) called 3 times
           fix: Tell the model the result won't change, and what to do instead.
```

The diagnosis reads the finished run and names two problems. Note that `repeated_call` fires at step 4, not step 3. Step 2 sent `round(330/93, 2)` without spaces, which is a different string. Exercise 1 fixes that.

Now the same stuck model with the watchdog. It gets a nudge at step 3 and ignores it. Then it collects two strikes and is forced to answer:

```text
  [watchdog] Your last calls all failed with the same kind of error. Read the error: it says what is al
  -> calculator({"expression": "round(330 / 93, 2)"})
  <- error: ValueError: only numbers and + - * / are allowed
  -> calculator({"expression": "round(330 / 93, 2)"})
  <- error: ValueError: only numbers and + - * / are allowed
  [watchdog] Stop using tools. Give your final answer now, using what you know.
  answer: 330 / 93 is about 3.55.
  stop: forced_answer after 6 steps; interventions: ['error_streak', 'forced_answer']
```

The answer is right (330 / 93 ≈ 3.55), and the stop reason says `forced_answer`. A model that listens does better still. After one nudge it fixes its call to `330 / 93` and finishes in 5 steps.

### Step 1: `steps()` normalises a transcript

Different agents write transcripts in different shapes. So the first job is to turn any of them into one shape.

`steps()` groups a transcript into model steps. For each step, it records the assistant message's calls (tool name plus canonical JSON arguments) and the results that answer them, matched by `tool_call_id`.

Every detector works on this one shape. That is what keeps each of them short.

### Step 2: The detectors

Each detector is a short function that returns a `Finding(kind, step, evidence, fix)`. The four fields answer the questions you would ask yourself: what pattern, at which step, what proof, and what to try.

The detectors are independent, so you can add your own (Exercise 3) without touching the others. `diagnose()` runs them all and sorts the findings by step.

### Step 3: Reading a real trace

The repo includes `stuck_trace.json`. It is the real `llama3.2` run from Lesson 2, saved while this lesson was being written.

It is in ReAct text format (`Action:` / `Observation:`), not native tool calls. `from_react()` converts it to the same internal shape, so the same detectors can read it:

```bash
python3 main.py diagnose stuck_trace.json
```

```text
  step  5  oscillation     alternating calculator({"expression": "round(1.062295)"}) and calculator({"expression": "1.062295"})
           fix: The model keeps retrying the same pair of calls. Show it both results side by side and ask it to decide.
  step  5  no_progress     the same result '1.062295' came back 3 times
           fix: The model already has this. Tell it so, and ask for the answer.
```

That matches what happened in the run. The model computed a ratio from remembered heights (with a unit mix-up). Then it spent four steps trying to round the result with a function the calculator doesn't have.

The lesson here is about the tool, not the model. A diagnosis tool is only useful if it can read the traces you actually have. Converting to one internal shape keeps each detector simple.

### Step 4: What a real model actually did

You might expect stuck loops to be the main failure. So here is a test. I ran the same calculator tasks against `llama3.2` with **native** tool calling: 9 runs, temperature 0.8, no watchdog. It never looped.

| Task | Runs | What happened |
|------|------|---------------|
| Square root of 2, to 3 decimals | 3 | All 3 wrote the tool call as text and stopped (`text_tool_call`) |
| 330 / 93, rounded to 2 decimals | 3 | 1 text tool call; 2 made one call, then answered "3.55" themselves |
| 15% of 2,340, rounded | 3 | All 3 made one call, then answered without retrying |

With this small model, the common failure was **giving up early**, not looping. Four runs stopped with a call written as text. Five answered from their own arithmetic after one tool call.

Lesson 11 shows a likely reason. After the first tool result, `llama3.2`'s chat template stops showing the model the tool definitions. So it has nothing left to call.

So the text-format ReAct run looped, and native tool calling quit early. Your detectors need to cover both. That is why `text_tool_call` is in the list, even though it isn't strictly "stuck".

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are twelve tests. They cover:

- each detector's positive and negative cases
- the ReAct adapter, and the diagnosis of the real trace
- the watchdog's three outcomes: the nudge works, nudge then force, and patience

## Use It

| Tool | How it helps with stuck loops |
|------|-------------------------------|
| LangGraph | `recursion_limit` raises `GraphRecursionError`; the checkpointer history shows the cycle |
| OpenAI Agents SDK | `max_turns` raises `MaxTurnsExceeded`; traces show each turn |
| LangSmith / Langfuse / Phoenix | Trace viewers; filter runs by step count or repeated tool spans |
| Claude Code, Codex | Coding agents use hooks and loop detectors to stop repeating the same failing command |

Most frameworks give you the hard stop (a step limit) and the trace. The detectors and the nudge-then-force policy are usually yours to write.

## Ship It

`outputs/skill-stuck-loop-doctor.md` is a skill that reads an agent transcript in any common format, runs the five detectors, explains each finding with the step numbers, and proposes a fix to the tool, prompt or loop.

## Exercises

1. **Easy.** Normalise calculator expressions before comparing calls (strip spaces), so `round(330/93, 2)` and `round(330 / 93, 2)` count as the same call. Which test changes?
2. **Medium.** Make the error-streak nudge quote the actual error and the tool's description, instead of a fixed sentence. Does a live model recover more often?
3. **Medium.** Add a detector for **context bloat**: warn when one observation is more than 30% of the transcript's characters (Lesson 11).
4. **Hard.** Run the watchdog against Lesson 2's ReAct loop live (adapt the loop to call `diagnose(from_react(...))` each step). Does the nudge break the `round()` oscillation?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Stuck loop | "It's spinning" | A run that keeps acting without making progress toward an answer |
| Oscillation | "Flip-flopping" | Alternating between two actions, often a try and an undo |
| Watchdog | "Loop detector" | Code that watches each step and intervenes when a stuck pattern appears |
| Nudge | "Hint" | A specific message telling the model what pattern it's in and what to do instead |
| Forced answer | "Wrap-up" | A final model call with no tools offered, so it must answer |

## Further Reading

- [Anthropic, *Building Effective Agents*: stopping conditions and guardrails](https://www.anthropic.com/research/building-effective-agents)
- [LangGraph, Recursion limit](https://langchain-ai.github.io/langgraph/how-tos/recursion-limit/)
- [OpenAI Agents SDK, Running agents (max_turns)](https://openai.github.io/openai-agents-python/running_agents/)
- [Shinn et al., *Reflexion: Language Agents with Verbal Reinforcement Learning* (2023)](https://arxiv.org/abs/2303.11366)
