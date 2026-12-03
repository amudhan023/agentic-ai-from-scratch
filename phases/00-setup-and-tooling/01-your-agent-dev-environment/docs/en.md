# Set Up Your Agent Development Environment

> Before debugging your agent, make sure the machine, Python environment, and model are working. Many errors that look like agent bugs start somewhere else.

**Type:** Build
**Languages:** Python 3.10+ (standard library only)
**Prerequisites:** None
**Time:** ~45 minutes

## What you'll learn

- Set up the four parts your agent depends on: your machine, runtimes, model access, and agent code.
- Install Python and create a virtual environment with `uv`. Set up Node if you want to run the TypeScript lesson.
- Connect to a local model with Ollama or a hosted model through the OpenAI-compatible API.
- Keep API keys out of source code and git, and use `agent-doctor` to check your setup.

## Start with the environment

Your first agent may fail before it does anything useful. That is normal. The important part is finding the real cause.

Here are a few errors you might see:

- `Connection refused` usually means the Ollama server is not running.
- A model that never makes a useful tool call might be an embedding model. Embedding models are for search, not chat.
- An HTTP `401` usually means the API key is missing or not available in the current shell.
- A `SyntaxError` on `int | str` may mean you are using Python 3.9. That syntax needs Python 3.10 or later.
- A `.env` file can expose your API key if you accidentally add it to a git commit.

These problems are easy to mistake for bugs in your agent. Check the environment first so you do not spend an hour debugging the wrong thing.

The course has different paths. You can start without Docker, and you do not need LangGraph until Phase 9. The setup checker therefore checks only what your chosen path needs. Optional tools show as warnings instead of blocking you.

## Understand the four layers

![The agent dev stack: machine, runtimes, model access and your agent, with the agent-doctor routes that check each layer](assets/agent-dev-stack.svg)

An agent depends on four layers. Start checking at the bottom and work upward:

| Layer | What it includes | Common problem | What you might notice |
|-------|------------------|----------------|-----------------------|
| 1 · Machine | macOS, Linux, WSL2, shell, git, editor | Git is missing or bash is unavailable | A shell tool does not work |
| 2 · Runtimes | Python 3.10+, virtual environment, Node 23.6+, Docker, SDK packages | Wrong Python version or packages installed in another environment | `SyntaxError` or `ModuleNotFoundError` |
| 3 · Model access | Scripted model, Ollama, or hosted API | Server is down, model name is wrong, or key is missing | The agent returns nothing or cannot make progress |
| 4 · Agent code | The lesson's `code/main.py` | A bug in your actual agent | The code fails after the earlier layers work |

Fix problems from the bottom up. There is no point debugging your agent loop while the model server is unavailable.

### You can start without a real model

Every lesson works **offline by default**. It uses a *scripted model*: a small function that returns fixed assistant messages. This keeps tests predictable and free. You can even run them without an internet connection.

When you want to try a real model, set these environment variables for that run:

```bash
AGENT_BASE_URL=http://localhost:11434/v1 AGENT_MODEL=llama3.2 python3 code/main.py
```

Hosted providers also need `AGENT_API_KEY`. The lessons use the OpenAI-compatible `/chat/completions` format. Ollama, OpenAI, vLLM, LM Studio, OpenRouter, and other providers support this format. To switch providers, you usually change the URL and model name rather than rewriting the agent.

### Local model or hosted model?

| | Local (Ollama) | Hosted (OpenAI, Anthropic, and others) |
|--|----------------|----------------------------------------|
| Cost | Free after downloading the model | Usually charged per token |
| Privacy | Requests stay on your machine | Prompts are sent to the provider |
| Capability | Useful for learning; smaller models may make more tool-calling mistakes | Often stronger models and more reliable tool use |
| Setup | Install Ollama and run `ollama pull llama3.2` | Create an API key and export it |

A small local model can be a good teacher. It may make mistakes that a stronger model avoids. You can then see whether your agent handles those mistakes safely.

### Choose a setup route

You do not need every tool for every lesson. Run the route that matches what you want to do:

