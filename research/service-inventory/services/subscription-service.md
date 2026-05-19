# SubscriptionService

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:43)
- 作用: SubscriptionService 订阅服务
- 源码注释: SubscriptionService 订阅服务
- 方法数量: 30

## 相关构造/Provider 函数

### `func NewSubscriptionService(groupRepo GroupRepository, userSubRepo UserSubscriptionRepository, billingCacheService *BillingCacheService, entClient *dbent.Client, cfg *config.Config) *SubscriptionService`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:59)
- 作用: NewSubscriptionService 创建订阅服务

参数:
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
- `userSubRepo` (`UserSubscriptionRepository`): 参数 `userSubRepo`，类型 `UserSubscriptionRepository`，具体语义需要结合调用上下文。
- `billingCacheService` (`*BillingCacheService`): 参数 `billingCacheService`，类型 `*BillingCacheService`，具体语义需要结合调用上下文。
- `entClient` (`*dbent.Client`): 参数 `entClient`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*SubscriptionService`

## 方法清单

### `func (s *SubscriptionService) initMaintenanceQueue(cfg *config.Config)`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:71)
- 作用: `SubscriptionService` 的内部方法 `initMaintenanceQueue`，用于处理该服务职责范围内的子流程。

参数:
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- 无返回值。

### `func (s *SubscriptionService) Stop()`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:83)
- 作用: Stop stops the maintenance worker pool.
- 源码注释: Stop stops the maintenance worker pool.

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *SubscriptionService) initSubCache(cfg *config.Config)`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:93)
- 作用: initSubCache 初始化订阅 L1 缓存
- 源码注释: initSubCache 初始化订阅 L1 缓存

参数:
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- 无返回值。

### `func (s *SubscriptionService) jitteredTTL(ttl time.Duration) time.Duration`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:121)
- 作用: jitteredTTL 为 TTL 添加抖动，避免集中过期
- 源码注释: jitteredTTL 为 TTL 添加抖动，避免集中过期

参数:
- `ttl` (`time.Duration`): 缓存、锁或会话的存活时间。
返回值:
- `time.Duration`

### `func (s *SubscriptionService) InvalidateSubCache(userID, groupID int64)`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:138)
- 作用: InvalidateSubCache 失效指定用户+分组的订阅 L1 缓存
- 源码注释: InvalidateSubCache 失效指定用户+分组的订阅 L1 缓存

参数:
- `userID` (`int64`): 目标用户 ID。
- `groupID` (`int64`): 目标分组 ID。
返回值:
- 无返回值。

### `func (s *SubscriptionService) AssignSubscription(ctx context.Context, input *AssignSubscriptionInput) (*UserSubscription, error)`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:155)
- 作用: AssignSubscription 分配订阅给用户（不允许重复分配）
- 源码注释: AssignSubscription 分配订阅给用户（不允许重复分配）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*AssignSubscriptionInput`): 参数 `input`，类型 `*AssignSubscriptionInput`，具体语义需要结合调用上下文。
返回值:
- `*UserSubscription`
- `error`

### `func (s *SubscriptionService) AssignOrExtendSubscription(ctx context.Context, input *AssignSubscriptionInput) (*UserSubscription, bool, error)`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:169)
- 作用: AssignOrExtendSubscription 分配或续期订阅（用于兑换码等场景） 如果用户已有同分组的订阅： - 未过期：从当前过期时间累加天数 - 已过期：从当前时间开始计算新的过期时间，并激活订阅 如果没有订阅：创建新订阅
- 源码注释: AssignOrExtendSubscription 分配或续期订阅（用于兑换码等场景） 如果用户已有同分组的订阅： - 未过期：从当前过期时间累加天数 - 已过期：从当前时间开始计算新的过期时间，并激活订阅 如果没有订阅：创建新订阅

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*AssignSubscriptionInput`): 参数 `input`，类型 `*AssignSubscriptionInput`，具体语义需要结合调用上下文。
返回值:
- `*UserSubscription`
- `bool`
- `error`

