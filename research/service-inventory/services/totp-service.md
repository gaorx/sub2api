# TotpService

- 定义位置: [backend/internal/service/totp_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/totp_service.go:96)
- 作用: TotpService handles TOTP operations
- 源码注释: TotpService handles TOTP operations
- 方法数量: 13

## 相关构造/Provider 函数

### `func NewTotpService(userRepo UserRepository, encryptor SecretEncryptor, cache TotpCache, settingService *SettingService, emailService *EmailService, emailQueueService *EmailQueueService) *TotpService`

- 定义位置: [backend/internal/service/totp_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/totp_service.go:106)
- 作用: NewTotpService creates a new TOTP service

参数:
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `encryptor` (`SecretEncryptor`): 参数 `encryptor`，类型 `SecretEncryptor`，具体语义需要结合调用上下文。
- `cache` (`TotpCache`): 参数 `cache`，类型 `TotpCache`，具体语义需要结合调用上下文。
- `settingService` (`*SettingService`): 参数 `settingService`，类型 `*SettingService`，具体语义需要结合调用上下文。
- `emailService` (`*EmailService`): 参数 `emailService`，类型 `*EmailService`，具体语义需要结合调用上下文。
- `emailQueueService` (`*EmailQueueService`): 参数 `emailQueueService`，类型 `*EmailQueueService`，具体语义需要结合调用上下文。
返回值:
- `*TotpService`

## 方法清单

### `func (s *TotpService) GetStatus(ctx context.Context, userID int64) (*TotpStatus, error)`

- 定义位置: [backend/internal/service/totp_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/totp_service.go:125)
- 作用: GetStatus returns the TOTP status for a user
- 源码注释: GetStatus returns the TOTP status for a user

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `*TotpStatus`
- `error`

### `func (s *TotpService) InitiateSetup(ctx context.Context, userID int64, emailCode, password string) (*TotpSetupResponse, error)`

- 定义位置: [backend/internal/service/totp_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/totp_service.go:142)
- 作用: InitiateSetup starts the TOTP setup process If email verification is enabled, emailCode is required; otherwise password is required
- 源码注释: InitiateSetup starts the TOTP setup process If email verification is enabled, emailCode is required; otherwise password is required

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `emailCode` (`string`): 参数 `emailCode`，类型 `string`，具体语义需要结合调用上下文。
- `password` (`string`): 参数 `password`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*TotpSetupResponse`
- `error`

### `func (s *TotpService) CompleteSetup(ctx context.Context, userID int64, totpCode, setupToken string) error`

- 定义位置: [backend/internal/service/totp_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/totp_service.go:212)
- 作用: CompleteSetup completes the TOTP setup by verifying the code
- 源码注释: CompleteSetup completes the TOTP setup by verifying the code

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `totpCode` (`string`): 参数 `totpCode`，类型 `string`，具体语义需要结合调用上下文。
- `setupToken` (`string`): 参数 `setupToken`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *TotpService) Disable(ctx context.Context, userID int64, emailCode, password string) error`

- 定义位置: [backend/internal/service/totp_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/totp_service.go:294)
- 作用: Disable disables TOTP for a user If email verification is enabled, emailCode is required; otherwise password is required
- 源码注释: Disable disables TOTP for a user If email verification is enabled, emailCode is required; otherwise password is required

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `emailCode` (`string`): 参数 `emailCode`，类型 `string`，具体语义需要结合调用上下文。
- `password` (`string`): 参数 `password`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *TotpService) VerifyCode(ctx context.Context, userID int64, code string) error`

- 定义位置: [backend/internal/service/totp_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/totp_service.go:333)
- 作用: VerifyCode verifies a TOTP code for a user
- 源码注释: VerifyCode verifies a TOTP code for a user

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `code` (`string`): 验证码、授权码、兑换码或其他短码。
返回值:
- `error`

### `func (s *TotpService) CreateLoginSession(ctx context.Context, userID int64, email string) (string, error)`

- 定义位置: [backend/internal/service/totp_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/totp_service.go:405)
- 作用: CreateLoginSession creates a temporary login session for 2FA
- 源码注释: CreateLoginSession creates a temporary login session for 2FA

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `email` (`string`): 邮箱地址。
返回值:
- `string`
- `error`

### `func (s *TotpService) CreatePendingOAuthBindLoginSession(ctx context.Context, userID int64, email string, pendingSessionToken string, browserSessionKey string) (string, error)`

- 定义位置: [backend/internal/service/totp_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/totp_service.go:411)
- 作用: CreatePendingOAuthBindLoginSession creates a temporary 2FA session that will finalize a pending OAuth bind after the TOTP code is verified.
- 源码注释: CreatePendingOAuthBindLoginSession creates a temporary 2FA session that will finalize a pending OAuth bind after the TOTP code is verified.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `email` (`string`): 邮箱地址。
- `pendingSessionToken` (`string`): 参数 `pendingSessionToken`，类型 `string`，具体语义需要结合调用上下文。
- `browserSessionKey` (`string`): 参数 `browserSessionKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func (s *TotpService) createLoginSession(ctx context.Context, userID int64, email string, pendingOAuthBind *PendingOAuthBindLoginSession) (string, error)`

- 定义位置: [backend/internal/service/totp_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/totp_service.go:424)
- 作用: `TotpService` 的内部方法 `createLoginSession`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `email` (`string`): 邮箱地址。
- `pendingOAuthBind` (`*PendingOAuthBindLoginSession`): 参数 `pendingOAuthBind`，类型 `*PendingOAuthBindLoginSession`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func (s *TotpService) GetLoginSession(ctx context.Context, tempToken string) (*TotpLoginSession, error)`

- 定义位置: [backend/internal/service/totp_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/totp_service.go:451)
- 作用: GetLoginSession retrieves a login session
- 源码注释: GetLoginSession retrieves a login session

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `tempToken` (`string`): 临时 token，通常用于短期登录或验证流程。
返回值:
- `*TotpLoginSession`
- `error`

### `func (s *TotpService) DeleteLoginSession(ctx context.Context, tempToken string) error`

- 定义位置: [backend/internal/service/totp_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/totp_service.go:456)
- 作用: DeleteLoginSession deletes a login session
- 源码注释: DeleteLoginSession deletes a login session

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `tempToken` (`string`): 临时 token，通常用于短期登录或验证流程。
返回值:
- `error`

### `func (s *TotpService) IsTotpEnabledForUser(ctx context.Context, userID int64) (bool, error)`

- 定义位置: [backend/internal/service/totp_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/totp_service.go:461)
- 作用: IsTotpEnabledForUser checks if TOTP is enabled for a specific user
- 源码注释: IsTotpEnabledForUser checks if TOTP is enabled for a specific user

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `bool`
- `error`

### `func (s *TotpService) GetVerificationMethod(ctx context.Context) *VerificationMethod`

- 定义位置: [backend/internal/service/totp_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/totp_service.go:512)
- 作用: GetVerificationMethod returns the verification method for TOTP operations
- 源码注释: GetVerificationMethod returns the verification method for TOTP operations

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*VerificationMethod`

### `func (s *TotpService) SendVerifyCode(ctx context.Context, userID int64) error`

- 定义位置: [backend/internal/service/totp_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/totp_service.go:520)
- 作用: SendVerifyCode sends an email verification code for TOTP operations
- 源码注释: SendVerifyCode sends an email verification code for TOTP operations

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `error`

