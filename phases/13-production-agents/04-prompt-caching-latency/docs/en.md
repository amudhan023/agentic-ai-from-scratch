# Prompt Caching & Latency

> An agent sends nearly the same prompt on every step. Put what never changes first, what always changes last, and the provider can skip re-reading most of it.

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

Take an agent with a 1,500-token system prompt and 2,000 tokens of tool schemas. It sends both on every step. By step 8 the history adds a few thousand more tokens.

Most of each prompt is identical to the one before it. If nothing is reused, you pay for all of it, and wait for all of it to be processed, eight times.

Hosted providers offer **prompt caching** to fix this. If the start of your prompt matches one they processed recently, they reuse that work. They bill those tokens at a discount, and they start answering sooner.

The catch is the word *start*. One changing value near the top makes every prompt new from that point on. A line like this in the system prompt is enough:

```text
Current time: 10:03:41
```

There is a second source of waiting too. The model asks for three independent lookups in one turn, and the loop runs them one after another.

## The Concept

### How prefix caching behaves

Providers implement and price this differently, so check yours. The pattern is common to all of them:

| Property | Typical behaviour | In the simulator |
|----------|-------------------|------------------|
| What's reused | The longest previously seen **prefix** | Same |
| Granularity | Blocks of tokens, after a minimum length | 128-token blocks, 1,024-token minimum |
| Price | Cached input tokens are discounted | 10% of normal input |
| Latency | Less input to process before the first token | TTFT = 150 ms + 120 ms per 1,000 uncached tokens |
| Lifetime | Minutes, refreshed on use | Forever (the demo is short) |
| Explicit or automatic | Some providers cache automatically; some need you to mark cache breakpoints | Automatic |

The simulator's numbers are illustrative units. They show the *relative* effect of layout, not any provider's real prices.

### Layout rules

The rule of thumb: stable things first, changing things last.

| Do | Don't |
|----|-------|
| System prompt, then tool schemas, then history, then anything dynamic | Put the date, user name or request id in the system prompt |
| Serialise tools in a fixed order (`sort_keys=True`) | Build the tool list from a set or a plugin scan |
| Only append to history | Rewrite or redact early messages if you can avoid it |
| Compact rarely, in big steps | Re-summarise a little on every step: each one moves the cache boundary |

### Latency

Caching is one lever among several. Here is what each one saves.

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

The simulator walks the prompt block by block and finds the longest prefix it has seen before.

```python
for n in range(1, toks // BLOCK + 1):               # longest seen prefix, block by block
    if hash(prompt[: n * chars_per_block]) in self.seen:
        cached = n * BLOCK
    else:
        break
```

The `break` is the whole story. The first block that differs ends the match, and everything after it is a miss.

### Step 2: three layouts of one prompt

```python
"timestamp first":     [now, SYSTEM, tools_sorted, history]
"unstable tool order": [SYSTEM, tools_shuffled, history, now]
"stable prefix":       [SYSTEM, tools_sorted, history, now]
```

Each layout contains exactly the same text. Only the order differs. That makes the comparison fair.

### Output

```text
PART 1: one 8-step agent run, three prompt layouts (simulated provider, illustrative units)

  layout                 prompt tok cached tok hit rate    cost  sum TTFT
  timestamp first            19,848          0       0%   21.77    3582ms
  unstable tool order        19,848      7,424      37%   15.09    2691ms
  stable prefix              19,848     16,256      82%    7.14    1631ms

  editing one early tool result at step 7 (e.g. redaction or compaction): cached 1,792 of 2,934 tokens; everything after the edit is a miss
```

Same tokens, same agent. Moving one line gives about a third of the cost and half the waiting.

- **Timestamp first:** 0% hit rate. The first line changes every call, so nothing ever matches.
- **Unstable tool order:** 37%. It isn't zero only because some shuffles happen to repeat an earlier order. In a real plugin system the order can change on every deploy, or on every call.
- **Stable prefix:** 82%. Only the history growth and the timestamp at the end are new.
- **The edit at step 7** shows the same effect from the other side. Changing one early tool result leaves only the 1,792 tokens before it cached.

```text
PART 2: three independent tool calls the model asked for in one turn (real time)

  in series:   1.01s  (the sum)
  in parallel: 0.46s  (the slowest one)
  read-only result cache: first call 0.45s, repeat within TTL 0.01ms
```

Part 2 is measured in real time, not simulated. Running independent calls in parallel costs the time of the slowest one instead of the sum.

A rule for the result cache: only cache results of read-only tools, and give the cache a TTL. Caching `refund` would be a bug.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

Here is what to look up in each provider's docs.

| Provider feature | What to check in their docs |
|------------------|-----------------------------|
| Anthropic prompt caching | Explicit `cache_control` breakpoints, minimum length, cache lifetime, read and write pricing |
| OpenAI prompt caching | Automatic above a minimum length; `cached_tokens` in the usage object |
| Google Gemini context caching | Implicit and explicit caching, storage pricing |
| Self-hosted (vLLM) | Automatic prefix caching on the server |

Whatever the provider, do two things:

1. Read the cached-token count from the usage field of each response.
2. Track the hit rate per agent as a metric. A sudden drop means someone changed the prompt layout.

## Ship It

`outputs/skill-prompt-cache-audit.md` is a skill for auditing an agent's prompt assembly for cache-breakers and serial waits, using cached-token counts from real responses.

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
