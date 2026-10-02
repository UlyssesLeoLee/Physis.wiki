# 文档索引

**语言：** [English](Documentation-Index) | 中文

设计记录存放于仓库，而非本 wiki。本 wiki 是**入口与导航层**；`docs/` 下的 82 份 markdown 文档仍是唯一事实来源。下面每个页面都回链其来源文档，你始终离权威原文只有一次点击。

## 文档编号规则

文档带 `GVPE-DOC-NN` 标识。`GVPE-DOC-00`（`00_vision.md`）是总纲：它定义三大空间、六条硬禁止与那条不变式，对其后所有文档均**具 binding 效力**。每份文档自带版本、状态、上游基线与下游消费方。

## 00 — 基础（Foundation）

总纲与领域词汇。

| 文档 | 标题 |
|---|---|
| [`00_vision.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/00_foundation/00_vision.md) | 愿景 / 要件定義書。六条硬禁止、不变式、三大空间。**从这里开始。** |
| [`01_requirements.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/00_foundation/01_requirements.md) | 功能与非功能需求（`GVPE-FR-*`、`GVPE-NFR-*`、`GVPE-PERF-*`） |
| [`02_physics_ontology.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/00_foundation/02_physics_ontology.md) | 物理本体 —— 代码背后的概念模型 |

## 01 — 架构（Architecture）

| 文档 | 标题 |
|---|---|
| [`03_graph_schema.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/03_graph_schema.md) | 物理知识图谱模式：节点与边种类 |
| [`04_architecture.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/04_architecture.md) | 模块地图、依赖方向、编译器边界、PhysicsLOD 钩子 |
| [`05_runtime_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/05_runtime_design.md) | 运行时设计 —— 宿主驱动的帧循环 |
| [`08_memory_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/08_memory_design.md) | arena / pool / slab / frame 分配器 |
| [`09_parallel_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/09_parallel_design.md) | Execution Graph、job DAG、work stealing |

## 02 — 模块（Modules）

按模块的设计，也是理解某个具体 crate 最有用的目录。

| 文档 | 标题 |
|---|---|
| [`06_collision_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/06_collision_design.md) | 宽相（SAP）与窄相（SAT） |
| [`07_solver_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/07_solver_design.md) | Sequential impulse 求解器、`ConstraintRow` 布局 |
| [`10_ffi_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/10_ffi_design.md) | C ABI 设计 |
| [`11_vector_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/11_vector_design.md) | 向量空间设计 |
| [`12_energy_wave_field_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/12_energy_wave_field_design.md) | 能量、波、场子系统 |
| [`13_v0.8_api_surface.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/13_v0.8_api_surface.md) | v0.6–v0.8 公开 API 增量的权威登记表，经 `git show` 实证 |
| [`18_joints_ccd_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/18_joints_ccd_design.md) | 关节与连续碰撞检测 |
| [`19_softbody_xpbd_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/19_softbody_xpbd_design.md) | 基于 XPBD 的软体 |
| [`20_shape_advanced_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/20_shape_advanced_design.md) | convex、mesh、heightfield、compound 形状 |
| [`21_shape_basic_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/21_shape_basic_design.md) | sphere、box、capsule、plane |
| [`22_vector_detailed_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/22_vector_detailed_design.md) | 向量空间详细设计 |
| [`23_energy_wave_field_process_algorithms.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/23_energy_wave_field_process_algorithms.md) | 能量 / 波 / 场过程算法 |
| [`24_fluid_fem_reservation_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/24_fluid_fem_reservation_design.md) | 流体 / FEM 预留 |

## 03 — 横切（Cross-cutting）

| 文档 | 标题 |
|---|---|
| [`14_performance_budget.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/03_cross_cutting/14_performance_budget.md) | 性能预算与目标频率 |
| [`15_testing_strategy.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/03_cross_cutting/15_testing_strategy.md) | 测试层次与验收标准 |
| [`16_dependency_license.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/03_cross_cutting/16_dependency_license.md) | 依赖与许可证审查矩阵 |
| [`26_tech_selection.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/03_cross_cutting/26_tech_selection.md) | 技术选型理据 —— 本文档集中最大的一份 |
| [`27_qa_register.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/03_cross_cutting/27_qa_register.md) | QA 登记表 |

## 04 — 详细设计（Detailed design）

| 文档 | 标题 |
|---|---|
| [`17_detailed_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/17_detailed_design.md) | 详细设计 |
| [`21_graph_compiler_detailed_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/21_graph_compiler_detailed_design.md) | 物理编译器详细设计 |
| [`25_gpu_backend_detailed_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/25_gpu_backend_detailed_design.md) | GPU 后端设计（预留） |
| [`55_error_code_catalog.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/55_error_code_catalog.md) | 错误码目录 —— 参见 [[Error-Codes]] |
| [`56_logging_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/56_logging_design.md) | 日志设计 |
| [`57_coding_standards.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/57_coding_standards.md) | 编码标准 |
| [`58_data_layout_atlas.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/58_data_layout_atlas.md) | 数据布局图集 —— 结构体尺寸、对齐、偏移 |
| [`59_algorithm_pseudocode_atlas.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/59_algorithm_pseudocode_atlas.md) | 算法伪代码图集 |
| [`60_module_dependency_matrix.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/60_module_dependency_matrix.md) | 模块依赖矩阵与被禁依赖 |
| [`61_performance_engineering.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/61_performance_engineering.md) | 性能工程 |
| [`62_unsafe_inventory.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/62_unsafe_inventory.md) | `unsafe` 块清单 |

## 05 — 未来（Future）

| 文档 | 标题 |
|---|---|
| [`13_3dgs_future_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/05_future/13_3dgs_future_design.md) | 3DGS 未来方向（预留） |

## 06 — 流程（Process）

150 步流程定义 + 26 份模板 —— pull request、代码评审、发布清单、复盘、设计评审、变更申请、hotfix runbook、回顾、UAT、验收证书、状态报告等。入口：[`28_workflow.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/06_process/28_workflow.md)。

## 根目录文档

| 文档 | 标题 |
|---|---|
| [`IT_TEST_DESIGN.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/IT_TEST_DESIGN.md) | 跨 crate 集成测试设计（`gvpe-it`） |
| [`MOCK_TEST_DESIGN.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/MOCK_TEST_DESIGN.md) | FFI 错误码矩阵设计（`gvpe-mock`） |
| [`v0.10_development_plan.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/v0.10_development_plan.md) | v0.10 未完成工作与分支处置 —— 参见 [[Roadmap]] |

## 归档（Archive）

[`docs/archive/`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/archive/) 保存 v0.1–v0.5 时代的 14 份 `PRE_*` 文档。它们**已被** `GVPE-DOC-*` 取代，仅作参考保留，不再更新。参见[归档说明](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/archive/README.md)。

## 已知编号冲突

有两对文档共用编号。这是仓库既有的不一致，在此记录以免读者误引：

- `21` —— `02_modules/21_shape_basic_design.md` 与 `04_detailed_design/21_graph_compiler_detailed_design.md`
- `13` —— `02_modules/13_v0.8_api_surface.md` 与 `05_future/13_3dgs_future_design.md`

**引用文档请用路径，不要只用编号。**

## 延伸阅读

- [[Home]] —— 回到起点
- [[Design-Principles]] —— 这些文档所服务的 binding 规则
