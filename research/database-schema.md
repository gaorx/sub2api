# Sub2API 数据库表结构调研

## 1. 说明

本文件基于两部分来源整理：

- `backend/ent/schema/*.go`
- `backend/migrations/*.sql`

需要先说明一个边界：

1. `ent/schema` 覆盖了绝大多数主业务表，是本文件的重点。
2. 还有一部分运维、聚合、历史兼容表是直接在 SQL migration 里维护的，不完全体现在 Ent schema 中。

因此本文分两层：

- 第一层：主业务表字典
- 第二层：迁移中出现但未在 Ent schema 完整建模的辅助表

## 2. 表关系总览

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

## 3. 按业务域划分的表

### 3.1 用户与认证域

#### `users`

含义：

- 平台用户主表

核心字段：

- `email`
  用户邮箱，登录主标识之一
- `password_hash`
  密码哈希
- `role`
  角色，通常是 `admin` 或 `user`
- `balance`
  用户余额
- `concurrency`
  用户级并发额度
- `status`
  用户状态
- `username`
  展示用用户名
- `notes`
  管理备注
- `totp_secret_encrypted`
  TOTP 密钥密文
- `totp_enabled`
  是否开启 2FA
- `signup_source`
  注册来源，如 `email/github/google/wechat`
- `last_login_at`
  最近登录时间
- `last_active_at`
  最近活跃时间
- `balance_notify_enabled`
  是否启用余额提醒
- `balance_notify_threshold_type`
  余额提醒阈值类型
- `balance_notify_threshold`
  余额提醒阈值
- `balance_notify_extra_emails`
  额外通知邮箱
- `total_recharged`
  累计充值金额
- `rpm_limit`
  用户级 RPM 限制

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

#### `auth_identities`

含义：

- 用户登录身份主表
- 统一抽象 email/github/google/linuxdo/oidc/wechat 等认证来源

核心字段：

- `user_id`
  所属用户
- `provider_type`
  提供方类型
- `provider_key`
  提供方业务键
- `provider_subject`
  提供方 subject / openid / 用户唯一标识
- `verified_at`
  认证或绑定确认时间
- `issuer`
  OIDC 等场景下的 issuer
- `metadata`
  提供方附加元信息

关联：

- 多对一 `users`
- 1 对多 `auth_identity_channels`
- 1 对多 `identity_adoption_decisions`

#### `auth_identity_channels`

含义：

- 认证身份在具体 channel / app 维度下的标识映射
- 适合多微信渠道、多 appid、多登录通道场景

核心字段：

- `identity_id`
  对应 `auth_identities.id`
- `provider_type`
  提供方类型
- `provider_key`
  提供方业务键
- `channel`
  渠道名
- `channel_app_id`
  渠道 app id
- `channel_subject`
  渠道内 subject
- `metadata`
  渠道补充信息

关联：

- 多对一 `auth_identities`

#### `pending_auth_sessions`

含义：

- OAuth / 外部登录完成后，进入“待决策”阶段的短期会话
- 解决注册、绑定、认领已有用户等复杂流程

核心字段：

- `session_token`
  短期会话 token
- `intent`
  流程意图，如登录、绑定当前用户、按邮箱认领
- `provider_type`
  来源身份提供方
- `provider_key`
  来源 provider key
- `provider_subject`
  来源 provider subject
- `target_user_id`
  目标用户，可空
- `redirect_to`
  完成后跳转地址
- `resolved_email`
  解析出的邮箱
- `registration_password_hash`
  待创建账号的密码哈希
- `upstream_identity_claims`
  上游身份 claims
- `local_flow_state`
  本地流程状态
- `browser_session_key`
  浏览器会话关联键
- `completion_code_hash`
  完成码哈希
- `completion_code_expires_at`
  完成码过期时间
- `email_verified_at`
  邮箱校验完成时间
- `password_verified_at`
  密码校验完成时间
- `totp_verified_at`
  TOTP 校验完成时间
- `expires_at`
  会话过期时间
- `consumed_at`
  是否已消费

关联：

- 多对一 `users`，通过 `target_user_id`
- 1 对 1 `identity_adoption_decisions`

#### `identity_adoption_decisions`

含义：

