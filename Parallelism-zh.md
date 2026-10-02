# 并行化

**语言：** [English](Parallelism) | 中文

Physis（GVPE）有一份并行的*设计*与一份单线程的*实现*。本页把两者清楚分开。
素材来自 `09_parallel_design.md`（DOC-09，并行设计）、`05_runtime_design.md`（DOC-05，
帧分解与确定性模式）以及已落地的 `gvpe-scheduler` crate 源码。
凡属"计划中"而非"已实现"之处，本页均如实标注。

相关页面：[[Architecture]]、[[Crates]]、[[Performance]]、[[Memory-and-Layout]]、
[[Collision-and-Solver]]、[[Roadmap]]、[[Design-Principles]]。

## 1. 物理岛：一切的单位

DOC-09 §6.1 定义并行单位的推导方式：

```
Runtime Constraint Graph → Connected Components → Physics Islands
```

每个岛独立求解 —— 帧内**无跨岛数据依赖**。
支撑该契约的是 `02_physics_ontology.md` §9：运行时约束不是图节点，
因此图永远不会向求解器交付跨岛依赖边。

物理岛同时具备四重身份（DOC-09 §6.1），这正是它成为正确抽象的原因：

- **sleeping 单位** —— 全 sleeping 的岛被整体跳过，而非逐 body 跳过；
- **并行单位** —— 岛被分配到独立调度 job；
- **工作分区单位** —— 每个岛是一段连续工作块；
- **负载均衡单位** —— 调度器按岛数量 / 大小分配。

## 2. Job DAG

DOC-09 §6.2 把执行图具体化：

```
BroadPhase → NarrowPhase[] → IslandBuild → SolveIsland[] → Integrate[]
```

`NarrowPhase[]`、`SolveIsland[]`、`Integrate[]` 是 per-island / per-pair 的 fan-out 点，
方括号精确标出调度器把工作分发到多线程的位置。
另两个阶段 —— `BroadPhase` 与 `IslandBuild` —— 不做 fan-out，
因为粗筛是全局的，而岛构建必须先完成，fan-out 才存在。

以上是并行 fan-out 视角。运行时设计（DOC-05 §5.5）给出更细的单帧分解：

```
Apply Forces → Broad Phase → Narrow Phase → Contact Generation
  → Island Build → Constraint Solve → Integrate → CCD → Output
```

其中 `Constraint Solve` 与 `Integrate` 在调度层面以岛为单位 fan-out（DOC-09 §9.2）。
各阶段预算另由 `14_performance_budget.md` 跟踪。

## 3. 调度器机制：设计方向

DOC-09 §6.3 列出研究方向：

- **工作窃取（work stealing）** —— 空闲线程从繁忙线程队列尾部"偷取"任务；
- **线程池 + 依赖计数器** —— job B 仅在 job A 的计数器归零后执行；
- **每线程 scratch 分配器** —— 每线程的 `FrameScratch` 独立，跨线程不共享 arena
  （与 [[Memory-and-Layout]] §3 配合）。

显式目标值得复述，因为它解释了整套策略：热路径任何结构上都不允许出现全局互斥锁。
选择岛级并行*正是因为*岛在帧内可证明彼此独立 —— 帧内岛之间无共享约束行。
因此整体上不需要细粒度锁，而不是尝试把细粒度锁做快。

## 4. MVP 实际交付

依 DOC-09 §6.4，MVP 范围是 `01_requirements.md` §11 定义的"基本多线程"：
跨简单线程池并行 `SolveIsland[]`。MVP 验收**不**要求工作窃取的复杂实现；
工作窃取与每线程 scratch 的精细化在设计中列为目标形态，明确**不是** MVP 门禁。

## 5. 已落地的 `gvpe-scheduler` 实际做了什么

该 crate 文档对这一点异常坦诚，设计与代码的界线值得原样呈现。

**四阶段抽象。** crate 暴露四阶段的 stage 级抽象，与 DOC-09 §6.2 的阶段名对齐：

```rust
pub enum StageKind { Predict, Collision, Solver, Integrate }
pub const ALL: [Self; 4] = [Self::Predict, Self::Collision, Self::Solver, Self::Integrate];

pub struct StageOutput {
    pub islands_processed: u32,
    pub islands_skipped: u32,   // sleeping / 空岛
    pub failed: bool,
}

pub trait Stage {
    fn kind(&self) -> StageKind;
    fn run(&mut self, islands: &[IslandHandle]) -> StageOutput;
}
```