### `func (s *SubscriptionService) createSubscription(ctx context.Context, input *AssignSubscriptionInput) (*UserSubscription, error)`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:288)
- 作用: createSubscription 创建新订阅（内部方法）
- 源码注释: createSubscription 创建新订阅（内部方法）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*AssignSubscriptionInput`): 参数 `input`，类型 `*AssignSubscriptionInput`，具体语义需要结合调用上下文。
返回值:
- `*UserSubscription`
- `error`

### `func (s *SubscriptionService) BulkAssignSubscription(ctx context.Context, input *BulkAssignSubscriptionInput) (*BulkAssignResult, error)`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:348)
- 作用: BulkAssignSubscription 批量分配订阅
- 源码注释: BulkAssignSubscription 批量分配订阅

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*BulkAssignSubscriptionInput`): 参数 `input`，类型 `*BulkAssignSubscriptionInput`，具体语义需要结合调用上下文。
返回值:
- `*BulkAssignResult`
- `error`

### `func (s *SubscriptionService) assignSubscriptionWithReuse(ctx context.Context, input *AssignSubscriptionInput) (*UserSubscription, bool, error)`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:383)
- 作用: `SubscriptionService` 的内部方法 `assignSubscriptionWithReuse`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*AssignSubscriptionInput`): 参数 `input`，类型 `*AssignSubscriptionInput`，具体语义需要结合调用上下文。
返回值:
- `*UserSubscription`
- `bool`
- `error`

### `func (s *SubscriptionService) RevokeSubscription(ctx context.Context, subscriptionID int64) error`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:466)
- 作用: RevokeSubscription 撤销订阅
- 源码注释: RevokeSubscription 撤销订阅

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `subscriptionID` (`int64`): 目标订阅 ID。
返回值:
- `error`

### `func (s *SubscriptionService) ExtendSubscription(ctx context.Context, subscriptionID int64, days int) (*UserSubscription, error)`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:492)
- 作用: ExtendSubscription 调整订阅时长（正数延长，负数缩短）
- 源码注释: ExtendSubscription 调整订阅时长（正数延长，负数缩短）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `subscriptionID` (`int64`): 目标订阅 ID。
- `days` (`int`): 参数 `days`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*UserSubscription`
- `error`

### `func (s *SubscriptionService) GetByID(ctx context.Context, id int64) (*UserSubscription, error)`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:559)
- 作用: GetByID 根据ID获取订阅
- 源码注释: GetByID 根据ID获取订阅

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*UserSubscription`
- `error`

### `func (s *SubscriptionService) GetActiveSubscription(ctx context.Context, userID, groupID int64) (*UserSubscription, error)`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:566)
- 作用: GetActiveSubscription 获取用户对特定分组的有效订阅 使用 L1 缓存 + singleflight 加速中间件热路径。 返回缓存对象的浅拷贝，调用方可安全修改字段而不会污染缓存或触发 data race。
- 源码注释: GetActiveSubscription 获取用户对特定分组的有效订阅 使用 L1 缓存 + singleflight 加速中间件热路径。 返回缓存对象的浅拷贝，调用方可安全修改字段而不会污染缓存或触发 data race。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `groupID` (`int64`): 目标分组 ID。
返回值:
- `*UserSubscription`
- `error`

### `func (s *SubscriptionService) ListUserSubscriptions(ctx context.Context, userID int64) ([]UserSubscription, error)`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:604)
- 作用: ListUserSubscriptions 获取用户的所有订阅
- 源码注释: ListUserSubscriptions 获取用户的所有订阅

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `[]UserSubscription`
- `error`

### `func (s *SubscriptionService) ListActiveUserSubscriptions(ctx context.Context, userID int64) ([]UserSubscription, error)`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:615)
- 作用: ListActiveUserSubscriptions 获取用户的所有有效订阅
- 源码注释: ListActiveUserSubscriptions 获取用户的所有有效订阅

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `[]UserSubscription`
- `error`

### `func (s *SubscriptionService) ListGroupSubscriptions(ctx context.Context, groupID int64, page, pageSize int) ([]UserSubscription, *pagination.PaginationResult, error)`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:625)
- 作用: ListGroupSubscriptions 获取分组的所有订阅
- 源码注释: ListGroupSubscriptions 获取分组的所有订阅

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
- `page` (`int`): 参数 `page`，类型 `int`，具体语义需要结合调用上下文。
- `pageSize` (`int`): 参数 `pageSize`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `[]UserSubscription`
- `*pagination.PaginationResult`
- `error`

### `func (s *SubscriptionService) List(ctx context.Context, page, pageSize int, userID, groupID *int64, status, platform, sortBy, sortOrder string) ([]UserSubscription, *pagination.PaginationResult, error)`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:637)
- 作用: List 获取所有订阅（分页，支持筛选和排序）
- 源码注释: List 获取所有订阅（分页，支持筛选和排序）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `page` (`int`): 参数 `page`，类型 `int`，具体语义需要结合调用上下文。
- `pageSize` (`int`): 参数 `pageSize`，类型 `int`，具体语义需要结合调用上下文。
- `userID` (`*int64`): 目标用户 ID。
- `groupID` (`*int64`): 目标分组 ID。
- `status` (`string`): 状态值，通常用于筛选、判断或更新。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `sortBy` (`string`): 参数 `sortBy`，类型 `string`，具体语义需要结合调用上下文。
- `sortOrder` (`string`): 参数 `sortOrder`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]UserSubscription`
- `*pagination.PaginationResult`
- `error`

