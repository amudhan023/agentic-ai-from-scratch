# API Keys, Model Providers, and Rate Limits

> An agent may call a model many times for one task. That makes key security, provider settings, retries, and rate limits part of the basic setup.

**Type:** Build
**Languages:** Python 3.10+ (standard library only)
**Prerequisites:** Phase 0 · Your agent dev environment
**Time:** ~30 minutes

## What you'll learn

- Choose a model provider through environment variables instead of hard-coding it.
- Load `.env` files safely and stop git from committing them.
- Hide API keys in logs, errors, and traces.
- Handle rate limits and temporary outages with retries and a token bucket.

## Why this matters

A chatbot may make one model call for each user message. An agent can make 10 to 100 calls for one task: it plans, calls a tool, reads the result, and may repeat the process.

At that volume, problems that seem unusual become common:

- A provider returns **429 Too Many Requests** in the middle of a task. Without retries, the agent may lose the work it has already done.
- Every worker retries at the same time. That creates more traffic and can make the rate limit problem worse.
- An API key appears in an error message or trace. Someone shares the logs, and the key is exposed.
- The provider is hard-coded. Switching to a local model or another provider means changing application code.

This lesson gives you a small set of patterns to handle these problems.

## The core ideas

### Use one interface for several providers

Many providers support the OpenAI-style request format: `POST {base_url}/chat/completions`. Your agent can use the same client and select a provider through configuration.

| Provider | Base URL | Environment variable for the key |
|----------|----------|----------------------------------|
| Ollama (local) | `http://localhost:11434/v1` | No key needed |
| OpenAI | `https://api.openai.com/v1` | `OPENAI_API_KEY` |
| Anthropic (OpenAI-compatible endpoint) | `https://api.anthropic.com/v1` | `ANTHROPIC_API_KEY` |
| Gemini | `https://generativelanguage.googleapis.com/v1beta/openai` | `GEMINI_API_KEY` |
| Groq | `https://api.groq.com/openai/v1` | `GROQ_API_KEY` |
| OpenRouter | `https://openrouter.ai/api/v1` | `OPENROUTER_API_KEY` |

The provider selection follows three steps:

1. If `AGENT_PROVIDER` is set, use that provider.
2. Otherwise, choose the first provider whose API key is available.
3. If no hosted provider key is set, use local Ollama.

`AGENT_MODEL` lets you choose the model explicitly. Provider defaults can change, so set this variable when the exact model matters.

An OpenAI-compatible endpoint usually covers common features such as messages, tool calls, and streaming. Some provider-specific features need the provider's native API. For example, Anthropic prompt caching and extended thinking may require its native interface. Lesson 05 builds an Anthropic-native client.

### Keep keys out of your code and logs

| Do this | Avoid this |
|---------|------------|
| Store keys in environment variables or a `.env` file ignored by git | Hard-code keys or put them in notebooks |
| Log whether a key is configured, using a masked value such as `sk-…C3d4` | Print request headers, full requests, or unmasked config objects |
| Rotate a key immediately if it is exposed | Assume deleting the commit makes the key safe again |

### Retry only when retrying can help

Some errors are caused by a bad request or missing permission. Repeating the same request will not fix them.

| Status | Meaning | Retry? |
|--------|---------|--------|
| 400, 404 | The request is invalid or the resource is missing | No; fix the request |
| 401, 403 | The key is invalid or access is not allowed | No; fix credentials or permissions |
| 408, 409, 429 | Timeout, conflict, or rate limit | Yes, when appropriate |
| 500, 502, 503, 504, 529 | Server error or overload | Yes, when appropriate |

Next, choose how long to wait:

1. If the response includes `Retry-After`, follow that value.
2. If it does not, use **exponential backoff with full jitter**. Pick a random delay from zero up to `min(cap, base × 2^attempt)`.
3. Stop after a limited number of attempts and return the error to the caller.

Jitter matters when many workers are running. Without it, they may all retry together and overload the provider again. This is often called the *thundering herd* problem.

### Use a token bucket to control traffic

A **token bucket** starts with a fixed number of tokens and refills them over time. Each request takes one token. If the bucket is empty, the caller waits until a token is available.

This allows a short burst of requests, then keeps traffic near a steady rate. It helps your client stay within the provider's limits.

## Build it

Run the demo from the lesson's `code` folder:

```bash
cd code
python3 main.py
```

### 1. Select a provider

Here are example results for different environment settings:

```text
env keys (none)                       -> ResolvedProvider(ollama, model=llama3.2, key=<none>)
env keys ['GROQ_API_KEY']             -> ResolvedProvider(groq, model=llama-3.3-70b-versatile, key=gsk…xxxx)
env keys ['AGENT_MODEL', 'AGENT_PROVIDER', 'ANTHROPIC_API_KEY']
                                      -> ResolvedProvider(anthropic, model=claude-sonnet-5-5, key=sk-…yyyy)
```

