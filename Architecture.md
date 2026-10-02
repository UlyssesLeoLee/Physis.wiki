# Architecture

**Language:** English | [中文](Architecture-zh)

Physis (GVPE) is organised around a hard boundary between a **real-time simulation space** that must stay self-contained, and two **offline reasoning spaces** that are allowed to inform it but must never become its runtime dependency.

## The three spaces

| Space | Role | Contains |
|---|---|---|
| **Simulation Space** | Data plane. Rust-native, data-oriented, cache/SIMD/multithread friendly, zero or near-zero allocation. Targets 60–240 Hz. | `gvpe-math`, `gvpe-core`, `gvpe-memory`, `gvpe-shape`, `gvpe-collision`, `gvpe-dynamics`, `gvpe-constraint`, `gvpe-solver`, `gvpe-island`, `gvpe-scheduler`, `gvpe-runtime`, `gvpe-ffi` |
| **Vector Space** | Reasoning aid. Holds multi-vector physics signature families (material / motion / deformation / …). Typical call rate 1–30 Hz or event-triggered. **Never on the per-step hot path.** | `gvpe-vector` |
| **Graph Space** | Control / knowledge plane. Concepts, properties, relations, causality, provenance, confidence. **Not** the real-time physics data plane. | `gvpe-graph`, `gvpe-compiler`, `gvpe-inference`, `gvpe-3dgs` |

The Simulation Space carries no direct dependency on a graph DB, vector DB, LLM, Python, network, Cypher or JSON.

## Planned module map

The design baseline defines 17 crates. 12 are active workspace members today; the rest are reserved and commented out in the workspace `Cargo.toml`.

```
gvpe/
├── gvpe-math        # vectors, quaternions, matrices — no allocation, SIMD-ready types
├── gvpe-core        # Handle/ID types, PhysicsProfile, RuntimeDescriptor
├── gvpe-memory      # arena / pool / slab / frame allocator
├── gvpe-shape       # sphere / box / capsule / plane / convex / mesh / heightfield / compound
├── gvpe-collision   # broad + narrow phase
├── gvpe-dynamics    # rigid body state, integration
├── gvpe-constraint  # ConstraintRow, contact/joint constraints
├── gvpe-solver      # sequential impulse / PGS, later XPBD
├── gvpe-island      # connected components → physics islands
├── gvpe-scheduler   # Execution Graph, job DAG, work stealing
├── gvpe-runtime     # top-level API, owns the frame loop the HOST drives
├── gvpe-ffi         # C ABI surface
├── gvpe-vector      # Physics Signature, embeddings, retrieval
├── gvpe-graph       # Physics Knowledge Graph storage + query
├── gvpe-compiler    # Graph/Vector → PhysicsProfile → RuntimeDescriptor
├── gvpe-inference   # hypothesis generation, parameter optimization
└── gvpe-3dgs        # dynamic 3DGS observation ingestion (interface-only)
```

## Dependency direction

Binding and mechanically checked (`GVPE-NFR-003`, acceptance criterion `AC-02`).

```
        gvpe-graph / gvpe-vector / gvpe-inference / gvpe-3dgs
                              │
                              ▼
                        gvpe-compiler
                              │
                              ▼
   gvpe-math ← gvpe-core ← gvpe-memory ← gvpe-shape ← gvpe-collision ← gvpe-dynamics
        ← gvpe-constraint ← gvpe-solver ← gvpe-island ← gvpe-scheduler ← gvpe-runtime ← gvpe-ffi
```

Arrows read *"depended on by"*. No arrow may point upward. `gvpe-compiler` is the **only** crate allowed to depend on both a Graph/Vector-space crate and a Simulation-space crate, and then only for the `PhysicsProfile` / `RuntimeDescriptor` types.

The reverse direction is blocked in CI: `cargo tree` over the simulation crates must not list `gvpe-graph`, `gvpe-vector`, `gvpe-compiler`, `gvpe-inference` or `gvpe-3dgs`. See [[Build-and-Testing]].

