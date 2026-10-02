# FFI / C ABI

**语言：** [English](FFI) | 中文

`gvpe-ffi` 是引擎**唯一**的对外接口。全部宿主绑定——Unity、Unreal、Godot、自研 C++ 引擎——都经由同一套 C ABI 表面。设计上刻意不设"一个引擎一套 FFI 层"，也不允许绕过 C ABI 直连 Rust crate 的路径。

## 原则：C ABI First

这条边界是**类型级**保证，而不仅是约定。跨边界的只允许**不透明句柄**与 **POD 结构**。Rust 泛型、trait object、带负载的 enum、`Result`、`String`、`Vec` 一律不得外溢。

## 当前表面

经 `crates/gvpe-ffi/src/lib.rs` 实证（共 9 个 `#[no_mangle]` 符号）。

**5 个常态入口**（v0.9 skeleton，均有 `catch_unwind` 包裹）：

```rust
#[no_mangle]
pub extern "C" fn gvpe_ffi_runtime_create() -> *mut GvpeRuntime;

#[no_mangle]
pub extern "C" fn gvpe_ffi_runtime_destroy(handle: *mut GvpeRuntime);

#[no_mangle]
pub extern "C" fn gvpe_ffi_step(handle: *mut GvpeRuntime, dt: f32) -> i32;

#[no_mangle]
pub extern "C" fn gvpe_ffi_body_count(handle: *mut GvpeRuntime) -> i32;

#[no_mangle]
pub extern "C" fn gvpe_ffi_body_get_transform(
    handle: *mut GvpeRuntime,
    body_idx: u32,
    out: *mut GvpeTransform,
) -> i32;
```

**4 个 mock 钩子**，仅在 `#[cfg(feature = "mock")]` 下编译，并标注 `#[doc(hidden)]`：

```rust
pub unsafe extern "C" fn gvpe_ffi_mock_mark_destroyed(handle: *mut GvpeRuntime);
pub unsafe extern "C" fn gvpe_ffi_mock_inject_core_error(handle: *mut GvpeRuntime, _code: i32);
pub unsafe extern "C" fn gvpe_ffi_mock_panic_on_next(handle: *mut GvpeRuntime);
pub unsafe extern "C" fn gvpe_ffi_mock_strict_empty_once(handle: *mut GvpeRuntime);
```

它们用于让错误码全矩阵在测试中可达。**生产构建绝不要启用 `mock` feature**——它同时会暴露 `GvpeRuntime::with_descriptor` 构造器。

### 设计与实现之间的差距

FFI 设计文档勾勒的目标表面尚未全部建成。在此明确列出，避免集成方照着不存在的接口写代码：

| 设计目标 | 状态 |
|---|---|
| `gvpe_abi_version()` 启动期版本校验 | **未实现。** 当前不存在任何 ABI 版本符号。 |
| 批量状态读取（`gvpe_get_body_states`，一次取 N 个 body） | **未实现。** 目前通过 `gvpe_ffi_body_get_transform` 逐体读取。 |
| 含线速度/角速度的 `GvpeBodyState` POD | **未实现。** `GvpeTransform` 仅含平移与旋转。 |
| 以 POD 形式传入的 `GvpeRuntimeDescriptor` | **未实现。** `gvpe_ffi_runtime_create()` 无参数；描述符经 `mock` 门控的 `with_descriptor` 传入。 |

`GvpeTransform` 为 28 字节（3 × `f32` 平移 + 4 × `f32` 旋转），由布局测试断言。

## 错误码

所有入口成功返回 `0`，否则返回小整数错误码。

| 错误码 | 变体 | 含义 |
|---|---|---|
| `0` | `Ok` | 成功 |
| `1` | `NullHandle` | 句柄或输出指针为 null |
| `2` | `DanglingHandle` | 句柄已被销毁（可经 `mock` 钩子触发） |
| `3` | `EmptyRuntime` | 运行时内无刚体 |
| `4` | `BodyOutOfBounds` | `body_idx >= body_count()` |
| `5` | `Core` | core crate 上报的错误 |
| `6` | `Panic` | 内部 panic 被 `catch_unwind` 捕获 |
| `7` | `Unknown` | 兜底 |

完整目录与回归矩阵见 [[Error-Codes]]。

## 绑定规则

以下为硬约束，而非风格建议：

1. **只允许不透明句柄与 POD。** `GvpeRuntime` 是 `#[repr(transparent)]` 包裹的 `*mut RuntimeInner`。C 端可持有该指针并回传，但**不可解引用**。
2. **每个 `extern "C"` 必须 `catch_unwind`。** panic 跨 FFI 边界展开属未定义行为。所有入口均已包裹，被捕获的 panic 以错误码 `6` 返回。
3. **批量数据必须批量传，不逐体传。** 宿主在循环里逐体调 FFI 会彻底抵消低开销边界的意义。（尚未落地，见上文差距表。）
4. **绑定启动时校验 ABI 版本。**（待落地，见差距表。）

## 各引擎绑定层

| 引擎 | 绑定语言 | 路径 |
|---|---|---|
| Unity | C#（P/Invoke） | 经 C ABI |
| Unreal | C++（直接链接） | 经 C ABI |
| Godot | GDExtension（Rust-native） | 若 Rust 绑定允许直接链接 `gvpe-core` 则可直连；该路径不跨 C 边界，故不受 POD-only 规则约束 |
| 自研 C++ 引擎 | C++ | 经 C ABI |

帧循环由宿主驱动。本引擎不是回调驱动或推送式：宿主每帧用自己的 `dt` 调用 `gvpe_ffi_step`，再回读状态。

## 延伸阅读

- [[Architecture]] —— 为什么 ABI 是唯一边界
- [[Error-Codes]] —— 完整错误码目录与回归矩阵
- [[Testing-Strategy]] —— ABI 如何被验证

## 来源文档

- [`crates/gvpe-ffi/src/lib.rs`](https://github.com/UlyssesLeoLee/Physis/blob/main/crates/gvpe-ffi/src/lib.rs) —— 已实现表面、错误码与 POD 布局的权威来源
- [`docs/02_modules/10_ffi_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/10_ffi_design.md)（GVPE-DOC-10）—— 目标 C ABI 设计
- [`docs/04_detailed_design/55_error_code_catalog.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/55_error_code_catalog.md) —— 错误码目录与 mock 矩阵
- [`docs/MOCK_TEST_DESIGN.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/MOCK_TEST_DESIGN.md) —— FFI mock feature 设计