四个阶段与帧的对应为：`Predict`（应用外力 / 重力 / 惯性预测）、
`Collision`（broad + narrow phase + contact manifold 生成）、
`Solver`（约束求解）、`Integrate`（位置 / 速度更新）。

**串行执行。** `Scheduler::run` 在调用线程上按固定顺序执行四个阶段。
它**不创建任何 OS 线程**，也**不维护依赖计数器** —— 因为顺序执行天然保证阶段依赖：

```rust
pub struct Scheduler {
    stages: [Option<Box<dyn Stage>>; 4],
    pool: SequentialPool,
}

pub fn run(&mut self, islands: &[IslandHandle]) -> Result<SchedulerStats, ScheduleError>;
```

`ScheduleError` 有两个变体：阶段报错时为 `StageFailed { kind }`，
会短路掉本帧剩余阶段，且**非事务性** —— 已应用到调用方 world 的输出无法回滚；
未安装某阶段时为 `MissingStage(StageKind)`。
`SchedulerStats` 累积 `total_islands_processed`、`total_islands_skipped`、
`stages_completed` 与 `stages_failed`。

`Scheduler::with_worker_count(n)` 只是把 worker 数记入配置，**不创建线程**；
`SequentialPool` 正是为此携带 `configured_workers`。

**`Stage` trait 是契约边界。** trait 上记载的 MVP 约束值得逐字阅读，
因为它们解释了升级路径为何廉价：

- **同步** —— `run` 返回时该阶段已全部完成（无 future / callback）；
- **单线程** —— trait 不要求 `Send` / `Sync`，因为 MVP 不创建工作线程；
- **无内部状态共享** —— 每个 stage 实例独立拥有自己的状态。

crate 明确指出：是否按 island fan-out 由*调用方*在自己的 stage 实现内决定。
这正是无需改动调度器即可加入真并行的机制。

**Job 句柄是占位。** `JobId` 自 1 起单调递增，0 保留为无效值；
`JobKind` 当前只有 `Stage(StageKind)` 一个变体；
`JobHandle` 是不透明的 `{ id, kind }` 对，附 `INVALID` 常量。
模块文档直白写明 MVP 不创建任何实际 job —— 所有句柄必须来自 `JobHandle::INVALID`，
而 `new_for_test` 构造器仅在 `cfg(test)` 下存在。
v0.4 起该句柄将承载依赖计数器与提交时间戳。

## 6. `JobDag` 与 `JobNode`：有名无实

仓库 README 与模块依赖矩阵都把 `JobDag` 与 `JobNode` 列为 `gvpe-scheduler` 的关键类型。
但**这两个类型在当前 crate 源码中并不存在** —— 调度器的公开面是
`Scheduler`、`Stage` / `StageKind` / `StageOutput`、`JobHandle` / `JobId` / `JobKind`
以及 pool 相关类型。
应把 `JobDag` / `JobNode` 视为"带依赖计数器的真实任务图"的预定名称，
而非已交付 API。本页刻意不为它们编写签名文档，因为无签名可依据。

## 7. Workspace 现状：三个并行相关 crate 中两个是预留

DOC-09 针对 `gvpe-island`（连通分量 → 物理岛）与 `gvpe-scheduler`（任务 DAG、工作窃取）撰写。
其中目前只有 `gvpe-scheduler` 是 workspace 成员。
workspace `Cargo.toml` 把 `crates/gvpe-constraint`、`crates/gvpe-island`、`crates/gvpe-runtime`
列为被注释掉的 member，其余预留 crate 同理，README 亦复述这一点。因此：

- **已实现：** `gvpe-scheduler` 的阶段抽象与串行四阶段驱动。
- **预留：** 产出调度器所需 `&[IslandHandle]` 的岛构建器（`gvpe-island`），
  以及 `gvpe-constraint` 与 `gvpe-runtime`。

因此 `Scheduler::run` 的调用方当前需自行准备 `island` 切片，
`Stage::run` 的文档对此有直接说明。

## 8. v0.4+ 演进方向（依 crate 自述）

文档计划是加入真并行，且接缝已就位：

- 引入真实 worker 后端 —— crate 点名 rayon、tokio、crossbeam 作为候选；
- 为 `Stage::run` 增加 `&mut WorkerPool` 参数以支持 island-level fan-out；
- 增加 `&mut FrameScratch` 参数以支持每线程 arena，与 DOC-09 §6.3 及
  [[Memory-and-Layout]] §3 配合；
