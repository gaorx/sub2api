# UsageService

- 定义位置: [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:56)
- 作用: UsageService 使用统计服务
- 源码注释: UsageService 使用统计服务
- 方法数量: 21

## 相关构造/Provider 函数

### `func NewUsageService(usageRepo UsageLogRepository, userRepo UserRepository, entClient *dbent.Client, authCacheInvalidator APIKeyAuthCacheInvalidator) *UsageService`

- 定义位置: [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:64)
- 作用: NewUsageService 创建使用统计服务实例

参数:
- `usageRepo` (`UsageLogRepository`): 参数 `usageRepo`，类型 `UsageLogRepository`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `entClient` (`*dbent.Client`): 参数 `entClient`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
- `authCacheInvalidator` (`APIKeyAuthCacheInvalidator`): 参数 `authCacheInvalidator`，类型 `APIKeyAuthCacheInvalidator`，具体语义需要结合调用上下文。
返回值:
- `*UsageService`

## 方法清单

### `func (s *UsageService) Create(ctx context.Context, req CreateUsageLogRequest) (*UsageLog, error)`

- 定义位置: [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:74)
- 作用: Create 创建使用日志
- 源码注释: Create 创建使用日志

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`CreateUsageLogRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*UsageLog`
- `error`

### `func (s *UsageService) invalidateUsageCaches(ctx context.Context, userID int64, balanceUpdated bool)`

- 定义位置: [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:142)
- 作用: `UsageService` 的内部方法 `invalidateUsageCaches`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `balanceUpdated` (`bool`): 参数 `balanceUpdated`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *UsageService) GetByID(ctx context.Context, id int64) (*UsageLog, error)`

- 定义位置: [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:150)
- 作用: GetByID 根据ID获取使用日志
- 源码注释: GetByID 根据ID获取使用日志

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*UsageLog`
- `error`

### `func (s *UsageService) ListByUser(ctx context.Context, userID int64, params pagination.PaginationParams) ([]UsageLog, *pagination.PaginationResult, error)`

- 定义位置: [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:159)
- 作用: ListByUser 获取用户的使用日志列表
- 源码注释: ListByUser 获取用户的使用日志列表

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `params` (`pagination.PaginationParams`): 分页、列表或查询参数对象。
返回值:
- `[]UsageLog`
- `*pagination.PaginationResult`
- `error`

### `func (s *UsageService) ListByAPIKey(ctx context.Context, apiKeyID int64, params pagination.PaginationParams) ([]UsageLog, *pagination.PaginationResult, error)`

- 定义位置: [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:168)
- 作用: ListByAPIKey 获取API Key的使用日志列表
- 源码注释: ListByAPIKey 获取API Key的使用日志列表

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `apiKeyID` (`int64`): 目标 API Key 的 ID。
- `params` (`pagination.PaginationParams`): 分页、列表或查询参数对象。
返回值:
- `[]UsageLog`
- `*pagination.PaginationResult`
- `error`

### `func (s *UsageService) ListByAccount(ctx context.Context, accountID int64, params pagination.PaginationParams) ([]UsageLog, *pagination.PaginationResult, error)`

- 定义位置: [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:177)
- 作用: ListByAccount 获取账号的使用日志列表
- 源码注释: ListByAccount 获取账号的使用日志列表

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
- `params` (`pagination.PaginationParams`): 分页、列表或查询参数对象。
返回值:
- `[]UsageLog`
- `*pagination.PaginationResult`
- `error`

### `func (s *UsageService) GetStatsByUser(ctx context.Context, userID int64, startTime, endTime time.Time) (*UsageStats, error)`

- 定义位置: [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:186)
- 作用: GetStatsByUser 获取用户的使用统计
- 源码注释: GetStatsByUser 获取用户的使用统计

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `endTime` (`time.Time`): 统计、查询或过滤的结束时间。
返回值:
- `*UsageStats`
- `error`

### `func (s *UsageService) GetStatsByAPIKey(ctx context.Context, apiKeyID int64, startTime, endTime time.Time) (*UsageStats, error)`

- 定义位置: [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:205)
- 作用: GetStatsByAPIKey 获取API Key的使用统计
- 源码注释: GetStatsByAPIKey 获取API Key的使用统计

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `apiKeyID` (`int64`): 目标 API Key 的 ID。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `endTime` (`time.Time`): 统计、查询或过滤的结束时间。
返回值:
- `*UsageStats`
- `error`

### `func (s *UsageService) GetStatsByAccount(ctx context.Context, accountID int64, startTime, endTime time.Time) (*UsageStats, error)`

- 定义位置: [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:224)
- 作用: GetStatsByAccount 获取账号的使用统计
- 源码注释: GetStatsByAccount 获取账号的使用统计

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `endTime` (`time.Time`): 统计、查询或过滤的结束时间。
返回值:
- `*UsageStats`
- `error`

### `func (s *UsageService) GetStatsByModel(ctx context.Context, modelName string, startTime, endTime time.Time) (*UsageStats, error)`

- 定义位置: [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:243)
- 作用: GetStatsByModel 获取模型的使用统计
- 源码注释: GetStatsByModel 获取模型的使用统计

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `modelName` (`string`): 参数 `modelName`，类型 `string`，具体语义需要结合调用上下文。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `endTime` (`time.Time`): 统计、查询或过滤的结束时间。
返回值:
- `*UsageStats`
- `error`

