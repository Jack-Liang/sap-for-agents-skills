# quality_api.md — 质量与评审面（v1.0.0）

本文件全部是 v1.0.0 新增端点（P0 能力探测 + P1 质量与评审 + P2 开发效率 + P4 合规），入口统一过**能力门** `require_cap`：目标系统 discovery 缺对应集合 → `503 ADT_CAPABILITY_MISSING`（message 点名缺失集合）。老系统（如 7.52）上这是**预期降级**，不是故障——不要重试，改用基础端点或告知用户。

多系统作用域 `/api/s/{system}/...` 对本文件全部端点生效。

## 0. 能力探测 `GET /api/caps`

```bash
curl http://127.0.0.1:3000/api/caps
# → {"system":"a4h","platform":"onprem","fetched_at":"…",
#    "collections":[…discovery 原始集合…],
#    "capabilities":{"quickfixes":true,"refactorings":true,"deletion_check":true,"atc":true,
#                    "logpoints":false,"traces":true,"apireleases":true,"datapreview":true,
#                    "abapgit":false,"rap_generator":true,"debugger":true,"textelements":true,
#                    "feeds":true,"service_bindings":true},
#    "note":"capabilities 的 false 项 = discovery 未列出对应 ADT 集合；依赖这些集合的端点会以 503 ADT_CAPABILITY_MISSING 拒绝"}
```

- 14 项命名能力：`quickfixes` / `refactorings` / `deletion_check` / `atc` / `logpoints` / `traces` / `apireleases` / `datapreview` / `abapgit` / `rap_generator` / `debugger` / `textelements` / `feeds` / `service_bindings`。
- `platform`：`cloud` | `onprem`（按主机名后缀识别，不发额外请求）。
- 按系统缓存 **10 分钟**；SICF 激活/停用后用 `POST /api/admin/reload` 立即重探。`/api/systems` 卡片同步带 `adt_capabilities` + `platform`，bootstrap 读一次即可。
- **用法**：会话开头看一眼，`false` 的能力直接跳过对应端点，别盲调。

## 1. ATC quickfix（提案 → 应用）

ATC finding 位置的 quickfix **是客户端编排**（没有后端 apply 端点）：取提案 → 回传提案 → 拿编辑集 deltas → 网关本地 splice（自底向上）→ 走写管线（锁 → 写 → 解锁 → 激活）。能力门 `quickfixes`。

```bash
# ① 提案：对对象源码指定位置请求评估（line 1-based、column 0-based——ADT fragment 约定）
curl -X POST http://127.0.0.1:3000/api/quickfixes/proposals -H "Content-Type: application/json" \
  -d '{"type":"class","name":"ZCL_MINE","line":42,"column":4}'
# → {"type":"class","name":"ZCL_MINE","group":null,"position":{"line":42,"column":4},
#    "count":2,"proposals":[{"uri":"/sap/bc/adt/quickfixes/…","name":"…","description":"…","user_content":"…"}],
#    "hint":"取任一 proposal 的 uri/line/column/user_content 回传 POST /api/quickfixes/apply；应用是本地编排（锁→写→激活）"}

# ② 应用：把选中的 proposal 原样回传
curl -X POST http://127.0.0.1:3000/api/quickfixes/apply -H "Content-Type: application/json" \
  -d '{"type":"class","name":"ZCL_MINE","line":42,"column":4,
       "proposal_uri":"/sap/bc/adt/quickfixes/…","user_content":"…","transport":"A4HK900158"}'
# → {"applied":3,"edits_skipped":0,"deltas_total":3,"proposal_uri":"…",
#    "write":{"activated":{"success":true,…},…},"note":"…activated.success=false 时读 write.activated.messages 修复后重试"}
```

| 端点 | 字段 | 说明 |
|---|---|---|
| `proposals` | `type` / `name` ✓ | 对象定位（`prog` / `class` / `intf` / `fugr` / `func`…，与 `/api/objects` 别名表一致） |
| | `group` | func 的函数组（可反解时省略） |
| | `include` | 仅 class：`testclasses` 等（缺省主源码） |
| | `line` ✓ / `column` ✓ | 1-based 行 / 0-based 列 |
| | `source` | 调用方已持有源码时免一次读（服务端仍以此为准） |
| `apply` | 上述 + `proposal_uri` ✓ | 必须含 `/sap/bc/adt/quickfixes/`（否则 `400 QUICKFIX_PROPOSAL_INVALID`） |
| | `user_content` | 提案回显的输入（需要用户填参数的 quickfix） |
| | `activate`（默认 true）/ `transport` | 写管线参数 |

