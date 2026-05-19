# UsageCleanupService

- 定义位置: [backend/internal/service/usage_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_cleanup_service.go:26)
- 作用: UsageCleanupService 负责创建与执行使用记录清理任务
- 源码注释: UsageCleanupService 负责创建与执行使用记录清理任务
- 方法数量: 14

## 相关构造/Provider 函数

### `func NewUsageCleanupService(repo UsageCleanupRepository, timingWheel *TimingWheelService, dashboard *DashboardAggregationService, cfg *config.Config) *UsageCleanupService`

- 定义位置: [backend/internal/service/usage_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_cleanup_service.go:40)
- 作用: 构造 `UsageCleanupService` 实例。

参数:
- `repo` (`UsageCleanupRepository`): 参数 `repo`，类型 `UsageCleanupRepository`，具体语义需要结合调用上下文。
- `timingWheel` (`*TimingWheelService`): 参数 `timingWheel`，类型 `*TimingWheelService`，具体语义需要结合调用上下文。
- `dashboard` (`*DashboardAggregationService`): 参数 `dashboard`，类型 `*DashboardAggregationService`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*UsageCleanupService`

### `func ProvideUsageCleanupService(repo UsageCleanupRepository, timingWheel *TimingWheelService, dashboardAgg *DashboardAggregationService, cfg *config.Config) *UsageCleanupService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:140)
- 作用: ProvideUsageCleanupService 创建并启动使用记录清理任务服务

参数:
- `repo` (`UsageCleanupRepository`): 参数 `repo`，类型 `UsageCleanupRepository`，具体语义需要结合调用上下文。
- `timingWheel` (`*TimingWheelService`): 参数 `timingWheel`，类型 `*TimingWheelService`，具体语义需要结合调用上下文。
- `dashboardAgg` (`*DashboardAggregationService`): 参数 `dashboardAgg`，类型 `*DashboardAggregationService`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*UsageCleanupService`

## 方法清单

### `func (s *UsageCleanupService) Start()`

- 定义位置: [backend/internal/service/usage_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_cleanup_service.go:83)
- 作用: 启动该服务的后台循环、调度器或初始化流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *UsageCleanupService) Stop()`

- 定义位置: [backend/internal/service/usage_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_cleanup_service.go:103)
- 作用: 停止该服务的后台循环、调度器或运行状态。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *UsageCleanupService) ListTasks(ctx context.Context, params pagination.PaginationParams) ([]UsageCleanupTask, *pagination.PaginationResult, error)`

- 定义位置: [backend/internal/service/usage_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_cleanup_service.go:118)
- 作用: 列出 `Tasks` 相关结果集合。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `params` (`pagination.PaginationParams`): 分页、列表或查询参数对象。
返回值:
- `[]UsageCleanupTask`
- `*pagination.PaginationResult`
- `error`

### `func (s *UsageCleanupService) CreateTask(ctx context.Context, filters UsageCleanupFilters, createdBy int64) (*UsageCleanupTask, error)`

- 定义位置: [backend/internal/service/usage_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_cleanup_service.go:125)
- 作用: 创建 `Task` 相关数据或流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `filters` (`UsageCleanupFilters`): 筛选条件。
- `createdBy` (`int64`): 参数 `createdBy`，类型 `int64`，具体语义需要结合调用上下文。
返回值:
- `*UsageCleanupTask`
- `error`

### `func (s *UsageCleanupService) runOnce()`

- 定义位置: [backend/internal/service/usage_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_cleanup_service.go:157)
- 作用: `UsageCleanupService` 的内部方法 `runOnce`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *UsageCleanupService) executeTask(ctx context.Context, task *UsageCleanupTask)`

- 定义位置: [backend/internal/service/usage_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_cleanup_service.go:189)
- 作用: `UsageCleanupService` 的内部方法 `executeTask`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `task` (`*UsageCleanupTask`): 参数 `task`，类型 `*UsageCleanupTask`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *UsageCleanupService) markTaskFailed(taskID int64, deletedRows int64, err error)`

- 定义位置: [backend/internal/service/usage_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_cleanup_service.go:259)
- 作用: `UsageCleanupService` 的内部方法 `markTaskFailed`，用于处理该服务职责范围内的子流程。

参数:
- `taskID` (`int64`): `taskID` 对应的业务 ID。
- `deletedRows` (`int64`): 参数 `deletedRows`，类型 `int64`，具体语义需要结合调用上下文。
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *UsageCleanupService) isTaskCanceled(ctx context.Context, taskID int64) (bool, error)`

- 定义位置: [backend/internal/service/usage_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_cleanup_service.go:272)
- 作用: `UsageCleanupService` 的内部方法 `isTaskCanceled`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `taskID` (`int64`): `taskID` 对应的业务 ID。
返回值:
- `bool`
- `error`

### `func (s *UsageCleanupService) validateFilters(filters UsageCleanupFilters) error`

- 定义位置: [backend/internal/service/usage_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_cleanup_service.go:291)
- 作用: `UsageCleanupService` 的内部方法 `validateFilters`，用于处理该服务职责范围内的子流程。

参数:
- `filters` (`UsageCleanupFilters`): 筛选条件。
返回值:
- `error`

### `func (s *UsageCleanupService) CancelTask(ctx context.Context, taskID int64, canceledBy int64) error`

- 定义位置: [backend/internal/service/usage_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_cleanup_service.go:308)
- 作用: 判断是否可以执行 `celTask`。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `taskID` (`int64`): `taskID` 对应的业务 ID。
- `canceledBy` (`int64`): 参数 `canceledBy`，类型 `int64`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *UsageCleanupService) maxRangeDays() int`

- 定义位置: [backend/internal/service/usage_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_cleanup_service.go:389)
- 作用: `UsageCleanupService` 的内部方法 `maxRangeDays`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `int`

### `func (s *UsageCleanupService) batchSize() int`

- 定义位置: [backend/internal/service/usage_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_cleanup_service.go:399)
- 作用: `UsageCleanupService` 的内部方法 `batchSize`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `int`

### `func (s *UsageCleanupService) workerInterval() time.Duration`

- 定义位置: [backend/internal/service/usage_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_cleanup_service.go:409)
- 作用: `UsageCleanupService` 的内部方法 `workerInterval`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Duration`

### `func (s *UsageCleanupService) taskTimeout() time.Duration`

- 定义位置: [backend/internal/service/usage_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_cleanup_service.go:419)
- 作用: `UsageCleanupService` 的内部方法 `taskTimeout`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Duration`

