# config_api.md — 配置、鉴权与多系统（v0.17 → v1.0）

v1 在「单系统 + 单把 API key」之上加了三件部署侧能力：**命名令牌**（§9）、**per-system 策略护栏**（§10）、**审计日志**（§11）。Agent 侧要会的不是配它们，而是读懂它们造成的 401/403/503。

## 0. 首次启动引导

全新部署（无 `sap_systems.toml`、无 `SAP_*` 连接环境变量）**照样启动监听**，所有碰 SAP 的端点返回 `503 SYSTEM_NOT_CONFIGURED`——这是引导用户的信号。

```bash
curl http://127.0.0.1:3000/api/setup
# → {"configured":false,"writable":true,"fields":[{"name":"ashost","required":"直连形态必填",...}],
#    "example":{...},"connection_forms":{...}}

curl -X POST http://127.0.0.1:3000/api/setup/system -H "Content-Type: application/json" \
  -d '{"name":"a4h","ashost":"vhcala4h","sysnr":"00","client":"001",
       "user":"DEVELOPER","passwd":"${SAP_A4H_PASSWD}"}'
# → {"saved":true,"default":true,"file":"sap_systems.toml",
#    "connection":{"tested":true,"sysid":"A4H","release":"753",...},"systems_count":1}

curl http://127.0.0.1:3000/api/systems
```

- 请求体字段与 `[systems.{name}]` 一一对应（未知键 → 422 拦拼写错误）；负载均衡连接不用 ashost/sysnr，传 `conn: {"MSHOST":"…","R3NAME":"…","GROUP":"…"}`。
- **密码用 `${VAR}` 引用**（连接时从环境变量插值），明文不落对话/日志；`passwd` 永不回显。
- 落盘前**真实试连**：失败 → `502 SETUP_CONNECT_FAILED` / `SETUP_CONNECT_TIMEOUT`，什么都不写。`test:false` 跳过试连（离线预配置）。
- 错误：`409 SETUP_NAME_EXISTS`（换名）、`409 SYSTEM_SYSID_CONFLICT`（两后端共用 SYSID）、`403 SETUP_DISABLED`（`SAP_SETUP=off`）、`403 SETUP_LOCKED`（非回环监听 + 未鉴权，见下「写入门」）。
- 桌面机上未配置启动会自动打开 `/setup` 引导页，页面给一段可复制的交接文字；配置完成后同页即**配置台**（增删改系统 / 切默认 / 一键重启）。

## 1. 运行期系统管理（v0.20，全部热生效）

```bash
curl http://127.0.0.1:3000/api/setup/system/a4h           # 读（密码只给 ref / "已设置"）
curl -X PUT http://127.0.0.1:3000/api/setup/system/a4h \
  -H "Content-Type: application/json" -d '{"passwd":"${SAP_A4H_PASSWD2}"}'   # 半更新
curl -X DELETE http://127.0.0.1:3000/api/setup/system/a4h  # 热卸载；删默认系统自动提升剩余第一个
curl -X DELETE 'http://127.0.0.1:3000/api/setup/system/a4h?force=true'      # 删最后一个需 force
curl -X PUT http://127.0.0.1:3000/api/setup/default \
  -H "Content-Type: application/json" -d '{"name":"a4h"}'   # 切默认（无前缀路径改打它）
```

- **不支持改名**（名字是 URL 段 + toml 键 + 审计/注册表引用的三重标识）——删了重建。
- 每次写入原地更新 `sap_systems.toml`；文件始终是唯一事实源，重启后集合不变。
- 旧池由在途请求自然排空，新句柄接管。

## 2. 运行期网关设置（v0.20，`sap_gateway.toml`）

```bash
curl http://127.0.0.1:3000/api/settings
# → {"hot":{...每项带 source: default|env|file...},"apply_on_system_rebuild":{...},
#    "apply_on_restart":{...},"file":"sap_gateway.toml"}

curl -X PUT http://127.0.0.1:3000/api/settings -H "Content-Type: application/json" \
  -d '{"request_timeout_secs":120,"rate_limit_rps":10,"read_only":true}'
# → {"saved":true,"applied":[...],...}
```

三层语义：

