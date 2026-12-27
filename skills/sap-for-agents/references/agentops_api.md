# agentops_api.md — 运行面与只读导航（v0.21 → v1.0）

六个端点移植自 [jfilak/sapcli](https://github.com/jfilak/sapcli)，其余为 adt-cli 借鉴批次。全部走 **ADT 通道**：自动继承 `adt` 能力开关、多系统作用域（`/api/s/{system}/...`）与网关鉴权。v1 的质量门（quickfix / 豁免 / 传输 diff / delete-check / Clean Core / 重构 / 补全）在 `quality_api.md`。

只读分级：`table/osql`、`objects/search`、`grep`、`where-used`/`outline`/`hierarchy`/`versions`/`context`、`format`、`GET /api/cts/requests` 在只读部署放行；`abap/run`、`objects/activate`（含 `activate/sweep`）、`PUT /api/cts/requests/{tr}` 与 CTS 建/释放/删/增删对象 被拦（`403 READ_ONLY`）。`aunit` / `atc` 与 `/api/rfc` 同哲学——SAP 端授权即边界（ATC **豁免提交**例外：那是服务端状态变更，只读拦）。

---

## ① 执行 ABAP 片段

```bash
curl -X POST http://127.0.0.1:3000/api/abap/run -H "Content-Type: application/json" \
  -d '{"source":"out->write( |Hello, { sy-uname }!| )."}'
# → {"ok":true,"output":"Hello, DEVELOPER!","class":"ZCL_SFA_RUN_DEVELOPER_XY","duration_ms":1820,"deleted":true}
```

- `source` 是**方法体语句**（不含 `CLASS/METHOD` 骨架），输出用 `out->write( ... )`。
- 可选 `package`（默认 `$TMP`）、`prefix`（默认 `zcl_sfa_run`，最终名 `前缀_用户_随机` ≤30 字符）、`timeout_secs`。
- 业务失败 = HTTP 200 + `ok:false` + `step`（`syntax_check` / `activate` / `execute`）+ `issues` / `problems` —— 按 `step` 定位。
- 实现要点：每次**强制新 ADT 会话**（刷新 CSRF + cookie），否则 classrun 会因会话级类元数据缓存报 "Class does not implement if_oo_adt_classrun~main method!"；临时类 `finally` 无条件删除（失败也不留尸体）。
- 调试配合：`/api/abap/run` 是触发 debuggee 的最理想手段（新会话），见 `debugger_api.md`。

## ② ABAP Unit

```bash
curl -X POST http://127.0.0.1:3000/api/tests/aunit -H "Content-Type: application/json" \
  -d '{"objects":[{"type":"class","name":"ZCL_MINE"}],"format":"json","coverage":true,"include_statements":true}'
```

- `objects[].type`：`class` | `program` | `interface` | `fugr` | `func` | `package`（package 不与普通类型混用）。
- `format`：`json`（解析，默认）| `junit4`（原样透传，CI 直连）| `raw`。
- `coverage: true` 走 `abapunit/testruns` + `coverage/measurements` 采集（**仅 json**；支持 class/interface/program/fugr/package）；`include_statements: true` 再拉语句级明细。
- `timeout_secs` 默认 120（1s 短轮询，不用 withLongPolling）。
- 响应：`run_id` / `summary` / `programs` / `alerts` /（`coverage.measurement_id` + `summary.statement|branch|procedure` + `objects` + `statements`）。

## ③ ATC

```bash
curl -X POST http://127.0.0.1:3000/api/atc/run -H "Content-Type: application/json" \
  -d '{"objects":[{"type":"class","name":"ZCL_MINE"}],"max_verdicts":100}'
# → {"variant":"ZABAP_CLOUD_DEVELOPMENT","worklist_id":"…","objects":[{name,findings:[
#      {…,"quickfixInfo":"…marker…",…}]},
#    "total_findings":3,"by_priority":{"1":3}}
```

`variant` 缺省读 `atc/customizing` 的 `systemCheckVariant`；`include_exempted` 默认 false（已豁免 finding 从默认结果消失，`true` 才可见）。小对象实测约 60s——别把它塞进紧循环。

- v1：每条 finding 带 **`quickfixInfo`**——既是该位置的 quickfix 锚点，也是**豁免申请的 markerId**。能修的走 `POST /api/quickfixes/proposals` → `apply`，确属误报的走 `GET|POST /api/atc/findings/{quickfixInfo}/exemption`（`quality_api.md` §1–§2）。豁免端点过能力门 `atc`；`atc/run` 本身不过。
- 修完 → 复跑 `atc/run` → 对改动跑 `POST /api/cloud/check`（Clean Core）→ 释放前 `GET /api/cts/requests/{n}/diff` 自审。

## ④ CTS 传输请求

```bash
# 建（workbench 默认；customizing 的 target 是 client）
curl -X POST http://127.0.0.1:3000/api/cts/requests -H "Content-Type: application/json" \
  -d '{"type":"workbench","description":"my change"}'
# → {"number":"A4HK900158","status":"D",…}

# 列（status D=可改 / R=已释放；type 可传 K/W/T/S/R 或 workbench/customizing/…；max 默认 50、上限 500）
curl 'http://127.0.0.1:3000/api/cts/requests?status=D&max=20'
curl 'http://127.0.0.1:3000/api/cts/requests?user=DEVELOPER'

# 读单个（含 tasks 与已锁定对象）
curl http://127.0.0.1:3000/api/cts/requests/A4HK900158

# 改描述
curl -X PUT http://127.0.0.1:3000/api/cts/requests/A4HK900158 \
  -H "Content-Type: application/json" -d '{"description":"updated title"}'

# 增删对象（v1）——逐对象报告成败；改完清单重新评审 diff
curl -X POST http://127.0.0.1:3000/api/cts/requests/A4HK900158/objects -H "Content-Type: application/json" \
  -d '{"add":[{"pgmid":"R3TR","type":"CLAS","name":"ZCL_MINE"}],"remove":[]}'
# → {"transport":"A4HK900158","count":1,"results":[{"operation":"addobject","object":{…},"ok":true,"error":null}],"hint":"…"}

# 释放前评审（v1，只读）：请求里每个可 diff 源码对象对「传输前版本」的 unified diff
curl 'http://127.0.0.1:3000/api/cts/requests/A4HK900158/diff?max_objects=20&context=3'

# 释放 / 删除（均可 recursive）
curl -X POST 'http://127.0.0.1:3000/api/cts/requests/A4HK900158/release?recursive=true'
curl -X DELETE 'http://127.0.0.1:3000/api/cts/requests/A4HK900158?recursive=true'
```

- 业务失败仍是 200 + `released:false`（附检查报告错误）——读响应体，别只看状态码。
- 已释放的请求 SAP 拒绝删除。`type` ∈ workbench | customizing | transport-of-copies | development-correction | repair。
- 增删对象：`remove` 走同一 POST 的数组（`DELETE` 同路径 → `400 CTS_OBJECTS_USE_POST`）；受 `allowed_transports` 策略约束。`diff` 的基线规则、LIMU 折叠与 `skipped[]` 见 `quality_api.md` §3。
- 某些老系统（752 实测）`POST /api/cts/requests` 报 `ADT_TM_COMMON_EXCEPTION: user action is not supported`——改用 `/api/abap/run` 跑 `TR_INSERT_REQUEST_WITH_TASKS`（见 learned.md）。

## ⑤ 全对象类型快搜

```bash
curl 'http://127.0.0.1:3000/api/objects/search?q=BAPIRET'
# → {"objects":[{"name":"BAPIRET2","typ":"TABL/DS","package":"SBF_BAPI","uri":"/sap/bc/adt/ddic/structures/bapiret2"}]}
```

补 `POST /api/functions/search`（只搜函数模块）。`max_results` 默认 51、上限 100；词尾自动补 `*`；`uri` 可直接喂 `ANY /api/adt/{path}`。

## ⑥ OpenSQL 查询

见 `gateway_api.md` §9（`POST /api/table/osql`）——池表、JOIN、行宽超 512 字节的正路。

---

## ⑦ 代码导航（只读 ADT 面）

```bash
# 全对象 where-used（class/intf/prog/tabl/stru/cds/func…；ADT usageReferences 两步 POST）
curl 'http://127.0.0.1:3000/api/objects/stru/BAPIRET2/where-used?max=50'

# 结构大纲（方法/类型/属性 + 定义/实现起止行号）
curl 'http://127.0.0.1:3000/api/objects/class/CX_SY_ZERODIVIDE/outline?version=active'

# 继承树（direction=both|supertypes|subtypes）
curl 'http://127.0.0.1:3000/api/objects/class/CX_SY_ARITHMETIC_ERROR/hierarchy?direction=both'

# 历史版本：列表 → 按版本号读源（类可 ?include=main|definitions|implementations|testclasses|macros）
curl 'http://127.0.0.1:3000/api/objects/class/CL_RUNTIME_ERROR/versions'
curl 'http://127.0.0.1:3000/api/objects/class/CL_RUNTIME_ERROR/versions/00000'

# 上下文打包：主源码 + 裁剪后的依赖 Public API 骨架
curl 'http://127.0.0.1:3000/api/objects/class/ZCL_MINE/context?max_deps=12&include_standard=false'
```

- `where-used` 参数 `max`；`context` 参数 `max_deps`（默认 12）、`include_standard`（默认聚焦 `Z*`/`Y*`/`/NS/*`）、可选 `group`。
- 用途排序：改别人代码前先 `where-used` 评估影响面；读大文件前先 `outline` 拿行号；`context` 一次拿主源码 + 依赖契约，省 N 次往返。
- **版本 diff**（`GET .../diff`）与跨系统源码 diff（`GET /api/compare/source`）见 `quality_api.md` §4 与 `objects_api.md` §11。

### 函数 where-used：看 `channel`（v1.0.x 未发布）

```bash
curl 'http://127.0.0.1:3000/api/functions/BAPI_SALESORDER_CREATEFROMDAT2/where-used?max=200'
# → {"name":"…","count":12,"usages":[{"type":"PROG","object":"ZSD_RPT","enclosing_object":"SAPLZSD",
#      "devclass":"ZSD","call_type":"CALL FUNCTION","index_user":"SAP*","index_date":"20261120"}, …],
#    "channel":"cross_osql"}
```

- 主通道是经典 **CROSS 使用索引**（TYPE='F'，SE37 where-used 的数据源；对 remote 与否无要求），响应 `channel:"cross_osql"`，行里带 `index_user` / `index_date`（索引刷新者与日期）。
- ADT 不可用或读取失败时回退 RFC 环境引擎 → `channel:"rfc_environment"`——那是**出向**环境，对 FUNC 目标多数系统返回空。**看到恒 0 先看 `channel`**：是 `rfc_environment` 就别下「没人用」的结论，改 `POST /api/objects/grep` 全文搜调用方。
- 空结果附 `note`（真无调用方 / 索引未覆盖），不是错误。`max` 默认 200、上限 2000。

## ⑧ Pretty-Printer 格式化

```bash
curl -X POST http://127.0.0.1:3000/api/abap/format -H "Content-Type: application/json" \
  -d '{"source":"report ztest.\ndata lv_x type i."}'
# → {"source":"REPORT ztest.\nDATA lv_x TYPE i.","changed":true}
```

只读安全（不落库）。写完源码想统一风格就过一遍它，再 `PUT .../source`。

## ⑨ 跨对象 / 包级源码搜索

```bash
curl -X POST http://127.0.0.1:3000/api/objects/grep -H "Content-Type: application/json" \
  -d '{"package":"SABP_REGEX","pattern":"create_pcre","max_objects":50,"context_lines":1}'
```

`pattern`（子串）+ 可选 `case_sensitive`、`package`、`object_pattern`（默认 `*`）、`objects[]`（与 package 可并用）、`max_objects`（默认 50、上限 200）、`max_matches`（默认 200、上限 1000）、`context_lines`（0–5）。纯 ADT，on-prem 与 BTP 通用。

## ⑩ 无状态批量激活与残留清扫

```bash
# 交叉依赖对象：先 activate:false 写入，再一次性依赖序激活
curl -X POST http://127.0.0.1:3000/api/objects/activate -H "Content-Type: application/json" \
  -d '{"objects":[{"type":"intf","name":"ZIF_FOO"},{"type":"class","name":"ZCL_FOO"}],"retry_individually":true}'

# 会话尾清扫（v0.26）：默认只清网关登录用户自己的 inactive 残留
curl -X POST http://127.0.0.1:3000/api/objects/activate/sweep -H "Content-Type: application/json" \
  -d '{"limit":25}'
# 显式点名：跳过清单直接逐个激活核账
curl -X POST http://127.0.0.1:3000/api/objects/activate/sweep -H "Content-Type: application/json" \
  -d '{"objects":[{"type":"class","name":"ZCL_FOO"},{"type":"prog","name":"ZFOO"}]}'
```

- 内部依赖序：DDIC → CDS → DCL → BDEF → 接口 → 类 → SRVD → SRVB → 程序/include → 函数组/函数。
- `retry_individually`（默认 true）：整批报错时按依赖序逐个重试，同批前向引用自愈。
- 只读部署 → `403 READ_ONLY`。

`sweep` 请求字段：`mine`（默认 true，只取 `ioc:user` = 网关登录用户的残留）、`all`（true = 显式授权全量，越过 mine 过滤）、`limit`（默认 25，夹在 1–200；大残留重复调用即可，级联激活比线性更快）、`objects[]`（`{type,name}`，给则跳过清单直接点名激活）。body 可省略 = 等价于 `{"mine":true,"limit":25}`。

`sweep` 响应：`{format:"sap-for-agents-activate-sweep/1", scanned, selected_total, processed, activated, failed, more_pending, results:[{name,type,user,uri,activated,retried,problems[]}], warnings[]}`。`more_pending:true` 表示还有残留没处理完，再调一次。**绝不动别人写了一半的对象**——这就是默认 mine 过滤的意义。

## ⑪ MCP 镜像（48 工具 + 6 prompts）

MCP 客户端（`POST /mcp`，Streamable HTTP 无状态；协议协商白名单 2025-03-26 / 2025-06-18——不受支持的请求版本回落 2025-06-18，2025-06-18 起 `tools/call` 成功结果在 text 之外同带 `structuredContent`，按 `MCP-Protocol-Version` 请求头逐请求判定，头缺失宽松向前）。任何令牌角色都可连 `/mcp`——工具内部仍过 read_only / policy / 令牌系统范围三门。

**数据与探索（12）**：`search_functions` / `get_function_interface` / `get_function_doc` / `invoke_rfc` / `read_function_source` / `read_program_source` / `get_ddic_type` / `get_ddic_field` / `read_table` / `read_table_osql` / `list_dumps` / `get_dump_detail`

**搜索与导航（4）**：`objects_search` / `grep_source` / `where_used` / `navigate_object`（`action`: where_used/outline/hierarchy/context/versions/version_source）

**对象写与激活（7）**：`write_source` / `edit_code` / `create_object` / `delete_object` / `syntax_check` / `batch_activate` / `format_abap`

**运行与传输（4）**：`run_abap`（read_only 拦——临时类创建即写）/ `run_aunit`（恒为解析后 JSON，junit4/raw 仅 REST）/ `run_atc` / `cts_manage`（`action`: create/list/get/update/release/delete）

**调试与仓库（4）**：`debug_manage` / `debug_inspect` / `repo_manage` / `repo_sync`（见 repos_plugins_api.md）

**网关自述（2）**：`list_registry_apis` / `get_gateway_info`

**v1 新增 15 件**：

| 工具 | 动作 / 要点 | REST 对应 |
|---|---|---|
| `quickfix_proposals` → `quickfix_apply` | 提案带索引，回传 uri/line/column/user_content；apply 响应含 `activated.success` | `quality_api.md` §1 |
| `atc_exempt_manage` | `action`: proposal（读表单）/ request（提交；`justification` 必填） | §2 |
| `transport_diff` / `object_diff` | 传输评审 diff；两版本 diff（from/to 选择器） | §3 / §4 |
| `delete_check` | 只读；DELETE 之前先跑 | §5 |
| `get_method_source` / `set_method_source` | METHOD 切片读写；`source` 或 `body`（自动包头尾） | `objects_api.md` §10 |
| `refactor_manage` | `action`: rename/extract_method/change_package × `step`: evaluate/preview/execute | §7 |
| `complete_code` | `mode`: proposal/insertion/elementinfo；响应原文透传 | §8 |
| `watchpoint_manage` | `action`: set/change/delete（条件变更返回新 `id`） | `debugger_api.md` |
| `logpoint_manage` | `action`: create/list/logs/delete | 同上 |
| `cloud_check` | prohibited 最高优先 | §6 |
| `trace_manage` | `action`: list/requests/params/config/hitlist/dbaccesses/statements/delete；**config 即启动** | `debugger_api.md` |
| `rap_manage` | `action`: generators/validation/schema/content/preview/generate/run；`dry_run` 停 preview | `objects_api.md` §12 |

**prompts ×6**（`prompts/get`，按场景下发的操作手册）：`create-object` / `safe-edit` / `review-transport` / `fix-atc` / `clean-core-check` / `debug-dump`。

- 工具结果的 `system` 参数缺省 = 默认系统；`invoke_rfc` 支持 `retry:false` 防写 BAPI 双执行。
- **单次工具结果 >512 KB 自动降级**：`{truncated:true, note, preview}`（预览 ≤64 KB）——看到 `truncated` 就缩小 `limit` / `max` 或分页，别原样重试。大结果走 REST 更稳。
- **v1 起 MCP 写工具同样受 read_only 守卫、policy 护栏、令牌 `systems` 范围约束**（此前 `write_source` / `edit_code` / `create_object` / `delete_object` 可绕过，已修）。注意个别动作两通道分级不一致：`quickfix_apply` MCP 拦、REST `POST /api/quickfixes/apply` 不拦（只读系统上别走 REST）；观察点 REST 放行、MCP `watchpoint_manage` 拦。
