# AGENTS.md — `skills/` 目录专项治理规范

本文件补充根级 [AGENTS.md](../AGENTS.md)，专门约束 `skills/` 目录下的所有 Agent Skills 入库、更新与质量校验行为。

## 1. 标准技能目录结构

每个已收录技能必须遵循以下标准结构：

```text
skills/<category>/<slug>/
├── SKILL.md            # 必填：技能主说明文件（必须含合法 YAML frontmatter: name, description）
├── SOURCE.json         # 必填：来源与版本溯源清单
├── references/         # 可选：参考文档、模板与代码片段
├── scripts/            # 可选：可执行辅助脚本
└── assets/             # 可选：静态素材资源
```

## 2. 解压与扁平化规则

部分技能商店（如 RedSkill）分发的压缩包可能带有一层中文或项目名外壳目录（例如 `视觉生成器SKILL/SKILL.md`）：

- 入库时必须将其**扁平化**，确保 `SKILL.md` 直接位于 `skills/<category>/<slug>/SKILL.md`，以兼容主流 Agent 的深度 1 自动发现机制。
- 原始包内路径须记录在 `SOURCE.json` 的 `archive_entry` 字段中，保留完整可追溯性。
- 清理本地安装器生成的临时标记文件（如 `.redskill-installed`、`.DS_Store`、`__pycache__`、`.pytest_cache`），不得提交进 Git。

## 3. `SOURCE.json` 最小字段规范

```json
{
  "identifier": "<upstream-slug>",
  "name": "<frontmatter-name>",
  "category": "<category-dir>",
  "version": "<semver>",
  "source": "<redskill | github | custom>",
  "sha256": "<64-hex-or-empty>",
  "archive_entry": "<original path inside package if flattened>",
  "extracted_at": "YYYY-MM-DD",
  "tags": ["tag-1", "tag-2"],
  "notes": "缺失文件、已知限制或兼容性说明"
}
```

## 4. 入库前自检清单

- [ ] `SKILL.md` 存在且位于 `skills/<category>/<slug>/SKILL.md`
- [ ] YAML frontmatter 包含非空的 `name` 和 `description`
- [ ] 已检查无硬编码密钥、内部账号、本机绝对路径或隐私信息
- [ ] `SOURCE.json` 字段完整且格式为合法 UTF-8 JSON
- [ ] 已同步更新 `skills/<category>/README.md`、根 `catalog.json` 与根 `README.md`