- **hot**（下一请求即生效 + 落盘）：`request_timeout_secs`、`rate_limit_rps`（0 = 不限）、`read_only`（与各系统开关取 OR）、`api_key`（值不回显；`""` 关闭鉴权）、`drain_secs`、`update_check`、`lang`。
- **apply_on_system_rebuild**（只影响之后新建/编辑的系统）：`pool_size`、`pool_idle_validate_secs`、`adt_base_url`；改运行中的系统用 `PUT /api/setup/system/{name}`。
- **apply_on_restart**：`listen_addr`、`mode`、`systems_file`、`registry_file`。

优先级 **文件 > env > 默认**；`sap_gateway.toml` 为 0600（存 API key 明文）。⚠️ 改 `api_key` 后**下一个请求**（含你自己的）就要带新 token，小心自锁。

### 纯 env 开关：`SAP_ABAPGIT_PLUGIN`（v0.26）

`SAP_ABAPGIT_PLUGIN=off`（也认 `0` / `false` / `no`，大小写不敏感）→ 关掉**插件面**：`/api/repos/**` 与 `/api/plugins/**`（含桥安装/卸载）整体 `503 PLUGIN_DISABLED`。**不受影响**的是 `engine=abapgit` 的单对象/包级导出导入——那是网关自带能力，不属于插件面。只在启动时读，改后需重启。

## 3. 写入门（admin gate）

配置类写入（`/api/setup/**`、`/api/settings`、`/api/admin/*`、`/api/users`）共用一道门：**未鉴权部署仅本机回环可写**（Host 头也须回环——防 DNS rebinding），否则 `403 SETUP_LOCKED`；远程写入请设 `SAP_API_KEY` 走 Bearer。`SAP_SETUP=force` 可显式放开。v1 起**配置面是 admin 专属**：write / read 角色的令牌打这里一律 `403 PERMISSION_DENIED`（message 写「令牌角色 X 不足以执行此操作（需要 admin）」）。

## 4. SAP 侧登录方式（v0.21，破坏性变更）

鉴权收敛到每系统 **`auth` 块**：主通道互斥四选一（basic / sso2 / plugin / oauth，装载期强制"恰一"）+ 可选 `snc` 叠加。密码/票据支持 `${VAR}`。

```toml
[systems.prd]
ashost = "…"
sysnr  = "00"
client = "001"

[systems.prd.auth.basic]        # ① 用户名密码
user   = "DEVELOPER"
passwd = "${SAP_PASSWD}"

# [systems.prd.auth.sso2]       # ② SAP 登录票据
# ticket = "${SAP_SSO2_TICKET}"

# [systems.prd.auth.plugin]     # ③ 外部插件（仅 ADT 通道，强制绝对路径）
# command = "/usr/local/bin/sap-auth-helper"
# params = { tenant = "a4h" }
# cache_secs = 300

# [systems.prd.auth.oauth]      # ④ OAuth（BTP 场景请放 adt.auth，系统级会被拒）
# token_url = "https://…/oauth/token"
# client_id = "sb-…"
# client_secret = "${SAP_BTP_SECRET}"

# [systems.prd.auth.snc]        # 可选叠加层
# qop = "8"
# partnername = "p:CN=A4H"
# lib = "gsskrb5"
```

ADT 通道独立 **`adt` 块**（`base_url` 缺省 `http://<ashost>:50000`，空串 = 禁用；`tls` 走 mTLS；`auth` 覆盖缺省 = 继承系统级，给出 = 整体替换）：

```toml
[systems.prd.adt]
base_url = "https://host:44300"

[systems.prd.adt.tls]
cert = "/etc/sap/client.pem"    # key / ca 可选；加密私钥拒收

[systems.prd.adt.auth.basic]    # 生产 ADT 走独立账号
user = "adt_account"
passwd = "${SAP_PRD_ADT_PASSWD}"
```

- ⚠️ **平铺字段全部移除**（`user` / `passwd` / `mysapsso2` / `snc_*` / `adt_user` / `adt_passwd` / `adt_cert`…）→ 迁到 `auth.*` / `adt.*`。`conn` 里出现鉴权键会在装载期被拒。
- `GET /api/systems` 回显每系统 `auth`：`basic|sso2|plugin|oauth`（可 `+snc`）。
- `.env` 单系统路径不变（`SAP_USER`/`SAP_PASSWD` → basic；`SAP_ADT_USER`/`SAP_ADT_PASSWD` 仅在与连接凭据不同时生效）。

## 5. OAuth authorization_code（v0.23，BTP trial）

