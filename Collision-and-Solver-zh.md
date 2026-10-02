# 碰撞与求解器

**语言：** [English](Collision-and-Solver) | 中文

本页覆盖碰撞流水线与刚体约束求解器：粗筛、精筛、形状描述、顺序冲量求解器、warm-start、摩擦、睡眠、数值守卫与退化情形。素材来自 `06_collision_design.md`（DOC-06）、`07_solver_design.md`（DOC-07）、`20_shape_advanced_design.md`（DOC-20）与 `21_shape_basic_design.md`（DOC-21）以及已落地的 crate 源码 —— 并明确标出二者不一致之处。

相关页面：[[Architecture]]、[[Crates]]、[[Physics-Concepts]]、[[Memory-and-Layout]]、[[Parallelism]]、[[Error-Codes]]、[[Testing-Strategy]]。

## 1. 流水线形态与绑定规则

```
Broad Phase → Narrow Phase → ContactManifold → gvpe-constraint 行 → 求解器
```

管辖输出侧的根本规则来自 `02_physics_ontology.md` §9：精筛产出的 `ContactManifold` 是**运行时约束**，绝不是图的 `Constraint` 节点。DOC-06 §7.1 把这一点重述为硬契约 —— 流形只喂入求解器的 `ContactConstraint` 行，不流向别处。

## 2. 粗筛：SAP，封装在单函数接口之后

DOC-06 §6.1 列出候选与依据：SAP 适合帧间运动大致连贯，且是"从零自研实现正确性风险最低"者，故为 MVP 首选；Dynamic AABB Tree 是强力次选；BVH 因构建更复杂暂缓；Spatial Hash 暂缓，如 MVP 场景网格化则重新评估。DOC-06 §7.2 随后固定整个对外接口，使算法可在不触碰 constraint / solver crate 的前提下替换：

```rust
fn broad_phase(bodies: &[Aabb]) -> Vec<(BodyIndex, BodyIndex)>
```

已落地的 `gvpe-collision` 与该签名一致，并定义 `pub type BodyIndex = u32`。其 SAP 沿 X 轴一维扫掠，再做三维二次检查：收集 `(idx, min_x, max_x)` 三元组并按 `min_x` 升序排序，维护 active list 并保留 `max_x >= new.min_x` 的条目，做三维重叠测试，输出所有 `i < j` 的 `(i, j)` 对。排序 `O(n log n)`；sweep 最坏 `O(n^2)`（全重叠场景），运动连贯时接近 `O(n + k)`，其中 `k` 为实际重叠对数。边界行为：body 数少于 2 返回空 `Vec`；退化 AABB（任一分量 `min > max`）仍按保守选择参与重叠判定，调用方应保证 `min <= max`。调用之间无增量状态，每帧重建索引；增量式 SAP 属 v0.8+ 项，且不改变该函数语义。

DOC-20 §20.5 补上 mesh / heightfield 形状对粗筛的隐含影响：这些形状几乎都是静态 body，而 SAP 的 insertion sort 本就不重排零速度条目 —— 显式点明，是为了让该交互是明确设计而非偶然结果。

## 3. 精筛：设计中的算法

DOC-06 §6.3 固定了分工：**SAT**（分离轴定理）是 MVP 内 Box-Box、Box-Plane、Sphere-Box 的主选算法；**GJK** 为凸包支持保留，post-MVP；**EPA** 保留，与 GJK 配对在凸包落地后计算穿透深度。MVP 形状子集为 Sphere、Box、Plane；Capsule、Convex Hull、Triangle Mesh、Heightfield、Compound 为预留项（DOC-06 §6.2）。

DOC-20 §20.1 用 `Arc` 共享不可变重资产，为 `ShapeDesc` 扩展五个变体：

```rust
enum ShapeDesc {
    Sphere { radius: f32 },
    Box3 { half_extents: [f32; 3] },
    Plane { normal: [f32; 3], offset: f32 },
    Capsule { radius: f32, half_height: f32 },
    ConvexHull { points: Arc< [f32; 3] > },
    TriangleMesh { vertices: Arc< [f32; 3] >, indices: Arc<[u32]>, bvh: Arc<MeshBvh> },
    Heightfield { heights: Arc<[f32]>, width: u32, depth: u32, cell_size: f32 },
    Compound { children: Vec<(Transform, Box<ShapeDesc>)> },
}
```

