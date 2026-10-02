# Build and Testing

**Language:** English | [中文](Build-and-Testing-zh)

The build verification checklist is the mandatory gate before any crate merges. This page is the condensed version of [`BUILD_VERIFICATION.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/BUILD_VERIFICATION.md).

## Prerequisites

- Rust toolchain **≥ 1.75**. Stable is recommended; **nightly is not required** except for miri. `rust-toolchain.toml` pins the channel and requests `rustfmt` + `clippy`.
- Cargo 1.75+, Git.
- Windows, Linux or macOS. The current verified configuration is Windows with Rust 1.95 stable; the Linux / macOS CI matrix is in `.github/workflows/ci.yml`.

## The gate

```bash
# 1. formatting — a failure means an unformatted commit got in
cargo fmt --all -- --check

# 2. workspace check across all three feature combinations
cargo check --workspace
cargo check --workspace --all-features
cargo check --workspace --no-default-features

# 3. the full test suite
cargo test --workspace

# 4. the tooling crates — the mock feature is REQUIRED here
cargo test -p gvpe-mock --features gvpe-ffi/mock
cargo test -p gvpe-it   --features gvpe-ffi/mock

# 5. key size assertions from the data layout atlas
cargo test --workspace layout_atlas

# 6. MSRV
rustup install 1.75.0
cargo +1.75.0 check --workspace

# 7. dependency audit — a violation means a forbidden crate entered the tree
cargo install --locked cargo-deny
cargo deny check

# 8. dependency direction — must NOT list the knowledge-layer crates
cargo tree -p gvpe-core -p gvpe-memory -p gvpe-math
```

If a step fails, the change does not merge. See [[Development-Workflow]].

## Per-crate test commands

| Crate | Command | Covers |
|---|---|---|
| `gvpe-math` | `cargo test -p gvpe-math` | 60 tests — foundational math |
| `gvpe-core` | `cargo test -p gvpe-core` | 62 tests — profile, descriptor, handles |
| `gvpe-memory` | `cargo test -p gvpe-memory` | 26 tests — arena, pool, slab |
| `gvpe-shape` | `cargo test -p gvpe-shape` | 12 tests |
| `gvpe-collision` | `cargo test -p gvpe-collision` | 26 tests — broad + narrow phase |
| `gvpe-dynamics` | `cargo test -p gvpe-dynamics` | 19 tests — rigid body dynamics |
| `gvpe-solver` | `cargo test -p gvpe-solver` | 34 tests — sequential impulse, warm-start, sleep |
| `gvpe-scheduler` | `cargo test -p gvpe-scheduler` | 16 tests — task graph, 4 stages |
| `gvpe-graph` | `cargo test -p gvpe-graph` | 13 tests — reserved interface |
| `gvpe-ffi` | `cargo test -p gvpe-ffi` | 25 tests — inline ABI tests |
| `gvpe-mock` | `cargo test -p gvpe-mock --features gvpe-ffi/mock` | 25 tests — FFI error-code matrix |
| `gvpe-it` | `cargo test -p gvpe-it --features gvpe-ffi/mock` | 21 tests — cross-crate integration |

> **Note on the workspace total.** `README.md` and `BUILD_VERIFICATION.md` both state **357** workspace tests, but the per-crate figures in the table above sum to **339**. The 18-test gap is not explained anywhere in the repository. Treat the per-crate numbers as the reliable figure and the 357 total as unverified.

## PowerShell wrappers

```powershell
pwsh ./crates/gvpe-mock/scripts/run_mock_tests.ps1
pwsh ./crates/gvpe-it/scripts/run_it_tests.ps1
```

These wrap the same `cargo test` invocations and merge stdout/stderr into a `build_*.log`. They need Windows or a pwsh-compatible shell, because they shell out through `cmd.exe /c`.

## Key layout assertions

The data layout atlas is enforced by tests in `gvpe-math` and `gvpe-core`, so an accidental layout change breaks the build rather than silently changing the ABI:

| Type | Size (bytes) | Align |
|---|---|---|
| `Vec3` | 12 | 4 |
| `Quat` | 16 | 16 (SIMD-friendly) |
| `Mat3` | 36 | 4 |
| `Aabb` | 24 | 4 |
| `Transform` | 32 | 16 (`Vec3` 12 + 4 padding + `Quat` 16) |
| `BodyHandle` | 8 | 4 |
| `ConstraintHandle` | 8 | 4 |
| `IslandHandle` | 4 | 4 |
| `PhysicsProfile` | 78–84 | 4 |
| `GvpeTransform` | 28 | 4 (`gvpe-ffi` C ABI) |

See [[Memory-and-Layout]] for what these mean.

## Unsafe audit and miri

The MVP target is **fewer than 30 `unsafe` blocks** in total, each registered in the unsafe inventory.

```bash
rustup +nightly component add miri
cargo +nightly miri setup

cargo +nightly miri test -p gvpe-memory
cargo +nightly miri test -p gvpe-scheduler   # if it has unsafe
cargo +nightly miri test -p gvpe-ffi --features mock
```

Do not combine miri with `--release`; the LTO settings conflict. See [[Performance]].

## Known pitfalls

- The first `cargo check` pulls dependencies from crates.io and takes 1–2 minutes.
- **`cargo test -p gvpe-ffi` does not enable the `mock` feature automatically.** Add `--features gvpe-ffi/mock` by hand, or `gvpe-it` will fail to compile because `GvpeRuntime::with_descriptor` is `#[cfg(feature = "mock")]`-gated.
- Never enable the `mock` feature in a production build.
- miri plus a release profile triggers LTO conflicts — use `cargo +nightly miri test -p X` without `--release`.

## Troubleshooting

**Workspace check passes but tests fail.** Usually a `dev-dependencies` conflict. Pin it with `cargo update -p <crate>`, then re-run.

**`cargo deny` violation.** A forbidden dependency (Rapier, glam, tch, parking_lot, …) entered the tree. See [[Design-Principles]] — this is a prohibition failure, not a licence formality.

**miri reports UB in `gvpe-memory`.**

1. Isolate concurrency with `cargo +nightly miri test -p gvpe-memory -- --test-threads=1`.
2. Check that the `// SAFETY:` comment actually matches the code.
3. Tighten the constraint if needed (`NonNull<T>` instead of `*mut T`).
4. Update the unsafe inventory.

**`with_descriptor` not found.** It is `#[cfg(feature = "mock")]`-gated, so it is absent from production builds by design.

## Next

- [[Crates]] — what each crate covers
- [[Testing-Strategy]] — how the layers are designed
- [[Development-Workflow]] — what happens after the gate passes

## Source documents

- [`BUILD_VERIFICATION.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/BUILD_VERIFICATION.md) — the authoritative checklist
- [`docs/04_detailed_design/58_data_layout_atlas.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/58_data_layout_atlas.md) — layout assertions
- [`docs/04_detailed_design/62_unsafe_inventory.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/62_unsafe_inventory.md) — `unsafe` targets
- [`docs/03_cross_cutting/15_testing_strategy.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/03_cross_cutting/15_testing_strategy.md) — test layer design
