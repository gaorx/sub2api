# GeminiMessagesCompatService

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:46)
- 作用: 处理 `Gemini Messages Compat` 相关业务逻辑的服务。
- 方法数量: 35

## 相关构造/Provider 函数

### `func NewGeminiMessagesCompatService(accountRepo AccountRepository, groupRepo GroupRepository, cache GatewayCache, schedulerSnapshot *SchedulerSnapshotService, tokenProvider *GeminiTokenProvider, rateLimitService *RateLimitService, httpUpstream HTTPUpstream, antigravityGatewayService *AntigravityGatewayService, cfg *config.Config) *GeminiMessagesCompatService`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:59)
- 作用: 构造 `GeminiMessagesCompatService` 实例。

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
- `cache` (`GatewayCache`): 参数 `cache`，类型 `GatewayCache`，具体语义需要结合调用上下文。
- `schedulerSnapshot` (`*SchedulerSnapshotService`): 参数 `schedulerSnapshot`，类型 `*SchedulerSnapshotService`，具体语义需要结合调用上下文。
- `tokenProvider` (`*GeminiTokenProvider`): 参数 `tokenProvider`，类型 `*GeminiTokenProvider`，具体语义需要结合调用上下文。
- `rateLimitService` (`*RateLimitService`): 参数 `rateLimitService`，类型 `*RateLimitService`，具体语义需要结合调用上下文。
- `httpUpstream` (`HTTPUpstream`): 参数 `httpUpstream`，类型 `HTTPUpstream`，具体语义需要结合调用上下文。
- `antigravityGatewayService` (`*AntigravityGatewayService`): 参数 `antigravityGatewayService`，类型 `*AntigravityGatewayService`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*GeminiMessagesCompatService`

## 方法清单

### `func (s *GeminiMessagesCompatService) GetTokenProvider() *GeminiTokenProvider`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:85)
- 作用: GetTokenProvider returns the token provider for OAuth accounts
- 源码注释: GetTokenProvider returns the token provider for OAuth accounts

参数:
- 无参数。
返回值:
- `*GeminiTokenProvider`

### `func (s *GeminiMessagesCompatService) SelectAccountForModel(ctx context.Context, groupID *int64, sessionHash string, requestedModel string) (*Account, error)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:89)
- 作用: 选择最合适的 `AccountForModel` 候选对象或路径。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `*Account`
- `error`

### `func (s *GeminiMessagesCompatService) SelectAccountForModelWithExclusions(ctx context.Context, groupID *int64, sessionHash string, requestedModel string, excludedIDs map[int64]struct{}) (*Account, error)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:93)
- 作用: 选择最合适的 `AccountForModelWithExclusions` 候选对象或路径。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `excludedIDs` (`map[int64]struct{}`): 需要排除的 ID 集合，通常用于调度避让。
返回值:
- `*Account`
- `error`

### `func (s *GeminiMessagesCompatService) resolvePlatformAndSchedulingMode(ctx context.Context, groupID *int64) (platform string, useMixedScheduling bool, hasForcePlatform bool, err error)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:148)
- 作用: resolvePlatformAndSchedulingMode 解析目标平台和调度模式。 返回：平台名称、是否使用混合调度、是否强制平台、错误。 resolvePlatformAndSchedulingMode resolves target platform and scheduling mode. Returns: platform name, whether to use mixed scheduling, whether force platform, error.
- 源码注释: resolvePlatformAndSchedulingMode 解析目标平台和调度模式。 返回：平台名称、是否使用混合调度、是否强制平台、错误。 resolvePlatformAndSchedulingMode resolves target platform and scheduling mode. Returns: platform name, whether to use mixed scheduling, whether force platform, error.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
返回值:
- `platform string`
- `useMixedScheduling bool`
- `hasForcePlatform bool`
- `err error`

