---
name: sap-for-agents
description: 通过 sap-for-agents REST 网关操作 SAP 系统——搜索、检视、调用 RFC/BAPI；读透明表与 DDIC；ST22 dump 分诊；创建/修改/激活 ABAP 对象（prog/class/intf/func/fugr/CDS/RAP/DDIC，含方法级读写与描述门禁）；跑 ABAP 片段、ABAP Unit、ATC（含 quickfix 应用与豁免）；CTS 传输（建/释放/对象增删/评审 diff）；版本 diff 与删除前检查；ADT 重构与代码补全；Clean Core 检查；abapGit 导出导入、git 仓库同步（桥 + 免桥 ADT 面）与瘦插件；代码导航（where-used / outline / hierarchy / 版本 / 上下文 / grep）；远程调试（断点 / 观察点 / 日志点）与 SAT 跟踪；RAP 生成器；能力探测；命名令牌、策略护栏与审计日志。当用户要求操作 SAP、查 SAP 数据、调 BAPI、排 dump、读写 ABAP、跑 AUnit/ATC/传输、评审变更、重构、远程调试，或提到 sap-for-agents / rust_sap_rfc / localhost:3000 / SAP 网关时使用。Operate SAP over HTTP via the sap-for-agents gateway (RFC/BAPI, table read, ST22 triage, ABAP editing incl. method-level, ATC quickfix/exemption, transport diff, refactoring, remote debugging, SAT traces).
gateway_version: 1.0.0
---

# sap-for-agents：SAP NWRFC → REST 网关

`sap-for-agents` 把 SAP 的 RFC / BAPI / ADT 能力暴露成 HTTP 端点。无需安装 SAP 客户端，即可搜索、检视、调用函数模块、读表、分析 dump、读写 ABAP 源码、跑测试、导航代码、远程调试。
项目主页：https://github.com/Jack-Liang/sap-for-agents

- 默认监听 `http://127.0.0.1:3000`（`SAP_LISTEN_ADDR` 可覆盖），示例统一用 `BASE`。
- `references/` 是**网关 v1.0.0 时点的静态快照**；`/agents.md` 才是实时文档（见「版本自愈」）。v1.0.0 起 `/api/**` 为稳定契约（破坏性变更只出现在 minor 版本并提前一版告警）。
- 本技能只描述**如何使用网关的 HTTP 接口**，不替代 `rust_sap_rfc` 仓库本身。

## 网关地址与认证

- 鉴权：默认**本地无鉴权**。若部署方设了 `api_key`（`SAP_API_KEY` 或 `sap_gateway.toml`），所有 `/api/*` 需 `Authorization: Bearer <token>`；缺失/错误 → `401`。
- 判断要不要 token：看 `GET /api/version` → `capabilities.auth`，**不要靠试探 401**。需要时向用户要 token 并从环境变量读取，不要写死在命令里。
- **命名令牌与角色（v1.0.0）**：部署方可发放多把命名令牌（`sap_users.toml` 的 `[[tokens]]`，各带 `role` admin / write / read、`systems` 白名单、`expires`）。`capabilities.auth` 为 true 时拿到的可能是其中一把——write 碰不了配置面（`403 PERMISSION_DENIED`），read 只许 GET/HEAD；令牌打不到白名单外的系统（`403 TOKEN_SYSTEM_FORBIDDEN`）。详见规则 25 与 `references/config_api.md`。
- 始终公开（免鉴权）：`/health`、`/ready`、`/metrics`、`/api/version`、`/api/systems`、`/api/caps`、`/api/setup`（GET）、`/agents.md`、`/openapi.json`、`/docs`、`/logs`、`/setup`、`/oauth/callback`。
- **配置写入门（admin gate）**：未启用鉴权且监听非回环地址时，配置类写入（`/api/setup/**`、`/api/settings`、`/api/admin/*`）返回 `403 SETUP_LOCKED`——刻意防滥用，出路是部署侧设 `SAP_API_KEY` 或本机回环调用。
- SAP 侧登录（v0.21 起**破坏性变更**）：不再有平铺的 `user` / `passwd` / `adt_user`，统一收敛到 `sap_systems.toml` 的 `auth.*` 块（basic / sso2 / plugin / oauth 四选一 + 可选 `snc` 叠加）与 `adt.*` 块（`base_url` / mTLS / `auth` 覆盖）。详见 `references/config_api.md`。

