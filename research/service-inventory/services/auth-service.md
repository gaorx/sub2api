# AuthService

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:64)
- 作用: AuthService 认证服务
- 源码注释: AuthService 认证服务
- 方法数量: 69

## 相关构造/Provider 函数

### `func NewAuthService(entClient *dbent.Client, userRepo UserRepository, redeemRepo RedeemCodeRepository, refreshTokenCache RefreshTokenCache, cfg *config.Config, settingService *SettingService, emailService *EmailService, turnstileService *TurnstileService, emailQueueService *EmailQueueService, promoService *PromoService, defaultSubAssigner DefaultSubscriptionAssigner, affiliateService *AffiliateService) *AuthService`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:90)
- 作用: NewAuthService 创建认证服务实例

参数:
- `entClient` (`*dbent.Client`): 参数 `entClient`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `redeemRepo` (`RedeemCodeRepository`): 参数 `redeemRepo`，类型 `RedeemCodeRepository`，具体语义需要结合调用上下文。
- `refreshTokenCache` (`RefreshTokenCache`): 参数 `refreshTokenCache`，类型 `RefreshTokenCache`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `settingService` (`*SettingService`): 参数 `settingService`，类型 `*SettingService`，具体语义需要结合调用上下文。
- `emailService` (`*EmailService`): 参数 `emailService`，类型 `*EmailService`，具体语义需要结合调用上下文。
- `turnstileService` (`*TurnstileService`): 参数 `turnstileService`，类型 `*TurnstileService`，具体语义需要结合调用上下文。
- `emailQueueService` (`*EmailQueueService`): 参数 `emailQueueService`，类型 `*EmailQueueService`，具体语义需要结合调用上下文。
- `promoService` (`*PromoService`): 参数 `promoService`，类型 `*PromoService`，具体语义需要结合调用上下文。
- `defaultSubAssigner` (`DefaultSubscriptionAssigner`): 参数 `defaultSubAssigner`，类型 `DefaultSubscriptionAssigner`，具体语义需要结合调用上下文。
- `affiliateService` (`*AffiliateService`): 参数 `affiliateService`，类型 `*AffiliateService`，具体语义需要结合调用上下文。
返回值:
- `*AuthService`

## 方法清单

### `func (s *AuthService) BindEmailIdentity(ctx context.Context, userID int64, email string, verifyCode string, password string) (*User, error)`

- 定义位置: [backend/internal/service/auth_email_binding.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_email_binding.go:19)
- 作用: BindEmailIdentity verifies and binds a local email/password identity to the current user, or replaces the existing bound primary email.
- 源码注释: BindEmailIdentity verifies and binds a local email/password identity to the current user, or replaces the existing bound primary email.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `email` (`string`): 邮箱地址。
- `verifyCode` (`string`): 参数 `verifyCode`，类型 `string`，具体语义需要结合调用上下文。
- `password` (`string`): 参数 `password`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*User`
- `error`

### `func (s *AuthService) SendEmailIdentityBindCode(ctx context.Context, userID int64, email string) error`

- 定义位置: [backend/internal/service/auth_email_binding.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_email_binding.go:97)
- 作用: SendEmailIdentityBindCode sends a verification code for authenticated email binding flows.
- 源码注释: SendEmailIdentityBindCode sends a verification code for authenticated email binding flows.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `email` (`string`): 邮箱地址。
返回值:
- `error`

### `func (s *AuthService) updateBoundEmailIdentityTx(ctx context.Context, currentUser *User, email string, hashedPassword string, applyFirstBindDefaults bool) error`

- 定义位置: [backend/internal/service/auth_email_binding.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_email_binding.go:150)
- 作用: `AuthService` 的内部方法 `updateBoundEmailIdentityTx`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `currentUser` (`*User`): 参数 `currentUser`，类型 `*User`，具体语义需要结合调用上下文。
- `email` (`string`): 邮箱地址。
- `hashedPassword` (`string`): 布尔控制参数 `hashedPassword`，用于开关或条件判断。
- `applyFirstBindDefaults` (`bool`): 参数 `applyFirstBindDefaults`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AuthService) updateBoundEmailIdentityWithClient(ctx context.Context, client *dbent.Client, currentUser *User, email string, hashedPassword string, applyFirstBindDefaults bool) error`

