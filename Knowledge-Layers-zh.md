# 知识层（Knowledge Layers）

**语言：** [English](Knowledge-Layers) | 中文

本页记录 Physis / GVPE 的知识层：物理知识图谱、物理向量空间、物理编译器，以及预留的未来方向（3DGS、流体 / FEM、GPU）。这些层所承载的领域词汇见 [[Physics-Concepts-zh]]。

**请务必阅读状态标注。** 本页全部内容都是*设计基线*，不是已交付的产品。`03_graph_schema.md`、`21_graph_compiler_detailed_design.md`、`13_3dgs_future_design.md`、`24_fluid_fem_reservation_design.md` 与 `25_gpu_backend_detailed_design.md` 均标记为 `Draft`，且 `01_requirements.md` 把 Graph 与 Compiler 置于 MVP 运行期验收门之外。[状态矩阵](#状态矩阵)一节是本页的权威状态来源；下文每一节也都在行内单独标注了状态。

支配这一切的不变式，摘自 `00_vision.md` §0.5：

> 即使在 Graph、Vector、AI、3DGS 全部被禁用的极限情况下，Rust Runtime 单独存在时仍必须是一个完整、可独立运行、商用实时级、自研的物理引擎，并且必须可经 C ABI 被宿主游戏引擎调用。

这是 `GVPE-NFR-001`；`GVPE-NFR-002` 禁止以任何"豁免"绕过它。因此依赖方向严格单向，**Graph / Vector / AI → Compiler → Runtime**，并可用 `cargo tree` 机械验证（`AC-02`）。

## 三大空间与唯一的编译边界

`00_vision.md` §0.3 定义三大空间：Simulation Space 是数据平面（60–240 Hz，零或近零分配）；Vector Space 是推理辅助层（1–30 Hz 或事件触发，永不在 per-step 热路径上）；Graph Space 是控制与知识平面。检索把候选假说送入 Graph Space，而 Graph Space 只有经 Physics Compiler 才能抵达 Runtime。

`03_graph_schema.md` §3 把该边界写成显式约束：

```
FORBIDDEN:  Runtime → Cypher Query (or any live graph query at simulation time)
REQUIRED:   Graph → Physics Compiler → Compact Runtime Descriptor
```

Runtime 只消费 `Handle, ID, Index, Numeric Data, BitFlags, Aligned Buffer`。任何图节点类型、任何查询结果集，都**不得**直接或间接跨越进入运行期或求解器 crate。热路径内部出现 Cypher 或任何其他图查询语言调用属于**缺陷，不是风格问题**（`GVPE-GPH-003`）。

## 三类图永不合并

`03_graph_schema.md` §1 与 `GVPE-FR-005` 要求三类图严格分离：不共享存储、不共享查询表面、不允许跨图查询。

**A. 物理知识图谱（Physics Knowledge Graph）**——持久化、语义层级最高。后端为持久化图数据库或自研嵌入式存储，该决定由 `16_dependency_license.md` 裁决。其文档给出的形态是：`Entity` 具有 `HAS_MATERIAL → Material`、`HAS_PHASE → Phase`、`HAS_STATE → State`、`HAS_PROPERTY → Property`、`PARTICIPATES_IN → Process`、`INTERACTS_VIA → Interaction`、`EXISTS_IN → Field`、`CARRIES → Energy`、`GENERATES → Wave` 以及 `MODELED_BY → PhysicalModel` 等边。

**B. 运行时约束图（Runtime Constraint Graph）**——纯内存，每帧重建或增量更新，从不持久化。用途：连通分量 → 物理岛 → 约束分区 → 并行求解。它与知识图谱**不共享任何节点类型**：此处的 `Body` 句柄是运行期索引，不是 `Entity` 节点引用。

**C. 执行图（Execution Graph）**——任务 DAG `Apply Forces → Broad Phase → Narrow Phase → Contact Generation → Island Build → Constraint Solve → Integrate → CCD → Output`，不承载任何物理语义。它是调度器的 job graph（见 [[Parallelism-zh]]）。把它与 A 或 B 混为一谈，正是下文分类规则要防范的具体错误。

## 节点种类

`21_graph_compiler_detailed_design.md` §21.1 把本体 §1 清单编码为**闭枚举**，因此加入本体之外的节点类型会成为编译错误；同时把 §2 的判定规则从设计指南提升到类型层：

```rust
struct GraphStore {
    nodes: HashMap<NodeId, Node>,
    edges: HashMap<NodeId, Vec<Edge>>,                          // 邻接表, 以源节点为键
    property_index: HashMap<(NodeId, PropertyKind), NodeId>,    // Entity -> Property 快速查找
}
struct Node { id: NodeId, kind: NodeKind, attrs: HashMap<String, AttrValue> }
struct Edge { to: NodeId, relation: RelationKind, condition: Option<Condition> }

enum NodeKind {   // 与 02_physics_ontology.md §1 顶层本体 1:1 对齐
    Entity, Matter, Material, Phase, Property, State, Force, Interaction, Constraint, Field,
    Energy, Wave, Process, PhysicalLaw, ConstitutiveModel, ApproximationModel, SolverModel,
    BoundaryCondition, Observation, Experiment, Hypothesis, Simulation, SimulationState,
    PhysicsProfileNode, VectorDescriptor, Result,
}
```

注意命名：枚举变体是 `PhysicsProfileNode`，与作为 Graph → Runtime 交付形态的 `PhysicsProfile` POD 结构体相区分。以下为 `03_graph_schema.md` §5 的示意性节点 schema，该文档声明它们只展示意图而非完整 schema：

```cypher
(:Entity {id, name})
(:Material {id, name})
(:Property {id, kind: "YoungModulus", value, unit, range, confidence, source,
            measurement_method, estimation_method, timestamp, validity, uncertainty})
(:PhysicalModel {id, kind: "RigidBodyModel"})
(:PhysicsProfile {id, mass, density, inertia, friction, restitution, damping, stiffness,
                  compliance, viscosity, solver_type, solver_iterations,
                  collision_profile, approximation_level})
(:Observation {id, kind, source, timestamp, coordinate_system, confidence, noise,
               resolution, sampling_rate})
```

## 边沿种类

一条边为 `{ to: NodeId, relation: RelationKind, condition: Option<Condition> }`。关系词表来自 `02_physics_ontology.md` §22，且必须支持**条件**关系，而非一个裸分类法。36 条基础关系为：

```
IS_A, INSTANCE_OF, HAS_MATERIAL, HAS_PHASE, HAS_PROPERTY, HAS_STATE, HAS_ENERGY, EXISTS_IN,
ACTS_ON, INTERACTS_WITH, INTERACTS_VIA, PARTICIPATES_IN, UNDERGOES, GENERATES,
PROPAGATES_THROUGH, TRANSFERS_TO, CONVERTS_TO, DISSIPATES_TO, MODELED_BY, GOVERNED_BY,
SOLVED_BY, APPROXIMATED_BY, OBSERVED_BY, MEASURED_BY, ESTIMATED_BY, INFERRED_FROM,
VALIDATED_BY, DEPENDS_ON, CAUSES, RESULTS_IN, REQUIRES, ENABLES, SUPPRESSES,
INCREASES, DECREASES, AFFECTS
```

| 关系集合 | 关系 |
|---|---|
| 空间（面向 3DGS），§23 | `INSIDE`、`OUTSIDE`、`INTERSECTS`、`CONTACTS`、`ABOVE`、`BELOW`、`NEAR`、`FAR`、`ATTACHED_TO`、`CONTAINS`、`CONNECTED_TO` |
| 时间，§24 | `BEFORE`、`AFTER`、`DURING`、`STARTS_AT`、`ENDS_AT`、`PERSISTS_UNTIL`——适用于 `Observation`、`SimulationState`、`Process`、`Collision`、`Wave`、`PhaseTransition` |
| 相变，§3 | `MELTS_TO`、`EVAPORATES_TO`、`IONIZES_TO`、`FREEZES_TO`、`CONDENSES_TO`、`SUBLIMATES_TO` |
| 能量，§10 | `CONVERTS_TO`、`TRANSFERS_TO`、`DISSIPATES_TO`、`STORES`、`RELEASES`、`ABSORBS` |
| 假设 / 实验，§18 | `SUPPORTS`、`ASSUMES`、`TESTED_BY`、`MEASURES` |

边沿可携带可选的条件限定符，例如 `{relation: DECREASES, condition: "temperature > threshold"}`。`GVPE-GPH-002` 要求每一种因果 / 能流关系类型都能在 schema 中以条件形态表达。另需注意：§1.A 的图示中出现了两个**不在** §22 词表内的关系名——`CARRIES`（指向 `Energy`，而 §22 列的是 `HAS_ENERGY`）与 `PARTICIPATES_IN`（指向 `Process`，而 §13 用的是 `UNDERGOES`）；本页按原文如实转录，不做静默调和。

## 节点、属性与仅运行期数据

下表（`03_graph_schema.md` §2）是 Ontology Review 第 11 条规则的强制执行机制。

| 数据形态 | 归类位置 | 示例 |
|---|---|---|
| 高语义、高连接度，具备来源 / 置信度 / 历史等溯源信息 | **节点**（物理知识图谱） | 某次 `Experiment` 测得的 `YoungModulus` |
| 纯数值、低语义、高频变化 | **属性 / 状态存储**，非永久节点 | `position.x = 1.284` |
| 大规模逐帧仿真输出 | **运行期状态**——永不进入图谱 | — |

图谱同样不是时序仿真数据库：每帧数百万次 `State` 写入绝不能落入其中。Runtime State 仅存于内存；Simulation Snapshot 存为周期性二进制快照；Keyframe State 稀疏存储。只有 Semantic State（例如"刚体已停止"）与 Observation State（绑定到 `Observation` 节点）才是可入图的，且需满足条件。高频数据应进入二进制快照 / 时序存储 / 仿真缓存；图谱存储的是这些数据的**索引**或**摘要**，而不是数据本身。

## schema 必须支持的查询模式

`03_graph_schema.md` §6 列出三种，全部仅在编译期或工具期使用：按 kind 的 `Entity → Property` **直接查找**（编译器离线使用）；因果链重建的**受限遍历**，带显式 hop 数上限；以及**溯源遍历** `Result ← VALIDATED_BY ← Simulation ← TESTED_BY ← Hypothesis ← SUPPORTS ← Observation`。所列模式均不需要在仿真期进行无界多跳搜索。Schema 演化纪律：任何变更都必须说明触及 11 类 Ontology Review 中的哪几类；任何需要重新填充已提交 MVP 实例数据的变更即属**破坏性迁移**，必须显式标注，不得静默合入。

## 物理向量空间——仅设计

**状态：仅设计。当前 workspace 中不存在 `gvpe-vector` crate。** 设计在 `11_vector_design.md` 与 `22_vector_detailed_design.md` 中给出；嵌入维度、编码器架构与 ANN 索引技术均显式推迟到后续 spike。

- `PhysicsSignature` 是**多向量**的，绝不退化为单一未分化的 embedding（`GVPE-FR-006`），子签名包括 `MaterialSignature`、`MotionSignature`、`DeformationSignature`、`InteractionSignature`、`ContactSignature`、`EnergySignature`、`WaveSignature`、`FieldSignature`、`EnvironmentSignature`、`SolverSignature`。
- `ObservedPhysicsSignature` / `SimulatedPhysicsSignature` / `KnownPhysicsSignature` 必须在**类型层面**可区分，而非仅靠 tag 字段（`GVPE-VEC-002`），以防对不兼容来源的签名发生交叉比较。
- 提取绝不出现在 `step(dt)` 的同步链路上；检索以 1–30 Hz 或纯事件触发运行，**永不允许**每个物理 step 一次（`GVPE-VEC-001`）。
- 检索只提议，物理验证是最终仲裁：搜索返回候选，最终答案由物理闭环的 Comparison / Optimization 步裁定。
- `VectorIndex` 设计为对 `(EntityId, PhysicsSignature)` 条目的 flat-scan 实现，复杂度 O(N·k)，后续可替换为 ANN 结构而接口保持不变。

## 物理编译器——编译期把知识降为 POD

**状态：仅设计。当前 workspace 中不存在 `gvpe-compiler` crate**；编译器只以 trait 加算法的形式存在于设计文档中。按 `01_requirements.md` §11，它位于 MVP 运行期验收门之外。

`PhysicsProfile` 是 Graph / Vector / Compiler 交付给 Runtime 的**唯一**结构。`GVPE-FR-003` 要求其形态扁平、POD 友好，且**不得**包含图节点引用或向量句柄：

```
PhysicsProfile { mass, density, inertia, friction, restitution, damping, stiffness, compliance,
                 viscosity, solver_type, solver_iterations, collision_profile,
                 approximation_level }
```

该降级过程是单跳、离线的：

```rust
fn compile(store: &GraphStore, entity: NodeId) -> Result<PhysicsProfile, CompileError> {
    let material = follow_edge(store, entity, RelationKind::HasMaterial)
        .ok_or(CompileError::MissingRequiredEdge("HAS_MATERIAL"))?;
    let model = follow_edge(store, entity, RelationKind::ModeledBy)
        .ok_or(CompileError::MissingRequiredEdge("MODELED_BY"))?;
    let mass        = read_property_f32(store, material, PropertyKind::Mass)?;
    let density     = read_property_f32(store, material, PropertyKind::Density)?;
    let friction    = read_property_f32(store, material, PropertyKind::Friction).unwrap_or(DEFAULT_FRICTION);
    let restitution = read_property_f32(store, material, PropertyKind::Restitution).unwrap_or(DEFAULT_RESTITUTION);
    let solver_type = match node_kind_attr(store, model, "kind") {
        "RigidBodyModel" => SolverTypeId::SequentialImpulse,
        "PBDModel" | "XPBDModel" => SolverTypeId::Xpbd,
        other => return Err(CompileError::UnsupportedModel(other.to_string())),
    };
    Ok(PhysicsProfile { mass, density, friction, restitution, solver_type, /* ... */ ..Default::default() })
}
```

每个字段读取都经由 `read_property_f32`，其内部以 `max_depth = 1` 调用 `bounded_traverse`。因此编译器只做直接属性查找，**从不**执行无界图搜索——包括编译期在内。`CompileError::UnsupportedModel` 是"已注册定律 / 模型 / 求解器"追溯表在运行期的强制方式：声明了一个没有对应求解器条目的 `PhysicalModel` 会让编译显式失败，而不是静默产出无意义的 `PhysicsProfile`。`CompileError` 与 Runtime 侧的 `InitError` 是不同类型，把编译器 / 运行期边界固定在类型系统里（见 [[Error-Codes-zh]]）。设计中还规定了编译往返测试，断言编译产物与手构结果相等，这要求 `PhysicsProfile` 派生 `PartialEq`。

## 写入路径守卫与 ONT-ISS-001

`ONT-ISS-001`（严重度 Medium）记录：规则"永不 bulk 持久化 per-frame `State`"虽被陈述但未在代码中强制。设计用一个门槛守卫来关闭它，并规定了带硬深度上限的受限遍历，使查询函数中不存在无界深度代码路径，条件边在遍历中被求值：

```rust
fn write_state_batch(store: &mut GraphStore, states: &[StateWrite]) -> Result<(), GraphError> {
    if states.len() > BULK_STATE_WRITE_THRESHOLD {
        return Err(GraphError::BulkStateWriteRejected {
            count: states.len(), threshold: BULK_STATE_WRITE_THRESHOLD,
            hint: "per-frame State 属于 Runtime/Snapshot 存储, 而非 Graph — 见 03_graph_schema.md §4",
        });
    }
    for s in states { store.upsert_state_node(s)?; }
    Ok(())
}
```

**状态：该守卫规定于详细设计之中；应视为 `ONT-ISS-001` 在设计层面的关闭，而不是已验证的交付控制。**

## 后端选型

`16_dependency_license.md` 拥有后端存储的决定，而该决定**仍未落定**；没有任何生产级图 / 向量数据库被锁定（`NG4`、`OQ-02`). 已确定的是：`GraphStore` 使用 `HashMap` 后备实现，提供 O(1) 单点查询与 O(deg) 邻居查询——这是无论许可证审查结论如何都仍可使用的具体回退。图数据库作为核心依赖被**显式拒绝**（`neo4j-rs`、`memgraph`、`indradb`），依据 `GVPE-PROHIBIT-03`；`petgraph` 可作为离线工具或 dev-dep，但**不得**进入核心求解路径。向量数据库同样作为核心依赖被拒绝（`lancedb-rs`、`qdrant-client`、`milvus`、`pinecone`），依据 `GVPE-PROHIBIT-04`。物理引擎被 outright 拒绝（`rapier`、`bullet-rs`、`physx-rs`、`jolt-rs`、`box2d-rs`、`nphysics`、`parry`），依据 `GVPE-PROHIBIT-01` / `-02`；ML 与推理运行时依据 `-05` 被拒（`tch`、`candle-core`、`candle-nn`、`burn`、`ort`、`tract`）；不使用任何异步运行时（`tokio`、`async-std`、`smol`、`embassy`）。任何图 / 向量数据库在锁定前必须通过 `16_dependency_license.md` §2 的完整许可证矩阵（`GVPE-LIC-001`）。

