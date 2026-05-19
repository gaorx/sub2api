# BillingCacheService

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:88)
- 作用: BillingCacheService 计费缓存服务 负责余额和订阅数据的缓存管理，提供高性能的计费资格检查
- 源码注释: BillingCacheService 计费缓存服务 负责余额和订阅数据的缓存管理，提供高性能的计费资格检查
- 方法数量: 27

## 相关构造/Provider 函数

### `func NewBillingCacheService(cache BillingCache, userRepo UserRepository, subRepo UserSubscriptionRepository, apiKeyRepo APIKeyRepository, userRPMCache UserRPMCache, userGroupRateRepo UserGroupRateRepository, cfg *config.Config) *BillingCacheService`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:112)
- 作用: NewBillingCacheService 创建计费缓存服务

参数:
- `cache` (`BillingCache`): 参数 `cache`，类型 `BillingCache`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `subRepo` (`UserSubscriptionRepository`): 参数 `subRepo`，类型 `UserSubscriptionRepository`，具体语义需要结合调用上下文。
- `apiKeyRepo` (`APIKeyRepository`): 参数 `apiKeyRepo`，类型 `APIKeyRepository`，具体语义需要结合调用上下文。
- `userRPMCache` (`UserRPMCache`): 参数 `userRPMCache`，类型 `UserRPMCache`，具体语义需要结合调用上下文。
- `userGroupRateRepo` (`UserGroupRateRepository`): 参数 `userGroupRateRepo`，类型 `UserGroupRateRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*BillingCacheService`

### `func ProvideBillingCacheService(cache BillingCache, userRepo UserRepository, subRepo UserSubscriptionRepository, apiKeyRepo APIKeyRepository, rpmCache UserRPMCache, rateRepo UserGroupRateRepository, cfg *config.Config) *BillingCacheService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:404)
- 作用: ProvideBillingCacheService wires BillingCacheService with its RPM dependencies.

参数:
- `cache` (`BillingCache`): 参数 `cache`，类型 `BillingCache`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `subRepo` (`UserSubscriptionRepository`): 参数 `subRepo`，类型 `UserSubscriptionRepository`，具体语义需要结合调用上下文。
- `apiKeyRepo` (`APIKeyRepository`): 参数 `apiKeyRepo`，类型 `APIKeyRepository`，具体语义需要结合调用上下文。
- `rpmCache` (`UserRPMCache`): 参数 `rpmCache`，类型 `UserRPMCache`，具体语义需要结合调用上下文。
- `rateRepo` (`UserGroupRateRepository`): 参数 `rateRepo`，类型 `UserGroupRateRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*BillingCacheService`

## 方法清单

### `func (s *BillingCacheService) Stop()`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:136)
- 作用: Stop 关闭缓存写入工作池
- 源码注释: Stop 关闭缓存写入工作池

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *BillingCacheService) startCacheWriteWorkers()`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:160)
- 作用: `BillingCacheService` 的内部方法 `startCacheWriteWorkers`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *BillingCacheService) enqueueCacheWrite(task cacheWriteTask) (enqueued bool)`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:170)
- 作用: enqueueCacheWrite 尝试将任务入队，队列满时返回 false（并记录告警）。
- 源码注释: enqueueCacheWrite 尝试将任务入队，队列满时返回 false（并记录告警）。

参数:
- `task` (`cacheWriteTask`): 参数 `task`，类型 `cacheWriteTask`，具体语义需要结合调用上下文。
返回值:
- `enqueued bool`

### `func (s *BillingCacheService) cacheWriteWorker(ch <-chan cacheWriteTask)`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:194)
- 作用: `BillingCacheService` 的内部方法 `cacheWriteWorker`，用于处理该服务职责范围内的子流程。

