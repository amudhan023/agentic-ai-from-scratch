# From Notebook to Service

> The agent loop doesn't change when it goes to production. Everything around it does: input you don't trust, traffic you don't control, runs that take too long, and a platform that restarts you whenever it likes.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 3 · The agent loop in 120 lines; Phase 0 · Calling an LLM over raw HTTP
**Time:** ~45 minutes

## Learning Objectives

- Put an agent behind an HTTP API with asynchronous runs: `POST` returns `202` and a run id; `GET` polls the status.
- Validate every request and return a `400` with a reason. Bound the work with a worker pool and a queue, and shed load with `503` + `Retry-After`.
- Give every run a deadline, make retries safe with an `Idempotency-Key`, and write structured logs with a request id.
- Add health and readiness endpoints, and shut down gracefully: stop accepting, finish what's running.

## The Problem

In a notebook, the agent is one line:

```python
answer = run_agent("What is our refund window?")
```

So the first deploy is easy. You wrap it in a web framework, add one route, and ship:

```python
return run_agent(request.json["task"])
```

It works in the demo. Then real traffic arrives, and four things go wrong.

1. **Long runs hit a timeout.** A run takes 40 seconds. The load balancer gives up at 30. The client retries, and now two runs do the same work.
2. **A missing field crashes the request.** Someone posts `{"prompt": ...}` instead of `{"task": ...}`. The traceback goes back to them as a 500.
3. **A burst starts too many runs.** Fifty requests arrive at once. Each run calls a model. You hit the provider's rate limit with fifty runs in flight.
4. **Deploys cut runs off.** The platform ships a new version and sends your process `SIGTERM`. A run dies halfway through a refund.

None of these bugs is in the agent. They are all in the service around it. This lesson builds that service.

## The Concept

### Why runs should be asynchronous

The fix for most of the problems above is one design choice: don't make the client wait for the answer. Return a run id right away, and let the client check back.

| | `POST` returns the answer | `POST` returns `202` + run id |
|-|---------------------------|-------------------------------|
| Long runs | Hit proxy and client timeouts | Fine: the client polls (or streams, Phase 14) |
| Client retries | Start duplicate runs | `Idempotency-Key` returns the same run |
| Overload | Requests pile up in threads | Bounded queue; extra requests get `503` + `Retry-After` |
| Status | Gone if the connection drops | `GET /v1/runs/{id}` any time |

### The checklist

Each concern gets one small mechanism. Here is the whole list, with the HTTP status code each one uses.

| Concern | Here | Status code |
|---------|------|-------------|
| Malformed or invalid input | Check JSON, types, ranges and unknown fields | 400 |
| Oversized body | `Content-Length` cap | 413 |
| Overload | Worker pool + bounded queue (a semaphore) | 503 + `Retry-After` |
| Duplicate submissions | `Idempotency-Key` → existing run | 200 with `idempotent_replay` |
| Runaway runs | A deadline per run, checked between steps | run ends `timeout` |
| One run crashes | Caught per run, so the slot is released | run ends `failed` |
| Tracing a request | `X-Request-Id`, structured JSON logs | — |
| Platform probes | `/healthz` (alive), `/readyz` (should get traffic) | 200 / 503 |
| Deploys | Stop accepting, drain in-flight runs, then exit | 503 while draining |

### Liveness vs readiness

These two probes sound alike, but they answer different questions.

- `/healthz` says "don't restart me."
- `/readyz` says "send me traffic."

While the service drains for a deploy, it is alive but not ready. The load balancer sees `/readyz` fail and stops routing to it. Then the service can finish its runs and exit without new work arriving.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: keep the agent a plain function

`run_agent(task, llm, tools, max_steps, deadline)` knows nothing about HTTP. The service calls it from a worker thread.

Why do it this way?

- You can test the agent on its own.
- You can swap the thread pool for a queue (Lesson 3) or durable execution (Lesson 2) later, without touching the agent.

### Step 2: validate, then admit

Every request goes through two gates. First, is the input valid? Second, is there room to run it?

```python
if not isinstance(task, str) or not task.strip():
    return 400, {"error": "`task` must be a non-empty string"}, {}
...
if not self.slots.acquire(blocking=False):          # workers + queue slots
    return 503, {"error": "busy: ..."}, {"Retry-After": "2"}
accepted = {"id": run.id, "status": "queued"}       # snapshot before the worker can change it
self.pool.submit(self._execute, run)
return 202, accepted, {"Location": f"/v1/runs/{run.id}"}
```

The semaphore counts running runs *and* waiting runs. When it is full, the service says no right away. A client can retry that. The alternative is to queue work the service will never get to.

One line in this snippet fixed a real bug. The first version returned `run.status` after submitting the job. A fast run had already finished by then, so the `202` said `"succeeded"`. The `accepted` snapshot is taken before the worker can touch the run.

### Step 3: deadlines and failures

The worker wraps every run in `try/finally`.

