# AccountUsageService

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:260)
- 作用: AccountUsageService 账号使用量查询服务
- 源码注释: AccountUsageService 账号使用量查询服务
- 方法数量: 18

## 相关构造/Provider 函数

### `func NewAccountUsageService(accountRepo AccountRepository, usageLogRepo UsageLogRepository, usageFetcher ClaudeUsageFetcher, geminiQuotaService *GeminiQuotaService, antigravityQuotaFetcher *AntigravityQuotaFetcher, cache *UsageCache, identityCache IdentityCache, tlsFPProfileService *TLSFingerprintProfileService) *AccountUsageService`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:272)
- 作用: NewAccountUsageService 创建AccountUsageService实例

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `usageLogRepo` (`UsageLogRepository`): 参数 `usageLogRepo`，类型 `UsageLogRepository`，具体语义需要结合调用上下文。
- `usageFetcher` (`ClaudeUsageFetcher`): 参数 `usageFetcher`，类型 `ClaudeUsageFetcher`，具体语义需要结合调用上下文。
- `geminiQuotaService` (`*GeminiQuotaService`): 参数 `geminiQuotaService`，类型 `*GeminiQuotaService`，具体语义需要结合调用上下文。
- `antigravityQuotaFetcher` (`*AntigravityQuotaFetcher`): 参数 `antigravityQuotaFetcher`，类型 `*AntigravityQuotaFetcher`，具体语义需要结合调用上下文。
- `cache` (`*UsageCache`): 参数 `cache`，类型 `*UsageCache`，具体语义需要结合调用上下文。
- `identityCache` (`IdentityCache`): 参数 `identityCache`，类型 `IdentityCache`，具体语义需要结合调用上下文。
- `tlsFPProfileService` (`*TLSFingerprintProfileService`): 参数 `tlsFPProfileService`，类型 `*TLSFingerprintProfileService`，具体语义需要结合调用上下文。
返回值:
- `*AccountUsageService`

## 方法清单

### `func (s *AccountUsageService) GetUsage(ctx context.Context, accountID int64) (*UsageInfo, error)`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:298)
- 作用: GetUsage 获取账号使用量 OAuth账号: 调用Anthropic API获取真实数据（需要profile scope），API响应缓存10分钟，窗口统计缓存1分钟 Setup Token账号: 根据session_window推算5h窗口，7d数据不可用（没有profile scope） API Key账号: 不支持usage查询
- 源码注释: GetUsage 获取账号使用量 OAuth账号: 调用Anthropic API获取真实数据（需要profile scope），API响应缓存10分钟，窗口统计缓存1分钟 Setup Token账号: 根据session_window推算5h窗口，7d数据不可用（没有profile scope） API Key账号: 不支持usage查询

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `*UsageInfo`
- `error`

### `func (s *AccountUsageService) GetPassiveUsage(ctx context.Context, accountID int64) (*UsageInfo, error)`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:422)
- 作用: GetPassiveUsage 从 Account.Extra 中的被动采样数据构建 UsageInfo，不调用外部 API。 仅适用于 Anthropic OAuth / SetupToken 账号。
- 源码注释: GetPassiveUsage 从 Account.Extra 中的被动采样数据构建 UsageInfo，不调用外部 API。 仅适用于 Anthropic OAuth / SetupToken 账号。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `*UsageInfo`
- `error`

### `func (s *AccountUsageService) syncActiveToPassive(ctx context.Context, accountID int64, usage *UsageInfo)`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:474)
- 作用: syncActiveToPassive 将主动查询的最新数据回写到 Extra 被动缓存， 这样下次被动加载时能看到最新值。
- 源码注释: syncActiveToPassive 将主动查询的最新数据回写到 Extra 被动缓存， 这样下次被动加载时能看到最新值。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
- `usage` (`*UsageInfo`): 参数 `usage`，类型 `*UsageInfo`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *AccountUsageService) getOpenAIUsage(ctx context.Context, account *Account) (*UsageInfo, error)`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:495)
- 作用: `AccountUsageService` 的内部方法 `getOpenAIUsage`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `*UsageInfo`
- `error`

### `func (s *AccountUsageService) shouldProbeOpenAICodexSnapshot(accountID int64, now time.Time) bool`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:580)
- 作用: `AccountUsageService` 的内部方法 `shouldProbeOpenAICodexSnapshot`，用于处理该服务职责范围内的子流程。

参数:
- `accountID` (`int64`): 目标账号 ID。
- `now` (`time.Time`): 当前时间。
返回值:
- `bool`

### `func (s *AccountUsageService) probeOpenAICodexSnapshot(ctx context.Context, account *Account) (map[string]any, error)`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:593)
- 作用: `AccountUsageService` 的内部方法 `probeOpenAICodexSnapshot`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `map[string]any`
- `error`

### `func (s *AccountUsageService) persistOpenAICodexProbeSnapshot(accountID int64, updates map[string]any)`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:660)
- 作用: `AccountUsageService` 的内部方法 `persistOpenAICodexProbeSnapshot`，用于处理该服务职责范围内的子流程。

参数:
- `accountID` (`int64`): 目标账号 ID。
- `updates` (`map[string]any`): 参数 `updates`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *AccountUsageService) getGeminiUsage(ctx context.Context, account *Account) (*UsageInfo, error)`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:700)
- 作用: `AccountUsageService` 的内部方法 `getGeminiUsage`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `*UsageInfo`
- `error`

