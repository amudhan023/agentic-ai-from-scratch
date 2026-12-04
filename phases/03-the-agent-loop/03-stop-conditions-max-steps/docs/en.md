# Stop Conditions & Max Steps

> Record why a run stopped so the caller can tell a finished answer from a useful partial result.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 3 · Lessons 1 and 2
**Time:** ~35 minutes

## Learning Objectives

- List the ways an agent run can end, and give each one a distinct, testable stop reason.
- Implement a stop policy with a step budget, a time budget, repeated-call detection and an error-streak limit.
- Compare two ways of finishing, "no tool calls means done" and an explicit `finish` tool, and know what each gets wrong.
- Measure whether an answer is *grounded* in tool results, not just whether it's correct.

## The Problem

Suppose an agent finds Everest's height but keeps failing to convert it. Lesson 1 ends a run on a text-only reply or an exhausted step budget. Neither ending tells you much about that failed conversion.

A run can stall in several recognizable ways.

- The model calls `lookup("everest")` three times in a row and gets the same "no entry" each time.
- Every calculator call fails, step after step, because the model keeps writing words instead of arithmetic.
- The run is still going after 60 seconds, and a user is waiting.
- The model writes "I think it's about 29,000 ft" with no tool calls. Is that a final answer, or a thought it forgot to act on?

If every stalled run returns an empty answer and the same log entry, a user loses the height you already found and you lose the clue that explains the failure.

Give each ending a name. Then decide what information you can still return.

## The Concept

### Stop reasons

A normal stop means the model signaled completion. A safety limit means your code ended the attempt. Keep those outcomes distinct in the result.

| Reason | Fires when | Normal or safety net? |
|--------|------------|-----------------------|
| `final_answer` | A reply with no tool calls | Normal (implicit mode) |
| `finish` | The model calls `finish(answer)` | Normal (explicit mode) |
| `max_steps` | Step budget spent | Safety net |
| `timeout` | Wall-clock budget spent | Safety net |
| `repeated_call` | Same tool and arguments N times in a row | Safety net |
| `error_streak` | N consecutive steps where every call failed | Safety net |

### Wrap-up: one last call, with no tools

Reaching a limit can leave good evidence in the transcript. For example, the lookup may have succeeded even though the calculator kept failing.

With wrap-up enabled, ask for one final response using the observations already available. Remove the tools from that request.

> You have run out of steps. Do not call any tools. Using only the observations above, give your best final answer now, and say what you could not verify.

The caller sees `partial=True` and can label the answer accordingly. Budget for this extra request when setting a deadline.

### Implicit stop versus a finish tool

Decide what the model has to do to finish. A text-only reply is easy to recognize, while a dedicated tool makes the model's intent explicit.

| | Implicit ("no tool calls = done") | Explicit (`finish(answer)`) |
|--|-----------------------------------|----------------------------|
| How it ends | Any text-only reply | Only a `finish` call |
| Failure mode | Ends early: a thought, or a tool call written as text, becomes the answer | Never ends: the model forgets to call `finish` |
| Mitigation | Detect text tool calls (Lesson 5) | Nudge: "If you are done, call finish(answer)", up to N times |
| Used by | Most chat-completion agents, OpenAI Agents SDK by default | Many planning agents; structured-output agents |

Try both policies with the model you plan to use. The live comparison in Step 4 shows why the completion rate alone tells you very little.

## Build It

Run the scripted examples and compare the reason, step count, and partial flag on each line.

```bash
cd code
python3 main.py
```

```text
final_answer (no tool calls)   -> stop_reason=final_answer  steps=3 partial=False answer='Mount Everest is 8,849 m, about 29,032 ft.'
finish tool                    -> stop_reason=finish        steps=3 partial=False answer='About 29,032 ft.'
repeated_call                  -> stop_reason=repeated_call steps=3 partial=True  answer="I couldn't find Everest's height; my lookups returned nothin"
error_streak                   -> stop_reason=error_streak  steps=3 partial=True  answer='I could not compute it: the calculator rejected every expres'
max_steps                      -> stop_reason=max_steps     steps=2 partial=True  answer='Everest is about 29,032 ft (8,849 m x 3.28084).'
```

The reason tells you which limit fired. The partial flag tells the caller how to present the answer. Two runs with similar text can have different outcomes on both counts.

### Step 1: `StopPolicy`

All the limits live in one dataclass: `max_steps`, `max_seconds`, `max_repeats`, `max_error_streak`, `finish_tool`, `max_nudges` and `wrap_up`.

A single policy object also makes each test readable. Set the limit you want to reach and leave the others at their defaults.

### Step 2: The checks, in order

Put each check where the information it needs first becomes available.

1. **Before each model call:** has the time budget run out?
2. **After each reply:** if there are no tool calls, we are done (implicit mode) or we send a nudge (finish mode).
3. **After each tool call:** is this the same call as the last one?
4. **After each step:** did every call in this step fail?

