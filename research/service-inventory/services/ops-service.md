# OpsService

- 定义位置: [backend/internal/service/ops_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_service.go:40)
- 作用: OpsService provides ingestion and query APIs for the Ops monitoring module.
- 源码注释: OpsService provides ingestion and query APIs for the Ops monitoring module.
- 方法数量: 68

## 相关构造/Provider 函数

### `func NewOpsService(opsRepo OpsRepository, settingRepo SettingRepository, cfg *config.Config, accountRepo AccountRepository, userRepo UserRepository, concurrencyService *ConcurrencyService, gatewayService *GatewayService, openAIGatewayService *OpenAIGatewayService, geminiCompatService *GeminiMessagesCompatService, antigravityGatewayService *AntigravityGatewayService, systemLogSink *OpsSystemLogSink) *OpsService`

- 定义位置: [backend/internal/service/ops_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_service.go:77)
- 作用: 构造 `OpsService` 实例。

参数:
- `opsRepo` (`OpsRepository`): 参数 `opsRepo`，类型 `OpsRepository`，具体语义需要结合调用上下文。
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `concurrencyService` (`*ConcurrencyService`): 参数 `concurrencyService`，类型 `*ConcurrencyService`，具体语义需要结合调用上下文。
- `gatewayService` (`*GatewayService`): 参数 `gatewayService`，类型 `*GatewayService`，具体语义需要结合调用上下文。
- `openAIGatewayService` (`*OpenAIGatewayService`): 参数 `openAIGatewayService`，类型 `*OpenAIGatewayService`，具体语义需要结合调用上下文。
- `geminiCompatService` (`*GeminiMessagesCompatService`): 参数 `geminiCompatService`，类型 `*GeminiMessagesCompatService`，具体语义需要结合调用上下文。
- `antigravityGatewayService` (`*AntigravityGatewayService`): 参数 `antigravityGatewayService`，类型 `*AntigravityGatewayService`，具体语义需要结合调用上下文。
- `systemLogSink` (`*OpsSystemLogSink`): 参数 `systemLogSink`，类型 `*OpsSystemLogSink`，具体语义需要结合调用上下文。
返回值:
- `*OpsService`

## 方法清单

### `func (s *OpsService) GetAccountAvailabilityStats(ctx context.Context, platformFilter string, groupIDFilter *int64) (map[string]*PlatformAvailability, map[int64]*GroupAvailability, map[int64]*AccountAvailability, *time.Time, error)`

- 定义位置: [backend/internal/service/ops_account_availability.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_account_availability.go:12)
- 作用: GetAccountAvailabilityStats returns current account availability stats. Query-level filtering is intentionally limited to platform/group to match the dashboard scope.
- 源码注释: GetAccountAvailabilityStats returns current account availability stats. Query-level filtering is intentionally limited to platform/group to match the dashboard scope.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `platformFilter` (`string`): 参数 `platformFilter`，类型 `string`，具体语义需要结合调用上下文。
- `groupIDFilter` (`*int64`): 参数 `groupIDFilter`，类型 `*int64`，具体语义需要结合调用上下文。
返回值:
- `map[string]*PlatformAvailability`
- `map[int64]*GroupAvailability`
- `map[int64]*AccountAvailability`
- `*time.Time`
- `error`

### `func (s *OpsService) GetAccountAvailability(ctx context.Context, platformFilter string, groupIDFilter *int64) (*OpsAccountAvailability, error)`

- 定义位置: [backend/internal/service/ops_account_availability.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_account_availability.go:166)
- 作用: 获取 `AccountAvailability` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `platformFilter` (`string`): 参数 `platformFilter`，类型 `string`，具体语义需要结合调用上下文。
- `groupIDFilter` (`*int64`): 参数 `groupIDFilter`，类型 `*int64`，具体语义需要结合调用上下文。
返回值:
- `*OpsAccountAvailability`
- `error`

### `func (s *OpsService) ListAlertRules(ctx context.Context) ([]*OpsAlertRule, error)`

