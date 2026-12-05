# Runbook

recallbench is a local command line benchmark. Nothing runs as a server and nothing is deployed.

## Start

```bash
./init.sh                             # makes .venv, installs, lints, checks links, runs every test offline
.venv/bin/recallbench truth --seed 1  # replay every transcript and check every answer
.venv/bin/recallbench demo            # small run on a few personas
```

You need Python 3.11 or newer and uv.

## Stop

Press Ctrl+C. Every command runs in the foreground and ends on its own.

## Deploy

There is no deploy. A release is a tag on `main` and a GitHub release, made by the owner. See `docs/HUMAN_STEPS.md`.

## Roll back

1. Find the merge commit of the change on `main`.
2. Run `git revert -m 1 <merge-sha>` on a new branch.
3. Run `./init.sh`, push the branch and open a pull request.

The rollback point for the December 2026 cleanup is the `main` head before it merged. It is recorded in the cleanup pull request.

## Check health

- `./init.sh` ends with `init.sh: all checks passed`.
- `.venv/bin/recallbench readme --check` says the generated blocks are up to date.
- `.venv/bin/recallbench truth --seed 1` answers every question exactly.
- The CI badge on the README is green.

## Rotate a key

Only record mode uses a key: `GROQ_API_KEY` for `--provider groq` or `OPENROUTER_API_KEY` for `--provider openrouter`. It is read from the environment. No key lives in the repo or in CI. The owner does these steps:

1. Make a new key in the provider's console.
2. Put it in your shell or a git ignored `.env` file.
3. Delete the old key in the provider's console.
4. Run `recallbench record --provider groq` once and check `results/record-status.json`.

## Common errors

| Message | Cause | Fix |
| --- | --- | --- |
| `record mode blocked` (exit 3) | No provider key in the environment | Set the key, or skip record mode |
| `record mode failed` (exit 4) | The provider refused or broke a call | Read the reason in `results/record-status.json`. Check the key and the free tier limits |
| Refused final seed (exit 2) | Final numbers asked from the tuning seed | Use a fresh seed |
| `out of date` from `readme --check` | Results changed but the README did not | Run `recallbench readme` |
| `FileNotFoundError` for `results/record-status.json` | `record` was run outside the repo root | Run it from the repo root |
