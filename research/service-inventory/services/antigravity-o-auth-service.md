# AntigravityOAuthService

- 定义位置: [backend/internal/service/antigravity_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_oauth_service.go:13)
- 作用: 处理 `Antigravity O Auth` 相关业务逻辑的服务。
- 方法数量: 9

## 相关构造/Provider 函数

### `func NewAntigravityOAuthService(proxyRepo ProxyRepository) *AntigravityOAuthService`

- 定义位置: [backend/internal/service/antigravity_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_oauth_service.go:18)
- 作用: 构造 `AntigravityOAuthService` 实例。

参数:
- `proxyRepo` (`ProxyRepository`): 参数 `proxyRepo`，类型 `ProxyRepository`，具体语义需要结合调用上下文。
返回值:
- `*AntigravityOAuthService`

## 方法清单

### `func (s *AntigravityOAuthService) GenerateAuthURL(ctx context.Context, proxyID *int64) (*AntigravityAuthURLResult, error)`

- 定义位置: [backend/internal/service/antigravity_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_oauth_service.go:33)
- 作用: GenerateAuthURL 生成 Google OAuth 授权链接
- 源码注释: GenerateAuthURL 生成 Google OAuth 授权链接

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `proxyID` (`*int64`): 目标代理 ID。
返回值:
- `*AntigravityAuthURLResult`
- `error`

### `func (s *AntigravityOAuthService) ExchangeCode(ctx context.Context, input *AntigravityExchangeCodeInput) (*AntigravityTokenInfo, error)`

- 定义位置: [backend/internal/service/antigravity_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_oauth_service.go:98)
- 作用: ExchangeCode 用 authorization code 交换 token
- 源码注释: ExchangeCode 用 authorization code 交换 token

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*AntigravityExchangeCodeInput`): 参数 `input`，类型 `*AntigravityExchangeCodeInput`，具体语义需要结合调用上下文。
返回值:
- `*AntigravityTokenInfo`
- `error`

### `func (s *AntigravityOAuthService) RefreshToken(ctx context.Context, refreshToken, proxyURL string) (*AntigravityTokenInfo, error)`

- 定义位置: [backend/internal/service/antigravity_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_oauth_service.go:170)
- 作用: RefreshToken 刷新 token
- 源码注释: RefreshToken 刷新 token

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `refreshToken` (`string`): 上游刷新令牌。
- `proxyURL` (`string`): 参数 `proxyURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*AntigravityTokenInfo`
- `error`

### `func (s *AntigravityOAuthService) ValidateRefreshToken(ctx context.Context, refreshToken string, proxyID *int64) (*AntigravityTokenInfo, error)`

- 定义位置: [backend/internal/service/antigravity_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_oauth_service.go:215)
- 作用: ValidateRefreshToken 用 refresh token 验证并获取完整的 token 信息（含 email 和 project_id）
- 源码注释: ValidateRefreshToken 用 refresh token 验证并获取完整的 token 信息（含 email 和 project_id）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `refreshToken` (`string`): 上游刷新令牌。
- `proxyID` (`*int64`): 目标代理 ID。
返回值:
- `*AntigravityTokenInfo`
- `error`

### `func (s *AntigravityOAuthService) RefreshAccountToken(ctx context.Context, account *Account) (*AntigravityTokenInfo, error)`

- 定义位置: [backend/internal/service/antigravity_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_oauth_service.go:278)
- 作用: RefreshAccountToken 刷新账户的 token
- 源码注释: RefreshAccountToken 刷新账户的 token

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `*AntigravityTokenInfo`
- `error`

### `func (s *AntigravityOAuthService) loadProjectIDWithRetry(ctx context.Context, accessToken, proxyURL string, maxRetries int) (*loadCodeAssistResult, error)`

- 定义位置: [backend/internal/service/antigravity_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_oauth_service.go:337)
- 作用: loadProjectIDWithRetry 带重试机制获取 project_id，同时从响应中提取 plan_type。
- 源码注释: loadProjectIDWithRetry 带重试机制获取 project_id，同时从响应中提取 plan_type。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accessToken` (`string`): 上游访问令牌。
- `proxyURL` (`string`): 参数 `proxyURL`，类型 `string`，具体语义需要结合调用上下文。
- `maxRetries` (`int`): 参数 `maxRetries`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*loadCodeAssistResult`
- `error`

### `func (s *AntigravityOAuthService) FillProjectID(ctx context.Context, account *Account, accessToken string) (string, error)`

- 定义位置: [backend/internal/service/antigravity_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_oauth_service.go:443)
- 作用: FillProjectID 仅获取 project_id，不刷新 OAuth token
- 源码注释: FillProjectID 仅获取 project_id，不刷新 OAuth token

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `accessToken` (`string`): 上游访问令牌。
返回值:
- `string`
- `error`

### `func (s *AntigravityOAuthService) BuildAccountCredentials(tokenInfo *AntigravityTokenInfo) map[string]any`

- 定义位置: [backend/internal/service/antigravity_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_oauth_service.go:459)
- 作用: BuildAccountCredentials 构建账户凭证
- 源码注释: BuildAccountCredentials 构建账户凭证

参数:
- `tokenInfo` (`*AntigravityTokenInfo`): 参数 `tokenInfo`，类型 `*AntigravityTokenInfo`，具体语义需要结合调用上下文。
返回值:
- `map[string]any`

### `func (s *AntigravityOAuthService) Stop()`

- 定义位置: [backend/internal/service/antigravity_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_oauth_service.go:483)
- 作用: Stop 停止服务
- 源码注释: Stop 停止服务

参数:
- 无参数。
返回值:
- 无返回值。

