# Run Local Models with Ollama

> Running a model on your own machine is useful for learning and testing. First, check what the model can do, how much context it gets, and how quickly it responds.

**Type:** Build
**Languages:** Python 3.10+ (standard library only)
**Prerequisites:** Phase 0 · Your agent dev environment
**Time:** ~40 minutes

## Learning Objectives

- List your local models and check their capabilities.
- Measure model load time, response time, and generation speed.
- Make test runs more repeatable with `temperature: 0` and a fixed `seed`.
- Detect when Ollama has silently dropped part of a long prompt.

## The Problem

Imagine you load `llama3.2`, send it a long document, and get a confident answer. The answer looks fine, but the model never saw the first half of the document. Ollama did not raise an error. Your agent may not know anything went wrong.

Local models have a few behaviors you should check before using them:

1. **The context window is a runtime setting.** A model may have been trained for 131,072 tokens, but Ollama can run it with a much smaller `num_ctx`. Text beyond that limit may be dropped without a warning.
2. **Models have different capabilities.** Some can call tools, some can only chat, and embedding models are designed for search rather than conversation.
3. **The first request can be slow.** Ollama needs to load the model into memory. It may also unload the model after a period without requests.

This lesson builds a small client so you can see these details instead of guessing.

## The Concept

Ollama listens on port `11434` and provides two useful APIs:

| API | Endpoints | What you'll use it for |
|-----|-----------|------------------------|
| Native | `/api/tags`, `/api/show`, `/api/chat`, `/api/ps` | Model details, capabilities, load state, and timing information |
| OpenAI-compatible | `/v1/chat/completions` | Calling the model with the same client style used for hosted providers |

Most agent lessons use the OpenAI-compatible API so you can switch providers without changing the agent code. This lesson uses the native API because it exposes model details and timing information.

### Check a model's capabilities

Calling `/api/show` for a model returns information like this:

```json
{
  "capabilities": ["completion", "tools"],
  "details": {"family": "llama", "parameter_size": "3.2B", "quantization_level": "Q4_K_M"},
  "model_info": {"llama.context_length": 131072}
}
```

Here is what to look at:

- `capabilities` tells you what the model supports. `tools` means it can call tools. `completion` means it can generate chat responses. `embedding` means it creates vectors for search.
- `*.context_length` is the context limit used during training. Use it as the model’s advertised context length. The runtime allocates context separately through `num_ctx`.
- `Q4_K_M` is a quantization format. It stores weights using fewer bits, which reduces memory use.

### Set the options that matter

| Option | Default | Why it matters |
|--------|---------|----------------|
| `num_ctx` | A few thousand tokens | Limits how much prompt context Ollama allocates. A larger value uses more memory. |
| `temperature` | `0.8` | Use `0` when you want more repeatable output, especially in tests and tool-calling demos. |
| `seed` | Random | Set a fixed seed along with temperature 0 to make output more repeatable. |
| `keep_alive` | `5m` | Controls how long the model stays loaded. Use `1h` during development or `0` to unload it now. |

### Read the timing fields

A non-streamed `/api/chat` response includes `load_duration`, `prompt_eval_count`, `prompt_eval_duration`, `eval_count`, and `eval_duration`.

Durations are in nanoseconds. You can calculate generation speed as `eval_count / eval_duration`, after converting the duration to seconds.

Pay special attention to `prompt_eval_count`. It tells you how many prompt tokens the model actually processed. It can help you spot a prompt that was cut off.

## Build It

Run the example from the lesson's `code` folder:

```bash
cd code
python3 main.py           # Uses saved results; no Ollama server needed
python3 main.py --live    # Sends requests to your Ollama server
```

### 1. Use one client with two transports

The `Ollama` class accepts a `transport(method, path, body)` function. The lesson provides two versions:

- `http_transport` sends real HTTP requests with `urllib`.
- `fake_transport` replays responses saved from an Ollama 0.15 run.

The client works with either transport. That means the tests do not need a running Ollama server or a network connection.

### 2. List models and choose a chat model

`models()` calls `/api/tags` to list installed models, then calls `/api/show` to get details for each one.

`pick_chat_model` first uses `AGENT_MODEL` if you set it. Otherwise, it prefers a model that supports tools. It does not select an embedding model.

Example output from a laptop:

