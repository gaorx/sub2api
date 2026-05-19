# TokenRefreshService

- 定义位置: [backend/internal/service/token_refresh_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresh_service.go:20)
- 作用: TokenRefreshService OAuth token自动刷新服务 定期检查并刷新即将过期的token
- 源码注释: TokenRefreshService OAuth token自动刷新服务 定期检查并刷新即将过期的token
- 方法数量: 12

## 相关构造/Provider 函数

### `func NewTokenRefreshService(accountRepo AccountRepository, oauthService *OAuthService, openaiOAuthService *OpenAIOAuthService, geminiOAuthService *GeminiOAuthService, antigravityOAuthService *AntigravityOAuthService, cacheInvalidator TokenCacheInvalidator, schedulerCache SchedulerCache, cfg *config.Config, tempUnschedCache TempUnschedCache) *TokenRefreshService`

- 定义位置: [backend/internal/service/token_refresh_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresh_service.go:41)
- 作用: NewTokenRefreshService 创建token刷新服务

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `oauthService` (`*OAuthService`): 参数 `oauthService`，类型 `*OAuthService`，具体语义需要结合调用上下文。
- `openaiOAuthService` (`*OpenAIOAuthService`): 参数 `openaiOAuthService`，类型 `*OpenAIOAuthService`，具体语义需要结合调用上下文。
- `geminiOAuthService` (`*GeminiOAuthService`): 参数 `geminiOAuthService`，类型 `*GeminiOAuthService`，具体语义需要结合调用上下文。
- `antigravityOAuthService` (`*AntigravityOAuthService`): 参数 `antigravityOAuthService`，类型 `*AntigravityOAuthService`，具体语义需要结合调用上下文。
- `cacheInvalidator` (`TokenCacheInvalidator`): 参数 `cacheInvalidator`，类型 `TokenCacheInvalidator`，具体语义需要结合调用上下文。
- `schedulerCache` (`SchedulerCache`): 参数 `schedulerCache`，类型 `SchedulerCache`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `tempUnschedCache` (`TempUnschedCache`): 参数 `tempUnschedCache`，类型 `TempUnschedCache`，具体语义需要结合调用上下文。
返回值:
- `*TokenRefreshService`

### `func ProvideTokenRefreshService(accountRepo AccountRepository, oauthService *OAuthService, openaiOAuthService *OpenAIOAuthService, geminiOAuthService *GeminiOAuthService, antigravityOAuthService *AntigravityOAuthService, cacheInvalidator TokenCacheInvalidator, schedulerCache SchedulerCache, cfg *config.Config, tempUnschedCache TempUnschedCache, privacyClientFactory PrivacyClientFactory, proxyRepo ProxyRepository, refreshAPI *OAuthRefreshAPI) *TokenRefreshService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:49)
- 作用: ProvideTokenRefreshService creates and starts TokenRefreshService

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `oauthService` (`*OAuthService`): 参数 `oauthService`，类型 `*OAuthService`，具体语义需要结合调用上下文。
- `openaiOAuthService` (`*OpenAIOAuthService`): 参数 `openaiOAuthService`，类型 `*OpenAIOAuthService`，具体语义需要结合调用上下文。
- `geminiOAuthService` (`*GeminiOAuthService`): 参数 `geminiOAuthService`，类型 `*GeminiOAuthService`，具体语义需要结合调用上下文。
- `antigravityOAuthService` (`*AntigravityOAuthService`): 参数 `antigravityOAuthService`，类型 `*AntigravityOAuthService`，具体语义需要结合调用上下文。
- `cacheInvalidator` (`TokenCacheInvalidator`): 参数 `cacheInvalidator`，类型 `TokenCacheInvalidator`，具体语义需要结合调用上下文。
- `schedulerCache` (`SchedulerCache`): 参数 `schedulerCache`，类型 `SchedulerCache`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `tempUnschedCache` (`TempUnschedCache`): 参数 `tempUnschedCache`，类型 `TempUnschedCache`，具体语义需要结合调用上下文。
- `privacyClientFactory` (`PrivacyClientFactory`): 参数 `privacyClientFactory`，类型 `PrivacyClientFactory`，具体语义需要结合调用上下文。
- `proxyRepo` (`ProxyRepository`): 参数 `proxyRepo`，类型 `ProxyRepository`，具体语义需要结合调用上下文。
- `refreshAPI` (`*OAuthRefreshAPI`): 参数 `refreshAPI`，类型 `*OAuthRefreshAPI`，具体语义需要结合调用上下文。
返回值:
- `*TokenRefreshService`

## 方法清单

### `func (s *TokenRefreshService) SetPrivacyDeps(factory PrivacyClientFactory, proxyRepo ProxyRepository)`

- 定义位置: [backend/internal/service/token_refresh_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresh_service.go:88)
- 作用: SetPrivacyDeps 注入 OpenAI privacy opt-out 所需依赖
- 源码注释: SetPrivacyDeps 注入 OpenAI privacy opt-out 所需依赖

