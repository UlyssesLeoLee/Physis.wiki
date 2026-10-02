# Documentation Index

**Language:** English | [中文](Documentation-Index-zh)

The design record lives in the repository, not here. This wiki is the **entry point and navigation layer**; the 82 markdown documents in `docs/` remain the single source of truth. Every page below links back to its source, so you are always one click from the authoritative text.

## How the documents are numbered

Documents carry a `GVPE-DOC-NN` identifier. `GVPE-DOC-00` (`00_vision.md`) is the top-level charter: it defines the three spaces, the six prohibitions and the invariant, and it is **binding** on everything after it. Each document states its own version, status, upstream baseline and downstream consumers.

## 00 — Foundation

The charter and the domain vocabulary.

| Document | Title |
|---|---|
| [`00_vision.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/00_foundation/00_vision.md) | Vision / requirements definition. The six prohibitions, the invariant, the three spaces. **Start here.** |
| [`01_requirements.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/00_foundation/01_requirements.md) | Functional and non-functional requirements (`GVPE-FR-*`, `GVPE-NFR-*`, `GVPE-PERF-*`) |
| [`02_physics_ontology.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/00_foundation/02_physics_ontology.md) | Physics ontology — the concept model behind the code |

## 01 — Architecture

| Document | Title |
|---|---|
| [`03_graph_schema.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/03_graph_schema.md) | Physics Knowledge Graph schema: node and edge kinds |
| [`04_architecture.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/04_architecture.md) | Module map, dependency direction, compiler boundary, PhysicsLOD hook |
| [`05_runtime_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/05_runtime_design.md) | Runtime design — the frame loop the host drives |
| [`08_memory_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/08_memory_design.md) | Arena / pool / slab / frame allocators |
| [`09_parallel_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/01_architecture/09_parallel_design.md) | Execution graph, job DAG, work stealing |

## 02 — Modules

Per-module design, and the most useful directory for understanding a specific crate.

| Document | Title |
|---|---|
| [`06_collision_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/06_collision_design.md) | Broad phase (SAP) and narrow phase (SAT) |
| [`07_solver_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/07_solver_design.md) | Sequential impulse solver, `ConstraintRow` layout |
| [`10_ffi_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/10_ffi_design.md) | C ABI design |
| [`11_vector_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/11_vector_design.md) | Vector space design |
| [`12_energy_wave_field_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/12_energy_wave_field_design.md) | Energy, wave and field subsystems |
| [`13_v0.8_api_surface.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/13_v0.8_api_surface.md) | Authoritative registry of the v0.6–v0.8 public API increments, verified with `git show` |
| [`18_joints_ccd_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/18_joints_ccd_design.md) | Joints and continuous collision detection |
| [`19_softbody_xpbd_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/19_softbody_xpbd_design.md) | Soft body via XPBD |
| [`20_shape_advanced_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/20_shape_advanced_design.md) | Convex, mesh, heightfield, compound shapes |
| [`21_shape_basic_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/21_shape_basic_design.md) | Sphere, box, capsule, plane |
| [`22_vector_detailed_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/22_vector_detailed_design.md) | Vector space detailed design |
| [`23_energy_wave_field_process_algorithms.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/23_energy_wave_field_process_algorithms.md) | Energy / wave / field process algorithms |
| [`24_fluid_fem_reservation_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/02_modules/24_fluid_fem_reservation_design.md) | Fluid / FEM reservation |

## 03 — Cross-cutting

| Document | Title |
|---|---|
| [`14_performance_budget.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/03_cross_cutting/14_performance_budget.md) | Performance budget and target frequencies |
| [`15_testing_strategy.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/03_cross_cutting/15_testing_strategy.md) | Test layers and acceptance criteria |
| [`16_dependency_license.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/03_cross_cutting/16_dependency_license.md) | Dependency and license review matrix |
| [`26_tech_selection.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/03_cross_cutting/26_tech_selection.md) | Technology selection rationale — the largest document in the set |
| [`27_qa_register.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/03_cross_cutting/27_qa_register.md) | QA register |

## 04 — Detailed design

| Document | Title |
|---|---|
| [`17_detailed_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/17_detailed_design.md) | Detailed design |
| [`21_graph_compiler_detailed_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/21_graph_compiler_detailed_design.md) | Physics Compiler detailed design |
| [`25_gpu_backend_detailed_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/25_gpu_backend_detailed_design.md) | GPU backend design (reserved) |
| [`55_error_code_catalog.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/55_error_code_catalog.md) | Error code catalog — see [[Error-Codes]] |
| [`56_logging_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/56_logging_design.md) | Logging design |
| [`57_coding_standards.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/57_coding_standards.md) | Coding standards |
| [`58_data_layout_atlas.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/58_data_layout_atlas.md) | Data layout atlas — struct sizes, alignments, offsets |
| [`59_algorithm_pseudocode_atlas.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/59_algorithm_pseudocode_atlas.md) | Algorithm pseudocode atlas |
| [`60_module_dependency_matrix.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/60_module_dependency_matrix.md) | Module dependency matrix and banned dependencies |
| [`61_performance_engineering.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/61_performance_engineering.md) | Performance engineering |
| [`62_unsafe_inventory.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/04_detailed_design/62_unsafe_inventory.md) | `unsafe` block inventory |

## 05 — Future

| Document | Title |
|---|---|
| [`13_3dgs_future_design.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/05_future/13_3dgs_future_design.md) | 3DGS future direction (reserved) |

## 06 — Process

The 150-step workflow definition plus 26 templates — pull request, code review, release checklist, postmortem, design review, change request, hotfix runbook, retrospective, UAT, acceptance certificate, status report, and more. Entry point: [`28_workflow.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/06_process/28_workflow.md).

## Root-level documents

| Document | Title |
|---|---|
| [`IT_TEST_DESIGN.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/IT_TEST_DESIGN.md) | Cross-crate integration test design (`gvpe-it`) |
| [`MOCK_TEST_DESIGN.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/MOCK_TEST_DESIGN.md) | FFI error-code matrix design (`gvpe-mock`) |
| [`v0.10_development_plan.md`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/v0.10_development_plan.md) | v0.10 open work and branch disposition — see [[Roadmap]] |

## Archive

[`docs/archive/`](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/archive/) holds 14 `PRE_*` documents from the v0.1–v0.5 era. They are **superseded** by the `GVPE-DOC-*` set and are kept for reference only; they are not updated. See the [archive README](https://github.com/UlyssesLeoLee/Physis/blob/main/docs/archive/README.md).

## Known numbering collisions

Two pairs of documents share a number. This is a pre-existing inconsistency in the repository, recorded here so a reader does not misattribute a citation:

- `21` — `02_modules/21_shape_basic_design.md` and `04_detailed_design/21_graph_compiler_detailed_design.md`
- `13` — `02_modules/13_v0.8_api_surface.md` and `05_future/13_3dgs_future_design.md`

Always cite a document by **path**, not by number alone.

## Next

- [[Home]] — back to the start
- [[Design-Principles]] — the binding rules these documents serve
