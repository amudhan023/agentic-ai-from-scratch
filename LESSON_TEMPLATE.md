# Lesson Template

Use this structure when writing or rewriting a lesson. A lesson goes live as soon as `docs/en.md` exists, so do not publish a placeholder or an unfinished draft.

The goal is to teach the topic in clear, conversational English without losing technical depth.

## Folder structure

```text
phases/<NN-phase-id>/<NN-lesson-id>/
├── docs/en.md          the lesson
├── code/main.py        runnable implementation
├── code/test_main.py   offline unit tests
├── quiz.json           lesson questions
└── outputs/            useful artifacts, such as prompts or skills
```

Folder IDs must match `curriculum.json` exactly.

## Writing style

Read `STYLE_GUIDE.md` before writing. In short:

- Write like a helpful engineer explaining something to a teammate.
- Use simple words and short paragraphs.
- Start with a real problem the learner can picture.
- Explain the idea before introducing implementation details.
- Introduce technical terms in plain English.
- Walk through code step by step.
- Explain what the output means.
- Keep the real engineering detail: edge cases, trade-offs, failure handling, and security.
- Avoid stiff, academic, promotional, or overly dramatic language.

Do not remove useful details just to make a lesson shorter. Make the explanation easier to follow.

## Code rules

- **Offline by default.** Use a scripted model so the lesson runs without API keys or network access.
- **Inject the model.** Pass the model as a dependency so tests can use a fake.
- **Standard library first.** If a package is needed, add `code/requirements.txt` and explain why.
- **Treat model output as untrusted input.** Validate tool names and arguments. Never use `eval` on model output.
- **Keep failures understandable.** Where appropriate, return tool failures as observations the agent can use.
- **Python 3.10+.**
- Preserve existing code and behavior when rewriting lesson prose.

## Required `docs/en.md` structure

```markdown
# <Lesson Title>

> <One clear sentence that explains the main idea.>

**Type:** Build | Learn
**Languages:** <languages and version>
**Prerequisites:** <previous lessons, or None>
**Time:** ~<minutes> minutes

## Learning Objectives

- 3–4 clear objectives that start with an action verb.

## The Problem

Start with a practical situation. What are we trying to solve? Why is the current approach not enough?

## The Concept

Explain the idea in small sections. Use examples, tables, and diagrams when they make the topic easier to understand.

## Build It

Give the command to run the example. Then explain the implementation in the same order as the code.

### Step 1: <What we are doing>

Explain why this step matters, show the relevant code, and walk through the important lines.

## Use It

Explain how production tools or frameworks handle the same problem. Be specific and accurate.

## Ship It

Explain the files or artifacts provided and how the learner can use them.

## Exercises

1. **Easy.** ...
2. **Medium.** ...
3. **Medium.** ...
4. **Hard.** ...

## Key Terms

| Term | Simple explanation | Why it matters |
|------|--------------------|----------------|

## Further Reading

- Prefer original papers and official documentation.
```

The site reads the title, motto, four metadata lines, and learning-objective bullets. Keep those elements in the exact format shown above.

## Explaining code and output

For each important code block:

1. Say what problem this part solves.
2. Show only the relevant code.
3. Explain the important lines in plain English.
4. Explain what happens when it runs.
5. Point out important edge cases or security concerns.

Only show output that is present in the source lesson or has actually been produced by running the code. Never make up output.

## Quiz format

Keep the existing `quiz.json` structure and question IDs where applicable.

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
      "explanation": "Explain the answer in one or two clear sentences."
    }
  ]
}
```

Stages are `pre`, `check`, and `post`. The `correct` value is the zero-based index of the right option.

Keep quiz questions technically correct. Simplify wording without making the question ambiguous or giving away the answer.

## Before finishing

Run these commands from the repository root:

```bash
python3 scripts/test_lessons.py <lesson-id>
node scripts/build.mjs
node scripts/build.mjs --check
```

Do not say the checks passed unless you ran them.
