# TurnstileService

- 定义位置: [backend/internal/service/turnstile_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/turnstile_service.go:23)
- 作用: TurnstileService Turnstile 验证服务
- 源码注释: TurnstileService Turnstile 验证服务
- 方法数量: 3

## 相关构造/Provider 函数

### `func NewTurnstileService(settingService *SettingService, verifier TurnstileVerifier) *TurnstileService`

- 定义位置: [backend/internal/service/turnstile_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/turnstile_service.go:39)
- 作用: NewTurnstileService 创建 Turnstile 服务实例

参数:
- `settingService` (`*SettingService`): 参数 `settingService`，类型 `*SettingService`，具体语义需要结合调用上下文。
- `verifier` (`TurnstileVerifier`): 参数 `verifier`，类型 `TurnstileVerifier`，具体语义需要结合调用上下文。
返回值:
- `*TurnstileService`

## 方法清单

### `func (s *TurnstileService) VerifyToken(ctx context.Context, token string, remoteIP string) error`

- 定义位置: [backend/internal/service/turnstile_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/turnstile_service.go:47)
- 作用: VerifyToken 验证 Turnstile token
- 源码注释: VerifyToken 验证 Turnstile token

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `token` (`string`): 访问令牌、临时令牌或通用 token。
- `remoteIP` (`string`): 参数 `remoteIP`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *TurnstileService) IsEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/turnstile_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/turnstile_service.go:84)
- 作用: IsEnabled 检查 Turnstile 是否启用
- 源码注释: IsEnabled 检查 Turnstile 是否启用

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *TurnstileService) ValidateSecretKey(ctx context.Context, secretKey string) error`

- 定义位置: [backend/internal/service/turnstile_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/turnstile_service.go:89)
- 作用: ValidateSecretKey 验证 Turnstile Secret Key 是否有效
- 源码注释: ValidateSecretKey 验证 Turnstile Secret Key 是否有效

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `secretKey` (`string`): 参数 `secretKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