## 版本自愈（每次会话自检）

`references/` 是随 skill 打包的静态快照；网关内嵌的 `/agents.md` 才是实时文档。每次会话先自检版本，变了就刷缓存——技能知识自动跟随网关演进：

```bash
BASE=${SAP_GATEWAY_URL:-http://127.0.0.1:3000}
CACHE="${SAP_SKILL_CACHE:-$HOME/.sap-for-agents}"
VER=$(curl -s --max-time 5 "$BASE/api/version" | grep -o '"version":"[^"]*"' | tail -1 | cut -d'"' -f4)
if [ -n "$VER" ] && [ "$VER" != "$(cat "$CACHE/gateway-version" 2>/dev/null)" ]; then
  mkdir -p "$CACHE"
  curl -s --max-time 10 "$BASE/agents.md" -o "$CACHE/agents.md" && printf '%s' "$VER" > "$CACHE/gateway-version"
fi
```

- 版本未变或网关不可达（`VER` 为空）时不动缓存；命中缓存直接读 `$CACHE/agents.md`，不重复下载。
- **优先级**：`$CACHE/agents.md`（当前网关版本）> `references/` 快照。快照未覆盖的端点、或与 agents.md 有出入的细节，一律以 agents.md 为准；快照只当入门导读。
- 快照与网关版本差得远时，先 `curl $BASE/agents.md | head -80` 看变更摘要，再决定要不要读全文。
- 网关低于 v1.0.0 时，本快照里标 **（v1）** 的端点/字段不存在——以网关 `/api/version` 为准。

## 网关不可达时

`GET /api/version` 或 `/health` 探活失败（连接拒绝/超时）= 网关未运行：

1. 告知用户"网关未运行"，并指向网关仓库 README「快速开始」安装/启动：https://github.com/Jack-Liang/sap-for-agents ；
2. **不要在 skill 层自动安装或编译网关**——Rust 工具链、NWRFC SDK 属重副作用操作，装不装、怎么装由用户决定；
3. 网关可达但未配置 SAP 系统（`503 SYSTEM_NOT_CONFIGURED`）→ 走 `references/config_api.md` 的 `/api/setup` 引导流程。

## Session bootstrap（每次会话开头先做）

不要靠 401/403/503 试错来猜部署开关，先自描述：

1. `GET /api/version`（公开）— 看 `capabilities`：`mode`（full / runtime）、`auth`（含令牌表）、`read_only`、`adt`、`debug`、`registry`、`setup`、`rate_limit_rps`；以及 `sap.sysid` / `sap.release` / `systems`。
2. `GET /api/registry` — 跨会话内存：复用历史会话写过的 API（alias / intent / 示例），空则跳过。
3. `GET /api/systems`（公开）— 多系统部署时列出已连接系统（`name` / `default` / `read_only` / `adt` / `sysid` / `quarantined` / `needs_reauth` / `connected` / `connect_error` / `auth`；v0.26 起另带 `abapgit`（库是否已装，`null` = 尚未探测）/ `abapgit_version` / `bridge`；**v1 起带 `adt_capabilities`（命名能力表）与 `platform`（cloud / onprem）**）。`needs_reauth:true` = ADT-only OAuth 系统的 refresh token 已被拒（探测转静默），需重走 `POST /api/setup/system/{name}/authorize`。
4. `GET /api/caps`（v1，公开）— 目标系统的 ADT 能力表（quickfixes / refactorings / traces / logpoints / abapgit / rap_generator … 14 项，`false` = 该系统 discovery 没有这个集合）。**要用 v1 新功能前先看它**：缺能力的端点会以 `503 ADT_CAPABILITY_MISSING` 拒绝，这是老系统上的预期降级，不是故障。
5. 读 `references/learned.md`（公共经验基线）+ `$CACHE/learned.md`（个人实测，若存在，**优先级更高**）。
6. 不确定某端点请求形状时读 `references/`（见文末索引），不要凭记忆拼参数。

## 经验回写（自进化）

- **公共经验**（任何部署都可能踩）：在本仓库 `skills/sap-for-agents/references/learned.md` 末尾追加，提 PR 进下一版基线。
- **个人/环境经验**（特定系统、补丁级、一次性事故）：追加到 `$CACHE/learned.md`（默认 `~/.sap-for-agents/learned.md`），**不要写进 skill 安装目录**——skill 更新时按目录整体换装（复制覆盖或软链重建），目录内改动会被搁浅。
- 两端都只追加、不改已有条目；格式见 `references/learned.md` 头部。

