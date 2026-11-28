# Running Local Models with Ollama

> A local model is free, private, and always available. It also quietly truncates your prompts, cold-starts slowly, and can't always call tools. Know which, before your agent finds out.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 0 · Your agent dev environment
**Time:** ~40 minutes

## Learning Objectives

- Query Ollama's native API for your models, their real context length, and whether they support tools.
- Measure what matters for agents: cold-start load time, warm latency, and tokens per second.
- Make a local model deterministic for tests with `temperature: 0` and a `seed`.
- Spot and fix silent prompt truncation caused by a small `num_ctx`.

## The Problem

You pull `llama3.2` and point your agent at it. You paste in a 20-page document. The model answers with confidence, but it never saw the first half of the document. Nothing errored, and nothing warned you.

That is the main thing to learn about local models: their failure modes are quiet, and they differ from hosted APIs. Three of them matter for agents:

1. **Context is configured, not given.** `llama3.2` was *trained* on 131,072 tokens of context. But Ollama runs it with whatever `num_ctx` you ask for, and the default is far smaller. Anything past that limit is dropped silently.
2. **Capabilities vary per model.** Some models can't call tools at all. Embedding models can't chat. Your agent loop assumes otherwise.
3. **The first call is slow.** Loading 2 GB of weights into memory takes seconds. Then the model unloads itself after 5 idle minutes.

This lesson builds a small client that makes all three visible.

## The Concept

### Two APIs, one server

Ollama serves two APIs on port `11434`:

| API | Endpoints | Use it for |
|-----|-----------|------------|
| **Native** | `/api/tags`, `/api/show`, `/api/chat`, `/api/ps` | Model metadata, load control, timing stats |
| **OpenAI-compatible** | `/v1/chat/completions` | Agent code that should also run against hosted providers |

The agent lessons use the OpenAI-compatible API, so their code stays portable. This lesson uses the native API instead, because only the native one reports capabilities, context length and timings.

### What `/api/show` tells you

Ask about one model, and you get a reply like this:

```json
{
  "capabilities": ["completion", "tools"],
  "details": {"family": "llama", "parameter_size": "3.2B", "quantization_level": "Q4_K_M"},
  "model_info": {"llama.context_length": 131072}
}
```

Read it like this:

- `capabilities` is the honest answer to "what can this model do?" `tools` means it can call tools. `completion` means it can chat. `embedding` means it is for search.
- `*.context_length` is the context the model was **trained** on. It is the ceiling for `num_ctx`.
- `Q4_K_M` is the quantization: weights stored in about 4 bits. That is why a 3.2B model fits in 2 GB.

### Options that matter for agents

| Option | Default | Why you care |
|--------|---------|--------------|
| `num_ctx` | small (a few thousand tokens) | Prompt tokens beyond it are silently dropped. Set it for long inputs; it costs memory |
| `temperature` | 0.8 | Use `0` for tool calling and tests |
| `seed` | random | Fix it (with temperature 0) for repeatable output |
| `keep_alive` | `5m` | How long the model stays loaded. `"1h"` for dev sessions, `0` to unload now |

### Timings are in the response

Every non-streamed `/api/chat` reply includes these fields:

- `load_duration`
- `prompt_eval_count`
- `prompt_eval_duration`
- `eval_count`
- `eval_duration`

All durations are in **nanoseconds**. Tokens per second is `eval_count / eval_duration`.

Watch `prompt_eval_count` closely. It is how many prompt tokens the model actually read. That is the number that exposes silent truncation.

## Build It

You can run the lesson two ways:

```bash
cd code
python3 main.py           # offline, replays numbers recorded from a real run
python3 main.py --live    # your Ollama
```

### Step 1: A client with a swappable transport

The `Ollama` class takes a `transport(method, path, body) -> dict`. There are two:

- In production, it is `http_transport`, which uses urllib.
- In tests, it is `fake_transport`, which replays responses recorded from a real Ollama 0.15 run.

The client code is the same in both cases, and tests need no server.

### Step 2: Inventory with capabilities

`models()` calls `/api/tags` to list the models. Then it calls `/api/show` for each one.

`pick_chat_model` chooses in this order: `$AGENT_MODEL` first, then any model with `tools`. It never picks an embedding model.

Here is a live run on a laptop:

