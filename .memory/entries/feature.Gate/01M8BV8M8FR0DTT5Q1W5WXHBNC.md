---
id: 01M8BV8M8FR0DTT5Q1W5WXHBNC
module: feature.Gate
entity: GateDecisionEvents
kind: feature
status: active
supersedes: []
anchors:
- src/pmem/hooks/guard.py#_guard_module
- src/pmem/hooks/guard.py#_gate_pass
- tests/hooks/test_gate.py#test_deny_event_carries_tool_use_id
revision: git:8b07714
author: 1002378395@qq.com
note_date: '2026-11-26'
summary: 闸门判定留事件：gate 带 tool；模块没查过却放行记 gate_pass 和原因
verify: uv run pytest tests/hooks/test_gate.py -q -k "deny_event_carries or pass_event
  or no_pass_event"
aliases:
- 判定事件
- gate_pass
- tool_use_id
- 拦截放行日志
source:
  kind: code
---
需求来源：查 report“改前被提醒先查”口径时发现，afterFileEdit 载荷没有 tool_use_id（夹具里只有 preToolUse/postToolUse 带），edit 事件对不上是哪次拦截，并发写入时只能靠时间猜（见 GateConversion）。
必须保持的行为：
1) 拦截（deny）事件 gate 多一个 tool 字段，值是 preToolUse 载荷的 tool_use_id；载荷没有就不写该字段。
2) 模块还没被登记为“查过”却放行时，记 gate_pass：module、file、reason、tool。
   reason 只有 skip（用户说跳过记忆）、no_memory（模块和上级都没有记忆）、warned（warn 模式第二次放行）。
3) 模块已查过、gate.mode=off、没有会话状态时不记 gate_pass。没查过却放行的每次写入都会记一条（约 150 字节），事件日志超过 20MB 会轮转。
4) 只加日志，不改放行/拦截的判定结果；log_event 写失败不影响闸门。
适用：Cursor/Claude/Codex 的 preToolUse 写入判定，Shell 写文件也走同一处。
入口：src/pmem/hooks/guard.py 的 _guard_module、_gate_pass、_tool_use_id。
未做：report/health 还没读 gate_pass，也没按 tool 配对，要先积累新日志；edit 事件仍没有 id。
