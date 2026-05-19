# OAuthService

- 定义位置: [backend/internal/service/oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/oauth_service.go:29)
- 作用: OAuthService handles OAuth authentication flows
- 源码注释: OAuthService handles OAuth authentication flows
- 方法数量: 11

## 相关构造/Provider 函数

### `func NewOAuthService(proxyRepo ProxyRepository, oauthClient ClaudeOAuthClient) *OAuthService`

- 定义位置: [backend/internal/service/oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/oauth_service.go:36)
- 作用: NewOAuthService creates a new OAuth service

参数:
- `proxyRepo` (`ProxyRepository`): 参数 `proxyRepo`，类型 `ProxyRepository`，具体语义需要结合调用上下文。
- `oauthClient` (`ClaudeOAuthClient`): 参数 `oauthClient`，类型 `ClaudeOAuthClient`，具体语义需要结合调用上下文。
返回值:
- `*OAuthService`

## 方法清单

### `func (s *OAuthService) GenerateAuthURL(ctx context.Context, proxyID *int64) (*GenerateAuthURLResult, error)`

- 定义位置: [backend/internal/service/oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/oauth_service.go:51)
- 作用: GenerateAuthURL generates an OAuth authorization URL with full scope
- 源码注释: GenerateAuthURL generates an OAuth authorization URL with full scope

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `proxyID` (`*int64`): 目标代理 ID。
返回值:
- `*GenerateAuthURLResult`
- `error`

### `func (s *OAuthService) GenerateSetupTokenURL(ctx context.Context, proxyID *int64) (*GenerateAuthURLResult, error)`

- 定义位置: [backend/internal/service/oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/oauth_service.go:56)
- 作用: GenerateSetupTokenURL generates an OAuth authorization URL for setup token (inference only)
- 源码注释: GenerateSetupTokenURL generates an OAuth authorization URL for setup token (inference only)

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `proxyID` (`*int64`): 目标代理 ID。
返回值:
- `*GenerateAuthURLResult`
- `error`

### `func (s *OAuthService) generateAuthURLWithScope(ctx context.Context, scope string, proxyID *int64) (*GenerateAuthURLResult, error)`

- 定义位置: [backend/internal/service/oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/oauth_service.go:61)
- 作用: `OAuthService` 的内部方法 `generateAuthURLWithScope`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `scope` (`string`): 参数 `scope`，类型 `string`，具体语义需要结合调用上下文。
- `proxyID` (`*int64`): 目标代理 ID。
返回值:
- `*GenerateAuthURLResult`
- `error`

### `func (s *OAuthService) ExchangeCode(ctx context.Context, input *ExchangeCodeInput) (*TokenInfo, error)`

- 定义位置: [backend/internal/service/oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/oauth_service.go:130)
- 作用: ExchangeCode exchanges authorization code for tokens
- 源码注释: ExchangeCode exchanges authorization code for tokens

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*ExchangeCodeInput`): 参数 `input`，类型 `*ExchangeCodeInput`，具体语义需要结合调用上下文。
返回值:
- `*TokenInfo`
- `error`

### `func (s *OAuthService) CookieAuth(ctx context.Context, input *CookieAuthInput) (*TokenInfo, error)`

- 定义位置: [backend/internal/service/oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/oauth_service.go:169)
- 作用: CookieAuth performs OAuth using sessionKey (cookie-based auto-auth)
- 源码注释: CookieAuth performs OAuth using sessionKey (cookie-based auto-auth)

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*CookieAuthInput`): 参数 `input`，类型 `*CookieAuthInput`，具体语义需要结合调用上下文。
返回值:
- `*TokenInfo`
- `error`

### `func (s *OAuthService) getOrganizationUUID(ctx context.Context, sessionKey, proxyURL string) (string, error)`

- 定义位置: [backend/internal/service/oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/oauth_service.go:228)
- 作用: getOrganizationUUID gets the organization UUID from claude.ai using sessionKey
- 源码注释: getOrganizationUUID gets the organization UUID from claude.ai using sessionKey

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `sessionKey` (`string`): 参数 `sessionKey`，类型 `string`，具体语义需要结合调用上下文。
- `proxyURL` (`string`): 参数 `proxyURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func (s *OAuthService) getAuthorizationCode(ctx context.Context, sessionKey, orgUUID, scope, codeChallenge, state, proxyURL string) (string, error)`

- 定义位置: [backend/internal/service/oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/oauth_service.go:233)
- 作用: getAuthorizationCode gets the authorization code using sessionKey
- 源码注释: getAuthorizationCode gets the authorization code using sessionKey

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `sessionKey` (`string`): 参数 `sessionKey`，类型 `string`，具体语义需要结合调用上下文。
- `orgUUID` (`string`): `orgUUID` 对应的业务 ID。
- `scope` (`string`): 参数 `scope`，类型 `string`，具体语义需要结合调用上下文。
- `codeChallenge` (`string`): 参数 `codeChallenge`，类型 `string`，具体语义需要结合调用上下文。
- `state` (`string`): 参数 `state`，类型 `string`，具体语义需要结合调用上下文。
- `proxyURL` (`string`): 参数 `proxyURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func (s *OAuthService) exchangeCodeForToken(ctx context.Context, code, codeVerifier, state, proxyURL string, isSetupToken bool) (*TokenInfo, error)`

- 定义位置: [backend/internal/service/oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/oauth_service.go:238)
- 作用: exchangeCodeForToken exchanges authorization code for tokens
- 源码注释: exchangeCodeForToken exchanges authorization code for tokens

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `code` (`string`): 验证码、授权码、兑换码或其他短码。
- `codeVerifier` (`string`): 参数 `codeVerifier`，类型 `string`，具体语义需要结合调用上下文。
- `state` (`string`): 参数 `state`，类型 `string`，具体语义需要结合调用上下文。
- `proxyURL` (`string`): 参数 `proxyURL`，类型 `string`，具体语义需要结合调用上下文。
- `isSetupToken` (`bool`): 布尔控制参数 `isSetupToken`，用于开关或条件判断。
返回值:
- `*TokenInfo`
- `error`

### `func (s *OAuthService) RefreshToken(ctx context.Context, refreshToken string, proxyURL string) (*TokenInfo, error)`

- 定义位置: [backend/internal/service/oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/oauth_service.go:272)
- 作用: RefreshToken refreshes an OAuth token
- 源码注释: RefreshToken refreshes an OAuth token

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `refreshToken` (`string`): 上游刷新令牌。
- `proxyURL` (`string`): 参数 `proxyURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*TokenInfo`
- `error`

### `func (s *OAuthService) RefreshAccountToken(ctx context.Context, account *Account) (*TokenInfo, error)`

- 定义位置: [backend/internal/service/oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/oauth_service.go:289)
- 作用: RefreshAccountToken refreshes token for an account
- 源码注释: RefreshAccountToken refreshes token for an account

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `*TokenInfo`
- `error`

### `func (s *OAuthService) Stop()`

- 定义位置: [backend/internal/service/oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/oauth_service.go:307)
- 作用: Stop stops the session store cleanup goroutine
- 源码注释: Stop stops the session store cleanup goroutine

参数:
- 无参数。
返回值:
- 无返回值。