## 3DGS 未来方向——Phase 2+，非 MVP

**状态：Phase 2+，显式排除在 MVP 之外（`NG2`），且显式不构成阻塞。** GVPE 自身不实现 3DGS 重建；`gvpe-3dgs` 将消费外部重建产出并产出 `Observation` 节点。`gvpe-3dgs` 与 `gvpe-inference` 均不存在为 crate。预期闭环**不需要任何新的本体节点类型**，这本身就是"无破坏性迁移"承诺对该扩展成立的证据：

```
Dynamic 3DGS → Temporal Feature → Motion Feature → Deformation Feature
    → ObservedPhysicsSignature → Vector Retrieval → Graph Hypothesis
    → Candidate PhysicsProfile → Rust Simulation → SimulatedPhysicsSignature
    → Error → Parameter Optimization
```

`gvpe-3dgs` 绝不直接接触运行期或求解器；其交互走与其他所有 Graph / Vector 消费者相同的、由编译器介导的边界。该设计中命名的全部模块在依赖图中都严格位于编译器之上，因此其缺失或不完整都不可能影响 `AC-01` / `AC-02` / `AC-03`。明确不规定项：具体优化算法、每次迭代送入仿真的检索候选数量、收敛判定准则——全部推迟到真实 Observation 数据出现之后。