- 定义位置: [backend/internal/service/ops_alerts.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alerts.go:13)
- 作用: 列出 `AlertRules` 相关结果集合。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]*OpsAlertRule`
- `error`

### `func (s *OpsService) CreateAlertRule(ctx context.Context, rule *OpsAlertRule) (*OpsAlertRule, error)`

- 定义位置: [backend/internal/service/ops_alerts.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alerts.go:23)
- 作用: 创建 `AlertRule` 相关数据或流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `rule` (`*OpsAlertRule`): 参数 `rule`，类型 `*OpsAlertRule`，具体语义需要结合调用上下文。
返回值:
- `*OpsAlertRule`
- `error`

### `func (s *OpsService) UpdateAlertRule(ctx context.Context, rule *OpsAlertRule) (*OpsAlertRule, error)`

- 定义位置: [backend/internal/service/ops_alerts.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alerts.go:41)
- 作用: 更新 `AlertRule` 相关状态或数据。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `rule` (`*OpsAlertRule`): 参数 `rule`，类型 `*OpsAlertRule`，具体语义需要结合调用上下文。
返回值:
- `*OpsAlertRule`
- `error`

### `func (s *OpsService) DeleteAlertRule(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/ops_alerts.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alerts.go:62)
- 作用: 删除 `AlertRule` 相关数据或缓存。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *OpsService) ListAlertEvents(ctx context.Context, filter *OpsAlertEventFilter) ([]*OpsAlertEvent, error)`

- 定义位置: [backend/internal/service/ops_alerts.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alerts.go:81)
- 作用: 列出 `AlertEvents` 相关结果集合。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `filter` (`*OpsAlertEventFilter`): 筛选条件。
返回值:
- `[]*OpsAlertEvent`
- `error`

### `func (s *OpsService) GetAlertEventByID(ctx context.Context, eventID int64) (*OpsAlertEvent, error)`

- 定义位置: [backend/internal/service/ops_alerts.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alerts.go:91)
- 作用: 获取 `AlertEventByID` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `eventID` (`int64`): `eventID` 对应的业务 ID。
返回值:
- `*OpsAlertEvent`
- `error`

### `func (s *OpsService) GetActiveAlertEvent(ctx context.Context, ruleID int64) (*OpsAlertEvent, error)`

- 定义位置: [backend/internal/service/ops_alerts.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alerts.go:114)
- 作用: 获取 `ActiveAlertEvent` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `ruleID` (`int64`): `ruleID` 对应的业务 ID。
返回值:
- `*OpsAlertEvent`
- `error`

### `func (s *OpsService) CreateAlertSilence(ctx context.Context, input *OpsAlertSilence) (*OpsAlertSilence, error)`

- 定义位置: [backend/internal/service/ops_alerts.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alerts.go:127)
- 作用: 创建 `AlertSilence` 相关数据或流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*OpsAlertSilence`): 参数 `input`，类型 `*OpsAlertSilence`，具体语义需要结合调用上下文。
返回值:
- `*OpsAlertSilence`
- `error`

### `func (s *OpsService) IsAlertSilenced(ctx context.Context, ruleID int64, platform string, groupID *int64, region *string, now time.Time) (bool, error)`

- 定义位置: [backend/internal/service/ops_alerts.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alerts.go:154)
- 作用: 判断 `AlertSilenced` 条件是否成立。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `ruleID` (`int64`): `ruleID` 对应的业务 ID。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `groupID` (`*int64`): 目标分组 ID。
- `region` (`*string`): 参数 `region`，类型 `*string`，具体语义需要结合调用上下文。
- `now` (`time.Time`): 当前时间。
返回值:
- `bool`
- `error`

### `func (s *OpsService) GetLatestAlertEvent(ctx context.Context, ruleID int64) (*OpsAlertEvent, error)`

- 定义位置: [backend/internal/service/ops_alerts.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alerts.go:170)
- 作用: 获取 `LatestAlertEvent` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `ruleID` (`int64`): `ruleID` 对应的业务 ID。
返回值:
- `*OpsAlertEvent`
- `error`

### `func (s *OpsService) CreateAlertEvent(ctx context.Context, event *OpsAlertEvent) (*OpsAlertEvent, error)`

- 定义位置: [backend/internal/service/ops_alerts.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alerts.go:183)
- 作用: 创建 `AlertEvent` 相关数据或流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `event` (`*OpsAlertEvent`): 参数 `event`，类型 `*OpsAlertEvent`，具体语义需要结合调用上下文。
返回值:
- `*OpsAlertEvent`
- `error`

### `func (s *OpsService) UpdateAlertEventStatus(ctx context.Context, eventID int64, status string, resolvedAt *time.Time) error`

- 定义位置: [backend/internal/service/ops_alerts.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alerts.go:201)
- 作用: 更新 `AlertEventStatus` 相关状态或数据。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `eventID` (`int64`): `eventID` 对应的业务 ID。
- `status` (`string`): 状态值，通常用于筛选、判断或更新。
- `resolvedAt` (`*time.Time`): 时间参数 `resolvedAt`。
返回值:
- `error`

### `func (s *OpsService) UpdateAlertEventEmailSent(ctx context.Context, eventID int64, emailSent bool) error`

