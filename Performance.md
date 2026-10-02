# Performance

**Language:** English | [中文](Performance-zh)

This page collects Physis's performance budget, the measurement methodology, the
optimization techniques on record, and the `unsafe` audit target with its miri
requirements.

Read the numbers below as **targets and design budgets, not as measured results**.
None of the three primary source documents publishes a benchmark result, a criterion
output, or a per-stage timing; the budget document explicitly refuses to assign
numbers to stages until a benchmark suite exists to measure them. See
[[Testing-Strategy]], [[Collision-and-Solver]], and [[Parallelism]].

## 1. Target frequency per space

From [`14_performance_budget.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/03_cross_cutting/14_performance_budget.md)
(GVPE-DOC-14, v0.2, status Draft) §6.1:

| Space | Target frequency | Basis |
|---|---|---|
| Simulation space | 60–240 Hz | `00_vision.md` §0.3 |
| Vector space | 1–30 Hz, or event-triggered | Must never enter the hot path (GVPE-VEC-001) |
| Graph space | Offline / tool cadence | Must never enter the per-frame path (GVPE-GPH-003) |

The last two rows are architectural constraints, not tuning targets: the vector and
graph layers are deliberately kept off the per-frame path, which is what lets the
runtime stay a self-contained engine.

## 2. MVP scenario baseline (GVPE-PERF-001)

The budget document states the baseline qualitatively: on a single mid-range CPU core,
and **before multithreading is credited with any improvement**, hold several hundred
dynamic rigid bodies (spheres / boxes / planes) at 60 Hz. It calls this number
deliberately conservative and easily falsifiable — the intent is a number that can be
punched through early rather than declaring victory in advance. No measured
confirmation of this baseline appears in the sources.

## 3. Per-stage budget: what is and is not assigned

The budget document §6.3 lays out the frame budget skeleton and leaves every stage
unassigned:

```
step(dt) budget @ 60Hz = 16.6ms
  Apply Forces          : measure
  Broad Phase           : measure
  Narrow Phase[]        : measure
  Contact Generation    : measure
  Island Build          : measure
  Constraint Solve[]    : measure (dominant cost, expect largest share)
  Integrate[]           : measure
  CCD                   : measure (MVP: near-zero, feature not implemented)
```

Its stated position: no stage gets a concrete target number until a benchmark suite
capable of measuring it exists. Filling in invented budget numbers before the suite is
in place is exactly the "precision without grounding" this document set avoids
elsewhere.

Separately, [`61_performance_engineering.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/61_performance_engineering.md)
(GVPE-DOC-61, v0.1, status Draft) §1.2 proposes a **design** budget split for 1000
bodies:

| Stage | 1000-body budget | Note |
|---|---|---|
| Broad phase | 1 ms | SAP |
| Narrow phase | 1 ms | SAT |
| Constraint build | 0.5 ms | |
| Solve | 8 ms | SI, 10 iterations |
| Integrate | 0.5 ms | |
| Island + sleep | 0.5 ms | |
| Overhead | 0.5 ms | Scheduling, locks |
| **Total per step** | **12 ms** | < 16 ms (60 Hz) |

Treat this as a proposed allocation from a detailed-design draft, not a measurement,
and note that it sits in tension with §6.3 of the budget document, which declines to
assign per-stage numbers at all. `Constraint Solve` is expected to be the dominant
share in both documents.

## 4. MVP target frame rates (design targets)

From §1.1 of the performance engineering document:

| Scenario | Target (mid-range PC) | Target (high-end PC) | Note |
|---|---|---|---|
| 100 bodies | 60 Hz | 240 Hz | Smallest scenario |
| 500 bodies | 60 Hz | 120 Hz | Medium scenario |
| 1000 bodies | 30 Hz | 60 Hz | Large scenario |

The system test spec template restates the same shape as system-level performance
scenarios: 100 body step < 4 ms, 500 body step < 8 ms, 1000-body broad phase < 1 ms,
1000-body full step < 16 ms at 60 Hz, peak RSS < 200 MB for 1000 bodies. Those rows
are also unexecuted — the system test spec is a template written after MVP start.

## 5. Measurement approach

Criterion with `cargo bench` is the micro-benchmark tool named by both the unit test
tooling list and the system spec. Baseline management is criterion's own:

```bash
cargo bench --bench <name> -- --save-baseline v0.1.0   # first run: save
cargo bench --bench <name> -- --baseline v0.1.0        # later: compare
```

Criterion reports the change as green / yellow / red. The document is explicit that a
bench number is **not** the integrator's real performance (the environments differ too
much), and that integrator-side performance is established by the UAT spec
measurements instead: bench numbers are for regression detection, not SLA commitments.

