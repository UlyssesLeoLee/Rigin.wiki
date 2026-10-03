# 快速开始

## 环境要求

| 项 | 要求 | 来源 |
|---|---|---|
| Rust 工具链 | **1.98**（`rust-toolchain.toml` 锁定） | `rust-toolchain.toml` |
| 组件 | `rustfmt` / `clippy` / `rust-src` | `rust-toolchain.toml` |
| profile | `minimal` | `rust-toolchain.toml` |
| Rust edition | 2021，resolver 2 | `Cargo.toml` |
| 许可证 | ⚠️ `LICENSE` 文件为 **AGPL-3.0**，但 `Cargo.toml` 写 `MIT OR Apache-2.0`（冲突，见 [Known-Inconsistencies](Known-Inconsistencies)） | `LICENSE` / `Cargo.toml:15` |

装了 `rustup` 的话，进到仓库目录后工具链会自动切换到 1.98，不需要手动 `rustup install`。

> ⚠️ 仓库里 CI 配置文件目前写的是 `dtolnay/rust-toolchain@1.89.0`，与 `rust-toolchain.toml` 锁定的 1.98 不一致，见 [Known-Inconsistencies](Known-Inconsistencies)。

---

## 获取代码

```bash
git clone https://github.com/UlyssesLeoLee/Rigin.git
cd Rigin
```

---

## 仓库结构速览

```
Rigin/
├── Cargo.toml            # workspace 定义（4 个 member）
├── rust-toolchain.toml   # 工具链锁定 1.98
├── uai-core/             # 核心域逻辑：13 个模块的根命名空间
├── uai-mock-providers/   # 4 类外部 Provider 的 Mock 实现
├── uai-cli/              # 命令行入口（uai-cli）
├── uai-tests/            # 跨 crate 集成测试
├── docs/                 # 31 份 UAI 文档 + 约 200 个章节拆分文件
├── scripts/              # 文档生成与拆分脚本
├── tests/fixtures/       # cube.obj / tetrahedron.obj
├── .github/workflows/    # CI 流水线
└── wiki/                 # 本套 wiki 的源码（发布后即为本页）
```

详见 [Code-Organization](Code-Organization)。

---

## 构建

```bash
# 开发构建
cargo build --workspace

# 发布构建（CI 用的就是这条）
cargo build --release --workspace
```

产物：`target/release/uai-cli`（Windows 下为 `uai-cli.exe`）。

---

## 测试

```bash
# 全部测试（CI 用的命令）
cargo test --all-features --no-fail-fast

# 文档测试
cargo test --doc
```

注意部分测试用**相对路径**读 fixture（`../tests/fixtures/cube.obj`），所以要按 Cargo 的方式运行（`cargo test`），不要把测试二进制单独拿出来跑。

更完整的测试说明见 [Testing](Testing)。

---

## 质量门禁（提交前本地跑一遍）

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
```

workspace 级 lint 约定（`Cargo.toml [workspace.lints]`）：

| lint | 级别 | 含义 |
|---|---|---|
| `unsafe_code` | `forbid` | 禁止一切 `unsafe` |
| `unused_must_use` | `deny` | 忽略返回值即报错 |
| `missing_docs` | `warn` | 公开项必须写文档 |
| `clippy::all` | `warn` | |
| `clippy::pedantic` | `warn` | 额外开了 `module_name_repetitions` / `must_use_candidate` / `missing_errors_doc` / `missing_panics_doc` 的豁免 |

CI 还设了全局 `RUSTFLAGS: "-D warnings"`，本地如果看到警告也建议直接清掉。

---

## 命令行用法

`uai-cli` 目前提供两个子命令：

```bash
# 解析 mesh 并打印统计（顶点数 / 三角面数 / AABB）
uai-cli parse tests/fixtures/cube.obj

# 验证 mesh 完整性，打印警告（退化面、重复顶点）
uai-cli validate tests/fixtures/cube.obj
```

`parse` 的输出形如：

```
Mesh: tests/fixtures/cube.obj
  vertices:   8
  triangles:  12
  AABB min:   [-0.500, -0.500, -0.500]
  AABB max:   [ 0.500,  0.500,  0.500]
  AABB vol:   1.0000
```

`validate` 干净时输出 `✓ Mesh clean: no warnings`，否则逐条列出 `MeshWarning`。

### 当前 CLI 的边界

- **只支持 Wavefront OBJ**，且只解析三角面。`MeshFormat::GLTF` / `MeshFormat::FBX` 的枚举变体已存在，但 `Mesh::parse` 会直接返回 `InvalidMeshFormat`，推迟到 V1+
- 解析时忽略 `vt` / `vn` / `g` / `s` / `o` / `mtllib` / `usemtl` 等行
- 面的顶点索引支持 `1`、`1/2`、`1/2/3`、`1//3` 写法，但只取斜杠前的顶点索引；OBJ 是 1-indexed，索引 `0` 会报错
- `uai-cli` 还没有 `run` 子命令——`run_pipeline` 目前是 stub，恒定返回 `EmptyMesh` 错误

---

## 用库的方式

最小可跑示例（当前实装范围内）：

```rust
use uai_core::{Mesh, MeshInput};

let input = MeshInput::from_file("tests/fixtures/cube.obj")?;
let mut mesh = Mesh::parse(&input)?;

println!("{} vertices, {} triangles", mesh.vertex_count(), mesh.triangle_count());

let aabb = mesh.aabb();      // 注意：aabb(&mut self)，会写入缓存
println!("volume = {}", aabb.volume());

for w in mesh.validate() {
    println!("warning: {:?}", w);
}
# Ok::<(), uai_core::UaiError>(())
```

完整 Pipeline 的目标用法（**尚未实装**，出自 `UAI-API-001 §5` 设计文档）：

```rust
use uai_core::prelude::*;

let config = PipelineConfig::default().with_seed(0xDEADBEEF);
let input = MeshInput::from_file("tests/fixtures/cube.obj")?;
let output = run_pipeline(&input, &config)?;   // 当前恒返回 Err(EmptyMesh)
println!("{} joints", output.skeleton.joints.len());
```

⚠️ 上例来自设计文档，与当前代码不一致：`PipelineConfig` 目前只有 `seed` 字段、没有 `with_seed` / `with_providers` 构造器，`prelude` 模块也不存在。差异记录见 [Known-Inconsistencies](Known-Inconsistencies)。

---

## 下一步

- 想理解系统怎么工作 → [Concepts](Concepts) → [Architecture](Architecture)
- 想知道现在该做什么 → [Development-Workflow](Development-Workflow) → [Roadmap](Roadmap)
- 想动手改代码 → [Contributing](Contributing) → [Coding-Standards 见 `docs/04-poc-plan/UAI-Coding-Standards.md`]
