# Cost and Step Budgets

> Measure each model request so you can see how an early tool result affects the cost of every later turn.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 3 · Lessons 1 and 3; Phase 0 · Lesson 3
**Time:** ~35 minutes

## Learning Objectives

- Explain why an agent's input tokens grow with every step, and why a run's total cost grows roughly with the square of its length.
- Implement a budget with several limits (steps, input tokens, output tokens, dollars, seconds) that records a per-step cost table.
- Warn the model when a budget is nearly spent, so it can wrap up instead of being cut off.
- Measure real token counts, and cut them by trimming bloated observations.

## The Problem

Two runs can take the same number of steps and have very different costs. One gets a short number from a calculator. The other gets a whole sales report and keeps sending it back to the model.

For a rough estimate, a 4,000-character report might add 1,000 tokens to every later request. The actual count depends on the tokenizer and how the provider formats the conversation.

A step cap bounds the number of requests. To estimate the bill you also need to know how large those requests become.

## The Concept

### Why the total grows quadratically

Suppose each turn adds roughly *k* tokens that remain in the prompt. The growing part of request *n* then contains about *n·k* tokens. Across *N* requests, that part sums to *k·N·(N + 1)/2*, or roughly *k·N²/2*. A fixed prompt contributes a separate linear cost.

Try this with 500 additional tokens per step.

| Steps | Input tokens per step | Cumulative input |
|-------|-----------------------|------------------|
| 1 | 500 | 500 |
| 5 | 2,500 | 7,500 |
| 10 | 5,000 | 27,500 |
| 20 | 10,000 | 105,000 |

Under those assumptions, doubling a long run nearly quadruples its cumulative input. An unusually long early result can make the effect larger than you'd expect from the average turn.

### A budget is several limits

Decide what each limit protects. The dollar budget, for example, answers a different question from the elapsed-time budget.

| Limit | Protects against |
|-------|------------------|
| `max_steps` | Loops (Lesson 3) |
| `max_input_tokens` | History growth, giant observations |
| `max_output_tokens` | Rambling replies |
| `max_usd` | The actual bill (tokens × price) |
| `max_seconds` | Slow tools, slow models, users waiting |

When the loop is about to start another turn, it checks the limits and names the one that stopped it, such as `budget:input_tokens`. Usage arrives after a call, so a single request can take the actual total past a threshold.

### Three levers

Start with the costliest part of your trace and choose a way to reduce it.

1. **Warn early.** At 80% of any limit, tell the model: "finish with what you have; at most one more tool call." A model that knows it is nearly out of budget can wrap up, instead of being cut off in the middle of its work.
2. **Trim observations.** Keep the head and the tail of long tool output, and say how much was cut.
3. **Cache the prefix.** Providers discount repeated prompt prefixes (prompt caching). It does not shrink the tokens, but it cuts their price. Phase 13 covers it.

## Build It

Run the same scripted sales task with the full report and with a shortened observation.

```bash
cd code
python3 main.py
```

The offline demo estimates tokens from character counts divided by four. Read the input column down the table.

```text
full observations: final_answer, 3 steps
  step   input  output   cum input      usd
     1     170      39         170  0.00009
     2    1018      43        1188  0.00031
     3    1082      24        2270  0.00030
  total input 2270, output 106, $0.00070 at example-small rates

observations trimmed to 600 chars: final_answer, 3 steps
  step   input  output   cum input      usd
     1     170      39         170  0.00009
     2     392      43         562  0.00015
     3     457      24        1019  0.00014
  total input 1019, output 106, $0.00039 at example-small rates
```

The report arrives only once, after the first request. It makes each later request larger. Shortening it lowers estimated cumulative input from 2,270 to 1,019 tokens.

### Step 1: Prices are configuration

`PRICES_PER_MILLION` stores separate dollar rates for input and output tokens. Use the `example-*` values to follow the arithmetic. For a real bill, configure the rates for your provider and model.

The local demo has no per-token API fee. You still supply the hardware and wait for each response.

### Step 2: `Budget`

`Budget` has three jobs:

- `charge(usage)` adds one step's `prompt_tokens` and `completion_tokens` (the fields every OpenAI-compatible API returns), computes the cost, and appends a row to the cost table.
- `exceeded()` returns the first limit that is at or over 100%.
- `warning()` returns a notice for the limit closest to running out, once it is past `warn_at`.

### Step 3: The metered loop

Before each model call, the loop does two checks:

1. If any limit is exceeded, stop.
2. Otherwise, if a warning is due and has not been sent yet, append it as a user message.

After each model request, the loop charges the reported usage to the run. That total informs the check before the next request.