- 定义位置: [backend/internal/service/auth_email_binding.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_email_binding.go:177)
- 作用: `AuthService` 的内部方法 `updateBoundEmailIdentityWithClient`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `client` (`*dbent.Client`): 参数 `client`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
- `currentUser` (`*User`): 参数 `currentUser`，类型 `*User`，具体语义需要结合调用上下文。
- `email` (`string`): 邮箱地址。
- `hashedPassword` (`string`): 布尔控制参数 `hashedPassword`，用于开关或条件判断。
- `applyFirstBindDefaults` (`bool`): 参数 `applyFirstBindDefaults`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AuthService) revokeEmailIdentitySessions(ctx context.Context, userID int64)`

- 定义位置: [backend/internal/service/auth_email_binding.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_email_binding.go:225)
- 作用: `AuthService` 的内部方法 `revokeEmailIdentitySessions`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- 无返回值。

### `func (s *AuthService) LoginOrRegisterVerifiedEmailOAuth(ctx context.Context, input EmailOAuthIdentityInput) (*TokenPair, *User, error)`

- 定义位置: [backend/internal/service/auth_email_oauth_auto.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_email_oauth_auto.go:28)
- 作用: `AuthService` 的内部方法 `LoginOrRegisterVerifiedEmailOAuth`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`EmailOAuthIdentityInput`): 参数 `input`，类型 `EmailOAuthIdentityInput`，具体语义需要结合调用上下文。
返回值:
- `*TokenPair`
- `*User`
- `error`

### `func (s *AuthService) LoginOrRegisterVerifiedEmailOAuthWithInvitation(ctx context.Context, input EmailOAuthIdentityInput, invitationCode string, affiliateCode string) (*TokenPair, *User, error)`

- 定义位置: [backend/internal/service/auth_email_oauth_auto.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_email_oauth_auto.go:32)
- 作用: `AuthService` 的内部方法 `LoginOrRegisterVerifiedEmailOAuthWithInvitation`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`EmailOAuthIdentityInput`): 参数 `input`，类型 `EmailOAuthIdentityInput`，具体语义需要结合调用上下文。
- `invitationCode` (`string`): 参数 `invitationCode`，类型 `string`，具体语义需要结合调用上下文。
- `affiliateCode` (`string`): 参数 `affiliateCode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*TokenPair`
- `*User`
- `error`

### `func (s *AuthService) loginOrRegisterVerifiedEmailOAuth(ctx context.Context, input EmailOAuthIdentityInput, invitationCode string, affiliateCode string) (*TokenPair, *User, error)`

- 定义位置: [backend/internal/service/auth_email_oauth_auto.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_email_oauth_auto.go:41)
- 作用: `AuthService` 的内部方法 `loginOrRegisterVerifiedEmailOAuth`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`EmailOAuthIdentityInput`): 参数 `input`，类型 `EmailOAuthIdentityInput`，具体语义需要结合调用上下文。
- `invitationCode` (`string`): 参数 `invitationCode`，类型 `string`，具体语义需要结合调用上下文。
- `affiliateCode` (`string`): 参数 `affiliateCode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*TokenPair`
- `*User`
- `error`

### `func (s *AuthService) createEmailOAuthUser(ctx context.Context, email, username, providerType, invitationCode, affiliateCode string) (*User, error)`

- 定义位置: [backend/internal/service/auth_email_oauth_auto.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_email_oauth_auto.go:144)
- 作用: `AuthService` 的内部方法 `createEmailOAuthUser`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `email` (`string`): 邮箱地址。
- `username` (`string`): 参数 `username`，类型 `string`，具体语义需要结合调用上下文。
- `providerType` (`string`): 参数 `providerType`，类型 `string`，具体语义需要结合调用上下文。
- `invitationCode` (`string`): 参数 `invitationCode`，类型 `string`，具体语义需要结合调用上下文。
- `affiliateCode` (`string`): 参数 `affiliateCode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*User`
- `error`

### `func (s *AuthService) findEmailOAuthIdentityOwner(ctx context.Context, providerType, providerKey, providerSubject string) (*User, error)`

- 定义位置: [backend/internal/service/auth_email_oauth_auto.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_email_oauth_auto.go:202)
- 作用: `AuthService` 的内部方法 `findEmailOAuthIdentityOwner`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `providerType` (`string`): 参数 `providerType`，类型 `string`，具体语义需要结合调用上下文。
- `providerKey` (`string`): 参数 `providerKey`，类型 `string`，具体语义需要结合调用上下文。
- `providerSubject` (`string`): 参数 `providerSubject`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*User`
- `error`

### `func (s *AuthService) ensureEmailOAuthIdentity(ctx context.Context, userID int64, input EmailOAuthIdentityInput) error`

