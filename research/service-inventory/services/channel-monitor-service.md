# ChannelMonitorService

- 定义位置: [backend/internal/service/channel_monitor_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_service.go:61)
- 作用: ChannelMonitorService 渠道监控管理服务。
- 源码注释: ChannelMonitorService 渠道监控管理服务。
- 方法数量: 24

## 相关构造/Provider 函数

### `func NewChannelMonitorService(repo ChannelMonitorRepository, encryptor SecretEncryptor) *ChannelMonitorService`

- 定义位置: [backend/internal/service/channel_monitor_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_service.go:70)
- 作用: NewChannelMonitorService 创建渠道监控服务实例。

参数:
- `repo` (`ChannelMonitorRepository`): 参数 `repo`，类型 `ChannelMonitorRepository`，具体语义需要结合调用上下文。
- `encryptor` (`SecretEncryptor`): 参数 `encryptor`，类型 `SecretEncryptor`，具体语义需要结合调用上下文。
返回值:
- `*ChannelMonitorService`

### `func ProvideChannelMonitorService(repo ChannelMonitorRepository, encryptor SecretEncryptor) *ChannelMonitorService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:545)
- 作用: ProvideChannelMonitorService 创建渠道监控服务（CRUD + RunCheck + 用户视图聚合）。 加密器复用 wire 中已注入的 SecretEncryptor（AES-256-GCM）。

参数:
- `repo` (`ChannelMonitorRepository`): 参数 `repo`，类型 `ChannelMonitorRepository`，具体语义需要结合调用上下文。
- `encryptor` (`SecretEncryptor`): 参数 `encryptor`，类型 `SecretEncryptor`，具体语义需要结合调用上下文。
返回值:
- `*ChannelMonitorService`

## 方法清单

### `func (s *ChannelMonitorService) BatchMonitorStatusSummary(ctx context.Context, ids []int64, primaryByID map[int64]string, extrasByID map[int64][]string) map[int64]MonitorStatusSummary`

- 定义位置: [backend/internal/service/channel_monitor_aggregator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_aggregator.go:19)
- 作用: BatchMonitorStatusSummary 批量聚合多个监控的 latest + 7d 可用率（admin/user list 用，消除 N+1）。 失败时返回空 map，错误仅日志，不影响列表渲染。 参数： - ids: 要聚合的 monitor ID 列表 - primaryByID: monitor ID -> primary model（用于读 7d 可用率与 latest 状态） - extrasByID: monitor ID -> extra models 列表（用于读 latest 状态填充 ExtraModels）
- 源码注释: BatchMonitorStatusSummary 批量聚合多个监控的 latest + 7d 可用率（admin/user list 用，消除 N+1）。 失败时返回空 map，错误仅日志，不影响列表渲染。 参数： - ids: 要聚合的 monitor ID 列表 - primaryByID: monitor ID -> primary model（用于读 7d 可用率与 latest 状态） - extrasByID: monitor ID -> extra models 列表（用于读 latest 状态填充 ExtraModels）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `ids` (`[]int64`): 一组业务 ID，类型为 `[]int64`。
- `primaryByID` (`map[int64]string`): `primaryByID` 对应的业务 ID。
- `extrasByID` (`map[int64][]string`): `extrasByID` 对应的业务 ID。
返回值:
- `map[int64]MonitorStatusSummary`

### `func (s *ChannelMonitorService) ListUserView(ctx context.Context) ([]*UserMonitorView, error)`

