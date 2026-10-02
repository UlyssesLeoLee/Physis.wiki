# Testing Strategy

**Language:** English | [中文](Testing-Strategy-zh)

Physis uses a layered test strategy: per-crate unit tests, a dedicated C ABI surface
harness, a cross-crate integration project, and a set of layered specification
templates that define what each test layer must guarantee before and during
implementation. This page covers the layers, what each one actually verifies today,
the determinism rules, and how to run them.

Related pages: [[Build-and-Testing]], [[Crates]], [[Error-Codes]], [[Performance]], [[Design-Principles]].

## 1. Test layers

From [`15_testing_strategy.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/03_cross_cutting/15_testing_strategy.md)
(GVPE-DOC-15, v0.2, status Draft) §6.1:

| Layer | Coverage | Example |
|---|---|---|
| Unit | Pure functions, mathematics, single-step solve | Solving a `ConstraintRow` in a known two-body scenario |
| Determinism | Fast Mode repeatability (same build, same machine, same seed) | AC-01 |
| Regression / benchmark | Performance budget | criterion suite (see [[Performance]]) |
| Ontology review | Schema self-consistency | `02_physics_ontology.md` §Review |
| Integration | Multi-crate scenario simulation | An N-body scene reaching the expected resting state |
| Dependency isolation | AC-02 compile-time boundary | `cargo tree` checks |

Fuzzing, property-based testing, and CI pipeline configuration are explicitly listed as
**non-goals** of that document (§12 / §13.7) — they are deferred until `gvpe-core`
becomes real code, and the document deliberately does not pre-specify them.

## 2. Acceptance criteria and the test that enforces each

| Criterion | Meaning | Enforced by |
|---|---|---|
| AC-01 | Fast Mode determinism: same build, same machine, same seed, `SimulationState` identical bit for bit at every step | Determinism test; Graph / Vector features compiled out per GVPE-FR-001 |
| AC-02 | Simulation-space crates do not depend on `gvpe-graph` / `gvpe-vector` / `gvpe-compiler` | Dependency isolation test via `cargo tree` |
| AC-03 | `compile(populate_graph(...)) == hand_constructed_profile` | Compiler round-trip test |
| ONT-ISS-001 | Ontology self-consistency gap: missing checks for (b) rejecting per-frame `State` writes to `gvpe-graph` and (c) round-tripping the unfilled MVP ontology branches | Ontology review as a repeatable schema-validator run |
| GVPE-FR-001 | Graph / Vector features are compiled out in Fast Mode | Feature-gate build verification |
| GVPE-PROHIBIT-06 | No unbounded allocation, lock contention, or measurable regression on the hot path | The benchmark suite guards it |

The dependency isolation rule carries a design discipline worth stating explicitly: the
crate list must be **enumerated dynamically from `cargo metadata`**, never hard-coded.
The document records that a predecessor project silently missed new crates because of a
hard-coded enumeration, and rewrites that lesson as a standing test-design rule.

## 3. Implemented versus template-only

This matters for reading the rest of the page honestly.

| Item | Status | Evidence |
|---|---|---|
| Per-crate unit tests across the 12 active crates | Implemented | `README.md` per-crate test table |
| `gvpe-mock` — C ABI surface and error code matrix | Implemented, 13 integration cases (`case_01`~`case_13`) | `MOCK_TEST_DESIGN.md` §4 |
| `gvpe-it` — cross-crate integration | Implemented, 9 integration cases (`case_it_01`~`case_it_09`) | `IT_TEST_DESIGN.md` §4 |
| Unit / integration / system test **spec** documents | **Templates only.** `ut_spec_<crate>.md`, `it_spec_<scope>.md`, and the system spec are unfilled templates with `<placeholder>` metadata fields | `29_` / `30_` / `32_` spec templates |
| System test execution | Not started. The system spec is to be written by the Release Manager after MVP start | `32_system_test_spec_template.md` header |
| Coverage targets | Targets only; no measured coverage figures appear in the sources | `29_unit_test_spec_template.md` §8 |
| AC-01 / AC-02 / AC-03 tests, ontology review | Designed in the strategy document; the sources do not record them as passing runs | `15_testing_strategy.md` §13 |

## 4. Unit tests in the workspace

Per-crate test counts as recorded in `README.md`:

| Crate | Tests | Focus |
|---|---|---|
| `gvpe-math` | 60 | Self-developed vector / quaternion / matrix / geometry |
| `gvpe-core` | 62 | Handles, `PhysicsProfile`, `RuntimeDescriptor` |
| `gvpe-memory` | 26 | Arena / Pool / Slab |
| `gvpe-shape` | 12 | Shape descriptions |
| `gvpe-collision` | 26 | Broad + narrow phase |
| `gvpe-dynamics` | 19 | Rigid body dynamics |
| `gvpe-solver` | 34 | Sequential Impulse + warm-start + sleep |
| `gvpe-scheduler` | 16 | Job DAG + 4-stage scheduling |
| `gvpe-ffi` | 25 | ABI-embedded unit tests |
| `gvpe-graph` | 13 | Reserved interface |
| `gvpe-mock` | 25 | FFI mock + error code matrix |
| `gvpe-it` | 21 | Cross-crate integration |

`README.md` and `BUILD_VERIFICATION.md` both state a workspace total of **357** unit and
integration tests run by `cargo test --workspace`. Note that the per-crate figures above
sum to 339, so the documented per-crate breakdown and the documented total do not
reconcile; the 18-test difference is not explained by any source document.

## 5. `gvpe-mock` — C ABI surface harness

`gvpe-mock` is an independent workspace member crate that shares the workspace with
production crates. It exists to validate the five `extern "C"` entry points as a
**precondition** for C-side integration (Unity DllImport / Unreal / Godot GDExtension),
and to keep the error code matrix honest. See [[Error-Codes]] for the full matrix.

| Entry point | Cases |
|---|---|
| `gvpe_ffi_runtime_create` | case_01, case_08 |
| `gvpe_ffi_runtime_destroy` | case_01 (including null no-op) |
| `gvpe_ffi_step` | case_02, case_05, case_06, case_08 |
| `gvpe_ffi_body_count` | case_03, case_05 |
| `gvpe_ffi_body_get_transform` | case_04, case_06, case_07, case_08 |

`MOCK_TEST_DESIGN.md` explicitly does **not** cover: native C artifacts (`*.a` / `*.dll` /
`*.so`) ABI compatibility (that belongs to the binding crates), real physics advancement
(v0.9 has no `gvpe-dynamics` wired in), performance benchmarks (criterion's job), or
sanitizers (ASan / MSan / TSan, done at the CI layer).

## 6. `gvpe-it` — cross-crate integration

`gvpe-it` covers the internal view that `gvpe-mock` does not: data flow, type
conversion, and numeric invariants across crates. It spans `gvpe-math`
(`Vec3`/`Quat`/`Transform`) → `gvpe-core` (`BodySpec` / `RuntimeDescriptor`) →
`gvpe-ffi` (C ABI exit), and asserts that no information is lost in the conversion.

| Case | Verifies |
|---|---|
| case_it_01 | `math` → `core` data flow: `Vec3` translation and `Quat::from_euler_ypr` round-trip (ε = 1e-6) |
| case_it_02 | `core` → `ffi`: read-back transform matches the single-body golden values |
| case_it_03 | FFI error code pass-through: `step` → 0, `body_count` → 1, `get_transform(99)` → 4, `step(NaN)` → 7 |
| case_it_04 | 50-body random fixture: all steps succeed, all transforms finite |
| case_it_05 | Byte layout: `size_of::<GvpeTransform>()` = 28, `align_of` = 4, rotation field offset = 12, `rotation[4]` byte order is `(x, y, z, w)` |
| case_it_06 | End-to-end round-trip: 5 bodies, 10 steps, transforms finite, `body_count` conserved |
| case_it_07 | Golden values self-consistency (the 5-tuple inside `SingleBodyGoldenValues`) |
| case_it_08 | Random fixture determinism across calls (ChaCha8 seed) |
| case_it_09 | `body_count` conservation: 10 bodies, 1000 steps, count still 10 |

`gvpe-it` deliberately does **not** duplicate the full error code matrix (`gvpe-mock`
owns that), does not test C-side native calls (binding crates own that), and does not
test concurrency or thread safety — the v0.9 skeleton has no locks, so that is deferred.

## 7. Determinism requirements

Determinism is a first-class requirement (AC-01), not an accident. The `gvpe-mock`
fixture design makes the rules concrete:

| Fixture | Design | Reproducibility |
|---|---|---|
| `DeterministicFixture` | Fully non-random fixed data: 5 bodies in a row (1 m spacing on X) plus 1 body on Y with radius 0.25 and a 45° YPR rotation. `body_count()` = 5 (const), `typical_dt()` = 1/60, `step_loops()` = 1024 | `const`-constructible; byte-for-byte identical across OS, rustc, and `rand` versions |
| `StatisticalFixture` | Fixed seed `0xDEAD_BEEF_CAFE_F00D`, RNG `rand_chacha::ChaCha8Rng`, body count default 100, position range ±100 m, radius 0.1~1.0 m, `dt` range 1/240~1/30 s | Seeded, platform-independent |

The statistical fixture **asserts invariants, never concrete values**:

- every body translation and rotation stays finite (no NaN/Inf leakage);
- all 256 steps return 0;
- `body_count` is unchanged after the step loop.

The design doc gives the reason: Physis is a deterministic engine, but the v0.9
skeleton's `gvpe_ffi_step` is not yet wired to `gvpe-dynamics`. Once it is, concrete
values will follow the physics implementation, so the statistical fixture validates
skeleton invariants only and avoids rewriting test expectations later.

At the strategy level, AC-01 additionally requires the Graph / Vector features to be
compiled out of the build (GVPE-FR-001), so the determinism claim is about pure
simulation.

## 8. Layered specification templates

Three templates define what each test layer must document. They are templates, not
filled specs, but they are prescriptive about structure.

### 8.1 Unit test spec (`ut_spec_<crate>.md`)

Each crate must fill an instance of this template before MVP start. Sections:
environment (toolchain, target triple, feature combination, tools); public API test
matrix — **every** `pub` item needs at least one happy path, one error path, and one
edge case; error paths — every `Result<T, E>` function must list all `Err` variants
and their trigger inputs; boundary / numerical-stability cases; performance benchmarks
(criterion); `unsafe` block tests (each `unsafe` must have a miri verification);
feature-gate verification; coverage targets; and a CI checklist.

### 8.2 Integration test spec (`it_spec_<scope>.md`)

Sections: integration scope (which crates, what role, how integrated); interface
contract tests — cross-crate public API contracts belong here rather than in unit
tests; dependency direction verification (`cargo tree` for AC-02, with CI blocking any
newly added illegal edge); ABI compatibility tests (any `#[repr(C)]` change must be
detected automatically, e.g. via a bindgen layout hash; `test_abi_size_of_xxx` locks
layout with `size_of`); cross-crate performance and memory; C ABI integration tests
(workflow step 71); and failure injection / robustness.