- 错误：`422 QUICKFIX_NO_DELTAS`（该位置没有可应用的 quickfix）、`422 QUICKFIX_NO_LOCAL_EDITS`（提案的编辑全部定位到**其他对象**——跨对象修改需人工处理；部分跨对象的编辑被跳过并计 `edits_skipped`）、`400 QUICKFIX_RANGE_INVALID`。
- **读 `write.activated.success`**——与普通写入一样，HTTP 200 ≠ 激活成功。
- `source` 可省略；`column` 是 0-based，与 `line` 的 1-based 不同——照抄 proposals 响应的 `position` 回传最稳。
- ⚠️ **只读分级两通道不一致（v1.0.0 现状）**：MCP 的 `quickfix_apply` 在只读系统被拦（`ensure_not_read_only`），但 REST `POST /api/quickfixes/apply` **没有**只读检查——路径不在只读守卫覆盖面内，handler 也没补。`SAP_READ_ONLY=1` 的系统上**自己别走这条 REST 路径**（它会真的写源码并激活）；只读系统只做提案，不做应用。

## 2. ATC 豁免（修不了的 finding 留痕）

能力门 `atc`。`marker` = `/api/atc/run` 结果里 finding 的 **`quickfixInfo`** 字段（豁免申请的 markerId）。

```bash
# ① 读提案表单（supported 判定 + 默认 approver / reason / notify / validUntil）
curl 'http://127.0.0.1:3000/api/atc/findings/<quickfixInfo>/exemption'
# → {"supported":true,"approver":"…","reason":"FPOS","notify":"never","valid_until":"…",…}

# ② 提交申请（写：ATC 服务端状态变更；read_only 拦）
curl -X POST 'http://127.0.0.1:3000/api/atc/findings/<quickfixInfo>/exemption' \
  -H "Content-Type: application/json" \
  -d '{"justification":"该 finding 为误报：变量在 IF 分支内已判空","reason":"FPOS"}'
# → {"submitted":true,"marker":"…","approver":"…","reason":"FPOS","notify":"never",
#    "valid_until":"…","message":"…","status":"S",
#    "hint":"申请已提交到审批人队列；审批结果在事务 ATC 的豁免收件箱，已豁免 finding 从 /api/atc/run 默认结果中消失"}
```

| 字段 | 必填 | 说明 |
|---|---|---|
| `justification` | ✓ | 给审批人的理由——空串 `400 EXEMPTION_JUSTIFICATION_REQUIRED`（Clean Core 纪律） |
| `approver` | — | 缺省用提案默认；两者都空 → `503 ATC_EXEMPTION_NOT_CONFIGURED`（需先在事务 ATC 配审批人） |
| `reason` | — | `FPOS`（误报）/ `OTHR`（其他）；缺省提案值，再缺省 `FPOS`；其他值 `400 EXEMPTION_REASON_INVALID` |
| `notify` | — | `never` / `on_rejection` / `always`（缺省提案值，再缺省 `never`） |
| `valid_until` | — | 豁免有效期（缺省透传提案 `validUntil`） |

- `supported:false` 的 finding 不能豁免 → `422 EXEMPTION_NOT_SUPPORTED`。SAP 业务层拒绝 → `422 EXEMPTION_REJECTED`。
- 提交后申请进审批人队列，**不是即时生效**；已豁免 finding 默认从 `atc/run` 消失，`include_exempted:true` 可见。

## 3. 传输评审 diff `GET /api/cts/requests/{n}/diff`

释放前的 go/no-go 评审材料：请求里每个**可 diff 的源码对象**对「该传输之前的版本」做 unified diff。只读。

