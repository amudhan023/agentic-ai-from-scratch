# Choosing (or Skipping) a Framework

> Score frameworks against the work your agent actually needs, including the effort of maintaining the dependency or moving away later.

**Type:** Learn
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 9 · Lessons 1–8
**Time:** ~35 minutes

## Learning Objectives

- Turn "which framework?" into a list of concrete needs and a scored comparison, including "no framework".
- Explain why the scores are opinions, and how to replace them with your team's.
- Audit a codebase for framework lock-in by parsing its imports.
- Structure an app so the framework lives in one module and business logic stays portable.

## The Problem

Suppose your agent extracts one typed object per request. Another team's agent waits for approval and resumes hours later. A framework that saves the second team weeks of persistence work might add mostly dependencies for the first.

Write down what each project needs, what those features are worth and what you could implement in a plain loop. Keep that record with the code so you can revisit it when the project changes.

## The Concept

### Start from needs, not frameworks

| Need | Hard to hand-roll? | Who's strong at it (Lessons 2–8) |
|------|--------------------|----------------------------------|
| Durable state, resume after crashes | Yes: checkpoints, threads, replay | LangGraph |
| Human approval before risky actions | Medium | LangGraph interrupts, Claude Agent SDK permissions |
| Multi-agent handoffs or teams | Medium | Agents SDK, CrewAI, AutoGen, LangGraph |
| Retrieval over many knowledge bases | Yes, if you need loaders and indexes | LlamaIndex |
| Typed, validated output with retries | Medium | Pydantic AI, Agents SDK |
| File editing and shell in a repo | Yes, to do it safely | Claude Agent SDK |
| Switching model providers | Easy with an OpenAI-compatible endpoint | Most, except provider-specific SDKs |

### Count what you take on

Every framework adds:

- dependencies
- upgrade churn
- its own vocabulary
- a layer between you and the prompts

The real-library examples in Lessons 3, 5, 7 and 8 exposed behavior that the quick versions didn't show. Include the time needed to understand generated prompts and package defaults in your comparison.

The scorer uses a margin. A framework must beat the team's hand-written option by enough to justify adopting it. You can change that threshold as your requirements change.

### Keep it reversible

| Layer | Framework imports? | Why |
|-------|--------------------|-----|
| Tools / business logic | No | Plain functions port to any framework |
| Agent wiring | Yes, only here | One file to rewrite if you switch |
| API / UI | No | Talks to your own interface, not framework types |

## Build It

```bash
cd code
python3 main.py
python3 main.py --needs durable_state human_approval --avoid-deps
python3 main.py --audit path/to/your/repo
```

### Step 1: write the opinions down

```python
# 0 = you build it yourself, 1 = supported, 2 = a core strength. Opinions, not benchmarks.
CAPABILITIES = {
    "no framework": {"durable_state": 0, "human_approval": 1, ...},
    "LangGraph":    {"durable_state": 2, "human_approval": 2, ...},
    ...
}
```

Treat the scores from Lessons 2–8 as estimates. Write down which capability or dependency cost led to each number. A teammate can then challenge a specific assumption and rerun the comparison.

### Step 2: score, with "no framework" as the baseline

```python
def recommend(needs, avoid_deps=False, margin=2.0):
    ranked = score(needs, avoid_deps)
    baseline = next(s for s in ranked if s.option == "no framework")
    best = next(s for s in ranked if s.option != "no framework")
    if best.total - baseline.total < margin:
        return "skip the framework ...", ranked
```

### Step 3: three example projects

```text
support bot: refunds need approval, must survive restarts
  needs: durable_state, human_approval
       4  LangGraph          strong at durable_state; strong at human_approval
       3  Claude Agent SDK   strong at human_approval
       2  OpenAI Agents SDK  
  -> use LangGraph: +3 over a hand-rolled loop

one agent that extracts typed invoices, few dependencies
  needs: typed_output + avoid dependencies
       1  no framework       
       1  OpenAI Agents SDK  strong at typed_output; dependency weight -1
       1  Pydantic AI        strong at typed_output; dependency weight -1
  -> skip the framework: the best option (OpenAI Agents SDK) beats a hand-rolled loop by only 0 point(s)

automation that edits a repo and runs tests
  needs: file_and_shell, human_approval
       4  Claude Agent SDK   strong at file_and_shell; strong at human_approval
       2  OpenAI Agents SDK  
       2  LangGraph          you build file_and_shell; strong at human_approval
  -> use Claude Agent SDK: +3 over a hand-rolled loop
```

