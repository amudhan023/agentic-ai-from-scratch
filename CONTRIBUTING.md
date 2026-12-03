# Contributing

Thanks for helping with **Agentic AI from Scratch**. All 163 lessons are written. So the most useful contributions now are fixes, real-model results and new interview questions.

This page covers four things: what you can help with, the rules a lesson must follow, how to submit a change, and how the generated files work.

## Ways to help

| Contribution | How |
|--------------|-----|
| **Add real-model results** | Run a lesson's `--real` mode. Propose its actual output, failures included. |
| **Propose a new lesson** | Open a "Lesson proposal" issue. Follow [LESSON_TEMPLATE.md](LESSON_TEMPLATE.md). |
| **Fix a lesson** | Typos, wrong claims, broken code. Small PRs are welcome without an issue. |
| **Report a bug** | Use the "Bug report" issue form. Include the lesson id and your Python version. |
| **Suggest a lesson** | Open an issue. Say what problem it solves and where it fits. |
| **Improve the site** | `site/` is plain HTML, CSS and JS. There is no build framework. |

## Ground rules for lessons

Every lesson follows six rules. Each one has a reason.

1. **Build before use.** Write the pattern by hand first, with the standard library where possible. Then show the framework. *Why:* readers learn what the framework hides.
2. **Runs offline.** `python3 code/main.py` must work with no API key, using a scripted model. *Why:* anyone can run it, and CI can run it.
3. **Tested.** Write at least 5 unit tests that need no network. *Why:* a lesson that can't be checked will rot.
4. **Honest.** If you ran it against a real model and it failed in an interesting way, show that. Don't polish the failures away. *Why:* the failures teach the most.
5. **Ships something.** Every lesson leaves an artifact in `outputs/`. *Why:* the reader leaves with something to reuse.
6. **Primary sources.** Link papers and official docs in Further Reading. *Why:* readers can check your claims.

## Workflow

Here is the full path from clone to pull request, using a new ReAct lesson as the example.

1. Clone the repo and make a branch.

   ```bash
   git clone https://github.com/amudhan023/agentic-ai-from-scratch.git
   cd agentic-ai-from-scratch
   git checkout -b lesson/03-02-react
   ```

2. Write your lesson under `phases/03-the-agent-loop/02-react-reason-act-observe/`.

3. Run your lesson's tests.

   ```bash
   python3 scripts/test_lessons.py 02-react
   ```

4. Regenerate the generated files. This updates the README contents, ROADMAP, phase pages and site data.

   ```bash
   node scripts/build.mjs
   ```

5. Run the check that CI runs.

   ```bash
   node scripts/build.mjs --check
   ```

6. Commit the regenerated files together with your lesson. Then open a PR using the template.

### Preview the site locally

```bash
node scripts/build.mjs          # also copies lesson content into site/content/
python3 -m http.server -d site 8000
# open http://localhost:8000
```

## Changing the curriculum

`curriculum.json` is the single source of truth for phases, lesson ids, titles and times.

Renaming or reordering a lesson changes its URL and breaks people's saved progress. So open an issue first.

## Generated files

Don't edit these by hand. `node scripts/build.mjs` writes them, and `--check` fails if they are out of date.

- `README.md`, between the `CONTENTS` markers
- `ROADMAP.md`
- `phases/*/README.md`
- `site/assets/data.js`
- `site/llms.txt`

## Style

- Write plain, direct English in short sentences. Explain jargon the first time it appears.
- Lead with the answer. Then explain why, then show how to check it.
- Python: type hints, small functions, and docstrings on anything a reader might call.
- No emojis in lesson text.

## Code of conduct

Be kind and assume good intent. See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

Questions? Open a discussion or reach the maintainer:

<a href="https://www.linkedin.com/in/ramakrushnamohapatra"><img src="assets/readme/icons/linkedin.svg" width="16" height="16" alt="LinkedIn"> ramakrushnamohapatra</a><br>
<a href="https://www.instagram.com/techwith.ram/"><img src="assets/readme/icons/instagram.svg" width="16" height="16" alt="Instagram"> techwith.ram</a><br>
<a href="https://x.com/techwith_ram"><img src="assets/readme/icons/x.svg" width="16" height="16" alt="X (Twitter)"> techwith_ram</a>
