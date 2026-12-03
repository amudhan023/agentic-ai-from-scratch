# Reasoning Models in the Loop

> Compare the cost of giving every step more reasoning time with using it only for a difficult step or a failed check.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 6 · Lessons 1, 2 and 7; Phase 1 · Lessons 8 and 9
**Time:** ~45 minutes

## Learning Objectives

- Explain what a reasoning model changes: hidden reasoning tokens that are billed, much higher latency, and better results on hard multi-step problems.
- Model the cost, latency and success of an agent run under four routing policies, with assumptions stated explicitly.
- Explain why per-step success compounds over a run, and why escalation with a checker can beat using the strongest model everywhere.
- Measure a real fast model and a real reasoning model on checkable tasks before deciding.

## The Problem

Suppose an agent spends most of its turn formatting tool calls, then has to resolve two conflicting sources. Would the same model and reasoning budget suit both jobs? Examples of models with reasoning modes include OpenAI's o-series and GPT-5, Claude with extended thinking, DeepSeek-R1 and Qwen3 in thinking mode.

Compare two properties for your own workload.

- Additional reasoning may improve accuracy on difficult steps such as planning or verification.
- Generating reasoning tokens takes time. Check how your provider counts them in usage and billing, including tokens the user doesn't see.

Separate routine actions, such as formatting a reply, from decisions that require several pieces of evidence. The mix of steps determines how much of a run can benefit from extra reasoning.

- A reasoning model for everything multiplies cost and latency on the easy steps.
- A fast model used throughout may struggle on a small number of difficult steps.

## The Concept

### What changes with a reasoning model

| | Fast model | Reasoning model |
|---|------------|-----------------|
| Output tokens per step | The answer | Hidden reasoning + the answer; often thousands |
| Latency | Seconds | Tens of seconds or more |
| Hard multi-step problems | Often wrong | Much better |
| Control | Prompt, temperature | Plus a reasoning budget (`reasoning_effort`, `budget_tokens`, a thinking toggle) |
| Tool use | Normal | Supported; some APIs require reasoning blocks to be passed back between tool calls |

The last row matters in agent loops:

- Anthropic's API requires the thinking blocks of the latest assistant turn to be sent back unchanged when you continue after a tool call.
- OpenAI's Responses API can carry reasoning items between turns.

Follow your provider's documentation. Don't edit or invent reasoning content.

### Compounding

For this calculation, every step must succeed and the outcomes are independent. At 98% success per easy step, the probability of getting all sixteen right is 0.98¹⁶ ≈ 72%, before any hard steps.

Small improvements to frequent steps can make a noticeable difference to whole-run success. A checker that catches a bad step and triggers another attempt changes that calculation.

### Four policies

| Policy | Easy steps | Hard steps |
|--------|------------|------------|
| **All fast** | Fast | Fast |
| **All reasoning** | Reasoning | Reasoning |
| **By role** | Fast | Reasoning for planner and verifier roles only |
| **Escalate** | Fast; reasoning if a checker rejects the output | Same |

Escalation depends on a checker (Lesson 7). A wrong output that passes the check stays in the run without getting the stronger model's attention.

## Build It

```bash
cd code
python3 main.py
```

```text
one run: 19 steps (3 hard).  ASSUMED profiles: fast succeeds {'easy': 0.97, 'hard': 0.55}, reasoning succeeds {'easy': 0.98, 'hard': 0.9},
checker catches 80% of bad outputs

policy          cost per run  seconds per run  run succeeds
all fast             $0.0066             22.0         10.2%
all reasoning        $0.2640            171.0         52.8%
by role              $0.0854             68.0         27.4%
escalate             $0.0533             51.3         60.2%
```

Look at the profiles at the top of `main.py` before reading the results. Their prices, timings and success rates are inputs to a worked example.

- prices per 1,000 output tokens
- tokens and seconds per step
- success rates
- the checker's catch rate

Substitute measurements from your own workload to compare policies for a real deployment. The example numbers don't benchmark any provider.

Under these assumptions:

