# BalanceNotifyService

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:41)
- 作用: BalanceNotifyService handles balance and quota threshold notifications.
- 源码注释: BalanceNotifyService handles balance and quota threshold notifications.
- 方法数量: 18

## 相关构造/Provider 函数

### `func NewBalanceNotifyService(emailService *EmailService, settingRepo SettingRepository, accountRepo AccountQuotaReader) *BalanceNotifyService`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:48)
- 作用: NewBalanceNotifyService creates a new BalanceNotifyService.

参数:
- `emailService` (`*EmailService`): 参数 `emailService`，类型 `*EmailService`，具体语义需要结合调用上下文。
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `accountRepo` (`AccountQuotaReader`): 参数 `accountRepo`，类型 `AccountQuotaReader`，具体语义需要结合调用上下文。
返回值:
- `*BalanceNotifyService`

### `func ProvideBalanceNotifyService(emailService *EmailService, settingRepo SettingRepository, accountRepo AccountRepository) *BalanceNotifyService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:532)
- 作用: ProvideBalanceNotifyService creates BalanceNotifyService

参数:
- `emailService` (`*EmailService`): 参数 `emailService`，类型 `*EmailService`，具体语义需要结合调用上下文。
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
返回值:
- `*BalanceNotifyService`

## 方法清单

### `func (s *BalanceNotifyService) CheckBalanceAfterDeduction(ctx context.Context, user *User, oldBalance, cost float64)`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:67)
- 作用: CheckBalanceAfterDeduction checks if balance crossed below threshold after deduction. Notification is sent only on first crossing: oldBalance >= threshold && newBalance < threshold.
- 源码注释: CheckBalanceAfterDeduction checks if balance crossed below threshold after deduction. Notification is sent only on first crossing: oldBalance >= threshold && newBalance < threshold.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `user` (`*User`): 用户对象。
- `oldBalance` (`float64`): 参数 `oldBalance`，类型 `float64`，具体语义需要结合调用上下文。
- `cost` (`float64`): 成本、费用或扣费金额。
返回值:
- 无返回值。

### `func (s *BalanceNotifyService) canNotifyBalance(user *User) bool`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:83)
- 作用: canNotifyBalance checks nil guards and user-level toggle.
- 源码注释: canNotifyBalance checks nil guards and user-level toggle.

参数:
- `user` (`*User`): 用户对象。
返回值:
- `bool`

### `func (s *BalanceNotifyService) resolveUserEffectiveThreshold(ctx context.Context, user *User) (effectiveThreshold float64, rechargeURL string, ok bool)`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:92)
- 作用: resolveUserEffectiveThreshold reads global + user config, returns the effective threshold. Returns ok=false when notifications should be skipped.
- 源码注释: resolveUserEffectiveThreshold reads global + user config, returns the effective threshold. Returns ok=false when notifications should be skipped.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `user` (`*User`): 用户对象。
返回值:
- `effectiveThreshold float64`
- `rechargeURL string`
- `ok bool`

