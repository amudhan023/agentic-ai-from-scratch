# Versioning Prompts and Tools

> A prompt is code that ships without a compiler. Give it a version, pin it in a release, and don't promote it until yesterday's real traffic and your eval suite both say it still works.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 2 · Tool schemas from first principles; Phase 11 · Replay and regression
**Time:** ~40 minutes

## Learning Objectives

- Store prompts and tool schemas by content hash, and compute a tool's version (major, minor, patch) from a diff of its schema.
- Define an agent **release**: a manifest pinning the model, prompt and tool versions, recorded on every run.
- Gate promotion on two checks: recorded production tool calls must still validate, and the eval suite must not regress.
- Roll back by moving one pointer.

## The Problem

Here is a normal week.

1. **Tuesday.** Someone tidies the refunds prompt. "Be concise" replaces "Always cite the policy clause you rely on".
2. **Wednesday.** Someone changes the `refund` tool to take integer cents instead of euros.
3. **Thursday.** Support asks two questions. Why did refunds stop citing policy? Why did a few in-flight runs crash with "missing argument"?

Nobody can say which prompt and which tool schema a given run used. Neither had a version. The prompt lived in a Python string, and the schema in a decorator.

An agent has more moving parts than a normal service: the model, the prompt, every tool schema, the sampling settings. Any one of them can change behaviour. For every run, you need to know exactly which combination produced it.

## The Concept

### What's versioned

| Artifact | Identity | Version |
|----------|----------|---------|
| Prompt | Content hash `p-714f6d4137` | The hash itself; any edit is a new prompt |
| Tool schema | Name | Semver, computed from the diff with the previous version |
| Model | Provider's dated model id | Pinned; never "latest" in production |
| Release | Hash of model + prompt + tool versions | `rel-e9c7c8552b`; every run records it |

A **release** is the unit you deploy and roll back. It is just a manifest that pins the other three.

### Schema diffs become semver

Semver means major.minor.patch. The rule is simple: a bump is *major* when calls that worked before now fail. The lesson computes the bump from the schema diff, so nobody has to guess.

| Change | Bump | Why |
|--------|------|-----|
| Parameter removed or renamed, type changed, became required, enum narrowed, new required parameter, tool renamed | **major** | Calls that worked before now fail |
| New optional parameter, enum widened, parameter became optional | minor | Old calls still work; new ones can do more |
| Description changed | patch | Calls still validate, but the model may behave differently: still run evals |

Description changes are only "patch" for the schema. For the *model*, a description is part of the prompt, and it can change which tool the model picks.

### Two gates before promotion

Each gate catches a problem the other can't see.

| Gate | Catches |
|------|---------|
| **Replay**: validate recorded production tool calls against the new schemas | Breaking schema changes, including ones your eval suite doesn't exercise |
| **Evals**: score at least as well as the live release | Behaviour changes: a prompt edit that drops a rule |

## Build It

```bash
cd code
python3 main.py
```

### Step 1: diff a schema

Compare the old and new parameters. Every difference gets a level. The biggest level wins.

```python
for name in op.keys() - np_.keys():
    reasons.append(("major", f"removed parameter `{name}`"))
for name in np_.keys() - op.keys():
    reasons.append(("major" if name in nreq else "minor", f"added ... parameter `{name}`"))
...
bump = max(levels, key={"none": 0, "patch": 1, "minor": 2, "major": 3}.get)
```

### Step 2: releases are manifests

A release id is a hash of the manifest. Same contents give the same id. Notes don't count.

```python
manifest = {"model": "model-x-2026-06", "prompt": "p-714f6d4137", "tools": {"refund": "1.1.0"}}
rid = "rel-" + digest(manifest)          # same contents, same id; notes don't count
```

### Step 3: gate, promote, roll back

The demo's eval suite uses a stand-in model that follows the prompt literally:

- It cites a clause only if told to.
- It promises delivery dates unless told not to.

That keeps prompt edits deterministic for the demo. Your real gate runs your real eval suite against the real model (Phase 11, Phase 15).

### Output