```bash
curl 'http://127.0.0.1:3000/api/cts/requests/A4HK900158/diff?max_objects=20&context=3'
# → {"transport":"A4HK900158","description":"…","status":"D","released":false,"count":3,
#    "objects":[{"pgmid":"R3TR","type":"CLAS","name":"ZCL_MINE",
#                "target":{"type":"class","name":"ZCL_MINE","include":null,"group":null},
#                "from":{"id":"…","title":"…","updated":"…"},"to":{…},
#                "baseline_fallback":false,"added":12,"removed":3,"patch":"--- …\n+++ …\n@@ …"},
#    …],
#    "skipped":[{"pgmid":"R3TR","type":"MSAG","name":"ZMY_MSG","reason":"…"}]}
```

- 查询参数：`max_objects`（默认 20）、`context`（unified diff 上下文行，默认 3）。
- **基线**：对象版本 feed 里 title/link **含该传输号的最后一个版本**为 `to`，其前一个为 `from`；找不到 → 次新 vs 最新并标 `baseline_fallback:true`。trial 系统版本库无历史时诚实报错 `DIFF_NEEDS_TWO_VERSIONS`。
- LIMU → 主对象映射（`CINC` / `METH` / `REPS` / `FUNC` … → class include / program / FM），同一 include 多个 LIMU part 折叠为一个 diff；消息类 / DDIC / 屏幕等无源码版本通道的进 `skipped[]` 带原因。

## 4. 版本 diff `GET /api/objects/{type}/{name}/diff`

```bash
curl 'http://127.0.0.1:3000/api/objects/class/ZCL_MINE/diff?from=A4HK9001&context=5'
# → {"type":"class","name":"ZCL_MINE","include":null,
#    "from":{"id":"…","title":"…","updated":"…","links":[…]},"to":{…},
#    "added":3,"removed":1,"context":5,"patch":"--- …\n+++ …"}
```

- `from` / `to` 选择器三形态：**版本 id** / **传输号子串**（title/link 含该号）/ **索引**（`0` = 最新，`1` = 次新）。缺省 `to` = 最新、`from` = 次新。
- `include`（class 的 main / definitions / implementations / testclasses / macros）、`group`（func）、`context`（0–20，默认 3）。
- 只读；无能力门（版本 feed 是基础 ADT 资源）。`from` 与 `to` 解析到同一版本 → `DIFF_SAME_VERSION`（次新不存在，如刚建的对象只有一个版本）。

## 5. 删除前检查 `POST /api/objects/delete-check`

Eclipse 删除对话框背后的同一个 ADT 调用——**只读**回答「能不能删、为什么不能」。`DELETE /api/objects/...` 之前的预检。能力门 `deletion_check`；任何令牌角色可用（含 read）。

```bash
curl -X POST http://127.0.0.1:3000/api/objects/delete-check -H "Content-Type: application/json" \
  -d '{"objects":[{"type":"class","name":"ZCL_OLD"},{"type":"func","name":"Z_FM","group":"ZMATH"}]}'
# → {"count":2,"all_deletable":false,
#    "results":[{"type":"class","name":"ZCL_OLD","group":null,"uri":"/sap/bc/adt/oo/classes/zcl_old",
#                "deletable":false,"locking_transport":"A4HK900123",
#                "messages":["…被引用…","…非空包…"]},
#               …],
#    "note":"deletable=false 时看 locking_transport（传输锁）与 messages（引用/非空包等）；…"}
```

- `objects[]` 每项 `{type, name, group?}`，**≤50**。
- `deletable:false` 的原因两类：`locking_transport`（对象登记在别的请求里——把它当 `transport` 传）与 `messages[]`（where-used 引用、非空包等）。

## 6. Clean Core 检查 `POST /api/cloud/check`

API release 状态（对标 abap-adt-mcp apiReleaseState）。双数据源合并：SAP 官方 cloudification 仓库（24h 双层缓存，`SAP_CACHE_DIR` 默认 `./cache`；下载失败回退陈旧缓存；`SAP_CLOUDIFICATION_OFFLINE=1` 强制离线）+ 目标系统后端 `/sap/bc/adt/apireleases`（能力门 `apireleases`）。**本端点是网关唯一的外网依赖**。