broker 客户端只给 `client_credentials`，而 trial ABAP 系统**拒收**无用户身份的 token（401 "Anmeldung fehlgeschlagen"）。两条路：

- **password grant**（最简）：oauth 块加 `user` + `passwd`。探针：dummy 密码报 *"User authentication failed"*（而非 *"unauthorized_client"*）= grant 放行。
- **浏览器授权**（通吃）：

```toml
[systems.btp.adt.auth.oauth]
token_url     = "https://<tenant>.authentication.ap21.hana.ondemand.com/oauth/token"
client_id     = "sb-…"
client_secret = "${SAP_BTP_SECRET}"
grant         = "authorization_code"
```

```bash
# 1) 起流 → 拿 authorize URL（202，state 10min 单次有效）
curl -X POST http://127.0.0.1:3000/api/setup/system/btp/authorize
# → {"authorize_url":"https://…/oauth/authorize?…","redirect_uri":"http://localhost:3000/oauth/callback",
#    "state":"…","expires_in_secs":600}

# 2) 浏览器打开 authorize_url 用 BTP 账号登录 → 回调 /oauth/callback 落盘 refresh token 并热注入
#    网关在远程主机（回调不可达）？从浏览器地址栏复制 ?code= 手工补完：
curl -X POST http://127.0.0.1:3000/api/setup/system/btp/authorize \
  -H "Content-Type: application/json" -d '{"code":"<粘贴>"}'

# 3) 确认
curl http://127.0.0.1:3000/api/setup/system/btp
# → "oauth": {"grant":"authorization_code","authorized":true,"user":"…"}
```

- refresh token 存 `sap_oauth_state.json`（`SAP_OAUTH_STATE_FILE`，0600），重启不丢；配置台对这类系统显示 **Authorize** 按钮。
- refresh 失败**快速报错** `ADT_OAUTH_REAUTH`，绝不静默回落到无用户 token；重跑授权流即可。
- redirect 缺省 `http://localhost:<port>/oauth/callback`（XSUAA 未配 `redirect-uris` 时只放行 localhost）→ **浏览器须与网关同机**；`redirect_uri` 可覆盖。

## 6. ADT-only 系统（v0.23，BTP / ABAP Cloud）

无 RFC 坐标（`ashost`/`sysnr`/`conn` 全省）+ `adt` 块带 `base_url` + `auth`：

```toml
[systems.btp]
# 不写 ashost / sysnr / conn——BTP 没有 RFC

[systems.btp.adt]
base_url = "https://1bc3fa3b-….abap.ap21.hana.ondemand.com"

[systems.btp.adt.auth.oauth]
token_url = "https://<tenant>.authentication.ap21.hana.ondemand.com/oauth/token"
client_id = "sb-…"
client_secret = "${SAP_BTP_SECRET}"
grant = "authorization_code"
```

- `/api/systems` 回显 `auth:"adt-only"`；就绪探针（`/ready`、配置台「测试」、60s 探测）改打 **ADT discovery** 而非 `RFC_PING`。
- RFC 侧端点入口直接拒绝：**`400 RFC_NOT_AVAILABLE`**（不是超时）。
- 可用面：`/api/s/{name}/adt/**`、`/dumps/**`、`/tests/**`、`/atc/**`、`/objects/**`、`/abap/run`、`/table/osql`。

## 7. 多系统