- 定义位置: [backend/internal/service/auth_email_oauth_auto.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_email_oauth_auto.go:226)
- 作用: `AuthService` 的内部方法 `ensureEmailOAuthIdentity`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `input` (`EmailOAuthIdentityInput`): 参数 `input`，类型 `EmailOAuthIdentityInput`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AuthService) SendPendingOAuthVerifyCode(ctx context.Context, email string) (*SendVerifyCodeResult, error)`

- 定义位置: [backend/internal/service/auth_oauth_email_flow.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_oauth_email_flow.go:30)
- 作用: SendPendingOAuthVerifyCode sends a local verification code for pending OAuth account-creation flows without relying on the public registration gate.
- 源码注释: SendPendingOAuthVerifyCode sends a local verification code for pending OAuth account-creation flows without relying on the public registration gate.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `email` (`string`): 邮箱地址。
返回值:
- `*SendVerifyCodeResult`
- `error`

### `func (s *AuthService) validateOAuthRegistrationInvitation(ctx context.Context, invitationCode string) (*RedeemCode, error)`

- 定义位置: [backend/internal/service/auth_oauth_email_flow.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_oauth_email_flow.go:57)
- 作用: `AuthService` 的内部方法 `validateOAuthRegistrationInvitation`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `invitationCode` (`string`): 参数 `invitationCode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*RedeemCode`
- `error`

### `func (s *AuthService) VerifyOAuthEmailCode(ctx context.Context, email, verifyCode string) error`

- 定义位置: [backend/internal/service/auth_oauth_email_flow.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_oauth_email_flow.go:83)
- 作用: VerifyOAuthEmailCode verifies the locally entered email verification code for third-party signup and binding flows. This is intentionally independent from the global registration email verification toggle.
- 源码注释: VerifyOAuthEmailCode verifies the locally entered email verification code for third-party signup and binding flows. This is intentionally independent from the global registration email verification toggle.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `email` (`string`): 邮箱地址。
- `verifyCode` (`string`): 参数 `verifyCode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AuthService) RegisterOAuthEmailAccount(ctx context.Context, email string, password string, verifyCode string, invitationCode string, signupSource string) (*TokenPair, *User, error)`

- 定义位置: [backend/internal/service/auth_oauth_email_flow.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_oauth_email_flow.go:101)
- 作用: RegisterOAuthEmailAccount creates a local account from a third-party first login after the user has verified a local email address.
- 源码注释: RegisterOAuthEmailAccount creates a local account from a third-party first login after the user has verified a local email address.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `email` (`string`): 邮箱地址。
- `password` (`string`): 参数 `password`，类型 `string`，具体语义需要结合调用上下文。
- `verifyCode` (`string`): 参数 `verifyCode`，类型 `string`，具体语义需要结合调用上下文。
- `invitationCode` (`string`): 参数 `invitationCode`，类型 `string`，具体语义需要结合调用上下文。
- `signupSource` (`string`): 参数 `signupSource`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*TokenPair`
- `*User`
- `error`

### `func (s *AuthService) RegisterVerifiedOAuthEmailAccount(ctx context.Context, email string, password string, invitationCode string, signupSource string) (*TokenPair, *User, error)`

- 定义位置: [backend/internal/service/auth_oauth_email_flow.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_oauth_email_flow.go:174)
- 作用: RegisterVerifiedOAuthEmailAccount creates a local account from an OAuth provider that has already returned a verified email address.
- 源码注释: RegisterVerifiedOAuthEmailAccount creates a local account from an OAuth provider that has already returned a verified email address.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `email` (`string`): 邮箱地址。
- `password` (`string`): 参数 `password`，类型 `string`，具体语义需要结合调用上下文。
- `invitationCode` (`string`): 参数 `invitationCode`，类型 `string`，具体语义需要结合调用上下文。
- `signupSource` (`string`): 参数 `signupSource`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*TokenPair`
- `*User`
- `error`

### `func (s *AuthService) FinalizeOAuthEmailAccount(ctx context.Context, user *User, invitationCode string, signupSource string, affiliateCode string) error`

- 定义位置: [backend/internal/service/auth_oauth_email_flow.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_oauth_email_flow.go:255)
- 作用: FinalizeOAuthEmailAccount applies invitation usage and normal signup bootstrap only after the pending OAuth flow has fully reached its last reversible step.
- 源码注释: FinalizeOAuthEmailAccount applies invitation usage and normal signup bootstrap only after the pending OAuth flow has fully reached its last reversible step.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `user` (`*User`): 用户对象。
- `invitationCode` (`string`): 参数 `invitationCode`，类型 `string`，具体语义需要结合调用上下文。
- `signupSource` (`string`): 参数 `signupSource`，类型 `string`，具体语义需要结合调用上下文。
- `affiliateCode` (`string`): 参数 `affiliateCode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AuthService) RollbackOAuthEmailAccountCreation(ctx context.Context, userID int64, invitationCode string) error`

- 定义位置: [backend/internal/service/auth_oauth_email_flow.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_oauth_email_flow.go:286)
- 作用: RollbackOAuthEmailAccountCreation removes a partially-created local account and restores any invitation code already consumed by that account.
- 源码注释: RollbackOAuthEmailAccountCreation removes a partially-created local account and restores any invitation code already consumed by that account.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `invitationCode` (`string`): 参数 `invitationCode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AuthService) restoreOAuthRegistrationInvitation(ctx context.Context, invitationCode string, userID int64) error`

- 定义位置: [backend/internal/service/auth_oauth_email_flow.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_oauth_email_flow.go:299)
- 作用: `AuthService` 的内部方法 `restoreOAuthRegistrationInvitation`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `invitationCode` (`string`): 参数 `invitationCode`，类型 `string`，具体语义需要结合调用上下文。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `error`

### `func (s *AuthService) oauthEmailFlowClient(ctx context.Context) *dbent.Client`

- 定义位置: [backend/internal/service/auth_oauth_email_flow.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_oauth_email_flow.go:332)
- 作用: `AuthService` 的内部方法 `oauthEmailFlowClient`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*dbent.Client`

