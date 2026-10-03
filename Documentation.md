# 文档体系

> 31 份 UAI 成果物 / 12 个子目录 / 约 200 个章节拆分文件 / 约 660KB
> 索引原文：`docs/00-project-mgmt/UAI-Documents-Inventory.md` (`UAI-INV-001`)

---

## 为什么要写两遍

每份设计文档都有**两个层级**：

| 层级 | 用途 |
|---|---|
| **单文件原文**（`UAI-XXX.md`） | 单一来源：PDF 导出、跨文档全文检索、§N 精确定位 |
| **按章节拆分的 md 文件** | 导航与编辑入口，便于分节评审和局部修改 |

两者互相对应，拆分由脚本幂等生成。

```bash
python scripts/split_docs.py        # 按 ## 重新拆分
python scripts/generate_index.py    # 重新生成各目录 README 索引
```

每个拆分文件的头部含「来源文档 / 上一节 / 下一节」导航，可串联阅读。每个子目录的 `README.md` 是该阶段的文档清单（含 IPA 阶段映射）。

---

## 目录结构

```
docs/
├── 00-project-mgmt/         横切：工作流 / 风险 / QA / Changelog / Inventory
├── 01-requirements/         需求定义（1 主 + 48 拆分 + README）
├── 02-basic-design/         基本设计（BD + TECH + ADR + 拆分 + README）
│   └── 20-technology-selection/    技术选型拆分子目录（22 个 md）
├── 03-detailed-design/      详细设计（DD + DICT + ERR + 6 子阶段 + 拆分 + README）
├── 04-poc-plan/             PoC 计划（PoC + CODE + CICD + PREIMPL-QA + 拆分 + README）
├── 05-deployment/           部署 + 运用（DEPLOY + OPS + 拆分 + README）
├── 06-mock-testing/         Mock 测试项目（1 主 + 6 拆分 + README）
├── 07-ut-test-design/       单元测试设计（1 主 + 16 拆分 + README）
├── 08-it-test-design/       集成测试设计（1 主 + 16 拆分 + README）
├── 09-st-test-design/       系统测试设计（1 主 + 16 拆分 + README）
├── 11-migration/            迁移计划（V1+ 骨架 + README）
└── 12-maintenance/          维护计划（V1+ 骨架 + README）
```

> 注意 `10-` 编号段空缺，`11` / `12` 直接对应 IPA 的迁移（96–101）与维护（118–126）阶段。

---

## IPA 章节结构

每份文档严格遵照 SLCP-JCF2013 编制，含：

- **文档管理信息 §0**：改订履历 / 承認体系 / 参照文档 / 用語集位置 / 适用范围（5 子节标准）
- **§1 目的** / **§2 对象范围** / **§3 用语定义** / **§4 前提条件・制約条件**
- **主体内容**：按各过程成果物标准章节组织
- **追踪矩阵**：需求 ↔ 设计 ↔ 实现 / UC / KPI / 风险
- **自评 + IPA 合规补充**（末尾，含 IPA 自评表与章节顺序映射）

新插入的 IPA 必要小节以「补充」形式追加于文档末尾，**保留原 §N 编号**以维持跨文档交叉引用链。

---

## 核心设计文档（10 份）

| ID | 标题 | 大小 / 章 | IPA 阶段 | 对应 wiki 页 |
|---|---|---|---|---|
| `UAI-REQ-001` | 需求定义书 | 48.4KB / 48 章 | 10–21 | [Concepts](Concepts) |
| `UAI-BD-001` | 基本设计书 | 39.2KB / 19 章 | 22–41 | [Architecture](Architecture) |
| `UAI-DD-001` | 详细设计书 | 52.3KB / 15 章 | 42–52 | [Code-Organization](Code-Organization) |
| `UAI-POC-001` | PoC 最小闭环开发计划书 | 17.7KB / 10 章 | 53 + 131–134 | [Roadmap](Roadmap) |
| `UAI-DEPLOY-001` | 部署方案书 | 14.2KB / 9 章 | 102–117 | [CI-CD](CI-CD) |
| `UAI-MOCK-001` | Mock 测试项目设计书 | 14.1KB / Part A/B/C | 66–75（辅助） | [Testing](Testing) |
| `UAI-UT-001` | 单元测试设计书 | 119.5KB / 16 章 | 59–65 | [Testing](Testing) |
| `UAI-IT-001` | 集成测试设计书 | 81.6KB / 16 章 | 66–75 | [Testing](Testing) |
| `UAI-ST-001` | 系统测试设计书 | 49.5KB / 16 章 | 76–89 | [Testing](Testing) |
| `UAI-TECH-001` | 技术选型书 | 38.6KB / 21 章 | 22 + 53–58 | [Decisions](Decisions) |

### 详细设计子阶段（Phase 42–52）

| 文档 | 编号 | 子阶段 | 大小 |
|---|---|---|---|
| 程序结构设计 | `UAI-PROG-001` | 42 | 12.2KB |
| 类层次设计 | `UAI-CLASS-001` | 44 | 17.5KB |
| 逻辑设计 | `UAI-LOGIC-001` | 45 | 20.2KB |
| API 详细设计 | `UAI-API-001` | 46 | 13.8KB |
| DB 详细设计 | `UAI-DB-001` | 47 | 13.3KB |
| 日志设计 | `UAI-LOG-001` | 51 | 11.1KB |

---

## 综合管理文档

