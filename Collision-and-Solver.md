# Collision and Solver

**Language:** English | [中文](Collision-and-Solver-zh)

This page covers the collision pipeline and the rigid-body constraint solver: broad phase, narrow phase, shape description, the Sequential Impulse solver, warm-starting, friction, sleeping, numerical guards and degenerate cases. It is assembled from `06_collision_design.md` (DOC-06), `07_solver_design.md` (DOC-07), `20_shape_advanced_design.md` (DOC-20) and `21_shape_basic_design.md` (DOC-21) plus the shipped crate sources, and it is explicit about where the two disagree.

Related pages: [[Architecture]], [[Crates]], [[Physics-Concepts]], [[Memory-and-Layout]], [[Parallelism]], [[Error-Codes]], [[Testing-Strategy]].

## 1. Pipeline shape and the binding rule

```
Broad Phase → Narrow Phase → ContactManifold → gvpe-constraint rows → solver
```

The rule governing the output side comes from `02_physics_ontology.md` §9: a `ContactManifold` produced by narrow phase is a **runtime constraint**, never a graph `Constraint` node. DOC-06 §7.1 restates this as a hard contract — the manifold feeds the solver's `ContactConstraint` rows and nothing else.

## 2. Broad phase: SAP behind a one-function interface

DOC-06 §6.1 lists the candidates and the rationale: SAP fits mostly-coherent frame-to-frame motion and is "simplest to self-implement correctly first", so it is the MVP pick; Dynamic AABB Tree is the strong second candidate; BVH is deferred as more complex to build; Spatial Hash is deferred and to be revisited if MVP scenes are grid-like. DOC-06 §7.2 then fixes the entire public surface, so the algorithm can be swapped without touching the constraint or solver crates:

```rust
fn broad_phase(bodies: &[Aabb]) -> Vec<(BodyIndex, BodyIndex)>
```

The shipped `gvpe-collision` matches that signature, with `pub type BodyIndex = u32`. Its SAP is one-dimensional along X followed by a 3D secondary check: collect `(idx, min_x, max_x)` triples, sort ascending by `min_x`, maintain an active list retaining entries whose `max_x >= new.min_x`, run the 3D overlap test, and emit every `(i, j)` pair with `i < j`. Sorting is `O(n log n)`; the sweep is worst-case `O(n^2)` (fully overlapping scenes) and close to `O(n + k)` for coherent motion, where `k` is the number of real overlapping pairs. Boundaries: fewer than 2 bodies returns an empty `Vec`, and a degenerate AABB (`min > max` on any component) still participates in overlap testing as a conservative choice, with the caller expected to guarantee `min <= max`. There is no incremental state between calls — the index is rebuilt every frame, and incremental SAP is a v0.8+ item that will not change the function's semantics.

DOC-20 §20.5 adds the broad-phase implication of mesh/heightfield shapes: those are almost always static bodies, and SAP's insertion sort already never reorders zero-velocity entries — stated explicitly so the interaction is deliberate rather than accidental.

## 3. Narrow phase: the designed algorithms

DOC-06 §6.3 fixes the split: **SAT** (Separating Axis Theorem) is primary for Box-Box, Box-Plane and Sphere-Box in MVP; **GJK** is reserved for convex hull support, post-MVP; **EPA** is reserved and pairs with GJK for penetration depth once convex hulls land. The MVP shape subset is Sphere, Box and Plane, with Capsule, Convex Hull, Triangle Mesh, Heightfield and Compound reserved (DOC-06 §6.2).

DOC-20 §20.1 extends `ShapeDesc` with the five reserved variants, sharing heavy immutable assets through `Arc`:

```rust
enum ShapeDesc {
    Sphere { radius: f32 },
    Box3 { half_extents: [f32; 3] },
    Plane { normal: [f32; 3], offset: f32 },
    Capsule { radius: f32, half_height: f32 },
    ConvexHull { points: Arc< [f32; 3] > },
    TriangleMesh { vertices: Arc< [f32; 3] >, indices: Arc<[u32]>, bvh: Arc<MeshBvh> },
    Heightfield { heights: Arc<[f32]>, width: u32, depth: u32, cell_size: f32 },
    Compound { children: Vec<(Transform, Box<ShapeDesc>)> },
}
```