## 流体与 FEM 预留——仅接口

**状态：仅接口预留，故意不实现（`NG1`）。** `24_fluid_fem_reservation_design.md` 为这个缺口划定边界，而不是留下沉默的缺位。预留的接口面为：`gvpe-shape` 中的 `ShapeDesc::FluidRegion { bounds: Aabb, kind: FluidKind }`，以及图谱侧的 `MechanicalBehaviorHint { RigidBody, Xpbd, Fluid, GeneralFem }`——后者是 `NodeKind::Entity` 上的属性值，而不是新的 `NodeKind` 变体。该预留接口在运行期不引入任何成本。

任何请求流体或通用 FEM 模型的图谱节点，都会在编译期以 `CompileError::UnsupportedModel("FluidBehavior")` 显式失败——与图谱作者笔误同一纪律，绝不静默退化为错误近似。该文档给出的、拒绝把二者塞入 `ConstraintRow` 的技术理由是：流体需要每子步重算邻域密度场并做压力投影，而通用 FEM 需要组装全局刚度矩阵并每步做稀疏线性求解——在数值结构上与 Sequential Impulse / XPBD 的局部"按行迭代"循环有根本差异。它还要求 CI 携带"本版本不交付流体 / FEM"的契约性提醒，防止未来贡献者把预留接口误读为承诺。

