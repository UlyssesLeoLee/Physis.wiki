# Parallelism

**Language:** English | [中文](Parallelism-zh)

Physis (GVPE) has a parallel *design* and a single-threaded *implementation*. This page keeps those
two clearly apart. It is assembled from `09_parallel_design.md` (DOC-09, the parallel design),
`05_runtime_design.md` (DOC-05, the frame breakdown and determinism modes) and the shipped
`gvpe-scheduler` crate source. Where something is planned rather than implemented, it says so.

Related pages: [[Architecture]], [[Crates]], [[Performance]], [[Memory-and-Layout]],
[[Collision-and-Solver]], [[Roadmap]], [[Design-Principles]].

## 1. Physics islands: the unit of everything

DOC-09 §6.1 defines how parallel units are derived:

```
Runtime Constraint Graph → Connected Components → Physics Islands
```

Each island is solved independently — **no cross-island data dependency within a frame**. The
contract that makes this safe is `02_physics_ontology.md` §9: runtime constraints are not graph nodes,
so the graph never hands the solver a cross-island dependency edge.

An island is simultaneously four things (DOC-09 §6.1), which is why it is the right abstraction:

- **sleeping unit** — a fully sleeping island is skipped entirely, not body by body;
- **parallelism unit** — islands are assigned to separate scheduler jobs;
- **work partition unit** — each island is one contiguous block of work;
- **load balancing unit** — the scheduler distributes by island count and size.

## 2. The Job DAG

DOC-09 §6.2 makes the execution graph concrete:

```
BroadPhase → NarrowPhase[] → IslandBuild → SolveIsland[] → Integrate[]
```

`NarrowPhase[]`, `SolveIsland[]` and `Integrate[]` are the per-island / per-pair fan-out points; the
square brackets mark exactly where the scheduler distributes work across threads. The other two stages
— `BroadPhase` and `IslandBuild` — are not fanned out, because broad phase is global and island
construction must finish before the fan-out can exist.

This is the parallel fan-out view. The runtime design (DOC-05 §5.5) gives the full per-frame
breakdown, which is finer-grained:

```
Apply Forces → Broad Phase → Narrow Phase → Contact Generation
  → Island Build → Constraint Solve → Integrate → CCD → Output
```

`Constraint Solve` and `Integrate` are the stages that fan out per island in scheduling terms
(DOC-09 §9.2). Per-stage budgets for this sequence are tracked separately.

## 3. Scheduler mechanisms: the design direction

DOC-09 §6.3 lists the research directions:

- **work stealing** — idle threads take tasks from the tail of a busy thread's queue;
- **thread pool with dependency counters** — job B runs only after job A's counter hits zero;
- **per-thread scratch allocators** — each thread's `FrameScratch` is independent, with no cross-thread
  arena sharing (paired with [[Memory-and-Layout]] §3).

The stated explicit goal is worth repeating because it explains the whole strategy: avoid a global
mutex on any hot-path structure. Island-level parallelism is chosen *specifically because* islands are
provably independent — no shared constraint rows across islands within a frame. This avoids needing
fine-grained locking at all, rather than trying to make fine-grained locking fast.

## 4. What MVP actually delivers

Per DOC-09 §6.4, MVP scope is "Basic Multithreading" as defined in `01_requirements.md` §11: parallel
`SolveIsland[]` across a simple thread pool. MVP acceptance does **not** require work-stealing
sophistication; work stealing and per-thread scratch refinement are listed in the design as the target
shape, explicitly *not* an MVP gate.

## 5. What the shipped `gvpe-scheduler` actually does

The crate documentation is unusually candid about this, and the split between design and code matters
enough to reproduce the crate's own framing.

**The 4-stage abstraction.** The crate exposes a stage-level abstraction of four stages, which it
aligns with DOC-09 §6.2's stage names:

```rust
pub enum StageKind { Predict, Collision, Solver, Integrate }
pub const ALL: [Self; 4] = [Self::Predict, Self::Collision, Self::Solver, Self::Integrate];

pub struct StageOutput {
    pub islands_processed: u32,
    pub islands_skipped: u32,   // sleeping / empty islands
    pub failed: bool,
}

pub trait Stage {
    fn kind(&self) -> StageKind;
    fn run(&mut self, islands: &[IslandHandle]) -> StageOutput;
}
```