### `func (s *BalanceNotifyService) dispatchBalanceLowEmail(ctx context.Context, user *User, newBalance, threshold float64, rechargeURL string)`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:117)
- 作用: dispatchBalanceLowEmail collects recipients and sends the alert in a goroutine.
- 源码注释: dispatchBalanceLowEmail collects recipients and sends the alert in a goroutine.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `user` (`*User`): 用户对象。
- `newBalance` (`float64`): 参数 `newBalance`，类型 `float64`，具体语义需要结合调用上下文。
- `threshold` (`float64`): 参数 `threshold`，类型 `float64`，具体语义需要结合调用上下文。
- `rechargeURL` (`string`): 参数 `rechargeURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *BalanceNotifyService) CheckAccountQuotaAfterIncrement(ctx context.Context, account *Account, cost float64, quotaState *AccountQuotaState)`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:178)
- 作用: CheckAccountQuotaAfterIncrement checks if any quota dimension crossed above its notify threshold. When quotaState is non-nil (from DB transaction RETURNING), it is used directly for threshold checking, avoiding a separate DB read. Otherwise it falls back to fetching fresh account data.
- 源码注释: CheckAccountQuotaAfterIncrement checks if any quota dimension crossed above its notify threshold. When quotaState is non-nil (from DB transaction RETURNING), it is used directly for threshold checking, avoiding a separate DB read. Otherwise it falls back to fetching fresh account data.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `cost` (`float64`): 成本、费用或扣费金额。
- `quotaState` (`*AccountQuotaState`): 参数 `quotaState`，类型 `*AccountQuotaState`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *BalanceNotifyService) fetchFreshAccount(ctx context.Context, snapshot *Account) *Account`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:203)
- 作用: fetchFreshAccount loads the latest account from DB; falls back to the snapshot on error.
- 源码注释: fetchFreshAccount loads the latest account from DB; falls back to the snapshot on error.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `snapshot` (`*Account`): 参数 `snapshot`，类型 `*Account`，具体语义需要结合调用上下文。
返回值:
- `*Account`

### `func (s *BalanceNotifyService) checkQuotaDimCrossings(account *Account, dims []quotaDim, cost float64, adminEmails []string, siteName string)`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:218)
- 作用: checkQuotaDimCrossings iterates pre-built quota dimensions and sends alerts for threshold crossings. Pre-increment value is reconstructed as currentUsed - cost to detect the crossing moment.
- 源码注释: checkQuotaDimCrossings iterates pre-built quota dimensions and sends alerts for threshold crossings. Pre-increment value is reconstructed as currentUsed - cost to detect the crossing moment.

参数:
- `account` (`*Account`): 账号对象。
- `dims` (`[]quotaDim`): 参数 `dims`，类型 `[]quotaDim`，具体语义需要结合调用上下文。
- `cost` (`float64`): 成本、费用或扣费金额。
- `adminEmails` (`[]string`): 参数 `adminEmails`，类型 `[]string`，具体语义需要结合调用上下文。
- `siteName` (`string`): 参数 `siteName`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *BalanceNotifyService) asyncSendQuotaAlert(adminEmails []string, accountID int64, accountName, platform string, dim quotaDim, newUsed, effectiveThreshold float64, siteName string)`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:236)
- 作用: asyncSendQuotaAlert sends quota alert email in a goroutine with panic recovery.
- 源码注释: asyncSendQuotaAlert sends quota alert email in a goroutine with panic recovery.

参数:
- `adminEmails` (`[]string`): 参数 `adminEmails`，类型 `[]string`，具体语义需要结合调用上下文。
- `accountID` (`int64`): 目标账号 ID。
- `accountName` (`string`): 参数 `accountName`，类型 `string`，具体语义需要结合调用上下文。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `dim` (`quotaDim`): 参数 `dim`，类型 `quotaDim`，具体语义需要结合调用上下文。
- `newUsed` (`float64`): 参数 `newUsed`，类型 `float64`，具体语义需要结合调用上下文。
- `effectiveThreshold` (`float64`): 参数 `effectiveThreshold`，类型 `float64`，具体语义需要结合调用上下文。
- `siteName` (`string`): 参数 `siteName`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *BalanceNotifyService) getBalanceNotifyConfig(ctx context.Context) (enabled bool, threshold float64, rechargeURL string)`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:248)
- 作用: getBalanceNotifyConfig reads global balance notification settings.
- 源码注释: getBalanceNotifyConfig reads global balance notification settings.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `enabled bool`
- `threshold float64`
- `rechargeURL string`

### `func (s *BalanceNotifyService) isAccountQuotaNotifyEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:265)
- 作用: isAccountQuotaNotifyEnabled checks the global account quota notification toggle.
- 源码注释: isAccountQuotaNotifyEnabled checks the global account quota notification toggle.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *BalanceNotifyService) getAccountQuotaNotifyEmails(ctx context.Context) []string`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:275)
- 作用: getAccountQuotaNotifyEmails reads admin notification emails from settings, filtering out disabled and unverified entries.
- 源码注释: getAccountQuotaNotifyEmails reads admin notification emails from settings, filtering out disabled and unverified entries.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]string`

### `func (s *BalanceNotifyService) getSiteName(ctx context.Context) string`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:290)
- 作用: getSiteName reads site name from settings with fallback.
- 源码注释: getSiteName reads site name from settings with fallback.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `string`

### `func (s *BalanceNotifyService) collectBalanceNotifyRecipients(user *User) []string`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:322)
- 作用: collectBalanceNotifyRecipients returns verified, non-disabled email recipients. Only emails with verified=true and disabled=false are included.
- 源码注释: collectBalanceNotifyRecipients returns verified, non-disabled email recipients. Only emails with verified=true and disabled=false are included.

参数:
- `user` (`*User`): 用户对象。
返回值:
- `[]string`

### `func (s *BalanceNotifyService) sendEmails(recipients []string, subject, body string, logAttrs ...any)`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:327)
- 作用: sendEmails sends an email to all recipients with shared timeout and error logging.
- 源码注释: sendEmails sends an email to all recipients with shared timeout and error logging.