Tool results pass through `trim_observation(text, max_chars)`. It keeps three quarters of the budget from the head and one quarter from the tail, with a `[... N characters trimmed ...]` marker in between.

Here the needed sales figure is near the top of the report. A different report layout could place it in the removed middle. Exercise 2 asks you to test that case.

### Step 4: Measure real token counts

`--measure` replays the transcript against a real endpoint. It reads `usage.prompt_tokens` so you can compare the provider's count with the offline estimate.

```bash
python3 main.py --measure       # llama3.2 via Ollama
```

```text
full observations: real prompt tokens per step from llama3.2 (estimate in brackets)
  step 1:    222 (170)
  step 2:   1240 (1018)
  step 3:   1275 (1082)
  total: 2737 (2270)

trimmed to 600 chars: real prompt tokens per step from llama3.2 (estimate in brackets)
  step 1:    222 (170)
  step 2:    337 (392)
  step 3:    372 (457)
  total: 931 (1019)
```

In the recorded run, trimming cut total prompt tokens from 2,737 to 931, a 66% reduction.

Look at the bracketed estimates for each request. Dividing by four both undercounted and overcounted, with differences of 17–30%. The full report contains numbers and short lines that tokenize densely. Use the rough count to plan, and log the endpoint's usage when it's available.

### Step 5: A surprise in the real numbers

Running the agent live (`--live`) gave this:

```text
  step   input  output   cum input
     1     222      30         222
     2     142      45         364
```

Step 2 includes another message, yet the reported input shrank. Inspect the actual formatted prompt using `ollama show llama3.2 --template`. The server can change what it includes between requests.

```text
{{- if and $.Tools $last }}
Given the following functions, please respond with a JSON for a function call ...
{{ range $.Tools }}{{- . }}{{ end }}
```

In the template used for this run, the tool definitions appeared next to the last user message. A prompt ending in a tool result lost those definitions and their tokens.

This offers an explanation for the missing second call in Lessons 5 and 12. Compare the rendered requests when diagnosing a similar trace on your own server.

That change in the token count gives you two things to investigate.

1. Token counts depend on the chat template, not just on your messages. Measure them instead of assuming.
2. A template can silently change what the model sees in the middle of a run.

The live run also shows a familiar failure. Step 1 called `calculator` with the expression `total_revenue + (Q2_revenue ...)`, using variable names it never looked up. After the error, it asked the user for the numbers.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are eleven tests. They cover:

- cost arithmetic
- history growth across steps
- trimming (savings, and keeping the key fact)
- each budget limit (tokens, dollars, and seconds with a fake clock)
- the single 80% warning
- missing `usage`
- calculator safety

## Use It

| Tool | Budget feature |
|------|----------------|
| OpenAI Agents SDK | `max_turns`; usage on each response |
| LangGraph | `recursion_limit`; token tracking via callbacks or LangSmith |
| LiteLLM | `max_budget` per key or user, built-in model price table, `completion_cost()` |
| Langfuse / LangSmith / Phoenix | Cost per trace and per span, from token usage and price tables |
| Anthropic / OpenAI prompt caching | Discounted repeated prefixes; check `usage` for cached-token fields |

## Ship It

Apply `outputs/skill-agent-budget.md` to meter each turn, print the cost breakdown, and test limits and warnings with a fake clock. Check that observation trimming preserves the evidence the task needs.

## Exercises

1. **Easy.** Add a `max_tool_calls` limit to `Budget`. Which stop reason should it produce?
2. **Medium.** Move the report's key fact to the middle of the document. Run with trimming. What does the model answer now? Design a trimming strategy that keeps lines matching the task's keywords.
3. **Medium.** Instead of trimming at tool-call time, keep full observations in the history but replace observations older than 2 steps with a one-line summary. Compare totals with `--measure`.
4. **Hard.** Plot cumulative input tokens against step number for a 15-step scripted run, and fit `a·n²`. How close is the quadratic model?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Input tokens | "Prompt size" | Everything sent on one call: system, history, tool results, tool definitions |
| Context growth | "The history gets long" | Each step adds to what every later step must re-send |
| Budget | "Limits" | Caps on steps, tokens, dollars and time; the first one hit stops the run |
| Observation trimming | "Truncation" | Shortening tool output before it enters the history, with a marker |
| Chat template | "Prompt format" | The model's recipe for turning messages and tools into one token sequence |

## Further Reading

- [OpenAI, Prompt caching](https://platform.openai.com/docs/guides/prompt-caching)
- [Anthropic, Prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
- [Ollama, Modelfile `TEMPLATE` reference](https://github.com/ollama/ollama/blob/main/docs/modelfile.md#template)
- [LiteLLM, Budgets and spend tracking](https://docs.litellm.ai/docs/proxy/users)