## Standard workflow（六步）

RFC 类任务：**registry → search → inspect → doc → source → invoke**。

```bash
BASE=${SAP_GATEWAY_URL:-http://127.0.0.1:3000}
# 0. 跨会话记忆：之前会话通过网关建过的 API（alias/intent/坑点/示例）；为空则跳过
curl $BASE/api/registry
# 1. 按通配符搜索函数（* 匹配任意字符；无匹配返回 count:0，不是错误）
curl -X POST $BASE/api/functions/search -H "Content-Type: application/json" \
  -d '{"pattern":"BAPI_USER_*","max_results":10}'
# 2. 检视接口（参数名/类型/方向，服务端实时读取，签名变更立即可见）
curl $BASE/api/functions/BAPI_USER_GETLIST
# 3. 读函数文档（long_text 为空属正常，读 parameter_docs）
curl "$BASE/api/functions/BAPI_USER_GETLIST/doc?lang=EN"
# 4. 看 ABAP 实现（可选；?prologue=true 一并返回它调用的函数签名块）
curl $BASE/api/functions/BAPI_USER_GETLIST/source
# 5. 调用（参数名必须与第 2 步返回完全一致）
curl -X POST $BASE/api/rfc -H "Content-Type: application/json" \
  -d '{"func_name":"BAPI_USER_GETLIST",
       "table_outputs":{"USERLIST":[{"name":"USERNAME","max_len":12}]},
       "read_return":true}'
```

> 不要跳过第 2 步直接调用 —— SAP 参数名大小写敏感且必须全大写，类型（CHAR/INT/BCD…）决定传值方式。先检视接口可避免 90% 的参数错误。

ADT 类任务（写码 / 测试 / 导航 / 调试）走另一条主线：**meta → 读源 → 写（带描述）→ 读 `activated` → 验证 active + description → 质量门（aunit / atc → quickfix 或豁免）→ 首尾清扫**（见规则 11/12/13/15/22/23 与文末检查清单）。

## Key rules（必须遵守）

