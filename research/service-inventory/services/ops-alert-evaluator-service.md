# OpsAlertEvaluatorService

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:34)
- 作用: 处理 `Ops Alert Evaluator` 相关业务逻辑的服务。
- 方法数量: 14

## 相关构造/Provider 函数

### `func NewOpsAlertEvaluatorService(opsService *OpsService, opsRepo OpsRepository, emailService *EmailService, redisClient *redis.Client, cfg *config.Config) *OpsAlertEvaluatorService`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:64)
- 作用: 构造 `OpsAlertEvaluatorService` 实例。

参数:
- `opsService` (`*OpsService`): 参数 `opsService`，类型 `*OpsService`，具体语义需要结合调用上下文。
- `opsRepo` (`OpsRepository`): 参数 `opsRepo`，类型 `OpsRepository`，具体语义需要结合调用上下文。
- `emailService` (`*EmailService`): 参数 `emailService`，类型 `*EmailService`，具体语义需要结合调用上下文。
- `redisClient` (`*redis.Client`): 参数 `redisClient`，类型 `*redis.Client`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*OpsAlertEvaluatorService`

### `func ProvideOpsAlertEvaluatorService(opsService *OpsService, opsRepo OpsRepository, emailService *EmailService, redisClient *redis.Client, cfg *config.Config) *OpsAlertEvaluatorService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:260)
- 作用: ProvideOpsAlertEvaluatorService creates and starts OpsAlertEvaluatorService.

参数:
- `opsService` (`*OpsService`): 参数 `opsService`，类型 `*OpsService`，具体语义需要结合调用上下文。
- `opsRepo` (`OpsRepository`): 参数 `opsRepo`，类型 `OpsRepository`，具体语义需要结合调用上下文。
- `emailService` (`*EmailService`): 参数 `emailService`，类型 `*EmailService`，具体语义需要结合调用上下文。
- `redisClient` (`*redis.Client`): 参数 `redisClient`，类型 `*redis.Client`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*OpsAlertEvaluatorService`

## 方法清单

### `func (s *OpsAlertEvaluatorService) Start()`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:83)
- 作用: 启动该服务的后台循环、调度器或初始化流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpsAlertEvaluatorService) Stop()`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:96)
- 作用: 停止该服务的后台循环、调度器或运行状态。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpsAlertEvaluatorService) run()`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:108)
- 作用: `OpsAlertEvaluatorService` 的内部方法 `run`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpsAlertEvaluatorService) getInterval() time.Duration`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:127)
- 作用: `OpsAlertEvaluatorService` 的内部方法 `getInterval`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Duration`

### `func (s *OpsAlertEvaluatorService) evaluateOnce(interval time.Duration)`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:153)
- 作用: `OpsAlertEvaluatorService` 的内部方法 `evaluateOnce`，用于处理该服务职责范围内的子流程。

参数:
- `interval` (`time.Duration`): 参数 `interval`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *OpsAlertEvaluatorService) pruneRuleStates(rules []*OpsAlertRule)`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:314)
- 作用: `OpsAlertEvaluatorService` 的内部方法 `pruneRuleStates`，用于处理该服务职责范围内的子流程。

参数:
- `rules` (`[]*OpsAlertRule`): 参数 `rules`，类型 `[]*OpsAlertRule`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *OpsAlertEvaluatorService) resetRuleState(ruleID int64, now time.Time)`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:331)
- 作用: `OpsAlertEvaluatorService` 的内部方法 `resetRuleState`，用于处理该服务职责范围内的子流程。

参数:
- `ruleID` (`int64`): `ruleID` 对应的业务 ID。
- `now` (`time.Time`): 当前时间。
返回值:
- 无返回值。

### `func (s *OpsAlertEvaluatorService) updateRuleBreaches(ruleID int64, now time.Time, interval time.Duration, breached bool) int`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:346)
- 作用: `OpsAlertEvaluatorService` 的内部方法 `updateRuleBreaches`，用于处理该服务职责范围内的子流程。

参数:
- `ruleID` (`int64`): `ruleID` 对应的业务 ID。
- `now` (`time.Time`): 当前时间。
- `interval` (`time.Duration`): 参数 `interval`，类型 `time.Duration`，具体语义需要结合调用上下文。
- `breached` (`bool`): 参数 `breached`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `int`

### `func (s *OpsAlertEvaluatorService) computeRuleMetric(ctx context.Context, rule *OpsAlertRule, systemMetrics *OpsSystemMetricsSnapshot, start time.Time, end time.Time, platform string, groupID *int64) (float64, bool)`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:432)
- 作用: `OpsAlertEvaluatorService` 的内部方法 `computeRuleMetric`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `rule` (`*OpsAlertRule`): 参数 `rule`，类型 `*OpsAlertRule`，具体语义需要结合调用上下文。
- `systemMetrics` (`*OpsSystemMetricsSnapshot`): 参数 `systemMetrics`，类型 `*OpsSystemMetricsSnapshot`，具体语义需要结合调用上下文。
- `start` (`time.Time`): 时间范围、切片或处理流程的起点。
- `end` (`time.Time`): 时间范围、切片或处理流程的终点。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `groupID` (`*int64`): 目标分组 ID。
返回值:
- `float64`
- `bool`

### `func (s *OpsAlertEvaluatorService) maybeSendAlertEmail(ctx context.Context, runtimeCfg *OpsAlertRuntimeSettings, rule *OpsAlertRule, event *OpsAlertEvent) bool`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:645)
- 作用: 按条件选择性执行 `maybeSendAlertEmail`。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `runtimeCfg` (`*OpsAlertRuntimeSettings`): 参数 `runtimeCfg`，类型 `*OpsAlertRuntimeSettings`，具体语义需要结合调用上下文。
- `rule` (`*OpsAlertRule`): 参数 `rule`，类型 `*OpsAlertRule`，具体语义需要结合调用上下文。
- `event` (`*OpsAlertEvent`): 参数 `event`，类型 `*OpsAlertEvent`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *OpsAlertEvaluatorService) tryAcquireLeaderLock(ctx context.Context, lock OpsDistributedLockSettings) (func(), bool)`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:818)
- 作用: `OpsAlertEvaluatorService` 的内部方法 `tryAcquireLeaderLock`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `lock` (`OpsDistributedLockSettings`): 参数 `lock`，类型 `OpsDistributedLockSettings`，具体语义需要结合调用上下文。
返回值:
- `func()`
- `bool`

### `func (s *OpsAlertEvaluatorService) maybeLogSkip(key string)`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:857)
- 作用: 按条件选择性执行 `maybeLogSkip`。

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- 无返回值。

### `func (s *OpsAlertEvaluatorService) recordHeartbeatSuccess(runAt time.Time, duration time.Duration, result string)`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:869)
- 作用: `OpsAlertEvaluatorService` 的内部方法 `recordHeartbeatSuccess`，用于处理该服务职责范围内的子流程。

参数:
- `runAt` (`time.Time`): 时间参数 `runAt`。
- `duration` (`time.Duration`): 参数 `duration`，类型 `time.Duration`，具体语义需要结合调用上下文。
- `result` (`string`): 参数 `result`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *OpsAlertEvaluatorService) recordHeartbeatError(runAt time.Time, duration time.Duration, err error)`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:891)
- 作用: `OpsAlertEvaluatorService` 的内部方法 `recordHeartbeatError`，用于处理该服务职责范围内的子流程。

参数:
- `runAt` (`time.Time`): 时间参数 `runAt`。
- `duration` (`time.Duration`): 参数 `duration`，类型 `time.Duration`，具体语义需要结合调用上下文。
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

