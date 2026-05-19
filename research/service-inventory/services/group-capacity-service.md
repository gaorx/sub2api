# GroupCapacityService

- 定义位置: [backend/internal/service/group_capacity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/group_capacity_service.go:20)
- 作用: GroupCapacityService aggregates per-group capacity from runtime data.
- 源码注释: GroupCapacityService aggregates per-group capacity from runtime data.
- 方法数量: 2

## 相关构造/Provider 函数

### `func NewGroupCapacityService(accountRepo AccountRepository, groupRepo GroupRepository, concurrencyService *ConcurrencyService, sessionLimitCache SessionLimitCache, rpmCache RPMCache) *GroupCapacityService`

- 定义位置: [backend/internal/service/group_capacity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/group_capacity_service.go:29)
- 作用: NewGroupCapacityService creates a new GroupCapacityService.

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
- `concurrencyService` (`*ConcurrencyService`): 参数 `concurrencyService`，类型 `*ConcurrencyService`，具体语义需要结合调用上下文。
- `sessionLimitCache` (`SessionLimitCache`): 参数 `sessionLimitCache`，类型 `SessionLimitCache`，具体语义需要结合调用上下文。
- `rpmCache` (`RPMCache`): 参数 `rpmCache`，类型 `RPMCache`，具体语义需要结合调用上下文。
返回值:
- `*GroupCapacityService`

## 方法清单

### `func (s *GroupCapacityService) GetAllGroupCapacity(ctx context.Context) ([]GroupCapacitySummary, error)`

- 定义位置: [backend/internal/service/group_capacity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/group_capacity_service.go:46)
- 作用: GetAllGroupCapacity returns capacity summary for all active groups.
- 源码注释: GetAllGroupCapacity returns capacity summary for all active groups.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]GroupCapacitySummary`
- `error`

### `func (s *GroupCapacityService) getGroupCapacity(ctx context.Context, groupID int64) (GroupCapacitySummary, error)`

- 定义位置: [backend/internal/service/group_capacity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/group_capacity_service.go:65)
- 作用: `GroupCapacityService` 的内部方法 `getGroupCapacity`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
返回值:
- `GroupCapacitySummary`
- `error`

