# Role Design and Specialization

> Define what each agent receives, produces and may change so you can check a handoff before the next agent acts.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 8 · Lessons 2 and 3; Phase 1 · Lessons 5 and 7
**Time:** ~40 minutes

## Learning Objectives

- Write each role as a spec: goal, inputs, outputs with required fields, tools, side-effect permissions, done condition, revision limit.
- Lint a team for overlapping ownership, orphan outputs, missing inputs, vague goals, missing done conditions, excess privileges and unbounded loops.
- Generate each role's system prompt from its spec and its neighbours in the team.
- Check every role's output against its declared contract, and stop the pipeline when one is broken.

## The Problem

If you call one agent a researcher and another an editor, who owns the draft? Who approves it for publication? Neither title tells the runner what to wait for. Here are the kinds of mistakes that can follow.

- The editor rewrites the draft itself, and now two agents own the same document.
- The researcher produces SEO keywords nobody reads.
- The writer can publish, because it was given the publishing tool "just in case".
- The writer and editor send drafts back and forth forever.

Write each job down as data. Then you can catch a missing input or two agents claiming the same output before you spend a model call.

## The Concept

```
 brief ─► researcher ──research_notes──► writer ──draft──► editor ──edit_notes──┐
                │                          ▲                                      │
                └──────research_notes──────┼──────────────► fact_checker ◄────────┘
                                           └──edit_notes (≤ 2 rounds)   │
                                                                approval ▼
                                                                   publisher ──► published
```

Read the role spec as a set of questions you'd ask a new teammate. The answers also give the linter something concrete to check.

| Spec field | Answers | Linted for |
|------------|---------|------------|
| `goal` | What does success look like? | Vague words, too short to be specific |
| `inputs` | What does it need, from whom? | Inputs nobody produces |
| `outputs` (with fields) | What must it hand over? | Two owners of one artifact; outputs nobody uses |
| `tools` | What can it touch? | Side-effect tools it doesn't need |
| `done_when` | When does it stop? | Missing |
| `max_revisions` | How many rounds in a loop? | Loops without a limit |

Two design rules sit behind the table.

**Give each artifact one owner.** The writer produces the draft. The editor returns `edit_notes`, so a second draft can't silently replace the one the writer is still revising.

**Specialize by information and permission, not by adjective.** A good specialist has three things a generalist lacks (Lesson 1):

1. A narrower context: only the inputs it needs.
2. A narrower tool set.
3. A checkable output.

Calling someone an expert gives the runner no way to check any of those limits.

## Build It

```bash
cd code
python3 main.py
```

Run the linter and prompt generator offline. A scripted pipeline then produces two deliberately invalid outputs so you can see which checks belong at runtime.

### Step 1: roles as data

```python
Role("editor", "Check the draft against the brief and style guide; list required changes or approve.",
     ["draft", "brief"], {"edit_notes": ["changes", "approved"]}, [],
     "Either approved=true or a list of specific changes.", max_revisions=2)
```

Read it left to right: name, goal, inputs, outputs (with required fields), tools (none), done condition, revision limit.

### Step 2: lint the first draft of the team

```text
Lint: first draft of the team
  - overlap: 'draft' is produced by ['writer', 'editor']; one owner per artifact
  - orphan output: 'seo_keywords' from researcher is used by nobody
  - missing input: ['publisher'] need 'approval' but no role produces it
  - writer: vague goal 'Write the launch post.'
  - writer: has side-effect tool 'publish_post' it doesn't need for its outputs
  - editor: no done condition (when does it stop?)
  - editor: vague goal 'Make it good.'
  - loop: editor <-> writer with no revision limit
```

Follow the missing `approval`. The publisher needs it, but nobody produces it. Adding another sentence to the publisher's instructions would leave that dependency unresolved. The fixed team adds a `fact_checker` that owns the approval.

```text
Lint: revised team
  no problems
```

### Step 3: prompts from specs

```python
def system_prompt(role, team):
    lines = [f"You are the {role.name}. Goal: {role.goal}",
             "You receive: " + ", ".join(f"{i} (from {who_makes.get(i, 'the user')})" for i in role.inputs) + ".",
             "You must return JSON with: " + ...,
```