- 待决策认证流程中，是否采用外部身份头像/昵称等资料的决定记录

核心字段：

- `pending_auth_session_id`
  对应待处理认证会话
- `identity_id`
  对应认证身份，可空
- `adopt_display_name`
  是否采用外部昵称
- `adopt_avatar`
  是否采用外部头像
- `decided_at`
  决策时间

关联：

- 1 对 1 `pending_auth_sessions`
- 多对一 `auth_identities`

### 3.2 用户授权与自定义属性域

#### `user_allowed_groups`

含义：

- 用户可使用哪些分组的授权中间表

核心字段：

- `user_id`
- `group_id`
- `created_at`

关联：

- 多对一 `users`
- 多对一 `groups`

#### `user_attribute_definitions`

含义：

- 用户自定义属性定义表
- 用于扩展字段，如公司、手机号、工号等

核心字段：

- `key`
  属性键
- `name`
  展示名称
- `description`
  描述
- `type`
  字段类型
- `options`
  下拉选项等 JSON 配置
- `required`
  是否必填
- `validation`
  校验规则
- `placeholder`
  占位提示
- `display_order`
  显示顺序
- `enabled`
  是否启用

关联：

- 1 对多 `user_attribute_values`

#### `user_attribute_values`

含义：

- 用户自定义属性值表

核心字段：

- `user_id`
  对应用户
- `attribute_id`
  对应属性定义
- `value`
  属性值，统一以字符串存储

关联：

- 多对一 `users`
- 多对一 `user_attribute_definitions`

### 3.3 API Key、分组、账号与代理域

#### `groups`

含义：

- 平台最核心的策略边界
- 同时承载平台、计费、订阅、模型能力、路由限制等策略

核心字段：

- `name`
  分组名
- `description`
  分组描述
- `rate_multiplier`
  分组倍率
- `is_exclusive`
  是否排他分组
- `status`
  分组状态
- `platform`
  所属平台，如 anthropic/openai/gemini/antigravity
- `subscription_type`
  订阅模式或标准模式
- `daily_limit_usd`
  日限额
- `weekly_limit_usd`
  周限额
- `monthly_limit_usd`
  月限额
- `default_validity_days`
  默认有效期
- `allow_image_generation`
  是否允许图片能力
- `image_rate_independent`
  图片倍率是否独立
- `image_rate_multiplier`
  图片独立倍率
- `image_price_1k` / `image_price_2k` / `image_price_4k`
  图片价格档位
- `claude_code_only`
  是否仅允许 Claude Code 客户端
- `fallback_group_id`
  降级分组
- `fallback_group_id_on_invalid_request`
  无效请求降级分组
- `model_routing`
  模型路由配置
- `model_routing_enabled`
  是否启用模型路由
- `mcp_xml_inject`
  是否注入 MCP XML 提示
- `supported_model_scopes`
  支持的模型范围
- `sort_order`
  排序
- `allow_messages_dispatch`
  是否允许 OpenAI messages 调度
- `require_oauth_only`
  是否要求仅 OAuth 账号
- `require_privacy_set`
  是否要求 privacy 已设置
- `default_mapped_model`
  默认映射模型
- `messages_dispatch_model_config`
  Messages 调度模型配置
- `rpm_limit`
  分组级 RPM 限制

关联：

- 1 对多 `api_keys`
- 1 对多 `redeem_codes`
- 1 对多 `user_subscriptions`
- 1 对多 `usage_logs`
- 多对多 `accounts`，通过 `account_groups`
- 多对多 `users`，通过 `user_allowed_groups`

#### `api_keys`

含义：

- 用户实际对外使用的调用凭证

核心字段：

- `user_id`
  所属用户
- `key`
  API Key 明文或业务 token
- `name`
  名称
- `group_id`
  绑定分组，可空
- `status`
  状态
- `last_used_at`
  最近使用时间
- `ip_whitelist`
  IP 白名单
- `ip_blacklist`
  IP 黑名单
- `quota`
  总额度
- `quota_used`
  已用额度
- `expires_at`
  过期时间
- `rate_limit_5h`
  5 小时速率额度
- `rate_limit_1d`
  1 天速率额度
- `rate_limit_7d`
  7 天速率额度
- `usage_5h`
  当前 5h 已用