- 定义位置: [backend/internal/service/ops_alerts.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alerts.go:221)
- 作用: 更新 `AlertEventEmailSent` 相关状态或数据。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `eventID` (`int64`): `eventID` 对应的业务 ID。
- `emailSent` (`bool`): 参数 `emailSent`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *OpsService) listAllAccountsForOps(ctx context.Context, platformFilter string) ([]Account, error)`

- 定义位置: [backend/internal/service/ops_concurrency.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_concurrency.go:16)
- 作用: `OpsService` 的内部方法 `listAllAccountsForOps`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `platformFilter` (`string`): 参数 `platformFilter`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]Account`
- `error`

### `func (s *OpsService) getAccountsLoadMapBestEffort(ctx context.Context, accounts []Account) map[int64]*AccountLoadInfo`

- 定义位置: [backend/internal/service/ops_concurrency.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_concurrency.go:53)
- 作用: `OpsService` 的内部方法 `getAccountsLoadMapBestEffort`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accounts` (`[]Account`): 账号对象集合。
返回值:
- `map[int64]*AccountLoadInfo`

### `func (s *OpsService) GetConcurrencyStats(ctx context.Context, platformFilter string, groupIDFilter *int64) (map[string]*PlatformConcurrencyInfo, map[int64]*GroupConcurrencyInfo, map[int64]*AccountConcurrencyInfo, *time.Time, error)`

- 定义位置: [backend/internal/service/ops_concurrency.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_concurrency.go:106)
- 作用: GetConcurrencyStats returns real-time concurrency usage aggregated by platform/group/account. Optional filters: - platformFilter: only include accounts in that platform (best-effort reduces DB load) - groupIDFilter: only include accounts that belong to that group
- 源码注释: GetConcurrencyStats returns real-time concurrency usage aggregated by platform/group/account. Optional filters: - platformFilter: only include accounts in that platform (best-effort reduces DB load) - groupIDFilter: only include accounts that belong to that group

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `platformFilter` (`string`): 参数 `platformFilter`，类型 `string`，具体语义需要结合调用上下文。
- `groupIDFilter` (`*int64`): 参数 `groupIDFilter`，类型 `*int64`，具体语义需要结合调用上下文。
返回值:
- `map[string]*PlatformConcurrencyInfo`
- `map[int64]*GroupConcurrencyInfo`
- `map[int64]*AccountConcurrencyInfo`
- `*time.Time`
- `error`

### `func (s *OpsService) listAllActiveUsersForOps(ctx context.Context) ([]User, error)`

- 定义位置: [backend/internal/service/ops_concurrency.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_concurrency.go:261)
- 作用: listAllActiveUsersForOps returns all active users with their concurrency settings.
- 源码注释: listAllActiveUsersForOps returns all active users with their concurrency settings.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]User`
- `error`

### `func (s *OpsService) getUsersLoadMapBestEffort(ctx context.Context, users []User) map[int64]*UserLoadInfo`

- 定义位置: [backend/internal/service/ops_concurrency.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_concurrency.go:301)
- 作用: getUsersLoadMapBestEffort returns user load info for the given users.
- 源码注释: getUsersLoadMapBestEffort returns user load info for the given users.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `users` (`[]User`): 用户对象集合。
返回值:
- `map[int64]*UserLoadInfo`

### `func (s *OpsService) GetUserConcurrencyStats(ctx context.Context) (map[int64]*UserConcurrencyInfo, *time.Time, error)`

- 定义位置: [backend/internal/service/ops_concurrency.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_concurrency.go:349)
- 作用: GetUserConcurrencyStats returns real-time concurrency usage for all active users.
- 源码注释: GetUserConcurrencyStats returns real-time concurrency usage for all active users.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `map[int64]*UserConcurrencyInfo`
- `*time.Time`
- `error`

### `func (s *OpsService) GetDashboardOverview(ctx context.Context, filter *OpsDashboardFilter) (*OpsDashboardOverview, error)`

- 定义位置: [backend/internal/service/ops_dashboard.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_dashboard.go:13)
- 作用: 获取 `DashboardOverview` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `filter` (`*OpsDashboardFilter`): 筛选条件。
返回值:
- `*OpsDashboardOverview`
- `error`

### `func (s *OpsService) resolveOpsQueryMode(ctx context.Context, requested OpsQueryMode) OpsQueryMode`

- 定义位置: [backend/internal/service/ops_dashboard.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_dashboard.go:73)
- 作用: `OpsService` 的内部方法 `resolveOpsQueryMode`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `requested` (`OpsQueryMode`): 参数 `requested`，类型 `OpsQueryMode`，具体语义需要结合调用上下文。
返回值:
- `OpsQueryMode`

### `func (s *OpsService) GetErrorTrend(ctx context.Context, filter *OpsDashboardFilter, bucketSeconds int) (*OpsErrorTrendResponse, error)`

