# 错误码

**语言：** [English](Error-Codes) | 中文

Physis 的错误通过四个层次暴露：crate 内部的类型化 Rust 枚举、crate 边界的统一
`gvpe-core` 错误类型转换、内部 crate 使用的 `u32` 编码空间，以及 C ABI 上的一小段
`i32` 编码空间。本页转录权威目录（catalog），并说明编码如何跨越边界、以及每个编码
如何被回归测试覆盖。

相关页面：[[FFI]]、[[Crates]]、[[Testing-Strategy]]、[[Design-Principles]]。

## 1. 错误传递模型

依据
[`55_error_code_catalog.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/55_error_code_catalog.md)
§1.1 的错误模型总览：

| 层次 | 机制 |
|---|---|
| crate 内部 | `Result<T, E>` + 具体 `thiserror` derive 枚举 |
| crate 边界 | 具体错误类型转换为 `gvpe-core` 定义的统一错误类型（`RuntimeError` / `CompileError` / `ShapeError` 等） |
| FFI 边界（`gvpe-ffi`） | 错误枚举 → C 错误码（`GVPE_E_*`） |
| panic | 核心 crate 视为 bug；FFI 边界 `catch_unwind` 转为 `GVPE_E_PANIC` |

## 2. 错误码分配规则

依据同一目录 §1.2：

- 错误码类型为 `u32`；
- `0` = 成功（`GVPE_OK`）；
- **高 16 位** = crate 标识，与 `04_architecture.md` §4.1 拓扑一致；
- **低 16 位** = crate 内错误序号；
- 目录给出的示例：`GVPE_E_SOLVER_NO_CONVERGE = 0x0007_0001`（crate 7 = `gvpe-solver`
  的 1 号错误）。

## 3. `gvpe-core`（crate 标识 `0x0002`）

| 错误类型 | 错误码 | 触发条件 | 恢复建议 | FFI 错误名 |
|---|---|---|---|---|
| `HandleError::Stale` | `0x0002_0001` | handle 引用已 free 的资源 | 重新获取 handle | `GVPE_E_INVALID_HANDLE` |
| `HandleError::Invalid` | `0x0002_0002` | handle 编码非法 | 重新获取 handle | `GVPE_E_INVALID_HANDLE` |
| `ProfileError::MissingField` | `0x0002_0010` | `PhysicsProfile` 必填字段缺失 | 重新构造 | `GVPE_E_INVALID_PROFILE` |
| `ProfileError::InconsistentField` | `0x0002_0011` | 字段值违反不变式（如 mass ≤ 0 + 静态） | 重新构造 | `GVPE_E_INVALID_PROFILE` |
| `DescriptorError::Empty` | `0x0002_0020` | `RuntimeDescriptor` 无 body | 添加 body | `GVPE_E_EMPTY_DESCRIPTOR` |
| `DescriptorError::ShapeConflict` | `0x0002_0021` | shape 引用与 profile 冲突 | 修正 | `GVPE_E_INVALID_DESCRIPTOR` |
| `LodError::NotSupported` | `0x0002_0030` | MVP 仅 LOD0，请求其他 LOD | 改用 LOD0 | `GVPE_E_NOT_SUPPORTED` |

## 4. `gvpe-memory`（crate 标识 `0x0003`）

| 错误类型 | 错误码 | 触发条件 | 恢复建议 | FFI 错误名 |
|---|---|---|---|---|
| `ArenaError::Overflow` | `0x0003_0001` | arena 预分配耗尽 | 调大 arena | `GVPE_E_OUT_OF_MEMORY` |
| `PoolError::Exhausted` | `0x0003_0002` | pool 满 | 调大 pool | `GVPE_E_OUT_OF_MEMORY` |
| `PoolError::InvalidIndex` | `0x0003_0003` | 索引越界或 double-free | 重新获取 | `GVPE_E_INVALID_INDEX` |
| `SlabError::GenerationMismatch` | `0x0003_0004` | slab 世代不匹配（use-after-free） | 重新获取 | `GVPE_E_INVALID_HANDLE` |

这些错误码守护的分配器设计见 [[Memory-and-Layout]]。

## 5. `gvpe-shape`（crate 标识 `0x0004`）

| 错误类型 | 错误码 | 触发条件 | 恢复建议 | FFI 错误名 |
|---|---|---|---|---|
| `ShapeError::Unsupported` | `0x0004_0001` | shape 类型未实现（如 MVP 中 ConvexHull） | 改用支持 shape | `GVPE_E_NOT_SUPPORTED` |
| `ShapeError::Degenerate` | `0x0004_0002` | shape 参数退化（如 half_extent = 0） | 修正 shape | `GVPE_E_INVALID_SHAPE` |
| `ShapeError::NaN` | `0x0004_0003` | shape 参数含 NaN | 修正 shape | `GVPE_E_INVALID_SHAPE` |

## 6. `gvpe-collision`（crate 标识 `0x0005`）

| 错误类型 | 错误码 | 触发条件 | 恢复建议 | FFI 错误名 |
|---|---|---|---|---|
| `BroadPhaseError::TooManyPairs` | `0x0005_0001` | broad phase 输出对数超阈值 | 调阈值 / 减少 body | `GVPE_E_TOO_MANY` |
| `NarrowPhaseError::Numerical` | `0x0005_0010` | SAT/GJK 数值不收敛 | 调整 tolerance | `GVPE_E_NUMERICAL` |
| `ManifoldError::Empty` | `0x0005_0020` | 应有接触但 manifold 为空 | 调整 skin width | `GVPE_E_NO_CONTACT` |
| `CcdError::MaxIterations` | `0x0005_0030` | conservative advancement 达到最大迭代 | 调大 max iter | `GVPE_E_TOO_MANY` |

这些错误码在管线中的产生位置见 [[Collision-and-Solver]]。

## 7. `gvpe-dynamics`（crate 标识 `0x0006`）

| 错误类型 | 错误码 | 触发条件 | 恢复建议 | FFI 错误名 |
|---|---|---|---|---|
| `BodyError::InvalidMass` | `0x0006_0001` | mass ≤ 0 且非 static | 修正 profile | `GVPE_E_INVALID_PROFILE` |
| `BodyError::InvalidInertia` | `0x0006_0002` | inertia tensor 退化 | 修正 profile | `GVPE_E_INVALID_PROFILE` |
| `IntegrateError::NaN` | `0x0006_0010` | 积分后产生 NaN | 报错（视为 bug） | `GVPE_E_INTERNAL` |
| `IntegrateError::Inf` | `0x0006_0011` | 积分后产生 Inf | 报错（视为 bug） | `GVPE_E_INTERNAL` |

## 8. `gvpe-solver`（crate 标识 `0x0007`）

| 错误类型 | 错误码 | 触发条件 | 恢复建议 | FFI 错误名 |
|---|---|---|---|---|
| `ConstraintError::Degenerate` | `0x0007_0001` | constraint 退化（mass=0 + 静态） | 修正 | `GVPE_E_INVALID_PROFILE` |
| `SolverError::NoConverge` | `0x0007_0010` | 迭代达到上限仍未收敛 | 增 iter / 减小 dt | `GVPE_E_NOT_CONVERGE` |
| `SolverError::Numerical` | `0x0007_0011` | 求解过程数值异常 | 报 bug | `GVPE_E_NUMERICAL` |
| `SleepError::InconsistentState` | `0x0007_0020` | sleep 状态机不一致 | 报 bug | `GVPE_E_INTERNAL` |

## 9. `gvpe-island`（crate 标识 `0x0008`，保留）

| 错误类型 | 错误码 | 触发条件 | 恢复建议 | FFI 错误名 |
|---|---|---|---|---|
| `IslandError::Overflow` | `0x0008_0001` | 岛数 / 大小超阈值 | 调阈值 | `GVPE_E_TOO_MANY` |

## 10. `gvpe-scheduler`（crate 标识 `0x0009`）

| 错误类型 | 错误码 | 触发条件 | 恢复建议 | FFI 错误名 |
|---|---|---|---|---|
| `JobError::Invalid` | `0x0009_0001` | job 句柄无效 | 重新提交 | `GVPE_E_INVALID_HANDLE` |
| `SchedulerError::Shutdown` | `0x0009_0010` | scheduler 已关闭 | 重新初始化 | `GVPE_E_SHUTDOWN` |

调度器设计见 [[Parallelism]]。

## 11. `gvpe-ffi`（crate 标识 `0x000B`）—— 已落地的 `i32` 编码空间

这是唯一与实际实现对齐的编码空间：目录将其锚定到
`crates/gvpe-ffi/src/lib.rs:76-127`（`FfiError` enum + `code()` 方法）。C ABI 端仅传
`i32`（由 `FfiError::code()` 派生），非 0 即错误码。错误码空间为 **1~7**，
`0` 保留给成功。

| 错误类型 | 错误码（`i32`） | 触发条件 | 恢复建议 | FFI 错误名 |
|---|---|---|---|---|
| `FfiError::NullHandle` | **1** | 句柄为空指针（`*mut GvpeRuntime` 为 null 或已 free） | 集成方重新 `gvpe_ffi_runtime_create` | `GVPE_E_NULL` |
| `FfiError::DanglingHandle` | **2** | 句柄指向已销毁的 `RuntimeInner`；v0.9 skeleton 用 `mock_mark_destroyed` 注入，v0.10+ 改真 `Slab` generation 校验 | 重新创建句柄 | `GVPE_E_DANGLING_HANDLE` |
| `FfiError::EmptyRuntime` | **3** | Runtime 内无 body；v0.9 默认允许，mock `strict_empty_once` 可触发严格模式 | 添加 body 或接受空场景 | `GVPE_E_EMPTY_RUNTIME` |
| `FfiError::BodyOutOfBounds { idx, count }` | **4** | body 索引越界（`idx >= count`） | 检查 body_count 后再调 | `GVPE_E_BODY_OUT_OF_BOUNDS` |
| `FfiError::Core(CoreError)` | **5** | 透传 `gvpe-core` 错误（如 `CoreError::DescriptorEmpty` / `BodyIndexOutOfBounds`） | 按具体 CoreError 处理 | `GVPE_E_CORE` |
| `FfiError::Panic` | **6** | `catch_unwind` 捕获到边界 panic（mock 钩子注入或真实 bug） | 报 bug；集成方建议 abort 进程 | `GVPE_E_PANIC` |
| `FfiError::Unknown` | **7** | 兜底错误（dt 校验失败 / NaN dt / 负 dt / `usize` → `u32` 转换失败 / buffer 长度不足等） | 修正参数 | `GVPE_E_UNKNOWN` |

目录明确给出两条规则：

- 顺序由 `FfiError::code()` 的 `match` 决定。**新增变体必须同步更新 `code()`**，
  否则 C 端拿到的 `i32` 不在 1~7 范围内。
- `DanglingHandle` 是临时实现。v0.9 skeleton 不实现真 generation 校验，改用
  `#[cfg(feature = "mock")]` 字段 `RuntimeInner.mock_mark_destroyed` 模拟；v0.10+
  集成 `Slab<BodyState>` 后该 mock 字段退出。

## 12. 通用错误码

| 错误码 | 含义 |
|---|---|
| `0x0000_0000`（`GVPE_OK`） | 成功 |
| `0x0001_0001`（`GVPE_E_INVALID_ARG`） | 通用非法参数 |
| `0x0001_0002`（`GVPE_E_OUT_OF_MEMORY`） | 通用 OOM |
| `0x0001_0003`（`GVPE_E_INTERNAL`） | 通用内部错误（视为 bug） |
| `0x0001_0004`（`GVPE_E_NOT_SUPPORTED`） | 通用不支持 |
| `0x0001_0005`（`GVPE_E_PANIC`） | panic 跨 FFI 边界 |
| `0x0001_0006`（`GVPE_E_NULL`） | NULL 指针 |

## 13. 保留 crate 表

目录中有三张表被明确标注为**预留**，因为对应 crate 在 workspace `[members]`
（`Cargo.toml:13-15`）中被注释掉，功能改由内嵌的 `gvpe-ffi::RuntimeInner` +
`GvpeRuntime` 承担。此处为完整性转录，crate 重新激活时即生效。

| Crate | 错误码 | 状态 |
|---|---|---|
| `gvpe-runtime`（`0x000A`） | `0x000A_0001` `NotInit` → `GVPE_E_NOT_INIT`；`0x000A_0002` `AlreadyInit` → `GVPE_E_ALREADY_INIT`；`0x000A_0010` `StepFailed` → `GVPE_E_STEP_FAILED`；`0x000A_0020` `AbiMismatch` → `GVPE_E_ABI_MISMATCH` | `[members]` 中注释掉；预留表 |
| `gvpe-compiler`（`0x000D`） | `0x000D_0001` `UnsupportedModel` → `GVPE_E_NOT_SUPPORTED`；`0x000D_0002` `InvalidGraph` → `GVPE_E_INVALID_GRAPH`；`0x000D_0003` `Validation` → `GVPE_E_VALIDATION` | 注释掉；预留表 |
| `gvpe-vector`（`0x000E`） | `0x000E_0001` `Empty` → `GVPE_E_EMPTY`；`0x000E_0002` `DimensionMismatch` → `GVPE_E_INVALID_QUERY`；`0x000E_0003` `TypeMismatch` → `GVPE_E_TYPE_MISMATCH` | 注释掉；预留表 |

注：目录把 `gvpe-runtime` 表打印了**两次**——一次是 §2.9，一次是带预留状态说明的
§2.12。两处的 4 个错误码与 FFI 错误名完全一致，因此本页只列一次。

## 14. 错误码如何跨越 C ABI

依据 [`10_ffi_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/10_ffi_design.md)：

- **C ABI First。** 所有宿主绑定（Unity C#/P-Invoke、Unreal C++、自研 C++ 引擎）
  统一走 `gvpe-ffi` 这一套 C ABI 表面，不为不同引擎分别维护一套独立的 FFI 层。
  绕过 `gvpe-ffi` 直通 crate 被禁止——唯一有文档记录的例外是 Godot GDExtension，
  它可直接链接 `gvpe-core`，因此根本不触及 C 边界。
- **仅 POD。** 跨边界只允许不透明句柄与 POD 结构；Rust 泛型、trait object、
  带负载的 enum、`Result`、`String`、`Vec` 一律不得外溢。
- **返回码形态。** 目录 §3.1 的协议返回 `uint32_t`，`0` 为 OK，非 0 为错误码。
  注意 FFI 设计文档自身的表面草案写的是 `void gvpe_step(...)`；真正承载错误码的是
  目录的 `u32` 形态。
- **详细错误信息（可选）。** `gvpe_error_t` 结构体携带 `code`、`line`、`file` 和
  静态 `message` 字符串，通过 `gvpe_get_last_error` 获取。错误字符串为**静态常量**，
  集成方**不**释放；多线程场景下每个 thread 有独立的 last-error buffer。
- **panic 边界。** 所有 `extern "C"` 函数必须用 `catch_unwind` 包裹，否则 panic 跨边界
  展开构成未定义行为。
- **ABI 版本校验。** `gvpe_abi_version()` 必须在每个宿主绑定启动时检查。
- **批量而非逐体。** 所有批量数据交换必须走批量接口；宿主侧在循环中逐体调用是
  反模式，会彻底抵消低开销 ABI 的设计意义。

## 15. crate 内部的错误处理纪律

依据目录 §4：

- 使用 `Result<T, E>` + `?` + `#[derive(thiserror::Error)]`；
- **不**在核心 crate 使用 `anyhow`（与 `26_tech_selection.md` §18.8 一致）；
- **不**在核心 crate 使用 `unwrap` / `expect`，除非有充分理由并附 `// SAFETY:` 注释；
- 错误信息应可定位（包含字段名 / 索引 / 数值等）；
- 所有 `GVPE_E_*` 错误码在头文件 doc 中说明。

## 16. 每个错误码如何被回归测试

`gvpe-mock` 是错误码矩阵回归测试工程。它是独立的 workspace member crate，与生产
crate 共享 workspace，职责是验证 `FfiError::code()` 返回的 `i32` 与 C 端语义一致，
防止集成方按错误码分发逻辑时拿到意外值。

依据 [`MOCK_TEST_DESIGN.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/MOCK_TEST_DESIGN.md)
§2.2：

| 变体 | code | 触发路径 | 覆盖用例 |
|---|---|---|---|
| (success) | 0 | create 返 non-null / step 正常 dt | case_01, case_02, case_13 |
| `NullHandle` | 1 | `step(null)` / `get_transform(null)` / null out | case_02, case_04, case_07, case_13 |
| `DanglingHandle` | 2 | `gvpe_ffi_mock_mark_destroyed` 注入 | case_09, case_13 |
| `EmptyRuntime` | 3 | `gvpe_ffi_mock_strict_empty_once` 注入 | case_10, case_13 |
| `BodyOutOfBounds` | 4 | `idx >= body_count` / `idx = u32::MAX` | case_04, case_07, case_08, case_13 |
| `Core` | 5 | `gvpe_ffi_mock_inject_core_error` 注入 | case_11, case_13 |
| `Panic` | 6 | `gvpe_ffi_mock_panic_on_next` 注入 → `catch_unwind` | case_12, case_13 |
| `Unknown` | 7 | NaN dt / 负 dt | case_02, case_07, case_13 |

7 个错误码全部覆盖，完整 `0~7` 矩阵在 `case_13` 中作为单个回归用例一次性跑完：
若改动 FFI 入口逻辑改变了 7 码的触发路径，`case_13` 立刻报红。

### 16.1 为什么 4 个错误码需要注入钩子

`MOCK_TEST_DESIGN.md` §6.1 指出，在 v0.9 skeleton 下有 4 个变体在**结构上不可达**：

| 错误码 | v0.9 下不可达的原因 |
|---|---|
| `DanglingHandle(2)` | `RuntimeInner` 无 `generation` 字段，destroy 后句柄立即被 `Box::from_raw` 释放，二次 use 是 UB 而非错误码 |
| `EmptyRuntime(3)` | `step` / `body_count` / `body_get_transform` 全部不区分空 runtime，生产语义允许"空场景" |
| `Core(5)` | `FfiError::Core(gvpe_core::CoreError)` 仅在 v0.9 死代码（`#[from] CoreError`）路径上构造，实际无 FFI 入口透传 |
| `Panic(6)` | `catch_unwind` 防御层在位，但 v0.9 路径上无任何 `panic!()` 调用，无触发器 |

4 个钩子补上了这个缺口，每个钩子一次性触发后即被消费：

| 钩子（`extern "C"`） | 错误码 | 用例 |
|---|---|---|
| `gvpe_ffi_mock_mark_destroyed(handle)` | `DanglingHandle(2)` | case_09 |
| `gvpe_ffi_mock_strict_empty_once(handle)` | `EmptyRuntime(3)`，仅 `step` 入口 | case_10 |
| `gvpe_ffi_mock_inject_core_error(handle, _code)` | `Core(5)`；`i32` 仅为占位 | case_11 |
| `gvpe_ffi_mock_panic_on_next(handle)` | `Panic(6)`；`panic!()` 必须在 `catch_unwind` 闭包**内部** | case_12 |

### 16.2 mock feature 门控与调用顺序

- 钩子位于 `#[cfg(feature = "mock")]` 下的 4 个 `RuntimeInner` 字段：
  `mock_mark_destroyed` / `mock_inject_core_error` / `mock_panic_on_next` /
  `mock_strict_empty_once`。仅在 `cargo test --features gvpe-ffi/mock` 或
  `gvpe-mock` / `gvpe-it` 跑测时启用。生产构建下这些字段、钩子函数和
  `check_mock_flags` **全部不编译**。
- 内部辅助函数 `check_mock_flags(inner: &mut RuntimeInner) -> Option<FfiError>` 由
  3 个 FFI 入口（`step` / `body_count` / `body_get_transform`）调用，位置在
  `NullHandle` 检查**之后**、`DescriptorEmpty` 等业务检查**之前**。
- `EmptyRuntime` 严格模式仅在 `step` 入口生效；`body_count` 与
  `body_get_transform` 不区分空 runtime 是 v0.9 的合理设计，生产端保留。

跑测方式：`cargo test -p gvpe-mock`，或
`pwsh ./crates/gvpe-mock/scripts/run_mock_tests.ps1`（跑 `--test ffi_surface`
（case_01~08）与 `--test error_code_matrix`（case_09~13），带 `--test-threads=1`，
任一失败返回非 0 退出码）。见 [[Build-and-Testing]] 与 [[Testing-Strategy]]。

## 来源文档

- [`docs/04_detailed_design/55_error_code_catalog.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/55_error_code_catalog.md) — 错误码目录（权威登记表，GVPE-DOC-55，v0.2，2026-09-19）
- [`docs/02_modules/10_ffi_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/10_ffi_design.md) — C ABI 设计、绑定规则、POD 数据模型（GVPE-DOC-10，v0.2）
- [`docs/MOCK_TEST_DESIGN.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/MOCK_TEST_DESIGN.md) — 错误码矩阵工程、mock 钩子、`gvpe-mock` 用例（v0.2，2026-08-31）
