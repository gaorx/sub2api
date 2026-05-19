# AccountService

- 定义位置: [backend/internal/service/account_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_service.go:126)
- 作用: AccountService 账号管理服务
- 源码注释: AccountService 账号管理服务
- 方法数量: 12

## 相关构造/Provider 函数

### `func NewAccountService(accountRepo AccountRepository, groupRepo GroupRepository) *AccountService`

- 定义位置: [backend/internal/service/account_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_service.go:136)
- 作用: NewAccountService 创建账号服务实例

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
返回值:
- `*AccountService`

## 方法清单

### `func (s *AccountService) Create(ctx context.Context, req CreateAccountRequest) (*Account, error)`

- 定义位置: [backend/internal/service/account_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_service.go:144)
- 作用: Create 创建账号
- 源码注释: Create 创建账号

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`CreateAccountRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*Account`
- `error`

### `func (s *AccountService) GetByID(ctx context.Context, id int64) (*Account, error)`

- 定义位置: [backend/internal/service/account_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_service.go:200)
- 作用: GetByID 根据ID获取账号
- 源码注释: GetByID 根据ID获取账号

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*Account`
- `error`

### `func (s *AccountService) List(ctx context.Context, params pagination.PaginationParams) ([]Account, *pagination.PaginationResult, error)`

- 定义位置: [backend/internal/service/account_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_service.go:209)
- 作用: List 获取账号列表
- 源码注释: List 获取账号列表

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `params` (`pagination.PaginationParams`): 分页、列表或查询参数对象。
返回值:
- `[]Account`
- `*pagination.PaginationResult`
- `error`

### `func (s *AccountService) ListByPlatform(ctx context.Context, platform string) ([]Account, error)`

- 定义位置: [backend/internal/service/account_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_service.go:218)
- 作用: ListByPlatform 根据平台获取账号列表
- 源码注释: ListByPlatform 根据平台获取账号列表

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]Account`
- `error`

### `func (s *AccountService) ListByGroup(ctx context.Context, groupID int64) ([]Account, error)`

- 定义位置: [backend/internal/service/account_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_service.go:227)
- 作用: ListByGroup 根据分组获取账号列表
- 源码注释: ListByGroup 根据分组获取账号列表

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
返回值:
- `[]Account`
- `error`

### `func (s *AccountService) Update(ctx context.Context, id int64, req UpdateAccountRequest) (*Account, error)`

- 定义位置: [backend/internal/service/account_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_service.go:236)
- 作用: Update 更新账号
- 源码注释: Update 更新账号

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `req` (`UpdateAccountRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*Account`
- `error`

### `func (s *AccountService) Delete(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/account_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_service.go:318)
- 作用: Delete 删除账号 优化：使用 ExistsByID 替代 GetByID 进行存在性检查， 避免加载完整账号对象及其关联数据，提升删除操作的性能
- 源码注释: Delete 删除账号 优化：使用 ExistsByID 替代 GetByID 进行存在性检查， 避免加载完整账号对象及其关联数据，提升删除操作的性能

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *AccountService) validateGroupIDsExist(ctx context.Context, groupIDs []int64) error`

- 定义位置: [backend/internal/service/account_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_service.go:336)
- 作用: `AccountService` 的内部方法 `validateGroupIDsExist`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupIDs` (`[]int64`): `groupIDs` 对应的一组业务 ID。
返回值:
- `error`

### `func (s *AccountService) UpdateStatus(ctx context.Context, id int64, status string, errorMessage string) error`

- 定义位置: [backend/internal/service/account_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_service.go:370)
- 作用: UpdateStatus 更新账号状态
- 源码注释: UpdateStatus 更新账号状态

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `status` (`string`): 状态值，通常用于筛选、判断或更新。
- `errorMessage` (`string`): 参数 `errorMessage`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AccountService) UpdateLastUsed(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/account_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_service.go:387)
- 作用: UpdateLastUsed 更新最后使用时间
- 源码注释: UpdateLastUsed 更新最后使用时间

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *AccountService) GetCredential(ctx context.Context, id int64, key string) (string, error)`

- 定义位置: [backend/internal/service/account_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_service.go:395)
- 作用: GetCredential 获取账号凭证（安全访问）
- 源码注释: GetCredential 获取账号凭证（安全访问）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `string`
- `error`

### `func (s *AccountService) TestCredentials(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/account_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_service.go:405)
- 作用: TestCredentials 测试账号凭证是否有效（需要实现具体平台的测试逻辑）
- 源码注释: TestCredentials 测试账号凭证是否有效（需要实现具体平台的测试逻辑）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