Using `Arc` here is explicitly tied to the hot-path discipline in [[Memory-and-Layout]]: cloning an `Arc` is not itself on the hot path (shapes do not change frame to frame); only the collision queries against them are.

The algorithm-side abstraction is `SupportFn`, which is what keeps GJK shape-agnostic — adding a new convex primitive means adding a `SupportFn` impl, not editing the GJK loop:

```rust
trait SupportFn { fn support(&self, direction: [f32; 3]) -> [f32; 3]; }
```

GJK iterates a simplex in Minkowski space and bails out conservatively at `GJK_MAX_ITERATIONS`, returning `NoOverlap` rather than reporting a penetration it is not sure about. EPA then expands a polytope from the overlap simplex, terminating when the expansion falls below `EPA_TOLERANCE` and building the manifold from the closest face; typical GJK convergence is 3–7 iterations (DOC-20 §9). DOC-20 §20.4 shows the dispatch, which *extends* the SAT fast path rather than replacing it: sphere-sphere goes to an analytic closed form as the cheapest exact case, mesh and heightfield route to BVH- or cell-accelerated per-element GJK/EPA, compound recurses over children and merges manifolds, and everything else falls through to the GJK+EPA convex pair path.

## 4. Shape description and the `Shape` trait

DOC-21 §5.1 defines `gvpe-shape` as five named structs with no enum wrapper — `Sphere { radius }`, `Box3 { half_extents }` (named with a `3` suffix to avoid the `box` keyword), `Capsule { radius, half_height }` with its axis on `+Y`, `Plane { normal, offset }` as an infinite half-space, and `ConvexHull { points: Arc<[Vec3]> }`. The stated reason for skipping an enum: `Shape` is already a vtable dispatch, and the enum tag and `Arc<dyn Shape>` are both 8 bytes, so a wrapper would add redundancy.

```rust
pub trait Shape: Debug + Send + Sync {
    fn shape_type(&self) -> ShapeType;
    fn local_aabb(&self) -> Aabb;
}
```

Two constraints are worth calling out. The trait exposes only the **local** AABB, never the world AABB, because the latter needs a `Transform` and belongs to `gvpe-core` / `gvpe-collision` — this keeps `gvpe-shape` free of a `gvpe-core` dependency. And it requires `Send + Sync`, because a multi-threaded broad phase shares one `ShapeHandle`. `ShapeHandle(pub(crate) Arc<dyn Shape>)` is cheap to clone, lets many bodies share one parsed asset, frees automatically when the last reference drops, and exposes `strong_count()` primarily for test assertions rather than business logic. Local AABB per shape (DOC-21 §5.5): sphere is the symmetric `±r` cube; box is `±half_extents`; capsule is `±r` in x/z and `±(h + r)` in y; convex hull is `Aabb::from_points(points)`.

`Plane` is the special case. An infinite half-space has no finite AABB, so the MVP answer is a conservative `[-1e6, +1e6]` cube (DOC-21 §5.6). The trade-off is stated plainly: the broad phase can no longer miss a pair because of AABB degeneracy (conservative = no false negatives), but it will produce false candidate pairs, which narrow phase filters out. A future `Option<Aabb>` or separate `InfiniteShape` interface is the listed improvement.

`ConvexHull::new(Arc<[Vec3]>) -> Result<Self, ConvexError>` rejects fewer than 4 points with `ConvexError::TooFewPoints(n)`. Full convexity validation — half-space intersection, QHull, quickhull — is explicitly **not** done in MVP: the crate assumes the input is already convex and stores it, with incremental convex hull listed as the preferred first option if one is ever needed, for its numerical stability despite O(n²) average cost. The other constructors (`Sphere::new`, `Box3::new`, `Capsule::new`, `Plane::new`) cannot fail, and `Plane` does not normalise its normal — the caller guarantees it.

