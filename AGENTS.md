# AGENTS.md

Instructions for AI coding agents working in this repository.

## What this repo is

A free course, **Agentic AI from Scratch**: 16 phases, 163 lessons, which teaches agents by building
every pattern by hand before using frameworks. The website in `site/` is generated from the
same content.

## Layout

| Path | What |
|------|------|
| `curriculum.json` | Source of truth: phases, lesson ids, titles, minutes, maintainer info |
| `phases/<phase>/<lesson>/` | One lesson: `docs/en.md`, `code/`, `quiz.json`, `outputs/` |
| `interviews/<card>/<NN-slug>.md` | Interview questions, rendered to `/interviews/` by the build. Format in `interviews/README.md` |
| `skills/<name>/SKILL.md` | Tutor skills installed with `npx skills add Ramakm/agentic-ai-from-scratch` |
| `scripts/build.mjs` | Generates site data, README contents, ROADMAP, phase READMEs, llms.txt |
| `scripts/test_lessons.py` | Runs every lesson's tests in isolation |
| `site/` | Static website (HTML/CSS/JS, no framework) |

## Rules

- A lesson is **live** if and only if `docs/en.md` exists. Never create a placeholder `docs/en.md`.
- Follow [LESSON_TEMPLATE.md](LESSON_TEMPLATE.md) exactly. The site parses the header lines.
- Lesson code must run offline with a scripted model and pass its tests with no network.
- Don't hand-edit generated files. Run `node scripts/build.mjs`.
- Before finishing: `python3 scripts/test_lessons.py` and `node scripts/build.mjs --check` must pass.
- Never commit secrets, `.env` files, or API keys. Lesson code reads keys only from env vars.
- Don't claim results you didn't run. If a lesson shows model output, it must be real output.

## Commands

```bash
python3 scripts/test_lessons.py           # all lesson tests
node scripts/build.mjs                    # regenerate derived files
node scripts/build.mjs --check            # CI check: stale files + structure + quiz validation
python3 -m http.server -d site 8000       # preview the site
```

## Project-Level AI Engineering Instructions

### Communication
- Explain technical decisions in natural, clear, conversational English.
- Explain why a change is needed, how it works, and how it fits into the existing architecture.
- Avoid unnecessarily terse explanations and unexplained technical jargon.
- Explain complex implementations step by step when appropriate.
- Keep simple changes and explanations concise.

### Engineering approach
- Inspect the existing project before making changes.
- Understand the current architecture, conventions, and dependencies.
- Do not redesign the system unless necessary.
- Avoid unnecessary frameworks, dependencies, abstractions, and files.
- Prefer the smallest maintainable implementation.
- Consider security, reliability, performance, observability, and maintainability.

### Implementation workflow
1. Understand the problem and relevant code.
2. Identify the smallest appropriate change.
3. Implement the change.
4. Run relevant tests and verification.
5. Review the resulting changes for correctness and unintended side effects.
6. Explain what changed and how to verify it.

### Implementation instructions
When providing implementation instructions:
- Give exact commands.
- Identify exact file paths.
- Provide complete code or clearly defined changes.
- Include testing commands and expected outcomes.
- Explain important implementation decisions.
- Group related steps together.
- Avoid unnecessary fragmentation.

### Testing and verification
- Never claim that code has been tested unless the tests were actually executed.
- Report test failures honestly.
- Identify untested functionality.
- Prefer targeted tests first, followed by broader tests when appropriate.

### Architecture
- Explain the data flow and control flow.
- Explain the responsibility of each relevant component.
- Identify dependencies and integration points.
- Consider failure scenarios, retries, security, and operational behavior when relevant.
- Do not introduce unnecessary architectural complexity.

### Code changes
- Follow existing project conventions.
- Keep code readable.
- Avoid unnecessary refactoring.
- Preserve existing functionality unless the requirement explicitly changes it.
- Review changes for unintended impact.

### Output
After implementation, explain:
1. What was changed.
2. Why it was changed.
3. Files changed.
4. How it works.
5. How to verify it.
6. Any limitations or remaining work.

Be practical, accurate, and transparent. Focus on solving the actual problem without unnecessary redesign.
