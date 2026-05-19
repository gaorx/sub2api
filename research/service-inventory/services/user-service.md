# UserService

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:207)
- 作用: UserService 用户服务
- 源码注释: UserService 用户服务
- 方法数量: 31

## 相关构造/Provider 函数

### `func NewUserService(userRepo UserRepository, settingRepo SettingRepository, authCacheInvalidator APIKeyAuthCacheInvalidator, billingCache BillingCache) *UserService`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:217)
- 作用: NewUserService 创建用户服务实例

参数:
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `authCacheInvalidator` (`APIKeyAuthCacheInvalidator`): 参数 `authCacheInvalidator`，类型 `APIKeyAuthCacheInvalidator`，具体语义需要结合调用上下文。
- `billingCache` (`BillingCache`): 参数 `billingCache`，类型 `BillingCache`，具体语义需要结合调用上下文。
返回值:
- `*UserService`

## 方法清单

### `func (s *UserService) GetFirstAdmin(ctx context.Context) (*User, error)`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:227)
- 作用: GetFirstAdmin 获取首个管理员用户（用于 Admin API Key 认证）
- 源码注释: GetFirstAdmin 获取首个管理员用户（用于 Admin API Key 认证）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*User`
- `error`

### `func (s *UserService) GetProfile(ctx context.Context, userID int64) (*User, error)`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:236)
- 作用: GetProfile 获取用户资料
- 源码注释: GetProfile 获取用户资料

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `*User`
- `error`

### `func (s *UserService) GetProfileIdentitySummaries(ctx context.Context, userID int64, user *User) (UserIdentitySummarySet, error)`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:248)
- 作用: 获取 `ProfileIdentitySummaries` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `user` (`*User`): 用户对象。
返回值:
- `UserIdentitySummarySet`
- `error`

### `func (s *UserService) applyExplicitProviderAvailability(ctx context.Context, summaries *UserIdentitySummarySet)`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:273)
- 作用: `UserService` 的内部方法 `applyExplicitProviderAvailability`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `summaries` (`*UserIdentitySummarySet`): 参数 `summaries`，类型 `*UserIdentitySummarySet`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *UserService) PrepareIdentityBindingStart(_ context.Context, req StartUserIdentityBindingRequest) (*StartUserIdentityBindingResult, error)`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:317)
- 作用: `UserService` 的内部方法 `PrepareIdentityBindingStart`，用于处理该服务职责范围内的子流程。

