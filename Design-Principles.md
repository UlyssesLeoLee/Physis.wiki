# Design Principles

**Language:** English | [中文](Design-Principles-zh)

Physis is governed by a set of **binding prohibitions**. They are not style preferences — every downstream design document must be able to state, prohibition by prohibition, which one it respects and how. A design that cannot answer that is not acceptable.

## The invariant that must survive every future change

> Even with Graph, Vector, AI and 3DGS **entirely disabled**, the Rust Runtime alone must remain a complete, independently runnable, commercial-real-time-grade, self-developed physics engine, callable from a host game engine via C ABI.

Any later design that would break this must be rejected or redesigned. It may not be waived or exempted around. This is stated as `GVPE-NFR-001` / `GVPE-NFR-002` and as §0.5 of the vision document.

## The six binding prohibitions

| ID | Prohibition |
|---|---|
| `GVPE-PROHIBIT-01` | A third-party complete physics engine must not serve as the core runtime. |
| `GVPE-PROHIBIT-02` | An existing physics engine must not be thinly wrapped and presented as self-developed. |
| `GVPE-PROHIBIT-03` | No graph database may execute real-time physics solving. |
| `GVPE-PROHIBIT-04` | No vector database may enter the per-frame hot path. |
| `GVPE-PROHIBIT-05` | No LLM / AI may substitute for fundamental numerical physics. |
| `GVPE-PROHIBIT-06` | Real-time performance must not be sacrificed for architectural elegance. |

They are binding on every downstream document (`GVPE-NFR-003`). Each document is expected to carry a table declaring its compliance.

## How they are enforced, mechanically

The prohibitions are not only prose. They are checked:

| Mechanism | What it blocks |
|---|---|
| **Dependency matrix** (`60_module_dependency_matrix.md`) | Reverse arrows between spaces; the simulation crates depending on graph/vector/compiler/AI/3DGS crates. Verified with `cargo tree` — see [[Architecture]]. |
| **`cargo deny`** | Banned crates at the license/advisory layer. A violation means a forbidden dependency (Rapier, glam, tch, parking_lot, …) entered the tree. CI must run it; see [[Build-and-Testing]]. |
| **CI workflow** (`.github/workflows/ci.yml`) | Correctness / suspicious / style clippy groups denied, formatting, MSRV build, multi-platform matrix. |
| **Grep-gated self-developed math** | The math, physics and collision core is self-developed in `gvpe-math`. It may not be outsourced to glam / nalgebra / cgmath / ultraviolet. |
| **Hot-path review** | The vector space runs at 1–30 Hz or event-triggered, never per physics step. |

Note that the prohibited-dependency list (`Rapier`, `glam`, `tch`, `parking_lot`, …) is enforced at the `cargo deny` layer, while the *prohibitions themselves* are architectural. They reinforce each other: the dependency check is the mechanical shadow of the prohibition.

## The long-term pipeline

The prohibitions exist to keep this pipeline honest, since every stage of it is optional and only the last few stages are real-time:

```
Observation → Physical Interpretation → Physics Signature → Vector Retrieval
    → Physics Knowledge Graph → Hypothesis → Physics Compiler → PhysicsProfile
    → Self-developed Rust Solver → Simulation → Comparison → Parameter Optimization
```

Because the first eight stages are offline and advisory, the only thing the simulation ever sees is a `PhysicsProfile` — a flat numeric POD. See [[Knowledge-Layers]].

## Consequences for contributors

1. Before adding any dependency, answer which prohibition it touches and why the check in the table above still passes.
2. If you cannot state the compliance, the change is not ready for review.
3. Correctness and necessary style are denied in CI; `pedantic` and `nursery` are warnings only, because the MVP prioritises correctness over lint noise.

## Next

- [[Architecture]] — how the spaces are separated
- [[Crates]] — the module map
- [[Roadmap]] — what is built vs reserved

## Source documents

- [`docs/00_foundation/00_vision.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/00_foundation/00_vision.md) (GVPE-DOC-00) §0.2, §0.5, §7, §8 — authoritative text of the prohibitions and the invariant
- [`docs/04_detailed_design/60_module_dependency_matrix.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/60_module_dependency_matrix.md) — dependency direction rules and banned dependencies
- [`deny.toml`](https://github.com/UlyssesLeoLee/Physis/blob/main/deny.toml) — the `cargo deny` configuration
- [`docs/03_cross_cutting/16_dependency_license.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/03_cross_cutting/16_dependency_license.md) (GVPE-DOC-16) — dependency and license review
