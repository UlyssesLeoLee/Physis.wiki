# 内存与数据布局

**语言：** [English](Memory-and-Layout) | 中文

Physis（GVPE）把内存当作**契约**而非性能旋钮。治理它的有两个文档：
`08_memory_design.md`（GVPE-DOC-08，热路径分配纪律）与 `58_data_layout_atlas.md`
（GVPE-DOC-58，公共 struct 尺寸 / 偏移 / 对齐的权威登记）。本页总结二者，
并在已落地代码与设计文档不一致处明确标注。

相关页面：[[Architecture]]、[[Crates]]、[[Design-Principles]]、[[Performance]]、
[[Parallelism]]、[[Collision-and-Solver]]、[[FFI]]。

## 1. 零分配约束

`step(dt)` 在稳态（预热后）应保持零 / 近零堆分配。
`gvpe-collision` / `gvpe-constraint` / `gvpe-solver` 每帧路径上的任何分配都是**缺陷**，
仅有一种例外——摊销一次的扩容（例如在首个超量帧上扩容持久 buffer，此后永不缩容 / 不再每帧重分配）。
对应需求为 GVPE-NFR-002：热路径数据需高速缓存友好、SIMD 友好、支持零分配
（DOC-08 §8.1、§10）。

第二条约束是结构性的。热路径 buffer 必须是扁平、连续、可对齐数组（SoA）；
`Vec<Box<dyn Trait>>` 等一切指针追踪结构在热路径上被禁用（DOC-08 §8.3）。
DOC-08 §7.2 指出这正是上游架构"未来 GPU 无需重设计"主张成立的根本原因：
核心类型可直接上传 GPU buffer，因为热路径上没有任何指针追踪。

## 2. 分配策略 → 子系统对应

| 策略 | 使用场景 |
|---|---|
| Arena | 每帧 scratch（接触对、流形）—— 帧末重置而非释放 |
| Pool | 固定大小可回收对象（例如 `ConstraintRow` 槽位） |
| Slab | body / entity 存储，跨帧保持稳定索引 |
| Frame Allocator | 每 step 短期临时对象 |
| 预分配（Preallocation） | 场景初始化时按 `RuntimeDescriptor` body 数量建立最坏容量 buffer |

来源：DOC-08 §8.2（英文正文）与 §6.1（中文正文）—— 两者一致。
DOC-08 §6.2 的对应纪律是：每帧短期对象（接触对、流形、临时 Jacobian）→ Arena；
固定大小可回收对象 → Pool；body / entity 存储（跨帧稳定索引）→ Slab。

## 3. `FrameScratch` 与每帧生命周期

scratch 生命周期是承重机制（DOC-08 §7.1 / §8.4）：

```rust
struct FrameScratch { arena: Arena }
impl FrameScratch {
    fn begin_frame(&mut self) { self.arena.reset(); }   // O(1), no dealloc
}
```

`begin_frame` 在每帧 `step(dt)` 内部、Broad Phase 之前调用一次，
从 `arena` 分配的对象**绝不**跨越 `end_frame` 存活 —— Rust 借用检查器通过把 arena 分配引用的
生命周期作用域到帧结束来强制该约束。
帧流程（DOC-08 §9）为 `begin_frame()` → Apply Forces / Broad Phase / Narrow Phase /
Contact Generation / Island Build / Constraint Solve / Integrate / CCD / Output
（全部分配来自 arena / pool / slab / prealloc）→ `end_frame()`，即逻辑结束，无 dealloc。

## 4. `gvpe-memory` 已落地的分配器

`Arena` 是 bump allocator，O(1) 分配 / O(1) reset，设计为**线程局部**
（每个 worker 一个，避免锁竞争）。构造为 `Arena::with_capacity(capacity)`，
分配为 `Arena::alloc<T>(&self, val: T) -> Result<&mut T, ArenaError>`，
预分配耗尽表现为 `ArenaError::Overflow { needed, available }`。
`alloc` 签名本身是安全边界：调用方不得持有跨 `reset()` 的引用，也不得写入可能 panic 的 `T`。
`Pool<T>` 回收复用固定大小对象；`Slab<T>` 是带世代的对象池，支持 use-after-free 检测，
导出 `SlabHandle` 与 `SlabError`。
该 crate 同时承载整个 workspace 继承的安全政策：每个 `unsafe` 块需 `// SAFETY:` 注释；
所有 crate 必须通过 miri（CI 强制）。

