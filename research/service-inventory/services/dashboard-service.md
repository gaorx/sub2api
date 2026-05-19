# DashboardService

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:42)
- 作用: DashboardService 提供管理员仪表盘统计服务。
- 源码注释: DashboardService 提供管理员仪表盘统计服务。
- 方法数量: 23

## 相关构造/Provider 函数

### `func NewDashboardService(usageRepo UsageLogRepository, aggRepo DashboardAggregationRepository, cache DashboardStatsCache, cfg *config.Config) *DashboardService`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:56)
- 作用: 构造 `DashboardService` 实例。

参数:
- `usageRepo` (`UsageLogRepository`): 参数 `usageRepo`，类型 `UsageLogRepository`，具体语义需要结合调用上下文。
- `aggRepo` (`DashboardAggregationRepository`): 参数 `aggRepo`，类型 `DashboardAggregationRepository`，具体语义需要结合调用上下文。
- `cache` (`DashboardStatsCache`): 参数 `cache`，类型 `DashboardStatsCache`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*DashboardService`

## 方法清单

### `func (s *DashboardService) GetDashboardStats(ctx context.Context) (*usagestats.DashboardStats, error)`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:105)
- 作用: 获取 `DashboardStats` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*usagestats.DashboardStats`
- `error`

### `func (s *DashboardService) GetUsageTrendWithFilters(ctx context.Context, startTime, endTime time.Time, granularity string, userID, apiKeyID, accountID, groupID int64, model string, requestType *int16, stream *bool, billingType *int8) ([]usagestats.TrendDataPoint, error)`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:127)
- 作用: 获取 `UsageTrendWithFilters` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `endTime` (`time.Time`): 统计、查询或过滤的结束时间。
- `granularity` (`string`): 参数 `granularity`，类型 `string`，具体语义需要结合调用上下文。
- `userID` (`int64`): 目标用户 ID。
- `apiKeyID` (`int64`): 目标 API Key 的 ID。
- `accountID` (`int64`): 目标账号 ID。
- `groupID` (`int64`): 目标分组 ID。
- `model` (`string`): 模型名称。
- `requestType` (`*int16`): 参数 `requestType`，类型 `*int16`，具体语义需要结合调用上下文。
- `stream` (`*bool`): 是否以流式方式处理请求或响应。
- `billingType` (`*int8`): 参数 `billingType`，类型 `*int8`，具体语义需要结合调用上下文。
返回值:
- `[]usagestats.TrendDataPoint`
- `error`

### `func (s *DashboardService) GetModelStatsWithFilters(ctx context.Context, startTime, endTime time.Time, userID, apiKeyID, accountID, groupID int64, requestType *int16, stream *bool, billingType *int8) ([]usagestats.ModelStat, error)`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:135)
- 作用: 获取 `ModelStatsWithFilters` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `endTime` (`time.Time`): 统计、查询或过滤的结束时间。
- `userID` (`int64`): 目标用户 ID。
- `apiKeyID` (`int64`): 目标 API Key 的 ID。
- `accountID` (`int64`): 目标账号 ID。
- `groupID` (`int64`): 目标分组 ID。
- `requestType` (`*int16`): 参数 `requestType`，类型 `*int16`，具体语义需要结合调用上下文。
- `stream` (`*bool`): 是否以流式方式处理请求或响应。
- `billingType` (`*int8`): 参数 `billingType`，类型 `*int8`，具体语义需要结合调用上下文。
返回值:
- `[]usagestats.ModelStat`
- `error`

