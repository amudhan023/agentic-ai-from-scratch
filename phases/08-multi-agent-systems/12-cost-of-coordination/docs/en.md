# The Cost of Coordination

> Compare the cost, wait time and success rate of agent designs on the same task before adding another worker or supervisor.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 8 · Lessons 1, 2, 4 and 6; Phase 1 · Lesson 8; Phase 3 · Lesson 11
**Time:** ~35 minutes

## Learning Objectives

- Account for every call: work vs coordination input, output, cached tokens, and critical-path latency.
- Compare a single agent, orchestrator–worker, a two-level hierarchy and debate on the same task.
- See how prompt caching changes which pattern is cheapest.
- Compute the break-even task value: how valuable a task must be before the extra cost is worth it.

## The Problem

Would you pay more for a better vendor comparison? You need two numbers to decide how much more is reasonable. Measure the cost of each design and the extra chance that it finishes successfully.

Anthropic reported about four times a chat's token use for agents and about 15 times for multi-agent systems, along with better results on broad research questions. Those findings motivate the comparison. Here you'll calculate costs and see where your own success measurements go.

## The Concept

Build the estimate one call at a time. Use these formulas to distinguish the bill from the time the user waits.

```text
cost    = (input − cached) × price_in  +  cached × price_cached  +  output × price_out
latency = for each stage, the slowest call in it; stages run one after another
input   = work (request, tool results, findings)
        + coordination (system prompts, plans, handoffs, other agents' outputs)
```

Coordination tokens come from four places:

| Source | Example |
|--------|---------|
| Instructions re-read | Every worker call carries the system prompt again |
| Plans passed down | The lead's plan is copied into each worker's prompt |
| Results passed up | Each worker's summary goes back into the lead's context |
| Agents reading each other | Debate: every agent reads every other agent's answer |

Let p₁ be the single agent's success rate and p₂ the team's. For a task worth V, multiply the improvement in success probability by V. Compare that expected gain with the extra cost Δ.

```text
V × (p₂ − p₁) > Δ        that is:        V > Δ / (p₂ − p₁)
```

## Build It

```bash
cd code
python3 main.py
python3 main.py --prices 1.0 5.0 0.1    # your $/1M input, output, cached input
```

Look at the assumptions near the top of `main.py` before reading the totals. The prices, latencies and success rates are inputs you can vary. They don't come from measurements of a provider.

### Step 1: model each pattern as a list of calls

For each call, record input and output tokens, how much input can be cached, and which input pays for coordination. The stage number tells you which calls can run together. Here's how that looks for the orchestrator and its workers.

```python
def orchestrator_worker():
    r = Run("orchestrator + 3 workers")
    plan = ...
    r.add("lead", TASK, SYSTEM, plan, 0, cached_in=SYSTEM)
    for v in range(3):
        seen = 0
        for step in range(STEPS_PER_VENDOR):
            r.add("worker", seen, SYSTEM + plan // 3, NOTE, 1 + step,
                  cached_in=SYSTEM + seen)
            seen += NOTE + RESULT
        r.add("worker", seen, SYSTEM + plan // 3, SUMMARY,
              1 + STEPS_PER_VENDOR, cached_in=SYSTEM + seen)
    r.add("lead", TASK + 3 * SUMMARY, SYSTEM + plan, ANSWER,
          2 + STEPS_PER_VENDOR, cached_in=SYSTEM)
    return r
```

The three vendor workers share stage numbers because they can run together. You still pay for each worker, but that stage takes only as long as its slowest worker in this model.

### Step 2: the bill

The comparison covers three vendors. Per million tokens, the example charges $3.0 for ordinary input, $15.0 for output and $0.3 for cached input.

| Pattern | Calls | Tokens in | Out | Overhead | Cost | Cost with caching | Latency |
|---------|-------|-----------|-----|----------|------|-------------------|---------|
| single agent (ReAct) | 7 | 42,000 | 2,200 | 10% | $0.1590 | $0.0484 | 51.0s |
| orchestrator + 3 workers | 11 | 25,050 | 3,700 | 31% | $0.1306 | $0.0703 | 43.0s |
| top + 3 leads + 3 workers each | 17 | 28,830 | 4,600 | 42% | $0.1555 | $0.1280 | 41.0s |
| 3 agents x 3 debate rounds | 10 | 37,500 | 6,650 | 72% | $0.2122 | $0.1961 | 53.0s |

