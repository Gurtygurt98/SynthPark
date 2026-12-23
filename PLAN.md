# SynthPark — PLAN.md

**Last updated:** 2026-12-21 | **Mode:** Phase 0 → Phase 1 transition  
**Goal:** Define completion criteria for Phase 0, MVP checklist for Phase 1, and unblock Phase 1 work.

---

## Phase 0: Learning Mesa — Completion Criteria

✅ **Done:**
- [ ] `uv` installed; Python 3.12.16 installed via `uv python install 3.12`
- [ ] `pyproject.toml` created with `requires-python = ">=3.12"` and dev dependencies (jupyter, mesa 3.5.5, pytest, ruff, matplotlib)
- [ ] `uv.lock` generated and committed
- [ ] `notebooks/learning-mesa/01-mesa-basics.ipynb` created: covers Model, Agent, MultiGrid, AgentSet.shuffle_do, DataCollector, and determinism checks
- [ ] All 8 code cells pass on Python 3.12 / Mesa 3.5.5
- [ ] `uv run ruff check . && uv run ruff format --check .` passes (no linting errors)

⏳ **To complete Phase 0:**
- [ ] Create `.gitignore` (ignore `.venv/`, `.ruff_cache/`, `*.pyc`, `__pycache__/`, `.ipynb_checkpoints/`, `notebooks/synthpark_testing.ipynb`)
- [ ] Initialize git repo (`git init`, create `main` branch)
- [ ] Commit Phase 0 artifacts: `AGENTS.md`, `pyproject.toml`, `uv.lock`, `.gitignore`, `notebooks/learning-mesa/01-mesa-basics.ipynb`
- [ ] Verify `uv sync --locked && uv run pytest -q` on clean checkout

**Phase 0 is complete when:** Repo is initialized on `main`, all files committed, `.gitignore` working, and running `uv sync --locked` on a fresh clone succeeds.

---

## Phase 1: MVP Vertical Slice — Deterministic 1-Ride Simulation

**Goal:** Build a minimal but complete simulation loop: 1 ride, simple queues, seeded deterministic ticks, local JSONL events, unit + determinism tests.

### Part A: Core Simulation (`src/synthpark/sim/`)

- [ ] Create `src/synthpark/__init__.py` (empty init)
- [ ] Create `src/synthpark/sim/__init__.py` (empty init)
- [ ] **Ride state machine** (`src/synthpark/sim/ride.py`):
  - [ ] `RideState` enum: `OPERATIONAL`, `DOWNTIME` (closed/maintenance)
  - [ ] `Ride` class: unique_id, name, capacity, current_queue, state, cycle_time (ticks to complete one cycle)
  - [ ] `board()` method: move guests from queue to ride (up to capacity); trigger telemetry event
  - [ ] `step()` method: decrement cycle counter; when it hits 0, guests exit and ride returns to OPERATIONAL
- [ ] **Guest agent** (`src/synthpark/sim/guest.py`):
  - [ ] `Guest(Agent)`: unique_id, desired_ride (single ride for MVP), status (waiting/riding/done)
  - [ ] `step()`: if status==waiting and queue.size() < limit, join queue; if status==riding and ride is done, exit
- [ ] **Park model** (`src/synthpark/sim/model.py`):
  - [ ] `ThemeParkModel(Model)`: __init__(n_guests=20, n_ticks=100, rng=42)
  - [ ] Create 1 Ride and n_guests Guests; place all guests in a "waiting pool" at start
  - [ ] `step()` method: call agents.shuffle_do('step'), then ride.step(), then emit telemetry
  - [ ] `run()` method: loop up to n_ticks, calling model.step() each tick
  - [ ] Determinism requirement: same seed always produces same guest decisions and ride state progression

### Part B: Telemetry (`src/synthpark/telemetry/`)

- [ ] Create `src/synthpark/telemetry/__init__.py`
- [ ] **Event schema** (`src/synthpark/telemetry/events.py`):
  - [ ] `Event` dataclass: event_type (str), tick (int), agent_id (int), ride_id (int), data (dict)
  - [ ] `GuestJoinedQueue`, `GuestBoarded`, `GuestExited`, `RideStateChanged` event types
  - [ ] `to_dict()` method for JSONL serialization
- [ ] **Local emitter** (`src/synthpark/telemetry/emitter.py`):
  - [ ] `JSONLEmitter`: writes events to a list in memory; `flush_to_file(path)` writes as JSONL
  - [ ] Hook into model: on each relevant state change, emit event
- [ ] Telemetry is opt-in: model accepts an optional `emitter` parameter

### Part C: Replay / Query (`src/synthpark/api/`)

