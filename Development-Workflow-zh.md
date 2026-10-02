# 开发流程与分支模型

**语言：** [English](Development-Workflow) | 中文

## 分支模型

| 分支 | 角色 | 何时合并到 `main` |
|---|---|---|
| `main` | **发布源。** 每条 commit 都过 CI、miri 抽样与设计评审。 | ——（`dev` 合并的目标） |
| `dev` | **集成源。** 持续吸收 `feat/*` 分支，可能在一段时间内领先 `main`。 | 经评审 |
| `feat/v0.X-*` | 单一 crate、单一阶段的工作。 | 单阶段完成且测试绿 → `dev` |
| `fix/*` | hotfix 或重构。 | 走 PR → `main` 或 `dev` |

按策略，特性分支是短命的。集成先经 `dev`，`main` 只从经评审的 `dev` 工作中切出。

## 合并门禁

不靠口头断言合入。一个 crate 落地前：

1. `cargo fmt --all -- --check` 通过。
2. `cargo check --workspace` 在三种 feature 组合下均通过（默认、`--all-features`、`--no-default-features`）。
3. `cargo test --workspace` 全绿。
4. 已跑过构建验证清单。参见 [[Build-and-Testing]]。
5. `cargo deny check` 通过 —— 失败即意味着禁止依赖进入了依赖树。参见 [[Design-Principles]]。
6. 对仿真空间 crate 执行 `cargo tree`，输出中不出现图谱/向量/编译器/AI/3DGS crate。参见 [[Architecture]]。
7. MSRV 1.75 仍可构建。

若合入破坏门禁，则不合入。失败会作为 issue 提出并标注 `Blocker` 或 `High` 等级，而不是绕过。

## commit message 约定

`type(scope): 摘要`，scope 命名 crate 或文档域：

```
feat(ffi): mock feature hooks - 4 extern C 入口 + with_descriptor 构造器
ffi(ut): 内联 9 测试迁出到 tests/abi.rs (21 测试覆盖 API/ABI 布局/确定性)
math(ut): proptest 属性测试 Quat/Rotation/Projection/Trig 幂等性 + 正交性
docs(plan): v0.10.1-rev-2026-09-19 - §6 落档 9/19 分支清理
chore(gitignore): 兜底 agent 临时文件
```

在用类型：`feat`、`docs`、`chore`、`merge`，scope 侧使用 `ut`（单元测试）与 `it`（集成测试）。commit body 记录所实现的设计文档，使改动可从需求一路追溯到代码行。

## CI

`.github/workflows/ci.yml` 运行多平台矩阵。`Cargo.toml` 中的 workspace lint 是刻意分级的：

| 组别 | 级别 | 原因 |
|---|---|---|
| `correctness`、`suspicious`（clippy） | `deny` | 真正的 bug 类别，不可妥协 |
| `pedantic`、`nursery`（clippy） | `warn` | nitpick 量大；MVP 阶段优先正确性而非 lint 噪声 |
| `unsafe_op_in_unsafe_fn`、`unused_unsafe`、`missing_debug_implementations`、`missing_docs`、`rust_2018_idioms` | `deny` | Rust 层面的安全与文档纪律 |
| `non_ascii_idents` | `warn` | 支持中文注释，但标识符保持 ASCII |
| `module_name_repetitions`、`must_use_candidate`、`cast_possible_truncation` 等 | `allow` | 实践中 deny 噪声过大 |

## unsafe 代码

MVP 目标是 `unsafe` 块总数**少于 30** 个。每新增一个必须在 unsafe 清单中登记，且 `// SAFETY:` 注释必须与代码真实对应。关键 crate —— `gvpe-memory`、`gvpe-ffi`，以及任何含 `unsafe` 的调度类 crate —— 在 miri 下验证。参见 [[Performance]]。

## 流程文档

仓库在 `docs/06_process/` 下带有一整套流程模板，覆盖 pull request、代码评审、发布、复盘、设计评审、变更申请、hotfix runbook、回顾、测试总结、QA 审计、UAT、验收证书与状态报告。这些是**模板**——请填写它们，而不是另发明格式。

## 延伸阅读

- [[Build-and-Testing]] —— 具体命令
- [[Crates]] —— 你正在改的东西
- [[Documentation-Index]] —— 设计文档在哪里

## 来源文档

- [`README.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/README.md) —— 分支表与构建命令
- [`BUILD_VERIFICATION.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/BUILD_VERIFICATION.md) —— 强制门禁清单
- [`Cargo.toml`](https://github.com/UlyssesLeoLee/Physis/blob/main/Cargo.toml) —— workspace lint 级别
- [`docs/06_process/28_workflow.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/06_process/28_workflow.md) —— 150 步流程定义
