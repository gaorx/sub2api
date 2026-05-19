# APIKeyService

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:195)
- 作用: 处理 `A P I Key` 相关业务逻辑的服务。
- 方法数量: 40

## 相关构造/Provider 函数

### `func NewAPIKeyService(apiKeyRepo APIKeyRepository, userRepo UserRepository, groupRepo GroupRepository, userSubRepo UserSubscriptionRepository, userGroupRateRepo UserGroupRateRepository, cache APIKeyCache, cfg *config.Config) *APIKeyService`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:212)
- 作用: NewAPIKeyService 创建API Key服务实例

参数:
- `apiKeyRepo` (`APIKeyRepository`): 参数 `apiKeyRepo`，类型 `APIKeyRepository`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
- `userSubRepo` (`UserSubscriptionRepository`): 参数 `userSubRepo`，类型 `UserSubscriptionRepository`，具体语义需要结合调用上下文。
- `userGroupRateRepo` (`UserGroupRateRepository`): 参数 `userGroupRateRepo`，类型 `UserGroupRateRepository`，具体语义需要结合调用上下文。
- `cache` (`APIKeyCache`): 参数 `cache`，类型 `APIKeyCache`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*APIKeyService`

### `func ProvideAPIKeyService(apiKeyRepo APIKeyRepository, userRepo UserRepository, groupRepo GroupRepository, userSubRepo UserSubscriptionRepository, userGroupRateRepo UserGroupRateRepository, cache APIKeyCache, cfg *config.Config, billingCacheService *BillingCacheService) *APIKeyService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:417)
- 作用: ProvideAPIKeyService wires APIKeyService and connects rate-limit cache invalidation.

参数:
- `apiKeyRepo` (`APIKeyRepository`): 参数 `apiKeyRepo`，类型 `APIKeyRepository`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
- `userSubRepo` (`UserSubscriptionRepository`): 参数 `userSubRepo`，类型 `UserSubscriptionRepository`，具体语义需要结合调用上下文。
- `userGroupRateRepo` (`UserGroupRateRepository`): 参数 `userGroupRateRepo`，类型 `UserGroupRateRepository`，具体语义需要结合调用上下文。
- `cache` (`APIKeyCache`): 参数 `cache`，类型 `APIKeyCache`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `billingCacheService` (`*BillingCacheService`): 参数 `billingCacheService`，类型 `*BillingCacheService`，具体语义需要结合调用上下文。
返回值:
- `*APIKeyService`

## 方法清单

### `func (s *APIKeyService) initAuthCache(cfg *config.Config)`

- 定义位置: [backend/internal/service/api_key_auth_cache_impl.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_auth_cache_impl.go:77)
- 作用: `APIKeyService` 的内部方法 `initAuthCache`，用于处理该服务职责范围内的子流程。

参数:
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- 无返回值。

### `func (s *APIKeyService) StartAuthCacheInvalidationSubscriber(ctx context.Context)`

- 定义位置: [backend/internal/service/api_key_auth_cache_impl.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_auth_cache_impl.go:95)
- 作用: StartAuthCacheInvalidationSubscriber starts the Pub/Sub subscriber for L1 cache invalidation. This should be called after the service is fully initialized.
- 源码注释: StartAuthCacheInvalidationSubscriber starts the Pub/Sub subscriber for L1 cache invalidation. This should be called after the service is fully initialized.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- 无返回值。

### `func (s *APIKeyService) authCacheKey(key string) string`

- 定义位置: [backend/internal/service/api_key_auth_cache_impl.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_auth_cache_impl.go:107)
- 作用: `APIKeyService` 的内部方法 `authCacheKey`，用于处理该服务职责范围内的子流程。

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `string`

### `func (s *APIKeyService) getAuthCacheEntry(ctx context.Context, cacheKey string) (*APIKeyAuthCacheEntry, bool)`

