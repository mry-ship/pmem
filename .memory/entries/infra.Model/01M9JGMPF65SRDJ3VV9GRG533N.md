---
id: 01M9JGMPF65SRDJ3VV9GRG533N
module: infra.Model
entity: ReviewDefaults
kind: correction
status: active
supersedes:
- 01M5CFJFP3T9HDEAH4SZGX78B9
anchors:
- src/pmem/core/config.py
- src/pmem/generate/templates.py
revision: git:b8b46de
author: 1002378395@qq.com
note_date: '2026-12-11'
summary: question_review 缺省改为关闭；read_digest 仍默认开
verify: DEFAULTS 与 templates 为 false；uv run pytest tests/core/test_config.py -q
applies: 未在 config.yaml 显式写 question_review 的项目；新项目模板
aliases:
- question_review默认
source:
  conversation: 78d48917-e938-4713-968d-e8296a4071bf
---
更正：gate.question_review 产品缺省改为 false（DEFAULTS 与 init 模板）。
原因：Cursor 只能用 stop followup 强行追一轮补查，界面上像用户消息弹出，打断阅读；用户要求默认关掉。
仍成立：gate.read_digest 默认仍开；gate.mode 为 off 时两者都不触发；读码摘要仍依赖完整 postToolUse matcher。
已接入项目：config 未写 question_review 的升级后不再追问；已写成 true 的仍追问。
推翻「question_review 默认开」中关于 question_review 的一半（01M5CFJFP3T9HDEAH4SZGX78B9）。