| ID | 标题 | 用途 | 状态 |
|---|---|---|---|
| `UAI-WORKFLOW-001` | 项目工作流总览 | 15 大阶段索引与门禁 | ✅ |
| `UAI-PREIMPL-QA-001` | 实施前 QA 清单 | 开发前 50 项（16 P + 34 D） | ✅ |
| `UAI-ADR-001` | 架构决策记录 | 6 项已锁定 ADR + 模板 | ✅ |
| `UAI-RISK-001` | 风险登记册 | 30 条风险 | ✅ |
| `UAI-DICT-001` | 数据字典 | 8 大类 30 核心类型字段级定义 | ✅ |
| `UAI-ERR-001` | 错误码目录 | 45 条错误码 / 6 大类 | ✅ |
| `UAI-PROG-001` | 程序结构设计 | 13 模块依赖 + 调用图 + 生命周期 | ✅ |
| `UAI-CLASS-001` | 类层次设计 | 类型层次 + Provider trait + 不变量 | ✅ |
| `UAI-LOGIC-001` | 逻辑设计 | 15 个核心算法伪代码 + 复杂度 | ✅ |
| `UAI-API-001` | API 详细设计 | Rust trait 签名 | ✅ |
| `UAI-DB-001` | DB 详细设计 | 内存表示 + 序列化 + 索引 | ✅ |
| `UAI-LOG-001` | 日志设计 | 日志级别 + JSON 格式 + tracing 配置 | ✅ |
| `UAI-CODE-001` | 编码规范 | Rust 规范 9 类 30+ 规则 | ✅ |
| `UAI-CICD-001` | CI/CD 流水线规格 | 触发器 + 阶段 + YAML | ✅ |
| `UAI-QA-001` | 品质管理计划 | 阶段门禁 + 缺陷管理 + 评审流程 | ✅ |
| `UAI-CHANGELOG-001` | 变更日志 | Keep a Changelog + SemVer | ✅ |
| `UAI-INV-001` | 文档总目录 | 成果物索引（本页来源） | ✅ |
| `UAI-STATUS-001` | 状态报告模板 | 周报/月报/阶段/事件报告 | ✅ 模板 |
| `UAI-MEETING-001` | 会议纪要模板 | 评审/决策/进度/月度/临时 | ✅ 模板 |
| `UAI-RETRO-001` | 复盘报告模板 | 迭代/阶段/项目/事件 | ✅ 模板 |
| `UAI-CHANGE-001` | 变更与课题管理 | GitHub Issues 集成 | ✅ 模板 |
| `UAI-CHARTER-001` | 项目章程 | V1+ 立项 | ⏳ V1+ |
| `UAI-UAT-001` | UAT 计划 | V1+ 用户验收 | ⏳ V1+ |
| `UAI-CLOSURE-001` | 项目终结报告 | V1+ 终结 | ⏳ V1+ |
| `UAI-OPS-001` | 运用操作手册 | V1+ 运维 | ⏳ V1+ |
| `UAI-MIG-001` | 迁移计划 | V1+ 移行 | ⏳ V1+ |
| `UAI-MNT-001` | 维护计划 | V1+ 保守 | ⏳ V1+ |

> ⚠️ `UAI-INV-001` 自身存在计数矛盾（表内行数、小计、标题均不一致），详见 [Known-Inconsistencies](Known-Inconsistencies)。

---

## 引用关系

```
UAI-REQ-001  ←── UAI-BD-001  ←── UAI-DD-001  ←── UAI-POC-001  ←── UAI-PREIMPL-QA-001
                                │
                        ┌───────┴────────┐
                   UAI-DICT-001      UAI-ERR-001
                        
UAI-TECH-001 ←── UAI-ADR-001
UAI-CODE-001 ←── UAI-CICD-001
UAI-UT/IT/ST-001 ←── UAI-POC-001
UAI-MNT-001 ←── UAI-OPS-001 ←── UAI-DEPLOY-001
UAI-WORKFLOW-001 / UAI-CHANGELOG-001 / UAI-INV-001 ←── 全部
```

---

## 推荐阅读顺序

| 顺序 | 读什么 | 得到什么 |
|---|---|---|
| 1 | 《需求定义书》 | 系统要解决什么问题、边界、验收标准 |
| 2 | 《基本设计书》 | 系统如何在模块层面组织 |
| 3 | 《技术选型书》 | 语言、运行时、关键库、Provider、工具链、CI/CD 的选型与 ADR 依据 |
| 4 | 《详细设计书》 + 6 份子阶段文档 | 每个模块的内部构造、数据结构、处理细节、DCC 集成层方向 |
| 5 | 《PoC 计划》→《部署方案》→《Mock 测试项目》 | 如何以最小成本验证上述设计 |
| 6 | 《单元测试》→《集成测试》→《系统测试》 | V1+ 全范围的测试用例集 |

按 wiki 页面读则是：[Home](Home) → [Concepts](Concepts) → [Architecture](Architecture) → [Code-Organization](Code-Organization) → [Development-Workflow](Development-Workflow)

---

## Wiki 与文档的分工

| | Wiki（`wiki/`） | 设计文档（`docs/`） |
|---|---|---|
| 定位 | 导航 + 速查 | 单一来源 + 完整规格 |
| 内容 | 摘要、索引、状态实况、踩坑提示 | 全量内容，含 §N 编号与追踪矩阵 |
| 冲突时 | 以 `docs/` 为准 | 权威 |
| 更新频率 | 跟随项目里程碑 | 随改订履历 |

Wiki 里凡是引用设计文档的地方都标了章节号（如 `UAI-BD-001 §4.2`），可以直接跳过去核对。