- 定义位置: [backend/internal/service/api_key_auth_cache_impl.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_auth_cache_impl.go:112)
- 作用: `APIKeyService` 的内部方法 `getAuthCacheEntry`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cacheKey` (`string`): 参数 `cacheKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*APIKeyAuthCacheEntry`
- `bool`

### `func (s *APIKeyService) setAuthCacheL1(cacheKey string, entry *APIKeyAuthCacheEntry)`

- 定义位置: [backend/internal/service/api_key_auth_cache_impl.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_auth_cache_impl.go:131)
- 作用: `APIKeyService` 的内部方法 `setAuthCacheL1`，用于处理该服务职责范围内的子流程。

参数:
- `cacheKey` (`string`): 参数 `cacheKey`，类型 `string`，具体语义需要结合调用上下文。
- `entry` (`*APIKeyAuthCacheEntry`): 参数 `entry`，类型 `*APIKeyAuthCacheEntry`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *APIKeyService) setAuthCacheEntry(ctx context.Context, cacheKey string, entry *APIKeyAuthCacheEntry, ttl time.Duration)`

- 定义位置: [backend/internal/service/api_key_auth_cache_impl.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_auth_cache_impl.go:143)
- 作用: `APIKeyService` 的内部方法 `setAuthCacheEntry`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cacheKey` (`string`): 参数 `cacheKey`，类型 `string`，具体语义需要结合调用上下文。
- `entry` (`*APIKeyAuthCacheEntry`): 参数 `entry`，类型 `*APIKeyAuthCacheEntry`，具体语义需要结合调用上下文。
- `ttl` (`time.Duration`): 缓存、锁或会话的存活时间。
返回值:
- 无返回值。

### `func (s *APIKeyService) deleteAuthCache(ctx context.Context, cacheKey string)`

- 定义位置: [backend/internal/service/api_key_auth_cache_impl.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_auth_cache_impl.go:154)
- 作用: `APIKeyService` 的内部方法 `deleteAuthCache`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cacheKey` (`string`): 参数 `cacheKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *APIKeyService) loadAuthCacheEntry(ctx context.Context, key, cacheKey string) (*APIKeyAuthCacheEntry, error)`

- 定义位置: [backend/internal/service/api_key_auth_cache_impl.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_auth_cache_impl.go:166)
- 作用: `APIKeyService` 的内部方法 `loadAuthCacheEntry`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `key` (`string`): 键名、缓存 key 或映射键。
- `cacheKey` (`string`): 参数 `cacheKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*APIKeyAuthCacheEntry`
- `error`

### `func (s *APIKeyService) applyAuthCacheEntry(key string, entry *APIKeyAuthCacheEntry) (*APIKey, bool, error)`

- 定义位置: [backend/internal/service/api_key_auth_cache_impl.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_auth_cache_impl.go:188)
- 作用: `APIKeyService` 的内部方法 `applyAuthCacheEntry`，用于处理该服务职责范围内的子流程。

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
- `entry` (`*APIKeyAuthCacheEntry`): 参数 `entry`，类型 `*APIKeyAuthCacheEntry`，具体语义需要结合调用上下文。
返回值:
- `*APIKey`
- `bool`
- `error`

### `func (s *APIKeyService) snapshotFromAPIKey(ctx context.Context, apiKey *APIKey) *APIKeyAuthSnapshot`

- 定义位置: [backend/internal/service/api_key_auth_cache_impl.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_auth_cache_impl.go:204)
- 作用: `APIKeyService` 的内部方法 `snapshotFromAPIKey`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `apiKey` (`*APIKey`): API Key 对象。
返回值:
- `*APIKeyAuthSnapshot`

### `func (s *APIKeyService) snapshotToAPIKey(key string, snapshot *APIKeyAuthSnapshot) *APIKey`

- 定义位置: [backend/internal/service/api_key_auth_cache_impl.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_auth_cache_impl.go:281)
- 作用: `APIKeyService` 的内部方法 `snapshotToAPIKey`，用于处理该服务职责范围内的子流程。

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
- `snapshot` (`*APIKeyAuthSnapshot`): 参数 `snapshot`，类型 `*APIKeyAuthSnapshot`，具体语义需要结合调用上下文。
返回值:
- `*APIKey`

