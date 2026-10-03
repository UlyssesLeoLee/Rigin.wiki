# 路线图

> 来源：`docs/04-poc-plan/UAI-PoC-Development-Plan.md` (`UAI-POC-001`) 与 `docs/00-project-mgmt/UAI-Project-Workflow.md` (`UAI-WORKFLOW-001`)

---

## 定位：最小闭环 ⊂ MVP ⊂ V1 ⊂ Research

PoC 不是完整产品，而是**范围收窄的最小验证闭环**。三条基本方针：

1. **先跑通再补全** —— 外部依赖全 Mock，核心 Rust 模块（逻辑模块 1-4、6、8、10-11、13）必须真实实现
2. **不跳过风险验证点** —— R-01（LLM 可靠性）、R-07（未知类别泛化）不得"假装通过"
3. **单元与集成解耦** —— 模块能独立单测，不依赖整链跑通

---

## 范围内（PoC SCOPE-001~010）

| 编号 | 内容 | 真实 / Mock |
|---|---|---|
| SCOPE-001 | 单一静态网格输入，内置 **3–5 个测试资产**（人形、非人形已知类别、至少 1 个未知/虚构类别） | — |
| SCOPE-002 | Geometry + Topology 特征抽取 | ✅ 真实 |
| SCOPE-003 | 层级化拆分 + 最小 Grammar 子集：**至少 Bottleneck / Chain / Hub 三条** | ✅ 真实 |
| SCOPE-004 | Structural DSL 语法解析与确定性 Compiler | ✅ 真实 |
| SCOPE-005 | Retrieval（Vector / Graph） | 🔶 Mock |
| SCOPE-006 | LLM Reasoning Adapter，三种预置行为：正常多假设 / 超时失败 / 返回不可解析 DSL | 🔶 Mock |
| SCOPE-007 | Physics Validation，返回预置 Penetration / Stretching / Joint Instability 分数，**含至少一个"验证失败"用例**以驱动重排序 | 🔶 Mock |
| SCOPE-008 | Confidence & Explanation | ✅ 真实 |
| SCOPE-009 | CLI 最小子集：`submit` / `status` / `result`（进程内调用，无网络层） | ✅ 真实 |
| SCOPE-010 | 端到端可追溯性：`ProcessingRun.stage_timeline` 真实记录 | ✅ 真实 |

## 明确排除

- Human-in-the-loop 修正流程（逻辑模块 011）
- Learning Loop / Pattern Mining（逻辑模块 012）
- 网络层 API Gateway（真实 HTTP/gRPC 服务）
- **任何**真实 LLM / Physics / Vector / Graph Provider 接入
- DCC / RPA 集成层（详细设计书 §11.5，标注 Research / V1+）

---

## WBS（15 项）

| 阶段 | WBS | 内容 |
|---|---|---|
| A | WBS-1 | 内部数据结构 |
| B | WBS-2 / 3 / 4 | 几何 / 拓扑 / 证据相关实现 |
| C | WBS-5 | 层级化拆分 |
| D | WBS-6 / 7 | DSL / Compiler |
| E | WBS-8 | Mock Provider 四件套 |
| F | WBS-9 / 10 / 11 | 集成联调 |
| G | WBS-12 | 置信度与解释 |
| H | WBS-13 | CLI |
| I | WBS-14 | E2E 集成与回归 |
| J | WBS-15 | 验收演练 |

**硬性顺序约束**：M2（结构拆分可用）未达成前，**不得开始 WBS-9/10/11 的集成联调**。

---

## 里程碑 M1–M6

> 里程碑**不设固定日历日期**，但要求严格保持 M1→M6 的依赖顺序。

| 里程碑 | 达成标志 | 依赖 WBS |
|---|---|---|
| **M1** 单元级基础可用 | WBS-1~4 完成，Geometry / Topology 单元测试通过 | WBS-1~4 |
| **M2** 结构拆分可用 | 至少 3 个测试资产产出**非空** Structural Part Graph | WBS-5 |
| **M3** DSL/Compiler 闭环 | 手写 DSL 经 Validator + Compiler 产出 Rig Hypothesis，含至少一个编译失败用例 | WBS-6, 7 |
| **M4** Mock Provider 就绪 | 四类 Mock 均实现契约，含正常 / 失败 / 边界三类响应模式 | WBS-8 |
| **M5** 端到端链路打通 | CLI `submit` → `result` 返回含 Confidence 的完整结果（对应 AC-08） | WBS-9~13 |
| **M6** 最小闭环验收 | 全部 8 条退出准则通过，含反例测试集 | WBS-14, 15 |