Study the typed-extraction case. Pydantic AI provides validation, but the project has a strict dependency budget and Lesson 8 implemented validation and retry in a roughly 150-line `Agent`. Given those assumptions, the scorer keeps the local loop.

### Step 4: audit lock-in

To estimate the work of switching, `audit()` parses Python source with `ast`. It counts framework imports and uses of the names they introduce without importing or executing the files.

```text
lock-in audit of sample_app/: 3 Python files
  agent.py       imports LangGraph
  api.py         imports LangGraph
  portable (no framework imports): tools.py
  framework surface: 6 symbols, 6 uses
      1  LangGraph.StateGraph
      1  LangGraph.START
      1  LangGraph.tools_condition
      1  LangGraph.ToolNode
      1  LangGraph.InMemorySaver
      1  LangGraph.END
```

Read it file by file:

- `tools.py` is clean.
- `agent.py` is where the framework should be.
- `api.py` is a problem. It imports `END` and builds LangGraph's `{"configurable": {"thread_id": ...}}` config itself. The framework has leaked into the HTTP layer.

One framework reference outside the adapter raises the number of files a port must touch from one to two. The audit gives you the location so you can decide whether to move it.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

Keep a short decision record in the repository. Include enough detail for a teammate to repeat the comparison with new scores.

| Field | Example |
|-------|---------|
| Needs (ranked) | durable_state, human_approval |
| Options scored | no framework 1, LangGraph 4, Claude Agent SDK 3 |
| Decision | LangGraph |
| Why not hand-rolled | Checkpointing and interrupt/resume would be ~500 lines we'd maintain |
| Boundary | Only `agent.py` imports LangGraph; tools and API don't |
| Revisit when | We stop needing durable state, or the framework's major version changes |

## Ship It

`outputs/skill-framework-decision.md` is a skill that runs this process for a real project. It will:

1. List the needs.
2. Score the options, including "no framework", with stated opinions.
3. Recommend a framework, or recommend skipping.
4. Audit any existing code for lock-in.
5. Write a one-page decision record.

## Exercises

1. **Easy.** Run `--audit` on a repository you work on. Which files import a framework? Which shouldn't?
2. **Medium.** Change three numbers in `CAPABILITIES` that you disagree with, based on your own experience in Lessons 2–8. Does any example's recommendation change?
3. **Medium.** Fix `sample_app/api.py` so it no longer imports LangGraph. Give `agent.py` a `run(user, text)` function that hides the config shape. Re-run the audit.
4. **Hard.** Add a `team_knows` input that adds +1 to frameworks your team already uses. Add a `maturity` penalty for frameworks with a major release in the last 6 months. Write down where those numbers come from.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Lock-in | "We're stuck with X" | How much code you'd have to change to switch, measured by imports and symbols used |
| Framework surface | "How much of X we use" | The distinct framework names your code references |
| Boundary module | "Adapter" | The one place framework code is allowed to live |
| Decision record | "ADR" | A short written record of a choice, its reasons and when to revisit it |
| Baseline | "Do nothing" | The hand-rolled loop every framework must beat |

## Further Reading

- [Anthropic, Building effective agents (2024)](https://www.anthropic.com/engineering/building-effective-agents), especially the section "When and how to use frameworks"
- [Michael Nygard, Documenting architecture decisions (2011)](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
- [Alistair Cockburn, Hexagonal architecture](https://alistair.cockburn.us/hexagonal-architecture/)
- [Kapoor et al., AI Agents That Matter (2024)](https://arxiv.org/abs/2407.01502)