```text
model                      params    quant    size  trained ctx  capabilities
nomic-embed-text:latest      137M      F16   0.3GB        2,048  embedding
moondream:latest               1B     Q4_0   1.7GB        2,048  completion, vision
llama3.2:latest              3.2B   Q4_K_M   2.0GB      131,072  completion, tools

using llama3.2:latest (tools: yes)
```

In this example, `llama3.2` is the only listed model that supports tool calling, so it is the right choice for the agent demo.

### 3. Compare cold and warm requests

The demo first unloads the model with `keep_alive: 0`, then sends two requests:

```text
cold start: load 4.37s   warm: load 0.10s   speed 37 tok/s
```

The first request takes longer because Ollama has to load the model into memory. Later requests are faster. If your agent has a short timeout, warm up the model before sending real work or increase `keep_alive`.

### 4. Make test output more repeatable

```text
deterministic (temperature 0, seed 42): 'Paris.' == 'Paris.' -> True
```

With temperature set to 0 and a fixed seed, these two calls returned the same answer. This makes tests against a real local model more repeatable, although it does not guarantee identical behavior across every model version or environment.

### 5. Find silent prompt truncation

The demo sends the same prompt of about 21,000 characters with two context sizes:

```text
same prompt (21,230 chars, chars/4 guesses ~5,307 tokens):
  num_ctx=2048 -> model read 2,048 tokens   num_ctx=8192 -> 4,033 tokens
```

With `num_ctx=2048`, the model processed only 2,048 tokens. The request did not fail. The token count is the clue.

The rough `characters / 4` estimate is not exact. Here it predicted 5,307 tokens, while the model counted 4,033. Use that estimate for rough planning, not as a hard limit. Trust `prompt_eval_count` to see what was actually processed.

### Run the tests

```bash
python3 -m unittest -v test_main
```

## Use It

- **Modelfiles** let you save model settings. For example, `FROM llama3.2` with `PARAMETER num_ctx 16384`, followed by `ollama create`, creates a model configured with a larger context window.
- **`OLLAMA_CONTEXT_LENGTH`** and **`OLLAMA_KEEP_ALIVE`** set server-wide defaults. **`OLLAMA_NUM_PARALLEL`** controls how many requests a model can handle at once. You will explore that in Phase 8.
- **`ollama ps`** shows which models are loaded, how much memory they use, and their load state.
- **LM Studio**, **llama.cpp server**, and **vLLM** also provide OpenAI-compatible APIs. The agent code in this course can use them without provider-specific changes.

## Ship It

`outputs/skill-local-model-check.md` contains instructions for a coding agent to inspect your local models and choose one for a task. It also explains how to set `num_ctx`, `temperature`, `seed`, and `keep_alive`.

## Exercises

1. **Easy.** Add output similar to `ollama ps` by calling `/api/ps`. Show which models are loaded and when they expire.
2. **Medium.** Write `fits(prompt, model, num_ctx)`. Send the prompt with `num_predict: 0`, compare `prompt_eval_count` with a full-prompt baseline from the same model and template, and return `False` when the smaller context drops tokens. State what happens when you have no verified baseline.
3. **Medium.** Measure tokens per second for each chat model at context sizes 2048, 8192, and 32768. Does a larger context slow generation?
4. **Hard.** Pull `qwen3` or another model that supports tools. Run the agent loop from Phase 3, Lesson 1 with it and with `llama3.2`. Which model writes tool calls as plain text instead of returning `tool_calls`?

## Key Terms

| Term | In simple words |
|------|-----------------|
| `num_ctx` | The context window Ollama allocates for a model run. Text beyond the limit can be dropped. |
| Trained context | The context length advertised by the model, which can differ from the context allocated for a particular run. |
| Quantization | Storing model weights with fewer bits to reduce memory use, usually with some quality trade-off. |
| Cold start | The first request, when the model needs to load into memory. |
| `keep_alive` | How long Ollama keeps a model in memory after its last request. |

## Further Reading

- [Ollama API reference](https://github.com/ollama/ollama/blob/main/docs/api.md)
- [Ollama FAQ: context window, keep_alive, and parallel requests](https://github.com/ollama/ollama/blob/main/docs/faq.md)
- [Ollama Modelfile reference](https://github.com/ollama/ollama/blob/main/docs/modelfile.md)
- [Hugging Face: Quantization overview](https://huggingface.co/docs/transformers/main/en/quantization/overview)