- 定义位置: [backend/internal/service/ops_errors.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_errors.go:9)
- 作用: 获取 `ErrorTrend` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `filter` (`*OpsDashboardFilter`): 筛选条件。
- `bucketSeconds` (`int`): 参数 `bucketSeconds`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*OpsErrorTrendResponse`
- `error`

### `func (s *OpsService) GetErrorDistribution(ctx context.Context, filter *OpsDashboardFilter) (*OpsErrorDistributionResponse, error)`

- 定义位置: [backend/internal/service/ops_errors.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_errors.go:35)
- 作用: 获取 `ErrorDistribution` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `filter` (`*OpsDashboardFilter`): 筛选条件。
返回值:
- `*OpsErrorDistributionResponse`
- `error`

### `func (s *OpsService) GetLatencyHistogram(ctx context.Context, filter *OpsDashboardFilter) (*OpsLatencyHistogramResponse, error)`

- 定义位置: [backend/internal/service/ops_histograms.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_histograms.go:9)
- 作用: 获取 `LatencyHistogram` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `filter` (`*OpsDashboardFilter`): 筛选条件。
返回值:
- `*OpsLatencyHistogramResponse`
- `error`

### `func (s *OpsService) GetRuntimeLogConfig(ctx context.Context) (*OpsRuntimeLogConfig, error)`

- 定义位置: [backend/internal/service/ops_log_runtime.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_log_runtime.go:90)
- 作用: 获取 `RuntimeLogConfig` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*OpsRuntimeLogConfig`
- `error`

### `func (s *OpsService) UpdateRuntimeLogConfig(ctx context.Context, req *OpsRuntimeLogConfig, operatorID int64) (*OpsRuntimeLogConfig, error)`

- 定义位置: [backend/internal/service/ops_log_runtime.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_log_runtime.go:122)
- 作用: 更新 `RuntimeLogConfig` 相关状态或数据。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`*OpsRuntimeLogConfig`): 请求参数对象，聚合当前操作所需的输入字段。
- `operatorID` (`int64`): `operatorID` 对应的业务 ID。
返回值:
- `*OpsRuntimeLogConfig`
- `error`

### `func (s *OpsService) ResetRuntimeLogConfig(ctx context.Context, operatorID int64) (*OpsRuntimeLogConfig, error)`

- 定义位置: [backend/internal/service/ops_log_runtime.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_log_runtime.go:172)
- 作用: `OpsService` 的内部方法 `ResetRuntimeLogConfig`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `operatorID` (`int64`): `operatorID` 对应的业务 ID。
返回值:
- `*OpsRuntimeLogConfig`
- `error`

### `func (s *OpsService) applyRuntimeLogConfigOnStartup(ctx context.Context)`

- 定义位置: [backend/internal/service/ops_log_runtime.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_log_runtime.go:233)
- 作用: `OpsService` 的内部方法 `applyRuntimeLogConfigOnStartup`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- 无返回值。

### `func (s *OpsService) auditRuntimeLogConfigChange(operatorID int64, oldCfg *OpsRuntimeLogConfig, newCfg *OpsRuntimeLogConfig, action string)`

- 定义位置: [backend/internal/service/ops_log_runtime.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_log_runtime.go:244)
- 作用: `OpsService` 的内部方法 `auditRuntimeLogConfigChange`，用于处理该服务职责范围内的子流程。

参数:
- `operatorID` (`int64`): `operatorID` 对应的业务 ID。
- `oldCfg` (`*OpsRuntimeLogConfig`): 参数 `oldCfg`，类型 `*OpsRuntimeLogConfig`，具体语义需要结合调用上下文。
- `newCfg` (`*OpsRuntimeLogConfig`): 参数 `newCfg`，类型 `*OpsRuntimeLogConfig`，具体语义需要结合调用上下文。
- `action` (`string`): 参数 `action`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *OpsService) auditRuntimeLogConfigFailure(operatorID int64, oldCfg *OpsRuntimeLogConfig, newCfg *OpsRuntimeLogConfig, reason string)`

- 定义位置: [backend/internal/service/ops_log_runtime.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_log_runtime.go:256)
- 作用: `OpsService` 的内部方法 `auditRuntimeLogConfigFailure`，用于处理该服务职责范围内的子流程。

参数:
- `operatorID` (`int64`): `operatorID` 对应的业务 ID。
- `oldCfg` (`*OpsRuntimeLogConfig`): 参数 `oldCfg`，类型 `*OpsRuntimeLogConfig`，具体语义需要结合调用上下文。
- `newCfg` (`*OpsRuntimeLogConfig`): 参数 `newCfg`，类型 `*OpsRuntimeLogConfig`，具体语义需要结合调用上下文。
- `reason` (`string`): 参数 `reason`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *OpsService) GetOpenAITokenStats(ctx context.Context, filter *OpsOpenAITokenStatsFilter) (*OpsOpenAITokenStatsResponse, error)`

