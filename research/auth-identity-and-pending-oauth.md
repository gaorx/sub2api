# Auth Identity 与 Pending OAuth 调研

## 1. 为什么这块值得单独成文

Sub2API 的认证系统并不是“用户表 + 第三方 OAuth 回调”这么简单。

后端已经把“登录身份”“渠道身份”“待完成 OAuth 会话”“资料采纳决策”拆成了独立模型，并且专门处理了：

- 同一用户多个登录来源
- WeChat 这类 canonical subject 与 channel subject 不同的场景
- OAuth 登录后还没决定“绑定已有账号还是创建新账号”的中间态
- 浏览器绑定、防重放、一次性完成码
- 管理员手工绑定 canonical identity / channel identity

这一整套机制已经是一个独立子系统。

## 2. 核心数据模型

### 2.1 `auth_identities`

定义见 [backend/ent/schema/auth_identity.go](/Users/gaorx/Works/my/sub2api/backend/ent/schema/auth_identity.go:1)。

这是“规范化后的登录身份”。

关键字段：

- `user_id`
- `provider_type`
- `provider_key`
- `provider_subject`
- `verified_at`
- `issuer`
- `metadata`

唯一索引是：

- `(provider_type, provider_key, provider_subject)`

含义是：

- 一个外部身份只能归属一个本地用户
- `provider_key` 不只是平台名，也可能承载同平台下的实例或渠道区分
- `metadata` 保存 email、username、display_name、avatar_url 等辅助资料

### 2.2 `auth_identity_channels`

定义见 [backend/ent/schema/auth_identity_channel.go](/Users/gaorx/Works/my/sub2api/backend/ent/schema/auth_identity_channel.go:1)。

这是“渠道级身份别名层”。

关键字段：

- `identity_id`
- `provider_type`
- `provider_key`
- `channel`
- `channel_app_id`
- `channel_subject`
- `metadata`

唯一索引是：

- `(provider_type, provider_key, channel, channel_app_id, channel_subject)`

它解决的问题是：

- canonical identity 和某具体渠道回调里的 subject 可能不是同一个值
- 尤其是 WeChat，会存在 unionid / openid / appid 维度的多重身份映射

所以系统不是只认一套 subject，而是允许 canonical identity 再挂多套 channel alias。

### 2.3 `pending_auth_sessions`

定义见 [backend/ent/schema/pending_auth_session.go](/Users/gaorx/Works/my/sub2api/backend/ent/schema/pending_auth_session.go:1)。

这是“OAuth 回调成功后，但本地账号决策还没落定”的短生命周期会话。

关键字段：

- `session_token`
- `intent`
- `provider_type/provider_key/provider_subject`
- `target_user_id`
- `redirect_to`
- `resolved_email`
- `registration_password_hash`
- `upstream_identity_claims`
- `local_flow_state`
- `browser_session_key`
- `completion_code_hash`
- `completion_code_expires_at`
- `email_verified_at`
- `password_verified_at`
- `totp_verified_at`
- `expires_at`
- `consumed_at`

`intent` 当前支持：

- `login`
- `bind_current_user`
- `adopt_existing_user_by_email`

这说明 pending session 不只是“临时 OAuth token”，而是承载整个本地化决策状态机。

### 2.4 `identity_adoption_decisions`

定义见 [backend/ent/schema/identity_adoption_decision.go](/Users/gaorx/Works/my/sub2api/backend/ent/schema/identity_adoption_decision.go:1)。

这是“是否采纳上游资料”的一次性决定。

关键字段：

- `pending_auth_session_id`
- `identity_id`
- `adopt_display_name`
- `adopt_avatar`
- `decided_at`

这层设计很细，说明系统把“身份绑定”和“资料覆盖”刻意分离了。

## 3. 路由与入口面

认证入口注册在 [backend/internal/server/routes/auth.go](/Users/gaorx/Works/my/sub2api/backend/internal/server/routes/auth.go:1)。

除了常规注册/登录/刷新 token 外，OAuth 相关入口非常多：

