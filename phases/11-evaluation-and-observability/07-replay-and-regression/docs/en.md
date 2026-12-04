# Replay and Regression

> Save the replies and tool results from a run, then replay them to see whether a code change handles the same inputs differently.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 11 · Trajectory evaluation; Phase 9 · Porting between frameworks; Phase 2 · Idempotency and side effects
**Time:** ~45 minutes

## Learning Objectives

- Record model calls (with a hash of each request) and tool results into a cassette file.
- Replay a cassette with no network and no side effects, keyed by call order for the model and by arguments for tools.
- Use strict replay to detect request drift, and lenient replay to find behavioural divergence in the agent's own code.
- Know what replay can't tell you, and when you need a live eval instead.

## The Problem

You clean up the code that turns a model's arguments into a refund request. The unit tests pass. A week later, someone asks why a $25.50 order received a $26 refund.

A full live eval takes 20 minutes in this example, costs money and gets slightly different model replies each time. If the amount changes, you still have to find out whether it was the model or your rounding code.

Keep one side of that comparison fixed. Give the new code the same model replies as the old code and inspect the arguments it sends to the refund tool.

## The Concept

| Mode | Model replies | Request check | Tool results | Use it for |
|------|---------------|---------------|--------------|------------|
| Record | live | — | live (side effects happen) | Creating cassettes from good runs |
| Strict replay | recorded, in order | request hash must match | recorded, by (tool, args) | Refactors that must not change prompts or context |
| Lenient replay | recorded, in order | ignored | recorded, by (tool, args) | Code changes between model and tools |
| Live eval (Lessons 1–5) | live | — | live or sandboxed | Prompt, model or behaviour changes |

A recording, often called a *cassette*, stores enough of the run to repeat the interaction.

- the task
- for each model call: a hash of the exact request (messages + tool schemas), and the reply
- for each tool call: the name, arguments and result

During replay, a tool lookup uses its name and arguments. Calling `issue_refund(amount=26)` won't find the result saved for `amount=25.5`. A missing recording exposes the change, and the replay wrapper has no reason to issue another refund.

## Build It

```bash
cd code
python3 main.py
```

The demo records three tasks using version 1 of a small refund agent. It then feeds those recordings to the original agent and to two changed versions.

### Step 1: record

```python
def rec_llm(messages, schemas):
    reply = llm(messages, schemas)
    cas.model_calls.append({"request": request_hash(messages, schemas), "reply": reply})
    return reply
```

Recording does call the underlying tools. In this offline demo that appends two refund entries to an in-memory list. A recorder wrapped around a production payment tool would perform its actual side effect.

### Step 2: replay

```python
if strict and request_hash(messages, schemas) != rec["request"]:
    raise ReplayError(f"request drift at model call {i}: what we send the model changed since recording")
```

Model replies come back in their recorded order. Tool results use a different key, `(name, sorted JSON args)`. If that key is missing, the replay returns an error string without calling the underlying tool.

### Step 3: three versions

```text
recorded 3 cassettes; real refunds issued while recording: 2

v1, strict replay:
  same      Refund A-1001
  same      Refund B-2002
  same      Status of Z-9

v2 prompt edit, strict replay:
  drift     Refund A-1001   request drift at model call 1: what we send the model changed since recording
  drift     Refund B-2002   request drift at model call 1: what we send the model changed since recording
  drift     Status of Z-9   request drift at model call 1: what we send the model changed since recording

v2 prompt edit, lenient replay:
  same      Refund A-1001
  same      Refund B-2002
  same      Status of Z-9

v3 refactor, lenient replay:
  diverged  Refund A-1001   step 2: recorded {"args": {"amount": 79.0, "order_id": "A-1001"}, ...}
                 now      {"args": {"amount": 79, "order_id": "A-1001"}, "result": "error: replay has no recorded result for issue_refund(...)", ...}
  diverged  Refund B-2002   step 2: recorded {"args": {"amount": 25.5, "order_id": "B-2002"}, ...}
                 now      {"args": {"amount": 26, "order_id": "B-2002"}, "result": "error: replay has no recorded result for issue_refund(...)", ...}
  same      Status of Z-9

real refunds issued during all replays: 0
```

Read the four comparisons in order.

1. **v1, strict.** The original version sends the same requests, receives the saved replies and reproduces its results. Replay adds no refund entries.
2. **v2, strict.** Adding “politely” to the system prompt changes the first request hash. That difference matters if your refactor was supposed to leave the prompt alone.
3. **v2, lenient.** The code can still process the saved replies. To find out whether the model would *give* different replies after the prompt edit, run a live eval as in Lessons 1–5.
4. **v3, lenient.** At step 2, `round(amount)` changes 25.5 to 26 on order B-2002. It also changes 79.0 to 79 on A-1001. Those last two values are numerically equal but serialize to different JSON strings. Decide whether to normalize them based on what the real tool accepts.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Tool | What it does |
|------|--------------|
| VCR.py, pytest-recording | Record and replay HTTP interactions, including model API calls |
| Framework test models (Agents SDK `ScriptedModel`, Pydantic AI `FunctionModel`, AutoGen replay client) | Script or replay model replies in tests (Phase 9) |
| Trace-based replay in observability platforms | Re-run a production trace's inputs against a new version |
| Phase 9 · Porting between frameworks | The same idea applied to a framework port |

Choose the comparison that matches the change under review.

1. Start with cassettes from 20–50 representative good runs. Production traces can supply examples when they're appropriate to retain.
2. Run strict replay on commits that should leave prompts and tool schemas unchanged.
3. Run lenient replay to spot a change in an action or its arguments on each commit.
4. Run live evaluations nightly or before release to see how the model responds to the current agent.

## Ship It

Use `outputs/skill-replay-regression.md` when adding replay to an agent's tests. It walks through the decisions below.

- what to record
- where cassettes live
- strict vs lenient modes per kind of change
- argument normalisation for tool replay
- how to refresh cassettes when behaviour is supposed to change

## Exercises

1. **Easy.** Normalise numbers in the tool replay key (`79` and `79.0` match). Re-run: which divergences remain?
2. **Medium.** Add a "refresh" command that re-records a cassette with the live model and prints a trajectory diff against the old one, for when a change is intended.
3. **Medium.** Make strict mode report *what* drifted: diff the recorded and current requests (store the full request in the cassette, not just its hash). What are the privacy implications of storing full prompts?
4. **Hard.** Record 10 runs of Phase 10's mini coding agent with a real model, then refactor its `edit_file` tool and use lenient replay to prove the refactor is behaviour-preserving.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Cassette | "Recording", "fixture" | A file of recorded model replies and tool results for one run |
| Replay | "Playback" | Re-running the agent with recorded replies instead of live calls |
| Request drift | "Prompt changed" | What's sent to the model differs from what was recorded |
| Strict replay | "Exact replay" | Replay that fails if any request differs |
| Lenient replay | "Behavioural replay" | Replay that serves recorded replies regardless of request, to test your own code |
| Regression | "It used to work" | A change that makes previously correct behaviour wrong |

## Further Reading

- [VCR.py documentation](https://vcrpy.readthedocs.io/)
- [pytest-recording](https://github.com/kiwicom/pytest-recording)
- [Martin Fowler, Self-testing code](https://martinfowler.com/bliki/SelfTestingCode.html)
- [Pydantic AI: testing with FunctionModel and TestModel](https://ai.pydantic.dev/testing/)
