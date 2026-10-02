# Memory and Layout

**Language:** English | [中文](Memory-and-Layout-zh)

Physis (GVPE) treats memory as a contract rather than a performance knob. Two documents govern it:
`08_memory_design.md` (DOC-08, allocation discipline for the hot path) and `58_data_layout_atlas.md`
(DOC-58, the authoritative registry of struct sizes, offsets and alignment). This page summarises both
and marks where the shipped code deviates from the design documents.

Related pages: [[Architecture]], [[Crates]], [[Design-Principles]], [[Performance]], [[Parallelism]],
[[Collision-and-Solver]], [[FFI]].

## 1. The zero-allocation constraint

`step(dt)` should perform zero or near-zero heap allocation in steady state, after warm-up. Any
allocation on the per-frame path of `gvpe-collision` / `gvpe-constraint` / `gvpe-solver` is a
**defect**, with one exception: an amortized-once growth, such as growing a persistent buffer on the
first oversized frame and then never shrinking or reallocating. The requirement behind it is
GVPE-NFR-002 — hot-path data must be cache-friendly, SIMD-friendly and support zero allocation
(DOC-08 §8.1, §10).

The second constraint is structural. Hot-path buffers must be flat, contiguous, alignable arrays
(struct-of-arrays); `Vec<Box<dyn Trait>>` and any other pointer-chasing structure is forbidden on the
hot path (DOC-08 §8.3). DOC-08 §7.2 states that this shape rule is why the broader architecture's "no
GPU redesign needed" claim holds: core types can be uploaded to a GPU buffer as-is, because nothing on
the hot path is pointer-chased.

## 2. Allocation strategy by subsystem

| Strategy | Used by |
|---|---|
| Arena | per-frame scratch (contact pairs, manifolds) — reset, not freed, each frame |
| Pool | fixed-size recyclable objects (e.g. `ConstraintRow` slots) |
| Slab | body/entity storage with stable indices across frames |
| Frame allocator | short-lived per-step temporaries |
| Preallocation | worst-case buffers from `RuntimeDescriptor` body counts, at scene setup |

Source: DOC-08 §8.2 (English body) and §6.1 (Chinese body) — the two agree. The mapping discipline of
DOC-08 §6.2 sends per-frame short-lived objects (contact pairs, manifolds, temporary Jacobians) to an
arena, fixed-size recyclable objects to a pool, and body/entity storage with cross-frame stable indices
to a slab.

## 3. `FrameScratch` and the per-frame lifecycle

The scratch lifecycle is the load-bearing mechanism (DOC-08 §7.1 / §8.4):

```rust
struct FrameScratch { arena: Arena }
impl FrameScratch {
    fn begin_frame(&mut self) { self.arena.reset(); }   // O(1), no dealloc
}
```

`begin_frame` is called once per `step(dt)`, before Broad Phase, and nothing allocated from the arena
survives past `end_frame` — the borrow checker enforces this by scoping arena-allocated references to
the frame's lifetime. The frame flow (DOC-08 §9) is `begin_frame()` → apply forces / broad phase /
narrow phase / contact generation / island build / constraint solve / integrate / CCD / output, with all
allocations served from arena / pool / slab / prealloc → `end_frame()`, a logical end with no
deallocation.

## 4. Allocators shipped in `gvpe-memory`

`Arena` is a bump allocator with O(1) allocation and O(1) reset, designed to be **thread-local** (one
per worker, to avoid lock contention). It is built with `Arena::with_capacity(capacity)`, allocates via
`Arena::alloc<T>(&self, val: T) -> Result<&mut T, ArenaError>`, and reports exhaustion as
`ArenaError::Overflow { needed, available }`. The `alloc` signature is a safety boundary: the caller
must not hold references across a `reset()`, nor write a `T` that can panic. `Pool<T>` recycles
fixed-size objects, and `Slab<T>` is a generational pool with use-after-free detection, exposing
`SlabHandle` and `SlabError`. The crate also carries the safety policy the workspace inherits: every
`unsafe` block needs a `// SAFETY:` comment, and all crates must pass miri (CI-enforced).

## 5. Three layout strategies

| Strategy | Meaning | Applies to | Performance effect |
|---|---|---|---|
| AoS (Array of Struct) | standard C-style struct | cold paths, configuration, error types | poor field locality |
| SoA (Struct of Array) | fields split into separate arrays | hot paths, hot data | cache-friendly, SIMD-friendly |
| AoSoA (Array of Struct of Array) | SoA within a chunk, AoS across chunks | some scenarios | balanced |

DOC-58 §1.2 gives the selection rules: whole objects used frequently → AoS; single field processed in
bulk (integration, force computation) → SoA; occasional cross-field access → AoSoA with chunk size 64
or 128; across the FFI boundary → AoS + `#[repr(C)]` + `bytemuck::Pod`; GPU upload → SoA + compact
arrays. DOC-05 §5.1 reinforces this for hot-path body/contact data in `gvpe-dynamics` /
`gvpe-constraint`, fixing the preference order as **SoA → AoSoA → Chunk → SIMD Block**, strictly
preferred over AoS, because AoS degrades both cache-line utilisation and SIMD-lane fill at the body
counts this engine targets.