## 5. 三类布局策略

| 策略 | 含义 | 适用 | 性能影响 |
|---|---|---|---|
| AoS（Array of Struct） | 标准 C 风格结构体 | 冷路径、配置、错误类型 | 字段局部性差 |
| SoA（Struct of Array） | 字段拆为独立数组 | 热路径、热数据 | cache 友好，SIMD 友好 |
| AoSoA（Array of Struct of Array） | chunk 内 SoA，跨 chunk AoS | 部分场景 | 平衡 |

DOC-58 §1.2 给出选择规则：整体对象频繁使用 → AoS；单一字段批量处理（积分 / 力计算）→ SoA；
字段之间偶尔交叉 → AoSoA（chunk = 64 / 128）；跨 FFI 边界 → AoS + `#[repr(C)]` + `bytemuck::Pod`；
GPU 上传 → SoA + 紧凑数组。
DOC-05 §5.1 在此之上加固了 `gvpe-dynamics` / `gvpe-constraint` 的热路径优先级，固定为
**SoA → AoSoA → Chunk → SIMD Block**，严格优于 AoS，理由是该引擎目标 body 数量级下
AoS 会同时劣化 cache line 利用率与 SIMD lane 填充率。

## 6. 对齐、端序与 Hot/Warm/Cold 分类

- 默认 4 字节对齐；SIMD 路径 16 / 32 字节对齐（`#[repr(C, align(16))]` / `align(32)`）。
- padding 显式标注，且仅在 `bytemuck::Pod` 推导需要时添加，以阻止编译器静默重排字段；
  跨 FFI 使用显式 `align` 防止 ABI 差异。
- 端序假设小端（x86_64 / aarch64 为主目标）；不使用 `transmute` 跨端序。
  序列化属 post-MVP 议题，`zerocopy` / `rkyv` 评估中（DOC-58 §1.4）。

运行时设计在此之上叠加 Hot / Warm / Cold 分类（DOC-05 §5.2）：Hot 数据
（position、velocity、contact impulse）走 SoA 并按 cache line 对齐；Warm 数据
（mass、inertia、material profile 引用）走 SoA，空间允许时可与 Hot 共享 cache line；
Cold 数据（debug 名称、provenance 引用、LOD 元数据）独立分配，永不与 Hot 交错。
布局决策还须考虑伪共享，DOC-05 §5.2 特别指出在调度器并行的物理岛之间 —— 参见 [[Parallelism]]。

## 7. 句柄类型

```rust
#[repr(C)]
pub struct BodyHandle { pub index: u32, pub generation: u32 }       // size = 8, align = 4
#[repr(C)]
pub struct ConstraintHandle { pub index: u32, pub generation: u32 } // size = 8, align = 4
#[repr(C)]
pub struct IslandHandle(pub u32);                                    // size = 4, align = 4
```

来源：DOC-58 §2.1。`generation` 字段使 use-after-free 可被检测；slab 分配器依赖同一机制，
DOC-18 §18.3 也说明引用已销毁 body 的关节通过 generation 不匹配检测并自动失效。

## 8. `PhysicsProfile` —— POD 契约

`PhysicsProfile` 是 POD 物理属性块，图 / 编译器侧产出，仿真侧消费。
DOC-58 §2.2 固定其布局，已落地的 `gvpe-core` 类型与之吻合。
字段按访问频率从高到低排列：`mass` 偏移 0、`density` 4、`inertia: [f32; 9]`
（平坦化的 3×3 行优先 tensor）8–43、`friction` 44、`restitution` 48、`damping_linear` 52、
`damping_angular` 56、`stiffness` 60、`compliance` 64、`viscosity` 68、`solver_type` 72（`u8`）、
`solver_iterations` 74（`u16`）、`collision_profile` 76、`approximation_level` 78（`u8`）、
以及 1 字节显式 padding 位于 79 —— **size 80，align 4**。

