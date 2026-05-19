# RateLimitService

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:21)
- 作用: RateLimitService 处理限流和过载状态管理
- 源码注释: RateLimitService 处理限流和过载状态管理
- 方法数量: 36

## 相关构造/Provider 函数

### `func NewRateLimitService(accountRepo AccountRepository, usageRepo UsageLogRepository, cfg *config.Config, geminiQuotaService *GeminiQuotaService, tempUnschedCache TempUnschedCache) *RateLimitService`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:70)
- 作用: NewRateLimitService 创建RateLimitService实例

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `usageRepo` (`UsageLogRepository`): 参数 `usageRepo`，类型 `UsageLogRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `geminiQuotaService` (`*GeminiQuotaService`): 参数 `geminiQuotaService`，类型 `*GeminiQuotaService`，具体语义需要结合调用上下文。
- `tempUnschedCache` (`TempUnschedCache`): 参数 `tempUnschedCache`，类型 `TempUnschedCache`，具体语义需要结合调用上下文。
返回值:
- `*RateLimitService`

### `func ProvideRateLimitService(accountRepo AccountRepository, usageRepo UsageLogRepository, cfg *config.Config, geminiQuotaService *GeminiQuotaService, tempUnschedCache TempUnschedCache, timeoutCounterCache TimeoutCounterCache, openAI403CounterCache OpenAI403CounterCache, settingService *SettingService, tokenCacheInvalidator TokenCacheInvalidator) *RateLimitService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:212)
- 作用: ProvideRateLimitService creates RateLimitService with optional dependencies.

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `usageRepo` (`UsageLogRepository`): 参数 `usageRepo`，类型 `UsageLogRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `geminiQuotaService` (`*GeminiQuotaService`): 参数 `geminiQuotaService`，类型 `*GeminiQuotaService`，具体语义需要结合调用上下文。
- `tempUnschedCache` (`TempUnschedCache`): 参数 `tempUnschedCache`，类型 `TempUnschedCache`，具体语义需要结合调用上下文。
- `timeoutCounterCache` (`TimeoutCounterCache`): 参数 `timeoutCounterCache`，类型 `TimeoutCounterCache`，具体语义需要结合调用上下文。
- `openAI403CounterCache` (`OpenAI403CounterCache`): 参数 `openAI403CounterCache`，类型 `OpenAI403CounterCache`，具体语义需要结合调用上下文。
- `settingService` (`*SettingService`): 参数 `settingService`，类型 `*SettingService`，具体语义需要结合调用上下文。
- `tokenCacheInvalidator` (`TokenCacheInvalidator`): 参数 `tokenCacheInvalidator`，类型 `TokenCacheInvalidator`，具体语义需要结合调用上下文。
返回值:
- `*RateLimitService`

## 方法清单

### `func (s *RateLimitService) SetTimeoutCounterCache(cache TimeoutCounterCache)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:82)
- 作用: SetTimeoutCounterCache 设置超时计数器缓存（可选依赖）
- 源码注释: SetTimeoutCounterCache 设置超时计数器缓存（可选依赖）

参数:
- `cache` (`TimeoutCounterCache`): 参数 `cache`，类型 `TimeoutCounterCache`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *RateLimitService) SetOpenAI403CounterCache(cache OpenAI403CounterCache)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:87)
- 作用: SetOpenAI403CounterCache 设置 OpenAI 403 连续失败计数器（可选依赖）
- 源码注释: SetOpenAI403CounterCache 设置 OpenAI 403 连续失败计数器（可选依赖）

参数:
- `cache` (`OpenAI403CounterCache`): 参数 `cache`，类型 `OpenAI403CounterCache`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *RateLimitService) SetSettingService(settingService *SettingService)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:92)
- 作用: SetSettingService 设置系统设置服务（可选依赖）
- 源码注释: SetSettingService 设置系统设置服务（可选依赖）

参数:
- `settingService` (`*SettingService`): 参数 `settingService`，类型 `*SettingService`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *RateLimitService) SetTokenCacheInvalidator(invalidator TokenCacheInvalidator)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:97)
- 作用: SetTokenCacheInvalidator 设置 token 缓存清理器（可选依赖）
- 源码注释: SetTokenCacheInvalidator 设置 token 缓存清理器（可选依赖）

