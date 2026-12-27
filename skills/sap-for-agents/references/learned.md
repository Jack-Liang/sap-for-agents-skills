# learned.md — 实测经验库（append-only）

本文件是**公共基线**，随 skill 分发，只放"任何部署都可能踩到"的通用经验。
**个人/环境相关**的踩坑（具体系统、特定补丁级、一次性事故）写到
`$HOME/.sap-for-agents/learned.md`（可用 `SAP_SKILL_CACHE` 覆盖该目录）——那份不随 skill 更新丢失，且优先级高于本文件。

## 用法

- 开工先读本文件 + `$CACHE/learned.md`（存在的话），实战经验**优先于** references 里的通用描述。
- 追加规则：**只在文件末尾追加**，不修改/删除已有条目；一条记录讲清「场景 → 现象 → 判据 → 修法」。
- 只写在文档里而不落地的坑，下一版仍会踩；确认是普遍问题时，提 PR 进本文件。

## 记录格式

```markdown
## YYYY-MM-DD 一句话标题
- 场景：哪个端点 / 什么对象 / 什么系统组合
- 现象：报错原文或异常响应（保留 error.key / HTTP 码）
- 判据：怎么区分于相似问题（不要只写"看起来像"）
- 修法：可复制的请求或操作步骤
```

---

<!-- 以下为基线条目，按时间追加 -->

## 2026-12-24 v1 起建对象漏描述直接 400（描述门禁）
- 场景：网关 v1.0.0+，任何 `create` / `PUT .../source` 带 `create:true` / `replace` 建新对象（prog / class / intf / func / tabl / cds …），非 `$TMP` 包
- 现象：`400 CREATE_DESC_REQUIRED`（没传 description）或 `400 CREATE_DESC_NAME_ONLY`（description 照抄对象名）；tabl / stru / cds 另有 `400 DDL_LABEL_REQUIRED`；class / intf 另有 `400 METHOD_DOC_REQUIRED`（响应列方法名清单）
- 判据：错误 key 就是判据——这是门禁不是 ADT 拒绝（ADT 拒绝走 `activated.problems[]` 或 `ADT_*`）。v0.27 及之前的写入现在会被拦，属升级行为变化，不是系统故障
- 修法：`description` 写业务含义（「销售订单头」而非 `ZTAB_SO_HEAD`）；DDL 头部加 `@EndUserText.label: '…'`；public 区每个 `METHODS` / `CLASS-METHODS` 独立声明正上方加 `"! <p class="shorttext">…</p>`。写后 `GET .../meta` 看 `description` 非 null 才算落上；`$TMP` + 空放行并回落对象名（响应 `description_defaulted:true`）

## 2026-12-24 方法级 `description` 补不上：逗号列表形态的声明
- 场景：`PUT /api/objects/class/{name}/methods/{m}` 带 `description` 字段
- 现象：`400 METHOD_DECLARATION_NOT_FOUND`
- 判据：方法体本身存在（GET 同一方法正常），只是声明长这样 `METHODS: m1, m2`——网关只认独立 `METHODS m` 行，找不到就不写，不会猜
- 修法：先把声明拆成独立行（`METHODS m1. METHODS m2.`，可经全源码 `PUT .../source`），再调方法级 PUT；或直接在全源码写入时顺手加 ABAP Doc

## 2026-12-24 只读部署上「只读语义」的 POST 也被拦
- 场景：`SAP_READ_ONLY=1`（或 `PUT /api/settings` 全局只读）的系统上调 `POST /api/objects/validate` / `.../delete-check` / `POST /api/repos/external-info` / `.../check`
- 现象：`403 READ_ONLY`（message「只读模式已启用…写端点被禁用」）
- 判据：这些端点本身零写入、令牌 `read` 角色在可写系统上都能调——被拦只因只读守卫是 fail-closed 的路径规则：`/api/objects/**` 的 POST 只放行 `syntax` / `grep`，`/api/repos/**` 非 GET 一律拦。网关注释里写「放行」的以代码为准
- 修法：没有绕法——这是守卫粒度问题。只读系统上跳过建前校验 / 删除前检查，改到可写系统执行，或在报告里注明「该检查在只读部署不可用」

## 2026-12-24 v1 新端点一上来就 503：能力门，不是故障
- 场景：老系统（7.52 / 部分 trial）上调 quickfix / 重构 / logpoints / traces / RAP 生成器 / 免桥 abapGit 面 / cloud check
- 现象：`503 ADT_CAPABILITY_MISSING`，message 点名缺失的 discovery 集合（如 `dlp`、`abapgit`）
- 判据：`GET /api/caps` 对应键为 false。与 `503 BRIDGE_NOT_INSTALLED`（装桥即解）、`503 PLUGIN_DISABLED`（开关）是三件事
- 修法：别重试、别换参数。会话开头先 `GET /api/caps`，缺的能力直接从工具单里划掉，改用基础端点完成或告知用户该系统不支持。A4H trial 实证：无 `abapgit` 集合，`dlp` 创建被 ICM 500 拒——都是预期降级