- `usage_1d`
  当前 1d 已用
- `usage_7d`
  当前 7d 已用
- `window_5h_start`
  5h 窗口起点
- `window_1d_start`
  1d 窗口起点
- `window_7d_start`
  7d 窗口起点

关联：

- 多对一 `users`
- 多对一 `groups`
- 1 对多 `usage_logs`

#### `accounts`

含义：

- 实际向上游发请求的账号/凭证资源池

核心字段：

- `name`
  账号显示名
- `notes`
  备注
- `platform`
  平台
- `type`
  账号类型，如 oauth/apikey/upstream/bedrock/service_account
- `credentials`
  凭证 JSON
- `extra`
  扩展配置 JSON
- `proxy_id`
  代理 ID
- `concurrency`
  最大并发
- `load_factor`
  负载因子
- `priority`
  调度优先级
- `rate_multiplier`
  账号倍率
- `status`
  状态
- `error_message`
  当前错误信息
- `last_used_at`
  最近使用时间
- `expires_at`
  账号过期时间
- `auto_pause_on_expired`
  过期是否自动暂停
- `schedulable`
  是否可调度
- `rate_limited_at`
  限流发生时间
- `rate_limit_reset_at`
  限流恢复时间
- `overload_until`
  过载恢复时间
- `temp_unschedulable_until`
  临时不可调度恢复时间
- `temp_unschedulable_reason`
  临时不可调度原因
- `session_window_start`
  会话窗口开始
- `session_window_end`
  会话窗口结束
- `session_window_status`
  会话窗口状态

关联：

- 多对多 `groups`，通过 `account_groups`
- 多对一 `proxies`
- 1 对多 `usage_logs`

#### `account_groups`

含义：

- `accounts` 和 `groups` 的多对多中间表
- 除了关联关系还保存分组内优先级

核心字段：

- `account_id`
- `group_id`
- `priority`
  账号在该分组下的优先级
- `created_at`

关联：

- 多对一 `accounts`
- 多对一 `groups`

#### `proxies`

含义：

- 代理配置表

核心字段：

- `name`
  代理名称
- `protocol`
  协议
- `host`
  主机
- `port`
  端口
- `username`
  用户名
- `password`
  密码
- `status`
  状态

关联：

- 1 对多 `accounts`

### 3.4 订阅、兑换与优惠域

#### `user_subscriptions`

含义：

- 用户在某个分组上的订阅关系

核心字段：

- `user_id`
- `group_id`
- `starts_at`
  订阅开始时间
- `expires_at`
  订阅结束时间
- `status`
  订阅状态
- `daily_window_start`
  日窗口起点
- `weekly_window_start`
  周窗口起点
- `monthly_window_start`
  月窗口起点
- `daily_usage_usd`
  日已用
- `weekly_usage_usd`
  周已用
- `monthly_usage_usd`
  月已用
- `assigned_by`
  分配人
- `assigned_at`
  分配时间
- `notes`
  备注

关联：

- 多对一 `users`
- 多对一 `groups`
- 多对一 `users`，通过 `assigned_by`
- 1 对多 `usage_logs`

#### `redeem_codes`

含义：

- 兑换码表
- 可用于余额、并发、订阅、邀请码等

核心字段：

- `code`
  兑换码
- `type`
  类型
- `value`
  面值
- `status`
  是否已用
- `used_by`
  使用用户
- `used_at`
  使用时间
- `notes`
  备注
- `group_id`
  指定分组
- `validity_days`
  订阅型兑换码有效天数等

关联：

- 多对一 `users`，通过 `used_by`
- 多对一 `groups`

#### `promo_codes`

含义：

- 注册/活动优惠码表
- 支持多次使用并限制次数

核心字段：

- `code`
  优惠码
- `bonus_amount`
  赠送金额
- `max_uses`
  最大使用次数
- `used_count`
  已使用次数
- `status`
  状态
- `expires_at`
  过期时间
- `notes`
  备注

关联：

- 1 对多 `promo_code_usages`

#### `promo_code_usages`

含义：

- 优惠码使用记录

核心字段：

- `promo_code_id`
  对应优惠码
- `user_id`
  使用用户
- `bonus_amount`
  实际赠送金额
- `used_at`
  使用时间