The four stages map onto the frame as: `Predict` (apply external forces / gravity / inertia
prediction), `Collision` (broad + narrow phase + contact manifold generation), `Solver` (constraint
solve), `Integrate` (position / velocity update).

**Serial execution.** `Scheduler::run` executes the four stages in a fixed order on the calling thread.
It creates **no OS threads**, and it maintains **no dependency counters** — because sequential
execution naturally guarantees stage dependencies:

```rust
pub struct Scheduler {
    stages: [Option<Box<dyn Stage>>; 4],
    pool: SequentialPool,
}

pub fn run(&mut self, islands: &[IslandHandle]) -> Result<SchedulerStats, ScheduleError>;
```

`ScheduleError` has two variants: `StageFailed { kind }` when a stage reports failure — which
short-circuits the rest of the frame, and is non-transactional, since output already applied to the
caller's world cannot be rolled back — and `MissingStage(StageKind)` when a stage was not installed.
`SchedulerStats` accumulates `total_islands_processed`, `total_islands_skipped`, `stages_completed`
and `stages_failed`.

`Scheduler::with_worker_count(n)` records the worker count in configuration but does **not** create
threads; `SequentialPool` carries `configured_workers` for exactly this reason.

**The `Stage` trait is the contract boundary.** The documented MVP constraints on the trait are
worth reading literally, because they explain why the upgrade path is cheap:

- **synchronous** — by the time `run` returns, the stage is fully complete (no futures, no callbacks);
- **single-threaded** — the trait does not require `Send` / `Sync`, because MVP creates no worker threads;
- **no shared internal state** — each stage instance owns its own state.

The crate is explicit that deciding whether to fan out over islands is the *caller's* choice, made
inside its own stage implementation. That is the mechanism by which real parallelism can be added
without touching the scheduler.

**Job handles are placeholders.** `JobId` is monotonic from 1 with 0 reserved as invalid;
`JobKind` currently has only the `Stage(StageKind)` variant; `JobHandle` is an opaque
`{ id, kind }` pair with an `INVALID` constant. The module documentation states plainly that MVP
creates no actual jobs — all handles must come from `JobHandle::INVALID`, and a `new_for_test`
constructor exists only under `cfg(test)`. From v0.4 the handle is intended to carry a dependency
counter and a submission timestamp.

## 6. `JobDag` and `JobNode`: named but not yet present

The repository README and the module dependency matrix both list `JobDag` and `JobNode` among
`gvpe-scheduler`'s key types. **Neither type exists in the crate source today** — the scheduler's
public surface is `Scheduler`, `Stage` / `StageKind` / `StageOutput`, `JobHandle` / `JobId` /
`JobKind`, and the pool types. Treat `JobDag` / `JobNode` as the intended names for the real
dependency-counter task graph, not as shipped API. This page deliberately does not document
signatures for them, because none exist to document.

## 7. Workspace status: two of the three parallel crates are reserved

DOC-09 is written against `gvpe-island` (connected components → islands) and `gvpe-scheduler` (task
DAG, work stealing). Of these, only `gvpe-scheduler` is currently a workspace member. The workspace
`Cargo.toml` lists `crates/gvpe-constraint`, `crates/gvpe-island` and `crates/gvpe-runtime` as
commented-out members, with the remaining reserved crates following the same pattern, and the README
repeats this. So:

- **Implemented:** the `gvpe-scheduler` stage abstraction and serial 4-stage driver.
- **Reserved:** the island builder (`gvpe-island`) that would produce the `&[IslandHandle]` the
  scheduler consumes, plus `gvpe-constraint` and `gvpe-runtime`.

Consequently, callers of `Scheduler::run` currently prepare the `island` slice themselves, which the
`Stage::run` documentation states directly.

## 8. v0.4+ evolution, as the crate describes it

The documented plan is to add real parallelism, with the seam already in place:

- bring in a real worker backend — the crate names rayon, tokio and crossbeam as candidates;
- add a `&mut WorkerPool` parameter to `Stage::run` to support island-level fan-out;
- add a `&mut FrameScratch` parameter to support per-thread arenas, paired with DOC-09 §6.3 and
  [[Memory-and-Layout]] §3;
