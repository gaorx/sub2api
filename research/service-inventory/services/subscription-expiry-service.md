# SubscriptionExpiryService

- 定义位置: [backend/internal/service/subscription_expiry_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_expiry_service.go:11)
- 作用: SubscriptionExpiryService periodically updates expired subscription status.
- 源码注释: SubscriptionExpiryService periodically updates expired subscription status.
- 方法数量: 3

## 相关构造/Provider 函数

### `func NewSubscriptionExpiryService(userSubRepo UserSubscriptionRepository, interval time.Duration) *SubscriptionExpiryService`

- 定义位置: [backend/internal/service/subscription_expiry_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_expiry_service.go:19)
- 作用: 构造 `SubscriptionExpiryService` 实例。

参数:
- `userSubRepo` (`UserSubscriptionRepository`): 参数 `userSubRepo`，类型 `UserSubscriptionRepository`，具体语义需要结合调用上下文。
- `interval` (`time.Duration`): 参数 `interval`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `*SubscriptionExpiryService`

### `func ProvideSubscriptionExpiryService(userSubRepo UserSubscriptionRepository) *SubscriptionExpiryService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:154)
- 作用: ProvideSubscriptionExpiryService creates and starts SubscriptionExpiryService.

参数:
- `userSubRepo` (`UserSubscriptionRepository`): 参数 `userSubRepo`，类型 `UserSubscriptionRepository`，具体语义需要结合调用上下文。
返回值:
- `*SubscriptionExpiryService`

## 方法清单

### `func (s *SubscriptionExpiryService) Start()`

- 定义位置: [backend/internal/service/subscription_expiry_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_expiry_service.go:27)
- 作用: 启动该服务的后台循环、调度器或初始化流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *SubscriptionExpiryService) Stop()`

- 定义位置: [backend/internal/service/subscription_expiry_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_expiry_service.go:49)
- 作用: 停止该服务的后台循环、调度器或运行状态。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *SubscriptionExpiryService) runOnce()`

- 定义位置: [backend/internal/service/subscription_expiry_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_expiry_service.go:59)
- 作用: `SubscriptionExpiryService` 的内部方法 `runOnce`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