## 5. Where the shipped code diverges from the design docs

This is the most important section for anyone reading the source alongside the documents. The `gvpe-collision` crate root records the deviation in its own `KNOWN_GAPS` table:

| Dimension | Design doc MVP choice | Shipped v0.7 | Note |
|---|---|---|---|
| Narrow phase algorithm | SAT (DOC-06 §6.3) | **GJK + EPA** | brief explicitly required GJK+EPA; SAT deferred to v0.8 |
| Plane shape | MVP (DOC-06 §6.2) | **skipped** | Plane is non-closed, GJK does not apply; post-MVP via half-space test |
| Convex hull | post-MVP (DOC-06 §6.2) | **landed in v0.7** | point cloud treated as an implicit convex hull |
| Multi-point manifold | — | **single point** | DOC-06 §7.1 uses `SmallVec<[ContactPoint; 4]>`; v0.7 uses `Vec` |

Two further recorded gaps: `gvpe-memory` is not yet actually consumed (broad/narrow phase use `Vec` temporarily, with `Arena` / `Pool` integration planned), and the crate is not yet bridged to `gvpe-core::ShapeDesc` — it maintains its own `Shape` enum because it needs OBB rotation and hull point clouds that `gvpe-core::ShapeDesc` does not carry. The shipped contact types are `ContactPoint { position: Vec3, normal: Vec3, penetration: f32 }` and `ContactManifold { body_a: BodyHandle, body_b: BodyHandle, points: Vec<ContactPoint> }`, where `normal` is a unit-length world-space normal pointing from A to B and `penetration >= 0`, positive meaning overlap.

## 6. The solver: one row format, warm-start, and the loop

DOC-07 §6.1 is the central abstraction: every constraint type — contact constraints, friction rows, future joint constraints — unifies into a single `ConstraintRow`, and the solver iterates only that format regardless of the constraint's semantic origin. The semantic origin lives in the graph; the row is runtime constraint graph territory only (per `02_physics_ontology.md` §9).

```rust
pub struct ConstraintRow {
    pub body_a: BodyHandle,
    pub body_b: BodyHandle,
    pub jacobian: [f32; 12],  // [J_a_lin(3) | J_a_ang(3) | J_b_lin(3) | J_b_ang(3)]
    pub bias: f32,            // Baumgarte stabilization
    pub compliance: f32,      // XPBD field, reserved; MVP solver does not read it
    pub lambda: f32,          // accumulated impulse, the warm-start entry point
    pub lower: f32,           // impulse bounds; the friction cone box uses these
    pub upper: f32,
}
```

Generation 1 is Sequential Impulse, equivalently Projected Gauss-Seidel (DOC-07 §4, §6.1), and the solve loop per DOC-07 §9 is:

```
warm-start (use previous lambda) → N × GS sweep over rows within an island
  → project impulse bounds each sweep → integrate
```

**Warm-starting** means using the previous frame's accumulated `lambda` as the initial guess for this frame's iterations (DOC-07 §4); `lambda` is retained at the end of the frame for exactly that purpose (DOC-07 §7.2). In the shipped solver, `Island` stores rows contiguously and `row.lambda` survives across `solve` calls, and `Island::clear_warm_start()` zeroes every row for callers who want to disable it. The layout decision that makes this allocation-free — `lambda` accumulated inside the row — is recorded in [[Memory-and-Layout]].

Generation 2 is XPBD, reserved for Rope / Cloth / SoftBody and explicitly not implemented in MVP (DOC-07 §6.2). Because `ConstraintRow` already carries a `compliance` field that maps directly onto XPBD's parameter, landing XPBD is a solver swap, not a data model change.

## 7. Friction: the Coulomb box approximation

DOC-07 §6.3 specifies the Coulomb friction cone approximated as a box constraint, with bounds derived from the normal impulse times the friction coefficient, processed inside the sequential-impulse loop so that no separate friction-cone solve pass is needed. The shipped implementation is explicit about the formula and about it being dynamically bound:

```rust
pub fn friction_bounds(cfg: &FrictionConfig, lambda_n_acc: f32) -> (f32, f32) {
    let max_friction = cfg.mu * lambda_n_acc.abs();
    (-max_friction, max_friction)
}
```

`FrictionConfig { mu }` defaults to `0.3`. `update_friction_bounds` re-syncs the `lower` / `upper` of the two friction rows from the normal row's current `lambda` on each SI sweep — Box2D-style, because the normal impulse is itself being updated during the loop. `tangent_pair(n)` builds an orthonormal tangent pair for the contact normal, deliberately seeding from the world axis *least* aligned with `n` to avoid numerical degeneracy.

One clarification: the design documents specify no static-versus-kinetic friction split and no static friction threshold constant. What is specified is a single Coulomb coefficient per body plus the box bound above. DOC-20 §10 lists "heightfield versus sphere static friction behaves as analytically expected" as a *test fixture*, not as a threshold. The same clamped-impulse mechanism is reused for joint limits: DOC-18 §18.2 notes that a hinge limit row reuses the `lower` / `upper` clamping of the contact friction row, so one clamped-impulse abstraction serves both and joints need no new mechanism.

## 8. Sleeping: a three-state machine

DOC-07 §6.4 states the rule: a body whose linear plus angular velocity stays below a threshold for N consecutive frames transitions to `Sleeping`, and a sleeping body is excluded from `gvpe-island`'s active body count until woken by a new contact or a new external force. Semantically, `Sleeping` is a `State` in the ontology's `State` sequence, not a permanent `Property`. The shipped state machine has three states — `Static`, `Sleeping`, `Active`:

```rust
pub struct SleepConfig { pub lin_threshold: f32, pub ang_threshold: f32,
                         pub frames_below_to_sleep: u32 }
```

Defaults are 0.01 m/s linear, 0.01 rad/s angular, 10 frames (a Box2D-lite heuristic), and the comparison uses `length_squared() < threshold²` to avoid a square root. On the transition into `Sleeping` the body's linear velocity, angular velocity, accumulated force and accumulated torque are all zeroed — explicitly to avoid floating-point drift waking the body again. `wake_up` moves a body back to `Active` and resets the counter to zero. Both `tick_sleep` and `wake_up` return whether the state changed, which is what the island active-count maintenance consumes, and both are no-ops for static bodies, which never sleep and never wake. `tick_sleep` does not itself wake a body — waking is driven by external force or contact — which is what keeps the per-frame transition a function of the body's own motion plus externally signalled events.

## 9. Numerical guards and degenerate cases

| Failure mode | Handling | Source |
|---|---|---|
| `lambda` diverges to `NaN`/`Inf` during iteration | `SolverDivergence`: set the island to `Sleeping` and defer it to the next frame — conservative, crash-avoiding | `17_detailed_design.md` §13, DOC-18 §8 |
| Degenerate Jacobian, `J * M^-1 * J^T ≈ 0` (e.g. both bodies zero mass, so effective mass is infinite) | `SolverError::DegenerateJacobian` | `gvpe-solver` error type |
| Static body must not produce `NaN` | `PhysicsProfile::inverse_inertia()` returns `[0, 0, 0]`, not `[+inf, +inf, +inf]`, for `mass == 0`, to keep `NaN` out of integration | `gvpe-core` |
| `NaN` in configuration | `PhysicsProfile::validate` rejects `NaN` in every float field; `InitError` covers inconsistent `RuntimeDescriptor` input such as NaN mass or negative inertia | `17_detailed_design.md` §4.1 |
| `GJK_MAX_ITERATIONS` reached | conservative bail-out returning `NoOverlap` — a missed detection is preferred over a false penetration report | DOC-20 §8 |
| EPA expansion budget exhausted | returns a degenerate manifold: closest face normal, penetration depth taken as a lower bound | DOC-20 §8 |
| Zero `direction` passed to `Shape::support` | behaviour undefined; the caller must guarantee non-zero, which GJK and EPA both satisfy | `gvpe-shape` |
| Degenerate AABB (`min > max`) | broad phase treats it conservatively and still tests overlap | `gvpe-collision` |
| Convex hull with fewer than 4 points | rejected at construction with `ConvexError::TooFewPoints(n)` | DOC-21 §5.7 |
| `TriangleMesh` / `Heightfield` attached to a dynamic body | caught by `is_static` validation at `GvpeContext::new` | DOC-20 §8 |
| Joint referencing a destroyed body | detected via `generation` mismatch; auto-invalidated with an error, no dangling reference | DOC-18 §18.3 |
| CCD conservative lower bound is a false positive | degrades safely by falling back to the full `dt`; exceeding `MAX_CCD_ITERATIONS` returns an error and demotes the body to the non-CCD path | DOC-18 §8 |