## 2026-12-24 设了 `[systems.x.policy]` 后 `/api/table/osql` 全被拒
- 场景：给某系统加了策略块（如只配 `allowed_packages`），随后 ADT 自由 SQL 全部失败
- 现象：`403 POLICY_DENIED`，message 带 `[gate=allow_free_sql]`
- 判据：policy 块一旦存在，未显式写出的门取默认值——`allow_free_sql` 默认 **false**。网关内部固定 SQL（where-used CROSS 读、ENLFDIR 兜底）不走这道门，所以那些端点正常、只有 agent 发起的 osql 被拒
- 修法：确实要用 osql 就在块里显式 `allow_free_sql = true`；否则改 `POST /api/table/read`。同理 `denied_tables` / `allowed_tables` 对读表 + osql + 源码扫描同时生效，通配 `*` / `?` 不分大小写

## 2026-12-24 审计日志 90% 是 UI 轮询；Git Bash 下 `SAP_AUDIT_EXCLUDE` 不生效
- 场景：开了 `SAP_AUDIT_FILE`，`/logs` 或 `GET /api/audit` 里全是 `/api/settings`、`/api/systems`、`/api/audit` 自身
- 现象：业务调用被观察者噪音淹没
- 判据：这些是网关 UI 的轮询（状态引擎 10–30s 一拍），不是业务流量
- 修法：部署侧 `SAP_AUDIT_EXCLUDE=/api/settings,/api/setup,/api/systems,/api/audit`（逗号分隔**路径前缀**，段边界匹配，`/api/auditory` 不会误伤；改后需重启）。查看侧 `/logs` 页有「隐藏 UI 轮询」开关。⚠️ Windows Git Bash 启动：MSYS 会把以 `/` 开头的 env 值改写成 `C:/Program Files/Git/api/...`，前缀永不匹配——加 `MSYS2_ENV_CONV_EXCL=SAP_AUDIT_EXCLUDE`；`/api/audit?tool=` 过滤出 MCP 调用（那是审计的核心对象，别排除）

## 2026-12-24 版本 diff 在无历史的 trial 上出不来
- 场景：`GET /api/objects/{type}/{name}/diff`（缺省 to=最新、from=次新；`from` / `to` 可给版本号 / 传输号子串 / 数字索引）
- 现象：`DIFF_NEEDS_TWO_VERSIONS`（库内不足两版）或 `DIFF_SAME_VERSION`（两版同号）
- 判据：A4H 等 trial 的版本库（VRM）没有历史——对象确实只有一个版本，这是数据事实不是端点坏了；同一端点在有历史的开发系统上正常
- 修法：没有历史就没有 diff。跨系统对比改走 `GET /api/compare/source?object=&systems=a,b`（活动版源码逐行 diff）；需要历史时先 `GET .../versions` 看有几版再决定

## 2026-12-27 func 的 meta 说 `exists:false` 但对象明明在
- 场景：网关 < 未发布修复版，`GET /api/objects/func/{name}/meta`（不带 `?group=`）对普通业务 FM / 写到一半的壳函数
- 现象：`exists:false`，甚至 404——而 SE37 / ADT 都能打开
- 判据：组自动反解此前只走 `RFC_FUNCTION_SEARCH`，它**只列 remote-callable FM**（`REUSE_ALV_GRID_DISPLAY` 这种非 remote 标准函数同样搜不到）。remote FM 不受影响
- 修法：显式带 `?group=`（完全跳过反解）；或升级到带 ENLFDIR 兜底的版本（RFC 搜索不命中时落 FM→AREA 映射，`exists` 对全部 FM 准确）

## 2026-12-27 函数 where-used 恒 0：先看 `channel`
- 场景：`GET /api/functions/{name}/where-used`（或 MCP `where_used`）
- 现象：`count:0` + note
- 判据：看响应 `channel`——`rfc_environment` 说明走了回退通道（ADT 不可用或 CROSS 读失败），那是**出向**环境引擎，回答不了「谁用了它」，恒 0 不代表没人用；`cross_osql` 下的 0 才接近「真无人用 / 索引未覆盖」
- 修法：`rfc_environment` 下换 ADT 可用的作用域重试（`/api/s/{adt-system}/functions/{name}/where-used`）；仍为 0 用 `POST /api/objects/grep` 全文搜调用方兜底。条目可能带 `index_user` / `index_date`（索引刷新者 / 日期，yyyyMMdd），日期很旧就说明索引陈旧

## 2026-12-27 只读系统上 REST `quickfixes/apply` 不会被拦（网关缺口）
- 场景：`SAP_READ_ONLY=1` 的系统上，ATC finding 带 `quickfixInfo`，顺手调了 `POST /api/quickfixes/apply`
- 现象：**200**，源码真的被改写并激活——没有 `403 READ_ONLY`
- 判据：只读守卫按路径拦（`/api/objects/**`、`/api/cts/**`、`/api/repos/**` …），`/api/quickfixes/` 不在覆盖面内，handler 也没补检查；MCP 的 `quickfix_apply` 工具另有内联拦截，所以同一动作 MCP 拦、REST 放
- 修法：这是网关 v1.0.0 的缺口（截至本快照未修），skill 层的纪律是：只读系统上只做 `quickfixes/proposals`，**不调** `apply`；要应用去可写系统。类似的通道差异还有观察点——REST 放行、MCP `watchpoint_manage` 拦——只读系统上要设观察点走 REST
