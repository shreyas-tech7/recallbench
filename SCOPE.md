# Scope

recallbench measures memory strategies for chat agents. The offline benchmark uses a scripted summarizer and a deterministic reader. Record mode calls a real model as the summarizer and the reader. This file says what the tool may do on its own and what needs a person.

## It may

- Generate synthetic personas, sessions and questions from a seed.
- Feed sessions to the five memory strategies and score their answers.
- Write result files to `results/` and generated blocks to the README and docs.
- In record mode only, send synthetic chats and questions to one https provider and write `results/record-status.json`.

## It must never

- Return a fact the user asked to forget from the profile store.
- Show a strategy the questions while it ingests sessions.
- Go over a strategy's token budget.
- Send anything outside localhost in tests. The conftest guard blocks it.
- Talk to a provider over plain http, except a test server on 127.0.0.1.
- Leave an old record status in place after a failed record run.
- Report final numbers from the tuning seed.

## A person must say yes before

- Running record mode, because it uses a key and an outside service.
- Running the manual benchmark workflow.
- Changing a seed rule or a result file by hand.

## Checks

Each case in `evals/cases.jsonl` names the test that proves it. `tests/test_evals.py` checks that every named test exists.
