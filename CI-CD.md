# CI/CD

> 本页分两部分：**当前实际配置**（读 `.github/workflows/ci.yml` 核实）与**设计规格**（`UAI-CICD-001`）。两者目前差距较大。

---

## 当前实际配置

仓库只有一个 workflow 文件：`.github/workflows/ci.yml`。

### 触发条件

```yaml
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
```

即**只有 PR 到 main 和 push 到 main 两种**。设计里的 nightly（每日 UTC 02:00）、release（tag `v*`）**尚未实现**。

### 全局环境变量

```yaml
env:
  CARGO_TERM_COLOR: always
  RUSTFLAGS: "-D warnings"      # 警告即错误
  RUST_BACKTRACE: "1"
```

### 三个 Job

| Job | 步骤 | 产物 |
|---|---|---|
| **Lint** | checkout → `dtolnay/rust-toolchain@1.89.0` (rustfmt, clippy) → `Swatinem/rust-cache@v2` → `cargo fmt --all -- --check` → `cargo clippy --all-targets --all-features -- -D warnings` | — |
| **Test** | checkout → toolchain → cache → `cargo test --all-features --no-fail-fast` → `cargo test --doc` | — |
| **Build** | checkout → toolchain → cache → `cargo build --release --workspace` → upload artifact | `uai-cli.exe`（`if-no-files-found: warn`） |

三个 Job 都跑在 `ubuntu-latest`，互相**无依赖关系**（并行执行）。

### ⚠️ 两个值得注意的点

1. **工具链版本不一致**：CI 写死 `dtolnay/rust-toolchain@1.89.0`，而 `rust-toolchain.toml` 锁定 **1.98**、`Cargo.toml` 的 `rust-version` 也是 **1.98**。1.89 < MSRV 1.98，这会让 CI 装一个低于项目声明的最低版本的工具链。见 [Known-Inconsistencies](Known-Inconsistencies)。
2. **Build 的 artifact 路径**写的是 `target/release/uai-cli.exe`——这是 Windows 可执行文件的路径，但 Job 跑在 `ubuntu-latest`。虽然有 `if-no-files-found: warn` 兜底不会让 CI 失败，但意味着 **Linux 上永远不会产出可用的 CLI artifact**。

---

## 本地等价命令

提交前把 CI 的门禁在本地跑一遍：

```bash
# Lint
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings

# Test
cargo test --all-features --no-fail-fast
cargo test --doc

# Build
cargo build --release --workspace
```

编码规范文档还额外要求一条 MSRV 验证：

```bash
cargo +1.98.0 check
```

---

## 设计规格（`UAI-CICD-001`）

### 四档触发器

| 触发器 | 条件 | 执行阶段 | 目的 |
|---|---|---|---|
| PR | PR 创建 / 推送 | lint + test（快速） | 阻止劣质代码合并 |
| main | 推送 main | lint + test + coverage + security | 主干始终绿 |
| nightly | 每日 **UTC 02:00** + `workflow_dispatch` | 全套（含 mutation + benchmark） | 提前发现问题 |
| release | tag 推送（`v*`） | 全套 + release 构建 | 发布版本 |

硬性约束：**C-CICD-01** PR 必须全部 lint + test 通过才能合并；**C-CICD-02** main 失败立即通知；**A-CICD-02** PoC 阶段构建矩阵**仅 Linux x86_64**。

### 12 个流水线阶段

| # | 阶段 | 工具 / 命令 | 估时 | 严格度 |
|---|---|---|---|---|
| 1 | Checkout | `actions/checkout@v4` | <5s | — |
| 2 | Setup Rust | `dtolnay/rust-toolchain@stable` + sccache | <60s | — |
| 3 | Cache | `Swatinem/rust-cache@v2` | <30s | — |
| 4 | Lint | `cargo fmt --check` + `cargo clippy -- -D warnings` | ~2min | **MUST** |
| 5 | Test | `cargo test --all-features` | ~3min | **MUST** |
| 6 | Coverage | `cargo tarpaulin` | ~5min | SHOULD |
| 7 | Mutation | `cargo mutants` | ~30min | SHOULD（nightly only） |
| 8 | Security | `cargo audit` + `cargo deny` | <1min | **MUST** |
| 9 | Build | `cargo build --release` | ~10min | **MUST** |
| 10 | Benchmark | `cargo bench` | ~15min | SHOULD（nightly only） |
| 11 | Deploy | V1+ 占位 | — | — |
| 12 | Report | 上传 artifacts + 状态徽章 | <30s | — |

设计中的三个工作流文件：`ci.yml`（PR + main）、`nightly.yml`（mutation / benchmark / outdated）、`release.yml`（tag `v*` → 产物 `uai-cli`、`uai-core.rlib`）。**后两个尚未创建。**

### 门禁阈值

| 指标 | 阈值 | 严格度 |
|---|---|---|
| 格式合规 | 100% | 阻止 PR |
| Clippy warnings | 0 | 阻止 PR |
| 单测通过率 | 100% | 阻止 PR |
| Coverage line | ≥ 80% | 警告 |
| Coverage branch | ≥ 65% | 警告 |
| Mutation killed | ≥ 60% | 警告 |
| RUSTSEC unresolved | 0 | 阻止 main |
| License allowlist | 全部允许 | 阻止 main |
| MSRV 编译 | 通过 | 阻止 main |

> ⚠️ 上表用的是 `UAI-CICD-001 §8` 的口径。`UAI-TECH-001 §13` 给的是另一套数字（85% / 75% / 0.70），见 [Known-Inconsistencies](Known-Inconsistencies)。

### 缓存策略

- `Swatinem/rust-cache`：registry / git / target 三层缓存，TTL 7 天
- `mozilla-actions/sccache-action`：跨 job 共享编译缓存，1 天
- 命中率目标 ≥ 80%，CI 启动 < 60s

### 依赖治理门禁

| 类别 | 策略 |
|---|---|
| patch 版本 | 自动合并 |
| minor 版本 | 季度批量升级 |
| major 版本 | 独立 PR 评估 |
| RUSTSEC 高危 | **7 天内修复**，或显式 ignore 并记录原因 |
| 工具 | `cargo audit`（nightly）+ `cargo deny` |

`Cargo.lock` **提交入库**（PoC 阶段需要精确锁版本保证可复现构建）。

---

## 尚未落地的工具

| 工具 | 用途 | 状态 |
|---|---|---|
| `cargo-tarpaulin` / `cargo-llvm-cov` | 覆盖率 | ❌ 未进 CI |
| `cargo-mutants` | 变异测试 | ❌ 未进 CI |
| `cargo audit` | 依赖漏洞扫描 | ❌ 未进 CI |
| `cargo deny` | License / 来源 allowlist | ❌ 未进 CI |
| `cargo outdated` | 依赖过期检查 | ❌ 未进 CI |
| sccache | 跨 job 编译缓存 | ❌ 未接 |
| pre-commit hook（rustfmt + clippy） | 本地前置检查 | ❌ 未装（PoC 出口门禁第 6 项） |