- 定义位置: [backend/internal/service/channel_monitor_aggregator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_aggregator.go:58)
- 作用: ListUserView 用户只读视图：列出所有 enabled 监控的概览。 使用批量聚合接口避免 N+1： 1 次查 monitors； 1 次批量 latest（含 ping_latency_ms）； 1 次批量 7d availability； 1 次批量 timeline（主模型最近 N 条）。
- 源码注释: ListUserView 用户只读视图：列出所有 enabled 监控的概览。 使用批量聚合接口避免 N+1： 1 次查 monitors； 1 次批量 latest（含 ping_latency_ms）； 1 次批量 7d availability； 1 次批量 timeline（主模型最近 N 条）。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]*UserMonitorView`
- `error`

### `func (s *ChannelMonitorService) batchLatest(ctx context.Context, ids []int64) map[int64][]*ChannelMonitorLatest`

- 定义位置: [backend/internal/service/channel_monitor_aggregator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_aggregator.go:94)
- 作用: batchLatest 批量取 latest per model，失败仅日志（与现有 BatchMonitorStatusSummary 一致，不阻断列表渲染）。
- 源码注释: batchLatest 批量取 latest per model，失败仅日志（与现有 BatchMonitorStatusSummary 一致，不阻断列表渲染）。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `ids` (`[]int64`): 一组业务 ID，类型为 `[]int64`。
返回值:
- `map[int64][]*ChannelMonitorLatest`

### `func (s *ChannelMonitorService) batchTimeline(ctx context.Context, ids []int64, primaryByID map[int64]string) map[int64][]*ChannelMonitorHistoryEntry`

- 定义位置: [backend/internal/service/channel_monitor_aggregator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_aggregator.go:104)
- 作用: batchTimeline 批量取每个 monitor 主模型最近 monitorTimelineMaxPoints 条历史。
- 源码注释: batchTimeline 批量取每个 monitor 主模型最近 monitorTimelineMaxPoints 条历史。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `ids` (`[]int64`): 一组业务 ID，类型为 `[]int64`。
- `primaryByID` (`map[int64]string`): `primaryByID` 对应的业务 ID。
返回值:
- `map[int64][]*ChannelMonitorHistoryEntry`

### `func (s *ChannelMonitorService) GetUserDetail(ctx context.Context, id int64) (*UserMonitorDetail, error)`

- 定义位置: [backend/internal/service/channel_monitor_aggregator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_aggregator.go:132)
- 作用: GetUserDetail 用户只读视图：单个监控详情（每个模型 7d/15d/30d 可用率与平均延迟）。 不暴露 api_key。
- 源码注释: GetUserDetail 用户只读视图：单个监控详情（每个模型 7d/15d/30d 可用率与平均延迟）。 不暴露 api_key。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*UserMonitorDetail`
- `error`

### `func (s *ChannelMonitorService) collectAvailabilityWindows(ctx context.Context, monitorID int64) (map[int]map[string]*ChannelMonitorAvailability, error)`

- 定义位置: [backend/internal/service/channel_monitor_aggregator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_aggregator.go:161)
- 作用: collectAvailabilityWindows 一次性查询 7/15/30 天三个窗口，按模型组织。
- 源码注释: collectAvailabilityWindows 一次性查询 7/15/30 天三个窗口，按模型组织。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `monitorID` (`int64`): `monitorID` 对应的业务 ID。
返回值:
- `map[int]map[string]*ChannelMonitorAvailability`
- `error`

### `func (s *ChannelMonitorService) List(ctx context.Context, params ChannelMonitorListParams) ([]*ChannelMonitor, int64, error)`

- 定义位置: [backend/internal/service/channel_monitor_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_service.go:78)
- 作用: List 列表查询（支持 provider/enabled/search 过滤 + 分页）。 返回的 ChannelMonitor.APIKey 已解密为明文，handler 层负责脱敏。
- 源码注释: List 列表查询（支持 provider/enabled/search 过滤 + 分页）。 返回的 ChannelMonitor.APIKey 已解密为明文，handler 层负责脱敏。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `params` (`ChannelMonitorListParams`): 分页、列表或查询参数对象。
返回值:
- `[]*ChannelMonitor`
- `int64`
- `error`

### `func (s *ChannelMonitorService) Get(ctx context.Context, id int64) (*ChannelMonitor, error)`