- maintain a real `JobHandle` dependency-counter graph;
- decide, per `ScheduleError`, whether a stage failure short-circuits or is recorded and execution
  continues.

`WorkerPool`, `WorkerPoolBuilder` and `max_concurrent_stages` already exist as trait-plus-sequential-
implementation scaffolding, explicitly so that the API boundary does not move when the real pool lands.

The crate also keeps an explicit list of known gaps: real parallelism deferred to v0.4+; job scheduling
is sequential with no work stealing; inter-stage parallelism possibility is a draft and not
implemented; criterion performance benchmarks not done; miri not done for this crate.

## 9. Determinism modes

DOC-05 §5.3 defines the enum that governs how much order stability the simulation promises:

```rust
enum DeterminismMode { Fast, Deterministic }
```

| Concern | Fast Mode | Deterministic Mode |
|---|---|---|
| Floating point | platform default, may use FMA/fast-math | fixed evaluation order, no FMA reordering |
| SIMD | free to vectorize with platform-optimal width | fixed-width, fixed-order reduction |
| Thread ordering | unordered island solve | fixed island processing order |
| Reduction order | unspecified | specified, tested |
| Constraint order | insertion order, may vary with parallel build | canonical sort key, stable |
| Cross-architecture | not guaranteed | same-architecture guarantee only |

MVP implements `Fast` fully. `Deterministic` is architecturally reserved — the enum and the
solver-order abstraction exist — but its full guarantee is **not** an MVP acceptance gate. That
conclusion is registered as open question OQ-01 in `01_requirements.md` §14 rather than silently
deferred, and GVPE-NFR-001 is the requirement it serves.

The table is the reason the parallel design keeps islands independent: with `Fast` mode, island solve
order is unordered, so the only thing standing between a parallel build and an irreproducible result
is the absence of cross-island shared state.

## 10. False sharing and layout

DOC-05 §5.2 lists false sharing as an explicit layout concern, "especially across
scheduler-parallel islands". Combined with the Hot / Warm / Cold classification, the guidance is that
Hot data is cache-line aligned and packed near scheduler-touched data, Warm data may share cache lines
with Hot if space allows, and Cold data is separately allocated and never interleaved with Hot. The
per-thread `FrameScratch` arrangement from DOC-09 §6.3 is the allocator-side counterpart. See
[[Memory-and-Layout]].

## 11. CCD's interaction with scheduling

CCD is a conditional fan-out *inside* an existing stage rather than a new stage type (DOC-18 §18.5.3).
It runs after the main integrate, and acts only on the body subset selected by
`needs_ccd` — bodies whose per-frame travel exceeds `shape_radius * CCD_TRAVEL_RATIO`. The design
deliberately keeps the execution graph's shape unchanged, so the scheduler needs no new stage kind to
host it. Most bodies skip it entirely, which is what keeps the common case cheap. See
[[Collision-and-Solver]].

## Source documents

- [docs/01_architecture/09_parallel_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/09_parallel_design.md) — physics islands, Job DAG, scheduler research directions, MVP delivery scope.
- [docs/01_architecture/05_runtime_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/05_runtime_design.md) — frame stage breakdown, `DeterminismMode`, Hot/Warm/Cold and false sharing, `GvpeContext` API.
- [docs/02_modules/18_joints_ccd_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/18_joints_ccd_design.md) — CCD as a conditional fan-out within an existing stage.
- [docs/04_detailed_design/60_module_dependency_matrix.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/60_module_dependency_matrix.md) — crate responsibilities and the `JobDag` / `JobNode` key-type listing.
- [docs/01_architecture/03_graph_schema.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/03_graph_schema.md) — runtime constraint graph (§1.B) and execution graph (§1.C) that DOC-09 realises.
- Shipped source: [`crates/gvpe-scheduler/src/lib.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-scheduler/src/lib.rs), [`crates/gvpe-scheduler/src/scheduler.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-scheduler/src/scheduler.rs), [`crates/gvpe-scheduler/src/stage.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-scheduler/src/stage.rs), [`crates/gvpe-scheduler/src/job.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-scheduler/src/job.rs), [`Cargo.toml`](https://github.com/UlyssesLeoLee/Physis/blob/main/Cargo.toml), [`README.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/README.md).
