# debugger_api.md — 远程调试与运行时诊断（v0.22 → v1.0）

经网关自有**有状态 ADT 通道**做远程调试，不需要 Eclipse。移植自 [oisee/vibing-steampunk](https://github.com/oisee/vibing-steampunk)（MIT），契约笔记见仓库 `docs/DEBUGGER-CONTRACT.zh-CN.md`。
能力开关：`GET /api/version` → `capabilities.debug`；未启用时 `503`。作用域形式 `/api/s/{system}/debug/**`（关会话仍校验 sid 归属）。
v1 在断点/步进之上加了三件运行时诊断：**观察点**（§观察点）、**动态日志点**（§日志点）、**SAT 跟踪**（§SAT 跟踪）——后两件过能力门（`/api/caps` 的 `logpoints` / `traces`），缺集合 `503 ADT_CAPABILITY_MISSING`（A4H 上 dlp 集合大概率缺席，7.52 无 traces 都是预期降级）。

## 端点一览

| 目标 | 端点 |
|------|------|
| 设断点（无需会话；整集合替换语义） | `POST /api/debug/breakpoints` |
| 列断点 | `GET /api/debug/breakpoints` |
| 删一个 / 清全部 | `DELETE /api/debug/breakpoints/{id}` · `DELETE /api/debug/breakpoints?all=true` |
| 建会话（listen 服务端阻塞；agent 轮询） | `POST /api/debug/sessions` |
| 轮询状态 | `GET /api/debug/sessions/{sid}` |
| 调用栈 | `GET /api/debug/sessions/{sid}/stack` |
| 变量（自动下探 `@ROOT`→`@LOCALS`；`?parent=ID` 展开结构/内表；`?frame=N` 切栈帧） | `GET /api/debug/sessions/{sid}/variables` |
| **写变量**（只读系统 403） | `PUT /api/debug/sessions/{sid}/variables/{name}` |
| 步进 / 放行（`step_into`/`step_over`/`step_out`/`resume`） | `POST /api/debug/sessions/{sid}/control` |
| **观察点**（v1；会话级，须 `stopped` 态） | `POST /api/debug/sessions/{sid}/watchpoints` · `PUT`/`DELETE …/watchpoints/{id}` |
| 关会话（detach + 摘 listener + 清断点） | `DELETE /api/debug/sessions/{sid}` |
| **动态日志点**（v1；非会话级，落 SAP 服务端） | `POST`/`GET /api/debug/logpoints` · `GET …/logpoints/{id}/logs` · `DELETE …/logpoints/{id}` |
| **SAT 跟踪**（v1；配置即启动） | `GET /api/traces` · `POST /api/traces/parameters` · `GET`/`POST /api/traces/requests` · `DELETE …/requests/{id}` · `GET /api/traces/{id}/hitlist\|dbaccesses\|statements` · `DELETE /api/traces/{id}` |

## 完整流程（断点调试）

```bash
# 1) 设断点：targets[].kind = prog / class / fm(+group) / uri；name 自动小写化（URI 映射大小写敏感）
curl -X POST http://127.0.0.1:3000/api/debug/breakpoints -H "Content-Type: application/json" \
  -d '{"targets":[{"kind":"class","name":"ZCL_MINE","line":42}]}'
#    SAP 标准码断点需 body 里带 "system_debug": true（否则被接受但永不触发）
#    无语句的行进 rejected[] 并带 SAP 原因

# 2) 建会话：listen_secs 同时是 debuggee 的等待窗
curl -X POST http://127.0.0.1:3000/api/debug/sessions -H "Content-Type: application/json" \
  -d '{"listen_secs":60}'
# → 202 {"sid":"dbg-…","state":"listening"}

# 3) 等 ~1s 再触发同用户代码（listener 服务端登记需要一拍；登记前撞断点的 debuggee 会被跳过）
curl -X POST http://127.0.0.1:3000/api/abap/run -H "Content-Type: application/json" \
  -d '{"source":"out->write( |hit| )."}'      # 每次强制新会话——最理想

# 4) 轮询 → 栈 / 变量 → 改变量 → 步进 → 关会话
curl http://127.0.0.1:3000/api/debug/sessions/{sid}                 # {"state":"stopped","position":{…}}
curl http://127.0.0.1:3000/api/debug/sessions/{sid}/stack
curl 'http://127.0.0.1:3000/api/debug/sessions/{sid}/variables?frame=1&parent=…'
curl -X PUT http://127.0.0.1:3000/api/debug/sessions/{sid}/variables/LV_X \
  -H "Content-Type: application/json" -d '{"value":"99"}'
curl -X POST http://127.0.0.1:3000/api/debug/sessions/{sid}/control \
  -H "Content-Type: application/json" -d '{"action":"step_over"}'
curl -X DELETE http://127.0.0.1:3000/api/debug/sessions/{sid}
```

## 观察点（v1.0.0）

会话级 watchpoint：停在断点后对某变量附加，**值变化 / 条件命中即暂停**——省掉「改一行、跑一遍、再看变量」的循环。只在会话 **`stopped`** 态可操作（先撞断点再设）。

```bash
# 停住后附加观察点（当前帧上下文的变量名）
curl -X POST http://127.0.0.1:3000/api/debug/sessions/{sid}/watchpoints -H "Content-Type: application/json" \
  -d '{"variable":"LV_TOTAL","condition":"LV_TOTAL > 1000","active":true}'
# → {"sid":"…","watchpoint":{"id":"…","variable":"LV_TOTAL","condition":"LV_TOTAL > 1000","active":true},"note":"…"}

# 改条件 / 临时停用——⚠️ 参数走查询串，无 body；条件变更 SAP 返回新 id
curl -X PUT 'http://127.0.0.1:3000/api/debug/sessions/{sid}/watchpoints/{id}?condition=LV_TOTAL%20>%205000&active=true'
# → {"sid":"…","old_id":"…","watchpoint":{"id":"<新>"},"new_id":"<新或 null>","note":"后续 PUT/DELETE 用 new_id"}

curl -X DELETE http://127.0.0.1:3000/api/debug/sessions/{sid}/watchpoints/{id}   # 未知 id 也答成功
```

- 暂停后照旧 `GET …/variables` 看值，`control` 放行；关会话一并清掉本会话的观察点。
- `variable` 空 → `400 DEBUG_WATCHPOINT_INVALID`；ADT 侧拒绝 → `ADT_DEBUG_FAILED`（message 带 ADT 状态与子类型）。
- read_only 与断点同规：**放行**（观察类）——但仅限 REST；MCP 的 `watchpoint_manage` set/change/delete 在只读系统被 `ensure_not_read_only` 拦（两通道不一致，v1.0.0 现状），只读系统上要走 REST。

## 日志点（v1.0.0，能力门 `logpoints`）

**非会话级**：日志点落在 SAP 服务器上，按 activation（用户清单 / 过期时间，默认 24h）在程序执行到该行时记录，之后拉日志——「不改源码加 WRITE」。

```bash
# 创建：位置（include 的 {uri,line} 或主程序名）× 活动（kind）
curl -X POST http://127.0.0.1:3000/api/debug/logpoints -H "Content-Type: application/json" \
  -d '{"location":{"include_position":{"uri":"/sap/bc/adt/programs/programs/zreport/source/main","line":42}},
       "activity":{"kind":"F","variable":"LV_X","condition":"LV_X < 0"},
       "users":["DEVELOPER"],"expires_hours":2}'
# → {"id":"…","activity":{…},"users":[…],"expires_at":"…","location":"…","note":"⚠️ dlp 契约细节为上游研究形态…"}

curl 'http://127.0.0.1:3000/api/debug/logpoints?user=DEVELOPER'       # 列表
curl http://127.0.0.1:3000/api/debug/logpoints/{id}/logs              # → {id, count, keys[]}
curl -X DELETE http://127.0.0.1:3000/api/debug/logpoints/{id}         # 用完即删
```

- `activity.kind`：`F` 简单变量（需 `variable`）/ `T` 调用栈（`sub_key` 缺省 `STACK_HASH( )`）/ `S` SQL 跟踪 / `B` 表缓冲跟踪 / `C` 用户定义。其他值 → `400 LOGPOINT_KIND_INVALID`；`F` 缺变量 → `400 LOGPOINT_VARIABLE_REQUIRED`；位置两种都没给 → `400 LOGPOINT_LOCATION_INVALID`。
- `users` 缺省 = 当前登录用户；`expires_hours` 缺省 24。
- ⚠️ **契约状态**：XML 细节（subKey / logfields 链接形态）来自上游源码研究，A4H 上 `dlp` 集合大概率缺席——`GET /api/caps` 看 `logpoints:false` 就直接跳过，别试。首次真机核对请用高版本系统；日志明细经 `keys` 逐条取。
- read_only：**全部阻断**（创建 / 删除都改服务端运行时状态）；`GET` 列表 / 日志可用。

## SAT 跟踪（v1.0.0，能力门 `traces`）

ABAP 运行时跟踪（SAT）：**测量配置即启动**——创建 trace request 后，被测用户执行匹配的代码即产生 trace 文件，随后三视角分析。没有显式 start / stop。

```bash
# ① 细节参数 → 拿 parameters_id
curl -X POST http://127.0.0.1:3000/api/traces/parameters -H "Content-Type: application/json" \
  -d '{"all_procedural_units":true,"sql_trace":true,"all_db_events":true,"aggregate":true,
       "with_rfc_tracing":true,"max_size_for_trace_file":30720,"max_time_for_tracing":1800}'
# → {"parameters_id":"…","params":{…},"hint":"parameters_id 传给 POST /api/traces/requests"}

# ② 武装测量（创建即启动）
curl -X POST http://127.0.0.1:3000/api/traces/requests -H "Content-Type: application/json" \
  -d '{"trace_user":"DEVELOPER","process_type":"DIALOG","object_type":"REPORT",
       "parameters_id":"…","maximal_executions":5,"expires":"2026-12-27T23:59:59Z"}'
# → {"armed":true,"trace_user":"DEVELOPER","process_type":"DIALOG","object_type":"REPORT",…,"note":"测量已武装：…"}

# ③ 被测用户跑一遍代码（/api/abap/run 或真实业务操作）→ 看 trace 列表
curl 'http://127.0.0.1:3000/api/traces?user=DEVELOPER'
# → {"count":N,"traces":[{"id":"…","title":"…","updated":"…","state":{"value":"A","text":"Active"},…}],
#    "state_legend":{"A":"Active","R":"ReadOnly","E":"Error","S":"SizeLim","T":"TimeLim","C":"CloseError"},
#    "note":"取 traceId 调 /api/traces/{id}/hitlist|dbaccesses|statements"}

# ④ 三视角分析（id 可带 /sap/bc/adt 前缀或不带，网关归一化；含空格用 %20）
curl 'http://127.0.0.1:3000/api/traces/{id}/hitlist'                      # 调用热点：index/hitCount/recursionDepth/grossTime(time,percentage)
curl 'http://127.0.0.1:3000/api/traces/{id}/dbaccesses'                    # 表访问：空 tables 元素已归 []
curl 'http://127.0.0.1:3000/api/traces/{id}/statements?id=12&with_details=true'   # 聚合调用树钻取；@_count 科学计数已展开

# ⑤ 收尾：删测量配置 + 删 trace 文件
curl -X DELETE http://127.0.0.1:3000/api/traces/requests/{id}
curl -X DELETE 'http://127.0.0.1:3000/api/traces/{id}'
```

- 参数缺省（不传即取）：allProceduralUnits / sqlTrace / allDbEvents / aggregate / withRfcTracing 全 true，`maxSizeForTraceFile` 30720 KB，`maxTimeForTracing` 1800 s——放开销很大的东西前先想清楚。
- **processType → objectType 兼容矩阵**：HTTP→URL；DIALOG→TRANSACTION,REPORT；BATCH→REPORT；RFC→FUNCTION_MODULE；ANY→全部。违规 → `400 TRACE_TYPE_MATRIX_MISMATCH`；未知类型 → `TRACE_PROCESS_TYPE_INVALID` / `TRACE_OBJECT_TYPE_INVALID`。
- `trace_user` 拒绝占位用户 `SSO|SSO2|OAUTH|BROWSER`（那是网关通道名）→ `400 TRACE_USER_PLACEHOLDER`。`parameters_id` 必填（`TRACE_PARAMETERS_ID_REQUIRED`）；ADT 没回 Location → `502 TRACE_PARAMETERS_NOT_SET`。
- `maximalExecutions` 用尽或 `expires` 到期自动失效——但**显式 DELETE 是礼貌**，别在共享系统上留测量配置。
- read_only：读类（列表 / hitlist / dbaccesses / statements）放行；配置与删除阻断 `403 READ_ONLY`。

## 关键行为（A4H/816 实测）

- **调试器与 debuggee 分属两会话**。状态轮询纯读内存，零 SAP 往返——可以高频轮询。
- **`DELETE /api/debug/sessions/{sid}` 会结束该网关用户的全部外部调试并清掉其全部外部断点**——SAP 语义，不是可选项；它同时是清场手段（残留监听/断点用 `?all=true` 或关会话清掉）。
- **外部断点没有监听会话时直接跳过**，不会挂死触发方；停住的 debuggee 等约 `listen_secs` 后自行放行。
- **每系统至多一个会话**（调试独占工作进程）；第二个 `POST` → `409 DEBUG_SESSION_EXISTS`；闲置 30 分钟自动拆除。
- **`resume` 以 `ended:true`（debuggeeEnded）收尾**——正常终局，不是错误。
- **read_only 分级**：观察类（listen / 栈 / 变量读 / 步进 / 观察点）在只读系统可用；仅**变量写** `403 READ_ONLY`；日志点写与 SAT 配置/删除也拦。
- **优雅停机会善后**：SIGTERM/排空时退出前 ~20s teardown 全部会话（detach + 摘 listener + 清断点）——否则残留 listener 会静默吞掉该用户下一个 debuggee。
- MCP 镜像：`debug_manage` + `debug_inspect`（断点/会话/栈/变量）+ `watchpoint_manage`（set/change/delete）+ `logpoint_manage`（create/list/logs/delete）+ `trace_manage`（list/requests/params/config/hitlist/dbaccesses/statements/delete；**config 即启动**）。
