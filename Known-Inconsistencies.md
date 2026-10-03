# 文档勘误与待确认项

本页汇总跨文档、跨代码的**已核实不一致**。遇到"两份文档说法不同"时先查这里。

> 记录时间：2026-10。全部条目均有出处，未收录推测性问题。
> 原则：**缺标比错标安全** —— 引用时标明出处章节，不要跨文档"合并"结论。

---

## 🔴 高优先级：影响代码与设计决策

### 0. 许可证声明冲突：AGPL-3.0 vs MIT OR Apache-2.0

| 位置 | 声明 |
|---|---|
| `LICENSE`（35,184 字节） | **GNU AFFERO GENERAL PUBLIC LICENSE, Version 3** |
| GitHub 仓库侧栏自动识别 | **AGPL-3.0** |
| `Cargo.toml:15` | `license = "MIT OR Apache-2.0"` |

`Cargo.toml` 的 `license` 字段会随 crate 发布到 crates.io，直接影响使用者对授权条款的判断。AGPL-3.0（网络 Copyleft）与 MIT/Apache-2.0（宽松）**不是同一个东西**，选错会导致下游项目无法合规使用。

**当前处理**：Wiki 一律以 `LICENSE` 文件的 **AGPL-3.0** 为准并标注冲突。

**待确认**：是 `Cargo.toml` 写错，还是当初有意选 AGPL-3.0 但漏改了 Cargo 元数据？确认后应修正其中一处，并在改订履历留痕。

> 📌 这一条是撰写 wiki 时通过读仓库文件发现的，`README.md` 未提及许可证，所以此前一直没暴露。

### 1. 两套 ADR-001~006，结论互相矛盾

`UAI-ADR-001`（ADR 专章）与 `UAI-TECH-001 §18`（技术选型书内嵌）各有一套编号相同的 ADR，**标题和结论都不同**。

最尖锐的冲突：

| | 结论 |
|---|---|
| `UAI-ADR-001` ADR-006 | PoC **同步 + rayon、无 tokio runtime** |
| `UAI-TECH-001 §18` ADR-002 | tokio 1.x，feature **`full`** |

两处对"PoC 阶段用不用 tokio"给出相反答案。

**当前处理**：以 `UAI-ADR-001` 为准（已锁定 6 项、独立成文、有承认流程），`Cargo.toml` 的实际状态（无 tokio）与之一致。

**引用规则**：提到 ADR 时必须带出处前缀，否则读者会拿到相反结论。

### 2. 两套"13 个模块"，不是同一组

这是最容易读错的一处。

| 出处 | 模块集 |
|---|---|
| `UAI-BD-001 §4.2`（13 个**逻辑**模块） | Ingestion & Validation、Geometry Feature Engine、Topology Feature Engine、Structural Decomposition Engine、Retrieval Coordinator、Structural DSL Layer、LLM Reasoning Adapter、Rig Compiler、Physics Validation Coordinator、Confidence & Explanation Service、Human-in-the-loop Correction Service、Learning Loop Worker、API Gateway / CLI |
| `UAI-PROG-001 §3`（13 个 **Rust** 模块） | `mesh`、`evidence`、`topology`、`region`、`bottleneck`、`joint`、`skeleton`、`pipeline`、`error`、`providers`、`config`、`io`、`observability` |

**两者都是 13 个，但成员几乎完全不同，且没有给出映射表。** 例如逻辑模块「Geometry Feature Engine」在 Rust 侧被拆进 `mesh` + `topology` + `evidence` 三个文件，而 Rust 侧的 `error` / `observability` 在逻辑模块表里根本没有对应项。

**当前处理**：Wiki 的 [Architecture](Architecture) 把两张表分别列出，**不做强行合并**。映射关系的建立需要一次正式的文档修订。

---

## 🟡 中优先级：影响阅读理解

### 3. `LlmProvider` 有三种互相不同的签名

| 出处 | 签名 |
|---|---|
| `UAI-CLASS-001 §5.1` | `LlmProvider: Send + Sync`，含 `config()` |
| `UAI-CLASS-001 §5.3` | `LlmProvider: Provider`（间接 `Send + Sync`，`config()` 有默认实现） |
| `UAI-CLASS-001 §11` | `fn infer<'a>(&'a self, prompt: &'a LlmPrompt) -> Result<LlmResponse<'a>, UaiError>`（**带生命周期**） |
| `UAI-API-001 §4.3` | `fn infer(&self, prompt: &LlmPrompt) -> Result<LlmResponse, UaiError>`（**无生命周期**） |