DOC-58 §2.2 陈述并在代码中落实的理由：`inertia` 用裸 `[f32; 9]` 而非 `Mat3`
（避免依赖 + 简化 FFI）；padding 显式标注以防编译器重排；
`Pod` / `Zeroable` 手工实现，并附 `SAFETY` 说明所有字段均为 trivially pod。

`PhysicsProfile::validate` 强制的不变式（依 DOC-17 §1.2）：`mass >= 0`，
其中 `mass == 0` 表示 static body；当 `mass > 0` 时 `density > 0`
且惯性对角线 `[Ixx, Iyy, Izz]`（下标 0 / 4 / 8）必须为正；`friction` / `restitution` /
`damping_linear` / `damping_angular` 均须落在 `[0, 1]`；`compliance >= 0`、`viscosity >= 0`；
`solver_iterations >= 1`；且所有浮点字段非 `NaN`。
一个刻意的数值安全选择：`inverse_inertia()` 对 static body 返回 `[0, 0, 0]` 而非
`[+inf, +inf, +inf]`，专为此把 `NaN` 挡在后续积分之外。
`default_solid()` 采用 mass 1.0、density 1000.0、friction 0.5、restitution 0.1、
damping 0.01 / 0.01、`solver_iterations = 10`；`default_static()` 为同值但 `mass = 0`。

## 9. `BodyState`：AoS / SoA 分工

DOC-58 §2.3 给出同一份数据的两种形态。冷路径 AoS 形态为
`BodySpec { shape, initial_transform, profile, is_static }`。热路径 SoA 形态为：

```rust
pub struct BodyStateSoA {
    pub positions: Vec<Vec3>,          pub velocities: Vec<Vec3>,
    pub angular_velocities: Vec<Vec3>, pub orientations: Vec<Quat>,
    pub forces: Vec<Vec3>,             pub torques: Vec<Vec3>,
    pub sleep_states: Vec<SleepState>, pub indices: Vec<u32>,
}
```

每个字段独立 `Vec` 以保证 cache 友好；跨字段访问通过 index 对齐；
SIMD 路径上每个 `Vec` 单独向量化。`forces` 与 `torques` 每帧累积并重置。
DOC-58 §3 记录布局决策表：`BodyState` 字段为 SoA，`PhysicsProfile` 为 AoS/POD，
`ConstraintRow` 为 AoS/POD + 数组，`ContactPoint` 为 AoS/POD，`BodyHandle` 为 AoS/POD，
solver scratch 为 SoA，`ShapeDesc` 为 AoS enum（tag + union），island 数据为 per-island SoA。

## 10. `ConstraintRow`

求解器迭代的唯一行格式（DOC-58 §2.4）为 88 字节、align 4：`body_a` 0–7、`body_b` 8–15、
`jacobian: [f32; 12]` 16–63（4 个 3D 向量）、`bias` 64、`compliance` 68、`lambda` 72、
`lower_limit` 76、`upper_limit` 80、`constraint_type` 84（`u8`）与 3 字节 padding 85–87。
`lambda` 刻意在 row 内部累积，以避免 per-step 内存分配。
这些字段的求解器语义见 [[Collision-and-Solver]]。
一处命名差异：图谱用 `lower_limit` / `upper_limit`，
而 DOC-07 §6.1 与已落地的 `gvpe-solver` 类型用 `lower` / `upper`。

## 11. 接触流形与数学原语

DOC-58 §2.5 给出 `ContactPoint` 为 44 字节、align 4 —— `position_a` 与 `position_b`（各 12 字节）、
`normal`（12）、`penetration`（4）与 `feature_id`（4）；`ContactManifold` 为
`{ points: SmallVec<[ContactPoint; 4]>, normal, friction, restitution, warmstart_impulse }`。
`ContactPoint` 为 POD；流形用 `SmallVec` 避免堆分配（典型 1–4 点）；
`SmallVec` **不**得跨 FFI 边界 —— FFI 使用裸 slice + 长度（见 [[FFI]]）。
DOC-58 §2.5 的流形带 `warmstart_impulse`，而 DOC-06 §7.1 的是更精简的
`{ body_a, body_b, points }`；已落地的 `gvpe-collision` 类型遵循 DOC-06，
因为 warm-start 改由 `ConstraintRow::lambda` 在求解器侧实现。