- 不写前缀 = **默认系统**；作用域形态 `/api/s/{system}/...`（`/ready` 特判映射到 `/api/s/{system}/ready`）。
- 会话第一步 `GET /api/systems`：`name` / `default` / `read_only` / `auth` / `adt` / `sysid` / `quarantined` / `needs_reauth` / `auth_failed`（v0.28：RFC 连续登录失败后探测转金丝雀，防把账号锁死）/ `connected` / `connect_error`（60s 周期探测）/ `abapgit` / `abapgit_version` / `bridge`，v1 另带 **`adt_capabilities`**（14 项命名能力表，见 `quality_api.md` §0）与 **`platform`**（`cloud` | `onprem`）——`null` = 尚未探测，后台补探后下轮刷新即有。一次调用就能决定本会话能用哪些 v1 端点。
- `needs_reauth:true`（v0.25）= 该 ADT-only OAuth 系统的 refresh token 已被 XSUAA 拒收，周期探测转**静默**（不再刷失败日志），业务调用照常报错；恢复方式是重新授权 `POST /api/setup/system/{name}/authorize`——回调成功即自动复位该标记。
- **SAP 连不上网关照样启动**（v0.19 全惰性连接）：`connected:false` + `connect_error`，`/ready` 503（供 LB 摘流），不可达系统的业务调用 → `503 SYSTEM_UNREACHABLE`。恢复全自动；只有配置形状错误（toml 语法、缺默认系统）会中止启动。
- **探针退避**（v0.25）：连续失败超过 3 次（即第 4 次起）按指数退避重探——每多失败一次 ×2，封顶 ×10（60s 间隔下最长约 10 分钟一轮），长宕系统不再每分钟刷一整块 RFC 错误日志；业务调用不受影响（一律按需建连）。`POST /api/admin/reload` 会立即探测并复位退避。
- 平坦交付端口按条目记录的 `system` 路由 → 显式作用域不符 `409 SYSTEM_MISMATCH`。
- 同一后端不同 `client` 完全支持（各条目独立池 / ADT / 注册表命名空间）；**不同后端共用 SYSID** 会被隔离（`503 SYSTEM_SYSID_CONFLICT`）——SDK 描述符缓存按 SYSID 分区。
- **SAP 端改了 RFC 接口** → 三层缓存（连接级函数组、SYSID 级 SDK 描述符、网关函数名元数据）→ `POST /api/admin/reload` 三层一起作废（可选 `{"func_names":["Z_FOO"]}` 点名）。作用域形式 `POST /api/s/{system}/admin/reload`。

## 8. 进程级重启

```bash
curl -X POST http://127.0.0.1:3000/api/admin/restart      # 202；SAP_DRAIN_SECS（默认 5s）后 exit(0)
```

- 调用串法：POST → 202 → 轮询 `/ready`（503 + `Retry-After` → 200）→ 恢复。
- **必须有 supervisor**（`start.sh` 守护循环 / launchd KeepAlive / systemd Restart=always / docker `--restart`）才会自己回来；裸 `exec` 启动的进程退出后不会回来。
- `SIGTERM`/`SIGINT` 走同一排空路径，普通 `kill` 不会甩 `ECONNREFUSED`。
- `reload` 不重启进程、不重读 `.env` / `sap_systems.toml`；改这两者用 `restart`。

## 9. 命名令牌与角色（v1.0.0）

一把 `SAP_API_KEY` 之外，部署方可发**多把命名令牌**，每把带角色、系统白名单、有效期。文件 `sap_users.toml`（`SAP_USERS_FILE`，存在即加载）：

```toml
[[tokens]]
name    = "ci-bot"
token   = "${SAP_CI_TOKEN}"      # 支持 ${VAR} 环境插值；写明文会启动告警
role    = "write"                # admin | write | read
systems = ["a4h", "prd"]         # 可选：允许的系统名白名单
expires = "2027-01-01"           # 可选：过期日（yyyy-MM-dd，UTC）；过期即视同无效令牌
```

**身份解析优先级**：`SAP_API_KEY` 匹配 → 匿名 admin（name `api-key`，完全向后兼容）→ 令牌表精确匹配且未过期 → **未配置任何鉴权 + 回环请求** → 匿名 admin → 其余 `401`。`/api/version` 的 `capabilities.auth` 在「设了 `SAP_API_KEY` **或** 令牌表非空」时为 true。

| 角色 | 能做什么 |
|---|---|
| `admin` | 全部（含配置面 setup / settings / admin / users） |
| `write` | SAP 对象面写 + 执行面 + 调试写 + repos 写；**配置面拒绝** |
| `read` | `GET` / `HEAD` + `/mcp` + 两个只读 POST（`delete-check` / `validate`）；其他 `POST` 拒绝 |