- 定义位置: [backend/internal/service/channel_monitor_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_service.go:96)
- 作用: Get 查询单个监控（解密 API Key）。
- 源码注释: Get 查询单个监控（解密 API Key）。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*ChannelMonitor`
- `error`

### `func (s *ChannelMonitorService) Create(ctx context.Context, p ChannelMonitorCreateParams) (*ChannelMonitor, error)`

- 定义位置: [backend/internal/service/channel_monitor_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_service.go:106)
- 作用: Create 创建监控（内部加密 api_key）。
- 源码注释: Create 创建监控（内部加密 api_key）。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `p` (`ChannelMonitorCreateParams`): 参数 `p`，类型 `ChannelMonitorCreateParams`，具体语义需要结合调用上下文。
返回值:
- `*ChannelMonitor`
- `error`

### `func (s *ChannelMonitorService) Update(ctx context.Context, id int64, p ChannelMonitorUpdateParams) (*ChannelMonitor, error)`

- 定义位置: [backend/internal/service/channel_monitor_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_service.go:169)
- 作用: Update 更新监控。APIKey 字段：nil 或空字符串 = 不修改；非空 = 加密后覆盖。
- 源码注释: Update 更新监控。APIKey 字段：nil 或空字符串 = 不修改；非空 = 加密后覆盖。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `p` (`ChannelMonitorUpdateParams`): 参数 `p`，类型 `ChannelMonitorUpdateParams`，具体语义需要结合调用上下文。
返回值:
- `*ChannelMonitor`
- `error`

### `func (s *ChannelMonitorService) applyAPIKeyUpdate(existing *ChannelMonitor, raw *string) (plain string, updated bool, err error)`

- 定义位置: [backend/internal/service/channel_monitor_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_service.go:205)
- 作用: applyAPIKeyUpdate 处理 Update 中的 APIKey 字段： - 入参 raw 为 nil 或空白：不修改 existing.APIKey（仍为密文），返回 updated=false - 非空：加密后写入 existing.APIKey；同时把明文返回给调用方， 供写库成功后塞回 existing 避免把密文吐回客户端
- 源码注释: applyAPIKeyUpdate 处理 Update 中的 APIKey 字段： - 入参 raw 为 nil 或空白：不修改 existing.APIKey（仍为密文），返回 updated=false - 非空：加密后写入 existing.APIKey；同时把明文返回给调用方， 供写库成功后塞回 existing 避免把密文吐回客户端

参数:
- `existing` (`*ChannelMonitor`): 参数 `existing`，类型 `*ChannelMonitor`，具体语义需要结合调用上下文。
- `raw` (`*string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `plain string`
- `updated bool`
- `err error`

### `func (s *ChannelMonitorService) Delete(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/channel_monitor_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_service.go:219)
- 作用: Delete 删除监控（历史通过外键 CASCADE 自动清理）。
- 源码注释: Delete 删除监控（历史通过外键 CASCADE 自动清理）。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *ChannelMonitorService) ListHistory(ctx context.Context, id int64, model string, limit int) ([]*ChannelMonitorHistoryEntry, error)`

- 定义位置: [backend/internal/service/channel_monitor_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_service.go:231)
- 作用: ListHistory 列出某个监控最近的检测历史。 model 为空表示返回所有模型；limit <= 0 时使用默认值，超过上限会被截断。
- 源码注释: ListHistory 列出某个监控最近的检测历史。 model 为空表示返回所有模型；limit <= 0 时使用默认值，超过上限会被截断。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `model` (`string`): 模型名称。
- `limit` (`int`): 参数 `limit`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `[]*ChannelMonitorHistoryEntry`
- `error`

### `func (s *ChannelMonitorService) RunCheck(ctx context.Context, id int64) ([]*CheckResult, error)`

- 定义位置: [backend/internal/service/channel_monitor_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_service.go:252)
- 作用: RunCheck 同步触发对一个监控的检测：并发跑 primary + extra 模型， 写历史记录并更新 last_checked_at。返回每个模型的检测结果。
- 源码注释: RunCheck 同步触发对一个监控的检测：并发跑 primary + extra 模型， 写历史记录并更新 last_checked_at。返回每个模型的检测结果。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `[]*CheckResult`
- `error`

### `func (s *ChannelMonitorService) persistCheckResults(ctx context.Context, m *ChannelMonitor, results []*CheckResult)`

- 定义位置: [backend/internal/service/channel_monitor_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_service.go:267)
- 作用: persistCheckResults 写入本次检测的历史记录并更新 last_checked_at。 任一写库失败都只记日志，不影响调用方拿到 results（与 MVP 期望一致：宁可漏记历史也要先返回结果）。
- 源码注释: persistCheckResults 写入本次检测的历史记录并更新 last_checked_at。 任一写库失败都只记日志，不影响调用方拿到 results（与 MVP 期望一致：宁可漏记历史也要先返回结果）。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `m` (`*ChannelMonitor`): 参数 `m`，类型 `*ChannelMonitor`，具体语义需要结合调用上下文。
- `results` (`[]*CheckResult`): 参数 `results`，类型 `[]*CheckResult`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *ChannelMonitorService) runChecksConcurrent(ctx context.Context, m *ChannelMonitor) []*CheckResult`