```text
live: rel-228266b7f9  refund 1.0.0  prompt p-714f6d4137  eval 100%

tool changes, versioned by diff:
  reword the description                             -> 1.0.1 (patch)
      patch: tool description changed
  add optional `notify`, accept reason=wrong_item    -> 1.1.0 (minor)
      minor: added optional parameter `notify`
      minor: `reason` now also accepts ['wrong_item']
  switch to integer cents, make `reason` required    -> 2.0.0 (major)
      major: removed parameter `amount`
      major: added required parameter `amount_cents`
      major: `reason` became required

candidate releases:
  rel-e9c7c8552b refund 1.1.0, same prompt            replay: 3/3 calls valid  eval 100%  -> PROMOTE
  rel-ce4cf34d6f refund 2.0.0, same prompt            replay: 0/3 calls valid  eval 100%  -> BLOCK
      breaks: refund({"order_id": "991", "amount": 40.0, "reason": "damaged"}): missing `amount_cents`
      ...
  rel-5d72cbae83 refund 1.1.0, 'be concise' prompt    replay: 3/3 calls valid  eval 33%  -> BLOCK

live now: rel-e9c7c8552b  manifest: {"model": "model-x-2026-06", "prompt": "p-714f6d4137", "tools": {"refund": "1.1.0"}, "notes": ""}
rollback -> live: rel-228266b7f9
```

How to read it:

1. **The three tool changes** get 1.0.1, 1.1.0 and 2.0.0. Each is computed from the diff, with the reasons listed.
2. **`rel-e9c7c8552b`** passes both gates, so it is promoted.
3. **`rel-ce4cf34d6f`** is blocked by replay (0 of 3 calls valid).
4. **`rel-5d72cbae83`** is blocked by the evals (33%).
5. **Rollback** moves the pointer back to `rel-228266b7f9`. Nothing is rebuilt.

Each gate caught what the other couldn't:

- **The 2.0.0 tool passed every eval,** because the eval tasks never call `refund` with the old arguments. Replay caught it: none of yesterday's three real calls would validate.
- **The "be concise" prompt passed replay,** because the schemas didn't change. The evals caught it: no more clause citations, and a promised delivery date.

A first run of this demo scored the *original* prompt at 67%. The stand-in model checked for "never promise" case-sensitively, but the prompt says "Never promise". It is a good reminder: check your evals against a known-good baseline before you trust them as a gate.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Concern | Here | Production |
|---------|------|------------|
| Prompt storage | Hash → text | Prompts in the repo, reviewed like code; or a prompt registry (Langfuse, LangSmith, PromptLayer) with versions and labels |
| Schema compatibility | `diff_tool` | The same rules as API versioning; `oasdiff` for OpenAPI; schema registries |
| Release manifest | Dict + hash | A config file deployed with the service; feature flags choosing the release |
| Replay | Recorded calls | Sampled production traces (Phase 11 · Replay and regression) |
| Rollback | Pointer | Flip the flag or redeploy the previous manifest; in-flight runs keep their pinned release |

**In-flight runs keep their release.** A durable run (Lesson 2) that started on `rel-228266b7f9` must finish on it, or be migrated on purpose. Otherwise replay meets a different schema halfway through.

## Ship It

`outputs/skill-agent-release-gate.md` is a skill for reviewing an agent change before release: what was versioned, the semver of each schema change, replay against recorded calls, the eval comparison, and the rollback plan.

## Exercises

1. **Easy.** Extend `validate_call` to report *all* errors per call, not just the first. Order 17 breaks two ways under 2.0.0.
2. **Medium.** Support a deprecation period for a major change: serve 2.0.0 to new runs, keep accepting 1.x arguments for two weeks by translating `amount` into `amount_cents`, and log every translation.
3. **Medium.** Add a diff for prompts that isn't just a hash: show the changed sentences, and flag removed lines that contain "always", "never" or "must" for extra review.
4. **Hard.** Make the eval gate statistical. Run each eval task 10 times against a real model for both the live release and the candidate, and block only when the candidate is worse with 95% confidence.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Content hash | "Prompt id" | An identifier computed from the text, so the same text always has the same id |
| Semantic versioning | "Semver" | major.minor.patch, where major means existing callers can break |
| Release manifest | "Agent version" | The pinned model, prompt and tool versions that define one deployable agent |
| Replay check | "Backward compatibility test" | Validating recorded real calls against new schemas |
| Eval gate | "Regression test" | Refusing a release that scores below the live one |

## Further Reading

- [Semantic Versioning 2.0.0](https://semver.org/)
- [Google AIP-180, Backwards compatibility](https://google.aip.dev/180)
- [Langfuse, Prompt management](https://langfuse.com/docs/prompts/get-started)
- [Anthropic, Models overview (pinned model versions and aliases)](https://docs.anthropic.com/en/docs/about-claude/models/overview)
