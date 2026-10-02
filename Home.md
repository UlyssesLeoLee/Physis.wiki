# Physis

**Language:** English | [中文](Home-zh)

**GVPE — Graph-Governed Vector Physics Engine.** A self-developed, real-time Rust physics engine core — not a wrapper around Rapier, Bullet, PhysX, Jolt or Box2D. Offline, it is governed by a Physics Knowledge Graph and searched via a Physics Vector Space; a Physics Compiler bridges that knowledge to the runtime by lowering it to plain numeric `PhysicsProfile` data, which is never a live dependency of the simulation hot path.

Repository: [UlyssesLeoLee/Physis](https://github.com/UlyssesLeoLee/Physis) · MIT OR Apache-2.0

## The one invariant

> Even with Graph, Vector, AI and 3DGS **entirely disabled**, the Rust runtime alone remains a complete, independently runnable, commercial-real-time-grade physics engine, callable from a game engine via C ABI.

This is the constraint every other design decision bends around. See [[Design-Principles]].

## At a glance

| Item | Value |
|---|---|
| Language | Rust, edition 2021, MSRV **1.75**, stable toolchain (nightly only for miri) |
| Crates | **12 active** workspace members, 7 reserved |
| Tests | 339 by per-crate count (see note) |
| ABI | C ABI via `gvpe-ffi` — 5 production entries |
| Branches | `main` (releases) + `dev` (integration); feature branches short-lived |
| License | MIT **or** Apache-2.0, at your option |
| Status | M1–M3 landed; M4 (v0.10 integration) in planning |

> **Note on the test count.** `README.md` and `BUILD_VERIFICATION.md` both state 357 workspace tests, but the per-crate table sums to 339. The gap is not explained in the repository; the per-crate figures are used throughout this wiki.

## Quick start

```bash
git clone https://github.com/UlyssesLeoLee/Physis.git
cd Physis
git checkout dev          # latest integrated state

rustc --version           # must be >= 1.75
rustup default stable

cargo test -p gvpe-math   # 60 tests, a good first target
cargo test --workspace
```

The `mock` feature is required for the two tooling crates:

```bash
cargo test -p gvpe-mock --features gvpe-ffi/mock
cargo test -p gvpe-it   --features gvpe-ffi/mock
```

Full checklist, including MSRV, miri, `cargo deny` and the layout assertions: [[Build-and-Testing]].

## Architecture in 30 seconds

A self-developed math / physics core, a C ABI boundary, and three optional knowledge layers. The knowledge layers can all be removed; the Rust runtime still runs standalone.

```
            Graph / Vector / AI / 3DGS  (offline, low frequency, optional)
                          |
                          v
                    gvpe-compiler         (compile time: knowledge -> PhysicsProfile POD)
                          |
                          v
   gvpe-math -> gvpe-core -> gvpe-memory -> gvpe-shape -> gvpe-collision
        |            |            |             |             |
        v            v            v             v             v
              gvpe-dynamics  ->  gvpe-solver  ->
                    gvpe-scheduler  ->  gvpe-runtime  ->  gvpe-ffi  ->
                                                                     |
                                                              C ABI (Unity / Unreal / Godot / ...)
```

Arrows read "depended on by"; the reverse direction is blocked in CI. `gvpe-compiler` is the only crate allowed to bridge the two halves. Full detail: [[Architecture]].

## Start reading

| If you want to… | Read |
|---|---|
| Understand the shape of the system | [[Architecture]] |
| Know what each crate does | [[Crates]] |
| Build and run the tests | [[Build-and-Testing]] |
| Integrate from a game engine | [[FFI]] |
| Understand the domain vocabulary | [[Physics-Concepts]] |
| Know the rules you cannot break | [[Design-Principles]] |
| Follow the internals | [[Memory-and-Layout]], [[Collision-and-Solver]], [[Parallelism]] |
| Check error handling | [[Error-Codes]] |
| See what is built vs reserved | [[Roadmap]] |
| Browse all 82 design documents | [[Documentation-Index]] |

## Project status

M1 (requirements baseline), M2 (core simulation crates) and M3 (FFI, mock feature, error-code matrix, cross-crate tests) have landed. M4 is the v0.10 integration milestone: real `gvpe-dynamics` stepping, real body-state storage, and the `constraint` and `island` crates. Everything knowledge-layer related — graph, vector, compiler, 3DGS, inference — is reserved and post-MVP. See [[Roadmap]].

## About this wiki

This is a curated navigation layer, written to be accurate as of the `main` branch. The repository's 82 documents under `docs/` remain the single source of truth; every page here links back to its sources. Where the repository's own documentation and the code disagree, this wiki states the code's behaviour and flags the discrepancy rather than repeating the claim. See [[Documentation-Index]].
