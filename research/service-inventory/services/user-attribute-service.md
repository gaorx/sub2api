# UserAttributeService

- 定义位置: [backend/internal/service/user_attribute_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_attribute_service.go:15)
- 作用: UserAttributeService handles attribute management
- 源码注释: UserAttributeService handles attribute management
- 方法数量: 10

## 相关构造/Provider 函数

### `func NewUserAttributeService(defRepo UserAttributeDefinitionRepository, valueRepo UserAttributeValueRepository) *UserAttributeService`

- 定义位置: [backend/internal/service/user_attribute_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_attribute_service.go:21)
- 作用: NewUserAttributeService creates a new service instance

参数:
- `defRepo` (`UserAttributeDefinitionRepository`): 参数 `defRepo`，类型 `UserAttributeDefinitionRepository`，具体语义需要结合调用上下文。
- `valueRepo` (`UserAttributeValueRepository`): 参数 `valueRepo`，类型 `UserAttributeValueRepository`，具体语义需要结合调用上下文。
返回值:
- `*UserAttributeService`

## 方法清单

### `func (s *UserAttributeService) CreateDefinition(ctx context.Context, input CreateAttributeDefinitionInput) (*UserAttributeDefinition, error)`

- 定义位置: [backend/internal/service/user_attribute_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_attribute_service.go:32)
- 作用: CreateDefinition creates a new attribute definition
- 源码注释: CreateDefinition creates a new attribute definition

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`CreateAttributeDefinitionInput`): 参数 `input`，类型 `CreateAttributeDefinitionInput`，具体语义需要结合调用上下文。
返回值:
- `*UserAttributeDefinition`
- `error`

### `func (s *UserAttributeService) GetDefinition(ctx context.Context, id int64) (*UserAttributeDefinition, error)`

- 定义位置: [backend/internal/service/user_attribute_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_attribute_service.go:71)
- 作用: GetDefinition retrieves a definition by ID
- 源码注释: GetDefinition retrieves a definition by ID

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*UserAttributeDefinition`
- `error`

### `func (s *UserAttributeService) ListDefinitions(ctx context.Context, enabledOnly bool) ([]UserAttributeDefinition, error)`

- 定义位置: [backend/internal/service/user_attribute_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_attribute_service.go:76)
- 作用: ListDefinitions lists all definitions
- 源码注释: ListDefinitions lists all definitions

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `enabledOnly` (`bool`): 布尔控制参数 `enabledOnly`，用于开关或条件判断。
返回值:
- `[]UserAttributeDefinition`
- `error`

### `func (s *UserAttributeService) UpdateDefinition(ctx context.Context, id int64, input UpdateAttributeDefinitionInput) (*UserAttributeDefinition, error)`

- 定义位置: [backend/internal/service/user_attribute_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_attribute_service.go:81)
- 作用: UpdateDefinition updates an existing definition
- 源码注释: UpdateDefinition updates an existing definition

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `input` (`UpdateAttributeDefinitionInput`): 参数 `input`，类型 `UpdateAttributeDefinitionInput`，具体语义需要结合调用上下文。
返回值:
- `*UserAttributeDefinition`
- `error`

### `func (s *UserAttributeService) DeleteDefinition(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/user_attribute_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_attribute_service.go:127)
- 作用: DeleteDefinition soft-deletes a definition and hard-deletes associated values
- 源码注释: DeleteDefinition soft-deletes a definition and hard-deletes associated values

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *UserAttributeService) ReorderDefinitions(ctx context.Context, orders map[int64]int) error`

- 定义位置: [backend/internal/service/user_attribute_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_attribute_service.go:148)
- 作用: ReorderDefinitions updates display order for multiple definitions
- 源码注释: ReorderDefinitions updates display order for multiple definitions

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `orders` (`map[int64]int`): 参数 `orders`，类型 `map[int64]int`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *UserAttributeService) GetUserAttributes(ctx context.Context, userID int64) ([]UserAttributeValue, error)`

- 定义位置: [backend/internal/service/user_attribute_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_attribute_service.go:153)
- 作用: GetUserAttributes retrieves all attribute values for a user
- 源码注释: GetUserAttributes retrieves all attribute values for a user

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `[]UserAttributeValue`
- `error`

### `func (s *UserAttributeService) GetBatchUserAttributes(ctx context.Context, userIDs []int64) (map[int64]map[int64]string, error)`

- 定义位置: [backend/internal/service/user_attribute_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_attribute_service.go:159)
- 作用: GetBatchUserAttributes retrieves attribute values for multiple users Returns a map of userID -> map of attributeID -> value
- 源码注释: GetBatchUserAttributes retrieves attribute values for multiple users Returns a map of userID -> map of attributeID -> value

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userIDs` (`[]int64`): `userIDs` 对应的一组业务 ID。
返回值:
- `map[int64]map[int64]string`
- `error`

### `func (s *UserAttributeService) UpdateUserAttributes(ctx context.Context, userID int64, inputs []UpdateUserAttributeInput) error`

- 定义位置: [backend/internal/service/user_attribute_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_attribute_service.go:177)
- 作用: UpdateUserAttributes batch updates attribute values for a user
- 源码注释: UpdateUserAttributes batch updates attribute values for a user

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `inputs` (`[]UpdateUserAttributeInput`): 参数 `inputs`，类型 `[]UpdateUserAttributeInput`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *UserAttributeService) validateValue(def *UserAttributeDefinition, value string) error`

- 定义位置: [backend/internal/service/user_attribute_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_attribute_service.go:204)
- 作用: validateValue validates a value against its definition
- 源码注释: validateValue validates a value against its definition

参数:
- `def` (`*UserAttributeDefinition`): 参数 `def`，类型 `*UserAttributeDefinition`，具体语义需要结合调用上下文。
- `value` (`string`): 待写入、待解析或待比较的值。
返回值:
- `error`

