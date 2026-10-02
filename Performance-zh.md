# 性能

**语言：** [English](Performance) | 中文

本页汇总 Physis 的性能预算、测量方法论、已登记的优化技术，以及 `unsafe` 审计目标
与 miri 要求。

请把下面的数字理解为**目标与设计预算，而不是实测结果**。三份主要来源文档中没有
任何一份发布过 benchmark 结果、criterion 输出或各阶段实测耗时；预算文档明确拒绝在
存在可测量该阶段的基准套件之前给阶段填数。见 [[Testing-Strategy]]、
[[Collision-and-Solver]]、[[Parallelism]]。

## 1. 各空间目标频率

依据 [`14_performance_budget.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/03_cross_cutting/14_performance_budget.md)
（GVPE-DOC-14，v0.2，状态 Draft）§6.1：

| 空间 | 目标频率 | 依据 |
|---|---|---|
| 仿真空间 | 60–240 Hz | `00_vision.md` §0.3 |
| 向量空间 | 1–30 Hz，或事件触发 | 绝不进入热路径（GVPE-VEC-001） |
| 图谱空间 | 离线 / 工具节拍 | 绝不进入每帧路径（GVPE-GPH-003） |

后两行是架构约束而非调优目标：向量层与图谱层被刻意排除在每帧路径之外，正因如此
运行时才能保持为自包含引擎。

## 2. MVP 场景基线（GVPE-PERF-001）

预算文档以定性方式给出基线：在**多线程尚未被记功**之前，单个中端 CPU 核上稳定支撑
数百个动态刚体（球 / 盒 / 平面）跑 60 Hz。文档称这个数字是故意保守、易被证伪的
——目的是尽早有一个可以被击穿的数，而不是提前宣告胜利。来源文档中没有任何对该基线
的实测确认。

## 3. 各阶段预算：哪些已分配、哪些没有

预算文档 §6.3 给出帧预算骨架，并让每个阶段留空：

```
step(dt) budget @ 60Hz = 16.6ms
  Apply Forces          : measure
  Broad Phase           : measure
  Narrow Phase[]        : measure
  Contact Generation    : measure
  Island Build          : measure
  Constraint Solve[]    : measure (dominant cost, expect largest share)
  Integrate[]           : measure
  CCD                   : measure (MVP: near-zero, feature not implemented)
```

其立场是：除非已存在能测量该阶段的基准套件，否则不给任何阶段赋具体目标数。在套件
就位前填入虚构的预算数，正是本文档集整体在其它地方都在避免的"无根据的精度"。

另一方面，[`61_performance_engineering.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/61_performance_engineering.md)
（GVPE-DOC-61，v0.1，状态 Draft）§1.2 提出一份 1000 body 的**设计**预算拆分：

| 阶段 | 1000 body 预算 | 备注 |
|---|---|---|
| Broad phase | 1 ms | SAP |
| Narrow phase | 1 ms | SAT |
| Constraint build | 0.5 ms | |
| Solve | 8 ms | SI，10 iter |
| Integrate | 0.5 ms | |
| Island + sleep | 0.5 ms | |
| Overhead | 0.5 ms | 调度、锁 |
| **单 step 总计** | **12 ms** | < 16 ms（60Hz） |

此表应被视为详细设计草案提出的**分配方案**，而不是实测结果；并且它与预算文档 §6.3
"不给各阶段赋数"的立场存在张力。两份文档都预期 `Constraint Solve` 占最大份额。

## 4. MVP 目标帧率（设计目标）

依据性能工程文档 §1.1：

| 场景 | 目标（中端 PC） | 目标（高端 PC） | 备注 |
|---|---|---|---|
| 100 body | 60 Hz | 240 Hz | 最小场景 |
| 500 body | 60 Hz | 120 Hz | 中等场景 |
| 1000 body | 30 Hz | 60 Hz | 大场景 |

系统测试规格书模板以系统级性能场景复述了同样的形态：100 body step < 4 ms、500 body
step < 8 ms、1000 body broad phase < 1 ms、1000 body full step < 16 ms @ 60Hz、
1000 body 峰值 RSS < 200MB。这些行同样尚未执行——系统测试规格书是 MVP 启动后才撰写
的模板。

## 5. 测量方法

单元测试工具清单与系统规格书都把带 criterion 的 `cargo bench` 列为微基准工具。基线
管理使用 criterion 自带机制：

```bash
cargo bench --bench <name> -- --save-baseline v0.1.0   # 首次：保存基线
cargo bench --bench <name> -- --baseline v0.1.0        # 后续：对比
```

criterion 以绿色 / 黄色 / 红色报告变化。文档表述明确：bench 数字**不**等同于集成方
实际性能（环境差异大），集成方性能以 UAT 规格书的实测为准——bench 数字用于**回归
检测**，不用于 SLA 承诺。

