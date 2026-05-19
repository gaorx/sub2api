# AffiliateService

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:207)
- 作用: 处理 `Affiliate` 相关业务逻辑的服务。
- 方法数量: 20

## 相关构造/Provider 函数

### `func NewAffiliateService(repo AffiliateRepository, settingService *SettingService, authCacheInvalidator APIKeyAuthCacheInvalidator, billingCacheService *BillingCacheService) *AffiliateService`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:214)
- 作用: 构造 `AffiliateService` 实例。

参数:
- `repo` (`AffiliateRepository`): 参数 `repo`，类型 `AffiliateRepository`，具体语义需要结合调用上下文。
- `settingService` (`*SettingService`): 参数 `settingService`，类型 `*SettingService`，具体语义需要结合调用上下文。
- `authCacheInvalidator` (`APIKeyAuthCacheInvalidator`): 参数 `authCacheInvalidator`，类型 `APIKeyAuthCacheInvalidator`，具体语义需要结合调用上下文。
- `billingCacheService` (`*BillingCacheService`): 参数 `billingCacheService`，类型 `*BillingCacheService`，具体语义需要结合调用上下文。
返回值:
- `*AffiliateService`

## 方法清单

### `func (s *AffiliateService) IsEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:224)
- 作用: IsEnabled reports whether the affiliate (邀请返利) feature is turned on.
- 源码注释: IsEnabled reports whether the affiliate (邀请返利) feature is turned on.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *AffiliateService) EnsureUserAffiliate(ctx context.Context, userID int64) (*AffiliateSummary, error)`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:231)
- 作用: `AffiliateService` 的内部方法 `EnsureUserAffiliate`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `*AffiliateSummary`
- `error`

### `func (s *AffiliateService) GetAffiliateDetail(ctx context.Context, userID int64) (*AffiliateDetail, error)`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:241)
- 作用: 获取 `AffiliateDetail` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `*AffiliateDetail`
- `error`

### `func (s *AffiliateService) BindInviterByCode(ctx context.Context, userID int64, rawCode string) error`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:269)
- 作用: `AffiliateService` 的内部方法 `BindInviterByCode`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `rawCode` (`string`): 参数 `rawCode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AffiliateService) AccrueInviteRebate(ctx context.Context, inviteeUserID int64, baseRechargeAmount float64) (float64, error)`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:314)
- 作用: `AffiliateService` 的内部方法 `AccrueInviteRebate`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `inviteeUserID` (`int64`): `inviteeUserID` 对应的业务 ID。
- `baseRechargeAmount` (`float64`): 参数 `baseRechargeAmount`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `float64`
- `error`

### `func (s *AffiliateService) AccrueInviteRebateForOrder(ctx context.Context, inviteeUserID int64, baseRechargeAmount float64, sourceOrderID *int64) (float64, error)`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:318)
- 作用: `AffiliateService` 的内部方法 `AccrueInviteRebateForOrder`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `inviteeUserID` (`int64`): `inviteeUserID` 对应的业务 ID。
- `baseRechargeAmount` (`float64`): 参数 `baseRechargeAmount`，类型 `float64`，具体语义需要结合调用上下文。
- `sourceOrderID` (`*int64`): `sourceOrderID` 对应的业务 ID。
返回值:
- `float64`
- `error`

### `func (s *AffiliateService) resolveRebateRatePercent(ctx context.Context, inviter *AffiliateSummary) float64`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:391)
- 作用: resolveRebateRatePercent returns the inviter's exclusive rate when set, otherwise the global setting value (clamped to [Min, Max]).
- 源码注释: resolveRebateRatePercent returns the inviter's exclusive rate when set, otherwise the global setting value (clamped to [Min, Max]).

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `inviter` (`*AffiliateSummary`): 参数 `inviter`，类型 `*AffiliateSummary`，具体语义需要结合调用上下文。
返回值:
- `float64`

### `func (s *AffiliateService) globalRebateRatePercent(ctx context.Context) float64`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:404)
- 作用: globalRebateRatePercent reads the system-wide rebate rate via SettingService, returning the documented default when SettingService is unavailable.
- 源码注释: globalRebateRatePercent reads the system-wide rebate rate via SettingService, returning the documented default when SettingService is unavailable.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `float64`

### `func (s *AffiliateService) TransferAffiliateQuota(ctx context.Context, userID int64) (float64, float64, error)`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:411)
- 作用: `AffiliateService` 的内部方法 `TransferAffiliateQuota`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `float64`
- `float64`
- `error`

### `func (s *AffiliateService) listInvitees(ctx context.Context, inviterID int64) ([]AffiliateInvitee, error)`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:426)
- 作用: `AffiliateService` 的内部方法 `listInvitees`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `inviterID` (`int64`): `inviterID` 对应的业务 ID。
返回值:
- `[]AffiliateInvitee`
- `error`

### `func (s *AffiliateService) invalidateAffiliateCaches(ctx context.Context, userID int64)`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:480)
- 作用: `AffiliateService` 的内部方法 `invalidateAffiliateCaches`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- 无返回值。

### `func (s *AffiliateService) AdminUpdateUserAffCode(ctx context.Context, userID int64, rawCode string) error`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:512)
- 作用: AdminUpdateUserAffCode 管理员改写用户的邀请码（专属邀请码）。
- 源码注释: AdminUpdateUserAffCode 管理员改写用户的邀请码（专属邀请码）。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `rawCode` (`string`): 参数 `rawCode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AffiliateService) AdminResetUserAffCode(ctx context.Context, userID int64) (string, error)`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:524)
- 作用: AdminResetUserAffCode 重置用户邀请码为系统随机码。
- 源码注释: AdminResetUserAffCode 重置用户邀请码为系统随机码。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `string`
- `error`

### `func (s *AffiliateService) AdminSetUserRebateRate(ctx context.Context, userID int64, ratePercent *float64) error`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:532)
- 作用: AdminSetUserRebateRate 设置/清除用户专属返利比例。ratePercent==nil 表示清除。
- 源码注释: AdminSetUserRebateRate 设置/清除用户专属返利比例。ratePercent==nil 表示清除。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `ratePercent` (`*float64`): 参数 `ratePercent`，类型 `*float64`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AffiliateService) AdminBatchSetUserRebateRate(ctx context.Context, userIDs []int64, ratePercent *float64) error`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:543)
- 作用: AdminBatchSetUserRebateRate 批量设置/清除用户专属返利比例。
- 源码注释: AdminBatchSetUserRebateRate 批量设置/清除用户专属返利比例。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userIDs` (`[]int64`): `userIDs` 对应的一组业务 ID。
- `ratePercent` (`*float64`): 参数 `ratePercent`，类型 `*float64`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AffiliateService) AdminListCustomUsers(ctx context.Context, filter AffiliateAdminFilter) ([]AffiliateAdminEntry, int64, error)`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:563)
- 作用: AdminListCustomUsers 列出有专属配置的用户。
- 源码注释: AdminListCustomUsers 列出有专属配置的用户。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `filter` (`AffiliateAdminFilter`): 筛选条件。
返回值:
- `[]AffiliateAdminEntry`
- `int64`
- `error`