### `func (s *AccountUsageService) getAntigravityUsage(ctx context.Context, account *Account) (*UsageInfo, error)`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:758)
- 作用: getAntigravityUsage 获取 Antigravity 账户额度
- 源码注释: getAntigravityUsage 获取 Antigravity 账户额度

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `*UsageInfo`
- `error`

### `func (s *AccountUsageService) addWindowStats(ctx context.Context, account *Account, usage *UsageInfo)`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:919)
- 作用: addWindowStats 为 usage 数据添加窗口期统计 使用独立缓存（1 分钟），与 API 缓存分离
- 源码注释: addWindowStats 为 usage 数据添加窗口期统计 使用独立缓存（1 分钟），与 API 缓存分离

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `usage` (`*UsageInfo`): 参数 `usage`，类型 `*UsageInfo`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *AccountUsageService) GetTodayStats(ctx context.Context, accountID int64) (*WindowStats, error)`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:967)
- 作用: GetTodayStats 获取账号今日统计
- 源码注释: GetTodayStats 获取账号今日统计

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `*WindowStats`
- `error`

### `func (s *AccountUsageService) GetTodayStatsBatch(ctx context.Context, accountIDs []int64) (map[int64]*WindowStats, error)`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:983)
- 作用: GetTodayStatsBatch 批量获取账号今日统计，优先走批量 SQL，失败时回退单账号查询。
- 源码注释: GetTodayStatsBatch 批量获取账号今日统计，优先走批量 SQL，失败时回退单账号查询。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountIDs` (`[]int64`): `accountIDs` 对应的一组业务 ID。
返回值:
- `map[int64]*WindowStats`
- `error`

### `func (s *AccountUsageService) GetAccountUsageStats(ctx context.Context, accountID int64, startTime, endTime time.Time) (*usagestats.AccountUsageStatsResponse, error)`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:1118)
- 作用: 获取 `AccountUsageStats` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `endTime` (`time.Time`): 统计、查询或过滤的结束时间。
返回值:
- `*usagestats.AccountUsageStatsResponse`
- `error`

### `func (s *AccountUsageService) fetchOAuthUsageRaw(ctx context.Context, account *Account) (*ClaudeUsageResponse, error)`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:1129)
- 作用: fetchOAuthUsageRaw 从 Anthropic API 获取原始响应（不构建 UsageInfo） 如果账号开启了 TLS 指纹，则使用 TLS 指纹伪装 如果有缓存的 Fingerprint，则使用缓存的 User-Agent 等信息
- 源码注释: fetchOAuthUsageRaw 从 Anthropic API 获取原始响应（不构建 UsageInfo） 如果账号开启了 TLS 指纹，则使用 TLS 指纹伪装 如果有缓存的 Fingerprint，则使用缓存的 User-Agent 等信息

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `*ClaudeUsageResponse`
- `error`

### `func (s *AccountUsageService) tryClearRecoverableAccountError(ctx context.Context, account *Account)`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:1174)
- 作用: `AccountUsageService` 的内部方法 `tryClearRecoverableAccountError`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- 无返回值。

### `func (s *AccountUsageService) buildUsageInfo(resp *ClaudeUsageResponse, updatedAt *time.Time) *UsageInfo`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:1201)
- 作用: buildUsageInfo 构建UsageInfo
- 源码注释: buildUsageInfo 构建UsageInfo

参数:
- `resp` (`*ClaudeUsageResponse`): 响应对象、上游响应或待填充的输出结构。
- `updatedAt` (`*time.Time`): 时间参数 `updatedAt`。
返回值:
- `*UsageInfo`

### `func (s *AccountUsageService) estimateSetupTokenUsage(account *Account) *UsageInfo`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:1255)
- 作用: estimateSetupTokenUsage 根据session_window推算Setup Token账号的使用量
- 源码注释: estimateSetupTokenUsage 根据session_window推算Setup Token账号的使用量

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `*UsageInfo`

### `func (s *AccountUsageService) GetAccountWindowStats(ctx context.Context, accountID int64, startTime time.Time) (*usagestats.AccountStats, error)`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:1335)
- 作用: GetAccountWindowStats 获取账号在指定时间窗口内的使用统计 用于账号列表页面显示当前窗口费用
- 源码注释: GetAccountWindowStats 获取账号在指定时间窗口内的使用统计 用于账号列表页面显示当前窗口费用

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
返回值:
- `*usagestats.AccountStats`
- `error`