1. **参数名必须全大写**：JSON 里也一样（`USERNAME`，不是 `username`）。唯一例外：flat 端点 `/api/invokes/{alias}` 的请求体键大小写不敏感。
2. **调用前先查接口**：`GET /api/functions/{name}` 确认参数名/类型，不要猜。
3. **CHAR 传字符串、INT 传数字**；BCD / INT8 / 二进制用类型标记：`{"type":"BCD","value":"123.45"}`、`{"type":"BYTES","value":"<base64>"}`。
4. **写类 BAPI 后必须调 `BAPI_TRANSACTION_COMMIT`**，否则改动不生效。
5. **检查 RETURN 表**：BAPI 通常不抛 HTTP 错误，而是在 `RETURN` 里给 `TYPE=E`；`read_return:true` 自动带出。`return_table` 为空时**整个键可能缺席**——先判键再读。
6. **HTTP 状态码语义化**：4xx 是调用方问题，5xx 是 SAP/网络/资源问题；按 `error.code`（= HTTP 码）+ `error.key`（`FU_NOT_FOUND` / `AUTH_INVALID` / `RATE_LIMITED` / `POOL_EXHAUSTED` / `SIGNATURE_STALE` / `ETAG_CONFLICT` / `RFC_NOT_AVAILABLE` / `ADT_CAPABILITY_MISSING` / `POLICY_DENIED` / `PERMISSION_DENIED` …）精确分支。
7. **读 `error.hint`**（v0.24 自愈提示）：高频坑位（`DATA_BUFFER_EXCEEDED`、`USE_ET_DATA_4_RETURN` 不支持、`SIGNATURE_STALE`、413 超限、`OBJECT_LOCKED`、`ETAG_CONFLICT`、`ADT_DISABLED`、`RFC_NOT_AVAILABLE`、RPY `FL 180` 72 字符、v1 的三个描述门禁码）会附可直接照做的 `hint`，先看它再推断。
8. **DDIC 查询**：`GET /api/ddic/type/{name}` 对结构普遍可用，对透明表多数系统也可用（752/816 实测返回字段名/类型/长度）；返回 `NOT_FOUND` 时退 `DD03L`/`DD04T`（`ddic/type` 不含文本，描述查 `DD03T`/`DD04T`）。
9. **未知顶层键会被点名**（v0.24）：`/api/rfc` 响应带 `unknown_fields[]`（契约外键只警告）；`/api/invokes/{alias}` 更严——未知参数直接 `400 INVOKE_PARAM_UNKNOWN` 并附合法清单。
10. **调用有超时**：单次 SAP 调用默认 60s（`SAP_REQUEST_TIMEOUT_SECS`），超时 `504`（v1 起带 key `SAP_TIMEOUT`）；`/api/rfc` 可传 `timeout_secs` 覆盖。连接池耗尽返回 **`503 POOL_EXHAUSTED`**（不是 504），等空闲连接而非盲目重试。
11. **激活失败不是 HTTP 错误**：写端点返回 200 但 `activated.success=false` + `problems[]`（"Line N: text"）/`messages[]` 时，SAP 拒绝激活——必须检查 `activated`。要"到底成没成"的读侧答案：`GET /api/objects/{type}/{name}/meta` 的 `active`。
12. **no-op 写入**（v0.24）：源码与当前版本字面一致时 `PUT .../source` 返回 `{"written":false,"noop":true,"hint":...}`，不触发重新生成 load。需强制重建（改了 include 但主程序文本没变）传 `"force_regen": true`；要逐字节核对活动版传 `"verify": true`。
13. **FM 签名写在源码里（SEDI 形式）**：现代 ADT 把签名内联在 `FUNCTION` 语句（`FUNCTION zfm IMPORTING VALUE(iv) TYPE i EXPORTING VALUE(ev) TYPE i.`），并拒绝经典 `*" IMPORTING ...` 注释块（400）。网关写时自动转换；读改写用 `GET /api/objects/func/{n}/source`。**例外**：`rfc_enabled` 过（现在或曾经）的 FM 接口被冻结——改签名要删除重建。网关之外改签名会让 SDK 描述符陈旧：`409 SIGNATURE_STALE`，修法 `POST /api/admin/reload`（无需重启）。
14. **include 不能靠 ADT 单独激活**：`POST /api/objects/incl/{n}/create` 建出的 include 缺 master program 属性，激活恒报 `invalidMainProgram`。正确姿势：include 与主程序都 `"activate": false` 写入，再用 `/api/abap/run` 跑 `RS_WORKING_OBJECTS_ACTIVATE`（按主程序整体激活）或 `INSERT REPORT`——细节见 `references/learned.md`。
15. **`tabl` / `stru` 写走 etag 乐观并发**：GET etag → PUT（`If-Match`）→ 激活；并发改动 `412 ETAG_CONFLICT`，重读重试。缺注解会被"Can't save due to errors in source"拒绝，先 `POST .../syntax` 看缺哪个。
16. **只读分级**：`SAP_READ_ONLY=1` 下写端点 403 `READ_ONLY`（含导入、`/api/abap/run`、CTS 写、调试变量写、v1 的重构 preview+execute / logpoints 写 / traces 配置与删除 / RAP 生成与发布），但 `POST .../syntax`、`/api/table/*`、`/api/dumps*`、导航面、`dry_run` 导入、调试观察面（listen/栈/变量读/步进/观察点）、quickfix 提案、重构 evaluate、`cloud/check`、`abap/complete` 仍可用；`POST /api/rfc` 不受该开关影响。⚠️ `delete-check` / `validate` 虽是只读语义，但在只读部署上会被 fail-closed 守卫拦成 `403 READ_ONLY`（它们放行的是令牌 `read` 角色，不是 `SAP_READ_ONLY`）；免桥 ADT 面的 `external-info` / `check` 同理（守卫对 `/api/repos/**` 非 GET 一律拦，只剩 `stage` / `adt-info` 两个 GET）。⚠️ 反方向的缺口：MCP 的 `quickfix_apply` 在只读系统被拦，但 REST `POST /api/quickfixes/apply` **没有**只读检查——只读系统上只做提案、绝不走这条 REST 应用路径（会真的写源码并激活）。**v1 起 MCP 写工具同样过这道门**（此前 `write_source` / `edit_code` / `create_object` / `delete_object` 可绕过，已修）。
17. **ADT-only 系统（BTP / ABAP Cloud）**：无 RFC 坐标时 `/api/systems` 回显 `auth:"adt-only"`，RFC 侧端点直接 `400 RFC_NOT_AVAILABLE`。可用面是 `/api/s/{name}/adt/**` 及 ADT 派生端点（dumps / tests / atc / objects / abap run / table osql）。
18. **大结果别硬拉**：读表优先 `POST /api/table/read`（`table` + `fields` + `where[]` + `rowcount`，值统一字符串）；池表 / JOIN / 行宽超 512 字节（`DATA_BUFFER_EXCEEDED`）用 `POST /api/table/osql`（ADT SQL console，只接受 SELECT/WITH，`rows` 默认 100）；需要数值语义用 `/api/rfc` 的 `table_outputs[].auto:true`。
19. **作用域形态对全部端点生效**：`/api/s/{system}/...`；未知系统 `404 SYSTEM_UNKNOWN`（附有效清单），跨系统对比 = 同一端点换作用域各调一次再 diff（v1 另有 `GET /api/compare/source?object=&systems=a,b` 一步出源码 diff）。
20. **abapGit repo 面有凭据与冲突纪律**：push 必带 `auth`（缺 → `401 REPO_AUTH_MISSING`，公开仓库也不例外）与 `author{name,email}`（缺 → `400 PUSH_NO_AUTHOR`）；push **永不 force**，上次同步后远端改过的文件 `409 PUSH_CONFLICT`——先 pull 再推。凭据 per-call 传递，不落盘、不进日志（v1 免桥 ADT 面——`external-info` / `check` / `branch`——的 `auth.password` 支持 `${VAR}` 环境引用，密钥不出会话；桥通道六端点仍是明文 per-call）。
21. **会话收尾优先用 `POST /api/objects/activate/sweep`**：默认只清扫网关用户自己的 inactive 残留（`all:true` 才全量），比裸读 `activation/inactiveobjects` 再逐个激活省往返；别去激活别人写了一半的对象。
22. **描述门禁（v1.0.0，写入时强制）**：AI 新建对象漏写描述会在写入时被拦，不再靠提示词自觉——
    - `create`（含 `PUT .../source` / `replace` 的 `create:true` 自动建壳）：`$TMP` 之外 `description` 必填——空 → `400 CREATE_DESC_REQUIRED`；照抄对象名 → `400 CREATE_DESC_NAME_ONLY`。`$TMP` + 空放行并回落为对象名（响应 `description_defaulted:true`）。写业务含义（如「销售订单头」），不要抄名字。
    - `tabl` / `stru` / `cds` 源码头部必须带 `@EndUserText.label`（SE11 短文本的来源）→ 缺失 `400 DDL_LABEL_REQUIRED`（`$TMP` 放行但带可见警告）。
    - `class` / `intf` 主源码写入：**public 区**每个 `METHODS` / `CLASS-METHODS` 声明正上方必须有 ABAP Doc 短文本 `"! <p class="shorttext">描述</p>` → 缺失 `400 METHOD_DOC_REQUIRED`（响应列方法名清单）。protected / private 不强制；`REDEFINITION` 豁免（继承父声明）。方法的诞生点只有全源码写入，lint 挂在那里即全覆盖。
    - `func` 描述后补：`PUT .../source` / `replace` 带 `description`（仅 func、不带 `create`）——同一把锁下更新 FM 短文本（outcome `description_set:true/false`）。其他类型没有创建后的描述通道 → `400 DESCRIPTION_UPDATE_UNSUPPORTED`。方法级补描述用 `PUT .../methods/{m}` 的 `description` 字段。
    - 包 / 单对象**导入路径豁免**（restore 语义不被遗留对象卡死）。
    - 写后自查：`GET .../meta` 的 `description` 非 null 才算落上（null = SE11 里匿名）。
