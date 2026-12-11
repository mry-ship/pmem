---
id: 01M9JGMN9YWD4QS9HNQ5H5E2SZ
module: feature.Onboarding
entity: PromptDedupe
kind: exclusion
status: active
supersedes: []
anchors:
- src/pmem/generate/integrations.py#_agents_md_blocks
revision: git:b8b46de
author: 1002378395@qq.com
note_date: '2026-12-11'
summary: Cursor 已有 rules 时勿在 AGENTS 再贴 pmem 全文
verify: 新开 Cursor 对话系统提示里 pmem 协议只出现一次；AGENTS 无【pmem检索】全文
applies: 已接 Cursor rules 的项目；嫌提示词被 pmem 挤占时
aliases:
- 双份协议
- AGENTS重复
- 提示词重复
---
排除：在已用 Cursor（.cursor/rules/pmem.mdc + pmem-quality.mdc alwaysApply）的项目里，再把同一套 RULE_BLOCK / QUALITY 贴进 AGENTS.md。
原因：Cursor 会同时加载 rules 与 AGENTS.md，每轮常驻提示词吃两份，挤占任务说明。
正确：Cursor 只留 rules；有 Cursor rules 时 init 写 Codex 的 AGENTS 只留指针（见同议题功能记录）。pmem-art skills 段与 pmem 协议无关，保留。
证据：2026-12-11 多仓对照与 Cursor 系统提示双份正文。
