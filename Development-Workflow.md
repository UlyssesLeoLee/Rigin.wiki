# 开发工作流

项目把日本 IPA 共通フレーム2013 (SLCP-JCF2013) 的 **15 大阶段 / 150 子阶段**作为单一参考基线，映射到 UAI 的 31 份文档。本文回答三个问题：**现在在哪一阶段、下一步做什么、哪份 UAI 文档定义了细节**。

> 来源：`docs/00-project-mgmt/UAI-Project-Workflow.md` (`UAI-WORKFLOW-001`)

---

## 阶段总览（15 大阶段 + 2 横切）

| # | IPA 大阶段 | 状态 | 出口门禁（未闭合项） |
|---|---|---|---|
| 1 | 需求定义 | ✅ | — |
| 2 | 基本设计 | ✅ | — |
| 3 | 详细设计 | ✅ | — |
| 4 | **实施（Phase 53–58）** | 🟡 | 见下方专节 |
| 5 | 单元测试 | 🟡 | 覆盖率 ≥ 80% line / 65% branch；变异测试 killed ≥ 60%；UT Review 通过；不合规清零或挂账 |
| 6 | 集成测试 | 🟡 | 92 用例全部通过；集成覆盖率 ≥ 70%；不合规清零或挂账 |
| 7 | 系统测试 | 🟡 | 5K 三角面 mesh ≤ 3s；AC-01 通过；8 场景通过；性能/安全门禁；幂等性测试 |
| 8 | 发布 | 🟡 | — |
| 9 | 运用 | 🟡 | — |
| 10 | 验收测试 | ⏳ | V1+ |
| 11 | 迁移 | ⏳ | V1+ |
| 12 | 维护 | ⏳ | V1+ |
| 13 | 终结 | ⏳ | V1+ |
| — | 品质管理（横切） | 🟡 | — |
| — | 项目管理（横切） | 🟡 | — |
| — | 超上流 | ⏳ | 已跳过 |

**统计**：✅ 3 / 🟡 8 / ⏳ 5（合计 16 行；文档 `§5.1` 另注"15 大 + 2 横切"模型，`§5.2` 表实际为 16 行）。

> ⚠️ 文档**没有**给出 150 子阶段的 ✅/🟡/⏳ 汇总统计。任何"已完成 x%"的表述都无来源可引。

---

## 阶段门禁规则

**总则（C-WF-04）：阶段门禁未关闭前，禁止进入下一阶段。**

每个阶段在 `§5.2` 中列出「入口条件 / 出口条件 / 当前状态」三列。

### 实施阶段（当前所处）的 6 项出口门禁

| # | 门禁项 | 实况 |
|---|---|---|
| 1 | `UAI-PREIMPL-QA-001` 全部 16 个 P 项归零 | ❌ 未完成（主要阻塞） |
| 2 | MSRV / Edition / Workspace 结构敲定 | ✅ 已关闭（QA-01，2026-08-26 升 MSRV 至 1.98.0） |
| 3 | `Cargo.toml` 模板写好 | ✅ 已完成 |
| 4 | `cargo new --lib` 首个 crate 编译通过 | ✅ 已完成（4 crate workspace 已建立） |
| 5 | CI 流水线 `.github/workflows/ci.yml` 跑通（lint + test + coverage） | 🟡 部分（`ci.yml` 存在且含 lint + test + build；**coverage 阶段缺失**） |
| 6 | pre-commit hook（rustfmt + clippy）安装 | ❌ 未完成 |

### 跨阶段变更门禁

```
影响分析 (Phase 119) → 跨文档同步更新 → baseline 重置 (Phase 144) → CI 重新跑通 (Phase 58)
```

---

## PoC 最小闭环路径 P1–P9

这是项目实际执行的推进路径，把 IPA 阶段压缩成 9 步。