- 定义位置: [backend/internal/service/ops_openai_token_stats.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_openai_token_stats.go:9)
- 作用: 获取 `OpenAITokenStats` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `filter` (`*OpsOpenAITokenStatsFilter`): 筛选条件。
返回值:
- `*OpsOpenAITokenStatsResponse`
- `error`

### `func (s *OpsService) IsRealtimeMonitoringEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/ops_realtime.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_realtime.go:13)
- 作用: IsRealtimeMonitoringEnabled returns true when realtime ops features are enabled. This is a soft switch controlled by the DB setting `ops_realtime_monitoring_enabled`, and it is also gated by the hard switch/soft switch of overall ops monitoring.
- 源码注释: IsRealtimeMonitoringEnabled returns true when realtime ops features are enabled. This is a soft switch controlled by the DB setting `ops_realtime_monitoring_enabled`, and it is also gated by the hard switch/soft switch of overall ops monitoring.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *OpsService) GetRealtimeTrafficSummary(ctx context.Context, filter *OpsDashboardFilter) (*OpsRealtimeTrafficSummary, error)`

- 定义位置: [backend/internal/service/ops_realtime_traffic.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_realtime_traffic.go:12)
- 作用: GetRealtimeTrafficSummary returns QPS/TPS current/peak/avg for the provided window. This is used by the Ops dashboard "Realtime Traffic" card and is intentionally lightweight.
- 源码注释: GetRealtimeTrafficSummary returns QPS/TPS current/peak/avg for the provided window. This is used by the Ops dashboard "Realtime Traffic" card and is intentionally lightweight.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `filter` (`*OpsDashboardFilter`): 筛选条件。
返回值:
- `*OpsRealtimeTrafficSummary`
- `error`

### `func (s *OpsService) ListRequestDetails(ctx context.Context, filter *OpsRequestDetailFilter) (*OpsRequestDetailList, error)`

- 定义位置: [backend/internal/service/ops_request_details.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_request_details.go:114)
- 作用: 列出 `RequestDetails` 相关结果集合。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `filter` (`*OpsRequestDetailFilter`): 筛选条件。
返回值:
- `*OpsRequestDetailList`
- `error`

### `func (s *OpsService) RetryError(ctx context.Context, requestedByUserID int64, errorID int64, mode string, pinnedAccountID *int64) (*OpsRetryResult, error)`

- 定义位置: [backend/internal/service/ops_retry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_retry.go:116)
- 作用: `OpsService` 的内部方法 `RetryError`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `requestedByUserID` (`int64`): `requestedByUserID` 对应的业务 ID。
- `errorID` (`int64`): `errorID` 对应的业务 ID。
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
- `pinnedAccountID` (`*int64`): `pinnedAccountID` 对应的业务 ID。
返回值:
- `*OpsRetryResult`
- `error`

### `func (s *OpsService) RetryUpstreamEvent(ctx context.Context, requestedByUserID int64, errorID int64, idx int) (*OpsRetryResult, error)`

- 定义位置: [backend/internal/service/ops_retry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_retry.go:158)
- 作用: RetryUpstreamEvent retries a specific upstream attempt captured inside ops_error_logs.upstream_errors. idx is 0-based. It always pins the original event account_id.
- 源码注释: RetryUpstreamEvent retries a specific upstream attempt captured inside ops_error_logs.upstream_errors. idx is 0-based. It always pins the original event account_id.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `requestedByUserID` (`int64`): `requestedByUserID` 对应的业务 ID。
- `errorID` (`int64`): `errorID` 对应的业务 ID。
- `idx` (`int`): 参数 `idx`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*OpsRetryResult`
- `error`

### `func (s *OpsService) retryWithErrorLog(ctx context.Context, requestedByUserID int64, errorID int64, mode string, execMode string, pinnedAccountID *int64, errorLog *OpsErrorLogDetail) (*OpsRetryResult, error)`

- 定义位置: [backend/internal/service/ops_retry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_retry.go:205)
- 作用: `OpsService` 的内部方法 `retryWithErrorLog`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `requestedByUserID` (`int64`): `requestedByUserID` 对应的业务 ID。
- `errorID` (`int64`): `errorID` 对应的业务 ID。
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
- `execMode` (`string`): 参数 `execMode`，类型 `string`，具体语义需要结合调用上下文。
- `pinnedAccountID` (`*int64`): `pinnedAccountID` 对应的业务 ID。
- `errorLog` (`*OpsErrorLogDetail`): 参数 `errorLog`，类型 `*OpsErrorLogDetail`，具体语义需要结合调用上下文。
返回值:
- `*OpsRetryResult`
- `error`

