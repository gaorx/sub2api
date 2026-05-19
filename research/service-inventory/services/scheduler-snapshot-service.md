# SchedulerSnapshotService

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:31)
- 作用: 处理 `Scheduler Snapshot` 相关业务逻辑的服务。
- 方法数量: 33

## 相关构造/Provider 函数

### `func NewSchedulerSnapshotService(cache SchedulerCache, outboxRepo SchedulerOutboxRepository, accountRepo AccountRepository, groupRepo GroupRepository, cfg *config.Config) *SchedulerSnapshotService`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:45)
- 作用: 构造 `SchedulerSnapshotService` 实例。

参数:
- `cache` (`SchedulerCache`): 参数 `cache`，类型 `SchedulerCache`，具体语义需要结合调用上下文。
- `outboxRepo` (`SchedulerOutboxRepository`): 参数 `outboxRepo`，类型 `SchedulerOutboxRepository`，具体语义需要结合调用上下文。
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*SchedulerSnapshotService`

### `func ProvideSchedulerSnapshotService(cache SchedulerCache, outboxRepo SchedulerOutboxRepository, accountRepo AccountRepository, groupRepo GroupRepository, cfg *config.Config) *SchedulerSnapshotService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:199)
- 作用: ProvideSchedulerSnapshotService creates and starts SchedulerSnapshotService.

参数:
- `cache` (`SchedulerCache`): 参数 `cache`，类型 `SchedulerCache`，具体语义需要结合调用上下文。
- `outboxRepo` (`SchedulerOutboxRepository`): 参数 `outboxRepo`，类型 `SchedulerOutboxRepository`，具体语义需要结合调用上下文。
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*SchedulerSnapshotService`

## 方法清单

### `func (s *SchedulerSnapshotService) Start()`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:67)
- 作用: 启动该服务的后台循环、调度器或初始化流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *SchedulerSnapshotService) Stop()`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:97)
- 作用: 停止该服务的后台循环、调度器或运行状态。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *SchedulerSnapshotService) ListSchedulableAccounts(ctx context.Context, groupID *int64, platform string, hasForcePlatform bool) ([]Account, bool, error)`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:107)
- 作用: 列出 `SchedulableAccounts` 相关结果集合。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `hasForcePlatform` (`bool`): 布尔控制参数 `hasForcePlatform`，用于开关或条件判断。
返回值:
- `[]Account`
- `bool`
- `error`

### `func (s *SchedulerSnapshotService) GetAccount(ctx context.Context, accountID int64) (*Account, error)`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:142)
- 作用: 获取 `Account` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `*Account`
- `error`

### `func (s *SchedulerSnapshotService) GetGroupByID(ctx context.Context, groupID int64) (*Group, error)`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:164)
- 作用: GetGroupByID 获取分组信息（供调度器使用）
- 源码注释: GetGroupByID 获取分组信息（供调度器使用）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
返回值:
- `*Group`
- `error`

### `func (s *SchedulerSnapshotService) UpdateAccountInCache(ctx context.Context, account *Account) error`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:172)
- 作用: UpdateAccountInCache 立即更新 Redis 中单个账号的数据（用于模型限流后立即生效）
- 源码注释: UpdateAccountInCache 立即更新 Redis 中单个账号的数据（用于模型限流后立即生效）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `error`

### `func (s *SchedulerSnapshotService) runInitialRebuild()`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:179)
- 作用: `SchedulerSnapshotService` 的内部方法 `runInitialRebuild`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *SchedulerSnapshotService) runOutboxWorker(interval time.Duration)`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:201)
- 作用: `SchedulerSnapshotService` 的内部方法 `runOutboxWorker`，用于处理该服务职责范围内的子流程。