### `func (s *AuthService) loadOAuthRegistrationInvitation(ctx context.Context, invitationCode string) (*RedeemCode, error)`

- 定义位置: [backend/internal/service/auth_oauth_email_flow.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_oauth_email_flow.go:342)
- 作用: `AuthService` 的内部方法 `loadOAuthRegistrationInvitation`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `invitationCode` (`string`): 参数 `invitationCode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*RedeemCode`
- `error`

### `func (s *AuthService) useOAuthRegistrationInvitation(ctx context.Context, invitationID, userID int64) error`

- 定义位置: [backend/internal/service/auth_oauth_email_flow.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_oauth_email_flow.go:368)
- 作用: `AuthService` 的内部方法 `useOAuthRegistrationInvitation`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `invitationID` (`int64`): `invitationID` 对应的业务 ID。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `error`

### `func (s *AuthService) updateOAuthRegistrationInvitation(ctx context.Context, code *RedeemCode) error`

- 定义位置: [backend/internal/service/auth_oauth_email_flow.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_oauth_email_flow.go:387)
- 作用: `AuthService` 的内部方法 `updateOAuthRegistrationInvitation`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `code` (`*RedeemCode`): 验证码、授权码、兑换码或其他短码。
返回值:
- `error`

### `func (s *AuthService) updateOAuthSignupSource(ctx context.Context, userID int64, signupSource string)`

- 定义位置: [backend/internal/service/auth_oauth_email_flow.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_oauth_email_flow.go:420)
- 作用: `AuthService` 的内部方法 `updateOAuthSignupSource`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `signupSource` (`string`): 参数 `signupSource`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *AuthService) ValidatePasswordCredentials(ctx context.Context, email, password string) (*User, error)`

- 定义位置: [backend/internal/service/auth_oauth_email_flow.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_oauth_email_flow.go:438)
- 作用: ValidatePasswordCredentials checks the local password without completing the login flow. This is used by pending third-party account adoption flows before the external identity has been bound.
- 源码注释: ValidatePasswordCredentials checks the local password without completing the login flow. This is used by pending third-party account adoption flows before the external identity has been bound.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `email` (`string`): 邮箱地址。
- `password` (`string`): 参数 `password`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*User`
- `error`

### `func (s *AuthService) RecordSuccessfulLogin(ctx context.Context, userID int64)`

- 定义位置: [backend/internal/service/auth_oauth_email_flow.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_oauth_email_flow.go:461)
- 作用: RecordSuccessfulLogin updates last-login activity after a non-standard login flow finishes with a real session.
- 源码注释: RecordSuccessfulLogin updates last-login activity after a non-standard login flow finishes with a real session.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- 无返回值。

### `func (s *AuthService) ApplyProviderDefaultSettingsOnFirstBind(ctx context.Context, userID int64, providerType string) error`

- 定义位置: [backend/internal/service/auth_oauth_first_bind.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_oauth_first_bind.go:16)
- 作用: ApplyProviderDefaultSettingsOnFirstBind applies provider-specific bootstrap settings the first time a user binds a third-party identity. The grant is idempotent per user/provider pair.
- 源码注释: ApplyProviderDefaultSettingsOnFirstBind applies provider-specific bootstrap settings the first time a user binds a third-party identity. The grant is idempotent per user/provider pair.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `providerType` (`string`): 参数 `providerType`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AuthService) applyProviderDefaultSettingsOnFirstBind(ctx context.Context, userID int64, providerType string) error`

- 定义位置: [backend/internal/service/auth_oauth_first_bind.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_oauth_first_bind.go:42)
- 作用: `AuthService` 的内部方法 `applyProviderDefaultSettingsOnFirstBind`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `providerType` (`string`): 参数 `providerType`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AuthService) EntClient() *dbent.Client`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:120)
- 作用: `AuthService` 的内部方法 `EntClient`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `*dbent.Client`