关联：

- 多对一 `promo_codes`
- 多对一 `users`

#### `subscription_plans`

含义：

- 订阅商品/套餐表

核心字段：

- `group_id`
  套餐对应分组
- `name`
  套餐名
- `description`
  描述
- `price`
  售价
- `original_price`
  原价
- `validity_days`
  有效时长
- `validity_unit`
  单位
- `features`
  功能说明
- `product_name`
  商品名
- `for_sale`
  是否在售
- `sort_order`
  排序

关联：

- 逻辑上关联 `groups`
- `payment_orders.plan_id` 会引用其主键，但 Ent schema 里未显式建 edge

### 3.5 支付域

#### `payment_orders`

含义：

- 支付订单主表
- 同时支持余额充值单和订阅购买单

核心字段：

- `user_id`
  用户 ID
- `user_email`
  下单时用户邮箱快照
- `user_name`
  下单时用户名快照
- `user_notes`
  用户备注快照
- `amount`
  标价金额
- `pay_amount`
  实付金额
- `fee_rate`
  手续费率
- `recharge_code`
  充值码或业务码
- `out_trade_no`
  商户单号
- `payment_type`
  支付方式
- `payment_trade_no`
  第三方流水号
- `pay_url`
  支付链接
- `qr_code`
  二维码内容
- `qr_code_img`
  二维码图片
- `order_type`
  订单类型，余额/订阅等
- `plan_id`
  套餐 ID
- `subscription_group_id`
  订阅分组 ID
- `subscription_days`
  订阅时长
- `provider_instance_id`
  支付实例 ID
- `provider_key`
  支付提供方 key
- `provider_snapshot`
  提供方配置快照
- `status`
  订单状态
- `refund_amount`
  退款金额
- `refund_reason`
  退款原因
- `refund_at`
  退款时间
- `force_refund`
  是否强制退款
- `refund_requested_at`
  发起退款时间
- `refund_request_reason`
  退款申请原因
- `refund_requested_by`
  退款申请人
- `expires_at`
  订单过期时间
- `paid_at`
  支付时间
- `completed_at`
  完成时间
- `failed_at`
  失败时间
- `failed_reason`
  失败原因
- `client_ip`
  客户端 IP
- `src_host`
  来源 host
- `src_url`
  来源 URL

关联：

- 多对一 `users`
- 逻辑上关联 `subscription_plans`、`groups`、`payment_provider_instances`

#### `payment_provider_instances`

含义：

- 支付通道实例配置表

核心字段：

- `provider_key`
  支付通道类型
- `name`
  实例名称
- `config`
  加密配置
- `supported_types`
  支持的支付类型
- `enabled`
  是否启用
- `payment_mode`
  支付模式
- `sort_order`
  排序
- `limits`
  限制配置
- `refund_enabled`
  是否支持退款
- `allow_user_refund`
  是否允许用户发起退款

关联：

- `payment_orders.provider_instance_id` 逻辑引用它

#### `payment_audit_logs`

含义：

- 支付操作审计日志

核心字段：

- `order_id`
  对应订单 ID，注意这里用字符串存储
- `action`
  操作类型
- `detail`
  详情
- `operator`
  操作人
- `created_at`
  时间

关联：

- 逻辑上关联 `payment_orders`

### 3.6 公告与通知域

#### `announcements`

含义：

- 公告主表

核心字段：

- `title`
  标题
- `content`
  内容
- `status`
  draft/active/archived
- `notify_mode`
  silent/popup
- `targeting`
  展示规则 JSON
- `starts_at`
  生效开始时间
- `ends_at`
  生效结束时间
- `created_by`
  创建人
- `updated_by`
  更新人

关联：

- 1 对多 `announcement_reads`

#### `announcement_reads`

含义：

- 用户公告已读记录

核心字段：

- `announcement_id`
- `user_id`
- `read_at`
  首次已读时间

关联：

- 多对一 `announcements`
- 多对一 `users`

### 3.7 使用记录与幂等域

#### `usage_logs`

含义：

- 请求结算与审计主表
- 记录一次 API 调用的执行结果和计费结果

核心字段：

- `user_id`
- `api_key_id`
- `account_id`
- `request_id`
  请求 ID
- `model`
  模型名
