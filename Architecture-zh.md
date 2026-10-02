# 架构总览

**语言：** [English](Architecture) | 中文

Physis（GVPE）的组织核心是一条硬边界：**实时仿真空间必须自包含**，而两个**离线推理空间**可以为其提供知识，但永远不能成为它运行时的依赖。

## 三大空间

| 空间 | 定位 | 包含模块 |
|---|---|---|
| **仿真空间（Simulation Space）** | 数据平面。Rust 原生、面向数据、缓存/SIMD/多线程友好、零或近零分配。目标 60~240 Hz。 | `gvpe-math`、`gvpe-core`、`gvpe-memory`、`gvpe-shape`、`gvpe-collision`、`gvpe-dynamics`、`gvpe-constraint`、`gvpe-solver`、`gvpe-island`、`gvpe-scheduler`、`gvpe-runtime`、`gvpe-ffi` |
| **向量空间（Vector Space）** | 推理辅助层。承载多向量物理签名族（material / motion / deformation / …）。典型调用频率 1~30 Hz 或事件触发。**绝不出现在 per-step 热路径。** | `gvpe-vector` |
| **图谱空间（Graph Space）** | 控制与知识平面。概念、属性、关系、因果、来源、置信度。**不是**实时物理数据平面。 | `gvpe-graph`、`gvpe-compiler`、`gvpe-inference`、`gvpe-3dgs` |

仿真空间不得对图数据库、向量数据库、LLM、Python、网络、Cypher 或 JSON 产生直接依赖。

## 规划模块地图

设计基线定义了 17 个 crate。其中 12 个是当前活跃的 workspace member，其余在 workspace `Cargo.toml` 中被注释保留。

```
gvpe/
├── gvpe-math        # 向量、四元数、矩阵 —— 零分配、SIMD-ready 类型
├── gvpe-core        # Handle/ID 类型、PhysicsProfile、RuntimeDescriptor
├── gvpe-memory      # arena / pool / slab / frame 分配器
├── gvpe-shape       # sphere / box / capsule / plane / convex / mesh / heightfield / compound
├── gvpe-collision   # broad + narrow phase
├── gvpe-dynamics    # 刚体状态、积分
├── gvpe-constraint  # ConstraintRow、接触/关节约束
├── gvpe-solver      # sequential impulse / PGS，后续 XPBD
├── gvpe-island      # 连通分量 → 物理岛
├── gvpe-scheduler   # Execution Graph、job DAG、work stealing
├── gvpe-runtime     # 顶层 API，持有宿主驱动的帧循环
├── gvpe-ffi         # C ABI 表面
├── gvpe-vector      # 物理签名、嵌入、检索
├── gvpe-graph       # 物理知识图谱存储 + 查询
├── gvpe-compiler    # Graph/Vector → PhysicsProfile → RuntimeDescriptor
├── gvpe-inference   # 假设生成、参数优化
└── gvpe-3dgs        # 动态 3DGS 观测接入（仅接口）
```

## 依赖方向

具约束力，且由机械检查保证（`GVPE-NFR-003`、验收标准 `AC-02`）。

```
        gvpe-graph / gvpe-vector / gvpe-inference / gvpe-3dgs
                              │
                              ▼
                        gvpe-compiler
                              │
                              ▼
   gvpe-math ← gvpe-core ← gvpe-memory ← gvpe-shape ← gvpe-collision ← gvpe-dynamics
        ← gvpe-constraint ← gvpe-solver ← gvpe-island ← gvpe-scheduler ← gvpe-runtime ← gvpe-ffi
```

箭头读作"被依赖方 ← 依赖方"。任何箭头不得指向上方。`gvpe-compiler` 是**唯一**允许同时依赖图谱/向量空间 crate 与仿真空间 crate 的 crate，且仅限 `PhysicsProfile` / `RuntimeDescriptor` 这两个类型。

反向依赖在 CI 中被阻断：对仿真空间 crate 执行 `cargo tree`，输出不得包含 `gvpe-graph`、`gvpe-vector`、`gvpe-compiler`、`gvpe-inference` 或 `gvpe-3dgs`。参见 [[Build-and-Testing]]。

## 编译器边界

从图谱/向量知识进入运行时的唯一允许通道：

