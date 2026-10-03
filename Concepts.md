# 核心概念

读懂 UAI 之前先记住这几组概念。术语定义散落在各文档 §3，这里做汇总。

---

## 全局约定

这几条是**硬约束**，改动前务必确认：

| 约定 | 值 | 出处 |
|---|---|---|
| 坐标系 | **Y-up / +Z forward / 右手系** | QA-15，`UAI-DICT-001 §4` |
| 长度单位 | **米**；角度 **弧度** | `UAI-DICT-001 §4` |
| 浮点类型 | 默认 `f32`；大数累加用 compensated sum | `UAI-DICT-001 §4` |
| 集合类型 | **禁用 `HashMap`，一律 `BTreeMap`**（保证确定性遍历） | D-43，`UAI-DICT-001 §14` |
| 产物版本字段 | `format_version: "uai-rig-0.1"` 必填 | `UAI-DICT-001 §14` |
| 随机种子 | 默认 `0xDEADBEEF` | D-26 |
| `unsafe` | **forbid**（仅第三方 crate 内部可用） | `Cargo.toml [workspace.lints]` |

禁用 `HashMap` 这一条容易被忽略：它不是性能考量，而是**跨平台可复现性**要求——哈希表遍历顺序不保证稳定，会让"同样的输入产生同样的输出"这条验收标准失效。

---

## 领域概念

### 三大知识图谱层

| 层 | 装什么 | 生命周期 |
|---|---|---|
| **Instance Graph** | 本次处理的 Region 层级、关系边、假设、证据引用 | 随单次处理 |
| **Experience Graph** | 验证报告、人工修正记录、`ProcessingRun` | 累积 |
| **Pattern Graph** | 挖掘出的抽象 Pattern / Rule（带 `pattern_version`，允许多版本并存比较） | 累积，离线更新 |

三层 Schema 都携带 `schema_version`。

### 关键实体

| 实体 | 是什么 | 属于哪层 |
|---|---|---|
| **Asset** | 被处理的三维资产（类型、来源、处理状态） | Instance |
| **Region** | 结构拆分产生的一个区域节点，带层级关系 | Instance |
| **GeometryEvidence** / **TopologyEvidence** | 与 Region 关联的特征证据（**存引用，不存原始几何**） | Instance |
| **RelationEdge** | Region 之间的关系：`CONNECTS` / `PART_OF` / `SYMMETRIC_WITH` / `MOVES_RELATIVE_TO` / `ATTACHED_VIA` | Instance |
| **ArticulationHypothesis** | 一个结构假设（DSL 引用 + Confidence + 触发规则引用） | Instance |
| **ValidationReport** | 一次物理验证的结果 | Experience |
| **CorrectionRecord** | 一次人工修正记录 | Experience |
| **Pattern** / **Rule** | 抽象结构规律（Confidence / Support / Evidence / Counterexample / Version） | Pattern |
| **ProcessingRun** | 一次完整流程的执行记录，可追溯性锚点 | Experience |

### 实体关系

```
Asset 1 ──* Region
Region * ──* Region            : RelationEdge
Region 1 ──* ArticulationHypothesis
ArticulationHypothesis 1 ──* ValidationReport
ArticulationHypothesis 0..1 ──* CorrectionRecord
ProcessingRun 1 ──* ArticulationHypothesis
Pattern * ──* ArticulationHypothesis   : 引用
```

**存储边界**：原始 mesh 的顶点/面数据留在文件系统或专用几何存储，图库只存引用；向量数据存 Vector Store，图节点只存向量 ID。

---

## 三层证据

| 证据层 | 产出模块 | 内容 |
|---|---|---|
| **GeometryEvidence** | Geometry Feature Engine | 曲率、厚度、体积、伸长度、对称性、空间关系、测地距离、中轴 |
| **TopologyEvidence** | Topology Feature Engine | 连通性、组件、边界、缝合线、分支、环路、瓶颈、邻接 |
| **Structural Evidence** | 汇总 | Geometry + Topology + 可选 Motion / Physics 摘要 |

