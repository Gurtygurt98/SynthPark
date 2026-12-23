# SynthPark — AGENTS.md

## Overview
SynthPark is a Python Agent-Based Modeling (ABM) simulation of theme park operations built on Mesa, streaming simulation telemetry for real-time monitoring and replayable time-slider inspection.

## Current Status & Scope
- Phase 0 (Learning Mesa): Setting up `uv`, creating a local dev env, and building a notebook to learn Mesa and run a first simulation.
- Phase 1 (MVP): Deterministic Mesa simulation + local/mocked telemetry events + basic metrics/replay.
- Deferred / Open Questions: Cloud streaming provider choice, BI embed vs. custom canvas replay, and LLM-driven guest decisioning.

## Repository Layout (Target)
- `notebooks/` — Phase 0 learning and experimentation notebooks (strip outputs or keep small before commit)
- `src/synthpark/sim/` — Mesa model, agents, ride queues, downtime/incident logic
- `src/synthpark/telemetry/` — Event schemas, emitters, sinks (local JSONL/dev first)
- `src/synthpark/api/` — Simulation runner & replay query endpoints
- `web/` — Config form, metrics view, and time-slider UI
- `tests/` — Unit, determinism, and schema tests

## Commands
- Python: 3.12 (`uv python install 3.12`, pinned via `requires-python`); commit `uv.lock`.
- Env setup: `uv sync --locked` (or `uv sync` when first creating `uv.lock`)
- Add runtime dep: `uv add <pkg>` | Add dev dep: `uv add --dev <pkg>`
- Run tests: `uv run pytest -q`
- Lint / format: `uv run ruff check . && uv run ruff format --check .`
- Run notebook server: `uv run jupyter lab`

## Notebook environments
- Keep one root `uv` project (`pyproject.toml` + `uv.lock`) for the application and all notebooks; notebooks are a dev workflow, not separate deployments.
- If a notebook needs extra packages, add a named dev group to the root project (for example `notebooks-viz`) and install it with `uv sync --group <name>`; document the group here when added.
- Dependency groups control what gets installed, not which version: `uv.lock` holds a single resolution per package, so conflicting pins cannot coexist in the root project.
- Only for a genuine version conflict or a heavy isolated dependency, give a notebook its own standalone `notebooks/<name>/pyproject.toml` + `uv.lock` (not a workspace member) and document how to run it here.
- PEP 723 inline script metadata is acceptable for one-off or shareable notebooks, but those dependencies are not covered by the root lock.
- When `src/synthpark/sim/` lands, move `mesa` from `dev` into runtime dependencies so production images can install with `uv sync --no-dev --frozen`.

## Git Workflow
- Strategy: **trunk-based development + tags** on GitHub. `main` is the always-deployable trunk and production source of truth; staging deploys continuously from `main`; production deploys only from `v*` release tags on commits already validated in staging. Hotfixes branch from `main`, go through a PR, and ship as a new tag.
- Work on short-lived branches (`feat/...`, `fix/...`, `exp/...`, `chore/...`, `docs/...`) branched from `main`; merge via squash-merge pull request and delete the branch after merge. Never commit directly to `main` once past initial scaffolding.
- Never push directly to `main` (or any future shared environment branch such as `test`); all changes, including hotfixes, go through a pull request. Protect `main` on GitHub: require PRs and status checks, block force-pushes and deletion, and do not merge without explicit user approval.
- Never force-push shared branches (`main`, `test`, `release/*`).
- Never rewrite history on shared or pushed branches (rebase, reset --hard, commit --amend, filter-branch, etc.) without asking first.
- Ask before changing remotes, deleting branches (local or remote), or pushing to a shared branch.
- Before committing, run `uv run ruff check . && uv run ruff format --check . && uv run pytest -q`; fix failures or report them rather than committing broken code (some checks may not exist until the relevant code lands).
- Keep commits atomic and scoped to one concern; write imperative commit messages.
- Never commit `.env`, credentials, API keys, tokens, private keys, large telemetry dumps, or untracked build/cache artifacts. `.gitignore` only blocks untracked files: if a secret is ever committed, stop, rotate it, and ask before rewriting history.

## Testing Strategy
- Unit tests: queue math, ride state transitions, and telemetry serialization.
- Determinism tests: identical seeds must produce identical tick metrics and event streams.
- Contract/schema tests: validate emitted event payloads before adding downstream sinks.
- Notebooks are for exploration; extract reusable logic into `src/synthpark/` and cover it in `tests/`.

## Deployment & Environments
- Phase 0–1: Local WSL execution only; do not add Dockerfiles, Terraform, or cloud deploy scripts until requested.
- Phase 2+ (when ready): Containerize Python services with a multi-stage `uv`-based build and keep dev/staging/prod configs strictly separated via environment variables.
- Any CI workflow (e.g., GitHub Actions) must run the exact same `uv run ruff ...` and `uv run pytest -q` commands used locally.

### Target GCP architecture (Phase 2+, approved)
- **Cloud Run service** — FastAPI config/query/replay endpoints.
- **Cloud Run Job** — finite seeded runs, triggered through Cloud Tasks or Pub/Sub so runs get queueing and retries.
- **Pub/Sub → BigQuery** for telemetry events; **GCS** for full JSONL dumps and artifacts.
- **Secret Manager** for credentials; environment variables for config; separate GCP projects per environment (dev/staging/prod).
- **GitHub Actions + Workload Identity Federation** — run the exact local `uv run ruff ...` and `uv run pytest -q` commands, then build the image and deploy.
- **Terraform** (or Pulumi) for infrastructure as code — the standard choice, but deferred until requested.
- Rationale: Cloud Functions 2nd gen runs on Cloud Run underneath, but its request-scoped function model is a poor fit for long-running, CPU-bound seeded simulations and streaming telemetry. Use Cloud Run directly; reserve Functions for short event-driven handlers if one is ever needed.
- Do not create any cloud configuration, Dockerfiles, or workflow files until the phase is explicitly started.

## Architecture & Judgment Boundaries
- ALWAYS propose a short plan and confirm trade-offs before adding dependencies, changing event schemas, or introducing cloud infrastructure.
- ALWAYS keep simulation ticks deterministic when seeded (`rng` / seed support); do not put synchronous per-tick LLM calls inside the hot simulation loop.
- NEVER hardcode secrets, cloud credentials, or `.env` values.
- NEVER invent unverified SDK APIs or external service configs; ask or mark as TODO.