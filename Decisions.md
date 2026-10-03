# 架构决策记录（ADR）

> 来源：`docs/02-basic-design/UAI-Architecture-Decision-Records.md` (`UAI-ADR-001`)
> ⚠️ 文档里存在**两套 ADR-001~006**，标题与结论都不同。本页以 `UAI-ADR-001` 为准，并单列另一套做对照。见 [Known-Inconsistencies](Known-Inconsistencies)。

---

## 六项已锁定决策

| 编号 | 决策 | 结论 | 状态 |
|---|---|---|---|
| **ADR-001** | 核心语言：Rust（主）+ Python（边界） | Rust 承担 **≥90% 领域逻辑**；Python 仅在 AI 推理 / 训练适配层作**隔离适配层**。C++ / Zig / Go / Python-as-primary 均不选 | ✅ Accepted |
| **ADR-002** | 物理仿真 Provider：PoC Mock → V1+ Rapier3D | PoC 用 Mock（仅位姿合理性检查：NaN / 范围 / 对称性）；V1+ 经 Provider trait 切换到 Rapier3D | ✅ Accepted |
| **ADR-003** | 知识库 Provider：PoC in-memory → V1+ LanceDB/Neo4j | PoC：向量用 in-memory ndarray 朴素 brute-force L2，图用 petgraph；V1+ 评估 LanceDB + Neo4j | ✅ Accepted |
| **ADR-004** | HTTP/RPC：PoC 不引入 → V1+ axum | PoC **不引入** HTTP/RPC 框架，输出走 `uai-cli`（stdin/stdout/JSON file）；V1+ 评估 axum（HTTP）+ tonic（gRPC 可选） | ✅ Accepted |
| **ADR-005** | Rust 边界：所有权 + 错误模型 | lib 用 thiserror 派生 `UaiError` 覆盖 6 大类；bin 用 `anyhow::Result`；各 Provider 错误实现 `From<ProviderError> for UaiError`；**lib 禁用 `unwrap()` / `expect()` / `panic!()`** | ✅ Accepted |
| **ADR-006** | 异步 vs 并行：PoC 同步 + rayon；V1+ 评估 tokio | PoC **同步 + rayon、无 tokio runtime**；V1+ 仅在 LLM 推理等 IO-bound 场景评估引入 tokio | ✅ Accepted |

### 不可变规则

- ADR **不可修改**。推翻某条决策必须新增 ADR-NNN（从 **007** 开始）
- 编号一旦分配**永不回收**（C-ADR-01 / C-ADR-02）

---

## 这六条对代码意味着什么

| ADR | 在仓库里的体现 |
|---|---|
| ADR-001 | 核心逻辑全在 Rust；`uai-core` 零 Python 依赖 |
| ADR-002 | `Cargo.toml` **无**物理引擎依赖（Rapier 未引入） |
| ADR-003 | `petgraph` 在依赖里；`nalgebra` 做向量；无外部向量库 |
| ADR-004 | `Cargo.toml` **无** `axum` / `tonic` / `tokio`；只有 CLI 一个入口 |
| ADR-005 | `error.rs` 用 thiserror 派生；lib 内无 `unwrap()`；`main.rs` 用 `anyhow::Result` |
| ADR-006 | 无 tokio；`observability::init()` 是同步的；rayon 尚未引入但设计已定 |

---

## 技术选型十组

`UAI-TECH-001` 的 10 个技术组结论：

