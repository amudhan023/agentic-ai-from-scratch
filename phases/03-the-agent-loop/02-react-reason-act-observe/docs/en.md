# ReAct: Reason, Act, Observe

> With a text-only model, a prompt describes how to request a tool and a parser decides when your application should run it.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 3 · Lesson 1
**Time:** ~60 minutes

## Learning Objectives

- Implement the original ReAct pattern as text: a prompt that defines `Thought / Action / Action Input / Observation`, a parser, and a loop.
- Explain what a stop sequence does, and measure what happens without one: the model invents its own observations.
- Turn format errors into observations so the loop keeps going.
- Compare text ReAct with native tool calling, and know when you'd still use text.

## The Problem

How would you run the Everest lookup if your endpoint returned only text? Lesson 1 read requests from a structured `tool_calls` field. Here you'll make the same decision by reading labeled lines.

In the original ReAct paper (2022), the prompt demonstrated a format. This implementation asks the model for an `Action: lookup` line and a JSON object after `Action Input:`. Your code extracts the name and arguments.

You'll see this arrangement in a few places.

- Some models and endpoints still have no tool calling.
- Some frameworks (older LangChain agents, many tutorials) still use text ReAct.
- Building it once shows you exactly what native tool calling does for you.

A text model can continue past an action and write a plausible answer from the tool. If your loop accepts that line, the next turn starts with a result nobody checked.

## The Concept

### The format

Read the example as a handoff. The application takes over when it has a complete action.

```text
Thought: what you need to do next
Action: one of [calculator, lookup]
Action Input: a JSON object with the tool's arguments
Observation: (written by your code, never by the model)
... repeat ...
Thought: I know the answer
Final Answer: the answer
```

| Line | Written by | Purpose |
|------|-----------|---------|
| `Thought:` | model | Reasoning in the open, so the next action is grounded in it |
| `Action:` / `Action Input:` | model | The tool call, as text |
| `Observation:` | **your code** | The tool's real result |
| `Final Answer:` | model | Ends the loop |

Keep track of who wrote each line. Only your tool runner has seen the actual result, so it owns the `Observation:` entry.

### The stop sequence

A stop sequence tells a supporting endpoint where to end generation when it encounters a particular string.

Pass `stop=["\nObservation:"]` to end the reply before the model supplies a result under that label. The parser still checks the returned text because an endpoint may ignore the setting or a reply may use an unexpected format.

### Native tool calling versus text ReAct

| | Text ReAct | Native tool calling (Lesson 1) |
|--|-----------|-------------------------------|
| Call format | Parsed from free text | Structured `tool_calls` field |
| Invented observations | Possible; prevented by a stop sequence | Not possible: the turn ends at the call |
| Parallel calls | Awkward | Built in |
| Works with any text model | Yes | Needs model and endpoint support |
| Reasoning visible | Always (`Thought:`) | Optional (`content` next to the call) |

Native calls give you typed message fields at the API boundary. A text endpoint can use labeled requests, provided your application checks what the model wrote before acting.

## Build It

Run the scripted comparison of two landmark heights. It makes the same requests each time.

```bash
cd code
python3 main.py
```

```text
Question: How many times taller is the Eiffel Tower than the Statue of Liberty?

Thought: I need the height of the Eiffel Tower first.
Action: lookup
Action Input: {"topic": "Eiffel Tower height"}

Observation: 330 metres (with antennas, 2022)

Thought: Now the Statue of Liberty.
Action: lookup
Action Input: {"topic": "Statue of Liberty height"}

Observation: 93 metres (ground to torch)

Thought: Divide the two heights.
Action: calculator
Action Input: {"expression": "330 / 93"}

Observation: 3.548387

Thought: I know the answer
Final Answer: The Eiffel Tower (330 m) is about 3.5 times as tall as the Statue of Liberty (93 m).

stop: final_answer after 4 step(s); invented observations dropped: 0
```

Follow the two height lookups into the calculator. Both numbers should have the same unit before the agent divides one by the other.

### Step 1: The prompt

`system_prompt()` gets tool names and descriptions from the registered Python functions. Adding a tool updates the list in the prompt on the next run. The prompt also shows how to format a request and a final answer.

### Step 2: The parser

`parse()` locates the labels with a regular expression and extracts the text between them. It accepts JSON surrounded by a code fence and names wrapped in backticks. It also enforces three boundaries.

1. **Everything from a model-written `Observation:` onwards is discarded.** The step is flagged `invented_observation`. A final answer that was built on an invented result is ignored too.
2. A reply with no `Action:` and no `Final Answer:` raises `ParseError`.
3. `Action Input` must be a JSON object.

### Step 3: The loop

Each turn requests a reply with the stop sequence, parses it, and checks for an answer. If there's an action, the runner executes it and appends `Observation: <result>` as a user message for the next turn.

If a reply has neither an action nor a final answer, the parser raises `ParseError`. The loop sends back `Observation: error: no 'Action:' or 'Final Answer:' line found. Use the format exactly.` The next turn can correct the format.

