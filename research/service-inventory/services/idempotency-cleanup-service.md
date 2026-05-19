# IdempotencyCleanupService

- 定义位置: [backend/internal/service/idempotency_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency_cleanup_service.go:13)
- 作用: IdempotencyCleanupService 定期清理已过期的幂等记录，避免表无限增长。
- 源码注释: IdempotencyCleanupService 定期清理已过期的幂等记录，避免表无限增长。
- 方法数量: 4

## 相关构造/Provider 函数

### `func NewIdempotencyCleanupService(repo IdempotencyRepository, cfg *config.Config) *IdempotencyCleanupService`

- 定义位置: [backend/internal/service/idempotency_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency_cleanup_service.go:23)
- 作用: 构造 `IdempotencyCleanupService` 实例。

参数:
- `repo` (`IdempotencyRepository`): 参数 `repo`，类型 `IdempotencyRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*IdempotencyCleanupService`

### `func ProvideIdempotencyCleanupService(repo IdempotencyRepository, cfg *config.Config) *IdempotencyCleanupService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:334)
- 作用: 提供或初始化 `IdempotencyCleanupService` 依赖。

参数:
- `repo` (`IdempotencyRepository`): 参数 `repo`，类型 `IdempotencyRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*IdempotencyCleanupService`

## 方法清单

### `func (s *IdempotencyCleanupService) Start()`

- 定义位置: [backend/internal/service/idempotency_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency_cleanup_service.go:42)
- 作用: 启动该服务的后台循环、调度器或初始化流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *IdempotencyCleanupService) Stop()`

- 定义位置: [backend/internal/service/idempotency_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency_cleanup_service.go:52)
- 作用: 停止该服务的后台循环、调度器或运行状态。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *IdempotencyCleanupService) runLoop()`

- 定义位置: [backend/internal/service/idempotency_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency_cleanup_service.go:62)
- 作用: `IdempotencyCleanupService` 的内部方法 `runLoop`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *IdempotencyCleanupService) cleanupOnce()`

- 定义位置: [backend/internal/service/idempotency_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency_cleanup_service.go:79)
- 作用: `IdempotencyCleanupService` 的内部方法 `cleanupOnce`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