### `func (s *AuthService) Register(ctx context.Context, email, password string) (string, *User, error)`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:128)
- 作用: Register 用户注册，返回token和用户
- 源码注释: Register 用户注册，返回token和用户

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `email` (`string`): 邮箱地址。
- `password` (`string`): 参数 `password`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `*User`
- `error`

### `func (s *AuthService) RegisterWithVerification(ctx context.Context, email, password, verifyCode, promoCode, invitationCode, affiliateCode string) (string, *User, error)`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:133)
- 作用: RegisterWithVerification 用户注册（支持邮件验证、优惠码、邀请码和邀请返利码），返回token和用户。
- 源码注释: RegisterWithVerification 用户注册（支持邮件验证、优惠码、邀请码和邀请返利码），返回token和用户。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `email` (`string`): 邮箱地址。
- `password` (`string`): 参数 `password`，类型 `string`，具体语义需要结合调用上下文。
- `verifyCode` (`string`): 参数 `verifyCode`，类型 `string`，具体语义需要结合调用上下文。
- `promoCode` (`string`): 参数 `promoCode`，类型 `string`，具体语义需要结合调用上下文。
- `invitationCode` (`string`): 参数 `invitationCode`，类型 `string`，具体语义需要结合调用上下文。
- `affiliateCode` (`string`): 参数 `affiliateCode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `*User`
- `error`

### `func (s *AuthService) SendVerifyCode(ctx context.Context, email string) error`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:276)
- 作用: SendVerifyCode 发送邮箱验证码（同步方式）
- 源码注释: SendVerifyCode 发送邮箱验证码（同步方式）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `email` (`string`): 邮箱地址。
返回值:
- `error`

### `func (s *AuthService) SendVerifyCodeAsync(ctx context.Context, email string) (*SendVerifyCodeResult, error)`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:314)
- 作用: SendVerifyCodeAsync 异步发送邮箱验证码并返回倒计时
- 源码注释: SendVerifyCodeAsync 异步发送邮箱验证码并返回倒计时

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `email` (`string`): 邮箱地址。
返回值:
- `*SendVerifyCodeResult`
- `error`

### `func (s *AuthService) VerifyTurnstileForRegister(ctx context.Context, token, remoteIP, verifyCode string) error`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:369)
- 作用: VerifyTurnstileForRegister 在注册场景下验证 Turnstile。 当邮箱验证开启且已提交验证码时，说明验证码发送阶段已完成 Turnstile 校验， 此处跳过二次校验，避免一次性 token 在注册提交时重复使用导致误报失败。
- 源码注释: VerifyTurnstileForRegister 在注册场景下验证 Turnstile。 当邮箱验证开启且已提交验证码时，说明验证码发送阶段已完成 Turnstile 校验， 此处跳过二次校验，避免一次性 token 在注册提交时重复使用导致误报失败。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `token` (`string`): 访问令牌、临时令牌或通用 token。
- `remoteIP` (`string`): 参数 `remoteIP`，类型 `string`，具体语义需要结合调用上下文。
- `verifyCode` (`string`): 参数 `verifyCode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AuthService) VerifyTurnstile(ctx context.Context, token string, remoteIP string) error`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:378)
- 作用: VerifyTurnstile 验证Turnstile token
- 源码注释: VerifyTurnstile 验证Turnstile token

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `token` (`string`): 访问令牌、临时令牌或通用 token。
- `remoteIP` (`string`): 参数 `remoteIP`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AuthService) IsTurnstileEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:410)
- 作用: IsTurnstileEnabled 检查是否启用Turnstile验证
- 源码注释: IsTurnstileEnabled 检查是否启用Turnstile验证

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *AuthService) IsRegistrationEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:418)
- 作用: IsRegistrationEnabled 检查是否开放注册
- 源码注释: IsRegistrationEnabled 检查是否开放注册

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *AuthService) IsEmailVerifyEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:426)
- 作用: IsEmailVerifyEnabled 检查是否开启邮件验证
- 源码注释: IsEmailVerifyEnabled 检查是否开启邮件验证

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *AuthService) Login(ctx context.Context, email, password string) (string, *User, error)`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:434)
- 作用: Login 用户登录，返回JWT token
- 源码注释: Login 用户登录，返回JWT token

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `email` (`string`): 邮箱地址。
- `password` (`string`): 参数 `password`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `*User`
- `error`

