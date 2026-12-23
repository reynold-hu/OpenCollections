# OpenCollections

结构化、可溯源、面向 Agent 协作治理的开源 Skills 与 AI 资产集合。

> 仓库分类治理规范与入库流程见 [AGENTS.md](./AGENTS.md) 及 [skills/AGENTS.md](./skills/AGENTS.md)；机器可读索引见 [catalog.json](./catalog.json)。

## 分类导航

| 分类目录 | 领域说明 | 已收录数 | 入口 |
| --- | --- | ---: | --- |
| `creative-design` | 创意生成、视觉工具、UI/动效与交互设计 | 2 | [查看目录](./skills/creative-design/README.md) |
| `engineering` | 软件工程、代码开发、逆向调试、测试与运维 | 0 | [查看目录](./skills/engineering/README.md) |
| `research-analysis` | 信息检索、文献/竞品调研与数据分析 | 1 | [查看目录](./skills/research-analysis/README.md) |
| `productivity-ops` | 办公效率、知识管理与自动化工作流 | 0 | [查看目录](./skills/productivity-ops/README.md) |
| `career-growth` | 求职面试、简历辅导与个人成长 | 0 | [查看目录](./skills/career-growth/README.md) |
| `meta-governance` | 技能商店、路由调度与 Agent/仓库治理 | 0 | [查看目录](./skills/meta-governance/README.md) |

## 已收录技能清单

| Skill | Identifier | Category | Version | Source | Description |
| --- | --- | --- | --- | --- | --- |
| [design-director](./skills/creative-design/design-director/SKILL.md) | `design-director` | `creative-design` | `1.0.0` | RedSkill | Applies professional design thinking to every visual output (presentations, dashboards, HTML pages, reports, PDFs, UI mockups) via a 5-step silent elevation process. |
| [generative-tool](./skills/creative-design/generative-tool-bycoraldesign/SKILL.md) | `generative-tool-bycoraldesign` | `creative-design` | `0.1.1` | RedSkill | Build single-file HTML generative art tools (pattern generators, dot matrix, arc patterns, orb rings, particle systems) with a consistent instrument-panel UI. |
| [mckinsey-deck](./skills/research-analysis/mckinsey-research-deck/SKILL.md) | `mckinsey-research-deck` | `research-analysis` | `1.0.0` | RedSkill | Turn market research or content into a 1280×720 McKinsey-style HTML presentation and print-clean PDF via `deck_engine.py` and consulting methodology. |

## 仓库目录结构

```text
OpenCollections/
├── AGENTS.md
├── README.md
├── catalog.json
└── skills/
    ├── AGENTS.md
    ├── creative-design/
    │   ├── README.md
    │   ├── design-director/
    │   │   ├── SKILL.md
    │   │   ├── SOURCE.json
    │   │   └── references/
    │   └── generative-tool-bycoraldesign/
    │       ├── SKILL.md
    │       └── SOURCE.json
    ├── engineering/
    │   └── README.md
    ├── research-analysis/
    │   ├── README.md
    │   └── mckinsey-research-deck/
    │       ├── SKILL.md
    │       ├── README.md
    │       ├── SOURCE.json
    │       ├── assets/
    │       │   └── deck_engine.py
    │       └── references/
    ├── productivity-ops/
    │   └── README.md
    ├── career-growth/
    │   └── README.md
    └── meta-governance/
        └── README.md
```
