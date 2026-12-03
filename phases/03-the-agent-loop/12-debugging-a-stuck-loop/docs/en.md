# Debugging a Stuck Loop

> Read repeated calls and results as evidence, then give the agent a specific correction before it spends the remaining steps.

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

The Eiffel Tower comparison in Lesson 2 reached `max_steps` without an answer. The model kept producing valid-looking turns, so a crash report would have told you very little.

A stop reason records how the run ended. To explain why it stalled, look at the sequence of requests and results before the stop.

In this trace, steps 2–5 alternate between `round(1.062295)`, which fails, and `1.062295`, which returns the same number. You can teach a detector to point out that sequence and cite the steps.

Run the same detector as each step finishes and you can intervene while there's still time to recover.

## The Concept

### The five patterns

Start with five patterns that leave different evidence in the transcript.

| Pattern | What it looks like | Usual cause | Intervention |
|---------|-------------------|-------------|--------------|
| **Repeated call** | Same tool, same arguments, 3+ times | Model expects a different result; or forgot it already asked | "The result won't change. Use it, or answer." |
| **Oscillation** | A, B, A, B | Trying a fix, undoing it, trying again | Show both results; ask it to decide |
| **Error streak** | Every call fails, 3+ steps in a row | Model doesn't understand the tool's contract | Point at the error: it says what *is* allowed |
| **No progress** | The same successful result keeps coming back | Re-fetching what it already has | "You already have that. Answer." |
| **Premature stop** | Final "answer" is a tool call written as text | Model wrote the call in `content` (Lesson 5) | Not stuck: rescue the call |

A request written as text can end a run on its very first turn. The diagnostic still belongs here because a stalled workflow doesn't always produce repeated calls.

### Detect, nudge, then force

A watchdog inspects the trace after every step. It can first ask the model to change course and then put an end to repeated unsuccessful attempts.

1. **First detection: nudge.** Append a *specific* message as a user message. Specific matters. "You repeated `calculator(round(...))` and it failed the same way" works better than "please try something else".
2. **After a nudge: count strikes.** Each step that repeats an earlier call, or fails outright, is a strike. Past `patience` strikes, **take the tools away**. Make one last model call with no tools, asking for the answer.

Mark a forced answer in the result. The caller can then distinguish partial or unverified work from a normal completion.

## Build It

Run the scripted case twice and compare the step at which the stalled pattern becomes visible.

```bash
cd code
python3 main.py
```

The scripted model keeps asking the calculator to apply `round()`, which the tool doesn't implement. Start with the run that has no watchdog.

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

The diagnosis finds two problems. The repeated-call finding appears at step 4 because one earlier expression used different spacing inside the argument string. Sorting the keys of the argument object doesn't change that string. Exercise 1 explores the difference.

In the next run the model ignores the nudge at step 3. After two strikes the watchdog requests an answer.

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

Here the forced answer happens to be correct (330 / 93 ≈ 3.55). The `forced_answer` stop still matters. A second scripted model uses the nudge to send `330 / 93` and finishes normally in five steps.

### Step 1: `steps()` normalises a transcript

First convert the conversation into a sequence the detectors can read.

`steps()` collects each assistant turn's tool names and canonical JSON arguments. It then matches each result to the request with the same `tool_call_id`.

The detectors can now compare steps without knowing how the original trace was stored.

### Step 2: The detectors

A detector returns a `Finding(kind, step, evidence, fix)`. The evidence tells a developer why the detector fired. The suggested fix gives the watchdog something concrete to say.

The detectors are independent, so you can add your own (Exercise 3) without touching the others. `diagnose()` runs them all and sorts the findings by step.

### Step 3: Reading a real trace

`stuck_trace.json` contains the recorded `llama3.2` comparison from Lesson 2. Use it to check the detector against an actual failure.

This trace records `Action:` and `Observation:` lines. `from_react()` converts them to the same representation as native tool calls.

```bash
python3 main.py diagnose stuck_trace.json
```

```text
  step  5  oscillation     alternating calculator({"expression": "round(1.062295)"}) and calculator({"expression": "1.062295"})
           fix: The model keeps retrying the same pair of calls. Show it both results side by side and ask it to decide.
  step  5  no_progress     the same result '1.062295' came back 3 times
           fix: The model already has this. Tell it so, and ask for the answer.
```

The first calculation mixed remembered heights in different units. The next four steps cycled around an unsupported rounding call. Fixing the rounding alone wouldn't make the ratio meaningful.

A common representation lets you add a new trace reader without reimplementing the pattern detectors.

### Step 4: What a real model actually did

The lesson author also recorded nine native tool-calling runs against `llama3.2` at temperature 0.8 with the watchdog off. None of those runs looped.

| Task | Runs | What happened |
|------|------|---------------|
| Square root of 2, to 3 decimals | 3 | All 3 wrote the tool call as text and stopped (`text_tool_call`) |
| 330 / 93, rounded to 2 decimals | 3 | 1 text tool call; 2 made one call, then answered "3.55" themselves |
| 15% of 2,340, rounded | 3 | All 3 made one call, then answered without retrying |

Four ended with a tool request written as text. The other five answered from the model's arithmetic after one call. A limit on repetition would have missed all nine early stops.

Lesson 11 found that the tested chat template omitted tool definitions after a tool result. Inspecting that second request can help explain the early stop.

Keep `text_tool_call` alongside the repeating-pattern detectors so both the text ReAct failure and the native-call failure are visible.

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

A framework can record the trace and enforce a step limit. Choose additional detectors and interventions based on the failures your own traces show.

## Ship It

Use `outputs/skill-stuck-loop-doctor.md` to read a transcript, locate the five patterns, and tie a proposed change to specific steps in the run.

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