### `func (s *OpsService) executeRetry(ctx context.Context, errorLog *OpsErrorLogDetail, mode string, pinnedAccountID *int64) *opsRetryExecution`

- 定义位置: [backend/internal/service/ops_retry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_retry.go:351)
- 作用: `OpsService` 的内部方法 `executeRetry`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `errorLog` (`*OpsErrorLogDetail`): 参数 `errorLog`，类型 `*OpsErrorLogDetail`，具体语义需要结合调用上下文。
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
- `pinnedAccountID` (`*int64`): `pinnedAccountID` 对应的业务 ID。
返回值:
- `*opsRetryExecution`

### `func (s *OpsService) executePinnedRetry(ctx context.Context, reqType opsRetryRequestType, errorLog *OpsErrorLogDetail, body []byte, pinnedAccountID int64) *opsRetryExecution`

- 定义位置: [backend/internal/service/ops_retry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_retry.go:400)
- 作用: `OpsService` 的内部方法 `executePinnedRetry`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `reqType` (`opsRetryRequestType`): 参数 `reqType`，类型 `opsRetryRequestType`，具体语义需要结合调用上下文。
- `errorLog` (`*OpsErrorLogDetail`): 参数 `errorLog`，类型 `*OpsErrorLogDetail`，具体语义需要结合调用上下文。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `pinnedAccountID` (`int64`): `pinnedAccountID` 对应的业务 ID。
返回值:
- `*opsRetryExecution`

### `func (s *OpsService) executeClientRetry(ctx context.Context, reqType opsRetryRequestType, errorLog *OpsErrorLogDetail, body []byte) *opsRetryExecution`

- 定义位置: [backend/internal/service/ops_retry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_retry.go:445)
- 作用: `OpsService` 的内部方法 `executeClientRetry`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `reqType` (`opsRetryRequestType`): 参数 `reqType`，类型 `opsRetryRequestType`，具体语义需要结合调用上下文。
- `errorLog` (`*OpsErrorLogDetail`): 参数 `errorLog`，类型 `*OpsErrorLogDetail`，具体语义需要结合调用上下文。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `*opsRetryExecution`

### `func (s *OpsService) selectAccountForRetry(ctx context.Context, reqType opsRetryRequestType, groupID *int64, model string, excludedIDs map[int64]struct{}) (*AccountSelectionResult, error)`

- 定义位置: [backend/internal/service/ops_retry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_retry.go:511)
- 作用: `OpsService` 的内部方法 `selectAccountForRetry`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `reqType` (`opsRetryRequestType`): 参数 `reqType`，类型 `opsRetryRequestType`，具体语义需要结合调用上下文。
- `groupID` (`*int64`): 目标分组 ID。
- `model` (`string`): 模型名称。
- `excludedIDs` (`map[int64]struct{}`): 需要排除的 ID 集合，通常用于调度避让。
返回值:
- `*AccountSelectionResult`
- `error`

### `func (s *OpsService) executeWithAccount(ctx context.Context, reqType opsRetryRequestType, errorLog *OpsErrorLogDetail, body []byte, account *Account) *opsRetryExecution`

- 定义位置: [backend/internal/service/ops_retry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_retry.go:555)
- 作用: `OpsService` 的内部方法 `executeWithAccount`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `reqType` (`opsRetryRequestType`): 参数 `reqType`，类型 `opsRetryRequestType`，具体语义需要结合调用上下文。
- `errorLog` (`*OpsErrorLogDetail`): 参数 `errorLog`，类型 `*OpsErrorLogDetail`，具体语义需要结合调用上下文。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `account` (`*Account`): 账号对象。
返回值:
- `*opsRetryExecution`

### `func (s *OpsService) isFailoverError(message string) bool`

- 定义位置: [backend/internal/service/ops_retry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_retry.go:720)
- 作用: `OpsService` 的内部方法 `isFailoverError`，用于处理该服务职责范围内的子流程。

参数:
- `message` (`string`): 错误信息、提示语或日志文本。
返回值:
- `bool`

### `func (s *OpsService) SetCleanupReloader(r CleanupReloader)`

- 定义位置: [backend/internal/service/ops_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_service.go:70)
- 作用: SetCleanupReloader 由 wire 注入 cleanup hook（构造期循环依赖的解耦点）。
- 源码注释: SetCleanupReloader 由 wire 注入 cleanup hook（构造期循环依赖的解耦点）。