- `requested_model`
  用户请求模型
- `upstream_model`
  实际上游模型
- `channel_id`
  渠道 ID
- `model_mapping_chain`
  模型映射链
- `billing_tier`
  计费层级
- `billing_mode`
  token/per_request/image
- `group_id`
  所属分组
- `subscription_id`
  所属订阅
- `input_tokens`
- `output_tokens`
- `cache_creation_tokens`
- `cache_read_tokens`
- `cache_creation_5m_tokens`
- `cache_creation_1h_tokens`
- `input_cost`
- `output_cost`
- `cache_creation_cost`
- `cache_read_cost`
- `total_cost`
- `actual_cost`
- `rate_multiplier`
  分组倍率快照
- `account_rate_multiplier`
  账号倍率快照
- `billing_type`
  计费类型
- `stream`
  是否流式
- `duration_ms`
  总耗时
- `first_token_ms`
  首 token 延迟
- `user_agent`
  用户代理
- `ip_address`
  来源 IP
- `image_count`
  生成图片数
- `image_size`
  图片尺寸档位
- `cache_ttl_overridden`
  是否覆盖缓存 TTL 计费
- `created_at`
  创建时间

关联：

- 多对一 `users`
- 多对一 `api_keys`
- 多对一 `accounts`
- 多对一 `groups`
- 多对一 `user_subscriptions`

#### `idempotency_records`

含义：

- 幂等请求记录

核心字段：

- `scope`
  幂等作用域
- `idempotency_key_hash`
  幂等键哈希
- `request_fingerprint`
  请求指纹
- `status`
  处理状态
- `response_status`
  缓存响应状态码
- `response_body`
  缓存响应体
- `error_reason`
  错误原因
- `locked_until`
  processing 锁超时时间
- `expires_at`
  记录过期时间

关联：

- 无显式业务外键，属于基础设施表

#### `usage_cleanup_tasks`

含义：

- 使用记录批量清理任务表

核心字段：

- `status`
  pending/running/succeeded/failed/canceled
- `filters`
  清理条件 JSON
- `created_by`
  发起人
- `deleted_rows`
  已删除行数
- `error_message`
  错误信息
- `canceled_by`
  取消人
- `canceled_at`
  取消时间
- `started_at`
  启动时间
- `finished_at`
  完成时间

关联：

- 逻辑上 `created_by`、`canceled_by` 关联 `users`

### 3.8 系统设置与安全域

#### `settings`

含义：

- 系统设置键值表

核心字段：

- `key`
  设置键
- `value`
  设置值，通常为字符串化 JSON 或纯文本
- `updated_at`
  更新时间

关联：

- 无外键

#### `security_secrets`

含义：

- 系统级安全密钥表
- 例如 JWT secret、TOTP 加密密钥等

核心字段：

- `key`
  密钥名称
- `value`
  密钥值

关联：

- 无外键

#### `error_passthrough_rules`

含义：

- 上游错误透传规则配置表

核心字段：

- `name`
  规则名
- `enabled`
  是否启用
- `priority`
  优先级
- `error_codes`
  错误码匹配列表
- `keywords`
  关键词匹配列表
- `match_mode`
  any/all
- `platforms`
  适用平台
- `passthrough_code`
  是否透传原状态码
- `response_code`
  自定义响应码
- `passthrough_body`
  是否透传原错误体
- `custom_message`
  自定义错误信息
- `skip_monitoring`
  是否跳过监控
- `description`
  描述

关联：

- 无外键

#### `tls_fingerprint_profiles`

含义：

- TLS 指纹模板表

核心字段：

- `name`
  模板名
- `description`
  描述
- `enable_grease`
  是否启用 GREASE
- `cipher_suites`
  加密套件列表
- `curves`
  曲线组
- `point_formats`
  点格式
- `signature_algorithms`
  签名算法
- `alpn_protocols`
  ALPN 协议列表
- `supported_versions`
  TLS 版本列表
- `key_share_groups`
  key share group
- `psk_modes`
  PSK mode
- `extensions`
  扩展列表

关联：

- `accounts.extra.tls_fingerprint_profile_id` 逻辑引用该表

### 3.9 渠道监控域

#### `channel_monitors`

含义：