| Route | When to use it | What it checks |
|-------|----------------|----------------|
| `start` | Phases 00–08, the core course | Python 3.10+, virtual environment, git, and whether git would commit a `.env` file |
| `real-model` | Running a lesson against a real model | A reachable model at `AGENT_BASE_URL`, or a running Ollama server with a chat model |
| `typescript` | The TypeScript version in Lesson 00.02 | Node 23.6+, which can run `.ts` files directly |
| `sandboxing` | Phases 10 and 12, which use shell tools and sandboxes | bash, the POSIX `resource` module, and optionally Docker |
| `sdks` | Optional framework demos in Phase 9 and Lesson 11.06 | uv or pip, an active virtual environment, and the required framework packages |
| `all` | Checking the full course setup | All checks above |

A check is a failure only when that route cannot work without the item. Optional tools, such as Docker or framework packages, show as warnings. An API key is also optional when you use a local model.

### Protect your API keys

Follow these rules from the beginning:

1. Store keys in environment variables or in a `.env` file that is listed in `.gitignore`. Do not put keys in source code, notebooks, or logs.
2. It is safe to print the names of environment variables. Do not print their values. `agent-doctor` checks this behavior.
3. If a key gets committed, rotate it immediately. Removing the file or commit does not remove copies from clones, forks, or caches.

## Build it

### 1. Prepare your machine

**macOS:**

```bash
xcode-select --install                     # Compilers and git
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"   # Homebrew
```

**Ubuntu or Debian:**

```bash
sudo apt update && sudo apt install -y build-essential git curl unzip
```

**Windows:** Use WSL2. Some lessons give the agent a bash tool and use POSIX resource limits. Native Windows does not provide those in the same way.

```powershell
wsl --install -d Ubuntu-24.04
```

After WSL2 is installed, follow the Ubuntu steps inside it. Keep the course under your Linux home directory, such as `~/projects`, rather than `/mnt/c`. Working across that filesystem boundary can be slow.

### 2. Install Python and uv

