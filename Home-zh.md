# Physis

**语言：** [English](Home) | 中文

**GVPE — Graph-Governed Vector Physics Engine。** 一个**自研**的实时 Rust 物理引擎核心——不是 Rapier、Bullet、PhysX、Jolt 或 Box2D 的封装层。在离线侧，它由物理知识图谱（Physics Knowledge Graph）治理，通过物理向量空间（Physics Vector Space）检索；物理编译器（Physics Compiler）作为二者与运行时之间的桥接器，把知识降为纯数值的 `PhysicsProfile` 数据，而该数据绝不是仿真热路径的活依赖。

仓库：[UlyssesLeoLee/Physis](https://github.com/UlyssesLeoLee/Physis) · MIT 或 Apache-2.0

## 那条唯一的不变式

> 即使在 Graph、Vector、AI、3DGS **全部被禁用**的极限情况下，Rust Runtime 单独存在时仍必须是一个完整、可独立运行、商用实时级、自研的物理引擎，并且必须可经 C ABI 被宿主游戏引擎调用。

这是其他所有设计决策围绕它弯折的约束。参见 [[Design-Principles]]。

## 一览

| 项目 | 取值 |
|---|---|
| 语言 | Rust，edition 2021，MSRV **1.75**，stable 工具链（仅 miri 需要 nightly） |
| Crate | **12 个活跃** workspace member，7 个保留 |
| 测试 | 分 crate 合计 339（见下方说明） |
| ABI | 经 `gvpe-ffi` 的 C ABI —— 5 个常态入口 |
| 分支 | `main`（发布）+ `dev`（集成）；特性分支短命 |
| 许可证 | MIT **或** Apache-2.0，由你选择 |
| 状态 | M1–M3 已落地；M4（v0.10 集成）在规划中 |

> **关于测试数量。** `README.md` 与 `BUILD_VERIFICATION.md` 都写 workspace 共 357 tests，但分 crate 表相加为 339。仓库中未解释该差额；本 wiki 全程采用分 crate 数字。

## 快速开始

```bash
git clone https://github.com/UlyssesLeoLee/Physis.git
cd Physis
git checkout dev          # 最新集成状态

rustc --version           # 必须 >= 1.75
rustup default stable

cargo test -p gvpe-math   # 60 tests，适合作为第一个目标
cargo test --workspace
```

两个工具 crate 需要 `mock` feature：

```bash
cargo test -p gvpe-mock --features gvpe-ffi/mock
cargo test -p gvpe-it   --features gvpe-ffi/mock
```

含 MSRV、miri、`cargo deny` 与布局断言的完整清单：[[Build-and-Testing]]。

## 30 秒架构

一个自研数学 / 物理核心 + 一个 C ABI 边界 + 三个可选知识层。知识层全部可以移除，Rust 运行时仍可独立运行。

```
            Graph / Vector / AI / 3DGS  （离线、低频、可选）
                          │
                          ▼
                    gvpe-compiler         （编译期：知识 → PhysicsProfile POD）
                          │
                          ▼
   gvpe-math → gvpe-core → gvpe-memory → gvpe-shape → gvpe-collision
        ↓           ↓            ↓             ↓             ↓
              gvpe-dynamics  →  gvpe-solver  →
                    gvpe-scheduler  →  gvpe-runtime  →  gvpe-ffi  →
                                                                     ↓
                                                              C ABI（Unity / Unreal / Godot / ...）
```

箭头读作"被依赖方 ← 依赖方"，反向在 CI 中被阻断。`gvpe-compiler` 是唯一允许跨越两半的 crate。完整细节见 [[Architecture]]。

## 从哪读起

| 你想…… | 读 |
|---|---|
| 理解系统整体形态 | [[Architecture]] |
| 知道每个 crate 做什么 | [[Crates]] |
| 构建并跑通测试 | [[Build-and-Testing]] |
| 从游戏引擎集成 | [[FFI]] |
| 理解领域词汇 | [[Physics-Concepts]] |
| 知道不能破的规则 | [[Design-Principles]] |
| 深入内部实现 | [[Memory-and-Layout]]、[[Collision-and-Solver]]、[[Parallelism]] |
| 查错误处理 | [[Error-Codes]] |
| 了解已建与保留的分界 | [[Roadmap]] |
| 浏览全部 82 份设计文档 | [[Documentation-Index]] |

## 项目状态

M1（需求基线）、M2（核心仿真 crate）、M3（FFI、mock feature、错误码矩阵、跨 crate 测试）已落地。M4 是 v0.10 集成里程碑：`gvpe-dynamics` 真物理推进、真实刚体状态存储，以及 `constraint` 与 `island` crate。所有知识层相关能力（图谱、向量、编译器、3DGS、推理）均保留在 MVP 之后。参见 [[Roadmap]]。

## 关于本 wiki

本 wiki 是精选导航层，内容以 `main` 分支为准撰写。仓库 `docs/` 下的 82 份文档仍是唯一事实来源；此处每个页面都回链其来源。当仓库自身文档与代码不一致时，本 wiki 陈述**代码的实际行为**并标出差异，而不是复述文档说法。参见 [[Documentation-Index]]。