## 10. Determinism notes

Determinism is a runtime-level concern, but two solver facts feed it. `DeterminismMode { Fast, Deterministic }` (DOC-05 §5.3) fixes constraint order in `Fast` mode to insertion order — which may vary when the graph is built in parallel — and in `Deterministic` mode to a stable canonical sort key. Since the solver's Gauss-Seidel sweeps are order-dependent, row order is exactly where a parallel build can introduce nondeterminism. Sleeping is likewise order-sensitive: a fully sleeping island is skipped entirely, so island iteration order affects which bodies integrate on a given frame. Cross-platform bit-exactness is explicitly not promised (OQ-01); only same-architecture reproducibility is. See [[Parallelism]] for the scheduling side.

## 11. CCD and joints, briefly

CCD is not implemented in MVP (DOC-07 §6.5), but DOC-18 closes that gap with a design. It triggers only for bodies whose per-frame travel exceeds a tunable constant — `travel > shape_radius * CCD_TRAVEL_RATIO` — and the constant is deliberately left to be calibrated against real benchmarks rather than guessed. The algorithm is conservative advancement using a swept bounding sphere, advancing the body to just before the TOI and re-running narrow phase at that sub-position, falling back to the full `dt` on a false positive. CCD sits after the main integrate and acts on a body subset only; it is a conditional fan-out inside an existing stage, not a new stage type. Joints (`JointRow` — Fixed, Distance, Hinge, Slider) decompose into `ConstraintRow`s and are concatenated with contact rows into a flat slice before solving, so the solver never special-cases a joint type. The only MVP joint is a minimal one used to validate the `ConstraintRow` abstraction, explicitly not a feature commitment.

## Source documents

- [docs/02_modules/06_collision_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/06_collision_design.md) — broad phase candidates, `broad_phase` interface, MVP shape subset, SAT/GJK/EPA split.
- [docs/02_modules/07_solver_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/07_solver_design.md) — `ConstraintRow`, SI/PGS solve loop, warm-start, friction box, sleeping, MVP exclusions.
- [docs/02_modules/20_shape_advanced_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/20_shape_advanced_design.md) and [docs/02_modules/21_shape_basic_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/21_shape_basic_design.md) — `ShapeDesc` extension, `SupportFn`, GJK/EPA, dispatch, error handling; `Shape` trait, `ShapeHandle`, local AABB, `Plane`, `ConvexHull` validation.
- [docs/02_modules/18_joints_ccd_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/18_joints_ccd_design.md) — `JointRow`, clamped-impulse reuse, CCD trigger and conservative advancement.
- [docs/01_architecture/05_runtime_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/05_runtime_design.md) and [docs/04_detailed_design/17_detailed_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/17_detailed_design.md) — `DeterminismMode` and constraint order; `SolverDivergence`, `InitError`, profile invariants.
- Shipped source: [`crates/gvpe-collision/src/lib.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-collision/src/lib.rs), [`crates/gvpe-solver/src/lib.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-solver/src/lib.rs), [`crates/gvpe-solver/src/sleep.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-solver/src/sleep.rs), [`crates/gvpe-solver/src/friction.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-solver/src/friction.rs), [`crates/gvpe-solver/src/error.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-solver/src/error.rs).