```text
model                      params    quant    size  trained ctx  capabilities
nomic-embed-text:latest      137M      F16   0.3GB        2,048  embedding
moondream:latest               1B     Q4_0   1.7GB        2,048  completion, vision
llama3.2:latest              3.2B   Q4_K_M   2.0GB      131,072  completion, tools

using llama3.2:latest (tools: yes)
```

Only `llama3.2` can call tools, so only `llama3.2` is a valid pick for an agent.

### Step 3: Cold start, warm calls, speed

The demo unloads the model first, using `keep_alive: 0`. Then it calls the model twice:

```text
cold start: load 4.37s   warm: load 0.10s   speed 37 tok/s
```

A 4-second first call is fine for a human. It is not fine for an agent test suite, or for a request with a 3-second timeout. So warm the model up before you need it, or raise `keep_alive`.

### Step 4: Determinism

```text
deterministic (temperature 0, seed 42): 'Paris.' == 'Paris.' -> True
```

Two calls gave the same answer. That is what makes a local model usable in tests that hit a real model.

### Step 5: Silent truncation

Here is the same ~21,000-character prompt, sent with two context sizes:

```text
same prompt (21,230 chars, chars/4 guesses ~5,307 tokens):
  num_ctx=2048 -> model read 2,048 tokens   num_ctx=8192 -> 4,033 tokens
```

With `num_ctx=2048`, about half of the prompt was dropped. There was no error and no warning. The only sign was a capped `prompt_eval_count`.

Notice a second thing: the estimate was wrong. "Characters ÷ 4" guessed 5,307 tokens, but the real tokenizer counted 4,033. So use the rule of thumb for budgeting, never for hard limits. Trust `prompt_eval_count`.

### Run the tests

```bash
python3 -m unittest -v test_main
```

## Use It

In real projects, you will use these tools around the same ideas:

- **Modelfiles** bake options in. `FROM llama3.2` plus `PARAMETER num_ctx 16384`, run through `ollama create`, makes a model that always runs with a bigger window.
- **`OLLAMA_CONTEXT_LENGTH`** and **`OLLAMA_KEEP_ALIVE`** set server-wide defaults. **`OLLAMA_NUM_PARALLEL`** controls how many requests a model serves at once. You will hit that one in Phase 8.
- **`ollama ps`** shows what is loaded, how much memory it uses, and when it unloads.
- **LM Studio**, **llama.cpp's server** and **vLLM** expose the same OpenAI-compatible API. The agent code in this course runs unchanged against them.

## Ship It

`outputs/skill-local-model-check.md` is a skill your coding agent can load. It inspects your local models and picks the right one for an agent task. Then it sets `num_ctx`, `temperature`, `seed` and `keep_alive` for that task.

## Exercises

1. **Easy.** Print `ollama ps`-style output by calling `/api/ps`: which models are loaded and when they expire.
2. **Medium.** Write `fits(prompt, model, num_ctx)` that sends the prompt with `num_predict: 0`, reads `prompt_eval_count`, and returns `False` when the prompt was truncated.
3. **Medium.** Benchmark tokens/sec for every chat model you have at `num_ctx` 2048, 8192 and 32768. How much does a bigger window slow generation?
4. **Hard.** Pull `qwen3` (or another tools-capable model) and run Phase 3 · Lesson 1's agent loop against it and against `llama3.2`. Which one writes tool calls as text instead of using `tool_calls`?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| `num_ctx` | "Context size" | The context window Ollama allocates for this run; anything beyond it is dropped |
| Trained context | "Max context" | The longest context the model was trained on: the ceiling for `num_ctx` |
| Quantization | "Q4" | Storing weights in fewer bits (about 4) to cut memory, at a small quality cost |
| Cold start | "First call is slow" | Loading the weights into memory before the first token |
| `keep_alive` | "Stay loaded" | How long a model stays in memory after its last request |

## Further Reading

- [Ollama API reference](https://github.com/ollama/ollama/blob/main/docs/api.md)
- [Ollama FAQ: context window, keep_alive, parallel requests](https://github.com/ollama/ollama/blob/main/docs/faq.md)
- [Ollama Modelfile reference](https://github.com/ollama/ollama/blob/main/docs/modelfile.md)
- [Hugging Face, Quantization overview](https://huggingface.co/docs/transformers/main/en/quantization/overview)