| 组 | 选定方案 | 一句话理由 |
|---|---|---|
| 核心语言 | Rust stable，MSRV **1.98.0**，edition 2021；Python ≥3.11 仅边界 | 内存安全 + 零成本抽象 + 异步/并行生态成熟；Python 只因 AI/ML 生态是官方实现 |
| 运行时 / 基础库 | tokio 1.x + serde 1.x + thiserror/anyhow 1.x + tracing 0.1.x + clap 4.x | tokio 是 Rust 异步事实标准；serde 统一 Provider IPC / Evidence 持久化；thiserror 管领域严格、anyhow 管应用灵活 |
| 几何 / 拓扑 / 数学 | nalgebra + parry3d + petgraph + rstar | nalgebra 覆盖 SVD/Eigen；parry3d 供几何查询且与 Rapier 同生态；petgraph 满足 Region Adjacency Graph；rstar 供 3D 邻接与测地近似 |
| 物理 Provider | PoC Mock；V1+ 评估 Rapier3D 0.13.x | PoC 验证**抽象契约**而非仿真准确性 |
| 知识库 Provider | Vector：PoC in-memory（HNSW 或余弦）；Graph：PoC petgraph + JSON 快照；LLM：PoC Mock | 不引入真实外部依赖与真实 API key |
| HTTP / RPC | axum 0.7.x（V1+ 启用）；tonic 0.11.x（V1+ 可选） | axum 是 tokio 官方推荐、类型安全路由；tonic 强类型但增加 proto 维护成本 |
| 并行 | rayon 1.x | CPU 数据并行；**约束：不在 tokio 任务中直接用 rayon**（死锁风险） |
| 测试工具链 | cargo test + rstest + mockall + proptest + insta + tarpaulin/llvm-cov + cargo-mutants + criterion | 覆盖参数化/mock/属性/快照/覆盖率/变异/基准七类需求 |
| CI/CD 与门禁 | GitHub Actions（4 档）+ clippy/fmt + pre-commit | 与 GitHub 仓深度集成；pre-commit 缩短本地反馈循环 |
| 依赖治理 | Cargo.lock 入库；cargo-audit + cargo-deny；patch 自动 / minor 季度批量 / major 独立 PR | PoC 需精确锁版本保证可复现；RUSTSEC 高危 7 天内修复或显式 ignore 并记录原因 |

### 关键库速查

| 库 | 选型版本 | 用途 | 仓库实际 |
|---|---|---|---|
| nalgebra | 0.32.x | 线性代数（SVD / Eigen / 四元数） | **0.33** |
| parry3d | 0.13.x | 几何查询：距离 / 相交 / 凸包 / AABB | ❌ 未引入 |
| petgraph | 0.6.x | 图结构（`DiGraph`、BFS/DFS、最短路、连通分量） | 0.6 ✅ |
| rstar | 0.12.x | R*-tree 空间索引，3D 邻接 / 测地近似 | ❌ 未引入 |
| tokio | ≥1.36（feature `full`） | 异步运行时 | ❌ 未引入（PoC 刻意不用） |
| serde / serde_json | 1.x | 序列化（derive） | ✅ |
| thiserror / anyhow | 1.x | lib 结构化错误 / bin 上下文包装 | ✅ |
| tracing | 0.1.x | 结构化日志 + span（强制注入 run_id / asset_id / hypothesis_id） | ✅ |
| clap | 4.x derive | CLI 子命令 | ✅ |
| axum / tonic | 0.7.x / 0.11.x | HTTP / 可选 gRPC | ❌ V1+ |
| rayon | 1.x | `par_iter` CPU 并行 | ❌ 未引入 |
| rstest / mockall | 0.18.x / 0.11.x | 参数化 / trait mock | **0.21 / 0.13** |
| proptest / insta | 1.x / 1.x | 属性 / 快照测试 | ✅（dev-dep） |
| Rapier3D / async-openai | 0.13.x / 0.20.x | V1+ 物理 / LLM SDK | ❌ V1+ |
| mdBook | 4.x | V1+ 面向 Artist 的用户文档 | ❌ V1+ |

---

## 对照：另一套 ADR-001~006

`UAI-TECH-001 §18` 另有一套同名编号的 ADR，是从 ADR 专章抽出的初版。**两套标题和结论都不同**：