### `func (s *AffiliateService) AdminListInviteRecords(ctx context.Context, filter AffiliateRecordFilter) ([]AffiliateInviteRecord, int64, error)`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:570)
- 作用: `AffiliateService` 的内部方法 `AdminListInviteRecords`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `filter` (`AffiliateRecordFilter`): 筛选条件。
返回值:
- `[]AffiliateInviteRecord`
- `int64`
- `error`

### `func (s *AffiliateService) AdminListRebateRecords(ctx context.Context, filter AffiliateRecordFilter) ([]AffiliateRebateRecord, int64, error)`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:577)
- 作用: `AffiliateService` 的内部方法 `AdminListRebateRecords`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `filter` (`AffiliateRecordFilter`): 筛选条件。
返回值:
- `[]AffiliateRebateRecord`
- `int64`
- `error`

### `func (s *AffiliateService) AdminListTransferRecords(ctx context.Context, filter AffiliateRecordFilter) ([]AffiliateTransferRecord, int64, error)`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:584)
- 作用: `AffiliateService` 的内部方法 `AdminListTransferRecords`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `filter` (`AffiliateRecordFilter`): 筛选条件。
返回值:
- `[]AffiliateTransferRecord`
- `int64`
- `error`

### `func (s *AffiliateService) AdminGetUserOverview(ctx context.Context, userID int64) (*AffiliateUserOverview, error)`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:591)
- 作用: `AffiliateService` 的内部方法 `AdminGetUserOverview`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `*AffiliateUserOverview`
- `error`

