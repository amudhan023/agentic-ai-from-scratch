# Tree of Thoughts Search

> Keep several possible next moves when a promising first move can still lead to a dead end.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 6 · Lessons 1 and 3
**Time:** ~60 minutes

## Learning Objectives

- Frame a problem as search over "thoughts": states, a proposer of next steps, an evaluator of states, and a goal test.
- Implement greedy search, beam search and depth-first search with pruning and backtracking.
- Count evaluator calls as the cost, and compare success against cost across strategies.
- Explain why a weak evaluator makes greedy search fail and backtracking succeed, and when this kind of search is worth its price.

## The Problem

Try making 24 from 4, 9, 10 and 13 with addition, subtraction, multiplication and division. You may need to undo a move that looked promising a moment ago.

A model that writes a single solution follows one sequence of steps. If your program keeps only that sequence, it has no alternative state to return to when the calculation stalls.

Tree of Thoughts (Yao et al., 2023) lets the program keep and compare several partial solutions.

1. The model proposes a few candidate steps.
2. The model (or code) rates the states they lead to.
3. A search algorithm decides what to explore next.

On the Game of 24, the paper reported GPT-4 going from 4% with chain-of-thought to 74% with ToT. The price was many more model calls per puzzle.

Here code generates every legal move and a simple scoring rule ranks the resulting states. With the moves and scores held constant, you can compare the work each search strategy does.

## The Concept

### Four pieces

| Piece | Here | In ToT with a model |
|-------|------|---------------------|
| **State** | Numbers left, each with the expression that made it | The partial solution so far |
| **Proposer** | Every legal "combine two numbers" step | The model proposes k next steps |
| **Evaluator** | A heuristic value in [0, 1] | The model rates states "sure / likely / impossible" |
| **Goal test** | One number left, equal to 24 | Same |

### Three strategies

| Strategy | Keeps | Backtracks | Cost |
|----------|-------|------------|------|
| **Greedy** (beam width 1) | The single best state per level | No | Lowest |
| **Beam search** (width b) | The b best states per level | No, but has b chances | Grows with b |
| **DFS** with pruning | One path, best child first | Yes: a dead end returns to the last choice | Depends on how good the evaluator's ranking is |

### The evaluator decides everything

Watch what happens when the evaluator gives its highest score to a dead end.

- **Greedy** follows it blindly. If the top-rated first step is a dead end, it's over.
- **Beam search** hedges with width.
- **DFS** uses the evaluator only to *order* the children and to prune hopeless ones. When the ordering is bad, it backtracks.

Greedy search has already thrown away the alternatives. A wider beam may still contain one, while depth-first search can revisit a branch point if another child survived pruning.

## Build It

```bash
cd code
python3 main.py
```

```text
all 10 puzzles are solvable: True

strategy     solved  evaluator calls  calls per puzzle
greedy          0/10              618                62
beam 5          3/10             1737               174
beam 20         9/10             5985               598
dfs            10/10             2667               267

some solutions found by dfs:
  (1, 5, 5, 5) -> 5*(5-(1/5)) = 24
  (3, 3, 8, 8) -> 8/(3-(8/3)) = 24
  (1, 4, 5, 6) -> 6/((5/4)-1) = 24
```

![Greedy, beam search and DFS on the same tree with a misleading evaluator, and the results on the 10 puzzles: greedy 0, beam 5 3, beam 20 9, DFS 10](assets/search-strategies.svg)

An exhaustive search confirms that all ten puzzles have solutions. The evaluator favors first moves that leave two numbers whose product is close to 24. That's an inexpensive clue, but several puzzles need a different move.

What the numbers show:

- **Greedy: 0/10.** It follows the heuristic's first choice on every puzzle. Here that first choice is never right.
- **Beam 5: 3/10. Beam 20: 9/10.** Width makes up for a weak evaluator, but it costs a lot. Beam 20 needs nearly 600 evaluator calls per puzzle.
- **DFS: 10/10 at 267 calls per puzzle.** It uses the same evaluator. But it only uses it to decide what to try first and what to prune. When a path dies, it backs up. That is less than half of beam 20's cost, and it solved more.
- **The three solutions shown are the classic hard ones.** They need fractions (`5 × (5 − 1/5)`). A left-to-right "looks close to 24" approach never reaches them.

