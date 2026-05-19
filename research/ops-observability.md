# Ops 运维监控子系统调研

## 1. 总体判断

Sub2API 的 Ops 不是附属日志页，而是一个完整的进程内 observability 子系统，覆盖：

- 请求错误采集
- 上游错误采集
- 实时并发 / 流量
- 系统日志入库
- 分钟级系统指标采集
- 小时 / 天级预聚合
- 告警规则与静默
- 失败重试
- 定时报表
- 管理后台 WebSocket 推送

它已经接近一个“内建 mini APM + 运营看板”。

## 2. 入口结构

管理路由定义在 [backend/internal/server/routes/admin.go](/Users/gaorx/Works/my/sub2api/backend/internal/server/routes/admin.go:124)。

Ops 相关接口包括：

- `/api/v1/admin/ops/concurrency`
- `/api/v1/admin/ops/user-concurrency`
- `/api/v1/admin/ops/account-availability`
- `/api/v1/admin/ops/realtime-traffic`
- `/api/v1/admin/ops/alert-rules`
- `/api/v1/admin/ops/alert-events`
- `/api/v1/admin/ops/alert-silences`
- `/api/v1/admin/ops/email-notification/config`
- `/api/v1/admin/ops/runtime/alert`
- `/api/v1/admin/ops/runtime/logging`
- `/api/v1/admin/ops/advanced-settings`
- `/api/v1/admin/ops/settings/metric-thresholds`
- `/api/v1/admin/ops/ws/qps`
- `/api/v1/admin/ops/errors`
- `/api/v1/admin/ops/request-errors`
- `/api/v1/admin/ops/upstream-errors`
- `/api/v1/admin/ops/requests`
- `/api/v1/admin/ops/system-logs`
- `/api/v1/admin/ops/dashboard/*`

这已经不是单一监控点，而是多个功能面。

## 3. `OpsService` 的定位

定义在 [backend/internal/service/ops_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_service.go:1)。

它持有：

- `OpsRepository`
- `SettingRepository`
- `AccountRepository`
- `UserRepository`
- `ConcurrencyService`
- `GatewayService`
- `OpenAIGatewayService`
- `GeminiMessagesCompatService`
- `AntigravityGatewayService`
- `OpsSystemLogSink`

这说明 `OpsService` 不是简单 query service，而是：

- ingestion 入口
- runtime query 聚合器
- retry 执行协调器
- 配置下发点

## 4. 硬开关与软开关

Ops 是否可用有两层控制：

### 4.1 硬开关

`cfg.Ops.Enabled`

这是进程级禁用。

### 4.2 软开关

`SettingKeyOpsMonitoringEnabled`

这是数据库设置层开关。

实现上多数地方都是：

- 硬开关优先
- 软开关次之
- 失败时 fail-open

这很重要，因为作者明确不想让 Ops 影响网关主路径。

## 5. 错误采集链路

在请求入口，网关路由会挂：

- `OpsErrorLoggerMiddleware`

这表示很多错误会在请求路径里直接落到 Ops。

`OpsService.RecordError` / `RecordErrorBatch` 做了几个工程化处理：

- 请求体脱敏
- 请求体裁剪
- 错误体裁剪
- 上游错误消息清洗
- 批量写失败时 fallback 单条写

这些细节说明它设计目标是：

- 在错误风暴时也不要把主系统拖死

## 6. 请求体与错误体的保护策略

`PrepareOpsRequestBodyForQueue()` 会在入队前裁剪请求体。

默认上限：

- request body: `256 KB`
- error body: `20 KB`

还会做敏感信息清洗。

这是典型的“监控数据不是越全越好，先保证不会放大事故”的设计。

## 7. 实时指标采集器

`OpsMetricsCollector` 定义在 [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:1)。

职责：

- 定期采集进程 / 系统指标
- 写入 ops metrics 表
- 记录 job heartbeat

特点：

- 启动后立即跑一次
- 后续按 interval 循环
- 用 Redis leader lock 保证多实例只跑一个采集者
- 采集窗口对齐到稳定分钟边界

这意味着：

