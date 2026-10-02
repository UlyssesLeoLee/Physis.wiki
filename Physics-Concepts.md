# Physics Concepts

**Language:** English | [中文](Physics-Concepts-zh)

This page is the conceptual vocabulary layer of Physis / GVPE (Graph-Governed Vector Physics Engine). It gives the domain terms the project's documents use, so the code in [[Crates]] can be read against a stable vocabulary. Every term below is transcribed from the project's own requirements and ontology documents; nothing is invented for exposition.

The ontology is a **design baseline document set** (all source docs are marked `Draft`). It defines what the engine *could* represent. It does not imply that every listed concept has a running solver behind it — see [Status summary](#status-summary). For how these concepts are stored, queried and compiled, see [[Knowledge-Layers]].

## The invariant this vocabulary serves

From `docs/00_foundation/00_vision.md` §0.5, quoted because every later term depends on it:

> Even in the limiting case where Graph, Vector, AI and 3DGS are all disabled, the Rust Runtime alone must remain a complete, independently runnable, commercial-real-time, self-developed physics engine, callable from a host game engine via the C ABI.

This is `GVPE-NFR-001`, and `GVPE-NFR-002` forbids waiving it. The ontology therefore serves the *knowledge / control plane* (Graph Space), never the per-frame data plane. Because of `GVPE-PROHIBIT-03` and `-04`, no ontology term is ever evaluated on the hot path. The six `GVPE-PROHIBIT-*` clauses are binding on every downstream document:

| ID | Prohibition |
|---|---|
| `GVPE-PROHIBIT-01` | No third-party complete physics engine as the core Runtime |
| `GVPE-PROHIBIT-02` | No thin wrapper over an existing engine presented as self-developed |
| `GVPE-PROHIBIT-03` | No graph database performing real-time physics solving |
| `GVPE-PROHIBIT-04` | No vector database in the per-frame hot path |
| `GVPE-PROHIBIT-05` | No LLM / AI replacing foundational numerical physics |
| `GVPE-PROHIBIT-06` | No sacrificing real-time performance for architectural elegance |

The engine is an embeddable library, not an application: no window, no default main loop, no persistent process (`01_requirements.md` §4). `GVPE-FR-001` requires that the same `PhysicsProfile` input produce **bit-for-bit-identical** results whether or not Graph and Vector are compiled in.

## The three spaces

`00_vision.md` §0.3 partitions the system with strictly one-way dependency direction, Graph / Vector / AI → Compiler → Runtime. **Simulation Space** is the data plane — Rust native, data-oriented, cache/SIMD/thread friendly, zero or near-zero allocation, targeting 60–240 Hz. **Vector Space** is a reasoning aid holding multi-vector Physics Signatures, called at 1–30 Hz or event-triggered. **Graph Space** is the control and knowledge plane carrying concepts, properties, relations, causality, provenance and confidence, used offline and at compile time. See [[Architecture]] and [[Knowledge-Layers]].

## Top-level ontology

`02_physics_ontology.md` §1 lists the complete top-level ontology. All of it must exist *in the schema*; only a subset is populated with instances in MVP (§26).

```
Physics
├── Entity            ├── Field              ├── SolverModel
├── Matter             ├── Energy             ├── BoundaryCondition
├── Material           ├── Wave               ├── Observation
├── Phase               ├── Process            ├── Experiment
├── Property            ├── PhysicalLaw        ├── Hypothesis
├── State               ├── ConstitutiveModel  ├── Simulation
├── Force               ├── ApproximationModel ├── SimulationState
├── Interaction         ├── PhysicsProfile     ├── Constraint
└── VectorDescriptor    └── Result
```

The storage layer encodes exactly this list as a **closed enum**, so a node type outside the ontology becomes a compile error rather than a review comment (`21_graph_compiler_detailed_design.md` §21.1). The full per-node-kind list, its storage form and the edge vocabulary are covered in [[Knowledge-Layers]].

## What something *is* / *is in* / *behaves like*

The ontology's first editorial move is a three-way split that most physics APIs collapse.

| Concept | Question it answers | Values |
|---|---|---|
| `Matter` | what something **is** | `SolidMatter`, `LiquidMatter`, `GasMatter`, `PlasmaMatter`, `PorousMatter`, `GranularMatter`, `CompositeMatter`, `MultiphaseMatter` |
| `Phase` | what state it is **currently in** | `Solid`, `Liquid`, `Gas`, `Plasma`, `Supercritical`, `GranularState`, `MultiphaseState`, `MixedPhase` |
| `MechanicalBehavior` | how it behaves **mechanically** | `Rigid`, `Elastic`, `Plastic`, `ElastoPlastic`, `Viscoelastic`, `Hyperelastic`, `Brittle`, `Ductile`, `SoftBody`, `Cloth`, `Membrane`, `Rope`, `Rod`, `Shell`, `Continuum`, `GranularBehavior` |

**Binding ontology rule:** `Solid` / `Liquid` / `Gas` are *Phases*, not subtypes of `Matter`. `Water HAS_PHASE Liquid` is correct; `Water IS_A LiquidMatter` confuses an object with an object's current state and is rejected by Ontology Review.

Phase transitions carry their own vocabulary — `MELTS_TO`, `EVAPORATES_TO`, `IONIZES_TO`, `FREEZES_TO`, `CONDENSES_TO`, `SUBLIMATES_TO` — each qualifiable by a contextual `Temperature`, `Pressure`, `Energy`, `Rate`, `BoundaryCondition` or `Material` as a *conditional relation* rather than an unconditional edge. An entity may be modelled as several behaviors at once (`Steel` as both a rigid body and an elasto-plastic solid); that choice is a `PhysicalModel` / `ApproximationModel` decision, not an ontological fact about steel.

## `Property` vs `State` — the distinction that matters most

| | `Property` | `State` |
|---|---|---|
| Definition | what an entity **characteristically has** | what an entity **currently is** |
| Timescale | durable | time-indexed snapshot (`State@t0`, `State@t1`, …) |
| Listed values | see below | `Position`, `Rotation`, `LinearVelocity`, `AngularVelocity`, `Acceleration`, `ForceState`, `Momentum`, `AngularMomentum`, `Temperature`, `Pressure`, `Density`, `Stress`, `Strain`, `Deformation`, `PhaseState`, `EnergyState`, `ChargeState` |

`Property` values are grouped by category below, but the node/edge decision rule applies **per property, not per category** (§5): a measured, sourced, cross-reusable property — a specific `YoungModulus` measured by an `Experiment` — *is* a node; a value baked into a `PhysicsProfile` for one simulation is *not* node-ified.

| Category | Properties |
|---|---|
| Mass | `Mass`, `Density`, `CenterOfMass`, `InertiaTensor` |
| Mechanical | `YoungModulus`, `PoissonRatio`, `ShearModulus`, `BulkModulus`, `Hardness`, `YieldStrength`, `Toughness`, `Stiffness`, `Compliance`, `Damping`, `Friction`, `Restitution`, `Viscosity`, `SurfaceTension` |
| Thermal | `Temperature`, `HeatCapacity`, `ThermalConductivity`, `ThermalExpansion` |
| Fluid | `Pressure`, `Viscosity`, `Compressibility`, `FlowRate`, `Density`, `SurfaceTension` |
| Electromagnetic | `Charge`, `Conductivity`, `Permittivity`, `Permeability` |

Conflating a per-frame `Position` with a durable `Property` is a review failure, and it is the ontological reason raw per-frame `State` can never be bulk-persisted into the graph. Note that the source documents define no "collider" concept: contact is expressed on the runtime side as `Constraint` rows in the Runtime Constraint Graph, and on the knowledge side as `Interaction: Collision | Contact | ...` plus `Constraint: ContactConstraint | ...`.

## Forces, interactions, processes

| Concept | Arity | Values |
|---|---|---|
| `Force` | acts **on** an entity | `Gravity`, `ContactForce`, `FrictionForce`, `ElasticForce`, `DragForce`, `BuoyancyForce`, `PressureForce`, `ElectromagneticForce`, `SpringForce`, `UserAppliedForce` |
| `Interaction` | **between** entities (binary / multi-entity) | `Collision`, `Contact`, `Friction`, `Adhesion`, `Cohesion`, `Drag`, `Buoyancy`, `HeatTransfer`, `Radiation`, `ElectromagneticInteraction`, `FluidStructureInteraction`, `ParticleInteraction` |
| `Process` | what happens to a **single** entity over time | `Motion`, `Collision`, `Deformation`, `Flow`, `Oscillation`, `Vibration`, `Diffusion`, `Fracture`, `Compression`, `Expansion`, `Melting`, `Freezing`, `Evaporation`, `Condensation`, `HeatTransfer`, `PhaseTransition`, `WavePropagation`, `EnergyTransfer`, `Dissipation` |

`Force ACTS_ON Entity`; `Entity UNDERGOES Process`. Conflating `Process` with `Interaction` is a review failure: `Melting` is a `Process` an `Entity` *undergoes*, not an `Interaction` between two entities.

## Energy, wave, field

- **`Energy`** — `KineticEnergy`, `GravitationalPotentialEnergy`, `ElasticPotentialEnergy`, `ThermalEnergy`, `InternalEnergy`, `ElectromagneticEnergy`, `ChemicalEnergy`, `AcousticEnergy`, related by `CONVERTS_TO`, `TRANSFERS_TO`, `DISSIPATES_TO`, `STORES`, `RELEASES`, `ABSORBS`. Energy is never a subtype of `Matter` and never an `Entity`; it is its own node kind.
- **`Wave`** — `MechanicalWave`, `AcousticWave`, `ElectromagneticWave`, `SurfaceWave`, `PressureWave`, `ShockWave`, `ElasticWave`, with attributes frequency, wavelength, amplitude, phase, direction, propagation speed, attenuation, energy flux, polarization; related by `PROPAGATES_THROUGH`, `GENERATED_BY`, `REFLECTED_BY`, `REFRACTED_BY`, `ABSORBED_BY`, `SCATTERED_BY`, `CARRIES_ENERGY`. A wave is a travelling disturbance, *related to* its medium, never identical to it.
- **`Field`** — `GravitationalField`, `ElectromagneticField`, `PressureField`, `VelocityField`, `TemperatureField`, `DensityField`, `AcousticField`, `StressField`, `StrainField`, categorized as `ScalarField` / `VectorField` / `TensorField`; `Field EXISTS_IN` / `ACTS_ON` `Entity`. A field is a continuous quantity over space; a force is what a specific entity experiences by being in it.

## Constraint — semantic here, numeric in the runtime

The ontology defines the *type* of constraint, not the solved row: `ContactConstraint`, `DistanceConstraint`, `JointConstraint`, `FixedConstraint`, `HingeConstraint`, `SliderConstraint`, `VolumeConstraint`, `StretchConstraint`, `BendingConstraint`, `AttachmentConstraint`, `BoundaryConstraint`. `GVPE-ONT-006` makes this binding: numeric constraint rows exist **only** in the Runtime Constraint Graph, and any code path treating a graph `Constraint` node as a directly solvable entry is a defect. The node describes type and semantics; the numeric row must come through the compiler (`GVPE-FR-003`) — see [[Knowledge-Layers]].

## Law, model, approximation — and the LOD consumer

| Concept | Meaning | Values |
|---|---|---|
| `PhysicalLaw` | known law of physics — **knowledge, not an implementation obligation** | `NewtonLaw`, `ConservationOfMomentum`, `ConservationOfEnergy`, `HookeLaw`, `CoulombFriction`, `NavierStokes`, `HeatEquation`, `WaveEquation`, `MaxwellEquation`, `ConstitutiveLaw` |
| `PhysicalModel` | how an entity is approximated for computation | `RigidBodyModel`, `ParticleModel`, `SpringMassModel`, `PBDModel`, `XPBDModel`, `ElasticSolidModel`, `PlasticModel`, `FEMModel`, `FluidModel`, `IncompressibleFluidModel`, `CompressibleFluidModel`, `ShellModel`, `ReducedOrderModel` |
| `ApproximationModel` | accuracy/performance trade-off | `FullModel`, `ReducedModel`, `SimplifiedModel`, `ProxyModel`, `LODModel` |

`GVPE-ONT-007`: the *existence* of a `PhysicalLaw` node does **not** mean the runtime implements that law; the "registered laws vs implemented laws" correspondence is tracked separately. Likewise a `PhysicalModel` and the `Solver` that solves it are different nodes — `XPBDModel SOLVED_BY XpbdSolver` is the correct shape. `PhysicsLOD` consumes model and approximation levels — `LOD0 Full Simulation`, `LOD1 Reduced Simulation`, `LOD2 Approximation`, `LOD3 Cached Behavior`, `LOD4 Static` — selected by distance, screen importance, interaction importance, simulation budget, observation confidence and gameplay importance. **MVP implements only LOD0**; the remaining descriptor slots are reserved (`GVPE-FR-007`).

## Evidence, hypothesis, simulation

- **`Observation`** — `CameraObservation`, `VideoObservation`, `3DGSObservation`, `SensorObservation`, `SimulationObservation`, `ManualObservation`, `MeasurementObservation`; each records `source`, `timestamp`, `coordinate_system`, `confidence`, `noise`, `resolution`, `sampling_rate`. An observation is evidence *about* reality, never reality itself, and cannot write `State` / `Property` without a `Hypothesis` / `Experiment` provenance chain.
- **`Experiment`** — links `Material`, `Property`, `Observation`, `BoundaryCondition`, `Result`; e.g. `Experiment MEASURES YoungModulus`.
- **`Hypothesis`** — `Observation SUPPORTS Hypothesis`; `Hypothesis ASSUMES Material` / `PhysicsProfile`; `Hypothesis TESTED_BY Simulation`.
- **`Simulation`** — `Simulation USES PhysicalModel` / `PhysicsProfile`; `Simulation PRODUCES SimulationState`.

## Relation vocabulary

The ontology's relation list is a vocabulary, not a taxonomy — it must carry *conditional* relations:

```
IS_A, INSTANCE_OF, HAS_MATERIAL, HAS_PHASE, HAS_PROPERTY, HAS_STATE, HAS_ENERGY, EXISTS_IN,
ACTS_ON, INTERACTS_WITH, INTERACTS_VIA, PARTICIPATES_IN, UNDERGOES, GENERATES,
PROPAGATES_THROUGH, TRANSFERS_TO, CONVERTS_TO, DISSIPATES_TO, MODELED_BY, GOVERNED_BY,
SOLVED_BY, APPROXIMATED_BY, OBSERVED_BY, MEASURED_BY, ESTIMATED_BY, INFERRED_FROM,
VALIDATED_BY, DEPENDS_ON, CAUSES, RESULTS_IN, REQUIRES, ENABLES, SUPPRESSES,
INCREASES, DECREASES, AFFECTS
```

**Spatial** relations (3DGS-facing) are `INSIDE`, `OUTSIDE`, `INTERSECTS`, `CONTACTS`, `ABOVE`, `BELOW`, `NEAR`, `FAR`, `ATTACHED_TO`, `CONTAINS`, `CONNECTED_TO`. **Temporal** relations, for `Observation`, `SimulationState`, `Process`, `Collision`, `Wave` and `PhaseTransition`, are `BEFORE`, `AFTER`, `DURING`, `STARTS_AT`, `ENDS_AT`, `PERSISTS_UNTIL`. A **conditional example** is `HigherTemperature DECREASES Viscosity` — qualified by a monotonic dependency, not asserted unconditionally.

## The physical causality chain

The chain the whole ontology exists to support, with the working example from §25:

```
Cause → Process → StateChange → EnergyTransfer → ObservableEffect

ExternalForce --CAUSES--> Acceleration --CAUSES--> VelocityChange --CAUSES--> Collision
  --GENERATES--> Deformation --STORES--> ElasticEnergy --RELEASES--> KineticEnergy
  --GENERATES--> SoundWave
```

`AC-ONT-03` makes this a test: if a real scenario cannot be expressed as an unbroken chain, the relation vocabulary is incomplete and an `ONT-ISS` is raised.

## MVP instance scope

`02_physics_ontology.md` §26 scopes *instance population only* — the schema itself is not reduced.

| Populated in MVP | Schema present, not populated in MVP |
|---|---|
| `Entity`, `Material`, `Phase`, `Property` (subset), `PhysicalModel` (`RigidBodyModel` only), `Solver`, `PhysicsProfile`, `Simulation`, `Observation` (`SimulationObservation` only) | `Energy`, `Wave`, `Field`, `Process`, `PhysicalLaw`, `BoundaryCondition`, `Experiment`, `Hypothesis`, most of `MechanicalBehavior` |

The unpopulated set must pass the schema validator with zero instances and be fillable later without any schema change — the testable meaning of "no destructive migration" (`GVPE-ONT-005`).

## Reading the ontology against real game scenarios

`33_typical_game_scenarios.md` is the mandatory scenario library for integrators, written in runtime terms rather than ontology terms. The table is an **alignment aid**: the left column is scenario vocabulary, the right column the ontology terms defined above. The source documents do not themselves assert these pairings. Tiers are L1 (mandatory per MVP release), L2 (mandatory for performance/integration) and L3 (optional).

| Scenario (33_typical_game_scenarios.md) | Ontology vocabulary |
|---|---|
| Single Sphere Drop, 1 body from 10 m | `Entity` + `State{Position, LinearVelocity}`; `Force: Gravity` |
| Box Stack, 10 bodies, stable 5 s | `Material`, `Property{Friction}`; `MechanicalBehavior: Rigid`; `PhysicalModel: RigidBodyModel` |
| Sphere Pile, 500 bodies, broad-phase pruning | `Interaction: Collision`, `Property: Density` |
| Jointed Pendulum, hinge joint | `Constraint: HingeConstraint` — semantic node; numeric row is runtime-only |
| Sleeping Validation, 1000 bodies | changing `State` — a runtime concern, deliberately **not** graph state |
| Tower of Pisa / Bullet Through Wall | `Property{Friction, Restitution}`, `Force: ContactForce`; `Interaction` and `Process: Collision` |
| Rope Bridge, 100 segments | `MechanicalBehavior: Rope`; `PhysicalModel: XPBDModel` |
| Character Ragdoll, ~15 segments + ~14 joints | `Constraint: JointConstraint`, `MechanicalBehavior: SoftBody` |
| Newton Cradle, momentum conservation | `PhysicalLaw: ConservationOfMomentum` — law ≠ implemented |
| Destruction, soft body, cloth, vehicle | `Process: Fracture`; `MechanicalBehavior: SoftBody` / `Cloth` — **post-MVP / Gen 2** per the scenario doc |

## Ontology Review: the eleven confusion categories

Before this baseline is accepted, eleven confusions are checked; `AC-04` forbids any remaining High-severity `ONT-ISS-*`.

| # | Confusion | Distinguished in |
|---|---|---|
| 1 | Solid / Liquid / Gas misused as object classification | §2 |
| 2 | `Phase` vs `Material` | §2 / §3 |
| 3 | `Energy` treated as `Matter` | §10 |
| 4 | `Wave` treated as an `Entity` | §11 |
| 5 | `Field` vs `Force` | §12 |
| 6 | `State` vs `Property` | §6 |
| 7 | `Process` vs `Interaction` | §8 / §13 |
| 8 | `Law` vs `Model` | §14 |
| 9 | `Model` vs `Solver` | §15 |
| 10 | `Observation` vs reality | §18 |
| 11 | Graph `Node` vs runtime `State` | §6 / §9 — tracked as **`ONT-ISS-001`**, severity Medium, in the design docs |

`ONT-ISS-001` records that rule 11 was stated correctly but not yet *enforced in code* when the ontology was written; the write-path guard designed to close it is described in [[Knowledge-Layers]].

## Status summary

| Concept group | Status |
|---|---|
| `Entity`, `Material`, `Phase`, `Property` subset, `RigidBodyModel`, `PhysicsProfile`, `Simulation`, `SimulationObservation` | In the MVP schema and instance scope; runtime implemented in the Rust crates — see [[Crates]] |
| `Energy`, `Wave`, `Field`, `Process`, `PhysicalLaw`, `BoundaryCondition`, `Experiment`, `Hypothesis`, most `MechanicalBehavior` | **Schema present, instances unpopulated.** No running solver implied |
| `FEMModel`, `FluidModel`, cloth and soft body | **Reserved / interface-only, not implemented** — see [[Knowledge-Layers]] |
| The ontology schema itself | Design baseline; source documents are marked `Draft`; not a code artifact |

## Related pages

[[Home]] · [[Architecture]] · [[Crates]] · [[Design-Principles]] · [[Knowledge-Layers]] · [[Collision-and-Solver]] · [[FFI]] · [[Roadmap]] · [[Documentation-Index]]

## Source documents

- [`docs/00_foundation/02_physics_ontology.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/00_foundation/02_physics_ontology.md) — primary source for every ontology term, rule, relation and instance-scope statement on this page
- [`docs/00_foundation/00_vision.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/00_foundation/00_vision.md) — invariant, six prohibitions, three spaces, signature families
- [`docs/00_foundation/01_requirements.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/00_foundation/01_requirements.md) — `GVPE-FR-*` / `GVPE-NFR-*` / `GVPE-ONT-*` numbering, MVP scope, non-goals `NG1`–`NG5`
- [`docs/06_process/33_typical_game_scenarios.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/06_process/33_typical_game_scenarios.md) — L1/L2/L3 scenario library and performance baseline
- [`docs/01_architecture/03_graph_schema.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/03_graph_schema.md) — Runtime Constraint Graph; `Body` handle vs `Entity` node
- [`docs/04_detailed_design/21_graph_compiler_detailed_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/21_graph_compiler_detailed_design.md) — `NodeKind` closed enum as the type-level enforcement of §1
