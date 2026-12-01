---
id: 01M8BEASR4JAFAEB31D4S2A1ET
module: feature.Retrieval
entity: ResultTrim
kind: feature
status: active
supersedes: []
anchors:
- src/pmem/index/store.py#_check_rows
- src/pmem/index/store.py#_provenance
- src/pmem/service/search.py#READING_HINT
revision: git:8b07714
author: 1002378395@qq.com
note_date: '2026-11-26'
summary: 检索返回精简：不输出空 source_kind 和 unverified，check 限 3 条且规则类问题排前，提示合并为 reading_hint
verify: PYTHONPATH=src pytest tests/index/test_index.py -k "check_rows or source_kind"
source:
  kind: test
---
需求来源：检索一次返回的字段太多，来源、核对和提示每条都重复，占上下文。

必须保持：
- 检索行里 source_kind 没填就不输出，不再给 null；也不再输出 unverified。没有 verified 就表示还没核对。
- 契约校验：source_kind 有值时必须是字符串，不要求必有。SearchResult 没有 source_hint。
- check 每条记忆最多列 3 条，超出折成最后一句“另有 N 处”。折叠前先把以“规则”开头的问题排到最前：enforced_mark 靠它判断「规则需核实」，被折掉会把已失效的规则误标成「已由规则拦截」。
- 来源和核对的说明并进 reading_hint，一次检索只给一条提示；原来的 source_hint 删除。
- 这些都只影响展示，不改排序。

入口：src/pmem/index/store.py 的 _check_rows、_provenance；
src/pmem/service/search.py 的 READING_HINT；
tests/index/test_index.py::test_check_rows_folds_extra_problems_but_keeps_rule_problem_visible。