## GPU 后端方案——仅 trait

**状态：Phase N+，仅 trait 预留。不存在 `gvpe-gpu` crate；该设计不交付 compute shader 源码，`dispatch_solve` 未实现。** `NG3` 把 GPU compute 后端排除在 MVP 之外，同时要求架构上不得阻止其引入。预留接口面是单个 trait：运行期以 trait object 形式持有它，置于 Cargo feature `gpu-solver` 之后（默认关闭，关闭时零成本），且不依赖任何具体 Vulkan / D3D 类型：

```rust
trait GpuSolverBackend {
    fn upload_bodies(&mut self, states: &BodyStateSoA) -> GpuBufferHandle;
    fn upload_constraints(&mut self, rows: &[ConstraintRow]) -> GpuBufferHandle;
    fn dispatch_solve(&mut self, bodies: GpuBufferHandle, rows: GpuBufferHandle, iterations: u32);
    fn download_bodies(&mut self, handle: GpuBufferHandle, out: &mut BodyStateSoA);
}
```

该设计把"不妨碍 GPU 接入"论证为一次**审计**而非一句断言：`BodyStateSoA` 每个字段都已是扁平的、`#[repr(C)]` 可用的 `Vec`，不存在指针追踪或堆嵌套数据；唯一的非 GPU 原生元素是 `bool` 类型的 `sleeping` 字段，在上传时打包为 `u32`（0/1）、下载时解包。GPU 调度粒度是**物理岛**，复用 CPU 调度器已在使用的并行边界，而不是为 GPU 凭空发明新分区。GPU 宽相 / 窄相碰撞检测明确不在范围内。该设计新增的确定性规则：由于 GPU 浮点归约顺序与 CPU 不保证位一致，跨 GPU 厂商也不保证，**`Deterministic` 模式必须始终运行在 CPU 路径（`GpuSolverBackend::none()`）上；仅 `Fast` 模式可选用 GPU 后端。**

