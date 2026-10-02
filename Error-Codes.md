# Error Codes

**Language:** English | [中文](Error-Codes-zh)

Physis exposes errors through four distinct layers: typed Rust enums inside a crate,
a crate-boundary conversion into shared `gvpe-core` error types, a `u32` code space
for internal crates, and a small `i32` code space at the C ABI. This page is a
transcription of the authoritative catalog plus the rules that govern how a code
crosses the boundary and how every code is regression-tested.

Related pages: [[FFI]], [[Crates]], [[Testing-Strategy]], [[Design-Principles]].

## 1. Error propagation model

From the error model overview in
[`55_error_code_catalog.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/55_error_code_catalog.md) §1.1:

| Layer | Mechanism |
|---|---|
| Inside a crate | `Result<T, E>` with concrete `thiserror`-derived enums |
| Across a crate boundary | Concrete error converted to the shared `gvpe-core` types (`RuntimeError` / `CompileError` / `ShapeError`, etc.) |
| Across the FFI boundary (`gvpe-ffi`) | Error enum to a C `u32` / `i32` code (`GVPE_E_*`) |
| Panic | Treated as a bug in core crates; at the FFI boundary `catch_unwind` converts it to `GVPE_E_PANIC` |

## 2. Code allocation rules

Per §1.2 of the same catalog:

- An error code is a `u32`.
- `0` means success (`GVPE_OK`).
- The **high 16 bits** are the crate identifier, consistent with the topology in `04_architecture.md` §4.1.
- The **low 16 bits** are the error ordinal within that crate.
- Worked example given in the catalog: `GVPE_E_SOLVER_NO_CONVERGE = 0x0007_0001`, where `7` is `gvpe-solver` and `1` is its first error.

## 3. `gvpe-core` (crate id `0x0002`)

| Error type | Code | Trigger | Recovery | FFI name |
|---|---|---|---|---|
| `HandleError::Stale` | `0x0002_0001` | Handle references a freed resource | Re-acquire the handle | `GVPE_E_INVALID_HANDLE` |
| `HandleError::Invalid` | `0x0002_0002` | Handle encoding is illegal | Re-acquire the handle | `GVPE_E_INVALID_HANDLE` |
| `ProfileError::MissingField` | `0x0002_0010` | A required `PhysicsProfile` field is missing | Re-construct | `GVPE_E_INVALID_PROFILE` |
| `ProfileError::InconsistentField` | `0x0002_0011` | Field value breaks an invariant (e.g. mass ≤ 0 **and** static) | Re-construct | `GVPE_E_INVALID_PROFILE` |
| `DescriptorError::Empty` | `0x0002_0020` | `RuntimeDescriptor` contains no body | Add a body | `GVPE_E_EMPTY_DESCRIPTOR` |
| `DescriptorError::ShapeConflict` | `0x0002_0021` | Shape reference conflicts with the profile | Correct it | `GVPE_E_INVALID_DESCRIPTOR` |
| `LodError::NotSupported` | `0x0002_0030` | MVP supports LOD0 only; another LOD was requested | Use LOD0 | `GVPE_E_NOT_SUPPORTED` |

## 4. `gvpe-memory` (crate id `0x0003`)

| Error type | Code | Trigger | Recovery | FFI name |
|---|---|---|---|---|
| `ArenaError::Overflow` | `0x0003_0001` | Arena pre-allocation is exhausted | Enlarge the arena | `GVPE_E_OUT_OF_MEMORY` |
| `PoolError::Exhausted` | `0x0003_0002` | Pool is full | Enlarge the pool | `GVPE_E_OUT_OF_MEMORY` |
| `PoolError::InvalidIndex` | `0x0003_0003` | Index out of range, or double-free | Re-acquire | `GVPE_E_INVALID_INDEX` |
| `SlabError::GenerationMismatch` | `0x0003_0004` | Slab generation mismatch (use-after-free) | Re-acquire | `GVPE_E_INVALID_HANDLE` |

See [[Memory-and-Layout]] for the allocator design these codes guard.

## 5. `gvpe-shape` (crate id `0x0004`)

| Error type | Code | Trigger | Recovery | FFI name |
|---|---|---|---|---|
| `ShapeError::Unsupported` | `0x0004_0001` | Shape type not implemented (e.g. ConvexHull in MVP) | Use a supported shape | `GVPE_E_NOT_SUPPORTED` |
| `ShapeError::Degenerate` | `0x0004_0002` | Shape parameters degenerate (e.g. `half_extent = 0`) | Correct the shape | `GVPE_E_INVALID_SHAPE` |
| `ShapeError::NaN` | `0x0004_0003` | Shape parameters contain NaN | Correct the shape | `GVPE_E_INVALID_SHAPE` |

## 6. `gvpe-collision` (crate id `0x0005`)

| Error type | Code | Trigger | Recovery | FFI name |
|---|---|---|---|---|
| `BroadPhaseError::TooManyPairs` | `0x0005_0001` | Broad-phase output pair count exceeds the threshold | Raise the threshold / reduce body count | `GVPE_E_TOO_MANY` |
| `NarrowPhaseError::Numerical` | `0x0005_0010` | SAT / GJK does not converge numerically | Adjust the tolerance | `GVPE_E_NUMERICAL` |
| `ManifoldError::Empty` | `0x0005_0020` | A contact was expected but the manifold is empty | Adjust skin width | `GVPE_E_NO_CONTACT` |
| `CcdError::MaxIterations` | `0x0005_0030` | Conservative advancement reached the iteration cap | Raise the iteration cap | `GVPE_E_TOO_MANY` |

See [[Collision-and-Solver]] for where these arise in the pipeline.

## 7. `gvpe-dynamics` (crate id `0x0006`)

| Error type | Code | Trigger | Recovery | FFI name |
|---|---|---|---|---|
| `BodyError::InvalidMass` | `0x0006_0001` | mass ≤ 0 and the body is not static | Fix the profile | `GVPE_E_INVALID_PROFILE` |
| `BodyError::InvalidInertia` | `0x0006_0002` | Inertia tensor is degenerate | Fix the profile | `GVPE_E_INVALID_PROFILE` |
| `IntegrateError::NaN` | `0x0006_0010` | NaN produced after integration | Report as a bug | `GVPE_E_INTERNAL` |
| `IntegrateError::Inf` | `0x0006_0011` | Inf produced after integration | Report as a bug | `GVPE_E_INTERNAL` |

## 8. `gvpe-solver` (crate id `0x0007`)

| Error type | Code | Trigger | Recovery | FFI name |
|---|---|---|---|---|
| `ConstraintError::Degenerate` | `0x0007_0001` | Constraint degenerate (mass = 0 plus static) | Correct it | `GVPE_E_INVALID_PROFILE` |
| `SolverError::NoConverge` | `0x0007_0010` | Iteration cap reached without convergence | Raise iteration count / lower `dt` | `GVPE_E_NOT_CONVERGE` |
| `SolverError::Numerical` | `0x0007_0011` | Numerical anomaly during the solve | Report as a bug | `GVPE_E_NUMERICAL` |
| `SleepError::InconsistentState` | `0x0007_0020` | Sleep state machine is inconsistent | Report as a bug | `GVPE_E_INTERNAL` |

## 9. `gvpe-island` (crate id `0x0008`, reserved)

| Error type | Code | Trigger | Recovery | FFI name |
|---|---|---|---|---|
| `IslandError::Overflow` | `0x0008_0001` | Island count or island size exceeds the threshold | Adjust the threshold | `GVPE_E_TOO_MANY` |

## 10. `gvpe-scheduler` (crate id `0x0009`)

| Error type | Code | Trigger | Recovery | FFI name |
|---|---|---|---|---|
| `JobError::Invalid` | `0x0009_0001` | Job handle is invalid | Re-submit | `GVPE_E_INVALID_HANDLE` |
| `SchedulerError::Shutdown` | `0x0009_0010` | Scheduler has already been shut down | Re-initialise | `GVPE_E_SHUTDOWN` |

See [[Parallelism]] for the scheduler design.

## 11. `gvpe-ffi` (crate id `0x000B`) — the shipped `i32` space

This is the only code space aligned with the implementation: the catalog anchors it
to `crates/gvpe-ffi/src/lib.rs:76-127` (the `FfiError` enum and its `code()` method).
Only an `i32` crosses the C ABI, derived by `FfiError::code()`; non-zero means error.
The code space is **1~7**, with `0` reserved for success.

| Error type | Code (`i32`) | Trigger | Recovery | FFI name |
|---|---|---|---|---|
| `FfiError::NullHandle` | **1** | Handle is a null `*mut GvpeRuntime`, or already freed | Integrator re-calls `gvpe_ffi_runtime_create` | `GVPE_E_NULL` |
| `FfiError::DanglingHandle` | **2** | Handle points at a destroyed `RuntimeInner`. In the v0.9 skeleton this is injected via `mock_mark_destroyed`; from v0.10 it becomes a real `Slab` generation check | Recreate the handle | `GVPE_E_DANGLING_HANDLE` |
| `FfiError::EmptyRuntime` | **3** | Runtime holds no body. Allowed by default in v0.9; the mock `strict_empty_once` hook can force strict mode | Add a body, or accept the empty scene | `GVPE_E_EMPTY_RUNTIME` |
| `FfiError::BodyOutOfBounds { idx, count }` | **4** | Body index out of range (`idx >= count`) | Check `body_count` before calling | `GVPE_E_BODY_OUT_OF_BOUNDS` |
| `FfiError::Core(CoreError)` | **5** | Pass-through of a `gvpe-core` error (e.g. `CoreError::DescriptorEmpty`, `BodyIndexOutOfBounds`) | Handle the specific `CoreError` | `GVPE_E_CORE` |
| `FfiError::Panic` | **6** | `catch_unwind` caught a boundary panic (mock hook injection or a real bug) | Report a bug; integrators are advised to abort the process | `GVPE_E_PANIC` |
| `FfiError::Unknown` | **7** | Fallback: `dt` validation failure, NaN `dt`, negative `dt`, `usize` → `u32` conversion failure, insufficient buffer length | Fix the arguments | `GVPE_E_UNKNOWN` |

Two rules the catalog states explicitly:

- The ordinal is decided by the `match` in `FfiError::code()`. **A new variant must update `code()` in the same change**, otherwise the C side receives an `i32` outside the 1~7 range.
- `DanglingHandle` is temporary. The v0.9 skeleton has no real generation check; it simulates one with the `#[cfg(feature = "mock")]` field `RuntimeInner.mock_mark_destroyed`. From v0.10, once `Slab<BodyState>` is integrated, that mock field is retired.

## 12. General codes

| Code | Meaning |
|---|---|
| `0x0000_0000` (`GVPE_OK`) | Success |
| `0x0001_0001` (`GVPE_E_INVALID_ARG`) | Generic illegal argument |
| `0x0001_0002` (`GVPE_E_OUT_OF_MEMORY`) | Generic out of memory |
| `0x0001_0003` (`GVPE_E_INTERNAL`) | Generic internal error (treated as a bug) |
| `0x0001_0004` (`GVPE_E_NOT_SUPPORTED`) | Generic unsupported |
| `0x0001_0005` (`GVPE_E_PANIC`) | Panic crossing the FFI boundary |
| `0x0001_0006` (`GVPE_E_NULL`) | NULL pointer |

## 13. Reserved crate tables

Three of the crate tables in the catalog are explicitly marked as **reserved**, because
the corresponding crate is commented out of the workspace `[members]` list
(`Cargo.toml:13-15`) and the functionality is provided by the inlined
`gvpe-ffi::RuntimeInner` + `GvpeRuntime` instead. They are transcribed here for
completeness and become active if the crates are re-activated.

| Crate | Codes | Status |
|---|---|---|
| `gvpe-runtime` (`0x000A`) | `0x000A_0001` `NotInit` → `GVPE_E_NOT_INIT`; `0x000A_0002` `AlreadyInit` → `GVPE_E_ALREADY_INIT`; `0x000A_0010` `StepFailed` → `GVPE_E_STEP_FAILED`; `0x000A_0020` `AbiMismatch` → `GVPE_E_ABI_MISMATCH` | Commented out of `[members]`; reserved table |
| `gvpe-compiler` (`0x000D`) | `0x000D_0001` `UnsupportedModel` → `GVPE_E_NOT_SUPPORTED`; `0x000D_0002` `InvalidGraph` → `GVPE_E_INVALID_GRAPH`; `0x000D_0003` `Validation` → `GVPE_E_VALIDATION` | Commented out; reserved table |
| `gvpe-vector` (`0x000E`) | `0x000E_0001` `Empty` → `GVPE_E_EMPTY`; `0x000E_0002` `DimensionMismatch` → `GVPE_E_INVALID_QUERY`; `0x000E_0003` `TypeMismatch` → `GVPE_E_TYPE_MISMATCH` | Commented out; reserved table |

Note: the catalog prints the `gvpe-runtime` table **twice** — once as §2.9 and again as
§2.12 with the reserved-status note. The four codes and their FFI names are identical in
both, so this page lists them once.

## 14. How a code crosses the C ABI

From [`10_ffi_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/10_ffi_design.md):

- **C ABI first.** Every host binding (Unity C#/P-Invoke, Unreal C++, a proprietary C++ engine) goes through the single `gvpe-ffi` surface. There is no per-engine FFI layer, and bypassing `gvpe-ffi` to link a crate directly is prohibited — the one documented exception is Godot GDExtension, which may link `gvpe-core` directly and therefore does not touch the C boundary at all.
- **POD only.** Only opaque handles and POD structs cross the boundary. Rust generics, trait objects, enums with payloads, `Result`, `String`, and `Vec` must never escape.
- **Return-code shape.** The catalog §3.1 protocol returns a `uint32_t` where `0` is OK and non-zero is an error code. Note that the FFI design doc's own surface sketch declares `void gvpe_step(...)`; the catalog's `u32` form is the one that carries codes.
- **Rich error detail (optional).** A `gvpe_error_t` struct carries `code`, `line`, `file`, and a `message` static string, retrievable through `gvpe_get_last_error`. The integrator must **not** free the string; in a multithreaded scenario each thread has its own last-error buffer.
- **Panic boundary.** Every `extern "C"` function must be wrapped in `catch_unwind`, otherwise a panic unwinding across the boundary is undefined behaviour.
- **ABI version check.** `gvpe_abi_version()` must be checked at the start of every host binding.
- **Batch, not per-body.** All bulk state exchange uses batch entry points; per-body calls in a host loop are an anti-pattern that defeats the low-overhead ABI.

## 15. Error-handling discipline inside crates

From the catalog §4:

- Use `Result<T, E>` with `?` and `#[derive(thiserror::Error)]`.
- Do **not** use `anyhow` in core crates (aligned with `26_tech_selection.md` §18.8).
- Do **not** use `unwrap` / `expect` in core crates unless there is a sufficient reason and a `// SAFETY:` comment.
- Error messages must be locatable (include field name, index, or value).
- Every `GVPE_E_*` code must be documented in the generated header file.

## 16. How every code is regression-tested

`gvpe-mock` is the error-code matrix harness. It is an independent workspace member
crate that shares the workspace with the production crates, and it exists to verify that
the `i32` returned by `FfiError::code()` matches the C-side semantics, so an integrator
that dispatches on the code never receives an unexpected value.

From [`MOCK_TEST_DESIGN.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/MOCK_TEST_DESIGN.md) §2.2:

| Variant | Code | Trigger path | Covering cases |
|---|---|---|---|
| (success) | 0 | create returns non-null / step with a normal `dt` | case_01, case_02, case_13 |
| `NullHandle` | 1 | `step(null)` / `get_transform(null)` / null out pointer | case_02, case_04, case_07, case_13 |
| `DanglingHandle` | 2 | injected via `gvpe_ffi_mock_mark_destroyed` | case_09, case_13 |
| `EmptyRuntime` | 3 | injected via `gvpe_ffi_mock_strict_empty_once` | case_10, case_13 |
| `BodyOutOfBounds` | 4 | `idx >= body_count` / `idx = u32::MAX` | case_04, case_07, case_08, case_13 |
| `Core` | 5 | injected via `gvpe_ffi_mock_inject_core_error` | case_11, case_13 |
| `Panic` | 6 | injected via `gvpe_ffi_mock_panic_on_next` → `catch_unwind` | case_12, case_13 |
| `Unknown` | 7 | NaN `dt` / negative `dt` | case_02, case_07, case_13 |

All seven error codes are covered, and the full `0~7` matrix is replayed in `case_13` as
a single regression case: if a change to an FFI entry point alters any of the seven
trigger paths, `case_13` fails immediately.

### 16.1 Why four codes need injection hooks

`MOCK_TEST_DESIGN.md` §6.1 shows that four of the seven variants are **structurally
unreachable** in the v0.9 skeleton without hooks:

| Code | Why unreachable in v0.9 |
|---|---|
| `DanglingHandle(2)` | `RuntimeInner` has no `generation` field; after destroy the handle is released by `Box::from_raw` immediately, so a second use is UB rather than an error code |
| `EmptyRuntime(3)` | `step` / `body_count` / `body_get_transform` all do not distinguish an empty runtime; "empty scene" is legal production semantics |
| `Core(5)` | `FfiError::Core(gvpe_core::CoreError)` is constructed only on a v0.9 dead-code path (`#[from] CoreError`); no FFI entry actually passes one through |
| `Panic(6)` | The `catch_unwind` defence is in place, but no v0.9 code path calls `panic!()`, so there is no trigger |

The four hooks close that gap, each firing once and then being consumed:

| Hook (`extern "C"`) | Code | Case |
|---|---|---|
| `gvpe_ffi_mock_mark_destroyed(handle)` | `DanglingHandle(2)` | case_09 |
| `gvpe_ffi_mock_strict_empty_once(handle)` | `EmptyRuntime(3)`, `step` entry only | case_10 |
| `gvpe_ffi_mock_inject_core_error(handle, _code)` | `Core(5)`; the `i32` is a placeholder only | case_11 |
| `gvpe_ffi_mock_panic_on_next(handle)` | `Panic(6)`; the `panic!()` must occur **inside** the `catch_unwind` closure | case_12 |

### 16.2 Mock feature gating and call order

- The hooks live behind `#[cfg(feature = "mock")]` in four `RuntimeInner` fields: `mock_mark_destroyed`, `mock_inject_core_error`, `mock_panic_on_next`, `mock_strict_empty_once`. They are enabled only under `cargo test --features gvpe-ffi/mock`, or when `gvpe-mock` / `gvpe-it` run. In a production build the fields, the hook functions, and `check_mock_flags` are not compiled at all.
- The internal helper `check_mock_flags(inner: &mut RuntimeInner) -> Option<FfiError>` is called by three FFI entry points — `step`, `body_count`, `body_get_transform` — **after** the `NullHandle` check and **before** business checks such as `DescriptorEmpty`.
- `EmptyRuntime` strict mode applies only to the `step` entry; `body_count` and `body_get_transform` not distinguishing an empty runtime is intentional in v0.9 and is kept in production.

Run the matrix with `cargo test -p gvpe-mock`, or through
`pwsh ./crates/gvpe-mock/scripts/run_mock_tests.ps1`, which runs
`--test ffi_surface` (case_01~08) and `--test error_code_matrix` (case_09~13) with
`--test-threads=1` and returns a non-zero exit code on any failure. See
[[Build-and-Testing]] and [[Testing-Strategy]].

## Source documents

- [`docs/04_detailed_design/55_error_code_catalog.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/55_error_code_catalog.md) — authoritative error code catalog (GVPE-DOC-55, v0.2, 2026-09-19)
- [`docs/02_modules/10_ffi_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/10_ffi_design.md) — C ABI design, binding rules, POD data model (GVPE-DOC-10, v0.2)
- [`docs/MOCK_TEST_DESIGN.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/MOCK_TEST_DESIGN.md) — error code matrix harness, mock hooks, `gvpe-mock` cases (v0.2, 2026-08-31)