`§11` 的带生命周期版本与其他三处都不同。

### 4. 覆盖率与变异测试阈值有两套

| 指标 | `UAI-CICD-001 §8` / `UAI-CODE-001 §5.7` | `UAI-TECH-001 §13` |
|---|---|---|
| Coverage line | 80% | 85% |
| Coverage branch | 65% | 75% |
| Mutation killed | 60% | 70% |

**当前处理**：[Testing](Testing) 与 [CI-CD](CI-CD) 两页都并列标注两套数字，不替项目选边。

### 5. 数据字典的类别划分不一致

| 出处 | 分类 |
|---|---|
| `UAI-DICT-001 §2` | 输入 / 几何 / 拓扑 / 关节 / **骨架** / 证据 / Provider 接口 / 错误（8 类，骨架独立） |
| `UAI-DICT-001 §5` | A 输入 / B 几何 / C 拓扑 / D 关节 / E 证据 / F Provider / **G 输出** / H 错误（8 类，新增"输出"类） |

差异在于 `Skeleton` / `Bone` 是独立成类还是归入"关节"，以及是否设"输出"类。

### 6. 模块命名第三套 / 第四套

除上述两套外还存在：

| 出处 | 模块命名方式 |
|---|---|
| `UAI-API-001 §4.2` | 5 个 API 子模块：`mesh` / `topology` / `joint` / `skeleton` / `evidence`（**无** `bottleneck` / `region` 独立模块，`detect_bottlenecks` 归 `topology`） |
| `UAI-ERR-001 §8` | 错误码模块前缀：`uai-input` / `uai-geometry` / `uai-topology` / `uai-joint` / `uai-skeleton` / `uai-evidence` / `uai-providers-*` / `uai-cli` |

共四套命名体系。

### 7. 阶段数量三处不一致

| 出处 | 表述 |
|---|---|
| `UAI-WORKFLOW-001 §5.1` | 15 大 + 2 横切 = 17 |
| `UAI-WORKFLOW-001 §5.2` | 表实际 16 行（终结并入后） |
| `UAI-CICD-001 §2` | "8 个阶段 / 5 个工具" |
| `UAI-CICD-001 §5.2` | 实际列 **12 个**阶段，工具清单列了 6 个 |

### 8. 文档库存计数自相矛盾

`UAI-INV-001`：

- `§3.2` 标题写"12 份"，表内 **25 行**，小计写 **19 份**
- `§4` 声称 ✅ Final 16（后列 11 个名字）、✅ Template 5（后列 4 个名字）、⏳ V1+ 10（后解释为 6+1）
- 全表实际行数 **37 行**，而非声称的 31

---

## 🔵 低优先级：命名 / 口径

### 9. 风险编号 `R-TECH` vs `TECH-R`

| 编号 | 定义位置 | 内容 |
|---|---|---|
| `TECH-R-01~06` | `UAI-TECH-001 §17` | Rust 学习曲线、生态成熟度、runtime 锁定、serde 安全、浮点一致性、供应链 |
| `R-TECH-01~06` | `UAI-RISK-001 §6.7` | crate 维护中断、编译时间、测试工具链、LLM tradeoff、浮点确定性、供应链 |

两张表**内容不是一一对应**。例如 `TECH-R-01`「Rust 学习曲线」在 R-TECH 体系里无对应项；`R-TECH-02`「编译时间过长」来自 ADR-001 的 Consequences 而非技术选型书 §17。

### 10. 向量维度常量名

`UAI-CLASS-001 §4.4` 写作 `D_VEC_DIM`（下划线），`UAI-DICT-001 §10.1` 写作 `D-VEC-DIM`（连字符）。

---

## ⚙️ 代码与文档的落差

以下不是文档内部矛盾，而是**代码实况与设计目标**的差距。读文档时请注意时效。

### 11. CI 工具链版本低于 MSRV

| 位置 | 值 |
|---|---|
| `rust-toolchain.toml` | `channel = "1.98"` |
| `Cargo.toml` | `rust-version = "1.98"` |
| `.github/workflows/ci.yml` | `dtolnay/rust-toolchain@1.89.0`（**3 处**） |

