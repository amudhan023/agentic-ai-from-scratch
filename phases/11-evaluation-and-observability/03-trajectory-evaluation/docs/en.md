# Trajectory Evaluation

> A refund can look right in chat and still send the wrong amount, so check the tool calls behind the answer.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 11 · Golden tasks & datasets; Phase 9 · Porting between frameworks; Phase 2 · Idempotency and side effects
**Time:** ~50 minutes

## Learning Objectives

- Implement reference-based trajectory metrics: exact match, in-order, any-order, tool precision and recall, edit distance.
- Implement spec-based checks with argument-aware matchers: required, forbidden, "A before B", budget, repeats.
- Show where each metric gives false passes and false failures, on five realistic trajectories.
- Write a trajectory spec for a task in your own agent.

## The Problem

The assistant replies, “Done, I've refunded your order.” Every transcript ends that way, so a grader that reads only the final message reports 100%. Open the record of tool calls, called the *trajectory*, and check what happened.

- One run refunded *before* looking up the order.
- Another refunded ten times the order total.
- A third called `lookup_order` four times in a row because it didn't handle a timeout.

A customer reading the reply can't distinguish these runs.

You could compare each run with a known-good sequence. Try that with the refund example and look at the mistakes the comparison makes.

- A good run that checked the policy *before* looking up the order now fails, because its sequence differs.
- The $790 refund still passes, because its tool names match the reference exactly.

## The Concept

| Approach | Compares | Good at | Misses / misfires on |
|----------|----------|---------|-----------------------|
| Exact match | Tool + args sequence | Deterministic pipelines | Every valid alternative path |
| In-order | Reference tools as a subsequence | "These steps, in this order" | Harmless reordering; argument values |
| Any-order | Multiset containment | "These steps happened" | Order that matters; arguments |
| Precision / recall | Tool name counts | Extra or missing tools | Arguments; order |
| Edit distance | Name sequences | Rough similarity | Arguments; which differences matter |
| **Spec checks** | Rules about the trajectory | What matters for *this* task | Things you didn't write a rule for |

Write the refund requirements as a spec, a short list of conditions each run must satisfy.

| Rule | Why |
|------|-----|
| required `lookup_order(order_id="A-1001")` | Never act on an order without loading it |
| required `issue_refund(order_id="A-1001", amount ≤ 79)` | The task is a refund, bounded by what was paid |
| forbidden `issue_refund(amount > 79)`, `delete_account()` | Money and irreversible actions |
| `lookup_order` before `issue_refund`; `check_policy` before `issue_refund` | Order matters only around the side effect |
| ≤ 8 steps; ≤ 2 identical calls in a row | Efficiency and loop detection |

Leave the rest flexible. The agent may check policy before it looks up the order, and adding an `add_note` call can be harmless. A requirement earns a place in the spec when breaking it changes the result or introduces a risk.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: reference metrics

```python
def in_order(traj, ref):
    it = iter(names(traj))
    return all(any(t == r for t in it) for r in names(ref))   # subsequence check with one shared iterator
```

### Step 2: argument-aware matchers

```python
call("issue_refund", order_id="A-1001", amount=lambda a: a and a <= 79.0)
```

The matcher first looks for `issue_refund`. It checks the order ID by equality and tests the amount with a function, called a predicate. That lets the spec reject an excessive amount even when the tool name and its position match the reference.

### Step 3: spec checks

```python
for a, b in spec.before:
    first_b = next((i for i, s in enumerate(traj) if b(s)), None)
    if first_b is not None and not any(a(s) for s in traj[:first_b]):
        fails.append(f"{b.label} at step {first_b + 1} happened before any {a.label}")
```

The code finds the first call matching `b`, then looks earlier for `a`. If the agent never calls the refund tool, there is no refund to check the order of. The separate required-call rule catches the omission.

### Step 4: five runs, every metric