- 定义位置: [backend/internal/service/channel_monitor_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_service.go:292)
- 作用: runChecksConcurrent 对 primary + extra 模型并发执行检测。 errgroup 仅用于等待，不传播错误（每个 model 失败都已打包进 CheckResult）。
- 源码注释: runChecksConcurrent 对 primary + extra 模型并发执行检测。 errgroup 仅用于等待，不传播错误（每个 model 失败都已打包进 CheckResult）。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `m` (`*ChannelMonitor`): 参数 `m`，类型 `*ChannelMonitor`，具体语义需要结合调用上下文。
返回值:
- `[]*CheckResult`

### `func (s *ChannelMonitorService) SetScheduler(sched MonitorScheduler)`

- 定义位置: [backend/internal/service/channel_monitor_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_service.go:327)
- 作用: SetScheduler 由 wire 在 runner 构造后注入，用于在 CRUD 时即时同步任务表。 通过 setter 注入避免 service ↔ runner 的依赖环。
- 源码注释: SetScheduler 由 wire 在 runner 构造后注入，用于在 CRUD 时即时同步任务表。 通过 setter 注入避免 service ↔ runner 的依赖环。

参数:
- `sched` (`MonitorScheduler`): 参数 `sched`，类型 `MonitorScheduler`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *ChannelMonitorService) ListEnabledMonitors(ctx context.Context) ([]*ChannelMonitor, error)`

- 定义位置: [backend/internal/service/channel_monitor_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_service.go:332)
- 作用: ListEnabledMonitors 返回所有 enabled=true 的监控（解密后），供 runner 启动时建立任务表。
- 源码注释: ListEnabledMonitors 返回所有 enabled=true 的监控（解密后），供 runner 启动时建立任务表。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]*ChannelMonitor`
- `error`

### `func (s *ChannelMonitorService) cleanupOldHistory(ctx context.Context) error`

- 定义位置: [backend/internal/service/channel_monitor_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_service.go:345)
- 作用: cleanupOldHistory 删除 monitorHistoryRetentionDays 天之前的明细历史记录。 由 RunDailyMaintenance 调用；SoftDeleteMixin 自动把 DELETE 改为 UPDATE deleted_at。
- 源码注释: cleanupOldHistory 删除 monitorHistoryRetentionDays 天之前的明细历史记录。 由 RunDailyMaintenance 调用；SoftDeleteMixin 自动把 DELETE 改为 UPDATE deleted_at。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `error`

### `func (s *ChannelMonitorService) RunDailyMaintenance(ctx context.Context) error`