参数:
- `ch` (`<-chan cacheWriteTask`): 参数 `ch`，类型 `<-chan cacheWriteTask`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *BillingCacheService) logCacheWriteDrop(task cacheWriteTask, reason string)`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:245)
- 作用: logCacheWriteDrop 使用节流方式记录丢弃情况，并汇总丢弃数量。
- 源码注释: logCacheWriteDrop 使用节流方式记录丢弃情况，并汇总丢弃数量。

参数:
- `task` (`cacheWriteTask`): 参数 `task`，类型 `cacheWriteTask`，具体语义需要结合调用上下文。
- `reason` (`string`): 参数 `reason`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *BillingCacheService) GetUserBalance(ctx context.Context, userID int64) (float64, error)`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:289)
- 作用: GetUserBalance 获取用户余额（优先从缓存读取）
- 源码注释: GetUserBalance 获取用户余额（优先从缓存读取）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `float64`
- `error`

### `func (s *BillingCacheService) getUserBalanceFromDB(ctx context.Context, userID int64) (float64, error)`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:330)
- 作用: getUserBalanceFromDB 从数据库获取用户余额
- 源码注释: getUserBalanceFromDB 从数据库获取用户余额

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `float64`
- `error`

### `func (s *BillingCacheService) setBalanceCache(ctx context.Context, userID int64, balance float64)`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:339)
- 作用: setBalanceCache 设置余额缓存
- 源码注释: setBalanceCache 设置余额缓存

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `balance` (`float64`): 参数 `balance`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *BillingCacheService) DeductBalanceCache(ctx context.Context, userID int64, amount float64) error`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:349)
- 作用: DeductBalanceCache 扣减余额缓存（同步调用）
- 源码注释: DeductBalanceCache 扣减余额缓存（同步调用）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `amount` (`float64`): 金额值。
返回值:
- `error`

### `func (s *BillingCacheService) QueueDeductBalance(userID int64, amount float64)`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:357)
- 作用: QueueDeductBalance 异步扣减余额缓存
- 源码注释: QueueDeductBalance 异步扣减余额缓存

参数:
- `userID` (`int64`): 目标用户 ID。
- `amount` (`float64`): 金额值。
返回值:
- 无返回值。

### `func (s *BillingCacheService) InvalidateUserBalance(ctx context.Context, userID int64) error`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:377)
- 作用: InvalidateUserBalance 失效用户余额缓存
- 源码注释: InvalidateUserBalance 失效用户余额缓存

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `error`

### `func (s *BillingCacheService) GetSubscriptionStatus(ctx context.Context, userID, groupID int64) (*subscriptionCacheData, error)`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:393)
- 作用: GetSubscriptionStatus 获取订阅状态（优先从缓存读取）
- 源码注释: GetSubscriptionStatus 获取订阅状态（优先从缓存读取）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `groupID` (`int64`): 目标分组 ID。
返回值:
- `*subscriptionCacheData`
- `error`

### `func (s *BillingCacheService) convertFromPortsData(data *SubscriptionCacheData) *subscriptionCacheData`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:421)
- 作用: `BillingCacheService` 的内部方法 `convertFromPortsData`，用于处理该服务职责范围内的子流程。

参数:
- `data` (`*SubscriptionCacheData`): 待处理的数据载荷。
返回值:
- `*subscriptionCacheData`

### `func (s *BillingCacheService) convertToPortsData(data *subscriptionCacheData) *SubscriptionCacheData`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:432)
- 作用: `BillingCacheService` 的内部方法 `convertToPortsData`，用于处理该服务职责范围内的子流程。

参数:
- `data` (`*subscriptionCacheData`): 待处理的数据载荷。
返回值:
- `*SubscriptionCacheData`

### `func (s *BillingCacheService) getSubscriptionFromDB(ctx context.Context, userID, groupID int64) (*subscriptionCacheData, error)`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:444)
- 作用: getSubscriptionFromDB 从数据库获取订阅数据
- 源码注释: getSubscriptionFromDB 从数据库获取订阅数据

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `groupID` (`int64`): 目标分组 ID。
返回值:
- `*subscriptionCacheData`
- `error`

### `func (s *BillingCacheService) setSubscriptionCache(ctx context.Context, userID, groupID int64, data *subscriptionCacheData)`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:461)
- 作用: setSubscriptionCache 设置订阅缓存
- 源码注释: setSubscriptionCache 设置订阅缓存

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `groupID` (`int64`): 目标分组 ID。
- `data` (`*subscriptionCacheData`): 待处理的数据载荷。
返回值:
- 无返回值。

### `func (s *BillingCacheService) UpdateSubscriptionUsage(ctx context.Context, userID, groupID int64, costUSD float64) error`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:471)
- 作用: UpdateSubscriptionUsage 更新订阅用量缓存（同步调用）
- 源码注释: UpdateSubscriptionUsage 更新订阅用量缓存（同步调用）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `groupID` (`int64`): 目标分组 ID。
- `costUSD` (`float64`): 参数 `costUSD`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *BillingCacheService) QueueUpdateSubscriptionUsage(userID, groupID int64, costUSD float64)`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:479)
- 作用: QueueUpdateSubscriptionUsage 异步更新订阅用量缓存
- 源码注释: QueueUpdateSubscriptionUsage 异步更新订阅用量缓存