```bash
# 按名字（逗号分隔，可带类型前缀 TABL:MARA）
curl -X POST http://127.0.0.1:3000/api/cloud/check -H "Content-Type: application/json" \
  -d '{"names":"BAPI_SALESORDER_CREATEFROMDAT2,TABL:VBAK"}'
# 按源码（启发式标识符扫描——响应显式标注 heuristic_scan:true）
curl -X POST http://127.0.0.1:3000/api/cloud/check -H "Content-Type: application/json" \
  -d '{"source":"CALL FUNCTION '\''BAPI_SALESORDER_CREATEFROMDAT2'\'' …"}'
# 按对象 URL（直接查后端）
curl -X POST http://127.0.0.1:3000/api/cloud/check -H "Content-Type: application/json" \
  -d '{"object_url":"/sap/bc/adt/functions/groups/zfg/sapl_zfg/source/main"}'
```

- 响应：`results[]`（每项 `name` / `state`（released / deprecated / classicAPI / noAPI）/ `labels` / `successors` / `tadir_object` / `api_policy`）+ `state_legend` + `data_source` + `backend` + `available` + `http_status` + `edition` + `repo_entries` + `heuristic_scan`（source 模式才有）+ `note`。
- `api_policy:"prohibited"` **最高优先**——禁止级压过一切其他状态。看到它就别用这个 API。
- 可选 `edition`。只读。

## 7. 重构 `POST /api/refactoring`

三种重构 × 三步。能力门 `refactorings`（7.52 上可能缺席）。

```bash
# rename：先 evaluate（只读提案）→ preview（全量提案含 textReplaceDeltas，零写入）→ execute（后端应用）
curl -X POST http://127.0.0.1:3000/api/refactoring -H "Content-Type: application/json" \
  -d '{"action":"rename","step":"evaluate","obj_type":"class","name":"ZCL_MINE",
       "start":{"line":42,"column":4},"new_name":"lv_total"}'
# change_package
curl -X POST http://127.0.0.1:3000/api/refactoring -H "Content-Type: application/json" \
  -d '{"action":"change_package","step":"preview","uri":"/sap/bc/adt/oo/classes/zcl_mine/source/main",
       "old_package":"ZOLD","new_package":"ZNEW","transport":"A4HK900158"}'
```

| 字段 | 说明 |
|---|---|
| `action` ✓ | `rename` / `extract_method` / `change_package` |
| `step` ✓ | `evaluate`（只读，read_only 放行）/ `preview`（零写入）/ `execute`（**写**，强制 stateful 会话；之后批激活） |
| `uri` 或 `obj_type` + `name`（+ `group` / `include`） | 对象定位二选一 |
| `start` / `end` `{line, column}` | rename：光标点；extract_method：选区 |
| `new_name` | rename 新名 / extract_method 新方法名 |
| `visibility` / `is_static` | extract_method 可选（缺省取 evaluate 提案值） |
| `old_package` / `new_package` / `transport` | change_package；`transport` 亦用于 rename/extract execute |
| `ignore_syntax_errors` | 允许带语法错误继续（默认 false） |

- 非法组合 → `400 REFACTOR_INPUT_INVALID`。**execute 之后对象处于非激活态**，用 `POST /api/objects/activate`（批激活，MCP 侧叫 `batch_activate`）或 `/api/objects/activate/sweep` 收尾。
- 重命名跨对象多源码写——先 `evaluate` 看影响面再 `execute`，别跳步。

## 8. 代码补全 `POST /api/abap/complete`

```bash
curl -X POST http://127.0.0.1:3000/api/abap/complete -H "Content-Type: application/json" \
  -d '{"uri":"/sap/bc/adt/oo/classes/zcl_mine/source/main","line":42,"offset":12,
       "source":"…光标所在状态的源码全文…","mode":"proposal"}'
```

- `uri` ✓（源码资源 URL）、`line` ✓（1-based）、`offset` ✓（0-based 列）、`source` ✓（全文）、`mode`（`proposal` 默认 / `insertion` / `elementinfo`）、`pattern_key`（insertion 模式：提案的 patternKey）。
- **响应原文透传**（ADT 的 proposal 文档）——形态差异留给 agent 判断。只读。

---

## 典型闭环

写码 → `tests/aunit` → `atc/run`（每条 finding 带 `quickfixInfo`）→ 能修的 `quickfixes/proposals` → `quickfixes/apply` → 确属误报的 `atc/findings/{marker}/exemption` → 复跑 `atc/run` 确认 → 对改动跑 `cloud/check`（Clean Core）→ `cts/requests/{n}/diff` 自审 → 释放。删对象前 `delete-check`；重构前 `refactoring` evaluate。