## The compiler boundary

The only permitted channel from Graph/Vector knowledge into the runtime:

```rust
trait PhysicsCompiler {
    fn compile(&self, graph_query_result: GraphQueryResult) -> Result<PhysicsProfile, CompileError>;
}

struct RuntimeDescriptor {
    profiles: Vec<PhysicsProfile>,   // POD, no graph/vector types
    // Handle / ID / Index / Numeric / BitFlags / Aligned-buffer only
}
```

`gvpe-runtime` accepts a `RuntimeDescriptor` at scene setup. It never imports `gvpe-graph` or `gvpe-vector` types, directly or transitively. High-level knowledge is compiled down to plain numeric `PhysicsProfile` data — it is never a live dependency of the simulation hot path. See [[Knowledge-Layers]].

## Law → Model → Solver traceability

A knowledge node existing with no solver is expected, not a gap — knowledge is not obligation.

| PhysicalLaw (graph, knowledge only) | PhysicalModel | Solver (Simulation Space, status) |
|---|---|---|
| NewtonLaw, ConservationOfMomentum | RigidBodyModel | `gvpe-solver` sequential impulse — **implemented, MVP** |
| HookeLaw, ConstitutiveLaw | ElasticSolidModel, PBDModel/XPBDModel | reserved, Phase 6+ |
| NavierStokes | FluidModel | reserved, not scheduled |
| WaveEquation | — | reserved |
| MaxwellEquation | — | out of scope for the foreseeable roadmap |

## PhysicsLOD hook

```rust
enum PhysicsLod { Lod0Full, Lod1Reduced, Lod2Approximation, Lod3CachedBehavior, Lod4Static }
```

Present in `RuntimeDescriptor` per body/entity from day one; the MVP hardcodes `Lod0Full` for every entry. LOD selection logic (distance, screen importance, budget) belongs to `gvpe-inference` or the host — not to `gvpe-runtime`.

## Context diagram

```mermaid
graph TB
    Host["Host (game engine / tool / test harness)"]
    Host -->|C ABI or Rust API| Runtime["gvpe-runtime"]
    Runtime --> SimSpace["Simulation Space crates"]
    Offline["Offline / tooling process"] --> Graph["gvpe-graph"]
    Offline --> Vector["gvpe-vector"]
    Graph --> Compiler["gvpe-compiler"]
    Vector --> Compiler
    Compiler -->|RuntimeDescriptor, POD only| Runtime
    Obs3DGS["Future: 3DGS Observation"] -.-> Inference["gvpe-inference"] -.-> Graph
```

The dashed edges (`gvpe-3dgs` / `gvpe-inference`) are not wired up in the MVP. They are drawn only to confirm they need no different compiler boundary than the one already defined above.

## Deployment model

A single embeddable library — `cdylib` / `staticlib` / `rlib` targets. No network service, and no separate graph or vector database process is required for a Simulation-Space-only build (`GVPE-FR-001`).

## GPU constraint (not a scheduled deliverable)

No GPU compute crate exists. The architectural constraint is on **data layout**: `gvpe-solver`'s `ConstraintRow` and `gvpe-memory`'s buffer types must be describable as flat, alignable arrays, so a future `gvpe-gpu` crate could consume them without redesign. This is a layout constraint, not a planned deliverable. See [[Memory-and-Layout]].

## Next

- [[Home]] — start here
- [[Crates]] — the 12 active crates in detail
- [[Design-Principles]] — the six binding prohibitions
- [[FFI]] — the C ABI boundary
- [[Documentation-Index]] — the full in-repo design document set

## Source documents

- [`docs/01_architecture/04_architecture.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/04_architecture.md) (GVPE-DOC-04) — primary source for this page
- [`docs/00_foundation/00_vision.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/00_foundation/00_vision.md) (GVPE-DOC-00) — the three spaces, prohibitions, invariant
- [`Cargo.toml`](https://github.com/UlyssesLeoLee/Physis/blob/main/Cargo.toml) — active workspace members vs reserved crates