With no key, the code selects Ollama. With only a Groq key, it selects Groq. If you set `AGENT_PROVIDER`, it uses that provider.

Notice that the key is masked in the output. Dataclasses normally include every field in their default `repr()`. A debug statement such as `print(config)` could expose a key. The custom `__repr__` in this lesson prevents that.

### 2. Load a `.env` file safely

`load_dotenv` handles comments, `export`, quoted values, and inline comments. It does not replace a variable that is already set in the real environment.

Before reading `.env`, it asks git whether the file is ignored by running `git check-ignore -q .env`. If git would include the file in a commit, the function raises `PermissionError` and tells you to add `.env` to `.gitignore`.

This check helps prevent accidental key leaks before they happen.

### 3. Redact secrets

`redact()` masks two kinds of values:

- Secret values the application already knows about.
- Text that looks like a provider key, such as `sk-…`, `sk-ant-…`, `gsk_…`, or `AIza…`.

Example:

```text
redacted: POST /v1/chat/completions failed, headers={'Authorization': 'Bearer sk-…C3d4'}
```

Run log messages, error details, and trace attributes through the redactor before storing or sharing them.

### 4. Retry temporary failures

The demo shows a rate limit, a server overload, and then a successful response:

```text
t= 0.00s  429: rate limited  -> retry 1 in 2.00s
t= 2.00s  503: overloaded  -> retry 2 in 0.32s
t= 2.32s  200 OK: hello
```

The first wait follows the server's `Retry-After` value. The second uses a random backoff delay. A `401` fails immediately and is not retried.

### 5. Limit requests with a token bucket

The example sends 12 calls through a limit of five requests every ten seconds:

```text
12 calls against a 5-requests-per-10s limit
call start times: 0s, 0s, 0s, 0s, 0s, 2s, 4s, 6s, 8s, 10s, 12s, 14s
```

The first five calls use the available burst capacity. After that, the bucket refills one token every two seconds, so the remaining calls start at two-second intervals.

The demo uses a virtual `Clock`. It can simulate 14 seconds of waiting immediately, which makes the tests fast and lets them check exact times. In a real application, pass `time.monotonic` and `time.sleep` instead.

### Run the tests

```bash
python3 -m unittest -v test_main
```

The 15 tests include one that creates a temporary git repository. It confirms that the loader refuses to read `.env` until git ignores the file.

## Use these tools in real projects

- The **OpenAI** and **Anthropic** Python SDKs retry common temporary errors such as 408, 409, 429, and 5xx responses. Their default is two retries; you can change it with `max_retries=`. They also honor `Retry-After`.
- **tenacity** is a widely used Python library for retry policies. **p-retry** provides similar behavior in TypeScript.
- **LiteLLM** and **OpenRouter** provide one OpenAI-compatible interface for several model providers. They can also help configure fallbacks.
- **python-dotenv** and **direnv** load `.env` values. Use them with **gitleaks** or GitHub secret scanning to catch exposed credentials.

## Take it further

`outputs/skill-provider-hygiene.md` contains instructions for a coding agent to review an agent project for common provider and key-management problems. It checks for hard-coded keys, unsafe `.env` handling, unredacted logs, retries on authentication errors, and missing rate limits.

## Exercises

1. **Easy.** Add DeepSeek to `PROVIDERS` with base URL `https://api.deepseek.com/v1` and key variable `DEEPSEEK_API_KEY`. Add a test for it.
2. **Medium.** Support `Retry-After` as an HTTP date, such as `Wed, 21 Oct 2026 07:28:00 GMT`, as well as a number of seconds.
3. **Medium.** Add a provider fallback chain. If the selected provider still returns a retryable error after all retries, try the next configured provider. What needs to stay consistent across providers for this to be safe?
4. **Hard.** Change `TokenBucket` to count tokens instead of requests. Providers may limit tokens per minute as well as requests per minute. Add `acquire(cost)` to accept the estimated prompt and output token count.

## Key terms

| Term | In simple words |
|------|-----------------|
| OpenAI-compatible API | An API that accepts requests in the OpenAI `/chat/completions` format |
| Rate limit | A provider's limit on how many requests or tokens you can send in a period |
| `Retry-After` | A response header that tells your client how long to wait before retrying |
| Full jitter | Choosing a random wait between zero and the current backoff limit |
| Token bucket | A rate limiter that allows a short burst, then controls the average request rate |

## Further reading

- [AWS Architecture Blog: Exponential Backoff and Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- [OpenAI: Rate limits guide](https://platform.openai.com/docs/guides/rate-limits)
- [Anthropic: Rate limits and errors](https://docs.anthropic.com/en/api/rate-limits)
- [MDN: `Retry-After` header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Retry-After)
- [GitHub: Secret scanning](https://docs.github.com/en/code-security/secret-scanning/about-secret-scanning)