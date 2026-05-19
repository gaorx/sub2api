# AuthPendingIdentityService

- 定义位置: [backend/internal/service/auth_pending_identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_pending_identity_service.go:79)
- 作用: 处理 `Auth Pending Identity` 相关业务逻辑的服务。
- 方法数量: 8

## 相关构造/Provider 函数

### `func NewAuthPendingIdentityService(entClient *dbent.Client) *AuthPendingIdentityService`

- 定义位置: [backend/internal/service/auth_pending_identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_pending_identity_service.go:199)
- 作用: 构造 `AuthPendingIdentityService` 实例。

参数:
- `entClient` (`*dbent.Client`): 参数 `entClient`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
返回值:
- `*AuthPendingIdentityService`

## 方法清单

### `func (s *AuthPendingIdentityService) CreatePendingSession(ctx context.Context, input CreatePendingAuthSessionInput) (*dbent.PendingAuthSession, error)`

- 定义位置: [backend/internal/service/auth_pending_identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_pending_identity_service.go:203)
- 作用: 创建 `PendingSession` 相关数据或流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`CreatePendingAuthSessionInput`): 参数 `input`，类型 `CreatePendingAuthSessionInput`，具体语义需要结合调用上下文。
返回值:
- `*dbent.PendingAuthSession`
- `error`

### `func (s *AuthPendingIdentityService) IssueCompletionCode(ctx context.Context, input IssuePendingAuthCompletionCodeInput) (*IssuePendingAuthCompletionCodeResult, error)`

- 定义位置: [backend/internal/service/auth_pending_identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_pending_identity_service.go:241)
- 作用: 判断 `sueCompletionCode` 条件是否成立。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`IssuePendingAuthCompletionCodeInput`): 参数 `input`，类型 `IssuePendingAuthCompletionCodeInput`，具体语义需要结合调用上下文。
返回值:
- `*IssuePendingAuthCompletionCodeResult`
- `error`

### `func (s *AuthPendingIdentityService) ConsumeCompletionCode(ctx context.Context, rawCode, browserSessionKey string) (*dbent.PendingAuthSession, error)`

- 定义位置: [backend/internal/service/auth_pending_identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_pending_identity_service.go:280)
- 作用: `AuthPendingIdentityService` 的内部方法 `ConsumeCompletionCode`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `rawCode` (`string`): 参数 `rawCode`，类型 `string`，具体语义需要结合调用上下文。
- `browserSessionKey` (`string`): 参数 `browserSessionKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*dbent.PendingAuthSession`
- `error`

### `func (s *AuthPendingIdentityService) ConsumeBrowserSession(ctx context.Context, sessionToken, browserSessionKey string) (*dbent.PendingAuthSession, error)`

- 定义位置: [backend/internal/service/auth_pending_identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_pending_identity_service.go:299)
- 作用: `AuthPendingIdentityService` 的内部方法 `ConsumeBrowserSession`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `sessionToken` (`string`): 参数 `sessionToken`，类型 `string`，具体语义需要结合调用上下文。
- `browserSessionKey` (`string`): 参数 `browserSessionKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*dbent.PendingAuthSession`
- `error`

### `func (s *AuthPendingIdentityService) GetBrowserSession(ctx context.Context, sessionToken, browserSessionKey string) (*dbent.PendingAuthSession, error)`

- 定义位置: [backend/internal/service/auth_pending_identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_pending_identity_service.go:312)
- 作用: 获取 `BrowserSession` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `sessionToken` (`string`): 参数 `sessionToken`，类型 `string`，具体语义需要结合调用上下文。
- `browserSessionKey` (`string`): 参数 `browserSessionKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*dbent.PendingAuthSession`
- `error`

### `func (s *AuthPendingIdentityService) getBrowserSession(ctx context.Context, sessionToken string) (*dbent.PendingAuthSession, error)`

- 定义位置: [backend/internal/service/auth_pending_identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_pending_identity_service.go:327)
- 作用: `AuthPendingIdentityService` 的内部方法 `getBrowserSession`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `sessionToken` (`string`): 参数 `sessionToken`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*dbent.PendingAuthSession`
- `error`

### `func (s *AuthPendingIdentityService) consumeSession(ctx context.Context, session *dbent.PendingAuthSession, browserSessionKey string, expiredErr error, consumedErr error) (*dbent.PendingAuthSession, error)`

- 定义位置: [backend/internal/service/auth_pending_identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_pending_identity_service.go:349)
- 作用: `AuthPendingIdentityService` 的内部方法 `consumeSession`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `session` (`*dbent.PendingAuthSession`): 参数 `session`，类型 `*dbent.PendingAuthSession`，具体语义需要结合调用上下文。
- `browserSessionKey` (`string`): 参数 `browserSessionKey`，类型 `string`，具体语义需要结合调用上下文。
- `expiredErr` (`error`): 参数 `expiredErr`，类型 `error`，具体语义需要结合调用上下文。
- `consumedErr` (`error`): 参数 `consumedErr`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `*dbent.PendingAuthSession`
- `error`

### `func (s *AuthPendingIdentityService) UpsertAdoptionDecision(ctx context.Context, input PendingIdentityAdoptionDecisionInput) (*dbent.IdentityAdoptionDecision, error)`

- 定义位置: [backend/internal/service/auth_pending_identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_pending_identity_service.go:443)
- 作用: `AuthPendingIdentityService` 的内部方法 `UpsertAdoptionDecision`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`PendingIdentityAdoptionDecisionInput`): 参数 `input`，类型 `PendingIdentityAdoptionDecisionInput`，具体语义需要结合调用上下文。
返回值:
- `*dbent.IdentityAdoptionDecision`
- `error`

