# Development Workflow

**Language:** English | [中文](Development-Workflow-zh)

## Branch model

| Branch | Role | Merges into `main` when |
|---|---|---|
| `main` | **Release source.** Every commit has passed CI, the miri sample, and design review. | — (target of `dev` merges) |
| `dev` | **Integration source.** Continuously absorbs `feat/*` branches; may sit ahead of `main` for a while. | Via review |
| `feat/v0.X-*` | One crate, one stage of work. | Single stage complete and its tests are green → `dev` |
| `fix/*` | Hotfix or refactor. | Via PR to `main` or `dev` |

Feature branches are short-lived by policy. Integration runs through `dev` first; `main` is only cut from reviewed `dev` work.

## The merge gate

Nothing merges on assertion. Before a crate lands:

1. `cargo fmt --all -- --check` passes.
2. `cargo check --workspace` passes in all three feature combinations (default, `--all-features`, `--no-default-features`).
3. `cargo test --workspace` is green.
4. The build verification checklist has been run. See [[Build-and-Testing]].
5. `cargo deny check` passes — a failure means a forbidden dependency entered the tree. See [[Design-Principles]].
6. `cargo tree` over the simulation crates shows no graph/vector/compiler/AI/3DGS crate. See [[Architecture]].
7. MSRV 1.75 still builds.

If a merge breaks a gate, it does not merge. The failure is raised as an issue with a `Blocker` or `High` severity rather than being worked around.

## Commit message convention

`type(scope): summary`, with the scope naming the crate or doc area:

```
feat(ffi): mock feature hooks - 4 extern C 入口 + with_descriptor 构造器
ffi(ut): 内联 9 测试迁出到 tests/abi.rs (21 测试覆盖 API/ABI 布局/确定性)
math(ut): proptest 属性测试 Quat/Rotation/Projection/Trig 幂等性 + 正交性
docs(plan): v0.10.1-rev-2026-09-19 - §6 落档 9/19 分支清理
chore(gitignore): 兜底 agent 临时文件
```

Types in use: `feat`, `docs`, `chore`, `merge`, with `ut` (unit test) and `it` (integration test) as scopes. Commit bodies carry the design document they implement, so a change can be traced from a requirement to a line of code.

## CI

`.github/workflows/ci.yml` runs the multi-platform matrix. In `Cargo.toml` the workspace lints are split deliberately:

| Group | Level | Why |
|---|---|---|
| `correctness`, `suspicious` (clippy) | `deny` | Genuine bug classes; non-negotiable |
| `pedantic`, `nursery` (clippy) | `warn` | Large nitpick volume; the MVP prioritises correctness over lint noise |
| `unsafe_op_in_unsafe_fn`, `unused_unsafe`, `missing_debug_implementations`, `missing_docs`, `rust_2018_idioms` | `deny` | Rust-level safety and documentation discipline |
| `non_ascii_idents` | `warn` | Chinese comments are supported; identifiers stay ASCII |
| `module_name_repetitions`, `must_use_candidate`, `cast_possible_truncation`, and similar | `allow` | Too noisy to deny in practice |

## Unsafe code

The MVP target is **fewer than 30 `unsafe` blocks** in total. Every new one must be registered in the unsafe inventory, and `// SAFETY:` comments must actually match the code. The critical crates — `gvpe-memory`, `gvpe-ffi`, and any scheduler crate with `unsafe` — are verified under miri. See [[Performance]].

## Process documents

The repository carries a full process template set under `docs/06_process/`, covering pull requests, code review, release, postmortem, design review, change requests, hotfix runbook, retrospectives, test summaries, QA audits, UAT, acceptance certificates and status reporting. These are templates — fill them in rather than inventing a new format.

## Next

- [[Build-and-Testing]] — the exact commands
- [[Crates]] — what you are working on
- [[Documentation-Index]] — where the design documents live

## Source documents

- [`README.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/README.md) — branch table and build commands
- [`BUILD_VERIFICATION.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/BUILD_VERIFICATION.md) — the mandatory gate
- [`Cargo.toml`](https://github.com/UlyssesLeoLee/Physis/blob/main/Cargo.toml) — workspace lint levels
- [`docs/06_process/28_workflow.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/06_process/28_workflow.md) — the 150-step process definition