此处使用 `Arc` 与 [[Memory-and-Layout]] 的热路径纪律绑定：`Arc` 的 clone 本身不在热路径上（形状不逐帧变化），热路径上仅*针对*它们的碰撞查询。

算法侧的抽象是 `SupportFn`，正是它让 GJK 与形状种类无关 —— 新增凸原语只需增加 `SupportFn` 实现，而不必修改 GJK 循环：

```rust
trait SupportFn { fn support(&self, direction: [f32; 3]) -> [f32; 3]; }
```

GJK 在 Minkowski 空间中迭代单纯形，达到 `GJK_MAX_ITERATIONS` 时保守 bail-out，返回 `NoOverlap` 而非报告一个自己并不确定的穿透。EPA 随后从重叠单纯形扩展多面体，当扩展量低于 `EPA_TOLERANCE` 时终止并由最近面构造流形；GJK 典型收敛为 3–7 次迭代（DOC-20 §9）。DOC-20 §20.4 展示的派发是*扩展*而非替换 SAT 快路径：sphere-sphere 走解析闭式（最廉价的精确情形）；mesh 与 heightfield 走 BVH / 网格单元加速的逐元素 GJK/EPA；compound 递归子形状并联合流形；其余落到 GJK+EPA 凸对路径。

## 4. 形状描述与 `Shape` trait

DOC-21 §5.1 将 `gvpe-shape` 定义为五个具名结构体，不做 enum 包装 —— `Sphere { radius }`、`Box3 { half_extents }`（名字带 3 后缀避开 `box` 关键字）、`Capsule { radius, half_height }`（轴向 = +Y）、`Plane { normal, offset }`（无限半空间）、`ConvexHull { points: Arc<[Vec3]> }`。不用 enum 的理由：`Shape` 本身已是 vtable 分派，而 enum tag 与 `Arc<dyn Shape>` 同为 8 字节，再包一层属冗余。

```rust
pub trait Shape: Debug + Send + Sync {
    fn shape_type(&self) -> ShapeType;
    fn local_aabb(&self) -> Aabb;
}
```

两条约束值得强调。其一，trait 只暴露**局部** AABB，不暴露世界 AABB —— 后者需要 `Transform`，属于 `gvpe-core` / `gvpe-collision` 的关注，这使 `gvpe-shape` 不依赖 `gvpe-core`。其二，trait 要求 `Send + Sync`，因为多线程粗筛会共享同一个 `ShapeHandle`。`ShapeHandle(pub(crate) Arc<dyn Shape>)` 克隆廉价、支持多 body 共享同一份解析资产、最后一个引用 drop 时自动释放，其 `strong_count()` 主要供测试断言资产共享，而非业务逻辑。各形状局部 AABB（DOC-21 §5.5）：球为对称 `±r` 立方；盒为 `±half_extents`；胶囊 x/z 为 `±r`、y 为 `±(h + r)`；凸包为 `Aabb::from_points(points)`。

`Plane` 是特例。无限半空间没有有限 AABB，MVP 的工程做法是返回保守的 `[-1e6, +1e6]` 立方（DOC-21 §5.6）。取舍被明确写出：粗筛不会因 AABB 退化而漏检（保守 = 不漏报），但会引入虚假候选对，再由精筛过滤。未来可改用 `Option<Aabb>` 或单独的 `InfiniteShape` 接口。

`ConvexHull::new(Arc<[Vec3]>) -> Result<Self, ConvexError>` 对点数少于 4 拒收，返回 `ConvexError::TooFewPoints(n)`。完整凸性校验 —— 半空间交集 / QHull / quickhull —— MVP **不做**：该 crate 假定输入已凸，只作存储；若将来需要自研，incremental 因数值稳定性最优被列为首选，代价是平均 O(n²)。其余构造器（`Sphere::new` / `Box3::new` / `Capsule::new` / `Plane::new`）永不失败；`Plane` 不归一化 `normal` —— 由调用方保证。

## 5. 已落地代码与设计文档的差异