参数:
- `recipients` (`[]string`): 参数 `recipients`，类型 `[]string`，具体语义需要结合调用上下文。
- `subject` (`string`): 参数 `subject`，类型 `string`，具体语义需要结合调用上下文。
- `body` (`string`): 原始请求体或响应体字节内容。
- `logAttrs` (`...any`): 参数 `logAttrs`，类型 `...any`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *BalanceNotifyService) sendBalanceLowEmails(recipients []string, userName, userEmail string, balance, threshold float64, siteName, rechargeURL string)`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:345)
- 作用: sendBalanceLowEmails sends balance low notification to all recipients.
- 源码注释: sendBalanceLowEmails sends balance low notification to all recipients.

参数:
- `recipients` (`[]string`): 参数 `recipients`，类型 `[]string`，具体语义需要结合调用上下文。
- `userName` (`string`): 参数 `userName`，类型 `string`，具体语义需要结合调用上下文。
- `userEmail` (`string`): 参数 `userEmail`，类型 `string`，具体语义需要结合调用上下文。
- `balance` (`float64`): 参数 `balance`，类型 `float64`，具体语义需要结合调用上下文。
- `threshold` (`float64`): 参数 `threshold`，类型 `float64`，具体语义需要结合调用上下文。
- `siteName` (`string`): 参数 `siteName`，类型 `string`，具体语义需要结合调用上下文。
- `rechargeURL` (`string`): 参数 `rechargeURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *BalanceNotifyService) sendQuotaAlertEmails(adminEmails []string, accountID int64, accountName, platform string, dim quotaDim, used float64, siteName string)`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:356)
- 作用: sendQuotaAlertEmails sends quota alert notification to admin emails.
- 源码注释: sendQuotaAlertEmails sends quota alert notification to admin emails.

参数:
- `adminEmails` (`[]string`): 参数 `adminEmails`，类型 `[]string`，具体语义需要结合调用上下文。
- `accountID` (`int64`): 目标账号 ID。
- `accountName` (`string`): 参数 `accountName`，类型 `string`，具体语义需要结合调用上下文。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `dim` (`quotaDim`): 参数 `dim`，类型 `quotaDim`，具体语义需要结合调用上下文。
- `used` (`float64`): 参数 `used`，类型 `float64`，具体语义需要结合调用上下文。
- `siteName` (`string`): 参数 `siteName`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *BalanceNotifyService) buildBalanceLowEmailBody(userName string, balance, threshold float64, siteName, rechargeURL string) string`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:464)
- 作用: buildBalanceLowEmailBody builds HTML email for balance low notification.
- 源码注释: buildBalanceLowEmailBody builds HTML email for balance low notification.

参数:
- `userName` (`string`): 参数 `userName`，类型 `string`，具体语义需要结合调用上下文。
- `balance` (`float64`): 参数 `balance`，类型 `float64`，具体语义需要结合调用上下文。
- `threshold` (`float64`): 参数 `threshold`，类型 `float64`，具体语义需要结合调用上下文。
- `siteName` (`string`): 参数 `siteName`，类型 `string`，具体语义需要结合调用上下文。
- `rechargeURL` (`string`): 参数 `rechargeURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (s *BalanceNotifyService) buildQuotaAlertEmailBody(accountID int64, accountName, platform, dimLabel string, used, limit, remaining float64, thresholdDisplay, siteName string) string`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:473)
- 作用: buildQuotaAlertEmailBody builds HTML email for account quota alert.
- 源码注释: buildQuotaAlertEmailBody builds HTML email for account quota alert.

参数:
- `accountID` (`int64`): 目标账号 ID。
- `accountName` (`string`): 参数 `accountName`，类型 `string`，具体语义需要结合调用上下文。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `dimLabel` (`string`): 参数 `dimLabel`，类型 `string`，具体语义需要结合调用上下文。
- `used` (`float64`): 参数 `used`，类型 `float64`，具体语义需要结合调用上下文。
- `limit` (`float64`): 参数 `limit`，类型 `float64`，具体语义需要结合调用上下文。
- `remaining` (`float64`): 参数 `remaining`，类型 `float64`，具体语义需要结合调用上下文。
- `thresholdDisplay` (`string`): 参数 `thresholdDisplay`，类型 `string`，具体语义需要结合调用上下文。
- `siteName` (`string`): 参数 `siteName`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

