# Text In, Text Out: The Limit

> A model can ask for a lookup or an action. Your program runs the tool and gives the model evidence for its answer.

**Type:** Learn
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 1 · Lessons 1, 4 and 10
**Time:** ~30 minutes

## Learning Objectives

- Name the four things a model can't do from text alone: exact computation, fresh data, private data, and actions.
- Run one tool round trip by hand: the model requests a tool, your code runs it, the model answers from the result.
- Measure the difference tools make on questions of each kind.
- Spot the worst failure without tools: a confident, made-up answer, including made-up *actions*.

## The Problem

A customer needs a ticket for a broken teapot. The easiest part of the request is writing something that looks like a confirmation. Here’s what llama3.2 returned when asked to open the ticket without access to a ticket system.

```text
The support ticket ID is #TS-001.
```

Where would you look to verify that answer? The ticket system has no new record. The model produced a ticket ID without creating anything.

A similar problem comes up with private order status, today's date and a SHA-256 digest. A plausible answer gives you no evidence that the model looked up a record, read a clock or computed the hash. Give it a function for each job, then carry the result back into the conversation.

## The Concept

### Four limits, four kinds of tool

| Limit | Example question | Tool |
|-------|------------------|------|
| Exact computation | Days between two dates; a SHA-256 hash | `days_between`, `sha256` |
| Fresh data | Today's date | `today` |
| Private data | The status of order A-1001 | `order_status` |
| Actions | Open a support ticket | `create_ticket` |

### One round trip

| Turn | Who | What |
|------|-----|------|
| 1 | You → model | The question, plus tool definitions |
| 1 | Model → you | A tool call: name and arguments, not an answer |
| — | Your code | Runs the tool |
| 2 | You → model | The question, the model's call, and the tool's result |
| 2 | Model → you | The final answer, built from the result |

Trace a ticket through the table. The first model reply names the function and supplies a title. Only after your code runs that function is there an ID the assistant can report. Here you'll make one such round trip. Phase 3 repeats it for tasks that need more steps.

## Build It

```bash
cd code
python3 main.py           # scripted model
python3 main.py --live    # llama3.2
```

### Step 1: The tools

There are five small functions, one or two per limit. `create_ticket` appends to a list, so you can count real side effects.

### Step 2: `answer_with_one_tool`

Send the question and `SCHEMAS` together. If the model answers directly, return its text and an empty list of tool names. Otherwise, keep the assistant message and its `tool_calls` in the history.

For each requested call, `run_tool` looks up the function and reads its arguments as a dictionary or a JSON string. It reports an unknown tool or an exception raised by the function as text. Append each result as a tool message, then ask the model to answer. Malformed argument JSON needs a separate parsing check, which Lesson 3 covers.

### Step 3: Three conditions, measured

Each question runs three ways:

1. No tools at all.
2. One round trip, where the final request sends no tools.
3. One round trip, where the final request still includes the tool definitions.

```text
[action] Open a support ticket titled 'Broken teapot' and tell me its id.   tool used: ['create_ticket']
   no tools                fail  'The support ticket ID is #TS-001.'
   tool, plain final turn  PASS  'The ID of the support ticket is T-101.'
   tool, tools kept        PASS  'The ID of the newly created support ticket is T-102. The title of the ticket is '

no tools 0/6 | one tool, final turn without tools 3/6 | one tool, tools kept on final turn 5/6 | tickets actually created: 2
```

What the numbers say:

1. **Without tools: 0/6.** Two failures were confident inventions (a SHA-256 hash and a ticket id). One explained how you *would* compute the days instead of answering. Three said the model couldn't know.
2. **The model always picked the right tool.** Every question triggered the correct call with correct arguments. Choosing tools was the easy part.
3. **With tools, the final turn decided the result: 3/6 versus 5/6.**

### Step 4: The model disowned its own tool results

With the plain final turn, two answers were remarkable. The model called the tool and received the right result. Then it wrote:

```text
I'm a large language model, I don't have real-time access to the current date and time. My previous response was an error on my part.
```

```text
I don't have real-time access to order tracking information. The status I provided earlier was fictional.
```

It treated the tool's output as something *it* had made up. Phase 1 · Lesson 4 explains why:

- llama3.2's chat template only adds the system line *"When you receive a tool call response, use the output to format an answer to the orginal user question"* when tools are present in the request.
- Our first version sent the final request without tools.
- So the model saw its own JSON tool call and an `ipython` result, with no explanation of what they were.

Sending the tool definitions on the final turn too (`tools_on_final=True`) fixed both answers. It also fixed the SHA-256 answer, giving 5/6. The one remaining failure is a format slip: the right date, written as `11/23/2026` instead of `YYYY-MM-DD`.

The lesson: what the model sees on every turn depends on the template *and* on what you send. Keep the request shape consistent across turns.

### Step 5: Tools really act

Look at the counter after the run. It reports `tickets actually created: 2` because both tool-enabled conditions appended a ticket to the demo's in-memory list. The two confirmations correspond to two separate writes.

Testing tools that change the world has real effects. That is why Lesson 7 covers idempotency, and Lesson 11 covers testing with fakes.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are eight tests:

- exact tool results
- dict and JSON arguments
- errors as strings
- schemas matching tools
- every question passing with one tool and failing without
- the `tools_on_final` flag
- actions really happening twice when run twice

## Use It

| Platform | Name for it |
|----------|-------------|
| OpenAI | Function calling / tools; built-in tools like web search and code interpreter |
| Anthropic | Tool use; server tools like web search and code execution |
| Google Gemini | Function calling; grounding with Google Search |
| MCP (Model Context Protocol) | A standard way to expose tools from separate servers (Phase 7) |

Hosted "built-in" tools are the same idea, run by the provider. The model asks, and something outside the model does the work.

## Ship It

`outputs/skill-tool-gap-finder.md` is a skill that reviews an assistant's questions or transcripts. It:

1. Finds the answers that needed computation, fresh data, private data or an action.
2. Proposes the minimal tool for each.
3. Adds a check that the model's final answer uses the tool's result.

## Exercises

1. **Easy.** Add a `word_count(text)` tool and a question that needs it. Does the model pick it over guessing?
2. **Medium.** Ask "What is today's date and how many days until 2026-12-31?" The answer needs two tools, one after the other. What does one round trip get wrong?
3. **Medium.** Change `create_ticket` to return `{"id": "T-101", "url": "..."}` as JSON. Does the final answer change?
4. **Hard.** Run the live evaluation at temperature 0.7, 5 times. Is "tools kept on the final turn" still better? By how much?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Tool | "Function" | Code the model can ask your program to run, described by a name and a schema |
| Tool call | "Function call" | The model's structured request: which tool, with which arguments |
| Round trip | "Tool use" | Model requests, code runs, model answers from the result |
| Grounded answer | "From the tool" | An answer built from tool output rather than from the model's memory |
| Side effect | "It did something" | A change in the world (a ticket, a payment) caused by running a tool |

## Further Reading

- [OpenAI, Function calling](https://platform.openai.com/docs/guides/function-calling)
- [Anthropic, Tool use overview](https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/overview)
- [Schick et al., *Toolformer: Language Models Can Teach Themselves to Use Tools* (2023)](https://arxiv.org/abs/2302.04761)
- [Ollama, Tool support](https://ollama.com/blog/tool-support)
