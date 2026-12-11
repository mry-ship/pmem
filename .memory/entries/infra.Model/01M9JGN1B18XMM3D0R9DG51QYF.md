---
id: 01M9JGN1B18XMM3D0R9DG51QYF
module: infra.Model
entity: ReviewDefaults
kind: feature
status: active
supersedes: []
anchors:
- src/pmem/core/config.py
- src/pmem/generate/templates.py
revision: git:b8b46de
author: 1002378395@qq.com
note_date: '2026-12-11'
summary: question_review 缺省 false；read_digest 仍默认 true
verify: uv run python -c "from pmem.core.config import DEFAULTS; assert DEFAULTS['gate']['question_review']
  is False"
applies: 未显式写 question_review 的项目；新项目模板
source:
  conversation: 78d48917-e938-4713-968d-e8296a4071bf
  kind: code
---
需求来源：Cursor stop followup 强行追查会打断阅读，用户要求默认关掉 question_review。

必须保持：DEFAULTS 与 init 模板中 gate.question_review 为 false；
gate.read_digest 仍为 true；
gate.mode 为 off 时两者都不触发。
配置文件已显式写 true/false 的项目保持原值（读取时与默认合并）。

入口：src/pmem/core/config.py DEFAULTS；src/pmem/generate/templates.py CONFIG 模板。
