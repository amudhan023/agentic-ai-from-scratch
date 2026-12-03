# Organize an Agent Repository

> A demo agent can live in one file. A project you plan to maintain needs clear places for settings, prompts, tools, tests, evals, and traces.

**Type:** Build
**Languages:** Python 3.10+ (standard library only)
**Prerequisites:** Phase 0 · Lessons 1–7
**Time:** ~30 minutes

## What you'll learn

- Organize an agent project so every part has a clear place.
- Understand the difference between tests that check code and evals that check agent behavior.
- Generate a project with a scaffolder, then run its CLI, tests, and evals.
- Add an `AGENTS.md` file so coding agents follow the project's conventions.

## Why project structure matters

Most agents start as a file named `agent.py`. As the project grows, that file often ends up doing too much:

- It reads `os.environ` in several places, with different default model names.
- The system prompt is an f-string inside a function and gets edited by several people.
- Tool schemas are written by hand next to the HTTP client.
- Tests are missing because every path calls a paid model API.
- The agent works on one developer's machine, but nobody can explain what happened when it failed.

These problems are easy to avoid when the project is small. They are much harder to fix later. This lesson gives each concern a clear home and uses a scaffolder so you can create the same layout again.

## Give each concern a home

Here is one possible layout:

```text
my-agent/
├── agent/
│   ├── config.py        settings from env/.env — the only file that reads os.environ
│   ├── llm.py           the only module that talks to a model (real or scripted)
│   ├── loop.py          think → act → observe, step budget, transcript traces
│   ├── tools/           one tool per file, registered with @tool
│   └── prompts/         prompts stored as files and reviewed like code
├── tests/               fast, offline unit tests using a scripted model
├── evals/               golden tasks that measure agent behavior
├── traces/              run records (git-ignored)
├── .env.example         variable names only; the real .env is git-ignored
├── AGENTS.md            rules for coding agents working in this repo
└── pyproject.toml
```

Why organize it this way?

| Rule | Reason |
|------|--------|
| Only `config.py` reads environment variables | You can find every setting and default in one place. Keys can be hidden in `repr`. |
| Only `llm.py` talks to the model | Changing providers, adding retries from Lesson 04, or adding tracing from Lesson 07 is easier. |
| Prompts are stored in files | Git shows prompt changes clearly. Reviewers can inspect them, and evals can compare versions. |
| One tool per file | Each tool has its own description, schema, and tests. |
| `tests/` does not call the network | Tests stay fast, free, and predictable in CI. |
| `evals/` can call a real model | Evals measure behavior and can run before releases or after prompt and model changes. |

### Tests and evals answer different questions

These terms are easy to mix up, but they have different jobs:

| | Tests | Evals |
|--|-------|-------|
| Question | Does the code work as written? | Does the agent do what the user needs? |
| Model | Scripted model | Usually a real model |
| Result | Pass or fail; predictable | A score that may change between runs |
| When to run | On every commit | Before releases and after prompt or model changes |

You need both. A loop that ignores its step limit should fail a test. An agent that answers a math question from memory instead of using its calculator may pass every unit test but fail an eval.

## Build it

Run these commands from the lesson's `code` folder:

```bash
cd code
python3 main.py new my-agent
cd my-agent
python3 -m agent "what is 6 * 7?"
python3 -m unittest discover -s tests
python3 evals/run_evals.py
```

### 1. Generate the project

`main.py` stores the generated files as templates. `__NAME__` is the only placeholder.

`scaffold()` performs three checks and actions:

1. It checks that the project name is valid.
2. It refuses to write into a directory that is not empty unless you pass `--force`.
3. It creates 17 files.

### 2. Run the new agent without a model API

If `AGENT_BASE_URL` is not set, the generated CLI uses a scripted model. That means the new project works immediately, without an API key or network access.

Example output:

```text
Config(base_url='', model='llama3.2', api_key=<none>, max_steps=8)

  act     -> calculator({"expression": "6 * 7"})
  observe <- 42

[final_answer after 2 step(s); trace saved in traces/]
```

