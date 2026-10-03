# 代码组织

本页内容**直接读仓库核实**（`uai-core/src/**`、`uai-cli/src/**`、`uai-mock-providers/src/**`、`uai-tests/tests/**`、`Cargo.toml`、`.github/workflows/ci.yml`），与设计文档的差异在末尾单列。

---

## Workspace 布局

```
Rigin/
├── Cargo.toml               # workspace 根：4 个 member + 统一依赖版本 + workspace lints
├── Cargo.lock               # 提交入库（可复现构建）
├── rust-toolchain.toml      # 锁定 1.98 + rustfmt/clippy/rust-src，profile=minimal
├── .github/workflows/ci.yml
│
├── uai-core/                # 核心域逻辑（lib）
│   ├── Cargo.toml
│   └── src/
│       ├── lib.rs           # 模块导出 + 关键类型 pub use 重导出
│       ├── mesh.rs          # ✅ 已实装（28.9KB，21 个测试）
│       ├── error.rs         # ✅ 已实装（4.5KB，2 个测试）
│       ├── observability.rs # ✅ 已实装（0.7KB，tracing 初始化）
│       ├── pipeline.rs      # 🟡 stub（2.9KB，2 个测试）
│       ├── topology.rs      # 🟡 stub（2.4KB，6 个测试）
│       ├── evidence.rs      # 🟡 stub（1.2KB，2 个测试）
│       ├── joint.rs         # 🟡 stub（0.9KB，1 个测试）
│       ├── skeleton.rs      # 🟡 stub（0.6KB，含 RigOutput 占位结构）
│       └── providers.rs     # 🟡 stub（0.4KB，仅文档注释）
│
├── uai-mock-providers/      # 4 类 Provider 的 Mock（lib）— 当前仅文档注释
│   └── src/lib.rs
│
├── uai-cli/                 # 命令行入口（bin）
│   └── src/main.rs          # 2.2KB
│
├── uai-tests/               # 跨 crate 集成测试（test-only，publish = false）
│   └── tests/integration_test.rs
│
├── tests/fixtures/          # cube.obj / tetrahedron.obj
├── docs/                    # 31 份 UAI 文档 + ~200 个章节拆分文件
├── scripts/                 # 文档生成 / 拆分 / 索引脚本（Python）
└── wiki/                    # 本套 wiki 的源码
```

---

## 四个 crate 的职责与依赖

| crate | 类型 | 职责 | 依赖 |
|---|---|---|---|
| `uai-core` | lib | 核心域逻辑，13 个 Rust 模块的根命名空间 | nalgebra, petgraph, serde, serde_json, thiserror, tracing |
| `uai-mock-providers` | lib | LLM / Physics / Vector / Graph 四类 Mock 实现 | `uai-core`, serde_yaml |
| `uai-cli` | bin | 命令行入口 | `uai-core`, `uai-mock-providers`, clap, anyhow, tracing |
| `uai-tests` | test-only | 跨 crate 集成测试 | `uai-core`, `uai-mock-providers` |

**依赖方向规则**：`uai-core` **不得**依赖 `uai-mock-providers`；`uai-cli` 只依赖 `uai-core`。Mock 通过 `uai-core::providers::*` 的 trait 暴露给上层。

---

## `uai-core` 的模块导出

`uai-core/src/lib.rs` 里三条 crate 级 lint：

```rust
#![warn(missing_docs)]
#![deny(rust_2018_idioms)]
#![forbid(unsafe_code)]
```

顶层重导出（`pub use`）：

```rust
pub use error::{ErrorCategory, UaiError};
pub use mesh::{Aabb, Mesh, MeshFormat, MeshInput, MeshSource, Triangle, Vec3};
pub use pipeline::{run_pipeline, PipelineConfig};
```

`evidence` / `joint` 目前带 `#[allow(dead_code)]` 标注为预留模块。

---

## `mesh` 模块 API（当前唯一实装的计算模块）

### 输入类型