## 状态矩阵

| 层 | 现有 crate | 状态 |
|---|---|---|
| Simulation Space（引擎本体） | `gvpe-math`、`gvpe-core`、`gvpe-memory`、`gvpe-shape`、`gvpe-collision`、`gvpe-dynamics`、`gvpe-solver`、`gvpe-scheduler`、`gvpe-ffi` | **已实现**——可独立运行的引擎主体 |
| 测试支持 | `gvpe-mock`、`gvpe-it` | **已实现**——见 [[Testing-Strategy-zh]] |
| 物理知识图谱 | `gvpe-graph` | 作为 crate 存在，但**在 MVP 运行期验收门之外**；schema、store、遍历与写入守卫均为设计文档（`Draft`） |
| 物理编译器 | 无 | **仅设计**——`trait PhysicsCompiler` 加 `compile()` 降级逻辑；无 crate |
| 物理向量空间 | 无 | **仅设计**——签名与 `VectorIndex`；无 crate，ANN 推迟 |
| 3DGS / 推理 | 无 | **规划中，Phase 2+**，显式非 MVP 且不构成阻塞 |
| 流体 / FEM | 仅有 `gvpe-shape` 变体 | **仅预留 / 仅接口，未实现**（`NG1`） |
| GPU compute 后端 | 无 | **规划中，仅 trait**，feature `gpu-solver` 默认关闭，不在 MVP（`NG3`） |
| 本体 / 图谱 schema | — | **设计基线**；文档标记为 `Draft`；schema 完整性是一项需求，而非已交付的数据库 |

