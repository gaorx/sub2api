# DeferredService

- 定义位置: [backend/internal/service/deferred_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/deferred_service.go:11)
- 作用: DeferredService provides deferred batch update functionality
- 源码注释: DeferredService provides deferred batch update functionality
- 方法数量: 4

## 相关构造/Provider 函数

### `func NewDeferredService(accountRepo AccountRepository, timingWheel *TimingWheelService, interval time.Duration) *DeferredService`

- 定义位置: [backend/internal/service/deferred_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/deferred_service.go:20)
- 作用: NewDeferredService creates a new DeferredService instance

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `timingWheel` (`*TimingWheelService`): 参数 `timingWheel`，类型 `*TimingWheelService`，具体语义需要结合调用上下文。
- `interval` (`time.Duration`): 参数 `interval`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `*DeferredService`

### `func ProvideDeferredService(accountRepo AccountRepository, timingWheel *TimingWheelService) *DeferredService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:171)
- 作用: ProvideDeferredService creates and starts DeferredService

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `timingWheel` (`*TimingWheelService`): 参数 `timingWheel`，类型 `*TimingWheelService`，具体语义需要结合调用上下文。
返回值:
- `*DeferredService`

## 方法清单

### `func (s *DeferredService) Start()`

- 定义位置: [backend/internal/service/deferred_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/deferred_service.go:29)
- 作用: Start starts the deferred service
- 源码注释: Start starts the deferred service

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *DeferredService) Stop()`

- 定义位置: [backend/internal/service/deferred_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/deferred_service.go:35)
- 作用: Stop stops the deferred service
- 源码注释: Stop stops the deferred service

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *DeferredService) ScheduleLastUsedUpdate(accountID int64)`

- 定义位置: [backend/internal/service/deferred_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/deferred_service.go:41)
- 作用: `DeferredService` 的内部方法 `ScheduleLastUsedUpdate`，用于处理该服务职责范围内的子流程。

参数:
- `accountID` (`int64`): 目标账号 ID。
返回值:
- 无返回值。

### `func (s *DeferredService) flushLastUsed()`

- 定义位置: [backend/internal/service/deferred_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/deferred_service.go:45)
- 作用: `DeferredService` 的内部方法 `flushLastUsed`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