参数:
- `interval` (`time.Duration`): 参数 `interval`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *SchedulerSnapshotService) runFullRebuildWorker(interval time.Duration)`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:216)
- 作用: `SchedulerSnapshotService` 的内部方法 `runFullRebuildWorker`，用于处理该服务职责范围内的子流程。

参数:
- `interval` (`time.Duration`): 参数 `interval`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *SchedulerSnapshotService) pollOutbox()`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:232)
- 作用: `SchedulerSnapshotService` 的内部方法 `pollOutbox`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *SchedulerSnapshotService) handleOutboxEvent(ctx context.Context, event SchedulerOutboxEvent, seen map[batchSeenKey]struct{}) error`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:288)
- 作用: `SchedulerSnapshotService` 的内部方法 `handleOutboxEvent`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `event` (`SchedulerOutboxEvent`): 参数 `event`，类型 `SchedulerOutboxEvent`，具体语义需要结合调用上下文。
- `seen` (`map[batchSeenKey]struct{}`): 参数 `seen`，类型 `map[batchSeenKey]struct{}`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SchedulerSnapshotService) handleLastUsedEvent(ctx context.Context, payload map[string]any) error`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:307)
- 作用: `SchedulerSnapshotService` 的内部方法 `handleLastUsedEvent`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `payload` (`map[string]any`): 参数 `payload`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SchedulerSnapshotService) handleBulkAccountEvent(ctx context.Context, payload map[string]any, seen map[batchSeenKey]struct{}) error`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:333)
- 作用: `SchedulerSnapshotService` 的内部方法 `handleBulkAccountEvent`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `payload` (`map[string]any`): 参数 `payload`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `seen` (`map[batchSeenKey]struct{}`): 参数 `seen`，类型 `map[batchSeenKey]struct{}`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SchedulerSnapshotService) handleAccountEvent(ctx context.Context, accountID *int64, payload map[string]any, seen map[batchSeenKey]struct{}) error`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:411)
- 作用: `SchedulerSnapshotService` 的内部方法 `handleAccountEvent`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`*int64`): 目标账号 ID。
- `payload` (`map[string]any`): 参数 `payload`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `seen` (`map[batchSeenKey]struct{}`): 参数 `seen`，类型 `map[batchSeenKey]struct{}`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SchedulerSnapshotService) handleGroupEvent(ctx context.Context, groupID *int64, seen map[batchSeenKey]struct{}) error`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:447)
- 作用: `SchedulerSnapshotService` 的内部方法 `handleGroupEvent`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `seen` (`map[batchSeenKey]struct{}`): 参数 `seen`，类型 `map[batchSeenKey]struct{}`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SchedulerSnapshotService) rebuildByAccount(ctx context.Context, account *Account, groupIDs []int64, reason string, seen map[batchSeenKey]struct{}) error`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:455)
- 作用: `SchedulerSnapshotService` 的内部方法 `rebuildByAccount`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `groupIDs` (`[]int64`): `groupIDs` 对应的一组业务 ID。
- `reason` (`string`): 参数 `reason`，类型 `string`，具体语义需要结合调用上下文。
- `seen` (`map[batchSeenKey]struct{}`): 参数 `seen`，类型 `map[batchSeenKey]struct{}`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SchedulerSnapshotService) rebuildByGroupIDs(ctx context.Context, groupIDs []int64, reason string, seen map[batchSeenKey]struct{}) error`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:479)
- 作用: `SchedulerSnapshotService` 的内部方法 `rebuildByGroupIDs`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupIDs` (`[]int64`): `groupIDs` 对应的一组业务 ID。
- `reason` (`string`): 参数 `reason`，类型 `string`，具体语义需要结合调用上下文。
- `seen` (`map[batchSeenKey]struct{}`): 参数 `seen`，类型 `map[batchSeenKey]struct{}`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SchedulerSnapshotService) rebuildBucketsForPlatform(ctx context.Context, platform string, groupIDs []int64, reason string, seen map[batchSeenKey]struct{}) error`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:494)
- 作用: `SchedulerSnapshotService` 的内部方法 `rebuildBucketsForPlatform`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `groupIDs` (`[]int64`): `groupIDs` 对应的一组业务 ID。
- `reason` (`string`): 参数 `reason`，类型 `string`，具体语义需要结合调用上下文。
- `seen` (`map[batchSeenKey]struct{}`): 参数 `seen`，类型 `map[batchSeenKey]struct{}`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SchedulerSnapshotService) rebuildBuckets(ctx context.Context, buckets []SchedulerBucket, reason string) error`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:526)
- 作用: `SchedulerSnapshotService` 的内部方法 `rebuildBuckets`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `buckets` (`[]SchedulerBucket`): 参数 `buckets`，类型 `[]SchedulerBucket`，具体语义需要结合调用上下文。
- `reason` (`string`): 参数 `reason`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SchedulerSnapshotService) rebuildBucket(ctx context.Context, bucket SchedulerBucket, reason string) error`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:536)
- 作用: `SchedulerSnapshotService` 的内部方法 `rebuildBucket`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `bucket` (`SchedulerBucket`): 参数 `bucket`，类型 `SchedulerBucket`，具体语义需要结合调用上下文。
- `reason` (`string`): 参数 `reason`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SchedulerSnapshotService) triggerFullRebuild(reason string) error`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:567)
- 作用: `SchedulerSnapshotService` 的内部方法 `triggerFullRebuild`，用于处理该服务职责范围内的子流程。