```rust
pub type Vec3 = nalgebra::Vector3<f32>;
pub type Mat4 = nalgebra::Matrix4<f32>;

pub enum MeshSource { File(PathBuf), Bytes(Vec<u8>) }
pub enum MeshFormat { OBJ, GLTF, FBX }        // GLTF/FBX 为 V1+，PoC 返回错误
pub enum CoordSystem { YUpZForwardRH, ZUpYForwardRH, YUpZForwardLH }
pub enum LengthUnit  { Meter, Centimeter, Inch }

pub struct MeshInput {
    pub source: MeshSource,
    pub format: MeshFormat,
    pub coord_system: CoordSystem,   // from_file 默认 YUpZForwardRH
    pub length_unit: LengthUnit,     // from_file 默认 Meter
}
```

### 几何类型与方法

| 类型 | 方法 | 备注 |
|---|---|---|
| `Triangle { v0, v1, v2 }` | `area()` / `is_degenerate(eps)` | 面积 = 叉积长度 / 2 |
| `Aabb { min, max }` | `center()` / `half_extents()` / `volume()` / `contains(p)` | |
| `Mesh` | `new(vertices, triangles)` | 空输入 / 非有限坐标会返回 `Err` |
| | `parse(&MeshInput)` | 顶层便捷入口；GLTF/FBX 直接报错 |
| | `aabb(&mut self)` | ⚠️ 取 `&mut self`，结果写入缓存 |
| | `validate(&self)` | 返回 `Vec<MeshWarning>`，**不阻断** |
| | `filter_degenerate(&self, eps)` | 返回新 `Mesh` |
| | `vertex_count()` / `triangle_count()` | |

### 验证警告

```rust
pub enum MeshWarning {
    DegenerateTriangle { index: usize, area: f32 },
    DuplicateVertex { position: Vec3, count: u32 },
    NonFiniteCoordinate { vertex_index: usize },
}
```

⚠️ 退化面阈值硬编码为 `1e-12`，重复顶点距离阈值为 `1e-8`。重复顶点检测是 **O(V²) 朴素实现**（代码注释标明适用于 PoC 的 5K 顶点规模）——这是已知的规模上限，大网格会退化。

### OBJ 解析器的当前边界

- 只解析 `v`（顶点）与 `f`（面）两类行
- 只支持三角面；`f` 行顶点数 ≠ 3 直接报错
- 忽略 `vt` / `vn` / `g` / `s` / `o` / `mtllib` / `usemtl` 及未知行
- 面索引支持 `1`、`1/2`、`1/2/3`、`1//3` 写法（只取斜杠前顶点索引）
- OBJ 是 1-indexed，索引 `0` 会报错并提示
- `Mesh::name` 从文件路径的 `file_stem` 提取；`Bytes` 来源时为 `None`

---

## 错误模型

`uai-core/src/error.rs` 定义统一枚举 `UaiError`（`thiserror` derive），每个变体对应一个稳定错误码：

| 变体 | 错误码 | 类别 |
|---|---|---|
| `InvalidMeshFormat { format }` | `UAI-E-1001` | Parse |
| `EmptyMesh { reason }` | `UAI-E-1002` | Parse |
| `DegenerateTriangle { area }` | `UAI-E-1003` | Parse |
| `DuplicateVertex { position, count }` | `UAI-E-1004` | Parse |
| `FileNotFound { path }` | `UAI-E-4001` | Io |
| `FileReadError { path, source }` | `UAI-E-4003` | Io |
| `InvariantViolation { msg }` | `UAI-E-9001` | Internal |
| `NumericalInstability { context }` | `UAI-E-9003` | Internal |

提供 `category()` 与 `code()` 两个方法，以及 `From<io::Error>` 转换（`NotFound` → `FileNotFound`）。错误消息格式固定为 `[UAI-E-XXXX] <简明描述>: <附加上下文>`。

> ⚠️ 代码里目前只实现了 8 个错误码变体，而 `UAI-ERR-001` 设计了 45 条（6 大类）。`ErrorCategory` 枚举已经预留了 `Topology` / `Provider` / `Config` 三个分支但暂无变体落入。完整目录见 [Error-Codes](Error-Codes)。