*Overhead is the share of input tokens that are system prompts, plans, handoffs or other agents' text.*

Four things to read from the table:

1. **Without caching, the single agent is not the cheapest.** It re-reads every search result on every step (Lesson 1). The orchestrator wins at $0.1306.
2. **With caching, the single agent is cheapest.** Its long, growing prefix is exactly what caching discounts. It costs about two thirds of the orchestrator.
3. **Latency improves less than you'd hope.** Parallel workers cut 8 seconds from 51. The hierarchy saves 2 more seconds for 6 more calls.
4. **Debate is mostly overhead.** 72% of its input is other agents' text. It is the slowest and the most expensive.

### Step 3: the break-even value

Assumed success rates: single agent 70%, orchestrator 85%, two-level 86%, debate 74%.

```text
orchestrator + 3 workers vs single agent:        pays off for tasks worth more than $0.146 each
top + 3 leads + 3 workers each vs single agent:  more than $0.497 each
3 agents x 3 debate rounds vs single agent:      more than $3.690 each
```

What this says:

- The orchestrator pays off almost immediately: any task worth about 15 cents.
- The hierarchy's extra point of success costs 3x as much per point as the orchestrator's.
- Debate needs a task worth several dollars before it breaks even.
- **The success rates are the most important assumption here.** Measure them (Phase 11).

### Step 4: where the coordination goes

```text
lead     2 calls:  1,500 work tokens,  1,500 coordination tokens
worker   9 calls: 15,750 work tokens,  6,300 coordination tokens
```

Look for repeated text first. Each of nine worker calls includes the same 600-token system prompt. Trimming it removes tokens every time. Caching it lowers the price of repeated input if your provider supports it.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

You have six levers. Try them in this order:

| Lever | What it does |
|-------|--------------|
| Prompt caching | Discounts the repeated prefix. It helps the single agent most |
| Shorter shared instructions | Cuts the cost paid on every call of every agent |
| Fixed-size summaries between agents | Stops handoffs from growing with the work |
| Cheaper models for workers | The lead often needs the stronger model; workers often don't |
| Budgets per request | A hard cap on total spend (Lesson 11) |
| Routing | Send easy tasks to the cheap path (Phase 6 · Lesson 10) |

## Ship It

`outputs/skill-coordination-cost-model.md` is a skill for costing a multi-agent design before you build it. It covers:

- modelling each pattern as a list of calls
- splitting work tokens from coordination tokens
- applying real prices and caching
- computing critical-path latency
- plugging in measured success rates
- reporting break-even values and the cheapest optimisations

## Exercises

1. **Easy.** Run with `--prices 0.25 1.25 0.025` (a small model). Do the break-even values move in proportion?
2. **Medium.** Put the workers on a model at a fifth of the lead's price. Which pattern benefits most?
3. **Medium.** Add a "single agent with summarised results" pattern, where a 300-token summary replaces each raw result. Compare cost, overhead and latency.
4. **Hard.** Replace the assumed numbers with measurements over 20 real tasks, using Lesson 2's orchestrator and a single ReAct agent.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Coordination overhead | "Agent tax" | Tokens spent on instructions, plans, handoffs and reading other agents, not on the task itself |
| Critical path | "Wall-clock time" | The chain of slowest calls, stage by stage, that sets the finish time |
| Prompt caching | "Prefix cache" | A discounted price for input the provider has already seen |
| Break-even value | "When it's worth it" | The task value above which the extra cost is repaid by the extra success |
| Cost per success | "Real cost" | Total cost divided by the share of runs that succeed |

## Further Reading

- [Anthropic, How we built our multi-agent research system (2025)](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Anthropic, Prompt caching](https://docs.claude.com/en/docs/build-with-claude/prompt-caching)
- [OpenAI, Prompt caching](https://platform.openai.com/docs/guides/prompt-caching)
- [Kapoor et al., AI Agents That Matter (2024)](https://arxiv.org/abs/2407.01502)
