# Prompt Caching & Latency

> Keep the beginning of repeated requests stable so the model provider can reuse the work of reading that part of the prompt.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 1 · Tokens and the context window; Phase 4 · Context compaction
**Time:** ~45 minutes

## Learning Objectives

- Explain prefix caching: why it rewards prompts whose beginning is identical from call to call, and what breaks it.
- Compare three layouts of the same agent prompt on a simulated provider: input tokens served from cache, cost and time to first token.
- Recognise cache-breakers in agent code: timestamps at the top, unstable tool order, edits to early history.
- Cut agent latency with parallel tool calls and a cache for read-only tool results, measured in real time.

## The Problem

Your agent sends 1,500 tokens of instructions and 2,000 tokens of tool descriptions at every step. By the eighth call, several thousand tokens of conversation have accumulated too.

Look at two consecutive requests. The newest tool result might be just a few lines, but the provider receives the earlier instructions, schemas and messages all over again.

With prefix caching, the provider can reuse work it recently did on the matching beginning of a prompt. Depending on the provider, cached input can cost less and reduce the wait until the first output token.

A match starts at the beginning. A changing timestamp near the top can prevent reuse of the much longer block of instructions that follows it.

```text
Current time: 10:03:41
```

Waiting for the model is only part of the delay. If the next turn asks for three independent lookups, the loop can also waste time by waiting for each one to finish before starting the next.

## The Concept

### How prefix caching behaves

The simulator uses these rules to make reuse visible. Check your provider's own minimum lengths, expiry rules and billing units before estimating a saving.

| Property | Typical behaviour | In the simulator |
|----------|-------------------|------------------|
| What's reused | The longest previously seen **prefix** | Same |
| Granularity | Blocks of tokens, after a minimum length | 128-token blocks, 1,024-token minimum |
| Price | Cached input tokens are discounted | 10% of normal input |
| Latency | Less input to process before the first token | TTFT = 150 ms + 120 ms per 1,000 uncached tokens |
| Lifetime | Minutes, refreshed on use | Forever (the demo is short) |
| Explicit or automatic | Some providers cache automatically; some need you to mark cache breakpoints | Automatic |

Treat its prices and timing constants as illustrative. Compare the three layouts within this simulation.

### Layout rules

Arrange the blocks by how often they change. The system instructions and sorted tool definitions usually belong before recent messages and request-specific data.

| Do | Don't |
|----|-------|
| System prompt, then tool schemas, then history, then anything dynamic | Put the date, user name or request id in the system prompt |
| Serialise tools in a fixed order (`sort_keys=True`) | Build the tool list from a set or a plugin scan |
| Only append to history | Rewrite or redact early messages if you can avoid it |
| Compact rarely, in big steps | Re-summarise a little on every step: each one moves the cache boundary |

### Latency

Match the optimization to the time you want to reduce.

| Lever | Saves |
|-------|-------|
| Prefix caching | Time to process the input (TTFT) |
| Parallel independent tool calls | Sum of tool times → the slowest one |
| A cache for read-only tool results (with a TTL) | The whole tool call, on a repeat |
| A smaller model for easy steps (Lesson 6) | Generation time and cost |
| Streaming (Phase 14) | Not total time, but the time until the user sees something |

## Build It

```bash
cd code
python3 main.py
```

### Step 1: a provider that caches prefixes

The simulator hashes progressively longer prefixes in blocks of 128 tokens. It looks for the longest prefix cached on an earlier call.

```python
for n in range(1, toks // BLOCK + 1):               # longest seen prefix, block by block
    if hash(prompt[: n * chars_per_block]) in self.seen:
        cached = n * BLOCK
    else:
        break
```

When a block differs, `break` stops the search. Every longer prefix includes that difference, even if the text near the end matches an earlier prompt.

### Step 2: three layouts of one prompt

```python
"timestamp first":     [now, SYSTEM, tools_sorted, history]
"unstable tool order": [SYSTEM, tools_shuffled, history, now]
"stable prefix":       [SYSTEM, tools_sorted, history, now]
```

Each layout supplies the same kinds of content and the same tools. The timestamp and tool ordering let you see the effect of changing text early or late in the request.

