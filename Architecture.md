# 系统架构

⚠️ **先读这一条**：设计文档里有**两套互不相同的"13 个模块"**——逻辑模块（基本设计书）和 Rust 模块（程序结构设计）。它们不是同一组东西，也没有 1:1 映射。本页把两套分别列出，**不做强行合并**。详见 [Known-Inconsistencies](Known-Inconsistencies)。

---

## 整体结构

一个 **UAI Rust Core** 框内串联逻辑模块，框外接 4 类**可替换外部依赖**（Vector Store / Graph Store / LLM Provider / Physics Engine）。

```
                         ┌─────────────────────────────────────┐
   资产输入  ───────────▶ │          UAI Rust Core              │
                         │                                     │
                         │   模块 1-13（见下表）                 │
                         │                                     │
                         └──────┬───────┬───────┬───────┬──────┘
                                │       │       │       │
                          Vector    Graph     LLM    Physics
                           Store    Store   Provider  Engine
                                │       │       │       │
                                └── 外部/可替换，PoC 阶段全 Mock ──┘
```

Graph Store 承载三层知识图谱：**Instance Graph**（本资产的 Region 层级与关系）、**Experience Graph**（验证与人工修正记录）、**Pattern Graph**（抽象出的 Pattern / Rule）。

### 部署形态

| 形态 | 内容 |
|---|---|
| **MVP / PoC** | 核心计算模块以**单一本地进程**（library 集合）运行；4 类外部依赖为可插拔组件；Learning Loop 为**独立异步 Worker**，可离线运行 |
| **V1+** | LLM 推理、物理验证、Learning Loop 可独立拆分为 Service / GPU Worker，粒度与协议留待详细设计 |

---

## 逻辑模块（13 个，源自 `UAI-BD-001 §4.2`）

| 设计 ID | 模块 | 职责 | 部署单元角色 |
|---|---|---|---|
| `UAI-BD-ARC-001` | Ingestion & Validation | 校验输入资产格式与完整性，转为内部统一表示 | Library / 进程入口 |
| `UAI-BD-ARC-002` | Geometry Feature Engine | 算 Curvature / Thickness / Volume / Elongation / Symmetry / Spatial Relation / Geodesic / Medial | Library（可并行 Worker 化） |
| `UAI-BD-ARC-003` | Topology Feature Engine | 算 Connectivity / Component / Boundary / Seam / Branch / Loop / Bottleneck / Adjacency | Library |
| `UAI-BD-ARC-004` | Structural Decomposition Engine | 层级化递归拆分，应用 Structural Grammar 规则集，判断拆分终止 | Library |
| `UAI-BD-ARC-005` | Retrieval Coordinator | 协调 Vector 检索与 Graph 匹配，产出候选相似结构与模式 | Service |
| `UAI-BD-ARC-006` | Structural DSL Layer | 定义 DSL 语法与语义，承载 LLM 输出的高层结构描述；是 LLM 与 Compiler 之间的**契约边界** | Library |
| `UAI-BD-ARC-007` | LLM Reasoning Adapter | 封装 LLM 调用：结构化证据 → DSL 多假设 + 置信度 | Service（含 Python Adapter 可能） |
| `UAI-BD-ARC-008` | Rig Compiler | **确定性**地把 DSL 编译为 Structural Graph / Articulation Graph / Rig Graph / Skeleton / Constraints / Skinning Regions | Library |
| `UAI-BD-ARC-009` | Physics Validation Coordinator | 协调外部物理引擎执行 Motion Probe，汇总结果，驱动假设重排序 | Service / GPU Worker |
| `UAI-BD-ARC-010` | Confidence & Explanation Service | 汇总证据、假设、验证结果，产出结构化置信度与解释 | Library / Service |
| `UAI-BD-ARC-011` | Human-in-the-loop Correction Service | 接收人工修正，关联原始判断 / 修正结果 / 验证分数，写入 Experience Graph | Service |
| `UAI-BD-ARC-012` | Learning Loop / Pattern Mining Worker | 离线/异步从 Experience Graph 挖掘 Pattern / Rule，回写 Pattern Graph | Worker（异步） |
| `UAI-BD-ARC-013` | API Gateway / CLI | 对外暴露资产提交 / 结果查询 / 修正提交；CLI 是 MVP 主要交互形态 | Service + CLI |

---

## Rust 模块（13 个，源自 `UAI-PROG-001 §3`）

这是 Rust 侧的模块划分，和上面那张表**没有 1:1 对应关系**。

| # | Rust 模块 | 职责 | 依赖 |
|---|---|---|---|
| 1 | `mesh` | 输入解析 + 几何计算 | （无） |
| 2 | `evidence` | 结构证据生成 + 特征提取 | `mesh` |
| 3 | `topology` | 拓扑图构建 + 区域划分 | `mesh` |
| 4 | `region` | 刚体 / 关节区域分类 | `topology` |
| 5 | `bottleneck` | Bottleneck 检测 | `topology`, `evidence` |
| 6 | `joint` | 关节假设生成 + DOF 表达 | `bottleneck`, `region` |
| 7 | `skeleton` | Universal Rig 骨架组装 | `joint` |
| 8 | `pipeline` | 主流程编排 | 全部模块 + `providers` |
| 9 | `error` | 统一错误类型 `UaiError` | （无） |
| 10 | `providers` | 4 个 Provider trait 定义 | `error` |
| 11 | `config` | 配置管理（`PipelineConfig`） | `error` |
| 12 | `io` | 文件 IO + 序列化 | `mesh`, `skeleton`, `evidence` |
| 13 | `observability` | 日志 / 追踪 / 指标 | （无） |

**依赖规则**：无环依赖，严格 DAG，由编译器强制；自底向上，`error` / `mesh` / `evidence` 是叶子；`pipeline` 是唯一顶层，13 模块之外不允许出现其他顶层逻辑。