**Provider 边界**：LLM 只接收**结构化证据摘要**，不接收原始几何。这是让 LLM 调用可控（token 上限、成本、可复现）的前提。

---

## Bottleneck ≠ Joint

项目最核心的一条设计约束，值得单独一节。

- **Bottleneck** 是拓扑现象：顶点 degree ≥ 4 + 局部曲率高
- **Joint** 是运动学概念：这个部位能绕某根轴以若干自由度转动

瓶颈是关节的**必要线索，但不是充分条件**。一个 T 形接头、焊缝、装饰凸起都可能产生高 bottleneck，却完全不该被当成关节。

实现层的硬性要求：瓶颈检测**必须输出证据强度分数，禁止直接输出布尔型"是否为关节"**（`UAI-FR-TOP-006`）。PoC 退出准则 EXIT-002 专门用一个"高 Bottleneck 但非关节"的反例资产来验证这条——它的最终置信度必须明显低于真实关节案例。

---

## Universal Rig

系统的最终产物不是 Skeleton，而是 **Universal Rig Graph**；Skeleton、Constraints、Skinning Regions 都是它的派生表示。

| 概念 | 说明 |
|---|---|
| **Joint** | 关节假设，带类型标注（如 `rotational`），作为映射到 Hinge / Ball Joint 等原语的依据 |
| **JointAxis** | 关节轴；不变量 `‖axis‖ ≈ 1.0`；`angle_min < angle_max` |
| **DOF** | 自由度（Degree of Freedom） |
| **Skeleton** | 骨架；不变量：**单根 + 无环**，根到所有关节的路径唯一 |
| **Bone** | 骨骼；不变量：`length > 0`、`head_joint != tail_joint` |
| **Confidence** | 置信度；不变量 `0.0 ≤ value ≤ 1.0`，各分项也都在 `[0,1]` |

### 编译链

```
Structural DSL  ──确定性编译──▶  Rig Hypothesis（结构化对象，非 DSL 文本）
                                      │
                                      ├──▶ Structural Graph
                                      ├──▶ Articulation Graph
                                      ├──▶ Rig Graph
                                      ├──▶ Skeleton（Joint / Axis / DOF / Range of Motion）
                                      ├──▶ Constraints
                                      └──▶ Skinning Regions
```

**编译必须是确定性的**——同样的 DSL 输入必须产出逐字节一致的输出。DSL 文本还要能**无损映射回**触发它的 Structural Grammar 规则引用，保证编译后可追溯。

---

## Structural DSL

LLM 与 Compiler 之间的**契约边界**。顶层结构：

```
STRUCTURE <name> {
  PART <id> {
    role = hub          // 如 hub / appendage
    SEGMENT ...
    JOINT <id> {
      type = rotational   // 映射到 Hinge / Ball Joint 等原语
    }
  }
}
```

- `PART` 可嵌套 `SEGMENT` / `JOINT`
- `PART` 须支持 `role` 属性
- `JOINT` 须支持类型标注
- DSL 文本须可无损映射回其触发的 Grammar 规则引用

---

## 关键不变量速查

实现时这些由构造函数强制（`new()` 返回 `Result`），违反即为 bug：

| 类型 | 不变量 |
|---|---|
| `Vector` | `data.len() == D_VEC_DIM` |
| `JointAxis` | 归一化，`‖axis‖ ≈ 1.0`；`angle_min < angle_max` |
| `Confidence` | `0.0 ≤ value ≤ 1.0`（构造时 clamp） |
| `Skeleton` | 单根、无环，根到所有关节路径唯一 |
| `Aabb` | 逐分量 `min ≤ max` |
| `Triangle` | 三顶点不共线，面积 > ε |
| `Mesh` | 顶点数 > 0 且三角面数 > 0 |
| `TopologyGraph` | 边的两端必在 `nodes` 中，无重复 `(source, target)` |
| `Joint` | 无自环，`child_joints` 无重复 ID |
| `Bone` | `length > 0`，`head_joint != tail_joint` |
| `StructuralEvidence` | 子图节点数 ≤ 1024（PoC） |
