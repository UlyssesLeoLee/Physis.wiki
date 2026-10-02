# Crate 一览

**语言：** [English](Crates) | 中文

workspace 有 **12 个活跃 crate**，另有 7 个保留 crate。本页按每个 crate 承担的角色列出当前实际存在的内容。它们之间的依赖方向是固定的并由机械检查保证——参见 [[Architecture]]。

## 基础层（Foundation）

| Crate | 版本阶段 | 角色 | 关键 API | 测试 |
|---|---|---|---|---|
| `gvpe-math` | v0.8，累计 23 项 API | 自研向量、四元数、矩阵、几何。零分配、SIMD-ready。 | `Vec3`、`Quat`、`Mat3`、`Aabb`、`Transform` | 60 |
| `gvpe-core` | v0.8，累计 15 项 API | 句柄、`PhysicsProfile`、`RuntimeDescriptor` | `BodyHandle`、`BodySpecBuilder`、`RuntimeDescriptor::with_capacity` | 62 |
| `gvpe-memory` | v0.8，累计 17 项 API | arena / pool / slab 分配器 | `Arena::try_alloc`、`Pool::for_each_active`、`Slab::active_handles` | 26 |

`gvpe-math` 是刻意自研的——外包给 glam / nalgebra / cgmath / ultraviolet 属明确禁止。参见 [[Design-Principles]] 与 [[Memory-and-Layout]]。

## 仿真层（Simulation）

| Crate | 版本阶段 | 角色 | 关键 API | 测试 |
|---|---|---|---|---|
| `gvpe-shape` | v0.7 | 形状描述：sphere、box、capsule、plane 及进阶形状集 | `ShapeDesc` enum | 12 |
| `gvpe-collision` | v0.7 | 宽相与窄相 | 宽相 SAP；窄相 GJK + EPA | 26 |
| `gvpe-dynamics` | v0.3 | 刚体状态与积分 | `BodyStateSoA`、`integrate_*` | 19 |
| `gvpe-solver` | v0.3 | Sequential impulse、warm-start、sleep | `Solver::solve_si` | 34 |
| `gvpe-scheduler` | v0.3 | 任务图、4 阶段流水线、单线程 MVP | `Scheduler`、`Stage`、`JobHandle` | 16 |

> **文档与代码的差异。** `README.md` 将窄相描述为"SAP broad + SAT narrow"。设计文档规定 MVP 用 SAT，但实际交付的 `gvpe-collision` v0.7 实现的是 **GJK + EPA**，跳过了 `Plane`，并用 `Vec` 输出单点 manifold，而设计要求 `SmallVec<[ContactPoint; 4]>`。该 crate 在自身的 `KNOWN_GAPS` 中记录了这一偏离。上表陈述的是代码事实，不是设计稿。

> **`JobDag` / `JobNode`。** 这两个名字出现在 `README.md` 和模块依赖矩阵中，被列为 `gvpe-scheduler` 的关键类型，但它们在 crate 中**并不存在**。实际交付的是 `Scheduler`、`Stage` / `StageKind` / `StageOutput`、`JobHandle` / `JobId` / `JobKind` 以及池化类型。job DAG 属于计划中、尚未实现——参见 [[Parallelism]]。

## 边界层（Boundary）

| Crate | 版本阶段 | 角色 | 关键 API | 测试 |
|---|---|---|---|---|
| `gvpe-ffi` | v0.9 skeleton + v0.10 mock feature | C ABI 表面 | 5 个常态 `extern "C"` 入口 + 4 个 `mock` 门控钩子 | 25 |

唯一的对外接口。完整符号列表与设计/实现差距见 [[FFI]]。

## 知识层（保留，Knowledge layer）

| Crate | 状态 | 角色 | 关键 API | 测试 |
|---|---|---|---|---|
| `gvpe-graph` | 接口预留，`src/` 可读 | 物理知识图谱存储 | `GraphStore`、`NodeKind`（closed enum） | 13 |

`gvpe-graph` 存在且有测试，但它在 **MVP 运行时验收门禁之外**：运行时必须在没有它的情况下通过验收。参见 [[Knowledge-Layers]]。

## 工具层（Tooling）

| Crate | 版本阶段 | 角色 | 测试载体 | 测试 |
|---|---|---|---|---|
| `gvpe-mock` | v0.8 | FFI 错误码全矩阵回归 | `run_mock_tests.ps1`（13 用例） | 25 |
| `gvpe-it` | v0.8 | 跨 crate 集成测试 | `run_it_tests.ps1`（9 用例） | 21 |

两者都**必须**带 `--features gvpe-ffi/mock`；否则 `gvpe-it` 无法编译。参见 [[Build-and-Testing]] 与 [[Error-Codes]]。

## 保留但尚未进入 workspace

`gvpe-constraint`、`gvpe-island`、`gvpe-runtime`、`gvpe-vector`、`gvpe-compiler`、`gvpe-inference`、`gvpe-3dgs`。

它们在 workspace `Cargo.toml` 中被注释掉，磁盘上也没有对应目录。`gvpe-constraint` 与 `gvpe-island` 属 M4 工作；其余是 post-MVP 知识层 crate。`gvpe-runtime` 目前仅作为 FFI skeleton 内 `RuntimeInner` 的字段类型存在。参见 [[Roadmap]]。

## 测试总数

上表分 crate 数字来自 `BUILD_VERIFICATION.md` §2.4，相加为 **339**。`README.md` 与 `BUILD_VERIFICATION.md` 都写 workspace 共 **357** tests，但这 18 个的差额在仓库中没有任何解释。**分 crate 数字是可靠值。**

## 速查

```bash
cargo test -p gvpe-math        # 60
cargo test -p gvpe-solver      # 34
cargo test -p gvpe-mock --features gvpe-ffi/mock   # 25
cargo test -p gvpe-it   --features gvpe-ffi/mock   # 21
cargo test --workspace
```

## 延伸阅读

- [[Architecture]] —— 这些 crate 之间如何依赖
- [[Build-and-Testing]] —— 完整门禁
- [[Collision-and-Solver]] —— 仿真层 crate 实际做什么
- [[Memory-and-Layout]] —— 底层的分配器与布局规则

## 来源文档

- [`Cargo.toml`](https://github.com/UlyssesLeoLee/Physis/blob/main/Cargo.toml) —— 活跃 workspace member 的权威列表
- [`crates/`](https://github.com/UlyssesLeoLee/Physis/tree/main/crates) —— 12 个 crate 目录
- [`BUILD_VERIFICATION.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/BUILD_VERIFICATION.md) §2.4 —— 分 crate 测试数
- [`docs/01_architecture/04_architecture.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/04_architecture.md) —— 规划中的模块地图
- [`docs/02_modules/13_v0.8_api_surface.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/13_v0.8_api_surface.md) —— math / core / memory 的 `git show` 实证 API 登记表
