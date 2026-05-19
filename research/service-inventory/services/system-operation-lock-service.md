# SystemOperationLockService

- 定义位置: [backend/internal/service/system_operation_lock_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/system_operation_lock_service.go:38)
- 作用: 处理 `System Operation Lock` 相关业务逻辑的服务。
- 方法数量: 4

## 相关构造/Provider 函数

### `func NewSystemOperationLockService(repo IdempotencyRepository, cfg IdempotencyConfig) *SystemOperationLockService`

- 定义位置: [backend/internal/service/system_operation_lock_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/system_operation_lock_service.go:46)
- 作用: 构造 `SystemOperationLockService` 实例。

参数:
- `repo` (`IdempotencyRepository`): 参数 `repo`，类型 `IdempotencyRepository`，具体语义需要结合调用上下文。
- `cfg` (`IdempotencyConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*SystemOperationLockService`

### `func ProvideSystemOperationLockService(repo IdempotencyRepository, cfg *config.Config) *SystemOperationLockService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:330)
- 作用: 提供或初始化 `SystemOperationLockService` 依赖。

参数:
- `repo` (`IdempotencyRepository`): 参数 `repo`，类型 `IdempotencyRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*SystemOperationLockService`

## 方法清单

### `func (s *SystemOperationLockService) Acquire(ctx context.Context, operationID string) (*SystemOperationLock, error)`

- 定义位置: [backend/internal/service/system_operation_lock_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/system_operation_lock_service.go:68)
- 作用: `SystemOperationLockService` 的内部方法 `Acquire`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `operationID` (`string`): `operationID` 对应的业务 ID。
返回值:
- `*SystemOperationLock`
- `error`

### `func (s *SystemOperationLockService) Release(ctx context.Context, lock *SystemOperationLock, succeeded bool, failureReason string) error`

- 定义位置: [backend/internal/service/system_operation_lock_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/system_operation_lock_service.go:140)
- 作用: `SystemOperationLockService` 的内部方法 `Release`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `lock` (`*SystemOperationLock`): 参数 `lock`，类型 `*SystemOperationLock`，具体语义需要结合调用上下文。
- `succeeded` (`bool`): 参数 `succeeded`，类型 `bool`，具体语义需要结合调用上下文。
- `failureReason` (`string`): 参数 `failureReason`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SystemOperationLockService) renewLoop(lock *SystemOperationLock)`

- 定义位置: [backend/internal/service/system_operation_lock_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/system_operation_lock_service.go:166)
- 作用: `SystemOperationLockService` 的内部方法 `renewLoop`，用于处理该服务职责范围内的子流程。

参数:
- `lock` (`*SystemOperationLock`): 参数 `lock`，类型 `*SystemOperationLock`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *SystemOperationLockService) busyError(operationID string, lockedUntil *time.Time, now time.Time) error`

- 定义位置: [backend/internal/service/system_operation_lock_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/system_operation_lock_service.go:198)
- 作用: `SystemOperationLockService` 的内部方法 `busyError`，用于处理该服务职责范围内的子流程。

参数:
- `operationID` (`string`): `operationID` 对应的业务 ID。
- `lockedUntil` (`*time.Time`): 时间参数 `lockedUntil`。
- `now` (`time.Time`): 当前时间。
返回值:
- `error`