A repeat is about the tool and its arguments. `canonical()` sorts the JSON keys so that whitespace or key order can't disguise the same call. A different call resets the counter. For the error streak, a step containing even one successful call breaks the streak.

### Step 3: The clock is injected

`run(..., clock=time.monotonic)` uses an elapsed-time clock. Passing the clock in also lets you choose exactly when the deadline arrives in a test.

In `test_timeout_uses_injected_clock`, each read advances the fake time by 25 seconds. The loop sees the deadline immediately in the test process.

### Step 4: Measure both designs on a real model

Compare implicit completion with the finish tool using the same local model.

```bash
python3 main.py --trials 10     # llama3.2, temperature 0.8, wrap-up off
```

At first the lesson's experiment checked only whether the answer was close to 29,032 ft. On that measure, every implicit-stop run succeeded.

Now inspect how those runs got the number.

```text
-> calculator({"expression":"Mount Everest height in feet"})
<- error: SyntaxError: invalid syntax (<unknown>, line 1)
answer: 'According to various sources, including the National Geographic and th…'
```

The failed calculator call supplied no height. The model could recall Everest's height accurately even though the tool step did no useful work.

The lesson adds a **grounded** check. For this task, a run must give the correct answer and retrieve the height from `lookup`. The recorded batch used an idle Ollama server.

| Design | Correct | Grounded | Stop reasons |
|--------|---------|----------|--------------|
| Implicit stop | 10/10 | **0/10** | final_answer 10 |
| Finish tool | 3/10 | 1/10 | final_answer 6, repeated_call 3, timeout 1 |

Ten correct answers and zero grounded answers tell you exactly which capability that first measure missed.

The finish-tool runs show the opposite problem. The model kept working, but badly. It repeated `lookup("Mount Everest height in feet")` until `repeated_call` fired. It wrote `finish(answer="...")` as *text* instead of calling the tool. Once, it invented a `convert_to_feet` tool. The 6 `final_answer` stops in that row are runs that used up their nudges and were then accepted as partial.

In your own evaluation, record both the answer check and the evidence your task requires. You can then tell whether a policy change improved tool use.

The same experiment on a busy Ollama server produced five finish-tool timeouts in an earlier batch. Measure elapsed time under the load you expect users to see.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are nine tests. They cover every demo's stop reason, wrap-up offering no tools, no wrap-up, finish-mode nudges, giving up after nudges, repeat detection (key order and reset), the timeout with a fake clock, mixed success and failure not counting as a streak, and the answer checker.

## Use It

When choosing a framework, check how its normal completion signal differs from its hard limit.

| Framework | Stop conditions |
|-----------|-----------------|
| OpenAI Agents SDK | Ends on a final output (text, or a structured `output_type`); `max_turns` raises `MaxTurnsExceeded`; `tool_use_behavior` can stop on the first tool |
| LangGraph | Ends when the graph reaches `END`; `recursion_limit` raises `GraphRecursionError` |
| Claude Agent SDK | Ends when the model stops requesting tools; `max_turns` caps the loop |
| smolagents | A `final_answer` tool ends the run; `max_steps` triggers a final-answer call without tools |

The smolagents final-answer request illustrates the same recovery policy as this lesson's optional wrap-up.

## Ship It

Review an existing loop with `outputs/skill-stop-policy.md`. Match each ending to a recorded reason, check what a caller receives at a limit, and see whether the evaluation verifies the source of the answer.

## Exercises

1. **Easy.** Add `max_tool_calls` (the total number of calls across the whole run) with its own stop reason.
2. **Medium.** Count a "repeat" across non-consecutive steps too: the same call three times anywhere in the run. Which demo changes?
3. **Medium.** Turn wrap-up on for the live trials. How many of the safety-net stops produce a correct partial answer? How many are grounded?
4. **Hard.** Make the grounded check general. For any task, an answer is grounded if every number in it appears in a tool result, or can be computed from one. (Lesson 10's `check` node is a good start.)

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Stop reason | "Why it ended" | A named, logged cause for every run ending |
| Safety net | "Guardrail" | A stop that fires when normal completion fails: steps, time, repeats, errors |
| Wrap-up | "Final answer step" | One last model call without tools, asking for the best answer from what is known |
| Finish tool | "Explicit completion" | A tool whose only job is to end the run with an answer |
| Grounded | "Uses the tools" | The answer's facts came from tool results in this run, not from the model's memory |

## Further Reading

- [OpenAI Agents SDK, Running agents: the agent loop and max_turns](https://openai.github.io/openai-agents-python/running_agents/)
- [smolagents, Agents guided tour: max_steps and final answer](https://huggingface.co/docs/smolagents/guided_tour)
- [LangGraph, Recursion limit](https://langchain-ai.github.io/langgraph/how-tos/recursion-limit/)
- [Anthropic, *Building Effective Agents*: stopping conditions](https://www.anthropic.com/research/building-effective-agents)