- `GET /api/v1/auth/oauth/github/start`
- `GET /api/v1/auth/oauth/github/callback`
- `GET /api/v1/auth/oauth/google/start`
- `GET /api/v1/auth/oauth/google/callback`
- `GET /api/v1/auth/oauth/linuxdo/start`
- `GET /api/v1/auth/oauth/linuxdo/callback`
- `GET /api/v1/auth/oauth/wechat/start`
- `GET /api/v1/auth/oauth/wechat/callback`
- `GET /api/v1/auth/oauth/oidc/start`
- `GET /api/v1/auth/oauth/oidc/callback`

Pending OAuth 补全入口：

- `POST /api/v1/auth/oauth/pending/exchange`
- `POST /api/v1/auth/oauth/pending/send-verify-code`
- `POST /api/v1/auth/oauth/pending/create-account`
- `POST /api/v1/auth/oauth/pending/bind-login`

说明 OAuth 并不是“回调里直接发 token”，而是很多场景都会进入 pending flow。

## 4. Pending OAuth 的基本形态

主要逻辑在 [backend/internal/handler/auth_oauth_pending_flow.go](/Users/gaorx/Works/my/sub2api/backend/internal/handler/auth_oauth_pending_flow.go:1)。

这个文件做了几件关键事：

- 维护两个 cookie
  - `oauth_pending_browser_session`
  - `oauth_pending_session`
- 创建 pending session
- 从 pending session 里恢复“前端下一步该做什么”
- 根据用户选择执行：
  - 绑定现有账号
  - 新建账号
  - 仅采纳资料
- 在成功后消费 session，保证一次性

这其实是“后端驱动的 OAuth 补完工作流”。

## 5. Cookie 与浏览器绑定

pending flow 使用两类 cookie：

- 浏览器会话 cookie：绑定当前浏览器
- pending session cookie：定位数据库里的 pending session

对应常量在 [backend/internal/handler/auth_oauth_pending_flow.go](/Users/gaorx/Works/my/sub2api/backend/internal/handler/auth_oauth_pending_flow.go:1)：

- `oauth_pending_browser_session`
- `oauth_pending_session`

作用：

- 防止用户把同一个 pending token 拿到别的浏览器完成
- 减少 CSRF / replay 风险
- 允许后端在“前端继续步骤”之前保留安全上下文

`AuthPendingIdentityService` 里也明确校验：

- session 是否过期
- 是否已消费
- browser session key 是否匹配

对应错误包括：

- `PENDING_AUTH_SESSION_NOT_FOUND`
- `PENDING_AUTH_SESSION_EXPIRED`
- `PENDING_AUTH_SESSION_CONSUMED`
- `PENDING_AUTH_BROWSER_MISMATCH`
- `PENDING_AUTH_CODE_INVALID`

## 6. `AuthPendingIdentityService` 的职责

服务定义在 [backend/internal/service/auth_pending_identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_pending_identity_service.go:1)。

它不是 OAuth client，而是 pending identity 状态管理器。

核心职责：

- 创建 pending session
- 签发一次性 completion code
- 消费 completion code / browser session
- 读取 pending session
- Upsert adoption decision
- 用 scoped lock + PostgreSQL advisory lock 防并发踩踏

这里有两个很关键的工程点。

### 6.1 进程内 scoped key lock

它先在进程内按 key 排序上锁，避免同一 identity / session 在并发请求里互相覆盖。

### 6.2 PostgreSQL advisory lock

如果底层是 Postgres，还会走 `pg_advisory_xact_lock`。

这意味着作者已经考虑到：

- 多 goroutine 并发
- 多实例并发
- 同一 pending session 或 identity 被双击/重试/并发提交

## 7. Verified Email OAuth 的快路径

GitHub / Google 这类“email verified 且身份稳定”的来源还有一条快路径，定义在 [backend/internal/service/auth_email_oauth_auto.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_email_oauth_auto.go:1)。

逻辑大意：

1. 校验 provider 与 verified email
2. 查 canonical auth identity 是否已有 owner
3. 没有则尝试按 email 找本地用户
4. 再没有则自动建用户
5. `ensureEmailOAuthIdentity`
6. 应用 provider 默认赠送配置
7. 发 token pair

这条链路说明项目区分了两类 OAuth：

- 可直接落地登录的 verified-email provider
- 必须进入 pending flow 的 provider

## 8. WeChat 是最复杂的特例

WeChat 相关逻辑主要在 [backend/internal/handler/auth_wechat_oauth.go](/Users/gaorx/Works/my/sub2api/backend/internal/handler/auth_wechat_oauth.go:1) 和 pending flow 文件里的 WeChat 专门分支。

