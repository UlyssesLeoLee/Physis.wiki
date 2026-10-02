# Knowledge Layers

**Language:** English | [中文](Knowledge-Layers-zh)

This page documents the knowledge layers of Physis / GVPE: the Physics Knowledge Graph, the Physics Vector Space, the Physics Compiler, and the reserved future directions (3DGS, fluid/FEM, GPU). For the domain vocabulary these layers carry, see [[Physics-Concepts]].

**Read the status labels.** Everything on this page is a *design baseline*, not a shipping product. `03_graph_schema.md`, `21_graph_compiler_detailed_design.md`, `13_3dgs_future_design.md`, `24_fluid_fem_reservation_design.md` and `25_gpu_backend_detailed_design.md` are all marked `Draft`, and `01_requirements.md` places the Graph and Compiler outside the MVP runtime-acceptance gate. The status matrix in [Status matrix](#status-matrix) is authoritative for this page; each section below is additionally labelled inline.

The invariant that governs all of it, from `00_vision.md` §0.5:

> Even in the limiting case where Graph, Vector, AI and 3DGS are all disabled, the Rust Runtime alone must remain a complete, independently runnable, commercial-real-time, self-developed physics engine, callable from a host game engine via the C ABI.

`GVPE-NFR-001` states this; `GVPE-NFR-002` forbids waiving it. Consequently the dependency direction is strictly one-way, **Graph / Vector / AI → Compiler → Runtime**, mechanically verifiable with `cargo tree` (`AC-02`).

## Three spaces, one compile boundary

`00_vision.md` §0.3 defines three spaces: Simulation Space, the data plane (60–240 Hz, zero/near-zero allocation); Vector Space, a reasoning aid (1–30 Hz or event-triggered, never in the per-step hot path); and Graph Space, the control and knowledge plane. Retrieval feeds hypotheses into Graph Space, and Graph Space reaches the Runtime only through the Physics Compiler.

`03_graph_schema.md` §3 makes the boundary explicit:

```
FORBIDDEN:  Runtime → Cypher Query (or any live graph query at simulation time)
REQUIRED:   Graph → Physics Compiler → Compact Runtime Descriptor
```

The Runtime only ever consumes `Handle, ID, Index, Numeric Data, BitFlags, Aligned Buffer`. No graph node type and no query result set ever crosses into the runtime or solver crates. A Cypher — or any other graph query language — call appearing inside the hot path is a **defect, not a style issue** (`GVPE-GPH-003`).

## The three graphs are never merged

`03_graph_schema.md` §1 and `GVPE-FR-005` keep three graphs strictly separate: no shared storage, no shared query surface, no cross-graph queries.

**A. Physics Knowledge Graph** — persistent, semantic, highest level. Backing store is a persistent graph database or a hand-rolled embedded store, the decision deferred to `16_dependency_license.md`. Its documented shape gives `Entity` the edges `HAS_MATERIAL → Material`, `HAS_PHASE → Phase`, `HAS_STATE → State`, `HAS_PROPERTY → Property`, `PARTICIPATES_IN → Process`, `INTERACTS_VIA → Interaction`, `EXISTS_IN → Field`, `CARRIES → Energy`, `GENERATES → Wave`, and `MODELED_BY → PhysicalModel`.

**B. Runtime Constraint Graph** — pure in-memory, rebuilt or incrementally updated every frame, never persisted. Purpose: connected components → physics islands → constraint partition → parallel solve. It shares no node type with the Knowledge Graph: a `Body` handle here is a runtime index, not an `Entity` node reference.

**C. Execution Graph** — the task DAG `Apply Forces → Broad Phase → Narrow Phase → Contact Generation → Island Build → Constraint Solve → Integrate → CCD → Output`, carrying no physics semantics at all. This is the scheduler's job graph (see [[Parallelism]]). Conflating it with A or B is the specific error the classification rules below prevent.

## Node kinds

`21_graph_compiler_detailed_design.md` §21.1 encodes the ontology §1 list as a **closed enum**, so adding a node type outside the ontology is a compile error. It also lifts the §2 decision rule from design guidance to the type layer:

```rust
struct GraphStore {
    nodes: HashMap<NodeId, Node>,
    edges: HashMap<NodeId, Vec<Edge>>,                          // adjacency, keyed by source node
    property_index: HashMap<(NodeId, PropertyKind), NodeId>,    // Entity -> Property fast lookup
}
struct Node { id: NodeId, kind: NodeKind, attrs: HashMap<String, AttrValue> }
struct Edge { to: NodeId, relation: RelationKind, condition: Option<Condition> }

enum NodeKind {   // 1:1 with the top-level ontology of 02_physics_ontology.md §1
    Entity, Matter, Material, Phase, Property, State, Force, Interaction, Constraint, Field,
    Energy, Wave, Process, PhysicalLaw, ConstitutiveModel, ApproximationModel, SolverModel,
    BoundaryCondition, Observation, Experiment, Hypothesis, Simulation, SimulationState,
    PhysicsProfileNode, VectorDescriptor, Result,
}
```

Note the naming: the enum variant is `PhysicsProfileNode`, distinct from the `PhysicsProfile` POD struct that is the Graph → Runtime handoff shape. Illustrative node schemas from `03_graph_schema.md` §5, which states these show intent rather than the complete schema:

```cypher
(:Entity {id, name})
(:Material {id, name})
(:Property {id, kind: "YoungModulus", value, unit, range, confidence, source,
            measurement_method, estimation_method, timestamp, validity, uncertainty})
(:PhysicalModel {id, kind: "RigidBodyModel"})
(:PhysicsProfile {id, mass, density, inertia, friction, restitution, damping, stiffness,
                  compliance, viscosity, solver_type, solver_iterations,
                  collision_profile, approximation_level})
(:Observation {id, kind, source, timestamp, coordinate_system, confidence, noise,
               resolution, sampling_rate})
```

## Edge kinds

An edge is `{ to: NodeId, relation: RelationKind, condition: Option<Condition> }`. The relation vocabulary comes from `02_physics_ontology.md` §22 and must support *conditional* relations, not a bare taxonomy. The 36 base relations:

```
IS_A, INSTANCE_OF, HAS_MATERIAL, HAS_PHASE, HAS_PROPERTY, HAS_STATE, HAS_ENERGY, EXISTS_IN,
ACTS_ON, INTERACTS_WITH, INTERACTS_VIA, PARTICIPATES_IN, UNDERGOES, GENERATES,
PROPAGATES_THROUGH, TRANSFERS_TO, CONVERTS_TO, DISSIPATES_TO, MODELED_BY, GOVERNED_BY,
SOLVED_BY, APPROXIMATED_BY, OBSERVED_BY, MEASURED_BY, ESTIMATED_BY, INFERRED_FROM,
VALIDATED_BY, DEPENDS_ON, CAUSES, RESULTS_IN, REQUIRES, ENABLES, SUPPRESSES,
INCREASES, DECREASES, AFFECTS
```

| Set | Relations |
|---|---|
| Spatial (3DGS-facing), §23 | `INSIDE`, `OUTSIDE`, `INTERSECTS`, `CONTACTS`, `ABOVE`, `BELOW`, `NEAR`, `FAR`, `ATTACHED_TO`, `CONTAINS`, `CONNECTED_TO` |
| Temporal, §24 | `BEFORE`, `AFTER`, `DURING`, `STARTS_AT`, `ENDS_AT`, `PERSISTS_UNTIL` — for `Observation`, `SimulationState`, `Process`, `Collision`, `Wave`, `PhaseTransition` |
| Phase transition, §3 | `MELTS_TO`, `EVAPORATES_TO`, `IONIZES_TO`, `FREEZES_TO`, `CONDENSES_TO`, `SUBLIMATES_TO` |
| Energy, §10 | `CONVERTS_TO`, `TRANSFERS_TO`, `DISSIPATES_TO`, `STORES`, `RELEASES`, `ABSORBS` |
| Hypothesis / Experiment, §18 | `SUPPORTS`, `ASSUMES`, `TESTED_BY`, `MEASURES` |

Edges may carry an optional conditional qualifier, e.g. `{relation: DECREASES, condition: "temperature > threshold"}`. `GVPE-GPH-002` requires every causality and energy-flow relation type to be expressible in the schema, in conditional form. Two relation names appear in the §1.A graph sketch but are **not** in the §22 vocabulary — `CARRIES` (toward `Energy`, where §22 lists `HAS_ENERGY`) and `PARTICIPATES_IN` (toward `Process`, where §13 uses `UNDERGOES`); both are transcribed as written rather than silently reconciled.

## Node vs property vs runtime-only data

This table (`03_graph_schema.md` §2) is the enforcement mechanism for Ontology Review rule 11.

| Data shape | Destination | Example |
|---|---|---|
| High-semantic, high-connectivity, has provenance / confidence / history | **Node** (Physics Knowledge Graph) | a measured `YoungModulus` from an `Experiment` |
| Pure numeric, low-semantic, high-frequency-changing | **Property / State storage**, not a permanent node | `position.x = 1.284` |
| Per-frame simulation output at scale | **Runtime State** — never the Graph | — |

The graph is also not a time-series simulation database: millions of per-frame `State` writes must never land in it. Runtime State lives in memory only; Simulation Snapshots in periodic binary snapshots; Keyframe States sparsely. Only Semantic State (e.g. "body came to rest") and Observation State (tied to an `Observation` node) are graph-eligible, and only if conditions are met. High-frequency data goes to binary snapshots, time-series storage or simulation caches; the Graph stores *indices into* or *summaries of* that data, never the data itself.

## Query patterns the schema must support

`03_graph_schema.md` §6 lists three, all compiler-time or tooling-time only: **direct lookup** of `Entity → Property` by kind, used offline by the compiler; **bounded traversal** for causal chain reconstruction with an explicit hop-count cap; and the **provenance walk** `Result ← VALIDATED_BY ← Simulation ← TESTED_BY ← Hypothesis ← SUPPORTS ← Observation`. No listed pattern requires unbounded multi-hop search at simulation time. Schema evolution discipline: any change must state which of the eleven Ontology Review categories it touches, and a change requiring re-population of committed MVP instance data is a **breaking migration** that must be flagged, not silently merged.

## Physics Vector Space — design only

**Status: design only. No `gvpe-vector` crate exists in the current workspace.** The design is specified in `11_vector_design.md` and `22_vector_detailed_design.md`; embedding dimensionality, encoder architecture and ANN index technology are explicitly deferred to a later spike.

- `PhysicsSignature` is **multi-vector**, never a single undifferentiated embedding (`GVPE-FR-006`), with sub-signatures `MaterialSignature`, `MotionSignature`, `DeformationSignature`, `InteractionSignature`, `ContactSignature`, `EnergySignature`, `WaveSignature`, `FieldSignature`, `EnvironmentSignature`, `SolverSignature`.
- `ObservedPhysicsSignature` / `SimulatedPhysicsSignature` / `KnownPhysicsSignature` must be **type-level distinct**, not merely tag fields (`GVPE-VEC-002`), so incompatible sources are never cross-compared.
- Extraction never happens on the `step(dt)` call chain; retrieval runs at 1–30 Hz or purely event-triggered, never once per physics step (`GVPE-VEC-001`).
- Retrieval proposes, physics verifies: search returns candidates, and the final answer is arbitrated by the physics comparison / optimization step.
- `VectorIndex` is specified as a flat-scan implementation over `(EntityId, PhysicsSignature)` entries, O(N·k), replaceable by an ANN structure later with the interface held fixed.

## Physics Compiler — compile-time knowledge to POD

**Status: design only. There is no `gvpe-compiler` crate in the current workspace**; the compiler exists as a trait plus algorithm in the design documents. Per `01_requirements.md` §11 it is outside the MVP runtime-acceptance gate.

`PhysicsProfile` is the **only** structure the Graph / Vector / Compiler hands to the Runtime. `GVPE-FR-003` requires it to be flat, POD-friendly, and to contain **no graph node references and no vector handles**:

```
PhysicsProfile { mass, density, inertia, friction, restitution, damping, stiffness, compliance,
                 viscosity, solver_type, solver_iterations, collision_profile,
                 approximation_level }
```

The lowering is a single-hop, offline pass:

```rust
fn compile(store: &GraphStore, entity: NodeId) -> Result<PhysicsProfile, CompileError> {
    let material = follow_edge(store, entity, RelationKind::HasMaterial)
        .ok_or(CompileError::MissingRequiredEdge("HAS_MATERIAL"))?;
    let model = follow_edge(store, entity, RelationKind::ModeledBy)
        .ok_or(CompileError::MissingRequiredEdge("MODELED_BY"))?;
    let mass        = read_property_f32(store, material, PropertyKind::Mass)?;
    let density     = read_property_f32(store, material, PropertyKind::Density)?;
    let friction    = read_property_f32(store, material, PropertyKind::Friction).unwrap_or(DEFAULT_FRICTION);
    let restitution = read_property_f32(store, material, PropertyKind::Restitution).unwrap_or(DEFAULT_RESTITUTION);
    let solver_type = match node_kind_attr(store, model, "kind") {
        "RigidBodyModel" => SolverTypeId::SequentialImpulse,
        "PBDModel" | "XPBDModel" => SolverTypeId::Xpbd,
        other => return Err(CompileError::UnsupportedModel(other.to_string())),
    };
    Ok(PhysicsProfile { mass, density, friction, restitution, solver_type, /* ... */ ..Default::default() })
}
```

Every field read goes through `read_property_f32`, which calls `bounded_traverse` with `max_depth = 1`. The compiler therefore performs only direct property lookups and **never** an unbounded graph search, including at compile time. `CompileError::UnsupportedModel` is the runtime enforcement of the "registered law / model / solver" traceability table: declaring a `PhysicalModel` with no solver entry fails compilation explicitly instead of silently producing a meaningless `PhysicsProfile`. `CompileError` is a distinct type from the Runtime's `InitError`, keeping the compiler / runtime boundary in the type system (see [[Error-Codes]]). A compile round-trip test is specified to assert that a compiled profile equals a hand-constructed one, which requires `PhysicsProfile` to derive `PartialEq`.

## Write-path guard and ONT-ISS-001

`ONT-ISS-001` (severity Medium) records that the rule "never bulk-persist per-frame `State`" was stated but not enforced in code. The design closes it with a threshold guard, and specifies a bounded traversal with a hard depth cap so that no unbounded-depth code path exists in the query function, with conditional edges evaluated during traversal:

```rust
fn write_state_batch(store: &mut GraphStore, states: &[StateWrite]) -> Result<(), GraphError> {
    if states.len() > BULK_STATE_WRITE_THRESHOLD {
        return Err(GraphError::BulkStateWriteRejected {
            count: states.len(), threshold: BULK_STATE_WRITE_THRESHOLD,
            hint: "per-frame State 属于 Runtime/Snapshot 存储, 而非 Graph — 见 03_graph_schema.md §4",
        });
    }
    for s in states { store.upsert_state_node(s)?; }
    Ok(())
}
```

**Status: this guard is specified in the detailed design; treat it as a design-level closure of `ONT-ISS-001`, not as a verified shipped control.**

## Backend selection

`16_dependency_license.md` owns the backing-store decision, and that decision is **still open**; no production graph or vector database is locked in (`NG4`, `OQ-02`). What is decided: `GraphStore` uses a `HashMap` fallback giving O(1) point lookup and O(deg) neighbour lookup — the concrete fallback that stays usable regardless of how the licence review concludes. Graph databases are **explicitly rejected as core dependencies** (`neo4j-rs`, `memgraph`, `indradb`) under `GVPE-PROHIBIT-03`; `petgraph` may serve as an offline tool or dev-dependency but must not enter the core solve path. Vector databases are rejected as core dependencies (`lancedb-rs`, `qdrant-client`, `milvus`, `pinecone`) under `GVPE-PROHIBIT-04`. Physics engines are rejected outright (`rapier`, `bullet-rs`, `physx-rs`, `jolt-rs`, `box2d-rs`, `nphysics`, `parry`) under `GVPE-PROHIBIT-01` / `-02`; ML and inference runtimes under `-05` (`tch`, `candle-core`, `candle-nn`, `burn`, `ort`, `tract`); and no async runtime is used (`tokio`, `async-std`, `smol`, `embassy`). Any graph or vector database must pass the full licence matrix in `16_dependency_license.md` §2 before being locked in (`GVPE-LIC-001`).

## 3DGS future direction — Phase 2+, non-MVP

**Status: Phase 2+, explicitly outside MVP (`NG2`), and explicitly non-blocking.** GVPE does not implement 3DGS reconstruction itself; `gvpe-3dgs` would consume external reconstruction output and emit `Observation` nodes. Neither `gvpe-3dgs` nor `gvpe-inference` exists as a crate. The intended closed loop needs **no new ontology node types**, which is itself the evidence that the "no destructive migration" promise holds for this extension:

```
Dynamic 3DGS → Temporal Feature → Motion Feature → Deformation Feature
    → ObservedPhysicsSignature → Vector Retrieval → Graph Hypothesis
    → Candidate PhysicsProfile → Rust Simulation → SimulatedPhysicsSignature
    → Error → Parameter Optimization
```

`gvpe-3dgs` never touches the runtime or solver directly; its interaction goes through the same compiler-mediated boundary as every other Graph / Vector consumer. All modules named in that design sit strictly above the compiler in the dependency graph, so their absence or incompleteness cannot affect `AC-01` / `AC-02` / `AC-03`. Deliberately unspecified: the optimization algorithm, the number of retrieval candidates per iteration, and the convergence criterion — all deferred until real Observation data exists.

## Fluid and FEM reservation — interface only

**Status: interface-only reservation, deliberately not implemented (`NG1`).** `24_fluid_fem_reservation_design.md` bounds the gap rather than leaving it silent. Reserved surface: `ShapeDesc::FluidRegion { bounds: Aabb, kind: FluidKind }` in `gvpe-shape`, and a graph-side `MechanicalBehaviorHint { RigidBody, Xpbd, Fluid, GeneralFem }` that is an attribute value on `NodeKind::Entity`, not a new `NodeKind` variant. The reserved interface costs nothing at runtime.

Any graph node requesting a fluid or general-FEM model fails explicitly at compile time with `CompileError::UnsupportedModel("FluidBehavior")` — the same explicit-failure discipline as a graph authoring typo, never a silent fallback to a wrong approximation. The document's stated reasons for not forcing these into `ConstraintRow`: fluid needs a per-substep neighbourhood density field and a pressure projection step, while general FEM needs global stiffness assembly plus a sparse linear solve per step — structurally different from the local per-row iteration of sequential impulse and XPBD. It also requires CI to carry a contractual reminder that fluid and FEM are not delivered, to stop future contributors misreading the reserved interface as a promise.

## GPU backend plan — trait only

**Status: Phase N+, trait-only reservation. No `gvpe-gpu` crate exists; the design ships no compute shader source and `dispatch_solve` is unimplemented.** `NG3` excludes a GPU compute backend from MVP while requiring that the architecture not block one. The reserved surface is a single trait, with the runtime holding it as a trait object behind the Cargo feature `gpu-solver` (default off, zero cost when disabled), depending on no concrete Vulkan or D3D type:

```rust
trait GpuSolverBackend {
    fn upload_bodies(&mut self, states: &BodyStateSoA) -> GpuBufferHandle;
    fn upload_constraints(&mut self, rows: &[ConstraintRow]) -> GpuBufferHandle;
    fn dispatch_solve(&mut self, bodies: GpuBufferHandle, rows: GpuBufferHandle, iterations: u32);
    fn download_bodies(&mut self, handle: GpuBufferHandle, out: &mut BodyStateSoA);
}
```

The design's "does not obstruct GPU adoption" claim is argued as an audit rather than an assertion: every `BodyStateSoA` field is already a flat, `#[repr(C)]`-eligible `Vec` with no pointer chasing or heap nesting, and the only non-GPU-native element is the `bool` `sleeping` field, packed to `u32` (0/1) at upload and unpacked at download. GPU dispatch granularity is the **physics island**, reusing the parallel boundary the CPU scheduler already uses rather than inventing a new partition. GPU broad- and narrow-phase collision detection is explicitly out of scope. The determinism rule the design adds: because GPU float reduction order is not guaranteed to match the CPU's, nor across vendors, **`Deterministic` mode must always run on the CPU path (`GpuSolverBackend::none()`); only `Fast` mode may select a GPU backend.**

## Status matrix

| Layer | Crate today | Status |
|---|---|---|
| Simulation Space (the engine) | `gvpe-math`, `gvpe-core`, `gvpe-memory`, `gvpe-shape`, `gvpe-collision`, `gvpe-dynamics`, `gvpe-solver`, `gvpe-scheduler`, `gvpe-ffi` | **Implemented** — the shipped, independently runnable engine |
| Test support | `gvpe-mock`, `gvpe-it` | **Implemented** — see [[Testing-Strategy]] |
| Physics Knowledge Graph | `gvpe-graph` | Present as a crate, but **outside the MVP runtime-acceptance gate**; schema, store, traversal and write guard are design documents (`Draft`) |
| Physics Compiler | none | **Design only** — `trait PhysicsCompiler` plus the `compile()` lowering; no crate |
| Physics Vector Space | none | **Design only** — signatures and `VectorIndex`; no crate, ANN deferred |
| 3DGS / inference | none | **Planned, Phase 2+**, explicitly non-MVP and non-blocking |
| Fluid / FEM | `gvpe-shape` variants only | **Reserved / interface-only, not implemented** (`NG1`) |
| GPU compute backend | none | **Planned, trait-only**, feature `gpu-solver` default off, not in MVP (`NG3`) |
| Ontology / graph schema | — | **Design baseline**; documents marked `Draft`; schema completeness is a requirement, not a shipped database |

## Related pages

[[Home]] · [[Architecture]] · [[Crates]] · [[Design-Principles]] · [[Physics-Concepts]] · [[FFI]] · [[Performance]] · [[Roadmap]] · [[Documentation-Index]]

## Source documents

- [`docs/01_architecture/03_graph_schema.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/03_graph_schema.md) — three graphs, node/property/runtime classification, compile-only boundary, query patterns, example node schemas
- [`docs/00_foundation/02_physics_ontology.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/00_foundation/02_physics_ontology.md) — the §22 relation vocabulary and the relation sets tabulated above
- [`docs/04_detailed_design/21_graph_compiler_detailed_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/21_graph_compiler_detailed_design.md) — `NodeKind` closed enum, `GraphStore`, bounded traversal, write guard, `compile()` lowering, round-trip test
- [`docs/00_foundation/00_vision.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/00_foundation/00_vision.md) — invariant, three spaces, prohibitions, signature families
- [`docs/00_foundation/01_requirements.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/00_foundation/01_requirements.md) — `GVPE-GPH-*` / `GVPE-VEC-*` / `GVPE-FR-003` / `GVPE-FR-005`, MVP scope, non-goals `NG1`–`NG5`
- [`docs/05_future/13_3dgs_future_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/05_future/13_3dgs_future_design.md) — 3DGS inversion loop shape, module boundaries, non-blocking guarantee
- [`docs/02_modules/24_fluid_fem_reservation_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/24_fluid_fem_reservation_design.md) — fluid/FEM interface reservation and explicit non-goals
- [`docs/04_detailed_design/25_gpu_backend_detailed_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/25_gpu_backend_detailed_design.md) — `GpuSolverBackend` trait, feature gating, island dispatch granularity, determinism rule
- [`docs/03_cross_cutting/26_tech_selection.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/03_cross_cutting/26_tech_selection.md) — technology selection, the §18.13 explicit rejection list, `NodeKind` / `VectorIndex` data shapes
- [`docs/02_modules/11_vector_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/11_vector_design.md) and [`docs/02_modules/22_vector_detailed_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/22_vector_detailed_design.md) — multi-vector signatures, type-level distinctness, `VectorIndex` flat scan
