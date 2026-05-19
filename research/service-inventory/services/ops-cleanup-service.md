# OpsCleanupService

- 定义位置: [backend/internal/service/ops_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_cleanup_service.go:44)
- 作用: OpsCleanupService periodically deletes old ops data to prevent unbounded DB growth. - Scheduling: 5-field cron spec (minute hour dom month dow). - Multi-instance: best-effort Redis leader lock so only one node runs cleanup. - Safety: deletes in batches to avoid long transactions. 附带：在 runCleanupOnce 末尾调用 ChannelMonitorService.RunDailyMaintenance， 统一共享 cron schedule + leader lock + heartbeat，避免再引一套调度。
- 源码注释: OpsCleanupService periodically deletes old ops data to prevent unbounded DB growth. - Scheduling: 5-field cron spec (minute hour dom month dow). - Multi-instance: best-effort Redis leader lock so only one node runs cleanup. - Safety: deletes in batches to avoid long transactions. 附带：在 runCleanupOnce 末尾调用 ChannelMonitorService.RunDailyMaintenance， 统一共享 cron schedule + leader lock + heartbeat，避免再引一套调度。
- 方法数量: 13

## 相关构造/Provider 函数

### `func NewOpsCleanupService(opsRepo OpsRepository, db *sql.DB, redisClient *redis.Client, cfg *config.Config, channelMonitorSvc *ChannelMonitorService, settingRepo SettingRepository) *OpsCleanupService`

- 定义位置: [backend/internal/service/ops_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_cleanup_service.go:66)
- 作用: 构造 `OpsCleanupService` 实例。

参数:
- `opsRepo` (`OpsRepository`): 参数 `opsRepo`，类型 `OpsRepository`，具体语义需要结合调用上下文。
- `db` (`*sql.DB`): 参数 `db`，类型 `*sql.DB`，具体语义需要结合调用上下文。
- `redisClient` (`*redis.Client`): 参数 `redisClient`，类型 `*redis.Client`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `channelMonitorSvc` (`*ChannelMonitorService`): 参数 `channelMonitorSvc`，类型 `*ChannelMonitorService`，具体语义需要结合调用上下文。
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
返回值:
- `*OpsCleanupService`

### `func ProvideOpsCleanupService(opsRepo OpsRepository, db *sql.DB, redisClient *redis.Client, cfg *config.Config, channelMonitorSvc *ChannelMonitorService, settingRepo SettingRepository, opsService *OpsService) *OpsCleanupService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:277)
- 作用: ProvideOpsCleanupService creates and starts OpsCleanupService (cron scheduled). channelMonitorSvc 让维护任务（聚合 + 历史/聚合软删）跟随 ops 清理 cron 一起跑， 共享 leader lock + heartbeat。 settingRepo 让 cleanup service 自己读 ops_advanced_settings.data_retention 覆盖 cfg； opsService 用来反向注入 cleanup hook，以便 UI 改清理设置时能 Reload cron。

参数:
- `opsRepo` (`OpsRepository`): 参数 `opsRepo`，类型 `OpsRepository`，具体语义需要结合调用上下文。
- `db` (`*sql.DB`): 参数 `db`，类型 `*sql.DB`，具体语义需要结合调用上下文。
- `redisClient` (`*redis.Client`): 参数 `redisClient`，类型 `*redis.Client`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `channelMonitorSvc` (`*ChannelMonitorService`): 参数 `channelMonitorSvc`，类型 `*ChannelMonitorService`，具体语义需要结合调用上下文。
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `opsService` (`*OpsService`): 参数 `opsService`，类型 `*OpsService`，具体语义需要结合调用上下文。
返回值:
- `*OpsCleanupService`

## 方法清单

### `func (s *OpsCleanupService) Start()`

- 定义位置: [backend/internal/service/ops_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_cleanup_service.go:87)
- 作用: Start 首次启动 cron 调度。Enabled / Schedule 由 effective 配置决定（settings 优先 cfg）。 重复调用幂等。
- 源码注释: Start 首次启动 cron 调度。Enabled / Schedule 由 effective 配置决定（settings 优先 cfg）。 重复调用幂等。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpsCleanupService) Stop()`

- 定义位置: [backend/internal/service/ops_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_cleanup_service.go:111)
- 作用: Stop 关闭 cron。幂等。
- 源码注释: Stop 关闭 cron。幂等。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpsCleanupService) stopCronLocked()`