### `func (s *AuthService) LoginOrRegisterOAuth(ctx context.Context, email, username string) (string, *User, error)`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:471)
- 作用: LoginOrRegisterOAuth 用于第三方 OAuth/SSO 登录： - 如果邮箱已存在：直接登录（不需要本地密码） - 如果邮箱不存在：创建新用户并登录 注意：该函数用于 LinuxDo OAuth 登录场景（不同于上游账号的 OAuth，例如 Claude/OpenAI/Gemini）。 为了满足现有数据库约束（需要密码哈希），新用户会生成随机密码并进行哈希保存。
- 源码注释: LoginOrRegisterOAuth 用于第三方 OAuth/SSO 登录： - 如果邮箱已存在：直接登录（不需要本地密码） - 如果邮箱不存在：创建新用户并登录 注意：该函数用于 LinuxDo OAuth 登录场景（不同于上游账号的 OAuth，例如 Claude/OpenAI/Gemini）。 为了满足现有数据库约束（需要密码哈希），新用户会生成随机密码并进行哈希保存。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `email` (`string`): 邮箱地址。
- `username` (`string`): 参数 `username`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `*User`
- `error`

### `func (s *AuthService) LoginOrRegisterOAuthWithTokenPair(ctx context.Context, email, username, invitationCode, affiliateCode string) (*TokenPair, *User, error)`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:567)
- 作用: LoginOrRegisterOAuthWithTokenPair 用于第三方 OAuth/SSO 登录，返回完整的 TokenPair。 与 LoginOrRegisterOAuth 功能相同，但返回 TokenPair 而非单个 token。 invitationCode 仅在邀请码注册模式下新用户注册时使用；已有账号登录时忽略。 affiliateCode 用于邀请返利绑定，仅在新用户注册时使用。
- 源码注释: LoginOrRegisterOAuthWithTokenPair 用于第三方 OAuth/SSO 登录，返回完整的 TokenPair。 与 LoginOrRegisterOAuth 功能相同，但返回 TokenPair 而非单个 token。 invitationCode 仅在邀请码注册模式下新用户注册时使用；已有账号登录时忽略。 affiliateCode 用于邀请返利绑定，仅在新用户注册时使用。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `email` (`string`): 邮箱地址。
- `username` (`string`): 参数 `username`，类型 `string`，具体语义需要结合调用上下文。
- `invitationCode` (`string`): 参数 `invitationCode`，类型 `string`，具体语义需要结合调用上下文。
- `affiliateCode` (`string`): 参数 `affiliateCode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*TokenPair`
- `*User`
- `error`

### `func (s *AuthService) assignSubscriptions(ctx context.Context, userID int64, items []DefaultSubscriptionSetting, notes string)`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:719)
- 作用: `AuthService` 的内部方法 `assignSubscriptions`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `items` (`[]DefaultSubscriptionSetting`): 参数 `items`，类型 `[]DefaultSubscriptionSetting`，具体语义需要结合调用上下文。
- `notes` (`string`): 参数 `notes`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *AuthService) resolveSignupGrantPlan(ctx context.Context, signupSource string) signupGrantPlan`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:735)
- 作用: `AuthService` 的内部方法 `resolveSignupGrantPlan`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `signupSource` (`string`): 参数 `signupSource`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `signupGrantPlan`

### `func (s *AuthService) bindOAuthAffiliate(ctx context.Context, userID int64, affiliateCode string)`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:789)
- 作用: bindOAuthAffiliate initializes the affiliate profile and binds the inviter for an OAuth-registered user. Failures are logged but never block registration.
- 源码注释: bindOAuthAffiliate initializes the affiliate profile and binds the inviter for an OAuth-registered user. Failures are logged but never block registration.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `affiliateCode` (`string`): 参数 `affiliateCode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *AuthService) postAuthUserBootstrap(ctx context.Context, user *User, signupSource string, touchLogin bool)`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:803)
- 作用: `AuthService` 的内部方法 `postAuthUserBootstrap`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `user` (`*User`): 用户对象。
- `signupSource` (`string`): 参数 `signupSource`，类型 `string`，具体语义需要结合调用上下文。
- `touchLogin` (`bool`): 参数 `touchLogin`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *AuthService) updateUserSignupSource(ctx context.Context, userID int64, signupSource string)`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:818)
- 作用: `AuthService` 的内部方法 `updateUserSignupSource`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `signupSource` (`string`): 参数 `signupSource`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *AuthService) touchUserLogin(ctx context.Context, userID int64)`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:832)
- 作用: `AuthService` 的内部方法 `touchUserLogin`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- 无返回值。

### `func (s *AuthService) backfillEmailIdentityOnSuccessfulLogin(ctx context.Context, user *User)`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:845)
- 作用: `AuthService` 的内部方法 `backfillEmailIdentityOnSuccessfulLogin`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `user` (`*User`): 用户对象。
返回值:
- 无返回值。

### `func (s *AuthService) shouldApplyEmailFirstBindDefaults(ctx context.Context, userID int64, identity *dbent.AuthIdentity, created bool) bool`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:857)
- 作用: `AuthService` 的内部方法 `shouldApplyEmailFirstBindDefaults`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `identity` (`*dbent.AuthIdentity`): 参数 `identity`，类型 `*dbent.AuthIdentity`，具体语义需要结合调用上下文。
- `created` (`bool`): 参数 `created`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *AuthService) hasProviderGrantRecord(ctx context.Context, userID int64, providerType string, grantReason string) (bool, error)`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:896)
- 作用: `AuthService` 的内部方法 `hasProviderGrantRecord`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `providerType` (`string`): 参数 `providerType`，类型 `string`，具体语义需要结合调用上下文。
- `grantReason` (`string`): 参数 `grantReason`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`
- `error`

### `func (s *AuthService) ensureEmailAuthIdentity(ctx context.Context, user *User, source string) (*dbent.AuthIdentity, bool)`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:920)
- 作用: `AuthService` 的内部方法 `ensureEmailAuthIdentity`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `user` (`*User`): 用户对象。
- `source` (`string`): 参数 `source`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*dbent.AuthIdentity`
- `bool`

