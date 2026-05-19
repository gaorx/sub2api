# ConcurrencyService

- 定义位置: [backend/internal/service/concurrency_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/concurrency_service.go:87)
- 作用: ConcurrencyService manages concurrent request limiting for accounts and users
- 源码注释: ConcurrencyService manages concurrent request limiting for accounts and users
- 方法数量: 13

## 相关构造/Provider 函数

### `func NewConcurrencyService(cache ConcurrencyCache) *ConcurrencyService`

- 定义位置: [backend/internal/service/concurrency_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/concurrency_service.go:92)
- 作用: NewConcurrencyService creates a new ConcurrencyService

参数:
- `cache` (`ConcurrencyCache`): 参数 `cache`，类型 `ConcurrencyCache`，具体语义需要结合调用上下文。
返回值:
- `*ConcurrencyService`

### `func ProvideConcurrencyService(cache ConcurrencyCache, accountRepo AccountRepository, cfg *config.Config) *ConcurrencyService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:178)
- 作用: ProvideConcurrencyService creates ConcurrencyService and starts slot cleanup worker.

参数:
- `cache` (`ConcurrencyCache`): 参数 `cache`，类型 `ConcurrencyCache`，具体语义需要结合调用上下文。
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*ConcurrencyService`

## 方法清单

### `func (s *ConcurrencyService) CleanupStaleProcessSlots(ctx context.Context) error`

- 定义位置: [backend/internal/service/concurrency_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/concurrency_service.go:74)
- 作用: `ConcurrencyService` 的内部方法 `CleanupStaleProcessSlots`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `error`

### `func (s *ConcurrencyService) AcquireAccountSlot(ctx context.Context, accountID int64, maxConcurrency int) (*AcquireResult, error)`

- 定义位置: [backend/internal/service/concurrency_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/concurrency_service.go:129)
- 作用: AcquireAccountSlot attempts to acquire a concurrency slot for an account. If the account is at max concurrency, it waits until a slot is available or timeout. Returns a release function that MUST be called when the request completes.
- 源码注释: AcquireAccountSlot attempts to acquire a concurrency slot for an account. If the account is at max concurrency, it waits until a slot is available or timeout. Returns a release function that MUST be called when the request completes.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
- `maxConcurrency` (`int`): 参数 `maxConcurrency`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*AcquireResult`
- `error`

### `func (s *ConcurrencyService) AcquireUserSlot(ctx context.Context, userID int64, maxConcurrency int) (*AcquireResult, error)`