### 8.3 System test spec

Written by the Release Manager after MVP start, covering workflow steps 76-89:
functional tests, scenario tests drawn from the typical game scenarios, performance
tests, load tests, stress tests, security / license tests, and fault tests, with a
pass-criteria summary that must be fully green.

## 9. Coverage and quality targets

Targets stated in the unit test spec template §8 — these are **targets, not measured
results**:

| Metric | Target | Measured with |
|---|---|---|
| Line coverage | ≥ 80% | `cargo llvm-cov` |
| Branch coverage | ≥ 70% | `cargo llvm-cov` |
| Public API coverage | 100% | Manual + automated |
| `unsafe` block miri coverage | 100% | Enforced by CI |

CI integration proposed by the same template: PR runs
`cargo test --all-features` + `cargo test --no-default-features` + `cargo clippy -- -D warnings`;
`main` additionally runs `cargo +nightly miri test` and `cargo bench` per branch policy.

## 10. Running each layer

```bash
# whole workspace
cargo test --workspace

# a single crate
cargo test -p gvpe-math
cargo test -p gvpe-core

# the two tool crates REQUIRE the mock feature
cargo test -p gvpe-mock --features gvpe-ffi/mock
cargo test -p gvpe-it   --features gvpe-ffi/mock

# PowerShell wrappers (merge stdout/stderr into build_gvpe_mock.log / build_gvpe_it.log)
pwsh ./crates/gvpe-mock/scripts/run_mock_tests.ps1
pwsh ./crates/gvpe-it/scripts/run_it_tests.ps1

# layout assertions
cargo test --workspace layout_atlas

# MSRV check
cargo +1.75.0 check --workspace
```

