# Crates

**Language:** English | [中文](Crates-zh)

The workspace has **12 active crates** and 7 reserved ones. This page lists what exists today, grouped by the role each crate plays. Dependency direction between them is fixed and mechanically checked — see [[Architecture]].

## Foundation

| Crate | Version stage | Role | Key API | Tests |
|---|---|---|---|---|
| `gvpe-math` | v0.8, 23 cumulative APIs | Self-developed vectors, quaternions, matrices, geometry. No allocation, SIMD-ready. | `Vec3`, `Quat`, `Mat3`, `Aabb`, `Transform` | 60 |
| `gvpe-core` | v0.8, 15 cumulative APIs | Handles, `PhysicsProfile`, `RuntimeDescriptor` | `BodyHandle`, `BodySpecBuilder`, `RuntimeDescriptor::with_capacity` | 62 |
| `gvpe-memory` | v0.8, 17 cumulative APIs | Arena / pool / slab allocators | `Arena::try_alloc`, `Pool::for_each_active`, `Slab::active_handles` | 26 |

`gvpe-math` is self-developed by design — outsourcing it to glam / nalgebra / cgmath / ultraviolet is explicitly prohibited. See [[Design-Principles]] and [[Memory-and-Layout]].

## Simulation

| Crate | Version stage | Role | Key API | Tests |
|---|---|---|---|---|
| `gvpe-shape` | v0.7 | Shape descriptions: sphere, box, capsule, plane, and the advanced set | `ShapeDesc` enum | 12 |
| `gvpe-collision` | v0.7 | Broad and narrow phase | broad phase SAP; narrow phase GJK + EPA | 26 |
| `gvpe-dynamics` | v0.3 | Rigid body state and integration | `BodyStateSoA`, `integrate_*` | 19 |
| `gvpe-solver` | v0.3 | Sequential impulse, warm-start, sleep | `Solver::solve_si` | 34 |
| `gvpe-scheduler` | v0.3 | Task graph, 4-stage pipeline, single-threaded MVP | `Scheduler`, `Stage`, `JobHandle` | 16 |

> **Documentation vs code.** `README.md` describes the narrow phase as "SAP broad + SAT narrow". The design document specified SAT for the MVP, but the shipped `gvpe-collision` v0.7 implements **GJK + EPA**, skips `Plane`, and emits single-point manifolds using `Vec` where the design called for `SmallVec<[ContactPoint; 4]>`. The crate records this deviation in its own `KNOWN_GAPS`. The table above states the code, not the design.

> **`JobDag` / `JobNode`.** These names appear in `README.md` and the module dependency matrix as `gvpe-scheduler` key types, but they do not exist in the crate. What ships is `Scheduler`, `Stage` / `StageKind` / `StageOutput`, `JobHandle` / `JobId` / `JobKind` and the pool types. A job DAG is planned, not implemented — see [[Parallelism]].

## Boundary

| Crate | Version stage | Role | Key API | Tests |
|---|---|---|---|---|
| `gvpe-ffi` | v0.9 skeleton + v0.10 mock feature | The C ABI surface | 5 production `extern "C"` entries + 4 `mock`-gated hooks | 25 |

The only outward-facing interface. See [[FFI]] for the full symbol list and the gaps between the design and the implementation.

## Knowledge layer (reserved)

| Crate | Status | Role | Key API | Tests |
|---|---|---|---|---|
| `gvpe-graph` | Interface reserved, `src/` readable | Physics Knowledge Graph storage | `GraphStore`, `NodeKind` (closed enum) | 13 |

`gvpe-graph` exists and is tested, but it is **outside** the MVP runtime acceptance gate: the runtime must pass without it. See [[Knowledge-Layers]].

## Tooling

| Crate | Version stage | Role | Harness | Tests |
|---|---|---|---|---|
| `gvpe-mock` | v0.8 | Full FFI error-code matrix regression | `run_mock_tests.ps1` (13 cases) | 25 |
| `gvpe-it` | v0.8 | Cross-crate integration tests | `run_it_tests.ps1` (9 cases) | 21 |

Both **require** `--features gvpe-ffi/mock`; without it `gvpe-it` will not compile. See [[Build-and-Testing]] and [[Error-Codes]].

## Reserved, not yet in the workspace

`gvpe-constraint`, `gvpe-island`, `gvpe-runtime`, `gvpe-vector`, `gvpe-compiler`, `gvpe-inference`, `gvpe-3dgs`.

These are commented out in the workspace `Cargo.toml` and have no directories on disk. `gvpe-constraint` and `gvpe-island` are M4 work; the rest are post-MVP knowledge-layer crates. `gvpe-runtime` currently exists only as the `RuntimeInner` field type inside the FFI skeleton. See [[Roadmap]].

## Test totals

The per-crate figures above are from `BUILD_VERIFICATION.md` §2.4 and sum to **339**. `README.md` and `BUILD_VERIFICATION.md` both state **357** for the workspace, but the 18-test gap is unexplained anywhere in the repository. The per-crate numbers are the reliable figure.

## Quick reference

```bash
cargo test -p gvpe-math        # 60
cargo test -p gvpe-solver      # 34
cargo test -p gvpe-mock --features gvpe-ffi/mock   # 25
cargo test -p gvpe-it   --features gvpe-ffi/mock   # 21
cargo test --workspace
```

## Next

- [[Architecture]] — how these crates depend on each other
- [[Build-and-Testing]] — the full gate
- [[Collision-and-Solver]] — what the simulation crates actually do
- [[Memory-and-Layout]] — the allocator and layout rules underneath

## Source documents

- [`Cargo.toml`](https://github.com/UlyssesLeoLee/Physis/blob/main/Cargo.toml) — authoritative list of active workspace members
- [`crates/`](https://github.com/UlyssesLeoLee/Physis/tree/main/crates) — the 12 crate directories
- [`BUILD_VERIFICATION.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/BUILD_VERIFICATION.md) §2.4 — per-crate test counts
- [`docs/01_architecture/04_architecture.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/04_architecture.md) — the intended module map
- [`docs/02_modules/13_v0.8_api_surface.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/13_v0.8_api_surface.md) — `git show`-verified API registry for math / core / memory