- 定义位置: [backend/internal/service/concurrency_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/concurrency_service.go:168)
- 作用: AcquireUserSlot attempts to acquire a concurrency slot for a user. If the user is at max concurrency, it waits until a slot is available or timeout. Returns a release function that MUST be called when the request completes.
- 源码注释: AcquireUserSlot attempts to acquire a concurrency slot for a user. If the user is at max concurrency, it waits until a slot is available or timeout. Returns a release function that MUST be called when the request completes.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `maxConcurrency` (`int`): 参数 `maxConcurrency`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*AcquireResult`
- `error`

### `func (s *ConcurrencyService) IncrementWaitCount(ctx context.Context, userID int64, maxWait int) (bool, error)`

- 定义位置: [backend/internal/service/concurrency_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/concurrency_service.go:211)
- 作用: IncrementWaitCount attempts to increment the wait queue counter for a user. Returns true if successful, false if the wait queue is full. maxWait should be user.Concurrency + defaultExtraWaitSlots
- 源码注释: IncrementWaitCount attempts to increment the wait queue counter for a user. Returns true if successful, false if the wait queue is full. maxWait should be user.Concurrency + defaultExtraWaitSlots

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `maxWait` (`int`): 参数 `maxWait`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `bool`
- `error`

### `func (s *ConcurrencyService) DecrementWaitCount(ctx context.Context, userID int64)`

- 定义位置: [backend/internal/service/concurrency_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/concurrency_service.go:228)
- 作用: DecrementWaitCount decrements the wait queue counter for a user. Should be called when a request completes or exits the wait queue.
- 源码注释: DecrementWaitCount decrements the wait queue counter for a user. Should be called when a request completes or exits the wait queue.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- 无返回值。

### `func (s *ConcurrencyService) IncrementAccountWaitCount(ctx context.Context, accountID int64, maxWait int) (bool, error)`

- 定义位置: [backend/internal/service/concurrency_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/concurrency_service.go:243)
- 作用: IncrementAccountWaitCount increments the wait queue counter for an account.
- 源码注释: IncrementAccountWaitCount increments the wait queue counter for an account.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
- `maxWait` (`int`): 参数 `maxWait`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `bool`
- `error`

### `func (s *ConcurrencyService) DecrementAccountWaitCount(ctx context.Context, accountID int64)`

- 定义位置: [backend/internal/service/concurrency_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/concurrency_service.go:257)
- 作用: DecrementAccountWaitCount decrements the wait queue counter for an account.
- 源码注释: DecrementAccountWaitCount decrements the wait queue counter for an account.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- 无返回值。

### `func (s *ConcurrencyService) GetAccountWaitingCount(ctx context.Context, accountID int64) (int, error)`

- 定义位置: [backend/internal/service/concurrency_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/concurrency_service.go:271)
- 作用: GetAccountWaitingCount gets current wait queue count for an account.
- 源码注释: GetAccountWaitingCount gets current wait queue count for an account.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `int`
- `error`

### `func (s *ConcurrencyService) GetAccountsLoadBatch(ctx context.Context, accounts []AccountWithConcurrency) (map[int64]*AccountLoadInfo, error)`

- 定义位置: [backend/internal/service/concurrency_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/concurrency_service.go:288)
- 作用: GetAccountsLoadBatch returns load info for multiple accounts.
- 源码注释: GetAccountsLoadBatch returns load info for multiple accounts.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accounts` (`[]AccountWithConcurrency`): 账号对象集合。
返回值:
- `map[int64]*AccountLoadInfo`
- `error`

### `func (s *ConcurrencyService) GetUsersLoadBatch(ctx context.Context, users []UserWithConcurrency) (map[int64]*UserLoadInfo, error)`

- 定义位置: [backend/internal/service/concurrency_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/concurrency_service.go:296)
- 作用: GetUsersLoadBatch returns load info for multiple users.
- 源码注释: GetUsersLoadBatch returns load info for multiple users.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `users` (`[]UserWithConcurrency`): 用户对象集合。
返回值:
- `map[int64]*UserLoadInfo`
- `error`

### `func (s *ConcurrencyService) CleanupExpiredAccountSlots(ctx context.Context, accountID int64) error`

- 定义位置: [backend/internal/service/concurrency_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/concurrency_service.go:304)
- 作用: CleanupExpiredAccountSlots removes expired slots for one account (background task).
- 源码注释: CleanupExpiredAccountSlots removes expired slots for one account (background task).

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `error`

### `func (s *ConcurrencyService) StartSlotCleanupWorker(accountRepo AccountRepository, interval time.Duration)`

- 定义位置: [backend/internal/service/concurrency_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/concurrency_service.go:312)
- 作用: StartSlotCleanupWorker starts a background cleanup worker for expired account slots.
- 源码注释: StartSlotCleanupWorker starts a background cleanup worker for expired account slots.

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `interval` (`time.Duration`): 参数 `interval`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *ConcurrencyService) GetAccountConcurrencyBatch(ctx context.Context, accountIDs []int64) (map[int64]int, error)`

- 定义位置: [backend/internal/service/concurrency_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/concurrency_service.go:349)
- 作用: GetAccountConcurrencyBatch gets current concurrency counts for multiple accounts. Uses a detached context with timeout to prevent HTTP request cancellation from causing the entire batch to fail (which would show all concurrency as 0).
- 源码注释: GetAccountConcurrencyBatch gets current concurrency counts for multiple accounts. Uses a detached context with timeout to prevent HTTP request cancellation from causing the entire batch to fail (which would show all concurrency as 0).

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountIDs` (`[]int64`): `accountIDs` 对应的一组业务 ID。
返回值:
- `map[int64]int`
- `error`

