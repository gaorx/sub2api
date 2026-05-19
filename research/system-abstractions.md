# 系统抽象调研

## 1. 核心判断

Sub2API 的系统抽象不是围绕“模型”展开，而是围绕以下对象展开：

- User
- API Key
- Group
- Account
- Channel
- Subscription
- UsageLog

其中最关键的设计关系是：

> API Key 选择 Group，Group 约束 Platform，Account 提供上游能力，Channel 定义模型映射和定价，UsageLog 记录最终计费结果。

这条链就是整个系统的主骨架。

## 2. 领域常量层

领域常量定义在 [backend/internal/domain/constants.go](/Users/gaorx/Works/my/sub2api/backend/internal/domain/constants.go:1)。

核心枚举包括：

- Platform
  - `anthropic`
  - `openai`
  - `gemini`
  - `antigravity`
- AccountType
  - `oauth`
  - `setup-token`
  - `apikey`
  - `upstream`
  - `bedrock`
  - `service_account`
- Role
  - `admin`
  - `user`
- SubscriptionType
  - `standard`
  - `subscription`

这些枚举说明系统天然是多平台、多认证模式和多计费模式的。

## 3. User 抽象

`User` 是平台用户，而不是上游账号持有者。

它承载的平台侧能力包括：

- 登录身份
- 余额
- 角色
- 可用分组
- API Key 所属者
- 订阅拥有者
- 支付、返利、风控状态

系统里“平台用户”和“上游账号”是明确分离的两个概念。

## 4. API Key 抽象

`APIKey` schema 在 [backend/ent/schema/api_key.go](/Users/gaorx/Works/my/sub2api/backend/ent/schema/api_key.go:1)。

它不是简单的 token，而是一个有完整业务约束的消费凭证：

- 属于某个用户
- 可绑定某个分组
- 有状态
- 有 IP 白名单/黑名单
- 有总配额
- 有 5h/1d/7d 速率额度
- 记录最近使用时间

系统里的 API Key 是“计费与路由入口”，不是只用于鉴权。

## 5. Group 抽象

`Group` 是整个系统最关键的业务边界，schema 在 [backend/ent/schema/group.go](/Users/gaorx/Works/my/sub2api/backend/ent/schema/group.go:1)。

Group 同时承担多个角色：

- 平台分区
- 产品套餐
- 计费倍率配置
- 可调度账号集合的逻辑边界
- 订阅限额边界
- 模型路由和协议约束边界

重要字段表明 Group 不是“标签”，而是策略容器：

- `platform`
- `rate_multiplier`
- `subscription_type`
- `daily_limit_usd` / `weekly_limit_usd` / `monthly_limit_usd`
- `allow_image_generation`
- `claude_code_only`
- `fallback_group_id`
- `model_routing`
- `model_routing_enabled`
- `supported_model_scopes`
- `allow_messages_dispatch`
- `require_oauth_only`
- `require_privacy_set`
- `messages_dispatch_model_config`
- `rpm_limit`

可以把 Group 理解为：

> 用户可购买或被授权进入的“产品运行面”。

## 6. Account 抽象

`Account` schema 在 [backend/ent/schema/account.go](/Users/gaorx/Works/my/sub2api/backend/ent/schema/account.go:1)。

Account 是实际调用上游 API 的凭证资源池成员。

它的关键属性：

- `platform`
- `type`
- `credentials`
- `extra`
- `proxy_id`
- `concurrency`
- `priority`
- `rate_multiplier`
- `status`
- `schedulable`
- `rate_limit_reset_at`
- `overload_until`
- `temp_unschedulable_until`

这说明 Account 是一个“可调度执行节点”，而不是静态配置记录。

系统将大量运行时状态落在 account 上：

- 是否可用
- 是否限流
- 是否过载
- 是否过期
- 是否临时摘除
- 最后使用时间

这也是为什么调度服务会很复杂。

## 7. Group 与 Account 的关系

两者是多对多关系，通过 `account_groups` 连接。

这个关系非常关键，因为它表达了：

- 一个分组可以由多个账号池支撑
- 一个账号也可能复用于多个分组

所以 Group 是“逻辑资源面”，Account 是“物理执行资源”。

这是本项目最重要的抽象之一。

## 8. Subscription 抽象

`UserSubscription` schema 在 [backend/ent/schema/user_subscription.go](/Users/gaorx/Works/my/sub2api/backend/ent/schema/user_subscription.go:1)。

订阅是 `User x Group` 维度的关系对象，而不是 `User x Plan` 的简单对象。

它记录：

- 用户对哪个 group 拥有订阅
- 起止时间
- 状态
- 日/周/月窗口
- 各窗口已使用额度

这说明订阅模式的真实边界是“用户在某个分组内的使用资格”，而不是全局会员。

## 9. Channel 抽象

`ChannelService` 表明 Channel 是一层独立于 Account 和 Group 之外的抽象。

它主要负责：

- group 到 channel 的关联
- 模型映射
- 分组平台维度的价格覆盖
- wildcard 模型匹配

这意味着系统把“账号调度”和“模型商业策略”分开了：

