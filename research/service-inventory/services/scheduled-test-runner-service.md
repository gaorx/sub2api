# ScheduledTestRunnerService

- 定义位置: [backend/internal/service/scheduled_test_runner_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduled_test_runner_service.go:16)
- 作用: ScheduledTestRunnerService periodically scans due test plans and executes them.
- 源码注释: ScheduledTestRunnerService periodically scans due test plans and executes them.
- 方法数量: 5

## 相关构造/Provider 函数

### `func NewScheduledTestRunnerService(planRepo ScheduledTestPlanRepository, scheduledSvc *ScheduledTestService, accountTestSvc *AccountTestService, rateLimitSvc *RateLimitService, cfg *config.Config) *ScheduledTestRunnerService`

- 定义位置: [backend/internal/service/scheduled_test_runner_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduled_test_runner_service.go:29)
- 作用: NewScheduledTestRunnerService creates a new runner.

参数:
- `planRepo` (`ScheduledTestPlanRepository`): 参数 `planRepo`，类型 `ScheduledTestPlanRepository`，具体语义需要结合调用上下文。
- `scheduledSvc` (`*ScheduledTestService`): 参数 `scheduledSvc`，类型 `*ScheduledTestService`，具体语义需要结合调用上下文。
- `accountTestSvc` (`*AccountTestService`): 参数 `accountTestSvc`，类型 `*AccountTestService`，具体语义需要结合调用上下文。
- `rateLimitSvc` (`*RateLimitService`): 参数 `rateLimitSvc`，类型 `*RateLimitService`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*ScheduledTestRunnerService`

### `func ProvideScheduledTestRunnerService(planRepo ScheduledTestPlanRepository, scheduledSvc *ScheduledTestService, accountTestSvc *AccountTestService, rateLimitSvc *RateLimitService, cfg *config.Config) *ScheduledTestRunnerService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:349)
- 作用: ProvideScheduledTestRunnerService creates and starts ScheduledTestRunnerService.

参数:
- `planRepo` (`ScheduledTestPlanRepository`): 参数 `planRepo`，类型 `ScheduledTestPlanRepository`，具体语义需要结合调用上下文。
- `scheduledSvc` (`*ScheduledTestService`): 参数 `scheduledSvc`，类型 `*ScheduledTestService`，具体语义需要结合调用上下文。
- `accountTestSvc` (`*AccountTestService`): 参数 `accountTestSvc`，类型 `*AccountTestService`，具体语义需要结合调用上下文。
- `rateLimitSvc` (`*RateLimitService`): 参数 `rateLimitSvc`，类型 `*RateLimitService`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*ScheduledTestRunnerService`

## 方法清单

### `func (s *ScheduledTestRunnerService) Start()`

- 定义位置: [backend/internal/service/scheduled_test_runner_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduled_test_runner_service.go:46)
- 作用: Start begins the cron ticker (every minute).
- 源码注释: Start begins the cron ticker (every minute).

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *ScheduledTestRunnerService) Stop()`

- 定义位置: [backend/internal/service/scheduled_test_runner_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduled_test_runner_service.go:71)
- 作用: Stop gracefully shuts down the cron scheduler.
- 源码注释: Stop gracefully shuts down the cron scheduler.

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *ScheduledTestRunnerService) runScheduled()`

- 定义位置: [backend/internal/service/scheduled_test_runner_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduled_test_runner_service.go:87)
- 作用: `ScheduledTestRunnerService` 的内部方法 `runScheduled`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *ScheduledTestRunnerService) runOnePlan(ctx context.Context, plan *ScheduledTestPlan)`

- 定义位置: [backend/internal/service/scheduled_test_runner_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduled_test_runner_service.go:122)
- 作用: `ScheduledTestRunnerService` 的内部方法 `runOnePlan`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `plan` (`*ScheduledTestPlan`): 套餐对象。
返回值:
- 无返回值。

### `func (s *ScheduledTestRunnerService) tryRecoverAccount(ctx context.Context, accountID int64, planID int64)`

- 定义位置: [backend/internal/service/scheduled_test_runner_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduled_test_runner_service.go:150)
- 作用: tryRecoverAccount attempts to recover an account from recoverable runtime state.
- 源码注释: tryRecoverAccount attempts to recover an account from recoverable runtime state.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
- `planID` (`int64`): 订阅套餐 ID。
返回值:
- 无返回值。