## 相关页面

[[Home-zh]] · [[Architecture-zh]] · [[Crates-zh]] · [[Design-Principles-zh]] · [[Physics-Concepts-zh]] · [[FFI-zh]] · [[Performance-zh]] · [[Roadmap-zh]] · [[Documentation-Index-zh]]

## 来源文档

- [`docs/01_architecture/03_graph_schema.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/03_graph_schema.md)——三类图、节点 / 属性 / 运行期数据分类、仅编译不查询的边界、查询模式、示意节点 schema
- [`docs/00_foundation/02_physics_ontology.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/00_foundation/02_physics_ontology.md)——上文 §22 关系词表及所列各关系集合
- [`docs/04_detailed_design/21_graph_compiler_detailed_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/21_graph_compiler_detailed_design.md)——`NodeKind` 闭枚举、`GraphStore`、受限遍历、写入守卫、`compile()` 降级、往返测试
- [`docs/00_foundation/00_vision.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/00_foundation/00_vision.md)——不变式、三大空间、禁令、签名族
- [`docs/00_foundation/01_requirements.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/00_foundation/01_requirements.md)——`GVPE-GPH-*` / `GVPE-VEC-*` / `GVPE-FR-003` / `GVPE-FR-005`、MVP 范围、非目标 `NG1`–`NG5`
- [`docs/05_future/13_3dgs_future_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/05_future/13_3dgs_future_design.md)——3DGS 反演闭环形态、模块边界、非阻塞保证
- [`docs/02_modules/24_fluid_fem_reservation_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/24_fluid_fem_reservation_design.md)——流体 / FEM 接口预留与显式非目标
- [`docs/04_detailed_design/25_gpu_backend_detailed_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/25_gpu_backend_detailed_design.md)——`GpuSolverBackend` trait、feature 门控、物理岛调度粒度、确定性规则
- [`docs/03_cross_cutting/26_tech_selection.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/03_cross_cutting/26_tech_selection.md)——技术选型、§18.13 显式拒绝清单、`NodeKind` / `VectorIndex` 数据形态
- [`docs/02_modules/11_vector_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/11_vector_design.md) 与 [`docs/02_modules/22_vector_detailed_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/22_vector_detailed_design.md)——多向量签名、类型级可区分性、`VectorIndex` flat scan
