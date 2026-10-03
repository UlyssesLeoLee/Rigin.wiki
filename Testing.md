# 测试

## 当前实况（读仓库核实）

| 项 | 数量 | 说明 |
|---|---|---|
| 测试函数总数 | **37** | `#[test]` / `#[rstest]` 计数 |
| `uai-core/src/mesh.rs` | 21 | ✅ 真实断言 |
| `uai-core/src/topology.rs` | 6 | 🟡 module_skeleton 占位（空函数体） |
| `uai-core/src/evidence.rs` | 2 | 🟡 module_skeleton 占位（空函数体） |
| `uai-core/src/pipeline.rs` | 2 | 🟡 验证 API 形状 + stub 行为 |
| `uai-core/src/error.rs` | 2 | ✅ 真实断言 |
| `uai-core/src/joint.rs` | 1 | 🟡 module_skeleton 占位（空函数体） |
| `uai-tests/tests/integration_test.rs` | 3 | ✅ 真实断言 |

**module_skeleton 是什么**：一部分测试被有意留成空壳，用测试名占住用例编号（如 `UAI-UT-CASE-017`），并在文档注释里写明"业务实装在 V1+（Phase 23），此处验证 mod 是 pub 路径"。这样做是为了让单元测试设计书的 170 条用例与代码位置保持可追踪的对应关系，避免实装时重新编号。它们**不验证任何业务逻辑**，不能算作通过。

---

## 怎么跑

```bash
# 全部测试（CI 用的命令）
cargo test --all-features --no-fail-fast

# 文档测试
cargo test --doc

# 单 crate
cargo test -p uai-core
cargo test -p uai-tests
```

### ⚠️ 相对路径陷阱

多个测试用**相对路径**读 fixture：

```rust
MeshInput::from_file("../tests/fixtures/cube.obj")
```

这个 `../` 是相对于 **crate 目录**（`uai-core/`）而非 workspace 根。所以：

- ✅ 用 `cargo test` 跑（Cargo 会把工作目录设到 crate 根）
- ❌ 不要把测试二进制单独拿出来跑，否则找不到 fixture

### 测试资产

```
tests/fixtures/
├── cube.obj          # 8 顶点 / 12 三角面
└── tetrahedron.obj   # 4 顶点 / 4 三角面
```

集成测试 `test_parse_cube_via_public_api` 断言 `cube.obj` 解析出 8 顶点 / 12 三角面。

---

## 测试金字塔（设计态）

三份独立测试设计书按测试金字塔组织，章节结构对齐 IPA `テストプロセス` (4.7 / 4.8)：

| 层 | 文档 | 规模 | 状态 |
|---|---|---|---|
| 单元测试 | `docs/07-ut-test-design/UAI-Unit-Test-Design.md` (`UAI-UT-001`) | **170** 条（`UAI-UT-CASE-001~170`） | 🟡 设计完成，执行未开始 |
| 集成测试 | `docs/08-it-test-design/UAI-Integration-Test-Design.md` (`UAI-IT-001`) | **92** 条（`UAI-IT-CASE-001~092`） | 🟡 设计完成 |
| 系统测试 | `docs/09-st-test-design/UAI-System-Test-Design.md` (`UAI-ST-001`) | **38** 个场景（含多 Step） | 🟡 设计完成 |

> ⚠️ **170 / 92 / 38 是"已设计"的用例数，不是"已通过"的用例数。** 引用这些数字时务必带上这个限定。

### 单元测试设计书的组织方式

按模块（MOD-xxx）分组，代码里的测试注释直接标注对应的 `UAI-UT-CASE-xxx` 编号与文档章节，形成双向可追溯。当前代码里已经这样标注的例子：

- `mesh.rs` — `MOD-001` Ingestion、`MOD-002` Geometry
- `topology.rs` / `evidence.rs` / `joint.rs` — `MOD-002` Geometry Feature Engine

### 覆盖范围

单元测试设计书覆盖 V1+ 全范围：**13 个核心模块 + DCC 集成层 + V1+ 扩展**。集成测试针对 **12 个模块间集成点** + Provider 切换 + 错误传播 + 知识库集成。系统测试覆盖端到端业务场景 + `AC-01~08` 验收 + 性能 / 安全 / 兼容性 / 可用性。

---

## 测试工具链

