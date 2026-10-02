# 测试策略

**语言：** [English](Testing-Strategy) | 中文

Physis 采用分层测试策略：每个 crate 的单元测试、专职的 C ABI 表面测试工程、跨
crate 集成测试工程，以及一组分层规格书模板——这些模板规定了实施前后每一层测试必须
保证什么。本页覆盖测试层级、各层今天实际验证了什么、确定性要求，以及跑测方式。

相关页面：[[Build-and-Testing]]、[[Crates]]、[[Error-Codes]]、[[Performance]]、[[Design-Principles]]。

## 1. 测试层级

依据 [`15_testing_strategy.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/03_cross_cutting/15_testing_strategy.md)
（GVPE-DOC-15，v0.2，状态 Draft）§6.1：

| 层级 | 覆盖范围 | 样例 |
|---|---|---|
| 单元 | 纯函数、数学、单步求解 | 已知两体场景下的 `ConstraintRow` 求解 |
| 确定性 | Fast Mode 可重复性（同构建 / 同机 / 同 seed） | AC-01 |
| 回归 / 基准 | 性能预算 | criterion 套件（见 [[Performance]]） |
| 本体 review | schema 自洽性 | `02_physics_ontology.md` §Review |
| 集成 | 多 crate 场景仿真 | N 体场景达到预期静止状态 |
| 依赖隔离 | AC-02 编译期边界 | `cargo tree` 检查 |

模糊测试、属性测试、CI 流水线配置被该文档明确列为**非目标**（§12 / §13.7）——
它们推迟到 `gvpe-core` 真正成为代码之后再定，文档刻意不预先指定。

## 2. 验收标准与落实它的测试

| 验收标准 | 含义 | 落实手段 |
|---|---|---|
| AC-01 | Fast Mode 确定性：同构建 / 同机 / 同 seed，`SimulationState` 每步逐 bit 一致 | 确定性测试；Graph / Vector 特性按 GVPE-FR-001 被编译掉 |
| AC-02 | 仿真空间 crate 不依赖 `gvpe-graph` / `gvpe-vector` / `gvpe-compiler` | 基于 `cargo tree` 的依赖隔离测试 |
| AC-03 | `compile(populate_graph(...)) == hand_constructed_profile` | Compiler 往返测试 |
| ONT-ISS-001 | 本体自洽性缺口：缺少 (b) 拒绝按帧 `State` 写入 `gvpe-graph`、(c) 未填充分支 round-trip 通过 的检查 | 本体 review 升级为可重复的 schema 校验器执行 |
| GVPE-FR-001 | Fast Mode 下 Graph / Vector 特性被编译掉 | feature-gate 构建验证 |
| GVPE-PROHIBIT-06 | 禁止在热路径上引入无界分配 / 锁竞争 / 可测回归 | 基准测试套件守护 |

依赖隔离规则带有一条值得明确说明的设计纪律：crate 列表必须**从 `cargo metadata`
动态枚举**，禁止写死硬编码。文档记录了前一个项目因硬编码枚举而在新增 crate 时静默
漏检，并把该教训重述为本项目常驻的测试设计纪律。

## 3. 已实现 vs 仅为模板

这一点决定了本页其余内容应如何被阅读。

| 项目 | 状态 | 依据 |
|---|---|---|
| 12 个活跃 crate 的单元测试 | 已实现 | `README.md` 每 crate 测试表 |
| `gvpe-mock` —— C ABI 表面与错误码矩阵 | 已实现，13 个集成用例（`case_01`~`case_13`） | `MOCK_TEST_DESIGN.md` §4 |
| `gvpe-it` —— 跨 crate 集成 | 已实现，9 个集成用例（`case_it_01`~`case_it_09`） | `IT_TEST_DESIGN.md` §4 |
| 单元 / 集成 / 系统测试**规格书**文档 | **仅模板。** `ut_spec_<crate>.md`、`it_spec_<scope>.md` 与系统规格书都是带 `<占位符>` 元数据字段的未填写模板 | `29_` / `30_` / `32_` 规格书模板 |
| 系统测试执行 | 尚未开始。系统规格书由 Release Manager 在 MVP 启动后撰写 | `32_system_test_spec_template.md` 文首 |
| 覆盖率目标 | 仅为目标；来源文档中没有任何实测覆盖率数字 | `29_unit_test_spec_template.md` §8 |
| AC-01 / AC-02 / AC-03 测试、本体 review | 在策略文档中有设计；来源文档未记录其通过运行的结果 | `15_testing_strategy.md` §13 |

## 4. workspace 内的单元测试

按 `README.md` 记录的每 crate 测试数：

| Crate | 测试数 | 焦点 |
|---|---|---|
| `gvpe-math` | 60 | 自研向量 / 四元数 / 矩阵 / 几何 |
| `gvpe-core` | 62 | 句柄、`PhysicsProfile`、`RuntimeDescriptor` |
| `gvpe-memory` | 26 | Arena / Pool / Slab |
| `gvpe-shape` | 12 | 形状描述 |
| `gvpe-collision` | 26 | broad + narrow phase |
| `gvpe-dynamics` | 19 | 刚体动力学 |
| `gvpe-solver` | 34 | Sequential Impulse + warm-start + sleep |
| `gvpe-scheduler` | 16 | 任务图 + 4 阶段调度 |
| `gvpe-ffi` | 25 | ABI 内嵌单测 |
| `gvpe-graph` | 13 | 预留接口 |
| `gvpe-mock` | 25 | FFI mock + 错误码矩阵 |
| `gvpe-it` | 21 | 跨 crate 集成 |

`README.md` 与 `BUILD_VERIFICATION.md` 均声明 workspace 合计 **357** 个单元 + 集成
测试，由 `cargo test --workspace` 一次跑过。注意上表每 crate 数字合计为 339，
即文档记录的每 crate 明细与文档记录的总数**并不自洽**；这 18 个测试的差额在来源
文档中没有任何解释。

## 5. `gvpe-mock` —— C ABI 表面测试工程

`gvpe-mock` 是独立的 workspace member crate，与生产 crate 共享 workspace。它验证
5 个 `extern "C"` 入口，作为 C 端集成（Unity DllImport / Unreal / Godot GDExtension）
的**前置单测**，并保证错误码矩阵诚实可靠。完整矩阵见 [[Error-Codes]]。

| 入口 | 用例 |
|---|---|
| `gvpe_ffi_runtime_create` | case_01, case_08 |
| `gvpe_ffi_runtime_destroy` | case_01（含 null no-op） |
| `gvpe_ffi_step` | case_02, case_05, case_06, case_08 |
| `gvpe_ffi_body_count` | case_03, case_05 |
| `gvpe_ffi_body_get_transform` | case_04, case_06, case_07, case_08 |

`MOCK_TEST_DESIGN.md` 明确**不覆盖**：C 端 native 编译产物（`*.a` / `*.dll` / `*.so`）
的 ABI 兼容性（属于 binding crate 的活）、真正的物理推进（v0.9 尚未接入
`gvpe-dynamics`）、性能基准（criterion 的活）、内存安全 sanitizer
（ASan / MSan / TSan，CI 层做）。

## 6. `gvpe-it` —— 跨 crate 集成测试

`gvpe-it` 覆盖 `gvpe-mock` 不覆盖的内部视角：数据流、类型转换、数值不变量。链路为
`gvpe-math`（`Vec3`/`Quat`/`Transform`）→ `gvpe-core`（`BodySpec` /
`RuntimeDescriptor`）→ `gvpe-ffi`（C ABI 出口），断言转换过程中无信息丢失。

| 用例 | 验证内容 |
|---|---|
| case_it_01 | `math` → `core` 数据流：`Vec3` translation 与 `Quat::from_euler_ypr` 往返（ε = 1e-6） |
| case_it_02 | `core` → `ffi`：读回的 transform 与单体金标准值一致 |
| case_it_03 | FFI 错误码透传：`step` → 0，`body_count` → 1，`get_transform(99)` → 4，`step(NaN)` → 7 |
| case_it_04 | 50 body 随机 fixture：全部 step 成功，transform 全部 finite |
| case_it_05 | byte layout：`size_of::<GvpeTransform>()` = 28，`align_of` = 4，rotation 字段偏移 = 12，`rotation[4]` 字节序为 `(x, y, z, w)` |
| case_it_06 | 端到端 round-trip：5 body、10 次 step、transform 全部有限、`body_count` 守恒 |
| case_it_07 | 金标准值自洽（`SingleBodyGoldenValues` 内部 5 元组互相一致） |
| case_it_08 | 随机 fixture 跨调用确定性（ChaCha8 seed） |
| case_it_09 | `body_count` 守恒：10 body、1000 次 step，计数仍为 10 |

`gvpe-it` 刻意**不**重复完整错误码矩阵（由 `gvpe-mock` 负责）、不测 C 端 native 调用
（属于 binding crate）、不测并发 / 线程安全——v0.9 skeleton 不内置锁，留待后续。

## 7. 确定性要求

确定性（AC-01）是一等要求而非副产品。`gvpe-mock` 的 fixture 设计把规则落到了
具体数值上：

| Fixture | 设计 | 可复现性 |
|---|---|---|
| `DeterministicFixture` | 完全无随机的固定数据：5 个 body 排成一列（X 轴 1m 间距）+ 1 个 Y 轴 body（半径 0.25、YPR 旋转 45°）。`body_count()` = 5（const）、`typical_dt()` = 1/60、`step_loops()` = 1024 | 可 `const` 构造；跨 OS / rustc / `rand` 版本 byte-for-byte 一致 |
| `StatisticalFixture` | 固定种子 `0xDEAD_BEEF_CAFE_F00D`、RNG `rand_chacha::ChaCha8Rng`、body 数默认 100、位置范围 ±100 m、半径 0.1~1.0 m、`dt` 范围 1/240~1/30 s | 固定种子，平台无关 |

statistical fixture **只断言不变量，不断言具体值**：

- 所有 body 的 translation / rotation 始终 finite（无 NaN/Inf 泄漏）；
- 256 次 step 全部返 0；
- step 循环后 `body_count` 不变。

设计文档给出了理由：Physis 是确定性物理引擎，但 v0.9 skeleton 的
`gvpe_ffi_step` 尚未接入 `gvpe-dynamics`；一旦接入，具体数值会跟着物理实现走。
因此 statistical fixture 只验证骨架不变量，避免后续集成时大改测试期望值。

在策略层面，AC-01 还额外要求 Graph / Vector 特性在构建中被编译掉
（GVPE-FR-001），因此确定性论断是针对纯仿真的。

## 8. 分层规格书模板

三份模板规定每一层测试必须写清什么。它们是模板而非已填写的规格书，但对结构有
明确规定。

### 8.1 单元测试规格书（`ut_spec_<crate>.md`）

每个 crate 必须在 MVP 启动前填写本模板实例。章节：测试环境（toolchain、目标 triple、
feature 组合、依赖工具）；公共 API 测试矩阵——**每个** `pub` 项至少要有 1 个 happy
path + 1 个 error path + 1 个 edge case；错误路径——每个返回 `Result<T, E>` 的函数
必须列出所有 `Err` 变体及触发输入；边界 / 数值稳定性用例；性能基准（criterion）；
`unsafe` 块测试（每个 `unsafe` 必须有 miri 验证）；feature-gate 验证；覆盖率目标；
以及 CI 勾选清单。

### 8.2 集成测试规格书（`it_spec_<scope>.md`）

章节：集成范围（哪些 crate、角色、如何集成）；接口契约测试——跨 crate 的公开 API
契约必须在此验证而不是单元测试；依赖方向验证（基于 `cargo tree` 的 AC-02，CI 阻断
任何新增的非法依赖边）；ABI 兼容测试（任何 `#[repr(C)]` 变更需自动检测 ABI 差异，
例如 bindgen 布局哈希；`test_abi_size_of_xxx` 用 `size_of` 锁定布局）；跨 crate 性能
/ 内存；C ABI 集成测试（工作流步 71）；失败注入 / 健壮性。

### 8.3 系统测试规格书

由 Release Manager 在 MVP 启动后撰写，覆盖工作流步 76-89：功能测试、取自典型游戏
场景的场景测试、性能测试、负荷测试、压力测试、安全 / 许可证测试，以及必须全绿的
通过标准汇总。

## 9. 覆盖率与质量目标

单元测试规格书 §8 给出的目标——这些是**目标，不是实测结果**：

| 指标 | 目标 | 测量方式 |
|---|---|---|
| 行覆盖率 | ≥ 80% | `cargo llvm-cov` |
| 分支覆盖率 | ≥ 70% | `cargo llvm-cov` |
| 公共 API 覆盖率 | 100% | 手动 + 自动化 |
| `unsafe` 块 miri 覆盖 | 100% | CI 强制 |

同一模板提出的 CI 集成：PR 跑 `cargo test --all-features` +
`cargo test --no-default-features` + `cargo clippy -- -D warnings`；`main` 额外跑
`cargo +nightly miri test` 与 `cargo bench`（按分支策略）。

## 10. 各层跑测方式

```bash
# 全 workspace
cargo test --workspace

# 单 crate
cargo test -p gvpe-math
cargo test -p gvpe-core

# 两个工具 crate 必须带 mock feature
cargo test -p gvpe-mock --features gvpe-ffi/mock
cargo test -p gvpe-it   --features gvpe-ffi/mock

# PowerShell 包装（合并 stdout/stderr 到 build_gvpe_mock.log / build_gvpe_it.log）
pwsh ./crates/gvpe-mock/scripts/run_mock_tests.ps1
pwsh ./crates/gvpe-it/scripts/run_it_tests.ps1

# 布局断言
cargo test --workspace layout_atlas

# MSRV 校验
cargo +1.75.0 check --workspace
```

`BUILD_VERIFICATION.md` 记录了两个坑：`cargo test -p gvpe-ffi` **不会**自动启用
`mock` feature；`gvpe-it` 不加 `--features gvpe-ffi/mock` 会编译失败。退出码 `0`
表示全过，非 0 表示至少 1 个用例 FAIL / ERROR。见 [[Build-and-Testing]]。

## 11. 已知缺口

| 缺口 | 后续动作 |
|---|---|
| 真正的物理推进（integrate / project） | v0.10+ 集成 `gvpe-dynamics` 后，加物理不变量测试（动量守恒 / 能量有界） |
| `add_body` FFI 入口 | v0.10+ 集成 `gvpe-dynamics`；同时删除 `with_descriptor` / `mock_*` 测试钩子 |
| `DanglingHandle` 真 generation 校验 | v0.10+ 集成 `Slab` 后，用真 generation 字段替代 mock 标志 |
| C 端 native 跨语言集成 | `gvpe-unity` / `gvpe-unreal` / `gvpe-godot` binding crate 范围 |
| 并发 / 线程安全 | 推迟；v0.9 skeleton 不内置锁 |
| 性能基准 | `criterion` bench，由预算文档强制要求；见 [[Performance]] |

## 来源文档

- [`docs/03_cross_cutting/15_testing_strategy.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/03_cross_cutting/15_testing_strategy.md) — 测试层级、确定性、依赖隔离、Compiler 往返（GVPE-DOC-15，v0.2）
- [`docs/IT_TEST_DESIGN.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/IT_TEST_DESIGN.md) — `gvpe-it` 跨 crate 集成测试设计（v0.1，2026-09-01）
- [`docs/MOCK_TEST_DESIGN.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/MOCK_TEST_DESIGN.md) — `gvpe-mock` C ABI 测试工程、fixture、错误码矩阵（v0.2，2026-08-31）
- [`docs/06_process/29_unit_test_spec_template.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/06_process/29_unit_test_spec_template.md) — 单元测试规格书模板与覆盖率目标
- [`docs/06_process/30_integration_test_spec_template.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/06_process/30_integration_test_spec_template.md) — 集成测试规格书模板、ABI 兼容、依赖方向
- [`docs/06_process/32_system_test_spec_template.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/06_process/32_system_test_spec_template.md) — 系统测试规格书模板
- [`README.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/README.md) 与 [`BUILD_VERIFICATION.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/BUILD_VERIFICATION.md) — 每 crate 测试数、跑测命令、已知坑
