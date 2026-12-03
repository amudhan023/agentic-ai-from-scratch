# AGENTS.md

Instructions for AI coding agents working in this repository.

## What this repository is

Agentic AI from Scratch is a hands-on course for learning how to build AI agents. It teaches the ideas from the ground up, then shows how production frameworks use the same patterns.

The course has 16 phases and 163 lessons. Each lesson may include:
- A written lesson in `docs/en.md`
- Runnable code and tests in `code/`
- A quiz in `quiz.json`
- Diagrams and learning artifacts

The website is generated from the course content. Keep its expected structure and metadata intact.

## Main goal: explain things like a helpful developer

All learning content should use clear, simple, conversational English. Write as if an experienced engineer is explaining the topic to a teammate who is learning it.

- Use everyday words where possible.
- Prefer short sentences and short paragraphs.
- Explain one idea at a time.
- Start with a familiar problem or practical example.
- Explain technical terms when they first appear.
- Explain why a design choice matters, not only what it does.
- Walk through code in the order a learner encounters it.
- Use direct language: "Let's build it", "Here's what happens", and "The important part is..."
- Keep the tone friendly and confident, but not overly casual.
- Avoid marketing language, dramatic claims, academic-sounding prose, and unnecessary jargon.
- Do not imitate or mention any particular AI assistant or author.

Simple does not mean shallow. Keep the technical detail, edge cases, trade-offs, security notes, and production considerations. Make those details easier to understand.

## Preserve technical correctness

A rewrite is a writing change, not permission to change the engineering.

- Preserve working code, tests, commands, outputs, API names, configuration names, and file paths unless a verified technical correction is needed.
- Never invent command output, benchmark results, test results, citations, or external references.
- Keep warnings, limitations, failure cases, and security guidance.
- Do not simplify a concept so much that it becomes inaccurate.
- Keep examples consistent with the actual code in the lesson.
- If the existing lesson contains a technical error, call it out and verify the correction before changing it.

## Repository layout

| Path | Purpose |
|------|---------|
| `curriculum.json` | Source of truth for phases, lesson IDs, titles, and times |
| `phases/<phase>/<lesson>/` | Lesson docs, code, tests, quizzes, and outputs |
| `interviews/` | Interview questions and answers |
| `skills/` | Tutor skills |
| `scripts/build.mjs` | Generates the README contents, roadmap, phase pages, and site data |
| `scripts/test_lessons.py` | Runs lesson test suites |
| `site/` | Static website |

## Important rules

- A lesson is live if and only if `docs/en.md` exists. Never add placeholder lesson files.
- Follow `LESSON_TEMPLATE.md` and `STYLE_GUIDE.md`.
- Keep the four lesson metadata lines in the exact format expected by the site.
- Do not hand-edit generated files. Run `node scripts/build.mjs`.
- Lesson code must run offline with a scripted model and pass tests without network access.
- Never commit secrets, `.env` files, or API keys.
- Do not claim that tests or commands passed unless you actually ran them.
- Keep changes focused. Do not redesign the site or add dependencies for a content rewrite.

## Commands

```bash
python3 scripts/test_lessons.py
node scripts/build.mjs
node scripts/build.mjs --check
python3 -m http.server -d site 8000
```

## Suggested workflow for lesson rewrites

1. Read the complete lesson and the code it explains.
2. Identify the main idea, required technical details, and expected outputs.
3. Rewrite the explanation in simple conversational English.
4. Compare every code block, command, path, and output with the original.
5. Check that the lesson still follows the required document structure.
6. Run the lesson's tests if code changed; run the build checks after content changes.
7. Review the rendered lesson for clarity and completeness.

## Communication

When explaining changes, say what changed, why it changed, and how to verify it. Use clear, direct language. Avoid long introductions and unexplained jargon.
