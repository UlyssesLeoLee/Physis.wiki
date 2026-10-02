# 设计原则与硬禁止

**语言：** [English](Design-Principles) | 中文

Physis 受一组 **binding 禁令**（硬禁止）约束。它们不是风格偏好——每一份下游设计文档都必须能逐条说明自己尊重了哪一条、又是如何遵守的。答不上来的设计不予接受。

## 必须穿越所有未来变更而存活的不变式

> 即使在 Graph、Vector、AI、3DGS **全部被禁用**的极限情况下，Rust Runtime 单独存在时仍必须是一个完整、可独立运行、商用实时级、自研的物理引擎，并且必须可经 C ABI 被宿主游戏引擎调用。

任何后续会破坏该不变式的设计，必须被拒绝或重设计，**不得**通过"豁免"绕过。该不变式在愿景文档中记为 `GVPE-NFR-001` / `GVPE-NFR-002` 及 §0.5。

## 六条硬禁止

| ID | 禁止事项 |
|---|---|
| `GVPE-PROHIBIT-01` | 不得以第三方完整物理引擎作为核心 Runtime。 |
| `GVPE-PROHIBIT-02` | 不得对现有物理引擎进行薄包装后以自研名义呈现。 |
| `GVPE-PROHIBIT-03` | 不得让任何图数据库执行实时物理求解。 |
| `GVPE-PROHIBIT-04` | 不得让任何向量数据库进入 per-frame 热路径。 |
| `GVPE-PROHIBIT-05` | 不得让任何 LLM / AI 替代基础数值物理。 |
| `GVPE-PROHIBIT-06` | 不得为追求架构优雅而牺牲实时性能。 |

这六条对每份下游文档均具 binding 效力（`GVPE-NFR-003`）。每份文档都应携带一张逐条声明合规关系的表。

## 机械层面的落地方式

禁令不只是文字，它是被检查的：

| 机制 | 阻断什么 |
|---|---|
| **依赖矩阵**（`60_module_dependency_matrix.md`） | 空间之间的反向箭头；仿真 crate 依赖图谱/向量/编译器/AI/3DGS crate。用 `cargo tree` 验证——参见 [[Architecture]]。 |
| **`cargo deny`** | 在许可证/公告层面封禁特定 crate。失败即意味着禁止依赖（Rapier、glam、tch、parking_lot 等）进入了依赖树。CI 必跑；参见 [[Build-and-Testing]]。 |
| **CI 工作流**（`.github/workflows/ci.yml`） | correctness / suspicious / style 组 clippy deny、格式检查、MSRV 构建、多平台矩阵。 |
| **自研数学的 grep 门禁** | 数学、物理、碰撞核心在 `gvpe-math` 中自研，不得外包给 glam / nalgebra / cgmath / ultraviolet。 |
| **热路径审查** | 向量空间运行频率为 1~30 Hz 或事件触发，绝不 per physics step。 |

需要区分：被封禁的依赖清单（`Rapier`、`glam`、`tch`、`parking_lot` 等）是在 `cargo deny` 层强制，而**禁令本身是架构性的**。两者互相加固——依赖检查是禁令的机械投影。

## 长期流水线

六条禁令的存在是为了让下面这条流水线保持诚实：前几个阶段都是离线且仅供参考，只有最后几步是实时的。

```
Observation → Physical Interpretation → Physics Signature → Vector Retrieval
    → Physics Knowledge Graph → Hypothesis → Physics Compiler → PhysicsProfile
    → Self-developed Rust Solver → Simulation → Comparison → Parameter Optimization
```

由于前八个阶段是离线且仅供参考，仿真实际"看到"的只有 `PhysicsProfile`——一个扁平数值 POD。参见 [[Knowledge-Layers]]。

## 对贡献者的约束

1. 在引入任何依赖之前，先回答它触及哪一条禁令，以及为何上表中的检查仍能通过。
2. 如果无法说明合规关系，该改动不具备进入评审的条件。
3. CI 中 correctness 与必要 style 为 deny；`pedantic` 与 `nursery` 仅为 warning，因为 MVP 阶段优先保证正确性而非 lint 噪声。

## 延伸阅读

- [[Architecture]] —— 三大空间如何隔离
- [[Crates]] —— 模块地图
- [[Roadmap]] —— 已建与保留的分界

## 来源文档

- [`docs/00_foundation/00_vision.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/00_foundation/00_vision.md)（GVPE-DOC-00）§0.2、§0.5、§7、§8 —— 禁令与不变式的权威原文
- [`docs/04_detailed_design/60_module_dependency_matrix.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/60_module_dependency_matrix.md) —— 依赖方向规则与被禁依赖
- [`deny.toml`](https://github.com/UlyssesLeoLee/Physis/blob/main/deny.toml) —— `cargo deny` 配置
- [`docs/03_cross_cutting/16_dependency_license.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/03_cross_cutting/16_dependency_license.md)（GVPE-DOC-16）—— 依赖与许可证审查