参数:
- `reason` (`string`): 参数 `reason`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SchedulerSnapshotService) checkOutboxLag(ctx context.Context, oldest SchedulerOutboxEvent, watermark int64)`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:589)
- 作用: `SchedulerSnapshotService` 的内部方法 `checkOutboxLag`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `oldest` (`SchedulerOutboxEvent`): 参数 `oldest`，类型 `SchedulerOutboxEvent`，具体语义需要结合调用上下文。
- `watermark` (`int64`): 参数 `watermark`，类型 `int64`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *SchedulerSnapshotService) loadAccountsFromDB(ctx context.Context, bucket SchedulerBucket, useMixed bool) ([]Account, error)`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:636)
- 作用: `SchedulerSnapshotService` 的内部方法 `loadAccountsFromDB`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `bucket` (`SchedulerBucket`): 参数 `bucket`，类型 `SchedulerBucket`，具体语义需要结合调用上下文。
- `useMixed` (`bool`): 参数 `useMixed`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `[]Account`
- `error`

### `func (s *SchedulerSnapshotService) bucketFor(groupID *int64, platform string, mode string) SchedulerBucket`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:678)
- 作用: `SchedulerSnapshotService` 的内部方法 `bucketFor`，用于处理该服务职责范围内的子流程。

参数:
- `groupID` (`*int64`): 目标分组 ID。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `SchedulerBucket`

### `func (s *SchedulerSnapshotService) normalizeGroupID(groupID *int64) int64`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:686)
- 作用: `SchedulerSnapshotService` 的内部方法 `normalizeGroupID`，用于处理该服务职责范围内的子流程。

参数:
- `groupID` (`*int64`): 目标分组 ID。
返回值:
- `int64`

### `func (s *SchedulerSnapshotService) normalizeGroupIDs(groupIDs []int64) []int64`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:696)
- 作用: `SchedulerSnapshotService` 的内部方法 `normalizeGroupIDs`，用于处理该服务职责范围内的子流程。

参数:
- `groupIDs` (`[]int64`): `groupIDs` 对应的一组业务 ID。
返回值:
- `[]int64`

### `func (s *SchedulerSnapshotService) resolveMode(platform string, hasForcePlatform bool) string`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:721)
- 作用: `SchedulerSnapshotService` 的内部方法 `resolveMode`，用于处理该服务职责范围内的子流程。

参数:
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `hasForcePlatform` (`bool`): 布尔控制参数 `hasForcePlatform`，用于开关或条件判断。
返回值:
- `string`

### `func (s *SchedulerSnapshotService) guardFallback(ctx context.Context) error`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:731)
- 作用: `SchedulerSnapshotService` 的内部方法 `guardFallback`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `error`

### `func (s *SchedulerSnapshotService) withFallbackTimeout(ctx context.Context) (context.Context, context.CancelFunc)`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:741)
- 作用: `SchedulerSnapshotService` 的内部方法 `withFallbackTimeout`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `context.Context`
- `context.CancelFunc`

### `func (s *SchedulerSnapshotService) isRunModeSimple() bool`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:758)
- 作用: `SchedulerSnapshotService` 的内部方法 `isRunModeSimple`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (s *SchedulerSnapshotService) outboxPollInterval() time.Duration`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:762)
- 作用: `SchedulerSnapshotService` 的内部方法 `outboxPollInterval`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Duration`

### `func (s *SchedulerSnapshotService) fullRebuildInterval() time.Duration`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:773)
- 作用: `SchedulerSnapshotService` 的内部方法 `fullRebuildInterval`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Duration`

### `func (s *SchedulerSnapshotService) defaultBuckets(ctx context.Context) ([]SchedulerBucket, error)`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:784)
- 作用: `SchedulerSnapshotService` 的内部方法 `defaultBuckets`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]SchedulerBucket`
- `error`