### `func (s *SubscriptionService) CheckAndActivateWindow(ctx context.Context, sub *UserSubscription) error`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:689)
- 作用: CheckAndActivateWindow 检查并激活窗口（首次使用时）
- 源码注释: CheckAndActivateWindow 检查并激活窗口（首次使用时）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `sub` (`*UserSubscription`): 参数 `sub`，类型 `*UserSubscription`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SubscriptionService) AdminResetQuota(ctx context.Context, subscriptionID int64, resetDaily, resetWeekly, resetMonthly bool) (*UserSubscription, error)`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:701)
- 作用: AdminResetQuota manually resets the daily, weekly, and/or monthly usage windows. Uses startOfDay(now) as the new window start, matching automatic resets.
- 源码注释: AdminResetQuota manually resets the daily, weekly, and/or monthly usage windows. Uses startOfDay(now) as the new window start, matching automatic resets.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `subscriptionID` (`int64`): 目标订阅 ID。
- `resetDaily` (`bool`): 参数 `resetDaily`，类型 `bool`，具体语义需要结合调用上下文。
- `resetWeekly` (`bool`): 参数 `resetWeekly`，类型 `bool`，具体语义需要结合调用上下文。
- `resetMonthly` (`bool`): 参数 `resetMonthly`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*UserSubscription`
- `error`

### `func (s *SubscriptionService) CheckAndResetWindows(ctx context.Context, sub *UserSubscription) error`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:740)
- 作用: CheckAndResetWindows 检查并重置过期的窗口
- 源码注释: CheckAndResetWindows 检查并重置过期的窗口

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `sub` (`*UserSubscription`): 参数 `sub`，类型 `*UserSubscription`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SubscriptionService) CheckUsageLimits(ctx context.Context, sub *UserSubscription, group *Group, additionalCost float64) error`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:788)
- 作用: CheckUsageLimits 检查使用限额（返回错误如果超限） 用于中间件的快速预检查，additionalCost 通常为 0
- 源码注释: CheckUsageLimits 检查使用限额（返回错误如果超限） 用于中间件的快速预检查，additionalCost 通常为 0

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `sub` (`*UserSubscription`): 参数 `sub`，类型 `*UserSubscription`，具体语义需要结合调用上下文。
- `group` (`*Group`): 分组对象。
- `additionalCost` (`float64`): 参数 `additionalCost`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SubscriptionService) ValidateAndCheckLimits(sub *UserSubscription, group *Group) (needsMaintenance bool, err error)`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:804)
- 作用: ValidateAndCheckLimits 合并验证+限额检查（中间件热路径专用） 仅做内存检查，不触发 DB 写入。窗口重置的 DB 写入由 DoWindowMaintenance 异步完成。 返回 needsMaintenance 表示是否需要异步执行窗口维护。
- 源码注释: ValidateAndCheckLimits 合并验证+限额检查（中间件热路径专用） 仅做内存检查，不触发 DB 写入。窗口重置的 DB 写入由 DoWindowMaintenance 异步完成。 返回 needsMaintenance 表示是否需要异步执行窗口维护。