- **All fast** is cheap and fast, and almost never finishes: three hard steps at 55% each.
- **All reasoning** costs 40 times more and takes almost 3 minutes per run. It still succeeds only about half the time, because 16 easy steps at 98% compound.
- **By role** improves the planner and verifier steps. It leaves the "conflict" step on the fast model, and routing is only as good as the role labels.
- **Escalate** is the best of the four, at a fifth of the all-reasoning cost. Every step gets a fast attempt, and the 80% of bad outputs the checker catches get a reasoning-model retry. The gain on easy steps comes from checking and retrying, not from the reasoning model itself.

### Step 1: `Profile`

It holds the assumptions for one model:

- price per 1,000 output tokens (reasoning tokens included)
- output tokens per step
- seconds per step
- success per step, by difficulty

Two instances, `FAST` and `REASONING`, hold the numbers.

### Step 2: `policy()`

It returns expected dollars, seconds and success for one step. Escalation's formulas are:

- cost = fast + (probability caught) × reasoning
- success = fast success + (probability caught) × reasoning success

A test sets the catch rate to 0 and checks that escalation collapses to "all fast".

### Step 3: `evaluate()`

`evaluate()` adds expected cost and latency across the 19 sequential steps and multiplies their success probabilities. Running it twice gives the same values because it calculates expectations directly.

### Step 4: Measure two real models

```bash
export AGENT_BASE_URL=http://localhost:11434/v1
export AGENT_MODEL=llama3.2               # fast
export AGENT_REASONING_MODEL=qwen3        # a model that reasons before answering
python3 main.py --live
```

There are four small tasks with exact checkers:

- multiplication
- time arithmetic
- an ordering puzzle
- counting letters

Both models run them. The script reports correct answers, total seconds and completion tokens, taken from the API's `usage` field. That field includes reasoning tokens where the server reports them.

Then:

1. Use those numbers to replace the assumed profiles.
2. Rerun the offline table.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are six tests:

- step cost
- the escalation formulas
- routing by role
- the table
- escalation depending on the checker
- the live tasks' checkers

## Use It

| Provider / model | Reasoning control |
|------------------|-------------------|
| OpenAI reasoning models | `reasoning_effort` (or `reasoning.effort` in the Responses API); reasoning tokens reported in usage |
| Anthropic Claude | Extended thinking with `budget_tokens`; thinking blocks returned and passed back during tool use |
| Google Gemini | Thinking budget / thinking level settings |
| Open models (DeepSeek-R1, Qwen3) | Reasoning in `<think>` tags or a separate field; often a toggle to disable thinking |
| Routers (OpenRouter, LiteLLM) | Route by model per step; unify usage reporting |

## Ship It

`outputs/skill-reasoning-routing.md` is a skill that decides where a reasoning model belongs in an agent. It covers:

- labelling step roles and difficulty
- measuring both models on checkable steps
- modelling cost, latency and success per policy, with stated assumptions
- preferring escalation behind a checker
- setting reasoning budgets
- handling reasoning content per the provider's rules

## Exercises

1. **Easy.** Set `CHECKER_CATCHES = 1.0`. How close does escalation get to 100%? What would it take for "all reasoning" to beat it?
2. **Medium.** Add a "medium" difficulty and five medium steps. Which policy wins now?
3. **Medium.** Add a latency budget: a run must finish within 60 seconds. Which policies are allowed? Which would you pick?
4. **Hard.** Run `--live` with three settings of your reasoning model's budget (low, medium and high effort, or thinking on and off). Fit a `Profile` for each from the measurements. Then find the cheapest setting that keeps run success above 50% in the offline table.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Reasoning model | "Thinking model" | A model trained to produce a long internal chain of thought before its answer |
| Reasoning tokens | "Hidden thinking" | Output tokens spent on internal reasoning; billed, often not shown |
| Reasoning budget | "Effort" | A setting that limits how much a reasoning model thinks per call |
| Model routing | "Model cascade" | Choosing a model per step by role, difficulty or a failed check |
| Compounding | "Every step must work" | Run success is the product of per-step success rates |

## Further Reading

- [OpenAI, Reasoning models guide](https://platform.openai.com/docs/guides/reasoning)
- [Anthropic, Extended thinking](https://docs.anthropic.com/en/docs/build-with-claude/extended-thinking)
- [DeepSeek-AI, DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning (2025)](https://arxiv.org/abs/2501.12948)
- [Chen et al., FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance (2023)](https://arxiv.org/abs/2305.05176)
- [Snell et al., Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters (2024)](https://arxiv.org/abs/2408.03314)