- [ ] Create `src/synthpark/api/__init__.py`
- [ ] **Simple query functions** (`src/synthpark/api/query.py`):
  - [ ] `events_for_tick(tick: int) -> List[Event]`: return all events at a tick
  - [ ] `events_for_guest(guest_id: int) -> List[Event]`: return all events for a guest
  - [ ] `ride_occupancy_over_time() -> Dict[tick, count]`: return ride occupancy per tick
- [ ] No REST endpoints yet; functions only

### Part D: Tests (`tests/`)

- [ ] Create `tests/__init__.py`
- [ ] **Unit tests** (`tests/test_ride.py`):
  - [ ] Test Ride.board() respects capacity
  - [ ] Test Ride.step() cycles guests correctly
  - [ ] Test queue math (FIFO order preserved)
- [ ] **Unit tests** (`tests/test_guest.py`):
  - [ ] Test Guest joins queue when waiting
  - [ ] Test Guest exits when ride is done
- [ ] **Determinism test** (`tests/test_determinism.py`):
  - [ ] `test_same_seed_same_outcome()`: run model(rng=42) twice, assert both produce identical events (order, timing, guest decisions)
  - [ ] Verify `run mode` is at tick level and event-emitted state is identical between runs
- [ ] All tests pass: `uv run pytest -q`

### Part E: Documentation

- [ ] Update `AGENTS.md` to reflect completed Phase 1 scope
- [ ] Add a short `docs/SIMULATION.md` explaining the ride state machine and queue discipline
- [ ] Document telemetry event types and their fields

---

## Out of Scope for Phase 1 (and Later Phases)

**Explicitly NOT included:**

- Cloud deployment (Phase 2+): no Dockerfile, Terraform, GitHub Actions, GCP resources
- Streaming telemetry: Pub/Sub, BigQuery, Cloud Logging — local JSONL only
- Multiple rides or complex park layout
- Incident/downtime scheduling logic (Ride.DOWNTIME is a placeholder; no random breakdowns)
- Real replay API (HTTP endpoints, database, time-slider UI) — `query.py` functions only
- BI embeds, charts, or dashboards
- Per-tick LLM calls for guest decisions (use seeded RNG only)
- Web UI or interactive visualizations
- Persistence across runs (no checkpointing or state snapshots)

---

## Architectural Questions for Approval

Before starting Phase 1 Build:

1. **Queue discipline:**  
   Question: FIFO (first-in, first-out) only, or should there be priority (e.g., fast-pass guests)?  
   _Recommendation:_ FIFO for MVP; add priority later if needed.

2. **Ride cycle model:**  
   Question: Is "cycle_time" (ticks to board and return) right, or should it be separate "board_time" + "ride_duration"?  
   _Recommendation:_ Single cycle_time for MVP; refine later if guests need individual experience tracking.

3. **Guest spawning:**  
   Question: All guests arrive at tick 0, or staggered over time?  
   _Recommendation:_ All arrive at tick 0 for MVP simplicity; add time-based spawning if demo needs it.

4. **Telemetry sink:**  
   Question: In-memory list only, or also write to disk per-run?  
   _Recommendation:_ Keep in-memory by default; `flush_to_file()` optional. No background I/O.

5. **Determinism scope:**  
   Question: Must the entire simulation be deterministic, or just the core model step?  
   _Recommendation:_ Entire run must be deterministic given seed. No randomness outside Model.rng or guest.random.

---

## Open Technical Decisions

- **REST API or CLI-only for replay:** Phase 1 uses Python functions; decide in Phase 2 if FastAPI is needed early or deferred.
- **Event serialization format:** JSONL works for Phase 1; decide if schema validation (Pydantic, JSON Schema) is needed.
- **Queue capacity limits:** Currently unbounded; should rides have max queue depth before rejecting new guests?

---

## Next Immediate Action

**Single checkbox to unblock Phase 1:**

- [ ] **Close Phase 0:** Create `.gitignore`, initialize git repo, commit all Phase 0 artifacts to `main`, verify clean `uv sync --locked` on a test clone.

**After that:** Start Phase 1 by creating `src/synthpark/` package structure and sketching `Ride` + `Guest` classes (get approval on the 5 architectural questions first).

---

## Success Criteria Summary

**Phase 0 → Phase 1 handoff is clean when:**
- Git repo is initialized and `.gitignore` prevents tracking of `.venv/`, `.ruff_cache/`, build artifacts
- All Phase 0 commits are on `main`
- `uv sync --locked && uv run pytest -q` succeeds on a fresh clone
- Notebook still runs: `uv run jupyter lab` and all cells in `notebooks/learning-mesa/01-mesa-basics.ipynb` pass

**Phase 1 MVP is complete when:**
- All 20+ checkboxes above are done
- One seeded simulation run produces identical output on two runs
- `uv run pytest -q` shows 15+ passing tests (unit + determinism)
- Event stream is captured as JSONL; replay queries work
- No linting errors: `uv run ruff check . && uv run ruff format --check .` pass
