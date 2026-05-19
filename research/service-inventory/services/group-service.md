# GroupService

- 定义位置: [backend/internal/service/group_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/group_service.go:70)
- 作用: GroupService 分组管理服务
- 源码注释: GroupService 分组管理服务
- 方法数量: 7

## 相关构造/Provider 函数

### `func NewGroupService(groupRepo GroupRepository, authCacheInvalidator APIKeyAuthCacheInvalidator) *GroupService`

- 定义位置: [backend/internal/service/group_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/group_service.go:76)
- 作用: NewGroupService 创建分组服务实例

参数:
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
- `authCacheInvalidator` (`APIKeyAuthCacheInvalidator`): 参数 `authCacheInvalidator`，类型 `APIKeyAuthCacheInvalidator`，具体语义需要结合调用上下文。
返回值:
- `*GroupService`

## 方法清单

### `func (s *GroupService) Create(ctx context.Context, req CreateGroupRequest) (*Group, error)`

- 定义位置: [backend/internal/service/group_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/group_service.go:84)
- 作用: Create 创建分组
- 源码注释: Create 创建分组

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`CreateGroupRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*Group`
- `error`

### `func (s *GroupService) GetByID(ctx context.Context, id int64) (*Group, error)`

- 定义位置: [backend/internal/service/group_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/group_service.go:123)
- 作用: GetByID 根据ID获取分组
- 源码注释: GetByID 根据ID获取分组

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*Group`
- `error`

### `func (s *GroupService) List(ctx context.Context, params pagination.PaginationParams) ([]Group, *pagination.PaginationResult, error)`

- 定义位置: [backend/internal/service/group_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/group_service.go:132)
- 作用: List 获取分组列表
- 源码注释: List 获取分组列表

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `params` (`pagination.PaginationParams`): 分页、列表或查询参数对象。
返回值:
- `[]Group`
- `*pagination.PaginationResult`
- `error`

### `func (s *GroupService) ListActive(ctx context.Context) ([]Group, error)`

- 定义位置: [backend/internal/service/group_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/group_service.go:141)
- 作用: ListActive 获取活跃分组列表
- 源码注释: ListActive 获取活跃分组列表

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]Group`
- `error`

### `func (s *GroupService) Update(ctx context.Context, id int64, req UpdateGroupRequest) (*Group, error)`

- 定义位置: [backend/internal/service/group_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/group_service.go:150)
- 作用: Update 更新分组
- 源码注释: Update 更新分组

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `req` (`UpdateGroupRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*Group`
- `error`

### `func (s *GroupService) Delete(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/group_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/group_service.go:208)
- 作用: Delete 删除分组
- 源码注释: Delete 删除分组

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *GroupService) GetStats(ctx context.Context, id int64) (map[string]any, error)`

- 定义位置: [backend/internal/service/group_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/group_service.go:226)
- 作用: GetStats 获取分组统计信息
- 源码注释: GetStats 获取分组统计信息

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `map[string]any`
- `error`

