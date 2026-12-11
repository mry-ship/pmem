---
id: 01M9JG88BWY18BXP1CYQRGR0J5
module: feature.Onboarding
entity: PromptDedupe
kind: feature
status: active
supersedes: []
anchors:
- src/pmem/generate/integrations.py#_agents_md_blocks
- src/pmem/generate/integrations.py#setup_codex
revision: git:b8b46de
author: 1002378395@qq.com
note_date: '2026-12-11'
summary: Cursor rules 已在时 AGENTS 只写指针防双份
verify: uv run pytest tests/test_integrations.py tests/test_cli_flow.py -q -k 'agents_md
  or codex_alone or wires_claude'
applies: pmem init 接入 Codex 时
aliases:
- 双份协议
- AGENTS重复
- 提示词重复
source:
  conversation: 78d48917-e938-4713-968d-e8296a4071bf
---
需求来源：Cursor 同时加载 .cursor/rules 与 AGENTS.md 导致 pmem 协议双份常驻、提示词质量变差。

必须保持：setup_codex 若发现 .cursor/rules/pmem.mdc，向 AGENTS.md 写入 CURSOR_RULE_POINTER_BLOCK / CURSOR_QUALITY_POINTER_BLOCK（只指向 rules、不重复全文）；
无 Cursor rules 时仍写 RULE_BLOCK / QUALITY_RULE_BLOCK 全文。
setup_cursor / setup_claude 行为不变。

入口：src/pmem/generate/integrations.py#_agents_md_blocks、setup_codex；模板 CURSOR_*_POINTER_*。