### 代码里实际存在的模块

当前 `uai-core/src/` 只落了其中一部分（读仓库核实）：

| Rust 模块 | 代码状态 |
|---|---|
| `mesh` | ✅ **已实装**（OBJ 解析、AABB、验证、过滤） |
| `error` | ✅ **已实装**（`UaiError` + 错误码） |
| `observability` | ✅ **已实装**（`tracing` 初始化） |
| `pipeline` | 🟡 stub（`PipelineConfig` + `run_pipeline` 恒返回错误） |
| `topology` / `evidence` / `joint` / `skeleton` / `providers` | 🟡 stub（模块占位 + 预留测试） |
| `region` / `bottleneck` / `config` / `io` | ❌ **尚无对应文件**（`PipelineConfig` 暂时放在 `pipeline.rs`） |

---

## 主处理流程

```
Asset 输入
 → [1]  Ingestion & Validation         格式 / 非流形 / 退化 / 大小校验，失败即结构化拒绝
 → [2]  Geometry Feature Engine  ∥      两个特征引擎并行
        [3]  Topology Feature Engine
 → [4]  Structural Decomposition       自顶向下递归应用 Grammar 规则集
 → [5]  Retrieval Coordinator          先向量 ANN 检索，再对候选做 Graph Matching
 → [6]  Structural DSL Layer   ⇄       生成主假设 + 备选假设
        [7]  LLM Reasoning Adapter
 → [8]  Rig Compiler                   确定性编译：DSL → Rig Hypothesis
 → [9]  Physics Validation             每个假设独立 Motion Probe，可并行
 → [10] Confidence & Explanation       汇总排序
 → [13] 返回结果给 Client
 →（可选）[11] Human-in-the-loop 修正 → 写入 Experience Graph
 →（异步）[12] Learning Loop           → 更新 Pattern Graph
```

### 结构拆分的 8 条 Grammar 规则

模块 4 在递归拆分时按以下规则集判断"这里该不该切一刀"：

`Bottleneck` / `Motion Independence` / `Deformation Continuity` / `Symmetry` / `Repetition` / `Chain` / `Hub` / `Physics Override Rule`

PoC 阶段只要求启用其中**至少 3 条**（Bottleneck / Chain / Hub），其余作"待启用"占位。

### 一条硬性设计约束

> 瓶颈检测结果必须以**证据强度分数**输出，**不得直接输出布尔型"是否为关节"结论**。

这是 Bottleneck ≠ Joint 约束在实现层的落法（`UAI-BD-001 §5.2` → `UAI-FR-TOP-006`）。PoC 退出准则里也专门有一条反例测试（EXIT-002：至少 1 个"高 Bottleneck 但非关节"资产，最终置信度必须明显低于真实关节案例）。

---

## 失败与降级路径

| 触发 | 行为 |
|---|---|
| Ingestion 校验失败 | 立即返回结构化拒绝原因，不进入后续阶段 |
| 单 Region 特征计算失败 | 标记该 Region 为 `evidence_incomplete`，**不阻断**其余 Region |
| LLM 调用失败 / 超时 | 走规则驱动的降级假设生成，Confidence 标注"降级模式" |
| 物理引擎不可用 | 假设仍可返回，Validation Report 标 `validation_skipped`，**置信度降权、不得虚报** |
| 全部失败 / 降级 | 记录到 `ProcessingRun` 执行日志 |

错误处理分三类：输入错误（终止）/ 单元级内部失败（`ProcessingRun` 标"部分完成"）/ 验证未通过（**属于正常业务结果**，驱动降权重排序而非报错）。

---

## Provider 抽象

四类外部依赖通过 trait 隔离，这是整个架构最关键的接缝——PoC 阶段全 Mock，V1+ 换真实实现时**核心模块代码不应需要改动**（EXIT-008 就在验证这条）。

| trait | 职责 | PoC 实现 | V1+ 候选 |
|---|---|---|---|
| `LlmProvider` | 证据 → DSL 假设 + 初步置信度 | `MockLlmProvider`（YAML 驱动） | OpenAI / Anthropic / 本地模型 |
| `PhysicsProvider` | Rig 假设 + Motion Probe → Validation Report | `MockPhysicsProvider`（位姿检查） | Rapier3D |
| `VectorProvider` | 证据向量化索引 + 相似检索 | `InMemoryVectorProvider`（brute-force L2） | LanceDB / Qdrant / pgvector |
| `GraphProvider` | 拓扑图写入 + 模式查询 | `PetgraphGraphProvider` | Neo4j |

统一约束：Provider 实现必须 `Send + Sync`；用 `Arc<dyn Trait>` 共享；生命周期 ≥ Pipeline 生命周期。

> ⚠️ 这四个 trait 目前在 `uai-core/src/providers.rs` 里**只是文件占位，尚未写出 trait 定义**。`uai-mock-providers` 里也只写了文档注释，实现在 V1+。

---

## Rust 实现边界

| 规则 | 内容 |
|---|---|
| `UAI-BD-RUST-001` | 逻辑模块 1-4、6、8、10、11、13 必须以 Rust 实现 |
| `UAI-BD-RUST-002` | 模块 7 若用 Python，必须独立进程 / 子服务，只通过结构化数据接口通信，**不做共享内存嵌入** |
| `UAI-BD-RUST-003` | 模块 9 的 Rust 侧只负责协调与结果解析，物理内核在系统边界外 |
| `UAI-BD-NFR-004` | 核心模块 4 / 6 / 8 / 10 **不得直接依赖具体 Provider SDK 类型** |
| ADR-001 | Rust 承担 **≥90%** 领域逻辑；Python 仅作 AI 推理/训练适配层 |