- 定义位置: [backend/internal/service/channel_monitor_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_service.go:367)
- 作用: RunDailyMaintenance 每日维护任务：聚合昨天之前未聚合的明细，软删过期明细和聚合。 由 OpsCleanupService 的 cron 调度触发（共享 schedule 和 leader lock）。 幂等性： - watermark 保证已聚合的日期不会重复处理； - UpsertDailyRollupsFor 内部使用 ON CONFLICT DO UPDATE，同一日重复跑结果一致。 每一步失败都只记 slog.Warn，整体函数始终返回 nil 让后续步骤能继续跑 （与 OpsCleanupService.runCleanupOnce 风格一致）。
- 源码注释: RunDailyMaintenance 每日维护任务：聚合昨天之前未聚合的明细，软删过期明细和聚合。 由 OpsCleanupService 的 cron 调度触发（共享 schedule 和 leader lock）。 幂等性： - watermark 保证已聚合的日期不会重复处理； - UpsertDailyRollupsFor 内部使用 ON CONFLICT DO UPDATE，同一日重复跑结果一致。 每一步失败都只记 slog.Warn，整体函数始终返回 nil 让后续步骤能继续跑 （与 OpsCleanupService.runCleanupOnce 风格一致）。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `error`

### `func (s *ChannelMonitorService) runDailyAggregation(ctx context.Context, today time.Time) error`

- 定义位置: [backend/internal/service/channel_monitor_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_service.go:389)
- 作用: runDailyAggregation 从 watermark+1 聚合到昨天（UTC）。 首次跑（watermark nil）：从 today-monitorRollupRetentionDays 开始回填。 每次最多聚合 monitorMaintenanceMaxDaysPerRun 天，避免长事务。
- 源码注释: runDailyAggregation 从 watermark+1 聚合到昨天（UTC）。 首次跑（watermark nil）：从 today-monitorRollupRetentionDays 开始回填。 每次最多聚合 monitorMaintenanceMaxDaysPerRun 天，避免长事务。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `today` (`time.Time`): 时间参数 `today`。
返回值:
- `error`

### `func (s *ChannelMonitorService) resolveAggregationStart(watermark *time.Time, today time.Time) time.Time`

- 定义位置: [backend/internal/service/channel_monitor_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_service.go:425)
- 作用: resolveAggregationStart 计算本次聚合起点： - watermark == nil：today - monitorRollupRetentionDays（首次回填最多 30 天） - watermark != nil：*watermark + 1 day
- 源码注释: resolveAggregationStart 计算本次聚合起点： - watermark == nil：today - monitorRollupRetentionDays（首次回填最多 30 天） - watermark != nil：*watermark + 1 day

参数:
- `watermark` (`*time.Time`): 时间参数 `watermark`。
- `today` (`time.Time`): 时间参数 `today`。
返回值:
- `time.Time`

### `func (s *ChannelMonitorService) cleanupOldRollups(ctx context.Context, today time.Time) error`

- 定义位置: [backend/internal/service/channel_monitor_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_service.go:433)
- 作用: cleanupOldRollups 软删 bucket_date < today - monitorRollupRetentionDays 的日聚合行。
- 源码注释: cleanupOldRollups 软删 bucket_date < today - monitorRollupRetentionDays 的日聚合行。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `today` (`time.Time`): 时间参数 `today`。
返回值:
- `error`

### `func (s *ChannelMonitorService) decryptInPlace(m *ChannelMonitor)`

- 定义位置: [backend/internal/service/channel_monitor_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_service.go:451)
- 作用: decryptInPlace 把 ChannelMonitor.APIKey 从密文解密为明文。 解密失败时把字段清空 + 设置 APIKeyDecryptFailed=true（不返回错误，避免阻断列表渲染）。 runner / RunCheck 必须读取该标志位并拒绝执行检测。
- 源码注释: decryptInPlace 把 ChannelMonitor.APIKey 从密文解密为明文。 解密失败时把字段清空 + 设置 APIKeyDecryptFailed=true（不返回错误，避免阻断列表渲染）。 runner / RunCheck 必须读取该标志位并拒绝执行检测。

参数:
- `m` (`*ChannelMonitor`): 参数 `m`，类型 `*ChannelMonitor`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