Save only the portion the parser accepted. Otherwise a discarded observation would reappear in the next prompt.

### Step 4: Run it against a real model

Try the same comparison with the local model.

```bash
python3 main.py --live      # llama3.2 via Ollama, temperature 0
```

In the recorded temperature-0 run, `llama3.2` skipped `lookup` throughout.

```text
...
Action: calculator
Action Input: {"expression": "324 / 305"}

Observation: 1.062295

Thought: Since we can't have a fraction of a time, we need to round this number to a whole number.
Action: calculator
Action Input: {"expression": "round(1.062295)"}

Observation: error: ValueError: only numbers and + - * / are allowed
...
stop: max_steps after 6 step(s)
```

You can diagnose two problems from this trace.

1. **It answered from memory, and mixed units.** 324 is the Eiffel Tower's height in *metres* (before a 2022 antenna added 6 m). 305 is the Statue of Liberty's height in *feet*. So the ratio of 1.06 means nothing. The `lookup` tool was available the whole time, and the model ignored it.
2. **It got stuck.** It spent four steps switching between `round(1.062295)` (an error) and `1.062295` (just echoing the number) until `max_steps` ended the run. Lesson 12 uses this exact transcript as its real example of a stuck loop.

### Step 5: Measure the stop sequence

Try 20 runs per setting at temperature 0.8. Count invented observations separately from correct answers.

```bash
python3 main.py --trials 20     # 20 runs each way at temperature 0.8
```

| | stop sequence on | stop sequence off |
|--|------------------|-------------------|
| Runs with an invented observation | **0** | **10** |
| Runs that used `lookup` | 13 | 12 |
| Runs that hit `max_steps` | 16 | 11 |
| Parse errors fed back | 15 | 8 |
| Correct answer (~3.5×) | 1 | 1 |

The recorded batch had 10 invented observations in 20 runs without the stop sequence, and zero with it. The parser discarded all 10 before saving the transcript.

Each setting produced one correct answer in 20 runs. The model often skipped the lookup. An earlier batch of 10 runs per setting got zero correct both ways. Treat these counts as records of particular trials. Preventing fabricated observations and choosing the right tool are separate skills.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are eleven tests. They cover the parser's action, final-answer, invented-observation, code-fence and error paths. They also cover the demo run, parse errors becoming observations, invented observations staying out of the history, the stop sequence being sent, unknown actions, and the generated prompt.

## Use It

When you encounter a ReAct implementation, check how it represents the action and where the actual result enters the transcript.

| Where you'll meet text ReAct | Notes |
|------------------------------|-------|
| LangChain `create_react_agent` (classic) | The same `Thought/Action/Action Input/Observation` prompt and an output parser |
| smolagents `CodeAgent` | A variant: the action is a Python code block instead of JSON, run in a sandbox |
| Models without tool calling | Base models and some fine-tunes; the stop sequence is essential |
| Native tool calling (OpenAI, Anthropic, Ollama) | The modern default; the API returns structured calls and ends the turn at the call |

If the endpoint supports native tool calls, start there. A model can still put a request in the wrong field, as Lesson 1 showed. Lesson 5 covers how to recognize that case.

## Ship It

Use `outputs/skill-react-agent.md` to review the prompt and parser together. Check that the stop sequence, discarded observations, and format-error feedback all agree with the format the prompt shows.

## Exercises

1. **Easy.** Remove the stop sequence and the invented-observation check from `parse()`. Run `--live --no-stop` a few times at temperature 0.8. What does the model do with its own invented results?
2. **Medium.** Add a one-line hint to the system prompt: "heights are in metres; look them up". Re-run `--trials 10`. How often does the model use `lookup` now?
3. **Medium.** Let `Action Input` be a plain string for tools that take one argument (for example `Action Input: K2 height`). Map it to the tool's only parameter.
4. **Hard.** Run the same question 20 times with Lesson 1's native tool-calling loop. Compare tool use, steps and accuracy with the table in this lesson.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| ReAct | "Reason + act" | Mixing written reasoning with actions, where every action is followed by a real observation |
| Stop sequence | "Stop token" | A string that makes the API stop generating as soon as it appears |
| Invented observation | "Hallucinated tool result" | An `Observation:` the model wrote itself instead of waiting for the tool |
| Output parser | "Parsing the response" | Code that turns the model's text into a structured action |
| Scratchpad | "Agent memory" | In ReAct, the growing Thought/Action/Observation transcript |

## Further Reading

- [Yao et al., *ReAct: Synergizing Reasoning and Acting in Language Models* (2022)](https://arxiv.org/abs/2210.03629)
- [OpenAI API reference, the `stop` parameter](https://platform.openai.com/docs/api-reference/chat/create)
- [Hugging Face smolagents, Agents with code actions](https://huggingface.co/docs/smolagents/conceptual_guides/react)
- [Wei et al., *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models* (2022)](https://arxiv.org/abs/2201.11903)
