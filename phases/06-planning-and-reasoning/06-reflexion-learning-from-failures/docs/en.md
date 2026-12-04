# Reflexion: Learning from Failures

> Save a short lesson from each failed test run so the next coding attempt can keep earlier fixes as well as address the newest failure.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 6 · Lesson 5; Phase 4 · Lesson 6
**Time:** ~55 minutes

## Learning Objectives

- Implement the Reflexion loop: attempt, external evaluation, verbal reflection, and an attempt that sees all reflections so far.
- Evaluate generated code safely: a separate interpreter with isolation flags and a timeout, never `exec` in the agent's own process.
- Compare one attempt, retry-with-latest-error, and Reflexion, and explain why retry oscillates.
- Distinguish Reflexion (within one task) from episodic memory (across tasks, Phase 4 · Lesson 6).

## The Problem

You're implementing a duration parser that should understand `parse_duration("1h30m")`, tolerate spaces and reject invalid input. The first candidate fails tests in all three areas.

Give the coder only its newest failure and follow what it remembers between attempts.

1. The retry fixes minutes.
2. The next run fails on invalid input. The agent fixes that.
3. It forgets minutes, because the prompt now only mentions invalid input.

The tests haven't changed, but the prompt has lost the earlier reminder about minutes.

Reflexion (Shinn et al., 2023) gives each task a small memory. After a failed attempt, the agent records a concrete lesson, such as “handle minutes as well as hours”. Include all accumulated lessons in the next attempt. The paper reported gains over single attempts on coding benchmarks using unit tests for feedback.

Two conditions make it work:

1. The verdict comes from outside the model (tests, a checker, the environment), as Lesson 5 showed.
2. The lessons persist across attempts.

## The Concept

### The loop

| Step | Here |
|------|------|
| **Attempt** | The coder writes `parse_duration` from the spec plus lessons |
| **Evaluate** | Seven unit tests, run in a separate process |
| **Reflect** | One sentence: what failed and what to handle next time |
| **Remember** | Append the reflection to this task's memory |
| **Retry** | Up to 4 attempts |

### Three strategies

| Strategy | Next attempt sees | Typical shape |
|----------|-------------------|---------------|
| **Once** | The spec | One score |
| **Retry** | The spec + the newest lesson | Climbs, then oscillates as old fixes are forgotten |
| **Reflexion** | The spec + every lesson | Climbs steadily, if the lessons are right |

### Running generated code

The evaluator runs the candidate separately from the agent. Follow how it handles a bad candidate.

1. Writes the code to a temporary directory.
2. Runs a test harness in a new interpreter with `-I`. Isolated mode means no user site-packages and no current directory on the path.
3. Kills the process after 5 seconds.

A syntax error or a timeout can then become feedback for the next attempt without ending the agent's loop.

A temporary directory, a timeout and Python's isolated mode help with test hygiene. They don't restrict the candidate's file or network access. Phase 10 covers stronger isolation, including containers, network controls and resource limits.

### Reflexion versus episodic memory

| | Reflexion | Episodic memory (Phase 4 · Lesson 6) |
|---|-----------|--------------------------------------|
| Scope | Attempts at one task | Runs of many tasks over days |
| Stored | Reflections from this task's failures | Episodes with task, actions, outcome, lesson |
| Retrieved | All of them, every attempt | The relevant few, by similarity, recency, importance |

## Build It

```bash
cd code
python3 main.py
```

```text
7 tests; candidate code runs in a separate interpreter

once      tests passed per attempt: 2/7   solved=False
retry     tests passed per attempt: 2/7 -> 5/7 -> 4/7 -> 5/7   solved=False
reflexion tests passed per attempt: 2/7 -> 5/7 -> 6/7 -> 7/7   solved=True
          reflection: Test 'hours and minutes' failed (returned 3600, expected 5400); next time handle minutes.
          reflection: Test 'empty string' failed (returned 0, expected 'ValueError'); next time handle validate.
          reflection: Test 'space between parts' failed (raised ValueError, expected 5400); next time handle spaces.
```

Given a list of lessons, the offline `write_code()` emits a parser with the corresponding features. The scripted reflection names the first failing test. The candidates are fixtures, but each really runs against the tests in a separate interpreter.

What the output shows:

- **Once:** it handles seconds and hours, so 2/7.
- **Retry:** it learns minutes (5/7). Then it learns validation and forgets minutes (4/7). Then it relearns minutes and forgets validation (5/7). It never sees both lessons at once.
- **Reflexion:** each attempt keeps every earlier lesson, so the scores go 2, 5, 6, 7. Three reflections, solved on attempt 4.
- **The third reflection is worth a look:** "raised ValueError, expected 5400".
  - Adding validation made `"1h 30m"` invalid, because the space made the reconstruction check fail.
  - So the fix for one test exposed the next.
  - Accumulated lessons handle that. A single latest lesson can't.

### Step 1: `evaluate()`

It uses a temp directory, a candidate file and a harness file. Then it runs `subprocess.run([sys.executable, "-I", ...], timeout=5)`.

The harness returns a JSON verdict per test: pass, wrong value, or wrong exception. The tests check the evaluator itself on three bad candidates: an infinite loop, a syntax error and a wrong exception type.

### Step 2: `run()`

Look at what the next attempt can see. The three policies share the same evaluator and differ in the feedback they keep.

- `reflexion` appends every lesson.
- `retry` keeps only the newest.
- `once` stops after one attempt.

### Step 3: With a real model

```bash
export AGENT_BASE_URL=http://localhost:11434/v1
export AGENT_MODEL=llama3.2
python3 main.py --live
```

The model writes the code and the reflections. Its code runs in the same isolated harness.

Compare “strip spaces before matching” with “be more careful”. The first gives the coder a change it can try and a test it can run. Inspect the recorded lessons if later attempts keep making the same mistake.

A capable model may solve the task on the first attempt. That is a fine result too. Try a harder spec (Exercise 3).

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are nine tests:

- a full solution passing
- a timeout
- a syntax error
- a wrong exception type
- features from lessons
- one-thing reflections
- each strategy's exact trajectory

## Use It

| Tool | Reflexion-style loops |
|------|-----------------------|
| Reflexion (Shinn et al.) | Actor, evaluator, self-reflection, episodic memory buffer |
| Coding agents (Claude Code, Codex, Aider) | Run the tests, read failures, fix, repeat; notes in a TODO or progress file |
| LangGraph | Reflexion tutorial: actor and revisor nodes with tool-grounded critique |
| AlphaCodium | Test-driven iterative flow: generate, run tests, fix |

## Ship It

`outputs/skill-reflexion-loop.md` is a skill that adds a Reflexion loop to an agent with a checkable task. It covers:

- an external evaluator
- safe execution of generated code
- one specific reflection per failure
- accumulated lessons in every retry
- an attempt cap
- a trajectory log

## Exercises

1. **Easy.** Make the offline reflection name every failing feature at once (the first version of this lesson did). What happens to the difference between retry and Reflexion? Why is that version less realistic?
2. **Medium.** Cap the reflection memory at 2 entries (drop the oldest). Does Reflexion still solve it?
3. **Medium.** Add tests for `"1d"` (days) and `"1h-30m"` (invalid). Run offline and `--live`. How many attempts does each strategy need?
4. **Hard.** Give the evaluator a hidden test the agent never sees in feedback. Does Reflexion overfit to the visible tests? How would you detect it?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Reflexion | "Learning from mistakes" | Retrying a task with an accumulated memory of verbal reflections on earlier failures |
| Reflection | "Lesson" | A short statement of what failed and what to do differently |
| External evaluator | "Ground truth" | Tests, checkers or the environment judging an attempt, rather than the model itself |
| Oscillation | "Fix one, break another" | Retrying with only the latest feedback, forgetting earlier fixes |
| Isolated execution | "Sandboxing" | Running generated code in a separate, restricted process with a timeout |

## Further Reading

- [Shinn et al., Reflexion: Language Agents with Verbal Reinforcement Learning (2023)](https://arxiv.org/abs/2303.11366)
- [Chen et al., Teaching Large Language Models to Self-Debug (2023)](https://arxiv.org/abs/2304.05128)
- [Ridnik et al., Code Generation with AlphaCodium: From Prompt Engineering to Flow Engineering (2024)](https://arxiv.org/abs/2401.08500)
- [Python docs, Command line: -I (isolated mode)](https://docs.python.org/3/using/cmdline.html#cmdoption-I)