- 配置面路径：`/api/setup*`、`/api/settings`、`/api/admin`、`/api/users*`——非 admin → `403 PERMISSION_DENIED`。
- `systems` 白名单在 SAP 提取器里二次校验：令牌只许碰清单内的系统，越界 `403 TOKEN_SYSTEM_FORBIDDEN`（message 列出允许清单）。
- **MCP 对所有已认证角色开放**——read 角色连上后，写工具在工具内部仍会被 read_only / policy 门拦下（工具级角色细化是 1.1 项）。
- 管理（admin）：`GET /api/users`（token 打码 `前4位…(长度)`）· `POST /api/users {name, token, role, systems?, expires?}`（文件原子追加 + 热载，原值不再回传）· `DELETE /api/users/{name}`。错误：`400 TOKEN_NAME_INVALID` / `TOKEN_ROLE_INVALID` / `TOKEN_VALUE_REQUIRED`、`409 TOKEN_NAME_EXISTS`、`404 TOKEN_NOT_FOUND`、文件问题 `USERS_FILE_UNREADABLE` / `USERS_FILE_MALFORMED` / `USERS_FILE_UNWRITABLE`。
- **Agent 侧纪律**：令牌原值只从环境变量来，不写进对话、不进代码；拿到 401/403 先对照上表想「这把令牌的角色 / 系统范围够不够」，再想别的。

## 10. per-system 策略护栏（v1.0.0）

部署方在 `sap_systems.toml` 里给单个系统加 `[systems.x.policy]`，**服务端共享层强制**——REST、MCP 工具、`abap/run`、repos 全部过门，不依赖调用方自律：

```toml
[systems.prd.policy]
read_only          = true              # 正交于系统级 read_only（集中声明）
allowed_packages   = ["Z*", "$*"]      # 写目标包白名单（closed list——设了就只许这些）
denied_tables      = ["PA*", "USR02"]  # 表黑名单：table/read + osql 的 FROM/JOIN + abap/run 与写源码的文本扫描
allowed_tables     = ["SFLIGHT*"]      # 表白名单：设了则不在名单内的一律拒（优先于黑名单）
allowed_transports = ["A4HK*"]         # 传输号白名单：写端点的 transport 参数
allow_free_sql     = true              # /api/table/osql 开关——默认 false！
```

- 违规 → `403 POLICY_DENIED`，message 末尾带 `[gate=<名>]`（`allowed_packages` / `denied_tables` / `allowed_tables` / `allowed_transports` / `allow_free_sql`）——照 gate 名改请求，别重试。
- 通配 `*` / `?`，大小写不敏感（SAP 对象名惯例）。
- `allowed_packages`：对象的包经 TADIR 解析（memo 10 分钟）；**解析不出包的写一律拒**（新建对象先确认包在名单里，`$TMP` 记得写 `"$*"`）。
- `allowed_transports`：**不带 `transport` 的本地写不走此门**；带了就必须命中。CTS 对象增删同样过门。
- `allow_free_sql`：⚠️ **默认 false**——只要设了 policy 块却没显式开它，`/api/table/osql` 就被拒（`[gate=allow_free_sql]`）。要用 osql 得部署方显式放开；没设 policy 块的系统不受影响。被拒时改走 `POST /api/table/read`（带 WHERE 预检）。
- 文本扫描是 best-effort：动态 SQL（`(lv_sql)` 形态）不可见，是已知边界，别指望它兜底。

## 11. 审计日志（v1.0.0）

`SAP_AUDIT_FILE=/path/audit.jsonl` 开启——**全部 `/api` 调用**每调用一行 JSON：`{ts, method, path, query, system, status, duration_ms, ip, caller?, mcp_tool?, args?}`。`caller` 是令牌名（未鉴权本地模式缺省）；MCP 工具调用附 `mcp_tool` + `args`，键名含 pass / secret / token / authorization / cookie 的值打码 `[REDACTED]`，超长字符串截断。写失败只 stderr 警告一次、**永不中断调用**。

- `SAP_AUDIT_EXCLUDE=/api/settings,/api/audit`：逗号分隔的路径**前缀**排除表（段级精确：`/api/audit` 排除 `/api/audit` 与 `/api/audit/x`，不误伤 `/api/auditory`）——把高频观察类噪音（配置台轮询、审计自读）排除，留真正的写与敏感读。进程环境变量，改后重启生效。
- `GET /api/audit?limit=&tool=&path=&status=`：尾读最近 512 KB，**新→旧**；`limit` 默认 100、上限 1000；`tool` / `path` 子串过滤，`status` 精确。未开启 → `503 AUDIT_NOT_ENABLED`。
- `/logs`：浏览器里的审计日志页（双语）。
- 追加式写、按路径轮转安全（rename 后下次调用自动新建）。
- **用法**：出了问题先 `GET /api/audit?path=/api/objects&status=403` 看谁在什么时候被什么门拦了——比猜快。