| 编号 | `UAI-TECH-001 §18` 的决策 | 与 ADR 专章的冲突点 |
|---|---|---|
| ADR-001 | Rust 作为核心领域语言 | 方向一致 |
| ADR-002 | **tokio 作为异步运行时**（feature `full`） | ⚠️ 与 `UAI-ADR-001` ADR-006「PoC 不用 tokio」**直接矛盾** |
| ADR-003 | PoC 阶段全 Mock Provider | 方向一致 |
| ADR-004 | 不锁具体 crate 最终版本 | 与 Cargo.lock 入库的策略需对齐 |
| ADR-005 | Python 仅在独立进程边界使用 | 方向一致 |
| ADR-006 | 几何/拓扑/物理库选型 | 方向一致 |

**引用规则**：写文档或代码注释时提到 ADR，必须带出处前缀（`UAI-ADR-001 ADR-003` vs `UAI-TECH-001 §18 ADR-002`），否则读者会拿到相反的结论。

---

## 技术风险

### `UAI-TECH-001 §17`（文档内实际编号为 `TECH-R-01~06`）

| 编号 | 风险 | 影响 | 缓解 |
|---|---|---|---|
| TECH-R-01 | Rust 学习曲线 | 高（PoC 阶段需 2–3 名熟练 Async/Trait/FFI 的 Rust Core 工程师） | 外部顾问 + 内部 training；核心模块 code review；选型优先文档完整的库 |
| TECH-R-02 | 生态成熟度差距（V1+ 真实 Provider） | 中 | PoC 验证抽象契约；V1+ 评估 rig-core / ollama-rs / Rapier；关键路径允许 Python Adapter |
| TECH-R-03 | tokio / async-std 二选一锁定 | 中 | IO 边界与 CPU 密集分离；后者用 rayon，不依赖异步 runtime |
| TECH-R-04 | serde 反序列化安全 | 中 | 所有外部输入经 Ingestion 校验；内部不直接 trust serde；大结构用 postcard 替代 JSON |
| TECH-R-05 | 浮点跨平台一致性 | 中 | Deterministic mode（限 SIMD 指令集）；关键算法 ulps 容差比对；黄金主测试仅在 Linux 跑 |
| TECH-R-06 | 依赖供应链 | 中 | cargo-deny 限来源；关键依赖锁定 + 审查；CI cargo-audit + 定期 review |

> ⚠️ 真正的 `R-TECH-01~06` 定义在 `docs/00-project-mgmt/UAI-Risk-Register.md §6.7`，与上面的 `TECH-R-01~06` **不是一一对应**（例：`TECH-R-01`「学习曲线」在 R-TECH 体系里无对应项）。引用时注意编号口径。

### R-TECH 系列摘要（`UAI-RISK-001 §6.7`）

| 编号 | 风险 | 等级 | 响应 |
|---|---|---|---|
| R-TECH-01 | 关键 crate 维护中断 | 高 | 锁 patch 版本；季度评估上游；准备替代 crate 评估文档 |
| R-TECH-02 | 编译时间过长 | 中 | workspace 拆分；sccache；CI 用 incremental build |
| R-TECH-03 | 测试工具链学习成本 | 中 | PoC 先用基础 `cargo test` + `rstest`；高级工具渐进引入 |
| R-TECH-04 | LLM 性能与质量 tradeoff | **严重** | PoC 用 Mock 跳过；V1+ 分级推理（粗筛 + 精筛） |
| R-TECH-05 | 浮点确定性难保证 | 高 | 禁用 HashMap（用 BTreeMap）；ordered iteration；关闭 fast-math；CI 多平台测试 |
| R-TECH-06 | 依赖供应链攻击 | 中 | `cargo-deny`；锁 patch 版本；季度审计；CI 检查 |

R-TECH-05 与 [Concepts](Concepts) 里的「禁用 HashMap」是同一条约束的两面：确定性既是正确性要求，也是风险缓解措施。
