# RedeemService

- 定义位置: [backend/internal/service/redeem_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/redeem_service.go:85)
- 作用: RedeemService 兑换码服务
- 源码注释: RedeemService 兑换码服务
- 方法数量: 17

## 相关构造/Provider 函数

### `func NewRedeemService(redeemRepo RedeemCodeRepository, userRepo UserRepository, subscriptionService *SubscriptionService, cache RedeemCache, billingCacheService *BillingCacheService, entClient *dbent.Client, authCacheInvalidator APIKeyAuthCacheInvalidator, affiliateService *AffiliateService) *RedeemService`

- 定义位置: [backend/internal/service/redeem_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/redeem_service.go:97)
- 作用: NewRedeemService 创建兑换码服务实例

参数:
- `redeemRepo` (`RedeemCodeRepository`): 参数 `redeemRepo`，类型 `RedeemCodeRepository`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `subscriptionService` (`*SubscriptionService`): 参数 `subscriptionService`，类型 `*SubscriptionService`，具体语义需要结合调用上下文。
- `cache` (`RedeemCache`): 参数 `cache`，类型 `RedeemCache`，具体语义需要结合调用上下文。
- `billingCacheService` (`*BillingCacheService`): 参数 `billingCacheService`，类型 `*BillingCacheService`，具体语义需要结合调用上下文。
- `entClient` (`*dbent.Client`): 参数 `entClient`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
- `authCacheInvalidator` (`APIKeyAuthCacheInvalidator`): 参数 `authCacheInvalidator`，类型 `APIKeyAuthCacheInvalidator`，具体语义需要结合调用上下文。
- `affiliateService` (`*AffiliateService`): 参数 `affiliateService`，类型 `*AffiliateService`，具体语义需要结合调用上下文。
返回值:
- `*RedeemService`

## 方法清单

### `func (s *RedeemService) GenerateRandomCode() (string, error)`

- 定义位置: [backend/internal/service/redeem_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/redeem_service.go:120)
- 作用: GenerateRandomCode 生成随机兑换码
- 源码注释: GenerateRandomCode 生成随机兑换码

参数:
- 无参数。
返回值:
- `string`
- `error`

### `func (s *RedeemService) GenerateCodes(ctx context.Context, req GenerateCodesRequest) ([]RedeemCode, error)`

- 定义位置: [backend/internal/service/redeem_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/redeem_service.go:142)
- 作用: GenerateCodes 批量生成兑换码
- 源码注释: GenerateCodes 批量生成兑换码

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`GenerateCodesRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `[]RedeemCode`
- `error`

### `func (s *RedeemService) CreateCode(ctx context.Context, code *RedeemCode) error`

- 定义位置: [backend/internal/service/redeem_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/redeem_service.go:193)
- 作用: CreateCode creates a redeem code with caller-provided code value. It is primarily used by admin integrations that require an external order ID to be mapped to a deterministic redeem code.
- 源码注释: CreateCode creates a redeem code with caller-provided code value. It is primarily used by admin integrations that require an external order ID to be mapped to a deterministic redeem code.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `code` (`*RedeemCode`): 验证码、授权码、兑换码或其他短码。
返回值:
- `error`

### `func (s *RedeemService) checkRedeemRateLimit(ctx context.Context, userID int64) error`

- 定义位置: [backend/internal/service/redeem_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/redeem_service.go:218)
- 作用: checkRedeemRateLimit 检查用户兑换错误次数是否超限
- 源码注释: checkRedeemRateLimit 检查用户兑换错误次数是否超限

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `error`

### `func (s *RedeemService) incrementRedeemErrorCount(ctx context.Context, userID int64)`

- 定义位置: [backend/internal/service/redeem_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/redeem_service.go:237)
- 作用: incrementRedeemErrorCount 增加用户兑换错误计数
- 源码注释: incrementRedeemErrorCount 增加用户兑换错误计数

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- 无返回值。

### `func (s *RedeemService) acquireRedeemLock(ctx context.Context, code string) bool`

- 定义位置: [backend/internal/service/redeem_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/redeem_service.go:247)
- 作用: acquireRedeemLock 尝试获取兑换码的分布式锁 返回 true 表示获取成功，false 表示锁已被占用
- 源码注释: acquireRedeemLock 尝试获取兑换码的分布式锁 返回 true 表示获取成功，false 表示锁已被占用

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `code` (`string`): 验证码、授权码、兑换码或其他短码。
返回值:
- `bool`

### `func (s *RedeemService) releaseRedeemLock(ctx context.Context, code string)`

- 定义位置: [backend/internal/service/redeem_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/redeem_service.go:261)
- 作用: releaseRedeemLock 释放兑换码的分布式锁
- 源码注释: releaseRedeemLock 释放兑换码的分布式锁

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `code` (`string`): 验证码、授权码、兑换码或其他短码。
返回值:
- 无返回值。

### `func (s *RedeemService) Redeem(ctx context.Context, userID int64, code string) (*RedeemCode, error)`

- 定义位置: [backend/internal/service/redeem_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/redeem_service.go:270)
- 作用: Redeem 使用兑换码
- 源码注释: Redeem 使用兑换码

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `code` (`string`): 验证码、授权码、兑换码或其他短码。
返回值:
- `*RedeemCode`
- `error`

### `func (s *RedeemService) invalidateRedeemCaches(ctx context.Context, userID int64, redeemCode *RedeemCode)`

- 定义位置: [backend/internal/service/redeem_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/redeem_service.go:400)
- 作用: invalidateRedeemCaches 失效兑换相关的缓存
- 源码注释: invalidateRedeemCaches 失效兑换相关的缓存

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `redeemCode` (`*RedeemCode`): 参数 `redeemCode`，类型 `*RedeemCode`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *RedeemService) tryAccrueAffiliateRebateForRedeem(ctx context.Context, userID int64, amount float64)`

