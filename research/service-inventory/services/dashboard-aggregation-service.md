# DashboardAggregationService

- 定义位置: [backend/internal/service/dashboard_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_aggregation_service.go:43)
- 作用: DashboardAggregationService 负责定时聚合与回填。
- 源码注释: DashboardAggregationService 负责定时聚合与回填。
- 方法数量: 9

## 相关构造/Provider 函数

### `func NewDashboardAggregationService(repo DashboardAggregationRepository, timingWheel *TimingWheelService, cfg *config.Config) *DashboardAggregationService`

- 定义位置: [backend/internal/service/dashboard_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_aggregation_service.go:52)
- 作用: NewDashboardAggregationService 创建聚合服务。

参数:
- `repo` (`DashboardAggregationRepository`): 参数 `repo`，类型 `DashboardAggregationRepository`，具体语义需要结合调用上下文。
- `timingWheel` (`*TimingWheelService`): 参数 `timingWheel`，类型 `*TimingWheelService`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*DashboardAggregationService`

### `func ProvideDashboardAggregationService(repo DashboardAggregationRepository, timingWheel *TimingWheelService, cfg *config.Config) *DashboardAggregationService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:133)
- 作用: ProvideDashboardAggregationService 创建并启动仪表盘聚合服务

参数:
- `repo` (`DashboardAggregationRepository`): 参数 `repo`，类型 `DashboardAggregationRepository`，具体语义需要结合调用上下文。
- `timingWheel` (`*TimingWheelService`): 参数 `timingWheel`，类型 `*TimingWheelService`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*DashboardAggregationService`

## 方法清单

### `func (s *DashboardAggregationService) Start()`

- 定义位置: [backend/internal/service/dashboard_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_aggregation_service.go:65)
- 作用: Start 启动定时聚合作业（重启生效配置）。
- 源码注释: Start 启动定时聚合作业（重启生效配置）。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *DashboardAggregationService) TriggerBackfill(start, end time.Time) error`

- 定义位置: [backend/internal/service/dashboard_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_aggregation_service.go:93)
- 作用: TriggerBackfill 触发回填（异步）。
- 源码注释: TriggerBackfill 触发回填（异步）。

参数:
- `start` (`time.Time`): 时间范围、切片或处理流程的起点。
- `end` (`time.Time`): 时间范围、切片或处理流程的终点。
返回值:
- `error`

### `func (s *DashboardAggregationService) TriggerRecomputeRange(start, end time.Time) error`

- 定义位置: [backend/internal/service/dashboard_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_aggregation_service.go:125)
- 作用: TriggerRecomputeRange 触发指定范围的重新计算（异步）。 与 TriggerBackfill 不同： - 不依赖 backfill_enabled（这是内部一致性修复） - 不更新 watermark（避免影响正常增量聚合游标）
- 源码注释: TriggerRecomputeRange 触发指定范围的重新计算（异步）。 与 TriggerBackfill 不同： - 不依赖 backfill_enabled（这是内部一致性修复） - 不更新 watermark（避免影响正常增量聚合游标）

参数:
- `start` (`time.Time`): 时间范围、切片或处理流程的起点。
- `end` (`time.Time`): 时间范围、切片或处理流程的终点。
返回值:
- `error`

### `func (s *DashboardAggregationService) recomputeRecentDays()`

- 定义位置: [backend/internal/service/dashboard_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_aggregation_service.go:156)
- 作用: `DashboardAggregationService` 的内部方法 `recomputeRecentDays`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *DashboardAggregationService) recomputeRange(ctx context.Context, start, end time.Time) error`

- 定义位置: [backend/internal/service/dashboard_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_aggregation_service.go:172)
- 作用: `DashboardAggregationService` 的内部方法 `recomputeRange`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `start` (`time.Time`): 时间范围、切片或处理流程的起点。
- `end` (`time.Time`): 时间范围、切片或处理流程的终点。
返回值:
- `error`

### `func (s *DashboardAggregationService) runScheduledAggregation()`

- 定义位置: [backend/internal/service/dashboard_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_aggregation_service.go:190)
- 作用: `DashboardAggregationService` 的内部方法 `runScheduledAggregation`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *DashboardAggregationService) backfillRange(ctx context.Context, start, end time.Time) error`

- 定义位置: [backend/internal/service/dashboard_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_aggregation_service.go:239)
- 作用: `DashboardAggregationService` 的内部方法 `backfillRange`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `start` (`time.Time`): 时间范围、切片或处理流程的起点。
- `end` (`time.Time`): 时间范围、切片或处理流程的终点。
返回值:
- `error`

### `func (s *DashboardAggregationService) aggregateRange(ctx context.Context, start, end time.Time) error`

- 定义位置: [backend/internal/service/dashboard_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_aggregation_service.go:279)
- 作用: `DashboardAggregationService` 的内部方法 `aggregateRange`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `start` (`time.Time`): 时间范围、切片或处理流程的起点。
- `end` (`time.Time`): 时间范围、切片或处理流程的终点。
返回值:
- `error`

### `func (s *DashboardAggregationService) maybeCleanupRetention(ctx context.Context, now time.Time)`

- 定义位置: [backend/internal/service/dashboard_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_aggregation_service.go:289)
- 作用: 按条件选择性执行 `maybeCleanupRetention`。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `now` (`time.Time`): 当前时间。
返回值:
- 无返回值。

