---
id: 01M8BED2TJTEBE2A2NDZFAB2SM
module: feature.Onboarding
entity: MinimalChange
kind: feature
status: active
supersedes: []
anchors:
- src/pmem/generate/templates.py#QUALITY_BODY
- src/pmem/generate/templates.py#MINIMAL_SKILL
- src/pmem/generate/templates.py#REVIEW_SKILL
- tests/test_integrations.py#test_quality_templates_format_and_keep_frozen_triggers
revision: git:8b07714
author: 1002378395@qq.com
note_date: '2026-11-26'
summary: 质量技能只在点名时加载；最小改动等 3 句日常规则放 QUALITY_BODY，不进 RULE_BODY
verify: PYTHONPATH=src pytest tests/test_integrations.py tests/test_cli_flow.py tests/test_feature_records.py
source:
  kind: test
---
需求来源：用户反馈常驻质量规则和读规格让日常对话变重；随后评估“日常几句微规则＋大改才叫技能”的方案，按收紧版落地。必须保持：
- QUALITY_BODY 说 pmem-minimal、pmem-review 只在用户点名（最小方案、按 pmem-minimal、最小审查、按 pmem-review）时加载，不因改动大小、新增文件、跨模块自动触发。
  不再有“跳过质量/跳过最小方案”。
- 日常规则写在 QUALITY_BODY，共 3 句：
    ①只做当前任务所需的最小改动，复用现有写法，改完核对调用方与边界；
    ②只约束本次新写的代码（早返回、少嵌套、不留复制粘贴块），只清理本次新增的冗余，不为不会发生的情况加兜底，不顺手重构既有代码；
    ③改动涉及 3 个及以上文件时交付前自己核对调用方和边界，不打印审查表格，不加载技能。
- RULE_BODY 不出现“最小改动”和 pmem-minimal：工程原则不进记忆规则正文，否则 bench 的 on 组会把工程决策和记忆价值混在一起（见 MinimalChange 排除项）。
  RULE_BODY 长度上限仍 1450 字，实测 1379 字，余量 71 字。
- pmem-minimal 第 3 步查规格：只有 spec.read_before_edit 为 true 或用户明确要求读规格时才做。pmem-review 只在点名时执行，四态（未触及、符合、违反、待核实）保持，不砍。
- 没采纳的：把两个技能正文砍到 10 行以内（技能只在点名时加载，省不了常驻成本，且四态是用户要求的行为）；“≥3 个文件自动触发技能”（改成第③句自查）。
- record_memory 的工具说明删除 when、enforced_by、source_kind、valid_from 四段，参数本身保留。
入口：src/pmem/generate/templates.py（QUALITY_BODY、RULE_BODY、MINIMAL_SKILL、REVIEW_SKILL）；
src/pmem/server/app.py 的 record_memory 说明。
已装到项目里的 CLAUDE.md/AGENTS.md/.cursor/rules 要重新运行 pmem init 才会换成新质量段。