[uv](https://docs.astral.sh/uv/) can install Python, create virtual environments, and install packages. It is also faster than pip for many tasks.

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
git clone https://github.com/Ramakm/agentic-ai-from-scratch.git
cd agentic-ai-from-scratch
uv venv --python 3.12                      # Create .venv with Python 3.12
source .venv/bin/activate
python --version
```

If you do not want to install uv, Python's built-in venv works too:

```bash
python3 -m venv .venv && source .venv/bin/activate
```

Most lessons use only Python's standard library. The virtual environment becomes especially useful in Phase 9, when you install framework packages and want to keep them separate from system Python.

### 3. Install Node for the TypeScript lesson

Lesson 00.02 includes a TypeScript version. Node 23.6+ can run `.ts` files by removing the type information, so you do not need a separate build step.

Use a version manager so you can switch Node versions between projects:

```bash
brew install fnm                           # Linux: curl -fsSL https://fnm.vercel.app/install | bash
fnm install 24 && fnm use 24
node --version
```

On an Apple Silicon Mac, run `node -p process.arch`. It should print `arm64`. If it prints `x64`, your terminal may be running through Rosetta. Open a native terminal and install the correct Node version.

### 4. Set up a model (optional for now)

You can use Ollama locally:

```bash
brew install ollama                        # Linux: curl -fsSL https://ollama.com/install.sh | sh
ollama serve                               # Or open the Ollama app
ollama pull llama3.2                       # A 3B chat model with tool calling, about 2 GB
```

Or connect to a hosted OpenAI-compatible endpoint:

```bash
export AGENT_BASE_URL=https://api.openai.com/v1
export AGENT_MODEL=gpt-4o-mini
export AGENT_API_KEY=...                   # Set in this shell or a git-ignored .env file
```

### 5. Run agent-doctor

From the repository root, run:

```bash
python3 phases/00-setup-and-tooling/01-your-agent-dev-environment/code/main.py
```

Here is sample output from a Mac where the virtual environment is not active:

```text
agent-doctor · route: start · Phases 00-08: the core course, offline with a scripted model

[ok]   Python        3.13.7
[warn] Virtual env   not active
                     fix: uv venv && source .venv/bin/activate   (or: python3 -m venv .venv)
[ok]   git           git version 2.46.0
[ok]   Secrets       no .env files that git would commit

Ready for route 'start'.
Next: python3 phases/00-setup-and-tooling/02-python-typescript-for-agents/code/main.py
```

Each line shows a status, the item being checked, and a short explanation. Warnings and failures include a `fix:` command.

The program exits with code `0` when the route is ready and `1` when it is not. That makes it useful in scripts and CI. It also supports three options:

- `--list` shows the available routes.
- `--json` prints machine-readable output.
- `--show-later` shows what later routes will need without making those checks block your current route.

### 6. Check access to a real model

Run:

```bash
python3 phases/00-setup-and-tooling/01-your-agent-dev-environment/code/main.py --route real-model --ping
```

Here is sample output with Ollama running and three models installed: `llama3.2`, `moondream`, and `nomic-embed-text`.

```text
agent-doctor · route: real-model · Run any lesson against a real model with AGENT_BASE_URL + AGENT_MODEL

[ok]   Python        3.13.7
[ok]   Secrets       no .env files that git would commit
[ok]   Model         Ollama, 2 chat model(s), using llama3.2:latest
                     use: export AGENT_BASE_URL=http://localhost:11434/v1 AGENT_MODEL=llama3.2:latest
[warn] API keys      none set (fine with a local model)
                     fix: export OPENAI_API_KEY=...   (in this shell or a git-ignored .env, never in code)

ping llama3.2:latest -> 'agent ready' in 0.4s

Ready for route 'real-model'.
Next: AGENT_BASE_URL=http://localhost:11434/v1 AGENT_MODEL=llama3.2:latest python3 phases/03-the-agent-loop/01-the-agent-loop-in-120-lines/code/main.py
```

Why does the output say two chat models when you installed three? `nomic-embed-text` is an embedding model. It creates vectors for search, but it cannot have a chat conversation.

The first ping after starting Ollama took 5.1 seconds because the model had to load into memory. The next one took 0.4 seconds.

The ping uses `/v1/chat/completions`, the same API format used by the real-model mode in the other lessons. If this check works, the basic model connection is working.

Now look at what happened when the agent loop used the small local model:

```text
  act      -> calculator({"expression":"Mount Everest height in feet"})
  observe  <- error: SyntaxError: invalid syntax (<unknown>, line 1)
  think    The tool did not provide a correct output. However, I can provide the answer directly.
```

The model sent a sentence where the calculator expected a valid expression. The loop caught the error, returned it as an observation, and let the model try again. You will study this behavior in Phase 3.

`agent-doctor` also gives a clear explanation when the model name is wrong:

```text
[FAIL] Model         http://localhost:11434/v1 is up but doesn't serve 'gpt-5'
                     fix: export AGENT_MODEL=<one of: llama3.2:latest, moondream:latest>
```

If nothing is listening at the URL, you might see:

```text
[FAIL] Model         http://localhost:9999/v1/models -> URLError
                     fix: is the server running, and does the URL end in /v1?
```

If git is about to commit your `.env` file, the checker reports it:

```text
[FAIL] Secrets       tracked by git, so it gets committed: .env
                     fix: git rm --cached .env && echo '.env' >> .gitignore, then rotate every key in it
```

### 7. See how agent-doctor works

Open `code/main.py`. These are the main parts:

- **`ROUTES`** describes each route, lists the checks it needs, and gives the next command to run. To add a route, add an entry here.
- **Check functions** return a `Check(name, status, detail, fix)` object. Status is `ok`, `warn`, or `fail`. Only `fail` blocks the route.
- **Dependencies are passed in.** For example, `which=shutil.which`, `fetch=fetch_json`, `git_ls=git_lines`, and `system=os_name()` have real defaults. Tests can pass fake functions instead, so they do not need the network or changes to global libraries.
- **`FIXES`** stores install commands for each tool and operating system. A Linux user should not be told to run `brew install`.
- **`check_model`** first checks `AGENT_BASE_URL` by calling `GET /models`. It gives a useful message for a 401 or an unknown model name. If no base URL is set, it checks Ollama's `/api/tags` endpoint.
- **`chat_models`** filters out embedding models and ranks known chat models first. This avoids selecting `nomic-embed-text`, which cannot chat, or `moondream`, which is a vision model and returned an empty response in an earlier test.
- **`check_secrets`** asks git which `.env` files are already tracked and which ones a future `git add` would include. It never opens the files.
- **`check_keys`** reports environment variable names, not their values.

Run the tests:

```bash
cd phases/00-setup-and-tooling/01-your-agent-dev-environment/code
python3 -m unittest -v
```

## What you'll need later

| Tool | Used in | When to install |
|------|---------|-----------------|
| Python 3.10+ (standard library) | Every lesson | Now |
| uv / venv | Every lesson; required from Phase 9 | Now |
| git | Cloning the course and managing your code | Now |
| Ollama or a hosted API key | Real-model mode in lessons | By Phase 1 |
| Node 23.6+ | TypeScript version of Lesson 00.02 | When you reach that lesson |
| bash and POSIX `resource` | 10.03, 10.09, 10.11, and 12.05 | Available on macOS/Linux; use WSL2 on Windows |
| Docker | Optional `--run` mode in 12.05 | Only if you want to run real containers |
| Framework packages | Phase 9 and 11.06 | Install from each lesson's `code/requirements.txt` |
| Claude Code | `with_claude_agent_sdk.py` in 09.04 | Only for that demo |

In a real project, these tools can make setup easier:

- **direnv** or **python-dotenv** loads `.env` values for a project instead of putting them in your shell profile.
- **pre-commit** and a secret scanner such as **gitleaks** can stop a commit that contains a key.
- **LiteLLM** or **OpenRouter** can provide one OpenAI-compatible endpoint for several model providers. Your `AGENT_BASE_URL` setup can stay the same.
- **Dev containers** describe the development environment in files, so new contributors can set it up with fewer manual steps.

## Take it further

`outputs/skill-agent-doctor.md` contains instructions for a coding agent that can help diagnose a broken setup. It runs `agent-doctor --json`, reads the result, and walks through fixes one at a time, starting with the machine layer.

## Exercises

1. **Easy.** Add a disk-space check to the `real-model` route. Models can take several gigabytes, so show a warning below 10 GB. Use `shutil.disk_usage`. *Hint:* Add a check function, register it in `makers`, and include its id in `ROUTES["real-model"]`.
2. **Medium.** Add a `tool-calling` route. Send a request with a simple tool named `get_time`, then report whether the response contains `tool_calls`. Try two models. *Hint:* Reuse the `post` parameter from `ping` so tests can provide a fake response.
3. **Medium.** Extend `check_secrets` to scan tracked files for strings that look like keys, such as `sk-`, `ghp_`, and `AKIA`. Report the file and line number, but never print the matching secret. *Hint:* `git grep -n -E` can find the strings. Think about how to avoid false positives in test fixtures.
4. **Hard.** Run `agent-doctor --route start` in GitHub Actions on Linux, macOS, and Windows. Make sure the Windows job uses warnings where a requirement is optional, and check that every `fix:` command works on the operating system where it appears.

## Key terms

| Term | In simple words |
|------|-----------------|
| Virtual environment (`venv`) | A separate Python environment for one project and its packages |
| uv | A tool that can install Python, create virtual environments, and install packages |
| Scripted model | A function that returns fixed assistant messages so lessons can run offline and predictably |
| Ollama | A local server that downloads and runs open models and provides an API |
| OpenAI-compatible API | An API that accepts the `/chat/completions` request format used by many providers |
| Embedding model | A model that turns text into vectors for search; it is not a chat model |
| WSL2 | A Linux environment on Windows that provides bash and POSIX features used by the course |
| Secret | A credential, such as an API key, that must stay out of code, logs, and git |

## Further reading

- [uv documentation](https://docs.astral.sh/uv/)
- [Python docs: `venv`](https://docs.python.org/3/library/venv.html)
- [Ollama: OpenAI compatibility](https://github.com/ollama/ollama/blob/main/docs/openai.md)
- [Node.js: Running TypeScript natively](https://nodejs.org/en/learn/typescript/run-natively)
- [Microsoft: Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install)
- [GitHub: Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)