| Profiling tool | Purpose | Platform |
|---|---|---|
| `cargo flamegraph` | Flame graph (on `perf`) | Linux |
| `perf` | Hardware performance counters | Linux |
| Instruments (Xcode) | Time analysis | macOS |
| Windows Performance Analyzer | ETW tracing | Windows |
| `cargo-asm` | Inspect generated assembly | Cross-platform |
| `cargo-bloat` | Binary size | Cross-platform |
| `cachegrind` / `callgrind` | Cache simulation | Linux (Valgrind) |
| `heaptrack` | Heap allocation tracking | Linux |

The prescribed profiling loop: find the hotspot with criterion plus flamegraph;
establish root cause (cache miss, branch misprediction, allocation, lock contention?);
optimize by data layout (SoA), SIMD, or algorithm; verify with before/after benches and
criterion's significance test; record the optimization and the numbers in the commit
message.

## 6. Optimization techniques on record

| Area | Techniques | Stated risk |
|---|---|---|
| Algorithm | SAP with insertion sort exploiting the previous frame's order; contact point cap (typically ≤ 4); solver warm-start; island splitting; sleep skipping | Degrades on unordered input; misses extreme cases; accumulates error; cross-island sync cost; wake-up latency |
| Data layout | SoA instead of AoS for hot data; `#[repr(C, align(N))]` alignment; compact fields without padding; `SmallVec` to avoid heap allocation | — |
| SIMD | Vendor intrinsics first (x86_64 SSE / AVX2 / AVX-512, aarch64 NEON); `core::simd` under evaluation; scalar fallback mandatory; SIMD paths must have unit tests comparing against scalar output | — |
| Memory | Zero-allocation hot path; arena / pool / slab pre-allocation; `bytemuck::Pod` for safe conversion; no `Box` / `Rc` / `Arc` on the hot path | — |
| Parallelism | Island parallelism; work-stealing load balance; minimal lock granularity; avoid false sharing via `#[repr(align(64))]` on key fields | — |
| Build | `opt-level = 3`, `lto = "thin"`, `codegen-units = 1`, `panic = "abort"` (FFI boundary, `gvpe-ffi` only), `strip = true`; `[profile.bench]` inherits release with `debug = true` | Slower build time |

## 7. Performance anti-patterns

| Mistake | Impact | Fix |
|---|---|---|
| `String` / `Vec` allocation | GC-like pause | Pre-allocate / reuse |
| `HashMap` / `BTreeMap` lookup | Slow (large constant) | Array + linear / indexed access |
| `format!` | Heap allocation | Avoid formatting |
| `println!` / `eprintln!` | Lock + IO | Use `tracing` |
| `Box<dyn Trait>` | Virtual call + allocation | Enum dispatch / generics |
| `Arc<Mutex<T>>` | Lock contention | Local variable / atomic |
| `Vec::push` in a loop | Repeated allocation | `Vec::with_capacity` |
| `.clone()` | Large memory copy | Borrow / `Cow` |
| Floating-point division | 5–10x slower than multiplication | Pre-compute the reciprocal |

Micro-optimizations listed alongside these: integer division to shift / modulo,
floating-point square root to reciprocal square root where precision allows,
branch-predictor-friendly hints, loop unrolling, and SIMD-ising hotspots.

## 8. Performance regression policy

The budget document §6.4 (GVPE-PERF-002) makes performance regression a **bug**: any
commit introducing unbounded allocation on the hot path, lock contention in hot path
structures, or a measurable regression against the historical baseline is logged and
tracked through the same flow as a correctness bug, and may not be accepted in the name
of readability or architectural convenience. The regression threshold itself is
recorded as still to be determined. The performance engineering document §6.2 proposes:

| Gate | Policy |
|---|---|
| PR | A single bench changing < 10% does not block; > 10% requires review explanation |
| `main` | < 5% does not block; 5–10% warns; > 10% blocks unless specially approved in review |
| Release | All benches under 5% change, except known optimizations |

Handling: CI alerts and blocks; reproduce locally with `cargo bench`; bisect to the
root cause; fix or roll back; re-test. Budgets may be adjusted per release through the
change request form, and major adjustments require architect plus project lead
sign-off.

## 9. The `unsafe` audit target