23. **能力门（v1.0.0）**：v1 新功能端点（quickfix / 重构 / ATC 豁免 / logpoints / traces / RAP 生成器 / 免桥 abapGit 面 / Clean Core）入口统一过 `require_cap`——目标系统 discovery 缺对应集合 → `503 ADT_CAPABILITY_MISSING`（点名缺失集合）。老系统（如 7.52）上这是**预期降级**，不是故障：别重试、别绕路，改用基础端点完成或告知用户该系统不支持。会话开头 `GET /api/caps` 先看能力表再选工具。
24. **策略护栏（v1.0.0）**：部署方可在 `sap_systems.toml` 的 `[systems.x.policy]` 设 per-system 护栏——`allowed_packages`（写目标包白名单，closed list）、`denied_tables` / `allowed_tables`（读表 + osql + 源码扫描）、`allowed_transports`（写端点的 `transport` 参数）、`allow_free_sql`。**服务端共享层强制，MCP 工具同样过门**，违规 `403 POLICY_DENIED`（message 带命中的 gate 名）。注意 `allow_free_sql` 默认 false：设了 policy 块却没开它，`/api/table/osql` 被拒是预期行为。
25. **命名令牌与角色（v1.0.0）**：鉴权可能不止一把 `SAP_API_KEY`——`sap_users.toml` 的 `[[tokens]]` 可发多把令牌，每把带 `role`（admin / write / read）、`systems` 白名单、`expires`。身份解析优先级：`SAP_API_KEY` 匹配（匿名 admin）→ 令牌表 → 未配置鉴权 + 回环（匿名 admin）→ 401。write 角色能写 SAP 对象但碰不了配置面（`/api/setup/**`、`/api/settings`、`/api/admin/*`、`/api/users`）；read 角色只许 GET/HEAD + `/mcp`（工具内部仍过 read_only / policy 门）；`delete-check` 与 `validate` 是只读 POST，任何角色可用。角色不够 → `403 PERMISSION_DENIED`；系统不在白名单 → `403 TOKEN_SYSTEM_FORBIDDEN`。看到 401/403 先想「令牌的角色或系统范围够不够」，再想别的。