参数:
- `r` (`CleanupReloader`): 参数 `r`，类型 `CleanupReloader`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *OpsService) RequireMonitoringEnabled(ctx context.Context) error`

- 定义位置: [backend/internal/service/ops_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_service.go:109)
- 作用: `OpsService` 的内部方法 `RequireMonitoringEnabled`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `error`

### `func (s *OpsService) IsMonitoringEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/ops_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_service.go:116)
- 作用: 判断 `MonitoringEnabled` 条件是否成立。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *OpsService) RecordError(ctx context.Context, entry *OpsInsertErrorLogInput, rawRequestBody []byte) error`

- 定义位置: [backend/internal/service/ops_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_service.go:141)
- 作用: 记录 `Error` 相关事件、指标或使用量。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `entry` (`*OpsInsertErrorLogInput`): 参数 `entry`，类型 `*OpsInsertErrorLogInput`，具体语义需要结合调用上下文。
- `rawRequestBody` (`[]byte`): 字节数据 `rawRequestBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `error`

### `func (s *OpsService) RecordErrorBatch(ctx context.Context, entries []*OpsInsertErrorLogInput) error`

- 定义位置: [backend/internal/service/ops_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_service.go:159)
- 作用: 记录 `ErrorBatch` 相关事件、指标或使用量。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `entries` (`[]*OpsInsertErrorLogInput`): 参数 `entries`，类型 `[]*OpsInsertErrorLogInput`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *OpsService) prepareErrorLogInput(ctx context.Context, entry *OpsInsertErrorLogInput, rawRequestBody []byte) (*OpsInsertErrorLogInput, bool, error)`

- 定义位置: [backend/internal/service/ops_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_service.go:201)
- 作用: `OpsService` 的内部方法 `prepareErrorLogInput`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `entry` (`*OpsInsertErrorLogInput`): 参数 `entry`，类型 `*OpsInsertErrorLogInput`，具体语义需要结合调用上下文。
- `rawRequestBody` (`[]byte`): 字节数据 `rawRequestBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `*OpsInsertErrorLogInput`
- `bool`
- `error`

### `func (s *OpsService) GetErrorLogs(ctx context.Context, filter *OpsErrorLogFilter) (*OpsErrorLogList, error)`

- 定义位置: [backend/internal/service/ops_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_service.go:351)
- 作用: 获取 `ErrorLogs` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `filter` (`*OpsErrorLogFilter`): 筛选条件。
返回值:
- `*OpsErrorLogList`
- `error`

### `func (s *OpsService) GetErrorLogByID(ctx context.Context, id int64) (*OpsErrorLogDetail, error)`

- 定义位置: [backend/internal/service/ops_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_service.go:367)
- 作用: 获取 `ErrorLogByID` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*OpsErrorLogDetail`
- `error`

### `func (s *OpsService) ListRetryAttemptsByErrorID(ctx context.Context, errorID int64, limit int) ([]*OpsRetryAttempt, error)`

- 定义位置: [backend/internal/service/ops_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_service.go:384)
- 作用: 列出 `RetryAttemptsByErrorID` 相关结果集合。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `errorID` (`int64`): `errorID` 对应的业务 ID。
- `limit` (`int`): 参数 `limit`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `[]*OpsRetryAttempt`
- `error`

### `func (s *OpsService) UpdateErrorResolution(ctx context.Context, errorID int64, resolved bool, resolvedByUserID *int64, resolvedRetryID *int64) error`

- 定义位置: [backend/internal/service/ops_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_service.go:404)
- 作用: 更新 `ErrorResolution` 相关状态或数据。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `errorID` (`int64`): `errorID` 对应的业务 ID。
- `resolved` (`bool`): 参数 `resolved`，类型 `bool`，具体语义需要结合调用上下文。
- `resolvedByUserID` (`*int64`): `resolvedByUserID` 对应的业务 ID。
- `resolvedRetryID` (`*int64`): `resolvedRetryID` 对应的业务 ID。
返回值:
- `error`

### `func (s *OpsService) GetEmailNotificationConfig(ctx context.Context) (*OpsEmailNotificationConfig, error)`

- 定义位置: [backend/internal/service/ops_settings.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_settings.go:21)
- 作用: 获取 `EmailNotificationConfig` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*OpsEmailNotificationConfig`
- `error`

### `func (s *OpsService) UpdateEmailNotificationConfig(ctx context.Context, req *OpsEmailNotificationConfigUpdateRequest) (*OpsEmailNotificationConfig, error)`

- 定义位置: [backend/internal/service/ops_settings.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_settings.go:51)
- 作用: 更新 `EmailNotificationConfig` 相关状态或数据。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`*OpsEmailNotificationConfigUpdateRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*OpsEmailNotificationConfig`
- `error`

### `func (s *OpsService) GetOpsAlertRuntimeSettings(ctx context.Context) (*OpsAlertRuntimeSettings, error)`