参数:
- `invalidator` (`TokenCacheInvalidator`): 参数 `invalidator`，类型 `TokenCacheInvalidator`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *RateLimitService) CheckErrorPolicy(ctx context.Context, account *Account, statusCode int, responseBody []byte) ErrorPolicyResult`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:113)
- 作用: CheckErrorPolicy 检查自定义错误码和临时不可调度规则。 自定义错误码开启时覆盖后续所有逻辑（包括临时不可调度）。
- 源码注释: CheckErrorPolicy 检查自定义错误码和临时不可调度规则。 自定义错误码开启时覆盖后续所有逻辑（包括临时不可调度）。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `responseBody` (`[]byte`): 字节数据 `responseBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `ErrorPolicyResult`

### `func (s *RateLimitService) HandleUpstreamError(ctx context.Context, account *Account, statusCode int, headers http.Header, responseBody []byte) (shouldDisable bool)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:132)
- 作用: HandleUpstreamError 处理上游错误响应，标记账号状态 返回是否应该停止该账号的调度
- 源码注释: HandleUpstreamError 处理上游错误响应，标记账号状态 返回是否应该停止该账号的调度

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
- `responseBody` (`[]byte`): 字节数据 `responseBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `shouldDisable bool`

### `func (s *RateLimitService) PreCheckUsage(ctx context.Context, account *Account, requestedModel string) (bool, error)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:300)
- 作用: PreCheckUsage proactively checks local quota before dispatching a request. Returns false when the account should be skipped.
- 源码注释: PreCheckUsage proactively checks local quota before dispatching a request. Returns false when the account should be skipped.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `bool`
- `error`

### `func (s *RateLimitService) PreCheckUsageBatch(ctx context.Context, accounts []*Account, requestedModel string) (map[int64]bool, error)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:413)
- 作用: PreCheckUsageBatch performs quota precheck for multiple accounts in one request. Returned map value=false means the account should be skipped.
- 源码注释: PreCheckUsageBatch performs quota precheck for multiple accounts in one request. Returned map value=false means the account should be skipped.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accounts` (`[]*Account`): 账号对象集合。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `map[int64]bool`
- `error`

### `func (s *RateLimitService) getGeminiUsageTotalsBatch(ctx context.Context, accountIDs []int64, start, end time.Time) (map[int64]GeminiUsageTotals, error)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:538)
- 作用: `RateLimitService` 的内部方法 `getGeminiUsageTotalsBatch`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountIDs` (`[]int64`): `accountIDs` 对应的一组业务 ID。
- `start` (`time.Time`): 时间范围、切片或处理流程的起点。
- `end` (`time.Time`): 时间范围、切片或处理流程的终点。
返回值:
- `map[int64]GeminiUsageTotals`
- `error`

### `func (s *RateLimitService) getGeminiUsageTotals(accountID int64, windowStart, now time.Time) (GeminiUsageTotals, bool)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:623)
- 作用: `RateLimitService` 的内部方法 `getGeminiUsageTotals`，用于处理该服务职责范围内的子流程。

参数:
- `accountID` (`int64`): 目标账号 ID。
- `windowStart` (`time.Time`): 时间参数 `windowStart`。
- `now` (`time.Time`): 当前时间。
返回值:
- `GeminiUsageTotals`
- `bool`

### `func (s *RateLimitService) setGeminiUsageTotals(accountID int64, windowStart, now time.Time, totals GeminiUsageTotals)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:644)
- 作用: `RateLimitService` 的内部方法 `setGeminiUsageTotals`，用于处理该服务职责范围内的子流程。