- 定义位置: [backend/internal/service/redeem_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/redeem_service.go:439)
- 作用: `RedeemService` 的内部方法 `tryAccrueAffiliateRebateForRedeem`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `amount` (`float64`): 金额值。
返回值:
- 无返回值。

### `func (s *RedeemService) GetByID(ctx context.Context, id int64) (*RedeemCode, error)`

- 定义位置: [backend/internal/service/redeem_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/redeem_service.go:460)
- 作用: GetByID 根据ID获取兑换码
- 源码注释: GetByID 根据ID获取兑换码

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*RedeemCode`
- `error`

### `func (s *RedeemService) GetByCode(ctx context.Context, code string) (*RedeemCode, error)`

- 定义位置: [backend/internal/service/redeem_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/redeem_service.go:469)
- 作用: GetByCode 根据Code获取兑换码
- 源码注释: GetByCode 根据Code获取兑换码

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `code` (`string`): 验证码、授权码、兑换码或其他短码。
返回值:
- `*RedeemCode`
- `error`

### `func (s *RedeemService) List(ctx context.Context, params pagination.PaginationParams) ([]RedeemCode, *pagination.PaginationResult, error)`

- 定义位置: [backend/internal/service/redeem_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/redeem_service.go:478)
- 作用: List 获取兑换码列表（管理员功能）
- 源码注释: List 获取兑换码列表（管理员功能）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `params` (`pagination.PaginationParams`): 分页、列表或查询参数对象。
返回值:
- `[]RedeemCode`
- `*pagination.PaginationResult`
- `error`

### `func (s *RedeemService) Delete(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/redeem_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/redeem_service.go:487)
- 作用: Delete 删除兑换码（管理员功能）
- 源码注释: Delete 删除兑换码（管理员功能）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *RedeemService) GetStats(ctx context.Context) (map[string]any, error)`

- 定义位置: [backend/internal/service/redeem_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/redeem_service.go:507)
- 作用: GetStats 获取兑换码统计信息
- 源码注释: GetStats 获取兑换码统计信息

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `map[string]any`
- `error`

### `func (s *RedeemService) GetUserHistory(ctx context.Context, userID int64, limit int) ([]RedeemCode, error)`

- 定义位置: [backend/internal/service/redeem_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/redeem_service.go:523)
- 作用: GetUserHistory 获取用户的兑换历史
- 源码注释: GetUserHistory 获取用户的兑换历史

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `limit` (`int`): 参数 `limit`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `[]RedeemCode`
- `error`

### `func (s *RedeemService) reduceOrCancelSubscription(ctx context.Context, userID, groupID int64, reduceDays int, code string) error`

- 定义位置: [backend/internal/service/redeem_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/redeem_service.go:532)
- 作用: reduceOrCancelSubscription 缩短订阅天数，剩余天数 <= 0 时取消订阅
- 源码注释: reduceOrCancelSubscription 缩短订阅天数，剩余天数 <= 0 时取消订阅

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `groupID` (`int64`): 目标分组 ID。
- `reduceDays` (`int`): 参数 `reduceDays`，类型 `int`，具体语义需要结合调用上下文。
- `code` (`string`): 验证码、授权码、兑换码或其他短码。
返回值:
- `error`