### `func (s *GeminiMessagesCompatService) tryStickySessionHit(ctx context.Context, groupID *int64, sessionHash, cacheKey, requestedModel string, excludedIDs map[int64]struct{}, platform string, useMixedScheduling bool) *Account`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:179)
- 作用: tryStickySessionHit 尝试从粘性会话获取账号。 如果命中且账号可用则返回账号；如果账号不可用则清理会话并返回 nil。 tryStickySessionHit attempts to get account from sticky session. Returns account if hit and usable; clears session and returns nil if account unavailable.
- 源码注释: tryStickySessionHit 尝试从粘性会话获取账号。 如果命中且账号可用则返回账号；如果账号不可用则清理会话并返回 nil。 tryStickySessionHit attempts to get account from sticky session. Returns account if hit and usable; clears session and returns nil if account unavailable.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `cacheKey` (`string`): 参数 `cacheKey`，类型 `string`，具体语义需要结合调用上下文。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `excludedIDs` (`map[int64]struct{}`): 需要排除的 ID 集合，通常用于调度避让。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `useMixedScheduling` (`bool`): 参数 `useMixedScheduling`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*Account`

### `func (s *GeminiMessagesCompatService) isAccountUsableForRequest(ctx context.Context, account *Account, requestedModel, platform string, useMixedScheduling bool) bool`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:229)
- 作用: isAccountUsableForRequest 检查账号是否可用于当前请求。 验证：模型调度、模型支持、平台匹配、速率限制预检。 isAccountUsableForRequest checks if account is usable for current request. Validates: model scheduling, model support, platform matching, rate limit precheck.
- 源码注释: isAccountUsableForRequest 检查账号是否可用于当前请求。 验证：模型调度、模型支持、平台匹配、速率限制预检。 isAccountUsableForRequest checks if account is usable for current request. Validates: model scheduling, model support, platform matching, rate limit precheck.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `useMixedScheduling` (`bool`): 参数 `useMixedScheduling`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *GeminiMessagesCompatService) isAccountUsableForRequestWithPrecheck(ctx context.Context, account *Account, requestedModel, platform string, useMixedScheduling bool, precheckResult map[int64]bool) bool`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:238)
- 作用: `GeminiMessagesCompatService` 的内部方法 `isAccountUsableForRequestWithPrecheck`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `useMixedScheduling` (`bool`): 参数 `useMixedScheduling`，类型 `bool`，具体语义需要结合调用上下文。
- `precheckResult` (`map[int64]bool`): 参数 `precheckResult`，类型 `map[int64]bool`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *GeminiMessagesCompatService) isAccountValidForPlatform(account *Account, platform string, useMixedScheduling bool) bool`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:277)
- 作用: isAccountValidForPlatform 检查账号是否匹配目标平台。 原生平台直接匹配；混合调度模式下 antigravity 需要启用 mixed_scheduling。 isAccountValidForPlatform checks if account matches target platform. Native platform matches directly; mixed scheduling mode requires antigravity to enable mixed_scheduling.
- 源码注释: isAccountValidForPlatform 检查账号是否匹配目标平台。 原生平台直接匹配；混合调度模式下 antigravity 需要启用 mixed_scheduling。 isAccountValidForPlatform checks if account matches target platform. Native platform matches directly; mixed scheduling mode requires antigravity to enable mixed_scheduling.

参数:
- `account` (`*Account`): 账号对象。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `useMixedScheduling` (`bool`): 参数 `useMixedScheduling`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *GeminiMessagesCompatService) passesRateLimitPreCheckWithCache(ctx context.Context, account *Account, requestedModel string, precheckResult map[int64]bool) bool`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:287)
- 作用: `GeminiMessagesCompatService` 的内部方法 `passesRateLimitPreCheckWithCache`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `precheckResult` (`map[int64]bool`): 参数 `precheckResult`，类型 `map[int64]bool`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *GeminiMessagesCompatService) selectBestGeminiAccount(ctx context.Context, accounts []Account, requestedModel string, excludedIDs map[int64]struct{}, platform string, useMixedScheduling bool) *Account`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:310)
- 作用: selectBestGeminiAccount 从候选账号中选择最佳账号（优先级 + LRU + OAuth 优先）。 返回 nil 表示无可用账号。 selectBestGeminiAccount selects best account from candidates (priority + LRU + OAuth preferred). Returns nil if no available account.
- 源码注释: selectBestGeminiAccount 从候选账号中选择最佳账号（优先级 + LRU + OAuth 优先）。 返回 nil 表示无可用账号。 selectBestGeminiAccount selects best account from candidates (priority + LRU + OAuth preferred). Returns nil if no available account.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accounts` (`[]Account`): 账号对象集合。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `excludedIDs` (`map[int64]struct{}`): 需要排除的 ID 集合，通常用于调度避让。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `useMixedScheduling` (`bool`): 参数 `useMixedScheduling`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*Account`

### `func (s *GeminiMessagesCompatService) buildPreCheckUsageResultMap(ctx context.Context, accounts []Account, requestedModel string) map[int64]bool`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:348)
- 作用: `GeminiMessagesCompatService` 的内部方法 `buildPreCheckUsageResultMap`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accounts` (`[]Account`): 账号对象集合。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `map[int64]bool`