### `func (s *APIKeyService) InvalidateAuthCacheByKey(ctx context.Context, key string)`

- 定义位置: [backend/internal/service/api_key_auth_cache_invalidate.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_auth_cache_invalidate.go:6)
- 作用: InvalidateAuthCacheByKey 清除指定 API Key 的认证缓存
- 源码注释: InvalidateAuthCacheByKey 清除指定 API Key 的认证缓存

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- 无返回值。

### `func (s *APIKeyService) InvalidateAuthCacheByUserID(ctx context.Context, userID int64)`

- 定义位置: [backend/internal/service/api_key_auth_cache_invalidate.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_auth_cache_invalidate.go:15)
- 作用: InvalidateAuthCacheByUserID 清除用户相关的 API Key 认证缓存
- 源码注释: InvalidateAuthCacheByUserID 清除用户相关的 API Key 认证缓存

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- 无返回值。

### `func (s *APIKeyService) InvalidateAuthCacheByGroupID(ctx context.Context, groupID int64)`

- 定义位置: [backend/internal/service/api_key_auth_cache_invalidate.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_auth_cache_invalidate.go:27)
- 作用: InvalidateAuthCacheByGroupID 清除分组相关的 API Key 认证缓存
- 源码注释: InvalidateAuthCacheByGroupID 清除分组相关的 API Key 认证缓存

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
返回值:
- 无返回值。

### `func (s *APIKeyService) deleteAuthCacheByKeys(ctx context.Context, keys []string)`

- 定义位置: [backend/internal/service/api_key_auth_cache_invalidate.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_auth_cache_invalidate.go:38)
- 作用: `APIKeyService` 的内部方法 `deleteAuthCacheByKeys`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `keys` (`[]string`): 参数 `keys`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *APIKeyService) SetRateLimitCacheInvalidator(inv RateLimitCacheInvalidator)`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:236)
- 作用: SetRateLimitCacheInvalidator sets the optional rate limit cache invalidator. Called after construction (e.g. in wire) to avoid circular dependencies.
- 源码注释: SetRateLimitCacheInvalidator sets the optional rate limit cache invalidator. Called after construction (e.g. in wire) to avoid circular dependencies.

参数:
- `inv` (`RateLimitCacheInvalidator`): 参数 `inv`，类型 `RateLimitCacheInvalidator`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *APIKeyService) compileAPIKeyIPRules(apiKey *APIKey)`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:240)
- 作用: `APIKeyService` 的内部方法 `compileAPIKeyIPRules`，用于处理该服务职责范围内的子流程。

参数:
- `apiKey` (`*APIKey`): API Key 对象。
返回值:
- 无返回值。

### `func (s *APIKeyService) GenerateKey() (string, error)`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:249)
- 作用: GenerateKey 生成随机API Key
- 源码注释: GenerateKey 生成随机API Key

参数:
- 无参数。
返回值:
- `string`
- `error`

### `func (s *APIKeyService) ValidateCustomKey(key string) error`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:267)
- 作用: ValidateCustomKey 验证自定义API Key格式
- 源码注释: ValidateCustomKey 验证自定义API Key格式

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `error`

### `func (s *APIKeyService) checkAPIKeyRateLimit(ctx context.Context, userID int64) error`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:288)
- 作用: checkAPIKeyRateLimit 检查用户创建自定义Key的错误次数是否超限
- 源码注释: checkAPIKeyRateLimit 检查用户创建自定义Key的错误次数是否超限

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `error`

### `func (s *APIKeyService) incrementAPIKeyErrorCount(ctx context.Context, userID int64)`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:307)
- 作用: incrementAPIKeyErrorCount 增加用户创建自定义Key的错误计数
- 源码注释: incrementAPIKeyErrorCount 增加用户创建自定义Key的错误计数

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- 无返回值。