| 步骤 | 做什么 | 产出 | 覆盖 IPA 阶段 | 归属文档 |
|---|---|---|---|---|
| **P1 需求基线** | 需求定义与 baseline 化 | 需求定义书 + baseline | 10–21 | `UAI-REQ-001` |
| **P2 基本设计** | 系统/软件方式与架构设计 | 基本设计书 + review | 22–41 | `UAI-BD-001` |
| **P3 技术选型** | 技术选型与 ADR 固化 | 技术选型书 + ADR | 22（补充） | `UAI-TECH-001` |
| **P4 详细设计** | 模块/类/逻辑/API/错误码设计 | 详细设计书 + review | 42–52 | `UAI-DD-001` |
| **P5 PoC 计划** | WBS 与里程碑定义 | PoC 计划书（WBS / 里程碑） | 53 + 131–134 | `UAI-POC-001` |
| **P6 实施 + 单元测试** | 编码 + 单测执行 | PoC 代码 + **170 UT 用例** | 53–65 | 代码 + `UAI-UT-001` |
| **P7 集成测试** | 集成点与错误传播验证 | **92 IT 用例通过** | 66–75 | `UAI-IT-001` |
| **P8 系统测试 + 发布准备** | 业务场景 + 部署方案 | **38 ST 场景** + 部署方案 | 76–89 + 102–106 | `UAI-ST-001` + `UAI-DEPLOY-001` |
| **P9 复盘 + V1+ 启动** | 回顾与路线图 | 回顾 / V1+ roadmap | 130, 144, 148 | — |

P1–P5 已完成，P6 进行中。

---

## 实施阶段主流程与生命周期

### 启动序列（6 步）

1. `observability::init()` 初始化日志
2. `PipelineConfig::from_file("config.toml")` 加载配置
3. 按配置初始化 4 个 Provider
4. `CliArgs::parse()`
5. `MeshInput::from_file()` + `run_pipeline()`
6. `output.save_json()` 导出

> ⚠️ 文档**没有**定义独立的关闭 / teardown 阶段。

### 对象生命周期

| 对象 | 创建 | 销毁 |
|---|---|---|
| `MeshInput` | 入口 | `parse()` 后释放 |
| `Mesh` | `parse()` | `run_pipeline()` 返回前（移入 graph） |
| `TopologyGraph` | `build_graph()` | `run_pipeline()` 返回前 |
| `Region[]` | `partition_regions()` | 推理完成后 |
| `BottleneckCandidate[]` | `detect_bottlenecks()` | 关节推理完成后 |
| `StructuralEvidence[]` | `extract_evidence()` | 输出时移入 `RigOutput`（长期） |
| `Joint[]` | `infer_joints()` | 输出时移入 `Skeleton` |
| `Skeleton` | `build_skeleton()` | `to_rig_output()` |
| `RigOutput` | `to_rig_output()` | 用户释放 |

**Provider 生命周期约束**：必须 `Send + Sync`；生命周期 ≥ Pipeline；用 `Arc<dyn Trait>` 共享（PoC 用 `Rc` 亦可，V1+ 必须 `Arc`）；vector / graph 索引可跨多次 pipeline 复用。

### 并发与资源

| 项 | 设计 |
|---|---|
| PoC 并发 | 默认单线程同步；CPU 密集用 `rayon::par_iter()`；共享状态 `Arc<dyn Trait>` |
| V1+ 并发 | IO 异步（`async fn`）+ tokio |
| 内存 | 5K 三角面 mesh 峰值约 2MB；预算 < 4GB（开发机）/ < 512MB（生产机） |
| 性能门禁 | 5K 三角面 mesh 端到端 ≤ 3s |

---

## 下一步

`UAI-WORKFLOW-001 §24` 列出的四步：

1. 关闭 `UAI-PREIMPL-QA-001` 全部 16 个 P 项
2. 跑通 CI + UT
3. PoC 完毕后执行 Phase 148 复盘并更新 ✅/🟡/⏳ 标记
4. V1+ 补全验收 / 迁移 / 维护 / 终结 4 个阶段

配合 [Roadmap](Roadmap) 看具体的 WBS 与里程碑依赖关系。