参数:
- `_` (`context.Context`): 参数 `_`，类型 `context.Context`，具体语义需要结合调用上下文。
- `req` (`StartUserIdentityBindingRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*StartUserIdentityBindingResult`
- `error`

### `func (s *UserService) UnbindUserAuthProvider(ctx context.Context, userID int64, provider string) (*User, error)`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:336)
- 作用: `UserService` 的内部方法 `UnbindUserAuthProvider`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `provider` (`string`): 参数 `provider`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*User`
- `error`

### `func (s *UserService) UnbindUserAuthProviderWithResult(ctx context.Context, userID int64, provider string) (*User, bool, error)`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:341)
- 作用: `UserService` 的内部方法 `UnbindUserAuthProviderWithResult`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `provider` (`string`): 参数 `provider`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*User`
- `bool`
- `error`

### `func (s *UserService) UpdateProfile(ctx context.Context, userID int64, req UpdateProfileRequest) (*User, error)`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:378)
- 作用: UpdateProfile 更新用户资料
- 源码注释: UpdateProfile 更新用户资料

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `req` (`UpdateProfileRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*User`
- `error`

### `func (s *UserService) updateProfile(ctx context.Context, userID int64, req UpdateProfileRequest) (*User, int, error)`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:407)
- 作用: `UserService` 的内部方法 `updateProfile`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `req` (`UpdateProfileRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*User`
- `int`
- `error`

### `func (s *UserService) SetAvatar(ctx context.Context, userID int64, raw string) (*UserAvatar, error)`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:461)
- 作用: `UserService` 的内部方法 `SetAvatar`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `*UserAvatar`
- `error`

### `func (s *UserService) buildEmailIdentitySummary(user *User, records []UserAuthIdentityRecord) UserIdentitySummary`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:608)
- 作用: `UserService` 的内部方法 `buildEmailIdentitySummary`，用于处理该服务职责范围内的子流程。

参数:
- `user` (`*User`): 用户对象。
- `records` (`[]UserAuthIdentityRecord`): 参数 `records`，类型 `[]UserAuthIdentityRecord`，具体语义需要结合调用上下文。
返回值:
- `UserIdentitySummary`

### `func (s *UserService) buildProviderIdentitySummary(provider string, user *User, records []UserAuthIdentityRecord) UserIdentitySummary`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:656)
- 作用: `UserService` 的内部方法 `buildProviderIdentitySummary`，用于处理该服务职责范围内的子流程。

参数:
- `provider` (`string`): 参数 `provider`，类型 `string`，具体语义需要结合调用上下文。
- `user` (`*User`): 用户对象。
- `records` (`[]UserAuthIdentityRecord`): 参数 `records`，类型 `[]UserAuthIdentityRecord`，具体语义需要结合调用上下文。
返回值:
- `UserIdentitySummary`

### `func (s *UserService) canUnbindProvider(provider string, user *User, records []UserAuthIdentityRecord) bool`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:690)
- 作用: `UserService` 的内部方法 `canUnbindProvider`，用于处理该服务职责范围内的子流程。

参数:
- `provider` (`string`): 参数 `provider`，类型 `string`，具体语义需要结合调用上下文。
- `user` (`*User`): 用户对象。
- `records` (`[]UserAuthIdentityRecord`): 参数 `records`，类型 `[]UserAuthIdentityRecord`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *UserService) canUseEmailAsSignInMethod(user *User, records []UserAuthIdentityRecord) bool`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:711)
- 作用: `UserService` 的内部方法 `canUseEmailAsSignInMethod`，用于处理该服务职责范围内的子流程。

参数:
- `user` (`*User`): 用户对象。
- `records` (`[]UserAuthIdentityRecord`): 参数 `records`，类型 `[]UserAuthIdentityRecord`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *UserService) listUserAuthIdentities(ctx context.Context, userID int64) ([]UserAuthIdentityRecord, error)`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:749)
- 作用: `UserService` 的内部方法 `listUserAuthIdentities`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `[]UserAuthIdentityRecord`
- `error`

### `func (s *UserService) ChangePassword(ctx context.Context, userID int64, req ChangePasswordRequest) error`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:918)
- 作用: ChangePassword 修改密码 Security: Increments TokenVersion to invalidate all existing JWT tokens
- 源码注释: ChangePassword 修改密码 Security: Increments TokenVersion to invalidate all existing JWT tokens

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `req` (`ChangePasswordRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `error`

### `func (s *UserService) GetByID(ctx context.Context, id int64) (*User, error)`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:945)
- 作用: GetByID 根据ID获取用户（管理员功能）
- 源码注释: GetByID 根据ID获取用户（管理员功能）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*User`
- `error`

### `func (s *UserService) TouchLastActive(ctx context.Context, userID int64)`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:967)
- 作用: TouchLastActive 通过防抖更新 users.last_active_at，减少鉴权热路径写放大。 该操作为尽力而为，不应中断正常请求。
- 源码注释: TouchLastActive 通过防抖更新 users.last_active_at，减少鉴权热路径写放大。 该操作为尽力而为，不应中断正常请求。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- 无返回值。

### `func (s *UserService) TouchLastActiveForUser(ctx context.Context, user *User)`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:981)
- 作用: TouchLastActiveForUser 使用已加载的用户信息更新 last_active_at，避免重复读取数据库。
- 源码注释: TouchLastActiveForUser 使用已加载的用户信息更新 last_active_at，避免重复读取数据库。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `user` (`*User`): 用户对象。
返回值:
- 无返回值。

### `func (s *UserService) hydrateUserAvatar(ctx context.Context, user *User) error`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:1025)
- 作用: `UserService` 的内部方法 `hydrateUserAvatar`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `user` (`*User`): 用户对象。
返回值:
- `error`

### `func (s *UserService) List(ctx context.Context, params pagination.PaginationParams) ([]User, *pagination.PaginationResult, error)`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:1039)
- 作用: List 获取用户列表（管理员功能）
- 源码注释: List 获取用户列表（管理员功能）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `params` (`pagination.PaginationParams`): 分页、列表或查询参数对象。
返回值:
- `[]User`
- `*pagination.PaginationResult`
- `error`

### `func (s *UserService) UpdateBalance(ctx context.Context, userID int64, amount float64) error`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:1048)
- 作用: UpdateBalance 更新用户余额（管理员功能）
- 源码注释: UpdateBalance 更新用户余额（管理员功能）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `amount` (`float64`): 金额值。
返回值:
- `error`

### `func (s *UserService) UpdateConcurrency(ctx context.Context, userID int64, concurrency int) error`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:1073)
- 作用: UpdateConcurrency 更新用户并发数（管理员功能）
- 源码注释: UpdateConcurrency 更新用户并发数（管理员功能）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `concurrency` (`int`): 参数 `concurrency`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *UserService) UpdateStatus(ctx context.Context, userID int64, status string) error`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:1084)
- 作用: UpdateStatus 更新用户状态（管理员功能）
- 源码注释: UpdateStatus 更新用户状态（管理员功能）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `status` (`string`): 状态值，通常用于筛选、判断或更新。
返回值:
- `error`

### `func (s *UserService) Delete(ctx context.Context, userID int64) error`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:1103)
- 作用: Delete 删除用户（管理员功能）
- 源码注释: Delete 删除用户（管理员功能）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `error`

### `func (s *UserService) SendNotifyEmailCode(ctx context.Context, userID int64, email string, emailService *EmailService, cache EmailCache) error`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:1114)
- 作用: SendNotifyEmailCode sends a verification code to the extra notification email.
- 源码注释: SendNotifyEmailCode sends a verification code to the extra notification email.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `email` (`string`): 邮箱地址。
- `emailService` (`*EmailService`): 参数 `emailService`，类型 `*EmailService`，具体语义需要结合调用上下文。
- `cache` (`EmailCache`): 参数 `cache`，类型 `EmailCache`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *UserService) sendNotifyVerifyEmail(ctx context.Context, emailService *EmailService, email, code string) error`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:1172)
- 作用: sendNotifyVerifyEmail builds and sends the verification email.
- 源码注释: sendNotifyVerifyEmail builds and sends the verification email.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `emailService` (`*EmailService`): 参数 `emailService`，类型 `*EmailService`，具体语义需要结合调用上下文。
- `email` (`string`): 邮箱地址。
- `code` (`string`): 验证码、授权码、兑换码或其他短码。
返回值:
- `error`

