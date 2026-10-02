# 构建与测试

**语言：** [English](Build-and-Testing) | 中文

构建验证清单是任何 crate 合入前的强制门禁。本页是 [`BUILD_VERIFICATION.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/BUILD_VERIFICATION.md) 的浓缩版。

## 前置条件

- Rust 工具链 **≥ 1.75**。推荐 stable；除 miri 外**不需要** nightly。`rust-toolchain.toml` 固定 channel 并请求 `rustfmt` + `clippy`。
- Cargo 1.75+、Git。
- Windows / Linux / macOS。当前已验证配置为 Windows + Rust 1.95 stable；Linux / macOS 矩阵见 `.github/workflows/ci.yml`。

## 门禁清单

```bash
# 1. 格式检查 —— 失败意味着有未格式化的 commit 混进来了
cargo fmt --all -- --check

# 2. workspace check，三种 feature 组合
cargo check --workspace
cargo check --workspace --all-features
cargo check --workspace --no-default-features

# 3. 全部测试
cargo test --workspace

# 4. 工具 crate —— 这里 **必须** 带 mock feature
cargo test -p gvpe-mock --features gvpe-ffi/mock
cargo test -p gvpe-it   --features gvpe-ffi/mock

# 5. 数据布局图集的关键尺寸断言
cargo test --workspace layout_atlas

# 6. MSRV
rustup install 1.75.0
cargo +1.75.0 check --workspace

# 7. 依赖审计 —— 失败即意味着禁止依赖进入了依赖树
cargo install --locked cargo-deny
cargo deny check

# 8. 依赖方向 —— 不得出现知识层 crate
cargo tree -p gvpe-core -p gvpe-memory -p gvpe-math
```

任何一步失败，该改动都不合入。参见 [[Development-Workflow]]。

## 分 crate 测试命令

| Crate | 命令 | 覆盖内容 |
|---|---|---|
| `gvpe-math` | `cargo test -p gvpe-math` | 60 tests —— 基础数学 |
| `gvpe-core` | `cargo test -p gvpe-core` | 62 tests —— profile、descriptor、句柄 |
| `gvpe-memory` | `cargo test -p gvpe-memory` | 26 tests —— arena、pool、slab |
| `gvpe-shape` | `cargo test -p gvpe-shape` | 12 tests |
| `gvpe-collision` | `cargo test -p gvpe-collision` | 26 tests —— 宽相 + 窄相 |
| `gvpe-dynamics` | `cargo test -p gvpe-dynamics` | 19 tests —— 刚体动力学 |
| `gvpe-solver` | `cargo test -p gvpe-solver` | 34 tests —— sequential impulse、warm-start、sleep |
| `gvpe-scheduler` | `cargo test -p gvpe-scheduler` | 16 tests —— 任务图 + 4 阶段 |
| `gvpe-graph` | `cargo test -p gvpe-graph` | 13 tests —— 预留接口 |
| `gvpe-ffi` | `cargo test -p gvpe-ffi` | 25 tests —— 内联 ABI 测试 |
| `gvpe-mock` | `cargo test -p gvpe-mock --features gvpe-ffi/mock` | 25 tests —— FFI 错误码矩阵 |
| `gvpe-it` | `cargo test -p gvpe-it --features gvpe-ffi/mock` | 21 tests —— 跨 crate 集成 |

> **关于 workspace 总数的说明。** `README.md` 与 `BUILD_VERIFICATION.md` 都写 **357** tests，但上表分 crate 数字相加为 **339**。这 18 个测试的差额在仓库中没有任何解释。请以分 crate 数字为可靠值，357 这个总数视为未经核实。

## PowerShell 包装脚本

```powershell
pwsh ./crates/gvpe-mock/scripts/run_mock_tests.ps1
pwsh ./crates/gvpe-it/scripts/run_it_tests.ps1
```

它们包装同样的 `cargo test` 调用，并把 stdout/stderr 合并进 `build_*.log`。由于内部通过 `cmd.exe /c` 调用，需要 Windows 或 pwsh 兼容 shell。

## 关键布局断言

数据布局图集由 `gvpe-math` 与 `gvpe-core` 中的测试强制执行，因此意外的布局变更会**让构建失败**，而不是静默改变 ABI：

| 类型 | 尺寸（字节） | 对齐 |
|---|---|---|
| `Vec3` | 12 | 4 |
| `Quat` | 16 | 16（SIMD 友好） |
| `Mat3` | 36 | 4 |
| `Aabb` | 24 | 4 |
| `Transform` | 32 | 16（`Vec3` 12 + 4 字节 padding + `Quat` 16） |
| `BodyHandle` | 8 | 4 |
| `ConstraintHandle` | 8 | 4 |
| `IslandHandle` | 4 | 4 |
| `PhysicsProfile` | 78–84 | 4 |
| `GvpeTransform` | 28 | 4（`gvpe-ffi` C ABI） |

这些尺寸的含义见 [[Memory-and-Layout]]。

## unsafe 审计与 miri

MVP 目标是 `unsafe` 块总数**少于 30** 个，每个都需在 unsafe 清单中登记。

```bash
rustup +nightly component add miri
cargo +nightly miri setup

cargo +nightly miri test -p gvpe-memory
cargo +nightly miri test -p gvpe-scheduler   # 若其含 unsafe
cargo +nightly miri test -p gvpe-ffi --features mock
```

不要把 miri 与 `--release` 组合使用，LTO 设置会冲突。参见 [[Performance]]。

## 已知坑

- 首次 `cargo check` 会从 crates.io 拉取依赖，约 1–2 分钟。
- **`cargo test -p gvpe-ffi` 不会自动启用 `mock` feature。** 需手动加 `--features gvpe-ffi/mock`，否则 `gvpe-it` 会因 `GvpeRuntime::with_descriptor` 受 `#[cfg(feature = "mock")]` 门控而编译失败。
- 生产构建绝不要启用 `mock` feature。
- miri 配合 release profile 会触发 LTO 冲突 —— 用 `cargo +nightly miri test -p X`，不要加 `--release`。

## 故障排查

**workspace check 通过但测试失败。** 通常是 `dev-dependencies` 冲突。用 `cargo update -p <crate>` 锁定后重跑。

**`cargo deny` 违规。** 禁止依赖（Rapier、glam、tch、parking_lot 等）进入了依赖树。参见 [[Design-Principles]] —— 这是禁令失败，不是许可证手续。

**miri 报告 `gvpe-memory` UB。**

1. 用 `cargo +nightly miri test -p gvpe-memory -- --test-threads=1` 隔离并发。
2. 检查 `// SAFETY:` 注释是否与代码真实对应。
3. 必要时收紧约束（用 `NonNull<T>` 替代 `*mut T`）。
4. 更新 unsafe 清单。

**找不到 `with_descriptor`。** 它受 `#[cfg(feature = "mock")]` 门控，因此设计上不会出现在生产构建中。

## 延伸阅读

- [[Crates]] —— 各 crate 覆盖什么
- [[Testing-Strategy]] —— 各测试层如何设计
- [[Development-Workflow]] —— 门禁通过之后

## 来源文档

- [`BUILD_VERIFICATION.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/BUILD_VERIFICATION.md) —— 权威清单
- [`docs/04_detailed_design/58_data_layout_atlas.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/58_data_layout_atlas.md) —— 布局断言
- [`docs/04_detailed_design/62_unsafe_inventory.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/62_unsafe_inventory.md) —— `unsafe` 目标
- [`docs/03_cross_cutting/15_testing_strategy.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/03_cross_cutting/15_testing_strategy.md) —— 测试层设计