### `func (s *APIKeyService) canUserBindGroup(ctx context.Context, user *User, group *Group) bool`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:318)
- 作用: canUserBindGroup 检查用户是否可以绑定指定分组 对于订阅类型分组：检查用户是否有有效订阅 对于标准类型分组：使用原有的 AllowedGroups 和 IsExclusive 逻辑
- 源码注释: canUserBindGroup 检查用户是否可以绑定指定分组 对于订阅类型分组：检查用户是否有有效订阅 对于标准类型分组：使用原有的 AllowedGroups 和 IsExclusive 逻辑

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `user` (`*User`): 用户对象。
- `group` (`*Group`): 分组对象。
返回值:
- `bool`

### `func (s *APIKeyService) Create(ctx context.Context, userID int64, req CreateAPIKeyRequest) (*APIKey, error)`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:329)
- 作用: Create 创建API Key
- 源码注释: Create 创建API Key

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `req` (`CreateAPIKeyRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*APIKey`
- `error`

### `func (s *APIKeyService) List(ctx context.Context, userID int64, params pagination.PaginationParams, filters APIKeyListFilters) ([]APIKey, *pagination.PaginationResult, error)`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:431)
- 作用: List 获取用户的API Key列表
- 源码注释: List 获取用户的API Key列表

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `params` (`pagination.PaginationParams`): 分页、列表或查询参数对象。
- `filters` (`APIKeyListFilters`): 筛选条件。
返回值:
- `[]APIKey`
- `*pagination.PaginationResult`
- `error`

### `func (s *APIKeyService) VerifyOwnership(ctx context.Context, userID int64, apiKeyIDs []int64) ([]int64, error)`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:439)
- 作用: `APIKeyService` 的内部方法 `VerifyOwnership`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `apiKeyIDs` (`[]int64`): `apiKeyIDs` 对应的一组业务 ID。
返回值:
- `[]int64`
- `error`

### `func (s *APIKeyService) GetByID(ctx context.Context, id int64) (*APIKey, error)`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:452)
- 作用: GetByID 根据ID获取API Key
- 源码注释: GetByID 根据ID获取API Key

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*APIKey`
- `error`

### `func (s *APIKeyService) GetByKey(ctx context.Context, key string) (*APIKey, error)`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:462)
- 作用: GetByKey 根据Key字符串获取API Key（用于认证）
- 源码注释: GetByKey 根据Key字符串获取API Key（用于认证）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `*APIKey`
- `error`

### `func (s *APIKeyService) Update(ctx context.Context, id int64, userID int64, req UpdateAPIKeyRequest) (*APIKey, error)`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:514)
- 作用: Update 更新API Key
- 源码注释: Update 更新API Key

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `userID` (`int64`): 目标用户 ID。
- `req` (`UpdateAPIKeyRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*APIKey`
- `error`

### `func (s *APIKeyService) Delete(ctx context.Context, id int64, userID int64) error`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:640)
- 作用: Delete 删除API Key
- 源码注释: Delete 删除API Key

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `error`

### `func (s *APIKeyService) ValidateKey(ctx context.Context, key string) (*APIKey, *User, error)`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:666)
- 作用: ValidateKey 验证API Key是否有效（用于认证中间件）
- 源码注释: ValidateKey 验证API Key是否有效（用于认证中间件）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `*APIKey`
- `*User`
- `error`

### `func (s *APIKeyService) TouchLastUsed(ctx context.Context, keyID int64) error`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:694)
- 作用: TouchLastUsed 通过防抖更新 api_keys.last_used_at，减少高频写放大。 该操作为尽力而为，不应阻塞主请求链路。
- 源码注释: TouchLastUsed 通过防抖更新 api_keys.last_used_at，减少高频写放大。 该操作为尽力而为，不应阻塞主请求链路。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `keyID` (`int64`): `keyID` 对应的业务 ID。
返回值:
- `error`

### `func (s *APIKeyService) IncrementUsage(ctx context.Context, keyID int64) error`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:725)
- 作用: IncrementUsage 增加API Key使用次数（可选：用于统计）
- 源码注释: IncrementUsage 增加API Key使用次数（可选：用于统计）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `keyID` (`int64`): `keyID` 对应的业务 ID。
返回值:
- `error`

### `func (s *APIKeyService) GetAvailableGroups(ctx context.Context, userID int64) ([]Group, error)`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:742)
- 作用: GetAvailableGroups 获取用户有权限绑定的分组列表 返回用户可以选择的分组： - 标准类型分组：公开的（非专属）或用户被明确允许的 - 订阅类型分组：用户有有效订阅的
- 源码注释: GetAvailableGroups 获取用户有权限绑定的分组列表 返回用户可以选择的分组： - 标准类型分组：公开的（非专属）或用户被明确允许的 - 订阅类型分组：用户有有效订阅的

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `[]Group`
- `error`

### `func (s *APIKeyService) canUserBindGroupInternal(user *User, group *Group, subscribedGroupIDs map[int64]bool) bool`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:779)
- 作用: canUserBindGroupInternal 内部方法，检查用户是否可以绑定分组（使用预加载的订阅数据）
- 源码注释: canUserBindGroupInternal 内部方法，检查用户是否可以绑定分组（使用预加载的订阅数据）

参数:
- `user` (`*User`): 用户对象。
- `group` (`*Group`): 分组对象。
- `subscribedGroupIDs` (`map[int64]bool`): `subscribedGroupIDs` 对应的一组业务 ID。
返回值:
- `bool`

### `func (s *APIKeyService) SearchAPIKeys(ctx context.Context, userID int64, keyword string, limit int) ([]APIKey, error)`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:788)
- 作用: `APIKeyService` 的内部方法 `SearchAPIKeys`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `keyword` (`string`): 参数 `keyword`，类型 `string`，具体语义需要结合调用上下文。
- `limit` (`int`): 参数 `limit`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `[]APIKey`
- `error`

### `func (s *APIKeyService) GetUserGroupRates(ctx context.Context, userID int64) (map[int64]float64, error)`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:798)
- 作用: GetUserGroupRates 获取用户的专属分组倍率配置 返回 map[groupID]rateMultiplier
- 源码注释: GetUserGroupRates 获取用户的专属分组倍率配置 返回 map[groupID]rateMultiplier

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `map[int64]float64`
- `error`

### `func (s *APIKeyService) CheckAPIKeyQuotaAndExpiry(apiKey *APIKey) error`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:811)
- 作用: CheckAPIKeyQuotaAndExpiry checks if the API key is valid for use (not expired, quota not exhausted) Returns nil if valid, error if invalid
- 源码注释: CheckAPIKeyQuotaAndExpiry checks if the API key is valid for use (not expired, quota not exhausted) Returns nil if valid, error if invalid

参数:
- `apiKey` (`*APIKey`): API Key 对象。
返回值:
- `error`

### `func (s *APIKeyService) UpdateQuotaUsed(ctx context.Context, apiKeyID int64, cost float64) error`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:827)
- 作用: UpdateQuotaUsed updates the quota_used field after a request Also checks if quota is exhausted and updates status accordingly
- 源码注释: UpdateQuotaUsed updates the quota_used field after a request Also checks if quota is exhausted and updates status accordingly

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `apiKeyID` (`int64`): 目标 API Key 的 ID。
- `cost` (`float64`): 成本、费用或扣费金额。
返回值:
- `error`

### `func (s *APIKeyService) GetRateLimitData(ctx context.Context, id int64) (*APIKeyRateLimitData, error)`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:873)
- 作用: GetRateLimitData returns rate limit usage and window state for an API key.
- 源码注释: GetRateLimitData returns rate limit usage and window state for an API key.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*APIKeyRateLimitData`
- `error`

### `func (s *APIKeyService) UpdateRateLimitUsage(ctx context.Context, apiKeyID int64, cost float64) error`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:878)
- 作用: UpdateRateLimitUsage atomically increments rate limit usage counters in the DB.
- 源码注释: UpdateRateLimitUsage atomically increments rate limit usage counters in the DB.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `apiKeyID` (`int64`): 目标 API Key 的 ID。
- `cost` (`float64`): 成本、费用或扣费金额。
返回值:
- `error`