### `func (s *AuthService) validateRegistrationEmailPolicy(ctx context.Context, email string) error`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:1006)
- 作用: `AuthService` 的内部方法 `validateRegistrationEmailPolicy`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `email` (`string`): 邮箱地址。
返回值:
- `error`

### `func (s *AuthService) ValidateToken(tokenString string) (*JWTClaims, error)`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:1033)
- 作用: ValidateToken 验证JWT token并返回用户声明
- 源码注释: ValidateToken 验证JWT token并返回用户声明

参数:
- `tokenString` (`string`): 参数 `tokenString`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*JWTClaims`
- `error`

### `func (s *AuthService) GenerateToken(user *User) (string, error)`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:1094)
- 作用: GenerateToken 生成JWT access token 使用新的access_token_expire_minutes配置项（如果配置了），否则回退到expire_hour
- 源码注释: GenerateToken 生成JWT access token 使用新的access_token_expire_minutes配置项（如果配置了），否则回退到expire_hour

参数:
- `user` (`*User`): 用户对象。
返回值:
- `string`
- `error`

### `func (s *AuthService) GetAccessTokenExpiresIn() int`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:1127)
- 作用: GetAccessTokenExpiresIn 返回Access Token的有效期（秒） 用于前端设置刷新定时器
- 源码注释: GetAccessTokenExpiresIn 返回Access Token的有效期（秒） 用于前端设置刷新定时器

参数:
- 无参数。
返回值:
- `int`

### `func (s *AuthService) HashPassword(password string) (string, error)`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:1135)
- 作用: HashPassword 使用bcrypt加密密码
- 源码注释: HashPassword 使用bcrypt加密密码

参数:
- `password` (`string`): 参数 `password`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func (s *AuthService) CheckPassword(password, hashedPassword string) bool`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:1144)
- 作用: CheckPassword 验证密码是否匹配
- 源码注释: CheckPassword 验证密码是否匹配

参数:
- `password` (`string`): 参数 `password`，类型 `string`，具体语义需要结合调用上下文。
- `hashedPassword` (`string`): 布尔控制参数 `hashedPassword`，用于开关或条件判断。
返回值:
- `bool`

### `func (s *AuthService) RefreshToken(ctx context.Context, oldTokenString string) (string, error)`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:1150)
- 作用: RefreshToken 刷新token
- 源码注释: RefreshToken 刷新token

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `oldTokenString` (`string`): 参数 `oldTokenString`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func (s *AuthService) IsPasswordResetEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:1184)
- 作用: IsPasswordResetEnabled 检查是否启用密码重置功能 要求：必须同时开启邮件验证且 SMTP 配置正确
- 源码注释: IsPasswordResetEnabled 检查是否启用密码重置功能 要求：必须同时开启邮件验证且 SMTP 配置正确

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *AuthService) preparePasswordReset(ctx context.Context, email, frontendBaseURL string) (string, string, bool)`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:1198)
- 作用: preparePasswordReset validates the password reset request and returns necessary data Returns (siteName, resetURL, shouldProceed) shouldProceed is false when we should silently return success (to prevent enumeration)
- 源码注释: preparePasswordReset validates the password reset request and returns necessary data Returns (siteName, resetURL, shouldProceed) shouldProceed is false when we should silently return success (to prevent enumeration)

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `email` (`string`): 邮箱地址。
- `frontendBaseURL` (`string`): 参数 `frontendBaseURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `string`
- `bool`

