# OpsScheduledReportService

- 定义位置: [backend/internal/service/ops_scheduled_report_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_scheduled_report_service.go:38)
- 作用: 处理 `Ops Scheduled Report` 相关业务逻辑的服务。
- 方法数量: 13

## 相关构造/Provider 函数

### `func NewOpsScheduledReportService(opsService *OpsService, userService *UserService, emailService *EmailService, redisClient *redis.Client, cfg *config.Config) *OpsScheduledReportService`

- 定义位置: [backend/internal/service/ops_scheduled_report_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_scheduled_report_service.go:58)
- 作用: 构造 `OpsScheduledReportService` 实例。

参数:
- `opsService` (`*OpsService`): 参数 `opsService`，类型 `*OpsService`，具体语义需要结合调用上下文。
- `userService` (`*UserService`): 参数 `userService`，类型 `*UserService`，具体语义需要结合调用上下文。
- `emailService` (`*EmailService`): 参数 `emailService`，类型 `*EmailService`，具体语义需要结合调用上下文。
- `redisClient` (`*redis.Client`): 参数 `redisClient`，类型 `*redis.Client`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*OpsScheduledReportService`

### `func ProvideOpsScheduledReportService(opsService *OpsService, userService *UserService, emailService *EmailService, redisClient *redis.Client, cfg *config.Config) *OpsScheduledReportService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:362)
- 作用: ProvideOpsScheduledReportService creates and starts OpsScheduledReportService.

参数:
- `opsService` (`*OpsService`): 参数 `opsService`，类型 `*OpsService`，具体语义需要结合调用上下文。
- `userService` (`*UserService`): 参数 `userService`，类型 `*UserService`，具体语义需要结合调用上下文。
- `emailService` (`*EmailService`): 参数 `emailService`，类型 `*EmailService`，具体语义需要结合调用上下文。
- `redisClient` (`*redis.Client`): 参数 `redisClient`，类型 `*redis.Client`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*OpsScheduledReportService`

## 方法清单

### `func (s *OpsScheduledReportService) Start()`

- 定义位置: [backend/internal/service/ops_scheduled_report_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_scheduled_report_service.go:92)
- 作用: 启动该服务的后台循环、调度器或初始化流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpsScheduledReportService) StartWithContext(ctx context.Context)`

- 定义位置: [backend/internal/service/ops_scheduled_report_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_scheduled_report_service.go:96)
- 作用: `OpsScheduledReportService` 的内部方法 `StartWithContext`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- 无返回值。

### `func (s *OpsScheduledReportService) Stop()`

- 定义位置: [backend/internal/service/ops_scheduled_report_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_scheduled_report_service.go:117)
- 作用: 停止该服务的后台循环、调度器或运行状态。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpsScheduledReportService) run()`

- 定义位置: [backend/internal/service/ops_scheduled_report_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_scheduled_report_service.go:129)
- 作用: `OpsScheduledReportService` 的内部方法 `run`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpsScheduledReportService) runOnce()`

- 定义位置: [backend/internal/service/ops_scheduled_report_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_scheduled_report_service.go:146)
- 作用: `OpsScheduledReportService` 的内部方法 `runOnce`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpsScheduledReportService) listScheduledReports(ctx context.Context, now time.Time) []*opsScheduledReport`

- 定义位置: [backend/internal/service/ops_scheduled_report_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_scheduled_report_service.go:222)
- 作用: `OpsScheduledReportService` 的内部方法 `listScheduledReports`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `now` (`time.Time`): 当前时间。
返回值:
- `[]*opsScheduledReport`

### `func (s *OpsScheduledReportService) runReport(ctx context.Context, report *opsScheduledReport, now time.Time) (int, error)`

- 定义位置: [backend/internal/service/ops_scheduled_report_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_scheduled_report_service.go:308)
- 作用: `OpsScheduledReportService` 的内部方法 `runReport`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `report` (`*opsScheduledReport`): 参数 `report`，类型 `*opsScheduledReport`，具体语义需要结合调用上下文。
- `now` (`time.Time`): 当前时间。
返回值:
- `int`
- `error`

### `func (s *OpsScheduledReportService) generateReportHTML(ctx context.Context, report *opsScheduledReport, now time.Time) (string, error)`

- 定义位置: [backend/internal/service/ops_scheduled_report_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_scheduled_report_service.go:356)
- 作用: `OpsScheduledReportService` 的内部方法 `generateReportHTML`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `report` (`*opsScheduledReport`): 参数 `report`，类型 `*opsScheduledReport`，具体语义需要结合调用上下文。
- `now` (`time.Time`): 当前时间。
返回值:
- `string`
- `error`

### `func (s *OpsScheduledReportService) tryAcquireLeaderLock(ctx context.Context) (func(), bool)`

- 定义位置: [backend/internal/service/ops_scheduled_report_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_scheduled_report_service.go:583)
- 作用: `OpsScheduledReportService` 的内部方法 `tryAcquireLeaderLock`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `func()`
- `bool`

### `func (s *OpsScheduledReportService) getLastRunAt(ctx context.Context, reportType string) time.Time`

- 定义位置: [backend/internal/service/ops_scheduled_report_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_scheduled_report_service.go:620)
- 作用: `OpsScheduledReportService` 的内部方法 `getLastRunAt`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `reportType` (`string`): 参数 `reportType`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `time.Time`

### `func (s *OpsScheduledReportService) setLastRunAt(ctx context.Context, reportType string, t time.Time)`

- 定义位置: [backend/internal/service/ops_scheduled_report_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_scheduled_report_service.go:648)
- 作用: `OpsScheduledReportService` 的内部方法 `setLastRunAt`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `reportType` (`string`): 参数 `reportType`，类型 `string`，具体语义需要结合调用上下文。
- `t` (`time.Time`): 时间参数 `t`。
返回值:
- 无返回值。

### `func (s *OpsScheduledReportService) recordHeartbeatSuccess(runAt time.Time, duration time.Duration, result string)`

- 定义位置: [backend/internal/service/ops_scheduled_report_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_scheduled_report_service.go:663)
- 作用: `OpsScheduledReportService` 的内部方法 `recordHeartbeatSuccess`，用于处理该服务职责范围内的子流程。

参数:
- `runAt` (`time.Time`): 时间参数 `runAt`。
- `duration` (`time.Duration`): 参数 `duration`，类型 `time.Duration`，具体语义需要结合调用上下文。
- `result` (`string`): 参数 `result`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *OpsScheduledReportService) recordHeartbeatError(runAt time.Time, duration time.Duration, err error)`

- 定义位置: [backend/internal/service/ops_scheduled_report_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_scheduled_report_service.go:685)
- 作用: `OpsScheduledReportService` 的内部方法 `recordHeartbeatError`，用于处理该服务职责范围内的子流程。

参数:
- `runAt` (`time.Time`): 时间参数 `runAt`。
- `duration` (`time.Duration`): 参数 `duration`，类型 `time.Duration`，具体语义需要结合调用上下文。
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

