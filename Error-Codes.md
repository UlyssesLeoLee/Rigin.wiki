# 错误码

错误处理有**一个铁律**（C-ERR-03）：顶层统一用 `UaiError` 枚举，**禁止用 `String` 当错误类型**。库代码必须用 `thiserror` 派生；二进制层用 `anyhow` 做上下文包装。

---

## 错误消息格式

```
[UAI-E-XXXX] <简明描述>: <附加上下文>
```

示例：`[UAI-E-1001] Invalid mesh format: unsupported extension: .blend`

每个错误码提供两个稳定方法：`code()` 返回错误码字符串，`category()` 返回错误大类。

---

## 六大类与编号区间

| 类名 | 编号段 | 含义 | 设计条数 |
|---|---|---|---|
| **Parse** | `UAI-E-1xxx` | 输入解析（OBJ / GLTF / JSON） | 8 |
| **Topology** | `UAI-E-2xxx` | 拓扑 / 几何分析 | 11 |
| **Provider** | `UAI-E-3xxx` | Provider 调用 / 切换 | 11 |
| **IO** | `UAI-E-4xxx` | 文件 / 网络 IO | 5 |
| **Config** | `UAI-E-5xxx` | 配置 / 参数 | 5 |
| **Internal** | `UAI-E-9xxx` | 内部断言 / panic 兜底 | 5 |

编号段 `6xxx` / `7xxx` / `8xxx` 留空未用。

> 文档自述为"30+ 错误码"，`UAI-ERR-001 §6` 逐行清点实为 **45 条**。

---

## 严重度与恢复策略

严重度三级：**Error**（不可恢复）/ **Warning**（可恢复）/ **Info**（提示）。

> ⚠️ `UAI-ERR-001 §3` 的用語表定义了 Info 级，但 `§6` 的各表里**没有任何 Info 级条目**。

| 严重度 | 占比（清点） | 行为 |
|---|---|---|
| Error | 多数 | 终止处理 |
| Warning | 13 / 45 | 重试 / 降级 / 跳过 / 修正 |
| Info | 0 | — |

按恢复行为归并的六种模式：

| 行为 | 触发条件 | 示例 |
|---|---|---|
| **终止处理** | Error 级，流程不可继续 | `1001` / `2010` / `2021` / `4001` |
| **有限重试** | Warning 级，外部依赖瞬时故障 | `3010`（1 次）、`3011`（指数退避）、`4010`（3 次） |
| **降级** | Provider 不可用时切换或跳过 | `3010` 降级、`3020` 跳过物理验证 |
| **修正 / 截断** | 数据可局部修复 | `2022` 归一化、`2023` 截断到限制范围、`2002` 取最大连通分量 |
| **跳过 / 容忍** | Warning 级，继续处理 | `1003` 跳过退化面、`5003` 用默认值 |
| **panic + report** | Internal 类 | `9001` / `9002` / `9999` |

系统测试阶段已设计的 4 条降级路径：**LLM / Physics / Retrieval / DCC RPA**。

---

## 代表性错误码

| 类 | 错误码 | 名称 | 严重度 | 恢复策略 |
|---|---|---|---|---|
| Parse | `UAI-E-1001` | `InvalidMeshFormat` | Error | 终止处理，提示用户转换格式 |
| Parse | `UAI-E-1003` | `DegenerateTriangle` | **Warning** | 跳过该三角面，记录计数 |
| Parse | `UAI-E-1020` | `JsonParseError` | Error | 终止处理，显示行号 |
| Topology | `UAI-E-2002` | `DisconnectedComponent` | **Warning** | 选取最大分量 |
| Topology | `UAI-E-2010` | `BottleneckDetectionFailed` | Error | 终止处理，提示检查几何 |
| Topology | `UAI-E-2021` | `JointHierarchyCycle` | Error | 终止处理（数据损坏） |
| Provider | `UAI-E-3010` | `LlmTimeout` | **Warning** | 重试 1 次，失败则降级 |
| Provider | `UAI-E-3011` | `LlmRateLimit` | **Warning** | 指数退避重试 |
| Provider | `UAI-E-3020` | `PhysicsSimulationFailed` | **Warning** | 跳过物理验证，仅输出骨架 |
| IO | `UAI-E-4001` | `FileNotFound` | Error | 终止处理，提示路径 |
| IO | `UAI-E-4010` | `NetworkError` | **Warning** | 重试 3 次，降级到 Mock |
| Config | `UAI-E-5003` | `ConfigFileNotFound` | **Warning** | 使用默认值并记录 |
| Config | `UAI-E-5020` | `SeedMissing` | **Warning** | 使用默认 `0xDEADBEEF` |
| Internal | `UAI-E-9001` | `InvariantViolation` | Error | panic + report bug |
| Internal | `UAI-E-9003` | `NumericalInstability` | **Warning** | 降级 / 重试 / 跳过 |