## 6. Alignment, padding, endianness, and the Hot/Warm/Cold split

- Default alignment is 4 bytes; SIMD paths use 16 or 32 bytes via `#[repr(C, align(16))]` / `align(32)`.
- Padding is explicit, and only where `bytemuck::Pod` derivation requires it, so the compiler cannot
  reorder fields silently. Across FFI an explicit `align` prevents ABI differences.
- Endianness is assumed little-endian (x86_64 / aarch64 primary); `transmute` is not used across
  endianness. Serialisation is post-MVP, with `zerocopy` / `rkyv` under evaluation (DOC-58 §1.4).

The runtime design adds the Hot / Warm / Cold classification (DOC-05 §5.2): Hot data (position,
velocity, contact impulse) is SoA and cache-line aligned; Warm data (mass, inertia, material profile
references) is SoA and may share cache lines with Hot; Cold data (debug names, provenance references,
LOD metadata) is separately allocated and never interleaved with Hot. Layout decisions must also
account for false sharing, which DOC-05 §5.2 flags specifically across scheduler-parallel islands —
see [[Parallelism]].

## 7. Handle types

```rust
#[repr(C)]
pub struct BodyHandle { pub index: u32, pub generation: u32 }       // size = 8, align = 4
#[repr(C)]
pub struct ConstraintHandle { pub index: u32, pub generation: u32 } // size = 8, align = 4
#[repr(C)]
pub struct IslandHandle(pub u32);                                    // size = 4, align = 4
```

Source: DOC-58 §2.1. The `generation` field is what makes use-after-free detectable; the slab allocator
relies on the same mechanism, and DOC-18 §18.3 states that a joint referencing a destroyed body is
detected via generation mismatch and auto-invalidated.

## 8. `PhysicsProfile` — the POD contract

`PhysicsProfile` is the POD physical property block that the graph/compiler side produces and the
simulation side consumes. DOC-58 §2.2 fixes its layout, and the shipped `gvpe-core` type matches it.
Fields are ordered by descending access frequency: `mass` at 0, `density` at 4, `inertia: [f32; 9]`
(the flattened 3×3 row-major tensor) at 8–43, then `friction` 44, `restitution` 48,
`damping_linear` 52, `damping_angular` 56, `stiffness` 60, `compliance` 64, `viscosity` 68,
`solver_type` 72 (`u8`), `solver_iterations` 74 (`u16`), `collision_profile` 76, `approximation_level`
78 (`u8`) and one explicit padding byte at 79 — **size 80, align 4**.

The rationale recorded in DOC-58 §2.2 and honoured in code: `inertia` is a raw `[f32; 9]` rather than
`Mat3` to avoid a dependency and simplify FFI; padding is explicit to prevent compiler reordering; and
`Pod` / `Zeroable` are implemented by hand with a `SAFETY` note that all fields are trivially POD.

Invariants enforced by `PhysicsProfile::validate` (per DOC-17 §1.2): `mass >= 0` with `mass == 0`
meaning a static body; when `mass > 0`, `density > 0` and the inertia diagonal `[Ixx, Iyy, Izz]`
(indices 0/4/8) must be positive; `friction`, `restitution`, `damping_linear` and `damping_angular` must
lie in `[0, 1]`; `compliance >= 0` and `viscosity >= 0`; `solver_iterations >= 1`; and every float field
must be non-`NaN`. A deliberate numerical-safety choice: `inverse_inertia()` returns `[0, 0, 0]` for a
static body rather than `[+inf, +inf, +inf]`, specifically to keep `NaN` out of integration.
`default_solid()` uses mass 1.0, density 1000.0, friction 0.5, restitution 0.1, damping 0.01/0.01 and
`solver_iterations = 10`; `default_static()` is the same with `mass = 0`.

## 9. `BodyState`: the AoS / SoA split

DOC-58 §2.3 shows both forms of the same data. The cold-path AoS form is `BodySpec { shape, 
initial_transform, profile, is_static }`. The hot-path SoA form is:

```rust
pub struct BodyStateSoA {
    pub positions: Vec<Vec3>,          pub velocities: Vec<Vec3>,
    pub angular_velocities: Vec<Vec3>, pub orientations: Vec<Quat>,
    pub forces: Vec<Vec3>,             pub torques: Vec<Vec3>,
    pub sleep_states: Vec<SleepState>, pub indices: Vec<u32>,
}
```

Each field is an independent `Vec` for cache friendliness; cross-field access is aligned by index, and
each `Vec` is vectorised independently on the SIMD path. `forces` and `torques` are accumulated and
reset every frame. DOC-58 §3 records the decision table: `BodyState` fields SoA, `PhysicsProfile` AoS/POD,
`ConstraintRow` AoS/POD in an array, `ContactPoint` AoS/POD, `BodyHandle` AoS/POD, solver scratch SoA,
`ShapeDesc` an AoS enum (tag + union), island data per-island SoA.