### `func (s *GeminiMessagesCompatService) isBetterGeminiAccount(candidate, current *Account) bool`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:370)
- 作用: isBetterGeminiAccount 判断 candidate 是否比 current 更优。 规则：优先级更高（数值更小）优先；同优先级时，未使用过的优先（OAuth > 非 OAuth），其次是最久未使用的。 isBetterGeminiAccount checks if candidate is better than current. Rules: higher priority (lower value) wins; same priority: never used (OAuth > non-OAuth) > least recently used.
- 源码注释: isBetterGeminiAccount 判断 candidate 是否比 current 更优。 规则：优先级更高（数值更小）优先；同优先级时，未使用过的优先（OAuth > 非 OAuth），其次是最久未使用的。 isBetterGeminiAccount checks if candidate is better than current. Rules: higher priority (lower value) wins; same priority: never used (OAuth > non-OAuth) > least recently used.

参数:
- `candidate` (`*Account`): 参数 `candidate`，类型 `*Account`，具体语义需要结合调用上下文。
- `current` (`*Account`): 参数 `current`，类型 `*Account`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *GeminiMessagesCompatService) isModelSupportedByAccount(account *Account, requestedModel string) bool`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:397)
- 作用: isModelSupportedByAccount 根据账户平台检查模型支持
- 源码注释: isModelSupportedByAccount 根据账户平台检查模型支持

参数:
- `account` (`*Account`): 账号对象。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `bool`

### `func (s *GeminiMessagesCompatService) GetAntigravityGatewayService() *AntigravityGatewayService`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:408)
- 作用: GetAntigravityGatewayService 返回 AntigravityGatewayService
- 源码注释: GetAntigravityGatewayService 返回 AntigravityGatewayService

参数:
- 无参数。
返回值:
- `*AntigravityGatewayService`

### `func (s *GeminiMessagesCompatService) getSchedulableAccount(ctx context.Context, accountID int64) (*Account, error)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:412)
- 作用: `GeminiMessagesCompatService` 的内部方法 `getSchedulableAccount`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `*Account`
- `error`

### `func (s *GeminiMessagesCompatService) hydrateSelectedAccount(ctx context.Context, account *Account) (*Account, error)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:419)
- 作用: `GeminiMessagesCompatService` 的内部方法 `hydrateSelectedAccount`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `*Account`
- `error`

### `func (s *GeminiMessagesCompatService) listSchedulableAccountsOnce(ctx context.Context, groupID *int64, platform string, hasForcePlatform bool) ([]Account, error)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:433)
- 作用: `GeminiMessagesCompatService` 的内部方法 `listSchedulableAccountsOnce`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `hasForcePlatform` (`bool`): 布尔控制参数 `hasForcePlatform`，用于开关或条件判断。
返回值:
- `[]Account`
- `error`

### `func (s *GeminiMessagesCompatService) validateUpstreamBaseURL(raw string) (string, error)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:454)
- 作用: `GeminiMessagesCompatService` 的内部方法 `validateUpstreamBaseURL`，用于处理该服务职责范围内的子流程。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `string`
- `error`

### `func (s *GeminiMessagesCompatService) HasAntigravityAccounts(ctx context.Context, groupID *int64) (bool, error)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:474)
- 作用: HasAntigravityAccounts 检查是否有可用的 antigravity 账户
- 源码注释: HasAntigravityAccounts 检查是否有可用的 antigravity 账户

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
返回值:
- `bool`
- `error`