### `func (s *DashboardService) GetModelStatsWithFiltersBySource(ctx context.Context, startTime, endTime time.Time, userID, apiKeyID, accountID, groupID int64, requestType *int16, stream *bool, billingType *int8, modelSource string) ([]usagestats.ModelStat, error)`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:143)
- 作用: 获取 `ModelStatsWithFiltersBySource` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `endTime` (`time.Time`): 统计、查询或过滤的结束时间。
- `userID` (`int64`): 目标用户 ID。
- `apiKeyID` (`int64`): 目标 API Key 的 ID。
- `accountID` (`int64`): 目标账号 ID。
- `groupID` (`int64`): 目标分组 ID。
- `requestType` (`*int16`): 参数 `requestType`，类型 `*int16`，具体语义需要结合调用上下文。
- `stream` (`*bool`): 是否以流式方式处理请求或响应。
- `billingType` (`*int8`): 参数 `billingType`，类型 `*int8`，具体语义需要结合调用上下文。
- `modelSource` (`string`): 参数 `modelSource`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]usagestats.ModelStat`
- `error`

### `func (s *DashboardService) GetGroupStatsWithFilters(ctx context.Context, startTime, endTime time.Time, userID, apiKeyID, accountID, groupID int64, requestType *int16, stream *bool, billingType *int8) ([]usagestats.GroupStat, error)`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:164)
- 作用: 获取 `GroupStatsWithFilters` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `endTime` (`time.Time`): 统计、查询或过滤的结束时间。
- `userID` (`int64`): 目标用户 ID。
- `apiKeyID` (`int64`): 目标 API Key 的 ID。
- `accountID` (`int64`): 目标账号 ID。
- `groupID` (`int64`): 目标分组 ID。
- `requestType` (`*int16`): 参数 `requestType`，类型 `*int16`，具体语义需要结合调用上下文。
- `stream` (`*bool`): 是否以流式方式处理请求或响应。
- `billingType` (`*int8`): 参数 `billingType`，类型 `*int8`，具体语义需要结合调用上下文。
返回值:
- `[]usagestats.GroupStat`
- `error`

### `func (s *DashboardService) GetGroupUsageSummary(ctx context.Context, todayStart time.Time) ([]usagestats.GroupUsageSummary, error)`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:173)
- 作用: GetGroupUsageSummary returns today's and cumulative cost for all groups.
- 源码注释: GetGroupUsageSummary returns today's and cumulative cost for all groups.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `todayStart` (`time.Time`): 时间参数 `todayStart`。
返回值:
- `[]usagestats.GroupUsageSummary`
- `error`

### `func (s *DashboardService) getCachedDashboardStats(ctx context.Context) (*usagestats.DashboardStats, bool, error)`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:181)
- 作用: `DashboardService` 的内部方法 `getCachedDashboardStats`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*usagestats.DashboardStats`
- `bool`
- `error`

### `func (s *DashboardService) refreshDashboardStats(ctx context.Context) (*usagestats.DashboardStats, error)`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:201)
- 作用: `DashboardService` 的内部方法 `refreshDashboardStats`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*usagestats.DashboardStats`
- `error`

### `func (s *DashboardService) refreshDashboardStatsAsync()`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:213)
- 作用: `DashboardService` 的内部方法 `refreshDashboardStatsAsync`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *DashboardService) fetchDashboardStats(ctx context.Context) (*usagestats.DashboardStats, error)`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:239)
- 作用: `DashboardService` 的内部方法 `fetchDashboardStats`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*usagestats.DashboardStats`
- `error`

### `func (s *DashboardService) saveDashboardStatsCache(ctx context.Context, stats *usagestats.DashboardStats)`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:250)
- 作用: `DashboardService` 的内部方法 `saveDashboardStatsCache`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `stats` (`*usagestats.DashboardStats`): 参数 `stats`，类型 `*usagestats.DashboardStats`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *DashboardService) evictDashboardStatsCache(reason error)`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:270)
- 作用: `DashboardService` 的内部方法 `evictDashboardStatsCache`，用于处理该服务职责范围内的子流程。

参数:
- `reason` (`error`): 参数 `reason`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *DashboardService) cacheOperationContext() (context.Context, context.CancelFunc)`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:285)
- 作用: `DashboardService` 的内部方法 `cacheOperationContext`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `context.Context`
- `context.CancelFunc`

### `func (s *DashboardService) applyAggregationStatus(ctx context.Context, stats *usagestats.DashboardStats)`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:289)
- 作用: `DashboardService` 的内部方法 `applyAggregationStatus`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `stats` (`*usagestats.DashboardStats`): 参数 `stats`，类型 `*usagestats.DashboardStats`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *DashboardService) refreshAggregationStaleness(stats *usagestats.DashboardStats)`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:298)
- 作用: `DashboardService` 的内部方法 `refreshAggregationStaleness`，用于处理该服务职责范围内的子流程。