## 写码后的固定检查清单

每次源码写入（`create` 带 source / `PUT .../source` / `replace` / `PUT .../methods/{m}` / quickfix apply）之后：

1. 读 `activated.success`；`false` 就读 `problems[]` / `messages[]`，改源码重试。
2. 不要用裸 `/api/adt/**` PUT 写源码（不自动激活）——结构编辑器对象（doma/dtel/ttyp）除外，且其后必须跟激活 POST。
3. `GET /api/objects/{type}/{name}/meta` → `active: true` 才算落定。
4. **同一个 meta GET → `description` 非 null**（v1）：空/null = 对象在 SE11 里匿名——先补 DDL `@EndUserText.label` / FM `description` / 方法 ABAP Doc 再继续。
5. 质量门：`POST /api/tests/aunit` → `POST /api/atc/run`；finding 能修就 `quickfix` 应用（`references/quality_api.md`），修不了又确属误报走豁免。
6. 收尾清扫自己留下的未激活对象：`POST /api/objects/activate/sweep`（默认只扫网关用户的；核查清单用 `GET /api/objects/inactive`）。
7. 走传输的写入要带 `transport`；TR 已释放时写入失败（`ADT_WRITE_FAILED`）——先建新 TR（`POST /api/cts/requests`）。释放前用 `GET /api/cts/requests/{n}/diff` 出评审材料。
8. 删对象前先 `POST /api/objects/delete-check`（只读）：`all_deletable:false` 时看 `locking_transport` 与 `messages`。

## Agent 运行面与质量门禁

- `POST /api/abap/run` — 跑一段 ABAP（临时 classrun 类，强制新会话，结束即删）。写码后**行为验证**首选。
- `POST /api/tests/aunit` — ABAP Unit（`format`: json / junit4 / raw；`coverage:true` + `include_statements:true` 采覆盖率）。
- `POST /api/atc/run` — ATC 检查（写码后的质量门禁；小类也要 ~60s，放宽 timeout）。每条 finding 带 `quickfixInfo`（豁免申请的 marker）。
- `POST /api/quickfixes/proposals` → `POST /api/quickfixes/apply` — 对 finding 位置取 quickfix 提案并应用（本地 splice + 写管线）。
- `GET|POST /api/atc/findings/{marker}/exemption` — 修不了的 finding 走豁免留痕（`justification` 必填）。
- `GET|POST|PUT|DELETE /api/cts/requests…` — 传输请求建/读/列/改描述/对象增删/释放/删；`GET .../requests/{n}/diff` 评审 diff。
- `GET /api/objects/class/{n}/methods/{m}` · `PUT`（`source` 或 `body` 二选一）— 方法级读写，改一个方法不必重写整类。
- `POST /api/refactoring` — rename / extract_method / change_package × evaluate / preview / execute。
- `POST /api/abap/complete` — ADT 代码补全（proposal / insertion / elementinfo）。
- `POST /api/cloud/check` — Clean Core：API release 状态（prohibited 最高优先）。
- 典型闭环：写码 → `abap/run` 验行为 → `tests/aunit` → `atc/run` → quickfix / 豁免 → 迭代 → `cts/requests` 建单 → `cts/requests/{n}/diff` 自审 → 释放。

