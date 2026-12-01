---
id: 01M8BS75XN53TVB6T1ZKF8STDH
module: feature.Metrics
entity: GateConversion
kind: conclusion
status: active
supersedes: []
anchors:
- src/pmem/metrics/report.py#build_report
- src/pmem/hooks/guard.py#_guard_module
- src/pmem/hooks/gate.py#_mark_edited
revision: git:8b07714
author: 1002378395@qq.com
note_date: '2026-11-26'
summary: report 的“被提醒先查”按拦截事件计数，别拿拦截到编辑的间隔判绕过
verify: 用 read_events 读 events.jsonl，按编辑事件统计改前同对话同模块是否有 search/mcp_search/search_call；同时看
  gate 与 edit 的时间差。
applies: 解读 pmem report 的“被提醒先查→随后真的查”或怀疑闸门被绕过时
source:
  kind: code
---
现象：pmem report 近 30 天（主仓库，Cursor 宿主日志）“改代码前被提醒先查 218 次，随后真的查了 102 次（47%）”。
口径：report.py 的 build_report 对每条 gate 事件，看同对话、拦截之后有没有对同一模块的检索，分母是拦截事件数。
核实结果：
1) 218 次拦截里，5 秒内同对话同模块的连续拦截合并后是 139 次，转化 58 次（42%）；
   按（对话,模块）去重是 59 对、33 对转化（约 56%）。
   口径不同差 14 个百分点，47% 不是单纯被重复拦截拉低。
   整个对话从未检索的只有 28 次拦截。
2) 先前“拦截后 145 次没查就落地编辑”是错误算法：它按拦截事件逐条找同文件后续编辑，只看拦截之后有没有检索，忽略拦截之前已查过（30 次），并把同一次修改的重复拦截重复计数。
3) 改按编辑事件算：有模块的编辑 562 次，515 次（92%）改前该对话已检索过该模块；没检索的 47 次里，34 次与同一文件的拦截相隔 0.03 到 1.5 秒，12 次是该模块别处被拦过、这次没拦，1 次该模块从未被拦。
4) 间隔比一次 hook 进程启动（约 0.3 秒）还短的样本说明拦截与编辑是不同的工具调用并发产生，而事件日志没有 tool_call id，无法对上哪次拦截对应哪次编辑。这 34 次的根因未查清，不能说成闸门被绕过。
影响：用“拦截→编辑间隔”判绕过会高估；要判断需要事件里带 tool_call id，或直接读状态文件里的 searched 集合。
证据来源：主仓库事件日志（%LOCALAPPDATA%\pmem\&lt;项目&gt;-&lt;hash&gt;\events.jsonl）的 30 天数据，Cursor 宿主，不能直接推到 Claude Code。
