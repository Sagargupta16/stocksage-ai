# CLAUDE.md

> Stacks on the workspace root `CLAUDE.md`, which loads by itself. Only what the code does not show.

StockSage-AI: a planned NSE/BSE stock prediction and paper-trading platform with leaderboards (FastAPI, Next.js, an ML pipeline). It is a Phase 1 scaffold: the source files, dependency manifests and compose files are empty placeholders, so nothing installs or runs yet (checked 2026-12-29).

`PLAN.md` is the plan (schema, API, ML pipeline, trading rules, NSE holidays). Read the section you are building; it is long.

## Run and check

There is nothing to run yet. The planned tooling is uv, Ruff, pytest and Alembic in `backend/`, and pnpm and Biome (not ESLint or Prettier) in `frontend/`.

## Decisions to keep

- Development runs inside WSL2 (Ubuntu) on Windows 11, for CUDA passthrough to the GPU. Commands for this repo are WSL commands with Linux paths, an exception to the global PowerShell rule.
- ML train and test splits are by time, never random, because a random split leaks future data.
- XGBoost uses `device="cuda"` with `tree_method="hist"`, not the old `gpu_hist`.
- Auth uses PyJWT (not python-jose) and `pwdlib[argon2]` (not passlib or bcrypt).
- NSE symbols are the primary identifiers (`RELIANCE`, not BSE numeric codes); yfinance takes the suffix `.NS` or `.BO`.
- Paper trading: market orders fill at the last traded price, no short selling, day orders expire at 15:30 IST, and orders placed after hours queue for the next open.
- Training runs on the GPU and inference on the CPU, with predictions cached in Redis for an hour during market hours.
- Every prediction page shows a disclaimer: educational only, not financial advice.

## Gotchas

- `PLAN.md` targets Python 3.14 and Node 24. `README.md` still says Python 3.11, and Renovate has moved `.python-version` to 3.15 and `.nvmrc` to 26 since. Check that the ML wheels exist for the Python you pick before installing.