| Profiling 工具 | 用途 | 平台 |
|---|---|---|
| `cargo flamegraph` | 火焰图（基于 `perf`） | Linux |
| `perf` | 硬件性能计数器 | Linux |
| Instruments (Xcode) | 时间分析 | macOS |
| Windows Performance Analyzer | ETW 跟踪 | Windows |
| `cargo-asm` | 看生成的汇编 | 跨平台 |
| `cargo-bloat` | 看二进制大小 | 跨平台 |
| `cachegrind` / `callgrind` | cache 模拟 | Linux（Valgrind） |
| `heaptrack` | 堆分配追踪 | Linux |

规定的 profiling 流程：用 criterion + flamegraph 找耗时最大的函数；确定 root cause
（cache miss？分支预测失败？分配？锁竞争？）；优化（数据布局 SoA → 改善 cache；SIMD
→ 改善 throughput；算法改进 → 改善复杂度）；跑 bench 前后对比 + criterion 显著性
检验验证；把优化点与数字写进 commit message。

## 6. 已登记的优化技术

| 方向 | 技术 | 文档标注的风险 |
|---|---|---|
| 算法 | SAP 用 insertion sort 利用前帧顺序；接触点上限（典型 ≤ 4）；solver warm-start；island 拆分；sleep 跳过 | 乱序场景退化；极端 case 漏检；累积误差；跨岛同步开销；唤醒延迟 |
| 数据布局 | 热数据 SoA 替代 AoS；`#[repr(C, align(N))]` 对齐；紧凑字段（无 padding）；`SmallVec` 避免堆分配 | — |
| SIMD | vendor intrinsics 首选（x86_64 SSE / AVX2 / AVX-512、aarch64 NEON）；`core::simd` 评估中；标量回退必备；SIMD 路径必须有与标量输出对比的 unit test | — |
| 内存 | 热路径零分配；arena / pool / slab 预分配；`bytemuck::Pod` 安全转换；热路径**不**用 `Box` / `Rc` / `Arc` | — |
| 并行 | island 并行；work-stealing 负载均衡；锁粒度最小化；关键字段 `#[repr(align(64))]` 避免 false sharing | — |
| 编译 | `opt-level = 3`、`lto = "thin"`、`codegen-units = 1`、`panic = "abort"`（仅 FFI 边界的 `gvpe-ffi`）、`strip = true`；`[profile.bench]` 继承 release 且 `debug = true` | build time 变慢 |

## 7. 性能反模式

| 错误 | 影响 | 解决 |
|---|---|---|
| `String` / `Vec` 分配 | GC-like pause | 预分配 / 复用 |
| `HashMap` / `BTreeMap` 查找 | 慢（常数大） | 数组 + 线性 / 索引 |
| `format!` | 堆分配 | 避免格式化 |
| `println!` / `eprintln!` | 锁 + IO | 改 `tracing` |
| `Box<dyn Trait>` | 虚函数调用 + 分配 | enum dispatch / generic |
| `Arc<Mutex<T>>` | 锁竞争 | 局部变量 / atomic |
| 循环中 `Vec::push` | 反复分配 | `Vec::with_capacity` |
| `.clone()` | 大量内存复制 | 借用 / `Cow` |
| 浮点除法 | 比乘法慢 5-10x | 预计算倒数 |

与之并列的微观优化：整数除法 → 移位 / 模运算；浮点开方 → 倒数平方根（精度允许时）；
分支预测友好（likely / unlikely hint）；循环展开；热点 SIMD 化。

## 8. 性能回归政策

预算文档 §6.4（GVPE-PERF-002）把性能回归定性为 **bug**：任何提交若引入热路径上无界
分配、热路径结构上的锁竞争，或相对历史基线的可测回归，即按与正确性 bug 同等流程
登记跟踪，不得以可读性或架构便利为名接受。回归阈值本身在文档中记为待定。性能工程
文档 §6.2 提出：

| 关卡 | 政策 |
|---|---|
| PR | 单 bench 变化 < 10% 不阻断；> 10% 需 review 解释 |
| `main` | < 5% 不阻断；5-10% warning；> 10% 阻断（除非 review 特批） |
| Release | 所有 bench < 5% 变化（除已知优化项） |

处理：CI 自动报警并阻断；本地 `cargo bench` 复现；git bisect 或逐 commit 定位 root
cause；修复或回滚；复测通过。预算可依 release 调整（走 change request 形式），重大
调整需架构师 + 项目负责人签字。

## 9. `unsafe` 审计目标