Two traps documented in `BUILD_VERIFICATION.md`: `cargo test -p gvpe-ffi` does **not**
enable the `mock` feature automatically, and `gvpe-it` fails to compile without
`--features gvpe-ffi/mock`. Exit code `0` means all pass; non-zero means at least one
case failed or errored. See [[Build-and-Testing]].

## 11. Known gaps

| Gap | Planned follow-up |
|---|---|
| Real physics advancement (integrate / project) | v0.10+ once `gvpe-dynamics` is integrated; add physics invariant tests (momentum conservation, bounded energy) |
| `add_body` FFI entry | v0.10+ with `gvpe-dynamics`; the `with_descriptor` / `mock_*` test hooks are removed at the same time |
| Real generation check for `DanglingHandle` | v0.10+ once `Slab` is integrated; a real generation field replaces the mock flag |
| Native C-side cross-language integration | Scope of the `gvpe-unity` / `gvpe-unreal` / `gvpe-godot` binding crates |
| Concurrency / thread safety | Deferred; the v0.9 skeleton has no locks |
| Performance benchmarks | `criterion` benches, mandated by the budget document; see [[Performance]] |

## Source documents

- [`docs/03_cross_cutting/15_testing_strategy.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/03_cross_cutting/15_testing_strategy.md) — test layers, determinism, dependency isolation, compiler round-trip (GVPE-DOC-15, v0.2)
- [`docs/IT_TEST_DESIGN.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/IT_TEST_DESIGN.md) — `gvpe-it` cross-crate integration design (v0.1, 2026-09-01)
- [`docs/MOCK_TEST_DESIGN.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/MOCK_TEST_DESIGN.md) — `gvpe-mock` C ABI harness, fixtures, error code matrix (v0.2, 2026-08-31)
- [`docs/06_process/29_unit_test_spec_template.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/06_process/29_unit_test_spec_template.md) — unit test spec template and coverage targets
- [`docs/06_process/30_integration_test_spec_template.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/06_process/30_integration_test_spec_template.md) — integration test spec template, ABI compatibility, dependency direction
- [`docs/06_process/32_system_test_spec_template.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/06_process/32_system_test_spec_template.md) — system test spec template
- [`README.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/README.md) and [`BUILD_VERIFICATION.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/BUILD_VERIFICATION.md) — per-crate test counts, run commands, known traps
