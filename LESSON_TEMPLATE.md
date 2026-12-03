# Lesson Template

Copy this structure for every new lesson. A lesson goes **live** on the site the moment `docs/en.md` exists. So don't merge a half-written one.

This page has five parts: the folder layout, the code rules, the `docs/en.md` format, the `quiz.json` format, and a checklist to run before your PR.

## Folder

```text
phases/<NN-phase-id>/<NN-lesson-id>/
├── docs/en.md          the lesson (format below)
├── code/main.py        runnable implementation, stdlib-first, offline by default
├── code/test_main.py   unittest suite: 5+ tests, no network, no API keys
├── quiz.json           6 questions: 1–2 pre, 3 check, 1–2 post
└── outputs/            at least one artifact: skill-*.md or prompt-*.md
```

The folder ids must match `curriculum.json` exactly.

## Code rules

Each rule has a reason, so you can judge edge cases yourself.

- **Offline by default.** Use a scripted model: a function that replays fixed assistant messages. Then `python3 code/main.py` runs with no keys and no network.
- **Real model with two env vars.** Set `AGENT_BASE_URL` and `AGENT_MODEL` (and optionally `AGENT_API_KEY`). Any OpenAI-compatible `/chat/completions` endpoint works.
- **Inject the model.** Take `llm` as a parameter, so tests can pass a fake.
- **Standard library first.** If you need a package, add `code/requirements.txt` and say so in the lesson header.
- **Errors are observations.** A tool failure returns a string. It never crashes the loop. The model can then read the error and try again.
- **Never `eval` model output.** Treat tool arguments as untrusted input.
- **Python 3.10+.**

## How to write the lesson

The lesson reads like a blog post, not a reference page. Five habits make that work:

1. **Lead with the answer.** The motto line says the idea in one sentence.
2. **Say why before how.** Put a "Why:" line before each build step.
3. **Number the steps.** Use a numbered list for anything with more than two parts.
4. **Explain every output.** After each output block, add a short "How to read it" list.
5. **Keep real numbers.** Never invent output. If you didn't run it, don't show it.

## docs/en.md format

```markdown
# <Lesson Title>

> <One-line motto, the idea that sticks.>

**Type:** Build | Learn
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** <Phase N · Lesson title>, or None
**Time:** ~<minutes> minutes

## Learning Objectives

- 3–4 bullets that start with a verb: Implement…, Explain…, Measure…

## The Problem

A short story or a numbered list of one concrete failure the learner has hit or will hit. No theory yet.

## The Concept

Tables and short sections. Build the mental model before any code.
Use tables or SVG for diagrams (no ASCII art).
SVG files go in `docs/assets/` and are linked as `![what it shows](assets/name.svg)`.
The build copies them to the site, and `--check` fails on a missing one.

## Build It

Run-it-first command, then `### Step 1: …`, `### Step 2: …` walking through `code/main.py`.
Start each step with a "Why:" line. After each output, add a "How to read it" list.
Show real output. If you ran it against a real model, show what actually happened,
including failures. Those are the best teaching moments.
End with how to run the tests.

## Use It

How production frameworks do the same thing (a table works well).

## Ship It

What's in `outputs/` and how to use it.

## Exercises

1. **Easy.** …
2. **Medium.** …
3. **Medium.** …
4. **Hard.** …

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|

## Further Reading

- Primary sources first: papers, official docs.
```

The site parses the `# title`, the `>` motto, and the four `**Key:**` lines into the lesson header. Keep them exactly in this shape. It also reads the bullets under `## Learning Objectives`.

## quiz.json format

```json
{
  "lesson": "<lesson-id>",
  "title": "<Lesson Title>",
  "questions": [
    {
      "stage": "pre",
      "question": "…",
      "options": ["…", "…", "…", "…"],
      "correct": 1,
      "explanation": "Why the right answer is right, in one or two sentences."
    }
  ]
}
```

- `stage` is `pre` (asked before reading), `check` (during), or `post` (applied, after).
- `correct` is the zero-based index into `options`.

## Before you open a PR

Run these three commands from the repo root.

```bash
python3 scripts/test_lessons.py <your-lesson-id>   # your tests pass
node scripts/build.mjs                              # regenerates README, ROADMAP, phase pages, site data
node scripts/build.mjs --check                      # structure + quiz validation (same as CI)
```

Then commit the regenerated files together with your lesson.