参数:
- `accountID` (`int64`): 目标账号 ID。
- `windowStart` (`time.Time`): 时间参数 `windowStart`。
- `now` (`time.Time`): 当前时间。
- `totals` (`GeminiUsageTotals`): 参数 `totals`，类型 `GeminiUsageTotals`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *RateLimitService) GeminiCooldown(ctx context.Context, account *Account) time.Duration`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:658)
- 作用: GeminiCooldown returns the fallback cooldown duration for Gemini 429s based on tier.
- 源码注释: GeminiCooldown returns the fallback cooldown duration for Gemini 429s based on tier.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `time.Duration`

### `func (s *RateLimitService) handleAuthError(ctx context.Context, account *Account, errorMsg string)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:669)
- 作用: handleAuthError 处理认证类错误(401/403)，停止账号调度
- 源码注释: handleAuthError 处理认证类错误(401/403)，停止账号调度

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `errorMsg` (`string`): 参数 `errorMsg`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *RateLimitService) handle403(ctx context.Context, account *Account, upstreamMsg string, responseBody []byte) (shouldDisable bool)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:704)
- 作用: handle403 处理 403 Forbidden 错误 Antigravity 平台区分 validation/violation/generic 三种类型，均 SetError 永久禁用； 其他平台保持原有 SetError 行为。
- 源码注释: handle403 处理 403 Forbidden 错误 Antigravity 平台区分 validation/violation/generic 三种类型，均 SetError 永久禁用； 其他平台保持原有 SetError 行为。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `upstreamMsg` (`string`): 参数 `upstreamMsg`，类型 `string`，具体语义需要结合调用上下文。
- `responseBody` (`[]byte`): 字节数据 `responseBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `shouldDisable bool`

### `func (s *RateLimitService) handleOpenAI403(ctx context.Context, account *Account, upstreamMsg string, responseBody []byte) (shouldDisable bool)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:722)
- 作用: `RateLimitService` 的内部方法 `handleOpenAI403`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `upstreamMsg` (`string`): 参数 `upstreamMsg`，类型 `string`，具体语义需要结合调用上下文。
- `responseBody` (`[]byte`): 字节数据 `responseBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `shouldDisable bool`

### `func (s *RateLimitService) handleAntigravity403(ctx context.Context, account *Account, upstreamMsg string, responseBody []byte) (shouldDisable bool)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:770)
- 作用: handleAntigravity403 处理 Antigravity 平台的 403 错误 validation（需要验证）→ 永久 SetError（需人工去 Google 验证后恢复） violation（违规封号）→ 永久 SetError（需人工处理） generic（通用禁止）→ 永久 SetError
- 源码注释: handleAntigravity403 处理 Antigravity 平台的 403 错误 validation（需要验证）→ 永久 SetError（需人工去 Google 验证后恢复） violation（违规封号）→ 永久 SetError（需人工处理） generic（通用禁止）→ 永久 SetError

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `upstreamMsg` (`string`): 参数 `upstreamMsg`，类型 `string`，具体语义需要结合调用上下文。
- `responseBody` (`[]byte`): 字节数据 `responseBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `shouldDisable bool`

### `func (s *RateLimitService) handleCustomErrorCode(ctx context.Context, account *Account, statusCode int, errorMsg string)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:813)
- 作用: handleCustomErrorCode 处理自定义错误码，停止账号调度
- 源码注释: handleCustomErrorCode 处理自定义错误码，停止账号调度

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `errorMsg` (`string`): 参数 `errorMsg`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *RateLimitService) handle429(ctx context.Context, account *Account, headers http.Header, responseBody []byte)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:824)
- 作用: handle429 处理429限流错误 解析响应头获取重置时间，标记账号为限流状态
- 源码注释: handle429 处理429限流错误 解析响应头获取重置时间，标记账号为限流状态

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
- `responseBody` (`[]byte`): 字节数据 `responseBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- 无返回值。

### `func (s *RateLimitService) apply429FallbackRateLimit(ctx context.Context, account *Account, reason string)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:931)
- 作用: `RateLimitService` 的内部方法 `apply429FallbackRateLimit`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `reason` (`string`): 参数 `reason`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *RateLimitService) get429FallbackCooldown(ctx context.Context, account *Account) (time.Duration, bool)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:945)
- 作用: `RateLimitService` 的内部方法 `get429FallbackCooldown`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `time.Duration`
- `bool`

### `func (s *RateLimitService) calculateOpenAI429ResetTime(headers http.Header) *time.Time`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1021)
- 作用: `RateLimitService` 的内部方法 `calculateOpenAI429ResetTime`，用于处理该服务职责范围内的子流程。

参数:
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
返回值:
- `*time.Time`

### `func (s *RateLimitService) persistOpenAICodexSnapshot(ctx context.Context, account *Account, headers http.Header)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1131)
- 作用: `RateLimitService` 的内部方法 `persistOpenAICodexSnapshot`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *RateLimitService) handle529(ctx context.Context, account *Account)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1253)
- 作用: handle529 处理529过载错误 根据配置决定是否暂停账号调度及冷却时长
- 源码注释: handle529 处理529过载错误 根据配置决定是否暂停账号调度及冷却时长

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- 无返回值。

### `func (s *RateLimitService) UpdateSessionWindow(ctx context.Context, account *Account, headers http.Header)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1292)
- 作用: UpdateSessionWindow 从成功响应更新5h窗口状态
- 源码注释: UpdateSessionWindow 从成功响应更新5h窗口状态

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *RateLimitService) ClearRateLimit(ctx context.Context, accountID int64) error`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1392)
- 作用: ClearRateLimit 清除账号的限流状态
- 源码注释: ClearRateLimit 清除账号的限流状态

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `error`

### `func (s *RateLimitService) ResetOpenAI403Counter(ctx context.Context, accountID int64)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1415)
- 作用: `RateLimitService` 的内部方法 `ResetOpenAI403Counter`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- 无返回值。