- 它不是简单 cron，而是考虑了多副本部署和 dashboard query 稳定性

## 8. 预聚合服务

`OpsAggregationService` 定义在 [backend/internal/service/ops_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_aggregation_service.go:1)。

它维护：

- hourly pre-aggregation
- daily pre-aggregation

关键特征：

- 小时和天两条独立 loop
- 每条 loop 启动即先跑一次
- 使用 overlap 重算窗口吸收迟到数据
- 使用 safe delay 避免边界桶过早聚合
- 也带 leader lock + heartbeat

这块很有工程味，说明 dashboard 查询量和时间窗口已经大到需要预聚合。

## 9. Alert evaluator

`OpsAlertEvaluatorService` 由 wire 启动，是告警引擎。

它依赖：

- `OpsService`
- `OpsRepository`
- `EmailService`
- `Redis`

这意味着告警不是静态规则查询，而是：

- 周期性读规则
- 计算事件
- 可能触发通知
- 需要多实例协调

## 10. Cleanup service

`OpsCleanupService` 定义在 [backend/internal/service/ops_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_cleanup_service.go:1)。

它不是简单 `DELETE` job，而是：

- 5-field cron schedule
- Redis leader lock
- retention settings 优先读取 DB
- 可 `Reload()`
- 末尾顺带执行 `ChannelMonitorService.RunDailyMaintenance`

非常关键的一点：

- cleanup schedule / enabled 改动可以在运行时 reload，而不需要重启进程

这说明 Ops 已经有 runtime control plane 特征。

## 11. System log sink

`ProvideOpsSystemLogSink` 会：

- `sink.Start()`
- `logger.SetSink(sink)`

也就是说，应用运行日志会被桥接到 Ops 存储层。

这让 Ops 不只看业务错误，也能看系统日志索引。

## 12. Retry 子系统

从 `ops_retry.go` 可以看出，Ops 支持对错误请求做重试，而且有多种模式：

- client retry
- upstream retry
- pinned account retry

它甚至会：

- 解析原始请求类型
- 重新选 account
- 用伪造的 Gin context 执行重试

这不是普通日志系统会做的，而是“半自动运维修复”能力。

## 13. QPS WebSocket

实时推送入口在 [backend/internal/handler/admin/ops_ws_handler.go](/Users/gaorx/Works/my/sub2api/backend/internal/handler/admin/ops_ws_handler.go:1)。

它做了很多保护：

- origin policy
- trust proxy
- 最大总连接数
- 每 IP 最大连接数
- idle stop
- cache refresh loop
- ping/pong keepalive

这说明作者没把它当 demo WS，而是按公网管理台接口来做。

## 14. Runtime settings 与 advanced settings

Ops 还有一套 runtime config API：

- alert runtime settings
- runtime logging
- advanced settings
- metric thresholds

也就是说：

- 部分监控行为可由后台配置驱动
- 不需要每次都改 `config.yaml`

这在单体项目里已经很接近“内建控制平面”。

## 15. Scheduled report

`OpsScheduledReportService` 会：

- 周期生成 summary / error digest / account health 报表
- 发邮件
- 自带 leader lock
- 自带 heartbeat

这又进一步说明 Ops 不是只服务实时排障，也服务运营复盘。

## 16. Dashboard 与 DashboardService 的关系

项目里有两套“dashboard”：

- `DashboardService`
- `Ops dashboard`

前者更偏业务使用量统计。

后者更偏系统健康、错误、实时流量、延迟分布、throughput。

这两套体系并行存在，说明项目已经把“业务统计”和“系统观测”分层了。

## 17. 架构判断

Ops 子系统最重要的特点是：

> 它不是简单旁路日志，而是一个和网关主路径深度耦合、但又尽量 fail-open 的进程内可观测平台。

优点：

- 运维能力强
- 数据闭环完整
- 支持实时、聚合、告警、报表、重试
- 多实例友好

代价：

- service 层职责进一步膨胀
- 数据模型和后台任务很多
- 一旦要重构，很难局部拆

但如果目标是“可长期运营的 AI 网关平台”，这一套其实非常合理。