- Account 解决“从哪个凭证发请求”
- Channel 解决“这个模型如何映射和如何计费”

这是一个很合理的抽象切分。

## 10. UsageLog 抽象

`UsageLog` schema 在 [backend/ent/schema/usage_log.go](/Users/gaorx/Works/my/sub2api/backend/ent/schema/usage_log.go:1)。

这是系统的结算与审计核心表。

它记录：

- user_id
- api_key_id
- account_id
- group_id
- subscription_id
- request_id
- model / requested_model / upstream_model
- channel_id / model_mapping_chain
- token 统计
- cost 明细
- 实际扣费
- stream / duration / first_token_ms

这里有一个很重要的设计点：

> UsageLog 同时保留请求模型、渠道映射模型、上游模型和计费结果。

这使得平台可以兼顾：

- 用户可见模型
- 实际上游执行模型
- 运营计费口径
- 问题排查

## 11. 平台抽象

系统不是用“provider implementation”来表达平台，而是把 platform 作为一级业务维度。

平台维度会影响：

- 路由入口
- 错误协议
- 账号类型
- token 获取方式
- 上游 endpoint
- 模型映射
- 计费行为
- 支持能力

当前主要平台：

- Anthropic
- OpenAI
- Gemini
- Antigravity

其中 antigravity 不是简单模型名，而是一个被明确纳入平台域模型的对象。

## 12. 调度抽象

从 gateway 和相关测试命名可以看出，系统的调度不是简单 round-robin，而是混合策略：

- 按平台过滤
- 按 group 过滤
- 按模型可用性过滤
- 按优先级排序
- 按 sticky session 优先
- 按并发与容量检查
- 按 rate limit / overload / temp unschedulable 过滤
- 按最近使用时间和负载选择

因此可以把调度抽象定义为：

> 在 Group 和 Platform 约束下，为一次模型请求选择最合适的可用 Account。

对应的支持对象包括：

- `SchedulerSnapshotService`
- `ConcurrencyService`
- `RateLimitService`
- 多种 TokenProvider
- session / rpm / temp unsched cache

## 13. 计费抽象

`BillingService` 与 `ModelPricingResolver`、`ChannelService` 共同构成计费抽象。

系统里的计费不是单一口径，而是几层叠加：

1. 模型基础价格
2. service tier 差异
3. 分组倍率
4. 账号倍率
5. 订阅模式或余额模式
6. API Key 额度限制

因此一次请求至少存在三种“成本”视角：

- 上游成本
- 平台内部统计成本
- 用户实际扣费成本

`UsageLog.actual_cost` 就是在这套抽象下的最终落点。

## 14. 认证与身份抽象

从 schema 和 auth 路由看，系统区分两类身份：

1. 平台登录身份
   - email/password
   - GitHub/Google/LinuxDo/WeChat/OIDC
   - TOTP
2. 上游调用凭证
   - OAuth account
   - API Key account
   - setup-token
   - service account

这两层身份模型互不混淆，这是很重要的设计优点。

## 15. 支付与商业抽象

后端还有一套完整的平台商业对象：

- payment order
- payment provider instance
- promo code
- redeem code
- affiliate

这说明项目不是“外挂一个支付页”，而是把支付也纳入统一后端域模型。

## 16. 风控与错误透传抽象

系统还有两个值得单独指出的抽象：

### 16.1 Error Passthrough

不是所有上游错误都直接原样返回，系统允许配置错误透传规则。

这意味着错误本身也是一种可治理对象。

### 16.2 Content Moderation

风控中心不仅是 UI 页面，而是独立的数据与服务模块，说明平台支持：

- 请求风险判定
- 用户封禁/解封
- 风险哈希管理

## 17. 这个系统的真正主模型

如果把系统压缩成一句抽象，可以写成：

```text
User 持有 API Key
API Key 进入 Group
Group 决定 Platform / 策略 / 计费面
Scheduler 从 Group 可见的 Account 池里挑选执行节点
Channel 决定模型映射与价格
UsageLog 记录最终执行与结算结果
```

也就是：

```text
消费入口 -> 策略边界 -> 执行资源 -> 商业映射 -> 结算审计
```

## 18. 架构上的抽象优点

- `Group` 作为核心业务边界，统一承载路由、计费和可见性
- `Account` 与 `User` 明确分离，避免了平台身份和上游凭证混淆
- `Channel` 独立出模型映射和定价策略，减少了账号模型污染
- `UsageLog` 足够丰富，便于审计和运营分析

## 19. 抽象上的复杂点

- `Group` 承担职责很多，已经接近“策略超对象”
- `Service` 层对这些对象的编排较重，关系隐藏在代码而不是单独规则引擎里
- `Platform` 与协议兼容、模型映射、token 获取、限流行为深度耦合，后续新增平台成本不低

## 20. 结论

Sub2API 的系统抽象是成熟的，尤其在“平台用户”和“上游账号”分离、`Group` 作为核心策略边界、`Channel` 负责商业映射这几个点上，设计是成立的。

它的主要问题不是抽象错误，而是核心抽象已经非常强，继续叠加需求时容易把 service 层推向更高复杂度。

