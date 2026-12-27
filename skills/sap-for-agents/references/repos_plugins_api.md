# repos_plugins_api.md — abapGit 仓库面与插件生态（v0.26 → v1.0，上游 §16）

三层东西：

- **abapGit 仓库面**（`/api/repos/**`）——把 SAP 包接到 git 仓库：注册 / 列表 / 状态矩阵 / pull / push / 注销（**桥通道**，§1）；v1 另加一组**免桥 ADT 面**（§1b）：注册前预检 / pull 仿真 / staging 清单 / 切分支。
- **插件面**（/api/plugins/**）——内置富插件 `abapgit` 的清单与桥安装/卸载，以及**瘦插件**（`plugins/<name>/` 纯数据包）的安装、调用、读文档。

桥通道两者都经 **SAP 侧持久桥**：本地包 `$SFA_BRIDGE` + RFC FM `Z_SFA_BRIDGE`（类 `ZCL_SFA_ABAPGIT_BRIDGE`），一次请求一次普通 RFC——不建临时对象、不开额外 ADT 会话。v0.26 的 classrun 临时类方案已整体退役（DEVELOPER 会话撞顶根因）。免桥 ADT 面则直接打 abapGit 自带的 `/sap/bc/adt/abapgit/**` ICF 服务，零桥安装。

多系统作用域 `/api/s/{system}/repos/**`、`/api/s/{system}/plugins/**` 全部生效。

## 0. 前置：桥装没装 / abapGit 在不在

```bash
curl http://127.0.0.1:3000/api/systems
# → systems[].abapgit / abapgit_version / bridge（null = 尚未探测）
#   systems[].adt_capabilities.abapgit → 免桥 ADT 面的探测键（false = 该系统 ADT 没暴露 abapgit 集合）
```

- 读端点（list / status）在桥未装时答 `503 BRIDGE_NOT_INSTALLED`——**装桥是写操作**，只读系统不能自装。
- 写端点（add / pull / push / delete）首次调用会 `ensure_installed` 自动装/升级桥；只读系统 `403 READ_ONLY`。
- 显式兜底安装：`POST /api/plugins/abapgit/install`（幂等，版本落后即原地升级，走 admin 写门 + 需 ADT 启用）。
- 桥版本落后：下次写操作自动升级；升级失败 `503 BRIDGE_VERSION_STALE`（附安装提示）。
- 免桥 ADT 面（§1b）**不需要桥**：abapGit 装好 + SICF 激活即用；缺集合 → 能力门 `503 ADT_CAPABILITY_MISSING`。

## 1. 仓库六端点

| 端点 | 桥 op | 读写 | 说明 |
|---|---|---|---|
| `GET /api/repos` | `repo_list` | 读 | 全部 repo + 元数据（`url` / `branch` / `offline` / `dot`） |
| `POST /api/repos` | `repo_add` | 写 | 注册在线 repo（注册即解析分支并首连 refresh） |
| `GET /api/repos/{package}` | `repo_status` | 读 | 状态矩阵（默认只回不 match 的行 + 计数） |
| `POST /api/repos/{package}/pull` | `pull` | 写 | 拉远端全量并反序列化（GUI Pull 语义） |
| `POST /api/repos/{package}/push` | `push` | 写 | stage + 在线 push，**永不 force** |
| `DELETE /api/repos/{package}` | `repo_delete` | 写 | **仅注销** repo，包内对象不动 |
| `POST /api/repos/install-bridge` | — | 写 | 桥自装（与 `POST /api/plugins/abapgit/install` 同一件事的别名） |

响应统一带 `format:"sap-for-agents-repos/1"` 与 `system`。

```bash
# 列表
curl http://127.0.0.1:3000/api/repos
# → {"format":"sap-for-agents-repos/1","repos":[{url,branch,package,offline,dot,…}],"count":1,"system":"a4h"}

# 注册在线 repo（私有仓库注册时就要凭据——分支解析要认证）
curl -X POST http://127.0.0.1:3000/api/repos -H "Content-Type: application/json" \
  -d '{"url":"https://github.com/me/repo.git","package":"$MYREPO",
       "auth":{"type":"basic","user":"me","password":"ghp_xxx"}}'
# → 200 {"ok":true,"key":"…","package":"$MYREPO","url":"…"}
# 同包已有 repo → 409 PACKAGE_OCCUPIED；URL 已装 → 409 REPO_URL_EXISTS

# 状态：默认只回 match=false 行 + 计数；?all=true 全矩阵（2000 行封顶，truncated 标记）
curl 'http://127.0.0.1:3000/api/repos/\$MYREPO?all=true&refresh=true'
# → {"package":"$MYREPO","rows":[{obj_type,obj_name,path,filename,match,lstate,rstate,inactive,packmove}],
#    "counts":{total,changed,added,deleted,inactive,emitted},"truncated":false}

# Pull
curl -X POST 'http://127.0.0.1:3000/api/repos/$MYREPO/pull' -H "Content-Type: application/json" \
  -d '{"auth":{"type":"basic","user":"me","password":"ghp_xxx"}}'
# → {"ok":true,"mode":"pull","package":"$MYREPO","url":"…","log":[…],"log_status":…}

# Push（stage 默认 "changed"；或显式文件清单）
curl -X POST 'http://127.0.0.1:3000/api/repos/$MYREPO/push' -H "Content-Type: application/json" \
  -d '{"message":"agent edit: ZCL_FOO","author":{"name":"agent","email":"agent@example.com"},
       "auth":{"type":"basic","user":"me","password":"ghp_xxx"}}'
# → {"ok":true,"package":"$MYREPO","url":"…","branch":"main","staged":3}

# 注销（对象不动）
curl -X DELETE 'http://127.0.0.1:3000/api/repos/$MYREPO'
# → {"ok":true,"package":"$MYREPO","objects_in_package":12,
#    "semantics":"repo deregistered only; objects in the package are untouched"}
```

### `POST /api/repos` 请求字段

| 字段 | 必填 | 默认 | 说明 |
|---|---|---|---|
| `url` | ✓ | — | git 远端 URL |
| `package` | ✓ | — | 目标 devclass；云 flavor 用 `$` 本地包 |
| `branch` | — | 远端默认分支 | 注册时解析 |
| `name` | — | = `package` | 展示名 |
| `folder_logic` | — | full | `full` / `prefix` |
| `ign_subpkg` | — | false | 忽略子包里的嵌套仓库 |
| `main_lang_only` | — | false | 只取主语言文件 |
| `abap_lang_vers` | — | 空 | 云开发 flavor 常需 `cloudDevelopment`（否则反序列化拒收标准语言代码，激活报 `DD_ABAP_LANG_VERS(013)`） |
| `auth` | — | 无 | per-call 凭据：`{type:"basic",user,password}` 或 `{type:"bearer",token}` |
| `timeout_secs` | — | 120 | git 网络操作超时（普通 RFC 是 60） |

`GET /api/repos/{package}` 查询参数：`all`（true = 全矩阵；默认只回 `match=false`）、`refresh`（true = 先拉远端对齐，走 git 网络）。

`POST .../pull` 请求字段：`lang_version`（覆盖仓库 dot 的 `ABAP_LANGUAGE_VERSION`）、`auth`、`timeout_secs`。

`POST .../push` 请求字段：

| 字段 | 必填 | 说明 |
|---|---|---|
| `message` | ✓ | commit 消息（空 → `400 BRIDGE_BAD_REQUEST`） |
| `auth` | ✓ | **push 永远要认证**，缺 → `401 REPO_AUTH_MISSING` |
| `files` | — | 缺省 = stage logic `"changed"`；或显式清单 `[{path,filename,action:"add"\|"rm"\|"reset"\|"ignore",data_b64?}]` |
| `author` | — | `{name,email}`；缺省回落 committer → 环境变量（`GIT_AUTHOR_*` / `SAP_GIT_*`），全缺 → `400 PUSH_NO_AUTHOR` |
| `committer` | — | `{name,email}`；缺省回落 `author` |
| `timeout_secs` | — | 默认 120 |

### 纪律（踩过就知道疼）

- **凭据 per-call**：`auth` 块注入桥内会话内存 login 表，该次调用结束即清——永不落 SAP 表、网关配置、日志。
- **push 内容级冲突防护**：要 stage 的文件若 `rstate` 非空（上次同步后远端改过）→ `409 PUSH_CONFLICT`（"pull first, then push"）。commit 永远建在真实远端 HEAD 上，绝不 force；没有这道防护，本地版本会静默顶掉远端对同一文件的编辑。
- **DELETE 只注销**：删的是 repo / repo_cs / repo_data 三表行 + 收藏，对象留在包里，`objects_in_package` 显形。要清空自己删对象（abapGit GUI 的 purge 语义网关刻意不暴露）。
- **云 flavor**：repo 注册到 `$` 本地包；`abap_lang_vers:"cloudDevelopment"`（pull 侧是 `lang_version`）。
- **read_only 分级**：GET 面放行（桥未装则 503），写面全 403。`SAP_MODE=runtime` 整面不挂载。`SAP_ABAPGIT_PLUGIN=off` → 整面 `503 PLUGIN_DISABLED`（导出/导入的 `engine=abapgit` 不受影响——那是网关能力，不是插件面）。

## 1b. 免桥 ADT 面（v1.0.0，能力门 `abapgit`）

abapGit 安装后自带的 ADT ICF 服务——**零桥安装、无桥版本管理**。核心六端点（注册 / 状态 / pull / push / 注销）仍走桥通道；这一面补的是注册前预检与 push 前审查。

```bash
# ① 注册前预检：公开/私有 + 分支列表（凭据在 XML body；password 支持 ${VAR} 环境引用）
curl -X POST http://127.0.0.1:3000/api/repos/external-info -H "Content-Type: application/json" \
  -d '{"url":"https://github.com/me/repo.git","auth":{"user":"me","password":"${SFA_GIT_PW}"}}'
# → {"url":"…","access_mode":"PRIVATE","branch_count":3,
#    "branches":[{"name":"main","sha1":"…","is_head":true}, …],
#    "hint":"注册走 POST /api/repos {url, package, branch?}；私有仓库需 auth 块"}

# ② pull 仿真（GUI check 按钮）——零写入
curl -X POST 'http://127.0.0.1:3000/api/repos/$MYREPO/check' -H "Content-Type: application/json" \
  -d '{"auth":{"user":"me","password":"${SFA_GIT_PW}"}}'
# → {"package":"$MYREPO","report":"<将创建/更新/删除的对象与警告，原文>",
#    "note":"pull 仿真零写入——真正的 pull 走 POST /api/repos/{package}/pull（桥通道）"}

# ③ staging 三清单——push 前先看将推什么（GET 无法安全带凭据：查询串 auth 被网关有意忽略）
curl 'http://127.0.0.1:3000/api/repos/$MYREPO/stage'
# → {"package":"$MYREPO","staged":[…],"unstaged":[…],"ignored":[…],
#    "note":"push 前先看这里——本地改了什么（unstaged）、已暂存什么（staged）"}

# ④ 切分支（?create=true 远端不存在则新建）
curl -X POST 'http://127.0.0.1:3000/api/repos/$MYREPO/branch' -H "Content-Type: application/json" \
  -d '{"branch":"feature/x","create":true,"auth":{"user":"me","password":"${SFA_GIT_PW}"}}'
# → {"package":"$MYREPO","branch":"feature/x","created":true,"result":"<原文>",
#    "note":"切换后 pull 会拉新分支内容（POST /api/repos/{package}/pull）；?create=true 时远端不存在则新建"}

# ⑤ 寻址依据：该仓库在 ADT 面的 key / links（check / stage / push 的 href）
curl 'http://127.0.0.1:3000/api/repos/$MYREPO/adt-info'
# → {"package":"$MYREPO","key":"…","url":"…","branch":"main","links":{…},"note":"…"}
```

| 端点 | 方法 | 读/写 | 要点 |
|---|---|---|---|
| `/api/repos/external-info` | POST | 读语义 | 空 URL → `400 REPO_URL_INVALID`；`${VAR}` 展开失败按空处理（上游按私有仓库 401 呈现）。⚠️ 只读部署上仍 `403 READ_ONLY`（见下） |
| `/api/repos/{package}/check` | POST | 读语义（零写入仿真） | 包无 repo → `404 REPO_NOT_FOUND`；ADT 面缺 check link → `REPO_CHECK_LINK_MISSING`。⚠️ 只读部署上仍 `403 READ_ONLY`（见下） |
| `/api/repos/{package}/stage` | GET | 读 | 私有仓库可能因无凭据失败——用桥通道 `GET /api/repos/{package}?refresh=true` 的状态矩阵替代 |
| `/api/repos/{package}/branch` | POST | **写**（read_only 拦） | 空分支名 → `400 REPO_BRANCH_INVALID` |
| `/api/repos/{package}/adt-info` | GET | 读 | 供后续 ADT 面 push 寻址；现阶段 push 仍走桥通道 |

- **check 是仿真不是防护**：`409 PUSH_CONFLICT` 那套「pull first」的内容级冲突防护仍由桥通道的 status（`rstate`）承担——push 前照样看桥通道状态。
- 包 → repo key 映射读自 ADT 面的仓库清单；网关按 devclass 解析，找不到 `404 REPO_NOT_FOUND`。
- 能力门 `abapgit`：A4H 实证无此集合 → `503 ADT_CAPABILITY_MISSING`，属预期降级。
- ⚠️ **只读分级按代码不按注释**：只读守卫对 `/api/repos/**` 非 GET 一律拦，所以 `SAP_READ_ONLY=1` 下 `external-info` / `check` 虽是读语义也会 `403 READ_ONLY`——只读系统上这一面只剩 `stage` / `adt-info` 两个 GET 可用；要看分支清单 / 仿真结果，去可写系统或桥通道状态。

## 2. 插件面

### 枚举与状态

```bash
curl http://127.0.0.1:3000/api/plugins
# → {"format":"sap-for-agents-plugins/1","system":"a4h","count":1,
#    "plugins":[ <内置 abapgit 清单 + "sap":{installed,abapgit_version,bridge_version,up_to_date,embedded_version} > ],
#    "thin_plugins":[{name,version,description,kind:"thin",bridge:{package,fm,protocol},
#                     ops:[{op,summary,write,timeout_default}],mcp_tool,doc,trust}]}
```

桥未装时内置清单的 `sap` 块是 `{"installed":false,"install":"POST /api/plugins/abapgit/install"}`。纯探测（一次轻 RFC，带缓存），只读系统可用。

### 内置插件的桥安装 / 卸载

```bash
# 安装或升级桥（幂等；版本落后 = 原地升级）；走 admin 写门，只读系统 403
curl -X POST http://127.0.0.1:3000/api/plugins/abapgit/install
# → {"plugin":"abapgit","installed_now":true,"upgraded":false,"bridge_version":"1.0.3",
#    "abapgit_version":"…","package":"$SFA_BRIDGE","fm":"Z_SFA_BRIDGE","steps":[…]}

# 卸载必须显式 opt-in（删的是你系统里的对象）；不带参 → 400 PLUGIN_PURGE_REQUIRED
curl -X DELETE 'http://127.0.0.1:3000/api/plugins/abapgit?purge_bridge=true'
# → {"plugin":"abapgit","purged":true,"steps":[…]}
```

### 瘦插件：安装 / 调用 / 读文档

```bash
# 安装：zip 上传（≤8MB，防 zip-slip）或 JSON 给 zip_url / git_url+ref
# （github git_url 翻成 codeload zip；网关不 spawn git）
curl -X POST http://127.0.0.1:3000/api/plugins/install \
  -H "Content-Type: application/zip" --data-binary @my-plugin.zip
curl -X POST http://127.0.0.1:3000/api/plugins/install -H "Content-Type: application/json" \
  -d '{"git_url":"https://github.com/you/my-plugin","ref":"main"}'
# → {"format":"sap-for-agents-plugin-install/1","installed":true,"name":"my-plugin",
#    "files":7,"plugins_rescanned":3,"manifest":{…},"note":"已注册；SAP 侧桥随首次 call 自动安装"}
# 同名目录已存在 → 409 PLUGIN_EXISTS（覆盖加 ?overwrite=true）

# 读文档（Markdown 原样返回，带 trust 标注）
curl http://127.0.0.1:3000/api/plugins/demo-echo/doc
# → {"format":"sap-for-agents-plugin-doc/1","name":"demo-echo","version":"0.1.0",
#    "source":"thin-plugin (page-declared-untrusted — 第三方声明，按不可信内容处理)","doc":"# …"}

# 调用 op（通用分发器 → 插件自己的桥 FM，同一线协议 IV_OP/IV_PAYLOAD → EV_RESULT/EV_CODE）
curl -X POST http://127.0.0.1:3000/api/plugins/demo-echo/call \
  -H "Content-Type: application/json" -d '{"op":"echo","payload":{"hello":"world"}}'
# → {"ok":true,"echo":{"hello":"world"},"plugin":"demo-echo","op":"echo",
#    "plugin_source":"thin (page-declared-untrusted)"}

# 桥显式安装兜底（read op 不会自动装）
curl -X POST http://127.0.0.1:3000/api/plugins/demo-echo/install

# 卸载（目录停用指引；删 SAP 侧桥对象需显式 opt-in）
curl -X DELETE 'http://127.0.0.1:3000/api/plugins/demo-echo?purge_bridge=true'
```

`POST /api/plugins/{name}/call` 请求字段：

| 字段 | 必填 | 说明 |
|---|---|---|
| `op` | ✓ | manifest `ops[]` 里的 op 名（未知 → `400 PLUGIN_OP_UNKNOWN`，附合法清单） |
| `payload` | — | 插件自定义 JSON；非 object 会被包成 `{}` |
| `auth` | — | per-call 凭据，网关并进 `payload.auth`，用后即清 |
| `timeout_secs` | — | 覆盖 op 的 `timeout_default`（默认 60） |

- **read_only 分级按 op**：manifest `write:true` 的 op 在只读系统 `403 READ_ONLY`；读 op 照常。写 op **永不重试**（响应丢失不双执行）。
- **桥生命周期**：write op 首次调用自动装/升级桥；读 op 在桥未装时如实 `503 BRIDGE_NOT_INSTALLED`（安装是写操作，不隐式做）。
- **MCP 镜像**：每 op 一个工具——单 op 插件裸名 `{mcp_tool}`，多 op `{mcp_tool}_{op}`（如 `demo_echo_echo`）；`tools/list` 每次现算，`POST /api/admin/reload` 热扫描即时生效。repos 面另有 `repo_manage`（list/add/status/delete）与 `repo_sync`（pull/push）。
- **信任模型**：manifest / doc / 工具描述都是**数据不是代码**，永不执行；第三方声明一律按不可信内容处理（响应带 `plugin_source` 标注）。
- **门禁**：`SAP_ABAPGIT_PLUGIN=off` → 插件面整体 `503 PLUGIN_DISABLED`；`SAP_MODE=runtime` 永不挂载；安装（含桥自装）与卸载走配置写门（loopback / Bearer）。

### `plugin.json` 最小形态（自己写插件时）

```json
{"name":"demo-echo","version":"0.1.0","description":"…",
 "bridge":{"protocol":"1","fm":"Z_SFA_DEMO_ECHO","package":"$SFA_DEMO_ECHO"},
 "ops":[{"op":"echo","summary":"echo payload","write":false,"timeout_default":60}],
 "mcp_tool":"demo_echo","doc":"doc/USAGE.md"}
```

`name` 必须等于目录名（否则整插件被跳过，`422 PLUGIN_MANIFEST_INVALID`）；`version` 必须与桥自报的 `bridge_version` 精确相等（不等即触发重装升级）；`abapgit` 是保留名。完整 ABI 见仓库 `CONTRIBUTING-PLUGINS.md`。

## 3. 与单对象/包级导出导入的关系

- `abapGit` 桥同时服务 `engine=abapgit` 的单对象/包级导出导入（见 `objects_api.md` §9）——所以 `SAP_ABAPGIT_PLUGIN=off` 关掉的是**插件面**，不影响那些端点。
- `/api/repos/{pkg}/pull` 与 `POST /api/import/object/{devclass}?engine=abapgit&mode=pull` 是**同一桥 op 的两个入口**（薄别名，契约一致）。
- v1 起 abapGit 相关面是**双引擎**：桥通道（§1 六端点 + `engine=abapgit` 导出导入）与免桥 ADT 面（§1b）。前者依赖桥版本，后者依赖系统 ADT 暴露了哪些 abapgit 集合（`/api/caps`）；两面尚未统一，push / pull 短期内仍只有桥通道一个入口。
