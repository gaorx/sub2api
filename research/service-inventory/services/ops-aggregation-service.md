# OpsAggregationService

- 定义位置: [backend/internal/service/ops_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_aggregation_service.go:54)
- 作用: OpsAggregationService periodically backfills ops_metrics_hourly / ops_metrics_daily for stable long-window dashboard queries. It is safe to run in multi-replica deployments when Redis is available (leader lock).
- 源码注释: OpsAggregationService periodically backfills ops_metrics_hourly / ops_metrics_daily for stable long-window dashboard queries. It is safe to run in multi-replica deployments when Redis is available (leader lock).
- 方法数量: 9

## 相关构造/Provider 函数

### `func NewOpsAggregationService(opsRepo OpsRepository, settingRepo SettingRepository, db *sql.DB, redisClient *redis.Client, cfg *config.Config) *OpsAggregationService`

- 定义位置: [backend/internal/service/ops_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_aggregation_service.go:74)
- 作用: 构造 `OpsAggregationService` 实例。

参数:
- `opsRepo` (`OpsRepository`): 参数 `opsRepo`，类型 `OpsRepository`，具体语义需要结合调用上下文。
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `db` (`*sql.DB`): 参数 `db`，类型 `*sql.DB`，具体语义需要结合调用上下文。
- `redisClient` (`*redis.Client`): 参数 `redisClient`，类型 `*redis.Client`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*OpsAggregationService`

### `func ProvideOpsAggregationService(opsRepo OpsRepository, settingRepo SettingRepository, db *sql.DB, redisClient *redis.Client, cfg *config.Config) *OpsAggregationService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:247)
- 作用: ProvideOpsAggregationService creates and starts OpsAggregationService (hourly/daily pre-aggregation).

参数:
- `opsRepo` (`OpsRepository`): 参数 `opsRepo`，类型 `OpsRepository`，具体语义需要结合调用上下文。
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `db` (`*sql.DB`): 参数 `db`，类型 `*sql.DB`，具体语义需要结合调用上下文。
- `redisClient` (`*redis.Client`): 参数 `redisClient`，类型 `*redis.Client`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*OpsAggregationService`

## 方法清单

### `func (s *OpsAggregationService) Start()`

- 定义位置: [backend/internal/service/ops_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_aggregation_service.go:91)
- 作用: 启动该服务的后台循环、调度器或初始化流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpsAggregationService) Stop()`

- 定义位置: [backend/internal/service/ops_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_aggregation_service.go:104)
- 作用: 停止该服务的后台循环、调度器或运行状态。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpsAggregationService) hourlyLoop()`

- 定义位置: [backend/internal/service/ops_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_aggregation_service.go:115)
- 作用: `OpsAggregationService` 的内部方法 `hourlyLoop`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpsAggregationService) dailyLoop()`

- 定义位置: [backend/internal/service/ops_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_aggregation_service.go:132)
- 作用: `OpsAggregationService` 的内部方法 `dailyLoop`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpsAggregationService) aggregateHourly()`

- 定义位置: [backend/internal/service/ops_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_aggregation_service.go:149)
- 作用: `OpsAggregationService` 的内部方法 `aggregateHourly`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpsAggregationService) aggregateDaily()`

- 定义位置: [backend/internal/service/ops_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_aggregation_service.go:249)
- 作用: `OpsAggregationService` 的内部方法 `aggregateDaily`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpsAggregationService) isMonitoringEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/ops_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_aggregation_service.go:347)
- 作用: `OpsAggregationService` 的内部方法 `isMonitoringEnabled`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *OpsAggregationService) tryAcquireLeaderLock(ctx context.Context, key string, ttl time.Duration, logPrefix string) (func(), bool)`

- 定义位置: [backend/internal/service/ops_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_aggregation_service.go:383)
- 作用: `OpsAggregationService` 的内部方法 `tryAcquireLeaderLock`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `key` (`string`): 键名、缓存 key 或映射键。
- `ttl` (`time.Duration`): 缓存、锁或会话的存活时间。
- `logPrefix` (`string`): 参数 `logPrefix`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `func()`
- `bool`

### `func (s *OpsAggregationService) maybeLogSkip(prefix string)`

- 定义位置: [backend/internal/service/ops_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_aggregation_service.go:418)
- 作用: 按条件选择性执行 `maybeLogSkip`。

参数:
- `prefix` (`string`): 参数 `prefix`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

