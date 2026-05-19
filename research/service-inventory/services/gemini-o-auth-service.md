# GeminiOAuthService

- 定义位置: [backend/internal/service/gemini_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_oauth_service.go:52)
- 作用: 处理 `Gemini O Auth` 相关业务逻辑的服务。
- 方法数量: 10

## 相关构造/Provider 函数

### `func NewGeminiOAuthService(proxyRepo ProxyRepository, oauthClient GeminiOAuthClient, codeAssist GeminiCliCodeAssistClient, driveClient geminicli.DriveClient, cfg *config.Config) *GeminiOAuthService`

- 定义位置: [backend/internal/service/gemini_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_oauth_service.go:66)
- 作用: 构造 `GeminiOAuthService` 实例。

参数:
- `proxyRepo` (`ProxyRepository`): 参数 `proxyRepo`，类型 `ProxyRepository`，具体语义需要结合调用上下文。
- `oauthClient` (`GeminiOAuthClient`): 参数 `oauthClient`，类型 `GeminiOAuthClient`，具体语义需要结合调用上下文。
- `codeAssist` (`GeminiCliCodeAssistClient`): 参数 `codeAssist`，类型 `GeminiCliCodeAssistClient`，具体语义需要结合调用上下文。
- `driveClient` (`geminicli.DriveClient`): 参数 `driveClient`，类型 `geminicli.DriveClient`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*GeminiOAuthService`

## 方法清单

### `func (s *GeminiOAuthService) GetOAuthConfig() *GeminiOAuthCapabilities`

- 定义位置: [backend/internal/service/gemini_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_oauth_service.go:83)
- 作用: 获取 `OAuthConfig` 相关数据或状态。

参数:
- 无参数。
返回值:
- `*GeminiOAuthCapabilities`

### `func (s *GeminiOAuthService) GenerateAuthURL(ctx context.Context, proxyID *int64, redirectURI, projectID, oauthType, tierID string) (*GeminiAuthURLResult, error)`

- 定义位置: [backend/internal/service/gemini_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_oauth_service.go:101)
- 作用: 生成 `AuthURL` 所需的标识、内容或衍生结果。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `proxyID` (`*int64`): 目标代理 ID。
- `redirectURI` (`string`): 参数 `redirectURI`，类型 `string`，具体语义需要结合调用上下文。
- `projectID` (`string`): `projectID` 对应的业务 ID。
- `oauthType` (`string`): 参数 `oauthType`，类型 `string`，具体语义需要结合调用上下文。
- `tierID` (`string`): `tierID` 对应的业务 ID。
返回值:
- `*GeminiAuthURLResult`
- `error`

### `func (s *GeminiOAuthService) FetchGoogleOneTier(ctx context.Context, accessToken, proxyURL string) (string, *geminicli.DriveStorageInfo, error)`

- 定义位置: [backend/internal/service/gemini_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_oauth_service.go:363)
- 作用: FetchGoogleOneTier fetches Google One tier from Drive API. Note: LoadCodeAssist API is NOT called for Google One accounts because: 1. It's designed for GCP IAM (enterprise), not personal Google accounts 2. Personal accounts will get 403/404 from cloudaicompanion.googleapis.com 3. Google consumer (Google One) and enterprise (GCP) systems are physically isolated
- 源码注释: FetchGoogleOneTier fetches Google One tier from Drive API. Note: LoadCodeAssist API is NOT called for Google One accounts because: 1. It's designed for GCP IAM (enterprise), not personal Google accounts 2. Personal accounts will get 403/404 from cloudaicompanion.googleapis.com 3. Google consumer (Google One) and enterprise (GCP) systems are physically isolated

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accessToken` (`string`): 上游访问令牌。
- `proxyURL` (`string`): 参数 `proxyURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `*geminicli.DriveStorageInfo`
- `error`

### `func (s *GeminiOAuthService) RefreshAccountGoogleOneTier(ctx context.Context, account *Account) (tierID string, extra map[string]any, credentials map[string]any, err error)`

- 定义位置: [backend/internal/service/gemini_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_oauth_service.go:392)
- 作用: RefreshAccountGoogleOneTier 刷新单个账号的 Google One Tier
- 源码注释: RefreshAccountGoogleOneTier 刷新单个账号的 Google One Tier

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `tierID string`
- `extra map[string]any`
- `credentials map[string]any`
- `err error`

### `func (s *GeminiOAuthService) ExchangeCode(ctx context.Context, input *GeminiExchangeCodeInput) (*GeminiTokenInfo, error)`

- 定义位置: [backend/internal/service/gemini_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_oauth_service.go:445)
- 作用: `GeminiOAuthService` 的内部方法 `ExchangeCode`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*GeminiExchangeCodeInput`): 参数 `input`，类型 `*GeminiExchangeCodeInput`，具体语义需要结合调用上下文。
返回值:
- `*GeminiTokenInfo`
- `error`

### `func (s *GeminiOAuthService) RefreshToken(ctx context.Context, oauthType, refreshToken, proxyURL string) (*GeminiTokenInfo, error)`

- 定义位置: [backend/internal/service/gemini_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_oauth_service.go:675)
- 作用: 刷新 `Token` 的缓存、会话或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `oauthType` (`string`): 参数 `oauthType`，类型 `string`，具体语义需要结合调用上下文。
- `refreshToken` (`string`): 上游刷新令牌。
- `proxyURL` (`string`): 参数 `proxyURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*GeminiTokenInfo`
- `error`

### `func (s *GeminiOAuthService) RefreshAccountToken(ctx context.Context, account *Account) (*GeminiTokenInfo, error)`

- 定义位置: [backend/internal/service/gemini_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_oauth_service.go:733)
- 作用: 刷新 `AccountToken` 的缓存、会话或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `*GeminiTokenInfo`
- `error`

### `func (s *GeminiOAuthService) BuildAccountCredentials(tokenInfo *GeminiTokenInfo) map[string]any`

- 定义位置: [backend/internal/service/gemini_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_oauth_service.go:879)
- 作用: 构建 `AccountCredentials` 所需的数据结构、请求或中间结果。

参数:
- `tokenInfo` (`*GeminiTokenInfo`): 参数 `tokenInfo`，类型 `*GeminiTokenInfo`，具体语义需要结合调用上下文。
返回值:
- `map[string]any`

### `func (s *GeminiOAuthService) Stop()`

- 定义位置: [backend/internal/service/gemini_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_oauth_service.go:918)
- 作用: 停止该服务的后台循环、调度器或运行状态。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *GeminiOAuthService) fetchProjectID(ctx context.Context, accessToken, proxyURL string) (string, string, error)`

- 定义位置: [backend/internal/service/gemini_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_oauth_service.go:922)
- 作用: `GeminiOAuthService` 的内部方法 `fetchProjectID`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accessToken` (`string`): 上游访问令牌。
- `proxyURL` (`string`): 参数 `proxyURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `string`
- `error`

