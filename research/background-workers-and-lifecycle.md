# 后台 Worker 与进程生命周期调研

## 1. 总体判断

Sub2API 后端不是“HTTP API + 若干 helper service”，而是一个带大量常驻 worker 的单进程平台。

很多核心能力并不在请求主链路里，而是在启动后常驻运行的后台服务里，例如：

- token 刷新
- scheduler snapshot
- usage cleanup
- metrics collector
- ops aggregation
- alert evaluator
- cleanup cron
- scheduled report
- payment order expiry
- backup
- channel monitor runner

所以单独梳理进程生命周期很有必要。

## 2. Wire 是实际的生命周期装配器

核心在：

- [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:1)
- [backend/cmd/server/wire.go](/Users/gaorx/Works/my/sub2api/backend/cmd/server/wire.go:1)

很多 `ProvideXxxService` 不只是构造对象，还会立刻：

- `Start()`
- 注入回调
- 设置 runtime policy
- 注册 sink / invalidator

所以 Wire 在这个项目里不只是依赖注入工具，也是生命周期编排器。

## 3. 哪些服务启动即运行

从 `service/wire.go` 可以直接看出，至少这些服务在 provider 阶段就启动：

- `TokenRefreshService`
- `DashboardAggregationService`
- `UsageCleanupService`
- `AccountExpiryService`
- `SubscriptionExpiryService`
- `TimingWheelService`
- `DeferredService`
- `ConcurrencyService` 的 slot cleanup worker
- `UserMessageQueueService` cleanup worker
- `SchedulerSnapshotService`
- `OpsMetricsCollector`
- `OpsAggregationService`
- `OpsAlertEvaluatorService`
- `OpsCleanupService`
- `OpsSystemLogSink`
- `IdempotencyCleanupService`
- `ScheduledTestRunnerService`
- `OpsScheduledReportService`
- `BackupService`
- `PaymentOrderExpiryService`
- `ChannelMonitorRunner`

这已经说明后端更像“控制平面进程”。

## 4. 启动方式的几种模式

不同 worker 的启动方式不完全一样：

### 4.1 立即 `Start()`

典型如：

- `TokenRefreshService`
- `OpsMetricsCollector`
- `BackupService`

### 4.2 创建后根据配置启动 loop

例如：

- `UserMessageQueueService`
- `OpsCleanupService`

### 4.3 初始化时先做一次 cleanup / hydration，再起后台循环

例如：

- `ConcurrencyService` 先 `CleanupStaleProcessSlots`
- `SchedulerSnapshotService` 启动后维护运行时快照

### 4.4 注册为 sink / callback

例如：

- `OpsSystemLogSink` 通过 `logger.SetSink(sink)`
- `SettingService.SetOnUpdateCallback(...)`
- `OpsService.SetCleanupReloader(...)`

## 5. 典型子类一：定时后台任务

这类任务通常有固定 interval 或 cron：

- `AccountExpiryService`
- `SubscriptionExpiryService`
- `PaymentOrderExpiryService`
- `ScheduledTestRunnerService`
- `OpsScheduledReportService`

特点：

- 周期轮询
- 内部 stop channel
- 进程退出时显式 `Stop()`

## 6. 典型子类二：分布式单 leader 任务

这类任务显式考虑了多实例部署，常见策略是 Redis leader lock：

- `OpsMetricsCollector`
- `OpsAggregationService`
- `OpsCleanupService`
- `OpsScheduledReportService`

这说明项目已经默认接受“多副本同跑”的部署形态。

## 7. 典型子类三：运行时缓存 / 快照维护者

例如：

- `SchedulerSnapshotService`
- `BillingCacheService`
- `PricingService`
- `UpdateService`

这类服务更像“进程内状态持有者”，不一定自己开很重的 loop，但会在运行中持续维护缓存视图。

## 8. 典型子类四：资源池与连接池维护者

例如：

- `OpenAIWSPool`
- `HTTP client pool`
- `TimingWheelService`

这些不是业务 job，但属于进程生命周期资源，退出时必须显式关闭。

## 9. `SettingService` 是运行时联动中心

虽然 `SettingService` 本身不是典型 worker，但它是很多后台系统的 runtime config 源头。

几个明显信号：

- Router 会注册 `SetOnUpdateCallback`
- `OpsCleanupService` 可通过 `OpsService.SetCleanupReloader` 被热 reload
- FrontendServer 会在设置更新时 invalidate cache

所以它扮演了：

- 配置读取器
- 配置缓存
- runtime update trigger

## 10. `TokenRefreshService` 是典型的“编排 worker”

它在构造期就做了很多注入：

- privacy opt-out 依赖
- 统一 OAuth refresh API
- background refresh policy

然后立刻 `Start()`。

说明它不是简单 `RefreshToken()` helper，而是：

- 多 provider token 刷新调度器
- 与 cache invalidation / temp unsched / proxy 配合的 runtime worker

## 11. `OpsCleanupService` 展示了可热重载 worker 的模式

它的几个特点很能代表本项目的 worker 设计：

- 不用 `sync.Once` 做不可逆启动
- 用 `started/stopped` + mutex 管理
- `Reload()` 能停旧 cron、起新 cron
- 生效配置优先从 settings 表取，不完全依赖 `config.yaml`

这意味着项目已经开始区分：

- 启动时配置
- 运行时配置

## 12. Cleanup 顺序不是随便写的

应用退出时的 cleanup 在 [backend/cmd/server/wire.go](/Users/gaorx/Works/my/sub2api/backend/cmd/server/wire.go:60) 之后。

特点：

- 先停应用层 worker
- 再关基础设施资源
- 应用层 stop 尽量并行
- Redis / Ent 最后再顺序关

被显式 stop 的包括：

- ops 四件套
- scheduler snapshot
- usage cleanup
- idempotency cleanup
- token refresh
- expiry services
- subscription service
- pricing
- email queue
- billing cache
- usage worker pool
- OAuth services
- OpenAIWSPool
- scheduled test runner
- backup
- payment order expiry
- channel monitor runner

这说明作者明确考虑了资源依赖顺序，而不是单纯 `defer close(db)`.

## 13. 为什么这些 worker 没拆成外部任务系统

从当前设计看，作者刻意把这些 worker 保留在单体进程内，原因大概有：

- 需要和 service 层对象直接共享依赖
- 很多任务本质上是本地 runtime 状态维护
- 避免额外部署复杂度
- 计费 / 调度 / 运维逻辑都紧贴主库和 Redis

换句话说，这是“工程上刻意接受的单体复杂度”，不是单纯没来得及拆。

## 14. 这种设计的优缺点

优点：

- 部署简单
- 依赖共享直接
- 不需要跨进程 RPC
- 调试单机问题方便

缺点：

- 进程职责很多
- 启动时间、退出时间、依赖图更复杂
- 某个 worker 出 bug 更容易影响整体
- 可观测与隔离要靠更多工程纪律

## 15. 架构判断

Sub2API 的运行时模型可以概括成：

> 一个由 Wire 统一装配的“HTTP 网关 + 进程内控制面 + 大量后台 worker”的平台型单体。

理解这一点很重要，因为很多后端复杂度不是来自 handler，而是来自这些常驻子系统的组合。