- 定义位置: [backend/internal/service/ops_settings.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_settings.go:279)
- 作用: 获取 `OpsAlertRuntimeSettings` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*OpsAlertRuntimeSettings`
- `error`

### `func (s *OpsService) UpdateOpsAlertRuntimeSettings(ctx context.Context, cfg *OpsAlertRuntimeSettings) (*OpsAlertRuntimeSettings, error)`

- 定义位置: [backend/internal/service/ops_settings.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_settings.go:313)
- 作用: 更新 `OpsAlertRuntimeSettings` 相关状态或数据。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cfg` (`*OpsAlertRuntimeSettings`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*OpsAlertRuntimeSettings`
- `error`

### `func (s *OpsService) GetOpsAdvancedSettings(ctx context.Context) (*OpsAdvancedSettings, error)`

- 定义位置: [backend/internal/service/ops_settings.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_settings.go:428)
- 作用: 获取 `OpsAdvancedSettings` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*OpsAdvancedSettings`
- `error`

### `func (s *OpsService) UpdateOpsAdvancedSettings(ctx context.Context, cfg *OpsAdvancedSettings) (*OpsAdvancedSettings, error)`

- 定义位置: [backend/internal/service/ops_settings.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_settings.go:457)
- 作用: 更新 `OpsAdvancedSettings` 相关状态或数据。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cfg` (`*OpsAdvancedSettings`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*OpsAdvancedSettings`
- `error`

### `func (s *OpsService) GetMetricThresholds(ctx context.Context) (*OpsMetricThresholds, error)`

- 定义位置: [backend/internal/service/ops_settings.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_settings.go:513)
- 作用: 获取 `MetricThresholds` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*OpsMetricThresholds`
- `error`

### `func (s *OpsService) UpdateMetricThresholds(ctx context.Context, cfg *OpsMetricThresholds) (*OpsMetricThresholds, error)`

- 定义位置: [backend/internal/service/ops_settings.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_settings.go:541)
- 作用: 更新 `MetricThresholds` 相关状态或数据。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cfg` (`*OpsMetricThresholds`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*OpsMetricThresholds`
- `error`

### `func (s *OpsService) ListSystemLogs(ctx context.Context, filter *OpsSystemLogFilter) (*OpsSystemLogList, error)`

- 定义位置: [backend/internal/service/ops_system_log_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_system_log_service.go:15)
- 作用: 列出 `SystemLogs` 相关结果集合。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `filter` (`*OpsSystemLogFilter`): 筛选条件。
返回值:
- `*OpsSystemLogList`
- `error`

### `func (s *OpsService) CleanupSystemLogs(ctx context.Context, filter *OpsSystemLogCleanupFilter, operatorID int64) (int64, error)`

- 定义位置: [backend/internal/service/ops_system_log_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_system_log_service.go:47)
- 作用: `OpsService` 的内部方法 `CleanupSystemLogs`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `filter` (`*OpsSystemLogCleanupFilter`): 筛选条件。
- `operatorID` (`int64`): `operatorID` 对应的业务 ID。
返回值:
- `int64`
- `error`

### `func (s *OpsService) GetSystemLogSinkHealth() OpsSystemLogSinkHealth`

- 定义位置: [backend/internal/service/ops_system_log_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_system_log_service.go:119)
- 作用: 获取 `SystemLogSinkHealth` 相关数据或状态。

参数:
- 无参数。
返回值:
- `OpsSystemLogSinkHealth`

### `func (s *OpsService) GetThroughputTrend(ctx context.Context, filter *OpsDashboardFilter, bucketSeconds int) (*OpsThroughputTrendResponse, error)`

- 定义位置: [backend/internal/service/ops_trends.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_trends.go:9)
- 作用: 获取 `ThroughputTrend` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `filter` (`*OpsDashboardFilter`): 筛选条件。
- `bucketSeconds` (`int`): 参数 `bucketSeconds`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*OpsThroughputTrendResponse`
- `error`

### `func (s *OpsService) GetWindowStats(ctx context.Context, startTime, endTime time.Time) (*OpsWindowStats, error)`

- 定义位置: [backend/internal/service/ops_window_stats.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_window_stats.go:12)
- 作用: GetWindowStats returns lightweight request/token counts for the provided window. It is intended for realtime sampling (e.g. WebSocket QPS push) without computing percentiles/peaks.
- 源码注释: GetWindowStats returns lightweight request/token counts for the provided window. It is intended for realtime sampling (e.g. WebSocket QPS push) without computing percentiles/peaks.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `endTime` (`time.Time`): 统计、查询或过滤的结束时间。
返回值:
- `*OpsWindowStats`
- `error`

