---
id: 01M8BE80AP1NH9YHNP5V2GC3VA
module: feature.Wiki
entity: Generate
kind: correction
status: active
supersedes:
- 01M5CW5JCMEGQ7T32XHKNK01BH
anchors:
- src/pmem/core/config.py
- tests/test_wiki.py
revision: git:8b07714
author: 1002378395@qq.com
note_date: '2026-11-26'
summary: wiki.auto 默认关闭，写记忆不再顺带生成 Wiki；手动 pmem wiki
verify: PYTHONPATH=src pytest tests/test_wiki.py -k "wiki_auto or regenerates_wiki"
source:
  kind: test
---
推翻旧结论“wiki.auto 默认开着”。
现在 config.py 的 DEFAULTS 和 init 生成的 config.yaml 模板里 wiki.auto 都是 false。
写入记忆不再触发 Markdown/HTML 生成，也不触发 Wiki 目录的路径越界校验；
要整理全局时手动运行 pmem wiki。
想恢复自动生成，把 .memory/config.yaml 里的 wiki.auto 改成 true。
需求来源：用户反馈日常写记忆被附带生成拖慢。
测试：test_record_regenerates_wiki 显式写 auto: true；
test_wiki_auto_defaults_to_off 覆盖默认关。