[`62_unsafe_inventory.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/62_unsafe_inventory.md)
（GVPE-DOC-62，v0.1，状态 Draft）是所有 `unsafe` 块的权威登记：位置、不变式、miri
验证、review 要求。总原则是最小化、集中到 `gvpe-memory` / `gvpe-ffi`、每个块必须有
`// SAFETY:` 注释 + miri 验证，并禁止 `transmute` / `mem::uninitialized` / 裸指针
生命周期 / 绕过借用。

| 类别 | 数量（MVP 目标） |
|---|---|
| 总 `unsafe` 块 | < 30 |
| `gvpe-memory`（arena / pool / slab 裸指针访问） | 3-5 |
| `gvpe-ffi`（裸指针解引用、`catch_unwind`、`bytemuck::Pod`） | 5-10 |
| `gvpe-scheduler`（lock-free work-stealing） | 3-5 |
| `gvpe-vector`（SIMD intrinsics） | 5-10 |
| `gvpe-runtime`（`MaybeUninit` scratch 缓冲） | 1-3 |
| 其他 | 1-3 |

< 30 的目标应在 MVP 启动前稳定；超出需架构师 review。该清单覆盖了当前在 workspace
中处于保留状态的 crate（`gvpe-runtime`、`gvpe-vector`），因此它描述的是目标终态而
非当前 member 集合。`BUILD_VERIFICATION.md` 复述了 < 30 目标，并补充每新增 1 个
`unsafe` 块必须登记。

### 9.1 miri 验证矩阵

| Crate | miri 测试 | CI 必跑 |
|---|---|---|
| `gvpe-memory` | 是 | 是 |
| `gvpe-ffi` | 是 | 是 |
| `gvpe-scheduler` | 是 | 是 |
| `gvpe-vector`（SIMD） | 是 | 是 |
| `gvpe-runtime` | 是 | 是 |
| 其他 | （按需） | |

CI 步骤：对 `-p gvpe-memory`、`-p gvpe-ffi`、`-p gvpe-scheduler`、
`-p gvpe-vector --features simd`、`-p gvpe-runtime` 分别跑
`cargo +nightly miri test`。有一处文档化的例外：`catch_unwind` 边界本身的 miri 验证
标为**不适用**，因为 miri 与 `catch_unwind` 的兼容性有限。该条目改为记录风险——栈
展开跨 `extern "C"` 边界本身是 UB——并给出缓解：所有 `extern "C"` 函数都用
`catch_unwind` 包裹 + `panic = "abort"` 兜底。单元测试规格书另行要求 `unsafe` 块
miri 覆盖 100%，由 CI 强制。

### 9.2 review 要求矩阵

| 类别 | 强制 reviewer 数 | 强制角色 |
|---|---|---|
| `gvpe-memory` unsafe | 2 | crate 维护者 + 架构师 |
| `gvpe-ffi` unsafe | 2 | 架构师 + FFI 维护者 |
| `gvpe-scheduler` unsafe | 3 | 架构师 + 并发专家 + scheduler 维护者 |
| SIMD intrinsics | 2 | 架构师 + 性能负责人 |
| `MaybeUninit` 用法 | 1 | crate 维护者 |
| `bytemuck::Pod` 派生 | 1 | crate 维护者 |

变更管理：新增 `unsafe` 块须更新本清单（若影响 ABI / 性能走 change request 形式）+
双 reviewer + miri 验证；删除 `unsafe` 块必须有替换的 safe 实现 + 性能对比。多条目
附带未来重构计划，例如评估 `crossbeam-deque` 替代自研 work-stealing（需许可证审查
通过）、`core::simd` 替代 vendor intrinsics、`NonNull<Runtime>` 包装 FFI 句柄。

## 10. 各文档的关系

| 文档 | 角色 |
|---|---|
| `14_performance_budget` | **目标** —— 性能数字 + 场景 |
| `15_testing_strategy` | **测试方法** —— criterion + 系统测试 |
| `17_detailed_design` | **实现** —— 算法 + 数据结构 |
| `26_tech_selection` | **工具选型** —— criterion / proptest / miri |
| `61_performance_engineering` | **方法论** —— 怎么测量 + 怎么优化 |
| `62_unsafe_inventory` | **审计** —— `unsafe` 登记 + miri 门禁 |

## 来源文档

- [`docs/03_cross_cutting/14_performance_budget.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/03_cross_cutting/14_performance_budget.md) — 性能预算、各空间频率、回归政策（GVPE-DOC-14，v0.2）
- [`docs/04_detailed_design/61_performance_engineering.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/61_performance_engineering.md) — 测量方法论、优化技术、回归阈值（GVPE-DOC-61，v0.1）
- [`docs/04_detailed_design/62_unsafe_inventory.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/62_unsafe_inventory.md) — `unsafe` 清单、miri 矩阵、review 要求（GVPE-DOC-62，v0.1）
- [`docs/06_process/32_system_test_spec_template.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/06_process/32_system_test_spec_template.md) — 系统级性能场景目标
- [`docs/06_process/29_unit_test_spec_template.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/06_process/29_unit_test_spec_template.md) — 覆盖率目标与 miri 强制
- [`BUILD_VERIFICATION.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/BUILD_VERIFICATION.md) — miri 命令、`unsafe` 块数量目标
