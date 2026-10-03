# Rigin

**Universal Articulation Intelligence (UAI)** — 让机器理解任意三维对象由什么构成、怎么连接、哪里能相对运动、为什么能这样运动，并把这种理解变成可执行的 Rig。

仓库：[github.com/UlyssesLeoLee/Rigin](https://github.com/UlyssesLeoLee/Rigin) ｜ 许可证：⚠️ **AGPL-3.0 与 MIT OR Apache-2.0 声明冲突，以 `LICENSE` 文件的 AGPL-3.0 为准**（见 [Known-Inconsistencies](Known-Inconsistencies)）｜ 主语言：Rust (MSRV 1.98)

---

## 这个项目想解决什么

不是又一个模板匹配式 Auto-Rigging 工具。核心问题不是"骨头应该放在哪里"，而是：

> 一个三维结构应该如何拆分、如何连接、如何运动？

系统综合 Geometry、Topology、Motion、Semantics、Physics 与历史结构知识，推导出**结构证据 → 结构拆分 → 关节假设 → Universal Rig 表示**，再经物理验证闭环形成可自我修正的 Rig 结果。Skeleton 只是最终输出形式之一。

有一条贯穿全项目的设计约束值得先记住：**Bottleneck ≠ Joint**。拓扑瓶颈点（顶点 degree ≥ 4 + 局部曲率高）是关节的必要线索，但二者不是同一回事，不能直接等同。

---

## 从哪儿开始读

| 你想知道 | 看这页 |
|---|---|
| 先把项目跑起来 | [Getting-Started](Getting-Started) |
| 系统怎么分层、13 个模块怎么协作 | [Architecture](Architecture) |
| Part / Joint / Rig / Evidence 这些概念是什么 | [Concepts](Concepts) |
| 代码仓库长什么样、哪个 crate 干什么 | [Code-Organization](Code-Organization) |
| 项目现在在哪一阶段、下一步做什么 | [Development-Workflow](Development-Workflow) |
| 24 份设计文档怎么读 | [Documentation](Documentation) |
| 测试怎么组织、怎么跑 | [Testing](Testing) |
| CI 门禁是什么、本地要跑什么 | [CI-CD](CI-CD) |
| 出错了看哪个错误码 | [Error-Codes](Error-Codes) |
| 关键架构决策与理由 | [Decisions](Decisions) |
| 里程碑与路线图 | [Roadmap](Roadmap) |
| 想参与改动 / 想更新这套 wiki | [Contributing](Contributing) |
| 文档之间对不上、该信哪个 | [Known-Inconsistencies](Known-Inconsistencies) |

---

## 当前状态（2026-10）

**文档记录的状态**（`UAI-WORKFLOW-001 §5.2 / §10`，16 个大阶段）：

| 状态 | 数量 | 阶段 |
|---|---|---|
| ✅ 完成 | 3 | 需求定义、基本设计、详细设计 |
| 🟡 进行中 | 8 | 实施、单元测试、集成测试、系统测试、发布、运用、品质管理（横切）、项目管理（横切） |
| ⏳ 未开始 | 5 | 超上流（已跳过）、验收测试、迁移、维护、终结 |

当前处于**实施阶段（IPA Phase 53–58）**，出口门禁共 6 项，其中「CI 流水线跑通」「首个 crate 编译通过」「Cargo.toml 模板」等已随 PoC 启动落地，剩余阻塞项集中在 `UAI-PREIMPL-QA-001` 的 16 个 P 项。

**代码实况**（直接读仓库核实，与文档记录有出入）：

- Rust workspace 已建立，4 个 crate：`uai-core` / `uai-mock-providers` / `uai-cli` / `uai-tests`
- `uai-core` 中 **`mesh` 与 `error` 已实装**（OBJ 解析、AABB、退化面/重复顶点检测、统一错误类型）
- `topology` / `evidence` / `joint` / `pipeline` / `providers` / `skeleton` 仍是 **stub 占位**，只有模块骨架和为后续实装预留的测试
- 仓库内共 **37 个测试函数**（`uai-core` 34 + `uai-tests` 3），其中相当一部分是 module_skeleton 占位
- CLI 目前只有 `parse` / `validate` 两个子命令

> ⚠️ 上面这份"代码实况"是读 `uai-core/src/**` 与 `uai-tests/tests/**` 逐文件核实的；`UAI-WORKFLOW-001` 记录的阶段状态偏保守。两者的差异见 [Known-Inconsistencies](Known-Inconsistencies)。

---

## 30 秒了解技术栈

| 层 | 选型 |
|---|---|
| 语言 | Rust 2021 edition，MSRV 1.98，`unsafe_code = forbid` |
| 数值 / 图 | `nalgebra` 0.33（线性代数）、`petgraph` 0.6（图结构） |
| 序列化 | `serde` + `serde_json`（配置与产物均带 `format_version`） |
| 错误 | `thiserror` 派生统一枚举 `UaiError`（禁 `String` 错误） |
| 日志 | `tracing` + `tracing-subscriber`（`RUST_LOG` 驱动） |
| CLI | `clap` 4（derive 模式） |
| 测试 | `rstest` / `mockall` / `proptest` / `insta` / `criterion` |

坐标系全局锁定 **Y-up / +Z forward / 右手系 / 米制**（QA-15），改动前请先读 [Concepts](Concepts)。

---

## 文档体系

本项目严格按日本 IPA 共通フレーム2013 (SLCP-JCF2013) 编制文档：31 份成果物 / 12 个子目录 / 约 200 个按章节拆分的导航文件 / 约 660KB。每份文档都带改订履历、承认体系、追踪矩阵与自评章节。

Wiki 是**导航层**，不是文档的复制品——设计细节请回仓库读 `docs/` 原文。索引见 [Documentation](Documentation)。

---

## 免责声明

本仓库的绝大部分内容（需求定义书、详细设计书等）目前状态为 **v0.1 Draft**，是设计意图而非已验证规格。测试设计书中"170 条 UT / 92 条 IT / 38 场景 ST"是**已设计但未执行**的目标用例集，不代表已通过。
