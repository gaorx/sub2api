# Sub2API 数据库表结构调研

## 1. 全表功用速览

本节先给出本文覆盖的全部表的一句话用途，方便在读详细字段前先建立全局地图。

- [`users`](#users): 平台用户主表，承载登录资料、余额、并发、TOTP 与活跃状态。
- [`auth_identities`](#auth_identities): 用户规范化登录身份主表，统一承载 email/github/google/linuxdo/oidc/wechat 等来源。
- [`auth_identity_channels`](#auth_identity_channels): 认证身份在具体 channel/app 维度下的别名映射表。
- [`pending_auth_sessions`](#pending_auth_sessions): OAuth 登录完成后、绑定/注册决策尚未完成时的短期会话表。
- [`identity_adoption_decisions`](#identity_adoption_decisions): Pending OAuth 流程里“是否采纳上游头像/昵称”等资料的决策表。
- [`user_allowed_groups`](#user_allowed_groups): 用户可使用哪些分组的授权中间表。
- [`user_attribute_definitions`](#user_attribute_definitions): 自定义用户属性的字段定义表。
- [`user_attribute_values`](#user_attribute_values): 用户自定义属性取值表。
- [`groups`](#groups): 调度、计费、平台兼容与能力开关的逻辑分组表。
- [`api_keys`](#api_keys): 用户可分发给客户端使用的 API Key 主表。
- [`accounts`](#accounts): 实际对接上游 AI 平台的账号/凭证资源表。
- [`account_groups`](#account_groups): 账号与分组的多对多中间表。
- [`proxies`](#proxies): 上游访问所用的代理配置表。
- [`user_subscriptions`](#user_subscriptions): 用户订阅实例表，记录订阅额度、状态与生效时间。
- [`redeem_codes`](#redeem_codes): 兑换码主表，用于发放余额或订阅权益。
- [`promo_codes`](#promo_codes): 优惠码主表，用于下单优惠或拉新促销。
- [`promo_code_usages`](#promo_code_usages): 优惠码使用记录表。
- [`subscription_plans`](#subscription_plans): 可售卖的订阅计划定义表。
- [`payment_orders`](#payment_orders): 支付订单主表，记录金额、状态、provider 快照与履约上下文。
- [`payment_provider_instances`](#payment_provider_instances): 支付 provider 运行实例配置表，保存加密后的支付通道配置。
- [`payment_audit_logs`](#payment_audit_logs): 支付订单操作审计表。
- [`announcements`](#announcements): 系统公告主表。
- [`announcement_reads`](#announcement_reads): 公告已读状态表。
- [`usage_logs`](#usage_logs): 请求使用记录事实表，是计费、审计、统计的核心事实表。
- [`usage_cleanup_tasks`](#usage_cleanup_tasks): 使用记录清理任务表。
- [`idempotency_records`](#idempotency_records): 幂等键与幂等响应记录表。
- [`settings`](#settings): 系统设置键值表。
- [`security_secrets`](#security_secrets): 安全敏感密钥/密文存储表。
- [`tls_fingerprint_profiles`](#tls_fingerprint_profiles): TLS 指纹模板配置表。
- [`channel_monitors`](#channel_monitors): 渠道监控规则主表。
- [`channel_monitor_histories`](#channel_monitor_histories): 渠道监控历史结果表。
- [`channel_monitor_daily_rollups`](#channel_monitor_daily_rollups): 渠道监控按天聚合表。
- [`channel_monitor_request_templates`](#channel_monitor_request_templates): 渠道监控请求模板表。
- [`error_passthrough_rules`](#error_passthrough_rules): 上游错误透传与重写规则表。
- [`channels`](#channels): 渠道主表，承载渠道化调度、定价和能力约束。
- [`channel_groups`](#channel_groups): 渠道与分组的关联表。
- [`channel_model_pricing`](#channel_model_pricing): 渠道维度模型定价主表。
- [`channel_pricing_intervals`](#channel_pricing_intervals): 渠道模型定价的时间分段/阶梯配置表。
- [`scheduler_outbox`](#scheduler_outbox): 调度快照/调度系统的异步出站事件表。
- [`billing_usage_entries`](#billing_usage_entries): 使用记录落账后的计费明细表。
- [`usage_billing_dedup`](#usage_billing_dedup): 使用计费去重表，避免同一请求被重复计费。
- [`usage_billing_dedup_archive`](#usage_billing_dedup_archive): 计费去重归档表。
- [`ops_error_logs`](#ops_error_logs): 运维错误日志主表，记录客户端或上游失败事件。
- [`ops_retry_attempts`](#ops_retry_attempts): Ops 错误重试历史表。
- [`ops_system_metrics`](#ops_system_metrics): 系统指标分钟级采样表。
- [`ops_job_heartbeats`](#ops_job_heartbeats): 后台任务心跳表。
- [`ops_alert_rules`](#ops_alert_rules): 告警规则表。
- [`ops_alert_events`](#ops_alert_events): 告警事件表。
- [`ops_alert_silences`](#ops_alert_silences): 告警静默表。
- [`ops_metrics_hourly`](#ops_metrics_hourly): Ops 小时级预聚合指标表。
- [`ops_metrics_daily`](#ops_metrics_daily): Ops 天级预聚合指标表。
- [`ops_system_logs`](#ops_system_logs): 系统日志索引表。
- [`ops_system_log_cleanup_audits`](#ops_system_log_cleanup_audits): 系统日志清理审计表。
- [`usage_dashboard_hourly`](#usage_dashboard_hourly): 使用量 dashboard 小时级聚合表。
- [`usage_dashboard_daily`](#usage_dashboard_daily): 使用量 dashboard 天级聚合表。
- [`usage_dashboard_hourly_users`](#usage_dashboard_hourly_users): 使用量 dashboard 按用户的小时时间粒度聚合表。
- [`usage_dashboard_daily_users`](#usage_dashboard_daily_users): 使用量 dashboard 按用户的天时间粒度聚合表。
- [`usage_dashboard_aggregation_watermark`](#usage_dashboard_aggregation_watermark): 使用量聚合任务水位表。
- [`channel_monitor_aggregation_watermark`](#channel_monitor_aggregation_watermark): 渠道监控聚合任务水位表。
- [`channel_account_stats_pricing_rules`](#channel_account_stats_pricing_rules): 渠道账号统计的定价规则表。
- [`channel_account_stats_model_pricing`](#channel_account_stats_model_pricing): 渠道账号统计的模型定价表。
- [`channel_account_stats_pricing_intervals`](#channel_account_stats_pricing_intervals): 渠道账号统计定价的时间分段表。
- [`content_moderation_logs`](#content_moderation_logs): 内容风控命中日志表。
- [`scheduled_test_plans`](#scheduled_test_plans): 定时测试计划主表。
- [`scheduled_test_results`](#scheduled_test_results): 定时测试执行结果表。
- [`user_affiliates`](#user_affiliates): 用户邀请返利关系表。
- [`user_affiliate_ledger`](#user_affiliate_ledger): 返利流水账表。
- [`user_provider_default_grants`](#user_provider_default_grants): 第三方登录来源默认赠送配置表。
- [`user_avatars`](#user_avatars): 用户头像资源表。
- [`auth_identity_migration_reports`](#auth_identity_migration_reports): 认证身份迁移报告/修复报告表。
- [`orphan_allowed_groups_audit`](#orphan_allowed_groups_audit): 老数据清洗时发现的孤儿 allowed_groups 审计表。

## 2. 全表关系图（Mermaid）

说明：

- 实线表示当前 schema、代码或明确中间表能确认的主干关系。
- 虚线表示 migration-only 表之间基于命名、聚合职责或后台任务用途可保守推断的关系。

```mermaid
flowchart TB
  subgraph auth["用户 / 认证域"]
    users["users"]
    auth_identities["auth_identities"]
    auth_identity_channels["auth_identity_channels"]
    pending_auth_sessions["pending_auth_sessions"]
    identity_adoption_decisions["identity_adoption_decisions"]
    user_provider_default_grants["user_provider_default_grants"]
    user_avatars["user_avatars"]
    auth_identity_migration_reports["auth_identity_migration_reports"]
    orphan_allowed_groups_audit["orphan_allowed_groups_audit"]
  end

  subgraph access["授权 / 分组 / 账号域"]
    api_keys["api_keys"]
    groups["groups"]
    user_allowed_groups["user_allowed_groups"]
    accounts["accounts"]
    account_groups["account_groups"]
    proxies["proxies"]
    channels["channels"]
    channel_groups["channel_groups"]
  end

  subgraph profile["属性 / 公告域"]
    user_attribute_definitions["user_attribute_definitions"]
    user_attribute_values["user_attribute_values"]
    announcements["announcements"]
    announcement_reads["announcement_reads"]
  end

  subgraph commercial["订阅 / 优惠 / 支付 / 返利域"]
    user_subscriptions["user_subscriptions"]
    subscription_plans["subscription_plans"]
    redeem_codes["redeem_codes"]
    promo_codes["promo_codes"]
    promo_code_usages["promo_code_usages"]
    payment_provider_instances["payment_provider_instances"]
    payment_orders["payment_orders"]
    payment_audit_logs["payment_audit_logs"]
    user_affiliates["user_affiliates"]
    user_affiliate_ledger["user_affiliate_ledger"]
  end

  subgraph usage["使用记录 / 计费 / 聚合域"]
    usage_logs["usage_logs"]
    usage_cleanup_tasks["usage_cleanup_tasks"]
    billing_usage_entries["billing_usage_entries"]
    usage_billing_dedup["usage_billing_dedup"]
    usage_billing_dedup_archive["usage_billing_dedup_archive"]
    usage_dashboard_hourly["usage_dashboard_hourly"]
    usage_dashboard_daily["usage_dashboard_daily"]
    usage_dashboard_hourly_users["usage_dashboard_hourly_users"]
    usage_dashboard_daily_users["usage_dashboard_daily_users"]
    usage_dashboard_aggregation_watermark["usage_dashboard_aggregation_watermark"]
  end

  subgraph runtime["系统设置 / 安全 / 幂等域"]
    settings["settings"]
    security_secrets["security_secrets"]
    tls_fingerprint_profiles["tls_fingerprint_profiles"]
    idempotency_records["idempotency_records"]
    error_passthrough_rules["error_passthrough_rules"]
    scheduler_outbox["scheduler_outbox"]
  end

  subgraph monitor["渠道监控 / 渠道定价域"]
    channel_monitors["channel_monitors"]
    channel_monitor_histories["channel_monitor_histories"]
    channel_monitor_daily_rollups["channel_monitor_daily_rollups"]
    channel_monitor_request_templates["channel_monitor_request_templates"]
    channel_monitor_aggregation_watermark["channel_monitor_aggregation_watermark"]
    channel_model_pricing["channel_model_pricing"]
    channel_pricing_intervals["channel_pricing_intervals"]
    channel_account_stats_pricing_rules["channel_account_stats_pricing_rules"]
    channel_account_stats_model_pricing["channel_account_stats_model_pricing"]
    channel_account_stats_pricing_intervals["channel_account_stats_pricing_intervals"]
  end

  subgraph ops["Ops / 风控 / 定时测试域"]
    ops_error_logs["ops_error_logs"]
    ops_retry_attempts["ops_retry_attempts"]
    ops_system_metrics["ops_system_metrics"]
    ops_job_heartbeats["ops_job_heartbeats"]
    ops_alert_rules["ops_alert_rules"]
    ops_alert_events["ops_alert_events"]
    ops_alert_silences["ops_alert_silences"]
    ops_metrics_hourly["ops_metrics_hourly"]
    ops_metrics_daily["ops_metrics_daily"]
    ops_system_logs["ops_system_logs"]
    ops_system_log_cleanup_audits["ops_system_log_cleanup_audits"]
    content_moderation_logs["content_moderation_logs"]
    scheduled_test_plans["scheduled_test_plans"]
    scheduled_test_results["scheduled_test_results"]
  end

  users --> auth_identities
  auth_identities --> auth_identity_channels
  users --> pending_auth_sessions
  pending_auth_sessions --> identity_adoption_decisions
  auth_identities --> identity_adoption_decisions
  users -.-> user_provider_default_grants
  users -.-> user_avatars
  auth_identities -.-> auth_identity_migration_reports

  users --> user_allowed_groups
  groups --> user_allowed_groups
  users --> api_keys
  groups --> api_keys
  accounts --> account_groups
  groups --> account_groups
  proxies --> accounts
  channels -.-> channel_groups
  groups -.-> channel_groups
  users -.-> orphan_allowed_groups_audit
  groups -.-> orphan_allowed_groups_audit

  users --> user_attribute_values
  user_attribute_definitions --> user_attribute_values
  announcements --> announcement_reads
  users --> announcement_reads

  users --> user_subscriptions
  groups --> user_subscriptions
  users --> promo_code_usages
  promo_codes --> promo_code_usages
  users --> payment_orders
  payment_provider_instances --> payment_orders
  subscription_plans -.-> payment_orders
  payment_orders --> payment_audit_logs
  users -.-> user_affiliates
  user_affiliates -.-> user_affiliate_ledger

  users --> usage_logs
  api_keys --> usage_logs
  accounts --> usage_logs
  groups --> usage_logs
  user_subscriptions -.-> usage_logs
  usage_logs -.-> billing_usage_entries
  usage_logs -.-> usage_billing_dedup
  usage_billing_dedup -.-> usage_billing_dedup_archive
  usage_logs -.-> usage_dashboard_hourly
  usage_dashboard_hourly -.-> usage_dashboard_daily
  usage_dashboard_hourly -.-> usage_dashboard_hourly_users
  usage_dashboard_daily -.-> usage_dashboard_daily_users
  usage_dashboard_hourly -.-> usage_dashboard_aggregation_watermark
  usage_dashboard_daily -.-> usage_dashboard_aggregation_watermark
  usage_cleanup_tasks -.-> usage_logs

  channel_monitor_request_templates --> channel_monitors
  channel_monitors --> channel_monitor_histories
  channel_monitors --> channel_monitor_daily_rollups
  channel_monitors -.-> channel_monitor_aggregation_watermark
  channels -.-> channel_model_pricing
  channel_model_pricing -.-> channel_pricing_intervals
  channels -.-> channel_account_stats_pricing_rules
  channels -.-> channel_account_stats_model_pricing
  channel_account_stats_model_pricing -.-> channel_account_stats_pricing_intervals

  ops_error_logs -.-> ops_retry_attempts
  ops_alert_rules -.-> ops_alert_events
  ops_alert_silences -.-> ops_alert_events
  ops_system_metrics -.-> ops_metrics_hourly
  ops_metrics_hourly -.-> ops_metrics_daily
  ops_system_logs -.-> ops_system_log_cleanup_audits
  scheduled_test_plans -.-> scheduled_test_results
  content_moderation_logs -.-> users
  content_moderation_logs -.-> api_keys
```

## 3. 说明

本文件基于两部分来源整理：

- `backend/ent/schema/*.go`
- `backend/migrations/*.sql`

需要先说明一个边界：

1. `ent/schema` 覆盖了绝大多数主业务表，是本文件的重点。
2. 还有一部分运维、聚合、历史兼容表是直接在 SQL migration 里维护的，不完全体现在 Ent schema 中。

因此本文分两层：

- 第一层：主业务表字典
- 第二层：迁移中出现但未在 Ent schema 完整建模的辅助表

## 4. 表关系总览

先看主干关系：

```text
users
  ├─< api_keys
  ├─< user_subscriptions >─ groups
  ├─< usage_logs >─ api_keys
  │                ├─ accounts
  │                └─ groups / user_subscriptions
  ├─< auth_identities
  ├─< user_attribute_values >─ user_attribute_definitions
  ├─< payment_orders
  ├─< promo_code_usages >─ promo_codes
  ├─< announcement_reads >─ announcements
  └─< user_allowed_groups >─ groups

accounts
  ├─< account_groups >─ groups
  ├─< usage_logs
  └─> proxies

channel_monitors
  ├─< channel_monitor_histories
  ├─< channel_monitor_daily_rollups
  └─> channel_monitor_request_templates

pending_auth_sessions
  └─1 identity_adoption_decisions

auth_identities
  ├─< auth_identity_channels
  └─< identity_adoption_decisions
```

说明：

- `A ├─< B` 表示 `B` 多条记录指向 `A`
- `A >─ B` 表示 `A` 持有对 `B` 的外键
- 中间表如 `account_groups`、`user_allowed_groups` 代表多对多关系

## 5. 按业务域划分的表

### 5.1 用户与认证域

<a id="users"></a>
#### `users`

含义：

- 平台用户主表

核心字段：

- `email` (`varchar(255)`): 用户邮箱，登录主标识之一
- `password_hash` (`varchar(255)`): 密码哈希
- `role` (`varchar(20)`): 角色，通常是 `admin` 或 `user`
- `balance` (`decimal(20,8)`): 用户余额
- `concurrency` (`integer`): 用户级并发额度
- `status` (`varchar(20)`): 用户状态
- `username` (`varchar(100)`): 展示用用户名
- `notes` (`text`): 管理备注
- `totp_secret_encrypted` (`text`): TOTP 密钥密文
- `totp_enabled` (`boolean`): 是否开启 2FA
- `signup_source` (`varchar`): 注册来源，如 `email/github/google/wechat`
- `last_login_at` (`timestamptz`): 最近登录时间
- `last_active_at` (`timestamptz`): 最近活跃时间
- `balance_notify_enabled` (`boolean`): 是否启用余额提醒
- `balance_notify_threshold_type` (`varchar`): 余额提醒阈值类型
- `balance_notify_threshold` (`decimal(20,8)`): 余额提醒阈值
- `balance_notify_extra_emails` (`text`): 额外通知邮箱
- `total_recharged` (`decimal(20,8)`): 累计充值金额
- `rpm_limit` (`integer`): 用户级 RPM 限制

关联：

- 1 对多 `api_keys`
- 1 对多 `user_subscriptions`
- 1 对多 `usage_logs`
- 1 对多 `payment_orders`
- 1 对多 `auth_identities`
- 1 对多 `pending_auth_sessions`
- 1 对多 `announcement_reads`
- 1 对多 `promo_code_usages`
- 1 对多 `user_attribute_values`
- 多对多 `groups`，通过 `user_allowed_groups`

<a id="auth_identities"></a>
#### `auth_identities`

含义：

- 用户登录身份主表
- 统一抽象 email/github/google/linuxdo/oidc/wechat 等认证来源

核心字段：

- `user_id` (`bigint`): 所属用户
- `provider_type` (`varchar(20)`): 提供方类型
- `provider_key` (`text`): 提供方业务键
- `provider_subject` (`text`): 提供方 subject / openid / 用户唯一标识
- `verified_at` (`timestamptz`): 认证或绑定确认时间
- `issuer` (`text`): OIDC 等场景下的 issuer
- `metadata` (`jsonb`): 提供方附加元信息

关联：

- 多对一 `users`
- 1 对多 `auth_identity_channels`
- 1 对多 `identity_adoption_decisions`

<a id="auth_identity_channels"></a>
#### `auth_identity_channels`

含义：

- 认证身份在具体 channel / app 维度下的标识映射
- 适合多微信渠道、多 appid、多登录通道场景

核心字段：

- `identity_id` (`bigint`): 对应 `auth_identities.id`
- `provider_type` (`varchar(20)`): 提供方类型
- `provider_key` (`text`): 提供方业务键
- `channel` (`varchar(20)`): 渠道名
- `channel_app_id` (`text`): 渠道 app id
- `channel_subject` (`text`): 渠道内 subject
- `metadata` (`jsonb`): 渠道补充信息

关联：

- 多对一 `auth_identities`

<a id="pending_auth_sessions"></a>
#### `pending_auth_sessions`

含义：

- OAuth / 外部登录完成后，进入“待决策”阶段的短期会话
- 解决注册、绑定、认领已有用户等复杂流程

核心字段：

- `session_token` (`varchar(255)`): 短期会话 token
- `intent` (`varchar(40)`): 流程意图，如登录、绑定当前用户、按邮箱认领
- `provider_type` (`varchar(20)`): 来源身份提供方
- `provider_key` (`text`): 来源 provider key
- `provider_subject` (`text`): 来源 provider subject
- `target_user_id` (`bigint`): 目标用户，可空
- `redirect_to` (`text`): 完成后跳转地址
- `resolved_email` (`text`): 解析出的邮箱
- `registration_password_hash` (`text`): 待创建账号的密码哈希
- `upstream_identity_claims` (`jsonb`): 上游身份 claims
- `local_flow_state` (`jsonb`): 本地流程状态
- `browser_session_key` (`text`): 浏览器会话关联键
- `completion_code_hash` (`text`): 完成码哈希
- `completion_code_expires_at` (`timestamptz`): 完成码过期时间
- `email_verified_at` (`timestamptz`): 邮箱校验完成时间
- `password_verified_at` (`timestamptz`): 密码校验完成时间
- `totp_verified_at` (`timestamptz`): TOTP 校验完成时间
- `expires_at` (`timestamptz`): 会话过期时间
- `consumed_at` (`timestamptz`): 是否已消费

关联：

- 多对一 `users`，通过 `target_user_id`
- 1 对 1 `identity_adoption_decisions`

<a id="identity_adoption_decisions"></a>
#### `identity_adoption_decisions`

含义：

- 待决策认证流程中，是否采用外部身份头像/昵称等资料的决定记录

核心字段：

- `pending_auth_session_id` (`bigint`): 对应待处理认证会话
- `identity_id` (`bigint`): 对应认证身份，可空
- `adopt_display_name` (`boolean`): 是否采用外部昵称
- `adopt_avatar` (`boolean`): 是否采用外部头像
- `decided_at` (`timestamptz`): 决策时间

关联：

- 1 对 1 `pending_auth_sessions`
- 多对一 `auth_identities`

### 5.2 用户授权与自定义属性域

<a id="user_allowed_groups"></a>
#### `user_allowed_groups`

含义：

- 用户可使用哪些分组的授权中间表

核心字段：

- `user_id` (`bigint`): 对应用户
- `group_id` (`bigint`): 对应分组
- `created_at` (`timestamptz`): 创建时间

关联：

- 多对一 `users`
- 多对一 `groups`

<a id="user_attribute_definitions"></a>
#### `user_attribute_definitions`

含义：

- 用户自定义属性定义表
- 用于扩展字段，如公司、手机号、工号等

核心字段：

- `key` (`varchar(100)`): 属性键
- `name` (`varchar(255)`): 展示名称
- `description` (`text`): 描述
- `type` (`varchar(20)`): 字段类型
- `options` (`jsonb`): 下拉选项等 JSON 配置
- `required` (`boolean`): 是否必填
- `validation` (`text`): 校验规则
- `placeholder` (`varchar(255)`): 占位提示
- `display_order` (`integer`): 显示顺序
- `enabled` (`boolean`): 是否启用

关联：

- 1 对多 `user_attribute_values`

<a id="user_attribute_values"></a>
#### `user_attribute_values`

含义：

- 用户自定义属性值表

核心字段：

- `user_id` (`bigint`): 对应用户
- `attribute_id` (`bigint`): 对应属性定义
- `value` (`text`): 属性值，统一以字符串存储

关联：

- 多对一 `users`
- 多对一 `user_attribute_definitions`

### 5.3 API Key、分组、账号与代理域

<a id="groups"></a>
#### `groups`

含义：

- 平台最核心的策略边界
- 同时承载平台、计费、订阅、模型能力、路由限制等策略

核心字段：

- `name` (`varchar(100)`): 分组名
- `description` (`text`): 分组描述
- `rate_multiplier` (`decimal(10,4)`): 分组倍率
- `is_exclusive` (`boolean`): 是否排他分组
- `status` (`varchar(20)`): 分组状态
- `platform` (`varchar(50)`): 所属平台，如 anthropic/openai/gemini/antigravity
- `subscription_type` (`varchar(20)`): 订阅模式或标准模式
- `daily_limit_usd` (`decimal(20,8)`): 日限额
- `weekly_limit_usd` (`decimal(20,8)`): 周限额
- `monthly_limit_usd` (`decimal(20,8)`): 月限额
- `default_validity_days` (`integer`): 默认有效期
- `allow_image_generation` (`boolean`): 是否允许图片能力
- `image_rate_independent` (`boolean`): 图片倍率是否独立
- `image_rate_multiplier` (`decimal(10,4)`): 图片独立倍率
- `image_price_1k` / `image_price_2k` / `image_price_4k` (`decimal(20,8) / decimal(20,8) / decimal(20,8)`): 图片价格档位
- `claude_code_only` (`boolean`): 是否仅允许 Claude Code 客户端
- `fallback_group_id` (`bigint`): 降级分组
- `fallback_group_id_on_invalid_request` (`bigint`): 无效请求降级分组
- `model_routing` (`jsonb`): 模型路由配置
- `model_routing_enabled` (`boolean`): 是否启用模型路由
- `mcp_xml_inject` (`boolean`): 是否注入 MCP XML 提示
- `supported_model_scopes` (`jsonb`): 支持的模型范围
- `sort_order` (`integer`): 排序
- `allow_messages_dispatch` (`boolean`): 是否允许 OpenAI messages 调度
- `require_oauth_only` (`boolean`): 是否要求仅 OAuth 账号
- `require_privacy_set` (`boolean`): 是否要求 privacy 已设置
- `default_mapped_model` (`varchar(100)`): 默认映射模型
- `messages_dispatch_model_config` (`jsonb`): Messages 调度模型配置
- `rpm_limit` (`integer`): 分组级 RPM 限制

关联：

- 1 对多 `api_keys`
- 1 对多 `redeem_codes`
- 1 对多 `user_subscriptions`
- 1 对多 `usage_logs`
- 多对多 `accounts`，通过 `account_groups`
- 多对多 `users`，通过 `user_allowed_groups`

<a id="api_keys"></a>
#### `api_keys`

含义：

- 用户实际对外使用的调用凭证

核心字段：

- `user_id` (`bigint`): 所属用户
- `key` (`varchar(128)`): API Key 明文或业务 token
- `name` (`varchar(100)`): 名称
- `group_id` (`bigint`): 绑定分组，可空
- `status` (`varchar(20)`): 状态
- `last_used_at` (`timestamp`): 最近使用时间
- `ip_whitelist` (`jsonb`): IP 白名单
- `ip_blacklist` (`jsonb`): IP 黑名单
- `quota` (`decimal(20,8)`): 总额度
- `quota_used` (`decimal(20,8)`): 已用额度
- `expires_at` (`timestamp`): 过期时间
- `rate_limit_5h` (`decimal(20,8)`): 5 小时速率额度
- `rate_limit_1d` (`decimal(20,8)`): 1 天速率额度
- `rate_limit_7d` (`decimal(20,8)`): 7 天速率额度
- `usage_5h` (`decimal(20,8)`): 当前 5h 已用
- `usage_1d` (`decimal(20,8)`): 当前 1d 已用
- `usage_7d` (`decimal(20,8)`): 当前 7d 已用
- `window_5h_start` (`timestamp`): 5h 窗口起点
- `window_1d_start` (`timestamp`): 1d 窗口起点
- `window_7d_start` (`timestamp`): 7d 窗口起点

关联：

- 多对一 `users`
- 多对一 `groups`
- 1 对多 `usage_logs`

<a id="accounts"></a>
#### `accounts`

含义：

- 实际向上游发请求的账号/凭证资源池

核心字段：

- `name` (`varchar(100)`): 账号显示名
- `notes` (`text`): 备注
- `platform` (`varchar(50)`): 平台
- `type` (`varchar(20)`): 账号类型，如 oauth/apikey/upstream/bedrock/service_account
- `credentials` (`jsonb`): 凭证 JSON
- `extra` (`jsonb`): 扩展配置 JSON
- `proxy_id` (`bigint`): 代理 ID
- `concurrency` (`integer`): 最大并发
- `load_factor` (`integer`): 负载因子
- `priority` (`integer`): 调度优先级
- `rate_multiplier` (`decimal(10,4)`): 账号倍率
- `status` (`varchar(20)`): 状态
- `error_message` (`text`): 当前错误信息
- `last_used_at` (`timestamptz`): 最近使用时间
- `expires_at` (`timestamptz`): 账号过期时间
- `auto_pause_on_expired` (`boolean`): 过期是否自动暂停
- `schedulable` (`boolean`): 是否可调度
- `rate_limited_at` (`timestamptz`): 限流发生时间
- `rate_limit_reset_at` (`timestamptz`): 限流恢复时间
- `overload_until` (`timestamptz`): 过载恢复时间
- `temp_unschedulable_until` (`timestamptz`): 临时不可调度恢复时间
- `temp_unschedulable_reason` (`text`): 临时不可调度原因
- `session_window_start` (`timestamptz`): 会话窗口开始
- `session_window_end` (`timestamptz`): 会话窗口结束
- `session_window_status` (`varchar(20)`): 会话窗口状态

关联：

- 多对多 `groups`，通过 `account_groups`
- 多对一 `proxies`
- 1 对多 `usage_logs`

<a id="account_groups"></a>
#### `account_groups`

含义：

- `accounts` 和 `groups` 的多对多中间表
- 除了关联关系还保存分组内优先级

核心字段：

- `account_id` (`bigint`): 对应账号
- `group_id` (`bigint`): 对应分组
- `priority` (`integer`): 账号在该分组下的优先级
- `created_at` (`timestamptz`): 创建时间

关联：

- 多对一 `accounts`
- 多对一 `groups`

<a id="proxies"></a>
#### `proxies`

含义：

- 代理配置表

核心字段：

- `name` (`varchar(100)`): 代理名称
- `protocol` (`varchar(20)`): 协议
- `host` (`varchar(255)`): 主机
- `port` (`integer`): 端口
- `username` (`varchar(100)`): 用户名
- `password` (`varchar(100)`): 密码
- `status` (`varchar(20)`): 状态

关联：

- 1 对多 `accounts`

### 5.4 订阅、兑换与优惠域

<a id="user_subscriptions"></a>
#### `user_subscriptions`

含义：

- 用户在某个分组上的订阅关系

核心字段：

- `user_id` (`bigint`): 对应用户
- `group_id` (`bigint`): 对应分组
- `starts_at` (`timestamptz`): 订阅开始时间
- `expires_at` (`timestamptz`): 订阅结束时间
- `status` (`varchar(20)`): 订阅状态
- `daily_window_start` (`timestamptz`): 日窗口起点
- `weekly_window_start` (`timestamptz`): 周窗口起点
- `monthly_window_start` (`timestamptz`): 月窗口起点
- `daily_usage_usd` (`decimal(20,10)`): 日已用
- `weekly_usage_usd` (`decimal(20,10)`): 周已用
- `monthly_usage_usd` (`decimal(20,10)`): 月已用
- `assigned_by` (`bigint`): 分配人
- `assigned_at` (`timestamptz`): 分配时间
- `notes` (`text`): 备注

关联：

- 多对一 `users`
- 多对一 `groups`
- 多对一 `users`，通过 `assigned_by`
- 1 对多 `usage_logs`

<a id="redeem_codes"></a>
#### `redeem_codes`

含义：

- 兑换码表
- 可用于余额、并发、订阅、邀请码等

核心字段：

- `code` (`varchar(32)`): 兑换码
- `type` (`varchar(20)`): 类型
- `value` (`decimal(20,8)`): 面值
- `status` (`varchar(20)`): 是否已用
- `used_by` (`bigint`): 使用用户
- `used_at` (`timestamptz`): 使用时间
- `notes` (`text`): 备注
- `group_id` (`bigint`): 指定分组
- `validity_days` (`integer`): 订阅型兑换码有效天数等

关联：

- 多对一 `users`，通过 `used_by`
- 多对一 `groups`

<a id="promo_codes"></a>
#### `promo_codes`

含义：

- 注册/活动优惠码表
- 支持多次使用并限制次数

核心字段：

- `code` (`varchar(32)`): 优惠码
- `bonus_amount` (`decimal(20,8)`): 赠送金额
- `max_uses` (`integer`): 最大使用次数
- `used_count` (`integer`): 已使用次数
- `status` (`varchar(20)`): 状态
- `expires_at` (`timestamptz`): 过期时间
- `notes` (`text`): 备注

关联：

- 1 对多 `promo_code_usages`

<a id="promo_code_usages"></a>
#### `promo_code_usages`

含义：

- 优惠码使用记录

核心字段：

- `promo_code_id` (`bigint`): 对应优惠码
- `user_id` (`bigint`): 使用用户
- `bonus_amount` (`decimal(20,8)`): 实际赠送金额
- `used_at` (`timestamptz`): 使用时间

关联：

- 多对一 `promo_codes`
- 多对一 `users`

<a id="subscription_plans"></a>
#### `subscription_plans`

含义：

- 订阅商品/套餐表

核心字段：

- `group_id` (`bigint`): 套餐对应分组
- `name` (`varchar(100)`): 套餐名
- `description` (`text`): 描述
- `price` (`decimal(20,2)`): 售价
- `original_price` (`decimal(20,2)`): 原价
- `validity_days` (`integer`): 有效时长
- `validity_unit` (`varchar(10)`): 单位
- `features` (`text`): 功能说明
- `product_name` (`varchar(100)`): 商品名
- `for_sale` (`boolean`): 是否在售
- `sort_order` (`integer`): 排序

关联：

- 逻辑上关联 `groups`
- `payment_orders.plan_id` 会引用其主键，但 Ent schema 里未显式建 edge

### 5.5 支付域

<a id="payment_orders"></a>
#### `payment_orders`

含义：

- 支付订单主表
- 同时支持余额充值单和订阅购买单

核心字段：

- `user_id` (`bigint`): 用户 ID
- `user_email` (`varchar(255)`): 下单时用户邮箱快照
- `user_name` (`varchar(100)`): 下单时用户名快照
- `user_notes` (`text`): 用户备注快照
- `amount` (`decimal(20,2)`): 标价金额
- `pay_amount` (`decimal(20,2)`): 实付金额
- `fee_rate` (`decimal(10,4)`): 手续费率
- `recharge_code` (`varchar(64)`): 充值码或业务码
- `out_trade_no` (`varchar(64)`): 商户单号
- `payment_type` (`varchar(30)`): 支付方式
- `payment_trade_no` (`varchar(128)`): 第三方流水号
- `pay_url` (`text`): 支付链接
- `qr_code` (`text`): 二维码内容
- `qr_code_img` (`text`): 二维码图片
- `order_type` (`varchar(20)`): 订单类型，余额/订阅等
- `plan_id` (`bigint`): 套餐 ID
- `subscription_group_id` (`bigint`): 订阅分组 ID
- `subscription_days` (`integer`): 订阅时长
- `provider_instance_id` (`varchar(64)`): 支付实例 ID
- `provider_key` (`varchar(30)`): 支付提供方 key
- `provider_snapshot` (`jsonb`): 提供方配置快照
- `status` (`varchar(30)`): 订单状态
- `refund_amount` (`decimal(20,2)`): 退款金额
- `refund_reason` (`text`): 退款原因
- `refund_at` (`timestamptz`): 退款时间
- `force_refund` (`boolean`): 是否强制退款
- `refund_requested_at` (`timestamptz`): 发起退款时间
- `refund_request_reason` (`text`): 退款申请原因
- `refund_requested_by` (`varchar(20)`): 退款申请人
- `expires_at` (`timestamptz`): 订单过期时间
- `paid_at` (`timestamptz`): 支付时间
- `completed_at` (`timestamptz`): 完成时间
- `failed_at` (`timestamptz`): 失败时间
- `failed_reason` (`text`): 失败原因
- `client_ip` (`varchar(50)`): 客户端 IP
- `src_host` (`varchar(255)`): 来源 host
- `src_url` (`text`): 来源 URL

关联：

- 多对一 `users`
- 逻辑上关联 `subscription_plans`、`groups`、`payment_provider_instances`

<a id="payment_provider_instances"></a>
#### `payment_provider_instances`

含义：

- 支付通道实例配置表

核心字段：

- `provider_key` (`varchar(30)`): 支付通道类型
- `name` (`varchar(100)`): 实例名称
- `config` (`text`): 加密配置
- `supported_types` (`varchar(200)`): 支持的支付类型
- `enabled` (`boolean`): 是否启用
- `payment_mode` (`varchar(20)`): 支付模式
- `sort_order` (`integer`): 排序
- `limits` (`text`): 限制配置
- `refund_enabled` (`boolean`): 是否支持退款
- `allow_user_refund` (`boolean`): 是否允许用户发起退款

关联：

- `payment_orders.provider_instance_id` 逻辑引用它

<a id="payment_audit_logs"></a>
#### `payment_audit_logs`

含义：

- 支付操作审计日志

核心字段：

- `order_id` (`varchar(64)`): 对应订单 ID，注意这里用字符串存储
- `action` (`varchar(50)`): 操作类型
- `detail` (`text`): 详情
- `operator` (`varchar(100)`): 操作人
- `created_at` (`timestamptz`): 时间

关联：

- 逻辑上关联 `payment_orders`

### 5.6 公告与通知域

<a id="announcements"></a>
#### `announcements`

含义：

- 公告主表

核心字段：

- `title` (`varchar(200)`): 标题
- `content` (`text`): 内容
- `status` (`varchar(20)`): draft/active/archived
- `notify_mode` (`varchar(20)`): silent/popup
- `targeting` (`jsonb`): 展示规则 JSON
- `starts_at` (`timestamptz`): 生效开始时间
- `ends_at` (`timestamptz`): 生效结束时间
- `created_by` (`bigint`): 创建人
- `updated_by` (`bigint`): 更新人

关联：

- 1 对多 `announcement_reads`

<a id="announcement_reads"></a>
#### `announcement_reads`

含义：

- 用户公告已读记录

核心字段：

- `announcement_id` (`bigint`): 对应公告
- `user_id` (`bigint`): 对应用户
- `read_at` (`timestamptz`): 首次已读时间

关联：

- 多对一 `announcements`
- 多对一 `users`

### 5.7 使用记录与幂等域

<a id="usage_logs"></a>
#### `usage_logs`

含义：

- 请求结算与审计主表
- 记录一次 API 调用的执行结果和计费结果

核心字段：

- `user_id` (`bigint`): 对应用户
- `api_key_id` (`bigint`): 对应 API Key
- `account_id` (`bigint`): 对应账号
- `request_id` (`varchar(64)`): 请求 ID
- `model` (`varchar(100)`): 模型名
- `requested_model` (`varchar(100)`): 用户请求模型
- `upstream_model` (`varchar(100)`): 实际上游模型
- `channel_id` (`bigint`): 渠道 ID
- `model_mapping_chain` (`varchar(500)`): 模型映射链
- `billing_tier` (`varchar(50)`): 计费层级
- `billing_mode` (`varchar(20)`): token/per_request/image
- `group_id` (`bigint`): 所属分组
- `subscription_id` (`bigint`): 所属订阅
- `input_tokens` (`integer`): 输入 token 数
- `output_tokens` (`integer`): 输出 token 数
- `cache_creation_tokens` (`integer`): cache write token 数
- `cache_read_tokens` (`integer`): cache read token 数
- `cache_creation_5m_tokens` (`integer`): 5 分钟缓存写入 token 数
- `cache_creation_1h_tokens` (`integer`): 1 小时缓存写入 token 数
- `input_cost` (`decimal(20,10)`): 输入成本
- `output_cost` (`decimal(20,10)`): 输出成本
- `cache_creation_cost` (`decimal(20,10)`): 缓存写入成本
- `cache_read_cost` (`decimal(20,10)`): 缓存读取成本
- `total_cost` (`decimal(20,10)`): 总成本
- `actual_cost` (`decimal(20,10)`): 实际结算成本
- `rate_multiplier` (`decimal(10,4)`): 分组倍率快照
- `account_rate_multiplier` (`decimal(10,4)`): 账号倍率快照
- `billing_type` (`smallint`): 计费类型
- `stream` (`boolean`): 是否流式
- `duration_ms` (`integer`): 总耗时
- `first_token_ms` (`integer`): 首 token 延迟
- `user_agent` (`varchar(512)`): 用户代理
- `ip_address` (`varchar(45)`): 来源 IP
- `image_count` (`integer`): 生成图片数
- `image_size` (`varchar(10)`): 图片尺寸档位
- `cache_ttl_overridden` (`boolean`): 是否覆盖缓存 TTL 计费
- `created_at` (`timestamptz`): 创建时间

关联：

- 多对一 `users`
- 多对一 `api_keys`
- 多对一 `accounts`
- 多对一 `groups`
- 多对一 `user_subscriptions`

<a id="idempotency_records"></a>
#### `idempotency_records`

含义：

- 幂等请求记录

核心字段：

- `scope` (`varchar(128)`): 幂等作用域
- `idempotency_key_hash` (`varchar(64)`): 幂等键哈希
- `request_fingerprint` (`varchar(64)`): 请求指纹
- `status` (`varchar(32)`): 处理状态
- `response_status` (`integer`): 缓存响应状态码
- `response_body` (`text`): 缓存响应体
- `error_reason` (`varchar(128)`): 错误原因
- `locked_until` (`timestamp`): processing 锁超时时间
- `expires_at` (`timestamp`): 记录过期时间

关联：

- 无显式业务外键，属于基础设施表

<a id="usage_cleanup_tasks"></a>
#### `usage_cleanup_tasks`

含义：

- 使用记录批量清理任务表

核心字段：

- `status` (`varchar(20)`): pending/running/succeeded/failed/canceled
- `filters` (`jsonb`): 清理条件 JSON
- `created_by` (`bigint`): 发起人
- `deleted_rows` (`bigint`): 已删除行数
- `error_message` (`varchar`): 错误信息
- `canceled_by` (`bigint`): 取消人
- `canceled_at` (`timestamp`): 取消时间
- `started_at` (`timestamp`): 启动时间
- `finished_at` (`timestamp`): 完成时间

关联：

- 逻辑上 `created_by`、`canceled_by` 关联 `users`

### 5.8 系统设置与安全域

<a id="settings"></a>
#### `settings`

含义：

- 系统设置键值表

核心字段：

- `key` (`varchar(100)`): 设置键
- `value` (`text`): 设置值，通常为字符串化 JSON 或纯文本
- `updated_at` (`timestamp`): 更新时间

关联：

- 无外键

<a id="security_secrets"></a>
#### `security_secrets`

含义：

- 系统级安全密钥表
- 例如 JWT secret、TOTP 加密密钥等

核心字段：

- `key` (`varchar(100)`): 密钥名称
- `value` (`text`): 密钥值

关联：

- 无外键

<a id="error_passthrough_rules"></a>
#### `error_passthrough_rules`

含义：

- 上游错误透传规则配置表

核心字段：

- `name` (`varchar(100)`): 规则名
- `enabled` (`boolean`): 是否启用
- `priority` (`integer`): 优先级
- `error_codes` (`jsonb`): 错误码匹配列表
- `keywords` (`jsonb`): 关键词匹配列表
- `match_mode` (`varchar(10)`): any/all
- `platforms` (`jsonb`): 适用平台
- `passthrough_code` (`boolean`): 是否透传原状态码
- `response_code` (`integer`): 自定义响应码
- `passthrough_body` (`boolean`): 是否透传原错误体
- `custom_message` (`text`): 自定义错误信息
- `skip_monitoring` (`boolean`): 是否跳过监控
- `description` (`text`): 描述

关联：

- 无外键

<a id="tls_fingerprint_profiles"></a>
#### `tls_fingerprint_profiles`

含义：

- TLS 指纹模板表

核心字段：

- `name` (`varchar(100)`): 模板名
- `description` (`text`): 描述
- `enable_grease` (`boolean`): 是否启用 GREASE
- `cipher_suites` (`jsonb`): 加密套件列表
- `curves` (`jsonb`): 曲线组
- `point_formats` (`jsonb`): 点格式
- `signature_algorithms` (`jsonb`): 签名算法
- `alpn_protocols` (`jsonb`): ALPN 协议列表
- `supported_versions` (`jsonb`): TLS 版本列表
- `key_share_groups` (`jsonb`): key share group
- `psk_modes` (`jsonb`): PSK mode
- `extensions` (`jsonb`): 扩展列表

关联：

- `accounts.extra.tls_fingerprint_profile_id` 逻辑引用该表

### 5.9 渠道监控域

<a id="channel_monitors"></a>
#### `channel_monitors`

含义：

- 渠道监控配置表
- 对某 provider/endpoint/api_key/model 组合做心跳检测

核心字段：

- `name` (`varchar(100)`): 监控名称
- `provider` (`varchar`): 平台
- `endpoint` (`varchar(500)`): 目标地址
- `api_key_encrypted` (`varchar`): 加密后的 API key
- `primary_model` (`varchar(200)`): 主检测模型
- `extra_models` (`jsonb`): 额外模型列表
- `group_name` (`varchar(100)`): 关联分组名
- `enabled` (`boolean`): 是否启用
- `interval_seconds` (`integer`): 检测间隔
- `last_checked_at` (`timestamp`): 最近检测时间
- `created_by` (`bigint`): 创建人
- `template_id` (`bigint`): 关联模板 ID
- `extra_headers` (`jsonb`): 请求头快照
- `body_override_mode` (`varchar(10)`): body 覆盖模式
- `body_override` (`jsonb`): body 覆盖 JSON

关联：

- 1 对多 `channel_monitor_histories`
- 1 对多 `channel_monitor_daily_rollups`
- 多对一 `channel_monitor_request_templates`

<a id="channel_monitor_histories"></a>
#### `channel_monitor_histories`

含义：

- 每次监控检测的明细记录表

核心字段：

- `monitor_id` (`bigint`): 关联监控
- `model` (`varchar(200)`): 检测模型
- `status` (`varchar`): 检测状态
- `latency_ms` (`integer`): 请求延迟
- `ping_latency_ms` (`integer`): ping 延迟
- `message` (`varchar(500)`): 说明
- `checked_at` (`timestamptz`): 检测时间

关联：

- 多对一 `channel_monitors`

<a id="channel_monitor_daily_rollups"></a>
#### `channel_monitor_daily_rollups`

含义：

- 渠道监控的日聚合表

核心字段：

- `monitor_id` (`bigint`): 对应监控项
- `model` (`varchar(200)`): 对应模型
- `bucket_date` (`date`): 统计日期
- `total_checks` (`integer`): 总检查次数
- `ok_count` (`integer`): 成功数
- `operational_count` (`integer`): 可运行状态次数
- `degraded_count` (`integer`): 降级状态次数
- `failed_count` (`integer`): 失败状态次数
- `error_count` (`integer`): 错误状态次数
- `sum_latency_ms` (`bigint`): 延迟总和
- `count_latency` (`integer`): 延迟样本数
- `sum_ping_latency_ms` (`bigint`): ping 延迟总和
- `count_ping_latency` (`integer`): ping 样本数
- `computed_at` (`timestamptz`): 聚合时间

关联：

- 多对一 `channel_monitors`

<a id="channel_monitor_request_templates"></a>
#### `channel_monitor_request_templates`

含义：

- 渠道监控请求模板表
- 可复用 headers/body 配置

核心字段：

- `name` (`varchar(100)`): 模板名
- `provider` (`varchar`): 平台
- `description` (`varchar(500)`): 描述
- `extra_headers` (`jsonb`): 扩展请求头
- `body_override_mode` (`varchar(10)`): off/merge/replace
- `body_override` (`jsonb`): body 覆盖 JSON

关联：

- 1 对多 `channel_monitors`

## 6. 主业务表的关键关系解释

### 6.1 用户如何获得调用能力

路径：

```text
users
  -> user_allowed_groups
  -> groups
  -> api_keys
```

解释：

- 用户先被授权可访问哪些分组
- 再创建绑定到某个分组的 API Key
- API Key 通过分组获得平台和策略约束

### 6.2 请求如何落到上游账号

路径：

```text
api_keys
  -> groups
  -> account_groups
  -> accounts
  -> proxies
```

解释：

- API Key 绑定分组
- 分组挂载多个账号
- 调度时从这些账号里选一个
- 账号可选配代理

### 6.3 订阅如何生效

路径：

```text
users
  -> user_subscriptions
  -> groups
```

解释：

- 订阅不是全局会员
- 而是“某个用户对某个分组”的使用资格和窗口配额

### 6.4 一次请求如何形成审计记录

路径：

```text
users
  -> api_keys
  -> groups
  -> accounts
  -> user_subscriptions
  -> usage_logs
```

解释：

- `usage_logs` 同时引用用户、API Key、账号、分组、订阅
- 因此它是平台结算和排障最重要的事实表

### 6.5 外部登录如何接入用户体系

路径：

```text
pending_auth_sessions
  -> identity_adoption_decisions
  -> auth_identities
  -> auth_identity_channels
  -> users
```

解释：

- OAuth 登录后先进入待决策会话
- 完成绑定/认领/注册决策
- 最终落到用户和身份表

## 7. 迁移中出现但未在 Ent schema 中完整展开的表

以下表从 migration 可以确认存在，但不在当前 `ent/schema` 列表中完整展开，通常属于运维、聚合、兼容或中间态用途：

- <a id="channels"></a>`channels`
- <a id="channel_groups"></a>`channel_groups`
- <a id="channel_model_pricing"></a>`channel_model_pricing`
- <a id="channel_pricing_intervals"></a>`channel_pricing_intervals`
- <a id="scheduler_outbox"></a>`scheduler_outbox`
- <a id="billing_usage_entries"></a>`billing_usage_entries`
- <a id="usage_billing_dedup"></a>`usage_billing_dedup`
- <a id="usage_billing_dedup_archive"></a>`usage_billing_dedup_archive`
- <a id="ops_error_logs"></a>`ops_error_logs`
- <a id="ops_retry_attempts"></a>`ops_retry_attempts`
- <a id="ops_system_metrics"></a>`ops_system_metrics`
- <a id="ops_job_heartbeats"></a>`ops_job_heartbeats`
- <a id="ops_alert_rules"></a>`ops_alert_rules`
- <a id="ops_alert_events"></a>`ops_alert_events`
- <a id="ops_alert_silences"></a>`ops_alert_silences`
- <a id="ops_metrics_hourly"></a>`ops_metrics_hourly`
- <a id="ops_metrics_daily"></a>`ops_metrics_daily`
- <a id="ops_system_logs"></a>`ops_system_logs`
- <a id="ops_system_log_cleanup_audits"></a>`ops_system_log_cleanup_audits`
- <a id="usage_dashboard_hourly"></a>`usage_dashboard_hourly`
- <a id="usage_dashboard_daily"></a>`usage_dashboard_daily`
- <a id="usage_dashboard_hourly_users"></a>`usage_dashboard_hourly_users`
- <a id="usage_dashboard_daily_users"></a>`usage_dashboard_daily_users`
- <a id="usage_dashboard_aggregation_watermark"></a>`usage_dashboard_aggregation_watermark`
- <a id="channel_monitor_aggregation_watermark"></a>`channel_monitor_aggregation_watermark`
- <a id="channel_account_stats_pricing_rules"></a>`channel_account_stats_pricing_rules`
- <a id="channel_account_stats_model_pricing"></a>`channel_account_stats_model_pricing`
- <a id="channel_account_stats_pricing_intervals"></a>`channel_account_stats_pricing_intervals`
- <a id="content_moderation_logs"></a>`content_moderation_logs`
- <a id="scheduled_test_plans"></a>`scheduled_test_plans`
- <a id="scheduled_test_results"></a>`scheduled_test_results`
- <a id="user_affiliates"></a>`user_affiliates`
- <a id="user_affiliate_ledger"></a>`user_affiliate_ledger`
- <a id="user_provider_default_grants"></a>`user_provider_default_grants`
- <a id="user_avatars"></a>`user_avatars`
- <a id="auth_identity_migration_reports"></a>`auth_identity_migration_reports`
- <a id="orphan_allowed_groups_audit"></a>`orphan_allowed_groups_audit`

这些表大多属于：

- 运维监控
- 聚合统计
- 后台任务
- 数据迁移/兼容
- 渠道定价扩展
- 返利与风控

如果你要继续深入数据库，我建议下一步单独再写一份：

- `research/database-ops-and-aggregation.md`

专门补这些 migration-only 表。

## 8. 结论

Sub2API 的数据库可以分成五层：

1. 用户与认证层
2. API Key / 分组 / 账号资源层
3. 订阅与支付商业层
4. 使用记录与审计层
5. 运维、聚合与控制层

其中最关键的事实表和主干关系是：

```text
users
  -> api_keys
  -> groups
  -> accounts
  -> usage_logs
```

以及：

```text
users
  -> user_subscriptions
  -> groups
```

前者决定“请求怎么跑”，后者决定“资格和额度怎么生效”。