Here is the prompt generated for the editor:

```text
Generated system prompt for the editor (from its spec)
  | You are the editor. Goal: Check the draft against the brief and style guide; list required changes or approve.
  | You receive: draft (from writer), brief (from the user).
  | You must return JSON with: edit_notes {changes, approved} (used by writer, fact_checker).
  | Tools: none. Do not do other roles' work.
  | You are done when: Either approved=true or a list of specific changes.
  | At most 2 revision rounds; then return your best version and say what's unresolved.
```

Two things make this better than a persona:

- **It tells the editor who its work is for.** Knowing the fact-checker reads `edit_notes`, the editor has a reason to be specific.
- **It stays current.** Change the team, and every affected prompt updates, because the prompts are generated.

### Step 4: contracts at runtime

```text
Pipeline run with contract checks (scripted outputs)
  researcher    ok
  writer        ok
  editor        CONTRACT BROKEN: produced artifacts it doesn't own: ['draft']
  fact_checker  CONTRACT BROKEN: 'approval' missing fields ['unsupported_claims']
  publisher     not run: its input 'approval' failed its contract
```

The specs pass lint, but a model can still ignore them. Here:

- The editor rewrote the draft anyway.
- The fact-checker approved without listing what it checked.

The runner checks each handoff against the role's output spec (Phase 1 · Lesson 7). Both unexpected outputs fail before the publisher can act.

### Step 5: permissions follow the spec

```text
Permissions by role
  researcher    tools=['web_search']  side effects=-
  writer        tools=-  side effects=-
  editor        tools=-  side effects=-
  fact_checker  tools=-  side effects=-
  publisher     tools=['publish_post']  side effects=['publish_post']
```

The publisher is the team's only role with permission to act outside the pipeline, and it needs a passing approval before it runs.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Framework | Where the spec lives |
|-----------|---------------------|
| CrewAI | `role`, `goal`, `backstory` on agents; `expected_output` and `output_pydantic` on tasks |
| OpenAI Agents SDK | `instructions`, `tools`, `output_type`, `handoffs` per agent |
| LangGraph | Node functions with typed state in and out |
| Your own | A YAML or JSON file per team, linted in CI like any other config |

Store inputs, outputs, tools and completion conditions as data. Then the runner can enforce the same role contract that the prompt explains to the model.

## Ship It

`outputs/skill-agent-role-spec.md` is a skill for designing a team of roles. It covers:

- a spec template
- the lint rules
- prompt generation from specs
- runtime contract checks at every handoff
- least-privilege tools per role

## Exercises

1. **Easy.** Add an `seo` role that consumes `research_notes` and produces `seo_keywords` used by the writer. What does the lint say now?
2. **Medium.** Add a rule: every role's output fields must be mentioned in the done condition or the goal. Which revised roles fail it? Is the rule useful?
3. **Medium.** Make `check_output` also validate field types (lists vs strings vs booleans) from the spec. Which spec format change does that need?
4. **Hard.** Drive the revised team with a real model using the generated prompts and JSON output (Phase 1 · Lesson 6). Count contract breaks per role over 10 briefs, then tighten the prompts that break most.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Role spec | "Agent definition" | Goal, inputs, outputs, tools, permissions and stop condition for one agent, as data |
| Persona | "You are an expert…" | Tone and framing; not a contract |
| Artifact ownership | "Single writer" | Exactly one role may produce each artifact type |
| Orphan output | "Dead work" | Something a role produces that no other role or final output uses |
| Contract check | "Output validation" | Checking a role's output against its spec before the next role uses it |

## Further Reading

- [CrewAI, Agents and Tasks](https://docs.crewai.com/concepts/agents)
- [OpenAI Agents SDK, Agents](https://openai.github.io/openai-agents-python/agents/)
- [Anthropic, Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Cemri et al., Why Do Multi-Agent LLM Systems Fail? (2025)](https://arxiv.org/abs/2503.13657)
