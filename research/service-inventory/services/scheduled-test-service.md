# ScheduledTestService

- 定义位置: [backend/internal/service/scheduled_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduled_test_service.go:14)
- 作用: ScheduledTestService provides CRUD operations for scheduled test plans and results.
- 源码注释: ScheduledTestService provides CRUD operations for scheduled test plans and results.
- 方法数量: 7

## 相关构造/Provider 函数

### `func NewScheduledTestService(planRepo ScheduledTestPlanRepository, resultRepo ScheduledTestResultRepository) *ScheduledTestService`

- 定义位置: [backend/internal/service/scheduled_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduled_test_service.go:20)
- 作用: NewScheduledTestService creates a new ScheduledTestService.

参数:
- `planRepo` (`ScheduledTestPlanRepository`): 参数 `planRepo`，类型 `ScheduledTestPlanRepository`，具体语义需要结合调用上下文。
- `resultRepo` (`ScheduledTestResultRepository`): 参数 `resultRepo`，类型 `ScheduledTestResultRepository`，具体语义需要结合调用上下文。
返回值:
- `*ScheduledTestService`

### `func ProvideScheduledTestService(planRepo ScheduledTestPlanRepository, resultRepo ScheduledTestResultRepository) *ScheduledTestService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:341)
- 作用: ProvideScheduledTestService creates ScheduledTestService.

参数:
- `planRepo` (`ScheduledTestPlanRepository`): 参数 `planRepo`，类型 `ScheduledTestPlanRepository`，具体语义需要结合调用上下文。
- `resultRepo` (`ScheduledTestResultRepository`): 参数 `resultRepo`，类型 `ScheduledTestResultRepository`，具体语义需要结合调用上下文。
返回值:
- `*ScheduledTestService`

## 方法清单

### `func (s *ScheduledTestService) CreatePlan(ctx context.Context, plan *ScheduledTestPlan) (*ScheduledTestPlan, error)`

- 定义位置: [backend/internal/service/scheduled_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduled_test_service.go:31)
- 作用: CreatePlan validates the cron expression, computes next_run_at, and persists the plan.
- 源码注释: CreatePlan validates the cron expression, computes next_run_at, and persists the plan.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `plan` (`*ScheduledTestPlan`): 套餐对象。
返回值:
- `*ScheduledTestPlan`
- `error`

### `func (s *ScheduledTestService) GetPlan(ctx context.Context, id int64) (*ScheduledTestPlan, error)`

- 定义位置: [backend/internal/service/scheduled_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduled_test_service.go:46)
- 作用: GetPlan retrieves a plan by ID.
- 源码注释: GetPlan retrieves a plan by ID.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*ScheduledTestPlan`
- `error`

### `func (s *ScheduledTestService) ListPlansByAccount(ctx context.Context, accountID int64) ([]*ScheduledTestPlan, error)`

- 定义位置: [backend/internal/service/scheduled_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduled_test_service.go:51)
- 作用: ListPlansByAccount returns all plans for a given account.
- 源码注释: ListPlansByAccount returns all plans for a given account.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `[]*ScheduledTestPlan`
- `error`

### `func (s *ScheduledTestService) UpdatePlan(ctx context.Context, plan *ScheduledTestPlan) (*ScheduledTestPlan, error)`

- 定义位置: [backend/internal/service/scheduled_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduled_test_service.go:56)
- 作用: UpdatePlan validates cron and updates the plan.
- 源码注释: UpdatePlan validates cron and updates the plan.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `plan` (`*ScheduledTestPlan`): 套餐对象。
返回值:
- `*ScheduledTestPlan`
- `error`

### `func (s *ScheduledTestService) DeletePlan(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/scheduled_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduled_test_service.go:67)
- 作用: DeletePlan removes a plan and its results (via CASCADE).
- 源码注释: DeletePlan removes a plan and its results (via CASCADE).

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *ScheduledTestService) ListResults(ctx context.Context, planID int64, limit int) ([]*ScheduledTestResult, error)`

- 定义位置: [backend/internal/service/scheduled_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduled_test_service.go:72)
- 作用: ListResults returns the most recent results for a plan.
- 源码注释: ListResults returns the most recent results for a plan.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `planID` (`int64`): 订阅套餐 ID。
- `limit` (`int`): 参数 `limit`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `[]*ScheduledTestResult`
- `error`

### `func (s *ScheduledTestService) SaveResult(ctx context.Context, planID int64, maxResults int, result *ScheduledTestResult) error`

- 定义位置: [backend/internal/service/scheduled_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduled_test_service.go:80)
- 作用: SaveResult inserts a result and prunes old entries beyond maxResults.
- 源码注释: SaveResult inserts a result and prunes old entries beyond maxResults.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `planID` (`int64`): 订阅套餐 ID。
- `maxResults` (`int`): 参数 `maxResults`，类型 `int`，具体语义需要结合调用上下文。
- `result` (`*ScheduledTestResult`): 参数 `result`，类型 `*ScheduledTestResult`，具体语义需要结合调用上下文。
返回值:
- `error`