**改动约束**：错误变体的增删必须同时 ① 在 `UAI-ERR-001` 登记 ② 更新显示格式 ③ 补对应 UT（≥1 happy path + ≥1 error path）。

---

## 错误处理规范（ADR-005 / `UAI-CODE-001 §5.4`）

| 位置 | 规则 |
|---|---|
| lib（`uai-core` 等） | 用 `thiserror` 派生 `UaiError`；**禁止 `unwrap()` / `expect()` / `panic!()`** |
| bin（`uai-cli`） | 用 `anyhow::Result` 做应用层上下文包装 |
| 跨层 | Provider 错误各自实现 `From<ProviderError> for UaiError` |
| 通用 | **禁止用 `String` 当错误类型**（C-ERR-03） |

---

## `uai-cli`

```rust
uai-cli parse <path>       # 打印顶点数 / 三角面数 / AABB min·max·volume
uai-cli validate <path>    # 打印 MeshWarning 列表，干净时输出 ✓
```

`main()` 启动时先调 `observability::init()` 初始化 tracing（`RUST_LOG` 驱动，默认 `info`），日志格式为 pretty + 带 target 与行号。

**尚未实现**：`submit` / `status` / `result` / `correct` / `batch-submit` / `export` 这些设计中的子命令，以及 `run_pipeline` 的实际编排逻辑。

---

## `uai-mock-providers`

文件当前只有模块级文档注释，说明了 4 个 Mock 的定位（`MockLlmProvider` YAML 驱动、`MockPhysicsProvider` 位姿检查、`InMemoryVectorProvider` brute-force L2、`PetgraphGraphProvider` petgraph 后端），**实现体为空**。`Cargo.toml` 里已声明 `serde_yaml` 依赖，为 YAML 驱动的 LLM Mock 做准备。

---

## 实装范围与设计文档的差异

这一节很重要——**代码实际依赖比技术选型书少很多**。

| 设计文档要求 | 仓库实际 |
|---|---|
| `nalgebra` 0.32.x | `nalgebra` **0.33** |
| `parry3d` 0.13.x（几何查询） | ❌ 未引入 |
| `rstar` 0.12.x（空间索引） | ❌ 未引入 |
| `rayon` 1.x（并行） | ❌ 未引入 |
| `tokio` 1.x | ❌ 未引入（PoC 阶段刻意不用，见 ADR-006） |
| `rstest` 0.18.x | `rstest` **0.21** |
| `mockall` 0.11.x | `mockall` **0.13** |
| 4 个 Provider trait 定义 | ❌ 尚未写出 |
| `region` / `bottleneck` / `config` / `io` 模块 | ❌ 尚无文件 |

当前实际使用的依赖只有：`nalgebra` / `petgraph` / `serde` / `serde_json` / `thiserror` / `anyhow` / `tracing` / `tracing-subscriber` / `clap` / `rstest` / `mockall` / `proptest` / `insta` / `criterion`（后五个声明在 dev-dependencies）。

> 🕐 **时点说明**：本页记录的是 2026-10 读取仓库时的状态。设计文档的依赖清单是 V1+ 目标态，不是当前状态。

---

## `scripts/` 目录

文档体系的生成工具链（Python）：

| 脚本 | 用途 |
|---|---|
| `split_docs.py` | 按 `##` 把设计文档拆成章节级 md 文件 |
| `generate_index.py` | 重新生成各目录 README 索引 |
| `gen_ut_test_design.py` / `gen_it_test_design.py` / `gen_st_test_design.py` | 生成三份测试设计书 |
| `gen_tech_selection.py` | 生成技术选型书 |
| `ipa_standardize_existing.py` / `ipa_standards.py` | IPA 共通フレーム格式标准化 |
| `reorganize_docs.py` / `refresh_folder_readmes.py` | 目录重组与 README 刷新 |
| `fix_doc_references.py` / `fix_mesh_parse.py` / `update_split_scripts.py` | 定点修复 |

拆分是**幂等**的，改完原文重跑即可：

```bash
python scripts/split_docs.py
python scripts/generate_index.py
```