参数:
- `stats` (`*usagestats.DashboardStats`): 参数 `stats`，类型 `*usagestats.DashboardStats`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *DashboardService) fetchAggregationUpdatedAt(ctx context.Context) time.Time`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:306)
- 作用: `DashboardService` 的内部方法 `fetchAggregationUpdatedAt`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `time.Time`

### `func (s *DashboardService) isAggregationStale(updatedAt, now time.Time) bool`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:321)
- 作用: `DashboardService` 的内部方法 `isAggregationStale`，用于处理该服务职责范围内的子流程。

参数:
- `updatedAt` (`time.Time`): 时间参数 `updatedAt`。
- `now` (`time.Time`): 当前时间。
返回值:
- `bool`

### `func (s *DashboardService) GetAPIKeyUsageTrend(ctx context.Context, startTime, endTime time.Time, granularity string, limit int) ([]usagestats.APIKeyUsageTrendPoint, error)`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:344)
- 作用: 获取 `APIKeyUsageTrend` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `endTime` (`time.Time`): 统计、查询或过滤的结束时间。
- `granularity` (`string`): 参数 `granularity`，类型 `string`，具体语义需要结合调用上下文。
- `limit` (`int`): 参数 `limit`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `[]usagestats.APIKeyUsageTrendPoint`
- `error`

### `func (s *DashboardService) GetUserUsageTrend(ctx context.Context, startTime, endTime time.Time, granularity string, limit int) ([]usagestats.UserUsageTrendPoint, error)`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:352)
- 作用: 获取 `UserUsageTrend` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `endTime` (`time.Time`): 统计、查询或过滤的结束时间。
- `granularity` (`string`): 参数 `granularity`，类型 `string`，具体语义需要结合调用上下文。
- `limit` (`int`): 参数 `limit`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `[]usagestats.UserUsageTrendPoint`
- `error`

### `func (s *DashboardService) GetUserSpendingRanking(ctx context.Context, startTime, endTime time.Time, limit int) (*usagestats.UserSpendingRankingResponse, error)`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:360)
- 作用: 获取 `UserSpendingRanking` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `endTime` (`time.Time`): 统计、查询或过滤的结束时间。
- `limit` (`int`): 参数 `limit`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*usagestats.UserSpendingRankingResponse`
- `error`

### `func (s *DashboardService) GetUserBreakdownStats(ctx context.Context, startTime, endTime time.Time, dim usagestats.UserBreakdownDimension, limit int) ([]usagestats.UserBreakdownItem, error)`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:368)
- 作用: 获取 `UserBreakdownStats` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `endTime` (`time.Time`): 统计、查询或过滤的结束时间。
- `dim` (`usagestats.UserBreakdownDimension`): 参数 `dim`，类型 `usagestats.UserBreakdownDimension`，具体语义需要结合调用上下文。
- `limit` (`int`): 参数 `limit`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `[]usagestats.UserBreakdownItem`
- `error`

### `func (s *DashboardService) GetBatchUserUsageStats(ctx context.Context, userIDs []int64, startTime, endTime time.Time) (map[int64]*usagestats.BatchUserUsageStats, error)`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:376)
- 作用: 获取 `BatchUserUsageStats` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userIDs` (`[]int64`): `userIDs` 对应的一组业务 ID。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `endTime` (`time.Time`): 统计、查询或过滤的结束时间。
返回值:
- `map[int64]*usagestats.BatchUserUsageStats`
- `error`

### `func (s *DashboardService) GetBatchAPIKeyUsageStats(ctx context.Context, apiKeyIDs []int64, startTime, endTime time.Time) (map[int64]*usagestats.BatchAPIKeyUsageStats, error)`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:384)
- 作用: 获取 `BatchAPIKeyUsageStats` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `apiKeyIDs` (`[]int64`): `apiKeyIDs` 对应的一组业务 ID。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `endTime` (`time.Time`): 统计、查询或过滤的结束时间。
返回值:
- `map[int64]*usagestats.BatchAPIKeyUsageStats`
- `error`