### `func (s *GeminiMessagesCompatService) SelectAccountForAIStudioEndpoints(ctx context.Context, groupID *int64) (*Account, error)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:490)
- 作用: SelectAccountForAIStudioEndpoints selects an account that is likely to succeed against generativelanguage.googleapis.com (e.g. GET /v1beta/models). Preference order: 1) API key accounts (AI Studio) 2) OAuth accounts without project_id (AI Studio OAuth) 3) OAuth accounts explicitly marked as ai_studio 4) Any remaining Gemini accounts (fallback)
- 源码注释: SelectAccountForAIStudioEndpoints selects an account that is likely to succeed against generativelanguage.googleapis.com (e.g. GET /v1beta/models). Preference order: 1) API key accounts (AI Studio) 2) OAuth accounts without project_id (AI Studio OAuth) 3) OAuth accounts explicitly marked as ai_studio 4) Any remaining Gemini accounts (fallback)

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
返回值:
- `*Account`
- `error`

### `func (s *GeminiMessagesCompatService) Forward(ctx context.Context, c *gin.Context, account *Account, body []byte) (*ForwardResult, error)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:570)
- 作用: `GeminiMessagesCompatService` 的内部方法 `Forward`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `*ForwardResult`
- `error`

### `func (s *GeminiMessagesCompatService) ForwardNative(ctx context.Context, c *gin.Context, account *Account, originalModel string, action string, stream bool, body []byte) (*ForwardResult, error)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:1101)
- 作用: `GeminiMessagesCompatService` 的内部方法 `ForwardNative`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
- `action` (`string`): 参数 `action`，类型 `string`，具体语义需要结合调用上下文。
- `stream` (`bool`): 是否以流式方式处理请求或响应。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `*ForwardResult`
- `error`

### `func (s *GeminiMessagesCompatService) checkErrorPolicyInLoop(ctx context.Context, account *Account, resp *http.Response) (matched bool, rebuilt *http.Response)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:1624)
- 作用: checkErrorPolicyInLoop 在重试循环内预检查错误策略。 返回 true 表示策略已匹配（调用者应 break），resp 已重建可直接使用。 返回 false 表示 ErrorPolicyNone，resp 已重建，调用者继续走重试逻辑。
- 源码注释: checkErrorPolicyInLoop 在重试循环内预检查错误策略。 返回 true 表示策略已匹配（调用者应 break），resp 已重建可直接使用。 返回 false 表示 ErrorPolicyNone，resp 已重建，调用者继续走重试逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
返回值:
- `matched bool`
- `rebuilt *http.Response`

### `func (s *GeminiMessagesCompatService) shouldRetryGeminiUpstreamError(account *Account, statusCode int) bool`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:1641)
- 作用: `GeminiMessagesCompatService` 的内部方法 `shouldRetryGeminiUpstreamError`，用于处理该服务职责范围内的子流程。

参数:
- `account` (`*Account`): 账号对象。
- `statusCode` (`int`): HTTP 状态码或上游错误码。
返回值:
- `bool`

### `func (s *GeminiMessagesCompatService) shouldFailoverGeminiUpstreamError(statusCode int) bool`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:1661)
- 作用: `GeminiMessagesCompatService` 的内部方法 `shouldFailoverGeminiUpstreamError`，用于处理该服务职责范围内的子流程。

参数:
- `statusCode` (`int`): HTTP 状态码或上游错误码。
返回值:
- `bool`

### `func (s *GeminiMessagesCompatService) writeGeminiMappedError(c *gin.Context, account *Account, upstreamStatus int, upstreamRequestID string, body []byte) error`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:1698)
- 作用: `GeminiMessagesCompatService` 的内部方法 `writeGeminiMappedError`，用于处理该服务职责范围内的子流程。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `upstreamStatus` (`int`): 参数 `upstreamStatus`，类型 `int`，具体语义需要结合调用上下文。
- `upstreamRequestID` (`string`): `upstreamRequestID` 对应的业务 ID。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `error`

