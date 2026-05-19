# TLSFingerprintProfileService

- 定义位置: [backend/internal/service/tls_fingerprint_profile_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/tls_fingerprint_profile_service.go:33)
- 作用: TLSFingerprintProfileService TLS 指纹模板管理服务
- 源码注释: TLSFingerprintProfileService TLS 指纹模板管理服务
- 方法数量: 13

## 相关构造/Provider 函数

### `func NewTLSFingerprintProfileService(repo TLSFingerprintProfileRepository, cache TLSFingerprintProfileCache) *TLSFingerprintProfileService`

- 定义位置: [backend/internal/service/tls_fingerprint_profile_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/tls_fingerprint_profile_service.go:43)
- 作用: NewTLSFingerprintProfileService 创建 TLS 指纹模板服务

参数:
- `repo` (`TLSFingerprintProfileRepository`): 参数 `repo`，类型 `TLSFingerprintProfileRepository`，具体语义需要结合调用上下文。
- `cache` (`TLSFingerprintProfileCache`): 参数 `cache`，类型 `TLSFingerprintProfileCache`，具体语义需要结合调用上下文。
返回值:
- `*TLSFingerprintProfileService`

## 方法清单

### `func (s *TLSFingerprintProfileService) List(ctx context.Context) ([]*model.TLSFingerprintProfile, error)`

- 定义位置: [backend/internal/service/tls_fingerprint_profile_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/tls_fingerprint_profile_service.go:75)
- 作用: List 获取所有模板
- 源码注释: List 获取所有模板

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]*model.TLSFingerprintProfile`
- `error`

### `func (s *TLSFingerprintProfileService) GetByID(ctx context.Context, id int64) (*model.TLSFingerprintProfile, error)`

- 定义位置: [backend/internal/service/tls_fingerprint_profile_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/tls_fingerprint_profile_service.go:80)
- 作用: GetByID 根据 ID 获取模板
- 源码注释: GetByID 根据 ID 获取模板

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*model.TLSFingerprintProfile`
- `error`

### `func (s *TLSFingerprintProfileService) Create(ctx context.Context, profile *model.TLSFingerprintProfile) (*model.TLSFingerprintProfile, error)`

- 定义位置: [backend/internal/service/tls_fingerprint_profile_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/tls_fingerprint_profile_service.go:85)
- 作用: Create 创建模板
- 源码注释: Create 创建模板

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `profile` (`*model.TLSFingerprintProfile`): 参数 `profile`，类型 `*model.TLSFingerprintProfile`，具体语义需要结合调用上下文。
返回值:
- `*model.TLSFingerprintProfile`
- `error`

### `func (s *TLSFingerprintProfileService) Update(ctx context.Context, profile *model.TLSFingerprintProfile) (*model.TLSFingerprintProfile, error)`

- 定义位置: [backend/internal/service/tls_fingerprint_profile_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/tls_fingerprint_profile_service.go:103)
- 作用: Update 更新模板
- 源码注释: Update 更新模板

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `profile` (`*model.TLSFingerprintProfile`): 参数 `profile`，类型 `*model.TLSFingerprintProfile`，具体语义需要结合调用上下文。
返回值:
- `*model.TLSFingerprintProfile`
- `error`

### `func (s *TLSFingerprintProfileService) Delete(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/tls_fingerprint_profile_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/tls_fingerprint_profile_service.go:121)
- 作用: Delete 删除模板
- 源码注释: Delete 删除模板

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *TLSFingerprintProfileService) GetProfileByID(id int64) *tlsfingerprint.Profile`

- 定义位置: [backend/internal/service/tls_fingerprint_profile_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/tls_fingerprint_profile_service.go:137)
- 作用: GetProfileByID 根据 ID 从本地缓存获取 Profile（用于 DoWithTLS 热路径） 返回 nil 表示未找到，调用方应 fallback 到内置默认 Profile
- 源码注释: GetProfileByID 根据 ID 从本地缓存获取 Profile（用于 DoWithTLS 热路径） 返回 nil 表示未找到，调用方应 fallback 到内置默认 Profile

参数:
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*tlsfingerprint.Profile`

### `func (s *TLSFingerprintProfileService) getRandomProfile() *tlsfingerprint.Profile`

- 定义位置: [backend/internal/service/tls_fingerprint_profile_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/tls_fingerprint_profile_service.go:149)
- 作用: getRandomProfile 从本地缓存中随机选择一个 Profile
- 源码注释: getRandomProfile 从本地缓存中随机选择一个 Profile

参数:
- 无参数。
返回值:
- `*tlsfingerprint.Profile`

### `func (s *TLSFingerprintProfileService) ResolveTLSProfile(account *Account) *tlsfingerprint.Profile`

- 定义位置: [backend/internal/service/tls_fingerprint_profile_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/tls_fingerprint_profile_service.go:177)
- 作用: ResolveTLSProfile 根据 Account 的配置解析出运行时 TLS Profile 逻辑： 1. 未启用 TLS 指纹 → 返回 nil（不伪装） 2. 启用 + 绑定了 profile_id → 从缓存查找对应 profile 3. 启用 + 未绑定或找不到 → 返回空 Profile（使用代码内置默认值）
- 源码注释: ResolveTLSProfile 根据 Account 的配置解析出运行时 TLS Profile 逻辑： 1. 未启用 TLS 指纹 → 返回 nil（不伪装） 2. 启用 + 绑定了 profile_id → 从缓存查找对应 profile 3. 启用 + 未绑定或找不到 → 返回空 Profile（使用代码内置默认值）

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `*tlsfingerprint.Profile`

### `func (s *TLSFingerprintProfileService) refreshLocalCache(ctx context.Context) error`

- 定义位置: [backend/internal/service/tls_fingerprint_profile_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/tls_fingerprint_profile_service.go:199)
- 作用: `TLSFingerprintProfileService` 的内部方法 `refreshLocalCache`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `error`

### `func (s *TLSFingerprintProfileService) reloadFromDB(ctx context.Context) error`

- 定义位置: [backend/internal/service/tls_fingerprint_profile_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/tls_fingerprint_profile_service.go:209)
- 作用: `TLSFingerprintProfileService` 的内部方法 `reloadFromDB`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `error`

### `func (s *TLSFingerprintProfileService) setLocalCache(profiles []*model.TLSFingerprintProfile)`

- 定义位置: [backend/internal/service/tls_fingerprint_profile_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/tls_fingerprint_profile_service.go:225)
- 作用: `TLSFingerprintProfileService` 的内部方法 `setLocalCache`，用于处理该服务职责范围内的子流程。

参数:
- `profiles` (`[]*model.TLSFingerprintProfile`): 参数 `profiles`，类型 `[]*model.TLSFingerprintProfile`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *TLSFingerprintProfileService) newCacheRefreshContext() (context.Context, context.CancelFunc)`

- 定义位置: [backend/internal/service/tls_fingerprint_profile_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/tls_fingerprint_profile_service.go:236)
- 作用: `TLSFingerprintProfileService` 的内部方法 `newCacheRefreshContext`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `context.Context`
- `context.CancelFunc`

### `func (s *TLSFingerprintProfileService) invalidateAndNotify(ctx context.Context)`

- 定义位置: [backend/internal/service/tls_fingerprint_profile_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/tls_fingerprint_profile_service.go:240)
- 作用: `TLSFingerprintProfileService` 的内部方法 `invalidateAndNotify`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- 无返回值。