这是同时阅读源码与文档时最重要的一节。`gvpe-collision` crate 根在自己的 `KNOWN_GAPS` 表中记录了该偏差：

| 维度 | design doc MVP 选型 | 已落地 v0.7 | 备注 |
|---|---|---|---|
| 精筛算法 | SAT（DOC-06 §6.3） | **GJK + EPA** | brief 显式要求 GJK+EPA；SAT 留 v0.8 |
| Plane 形状 | MVP（DOC-06 §6.2） | **跳过** | Plane 非闭合，GJK 不适用；post-MVP 用半空间测试 |
| Convex Hull | post-MVP（DOC-06 §6.2） | **v0.7 落地** | point cloud → 隐式凸包 |
| 多点流形 | — | **单点** | DOC-06 §7.1 用 `SmallVec<[ContactPoint; 4]>`；v0.7 用 `Vec` |

另有两项已记录缺口：`gvpe-memory` 暂未实际消费（broad / narrow 内部用 `Vec` 暂存，`Arena` / `Pool` 集成待后续）；以及尚未与 `gvpe-core::ShapeDesc` 桥接 —— 本 crate 自有 `Shape` 枚举，因为它需要 OBB 旋转与凸包点云，而 `gvpe-core::ShapeDesc` 不含这些。已落地的接触类型为 `ContactPoint { position: Vec3, normal: Vec3, penetration: f32 }` 与 `ContactManifold { body_a: BodyHandle, body_b: BodyHandle, points: Vec<ContactPoint> }`，其中 `normal` 为由 A 指向 B 的单位长度世界空间法向，`penetration >= 0`，正值表示重叠。

## 6. 求解器：唯一行格式、warm-start 与求解循环

DOC-07 §6.1 是核心抽象：所有约束类型 —— 接触约束、摩擦行、未来的关节约束 —— 统一为单一 `ConstraintRow`，求解器只迭代该格式，与约束的语义来源无关。语义来源归属图本体；行仅属于运行时约束图空间（依 `02_physics_ontology.md` §9）。

```rust
pub struct ConstraintRow {
    pub body_a: BodyHandle,
    pub body_b: BodyHandle,
    pub jacobian: [f32; 12],  // [J_a_lin(3) | J_a_ang(3) | J_b_lin(3) | J_b_ang(3)]
    pub bias: f32,            // Baumgarte stabilization
    pub compliance: f32,      // XPBD 字段，预留；MVP 求解器不读
    pub lambda: f32,          // 累积冲量，warm-start 入口
    pub lower: f32,           // 冲量边界；摩擦锥 box 由此实现
    pub upper: f32,
}
```

第一世代是顺序冲量法，等价描述为投影 Gauss-Seidel（DOC-07 §4、§6.1），求解循环（DOC-07 §9）为：

```
warm-start (use previous lambda) → 岛内 N × GS 扫描行
  → 每次扫描投影冲量边界 → 积分
```

**Warm-start** 指用上一帧的累积冲量 `lambda` 作为本帧迭代的初值（DOC-07 §4）；`lambda` 在帧末保留正是为此（DOC-07 §7.2）。已落地的求解器中，`Island` 顺序存储行，`row.lambda` 跨 `solve` 调用存活；`Island::clear_warm_start()` 供需要关闭 warm-start 的调用方清零。使 warm-start 免于分配的那条布局决策 —— `lambda` 在 row 内部累积 —— 记录在 [[Memory-and-Layout]]。

第二世代是 XPBD，为 Rope / Cloth / SoftBody 保留，MVP **不实现**（DOC-07 §6.2）。由于 `ConstraintRow` 已携带可直接映射的 `compliance` 字段，XPBD 落地属求解器替换，而非数据模型变更。

## 7. 摩擦：Coulomb box 近似

DOC-07 §6.3 规定把 Coulomb 摩擦锥近似为 box 约束，边界由法向冲量 × 摩擦系数推导，并在 sequential-impulse 循环内一并处理，以避免额外的摩擦锥独立求解 pass。已落地实现把公式写死并说明其为动态绑定：