- 维护真实的 `JobHandle` 依赖计数器图；
- 按 `ScheduleError` 决定阶段失败是短路返回还是记录后继续。

`WorkerPool`、`WorkerPoolBuilder` 与 `max_concurrent_stages` 已作为
trait + 顺序实现的脚手架存在，存在的目的正是让真实线程池落地时 API 边界不发生位移。

crate 同时维护一份显式的已知缺口清单：真并行推迟至 v0.4+；
job 调度为顺序执行、无工作窃取；阶段间并行可能性为**草案**且未实施；
criterion 性能基准未做；该 crate 的 miri 未做。

## 9. 确定性模式

DOC-05 §5.3 定义了决定仿真承诺多少顺序稳定性的枚举：

```rust
enum DeterminismMode { Fast, Deterministic }
```

| 关注点 | Fast Mode | Deterministic Mode |
|---|---|---|
| 浮点 | 平台默认，允许使用 FMA / fast-math | 固定求值顺序，禁止 FMA 重排 |
| SIMD | 允许按平台最优宽度向量化 | 固定宽度、固定顺序归约 |
| 线程顺序 | 物理岛求解无序 | 固定物理岛处理顺序 |
| 归约顺序 | 未指定 | 指定且经过测试 |
| 约束顺序 | 插入顺序，并行构建时可能变化 | 规范排序键，稳定 |
| 跨架构 | 不承诺 | 仅承诺同架构一致 |

MVP 完整实现 `Fast`。`Deterministic` 在架构上保留 —— 枚举与求解器顺序抽象均已存在 ——
但其完整保证**不是** MVP 验收门禁。
该结论显式登记为 `01_requirements.md` §14 的 OQ-01，而非静默延后，
对应需求为 GVPE-NFR-001。

这张表正是并行设计坚持岛独立的原因：在 `Fast` 模式下岛求解顺序无序，
因此横在并行构图与不可复现结果之间的唯一屏障，就是不存在跨岛共享状态。

## 10. 伪共享与布局

DOC-05 §5.2 把伪共享列为显式布局关注点，"特别是在调度器并行的物理岛之间"。
结合 Hot / Warm / Cold 分类，指南是：Hot 数据按 cache line 对齐并与调度器高频访问数据相邻打包；
Warm 数据空间允许时可与 Hot 共享 cache line；Cold 数据独立分配，永不与 Hot 交错。
DOC-09 §6.3 的每线程 `FrameScratch` 安排是分配器侧的对应手段。参见 [[Memory-and-Layout]]。

## 11. CCD 与调度的交互

CCD 是现有阶段内的*条件性 fan-out*，而非新的阶段类型（DOC-18 §18.5.3）。
它在主 integrate 之后执行，且只作用于 `needs_ccd` 选出的 body 子集 ——
即每帧位移超过 `shape_radius * CCD_TRAVEL_RATIO` 的 body。
设计刻意保持执行图形状不变，因此调度器无需新增阶段 kind 来承载它。
绝大多数 body 完全跳过，这正是常态开销低的原因。参见 [[Collision-and-Solver]]。

## 来源文档

- [docs/01_architecture/09_parallel_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/09_parallel_design.md) —— 物理岛、Job DAG、调度器研究方向、MVP 交付范围。
- [docs/01_architecture/05_runtime_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/05_runtime_design.md) —— 帧阶段分解、`DeterminismMode`、Hot/Warm/Cold 与伪共享、`GvpeContext` API。
- [docs/02_modules/18_joints_ccd_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/18_joints_ccd_design.md) —— CCD 作为现有阶段内的条件性 fan-out。
- [docs/04_detailed_design/60_module_dependency_matrix.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/60_module_dependency_matrix.md) —— crate 职责与 `JobDag` / `JobNode` 关键类型登记。
- [docs/01_architecture/03_graph_schema.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/03_graph_schema.md) —— DOC-09 所落地的运行时约束图（§1.B）与执行图（§1.C）。
- 已落地源码：[`crates/gvpe-scheduler/src/lib.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-scheduler/src/lib.rs)、[`crates/gvpe-scheduler/src/scheduler.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-scheduler/src/scheduler.rs)、[`crates/gvpe-scheduler/src/stage.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-scheduler/src/stage.rs)、[`crates/gvpe-scheduler/src/job.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-scheduler/src/job.rs)、[`Cargo.toml`](https://github.com/UlyssesLeoLee/Physis/blob/main/Cargo.toml)、[`README.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/README.md)。
