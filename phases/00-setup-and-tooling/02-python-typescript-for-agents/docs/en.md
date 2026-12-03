# Python & TypeScript for Agents

> Agent code is mostly waiting: on models, on tools, on networks. The language features that matter are the ones that make waiting safe, typed, and concurrent.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only), TypeScript (Node 23.6+, no build step)
**Prerequisites:** Phase 0 · Your agent dev environment
**Time:** ~60 minutes

## Learning Objectives

- Model chat messages as typed data and validate them where JSON enters your program.
- Run many slow model or tool calls concurrently, with a concurrency limit and a timeout on each.
- Stream a reply token by token with generators, in Python and TypeScript.
- Read agent code in either language, because the patterns map one to one.

## The Problem

You don't need to know all of Python to build agents. You need four parts of it, and you need them cold. Most agent bugs live in exactly these four places:

1. **A bad message slips through.** One message with `role: "robot"` gets built, and the API rejects the whole request three calls later. The error points at the wrong place.
2. **Untrusted JSON is treated as trusted.** A model or a tool returns JSON, and your code uses it as if it already had the right shape.
3. **Calls run in the wrong way.** Five tool calls run one after another, so a 1-second task takes 5 seconds. Or they all run at once, one hangs, and the whole agent hangs with it.
4. **The user waits for nothing.** They stare at a blank screen for 8 seconds, because you waited for the full reply instead of streaming it.

Every framework in this course, and every SDK, is built from these four pieces. Learn them once here. After that, the rest of the curriculum is about agents, not language features.

## The Concept

The same four ideas exist in both languages. Only the spelling changes:

| Need | Python | TypeScript |
|------|--------|------------|
| A fixed set of values | `Literal["system", "user", …]` | `type Role = "system" \| "user" \| …` |
| A record type | `@dataclass(frozen=True)` | `interface Message { … }` |
| Validate untrusted JSON | `__post_init__` raises | a type guard `isMessage(x): x is Message` |
| Run calls concurrently | `asyncio.gather(...)` | `Promise.all(...)` |
| Limit calls in flight | `asyncio.Semaphore(n)` | N workers pulling from a queue |
| Timeout one call | `asyncio.wait_for(coro, t)` | `Promise.race([p, timeout])` |
| Stream values | generator: `yield` | async generator: `async function*` |

### Validate at the boundary, trust inside

JSON enters an agent from three places: your API responses, model outputs, and tool results. Parse and validate it **once**, at the moment it enters. Turn it into typed objects there.

After that point, your code can trust the types. Before it, nothing can be trusted. This is why the `robot` role from the problem list fails *at the door*, with a clear message, and not three calls later.

### Concurrency is about waiting, not computing

A model call is about 99% waiting on the network. `async` lets one thread wait on many calls at once. Two guards make that safe:

- **A limit** (`Semaphore`). Providers rate-limit you, and local servers queue requests. Never fire an unbounded number of calls.
- **A timeout per call.** One hung call must become an error *result*. It must not freeze the agent.

One detail to remember: `asyncio.gather` returns results in the order you passed the calls in, not in the order they finished. That matters when each result has to map back to a tool call.

### Streaming is a generator

A streaming API hands you pieces over time. A generator has exactly that shape. The caller pulls one piece, does something with it (prints it), and then pulls the next.

Lesson 06 builds a real SSE stream reader on top of this idea.

## Build It

Run both versions from the lesson's `code` folder:

```bash
cd code
python3 main.py
node main.ts        # same ideas in TypeScript, Node 23.6+ runs .ts directly
```

### Step 1: Typed messages

`Message` is a frozen dataclass, which means it can't change after you create it. Its `role` is a `Literal`.

`__post_init__` enforces two rules that a type checker alone can't. Types vanish at runtime, so the role must be checked again when the object is built. And `tool` messages must carry a `tool_call_id`, because that is how a result is matched back to its call.

### Step 2: JSON in and out

Two functions cross the boundary:

- `to_wire` drops empty optional fields. Providers reject `"tool_call_id": null` more often than you would expect.
- `from_wire` parses untrusted JSON and rebuilds `Message` objects. A bad role fails *here*, with a clear error:

```text
rejected bad input: role must be one of ('system', 'user', 'assistant', 'tool'), got 'robot'
```

### Step 3: Concurrency with a limit and timeouts

The demo makes four model calls that take about 1 second of waiting in total. Then it runs five more, with a limit of 3 in flight and a 1-second timeout, where one call hangs on purpose:

```text
3. four model calls, ~1s of waiting in total
    sequential: 1.06s   concurrent: 0.30s

   now all five, at most 3 in flight, 1s timeout each (one call hangs)
    finished in 1.30s, peak in flight: 3
    ok  summarize the doc    answer to 'summarize the doc'
    ...
    ERR hang forever         timed out after 1.0s
```

Two things to notice:

1. Concurrent is as slow as the *slowest* call, not the sum of all of them. That is 0.30s instead of 1.06s.
2. A call that would hang for 5 seconds is cut at 1 second and reported as an error. The other four still succeed.

### Step 4: Streaming with a generator

`stream_tokens` yields one word at a time. The demo prints each piece the moment it arrives, using `flush=True`. Without it, Python buffers the output and you would see everything at once at the end, which defeats the point.

In TypeScript, `async function*` plus `for await` does the same thing.

### Step 5: The TypeScript twin

`main.ts` uses only *erasable* TypeScript: types and interfaces, no `enum`. That means Node can run it by stripping the types, with no compiler.

Look at how the concurrency limit works there. N workers pull jobs from a shared index. This is the standard pattern when the language has no built-in semaphore.

### Run the tests

```bash
python3 -m unittest -v test_main
```

The suite checks:

- the round trip through JSON
- boundary validation
- a real speedup from concurrency
- the concurrency cap
- timeouts turning into results
- that generators are lazy

If Node 23.6+ is installed, it also runs `main.ts` and checks its output.

## Use It

In real projects, you will meet these same patterns under other names:

- **Pydantic** (`BaseModel`) is what most Python agent SDKs use for messages and tool arguments. It is boundary validation at scale.
- **Zod** plays the same role in TypeScript. The OpenAI and Vercel AI SDKs use it for tool schemas.
- **`asyncio.TaskGroup`** (Python 3.11+) is the structured-concurrency upgrade to `gather`. **anyio** and **trio** go further.
- **`p-limit`** is the common npm package for a TypeScript concurrency cap.
- Every major SDK exposes streaming as an iterator: `for chunk in stream:` in Python, and `for await (const chunk of stream)` in TypeScript.

## Ship It

`outputs/prompt-agent-code-review.md` is a review prompt. It checks any agent codebase for the four failure points from this lesson: unvalidated JSON, unbounded concurrency, missing timeouts, and non-streamed output.

## Exercises

1. **Easy.** Add `"developer"` as a valid role (some providers use it instead of `system`). What else in the code has to change?
2. **Medium.** Replace `asyncio.gather` with `asyncio.TaskGroup`. What happens to the other calls when one raises an exception you *didn't* catch?
3. **Medium.** Add retries to `call_one`: up to 2 retries on timeout, with 0.1s and 0.2s delays. Make sure a retry doesn't hold the semaphore while it sleeps.
4. **Hard.** Port `run_concurrent` to TypeScript with `AbortController`, so a timed-out call is actually cancelled instead of just ignored.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Boundary validation | "Parse, don't validate" | Turning untrusted JSON into typed objects the moment it enters your program |
| Coroutine | "async function" | A function that can pause while it waits, letting others run |
| Semaphore | "Concurrency limit" | A counter that lets at most N tasks into a section at once |
| Timeout | "Deadline" | A maximum wait after which a call is abandoned and reported as an error |
| Generator | "Lazy iterator" | A function that `yield`s values one at a time, on demand |

## Further Reading

- [Python docs, `asyncio` task functions (`gather`, `wait_for`, `TaskGroup`)](https://docs.python.org/3/library/asyncio-task.html)
- [Python docs, `typing.Literal` and dataclasses](https://docs.python.org/3/library/typing.html#typing.Literal)
- [Node.js docs, Running TypeScript natively](https://nodejs.org/en/learn/typescript/run-natively)
- [Pydantic documentation](https://docs.pydantic.dev/)