In the offline run, 267 evaluations are 267 calls to a local scoring function. Replacing every evaluation with a model request would change the cost considerably.

When choosing a search budget, compare the extra puzzles solved with the extra evaluations they took. A better evaluator may save more work than increasing the width.

### Step 1: States and `propose()`

Store each remaining number with the expression that produced it as a `(Fraction, expression)` pair. `propose()` combines two numbers at a time, skipping duplicate orders for symmetric operations such as addition.

Fractions keep `8/3` exact. With floats, `8 / (3 − 8/3)` comes out as 23.99999999999999.

### Step 2: `heuristic()`

- **Two numbers left:** it looks one step ahead exactly. It returns 1.0 if 24 is reachable, else 0.0. This is like the paper's "sure / impossible".
- **Three or four numbers left:** it scores how close the best pairwise product gets to 24.

The rule is easy to compute. Compare its early rankings with the moves on a successful path to see where it misleads the search.

### Step 3: `beam()` and `dfs()`

- `beam()` expands every state in the frontier, scores all children, and keeps the top `width`.
- `dfs()` scores the children of a state and tries them best-first. It skips any below the pruning threshold, and returns the first solution it finds.
- `Counter` wraps the evaluator and counts calls. That is how the cost column is produced.

### Step 4: A model as the evaluator

```bash
export AGENT_BASE_URL=http://localhost:11434/v1
export AGENT_MODEL=llama3.2
python3 main.py --live
```

`model_value()` asks the model whether three numbers can make 24. It maps "sure / likely / impossible" to 1.0 / 0.5 / 0. Two-number states still use the exact check.

It is slow: hundreds of calls per strategy. Compare the solved column with the offline heuristic:

1. Is a model a better evaluator than "close to 24"?
2. Does DFS still win if the model rates good states "impossible" and prunes them?

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are seven tests:

- proposals reduce the state by one number
- exact fractions, and no division by zero
- the goal test
- the exact two-number evaluation
- all puzzles being solvable
- the scoreboard
- a found solution evaluating to exactly 24

## Use It

| Tool | Search over reasoning |
|------|-----------------------|
| Tree of Thoughts (Yao et al.) | BFS/beam and DFS over model-proposed, model-evaluated thoughts |
| Graph of Thoughts | Thoughts can merge and be refined, not just branch |
| LATS | Monte Carlo tree search over agent actions, with reflection |
| Reasoning models | Much of this search now happens inside the model's hidden reasoning (Lesson 9) |

## Ship It

`outputs/skill-thought-search.md` is a skill that decides whether a task needs search, then sets it up. It covers:

- the state, proposer, evaluator and goal test
- strategy choice
- a call budget
- a measurement of success against evaluator calls

## Exercises

1. **Easy.** Change the DFS pruning threshold to 0 and to 0.2. How do the solved count and the calls change?
2. **Medium.** Make the proposer return only the 4 children with the highest heuristic, like a model proposing a few ideas. Which strategies lose puzzles?
3. **Medium.** Write a better heuristic for three-number states. Try this: can any pair combine to a number that, with the third, makes 24 in one step? Re-run all strategies.
4. **Hard.** Implement best-first search with a priority queue over all open states, capped at 100 evaluator calls per puzzle. Compare it with DFS at the same budget.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Tree of Thoughts | "ToT" | Explicit search over intermediate reasoning steps, with proposal and evaluation |
| Thought | "A step" | One intermediate step that moves from one partial solution to the next |
| Beam search | "Keep the top k" | At each depth, keep only the k best-scoring states |
| Backtracking | "Undo and try another" | Returning to the last choice point when a path fails |
| Evaluator | "Value function" | Whatever scores how promising a state is; its quality decides which strategy works |

## Further Reading

- [Yao et al., Tree of Thoughts: Deliberate Problem Solving with Large Language Models (2023)](https://arxiv.org/abs/2305.10601)
- [Long, Large Language Model Guided Tree-of-Thought (2023)](https://arxiv.org/abs/2305.08291)
- [Besta et al., Graph of Thoughts (2023)](https://arxiv.org/abs/2308.09687)
- [Zhou et al., Language Agent Tree Search (LATS, 2023)](https://arxiv.org/abs/2310.04406)