### `func (s *AuthService) RequestPasswordReset(ctx context.Context, email, frontendBaseURL string) error`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:1231)
- 作用: RequestPasswordReset 请求密码重置（同步发送） Security: Returns the same response regardless of whether the email exists (prevent user enumeration)
- 源码注释: RequestPasswordReset 请求密码重置（同步发送） Security: Returns the same response regardless of whether the email exists (prevent user enumeration)

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `email` (`string`): 邮箱地址。
- `frontendBaseURL` (`string`): 参数 `frontendBaseURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AuthService) RequestPasswordResetAsync(ctx context.Context, email, frontendBaseURL string) error`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:1255)
- 作用: RequestPasswordResetAsync 异步请求密码重置（队列发送） Security: Returns the same response regardless of whether the email exists (prevent user enumeration)
- 源码注释: RequestPasswordResetAsync 异步请求密码重置（队列发送） Security: Returns the same response regardless of whether the email exists (prevent user enumeration)

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `email` (`string`): 邮箱地址。
- `frontendBaseURL` (`string`): 参数 `frontendBaseURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AuthService) ResetPassword(ctx context.Context, email, token, newPassword string) error`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:1279)
- 作用: ResetPassword 重置密码 Security: Increments TokenVersion to invalidate all existing JWT tokens
- 源码注释: ResetPassword 重置密码 Security: Increments TokenVersion to invalidate all existing JWT tokens

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `email` (`string`): 邮箱地址。
- `token` (`string`): 访问令牌、临时令牌或通用 token。
- `newPassword` (`string`): 参数 `newPassword`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AuthService) GenerateTokenPair(ctx context.Context, user *User, familyID string) (*TokenPair, error)`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:1351)
- 作用: GenerateTokenPair 生成Access Token和Refresh Token对 familyID: 可选的Token家族ID，用于Token轮转时保持家族关系
- 源码注释: GenerateTokenPair 生成Access Token和Refresh Token对 familyID: 可选的Token家族ID，用于Token轮转时保持家族关系

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `user` (`*User`): 用户对象。
- `familyID` (`string`): `familyID` 对应的业务 ID。
返回值:
- `*TokenPair`
- `error`

### `func (s *AuthService) generateRefreshToken(ctx context.Context, user *User, familyID string) (string, error)`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:1377)
- 作用: generateRefreshToken 生成并存储Refresh Token
- 源码注释: generateRefreshToken 生成并存储Refresh Token

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `user` (`*User`): 用户对象。
- `familyID` (`string`): `familyID` 对应的业务 ID。
返回值:
- `string`
- `error`

### `func (s *AuthService) RefreshTokenPair(ctx context.Context, refreshToken string) (*TokenPairWithUser, error)`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:1430)
- 作用: RefreshTokenPair 使用Refresh Token刷新Token对 实现Token轮转：每次刷新都会生成新的Refresh Token，旧Token立即失效
- 源码注释: RefreshTokenPair 使用Refresh Token刷新Token对 实现Token轮转：每次刷新都会生成新的Refresh Token，旧Token立即失效

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `refreshToken` (`string`): 上游刷新令牌。
返回值:
- `*TokenPairWithUser`
- `error`

### `func (s *AuthService) RevokeRefreshToken(ctx context.Context, refreshToken string) error`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:1506)
- 作用: RevokeRefreshToken 撤销单个Refresh Token
- 源码注释: RevokeRefreshToken 撤销单个Refresh Token

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `refreshToken` (`string`): 上游刷新令牌。
返回值:
- `error`

### `func (s *AuthService) RevokeAllUserSessions(ctx context.Context, userID int64) error`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:1520)
- 作用: RevokeAllUserSessions 撤销用户的所有会话（所有Refresh Token） 用于密码更改或用户主动登出所有设备
- 源码注释: RevokeAllUserSessions 撤销用户的所有会话（所有Refresh Token） 用于密码更改或用户主动登出所有设备

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `error`

### `func (s *AuthService) RevokeAllUserTokens(ctx context.Context, userID int64) error`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:1530)
- 作用: RevokeAllUserTokens invalidates both stateless access tokens and refresh sessions. Access/refresh token verification both depend on TokenVersion, so bumping it provides immediate revocation even if refresh-token cache cleanup later fails.
- 源码注释: RevokeAllUserTokens invalidates both stateless access tokens and refresh sessions. Access/refresh token verification both depend on TokenVersion, so bumping it provides immediate revocation even if refresh-token cache cleanup later fails.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `error`