---

## 代码里已实现的变体

`uai-core/src/error.rs` 当前只有 **8 个变体**：

```rust
pub enum ErrorCategory {
    Parse,      // 1xxx  ✅ 有变体
    Topology,   // 2xxx  ⬜ 暂无变体
    Provider,   // 3xxx  ⬜ 暂无变体
    Io,         // 4xxx  ✅ 有变体
    Config,     // 5xxx  ⬜ 暂无变体
    Internal,   // 9xxx  ✅ 有变体
}

pub enum UaiError {
    InvalidMeshFormat { format: String },      // UAI-E-1001
    EmptyMesh { reason: String },              // UAI-E-1002
    DegenerateTriangle { area: f64 },          // UAI-E-1003
    DuplicateVertex { position: [f64; 3], count: u32 },  // UAI-E-1004
    FileNotFound { path: String },             // UAI-E-4001
    FileReadError { path: String, source: io::Error },   // UAI-E-4003
    InvariantViolation { msg: String },        // UAI-E-9001
    NumericalInstability { context: String },  // UAI-E-9003
}
```

已实现 `From<io::Error>` 转换：`io::ErrorKind::NotFound` → `FileNotFound`，其余 → `FileReadError`。

⚠️ 两个实现细节值得注意：

1. `DegenerateTriangle { area: f64 }` 用 `f64`，而 `mesh.rs` 里的 `Triangle::area()` 返回 `f32`。目前这个变体在 `mesh.rs` 中**并未被实际构造**（退化面走的是 `MeshWarning::DegenerateTriangle` 而非错误），所以类型不匹配尚未暴露。
2. `FileReadError` 在 `From<io::Error>` 里被填成 `path: "<unknown>"`，真实的 `io::Error` 本身不含路径信息，这条路径上的错误消息会丢失文件名。

---

## 编号与登记规范

| 规则 | 内容 |
|---|---|
| 格式 | `UAI-E-XXXX`，4 位 0-padded |
| A-ERR-01 | 错误码编号一经分配**永不回收** |
| C-ERR-01 | 新错误码须**先在 `UAI-ERR-001` 登记再写进代码** |
| C-ERR-02 | 错误信息须含错误码 + 简明描述 + ErrorContext |
| C-ERR-03 | 顶层统一 `UaiError` 枚举，禁用 `String` |

### 改动一个错误变体要同时做三件事

1. 在 `UAI-ERR-001` 登记
2. 同步更新 `#[error("...")]` 显示格式
3. 补对应单元测试（**≥1 个 happy path + ≥1 个 error path**）

---

## API 版本与弃用

| 项 | 规则 |
|---|---|
| MAJOR | 破坏性变更 |
| MINOR | 新增功能 |
| PATCH | 缺陷修复 |
| 弃用 | 用 `#[deprecated(since, note)]` 标注 |

---

## 排查建议

| 现象 | 先看 |
|---|---|
| mesh 读不出来 | `UAI-E-1001` / `1002` / `4001` / `4003`；注意 PoC 只支持 OBJ 三角面 |
| `validate` 报了一堆警告 | 那是 `MeshWarning` 不是错误，阈值见 [Code-Organization](Code-Organization) |
| LLM / Physics 相关失败 | 尚未实装，见 [Architecture](Architecture) 的 Provider 抽象一节 |
| 想知道设计上的完整 45 条 | 读 `docs/03-detailed-design/UAI-Error-Code-Catalog.md` (`UAI-ERR-001`) |
