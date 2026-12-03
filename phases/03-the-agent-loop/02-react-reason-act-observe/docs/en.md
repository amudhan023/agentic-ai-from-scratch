# ReAct: Reason, Act, Observe

> Before native tool calling, agents were a prompt format and a parser. Build that once, and you'll understand what tool calling does for you.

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

In Lesson 1, the loop depended on the API's `tool_calls` field. The model sent back a structured call, and your code ran it. That field is a fairly recent convenience.

The original ReAct paper (2022) had nothing like it. It used plain text only. The prompt showed the model a format. The model then wrote `Action: lookup` and `Action Input: {...}` as ordinary words, and your code parsed them out of the reply.

Why spend a lesson on an older method? Three reasons:

- Some models and endpoints still have no tool calling.
- Some frameworks (older LangChain agents, many tutorials) still use text ReAct.
- Building it once shows you exactly what native tool calling does for you.

The text version breaks in one very specific way, and it is worth understanding before we write any code. The model has seen thousands of `Action → Observation` examples in its training data. So after it writes an action, it just keeps going. It writes the observation too, from its imagination. Then it reasons from a result that no tool ever returned.

## The Concept

### The format

Here is the whole contract between the prompt and the model. The model writes some of these lines, and your code writes the rest.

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

The important row is `Observation:`. It is the only line that must come from your code. Everything in this lesson is about protecting that rule.

### The stop sequence

A stop sequence is a string you give to the API. As soon as the model writes it, generation stops.

With `stop=["\nObservation:"]`, the model's reply ends right after `Action Input`. It never gets the chance to write a made-up result. If you remember one thing from this lesson, make it this: the stop sequence is the single most important line in a text ReAct agent.

### Native tool calling versus text ReAct

| | Text ReAct | Native tool calling (Lesson 1) |
|--|-----------|-------------------------------|
| Call format | Parsed from free text | Structured `tool_calls` field |
| Invented observations | Possible; prevented by a stop sequence | Not possible: the turn ends at the call |
| Parallel calls | Awkward | Built in |
| Works with any text model | Yes | Needs model and endpoint support |
| Reasoning visible | Always (`Thought:`) | Optional (`content` next to the call) |

Native tool calling wins on safety and convenience. Text ReAct wins on reach: it works with any model that can write text.

## Build It

Run the demo first. It uses a scripted model, so the output is the same every time.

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

Every `Observation:` line above came from a tool, not from the model. Now let's see how the code makes sure of that.

### Step 1: The prompt

`system_prompt()` lists each tool with its docstring and then shows the exact format. The tool list is generated from the Python functions themselves. That means the prompt cannot drift out of date when you add or change a tool.

### Step 2: The parser

`parse()` finds the field labels with one regex and reads the text between them. It also copes with two common habits: JSON wrapped in a code fence, and tool names wrapped in backticks. Three rules matter most:

1. **Everything from a model-written `Observation:` onwards is discarded.** The step is flagged `invented_observation`. A final answer that was built on an invented result is ignored too.
2. A reply with no `Action:` and no `Final Answer:` raises `ParseError`.
3. `Action Input` must be a JSON object.

### Step 3: The loop

Each turn follows the same five moves: call the model with the stop sequence, parse the reply, run the tool, and add `Observation: <result>` to the history as a user message.

What if the parser fails? A `ParseError` does not crash anything. It becomes an observation: `Observation: error: no 'Action:' or 'Final Answer:' line found. Use the format exactly.` Then the loop continues. This is the same "errors are observations" rule from Lesson 1.

One more detail: only the parsed part goes into the history, never the invented part. So a made-up observation cannot leak into the model's later reasoning.

### Step 4: Run it against a real model

Now for the honest part. Run the same question against a real local model:

```bash
python3 main.py --live      # llama3.2 via Ollama, temperature 0
```

At temperature 0, `llama3.2` never called `lookup`:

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

Two separate things went wrong in this one run:

1. **It answered from memory, and mixed units.** 324 is the Eiffel Tower's height in *metres* (before a 2022 antenna added 6 m). 305 is the Statue of Liberty's height in *feet*. So the ratio of 1.06 means nothing. The `lookup` tool was available the whole time, and the model ignored it.
2. **It got stuck.** It spent four steps switching between `round(1.062295)` (an error) and `1.062295` (just echoing the number) until `max_steps` ended the run. Lesson 12 uses this exact transcript as its real example of a stuck loop.

### Step 5: Measure the stop sequence

Claims about a stop sequence are easy to make. Let's measure it instead. This runs the question 20 times with the stop sequence and 20 times without, at temperature 0.8:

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

Read the first row. Without the stop sequence, **half of the runs** had the model write its own `Observation:`. The parser caught and dropped every one of them. That is the only reason those runs did not reason from invented numbers. With the stop sequence on, it never happened.

Now read the last row. Accuracy was bad either way: 1 run in 20 was right. That is a limit of this 3B model, not of the format. It usually skipped `lookup` and computed from heights it remembered. So keep this in mind: a stop sequence prevents invented observations, but it cannot make a model use its tools well. (An earlier 10-run batch scored 0 out of 10 each way, so expect your numbers to vary.)

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are eleven tests. They cover the parser's action, final-answer, invented-observation, code-fence and error paths. They also cover the demo run, parse errors becoming observations, invented observations staying out of the history, the stop sequence being sent, unknown actions, and the generated prompt.

## Use It

You will meet text ReAct in several places:

| Where you'll meet text ReAct | Notes |
|------------------------------|-------|
| LangChain `create_react_agent` (classic) | The same `Thought/Action/Action Input/Observation` prompt and an output parser |
| smolagents `CodeAgent` | A variant: the action is a Python code block instead of JSON, run in a sandbox |
| Models without tool calling | Base models and some fine-tunes; the stop sequence is essential |
| Native tool calling (OpenAI, Anthropic, Ollama) | The modern default; the API returns structured calls and ends the turn at the call |

When native tool calling is available, prefer it. But keep this lesson's parser rules in mind anyway. Models still sometimes write a call as plain text (see Lesson 1, Step 5), and Lesson 5 shows how to rescue those calls.

## Ship It

`outputs/skill-react-agent.md` is a skill that builds or reviews a text ReAct agent. It covers the prompt format, the stop sequence, a parser that drops invented observations, and format errors returned as observations.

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