```rust
trait PhysicsCompiler {
    fn compile(&self, graph_query_result: GraphQueryResult) -> Result<PhysicsProfile, CompileError>;
}

struct RuntimeDescriptor {
    profiles: Vec<PhysicsProfile>,   // POD，不含图谱/向量类型
    // 仅允许 Handle / ID / Index / Numeric / BitFlags / Aligned-buffer
}
```

`gvpe-runtime` 在场景初始化时接收 `RuntimeDescriptor`。它绝不直接或传递地导入 `gvpe-graph` 或 `gvpe-vector` 的类型。高层知识被编译降为纯数值的 `PhysicsProfile` 数据，永远不是仿真热路径的活依赖。参见 [[Knowledge-Layers]]。

## Law → Model → Solver 可追溯

知识节点存在但没有对应求解器是预期结果，不是缺口——知识不等于义务。

| PhysicalLaw（图谱，仅知识） | PhysicalModel | Solver（仿真空间，状态） |
|---|---|---|
| NewtonLaw, ConservationOfMomentum | RigidBodyModel | `gvpe-solver` sequential impulse —— **已实现，MVP** |
| HookeLaw, ConstitutiveLaw | ElasticSolidModel, PBDModel/XPBDModel | 保留，Phase 6+ |
| NavierStokes | FluidModel | 保留，未排期 |
| WaveEquation | — | 保留 |
| MaxwellEquation | — | 在可预见的路线图内完全不在范围内 |

## PhysicsLOD 钩子

```rust
enum PhysicsLod { Lod0Full, Lod1Reduced, Lod2Approximation, Lod3CachedBehavior, Lod4Static }
```

从 day-one 即按 body/entity 维度出现在 `RuntimeDescriptor` 中；MVP 对每一项都硬编码为 `Lod0Full`。LOD 选择逻辑（距离、屏幕重要性、预算等）归属 `gvpe-inference` 或宿主，不属于 `gvpe-runtime`。

## 上下文图

```mermaid
graph TB
    Host["Host (game engine / tool / test harness)"]
    Host -->|C ABI or Rust API| Runtime["gvpe-runtime"]
    Runtime --> SimSpace["Simulation Space crates"]
    Offline["Offline / tooling process"] --> Graph["gvpe-graph"]
    Offline --> Vector["gvpe-vector"]
    Graph --> Compiler["gvpe-compiler"]
    Vector --> Compiler
    Compiler -->|RuntimeDescriptor, POD only| Runtime
    Obs3DGS["Future: 3DGS Observation"] -.-> Inference["gvpe-inference"] -.-> Graph
```

虚线边（`gvpe-3dgs` / `gvpe-inference`）在 MVP 阶段未接线，画出来只是为了确认它们不需要与上文已定义的编译器边界不同的新边界。

## 部署模型

单一可嵌入式库 —— `cdylib` / `staticlib` / `rlib`。不需要网络服务，纯仿真空间构建**不**需要独立的图谱或向量数据库进程（`GVPE-FR-001`）。

## GPU 约束（非排期交付项）

当前不存在 GPU 计算 crate。架构上的约束落在**数据布局**：`gvpe-solver` 的 `ConstraintRow` 与 `gvpe-memory` 的 buffer 类型必须可被描述为扁平、可对齐的数组，使未来的 `gvpe-gpu` crate 能在不重设计的前提下消费它们。这是布局约束，不是已排期的交付项。参见 [[Memory-and-Layout]]。

## 延伸阅读

- [[Home]] —— 从这里开始
- [[Crates]] —— 12 个活跃 crate 详解
- [[Design-Principles]] —— 六条 binding 禁令
- [[FFI]] —— C ABI 边界
- [[Documentation-Index]] —— 仓库内完整设计文档集

## 来源文档

- [`docs/01_architecture/04_architecture.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/04_architecture.md)（GVPE-DOC-04）—— 本页主要来源
- [`docs/00_foundation/00_vision.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/00_foundation/00_vision.md)（GVPE-DOC-00）—— 三大空间、禁令、不变式
- [`Cargo.toml`](https://github.com/UlyssesLeoLee/Physis/blob/main/Cargo.toml) —— 活跃 workspace member 与保留 crate