设计选型（`UAI-TECH-001 §13`）覆盖七类需求，仓库 `Cargo.toml` 中已声明的 dev-dependencies：

| 工具 | 用途 | 仓库声明版本 |
|---|---|---|
| `rstest` | 参数化测试 | 0.21 |
| `mockall` | trait mock（`#[automock]`） | 0.13 |
| `proptest` | 属性测试 | 1.x |
| `insta` | 快照测试（feature `yaml`） | 1.x |
| `criterion` | 基准测试（feature `html_reports`） | 0.5 |
| `cargo-tarpaulin` / `cargo-llvm-cov` | 覆盖率 | ❌ 未引入 |
| `cargo-mutants` | 变异测试 | ❌ 未引入 |

---

## 质量门禁阈值

⚠️ **设计文档里有两套互相冲突的阈值**，见 [Known-Inconsistencies](Known-Inconsistencies) 里的「覆盖率与变异测试阈值」条目。

| 指标 | `UAI-CICD-001 §8` / `UAI-CODE-001 §5.7` | `UAI-TECH-001 §13` |
|---|---|---|
| 覆盖率 line | ≥ 80%（警告级） | 85% |
| 覆盖率 branch | ≥ 65%（警告级） | 75% |
| 变异测试 killed | ≥ 60%（警告级） | ≥ 0.70 |

门禁严格度分级：格式 100% / Clippy 0 warning / 单测 100% 通过 = **阻止 PR**；覆盖率 / 变异测试 = **警告**；RUSTSEC unresolved / License 不在 allowlist / MSRV 编译 = **阻止 main**。

---

## PoC 退出准则（8 条）

这些是"最小闭环算不算完成"的判定线，全部满足才算完成（`UAI-POC-001 §5`）：

| 编号 | 准则 | 验证方式 |
|---|---|---|
| EXIT-001 | 端到端链路对全部内置资产（含未知类别）产出非空结果，不崩溃、不挂起 | 自动化集成测试 |
| EXIT-002 | 至少 1 个"高 Bottleneck 但非关节"反例资产，最终置信度明显低于真实关节案例 | 回归测试 + 人工复核 |
| EXIT-003 | Mock LLM 失败/超时时链路进入降级路径而非崩溃，`degraded_mode_flags` 正确记录 | 集成测试 |
| EXIT-004 | Mock Physics 返回"验证失败"时能观察到假设置信度相应降低（排序变化） | 集成测试 |
| EXIT-005 | DSL 编译失败用例不产出部分 Rig，返回结构化 `CompileError` | 单元测试 |
| EXIT-006 | `ProcessingRun.stage_timeline` 完整记录全部实际参与阶段，可事后追溯 | 人工检查一次真实运行 |
| EXIT-007 | Geometry / Topology 模块可独立于 Decomposition 单独运行单元测试 | CI 测试报告 |
| EXIT-008 | 全部 Mock Provider 严格实现契约，替换为真实 Provider 时**核心模块代码不需修改** | 架构评审 + 接口测试 |

---

## Mock 测试项目

四类外部依赖在 PoC 阶段全部 Mock，测试资产集设计见 `docs/06-mock-testing/UAI-Mock-Test-Project-Design.md` (`UAI-MOCK-001`)，含需求 / 基本设计 / 详细设计三部分。

Mock 必须覆盖**三类响应模式**：正常、超时/失败、边界。退出准则 EXIT-008 的重点是验证"换成真实 Provider 时核心模块不用改"——这是 Provider 抽象是否真的解耦了业务逻辑的试金石。

---

## 写测试的约定

来自 `UAI-CODE-001 §5.7`：

| 规则 | 级别 |
|---|---|
| 新代码必须有 UT | MUST |
| 公共 API 至少 1 个 happy path + 1 个 error path | MUST |
| 参数化测试用 `rstest` | SHOULD |
| 关键算法用 `proptest` 做属性测试 | SHOULD |
| 关键输出用 `insta` 做快照测试 | SHOULD |
| 覆盖率 ≥ 80% line / 65% branch | MUST |

写测试时的实际约束：fixture 路径是 crate 相对的 `../tests/fixtures/`；新增 fixture 放进 `tests/fixtures/`；测试注释里标注对应的 `UAI-UT-CASE-xxx` 编号以保持与设计书可追溯。