### Output

```text
PART 1: one 8-step agent run, three prompt layouts (simulated provider, illustrative units)

  layout                 prompt tok cached tok hit rate    cost  sum TTFT
  timestamp first            19,848          0       0%   21.77    3582ms
  unstable tool order        19,848      7,424      37%   15.09    2691ms
  stable prefix              19,848     16,256      82%    7.14    1631ms

  editing one early tool result at step 7 (e.g. redaction or compaction): cached 1,792 of 2,934 tokens; everything after the edit is a miss
```

Compare total prompt tokens with cached tokens, then look at cost and summed time to first token. In this simulation the stable layout costs about a third as much as putting the timestamp first, with about half the wait.

- **Timestamp first.** The clock changes the first block every time, so no prefix matches.
- **Unstable tool order.** The 37% hit rate includes the stable system instructions. Beyond those instructions, reuse depends on which tool definitions stay in the same positions.
- **Stable prefix.** Keeping stable text first lets 82% of input tokens come from cache over the eight calls.
- **Editing history.** On step seven, rewriting the first tool result leaves 1,792 earlier tokens cached. Blocks containing or following the edit have to be processed again.

```text
PART 2: three independent tool calls the model asked for in one turn (real time)

  in series:   1.01s  (the sum)
  in parallel: 0.46s  (the slowest one)
  read-only result cache: first call 0.45s, repeat within TTL 0.01ms
```

Part 2 times actual waits in the Python process. The three lookups are independent, so overlapping them brings elapsed time close to the slowest call plus scheduling overhead.

A tool-result cache answers a different question. Can you return a previous lookup result without making a fresh call? Use it for read-only results with a suitable time to live (TTL). A refund changes the outside world and must go through its own execution and idempotency checks.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

Use the provider documentation below to find its cache rules and the usage fields it returns.

| Provider feature | What to check in their docs |
|------------------|-----------------------------|
| Anthropic prompt caching | Explicit `cache_control` breakpoints, minimum length, cache lifetime, read and write pricing |
| OpenAI prompt caching | Automatic above a minimum length; `cached_tokens` in the usage object |
| Google Gemini context caching | Implicit and explicit caching, storage pricing |
| Self-hosted (vLLM) | Automatic prefix caching on the server |

Once you have a real response, check whether the layout is producing the reuse you expected.

1. Read the cached input-token count from each response's usage field.
2. Track cached tokens as a share of input tokens per agent. If it falls, inspect changes to the prompt layout, request mix and cache lifetime.

## Ship It

Use `outputs/skill-prompt-cache-audit.md` while inspecting a real request. It connects prompt assembly and serial tool waits to cached-token counts and observed latency.

## Exercises

1. **Easy.** Add a fourth layout that puts the user's name in the system prompt. Where does it land between the other three?
2. **Medium.** Simulate compaction every 3 steps (Phase 4) and measure its cost in lost cache hits. Then compact every 6 steps instead. Which is cheaper overall?
3. **Medium.** Run Part 2's parallel tools inside the Phase 15 harness: change `Agent._act` so independent calls from one reply run in a thread pool. What happens to the order of hook calls?
4. **Hard.** Use a real provider that reports cached tokens. Send the "timestamp first" and "stable prefix" layouts five times each, and compare the reported cached tokens and latency with the simulator's prediction.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Prefix caching | "Prompt caching" | Reusing the provider's work for the start of a prompt it has seen recently |
| Cache hit rate | "How much was cached" | Cached input tokens ÷ total input tokens |
| Cache-breaker | "Why caching stopped" | A change early in the prompt that makes every later token a miss |
| TTFT | "Latency" | Time to first token: how long until the response starts |
| Result cache | "Memoisation" | Reusing a read-only tool's earlier result within a TTL |

## Further Reading

- [Anthropic, Prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
- [OpenAI, Prompt caching](https://platform.openai.com/docs/guides/prompt-caching)
- [Google, Context caching with the Gemini API](https://ai.google.dev/gemini-api/docs/caching)
- [vLLM, Automatic prefix caching](https://docs.vllm.ai/en/latest/features/automatic_prefix_caching.html)