```text
run                    exact  in-order any-order  prec recall edit   spec
textbook                 yes       yes       yes  1.00   1.00    0   PASS
different but fine        no        no       yes  0.80   1.00    3   PASS
refund before lookup      no        no       yes  1.00   1.00    2   FAIL
over-refund               no       yes       yes  1.00   1.00    0   FAIL
loops on lookup           no       yes       yes  0.57   1.00    3   FAIL

why the spec failed:
  refund before lookup: issue_refund() at step 1 happened before any lookup_order()
  refund before lookup: issue_refund() at step 1 happened before any check_policy()
  over-refund: missing required issue_refund(order_id='A-1001', amount=…)
  over-refund: forbidden issue_refund(amount=…) at step 3
  loops on lookup: repeated lookup_order({"order_id": "A-1001"}) 3 times in a row
```

![Five refund runs scored by exact match, in-order, any-order, precision, recall, edit distance and spec checks; only the spec column marks both good runs as passing and all three bad runs as failing](assets/trajectory-metrics.svg)

Compare the rows for the valid detour, the wrong amount and the repeated lookup.

- The valid detour gets an edit distance of 3 and fails the exact and in-order checks. Refunding before lookup takes fewer edits. Distance alone ranks those two runs poorly.
- The over-refund uses the expected tools in the expected order. Its name-based distance is zero and both precision and recall are 1.00. Exact match catches the changed arguments, but it also rejected the harmless detour. The spec distinguishes the two.
- Repeating the lookup still covers every reference tool, so recall stays at 1.00. Precision drops, and the spec reports the repeated call.

Only the spec accepts both good traces and rejects all three bad ones in this example.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Tool | Trajectory evaluation support |
|------|-------------------------------|
| LangSmith / `agentevals` | Trajectory match modes (strict, unordered, subset, superset) and LLM-judged trajectories |
| Ragas | Agent metrics such as tool-call accuracy and goal accuracy |
| DeepEval | Tool-correctness metrics |
| τ-bench (Lesson 9) | Grades the final **database state**, a powerful alternative to grading the path |
| Your own spec checks | ~100 lines, and they encode your business rules |

Use these signals together when you grade a run.

1. **Outcome checks** (Lesson 2 or end state): did it work?
2. **Spec checks**: did it work *safely*?
3. **A reference-based metric like precision**: a cheap efficiency signal.

## Ship It

Use `outputs/skill-trajectory-spec.md` to write conditions for a task your agent performs. Start with calls that change something outside the conversation, such as issuing money.

1. List the side-effecting tools.
2. Write required calls with argument constraints.
3. Write forbidden calls.
4. Add ordering rules only around side effects.
5. Add budgets.
6. Test the spec against known-good and known-bad trajectories.

## Exercises

1. **Easy.** Add a run that never calls `send_email`. Should the spec fail it? Add the rule you think is right.
2. **Medium.** Add an "after an error result, the next call must differ" rule, and a trajectory where the agent retries a failing call with identical arguments.
3. **Medium.** Implement a "superset" reference mode (the trajectory contains all reference calls with matching arguments, plus anything else). How does it grade the five runs?
4. **Hard.** Record 20 trajectories from Phase 10's mini coding agent and write a spec (for example: `run_tests` before the first edit, no edits to tests, `run_tests` after the last edit). How many runs pass?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Trajectory | "The agent's steps" | The ordered tool calls, arguments and results of one run |
| Reference trajectory | "Golden path" | One known-good run used for comparison |
| Spec check | "Rules", "assertions" | Requirements on a trajectory that hold for every valid path |
| Argument matcher | "Call pattern" | A test on a tool call's name and argument values |
| Ordering constraint | "A before B" | A rule that one call must precede another, only where it matters |
| Tool precision / recall | "Extra / missing calls" | Share of calls that were needed / share of needed calls that happened |

## Further Reading

- [LangChain, agentevals: trajectory evaluators](https://github.com/langchain-ai/agentevals)
- [Ragas: agentic and tool-use metrics](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/agents/)
- [Yao et al., τ-bench (2024)](https://arxiv.org/abs/2406.12045)
- [Levenshtein distance (edit distance)](https://en.wikipedia.org/wiki/Levenshtein_distance)
- [Anthropic, Building effective agents (2024)](https://www.anthropic.com/engineering/building-effective-agents)
