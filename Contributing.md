# 参与贡献

## 分支模型

仓库当前使用 `agent/<layer>-<scope>` 与 `claude/<topic>` 两种分支命名，实际协作按分支隔离。

推荐流程：

1. 从 `main` 切出工作分支
2. 提交前在本地跑完质量门禁（见下）
3. 向 `main` 开 PR，等待 CI 三件套（lint / test / build）全绿
4. 合并后删除分支

**多 Agent / 多 worktree 并行协作**时，请确保一个分支只对应一条工作线，避免两个 Agent 同时改同一分支导致互相覆盖。

---

## 提交前必须跑的命令

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features --no-fail-fast
cargo test --doc
cargo build --release --workspace
```

这五条对应 CI 的 Lint / Test / Build 三个 job。编码规范文档还要求 MSRV 验证：

```bash
cargo +1.98.0 check
```

---

## 编码规范要点

完整规范见 `docs/04-poc-plan/UAI-Coding-Standards.md` (`UAI-CODE-001`)，以下是最常踩的几条。

### 错误处理

| 位置 | 规则 |
|---|---|
| lib | `thiserror` 派生 `UaiError`；**禁止 `unwrap()` / `expect()` / `panic!()`** |
| bin | `anyhow::Result` |
| 通用 | 禁止用 `String` 当错误类型；转换用 `From` |

### 安全

- **禁止 `unsafe`**（第三方 crate 内部除外）
- 禁 `std::ptr` / `transmute`
- 禁硬编码密钥 / token
- 禁在日志中打印敏感数据

### 文档

- 每个 `pub` 项必须有 `///`
- 每个 `module` 顶部有 `//!`
- 示例代码用 ` ```rust ` 标注且**必须能编译**
- lib root 加 `#![warn(missing_docs)]`

### 测试

- 新代码必须有 UT
- 公共 API 至少 1 个 happy path + 1 个 error path
- 参数化用 `rstest`，关键算法用 `proptest`，关键输出用 `insta`
- 测试注释标注对应的 `UAI-UT-CASE-xxx` 编号，保持与设计书可追溯

### 风格

- rustfmt 默认 + `max_width = 100`
- `#![deny(rust_2018_idioms)]`
- 禁止手动格式化绕过 rustfmt
- 禁止无理由的 `#[allow(...)]`

### 命名

| 对象 | 规范 | 例 |
|---|---|---|
| 类型 | CamelCase | `MeshInput` |
| 函数 | snake_case | `vertex_count` |
| 常量 | SCREAMING_SNAKE_CASE | `DEFAULT_SEED` |
| 模块 | snake_case | `mesh` |
| crate | kebab-case | `uai-core` / `uai-cli` / `uai-mock-providers` |
| 错误类型 | 以 `Error` 结尾 | `UaiError` |

### 并发（PoC 阶段）

- 优先同步代码；CPU-bound 用 rayon
- 共享状态用 `Arc<Mutex<T>>` 或消息传递
- 避免全局可变状态
- **PoC 不引 tokio runtime，不在同步上下文 `.await`**

---

## 改动的连带要求

本项目的文档是**互相追踪**的。改动不是只改代码：

| 你改了什么 | 还要同步 |
|---|---|
| 新增 / 删除 `UaiError` 变体 | `UAI-ERR-001` 登记 + 更新显示格式 + 补 UT（≥1 happy + ≥1 error） |
| 改了核心设计结论 | 跨文档同步 + 重置 baseline + CI 重跑（`UAI-WORKFLOW-001 §23.3` 的跨阶段变更门禁） |
| 改了设计文档原文 | 重跑 `python scripts/split_docs.py` + `python scripts/generate_index.py` |
| 推翻某条 ADR | **不能改原 ADR**，新增 ADR-NNN（从 007 开始） |
| 新增错误码 | 编号**永不回收**（A-ERR-01） |

**阶段门禁未关闭前禁止进入下一阶段**（C-WF-04）——提交 PR 前先确认改动落在哪个阶段、是否触碰了出口门禁条件。

---

## 维护这套 Wiki

Wiki 源码在仓库的 **`wiki/` 目录**，与主仓一起版本控制。

### 页面清单

| 文件 | 页面 |
|---|---|
| `Home.md` | 首页 |
| `_Sidebar.md` | 侧边栏导航（GitHub wiki 特殊文件） |
| `Getting-Started.md` | 快速开始 |
| `Concepts.md` | 核心概念 |
| `Architecture.md` | 系统架构 |
| `Code-Organization.md` | 代码组织 |
| `Error-Codes.md` | 错误码 |
| `Development-Workflow.md` | 开发工作流 |
| `Documentation.md` | 文档体系 |
| `Testing.md` | 测试 |
| `CI-CD.md` | CI/CD |
| `Decisions.md` | 架构决策记录 |
| `Roadmap.md` | 路线图 |
| `Contributing.md` | 参与贡献（本页） |
| `Known-Inconsistencies.md` | 文档勘误与待确认项 |

### 发布流程

GitHub wiki 是一个独立的 git 仓库（`<repo>.wiki.git`），与主仓分开：

```bash
# 1. 克隆 wiki 仓库
git clone https://github.com/UlyssesLeoLee/Rigin.wiki.git .wiki-work
cd .wiki-work

# 2. 同步本地 wiki/ 目录
rsync -av --delete ../wiki/ .

# 3. 提交并推送
git add -A
git commit -m "docs(wiki): sync from repo wiki/ directory"
git push origin master
```

> ⚠️ **首次创建 wiki 有前置条件**：GitHub 的 wiki 仓库是在**网页上创建第一个页面时**才生成的。直接 `git clone <repo>.wiki.git` 会返回 `Repository not found`，必须先在 <https://github.com/UlyssesLeoLee/Rigin/wiki> 点一次 "Create the first page"。

### 写作约定

- **链接写法**：页面间用 `[架构](Architecture)`，不要写 `Architecture.md`（GitHub wiki 会把 `.md` 当成页面名的一部分）
- **引用设计文档**：标出文档编号 + 章节号，如 `UAI-BD-001 §4.2`，方便回原文核对
- **标注事实状态**：区分「已实装（读仓库核实）」与「设计目标」，不要把设计意图写成现状
- **不要复制 `docs/` 的内容**：Wiki 是导航层。摘要 + 索引就够，细节回 `docs/` 读
- **发现文档矛盾**：记到 [Known-Inconsistencies](Known-Inconsistencies)，不要在 Wiki 里"二选一"抹平

---

## 提交信息风格

仓库现有的提交信息采用 `<type>(<scope>): <subject>` 格式：

```
docs(rgs-spec-p0p1-fix): v0.4 §5 缺口实证闭环 (G-01/G-03/G-04)
uai-core(ut): UAI-UT-CASE-001~009 mesh 解析+格式+边缘用例 (9 条)
chore(rigin): MSRV 1.75/1.82 → 1.98 (Tech-Select + Workflow 升版)
```

`type` 取值参考：`feat` / `fix` / `docs` / `chore` / `refactor` / `test`。`scope` 用 crate 名或文档域。