[`62_unsafe_inventory.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/62_unsafe_inventory.md)
(GVPE-DOC-62, v0.1, status Draft) is the authoritative registry of every `unsafe`
block: location, invariants, miri verification, and review requirement. The standing
rules are to minimize `unsafe`, concentrate it in `gvpe-memory` / `gvpe-ffi`, give every
block a `// SAFETY:` comment plus miri verification, and avoid `transmute`,
`mem::uninitialized`, raw pointer lifetimes, and borrow bypasses.

| Category | Count (MVP target) |
|---|---|
| Total `unsafe` blocks | < 30 |
| `gvpe-memory` (arena / pool / slab raw-pointer access) | 3-5 |
| `gvpe-ffi` (raw pointer deref, `catch_unwind`, `bytemuck::Pod`) | 5-10 |
| `gvpe-scheduler` (lock-free work-stealing) | 3-5 |
| `gvpe-vector` (SIMD intrinsics) | 5-10 |
| `gvpe-runtime` (`MaybeUninit` scratch buffers) | 1-3 |
| Other | 1-3 |

The < 30 target should be stable before MVP starts; exceeding it requires architect
review. This registry covers crates that are currently reserved in the workspace
(`gvpe-runtime`, `gvpe-vector`), so it describes the intended end state rather than the
current member set. `BUILD_VERIFICATION.md` restates the < 30 target and adds that
every new `unsafe` block must be registered.

### 9.1 miri verification matrix

| Crate | miri test | CI mandatory |
|---|---|---|
| `gvpe-memory` | Yes | Yes |
| `gvpe-ffi` | Yes | Yes |
| `gvpe-scheduler` | Yes | Yes |
| `gvpe-vector` (SIMD) | Yes | Yes |
| `gvpe-runtime` | Yes | Yes |
| Other | As needed | |

CI steps: `cargo +nightly miri test` for each of `-p gvpe-memory`, `-p gvpe-ffi`,
`-p gvpe-scheduler`, `-p gvpe-vector --features simd`, and `-p gvpe-runtime`. One
documented exception: miri verification is marked **not applicable** to the
`catch_unwind` boundary itself, because miri's compatibility with `catch_unwind` is
limited. That entry instead carries a risk note — stack unwinding across an
`extern "C"` boundary is itself UB — with the mitigation of wrapping every
`extern "C"` function in `catch_unwind` **and** setting `panic = "abort"` for the FFI
profile as a backstop. The unit test spec template separately requires 100% miri
coverage of `unsafe` blocks, enforced by CI.

### 9.2 Review requirement matrix

| Category | Mandatory reviewers | Mandatory roles |
|---|---|---|
| `gvpe-memory` `unsafe` | 2 | Crate maintainer + architect |
| `gvpe-ffi` `unsafe` | 2 | Architect + FFI maintainer |
| `gvpe-scheduler` `unsafe` | 3 | Architect + concurrency expert + scheduler maintainer |
| SIMD intrinsics | 2 | Architect + performance lead |
| `MaybeUninit` usage | 1 | Crate maintainer |
| `bytemuck::Pod` derive | 1 | Crate maintainer |

Change management: adding an `unsafe` block requires updating the inventory, a change
request form when ABI or performance is affected, and dual review plus miri
verification. Removing one requires a replacement safe implementation plus a
performance comparison. Several entries carry a future-refactor plan, e.g. evaluating
`crossbeam-deque` for work-stealing (subject to license review), `core::simd` for
vendor intrinsics, and `NonNull<Runtime>` wrapping for FFI handles.

## 10. How the documents relate

| Document | Role |
|---|---|
| `14_performance_budget` | **Targets** — performance numbers and scenarios |
| `15_testing_strategy` | **Test method** — criterion and system tests |
| `17_detailed_design` | **Implementation** — algorithms and data structures |
| `26_tech_selection` | **Tooling** — criterion / proptest / miri selection |
| `61_performance_engineering` | **Methodology** — how to measure and optimize |
| `62_unsafe_inventory` | **Audit** — `unsafe` registration and miri gates |

## Source documents

- [`docs/03_cross_cutting/14_performance_budget.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/03_cross_cutting/14_performance_budget.md) — performance budget, space frequencies, regression policy (GVPE-DOC-14, v0.2)
- [`docs/04_detailed_design/61_performance_engineering.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/61_performance_engineering.md) — measurement methodology, optimization techniques, regression thresholds (GVPE-DOC-61, v0.1)
- [`docs/04_detailed_design/62_unsafe_inventory.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/62_unsafe_inventory.md) — `unsafe` registry, miri matrix, review requirements (GVPE-DOC-62, v0.1)
- [`docs/06_process/32_system_test_spec_template.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/06_process/32_system_test_spec_template.md) — system-level performance scenario targets
- [`docs/06_process/29_unit_test_spec_template.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/06_process/29_unit_test_spec_template.md) — coverage targets and miri enforcement
- [`BUILD_VERIFICATION.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/BUILD_VERIFICATION.md) — miri commands, `unsafe` block count target