参数:
- `factory` (`PrivacyClientFactory`): 参数 `factory`，类型 `PrivacyClientFactory`，具体语义需要结合调用上下文。
- `proxyRepo` (`ProxyRepository`): 参数 `proxyRepo`，类型 `ProxyRepository`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *TokenRefreshService) SetRefreshAPI(api *OAuthRefreshAPI)`

- 定义位置: [backend/internal/service/token_refresh_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresh_service.go:94)
- 作用: SetRefreshAPI 注入统一的 OAuth 刷新 API
- 源码注释: SetRefreshAPI 注入统一的 OAuth 刷新 API

参数:
- `api` (`*OAuthRefreshAPI`): 参数 `api`，类型 `*OAuthRefreshAPI`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *TokenRefreshService) SetRefreshPolicy(policy BackgroundRefreshPolicy)`

- 定义位置: [backend/internal/service/token_refresh_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresh_service.go:99)
- 作用: SetRefreshPolicy 注入后台刷新调用侧策略（用于显式化平台/场景差异行为）。
- 源码注释: SetRefreshPolicy 注入后台刷新调用侧策略（用于显式化平台/场景差异行为）。

参数:
- `policy` (`BackgroundRefreshPolicy`): 参数 `policy`，类型 `BackgroundRefreshPolicy`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *TokenRefreshService) Start()`

- 定义位置: [backend/internal/service/token_refresh_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresh_service.go:104)
- 作用: Start 启动后台刷新服务
- 源码注释: Start 启动后台刷新服务

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *TokenRefreshService) Stop()`

- 定义位置: [backend/internal/service/token_refresh_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresh_service.go:120)
- 作用: Stop 停止刷新服务（可安全多次调用）
- 源码注释: Stop 停止刷新服务（可安全多次调用）

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *TokenRefreshService) refreshLoop()`

- 定义位置: [backend/internal/service/token_refresh_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresh_service.go:129)
- 作用: refreshLoop 刷新循环
- 源码注释: refreshLoop 刷新循环

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *TokenRefreshService) processRefresh()`

- 定义位置: [backend/internal/service/token_refresh_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresh_service.go:155)
- 作用: processRefresh 执行一次刷新检查
- 源码注释: processRefresh 执行一次刷新检查

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *TokenRefreshService) listActiveAccounts(ctx context.Context) ([]Account, error)`

- 定义位置: [backend/internal/service/token_refresh_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresh_service.go:241)
- 作用: listActiveAccounts 获取所有active状态的账号 使用ListActive确保刷新所有活跃账号的token（包括临时禁用的）
- 源码注释: listActiveAccounts 获取所有active状态的账号 使用ListActive确保刷新所有活跃账号的token（包括临时禁用的）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]Account`
- `error`

### `func (s *TokenRefreshService) refreshWithRetry(ctx context.Context, account *Account, refresher TokenRefresher, executor OAuthRefreshExecutor, refreshWindow time.Duration) error`

- 定义位置: [backend/internal/service/token_refresh_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresh_service.go:246)
- 作用: refreshWithRetry 带重试的刷新
- 源码注释: refreshWithRetry 带重试的刷新

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `refresher` (`TokenRefresher`): 参数 `refresher`，类型 `TokenRefresher`，具体语义需要结合调用上下文。
- `executor` (`OAuthRefreshExecutor`): 参数 `executor`，类型 `OAuthRefreshExecutor`，具体语义需要结合调用上下文。
- `refreshWindow` (`time.Duration`): 参数 `refreshWindow`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *TokenRefreshService) postRefreshActions(ctx context.Context, account *Account)`

- 定义位置: [backend/internal/service/token_refresh_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresh_service.go:346)
- 作用: postRefreshActions 刷新成功后的后续动作（清除错误状态、缓存失效、调度器同步等）
- 源码注释: postRefreshActions 刷新成功后的后续动作（清除错误状态、缓存失效、调度器同步等）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- 无返回值。

### `func (s *TokenRefreshService) ensureOpenAIPrivacy(ctx context.Context, account *Account)`

- 定义位置: [backend/internal/service/token_refresh_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresh_service.go:437)
- 作用: ensureOpenAIPrivacy 检查 OpenAI OAuth 账号是否已设置 privacy_mode， 未设置则调用 disableOpenAITraining 并持久化结果到 Extra。
- 源码注释: ensureOpenAIPrivacy 检查 OpenAI OAuth 账号是否已设置 privacy_mode， 未设置则调用 disableOpenAITraining 并持久化结果到 Extra。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- 无返回值。

### `func (s *TokenRefreshService) ensureAntigravityPrivacy(ctx context.Context, account *Account)`

- 定义位置: [backend/internal/service/token_refresh_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresh_service.go:481)
- 作用: ensureAntigravityPrivacy 后台刷新中检查 Antigravity OAuth 账号隐私状态。 仅当 privacy_mode 已成功设置（"privacy_set"）时跳过； 未设置或之前失败（"privacy_set_failed"）均会重试。
- 源码注释: ensureAntigravityPrivacy 后台刷新中检查 Antigravity OAuth 账号隐私状态。 仅当 privacy_mode 已成功设置（"privacy_set"）时跳过； 未设置或之前失败（"privacy_set_failed"）均会重试。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- 无返回值。