复杂点在于：

- unionid / openid / appid 不一定齐全
- canonical identity 与 channel identity 可能要迁移或复用 legacy 记录
- 既有登录场景，也有支付 OAuth 场景

所以系统专门做了：

- `ensurePendingWeChatOAuthIdentityForUser`
- `chooseWeChatIdentityForUser`
- `chooseWeChatChannelForUser`
- legacy alias record 复用

这不是普通 OAuth SDK 能直接覆盖的，明显是项目长期演进后的兼容层。

## 9. Pending OAuth 完成流

最关键的补完接口是 [ExchangePendingOAuthCompletion](/Users/gaorx/Works/my/sub2api/backend/internal/handler/auth_oauth_pending_flow.go:1801)。

流程大意：

1. 从 cookie 读 session token 和 browser session key
2. 读取 pending session
3. 从 `local_flow_state` 恢复 completion payload
4. 判断是否需要 adoption prompt
5. 如需要，等待前端传回 adopt decision
6. 应用 adoption 到用户资料
7. 消费 pending session
8. 如果可以直接登录，则补发 access token / refresh token

这里的一个设计亮点是：

- completion payload 是后端生成的“前端下一步说明书”
- adoption decision 又能反向写回数据库
- 整个过程不是单向 callback，而是一个短事务工作流

## 10. 绑定已有账号与创建新账号

pending flow 最终会分成两条主要路径：

### 10.1 绑定已有账号

入口：

- `BindPendingOAuthLogin`

语义：

- 用户用本地 email/password 登录
- 后端验证成功后，把 pending identity 绑定到该用户
- 可选采纳 display name / avatar

### 10.2 创建新账号

入口：

- `CreatePendingOAuthAccount`

语义：

- 用户提供 email、password，必要时还要验证码 / 邀请码
- 后端创建用户
- 把 pending identity 绑定到新用户
- 再应用 adoption decision

这两条路径都说明 OAuth 并不是系统唯一身份源，本地账号体系始终是第一类实体。

## 11. 管理员手工绑定能力

管理员还能直接调用：

- `POST /api/v1/admin/users/:id/auth-identities`

实现位于 [backend/internal/handler/admin/user_handler.go](/Users/gaorx/Works/my/sub2api/backend/internal/handler/admin/user_handler.go:1)。

请求体既可以传 canonical identity，也可以附带 channel binding。

这意味着 auth identity 体系不只是 runtime 登录逻辑，还支持运维修复、人工补录和历史迁移。

## 12. OIDC 不是只在配置层

OIDC 相关配置非常重，分散在：

- [backend/internal/config/config.go](/Users/gaorx/Works/my/sub2api/backend/internal/config/config.go:1)
- [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3413)

后端支持：

- issuer/discovery 兜底
- PKCE 可开关
- ID token 校验可开关
- signing alg 白名单
- email verified 策略
- userinfo 字段路径映射

说明 OIDC 并不是“写死某个 provider”，而是被做成了可配置登录源。

## 13. 迁移与兼容性信号

从 schema、tests 和 migrations 看，这块还经历过大迁移：

- `108_auth_identity_foundation_core.sql`
- `109_auth_identity_compat_backfill.sql`
- `114_auth_identity_migration_report_resolution.sql`
- `115_auth_identity_legacy_external_backfill.sql`
- `124_backfill_legacy_oidc_security_flags.sql`

这说明当前实现不是一次设计成型，而是在兼容旧用户、旧 provider key、旧安全默认值的基础上持续演进。

## 14. 架构判断

这套身份系统的本质不是“第三方登录”，而是：

> 一个围绕本地用户实体构建的、多来源 canonical identity 管理系统，并带有短生命周期的 OAuth 决策工作流。

它的优点：

- 能处理复杂 provider 差异，尤其是 WeChat/OIDC
- 能兼容历史 identity 迁移
- 能把“登录”和“资料采纳”解耦
- 能在安全上做到浏览器绑定和一次性消费

它的代价：

- 代码分散在多个 handler / service / migration 中
- 调试门槛高
- 前端和后端必须共享较复杂的 completion 协议

但从平台软件视角看，这个复杂度是“有业务价值的复杂度”，不是偶然膨胀出来的。
