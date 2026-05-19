# AccountExpiryService

- 定义位置: [backend/internal/service/account_expiry_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_expiry_service.go:11)
- 作用: AccountExpiryService periodically pauses expired accounts when auto-pause is enabled.
- 源码注释: AccountExpiryService periodically pauses expired accounts when auto-pause is enabled.
- 方法数量: 3

## 相关构造/Provider 函数

### `func NewAccountExpiryService(accountRepo AccountRepository, interval time.Duration) *AccountExpiryService`

- 定义位置: [backend/internal/service/account_expiry_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_expiry_service.go:19)
- 作用: 构造 `AccountExpiryService` 实例。

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `interval` (`time.Duration`): 参数 `interval`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `*AccountExpiryService`

### `func ProvideAccountExpiryService(accountRepo AccountRepository) *AccountExpiryService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:147)
- 作用: ProvideAccountExpiryService creates and starts AccountExpiryService.

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
返回值:
- `*AccountExpiryService`

## 方法清单

### `func (s *AccountExpiryService) Start()`

- 定义位置: [backend/internal/service/account_expiry_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_expiry_service.go:27)
- 作用: 启动该服务的后台循环、调度器或初始化流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *AccountExpiryService) Stop()`

- 定义位置: [backend/internal/service/account_expiry_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_expiry_service.go:49)
- 作用: 停止该服务的后台循环、调度器或运行状态。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *AccountExpiryService) runOnce()`

- 定义位置: [backend/internal/service/account_expiry_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_expiry_service.go:59)
- 作用: `AccountExpiryService` 的内部方法 `runOnce`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