### `func (s *UsageService) GetDailyStats(ctx context.Context, userID int64, days int) ([]map[string]any, error)`

- 定义位置: [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:262)
- 作用: GetDailyStats 获取每日使用统计（最近N天）
- 源码注释: GetDailyStats 获取每日使用统计（最近N天）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `days` (`int`): 参数 `days`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `[]map[string]any`
- `error`

### `func (s *UsageService) Delete(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:275)
- 作用: Delete 删除使用日志（管理员功能，谨慎使用）
- 源码注释: Delete 删除使用日志（管理员功能，谨慎使用）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *UsageService) GetUserDashboardStats(ctx context.Context, userID int64) (*usagestats.UserDashboardStats, error)`

- 定义位置: [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:283)
- 作用: GetUserDashboardStats returns per-user dashboard summary stats.
- 源码注释: GetUserDashboardStats returns per-user dashboard summary stats.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `*usagestats.UserDashboardStats`
- `error`

### `func (s *UsageService) GetAPIKeyDashboardStats(ctx context.Context, apiKeyID int64) (*usagestats.UserDashboardStats, error)`

- 定义位置: [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:292)
- 作用: GetAPIKeyDashboardStats returns dashboard summary stats filtered by API Key.
- 源码注释: GetAPIKeyDashboardStats returns dashboard summary stats filtered by API Key.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `apiKeyID` (`int64`): 目标 API Key 的 ID。
返回值:
- `*usagestats.UserDashboardStats`
- `error`

### `func (s *UsageService) GetUserUsageTrendByUserID(ctx context.Context, userID int64, startTime, endTime time.Time, granularity string) ([]usagestats.TrendDataPoint, error)`

- 定义位置: [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:301)
- 作用: GetUserUsageTrendByUserID returns per-user usage trend.
- 源码注释: GetUserUsageTrendByUserID returns per-user usage trend.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `endTime` (`time.Time`): 统计、查询或过滤的结束时间。
- `granularity` (`string`): 参数 `granularity`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]usagestats.TrendDataPoint`
- `error`

### `func (s *UsageService) GetUserModelStats(ctx context.Context, userID int64, startTime, endTime time.Time) ([]usagestats.ModelStat, error)`

- 定义位置: [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:310)
- 作用: GetUserModelStats returns per-user model usage stats.
- 源码注释: GetUserModelStats returns per-user model usage stats.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `endTime` (`time.Time`): 统计、查询或过滤的结束时间。
返回值:
- `[]usagestats.ModelStat`
- `error`

### `func (s *UsageService) GetAPIKeyModelStats(ctx context.Context, apiKeyID int64, startTime, endTime time.Time) ([]usagestats.ModelStat, error)`

- 定义位置: [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:319)
- 作用: GetAPIKeyModelStats returns per-model usage stats for a specific API Key.
- 源码注释: GetAPIKeyModelStats returns per-model usage stats for a specific API Key.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `apiKeyID` (`int64`): 目标 API Key 的 ID。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `endTime` (`time.Time`): 统计、查询或过滤的结束时间。
返回值:
- `[]usagestats.ModelStat`
- `error`

### `func (s *UsageService) GetBatchAPIKeyUsageStats(ctx context.Context, apiKeyIDs []int64, startTime, endTime time.Time) (map[int64]*usagestats.BatchAPIKeyUsageStats, error)`

- 定义位置: [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:328)
- 作用: GetBatchAPIKeyUsageStats returns today/total actual_cost for given api keys.
- 源码注释: GetBatchAPIKeyUsageStats returns today/total actual_cost for given api keys.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `apiKeyIDs` (`[]int64`): `apiKeyIDs` 对应的一组业务 ID。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `endTime` (`time.Time`): 统计、查询或过滤的结束时间。
返回值:
- `map[int64]*usagestats.BatchAPIKeyUsageStats`
- `error`

### `func (s *UsageService) ListWithFilters(ctx context.Context, params pagination.PaginationParams, filters usagestats.UsageLogFilters) ([]UsageLog, *pagination.PaginationResult, error)`

- 定义位置: [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:337)
- 作用: ListWithFilters lists usage logs with admin filters.
- 源码注释: ListWithFilters lists usage logs with admin filters.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `params` (`pagination.PaginationParams`): 分页、列表或查询参数对象。
- `filters` (`usagestats.UsageLogFilters`): 筛选条件。
返回值:
- `[]UsageLog`
- `*pagination.PaginationResult`
- `error`

### `func (s *UsageService) GetGlobalStats(ctx context.Context, startTime, endTime time.Time) (*usagestats.UsageStats, error)`

- 定义位置: [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:346)
- 作用: GetGlobalStats returns global usage stats for a time range.
- 源码注释: GetGlobalStats returns global usage stats for a time range.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `endTime` (`time.Time`): 统计、查询或过滤的结束时间。
返回值:
- `*usagestats.UsageStats`
- `error`

### `func (s *UsageService) GetStatsWithFilters(ctx context.Context, filters usagestats.UsageLogFilters) (*usagestats.UsageStats, error)`

- 定义位置: [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:355)
- 作用: GetStatsWithFilters returns usage stats with optional filters.
- 源码注释: GetStatsWithFilters returns usage stats with optional filters.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `filters` (`usagestats.UsageLogFilters`): 筛选条件。
返回值:
- `*usagestats.UsageStats`
- `error`

