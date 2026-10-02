# Roadmap

**语言：** [English](Roadmap) | 中文

项目按编号里程碑推进。M1–M3 已落地，M4 是当前在推进的规划目标；所有知识层相关能力都保留在 MVP 之后。

## 里程碑

| 阶段 | 目标 | 状态 |
|---|---|---|
| **M1** | 需求 / 架构基线 —— `GVPE-DOC-00` … `GVPE-DOC-16` 文档集 | ✅ 已落地（2026-08-13 → 08-21） |
| **M2** | `gvpe-math`、`gvpe-memory`、`gvpe-core`、`gvpe-solver`、`gvpe-dynamics`、`gvpe-scheduler`，以及 `collision` / `shape` / FFI skeleton | ✅ 已落地（08-21 → 08-30） |
| **M3** | FFI v0.9、`mock` feature、错误码矩阵、跨 crate 集成测试 | ✅ 已落地（08-31 → 09-01） |
| **M4** | v0.10 集成：`gvpe-dynamics` 真物理推进、以真 `Slab` 替代 skeleton 标志、`constraint` 与 `island` crate | 📋 计划中 |
| **M5+** | Graph / Vector / Compiler / 3DGS / AI 层 | ⏸ 接口预留，post-MVP |

## M4 细节

v0.9 的 FFI 表面目前是骨架：`RuntimeInner` 仅持有 `RuntimeDescriptor` 与一个步进计数器，且 `gvpe_ffi_body_get_transform` 返回的是**初始** transform——因为尚无任何东西在推进仿真。M4 的目标是把运行时做实：

- 为 `RuntimeInner` 增加刚体状态存储（`Slab<BodyState>`），以及 island 与 solver 句柄。
- 由 `gvpe_ffi_step` 驱动 `gvpe-dynamics` 的真实刚体积分。
- 用真实的、非 mock 的场景建立入口，取代 `mock` 门控的 `with_descriptor` 构造路径。
- 将 `gvpe-constraint` 与 `gvpe-island` 纳入 workspace。
- 补齐 v0.10 开发计划中登记的任务项（`RuntimeInner` 重构，T10–T14）。

## MVP 之后

| 能力 | 状态 |
|---|---|
| 弹性固体 / XPBD（`HookeLaw`、`ConstitutiveLaw`） | 保留，Phase 6+ |
| 流体 / FEM（`NavierStokes`、`FluidModel`） | 保留，未排期 —— 参见 [[Knowledge-Layers]] |
| 波 / 能量 / 场 | 保留 |
| 电磁学（`MaxwellEquation`） | 在可预见的路线图内不在范围内 |
| GPU 计算 | 尚无 crate；仅存在数据布局约束，使未来 `gvpe-gpu` 无需重设计即可接入。参见 [[Architecture]]。 |
| 3DGS 观测接入 | 仅接口 |

本表中没有任何一项是已排期工作，也都不构成承诺。**已经确定**的是 [[Design-Principles]] 中的不变式：其中任何一项都永远不能成为仿真的运行时依赖。

## 计划如何维护

未完成工作、遗留分支与清理决策记录在 `docs/v0.10_development_plan.md`，随决策落档而修订。2026-09-12 的调研发现有 4 个本地分支与 `main` **无共同祖先**——它们是 v0.5/v0.6 时代的独立实验快照，而非"领先"的工作；强行合并会回退 28+ 个 commit。该计划保存了这一判断的证据。

## 延伸阅读

- [[Crates]] —— 当前已存在什么
- [[Development-Workflow]] —— 工作如何在分支间流动
- [[Design-Principles]] —— 永远不能加入什么

## 来源文档

- [`docs/v0.10_development_plan.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/v0.10_development_plan.md) —— M4 范围、未完成工作、分支处置
- [`docs/01_architecture/04_architecture.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/04_architecture.md) §4.5、§4.6 —— Law → Model → Solver 状态与 GPU 约束
- [`README.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/README.md) —— 里程碑表