## 10. `ConstraintRow`

The single row format the solver iterates (DOC-58 §2.4) is 88 bytes at align 4: `body_a` 0–7,
`body_b` 8–15, `jacobian: [f32; 12]` 16–63 (four 3D vectors), `bias` 64, `compliance` 68, `lambda` 72,
`lower_limit` 76, `upper_limit` 80, `constraint_type` 84 (`u8`) and 3 padding bytes 85–87. `lambda` is
accumulated inside the row specifically to avoid a per-step allocation. See [[Collision-and-Solver]]
for the solver semantics. One naming note: the atlas says `lower_limit` / `upper_limit`, while
DOC-07 §6.1 and the shipped `gvpe-solver` type say `lower` / `upper`.

## 11. Contact manifold and math primitives

DOC-58 §2.5 gives `ContactPoint` as 44 bytes at align 4 — `position_a` and `position_b` (12 bytes each),
`normal` (12), `penetration` (4) and `feature_id` (4) — and `ContactManifold` as
`{ points: SmallVec<[ContactPoint; 4]>, normal, friction, restitution, warmstart_impulse }`. The
`ContactPoint` is POD; the manifold uses `SmallVec` to avoid heap allocation for the typical 1–4 point
case; and `SmallVec` must **not** cross the FFI boundary — FFI uses a raw slice plus a length (see
[[FFI]]). DOC-58 §2.5's manifold carries a `warmstart_impulse`, whereas DOC-06 §7.1's is the leaner
`{ body_a, body_b, points }`; the shipped `gvpe-collision` type follows DOC-06, since warm-starting is
implemented in the solver via `ConstraintRow::lambda` instead.

DOC-58 §2.6 sizes the math primitives: `Vec3` 12 bytes / align 4 with no padding; `Quat` 16 / 16
(`repr(C, align(16))`, SIMD-friendly); `Transform` 28 / 16 with 4 bytes of padding before `rotation`;
`Mat3` 36 / 4, row-major C-style. `Vec3` and `Quat` being trivially POD is what lets the atlas assert
`Pod` for them and lets `Aabb` / `Transform` cross the FFI boundary by value.

## 12. Layout is verified by tests

DOC-58 §5 specifies a `test_layouts` test and states that **CI must run it so the layout cannot
drift**. It asserts `size_of` / `align_of` for `BodyHandle` (8/4), `PhysicsProfile` (80/4),
`ContactPoint` (44) and `Transform` (28/16), and calls a `fn assert_pod<T: bytemuck::Pod>()` helper on
`BodyHandle`, `PhysicsProfile`, `ConstraintRow`, `ContactPoint`, `Vec3`, `Quat`, `Transform` and
`Mat3`. The test is a two-in-one: the size and alignment assertions catch accidental reordering or
padding changes, while `assert_pod` is a compile-time proof that each type is safe to reinterpret as
bytes. The second is the one GPU upload and `#[repr(C)]` FFI actually depend on. See
[[Testing-Strategy]] and [[Build-and-Testing]].

## 13. Change management

DOC-58 §6 makes the ABI consequences explicit: any field change to a `#[repr(C)]` type is a
**breaking change**, routed through the change-request workflow; a field reordering can be
ABI-compatible yet memory-layout-incompatible, judged by hashing the cbindgen output; and after the
v1.0.0 release, field changes to `#[repr(C)]` types are forbidden. Error type layouts are registered
separately — see [[Error-Codes]].

## 14. Documented discrepancies

Two places where the design documents and the shipped code do not line up, noted rather than smoothed
over. DOC-58 §2.2 types `collision_profile` as a `CollisionProfileId` with `u8` + padding, while the
shipped `gvpe-core::PhysicsProfile` declares a plain `u8`; size and offset (76) are unaffected. And
DOC-58 §2.4 draws `ConstraintRow` at 88 bytes including a `constraint_type` field and 3 trailing
padding bytes, which the shipped `gvpe-solver::ConstraintRow` does not carry, so it is smaller than
the atlas records.

## Source documents

- [docs/01_architecture/08_memory_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/08_memory_design.md) — allocation strategy, `FrameScratch` lifecycle, hot-path buffer shape.
- [docs/04_detailed_design/58_data_layout_atlas.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/58_data_layout_atlas.md) — struct sizes, offsets, alignment, layout tests, change management.
- [docs/01_architecture/05_runtime_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/05_runtime_design.md) — SoA/AoSoA/Chunk/SIMD Block priority, Hot/Warm/Cold classification, `GvpeContext` API shape.
- [docs/02_modules/07_solver_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/07_solver_design.md) and [docs/02_modules/18_joints_ccd_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/18_joints_ccd_design.md) — `ConstraintRow` semantics and the `lower` / `upper` naming; generation-based handle lifetime.
- Shipped source: [`crates/gvpe-memory/src/lib.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-memory/src/lib.rs), [`crates/gvpe-memory/src/arena.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-memory/src/arena.rs), [`crates/gvpe-core/src/profile.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-core/src/profile.rs).