## Dump 分析（ST22）

`GET /api/dumps`（列表）→ `GET /api/dumps/grouped`（按错误类型 + 终止程序聚合，给 `latest_key`）→ `GET /api/dumps/{key}/detail`（终止点 + 调用栈）→ `GET /api/programs/{program}/source` 读失败行源码。原始全文走 `/api/adt/runtime/dump/{key}/formatted`。需 ADT 启用。

## 参考文件（按场景查阅）

> 快照时点：网关 **v1.0.0**（skill 0.5.0，含 v1.0.0 后主干的未发布条目）。最新端点一律以 `$CACHE/agents.md` 或 `GET $BASE/agents.md` 为准。

| 场景 | 文件 |
|------|------|
| **实时完整文档（权威来源，优先于下方快照）** | `$HOME/.sap-for-agents/agents.md`（自动更新）或 `GET $BASE/agents.md` |
| 函数与数据面：registry / 交付端口 / 搜索 / 接口 / 文档 / 源码 / DDIC / `/api/rfc` 全字段 / table read+osql / dumps / OpenAPI / health+version / 函数 where-used | [references/gateway_api.md](references/gateway_api.md) |
| ABAP 对象面：创建（描述门禁）/ 全量写 / replace / syntax / 删除 / meta / msag / srvb / 读源 / 方法级读写 / 小端点包 / 包与单对象导出导入 / RAP 生成器 | [references/objects_api.md](references/objects_api.md) |
| 质量与评审面（v1）：能力探测 `/api/caps` / quickfix / ATC 豁免 / 传输 diff / 版本 diff / 删除前检查 / Clean Core / 重构 / 代码补全 | [references/quality_api.md](references/quality_api.md) |
| 生态面：abapGit 仓库六端点（list / add / status / pull / push / delete）、免桥 ADT 面、SAP 侧桥安装、瘦插件安装 / 调用 / 文档 / 卸载 | [references/repos_plugins_api.md](references/repos_plugins_api.md) |
| 运行面与只读导航：abap run / aunit / atc / cts / search / where-used / outline / hierarchy / versions / context / grep / activate+sweep / format / MCP 镜像（48 工具 + 6 prompts） | [references/agentops_api.md](references/agentops_api.md) |
| 远程调试与运行时诊断：断点 / 观察点 / 日志点 / 会话 / 栈 / 变量读写 / 步进 / SAT 跟踪 / 生命周期与限制 | [references/debugger_api.md](references/debugger_api.md) |
| 配置与鉴权：`/api/setup` 引导 / 系统 CRUD / `/api/settings` / `auth.*` 与 `adt.*` / OAuth 授权码 / ADT-only / 多系统 / 命名令牌 / per-system 策略 / 审计日志 / reload+restart | [references/config_api.md](references/config_api.md) |
| 结构化 DDIC 类型（doma / dtel / ttyp）的 ADT XML 模板（实测可创建→激活→删除） | [references/ddic_xml.md](references/ddic_xml.md) |
| 实测经验库（公共基线，append-only） | [references/learned.md](references/learned.md) |

网关自带完整说明书：`GET $BASE/agents.md`（英文，随二进制内嵌）；中文版见仓库 `AGENTS.zh-CN.md`。v0.26 起仓库 README 瘦身，深入章节拆到 `docs/`（英文单语：ARCHITECTURE / CONFIGURATION / DEPLOYMENT / EXAMPLES / PLUGINS / RELEASING；中文：DEBUGGER / MULTI_SYSTEM / SAP_PERMISSIONS / SERVER_MODE / ISSUE-GUIDE）；瘦插件 ABI 见仓库根 `CONTRIBUTING-PLUGINS.md`。发现网关异常（契约不符、真机复现的错误）按 `docs/ISSUE-GUIDE` 取证脱敏后提 issue——agent 是异常的第一发现人。

## 更新本 Skill

skill 源码：https://github.com/Jack-Liang/sap-for-agents-skills —— 改 `SKILL.md` / `references/`、升版本。安装侧：复制安装的重新复制一次 `skills/sap-for-agents/` 即可；软链安装的在本仓库 `git pull` 即自动生效。本仓库只分发文档，不含网关代码。