```rust
pub fn friction_bounds(cfg: &FrictionConfig, lambda_n_acc: f32) -> (f32, f32) {
    let max_friction = cfg.mu * lambda_n_acc.abs();
    (-max_friction, max_friction)
}
```

`FrictionConfig { mu }` 默认 `0.3`。`update_friction_bounds` 在每次 SI 扫描时，依据 normal 行当前的 `lambda` 同步两条摩擦行的 `lower` / `upper` —— Box2D 风格，因为法向冲量本身就在循环中被更新。`tangent_pair(n)` 构造接触法向的正交切向对，并刻意选取与 `n` 最**不**对齐的世界轴作种子，以避免数值退化。

一点澄清：设计文档没有规定静 / 动摩擦区分，也没有给出静摩擦阈值常量。文档规定的是每 body 单一 Coulomb 系数加上上述 box 边界。DOC-20 §10 把"高度场 vs 球的静摩擦行为符合解析预期"列为*测试夹具*，而非阈值。同一钳制冲量机制也被关节限位复用：DOC-18 §18.2 指出铰链限位行复用接触摩擦行的 `lower` / `upper` 钳制，因此一个钳制冲量抽象同时服务两类场景，关节无需引入任何新机制。

## 8. 睡眠：三态状态机

DOC-07 §6.4 给出规则：线速度 + 角速度连续 N 帧低于阈值的 body 转入 `Sleeping`，且睡眠 body 从 `gvpe-island` 活跃 body 计数中排除，直到被新接触 / 新外力唤醒。语义上 `Sleeping` 是本体论 `State` 序列中的一个 `State`，而非永久 `Property`。已落地状态机有三个状态 —— `Static` / `Sleeping` / `Active`：

```rust
pub struct SleepConfig { pub lin_threshold: f32, pub ang_threshold: f32,
                         pub frames_below_to_sleep: u32 }
```

默认值为线速度 0.01 m/s、角速度 0.01 rad/s、10 帧（Box2D-lite 启发），比较使用 `length_squared() < threshold²` 以避免开方。转入 `Sleeping` 那一刻，body 的线速度、角速度、累积力与累积力矩全部清零 —— 显式用于避免浮点漂移把 body 再次唤醒。`wake_up` 把 body 退回 `Active` 并把计数重置为 0。`tick_sleep` 与 `wake_up` 均返回状态是否发生变化，供 island 活跃计数维护消费；两者对 static body 均为 no-op —— static body 永不睡眠、永不唤醒。`tick_sleep` 自身不唤醒 body：唤醒由外部 force / contact 触发，这正是使每帧状态转移成为"body 自身运动 + 外部信号事件"之函数的原因。

## 9. 数值守卫与退化情形

| 失败模式 | 处置 | 来源 |
|---|---|---|
| 迭代中 `lambda` 发散为 `NaN` / `Inf` | `SolverDivergence`：把该岛置为 `Sleeping` 并推迟到下一帧 —— 取保守侧、避免崩溃 | `17_detailed_design.md` §13、DOC-18 §8 |
| Jacobian 退化，`J * M^-1 * J^T ≈ 0`（例如两 body 质量均为 0，effective mass 为无穷） | `SolverError::DegenerateJacobian` | `gvpe-solver` 错误类型 |
| static body 不得产生 `NaN` | `PhysicsProfile::inverse_inertia()` 对 `mass == 0` 返回 `[0, 0, 0]` 而非 `[+inf, +inf, +inf]`，以把 `NaN` 挡在积分之外 | `gvpe-core` |
| 配置中的 `NaN` | `PhysicsProfile::validate` 拒收每个浮点字段的 `NaN`；`InitError` 覆盖不一致的 `RuntimeDescriptor` 输入（NaN 质量、负 inertia 等） | `17_detailed_design.md` §4.1 |
| 达到 `GJK_MAX_ITERATIONS` | 保守 bail-out 返回 `NoOverlap` —— 宁可漏检也不误报穿透 | DOC-20 §8 |
| EPA 扩展预算耗尽 | 返回退化流形：取最近面的法线，穿透深度取下界 | DOC-20 §8 |
| 传入零 `direction` 给 `Shape::support` | 行为未定义；调用方须保证非零，GJK 与 EPA 内部均满足 | `gvpe-shape` |
| 退化 AABB（`min > max`） | 粗筛按保守处理，仍参与重叠判定 | `gvpe-collision` |
| 凸包点数少于 4 | 构造期拒收，返回 `ConvexError::TooFewPoints(n)` | DOC-21 §5.7 |
| `TriangleMesh` / `Heightfield` 挂到动态 body 上 | 在 `GvpeContext::new` 阶段被 `is_static` 校验拦截 | DOC-20 §8 |
| 关节引用已销毁 body | 通过 `generation` 不匹配检测；自动失效并返回错误，不留悬空引用 | DOC-18 §18.3 |
| CCD 保守下界为假阳性 | 按完整 `dt` 回退以安全降级；超过 `MAX_CCD_ITERATIONS` 则返回错误并把 body 退回非 CCD 路径 | DOC-18 §8 |