- 渠道监控配置表
- 对某 provider/endpoint/api_key/model 组合做心跳检测

核心字段：

- `name`
  监控名称
- `provider`
  平台
- `endpoint`
  目标地址
- `api_key_encrypted`
  加密后的 API key
- `primary_model`
  主检测模型
- `extra_models`
  额外模型列表
- `group_name`
  关联分组名
- `enabled`
  是否启用
- `interval_seconds`
  检测间隔
- `last_checked_at`
  最近检测时间
- `created_by`
  创建人
- `template_id`
  关联模板 ID
- `extra_headers`
  请求头快照
- `body_override_mode`
  body 覆盖模式
- `body_override`
  body 覆盖 JSON

关联：

- 1 对多 `channel_monitor_histories`
- 1 对多 `channel_monitor_daily_rollups`
- 多对一 `channel_monitor_request_templates`

#### `channel_monitor_histories`

含义：

- 每次监控检测的明细记录表

核心字段：

- `monitor_id`
  关联监控
- `model`
  检测模型
- `status`
  检测状态
- `latency_ms`
  请求延迟
- `ping_latency_ms`
  ping 延迟
- `message`
  说明
- `checked_at`
  检测时间

关联：

- 多对一 `channel_monitors`

#### `channel_monitor_daily_rollups`

含义：

- 渠道监控的日聚合表

核心字段：

- `monitor_id`
- `model`
- `bucket_date`
  统计日期
- `total_checks`
  总检查次数
- `ok_count`
  成功数
- `operational_count`
- `degraded_count`
- `failed_count`
- `error_count`
- `sum_latency_ms`
  延迟总和
- `count_latency`
  延迟样本数
- `sum_ping_latency_ms`
  ping 延迟总和
- `count_ping_latency`
  ping 样本数
- `computed_at`
  聚合时间

关联：

- 多对一 `channel_monitors`

#### `channel_monitor_request_templates`

含义：

- 渠道监控请求模板表
- 可复用 headers/body 配置

核心字段：

- `name`
  模板名
- `provider`
  平台
- `description`
  描述
- `extra_headers`
  扩展请求头
- `body_override_mode`
  off/merge/replace
- `body_override`
  body 覆盖 JSON

关联：

- 1 对多 `channel_monitors`

## 4. 主业务表的关键关系解释

### 4.1 用户如何获得调用能力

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

### 4.2 请求如何落到上游账号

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

### 4.3 订阅如何生效

路径：

```text
users
  -> user_subscriptions
  -> groups
```

解释：

- 订阅不是全局会员
- 而是“某个用户对某个分组”的使用资格和窗口配额

### 4.4 一次请求如何形成审计记录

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

### 4.5 外部登录如何接入用户体系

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

## 5. 迁移中出现但未在 Ent schema 中完整展开的表

以下表从 migration 可以确认存在，但不在当前 `ent/schema` 列表中完整展开，通常属于运维、聚合、兼容或中间态用途：

- `channels`
- `channel_groups`
- `channel_model_pricing`
- `channel_pricing_intervals`
- `scheduler_outbox`
- `billing_usage_entries`
- `usage_billing_dedup`
- `usage_billing_dedup_archive`
- `ops_error_logs`
- `ops_retry_attempts`
- `ops_system_metrics`
- `ops_job_heartbeats`
- `ops_alert_rules`
- `ops_alert_events`
- `ops_alert_silences`
- `ops_metrics_hourly`
- `ops_metrics_daily`
- `ops_system_logs`
- `ops_system_log_cleanup_audits`
- `usage_dashboard_hourly`
- `usage_dashboard_daily`
- `usage_dashboard_hourly_users`
- `usage_dashboard_daily_users`
- `usage_dashboard_aggregation_watermark`
- `channel_monitor_aggregation_watermark`
- `channel_account_stats_pricing_rules`
- `channel_account_stats_model_pricing`
- `channel_account_stats_pricing_intervals`
- `content_moderation_logs`
- `scheduled_test_plans`
- `scheduled_test_results`
- `user_affiliates`
- `user_affiliate_ledger`
- `user_provider_default_grants`
- `user_avatars`
- `auth_identity_migration_reports`
- `orphan_allowed_groups_audit`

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

## 6. 结论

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