Each run also saves the full conversation to `traces/run-<timestamp>.json`. This is a simple transcript trace. When you need detailed spans, you can replace it with the tracer from Lesson 07.

### 3. Run the tests and evals

The offline example has five unit tests, and its evals score 3 out of 3. This confirms that the project structure and basic flow work.

Now point the evals at a real local model:

```bash
AGENT_BASE_URL=http://localhost:11434/v1 python3 evals/run_evals.py
```

These are two example runs against `llama3.2` from when the lesson was written:

```text
run 1:  FAIL what is 6 * 7?   PASS what is (2 + 3) ** 2?   FAIL what is 100 / 8?    → 1/3
run 2:  FAIL what is 6 * 7?                                PASS what is 100 / 8?
        answer for 6 * 7: {"name": "Evaluate", "parameters": {"expression": "6 * 7"}}
```

These runs show why tests and evals are both important:

1. **The model made up a tool name.** It returned `Evaluate` as text instead of making the expected structured tool call. The eval caught it before a user did.
2. **The score changed.** The `100 / 8` case failed in one run and passed in another. One run is not enough to judge an agent. Run each case several times and report the pass rate.
3. **The unit tests still passed.** The code was working, but the model's behavior was not reliable. Only the eval exposed that issue.

### 4. Test the scaffolder itself

Run:

```bash
python3 -m unittest -v test_main
```

These tests create a project in a temporary directory and compile every generated Python file. They then run the generated project's tests, CLI, and evals in a subprocess. They also check the generated `.gitignore`.

During development, the tests caught a syntax error in the generated `__main__.py`. An escaped quote in a template had turned into `""""`. This is why a scaffolder's tests should execute the files it creates, not just check that the files exist.

## Use this structure in real projects

- **cookiecutter** and **copier** generate projects from templates. Copier can also update an existing project when the template changes.
- **`uv init`** creates a basic Python project with files such as `pyproject.toml` and `.python-version`. You can add this lesson's structure to it.
- **`AGENTS.md`** gives coding agents project instructions. Codex, Cursor, Claude Code (alongside `CLAUDE.md`), and other tools can use repository guidance to follow your commands and conventions.
- **Frameworks** may add their own files. LangGraph uses `langgraph.json`; CrewAI can use `config/agents.yaml`. The same project concerns still apply, even when the framework chooses the folder names.

## Take it further

`outputs/skill-agent-repo-audit.md` contains instructions for a coding agent to review an existing agent repository. It checks for environment reads scattered across files, inline prompts, manually built schemas, tests that depend on the network, missing evals, and committed traces. It then suggests a step-by-step cleanup.

## Exercises

1. **Easy.** Add a second tool named `get_time` in its own file under `agent/tools/`. What is the only other line you need to change to register it?
2. **Medium.** Change `evals/run_evals.py` to run each case five times and report a pass rate for each one. Try it with `llama3.2`.
3. **Medium.** Add a `--template minimal` option to the scaffolder. It should create only `agent/`, `tests/`, and `.gitignore`.
4. **Hard.** Replace the transcript tracing in `loop.py` with the tracer from Lesson 07. Update `llm.py` to use the `LLM` class from Lesson 05 so the generated project can use both OpenAI-compatible and Anthropic formats. Keep the generated tests passing.

## Key terms

| Term | In simple words |
|------|-----------------|
| Scaffolder | A tool that creates a project structure from templates |
| Test | A predictable, offline check that the code works as expected |
| Eval | A scored run of real tasks that measures how the agent behaves |
| Golden task | A test input with a known expected outcome, used to evaluate an agent |
| `AGENTS.md` | A repository file that tells coding agents which rules and commands to follow |

## Further reading

- [AGENTS.md: An open format for guiding coding agents](https://agents.md/)
- [Python Packaging User Guide: Writing your `pyproject.toml`](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/)
- [Copier documentation](https://copier.readthedocs.io/)
- [Anthropic: Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)