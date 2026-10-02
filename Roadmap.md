# Roadmap

**Language:** English | [中文](Roadmap-zh)

The project tracks against numbered milestones. Stages M1–M3 have landed; M4 is the active planning target; everything knowledge-layer related is reserved behind the MVP.

## Milestones

| Stage | Goal | Status |
|---|---|---|
| **M1** | Requirements / architecture baseline — the `GVPE-DOC-00` … `GVPE-DOC-16` document set | Landed (2026-08-13 → 08-21) |
| **M2** | `gvpe-math`, `gvpe-memory`, `gvpe-core`, `gvpe-solver`, `gvpe-dynamics`, `gvpe-scheduler`, plus `collision` / `shape` / FFI skeletons | Landed (08-21 → 08-30) |
| **M3** | FFI v0.9, the `mock` feature, the error-code matrix, and cross-crate integration tests | Landed (08-31 → 09-01) |
| **M4** | v0.10 integration: real `gvpe-dynamics` stepping, a real `Slab` replacing the skeleton flags, `constraint` and `island` crates | Planned |
| **M5+** | Graph / Vector / Compiler / 3DGS / AI layers | Reserved, interface-only, post-MVP |

## M4 in detail

The v0.9 FFI surface is a skeleton: `RuntimeInner` currently holds only a `RuntimeDescriptor` and a step counter, and `gvpe_ffi_body_get_transform` returns the *initial* transform because nothing steps the simulation yet. M4 is about making the runtime real:

- Add body state storage (`Slab<BodyState>`) to `RuntimeInner`, alongside island and solver handles.
- Drive real rigid-body integration through `gvpe-dynamics` from `gvpe_ffi_step`.
- Replace the `mock`-gated `with_descriptor` construction path with a real, non-mock scene setup entry.
- Bring `gvpe-constraint` and `gvpe-island` into the workspace.
- Add the task items tracked in the v0.10 development plan (`RuntimeInner` refactor, tasks T10–T14).

## Beyond the MVP

| Capability | Status |
|---|---|
| Elastic solids / XPBD (`HookeLaw`, `ConstitutiveLaw`) | Reserved, Phase 6+ |
| Fluid / FEM (`NavierStokes`, `FluidModel`) | Reserved, not scheduled — see [[Knowledge-Layers]] |
| Wave / energy / field | Reserved |
| Electromagnetics (`MaxwellEquation`) | Out of scope for the foreseeable roadmap |
| GPU compute | No crate exists; only a data-layout constraint is in place, so a future `gvpe-gpu` would not require redesign. See [[Architecture]]. |
| 3DGS observation ingestion | Interface-only |

Nothing in this table is scheduled work, and nothing in it is a promise. What *is* fixed is the invariant in [[Design-Principles]]: none of it can ever become a runtime dependency of the simulation.

## How the plan is maintained

Open work, leftover branches and cleanup decisions are tracked in `docs/v0.10_development_plan.md`, revised as decisions land. A 2026-09-12 investigation found four local branches with no common ancestor with `main` — they were v0.5/v0.6-era independent experiment snapshots, not "ahead" work; merging them would have reverted 28+ commits. The plan records the evidence for that call.

## Next

- [[Crates]] — what exists today
- [[Development-Workflow]] — how work moves through branches
- [[Design-Principles]] — what can never be added

## Source documents

- [`docs/v0.10_development_plan.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/v0.10_development_plan.md) — M4 scope, open work, branch disposition
- [`docs/01_architecture/04_architecture.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/04_architecture.md) §4.5, §4.6 — Law → Model → Solver status and the GPU constraint
- [`README.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/README.md) — milestone table
