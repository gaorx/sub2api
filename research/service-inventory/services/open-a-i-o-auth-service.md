# OpenAIOAuthService

- 定义位置: [backend/internal/service/openai_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_oauth_service.go:16)
- 作用: OpenAIOAuthService handles OpenAI OAuth authentication flows
- 源码注释: OpenAIOAuthService handles OpenAI OAuth authentication flows
- 方法数量: 9

## 相关构造/Provider 函数

### `func NewOpenAIOAuthService(proxyRepo ProxyRepository, oauthClient OpenAIOAuthClient) *OpenAIOAuthService`

- 定义位置: [backend/internal/service/openai_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_oauth_service.go:24)
- 作用: NewOpenAIOAuthService creates a new OpenAI OAuth service

参数:
- `proxyRepo` (`ProxyRepository`): 参数 `proxyRepo`，类型 `ProxyRepository`，具体语义需要结合调用上下文。
- `oauthClient` (`OpenAIOAuthClient`): 参数 `oauthClient`，类型 `OpenAIOAuthClient`，具体语义需要结合调用上下文。
返回值:
- `*OpenAIOAuthService`

## 方法清单

### `func (s *OpenAIOAuthService) SetPrivacyClientFactory(factory PrivacyClientFactory)`

- 定义位置: [backend/internal/service/openai_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_oauth_service.go:34)
- 作用: SetPrivacyClientFactory 注入 ImpersonateChrome 客户端工厂， 用于调用 chatgpt.com/backend-api 获取账号信息（plan_type 等）。
- 源码注释: SetPrivacyClientFactory 注入 ImpersonateChrome 客户端工厂， 用于调用 chatgpt.com/backend-api 获取账号信息（plan_type 等）。

参数:
- `factory` (`PrivacyClientFactory`): 参数 `factory`，类型 `PrivacyClientFactory`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *OpenAIOAuthService) GenerateAuthURL(ctx context.Context, proxyID *int64, redirectURI, platform string) (*OpenAIAuthURLResult, error)`

- 定义位置: [backend/internal/service/openai_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_oauth_service.go:45)
- 作用: GenerateAuthURL generates an OpenAI OAuth authorization URL
- 源码注释: GenerateAuthURL generates an OpenAI OAuth authorization URL

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `proxyID` (`*int64`): 目标代理 ID。
- `redirectURI` (`string`): 参数 `redirectURI`，类型 `string`，具体语义需要结合调用上下文。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*OpenAIAuthURLResult`
- `error`

### `func (s *OpenAIOAuthService) ExchangeCode(ctx context.Context, input *OpenAIExchangeCodeInput) (*OpenAITokenInfo, error)`

- 定义位置: [backend/internal/service/openai_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_oauth_service.go:131)
- 作用: ExchangeCode exchanges authorization code for tokens
- 源码注释: ExchangeCode exchanges authorization code for tokens

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*OpenAIExchangeCodeInput`): 参数 `input`，类型 `*OpenAIExchangeCodeInput`，具体语义需要结合调用上下文。
返回值:
- `*OpenAITokenInfo`
- `error`

### `func (s *OpenAIOAuthService) RefreshToken(ctx context.Context, refreshToken string, proxyURL string) (*OpenAITokenInfo, error)`

- 定义位置: [backend/internal/service/openai_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_oauth_service.go:209)
- 作用: RefreshToken refreshes an OpenAI OAuth token
- 源码注释: RefreshToken refreshes an OpenAI OAuth token

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `refreshToken` (`string`): 上游刷新令牌。
- `proxyURL` (`string`): 参数 `proxyURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*OpenAITokenInfo`
- `error`

### `func (s *OpenAIOAuthService) RefreshTokenWithClientID(ctx context.Context, refreshToken string, proxyURL string, clientID string) (*OpenAITokenInfo, error)`

- 定义位置: [backend/internal/service/openai_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_oauth_service.go:214)
- 作用: RefreshTokenWithClientID refreshes an OpenAI OAuth token with optional client_id.
- 源码注释: RefreshTokenWithClientID refreshes an OpenAI OAuth token with optional client_id.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `refreshToken` (`string`): 上游刷新令牌。
- `proxyURL` (`string`): 参数 `proxyURL`，类型 `string`，具体语义需要结合调用上下文。
- `clientID` (`string`): `clientID` 对应的业务 ID。
返回值:
- `*OpenAITokenInfo`
- `error`

### `func (s *OpenAIOAuthService) enrichTokenInfo(ctx context.Context, tokenInfo *OpenAITokenInfo, proxyURL string)`

- 定义位置: [backend/internal/service/openai_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_oauth_service.go:258)
- 作用: enrichTokenInfo 通过 ChatGPT backend-api 补全 tokenInfo 并设置隐私（best-effort）。 从 accounts/check 获取最新 plan_type、subscription_expires_at、email， 然后尝试关闭训练数据共享。适用于所有获取/刷新 token 的路径。
- 源码注释: enrichTokenInfo 通过 ChatGPT backend-api 补全 tokenInfo 并设置隐私（best-effort）。 从 accounts/check 获取最新 plan_type、subscription_expires_at、email， 然后尝试关闭训练数据共享。适用于所有获取/刷新 token 的路径。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `tokenInfo` (`*OpenAITokenInfo`): 参数 `tokenInfo`，类型 `*OpenAITokenInfo`，具体语义需要结合调用上下文。
- `proxyURL` (`string`): 参数 `proxyURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *OpenAIOAuthService) RefreshAccountToken(ctx context.Context, account *Account) (*OpenAITokenInfo, error)`

- 定义位置: [backend/internal/service/openai_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_oauth_service.go:287)
- 作用: RefreshAccountToken refreshes token for an OpenAI OAuth account
- 源码注释: RefreshAccountToken refreshes token for an OpenAI OAuth account

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `*OpenAITokenInfo`
- `error`

### `func (s *OpenAIOAuthService) BuildAccountCredentials(tokenInfo *OpenAITokenInfo) map[string]any`

- 定义位置: [backend/internal/service/openai_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_oauth_service.go:332)
- 作用: BuildAccountCredentials builds credentials map from token info
- 源码注释: BuildAccountCredentials builds credentials map from token info

参数:
- `tokenInfo` (`*OpenAITokenInfo`): 参数 `tokenInfo`，类型 `*OpenAITokenInfo`，具体语义需要结合调用上下文。
返回值:
- `map[string]any`

### `func (s *OpenAIOAuthService) Stop()`

- 定义位置: [backend/internal/service/openai_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_oauth_service.go:373)
- 作用: Stop stops the session store cleanup goroutine
- 源码注释: Stop stops the session store cleanup goroutine

参数:
- 无参数。
返回值:
- 无返回值。

