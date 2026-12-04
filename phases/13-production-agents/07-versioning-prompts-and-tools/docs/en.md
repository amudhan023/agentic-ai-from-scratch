# Versioning Prompts and Tools

> Record the exact prompt, model and tool versions for a release so you can test a change and restore the combination that worked.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 2 · Tool schemas from first principles; Phase 11 · Replay and regression
**Time:** ~40 minutes

## Learning Objectives

- Identify prompts by content hash and assign tool schemas a major, minor or patch version from their differences.
- Define a release manifest that pins the model, prompt and tool versions and can identify a run.
- Check that recorded tool calls still validate and that the candidate passes the eval comparison.
- Roll back by pointing new runs to a previous release.

## The Problem

A support engineer is trying to explain two regressions from the same week.

1. On Tuesday, someone changed “Always cite the policy clause you rely on” to “Be concise” in the refund prompt.
2. On Wednesday, the `refund` tool switched from euros to integer cents.
3. On Thursday, support sees replies with no policy citation and in-flight runs failing with “missing argument.”

The prompt lives in a Python string and the schema lives in a decorator. Neither has a version attached to the affected runs. Looking at today's source doesn't reveal which combination an earlier request used.

Give a run enough identifying information to reconstruct its behavior. Start with the model, prompt and tool schemas. If your service changes sampling settings too, include those in its release records.

## The Concept

### What's versioned

| Artifact | Identity | Version |
|----------|----------|---------|
| Prompt | Content hash `p-714f6d4137` | The hash itself; any edit is a new prompt |
| Tool schema | Name | Semver, computed from the diff with the previous version |
| Model | Provider's dated model id | Pinned; never "latest" in production |
| Release | Hash of model + prompt + tool versions | `rel-e9c7c8552b`; every run records it |

The release manifest lists the exact versions that go together. Promoting or rolling back that manifest changes the combination as a unit.

### Schema diffs become semver

Read a semantic version as major.minor.patch. To choose the bump, start with an old call. Would the proposed schema still accept its arguments? Requiring a new argument, for example, breaks a caller that had no reason to send it.

| Change | Bump | Why |
|--------|------|-----|
| Parameter removed or renamed, type changed, became required, enum narrowed, new required parameter, tool renamed | **major** | Calls that worked before now fail |
| New optional parameter, enum widened, parameter became optional | minor | Old calls still work; new ones can do more |
| Description changed | patch | Calls still validate, but the model may behave differently: still run evals |

A description edit earns a patch bump because old arguments still validate. The model reads that description when choosing a tool, though, so run the behavior tests even for this small schema change.

### Two gates before promotion

Validate examples of yesterday's calls, then evaluate the behavior of the candidate agent. These checks answer different release questions.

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

Compare the parameter names, types, required fields and allowed values. Collect the reason for each change. If one edit is minor and another is major, the major change determines the new version.

```python
for name in op.keys() - np_.keys():
    reasons.append(("major", f"removed parameter `{name}`"))
for name in np_.keys() - op.keys():
    reasons.append(("major" if name in nreq else "minor", f"added ... parameter `{name}`"))
...
bump = max(levels, key={"none": 0, "patch": 1, "minor": 2, "major": 3}.get)
```

### Step 2: releases are manifests

Hash the model ID, prompt ID and sorted tool-version mapping to identify the release. Two manifests that differ only in their notes get the same release ID.

```python
manifest = {"model": "model-x-2026-06", "prompt": "p-714f6d4137", "tools": {"refund": "1.1.0"}}
rid = "rel-" + digest(manifest)          # same contents, same id; notes don't count
```

### Step 3: gate, promote, roll back

A scripted stand-in makes the prompt comparison easy to inspect. Its behavior depends on two instructions in the prompt.

- It cites a clause only if told to.
- It promises delivery dates unless told not to.

The script makes that relationship repeatable. For a live release, test the pinned model against your own eval suite as in Phases 11 and 15.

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

Start at the live release, follow the three candidates, then look at the rollback.

1. The schema differences produce versions 1.0.1, 1.1.0 and 2.0.0. The report lists a reason for each bump.
2. Candidate `rel-e9c7c8552b` passes both checks and becomes live.
3. None of the three recorded calls validates for `rel-ce4cf34d6f`, so promotion stops.
4. The eval score for `rel-5d72cbae83` drops to 33%, so promotion stops there too.
5. Rollback points new runs back to `rel-228266b7f9` using the existing manifest.

Compare the two blocked releases to see why one check wouldn't have been enough.

- Tool version 2.0.0 passes the eval tasks, which don't exercise the old refund arguments. Replay catches all three incompatible calls without executing them.
- The “be concise” prompt keeps the old schemas, so replay accepts the recorded calls. The behavior tests catch the missing clause citations and the promised delivery date.

An early baseline scored 67% because the scripted model looked for lowercase “never promise” while the prompt used “Never promise.” Run a known-good release through the gate first so you can distinguish a broken grader from a broken release.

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

Record the release ID when a durable run begins. On restart, load its original manifest, or migrate it explicitly. If you silently switch schemas halfway through, replay may interpret a saved call differently.

## Ship It

Use `outputs/skill-agent-release-gate.md` to review a change. Record its versions, replay results, eval comparison and the manifest to restore if the release causes trouble.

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
