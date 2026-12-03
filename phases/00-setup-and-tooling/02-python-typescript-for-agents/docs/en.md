# Python and TypeScript for Agents

> Most agent code spends its time waiting for a model, a tool, or the network. These language features help you handle that waiting safely.

**Type:** Build
**Languages:** Python 3.10+ (standard library only), TypeScript (Node 23.6+, no build step)
**Prerequisites:** Phase 0 · Your agent dev environment
**Time:** ~60 minutes

## Learning Objectives

- Represent chat messages with clear types, and check data when it enters your program.
- Run model and tool calls at the same time without starting too many.
- Set a timeout for each call so one slow request cannot hold up the agent.
- Stream a response as it arrives, in both Python and TypeScript.

## The Problem

You do not need to learn every feature of Python or TypeScript before building an agent. Start with four common problems:

1. **A message has an invalid role.** Your code creates a message with `role: "robot"`. The API rejects it later, far away from the code that caused the problem.
2. **Your code trusts incoming JSON.** A model or tool returns data that looks right, but a field is missing or has the wrong type.
3. **Calls run too slowly or all at once.** Five one-second calls take about five seconds if you run them one by one. Running hundreds together can hit rate limits or overload your server.
4. **The user sees a blank screen.** Your app waits for the whole response even though the model could send the first piece much earlier.

These are not framework problems. They are basic programming problems. Once you understand the patterns, you will recognize them in every agent framework and SDK in this course.

## The Concept

The same patterns work in both languages. The syntax is different:

| Need | Python | TypeScript |
|------|--------|------------|
| Restrict a value to known options | `Literal["system", "user", …]` | `type Role = "system" \| "user" \| …` |
| Define a record | `@dataclass(frozen=True)` | `interface Message { … }` |
| Check incoming JSON | `__post_init__` | Type guard such as `isMessage(x)` |
| Run calls together | `asyncio.gather(...)` | `Promise.all(...)` |
| Limit concurrent calls | `asyncio.Semaphore(n)` | A fixed number of workers reading a queue |
| Set a timeout | `asyncio.wait_for(coro, t)` | `Promise.race([p, timeout])` |
| Produce values gradually | `yield` in a generator | `async function*` |

### Check data when it enters

Your agent receives JSON from APIs, models, and tools. Treat all of it as untrusted. Check its shape at the boundary, then convert it into a typed object.

After that check, the rest of your code can work with the known type. If a message has an invalid role, reject it immediately instead of letting the problem appear several calls later.

### Run waiting tasks concurrently

Model calls usually spend most of their time waiting for a network response. Async code lets other work continue while one call waits.

Use two safeguards:

- **A concurrency limit.** A semaphore lets only a fixed number of calls run at once. This helps you respect provider limits and avoid overloading a local model server.
- **A timeout for each call.** If one request gets stuck, stop waiting for it and report an error. Do not let it block the whole agent.

One detail matters when you use `asyncio.gather`: results come back in the same order as the input calls, not the order in which the calls finish. Keep that in mind when matching results to tool calls.

### Stream the response

A streaming API sends a response in pieces. A generator gives you a simple way to handle those pieces: read one, display it, then read the next.

Python uses `yield`. TypeScript uses an async generator and `for await`. In Lesson 06, you will use this idea to read a real server-sent events (SSE) stream.

## Build It

Run both examples from this lesson's `code` folder:

```bash
cd code
python3 main.py
node main.ts        # Node 23.6+ can run .ts files directly
```

### 1. Create typed messages

The `Message` class is a frozen dataclass, so its fields cannot be changed after it is created. Its `role` field uses `Literal` to describe the allowed values.

Python type hints do not enforce types at runtime. That is why `__post_init__` checks the values when a message is created. It also checks that a `tool` message includes `tool_call_id`, which links the result to the original tool call.

### 2. Convert JSON safely

Two functions handle the JSON boundary:

- `to_wire` converts a message to the API format and leaves out optional fields that are empty. Some providers reject a field such as `tool_call_id` when its value is `null`.
- `from_wire` reads untrusted JSON and builds validated `Message` objects.

If the input contains an invalid role, it fails here with a useful error:

```text
rejected bad input: role must be one of ('system', 'user', 'assistant', 'tool'), got 'robot'
```

### 3. Run calls with a limit and timeout

The demo first runs four calls that each wait for 0.20 to 0.30 seconds. It compares sequential execution with concurrent execution. It then runs five calls with a maximum of three in flight and a one-second timeout. One call is designed to hang:

```text
3. four model calls, ~1s of waiting in total
    sequential: 1.06s   concurrent: 0.30s

   now all five, at most 3 in flight, 1s timeout each (one call hangs)
    finished in 1.30s, peak in flight: 3
    ok  summarize the doc    answer to 'summarize the doc'
    ...
    ERR hang forever         timed out after 1.0s
```

Notice two things:

1. The concurrent run takes about as long as the slowest call, rather than the sum of all calls: 0.30 seconds instead of 1.06 seconds.
2. The hanging call is reported as a timeout after one second. The other calls can still finish.

### 4. Stream values with a generator

`stream_tokens` yields one word at a time. The demo prints each word as soon as it arrives. It uses `flush=True` so Python does not hold the output in a buffer and display it all at once.

The TypeScript example uses `async function*` and `for await` to do the same job.

### 5. Compare the TypeScript version

`main.ts` uses TypeScript features that Node can remove at runtime, such as types and interfaces. It does not use `enum` or require a separate compile step.

Look at its concurrency limit. A fixed number of workers take jobs from a shared index. In this example a TypeScript timeout ends the wait, but the underlying operation can keep running. For a network request, pass an `AbortSignal` to a client that supports cancellation. This is a common way to limit concurrency when the language does not provide a built-in semaphore.

### Run the tests

```bash
python3 -m unittest -v test_main
```

The tests check JSON conversion, input validation, concurrency speedup, the concurrency limit, timeout handling, and lazy generator behavior. If Node 23.6+ is installed, the suite also runs `main.ts` and checks its output.

## Use It

- **Pydantic** uses Python models to validate data, including message and tool arguments.
- **Zod** provides a similar approach in TypeScript. The OpenAI and Vercel AI SDKs use it for schemas.
- **`asyncio.TaskGroup`** (Python 3.11+) provides structured concurrency. Libraries such as **anyio** and **trio** offer related tools.
- **`p-limit`** is a popular npm package for limiting concurrent TypeScript work.
- Most SDKs expose streaming as an iterator: `for chunk in stream:` in Python or `for await (const chunk of stream)` in TypeScript.

## Ship It

`outputs/prompt-agent-code-review.md` contains a review prompt you can use with a coding agent. It checks for the four problems in this lesson: unchecked JSON, unlimited concurrent work, missing timeouts, and responses that are not streamed.

## Exercises

1. **Easy.** Add `developer` as an allowed role. Some providers use it instead of `system`. What else in the code needs to change?
2. **Medium.** Replace `asyncio.gather` with `asyncio.TaskGroup`. What happens to the other calls if one raises an exception that you do not catch?
3. **Medium.** Add up to two retries to `call_one` when it times out. Wait 0.1 seconds before the first retry and 0.2 seconds before the second. Make sure the call does not hold the semaphore while it sleeps.
4. **Hard.** Port `run_concurrent` to TypeScript with `AbortController`. Make sure a timed-out request is cancelled, not just ignored.

## Key Terms

| Term | In simple words |
|------|-----------------|
| Boundary validation | Checking untrusted JSON and turning it into a typed object as soon as it enters your program |
| Coroutine | An async function that can pause while it waits, allowing other work to run |
| Semaphore | A counter that limits how many tasks can enter a section at the same time |
| Timeout | The maximum time you will wait for a call before reporting an error |
| Generator | A function that returns values one at a time when the caller asks for them |

## Further Reading

- [Python docs: asyncio tasks (`gather`, `wait_for`, and `TaskGroup`)](https://docs.python.org/3/library/asyncio-task.html)
- [Python docs: `typing.Literal` and dataclasses](https://docs.python.org/3/library/typing.html#typing.Literal)
- [Node.js: Running TypeScript natively](https://nodejs.org/en/learn/typescript/run-natively)
- [Pydantic documentation](https://docs.pydantic.dev/)