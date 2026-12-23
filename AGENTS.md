# AGENTS.md — OpenCollections 分类治理规范

本仓库（`OpenCollections`）用于沉淀、归类、版本追踪与复用开源 Agent Skills 及相关 AI 资产。任何在此仓库中新增、迁移、修改或清理内容的 Agent 与协作者，均须遵守以下分类治理规则。

## 1. 仓库顶层结构

```text
OpenCollections/
├── AGENTS.md                 # 仓库级治理总纲（本文件）
├── README.md                 # 仓库概览与全局索引
├── catalog.json              # 机器可读资产总目录（SSOT）
└── skills/                   # Agent Skills 资产库
    ├── AGENTS.md             # Skills 入库、扁平化、溯源与质检规范
    ├── creative-design/      # 创意生成、视觉设计、交互原型、前端美学
    ├── engineering/          # 软件工程、代码开发、逆向调试、测试与运维
    ├── research-analysis/    # 文献检索、行业调研、数据分析与报告生成
    ├── productivity-ops/     # 办公效率、文档协作、自动化流程与信息整理
    ├── career-growth/        # 求职面试、简历辅导、表达沟通与个人成长
    └── meta-governance/      # 技能商店、路由调度、Agent/仓库治理与元工具
```

## 2. 分类治理原则（MECE）

1. **单一主分类（Single Primary Home）**：每个资产仅归入一个最贴合其核心产出的分类目录；跨领域特征通过 `catalog.json` 的 `tags` 字段表达，严禁在多个分类下重复拷贝同一资产。
2. **禁止散落根目录**：所有技能必须位于 `skills/<category>/<slug>/` 下，不得直接平铺在仓库根目录或 `skills/` 一级目录下。
3. **分类收敛优先**：优先复用现有 6 个一级分类。仅当某新领域已积累 **>= 3 个**明确无法归入现有分类的资产时，才允许新增一级分类，且须同步更新本文件、`skills/AGENTS.md`、`README.md` 与 `catalog.json`。
4. **命名规范**：
   - 分类目录与资产 `<slug>` 统一使用小写 `kebab-case`（仅允许 `a-z`、`0-9`、`-`）。
   - 保留上游平台唯一标识符（如 RedSkill 的 `generative-tool-bycoraldesign`）作为目录名，便于后续比对与升级。

## 3. 分类判定速查表

| 分类目录 | 适用范围 | 典型示例 |
| --- | --- | --- |
| `creative-design` | 生成艺术、视觉工具、UI/海报/动效、音视频创意 | 参数化点阵/弧线视觉生成器、PPT/海报设计规范 |
| `engineering` | 编码实现、系统架构、逆向分析、测试排障、CI/CD | 逆向工程分析、重构与自动化测试技能 |
| `research-analysis` | 信息搜集、学术/竞品调研、数据处理与可视化分析 | 文献综述、财报/数据洞察分析 |
| `productivity-ops` | 文档转换、知识库整理、日程/邮件自动化、脚本运维 | 定时任务编排、笔记归档工作流 |
| `career-growth` | 简历优化、模拟面试、职业规划、内容创作与表达 | Mock Interview 教练、JD 差距分析 |
| `meta-governance` | 技能发现/安装、多 Agent 协作、规则与仓库治理 | Skill Store 路由、自定义配置迁移 |

## 4. Agent 变更工作流（Checklist）

每次新增、升级或移动资产时，必须按顺序完成以下动作：

1. **分类归位**：确定唯一 `<category>`，将资产放入 `skills/<category>/<slug>/`。
2. **结构规整**：遵循 `skills/AGENTS.md` 扁平化多余嵌套目录，确保 `SKILL.md` 位于资产目录根层级。
3. **来源溯源**：在资产目录内维护 `SOURCE.json`，记录来源平台、原始标识、版本、校验和与提取日期；**严禁提交任何个人 Token、Cookie、本地绝对路径或敏感凭据**。
4. **三级同步**：
   - 更新对应分类目录下的 `skills/<category>/README.md`；
   - 更新仓库根目录 `catalog.json`；
   - 更新仓库根目录 `README.md` 的总览与统计。
5. **提交规范**：使用语义化提交信息：
   - 新增：`feat(skills): add <slug> under <category> (v<version>)`
   - 升级：`chore(skills): upgrade <slug> to v<version>`
   - 治理重构：`chore(governance): <description>`

## 5. 质量与合规底线

- 仅收录允许公开分发的开源或明确授权资产；如发现版权或敏感信息风险，立即停止入库并提示维护者。
- 若上游包声明了外部参考文件（如 `references/...`）但实际压缩包缺失，须在 `SOURCE.json` 的 `notes` 中如实标注，不得捏造内容补齐。