DOC-58 §2.6 给出数学原语尺寸：`Vec3` 12 字节 / align 4 无 padding；`Quat` 16 / 16
（`repr(C, align(16))`，SIMD 友好）；`Transform` 28 / 16，`rotation` 前有 4 字节 padding；
`Mat3` 36 / 4，行优先 C 风格。`Vec3` 与 `Quat` 为 trivially pod，
这正是图谱能为其断言 `Pod`、并让 `Aabb` / `Transform` 按值跨 FFI 边界传递的前提。

## 12. 布局由测试守护

DOC-58 §5 指定了 `test_layouts` 测试，并规定 **CI 必须跑此测试，确保布局不漂移**。
它断言 `BodyHandle`（8/4）、`PhysicsProfile`（80/4）、`ContactPoint`（44）
与 `Transform`（28/16）的 `size_of` / `align_of`，
并对 `BodyHandle`、`PhysicsProfile`、`ConstraintRow`、`ContactPoint`、`Vec3`、`Quat`、
`Transform`、`Mat3` 调用 `fn assert_pod<T: bytemuck::Pod>()` 辅助函数。
该测试一举两得：尺寸与对齐断言捕获意外的重排或 padding 变化，
而 `assert_pod` 在编译期证明每个类型可安全按字节重解释。
后者才是 GPU 上传与 `#[repr(C)]` FFI 真正依赖的那一条。
参见 [[Testing-Strategy]] 与 [[Build-and-Testing]]。

## 13. 变更管理

DOC-58 §6 明确了 ABI 后果：`#[repr(C)]` 类型的任何字段变化都是 **Breaking Change**，
须走变更请求流程；字段重排可能 ABI 兼容但内存布局不兼容（按 cbindgen 输出哈希判断）；
重大版本号（`v1.0.0`）后**禁止** `#[repr(C)]` 字段变化。
错误类型布局另在错误码目录登记 —— 见 [[Error-Codes]]。

## 14. 文档间差异（显式记录）

两处设计文档与已落地代码不完全一致，此处如实标注而非抹平。
DOC-58 §2.2 将 `collision_profile` 写作 `CollisionProfileId`（`u8` + padding），
而已落地的 `gvpe-core::PhysicsProfile` 声明为普通 `u8`；size 与偏移（76）不受影响。
DOC-58 §2.4 将 `ConstraintRow` 记为 88 字节，含 `constraint_type` 字段与 3 字节尾部 padding，
而已落地的 `gvpe-solver::ConstraintRow` 不携带该字段与该 padding，因此比图谱记录的更小。

## 来源文档

- [docs/01_architecture/08_memory_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/08_memory_design.md) —— 分配策略、`FrameScratch` 生命周期、热路径 buffer 形态。
- [docs/04_detailed_design/58_data_layout_atlas.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/58_data_layout_atlas.md) —— struct 尺寸、偏移、对齐、布局测试、变更管理。
- [docs/01_architecture/05_runtime_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/05_runtime_design.md) —— SoA/AoSoA/Chunk/SIMD Block 优先级、Hot/Warm/Cold 分类、`GvpeContext` API 形态。
- [docs/02_modules/07_solver_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/07_solver_design.md) 与 [docs/02_modules/18_joints_ccd_design.md](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/18_joints_ccd_design.md) —— `ConstraintRow` 语义与 `lower` / `upper` 命名；generation 句柄生命周期。
- 已落地源码：[`crates/gvpe-memory/src/lib.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-memory/src/lib.rs)、[`crates/gvpe-memory/src/arena.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-memory/src/arena.rs)、[`crates/gvpe-core/src/profile.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-core/src/profile.rs)。