### `func (s *UserService) VerifyAndAddNotifyEmail(ctx context.Context, userID int64, email, code string, cache EmailCache) error`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:1185)
- 作用: VerifyAndAddNotifyEmail verifies the code and adds the email to user's extra emails.
- 源码注释: VerifyAndAddNotifyEmail verifies the code and adds the email to user's extra emails.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `email` (`string`): 邮箱地址。
- `code` (`string`): 验证码、授权码、兑换码或其他短码。
- `cache` (`EmailCache`): 参数 `cache`，类型 `EmailCache`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *UserService) addOrVerifyNotifyEmail(ctx context.Context, userID int64, email string) error`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:1223)
- 作用: addOrVerifyNotifyEmail adds the email to user's extra notification emails or marks it as verified. Note: concurrent calls for the same user could race on the read-modify-write of BalanceNotifyExtraEmails. The window is small (requires two verify flows completing simultaneously), and the worst case is a duplicate entry which is harmless.
- 源码注释: addOrVerifyNotifyEmail adds the email to user's extra notification emails or marks it as verified. Note: concurrent calls for the same user could race on the read-modify-write of BalanceNotifyExtraEmails. The window is small (requires two verify flows completing simultaneously), and the worst case is a duplicate entry which is harmless.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `email` (`string`): 邮箱地址。
返回值:
- `error`

### `func (s *UserService) RemoveNotifyEmail(ctx context.Context, userID int64, email string) error`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:1249)
- 作用: RemoveNotifyEmail removes an email from user's extra notification emails.
- 源码注释: RemoveNotifyEmail removes an email from user's extra notification emails.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `email` (`string`): 邮箱地址。
返回值:
- `error`

### `func (s *UserService) ToggleNotifyEmail(ctx context.Context, userID int64, email string, disabled bool) error`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:1272)
- 作用: ToggleNotifyEmail toggles the disabled state of a notification email entry.
- 源码注释: ToggleNotifyEmail toggles the disabled state of a notification email entry.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `email` (`string`): 邮箱地址。
- `disabled` (`bool`): 参数 `disabled`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `error`

