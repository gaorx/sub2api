# service 包 Service / 方法 / 函数调研索引

本目录通过解析 `backend/internal/service` 的非测试源码自动生成，覆盖：

- 所有 `*Service` 结构体
- 所有 `Service` receiver 方法
- 所有包级函数
- 所有非 `Service` helper receiver 方法

说明：

- 作用说明优先来自源码注释；没有注释时，使用函数命名和签名进行保守推断。
- 参数说明使用通用命名规则推断，适合作为调研索引，但不能替代逐行阅读业务实现。
- 由于 `service` 包体量极大，这里按 `Service` 拆文件，便于查阅。

统计：

- Service 数量: 71
- Service 方法数量: 1604
- 相关构造/Provider 函数数量: 101
- 包级函数数量: 1622
- 非 Service helper receiver 方法数量: 646

## Service 列表

- [APIKeyService](services/a-p-i-key-service.md): 处理 `A P I Key` 相关业务逻辑的服务。 方法 40 个
- [AccountExpiryService](services/account-expiry-service.md): AccountExpiryService periodically pauses expired accounts when auto-pause is enabled. 方法 3 个
- [AccountService](services/account-service.md): AccountService 账号管理服务 方法 12 个
- [AccountTestService](services/account-test-service.md): AccountTestService handles account testing operations 方法 24 个
- [AccountUsageService](services/account-usage-service.md): AccountUsageService 账号使用量查询服务 方法 18 个
- [AffiliateService](services/affiliate-service.md): 处理 `Affiliate` 相关业务逻辑的服务。 方法 20 个
- [AnnouncementService](services/announcement-service.md): 处理 `Announcement` 相关业务逻辑的服务。 方法 8 个
- [AntigravityGatewayService](services/antigravity-gateway-service.md): AntigravityGatewayService 处理 Antigravity 平台的 API 转发 方法 45 个
- [AntigravityOAuthService](services/antigravity-o-auth-service.md): 处理 `Antigravity O Auth` 相关业务逻辑的服务。 方法 9 个
- [AuthPendingIdentityService](services/auth-pending-identity-service.md): 处理 `Auth Pending Identity` 相关业务逻辑的服务。 方法 8 个
- [AuthService](services/auth-service.md): AuthService 认证服务 方法 69 个
- [BackupService](services/backup-service.md): BackupService 数据库备份恢复服务 方法 30 个
- [BalanceNotifyService](services/balance-notify-service.md): BalanceNotifyService handles balance and quota threshold notifications. 方法 18 个
- [BillingCacheService](services/billing-cache-service.md): BillingCacheService 计费缓存服务 负责余额和订阅数据的缓存管理，提供高性能的计费资格检查 方法 27 个
- [BillingService](services/billing-service.md): BillingService 计费服务 方法 24 个
- [CRSSyncService](services/c-r-s-sync-service.md): 处理 `C R S Sync` 相关业务逻辑的服务。 方法 5 个
- [ChannelMonitorRequestTemplateService](services/channel-monitor-request-template-service.md): ChannelMonitorRequestTemplateService 模板管理 service。 方法 8 个
- [ChannelMonitorService](services/channel-monitor-service.md): ChannelMonitorService 渠道监控管理服务。 方法 24 个
- [ChannelService](services/channel-service.md): ChannelService 渠道管理服务 方法 23 个
- [ConcurrencyService](services/concurrency-service.md): ConcurrencyService manages concurrent request limiting for accounts and users 方法 13 个
- [ContentModerationService](services/content-moderation-service.md): 处理 `Content Moderation` 相关业务逻辑的服务。 方法 33 个
- [DashboardAggregationService](services/dashboard-aggregation-service.md): DashboardAggregationService 负责定时聚合与回填。 方法 9 个
- [DashboardService](services/dashboard-service.md): DashboardService 提供管理员仪表盘统计服务。 方法 23 个
- [DataManagementService](services/data-management-service.md): 处理 `Data Management` 相关业务逻辑的服务。 方法 20 个
- [DeferredService](services/deferred-service.md): DeferredService provides deferred batch update functionality 方法 4 个
- [EmailQueueService](services/email-queue-service.md): EmailQueueService 异步邮件队列服务 方法 6 个
- [EmailService](services/email-service.md): EmailService 邮件服务 方法 16 个
- [ErrorPassthroughService](services/error-passthrough-service.md): ErrorPassthroughService 错误透传规则服务 方法 17 个
- [GatewayService](services/gateway-service.md): GatewayService handles API gateway operations 方法 136 个
- [GeminiMessagesCompatService](services/gemini-messages-compat-service.md): 处理 `Gemini Messages Compat` 相关业务逻辑的服务。 方法 35 个
- [GeminiOAuthService](services/gemini-o-auth-service.md): 处理 `Gemini O Auth` 相关业务逻辑的服务。 方法 10 个
- [GeminiQuotaService](services/gemini-quota-service.md): 处理 `Gemini Quota` 相关业务逻辑的服务。 方法 4 个
- [GroupCapacityService](services/group-capacity-service.md): GroupCapacityService aggregates per-group capacity from runtime data. 方法 2 个
- [GroupService](services/group-service.md): GroupService 分组管理服务 方法 7 个
- [IdempotencyCleanupService](services/idempotency-cleanup-service.md): IdempotencyCleanupService 定期清理已过期的幂等记录，避免表无限增长。 方法 4 个
- [IdentityService](services/identity-service.md): IdentityService 管理OAuth账号的请求身份指纹 方法 5 个
- [OAuthService](services/o-auth-service.md): OAuthService handles OAuth authentication flows 方法 11 个
- [OpenAIGatewayService](services/open-a-i-gateway-service.md): OpenAIGatewayService handles OpenAI API gateway operations 方法 175 个
- [OpenAIOAuthService](services/open-a-i-o-auth-service.md): OpenAIOAuthService handles OpenAI OAuth authentication flows 方法 9 个
- [OpsAggregationService](services/ops-aggregation-service.md): OpsAggregationService periodically backfills ops_metrics_hourly / ops_metrics_daily for stable long-window dashboard queries. It is safe to run in multi-replica deployments when Redis is available (leader lock). 方法 9 个
- [OpsAlertEvaluatorService](services/ops-alert-evaluator-service.md): 处理 `Ops Alert Evaluator` 相关业务逻辑的服务。 方法 14 个
- [OpsCleanupService](services/ops-cleanup-service.md): OpsCleanupService periodically deletes old ops data to prevent unbounded DB growth. - Scheduling: 5-field cron spec (minute hour dom month dow). - Multi-instance: best-effort Redis leader lock so only one node runs cleanup. - Safety: deletes in batches to avoid long transactions. 附带：在 runCleanupOnce 末尾调用 ChannelMonitorService.RunDailyMaintenance， 统一共享 cron schedule + leader lock + heartbeat，避免再引一套调度。 方法 13 个
- [OpsScheduledReportService](services/ops-scheduled-report-service.md): 处理 `Ops Scheduled Report` 相关业务逻辑的服务。 方法 13 个
- [OpsService](services/ops-service.md): OpsService provides ingestion and query APIs for the Ops monitoring module. 方法 68 个
- [PaymentConfigService](services/payment-config-service.md): PaymentConfigService manages payment configuration and CRUD for provider instances, channels, and subscription plans. 方法 36 个
- [PaymentOrderExpiryService](services/payment-order-expiry-service.md): PaymentOrderExpiryService periodically expires timed-out payment orders. 方法 3 个
- [PaymentResumeService](services/payment-resume-service.md): 处理 `Payment Resume` 相关业务逻辑的服务。 方法 10 个
- [PaymentService](services/payment-service.md): 处理 `Payment` 相关业务逻辑的服务。 方法 76 个
- [PricingService](services/pricing-service.md): PricingService 动态价格服务 方法 21 个
- [PromoService](services/promo-service.md): PromoService 优惠码服务 方法 11 个
- [ProxyService](services/proxy-service.md): ProxyService 代理管理服务 方法 8 个
- [RateLimitService](services/rate-limit-service.md): RateLimitService 处理限流和过载状态管理 方法 36 个
- [RedeemService](services/redeem-service.md): RedeemService 兑换码服务 方法 17 个
- [ScheduledTestRunnerService](services/scheduled-test-runner-service.md): ScheduledTestRunnerService periodically scans due test plans and executes them. 方法 5 个
- [ScheduledTestService](services/scheduled-test-service.md): ScheduledTestService provides CRUD operations for scheduled test plans and results. 方法 7 个
- [SchedulerSnapshotService](services/scheduler-snapshot-service.md): 处理 `Scheduler Snapshot` 相关业务逻辑的服务。 方法 33 个
- [SettingService](services/setting-service.md): SettingService 系统设置服务 方法 95 个
- [SubscriptionExpiryService](services/subscription-expiry-service.md): SubscriptionExpiryService periodically updates expired subscription status. 方法 3 个
- [SubscriptionService](services/subscription-service.md): SubscriptionService 订阅服务 方法 30 个
- [SystemOperationLockService](services/system-operation-lock-service.md): 处理 `System Operation Lock` 相关业务逻辑的服务。 方法 4 个
- [TLSFingerprintProfileService](services/t-l-s-fingerprint-profile-service.md): TLSFingerprintProfileService TLS 指纹模板管理服务 方法 13 个
- [TimingWheelService](services/timing-wheel-service.md): TimingWheelService wraps go-zero's TimingWheel for task scheduling 方法 5 个
- [TokenRefreshService](services/token-refresh-service.md): TokenRefreshService OAuth token自动刷新服务 定期检查并刷新即将过期的token 方法 12 个
- [TotpService](services/totp-service.md): TotpService handles TOTP operations 方法 13 个
- [TurnstileService](services/turnstile-service.md): TurnstileService Turnstile 验证服务 方法 3 个
- [UpdateService](services/update-service.md): UpdateService handles software updates 方法 10 个
- [UsageCleanupService](services/usage-cleanup-service.md): UsageCleanupService 负责创建与执行使用记录清理任务 方法 14 个
- [UsageService](services/usage-service.md): UsageService 使用统计服务 方法 21 个
- [UserAttributeService](services/user-attribute-service.md): UserAttributeService handles attribute management 方法 10 个
- [UserMessageQueueService](services/user-message-queue-service.md): UserMessageQueueService 用户消息串行队列服务 对真实用户消息实施账号级串行化 + RPM 自适应延迟 方法 6 个
- [UserService](services/user-service.md): UserService 用户服务 方法 31 个

## 其他清单

- [package-functions.md](package-functions.md): 所有包级函数
- [helper-receiver-methods.md](helper-receiver-methods.md): 非 `Service` receiver 方法