CI 安装的工具链版本**低于项目声明的最低支持版本**。若要修，建议改为 `@stable`（对齐 `rust-toolchain.toml`）或 `@1.98.0`。

> 📌 背景：`d0cf6eb` 提交把 MSRV 从 1.75/1.82 升到 1.98，同时改了 Tech-Select 与 Workflow 文档，但漏改了 `ci.yml`。

### 12. Build artifact 路径与运行平台不符

`ci.yml` 的 Build job 跑在 `ubuntu-latest`，但上传路径写的是 `target/release/uai-cli.exe`（Windows 可执行文件名）。有 `if-no-files-found: warn` 兜底所以不会让 CI 失败，但 Linux 上永远产不出可用的 CLI artifact。

### 13. 依赖版本与选型书不一致

| 库 | 选型书 | 仓库实际 |
|---|---|---|
| `nalgebra` | 0.32.x | **0.33** |
| `rstest` | 0.18.x | **0.21** |
| `mockall` | 0.11.x | **0.13** |

### 14. 选型书列出的库尚未引入

`parry3d` / `rstar` / `rayon` / `tokio` / `axum` / `tonic` / `cargo-tarpaulin` / `cargo-mutants` / `cargo-audit` / `cargo-deny` 均**未出现在 `Cargo.toml` 或 CI 中**。

其中 `tokio` 未引入是 ADR-006 的刻意选择（PoC 不同步），其余属于尚未推进的 WBS。

### 15. README 的"项目状态"段落已过时

`README.md` 末尾写"当前处于文档化的需求/设计阶段，尚未进入 PoC 与代码实现阶段"，但仓库已存在：

- 完整的 4 crate Cargo workspace
- 已实装的 `mesh` 模块（OBJ 解析 + 几何计算 + 验证）
- 已实装的 `error` 模块（8 个错误码变体）
- 37 个测试函数
- 生效中的 GitHub Actions CI

### 16. API 设计文档与当前代码签名不符

`UAI-API-001 §5` 的使用示例中：

| 示例中的写法 | 实际情况 |
|---|---|
| `use uai_core::prelude::*` | ❌ 无 `prelude` 模块 |
| `PipelineConfig::default().with_seed(...)` | ❌ `PipelineConfig` 只有 pub 字段 `seed`，无 builder |
| `.with_providers(&llm, &physics, &vector, &graph)` | ❌ 无此方法；4 个 Provider trait 尚未定义 |
| `output.skeleton.joints.len()` | ❌ `RigOutput` 当前只有 `skeleton_id` / `joint_count` / `confidence` |
| `run_pipeline(...)` | ⚠️ 存在但恒返回 `Err(EmptyMesh)` |

### 17. `run_pipeline` 在 `RunPipeline` 上有命名歧义

`UAI-PROG-001 §5.1` 的主流程把「Rig Compiler」这一逻辑模块的输出称为 "Rig Hypothesis"，而 `UAI-API-001` 把顶层入口函数也叫 `run_pipeline`，其返回值类型是 `RigOutput`。命名上"hypothesis（假设）"与"output（产物）"的边界在两份文档间不统一。

---

## 建议的修订顺序

如果要收敛这些不一致，建议按**影响面从大到小**：

1. **许可证冲突**（`Cargo.toml` vs `LICENSE`）—— 涉及授权合规，必须先定性再改，改动只有一行
2. **逻辑模块 ↔ Rust 模块映射表**（新增一张对照表进 `UAI-PROG-001`）—— 缺失它会让两份"13 模块"长期并存误读
3. **ci.yml 工具链版本**（一行改动，消除 CI 装低于 MSRV 的工具链这一实质冲突）
4. **README 项目状态段落**（纯文档，直接影响新读者对项目阶段的判断）
5. **ADR 双轨**（给 `UAI-TECH-001 §18` 的六条加上"已被 `UAI-ADR-001` 取代"的标注，或直接删除该节并引用专章）
6. **阈值统一**（在 `UAI-CICD-001 §8` 或 `UAI-TECH-001 §13` 任一处收敛，另一处加引用）
7. **Inventory 计数**（纯数字修正）
8. **Build artifact 路径**（`uai-cli.exe` → 去掉 `.exe`，或改用 `target/release/uai-cli` 配合 `if-no-files-found`）