### `func (s *RateLimitService) RecoverAccountState(ctx context.Context, accountID int64, options AccountRecoveryOptions) (*SuccessfulTestRecoveryResult, error)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1425)
- 作用: RecoverAccountState 按需恢复账号的可恢复运行时状态。
- 源码注释: RecoverAccountState 按需恢复账号的可恢复运行时状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
- `options` (`AccountRecoveryOptions`): 参数 `options`，类型 `AccountRecoveryOptions`，具体语义需要结合调用上下文。
返回值:
- `*SuccessfulTestRecoveryResult`
- `error`

### `func (s *RateLimitService) RecoverAccountAfterSuccessfulTest(ctx context.Context, accountID int64) (*SuccessfulTestRecoveryResult, error)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1459)
- 作用: RecoverAccountAfterSuccessfulTest 将一次成功测试视为正常请求， 按需恢复 error / rate-limit / overload / temp-unsched / model-rate-limit 等运行时状态。
- 源码注释: RecoverAccountAfterSuccessfulTest 将一次成功测试视为正常请求， 按需恢复 error / rate-limit / overload / temp-unsched / model-rate-limit 等运行时状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `*SuccessfulTestRecoveryResult`
- `error`

### `func (s *RateLimitService) ClearTempUnschedulable(ctx context.Context, accountID int64) error`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1463)
- 作用: `RateLimitService` 的内部方法 `ClearTempUnschedulable`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `error`

### `func (s *RateLimitService) GetTempUnschedStatus(ctx context.Context, accountID int64) (*TempUnschedState, error)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1510)
- 作用: 获取 `TempUnschedStatus` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `*TempUnschedState`
- `error`

### `func (s *RateLimitService) HandleTempUnschedulable(ctx context.Context, account *Account, statusCode int, responseBody []byte) bool`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1558)
- 作用: 处理 `TempUnschedulable` 相关流程或响应。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `responseBody` (`[]byte`): 字节数据 `responseBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `bool`

### `func (s *RateLimitService) tryTempUnschedulable(ctx context.Context, account *Account, statusCode int, responseBody []byte) bool`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1571)
- 作用: `RateLimitService` 的内部方法 `tryTempUnschedulable`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `responseBody` (`[]byte`): 字节数据 `responseBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `bool`

### `func (s *RateLimitService) triggerTempUnschedulable(ctx context.Context, account *Account, rule TempUnschedulableRule, ruleIndex int, statusCode int, matchedKeyword string, responseBody []byte) bool`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1658)
- 作用: `RateLimitService` 的内部方法 `triggerTempUnschedulable`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `rule` (`TempUnschedulableRule`): 参数 `rule`，类型 `TempUnschedulableRule`，具体语义需要结合调用上下文。
- `ruleIndex` (`int`): 参数 `ruleIndex`，类型 `int`，具体语义需要结合调用上下文。
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `matchedKeyword` (`string`): 参数 `matchedKeyword`，类型 `string`，具体语义需要结合调用上下文。
- `responseBody` (`[]byte`): 字节数据 `responseBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `bool`

### `func (s *RateLimitService) HandleStreamTimeout(ctx context.Context, account *Account, model string) bool`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1714)
- 作用: HandleStreamTimeout 处理流数据超时 根据系统设置决定是否标记账户为临时不可调度或错误状态 返回是否应该停止该账号的调度
- 源码注释: HandleStreamTimeout 处理流数据超时 根据系统设置决定是否标记账户为临时不可调度或错误状态 返回是否应该停止该账号的调度

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `model` (`string`): 模型名称。
返回值:
- `bool`

### `func (s *RateLimitService) triggerStreamTimeoutTempUnsched(ctx context.Context, account *Account, settings *StreamTimeoutSettings, model string) bool`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1769)
- 作用: triggerStreamTimeoutTempUnsched 触发流超时临时不可调度
- 源码注释: triggerStreamTimeoutTempUnsched 触发流超时临时不可调度

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `settings` (`*StreamTimeoutSettings`): 参数 `settings`，类型 `*StreamTimeoutSettings`，具体语义需要结合调用上下文。
- `model` (`string`): 模型名称。
返回值:
- `bool`

### `func (s *RateLimitService) triggerStreamTimeoutError(ctx context.Context, account *Account, model string) bool`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1813)
- 作用: triggerStreamTimeoutError 触发流超时错误状态
- 源码注释: triggerStreamTimeoutError 触发流超时错误状态

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `model` (`string`): 模型名称。
返回值:
- `bool`