- 定义位置: [backend/internal/service/ops_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_cleanup_service.go:125)
- 作用: stopCronLocked 停掉当前 cron 实例（带 3s 超时）。调用方持锁。
- 源码注释: stopCronLocked 停掉当前 cron 实例（带 3s 超时）。调用方持锁。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpsCleanupService) applyScheduleLocked(ctx context.Context) error`

- 定义位置: [backend/internal/service/ops_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_cleanup_service.go:140)
- 作用: applyScheduleLocked 重新计算 effective 配置并按其 schedule 重建 cron。调用方持锁。 若 effective.Enabled=false（用户在 UI 关闭清理），停旧 cron 后直接返回，不创建新 cron。
- 源码注释: applyScheduleLocked 重新计算 effective 配置并按其 schedule 重建 cron。调用方持锁。 若 effective.Enabled=false（用户在 UI 关闭清理），停旧 cron 后直接返回，不创建新 cron。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `error`

### `func (s *OpsCleanupService) Reload(ctx context.Context) error`

- 定义位置: [backend/internal/service/ops_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_cleanup_service.go:181)
- 作用: Reload 重新读取 ops_advanced_settings.data_retention 并按新配置重建 cron。 适用于 admin 在 UI 修改清理设置后立即生效（schedule / enabled 改动需要 Reload； retention 改动 runScheduled 顶部也会刷新，下一次触发即生效）。 若 service 还未 Start 或已 Stop，Reload 不做任何事。
- 源码注释: Reload 重新读取 ops_advanced_settings.data_retention 并按新配置重建 cron。 适用于 admin 在 UI 修改清理设置后立即生效（schedule / enabled 改动需要 Reload； retention 改动 runScheduled 顶部也会刷新，下一次触发即生效）。 若 service 还未 Start 或已 Stop，Reload 不做任何事。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `error`

### `func (s *OpsCleanupService) computeEffectiveLocked(ctx context.Context)`

- 定义位置: [backend/internal/service/ops_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_cleanup_service.go:201)
- 作用: computeEffectiveLocked 计算"生效配置"并写入 s.effective。调用方持锁。 优先级：UI 写入的 settings.ops_advanced_settings.data_retention（权威）覆盖 cfg.Ops.Cleanup 的副本。 - Enabled：settings 直接覆盖 - Schedule：settings 非空时覆盖，否则保留 cfg - *RetentionDays：settings >=0 时覆盖（包括 0=TRUNCATE），<0 沿用 cfg 若 settings 表无该 key（ErrSettingNotFound）或解析失败，整体 fallback 到 cfg.Ops.Cleanup。
- 源码注释: computeEffectiveLocked 计算"生效配置"并写入 s.effective。调用方持锁。 优先级：UI 写入的 settings.ops_advanced_settings.data_retention（权威）覆盖 cfg.Ops.Cleanup 的副本。 - Enabled：settings 直接覆盖 - Schedule：settings 非空时覆盖，否则保留 cfg - *RetentionDays：settings >=0 时覆盖（包括 0=TRUNCATE），<0 沿用 cfg 若 settings 表无该 key（ErrSettingNotFound）或解析失败，整体 fallback 到 cfg.Ops.Cleanup。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- 无返回值。

### `func (s *OpsCleanupService) snapshotEffective() config.OpsCleanupConfig`

- 定义位置: [backend/internal/service/ops_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_cleanup_service.go:245)
- 作用: snapshotEffective 取一份 effective 副本（runCleanupOnce 等读路径使用）。
- 源码注释: snapshotEffective 取一份 effective 副本（runCleanupOnce 等读路径使用）。

参数:
- 无参数。
返回值:
- `config.OpsCleanupConfig`

### `func (s *OpsCleanupService) refreshEffectiveBeforeRun(ctx context.Context)`

- 定义位置: [backend/internal/service/ops_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_cleanup_service.go:253)
- 作用: refreshEffectiveBeforeRun 在 cron 触发时刷新 effective，让 retention 改动当次即生效。 schedule 改动不影响当次（cron 调度由库管理，需要 Reload 才换 schedule）。
- 源码注释: refreshEffectiveBeforeRun 在 cron 触发时刷新 effective，让 retention 改动当次即生效。 schedule 改动不影响当次（cron 调度由库管理，需要 Reload 才换 schedule）。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- 无返回值。

### `func (s *OpsCleanupService) runScheduled()`

- 定义位置: [backend/internal/service/ops_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_cleanup_service.go:259)
- 作用: `OpsCleanupService` 的内部方法 `runScheduled`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpsCleanupService) runCleanupOnce(ctx context.Context) (opsCleanupDeletedCounts, error)`

- 定义位置: [backend/internal/service/ops_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_cleanup_service.go:291)
- 作用: `OpsCleanupService` 的内部方法 `runCleanupOnce`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `opsCleanupDeletedCounts`
- `error`

### `func (s *OpsCleanupService) tryAcquireLeaderLock(ctx context.Context) (func(), bool)`

- 定义位置: [backend/internal/service/ops_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_cleanup_service.go:335)
- 作用: `OpsCleanupService` 的内部方法 `tryAcquireLeaderLock`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `func()`
- `bool`

### `func (s *OpsCleanupService) recordHeartbeatSuccess(runAt time.Time, duration time.Duration, counts opsCleanupDeletedCounts)`

- 定义位置: [backend/internal/service/ops_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_cleanup_service.go:376)
- 作用: `OpsCleanupService` 的内部方法 `recordHeartbeatSuccess`，用于处理该服务职责范围内的子流程。

参数:
- `runAt` (`time.Time`): 时间参数 `runAt`。
- `duration` (`time.Duration`): 参数 `duration`，类型 `time.Duration`，具体语义需要结合调用上下文。
- `counts` (`opsCleanupDeletedCounts`): 参数 `counts`，类型 `opsCleanupDeletedCounts`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *OpsCleanupService) recordHeartbeatError(runAt time.Time, duration time.Duration, err error)`

- 定义位置: [backend/internal/service/ops_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_cleanup_service.go:394)
- 作用: `OpsCleanupService` 的内部方法 `recordHeartbeatError`，用于处理该服务职责范围内的子流程。

参数:
- `runAt` (`time.Time`): 时间参数 `runAt`。
- `duration` (`time.Duration`): 参数 `duration`，类型 `time.Duration`，具体语义需要结合调用上下文。
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