- A crash marks that run `failed`.
- The slot is always released, so one bad run can't use up capacity.
- The deadline is checked between steps.

### Step 4: shutdown

```python
def shutdown(self):
    self.accepting = False                  # new POSTs get 503, /readyz says draining
    self.pool.shutdown(wait=True)           # in-flight runs finish
```

The order matters. Stop accepting first, then wait for what is already running.

### Output

```text
bad requests get a 400 and a reason
  POST invalid JSON                  400  {"error": "invalid JSON: Expecting property name enclosed in double quotes"}
  POST missing task                  400  {"error": "`task` must be a non-empty string"}
  POST max_steps=500                 400  {"error": "`max_steps` must be an integer from 1 to 20"}
  POST unknown field                 400  {"error": "unknown field(s): temperature"}

async run: 202, then poll
  POST /v1/runs                      202  {"id": "run_f83775637d", "status": "queued"}  Location: /v1/runs/run_f83775637d
  GET  /v1/runs/run_f83775637d   succeeded  steps=2  answer="Answer for 'What is our refund window?': found 26 chars of context"
  POST again, same Idempotency-Key   200  {"id": "run_f83775637d", "status": "succeeded", "idempotent_replay": true}

overload: 2 workers + 2 queue slots, 6 slow requests at once
  status codes: [202, 202, 202, 202, 503, 503]  (503s carry Retry-After: ['2', '2'])
  accepted runs ended as: ['timeout', 'timeout', 'timeout', 'timeout']  (each slow tool call takes 1.5s; the deadline is 1.0s)

graceful shutdown
  in-flight run finished before shutdown returned: timeout after 1.51s
  POST after shutdown                503  {"error": "shutting down"}
  GET /readyz after shutdown         503  {"status": "draining"}
```

How to read it:

1. **Bad input** gets a `400` and a reason, never a traceback.
2. **The async run** returns `202` with a `Location` header. Polling that URL shows the result.
3. **The repeated POST** with the same `Idempotency-Key` returns the same run, not a new one.
4. **Overload.** Two workers plus two queue slots means four requests fit. The last two get `503` with `Retry-After`.
5. **Shutdown.** The in-flight run finishes first. After that, new requests get `503` and `/readyz` says `draining`.

Look at "timeout after 1.51s" with a 1.0s deadline. The deadline is checked *between* steps, so it can't interrupt a tool call that is already blocking.

That tells you what a deadline is: it limits the number of steps, not the time inside one. Each tool still needs its own timeout (the sandbox in Phase 12 had one), and the model call needs an HTTP timeout.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

This lesson uses the standard library so you can see every part. In production you swap each part for a stronger one.

| Concern | Here | Typical production stack |
|---------|------|--------------------------|
| HTTP server | `http.server.ThreadingHTTPServer` | FastAPI/Starlette on uvicorn, or a Node server |
| Worker pool | `ThreadPoolExecutor` + semaphore | A queue and separate workers (Lesson 3) |
| Run state | A dict in memory | Postgres or Redis, so it survives restarts (Lesson 2) |
| Probes | `/healthz`, `/readyz` | Kubernetes liveness and readiness probes |
| Idempotency | In-memory key map | A unique constraint on the key in the database, with expiry |
| Status updates | Polling | Server-sent events or websockets (Phase 14) |

Everything held in memory here disappears on restart. That is the problem Lesson 2 fixes.

## Ship It

`outputs/skill-agent-service-review.md` is a skill for reviewing an agent's HTTP service against this lesson's checklist: validation, admission control, deadlines, idempotency, probes, logs and shutdown.

## Exercises

1. **Easy.** Add `DELETE /v1/runs/{id}` to cancel a run. Where does the agent loop check for cancellation, and what happens to a tool call already in progress?
2. **Medium.** Add per-caller quotas: an `X-Api-Key` header, at most 2 concurrent runs per key, `429` beyond that.
3. **Medium.** Give each tool call a hard timeout by running tools in a separate thread with `future.result(timeout=...)`. What happens to the thread after the timeout?
4. **Hard.** Run two copies of the service behind a tiny round-robin proxy. Which features break (idempotency, `GET` by id)? What would you need to share between them?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Asynchronous run | "Background job" | The request returns a run id at once; the work continues and is polled or streamed |
| Admission control | "Rate limiting" | Deciding at the door whether to accept work, based on capacity |
| Load shedding | "503s" | Refusing work you can't do soon, with a hint about when to retry |
| Idempotency key | "Dedup key" | A client-chosen key that makes a retried request return the original result |
| Readiness | "Health check" | Whether an instance should receive traffic now, distinct from whether it's alive |
| Graceful shutdown | "Draining" | Stop accepting, finish in-flight work, then exit |

## Further Reading

- [Stripe, Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [Kubernetes, Liveness, readiness and startup probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [MDN, 202 Accepted](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/202)
- [The Twelve-Factor App, Disposability](https://12factor.net/disposability)