---

## 退出准则（EXIT-001~008）

| 编号 | 准则 | 验证方式 |
|---|---|---|
| EXIT-001 | 端到端链路对全部内置资产（含未知类别）产出非空结果，不崩溃、不挂起 | 自动化集成测试 |
| EXIT-002 | 至少 1 个"高 Bottleneck 但非关节"反例资产，最终置信度明显低于真实关节案例 | 回归测试 + 人工复核 |
| EXIT-003 | Mock LLM 失败/超时时链路进入降级路径而非崩溃，`degraded_mode_flags` 正确记录 | 集成测试 |
| EXIT-004 | Mock Physics 返回"验证失败"时能观察到假设置信度相应降低（排序变化） | 集成测试 |
| EXIT-005 | DSL 编译失败用例不产出部分 Rig，返回结构化 `CompileError` | 单元测试 |
| EXIT-006 | `ProcessingRun.stage_timeline` 完整记录全部实际参与阶段，可事后追溯 | 人工检查一次真实运行 |
| EXIT-007 | Geometry / Topology 可独立于 Decomposition 单独运行单元测试 | CI 测试报告 |
| EXIT-008 | 全部 Mock 严格实现契约，替换为真实 Provider 时**核心模块代码不需修改**（仅配置切换） | 架构评审 + 接口测试 |

**任一项不满足，最小闭环即不算完成。**

---

## V1+ 路线

PoC 之后的三条主线：

| 方向 | 内容 | 目标 Provider / 方案 |
|---|---|---|
| **真实 Provider 接入** | 把四类 Mock 换成真实实现，核心模块不改代码 | Rapier3D（物理）、LanceDB/Qdrant（向量）、Neo4j（图）、OpenAI/Anthropic/本地模型（LLM） |
| **并发与网络层** | IO 异步化 + HTTP API | tokio + axum（+ tonic 可选 gRPC） |
| **完整功能域** | Human-in-the-loop 修正、Learning Loop、DCC/RPA 集成层 | — |

### V1+ 阶段文档骨架

以下文档目前只有骨架，V1+ 启动时填充：

| 文档 | 用途 | IPA 阶段 |
|---|---|---|
| `UAI-MIG-001` 迁移计划 | 移行 | 96–101 |
| `UAI-MNT-001` 维护计划 | 保守 | 118–126 |
| `UAI-OPS-001` 运用操作手册 | 长期运行 | 109–117 |
| `UAI-UAT-001` UAT 计划 | 客户验收 | 90–95 |
| `UAI-CHARTER-001` 项目章程 | 立项 | 05 |
| `UAI-CLOSURE-001` 项目终结报告 | 终结 | 145–150 |

---

## 近期的关键路径

按当前实况（2026-10 读仓库核实），阻塞最小闭环的事项：

| 事项 | 状态 | 归属 |
|---|---|---|
| `UAI-PREIMPL-QA-001` 16 个 P 项归零 | ❌ 主要阻塞 | 实施阶段出口门禁第 1 项 |
| CI coverage 阶段 | ❌ 缺失 | 实施阶段出口门禁第 5 项 |
| pre-commit hook（rustfmt + clippy） | ❌ 未安装 | 实施阶段出口门禁第 6 项 |
| CI 工具链版本与 MSRV 对齐 | ❌ CI 1.89.0 vs MSRV 1.98 | 见 [CI-CD](CI-CD) |
| 4 个 Provider trait 定义 | ❌ 未写出 | WBS-8 |
| `region` / `bottleneck` / `config` / `io` Rust 模块 | ❌ 无文件 | WBS-2~4 |
| `topology` / `evidence` / `joint` 的业务实装 | ❌ 仅 stub | WBS-2~4 |
| `run_pipeline` 编排逻辑 | ❌ 恒返回错误 | WBS-9~11 |
| CLI `submit` / `status` / `result` 子命令 | ❌ 未实现 | WBS-13 |

完整阶段状态见 [Development-Workflow](Development-Workflow)。