### `func (s *GeminiMessagesCompatService) handleNonStreamingResponse(c *gin.Context, resp *http.Response, originalModel string) (*ClaudeUsage, error)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:1936)
- 作用: `GeminiMessagesCompatService` 的内部方法 `handleNonStreamingResponse`，用于处理该服务职责范围内的子流程。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
返回值:
- `*ClaudeUsage`
- `error`

### `func (s *GeminiMessagesCompatService) handleStreamingResponse(c *gin.Context, resp *http.Response, startTime time.Time, originalModel string) (*geminiStreamResult, error)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:1958)
- 作用: `GeminiMessagesCompatService` 的内部方法 `handleStreamingResponse`，用于处理该服务职责范围内的子流程。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
返回值:
- `*geminiStreamResult`
- `error`

### `func (s *GeminiMessagesCompatService) writeClaudeError(c *gin.Context, status int, errType, message string) error`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2225)
- 作用: `GeminiMessagesCompatService` 的内部方法 `writeClaudeError`，用于处理该服务职责范围内的子流程。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `status` (`int`): 状态值，通常用于筛选、判断或更新。
- `errType` (`string`): 参数 `errType`，类型 `string`，具体语义需要结合调用上下文。
- `message` (`string`): 错误信息、提示语或日志文本。
返回值:
- `error`

### `func (s *GeminiMessagesCompatService) writeGoogleError(c *gin.Context, status int, message string) error`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2233)
- 作用: `GeminiMessagesCompatService` 的内部方法 `writeGoogleError`，用于处理该服务职责范围内的子流程。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `status` (`int`): 状态值，通常用于筛选、判断或更新。
- `message` (`string`): 错误信息、提示语或日志文本。
返回值:
- `error`

### `func (s *GeminiMessagesCompatService) handleNativeNonStreamingResponse(c *gin.Context, resp *http.Response, isOAuth bool) (*ClaudeUsage, error)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2475)
- 作用: `GeminiMessagesCompatService` 的内部方法 `handleNativeNonStreamingResponse`，用于处理该服务职责范围内的子流程。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `isOAuth` (`bool`): 布尔控制参数 `isOAuth`，用于开关或条件判断。
返回值:
- `*ClaudeUsage`
- `error`

### `func (s *GeminiMessagesCompatService) handleNativeStreamingResponse(c *gin.Context, resp *http.Response, startTime time.Time, isOAuth bool) (*geminiNativeStreamResult, error)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2512)
- 作用: `GeminiMessagesCompatService` 的内部方法 `handleNativeStreamingResponse`，用于处理该服务职责范围内的子流程。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `isOAuth` (`bool`): 布尔控制参数 `isOAuth`，用于开关或条件判断。
返回值:
- `*geminiNativeStreamResult`
- `error`

### `func (s *GeminiMessagesCompatService) ForwardAIStudioGET(ctx context.Context, account *Account, path string) (*UpstreamHTTPResult, error)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2611)
- 作用: ForwardAIStudioGET forwards a GET request to AI Studio (generativelanguage.googleapis.com) for endpoints like /v1beta/models and /v1beta/models/{model}. This is used to support Gemini SDKs that call models listing endpoints before generation.
- 源码注释: ForwardAIStudioGET forwards a GET request to AI Studio (generativelanguage.googleapis.com) for endpoints like /v1beta/models and /v1beta/models/{model}. This is used to support Gemini SDKs that call models listing endpoints before generation.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `path` (`string`): 参数 `path`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*UpstreamHTTPResult`
- `error`

### `func (s *GeminiMessagesCompatService) handleGeminiUpstreamError(ctx context.Context, account *Account, statusCode int, headers http.Header, body []byte)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2803)
- 作用: `GeminiMessagesCompatService` 的内部方法 `handleGeminiUpstreamError`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- 无返回值。

### `func (s *GeminiMessagesCompatService) extractImageSize(body []byte) string`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:3434)
- 作用: extractImageSize 从 Gemini 请求中提取 image_size 参数
- 源码注释: extractImageSize 从 Gemini 请求中提取 image_size 参数

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `string`