参数:
- `userID` (`int64`): 目标用户 ID。
- `groupID` (`int64`): 目标分组 ID。
- `costUSD` (`float64`): 参数 `costUSD`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *BillingCacheService) InvalidateSubscription(ctx context.Context, userID, groupID int64) error`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:500)
- 作用: InvalidateSubscription 失效指定订阅缓存
- 源码注释: InvalidateSubscription 失效指定订阅缓存

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `groupID` (`int64`): 目标分组 ID。
返回值:
- `error`

### `func (s *BillingCacheService) InvalidateAPIKeyRateLimit(ctx context.Context, keyID int64) error`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:512)
- 作用: InvalidateAPIKeyRateLimit invalidates the Redis rate-limit usage cache for an API key.
- 源码注释: InvalidateAPIKeyRateLimit invalidates the Redis rate-limit usage cache for an API key.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `keyID` (`int64`): `keyID` 对应的业务 ID。
返回值:
- `error`

### `func (s *BillingCacheService) checkAPIKeyRateLimits(ctx context.Context, apiKey *APIKey) error`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:531)
- 作用: checkAPIKeyRateLimits checks rate limit windows for an API key. It loads usage from Redis cache (falling back to DB on cache miss), resets expired windows in-memory and triggers async DB reset, and returns an error if any window limit is exceeded.
- 源码注释: checkAPIKeyRateLimits checks rate limit windows for an API key. It loads usage from Redis cache (falling back to DB on cache miss), resets expired windows in-memory and triggers async DB reset, and returns an error if any window limit is exceeded.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `apiKey` (`*APIKey`): API Key 对象。
返回值:
- `error`

### `func (s *BillingCacheService) evaluateRateLimits(ctx context.Context, apiKey *APIKey, usage5h, usage1d, usage7d float64, w5h, w1d, w7d *time.Time) error`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:591)
- 作用: evaluateRateLimits checks usage against limits, triggering async resets for expired windows.
- 源码注释: evaluateRateLimits checks usage against limits, triggering async resets for expired windows.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `apiKey` (`*APIKey`): API Key 对象。
- `usage5h` (`float64`): 参数 `usage5h`，类型 `float64`，具体语义需要结合调用上下文。
- `usage1d` (`float64`): 参数 `usage1d`，类型 `float64`，具体语义需要结合调用上下文。
- `usage7d` (`float64`): 参数 `usage7d`，类型 `float64`，具体语义需要结合调用上下文。
- `w5h` (`*time.Time`): 时间参数 `w5h`。
- `w1d` (`*time.Time`): 时间参数 `w1d`。
- `w7d` (`*time.Time`): 时间参数 `w7d`。
返回值:
- `error`

### `func (s *BillingCacheService) QueueUpdateAPIKeyRateLimitUsage(apiKeyID int64, cost float64)`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:647)
- 作用: QueueUpdateAPIKeyRateLimitUsage asynchronously updates rate limit usage in the cache.
- 源码注释: QueueUpdateAPIKeyRateLimitUsage asynchronously updates rate limit usage in the cache.

参数:
- `apiKeyID` (`int64`): 目标 API Key 的 ID。
- `cost` (`float64`): 成本、费用或扣费金额。
返回值:
- 无返回值。

### `func (s *BillingCacheService) CheckBillingEligibility(ctx context.Context, user *User, apiKey *APIKey, group *Group, subscription *UserSubscription) error`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:665)
- 作用: CheckBillingEligibility 检查用户是否有资格发起请求 余额模式：检查缓存余额 > 0 订阅模式：检查缓存用量未超过限额（Group限额从参数传入）
- 源码注释: CheckBillingEligibility 检查用户是否有资格发起请求 余额模式：检查缓存余额 > 0 订阅模式：检查缓存用量未超过限额（Group限额从参数传入）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `user` (`*User`): 用户对象。
- `apiKey` (`*APIKey`): API Key 对象。
- `group` (`*Group`): 分组对象。
- `subscription` (`*UserSubscription`): 参数 `subscription`，类型 `*UserSubscription`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *BillingCacheService) checkRPM(ctx context.Context, user *User, group *Group) error`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:711)
- 作用: checkRPM 执行并行 RPM 限流，所有适用的限制同时生效，任一超限即拒绝： 1. (用户, 分组) rpm_override       — 最细粒度：管理员为特定用户在特定分组设定的专属限额。 override=0 表示该用户在该分组免检（绿灯），但 user 级全局上限仍然生效。 2. group.rpm_limit                 — 分组级：该分组的统一 RPM 容量（仅当无 override 时生效）。 3. user.rpm_limit                  — 用户级全局硬上限：无论 override/group 如何配置，始终生效。 与旧版"级联互斥"设计不同，新版确保 user.rpm_limit 作为全局天花板不会被 group 或 override 覆盖。 Redis 故障一律 fail-open（打 warning，不阻塞业务）。
- 源码注释: checkRPM 执行并行 RPM 限流，所有适用的限制同时生效，任一超限即拒绝： 1. (用户, 分组) rpm_override       — 最细粒度：管理员为特定用户在特定分组设定的专属限额。 override=0 表示该用户在该分组免检（绿灯），但 user 级全局上限仍然生效。 2. group.rpm_limit                 — 分组级：该分组的统一 RPM 容量（仅当无 override 时生效）。 3. user.rpm_limit                  — 用户级全局硬上限：无论 override/group 如何配置，始终生效。 与旧版"级联互斥"设计不同，新版确保 user.rpm_limit 作为全局天花板不会被 group 或 override 覆盖。 Redis 故障一律 fail-open（打 warning，不阻塞业务）。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `user` (`*User`): 用户对象。
- `group` (`*Group`): 分组对象。
返回值:
- `error`

### `func (s *BillingCacheService) checkBalanceEligibility(ctx context.Context, userID int64) error`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:787)
- 作用: checkBalanceEligibility 检查余额模式资格
- 源码注释: checkBalanceEligibility 检查余额模式资格

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `error`

### `func (s *BillingCacheService) checkSubscriptionEligibility(ctx context.Context, userID int64, group *Group, subscription *UserSubscription) error`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:808)
- 作用: checkSubscriptionEligibility 检查订阅模式资格
- 源码注释: checkSubscriptionEligibility 检查订阅模式资格

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `group` (`*Group`): 分组对象。
- `subscription` (`*UserSubscription`): 参数 `subscription`，类型 `*UserSubscription`，具体语义需要结合调用上下文。
返回值:
- `error`