## 10. 确定性要点

确定性属运行时层面，但求解器有两项事实与之相连。`DeterminismMode { Fast, Deterministic }`（DOC-05 §5.3）规定：`Fast` 模式的约束顺序为插入顺序 —— 在并行构图时可能变化；`Deterministic` 模式则使用稳定的标准排序键。由于求解器的 Gauss-Seidel 扫描依赖顺序，行序正是并行构图可能引入非确定性的位置。睡眠同样是顺序敏感的状态机：全 sleeping 的岛被整体跳过，因此岛的迭代顺序会影响某一帧内哪些 body 被积分。跨平台位级一致明确不在承诺范围内（OQ-01），只承诺同架构一致。调度侧见 [[Parallelism]]。

## 11. CCD 与关节（简述）

CCD 在 MVP 不实现（DOC-07 §6.5），但 DOC-18 补齐了该设计。它只对每帧位移超过可调常数的 body 触发 —— `travel > shape_radius * CCD_TRAVEL_RATIO` —— 且该常量被刻意留待按真实基准数据校准，而不是在此手拍。算法为使用包围球扫描的保守推进：把 body 推进到 TOI 之前并在该子位置重跑精筛，假阳性则回退为完整 `dt`。CCD 位于主 integrate 之后且只作用于 body 子集，是现有阶段内的条件性 fan-out，而非新的阶段类型。关节（`JointRow` —— Fixed、Distance、Hinge、Slider）分解为若干 `ConstraintRow`，与接触行在求解前拼接为扁平切片，因此求解器从不针对关节类型特殊化。MVP 唯一的关节是用于验证 `ConstraintRow` 抽象的最小关节，明确不构成功能承诺。

## 来源文档

- [docs/02_modules/06_collision_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/06_collision_design.md) —— 粗筛候选、`broad_phase` 接口、MVP 形状子集、SAT/GJK/EPA 分工。
- [docs/02_modules/07_solver_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/07_solver_design.md) —— `ConstraintRow`、SI/PGS 求解循环、warm-start、摩擦 box、睡眠、MVP 不做范围。
- [docs/02_modules/20_shape_advanced_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/20_shape_advanced_design.md) 与 [docs/02_modules/21_shape_basic_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/21_shape_basic_design.md) —— `ShapeDesc` 扩展、`SupportFn`、GJK/EPA、派发、错误处理；`Shape` trait、`ShapeHandle`、局部 AABB、`Plane`、`ConvexHull` 校验。
- [docs/02_modules/18_joints_ccd_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/18_joints_ccd_design.md) —— `JointRow`、钳制机制复用、CCD 触发条件与保守推进。
- [docs/01_architecture/05_runtime_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/05_runtime_design.md) 与 [docs/04_detailed_design/17_detailed_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/17_detailed_design.md) —— `DeterminismMode` 与约束顺序；`SolverDivergence`、`InitError`、profile 不变式。
- 已落地源码：[`crates/gvpe-collision/src/lib.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-collision/src/lib.rs)、[`crates/gvpe-solver/src/lib.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-solver/src/lib.rs)、[`crates/gvpe-solver/src/sleep.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-solver/src/sleep.rs)、[`crates/gvpe-solver/src/friction.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-solver/src/friction.rs)、[`crates/gvpe-solver/src/error.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-solver/src/error.rs)。
