# AGENTS.md

Every agent (Claude Code, Cowork, Codex, Hermes) reads this file before it does anything.
Confirm with this first line in your reply: "Read AGENTS.md (version <date>)."

AGENT-RULES START (version 2026-11-30)
These are stand-in rules. The agents-kit installer replaces everything between the
START and END lines with the current shared rules. Do not edit this block by hand.

1. Do not ask questions. If something is not clear, write your assumption and continue.
2. Do not stop until you have a deliverable result.
3. Use free tools and free tiers only. Do not spend money.
4. Skip any step that needs a key, a sign-in or a payment. List it under "Manual steps".
5. Never commit secrets. Keys go in .env (git ignored). List every key in .env.example.
6. Ask before you delete files, rewrite history or change anything you cannot undo.
7. Write the least code that works. Test each step before the next step.
8. Record each real choice (stack, service, data model) in DECISIONS.md.
9. Keep README.md and PROJECT_CONTEXT.md true when setup or commands change.
10. End with a plain recap: what works, what is left, Manual steps.
AGENT-RULES END

## Project notes

Put rules that are only for this project below this line. The installer keeps them.

- Read PROJECT_CONTEXT.md next, then PROGRESS.md, feature_list.json and DECISIONS.md.
- Run `./init.sh` before and after any change. It makes `.venv`, installs the package with its dev tools, runs ruff (lint and format check), checks links and runs every test offline.
- Never type numbers into README.md, docs/DECISION_GUIDE.md or docs/INTERVIEW_QA.md. Run `.venv/bin/recallbench readme` to rewrite the generated blocks from `results/`.
- Seed 1 is the tuning seed. The final and second seeds are listed in PROJECT_CONTEXT.md. Never tune on them.
- Tests run offline. `tests/conftest.py` blocks the network. Record mode needs a provider key and is a manual step.
- Docs use no em dashes, no dashes as punctuation and no semicolons. A test checks it.

### Commands

| Task | Command |
| --- | --- |
| Install, lint and test | `./init.sh` |
| Lint only | `.venv/bin/ruff check src tests scripts` and `.venv/bin/ruff format --check src tests scripts` |
| Test only | `.venv/bin/python -m pytest` |
| Build | No separate build. `uv pip install -e ".[dev]"` inside `init.sh` installs the `recallbench` command. |
| Ground truth replay | `.venv/bin/recallbench truth --seed 1` |
| Demo | `.venv/bin/recallbench demo` |
| Benchmark | `.venv/bin/recallbench run --seed N --out results/x.json` |
| Record mode (needs a key) | `.venv/bin/recallbench record --provider groq` |
| Rewrite generated blocks | `.venv/bin/recallbench readme` (CI runs `readme --check`) |

Needs Python 3.11 or newer and uv. Dense embeddings need the `dense` extra.

### Folder map

- `src/recallbench/`: the package. Generator, questions, reader, the five strategies, runner, readme writer, record mode.
- `tests/`: pytest suite, offline.
- `results/`: result JSON and the record mode status. The README reads numbers only from here.
- `examples/`: two users and their questions as JSONL.
- `scripts/`: link checker and social preview.
- `docs/`: decision guide, walkthrough, interview notes, build prompt, results page.
- `evals/cases.jsonl`: behaviour cases for the memory strategies and record mode, each tied to a test.
- `.github/workflows/bench.yml`: manual only benchmark workflow.