参数:
- `sub` (`*UserSubscription`): 参数 `sub`，类型 `*UserSubscription`，具体语义需要结合调用上下文。
- `group` (`*Group`): 分组对象。
返回值:
- `needsMaintenance bool`
- `err error`

### `func (s *SubscriptionService) DoWindowMaintenance(sub *UserSubscription)`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:853)
- 作用: DoWindowMaintenance 异步执行窗口维护（激活+重置） 使用独立 context，不受请求取消影响。 注意：此方法仅在 ValidateAndCheckLimits 返回 needsMaintenance=true 时调用， 而 IsExpired()=true 的订阅在 ValidateAndCheckLimits 中已被拦截返回错误， 因此进入此方法的订阅一定未过期，无需处理过期状态同步。
- 源码注释: DoWindowMaintenance 异步执行窗口维护（激活+重置） 使用独立 context，不受请求取消影响。 注意：此方法仅在 ValidateAndCheckLimits 返回 needsMaintenance=true 时调用， 而 IsExpired()=true 的订阅在 ValidateAndCheckLimits 中已被拦截返回错误， 因此进入此方法的订阅一定未过期，无需处理过期状态同步。

参数:
- `sub` (`*UserSubscription`): 参数 `sub`，类型 `*UserSubscription`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *SubscriptionService) doWindowMaintenance(sub *UserSubscription)`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:870)
- 作用: `SubscriptionService` 的内部方法 `doWindowMaintenance`，用于处理该服务职责范围内的子流程。

参数:
- `sub` (`*UserSubscription`): 参数 `sub`，类型 `*UserSubscription`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *SubscriptionService) RecordUsage(ctx context.Context, subscriptionID int64, costUSD float64) error`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:891)
- 作用: RecordUsage 记录使用量到订阅
- 源码注释: RecordUsage 记录使用量到订阅

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `subscriptionID` (`int64`): 目标订阅 ID。
- `costUSD` (`float64`): 参数 `costUSD`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SubscriptionService) GetSubscriptionProgress(ctx context.Context, subscriptionID int64) (*SubscriptionProgress, error)`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:918)
- 作用: GetSubscriptionProgress 获取订阅使用进度
- 源码注释: GetSubscriptionProgress 获取订阅使用进度

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `subscriptionID` (`int64`): 目标订阅 ID。
返回值:
- `*SubscriptionProgress`
- `error`

### `func (s *SubscriptionService) calculateProgress(sub *UserSubscription, group *Group) *SubscriptionProgress`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:936)
- 作用: calculateProgress 根据已加载的订阅和分组数据计算使用进度（纯内存计算，无 DB 查询）
- 源码注释: calculateProgress 根据已加载的订阅和分组数据计算使用进度（纯内存计算，无 DB 查询）

参数:
- `sub` (`*UserSubscription`): 参数 `sub`，类型 `*UserSubscription`，具体语义需要结合调用上下文。
- `group` (`*Group`): 分组对象。
返回值:
- `*SubscriptionProgress`

### `func (s *SubscriptionService) GetUserSubscriptionsWithProgress(ctx context.Context, userID int64) ([]SubscriptionProgress, error)`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:1020)
- 作用: GetUserSubscriptionsWithProgress 获取用户所有订阅及进度
- 源码注释: GetUserSubscriptionsWithProgress 获取用户所有订阅及进度

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `[]SubscriptionProgress`
- `error`

### `func (s *SubscriptionService) ValidateSubscription(ctx context.Context, sub *UserSubscription) error`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:1041)
- 作用: ValidateSubscription 验证订阅是否有效
- 源码注释: ValidateSubscription 验证订阅是否有效

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `sub` (`*UserSubscription`): 参数 `sub`，类型 `*UserSubscription`，具体语义需要结合调用上下文。
返回值:
- `error`

