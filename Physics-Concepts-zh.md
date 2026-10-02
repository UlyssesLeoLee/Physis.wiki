# 物理概念（Physics Concepts）

**语言：** [English](Physics-Concepts) | 中文

本页是 Physis / GVPE（Graph-Governed Vector Physics Engine）的概念词汇层，给出项目文档所使用的领域术语，使 [[Crates]] 中的代码可以对照一套稳定的词汇来阅读。本页出现的每一个术语都转录自项目自身的需求与本体文档，没有为行文而新造任何词。

该本体是**设计基线文档集**（所有来源文档均标记为 `Draft`）。它定义引擎*可以*表达什么，并不意味着所列的每个概念背后都有一个正在运行的求解器——见[状态汇总](#状态汇总)。这些概念如何被存储、查询与编译，见 [[Knowledge-Layers-zh]]。

## 本词汇所服务的不变式

摘自 `docs/00_foundation/00_vision.md` §0.5——后续每个术语都依赖它，故原文引用：

> 即使在 Graph、Vector、AI、3DGS 全部被禁用的极限情况下，Rust Runtime 单独存在时仍必须是一个完整、可独立运行、商用实时级、自研的物理引擎，并且必须可经 C ABI 被宿主游戏引擎调用。

这是 `GVPE-NFR-001`，且 `GVPE-NFR-002` 禁止以任何"豁免"绕过它。因此本体服务于*知识 / 控制平面*（Graph Space），而绝不服务于逐帧数据平面；由于 `GVPE-PROHIBIT-03` 与 `-04`，没有任何本体术语会在热路径上被求值。六条 `GVPE-PROHIBIT-*` 对每份下游文档均具 binding 效力：

| ID | 禁令 |
|---|---|
| `GVPE-PROHIBIT-01` | 不得以第三方完整物理引擎作为核心 Runtime |
| `GVPE-PROHIBIT-02` | 不得对现有物理引擎进行薄包装后以自研名义呈现 |
| `GVPE-PROHIBIT-03` | 不得让任何图数据库执行实时物理求解 |
| `GVPE-PROHIBIT-04` | 不得让任何向量数据库进入 per-frame 热路径 |
| `GVPE-PROHIBIT-05` | 不得让任何 LLM / AI 替代基础数值物理 |
| `GVPE-PROHIBIT-06` | 不得为追求架构优雅而牺牲实时性能 |

引擎是可嵌入的库而非应用：不拥有窗口、不默认拥有主循环、不持有持久进程（`01_requirements.md` §4）。`GVPE-FR-001` 要求：无论 Graph 与 Vector 是否编译进来，相同 `PhysicsProfile` 输入必须产出**逐位一致**的结果。

## 三大空间

`00_vision.md` §0.3 将系统划分，依赖方向严格单向，Graph / Vector / AI → Compiler → Runtime。**Simulation Space** 是数据平面——Rust 原生、面向数据、缓存 / SIMD / 线程友好、零或近零分配，目标 60–240 Hz。**Vector Space** 是推理辅助层，承载多向量物理签名，调用频率为 1–30 Hz 或事件触发。**Graph Space** 是控制与知识平面，承载概念、属性、关系、因果、来源与置信度，仅在离线与编译期使用。见 [[Architecture-zh]] 与 [[Knowledge-Layers-zh]]。

## 顶层本体

`02_physics_ontology.md` §1 给出完整的顶层本体。全部内容都必须*存在于 schema 中*；MVP 阶段仅填充其中的一个子集（§26）。

```
Physics
├── Entity            ├── Field              ├── SolverModel
├── Matter             ├── Energy             ├── BoundaryCondition
├── Material           ├── Wave               ├── Observation
├── Phase               ├── Process            ├── Experiment
├── Property            ├── PhysicalLaw        ├── Hypothesis
├── State               ├── ConstitutiveModel  ├── Simulation
├── Force               ├── ApproximationModel ├── SimulationState
├── Interaction         ├── PhysicsProfile     ├── Constraint
└── VectorDescriptor    └── Result
```

存储层把这份清单编码为**闭枚举**，因此加入本体之外的节点类型会成为编译错误，而非评审意见（`21_graph_compiler_detailed_design.md` §21.1）。完整的节点种类清单、其存储形态与边沿词表见 [[Knowledge-Layers-zh]]。

## 某物*是什么* / *处于何种状态* / *表现如何*

本体的第一个编辑动作是一次三分法，而多数物理 API 会把三者压平。

| 概念 | 回答的问题 | 取值 |
|---|---|---|
| `Matter` | 某物**是什么** | `SolidMatter`、`LiquidMatter`、`GasMatter`、`PlasmaMatter`、`PorousMatter`、`GranularMatter`、`CompositeMatter`、`MultiphaseMatter` |
| `Phase` | 它**当前处于**何种状态 | `Solid`、`Liquid`、`Gas`、`Plasma`、`Supercritical`、`GranularState`、`MultiphaseState`、`MixedPhase` |
| `MechanicalBehavior` | 它在**力学上如何表现** | `Rigid`、`Elastic`、`Plastic`、`ElastoPlastic`、`Viscoelastic`、`Hyperelastic`、`Brittle`、`Ductile`、`SoftBody`、`Cloth`、`Membrane`、`Rope`、`Rod`、`Shell`、`Continuum`、`GranularBehavior` |

**binding 本体规则**：`Solid` / `Liquid` / `Gas` 是 *Phase*，不是 `Matter` 的子类型。`Water HAS_PHASE Liquid` 是正确的；`Water IS_A LiquidMatter` 把对象与对象的当前状态混为一谈，会被 Ontology Review 拒绝。

相变（PhaseTransition）拥有自己的词表——`MELTS_TO`、`EVAPORATES_TO`、`IONIZES_TO`、`FREEZES_TO`、`CONDENSES_TO`、`SUBLIMATES_TO`——每一种都可由上下文性的 `Temperature`、`Pressure`、`Energy`、`Rate`、`BoundaryCondition` 或 `Material` 作为**条件关系**限定，而非无条件边。一个实体**可以**被多种行为同时建模（`Steel` 既可建模为刚体，也可建模为弹塑性固体）；该选择属于 `PhysicalModel` / `ApproximationModel` 决策，而不是关于 Steel 本身的本体事实。

## `Property` 与 `State`——最关键的区分

| | `Property` | `State` |
|---|---|---|
| 定义 | 实体**特征性拥有**什么 | 实体**当前所是**什么 |
| 时间尺度 | 耐久 | 带时间索引的快照（`State@t0`、`State@t1` …） |
| 列出取值 | 见下表 | `Position`、`Rotation`、`LinearVelocity`、`AngularVelocity`、`Acceleration`、`ForceState`、`Momentum`、`AngularMomentum`、`Temperature`、`Pressure`、`Density`、`Stress`、`Strain`、`Deformation`、`PhaseState`、`EnergyState`、`ChargeState` |

`Property` 取值按下表分类，但节点 / 边判定规则**逐 property 适用，不按类别适用**（§5）：一个被测量、被来源标注、可跨实体复用的 property（例如某次 `Experiment` 测得的特定 `YoungModulus`）**是**节点；而为一次仿真烘焙进 `PhysicsProfile` 的 property 值**不**单独 node-ify。

| 类别 | Properties |
|---|---|
| Mass | `Mass`、`Density`、`CenterOfMass`、`InertiaTensor` |
| Mechanical | `YoungModulus`、`PoissonRatio`、`ShearModulus`、`BulkModulus`、`Hardness`、`YieldStrength`、`Toughness`、`Stiffness`、`Compliance`、`Damping`、`Friction`、`Restitution`、`Viscosity`、`SurfaceTension` |
| Thermal | `Temperature`、`HeatCapacity`、`ThermalConductivity`、`ThermalExpansion` |
| Fluid | `Pressure`、`Viscosity`、`Compressibility`、`FlowRate`、`Density`、`SurfaceTension` |
| Electromagnetic | `Charge`、`Conductivity`、`Permittivity`、`Permeability` |

把逐帧 `Position` 与耐久 `Property` 混为一谈属于评审失败项，这也正是 raw per-frame `State` 永远不能被 bulk 持久化进图谱的本体论依据。另需注意：来源文档中未定义 "collider" 这一概念——接触在运行期侧表达为运行时约束图中的 `Constraint` 行，在知识侧表达为 `Interaction: Collision | Contact | ...` 与 `Constraint: ContactConstraint | ...`。

## 力、相互作用、过程

| 概念 | 元数 | 取值 |
|---|---|---|
| `Force` | 作用**于**某实体 | `Gravity`、`ContactForce`、`FrictionForce`、`ElasticForce`、`DragForce`、`BuoyancyForce`、`PressureForce`、`ElectromagneticForce`、`SpringForce`、`UserAppliedForce` |
| `Interaction` | 实体**之间**发生（二元 / 多实体） | `Collision`、`Contact`、`Friction`、`Adhesion`、`Cohesion`、`Drag`、`Buoyancy`、`HeatTransfer`、`Radiation`、`ElectromagneticInteraction`、`FluidStructureInteraction`、`ParticleInteraction` |
| `Process` | **单个**实体随时间所发生 | `Motion`、`Collision`、`Deformation`、`Flow`、`Oscillation`、`Vibration`、`Diffusion`、`Fracture`、`Compression`、`Expansion`、`Melting`、`Freezing`、`Evaporation`、`Condensation`、`HeatTransfer`、`PhaseTransition`、`WavePropagation`、`EnergyTransfer`、`Dissipation` |

`Force ACTS_ON Entity`；`Entity UNDERGOES Process`。把 `Process` 与 `Interaction` 混为一谈属于评审失败项：`Melting` 是某 `Entity` **经历**的 `Process`，而不是两个实体之间的 `Interaction`。

## 能量、波、场

- **`Energy`**——`KineticEnergy`、`GravitationalPotentialEnergy`、`ElasticPotentialEnergy`、`ThermalEnergy`、`InternalEnergy`、`ElectromagneticEnergy`、`ChemicalEnergy`、`AcousticEnergy`，关系为 `CONVERTS_TO`、`TRANSFERS_TO`、`DISSIPATES_TO`、`STORES`、`RELEASES`、`ABSORBS`。Energy 永远不是 `Matter` 的子类型，也永远不是 `Entity`，它是自身的一类节点。
- **`Wave`**——`MechanicalWave`、`AcousticWave`、`ElectromagneticWave`、`SurfaceWave`、`PressureWave`、`ShockWave`、`ElasticWave`，属性为 frequency、wavelength、amplitude、phase、direction、propagation speed、attenuation、energy flux、polarization；关系为 `PROPAGATES_THROUGH`、`GENERATED_BY`、`REFLECTED_BY`、`REFRACTED_BY`、`ABSORBED_BY`、`SCATTERED_BY`、`CARRIES_ENERGY`。波是**传播中的扰动**，与传播介质**关联**而非等同。
- **`Field`**——`GravitationalField`、`ElectromagneticField`、`PressureField`、`VelocityField`、`TemperatureField`、`DensityField`、`AcousticField`、`StressField`、`StrainField`，类别为 `ScalarField` / `VectorField` / `TensorField`；`Field EXISTS_IN` / `ACTS_ON` `Entity`。Field 是空间上的连续物理量；Force 是某具体 `Entity` 因"身处该 Field 中"而**实际承受**的量。

## 约束——知识侧为语义，数值在运行期

本体定义的是约束的*类型*，而非被求解的那一行：`ContactConstraint`、`DistanceConstraint`、`JointConstraint`、`FixedConstraint`、`HingeConstraint`、`SliderConstraint`、`VolumeConstraint`、`StretchConstraint`、`BendingConstraint`、`AttachmentConstraint`、`BoundaryConstraint`。`GVPE-ONT-006` 将此定为 binding：数值化的运行时约束行**只**存在于运行时约束图中，任何把图 `Constraint` 节点当作可直接求解条目的代码路径都属缺陷。图节点描述类型与语义，数值行必须经编译器产生（`GVPE-FR-003`）——见 [[Knowledge-Layers-zh]]。

## 定律、模型、近似——以及它们的 LOD 消费者

| 概念 | 含义 | 取值 |
|---|---|---|
| `PhysicalLaw` | 已知物理定律——**知识，而非实现义务** | `NewtonLaw`、`ConservationOfMomentum`、`ConservationOfEnergy`、`HookeLaw`、`CoulombFriction`、`NavierStokes`、`HeatEquation`、`WaveEquation`、`MaxwellEquation`、`ConstitutiveLaw` |
| `PhysicalModel` | 实体在计算上如何被近似 | `RigidBodyModel`、`ParticleModel`、`SpringMassModel`、`PBDModel`、`XPBDModel`、`ElasticSolidModel`、`PlasticModel`、`FEMModel`、`FluidModel`、`IncompressibleFluidModel`、`CompressibleFluidModel`、`ShellModel`、`ReducedOrderModel` |
| `ApproximationModel` | 精度 / 性能取舍 | `FullModel`、`ReducedModel`、`SimplifiedModel`、`ProxyModel`、`LODModel` |

`GVPE-ONT-007`：`PhysicalLaw` 节点的**存在**并不**意味着 Runtime 实现了该定律；"已注册定律 vs 已实现定律"的对应关系另行跟踪。同理，`PhysicalModel` 与对它做数值求解的 `Solver` 是不同节点——`XPBDModel SOLVED_BY XpbdSolver` 才是正确形态。`PhysicsLOD` 消费模型与近似层级——`LOD0 Full Simulation`、`LOD1 Reduced Simulation`、`LOD2 Approximation`、`LOD3 Cached Behavior`、`LOD4 Static`——其选择输入为距离、屏幕重要性、交互重要性、仿真预算、观测置信度与玩法重要性。**MVP 仅实现 LOD0**；其余描述符槽位已预留（`GVPE-FR-007`）。

## 证据、假设、仿真

- **`Observation`**——`CameraObservation`、`VideoObservation`、`3DGSObservation`、`SensorObservation`、`SimulationObservation`、`ManualObservation`、`MeasurementObservation`；每条记录 `source`、`timestamp`、`coordinate_system`、`confidence`、`noise`、`resolution`、`sampling_rate`。Observation 是**关于**现实的证据，不是现实本身；未经 `Hypothesis` / `Experiment` 来源链，它不能写入 `State` / `Property`。
- **`Experiment`**——连接 `Material`、`Property`、`Observation`、`BoundaryCondition`、`Result`；例如 `Experiment MEASURES YoungModulus`。
- **`Hypothesis`**——`Observation SUPPORTS Hypothesis`；`Hypothesis ASSUMES Material` / `PhysicsProfile`；`Hypothesis TESTED_BY Simulation`。
- **`Simulation`**——`Simulation USES PhysicalModel` / `PhysicsProfile`；`Simulation PRODUCES SimulationState`。

## 关系词表

本体的关系清单是**词表**而非分类法，它必须能承载**条件**关系：

```
IS_A, INSTANCE_OF, HAS_MATERIAL, HAS_PHASE, HAS_PROPERTY, HAS_STATE, HAS_ENERGY, EXISTS_IN,
ACTS_ON, INTERACTS_WITH, INTERACTS_VIA, PARTICIPATES_IN, UNDERGOES, GENERATES,
PROPAGATES_THROUGH, TRANSFERS_TO, CONVERTS_TO, DISSIPATES_TO, MODELED_BY, GOVERNED_BY,
SOLVED_BY, APPROXIMATED_BY, OBSERVED_BY, MEASURED_BY, ESTIMATED_BY, INFERRED_FROM,
VALIDATED_BY, DEPENDS_ON, CAUSES, RESULTS_IN, REQUIRES, ENABLES, SUPPRESSES,
INCREASES, DECREASES, AFFECTS
```

**空间**关系（面向 3DGS）为 `INSIDE`、`OUTSIDE`、`INTERSECTS`、`CONTACTS`、`ABOVE`、`BELOW`、`NEAR`、`FAR`、`ATTACHED_TO`、`CONTAINS`、`CONNECTED_TO`。**时间**关系适用于 `Observation`、`SimulationState`、`Process`、`Collision`、`Wave` 与 `PhaseTransition`，为 `BEFORE`、`AFTER`、`DURING`、`STARTS_AT`、`ENDS_AT`、`PERSISTS_UNTIL`。**条件示例**为 `HigherTemperature DECREASES Viscosity`——该关系由单调依赖限定，**非**无条件边。

## 物理因果链

整个本体之所以存在的理由，是要支撑这条链；§25 给出的工作示例如下：

```
Cause → Process → StateChange → EnergyTransfer → ObservableEffect

ExternalForce --CAUSES--> Acceleration --CAUSES--> VelocityChange --CAUSES--> Collision
  --GENERATES--> Deformation --STORES--> ElasticEnergy --RELEASES--> KineticEnergy
  --GENERATES--> SoundWave
```

`AC-ONT-03` 把它变成一项测试：若某个真实场景无法被表达为一条**不断裂**的链，则关系词表不完备，并触发 `ONT-ISS`。

## MVP 实例范围

`02_physics_ontology.md` §26 只限定*实例填充*——schema 本身不被缩减。

| MVP 填充 | schema 存在但 MVP 不填充 |
|---|---|
| `Entity`、`Material`、`Phase`、`Property`（子集）、`PhysicalModel`（仅 `RigidBodyModel`）、`Solver`、`PhysicsProfile`、`Simulation`、`Observation`（仅 `SimulationObservation`） | `Energy`、`Wave`、`Field`、`Process`、`PhysicalLaw`、`BoundaryCondition`、`Experiment`、`Hypothesis`、`MechanicalBehavior` 的大部分 |

未填充部分必须能以**零实例**通过 schema validator，且后续填充时不需要任何 schema 变更——这正是"不得要求破坏性迁移"的可测试含义（`GVPE-ONT-005`）。

## 在真实游戏场景中读懂本体

`33_typical_game_scenarios.md` 是面向集成方的必跑场景库，它以**运行期**术语而非本体术语写成。下表是一份**对照辅助**：左列为场景文档原词，右列为上文刚定义的本层术语。来源文档本身并未断言这些配对。场景分级为 L1（任何 MVP release 必跑）、L2（性能 / 集成测试必跑）与 L3（可选）。

| 场景（33_typical_game_scenarios.md） | 本体词汇 |
|---|---|
| Single Sphere Drop，1 个 body 从 10 m 落下 | `Entity` + `State{Position, LinearVelocity}`；`Force: Gravity` |
| Box Stack，10 个 body，稳定 5 秒 | `Material`、`Property{Friction}`；`MechanicalBehavior: Rigid`；`PhysicalModel: RigidBodyModel` |
| Sphere Pile，500 个 body，broad phase 剪枝 | `Interaction: Collision`、`Property: Density` |
| Jointed Pendulum，hinge joint | `Constraint: HingeConstraint`——语义节点；数值行仅存在于运行期 |
| Sleeping Validation，1000 个 body | 随时间变化的 `State`——运行期关注点，**刻意不**作为图谱状态 |
| Tower of Pisa / Bullet Through Wall | `Property{Friction, Restitution}`、`Force: ContactForce`；`Interaction` 与 `Process: Collision` |
| Rope Bridge，100 段 | `MechanicalBehavior: Rope`；`PhysicalModel: XPBDModel` |
| Character Ragdoll，~15 段 + ~14 joint | `Constraint: JointConstraint`、`MechanicalBehavior: SoftBody` |
| Newton Cradle，动量守恒 | `PhysicalLaw: ConservationOfMomentum`——定律 ≠ 已实现 |
| Destruction、soft body、cloth、vehicle | `Process: Fracture`；`MechanicalBehavior: SoftBody` / `Cloth`——按场景文档属 **post-MVP / Gen 2** |

## Ontology Review：十一类概念混淆

在本基线被接受之前，必须逐项检查 11 类混淆；`AC-04` 禁止残留任何 High 严重度的 `ONT-ISS-*`。

| # | 混淆项 | 区分位置 |
|---|---|---|
| 1 | 将 Solid / Liquid / Gas 误用为对象分类 | §2 |
| 2 | `Phase` 与 `Material` | §2 / §3 |
| 3 | `Energy` 误作 `Matter` | §10 |
| 4 | `Wave` 误作 `Entity` | §11 |
| 5 | `Field` 与 `Force` | §12 |
| 6 | `State` 与 `Property` | §6 |
| 7 | `Process` 与 `Interaction` | §8 / §13 |
| 8 | `Law` 与 `Model` | §14 |
| 9 | `Model` 与 `Solver` | §15 |
| 10 | `Observation` 与现实 | §18 |
| 11 | 图 `Node` 与运行期 `State` | §6 / §9——登记为 **`ONT-ISS-001`**，严重度 Medium，在设计文档阶段 |

`ONT-ISS-001` 记录：第 11 条规则在本体中表述正确，但在本体文档撰写时尚未在**代码中强制**；为关闭它而设计的写入路径守卫见 [[Knowledge-Layers-zh]]。

## 状态汇总

| 概念分组 | 状态 |
|---|---|
| `Entity`、`Material`、`Phase`、`Property` 子集、`RigidBodyModel`、`PhysicsProfile`、`Simulation`、`SimulationObservation` | 属 MVP 的 schema 与实例范围；运行期已在 Rust crates 中实现——见 [[Crates-zh]] |
| `Energy`、`Wave`、`Field`、`Process`、`PhysicalLaw`、`BoundaryCondition`、`Experiment`、`Hypothesis`、大部分 `MechanicalBehavior` | **schema 存在，实例不填充。**不隐含任何运行中的求解器 |
| `FEMModel`、`FluidModel`、cloth 与 soft body | **仅预留 / 仅接口，未实现**——见 [[Knowledge-Layers-zh]] |
| 本体 schema 本身 | 设计基线；来源文档标记为 `Draft`；非代码产物 |

## 相关页面

[[Home-zh]] · [[Architecture-zh]] · [[Crates-zh]] · [[Design-Principles-zh]] · [[Knowledge-Layers-zh]] · [[Collision-and-Solver-zh]] · [[FFI-zh]] · [[Roadmap-zh]] · [[Documentation-Index-zh]]

## 来源文档

- [`docs/00_foundation/02_physics_ontology.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/00_foundation/02_physics_ontology.md)——本页每个本体术语、规则、关系与实例范围声明的主要来源
- [`docs/00_foundation/00_vision.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/00_foundation/00_vision.md)——不变式、六条禁令、三大空间、签名族
- [`docs/00_foundation/01_requirements.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/00_foundation/01_requirements.md)——`GVPE-FR-*` / `GVPE-NFR-*` / `GVPE-ONT-*` 编号、MVP 范围、非目标 `NG1`–`NG5`
- [`docs/06_process/33_typical_game_scenarios.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/06_process/33_typical_game_scenarios.md)——L1/L2/L3 场景库与性能基线
- [`docs/01_architecture/03_graph_schema.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/03_graph_schema.md)——运行时约束图；`Body` 句柄与 `Entity` 节点的区别
- [`docs/04_detailed_design/21_graph_compiler_detailed_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/21_graph_compiler_detailed_design.md)——作为 §1 类型层强化的 `NodeKind` 闭枚举
