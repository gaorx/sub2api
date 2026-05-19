# service 包非 Service receiver 方法清单

共 646 个辅助 receiver 方法，按 receiver 类型分组。

## `APIKey`

### `func (k *APIKey) IsActive() bool`

- 定义位置: [backend/internal/service/api_key.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key.go:65)
- 作用: 判断 `Active` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (k *APIKey) HasRateLimits() bool`

- 定义位置: [backend/internal/service/api_key.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key.go:70)
- 作用: HasRateLimits returns true if any rate limit window is configured
- 源码注释: HasRateLimits returns true if any rate limit window is configured

参数:
- 无参数。
返回值:
- `bool`

### `func (k *APIKey) IsExpired() bool`

- 定义位置: [backend/internal/service/api_key.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key.go:75)
- 作用: IsExpired checks if the API key has expired
- 源码注释: IsExpired checks if the API key has expired

参数:
- 无参数。
返回值:
- `bool`

### `func (k *APIKey) IsQuotaExhausted() bool`

- 定义位置: [backend/internal/service/api_key.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key.go:83)
- 作用: IsQuotaExhausted checks if the API key quota is exhausted
- 源码注释: IsQuotaExhausted checks if the API key quota is exhausted

参数:
- 无参数。
返回值:
- `bool`

### `func (k *APIKey) GetQuotaRemaining() float64`

- 定义位置: [backend/internal/service/api_key.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key.go:91)
- 作用: GetQuotaRemaining returns remaining quota (-1 for unlimited)
- 源码注释: GetQuotaRemaining returns remaining quota (-1 for unlimited)

参数:
- 无参数。
返回值:
- `float64`

### `func (k *APIKey) GetDaysUntilExpiry() int`

- 定义位置: [backend/internal/service/api_key.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key.go:103)
- 作用: GetDaysUntilExpiry returns days until expiry (-1 for never expires)
- 源码注释: GetDaysUntilExpiry returns days until expiry (-1 for never expires)

参数:
- 无参数。
返回值:
- `int`

### `func (k *APIKey) EffectiveUsage5h() float64`

- 定义位置: [backend/internal/service/api_key.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key.go:115)
- 作用: EffectiveUsage5h returns the 5h window usage, or 0 if the window has expired.
- 源码注释: EffectiveUsage5h returns the 5h window usage, or 0 if the window has expired.

参数:
- 无参数。
返回值:
- `float64`

### `func (k *APIKey) EffectiveUsage1d() float64`

- 定义位置: [backend/internal/service/api_key.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key.go:123)
- 作用: EffectiveUsage1d returns the 1d window usage, or 0 if the window has expired.
- 源码注释: EffectiveUsage1d returns the 1d window usage, or 0 if the window has expired.

参数:
- 无参数。
返回值:
- `float64`

### `func (k *APIKey) EffectiveUsage7d() float64`

- 定义位置: [backend/internal/service/api_key.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key.go:131)
- 作用: EffectiveUsage7d returns the 7d window usage, or 0 if the window has expired.
- 源码注释: EffectiveUsage7d returns the 7d window usage, or 0 if the window has expired.

参数:
- 无参数。
返回值:
- `float64`

## `APIKeyRateLimitData`

### `func (d *APIKeyRateLimitData) EffectiveUsage5h() float64`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:93)
- 作用: EffectiveUsage5h returns the 5h window usage, or 0 if the window has expired.
- 源码注释: EffectiveUsage5h returns the 5h window usage, or 0 if the window has expired.

参数:
- 无参数。
返回值:
- `float64`

### `func (d *APIKeyRateLimitData) EffectiveUsage1d() float64`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:101)
- 作用: EffectiveUsage1d returns the 1d window usage, or 0 if the window has expired.
- 源码注释: EffectiveUsage1d returns the 1d window usage, or 0 if the window has expired.

参数:
- 无参数。
返回值:
- `float64`

### `func (d *APIKeyRateLimitData) EffectiveUsage7d() float64`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:109)
- 作用: EffectiveUsage7d returns the 7d window usage, or 0 if the window has expired.
- 源码注释: EffectiveUsage7d returns the 7d window usage, or 0 if the window has expired.

参数:
- 无参数。
返回值:
- `float64`

## `Account`

### `func (a *Account) IsActive() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:76)
- 作用: 判断 `Active` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) BillingRateMultiplier() float64`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:84)
- 作用: BillingRateMultiplier 返回账号计费倍率。 - nil 表示未配置/旧缓存缺字段，按 1.0 处理 - 允许 0，表示该账号计费为 0 - 负数属于非法数据，出于安全考虑按 1.0 处理
- 源码注释: BillingRateMultiplier 返回账号计费倍率。 - nil 表示未配置/旧缓存缺字段，按 1.0 处理 - 允许 0，表示该账号计费为 0 - 负数属于非法数据，出于安全考虑按 1.0 处理

参数:
- 无参数。
返回值:
- `float64`

### `func (a *Account) EffectiveLoadFactor() int`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:94)
- 作用: `Account` 的内部方法 `EffectiveLoadFactor`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `int`

### `func (a *Account) IsSchedulable() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:107)
- 作用: 判断 `Schedulable` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsRateLimited() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:130)
- 作用: 判断 `RateLimited` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsOverloaded() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:137)
- 作用: 判断 `Overloaded` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsOAuth() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:144)
- 作用: 判断 `OAuth` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsPrivacySet() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:152)
- 作用: IsPrivacySet 检查账号的 privacy 是否已成功设置。 OpenAI: privacy_mode == "training_off" Antigravity: privacy_mode == "privacy_set" 其他平台: 无 privacy 概念，始终返回 true
- 源码注释: IsPrivacySet 检查账号的 privacy 是否已成功设置。 OpenAI: privacy_mode == "training_off" Antigravity: privacy_mode == "privacy_set" 其他平台: 无 privacy 概念，始终返回 true

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsGemini() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:163)
- 作用: 判断 `Gemini` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) GeminiOAuthType() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:167)
- 作用: `Account` 的内部方法 `GeminiOAuthType`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) GeminiTierID() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:178)
- 作用: `Account` 的内部方法 `GeminiTierID`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) IsGeminiCodeAssist() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:183)
- 作用: 判断 `GeminiCodeAssist` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) CanGetUsage() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:194)
- 作用: 判断是否可以执行 `GetUsage`。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) GetCredential(key string) string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:198)
- 作用: 获取 `Credential` 相关数据或状态。

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `string`

### `func (a *Account) GetCredentialAsTime(key string) *time.Time`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:231)
- 作用: GetCredentialAsTime 解析凭证中的时间戳字段，支持多种格式 兼容以下格式： - RFC3339 字符串: "2025-01-01T00:00:00Z" - Unix 时间戳字符串: "1735689600" - Unix 时间戳数字: 1735689600 (float64/int64/json.Number)
- 源码注释: GetCredentialAsTime 解析凭证中的时间戳字段，支持多种格式 兼容以下格式： - RFC3339 字符串: "2025-01-01T00:00:00Z" - Unix 时间戳字符串: "1735689600" - Unix 时间戳数字: 1735689600 (float64/int64/json.Number)

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `*time.Time`

### `func (a *Account) GetCredentialAsInt64(key string) int64`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:250)
- 作用: GetCredentialAsInt64 解析凭证中的 int64 字段 用于读取 _token_version 等内部字段
- 源码注释: GetCredentialAsInt64 解析凭证中的 int64 字段 用于读取 _token_version 等内部字段

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `int64`

### `func (a *Account) IsTempUnschedulableEnabled() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:277)
- 作用: 判断 `TempUnschedulableEnabled` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) GetTempUnschedulableRules() []TempUnschedulableRule`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:289)
- 作用: 获取 `TempUnschedulableRules` 相关数据或状态。

参数:
- 无参数。
返回值:
- `[]TempUnschedulableRule`

### `func (a *Account) GetModelMapping() map[string]string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:446)
- 作用: 获取 `ModelMapping` 相关数据或状态。

参数:
- 无参数。
返回值:
- `map[string]string`

### `func (a *Account) resolveModelMapping(rawMapping map[string]any) map[string]string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:479)
- 作用: `Account` 的内部方法 `resolveModelMapping`，用于处理该服务职责范围内的子流程。

参数:
- `rawMapping` (`map[string]any`): 参数 `rawMapping`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `map[string]string`

### `func (a *Account) IsModelSupported(requestedModel string) bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:613)
- 作用: IsModelSupported 检查模型是否在 model_mapping 中（支持通配符） 如果未配置 mapping，返回 true（允许所有模型）
- 源码注释: IsModelSupported 检查模型是否在 model_mapping 中（支持通配符） 如果未配置 mapping，返回 true（允许所有模型）

参数:
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `bool`

### `func (a *Account) GetMappedModel(requestedModel string) string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:627)
- 作用: GetMappedModel 获取映射后的模型名（支持通配符，最长优先匹配） 如果未配置 mapping，返回原始模型名
- 源码注释: GetMappedModel 获取映射后的模型名（支持通配符，最长优先匹配） 如果未配置 mapping，返回原始模型名

参数:
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `string`

### `func (a *Account) ResolveMappedModel(requestedModel string) (mappedModel string, matched bool)`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:634)
- 作用: ResolveMappedModel 获取映射后的模型名，并返回是否命中了账号级映射。 matched=true 表示命中了精确映射或通配符映射，即使映射结果与原模型名相同。
- 源码注释: ResolveMappedModel 获取映射后的模型名，并返回是否命中了账号级映射。 matched=true 表示命中了精确映射或通配符映射，即使映射结果与原模型名相同。

参数:
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `mappedModel string`
- `matched bool`

### `func (a *Account) GetOpenAICompactMode() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:653)
- 作用: GetOpenAICompactMode returns the compact routing mode for an OpenAI account. Missing or invalid values fall back to "auto".
- 源码注释: GetOpenAICompactMode returns the compact routing mode for an OpenAI account. Missing or invalid values fall back to "auto".

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) OpenAICompactSupportKnown() (supported bool, known bool)`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:663)
- 作用: OpenAICompactSupportKnown reports whether compact capability is known for this account and, when known, whether it is supported.
- 源码注释: OpenAICompactSupportKnown reports whether compact capability is known for this account and, when known, whether it is supported.

参数:
- 无参数。
返回值:
- `supported bool`
- `known bool`

### `func (a *Account) AllowsOpenAICompact() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:688)
- 作用: AllowsOpenAICompact reports whether the account may be considered for compact requests. Unknown capability remains allowed to avoid breaking older accounts before an explicit probe has been run.
- 源码注释: AllowsOpenAICompact reports whether the account may be considered for compact requests. Unknown capability remains allowed to avoid breaking older accounts before an explicit probe has been run.

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) GetCompactModelMapping() map[string]string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:702)
- 作用: GetCompactModelMapping returns compact-only model remapping configuration. This mapping is intended for /responses/compact only and does not affect normal /responses traffic.
- 源码注释: GetCompactModelMapping returns compact-only model remapping configuration. This mapping is intended for /responses/compact only and does not affect normal /responses traffic.

参数:
- 无参数。
返回值:
- `map[string]string`

### `func (a *Account) ResolveCompactMappedModel(requestedModel string) (mappedModel string, matched bool)`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:711)
- 作用: ResolveCompactMappedModel resolves compact-only model remapping and reports whether a compact-specific mapping rule matched.
- 源码注释: ResolveCompactMappedModel resolves compact-only model remapping and reports whether a compact-specific mapping rule matched.

参数:
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `mappedModel string`
- `matched bool`

### `func (a *Account) GetBaseURL() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:722)
- 作用: 获取 `BaseURL` 相关数据或状态。

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) GetGeminiBaseURL(defaultBaseURL string) string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:738)
- 作用: GetGeminiBaseURL 返回 Gemini 兼容端点的 base URL。 Antigravity 平台的 APIKey 账号自动拼接 /antigravity。
- 源码注释: GetGeminiBaseURL 返回 Gemini 兼容端点的 base URL。 Antigravity 平台的 APIKey 账号自动拼接 /antigravity。

参数:
- `defaultBaseURL` (`string`): 参数 `defaultBaseURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (a *Account) GetExtraString(key string) string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:749)
- 作用: 获取 `ExtraString` 相关数据或状态。

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `string`

### `func (a *Account) GetClaudeUserID() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:761)
- 作用: 获取 `ClaudeUserID` 相关数据或状态。

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) IsCustomErrorCodesEnabled() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:822)
- 作用: 判断 `CustomErrorCodesEnabled` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsPoolMode() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:836)
- 作用: IsPoolMode 检查 API Key 账号是否启用池模式。 池模式下，上游错误不标记本地账号状态，而是在同一账号上重试。
- 源码注释: IsPoolMode 检查 API Key 账号是否启用池模式。 池模式下，上游错误不标记本地账号状态，而是在同一账号上重试。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) GetPoolModeRetryCount() int`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:855)
- 作用: GetPoolModeRetryCount 返回池模式同账号重试次数。 未配置或配置非法时回退为默认值 3；小于 0 按 0 处理；过大则截断到 10。
- 源码注释: GetPoolModeRetryCount 返回池模式同账号重试次数。 未配置或配置非法时回退为默认值 3；小于 0 按 0 处理；过大则截断到 10。

参数:
- 无参数。
返回值:
- `int`

### `func (a *Account) GetCustomErrorCodes() []int`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:903)
- 作用: 获取 `CustomErrorCodes` 相关数据或状态。

参数:
- 无参数。
返回值:
- `[]int`

### `func (a *Account) ShouldHandleErrorCode(statusCode int) bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:923)
- 作用: 判断是否应当执行 `HandleErrorCode`。

参数:
- `statusCode` (`int`): HTTP 状态码或上游错误码。
返回值:
- `bool`

### `func (a *Account) IsInterceptWarmupEnabled() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:939)
- 作用: 判断 `InterceptWarmupEnabled` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsBedrock() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:951)
- 作用: 判断 `Bedrock` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsBedrockAPIKey() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:955)
- 作用: 判断 `BedrockAPIKey` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsAPIKeyOrBedrock() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:960)
- 作用: IsAPIKeyOrBedrock 返回账号类型是否支持配额和池模式等特性
- 源码注释: IsAPIKeyOrBedrock 返回账号类型是否支持配额和池模式等特性

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsOpenAI() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:964)
- 作用: 判断 `OpenAI` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsAnthropic() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:968)
- 作用: 判断 `Anthropic` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsOpenAIOAuth() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:972)
- 作用: 判断 `OpenAIOAuth` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsOpenAIApiKey() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:976)
- 作用: 判断 `OpenAIApiKey` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) GetOpenAIBaseURL() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:980)
- 作用: 获取 `OpenAIBaseURL` 相关数据或状态。

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) GetOpenAIAccessToken() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:993)
- 作用: 获取 `OpenAIAccessToken` 相关数据或状态。

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) GetOpenAIRefreshToken() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1000)
- 作用: 获取 `OpenAIRefreshToken` 相关数据或状态。

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) GetOpenAIIDToken() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1007)
- 作用: 获取 `OpenAIIDToken` 相关数据或状态。

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) GetOpenAIApiKey() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1014)
- 作用: 获取 `OpenAIApiKey` 相关数据或状态。

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) GetOpenAIUserAgent() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1021)
- 作用: 获取 `OpenAIUserAgent` 相关数据或状态。

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) GetChatGPTAccountID() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1028)
- 作用: 获取 `ChatGPTAccountID` 相关数据或状态。

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) GetOpenAIDeviceID() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1035)
- 作用: 获取 `OpenAIDeviceID` 相关数据或状态。

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) GetOpenAISessionID() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1042)
- 作用: 获取 `OpenAISessionID` 相关数据或状态。

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) SupportsOpenAIImageCapability(capability OpenAIImagesCapability) bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1049)
- 作用: `Account` 的内部方法 `SupportsOpenAIImageCapability`，用于处理该服务职责范围内的子流程。

参数:
- `capability` (`OpenAIImagesCapability`): 参数 `capability`，类型 `OpenAIImagesCapability`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (a *Account) GetChatGPTUserID() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1061)
- 作用: 获取 `ChatGPTUserID` 相关数据或状态。

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) GetOpenAIOrganizationID() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1068)
- 作用: 获取 `OpenAIOrganizationID` 相关数据或状态。

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) GetOpenAITokenExpiresAt() *time.Time`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1075)
- 作用: 获取 `OpenAITokenExpiresAt` 相关数据或状态。

参数:
- 无参数。
返回值:
- `*time.Time`

### `func (a *Account) IsOpenAITokenExpired() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1082)
- 作用: 判断 `OpenAITokenExpired` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsMixedSchedulingEnabled() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1092)
- 作用: IsMixedSchedulingEnabled 检查 antigravity 账户是否启用混合调度 启用后可参与 anthropic/gemini 分组的账户调度
- 源码注释: IsMixedSchedulingEnabled 检查 antigravity 账户是否启用混合调度 启用后可参与 anthropic/gemini 分组的账户调度

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsOveragesEnabled() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1108)
- 作用: IsOveragesEnabled 检查 Antigravity 账号是否启用 AI Credits 超量请求。
- 源码注释: IsOveragesEnabled 检查 Antigravity 账号是否启用 AI Credits 超量请求。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsOpenAIPassthroughEnabled() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1128)
- 作用: IsOpenAIPassthroughEnabled 返回 OpenAI 账号是否启用"自动透传（仅替换认证）"。 新字段：accounts.extra.openai_passthrough。 兼容字段：accounts.extra.openai_oauth_passthrough（历史 OAuth 开关）。 字段缺失或类型不正确时，按 false（关闭）处理。
- 源码注释: IsOpenAIPassthroughEnabled 返回 OpenAI 账号是否启用"自动透传（仅替换认证）"。 新字段：accounts.extra.openai_passthrough。 兼容字段：accounts.extra.openai_oauth_passthrough（历史 OAuth 开关）。 字段缺失或类型不正确时，按 false（关闭）处理。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsOpenAIResponsesWebSocketV2Enabled() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1154)
- 作用: IsOpenAIResponsesWebSocketV2Enabled 返回 OpenAI 账号是否开启 Responses WebSocket v2。 分类型新字段： - OAuth 账号：accounts.extra.openai_oauth_responses_websockets_v2_enabled - API Key 账号：accounts.extra.openai_apikey_responses_websockets_v2_enabled 兼容字段： - accounts.extra.responses_websockets_v2_enabled - accounts.extra.openai_ws_enabled（历史开关） 优先级： 1. 按账号类型读取分类型字段 2. 分类型字段缺失时，回退兼容字段
- 源码注释: IsOpenAIResponsesWebSocketV2Enabled 返回 OpenAI 账号是否开启 Responses WebSocket v2。 分类型新字段： - OAuth 账号：accounts.extra.openai_oauth_responses_websockets_v2_enabled - API Key 账号：accounts.extra.openai_apikey_responses_websockets_v2_enabled 兼容字段： - accounts.extra.responses_websockets_v2_enabled - accounts.extra.openai_ws_enabled（历史开关） 优先级： 1. 按账号类型读取分类型字段 2. 分类型字段缺失时，回退兼容字段

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) ResolveOpenAIResponsesWebSocketV2Mode(defaultMode string) string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1219)
- 作用: ResolveOpenAIResponsesWebSocketV2Mode 返回账号在 WSv2 ingress 下的有效模式（off/ctx_pool/passthrough）。 优先级： 1. 分类型 mode 新字段（string） 2. 分类型 enabled 旧字段（bool） 3. 兼容 enabled 旧字段（bool） 4. defaultMode（非法时回退 ctx_pool）
- 源码注释: ResolveOpenAIResponsesWebSocketV2Mode 返回账号在 WSv2 ingress 下的有效模式（off/ctx_pool/passthrough）。 优先级： 1. 分类型 mode 新字段（string） 2. 分类型 enabled 旧字段（bool） 3. 兼容 enabled 旧字段（bool） 4. defaultMode（非法时回退 ctx_pool）

参数:
- `defaultMode` (`string`): 参数 `defaultMode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (a *Account) IsOpenAIWSForceHTTPEnabled() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1289)
- 作用: IsOpenAIWSForceHTTPEnabled 返回账号级"强制 HTTP"开关。 字段：accounts.extra.openai_ws_force_http。
- 源码注释: IsOpenAIWSForceHTTPEnabled 返回账号级"强制 HTTP"开关。 字段：accounts.extra.openai_ws_force_http。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsOpenAIWSAllowStoreRecoveryEnabled() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1299)
- 作用: IsOpenAIWSAllowStoreRecoveryEnabled 返回账号级 store 恢复开关。 字段：accounts.extra.openai_ws_allow_store_recovery。
- 源码注释: IsOpenAIWSAllowStoreRecoveryEnabled 返回账号级 store 恢复开关。 字段：accounts.extra.openai_ws_allow_store_recovery。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsOpenAIOAuthPassthroughEnabled() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1308)
- 作用: IsOpenAIOAuthPassthroughEnabled 兼容旧接口，等价于 OAuth 账号的 IsOpenAIPassthroughEnabled。
- 源码注释: IsOpenAIOAuthPassthroughEnabled 兼容旧接口，等价于 OAuth 账号的 IsOpenAIPassthroughEnabled。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsAnthropicAPIKeyPassthroughEnabled() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1315)
- 作用: IsAnthropicAPIKeyPassthroughEnabled 返回 Anthropic API Key 账号是否启用"自动透传（仅替换认证）"。 字段：accounts.extra.anthropic_passthrough。 字段缺失或类型不正确时，按 false（关闭）处理。
- 源码注释: IsAnthropicAPIKeyPassthroughEnabled 返回 Anthropic API Key 账号是否启用"自动透传（仅替换认证）"。 字段：accounts.extra.anthropic_passthrough。 字段缺失或类型不正确时，按 false（关闭）处理。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) GetWebSearchEmulationMode() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1333)
- 作用: GetWebSearchEmulationMode 返回账号的 WebSearch 模拟模式。 三态：default（跟随渠道）/ enabled（强制开启）/ disabled（强制关闭）。 兼容旧 bool 值：true→enabled, false→default（并记录 debug 日志）。
- 源码注释: GetWebSearchEmulationMode 返回账号的 WebSearch 模拟模式。 三态：default（跟随渠道）/ enabled（强制开启）/ disabled（强制关闭）。 兼容旧 bool 值：true→enabled, false→default（并记录 debug 日志）。

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) IsCodexCLIOnlyEnabled() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1361)
- 作用: IsCodexCLIOnlyEnabled 返回 OpenAI OAuth 账号是否启用"仅允许 Codex 官方客户端"。 字段：accounts.extra.codex_cli_only。 字段缺失或类型不正确时，按 false（关闭）处理。
- 源码注释: IsCodexCLIOnlyEnabled 返回 OpenAI OAuth 账号是否启用"仅允许 Codex 官方客户端"。 字段：accounts.extra.codex_cli_only。 字段缺失或类型不正确时，按 false（关闭）处理。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsAnthropicOAuthOrSetupToken() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1383)
- 作用: IsAnthropicOAuthOrSetupToken 判断是否为 Anthropic OAuth 或 SetupToken 类型账号 仅这两类账号支持 5h 窗口额度控制和会话数量控制
- 源码注释: IsAnthropicOAuthOrSetupToken 判断是否为 Anthropic OAuth 或 SetupToken 类型账号 仅这两类账号支持 5h 窗口额度控制和会话数量控制

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsTLSFingerprintEnabled() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1390)
- 作用: IsTLSFingerprintEnabled 检查是否启用 TLS 指纹伪装 仅适用于 Anthropic OAuth/SetupToken 类型账号 启用后将模拟 Claude Code (Node.js) 客户端的 TLS 握手特征
- 源码注释: IsTLSFingerprintEnabled 检查是否启用 TLS 指纹伪装 仅适用于 Anthropic OAuth/SetupToken 类型账号 启用后将模拟 Claude Code (Node.js) 客户端的 TLS 握手特征

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) GetTLSFingerprintProfileID() int64`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1408)
- 作用: GetTLSFingerprintProfileID 获取账号绑定的 TLS 指纹模板 ID 返回 0 表示未绑定（使用内置默认 profile）
- 源码注释: GetTLSFingerprintProfileID 获取账号绑定的 TLS 指纹模板 ID 返回 0 表示未绑定（使用内置默认 profile）

参数:
- 无参数。
返回值:
- `int64`

### `func (a *Account) GetUserMsgQueueMode() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1433)
- 作用: GetUserMsgQueueMode 获取用户消息队列模式 "serialize" = 串行队列, "throttle" = 软性限速, "" = 未设置（使用全局配置）
- 源码注释: GetUserMsgQueueMode 获取用户消息队列模式 "serialize" = 串行队列, "throttle" = 软性限速, "" = 未设置（使用全局配置）

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) IsSessionIDMaskingEnabled() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1455)
- 作用: IsSessionIDMaskingEnabled 检查是否启用会话ID伪装 仅适用于 Anthropic OAuth/SetupToken 类型账号 启用后将在一段时间内（15分钟）固定 metadata.user_id 中的 session ID， 使上游认为请求来自同一个会话
- 源码注释: IsSessionIDMaskingEnabled 检查是否启用会话ID伪装 仅适用于 Anthropic OAuth/SetupToken 类型账号 启用后将在一段时间内（15分钟）固定 metadata.user_id 中的 session ID， 使上游认为请求来自同一个会话

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsCustomBaseURLEnabled() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1472)
- 作用: IsCustomBaseURLEnabled 检查是否启用自定义 base URL 中继转发 仅适用于 Anthropic OAuth/SetupToken 类型账号
- 源码注释: IsCustomBaseURLEnabled 检查是否启用自定义 base URL 中继转发 仅适用于 Anthropic OAuth/SetupToken 类型账号

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) GetCustomBaseURL() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1488)
- 作用: GetCustomBaseURL 返回自定义中继服务的 base URL
- 源码注释: GetCustomBaseURL 返回自定义中继服务的 base URL

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) IsCacheTTLOverrideEnabled() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1495)
- 作用: IsCacheTTLOverrideEnabled 检查是否启用缓存 TTL 强制替换 仅适用于 Anthropic OAuth/SetupToken 类型账号 启用后将所有 cache creation tokens 归入指定的 TTL 类型（5m 或 1h）
- 源码注释: IsCacheTTLOverrideEnabled 检查是否启用缓存 TTL 强制替换 仅适用于 Anthropic OAuth/SetupToken 类型账号 启用后将所有 cache creation tokens 归入指定的 TTL 类型（5m 或 1h）

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) GetCacheTTLOverrideTarget() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1512)
- 作用: GetCacheTTLOverrideTarget 获取缓存 TTL 强制替换的目标类型 返回 "5m" 或 "1h"，默认 "5m"
- 源码注释: GetCacheTTLOverrideTarget 获取缓存 TTL 强制替换的目标类型 返回 "5m" 或 "1h"，默认 "5m"

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) GetQuotaLimit() float64`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1526)
- 作用: GetQuotaLimit 获取 API Key 账号的配额限制（美元） 返回 0 表示未启用
- 源码注释: GetQuotaLimit 获取 API Key 账号的配额限制（美元） 返回 0 表示未启用

参数:
- 无参数。
返回值:
- `float64`

### `func (a *Account) GetQuotaUsed() float64`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1531)
- 作用: GetQuotaUsed 获取 API Key 账号的已用配额（美元）
- 源码注释: GetQuotaUsed 获取 API Key 账号的已用配额（美元）

参数:
- 无参数。
返回值:
- `float64`

### `func (a *Account) GetQuotaDailyLimit() float64`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1536)
- 作用: GetQuotaDailyLimit 获取日额度限制（美元），0 表示未启用
- 源码注释: GetQuotaDailyLimit 获取日额度限制（美元），0 表示未启用

参数:
- 无参数。
返回值:
- `float64`

### `func (a *Account) GetQuotaDailyUsed() float64`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1541)
- 作用: GetQuotaDailyUsed 获取当日已用额度（美元）
- 源码注释: GetQuotaDailyUsed 获取当日已用额度（美元）

参数:
- 无参数。
返回值:
- `float64`

### `func (a *Account) GetQuotaWeeklyLimit() float64`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1546)
- 作用: GetQuotaWeeklyLimit 获取周额度限制（美元），0 表示未启用
- 源码注释: GetQuotaWeeklyLimit 获取周额度限制（美元），0 表示未启用

参数:
- 无参数。
返回值:
- `float64`

### `func (a *Account) GetQuotaWeeklyUsed() float64`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1551)
- 作用: GetQuotaWeeklyUsed 获取本周已用额度（美元）
- 源码注释: GetQuotaWeeklyUsed 获取本周已用额度（美元）

参数:
- 无参数。
返回值:
- `float64`

### `func (a *Account) getExtraFloat64(key string) float64`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1556)
- 作用: getExtraFloat64 从 Extra 中读取指定 key 的 float64 值
- 源码注释: getExtraFloat64 从 Extra 中读取指定 key 的 float64 值

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `float64`

### `func (a *Account) getExtraTime(key string) time.Time`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1567)
- 作用: getExtraTime 从 Extra 中读取 RFC3339 时间戳
- 源码注释: getExtraTime 从 Extra 中读取 RFC3339 时间戳

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `time.Time`

### `func (a *Account) getExtraBool(key string) bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1585)
- 作用: getExtraBool 从 Extra 中读取指定 key 的 bool 值
- 源码注释: getExtraBool 从 Extra 中读取指定 key 的 bool 值

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `bool`

### `func (a *Account) getExtraString(key string) string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1598)
- 作用: getExtraString 从 Extra 中读取指定 key 的字符串值
- 源码注释: getExtraString 从 Extra 中读取指定 key 的字符串值

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `string`

### `func (a *Account) getExtraStringDefault(key, defaultVal string) string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1611)
- 作用: getExtraStringDefault 从 Extra 中读取指定 key 的字符串值，不存在时返回 defaultVal
- 源码注释: getExtraStringDefault 从 Extra 中读取指定 key 的字符串值，不存在时返回 defaultVal

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
- `defaultVal` (`string`): 参数 `defaultVal`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (a *Account) getExtraInt(key string) int`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1619)
- 作用: getExtraInt 从 Extra 中读取指定 key 的 int 值
- 源码注释: getExtraInt 从 Extra 中读取指定 key 的 int 值

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `int`

### `func (a *Account) GetQuotaDailyResetMode() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1630)
- 作用: GetQuotaDailyResetMode 获取日额度重置模式："rolling"（默认）或 "fixed"
- 源码注释: GetQuotaDailyResetMode 获取日额度重置模式："rolling"（默认）或 "fixed"

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) GetQuotaDailyResetHour() int`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1638)
- 作用: GetQuotaDailyResetHour 获取固定重置的小时（0-23），默认 0
- 源码注释: GetQuotaDailyResetHour 获取固定重置的小时（0-23），默认 0

参数:
- 无参数。
返回值:
- `int`

### `func (a *Account) GetQuotaWeeklyResetMode() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1643)
- 作用: GetQuotaWeeklyResetMode 获取周额度重置模式："rolling"（默认）或 "fixed"
- 源码注释: GetQuotaWeeklyResetMode 获取周额度重置模式："rolling"（默认）或 "fixed"

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) GetQuotaWeeklyResetDay() int`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1651)
- 作用: GetQuotaWeeklyResetDay 获取固定重置的星期几（0=周日, 1=周一, ..., 6=周六），默认 1（周一）
- 源码注释: GetQuotaWeeklyResetDay 获取固定重置的星期几（0=周日, 1=周一, ..., 6=周六），默认 1（周一）

参数:
- 无参数。
返回值:
- `int`

### `func (a *Account) GetQuotaWeeklyResetHour() int`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1662)
- 作用: GetQuotaWeeklyResetHour 获取周配额固定重置的小时（0-23），默认 0
- 源码注释: GetQuotaWeeklyResetHour 获取周配额固定重置的小时（0-23），默认 0

参数:
- 无参数。
返回值:
- `int`

### `func (a *Account) GetQuotaResetTimezone() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1667)
- 作用: GetQuotaResetTimezone 获取固定重置的时区名（IANA），默认 "UTC"
- 源码注释: GetQuotaResetTimezone 获取固定重置的时区名（IANA），默认 "UTC"

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) QuotaNotifyConfig(dim string) (enabled bool, threshold float64, thresholdType string)`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1678)
- 作用: QuotaNotifyConfig returns the notify configuration for a given quota dimension. dim must be one of quotaDimDaily, quotaDimWeekly, quotaDimTotal.
- 源码注释: QuotaNotifyConfig returns the notify configuration for a given quota dimension. dim must be one of quotaDimDaily, quotaDimWeekly, quotaDimTotal.

参数:
- `dim` (`string`): 参数 `dim`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `enabled bool`
- `threshold float64`
- `thresholdType string`

### `func (a *Account) GetQuotaNotifyDailyEnabled() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1685)
- 作用: 获取 `QuotaNotifyDailyEnabled` 相关数据或状态。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) GetQuotaNotifyDailyThreshold() float64`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1690)
- 作用: 获取 `QuotaNotifyDailyThreshold` 相关数据或状态。

参数:
- 无参数。
返回值:
- `float64`

### `func (a *Account) GetQuotaNotifyDailyThresholdType() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1695)
- 作用: 获取 `QuotaNotifyDailyThresholdType` 相关数据或状态。

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) GetQuotaNotifyWeeklyEnabled() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1700)
- 作用: 获取 `QuotaNotifyWeeklyEnabled` 相关数据或状态。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) GetQuotaNotifyWeeklyThreshold() float64`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1705)
- 作用: 获取 `QuotaNotifyWeeklyThreshold` 相关数据或状态。

参数:
- 无参数。
返回值:
- `float64`

### `func (a *Account) GetQuotaNotifyWeeklyThresholdType() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1710)
- 作用: 获取 `QuotaNotifyWeeklyThresholdType` 相关数据或状态。

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) GetQuotaNotifyTotalEnabled() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1715)
- 作用: 获取 `QuotaNotifyTotalEnabled` 相关数据或状态。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) GetQuotaNotifyTotalThreshold() float64`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1720)
- 作用: 获取 `QuotaNotifyTotalThreshold` 相关数据或状态。

参数:
- 无参数。
返回值:
- `float64`

### `func (a *Account) GetQuotaNotifyTotalThresholdType() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1725)
- 作用: 获取 `QuotaNotifyTotalThresholdType` 相关数据或状态。

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) isFixedDailyPeriodExpired(periodStart time.Time) bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1778)
- 作用: isFixedDailyPeriodExpired 检查日配额是否在固定时间模式下已过期
- 源码注释: isFixedDailyPeriodExpired 检查日配额是否在固定时间模式下已过期

参数:
- `periodStart` (`time.Time`): 时间参数 `periodStart`。
返回值:
- `bool`

### `func (a *Account) isFixedWeeklyPeriodExpired(periodStart time.Time) bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1791)
- 作用: isFixedWeeklyPeriodExpired 检查周配额是否在固定时间模式下已过期
- 源码注释: isFixedWeeklyPeriodExpired 检查周配额是否在固定时间模式下已过期

参数:
- `periodStart` (`time.Time`): 时间参数 `periodStart`。
返回值:
- `bool`

### `func (a *Account) HasAnyQuotaLimit() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1896)
- 作用: HasAnyQuotaLimit 检查是否配置了任一维度的配额限制
- 源码注释: HasAnyQuotaLimit 检查是否配置了任一维度的配额限制

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsDailyQuotaPeriodExpired() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1909)
- 作用: IsDailyQuotaPeriodExpired 检查日配额周期是否已过期（用于显示层判断是否需要将 used 归零）
- 源码注释: IsDailyQuotaPeriodExpired 检查日配额周期是否已过期（用于显示层判断是否需要将 used 归零）

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsWeeklyQuotaPeriodExpired() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1918)
- 作用: IsWeeklyQuotaPeriodExpired 检查周配额周期是否已过期（用于显示层判断是否需要将 used 归零）
- 源码注释: IsWeeklyQuotaPeriodExpired 检查周配额周期是否已过期（用于显示层判断是否需要将 used 归零）

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsQuotaExceeded() bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1927)
- 作用: IsQuotaExceeded 检查 API Key 账号配额是否已超限（任一维度超限即返回 true）
- 源码注释: IsQuotaExceeded 检查 API Key 账号配额是否已超限（任一维度超限即返回 true）

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) GetWindowCostLimit() float64`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1963)
- 作用: GetWindowCostLimit 获取 5h 窗口费用阈值（美元） 返回 0 表示未启用
- 源码注释: GetWindowCostLimit 获取 5h 窗口费用阈值（美元） 返回 0 表示未启用

参数:
- 无参数。
返回值:
- `float64`

### `func (a *Account) GetWindowCostStickyReserve() float64`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1975)
- 作用: GetWindowCostStickyReserve 获取粘性会话预留额度（美元） 默认值为 10
- 源码注释: GetWindowCostStickyReserve 获取粘性会话预留额度（美元） 默认值为 10

参数:
- 无参数。
返回值:
- `float64`

### `func (a *Account) GetMaxSessions() int`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1990)
- 作用: GetMaxSessions 获取最大并发会话数 返回 0 表示未启用
- 源码注释: GetMaxSessions 获取最大并发会话数 返回 0 表示未启用

参数:
- 无参数。
返回值:
- `int`

### `func (a *Account) GetSessionIdleTimeoutMinutes() int`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:2002)
- 作用: GetSessionIdleTimeoutMinutes 获取会话空闲超时分钟数 默认值为 5 分钟
- 源码注释: GetSessionIdleTimeoutMinutes 获取会话空闲超时分钟数 默认值为 5 分钟

参数:
- 无参数。
返回值:
- `int`

### `func (a *Account) GetBaseRPM() int`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:2017)
- 作用: GetBaseRPM 获取基础 RPM 限制 返回 0 表示未启用（负数视为无效配置，按 0 处理）
- 源码注释: GetBaseRPM 获取基础 RPM 限制 返回 0 表示未启用（负数视为无效配置，按 0 处理）

参数:
- 无参数。
返回值:
- `int`

### `func (a *Account) GetRPMStrategy() string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:2032)
- 作用: GetRPMStrategy 获取 RPM 策略 "tiered" = 三区模型（默认）, "sticky_exempt" = 粘性豁免
- 源码注释: GetRPMStrategy 获取 RPM 策略 "tiered" = 三区模型（默认）, "sticky_exempt" = 粘性豁免

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) GetRPMStickyBuffer() int`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:2047)
- 作用: GetRPMStickyBuffer 获取 RPM 粘性缓冲数量 Cache-driven: buffer = concurrency + maxSessions（覆盖幽灵窗口 + 稳态会话需求） floor = baseRPM / 5（向后兼容 maxSessions=0 且 concurrency=0 场景）
- 源码注释: GetRPMStickyBuffer 获取 RPM 粘性缓冲数量 Cache-driven: buffer = concurrency + maxSessions（覆盖幽灵窗口 + 稳态会话需求） floor = baseRPM / 5（向后兼容 maxSessions=0 且 concurrency=0 场景）

参数:
- 无参数。
返回值:
- `int`

### `func (a *Account) CheckRPMSchedulability(currentRPM int) WindowCostSchedulability`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:2091)
- 作用: CheckRPMSchedulability 根据当前 RPM 计数检查调度状态 复用 WindowCostSchedulability 三态：Schedulable / StickyOnly / NotSchedulable
- 源码注释: CheckRPMSchedulability 根据当前 RPM 计数检查调度状态 复用 WindowCostSchedulability 三态：Schedulable / StickyOnly / NotSchedulable

参数:
- `currentRPM` (`int`): 参数 `currentRPM`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `WindowCostSchedulability`

### `func (a *Account) CheckWindowCostSchedulability(currentWindowCost float64) WindowCostSchedulability`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:2118)
- 作用: CheckWindowCostSchedulability 根据当前窗口费用检查调度状态 - 费用 < 阈值: WindowCostSchedulable（可正常调度） - 费用 >= 阈值 且 < 阈值+预留: WindowCostStickyOnly（仅粘性会话） - 费用 >= 阈值+预留: WindowCostNotSchedulable（不可调度）
- 源码注释: CheckWindowCostSchedulability 根据当前窗口费用检查调度状态 - 费用 < 阈值: WindowCostSchedulable（可正常调度） - 费用 >= 阈值 且 < 阈值+预留: WindowCostStickyOnly（仅粘性会话） - 费用 >= 阈值+预留: WindowCostNotSchedulable（不可调度）

参数:
- `currentWindowCost` (`float64`): 参数 `currentWindowCost`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `WindowCostSchedulability`

### `func (a *Account) GetCurrentWindowStartTime() time.Time`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:2140)
- 作用: GetCurrentWindowStartTime 获取当前有效的窗口开始时间 逻辑： 1. 如果窗口未过期（SessionWindowEnd 存在且在当前时间之后），使用记录的 SessionWindowStart 2. 否则（窗口过期或未设置），使用新的预测窗口开始时间（从当前整点开始）
- 源码注释: GetCurrentWindowStartTime 获取当前有效的窗口开始时间 逻辑： 1. 如果窗口未过期（SessionWindowEnd 存在且在当前时间之后），使用记录的 SessionWindowStart 2. 否则（窗口过期或未设置），使用新的预测窗口开始时间（从当前整点开始）

参数:
- 无参数。
返回值:
- `time.Time`

### `func (a *Account) isCreditsExhausted() bool`

- 定义位置: [backend/internal/service/antigravity_credits_overages.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_credits_overages.go:53)
- 作用: isCreditsExhausted 检查账号的 AICredits 限流 key 是否生效（积分是否耗尽）。
- 源码注释: isCreditsExhausted 检查账号的 AICredits 限流 key 是否生效（积分是否耗尽）。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) IsSchedulableForModel(requestedModel string) bool`

- 定义位置: [backend/internal/service/antigravity_quota_scope.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_quota_scope.go:23)
- 作用: IsSchedulableForModel 结合模型级限流判断是否可调度。 保持旧签名以兼容既有调用方；默认使用 context.Background()。
- 源码注释: IsSchedulableForModel 结合模型级限流判断是否可调度。 保持旧签名以兼容既有调用方；默认使用 context.Background()。

参数:
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `bool`

### `func (a *Account) IsSchedulableForModelWithContext(ctx context.Context, requestedModel string) bool`

- 定义位置: [backend/internal/service/antigravity_quota_scope.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_quota_scope.go:27)
- 作用: 判断 `SchedulableForModelWithContext` 条件是否成立。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `bool`

### `func (a *Account) GetRateLimitRemainingTime(requestedModel string) time.Duration`

- 定义位置: [backend/internal/service/antigravity_quota_scope.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_quota_scope.go:46)
- 作用: GetRateLimitRemainingTime 获取限流剩余时间（模型级限流） 返回 0 表示未限流或已过期
- 源码注释: GetRateLimitRemainingTime 获取限流剩余时间（模型级限流） 返回 0 表示未限流或已过期

参数:
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `time.Duration`

### `func (a *Account) GetRateLimitRemainingTimeWithContext(ctx context.Context, requestedModel string) time.Duration`

- 定义位置: [backend/internal/service/antigravity_quota_scope.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_quota_scope.go:52)
- 作用: GetRateLimitRemainingTimeWithContext 获取限流剩余时间（模型级限流） 返回 0 表示未限流或已过期
- 源码注释: GetRateLimitRemainingTimeWithContext 获取限流剩余时间（模型级限流） 返回 0 表示未限流或已过期

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `time.Duration`

### `func (a *Account) CodexImageGenerationBridgeOverride() *bool`

- 定义位置: [backend/internal/service/codex_image_generation_bridge.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/codex_image_generation_bridge.go:55)
- 作用: CodexImageGenerationBridgeOverride returns the account-level override for Codex image_generation bridge injection. Nil means follow the channel/global policy.
- 源码注释: CodexImageGenerationBridgeOverride returns the account-level override for Codex image_generation bridge injection. Nil means follow the channel/global policy.

参数:
- 无参数。
返回值:
- `*bool`

### `func (a *Account) isRateLimitActiveForKey(key string) bool`

- 定义位置: [backend/internal/service/model_rate_limit.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/model_rate_limit.go:12)
- 作用: isRateLimitActiveForKey 检查指定 key 的限流是否生效
- 源码注释: isRateLimitActiveForKey 检查指定 key 的限流是否生效

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `bool`

### `func (a *Account) getRateLimitRemainingForKey(key string) time.Duration`

- 定义位置: [backend/internal/service/model_rate_limit.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/model_rate_limit.go:18)
- 作用: getRateLimitRemainingForKey 获取指定 key 的限流剩余时间，0 表示未限流或已过期
- 源码注释: getRateLimitRemainingForKey 获取指定 key 的限流剩余时间，0 表示未限流或已过期

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `time.Duration`

### `func (a *Account) isModelRateLimitedWithContext(ctx context.Context, requestedModel string) bool`

- 定义位置: [backend/internal/service/model_rate_limit.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/model_rate_limit.go:30)
- 作用: `Account` 的内部方法 `isModelRateLimitedWithContext`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `bool`

### `func (a *Account) GetModelRateLimitRemainingTime(requestedModel string) time.Duration`

- 定义位置: [backend/internal/service/model_rate_limit.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/model_rate_limit.go:48)
- 作用: GetModelRateLimitRemainingTime 获取模型限流剩余时间 返回 0 表示未限流或已过期
- 源码注释: GetModelRateLimitRemainingTime 获取模型限流剩余时间 返回 0 表示未限流或已过期

参数:
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `time.Duration`

### `func (a *Account) GetModelRateLimitRemainingTimeWithContext(ctx context.Context, requestedModel string) time.Duration`

- 定义位置: [backend/internal/service/model_rate_limit.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/model_rate_limit.go:52)
- 作用: 获取 `ModelRateLimitRemainingTimeWithContext` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `time.Duration`

### `func (a *Account) modelRateLimitResetAt(scope string) *time.Time`

- 定义位置: [backend/internal/service/model_rate_limit.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/model_rate_limit.go:80)
- 作用: `Account` 的内部方法 `modelRateLimitResetAt`，用于处理该服务职责范围内的子流程。

参数:
- `scope` (`string`): 参数 `scope`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*time.Time`

### `func (a *Account) IsVertexServiceAccount() bool`

- 定义位置: [backend/internal/service/vertex_service_account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/vertex_service_account.go:56)
- 作用: 判断 `VertexServiceAccount` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (a *Account) VertexProjectID() string`

- 定义位置: [backend/internal/service/vertex_service_account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/vertex_service_account.go:60)
- 作用: `Account` 的内部方法 `VertexProjectID`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

### `func (a *Account) VertexLocation(model string) string`

- 定义位置: [backend/internal/service/vertex_service_account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/vertex_service_account.go:74)
- 作用: `Account` 的内部方法 `VertexLocation`，用于处理该服务职责范围内的子流程。

参数:
- `model` (`string`): 模型名称。
返回值:
- `string`

## `AntigravityAccountSwitchError`

### `func (e *AntigravityAccountSwitchError) Error() string`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:101)
- 作用: `AntigravityAccountSwitchError` 的内部方法 `Error`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

## `AntigravityQuotaFetcher`

### `func (f *AntigravityQuotaFetcher) CanFetch(account *Account) bool`

- 定义位置: [backend/internal/service/antigravity_quota_fetcher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_quota_fetcher.go:39)
- 作用: CanFetch 检查是否可以获取此账户的额度
- 源码注释: CanFetch 检查是否可以获取此账户的额度

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `bool`

### `func (f *AntigravityQuotaFetcher) FetchQuota(ctx context.Context, account *Account, proxyURL string) (*QuotaResult, error)`

- 定义位置: [backend/internal/service/antigravity_quota_fetcher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_quota_fetcher.go:48)
- 作用: FetchQuota 获取 Antigravity 账户额度信息
- 源码注释: FetchQuota 获取 Antigravity 账户额度信息

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `proxyURL` (`string`): 参数 `proxyURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*QuotaResult`
- `error`

### `func (f *AntigravityQuotaFetcher) fetchSubscriptionTier(ctx context.Context, client *antigravity.Client, accessToken string) (raw, normalized string, loadResp *antigravity.LoadCodeAssistResponse)`

- 定义位置: [backend/internal/service/antigravity_quota_fetcher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_quota_fetcher.go:95)
- 作用: fetchSubscriptionTier 获取账号订阅等级，失败返回空字符串。 同时返回 LoadCodeAssistResponse，以便提取 AI Credits 余额。
- 源码注释: fetchSubscriptionTier 获取账号订阅等级，失败返回空字符串。 同时返回 LoadCodeAssistResponse，以便提取 AI Credits 余额。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `client` (`*antigravity.Client`): 参数 `client`，类型 `*antigravity.Client`，具体语义需要结合调用上下文。
- `accessToken` (`string`): 上游访问令牌。
返回值:
- `raw string`
- `normalized string`
- `loadResp *antigravity.LoadCodeAssistResponse`

### `func (f *AntigravityQuotaFetcher) buildUsageInfo(modelsResp *antigravity.FetchAvailableModelsResponse, tierRaw, tierNormalized string, loadResp *antigravity.LoadCodeAssistResponse) *UsageInfo`

- 定义位置: [backend/internal/service/antigravity_quota_fetcher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_quota_fetcher.go:129)
- 作用: buildUsageInfo 将 API 响应转换为 UsageInfo。
- 源码注释: buildUsageInfo 将 API 响应转换为 UsageInfo。

参数:
- `modelsResp` (`*antigravity.FetchAvailableModelsResponse`): 参数 `modelsResp`，类型 `*antigravity.FetchAvailableModelsResponse`，具体语义需要结合调用上下文。
- `tierRaw` (`string`): 参数 `tierRaw`，类型 `string`，具体语义需要结合调用上下文。
- `tierNormalized` (`string`): 参数 `tierNormalized`，类型 `string`，具体语义需要结合调用上下文。
- `loadResp` (`*antigravity.LoadCodeAssistResponse`): 参数 `loadResp`，类型 `*antigravity.LoadCodeAssistResponse`，具体语义需要结合调用上下文。
返回值:
- `*UsageInfo`

### `func (f *AntigravityQuotaFetcher) GetProxyURL(ctx context.Context, account *Account) string`

- 定义位置: [backend/internal/service/antigravity_quota_fetcher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_quota_fetcher.go:208)
- 作用: GetProxyURL 获取账户的代理 URL
- 源码注释: GetProxyURL 获取账户的代理 URL

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `string`

## `AntigravityTokenProvider`

### `func (p *AntigravityTokenProvider) SetRefreshAPI(api *OAuthRefreshAPI, executor OAuthRefreshExecutor)`

- 定义位置: [backend/internal/service/antigravity_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_token_provider.go:52)
- 作用: SetRefreshAPI injects unified OAuth refresh API and executor.
- 源码注释: SetRefreshAPI injects unified OAuth refresh API and executor.

参数:
- `api` (`*OAuthRefreshAPI`): 参数 `api`，类型 `*OAuthRefreshAPI`，具体语义需要结合调用上下文。
- `executor` (`OAuthRefreshExecutor`): 参数 `executor`，类型 `OAuthRefreshExecutor`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (p *AntigravityTokenProvider) SetRefreshPolicy(policy ProviderRefreshPolicy)`

- 定义位置: [backend/internal/service/antigravity_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_token_provider.go:58)
- 作用: SetRefreshPolicy injects caller-side refresh policy.
- 源码注释: SetRefreshPolicy injects caller-side refresh policy.

参数:
- `policy` (`ProviderRefreshPolicy`): 参数 `policy`，类型 `ProviderRefreshPolicy`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (p *AntigravityTokenProvider) SetTempUnschedCache(cache TempUnschedCache)`

- 定义位置: [backend/internal/service/antigravity_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_token_provider.go:63)
- 作用: SetTempUnschedCache injects temp unschedulable cache for immediate scheduler sync.
- 源码注释: SetTempUnschedCache injects temp unschedulable cache for immediate scheduler sync.

参数:
- `cache` (`TempUnschedCache`): 参数 `cache`，类型 `TempUnschedCache`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (p *AntigravityTokenProvider) GetAccessToken(ctx context.Context, account *Account) (string, error)`

- 定义位置: [backend/internal/service/antigravity_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_token_provider.go:68)
- 作用: GetAccessToken returns a valid access_token.
- 源码注释: GetAccessToken returns a valid access_token.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `string`
- `error`

### `func (p *AntigravityTokenProvider) shouldAttemptBackfill(accountID int64) bool`

- 定义位置: [backend/internal/service/antigravity_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_token_provider.go:181)
- 作用: shouldAttemptBackfill checks backfill cooldown.
- 源码注释: shouldAttemptBackfill checks backfill cooldown.

参数:
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `bool`

### `func (p *AntigravityTokenProvider) markTempUnschedulable(account *Account, refreshErr error)`

- 定义位置: [backend/internal/service/antigravity_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_token_provider.go:193)
- 作用: markTempUnschedulable 在请求路径上 token 刷新失败时标记账号临时不可调度。 同时写 DB 和 Redis 缓存，确保调度器立即跳过该账号。 使用 background context 因为请求 context 可能已超时。
- 源码注释: markTempUnschedulable 在请求路径上 token 刷新失败时标记账号临时不可调度。 同时写 DB 和 Redis 缓存，确保调度器立即跳过该账号。 使用 background context 因为请求 context 可能已超时。

参数:
- `account` (`*Account`): 账号对象。
- `refreshErr` (`error`): 参数 `refreshErr`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (p *AntigravityTokenProvider) markBackfillAttempted(accountID int64)`

- 定义位置: [backend/internal/service/antigravity_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_token_provider.go:229)
- 作用: `AntigravityTokenProvider` 的内部方法 `markBackfillAttempted`，用于处理该服务职责范围内的子流程。

参数:
- `accountID` (`int64`): 目标账号 ID。
返回值:
- 无返回值。

## `AntigravityTokenRefresher`

### `func (r *AntigravityTokenRefresher) CacheKey(account *Account) string`

- 定义位置: [backend/internal/service/antigravity_token_refresher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_token_refresher.go:29)
- 作用: CacheKey 返回用于分布式锁的缓存键
- 源码注释: CacheKey 返回用于分布式锁的缓存键

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `string`

### `func (r *AntigravityTokenRefresher) CanRefresh(account *Account) bool`

- 定义位置: [backend/internal/service/antigravity_token_refresher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_token_refresher.go:34)
- 作用: CanRefresh 检查是否可以刷新此账户
- 源码注释: CanRefresh 检查是否可以刷新此账户

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `bool`

### `func (r *AntigravityTokenRefresher) NeedsRefresh(account *Account, _ time.Duration) bool`

- 定义位置: [backend/internal/service/antigravity_token_refresher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_token_refresher.go:40)
- 作用: NeedsRefresh 检查账户是否需要刷新 Antigravity 使用固定的15分钟刷新窗口，忽略全局配置
- 源码注释: NeedsRefresh 检查账户是否需要刷新 Antigravity 使用固定的15分钟刷新窗口，忽略全局配置

参数:
- `account` (`*Account`): 账号对象。
- `_` (`time.Duration`): 参数 `_`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (r *AntigravityTokenRefresher) Refresh(ctx context.Context, account *Account) (map[string]any, error)`

- 定义位置: [backend/internal/service/antigravity_token_refresher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_token_refresher.go:58)
- 作用: Refresh 执行 token 刷新
- 源码注释: Refresh 执行 token 刷新

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `map[string]any`
- `error`

## `BackgroundRefreshPolicy`

### `func (p BackgroundRefreshPolicy) handleLockHeld() error`

- 定义位置: [backend/internal/service/refresh_policy.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/refresh_policy.go:87)
- 作用: `BackgroundRefreshPolicy` 的内部方法 `handleLockHeld`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `error`

### `func (p BackgroundRefreshPolicy) handleAlreadyRefreshed() error`

- 定义位置: [backend/internal/service/refresh_policy.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/refresh_policy.go:94)
- 作用: `BackgroundRefreshPolicy` 的内部方法 `handleAlreadyRefreshed`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `error`

## `BackupS3Config`

### `func (c *BackupS3Config) IsConfigured() bool`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:75)
- 作用: IsConfigured 检查必要字段是否已配置
- 源码注释: IsConfigured 检查必要字段是否已配置

参数:
- 无参数。
返回值:
- `bool`

## `BedrockSigner`

### `func (s *BedrockSigner) SignRequest(ctx context.Context, req *http.Request, body []byte) error`

- 定义位置: [backend/internal/service/bedrock_signer.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_signer.go:59)
- 作用: SignRequest 对 HTTP 请求进行 SigV4 签名 重要约束：调用此方法前，req 应只包含 AWS 相关的 header（如 Content-Type、Accept）。 非 AWS header（如 anthropic-beta）会参与签名计算，如果 Bedrock 服务端不识别这些 header， 签名验证可能失败。litellm 通过 _filter_headers_for_aws_signature 实现头过滤， 当前实现中 buildUpstreamRequestBedrock 仅设置了 Content-Type 和 Accept，因此是安全的。
- 源码注释: SignRequest 对 HTTP 请求进行 SigV4 签名 重要约束：调用此方法前，req 应只包含 AWS 相关的 header（如 Content-Type、Accept）。 非 AWS header（如 anthropic-beta）会参与签名计算，如果 Bedrock 服务端不识别这些 header， 签名验证可能失败。litellm 通过 _filter_headers_for_aws_signature 实现头过滤， 当前实现中 buildUpstreamRequestBedrock 仅设置了 Content-Type 和 Accept，因此是安全的。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`*http.Request`): 请求参数对象，聚合当前操作所需的输入字段。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `error`

## `BetaBlockedError`

### `func (e *BetaBlockedError) Error() string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6369)
- 作用: `BetaBlockedError` 的内部方法 `Error`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

## `BillingMode`

### `func (m BillingMode) IsValid() bool`

- 定义位置: [backend/internal/service/channel.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel.go:20)
- 作用: IsValid 检查 BillingMode 是否为合法值
- 源码注释: IsValid 检查 BillingMode 是否为合法值

参数:
- 无参数。
返回值:
- `bool`

## `Channel`

### `func (c *Channel) IsActive() bool`

- 定义位置: [backend/internal/service/channel.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel.go:110)
- 作用: IsActive 判断渠道是否启用
- 源码注释: IsActive 判断渠道是否启用

参数:
- 无参数。
返回值:
- `bool`

### `func (c *Channel) normalizeBillingModelSource()`

- 定义位置: [backend/internal/service/channel.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel.go:117)
- 作用: normalizeBillingModelSource 若 BillingModelSource 为空则回填默认值 ChannelMapped。 作为 *Channel 的实体方法集中管理默认值，service 层只需在 Channel 进入内存 （缓存装填、repo 读出）时调用一次，下游读路径就无需重复兜底。
- 源码注释: normalizeBillingModelSource 若 BillingModelSource 为空则回填默认值 ChannelMapped。 作为 *Channel 的实体方法集中管理默认值，service 层只需在 Channel 进入内存 （缓存装填、repo 读出）时调用一次，下游读路径就无需重复兜底。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (c *Channel) GetModelPricing(model string) *ChannelModelPricing`

- 定义位置: [backend/internal/service/channel.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel.go:128)
- 作用: GetModelPricing 根据模型名查找渠道定价，未找到返回 nil。 精确匹配，大小写不敏感。返回值拷贝，不污染缓存。
- 源码注释: GetModelPricing 根据模型名查找渠道定价，未找到返回 nil。 精确匹配，大小写不敏感。返回值拷贝，不污染缓存。

参数:
- `model` (`string`): 模型名称。
返回值:
- `*ChannelModelPricing`

### `func (c *Channel) Clone() *Channel`

- 定义位置: [backend/internal/service/channel.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel.go:187)
- 作用: Clone 返回 Channel 的深拷贝
- 源码注释: Clone 返回 Channel 的深拷贝

参数:
- 无参数。
返回值:
- `*Channel`

### `func (c *Channel) IsWebSearchEmulationEnabled(platform string) bool`

- 定义位置: [backend/internal/service/channel.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel.go:239)
- 作用: IsWebSearchEmulationEnabled 返回该渠道是否为指定平台启用了 web search 模拟。
- 源码注释: IsWebSearchEmulationEnabled 返回该渠道是否为指定平台启用了 web search 模拟。

参数:
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (c *Channel) GetModelPricingByPlatform(platform, model string) *ChannelModelPricing`

- 定义位置: [backend/internal/service/channel.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel.go:387)
- 作用: GetModelPricingByPlatform 在指定平台下查找精确模型的定价，未找到返回 nil。 与 GetModelPricing 的区别：按 Platform 隔离，避免跨平台同名模型误匹配。
- 源码注释: GetModelPricingByPlatform 在指定平台下查找精确模型的定价，未找到返回 nil。 与 GetModelPricing 的区别：按 Platform 隔离，避免跨平台同名模型误匹配。

参数:
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `model` (`string`): 模型名称。
返回值:
- `*ChannelModelPricing`

### `func (c *Channel) SupportedModels() []SupportedModel`

- 定义位置: [backend/internal/service/channel.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel.go:472)
- 作用: SupportedModels 计算渠道的支持模型列表，结果保证不含通配符。 算法（mapping ∪ pricing 并联）： - Pass A（mapping）：遍历 ModelMapping - 精确 src → target：显示名 = src（用户视角），定价用 target 在同 platform 定价里查 （mapping 改写后实际计费的是 target；这是用户感知的"实际花费"）。 target 为空或为通配符时退化为按 src 自查。 - 通配符 src（如 "claude-3-*"）：用同 platform 定价里前缀匹配的模型作为候选展开， 每个候选用自身定价（通配符场景一般是 passthrough，target 通常也是通配符）。 - "*" 单独 mapping key 走通配符分支（前缀为空 → 全展开）。 - Pass B（pricing-only）：遍历 ModelPricing 中所有非通配符模型，对未在 Pass A 添加过的 补齐——显示名 = 定价模型名，定价 = 自身（这是关键修复：定价存在即代表渠道支持该模型， 即使没配映射）。 显示名命中定价时使用**定价的原始大小写**（定价是模型身份的事实来源）。 按 (Platform, Name) 稳定排序，按 (Platform, lowercase(Name)) 去重，先到者胜出。 注意：定价仅在 channel.ModelPricing 内查找——全局 LiteLLM 回落由调用方 （`ChannelService.ListAvailable`）在合成展示数据时叠加。
- 源码注释: SupportedModels 计算渠道的支持模型列表，结果保证不含通配符。 算法（mapping ∪ pricing 并联）： - Pass A（mapping）：遍历 ModelMapping - 精确 src → target：显示名 = src（用户视角），定价用 target 在同 platform 定价里查 （mapping 改写后实际计费的是 target；这是用户感知的"实际花费"）。 target 为空或为通配符时退化为按 src 自查。 - 通配符 src（如 "claude-3-*"）：用同 platform 定价里前缀匹配的模型作为候选展开， 每个候选用自身定价（通配符场景一般是 passthrough，target 通常也是通配符）。 - "*" 单独 mapping key 走通配符分支（前缀为空 → 全展开）。 - Pass B（pricing-only）：遍历 ModelPricing 中所有非通配符模型，对未在 Pass A 添加过的 补齐——显示名 = 定价模型名，定价 = 自身（这是关键修复：定价存在即代表渠道支持该模型， 即使没配映射）。 显示名命中定价时使用**定价的原始大小写**（定价是模型身份的事实来源）。 按 (Platform, Name) 稳定排序，按 (Platform, lowercase(Name)) 去重，先到者胜出。 注意：定价仅在 channel.ModelPricing 内查找——全局 LiteLLM 回落由调用方 （`ChannelService.ListAvailable`）在合成展示数据时叠加。

参数:
- 无参数。
返回值:
- `[]SupportedModel`

### `func (c *Channel) CodexImageGenerationBridgeOverride(platform string) *bool`

- 定义位置: [backend/internal/service/codex_image_generation_bridge.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/codex_image_generation_bridge.go:46)
- 作用: CodexImageGenerationBridgeOverride returns the channel-level override for Codex image_generation bridge injection. Nil means follow the global/account policy.
- 源码注释: CodexImageGenerationBridgeOverride returns the channel-level override for Codex image_generation bridge injection. Nil means follow the global/account policy.

参数:
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*bool`

## `ChannelMappingResult`

### `func (r ChannelMappingResult) BuildModelMappingChain(reqModel, upstreamModel string) string`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:107)
- 作用: BuildModelMappingChain 根据映射结果和上游实际模型构建映射链描述。 reqModel: 客户端请求的原始模型名。 upstreamModel: 上游实际使用的模型名（ForwardResult.UpstreamModel）。 返回空字符串表示无映射。
- 源码注释: BuildModelMappingChain 根据映射结果和上游实际模型构建映射链描述。 reqModel: 客户端请求的原始模型名。 upstreamModel: 上游实际使用的模型名（ForwardResult.UpstreamModel）。 返回空字符串表示无映射。

参数:
- `reqModel` (`string`): 参数 `reqModel`，类型 `string`，具体语义需要结合调用上下文。
- `upstreamModel` (`string`): 参数 `upstreamModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (r ChannelMappingResult) ToUsageFields(reqModel, upstreamModel string) ChannelUsageFields`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:121)
- 作用: ToUsageFields 将渠道映射结果转为使用记录字段
- 源码注释: ToUsageFields 将渠道映射结果转为使用记录字段

参数:
- `reqModel` (`string`): 参数 `reqModel`，类型 `string`，具体语义需要结合调用上下文。
- `upstreamModel` (`string`): 参数 `upstreamModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `ChannelUsageFields`

## `ChannelModelPricing`

### `func (p *ChannelModelPricing) GetIntervalForContext(totalTokens int) *PricingInterval`

- 定义位置: [backend/internal/service/channel.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel.go:157)
- 作用: GetIntervalForContext 根据总 context token 数查找匹配的区间。
- 源码注释: GetIntervalForContext 根据总 context token 数查找匹配的区间。

参数:
- `totalTokens` (`int`): 参数 `totalTokens`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*PricingInterval`

### `func (p *ChannelModelPricing) GetTierByLabel(label string) *PricingInterval`

- 定义位置: [backend/internal/service/channel.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel.go:162)
- 作用: GetTierByLabel 根据标签查找层级（用于 per_request / image 模式）
- 源码注释: GetTierByLabel 根据标签查找层级（用于 per_request / image 模式）

参数:
- `label` (`string`): 参数 `label`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*PricingInterval`

### `func (p ChannelModelPricing) Clone() ChannelModelPricing`

- 定义位置: [backend/internal/service/channel.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel.go:173)
- 作用: Clone 返回 ChannelModelPricing 的拷贝（切片独立，指针字段共享，调用方只读安全）
- 源码注释: Clone 返回 ChannelModelPricing 的拷贝（切片独立，指针字段共享，调用方只读安全）

参数:
- 无参数。
返回值:
- `ChannelModelPricing`

## `ChannelMonitorRunner`

### `func (r *ChannelMonitorRunner) Start()`

- 定义位置: [backend/internal/service/channel_monitor_runner.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_runner.go:99)
- 作用: Start 加载所有 enabled monitor 并为每个建立独立定时任务。 调用方需保证只调一次（wire ProvideChannelMonitorRunner 内只调一次）。
- 源码注释: Start 加载所有 enabled monitor 并为每个建立独立定时任务。 调用方需保证只调一次（wire ProvideChannelMonitorRunner 内只调一次）。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (r *ChannelMonitorRunner) Schedule(m *ChannelMonitor)`

- 定义位置: [backend/internal/service/channel_monitor_runner.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_runner.go:128)
- 作用: Schedule 为指定监控创建（或重置）独立定时任务。 - m.Enabled=false → 等同于 Unschedule(m.ID) - 已存在的任务会先被取消再重建（适用于 IntervalSeconds 变更场景） - 新任务立即触发首次检测，之后按 IntervalSeconds 周期触发
- 源码注释: Schedule 为指定监控创建（或重置）独立定时任务。 - m.Enabled=false → 等同于 Unschedule(m.ID) - 已存在的任务会先被取消再重建（适用于 IntervalSeconds 变更场景） - 新任务立即触发首次检测，之后按 IntervalSeconds 周期触发

参数:
- `m` (`*ChannelMonitor`): 参数 `m`，类型 `*ChannelMonitor`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (r *ChannelMonitorRunner) Unschedule(id int64)`

- 定义位置: [backend/internal/service/channel_monitor_runner.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_runner.go:179)
- 作用: Unschedule 取消指定监控的定时任务（若存在）。 已经在执行中的检测会通过 ctx 取消信号传递。
- 源码注释: Unschedule 取消指定监控的定时任务（若存在）。 已经在执行中的检测会通过 ctx 取消信号传递。

参数:
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- 无返回值。

### `func (r *ChannelMonitorRunner) Stop()`

- 定义位置: [backend/internal/service/channel_monitor_runner.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_runner.go:195)
- 作用: Stop 优雅停止：取消所有任务、关闭池。
- 源码注释: Stop 优雅停止：取消所有任务、关闭池。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (r *ChannelMonitorRunner) runScheduled(ctx context.Context, task *scheduledMonitor)`

- 定义位置: [backend/internal/service/channel_monitor_runner.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_runner.go:215)
- 作用: runScheduled 单个监控的循环：立即触发首次（满足"新建/启用即跑"）， 之后按 interval 周期触发；ctx 取消即退出。
- 源码注释: runScheduled 单个监控的循环：立即触发首次（满足"新建/启用即跑"）， 之后按 interval 周期触发；ctx 取消即退出。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `task` (`*scheduledMonitor`): 参数 `task`，类型 `*scheduledMonitor`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (r *ChannelMonitorRunner) fire(ctx context.Context, task *scheduledMonitor)`

- 定义位置: [backend/internal/service/channel_monitor_runner.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_runner.go:234)
- 作用: fire 提交一次检测到 worker 池。功能开关关闭时跳过本次（不取消任务， 重新启用时立即恢复）；池满或重复在飞时也跳过。
- 源码注释: fire 提交一次检测到 worker 池。功能开关关闭时跳过本次（不取消任务， 重新启用时立即恢复）；池满或重复在飞时也跳过。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `task` (`*scheduledMonitor`): 参数 `task`，类型 `*scheduledMonitor`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (r *ChannelMonitorRunner) tryAcquireInFlight(id int64) bool`

- 定义位置: [backend/internal/service/channel_monitor_runner.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_runner.go:255)
- 作用: tryAcquireInFlight 原子地占用 monitor 的 in-flight 槽。 已被占用返回 false（调用方应跳过本次提交）。
- 源码注释: tryAcquireInFlight 原子地占用 monitor 的 in-flight 槽。 已被占用返回 false（调用方应跳过本次提交）。

参数:
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `bool`

### `func (r *ChannelMonitorRunner) releaseInFlight(id int64)`

- 定义位置: [backend/internal/service/channel_monitor_runner.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_runner.go:266)
- 作用: releaseInFlight 释放 in-flight 槽。runOne 完成（含 panic recover）后必须调用。
- 源码注释: releaseInFlight 释放 in-flight 槽。runOne 完成（含 panic recover）后必须调用。

参数:
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- 无返回值。

### `func (r *ChannelMonitorRunner) runOne(id int64, name string)`

- 定义位置: [backend/internal/service/channel_monitor_runner.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_runner.go:274)
- 作用: runOne 执行单个监控的检测。所有错误只记日志，不熔断。 任务结束时（含 panic recover）必须释放 in-flight 槽。
- 源码注释: runOne 执行单个监控的检测。所有错误只记日志，不熔断。 任务结束时（含 panic recover）必须释放 in-flight 槽。

参数:
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `name` (`string`): 名称字段或展示名称。
返回值:
- 无返回值。

## `ClaudeCodeValidator`

### `func (v *ClaudeCodeValidator) Validate(r *http.Request, body map[string]any) bool`

- 定义位置: [backend/internal/service/claude_code_validator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/claude_code_validator.go:67)
- 作用: Validate 验证请求是否来自 Claude Code CLI 采用与 claude-relay-service 完全一致的验证策略： Step 1: User-Agent 检查 (必需) - 必须是 claude-cli/x.x.x Step 2: 对于非 messages 路径，只要 UA 匹配就通过 Step 3: 检查 max_tokens=1 + haiku 探测请求绕过（UA 已验证） Step 4: 对于 messages 路径，进行严格验证： - System prompt 相似度检查 - X-App header 检查 - anthropic-beta header 检查 - anthropic-version header 检查 - metadata.user_id 格式验证
- 源码注释: Validate 验证请求是否来自 Claude Code CLI 采用与 claude-relay-service 完全一致的验证策略： Step 1: User-Agent 检查 (必需) - 必须是 claude-cli/x.x.x Step 2: 对于非 messages 路径，只要 UA 匹配就通过 Step 3: 检查 max_tokens=1 + haiku 探测请求绕过（UA 已验证） Step 4: 对于 messages 路径，进行严格验证： - System prompt 相似度检查 - X-App header 检查 - anthropic-beta header 检查 - anthropic-version header 检查 - metadata.user_id 格式验证

参数:
- `r` (`*http.Request`): 参数 `r`，类型 `*http.Request`，具体语义需要结合调用上下文。
- `body` (`map[string]any`): 原始请求体或响应体字节内容。
返回值:
- `bool`

### `func (v *ClaudeCodeValidator) hasClaudeCodeSystemPrompt(body map[string]any) bool`

- 定义位置: [backend/internal/service/claude_code_validator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/claude_code_validator.go:133)
- 作用: hasClaudeCodeSystemPrompt 检查请求是否包含 Claude Code 系统提示词 使用字符串相似度匹配（Dice coefficient）
- 源码注释: hasClaudeCodeSystemPrompt 检查请求是否包含 Claude Code 系统提示词 使用字符串相似度匹配（Dice coefficient）

参数:
- `body` (`map[string]any`): 原始请求体或响应体字节内容。
返回值:
- `bool`

### `func (v *ClaudeCodeValidator) bestSimilarityScore(text string) float64`

- 定义位置: [backend/internal/service/claude_code_validator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/claude_code_validator.go:172)
- 作用: bestSimilarityScore 计算文本与所有 Claude Code 模板的最佳相似度
- 源码注释: bestSimilarityScore 计算文本与所有 Claude Code 模板的最佳相似度

参数:
- `text` (`string`): 参数 `text`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `float64`

### `func (v *ClaudeCodeValidator) ValidateUserAgent(ua string) bool`

- 定义位置: [backend/internal/service/claude_code_validator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/claude_code_validator.go:252)
- 作用: ValidateUserAgent 仅验证 User-Agent（用于不需要解析请求体的场景）
- 源码注释: ValidateUserAgent 仅验证 User-Agent（用于不需要解析请求体的场景）

参数:
- `ua` (`string`): 参数 `ua`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (v *ClaudeCodeValidator) IncludesClaudeCodeSystemPrompt(body map[string]any) bool`

- 定义位置: [backend/internal/service/claude_code_validator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/claude_code_validator.go:258)
- 作用: IncludesClaudeCodeSystemPrompt 检查请求体是否包含 Claude Code 系统提示词 只要存在匹配的系统提示词就返回 true（用于宽松检测）
- 源码注释: IncludesClaudeCodeSystemPrompt 检查请求体是否包含 Claude Code 系统提示词 只要存在匹配的系统提示词就返回 true（用于宽松检测）

参数:
- `body` (`map[string]any`): 原始请求体或响应体字节内容。
返回值:
- `bool`

### `func (v *ClaudeCodeValidator) ExtractVersion(ua string) string`

- 定义位置: [backend/internal/service/claude_code_validator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/claude_code_validator.go:277)
- 作用: ExtractVersion 从 User-Agent 中提取 Claude Code 版本号 返回 "2.1.22" 形式的版本号，如果不匹配返回空字符串
- 源码注释: ExtractVersion 从 User-Agent 中提取 Claude Code 版本号 返回 "2.1.22" 形式的版本号，如果不匹配返回空字符串

参数:
- `ua` (`string`): 参数 `ua`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

## `ClaudeTokenProvider`

### `func (p *ClaudeTokenProvider) SetRefreshAPI(api *OAuthRefreshAPI, executor OAuthRefreshExecutor)`

- 定义位置: [backend/internal/service/claude_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/claude_token_provider.go:44)
- 作用: SetRefreshAPI injects unified OAuth refresh API and executor.
- 源码注释: SetRefreshAPI injects unified OAuth refresh API and executor.

参数:
- `api` (`*OAuthRefreshAPI`): 参数 `api`，类型 `*OAuthRefreshAPI`，具体语义需要结合调用上下文。
- `executor` (`OAuthRefreshExecutor`): 参数 `executor`，类型 `OAuthRefreshExecutor`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (p *ClaudeTokenProvider) SetRefreshPolicy(policy ProviderRefreshPolicy)`

- 定义位置: [backend/internal/service/claude_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/claude_token_provider.go:50)
- 作用: SetRefreshPolicy injects caller-side refresh policy.
- 源码注释: SetRefreshPolicy injects caller-side refresh policy.

参数:
- `policy` (`ProviderRefreshPolicy`): 参数 `policy`，类型 `ProviderRefreshPolicy`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (p *ClaudeTokenProvider) GetAccessToken(ctx context.Context, account *Account) (string, error)`

- 定义位置: [backend/internal/service/claude_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/claude_token_provider.go:55)
- 作用: GetAccessToken returns a valid access_token.
- 源码注释: GetAccessToken returns a valid access_token.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `string`
- `error`

### `func (p *ClaudeTokenProvider) getServiceAccountAccessToken(ctx context.Context, account *Account) (string, error)`

- 定义位置: [backend/internal/service/claude_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/claude_token_provider.go:164)
- 作用: `ClaudeTokenProvider` 的内部方法 `getServiceAccountAccessToken`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `string`
- `error`

## `ClaudeTokenRefresher`

### `func (r *ClaudeTokenRefresher) CacheKey(account *Account) string`

- 定义位置: [backend/internal/service/token_refresher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresher.go:36)
- 作用: CacheKey 返回用于分布式锁的缓存键
- 源码注释: CacheKey 返回用于分布式锁的缓存键

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `string`

### `func (r *ClaudeTokenRefresher) CanRefresh(account *Account) bool`

- 定义位置: [backend/internal/service/token_refresher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresher.go:43)
- 作用: CanRefresh 检查是否能处理此账号 只处理 anthropic 平台的 oauth 类型账号 setup-token 虽然也是OAuth，但有效期1年，不需要频繁刷新
- 源码注释: CanRefresh 检查是否能处理此账号 只处理 anthropic 平台的 oauth 类型账号 setup-token 虽然也是OAuth，但有效期1年，不需要频繁刷新

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `bool`

### `func (r *ClaudeTokenRefresher) NeedsRefresh(account *Account, refreshWindow time.Duration) bool`

- 定义位置: [backend/internal/service/token_refresher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresher.go:50)
- 作用: NeedsRefresh 检查token是否需要刷新 基于 expires_at 字段判断是否在刷新窗口内
- 源码注释: NeedsRefresh 检查token是否需要刷新 基于 expires_at 字段判断是否在刷新窗口内

参数:
- `account` (`*Account`): 账号对象。
- `refreshWindow` (`time.Duration`): 参数 `refreshWindow`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (r *ClaudeTokenRefresher) Refresh(ctx context.Context, account *Account) (map[string]any, error)`

- 定义位置: [backend/internal/service/token_refresher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresher.go:60)
- 作用: Refresh 执行token刷新 保留原有credentials中的所有字段，只更新token相关字段
- 源码注释: Refresh 执行token刷新 保留原有credentials中的所有字段，只更新token相关字段

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `map[string]any`
- `error`

## `CodexToolCorrector`

### `func (c *CodexToolCorrector) CorrectToolCallsInSSEData(data string) (string, bool)`

- 定义位置: [backend/internal/service/openai_tool_corrector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_corrector.go:65)
- 作用: CorrectToolCallsInSSEData 修正 SSE 数据中的工具调用 返回修正后的数据和是否进行了修正
- 源码注释: CorrectToolCallsInSSEData 修正 SSE 数据中的工具调用 返回修正后的数据和是否进行了修正

参数:
- `data` (`string`): 待处理的数据载荷。
返回值:
- `string`
- `bool`

### `func (c *CodexToolCorrector) CorrectToolCallsInSSEBytes(data []byte) ([]byte, bool)`

- 定义位置: [backend/internal/service/openai_tool_corrector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_corrector.go:78)
- 作用: CorrectToolCallsInSSEBytes 修正 SSE JSON 数据中的工具调用（字节路径）。 返回修正后的数据和是否进行了修正。
- 源码注释: CorrectToolCallsInSSEBytes 修正 SSE JSON 数据中的工具调用（字节路径）。 返回修正后的数据和是否进行了修正。

参数:
- `data` (`[]byte`): 待处理的数据载荷。
返回值:
- `[]byte`
- `bool`

### `func (c *CodexToolCorrector) correctToolCallsArrayAtPath(data []byte, toolCallsPath string) ([]byte, bool)`

- 定义位置: [backend/internal/service/openai_tool_corrector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_corrector.go:143)
- 作用: correctToolCallsArrayAtPath 修正指定路径下 tool_calls 数组中的工具名称。
- 源码注释: correctToolCallsArrayAtPath 修正指定路径下 tool_calls 数组中的工具名称。

参数:
- `data` (`[]byte`): 待处理的数据载荷。
- `toolCallsPath` (`string`): 参数 `toolCallsPath`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `bool`

### `func (c *CodexToolCorrector) correctFunctionAtPath(data []byte, functionPath string) ([]byte, bool)`

- 定义位置: [backend/internal/service/openai_tool_corrector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_corrector.go:161)
- 作用: correctFunctionAtPath 修正指定路径下单个函数调用的工具名称和参数。
- 源码注释: correctFunctionAtPath 修正指定路径下单个函数调用的工具名称和参数。

参数:
- `data` (`[]byte`): 待处理的数据载荷。
- `functionPath` (`string`): 参数 `functionPath`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `bool`

### `func (c *CodexToolCorrector) correctToolParametersAtPath(data []byte, argumentsPath, toolName string) ([]byte, bool)`

- 定义位置: [backend/internal/service/openai_tool_corrector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_corrector.go:193)
- 作用: correctToolParametersAtPath 修正指定路径下 arguments 参数。
- 源码注释: correctToolParametersAtPath 修正指定路径下 arguments 参数。

参数:
- `data` (`[]byte`): 待处理的数据载荷。
- `argumentsPath` (`string`): 参数 `argumentsPath`，类型 `string`，具体语义需要结合调用上下文。
- `toolName` (`string`): 参数 `toolName`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `bool`

### `func (c *CodexToolCorrector) correctToolArgumentsJSON(argsJSON, toolName string) (string, bool)`

- 定义位置: [backend/internal/service/openai_tool_corrector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_corrector.go:240)
- 作用: correctToolArgumentsJSON 修正工具参数 JSON（对象字符串），返回修正后的 JSON 与是否变更。
- 源码注释: correctToolArgumentsJSON 修正工具参数 JSON（对象字符串），返回修正后的 JSON 与是否变更。

参数:
- `argsJSON` (`string`): 参数 `argsJSON`，类型 `string`，具体语义需要结合调用上下文。
- `toolName` (`string`): 参数 `toolName`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `bool`

### `func (c *CodexToolCorrector) recordCorrection(from, to string)`

- 定义位置: [backend/internal/service/openai_tool_corrector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_corrector.go:339)
- 作用: recordCorrection 记录一次工具名称修正
- 源码注释: recordCorrection 记录一次工具名称修正

参数:
- `from` (`string`): 参数 `from`，类型 `string`，具体语义需要结合调用上下文。
- `to` (`string`): 参数 `to`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (c *CodexToolCorrector) GetStats() ToolCorrectionStats`

- 定义位置: [backend/internal/service/openai_tool_corrector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_corrector.go:352)
- 作用: GetStats 获取工具修正统计信息
- 源码注释: GetStats 获取工具修正统计信息

参数:
- 无参数。
返回值:
- `ToolCorrectionStats`

### `func (c *CodexToolCorrector) ResetStats()`

- 定义位置: [backend/internal/service/openai_tool_corrector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_corrector.go:369)
- 作用: ResetStats 重置统计信息
- 源码注释: ResetStats 重置统计信息

参数:
- 无参数。
返回值:
- 无返回值。

## `CompositeTokenCacheInvalidator`

### `func (c *CompositeTokenCacheInvalidator) InvalidateToken(ctx context.Context, account *Account) error`

- 定义位置: [backend/internal/service/token_cache_invalidator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_cache_invalidator.go:23)
- 作用: `CompositeTokenCacheInvalidator` 的内部方法 `InvalidateToken`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `error`

## `ContentModerationConfig`

### `func (cfg *ContentModerationConfig) normalize()`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1457)
- 作用: `ContentModerationConfig` 的内部方法 `normalize`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (cfg *ContentModerationConfig) includesGroup(groupID *int64) bool`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1534)
- 作用: `ContentModerationConfig` 的内部方法 `includesGroup`，用于处理该服务职责范围内的子流程。

参数:
- `groupID` (`*int64`): 目标分组 ID。
返回值:
- `bool`

### `func (cfg *ContentModerationConfig) shouldSample(hashText string) bool`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1556)
- 作用: `ContentModerationConfig` 的内部方法 `shouldSample`，用于处理该服务职责范围内的子流程。

参数:
- `hashText` (`string`): 布尔控制参数 `hashText`，用于开关或条件判断。
返回值:
- `bool`

### `func (cfg *ContentModerationConfig) apiKeys() []string`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1570)
- 作用: `ContentModerationConfig` 的内部方法 `apiKeys`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `[]string`

## `ContentModerationInput`

### `func (in *ContentModerationInput) Normalize()`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:265)
- 作用: 规范化 `` 的输入或内部表示。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (in ContentModerationInput) IsEmpty() bool`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:273)
- 作用: 判断 `Empty` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (in ContentModerationInput) ModerationInput() any`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:277)
- 作用: `ContentModerationInput` 的内部方法 `ModerationInput`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `any`

### `func (in ContentModerationInput) ExcerptText() string`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:295)
- 作用: `ContentModerationInput` 的内部方法 `ExcerptText`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

### `func (in ContentModerationInput) Hash() string`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:299)
- 作用: 判断是否具备 `h`。

参数:
- 无参数。
返回值:
- `string`

## `DigestSessionStore`

### `func (s *DigestSessionStore) Save(groupID int64, prefixHash, digestChain, uuid string, accountID int64, oldDigestChain string)`

- 定义位置: [backend/internal/service/digest_session_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/digest_session_store.go:34)
- 作用: Save 保存摘要会话。oldDigestChain 为 Find 返回的 matchedChain，用于删旧 key。
- 源码注释: Save 保存摘要会话。oldDigestChain 为 Find 返回的 matchedChain，用于删旧 key。

参数:
- `groupID` (`int64`): 目标分组 ID。
- `prefixHash` (`string`): 参数 `prefixHash`，类型 `string`，具体语义需要结合调用上下文。
- `digestChain` (`string`): 参数 `digestChain`，类型 `string`，具体语义需要结合调用上下文。
- `uuid` (`string`): 参数 `uuid`，类型 `string`，具体语义需要结合调用上下文。
- `accountID` (`int64`): 目标账号 ID。
- `oldDigestChain` (`string`): 参数 `oldDigestChain`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *DigestSessionStore) Find(groupID int64, prefixHash, digestChain string) (uuid string, accountID int64, matchedChain string, found bool)`

- 定义位置: [backend/internal/service/digest_session_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/digest_session_store.go:46)
- 作用: Find 查找摘要会话，从完整 chain 逐段截断，返回最长匹配及对应 matchedChain。
- 源码注释: Find 查找摘要会话，从完整 chain 逐段截断，返回最长匹配及对应 matchedChain。

参数:
- `groupID` (`int64`): 目标分组 ID。
- `prefixHash` (`string`): 参数 `prefixHash`，类型 `string`，具体语义需要结合调用上下文。
- `digestChain` (`string`): 参数 `digestChain`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `uuid string`
- `accountID int64`
- `matchedChain string`
- `found bool`

## `GeminiQuotaPolicy`

### `func (p *GeminiQuotaPolicy) ApplyOverrides(tiers map[string]config.GeminiTierQuotaConfig)`

- 定义位置: [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:211)
- 作用: 应用 `Overrides` 相关规则、配置或变换。

参数:
- `tiers` (`map[string]config.GeminiTierQuotaConfig`): 参数 `tiers`，类型 `map[string]config.GeminiTierQuotaConfig`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (p *GeminiQuotaPolicy) ApplyQuotaRulesOverrides(rules map[string]geminiQuotaRuleOverride)`

- 定义位置: [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:249)
- 作用: 应用 `QuotaRulesOverrides` 相关规则、配置或变换。

参数:
- `rules` (`map[string]geminiQuotaRuleOverride`): 参数 `rules`，类型 `map[string]geminiQuotaRuleOverride`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (p *GeminiQuotaPolicy) QuotaForTier(tierID string) (GeminiQuota, bool)`

- 定义位置: [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:290)
- 作用: `GeminiQuotaPolicy` 的内部方法 `QuotaForTier`，用于处理该服务职责范围内的子流程。

参数:
- `tierID` (`string`): `tierID` 对应的业务 ID。
返回值:
- `GeminiQuota`
- `bool`

### `func (p *GeminiQuotaPolicy) CooldownForTier(tierID string) time.Duration`

- 定义位置: [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:298)
- 作用: `GeminiQuotaPolicy` 的内部方法 `CooldownForTier`，用于处理该服务职责范围内的子流程。

参数:
- `tierID` (`string`): `tierID` 对应的业务 ID。
返回值:
- `time.Duration`

### `func (p *GeminiQuotaPolicy) policyForTier(tierID string) (GeminiTierPolicy, bool)`

- 定义位置: [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:306)
- 作用: `GeminiQuotaPolicy` 的内部方法 `policyForTier`，用于处理该服务职责范围内的子流程。

参数:
- `tierID` (`string`): `tierID` 对应的业务 ID。
返回值:
- `GeminiTierPolicy`
- `bool`

## `GeminiTokenProvider`

### `func (p *GeminiTokenProvider) SetRefreshAPI(api *OAuthRefreshAPI, executor OAuthRefreshExecutor)`

- 定义位置: [backend/internal/service/gemini_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_token_provider.go:42)
- 作用: SetRefreshAPI injects unified OAuth refresh API and executor.
- 源码注释: SetRefreshAPI injects unified OAuth refresh API and executor.

参数:
- `api` (`*OAuthRefreshAPI`): 参数 `api`，类型 `*OAuthRefreshAPI`，具体语义需要结合调用上下文。
- `executor` (`OAuthRefreshExecutor`): 参数 `executor`，类型 `OAuthRefreshExecutor`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (p *GeminiTokenProvider) SetRefreshPolicy(policy ProviderRefreshPolicy)`

- 定义位置: [backend/internal/service/gemini_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_token_provider.go:48)
- 作用: SetRefreshPolicy injects caller-side refresh policy.
- 源码注释: SetRefreshPolicy injects caller-side refresh policy.

参数:
- `policy` (`ProviderRefreshPolicy`): 参数 `policy`，类型 `ProviderRefreshPolicy`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (p *GeminiTokenProvider) GetAccessToken(ctx context.Context, account *Account) (string, error)`

- 定义位置: [backend/internal/service/gemini_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_token_provider.go:52)
- 作用: 获取 `AccessToken` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `string`
- `error`

### `func (p *GeminiTokenProvider) getServiceAccountAccessToken(ctx context.Context, account *Account) (string, error)`

- 定义位置: [backend/internal/service/gemini_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_token_provider.go:174)
- 作用: `GeminiTokenProvider` 的内部方法 `getServiceAccountAccessToken`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `string`
- `error`

## `GeminiTokenRefresher`

### `func (r *GeminiTokenRefresher) CacheKey(account *Account) string`

- 定义位置: [backend/internal/service/gemini_token_refresher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_token_refresher.go:17)
- 作用: CacheKey 返回用于分布式锁的缓存键
- 源码注释: CacheKey 返回用于分布式锁的缓存键

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `string`

### `func (r *GeminiTokenRefresher) CanRefresh(account *Account) bool`

- 定义位置: [backend/internal/service/gemini_token_refresher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_token_refresher.go:21)
- 作用: 判断是否可以执行 `Refresh`。

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `bool`

### `func (r *GeminiTokenRefresher) NeedsRefresh(account *Account, refreshWindow time.Duration) bool`

- 定义位置: [backend/internal/service/gemini_token_refresher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_token_refresher.go:25)
- 作用: `GeminiTokenRefresher` 的内部方法 `NeedsRefresh`，用于处理该服务职责范围内的子流程。

参数:
- `account` (`*Account`): 账号对象。
- `refreshWindow` (`time.Duration`): 参数 `refreshWindow`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (r *GeminiTokenRefresher) Refresh(ctx context.Context, account *Account) (map[string]any, error)`

- 定义位置: [backend/internal/service/gemini_token_refresher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_token_refresher.go:36)
- 作用: 刷新 `` 的缓存、会话或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `map[string]any`
- `error`

## `Group`

### `func (g *Group) IsActive() bool`

- 定义位置: [backend/internal/service/group.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/group.go:78)
- 作用: 判断 `Active` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (g *Group) IsSubscriptionType() bool`

- 定义位置: [backend/internal/service/group.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/group.go:82)
- 作用: 判断 `SubscriptionType` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (g *Group) HasDailyLimit() bool`

- 定义位置: [backend/internal/service/group.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/group.go:86)
- 作用: 判断是否具备 `DailyLimit`。

参数:
- 无参数。
返回值:
- `bool`

### `func (g *Group) HasWeeklyLimit() bool`

- 定义位置: [backend/internal/service/group.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/group.go:90)
- 作用: 判断是否具备 `WeeklyLimit`。

参数:
- 无参数。
返回值:
- `bool`

### `func (g *Group) HasMonthlyLimit() bool`

- 定义位置: [backend/internal/service/group.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/group.go:94)
- 作用: 判断是否具备 `MonthlyLimit`。

参数:
- 无参数。
返回值:
- `bool`

### `func (g *Group) GetImagePrice(imageSize string) *float64`

- 定义位置: [backend/internal/service/group.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/group.go:100)
- 作用: GetImagePrice 根据 image_size 返回对应的图片生成价格 如果分组未配置价格，返回 nil（调用方应使用默认值）
- 源码注释: GetImagePrice 根据 image_size 返回对应的图片生成价格 如果分组未配置价格，返回 nil（调用方应使用默认值）

参数:
- `imageSize` (`string`): 参数 `imageSize`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*float64`

### `func (g *Group) GetRoutingAccountIDs(requestedModel string) []int64`

- 定义位置: [backend/internal/service/group.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/group.go:133)
- 作用: GetRoutingAccountIDs 根据请求模型获取路由账号 ID 列表 返回匹配的优先账号 ID 列表，如果没有匹配规则则返回 nil
- 源码注释: GetRoutingAccountIDs 根据请求模型获取路由账号 ID 列表 返回匹配的优先账号 ID 列表，如果没有匹配规则则返回 nil

参数:
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `[]int64`

### `func (g *Group) ResolveMessagesDispatchModel(requestedModel string) string`

- 定义位置: [backend/internal/service/openai_messages_dispatch.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_dispatch.go:58)
- 作用: 解析并确定 `MessagesDispatchModel` 的最终值或策略。

参数:
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `string`

## `IdempotencyCoordinator`

### `func (c *IdempotencyCoordinator) Execute(ctx context.Context, opts IdempotencyExecuteOptions, execute func(context.Context) (any, error)) (*IdempotencyExecuteResult, error)`

- 定义位置: [backend/internal/service/idempotency.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency.go:199)
- 作用: `IdempotencyCoordinator` 的内部方法 `Execute`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `opts` (`IdempotencyExecuteOptions`): 参数 `opts`，类型 `IdempotencyExecuteOptions`，具体语义需要结合调用上下文。
- `execute` (`func(context.Context) (any, error)`): 参数 `execute`，类型 `func(context.Context) (any, error)`，具体语义需要结合调用上下文。
返回值:
- `*IdempotencyExecuteResult`
- `error`

### `func (c *IdempotencyCoordinator) conflictWithRetryAfter(base *infraerrors.ApplicationError, lockedUntil *time.Time, now time.Time) error`

- 定义位置: [backend/internal/service/idempotency.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency.go:439)
- 作用: `IdempotencyCoordinator` 的内部方法 `conflictWithRetryAfter`，用于处理该服务职责范围内的子流程。

参数:
- `base` (`*infraerrors.ApplicationError`): 参数 `base`，类型 `*infraerrors.ApplicationError`，具体语义需要结合调用上下文。
- `lockedUntil` (`*time.Time`): 时间参数 `lockedUntil`。
- `now` (`time.Time`): 当前时间。
返回值:
- `error`

### `func (c *IdempotencyCoordinator) marshalStoredResponse(data any) (string, error)`

- 定义位置: [backend/internal/service/idempotency.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency.go:450)
- 作用: `IdempotencyCoordinator` 的内部方法 `marshalStoredResponse`，用于处理该服务职责范围内的子流程。

参数:
- `data` (`any`): 待处理的数据载荷。
返回值:
- `string`
- `error`

### `func (c *IdempotencyCoordinator) decodeStoredResponse(stored *string) (any, error)`

- 定义位置: [backend/internal/service/idempotency.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency.go:462)
- 作用: `IdempotencyCoordinator` 的内部方法 `decodeStoredResponse`，用于处理该服务职责范围内的子流程。

参数:
- `stored` (`*string`): 参数 `stored`，类型 `*string`，具体语义需要结合调用上下文。
返回值:
- `any`
- `error`

## `MixedChannelError`

### `func (e *MixedChannelError) Error() string`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3547)
- 作用: `MixedChannelError` 的内部方法 `Error`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

## `ModelPricingResolver`

### `func (r *ModelPricingResolver) Resolve(ctx context.Context, input PricingInput) *ResolvedPricing`

- 定义位置: [backend/internal/service/model_pricing_resolver.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/model_pricing_resolver.go:63)
- 作用: Resolve 解析模型定价。 1. 获取基础定价（LiteLLM → Fallback） 2. 如果指定了 GroupID，查找渠道定价并覆盖
- 源码注释: Resolve 解析模型定价。 1. 获取基础定价（LiteLLM → Fallback） 2. 如果指定了 GroupID，查找渠道定价并覆盖

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`PricingInput`): 参数 `input`，类型 `PricingInput`，具体语义需要结合调用上下文。
返回值:
- `*ResolvedPricing`

### `func (r *ModelPricingResolver) resolveBasePricing(model string) (*ModelPricing, string)`

- 定义位置: [backend/internal/service/model_pricing_resolver.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/model_pricing_resolver.go:105)
- 作用: resolveBasePricing 从 LiteLLM 或 Fallback 获取基础定价
- 源码注释: resolveBasePricing 从 LiteLLM 或 Fallback 获取基础定价

参数:
- `model` (`string`): 模型名称。
返回值:
- `*ModelPricing`
- `string`

### `func (r *ModelPricingResolver) applyChannelOverrides(ctx context.Context, groupID int64, model string, resolved *ResolvedPricing)`

- 定义位置: [backend/internal/service/model_pricing_resolver.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/model_pricing_resolver.go:116)
- 作用: applyChannelOverrides 应用渠道定价覆盖
- 源码注释: applyChannelOverrides 应用渠道定价覆盖

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
- `model` (`string`): 模型名称。
- `resolved` (`*ResolvedPricing`): 参数 `resolved`，类型 `*ResolvedPricing`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (r *ModelPricingResolver) applyTokenOverrides(chPricing *ChannelModelPricing, resolved *ResolvedPricing)`

- 定义位置: [backend/internal/service/model_pricing_resolver.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/model_pricing_resolver.go:137)
- 作用: applyTokenOverrides 应用 token 模式的渠道覆盖
- 源码注释: applyTokenOverrides 应用 token 模式的渠道覆盖

参数:
- `chPricing` (`*ChannelModelPricing`): 参数 `chPricing`，类型 `*ChannelModelPricing`，具体语义需要结合调用上下文。
- `resolved` (`*ResolvedPricing`): 参数 `resolved`，类型 `*ResolvedPricing`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (r *ModelPricingResolver) applyRequestTierOverrides(chPricing *ChannelModelPricing, resolved *ResolvedPricing)`

- 定义位置: [backend/internal/service/model_pricing_resolver.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/model_pricing_resolver.go:175)
- 作用: applyRequestTierOverrides 应用按次/图片模式的渠道覆盖
- 源码注释: applyRequestTierOverrides 应用按次/图片模式的渠道覆盖

参数:
- `chPricing` (`*ChannelModelPricing`): 参数 `chPricing`，类型 `*ChannelModelPricing`，具体语义需要结合调用上下文。
- `resolved` (`*ResolvedPricing`): 参数 `resolved`，类型 `*ResolvedPricing`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (r *ModelPricingResolver) GetIntervalPricing(resolved *ResolvedPricing, totalContextTokens int) *ModelPricing`

- 定义位置: [backend/internal/service/model_pricing_resolver.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/model_pricing_resolver.go:198)
- 作用: GetIntervalPricing 根据 context token 数获取区间定价。 如果有区间列表，找到匹配区间并构造 ModelPricing；否则直接返回 BasePricing。
- 源码注释: GetIntervalPricing 根据 context token 数获取区间定价。 如果有区间列表，找到匹配区间并构造 ModelPricing；否则直接返回 BasePricing。

参数:
- `resolved` (`*ResolvedPricing`): 参数 `resolved`，类型 `*ResolvedPricing`，具体语义需要结合调用上下文。
- `totalContextTokens` (`int`): 参数 `totalContextTokens`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*ModelPricing`

### `func (r *ModelPricingResolver) GetRequestTierPrice(resolved *ResolvedPricing, tierLabel string) float64`

- 定义位置: [backend/internal/service/model_pricing_resolver.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/model_pricing_resolver.go:237)
- 作用: GetRequestTierPrice 根据层级标签获取按次价格
- 源码注释: GetRequestTierPrice 根据层级标签获取按次价格

参数:
- `resolved` (`*ResolvedPricing`): 参数 `resolved`，类型 `*ResolvedPricing`，具体语义需要结合调用上下文。
- `tierLabel` (`string`): 参数 `tierLabel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `float64`

### `func (r *ModelPricingResolver) GetRequestTierPriceByContext(resolved *ResolvedPricing, totalContextTokens int) float64`

- 定义位置: [backend/internal/service/model_pricing_resolver.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/model_pricing_resolver.go:247)
- 作用: GetRequestTierPriceByContext 根据 context token 数获取按次价格
- 源码注释: GetRequestTierPriceByContext 根据 context token 数获取按次价格

参数:
- `resolved` (`*ResolvedPricing`): 参数 `resolved`，类型 `*ResolvedPricing`，具体语义需要结合调用上下文。
- `totalContextTokens` (`int`): 参数 `totalContextTokens`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `float64`

## `OAuthRefreshAPI`

### `func (api *OAuthRefreshAPI) getLocalLock(cacheKey string) *sync.Mutex`

- 定义位置: [backend/internal/service/oauth_refresh_api.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/oauth_refresh_api.go:56)
- 作用: getLocalLock 返回指定 cacheKey 的进程内互斥锁
- 源码注释: getLocalLock 返回指定 cacheKey 的进程内互斥锁

参数:
- `cacheKey` (`string`): 参数 `cacheKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*sync.Mutex`

### `func (api *OAuthRefreshAPI) RefreshIfNeeded(ctx context.Context, account *Account, executor OAuthRefreshExecutor, refreshWindow time.Duration) (*OAuthRefreshResult, error)`

- 定义位置: [backend/internal/service/oauth_refresh_api.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/oauth_refresh_api.go:75)
- 作用: RefreshIfNeeded 在分布式锁保护下按需刷新 OAuth token 流程: 1. 获取分布式锁 2. 从 DB 重读最新 account（防止使用过时的 refresh_token） 3. 二次检查是否仍需刷新 4. 调用 executor.Refresh() 执行平台特定刷新逻辑 5. 设置 _token_version + 更新 DB 6. 释放锁
- 源码注释: RefreshIfNeeded 在分布式锁保护下按需刷新 OAuth token 流程: 1. 获取分布式锁 2. 从 DB 重读最新 account（防止使用过时的 refresh_token） 3. 二次检查是否仍需刷新 4. 调用 executor.Refresh() 执行平台特定刷新逻辑 5. 设置 _token_version + 更新 DB 6. 释放锁

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `executor` (`OAuthRefreshExecutor`): 参数 `executor`，类型 `OAuthRefreshExecutor`，具体语义需要结合调用上下文。
- `refreshWindow` (`time.Duration`): 参数 `refreshWindow`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `*OAuthRefreshResult`
- `error`

### `func (api *OAuthRefreshAPI) tryRecoverFromRefreshRace(ctx context.Context, usedAccount *Account) (*Account, bool)`

- 定义位置: [backend/internal/service/oauth_refresh_api.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/oauth_refresh_api.go:175)
- 作用: tryRecoverFromRefreshRace 在 invalid_grant 错误后尝试竞争恢复 重新读取 DB，如果 refresh_token 已改变（说明另一个 worker 成功刷新），则返回更新后的 account
- 源码注释: tryRecoverFromRefreshRace 在 invalid_grant 错误后尝试竞争恢复 重新读取 DB，如果 refresh_token 已改变（说明另一个 worker 成功刷新），则返回更新后的 account

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `usedAccount` (`*Account`): 参数 `usedAccount`，类型 `*Account`，具体语义需要结合调用上下文。
返回值:
- `*Account`
- `bool`

## `OpenAICodexClientRestrictionDetector`

### `func (d *OpenAICodexClientRestrictionDetector) Detect(c *gin.Context, account *Account) CodexClientRestrictionDetectionResult`

- 定义位置: [backend/internal/service/openai_client_restriction_detector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_client_restriction_detector.go:43)
- 作用: `OpenAICodexClientRestrictionDetector` 的内部方法 `Detect`，用于处理该服务职责范围内的子流程。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
返回值:
- `CodexClientRestrictionDetectionResult`

## `OpenAICodexUsageSnapshot`

### `func (s *OpenAICodexUsageSnapshot) Normalize() *NormalizedCodexLimits`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:130)
- 作用: Normalize converts primary/secondary fields to canonical 5h/7d fields. Strategy: Compare window_minutes to determine which is 5h vs 7d. Returns nil if snapshot is nil or has no useful data.
- 源码注释: Normalize converts primary/secondary fields to canonical 5h/7d fields. Strategy: Compare window_minutes to determine which is 5h vs 7d. Returns nil if snapshot is nil or has no useful data.

参数:
- 无参数。
返回值:
- `*NormalizedCodexLimits`

## `OpenAIFastBlockedError`

### `func (e *OpenAIFastBlockedError) Error() string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:6001)
- 作用: `OpenAIFastBlockedError` 的内部方法 `Error`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

## `OpenAIImagesRequest`

### `func (r *OpenAIImagesRequest) ModerationBody() []byte`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:93)
- 作用: `OpenAIImagesRequest` 的内部方法 `ModerationBody`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `[]byte`

### `func (r *OpenAIImagesRequest) moderationImages() []map[string]string`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:115)
- 作用: `OpenAIImagesRequest` 的内部方法 `moderationImages`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `[]map[string]string`

### `func (r *OpenAIImagesRequest) IsEdits() bool`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:156)
- 作用: 判断 `Edits` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (r *OpenAIImagesRequest) StickySessionSeed() string`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:160)
- 作用: `OpenAIImagesRequest` 的内部方法 `StickySessionSeed`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

## `OpenAIImagesUpload`

### `func (u OpenAIImagesUpload) ModerationDataURL() string`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:142)
- 作用: `OpenAIImagesUpload` 的内部方法 `ModerationDataURL`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

## `OpenAITokenProvider`

### `func (p *OpenAITokenProvider) SetRefreshAPI(api *OAuthRefreshAPI, executor OAuthRefreshExecutor)`

- 定义位置: [backend/internal/service/openai_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_token_provider.go:104)
- 作用: SetRefreshAPI injects unified OAuth refresh API and executor.
- 源码注释: SetRefreshAPI injects unified OAuth refresh API and executor.

参数:
- `api` (`*OAuthRefreshAPI`): 参数 `api`，类型 `*OAuthRefreshAPI`，具体语义需要结合调用上下文。
- `executor` (`OAuthRefreshExecutor`): 参数 `executor`，类型 `OAuthRefreshExecutor`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (p *OpenAITokenProvider) SetRefreshPolicy(policy ProviderRefreshPolicy)`

- 定义位置: [backend/internal/service/openai_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_token_provider.go:110)
- 作用: SetRefreshPolicy injects caller-side refresh policy.
- 源码注释: SetRefreshPolicy injects caller-side refresh policy.

参数:
- `policy` (`ProviderRefreshPolicy`): 参数 `policy`，类型 `ProviderRefreshPolicy`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (p *OpenAITokenProvider) SnapshotRuntimeMetrics() OpenAITokenRuntimeMetrics`

- 定义位置: [backend/internal/service/openai_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_token_provider.go:114)
- 作用: `OpenAITokenProvider` 的内部方法 `SnapshotRuntimeMetrics`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `OpenAITokenRuntimeMetrics`

### `func (p *OpenAITokenProvider) ensureMetrics()`

- 定义位置: [backend/internal/service/openai_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_token_provider.go:122)
- 作用: `OpenAITokenProvider` 的内部方法 `ensureMetrics`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (p *OpenAITokenProvider) GetAccessToken(ctx context.Context, account *Account) (string, error)`

- 定义位置: [backend/internal/service/openai_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_token_provider.go:129)
- 作用: GetAccessToken returns a valid access_token.
- 源码注释: GetAccessToken returns a valid access_token.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `string`
- `error`

### `func (p *OpenAITokenProvider) waitForTokenAfterLockRace(ctx context.Context, cacheKey string) (string, error)`

- 定义位置: [backend/internal/service/openai_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_token_provider.go:264)
- 作用: `OpenAITokenProvider` 的内部方法 `waitForTokenAfterLockRace`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cacheKey` (`string`): 参数 `cacheKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

## `OpenAITokenRefresher`

### `func (r *OpenAITokenRefresher) CacheKey(account *Account) string`

- 定义位置: [backend/internal/service/token_refresher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresher.go:87)
- 作用: CacheKey 返回用于分布式锁的缓存键
- 源码注释: CacheKey 返回用于分布式锁的缓存键

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `string`

### `func (r *OpenAITokenRefresher) CanRefresh(account *Account) bool`

- 定义位置: [backend/internal/service/token_refresher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresher.go:92)
- 作用: CanRefresh 检查是否能处理此账号
- 源码注释: CanRefresh 检查是否能处理此账号

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `bool`

### `func (r *OpenAITokenRefresher) NeedsRefresh(account *Account, refreshWindow time.Duration) bool`

- 定义位置: [backend/internal/service/token_refresher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresher.go:98)
- 作用: NeedsRefresh 检查token是否需要刷新 expires_at 缺失且处于限流状态时需要刷新，防止限流期间 token 静默过期
- 源码注释: NeedsRefresh 检查token是否需要刷新 expires_at 缺失且处于限流状态时需要刷新，防止限流期间 token 静默过期

参数:
- `account` (`*Account`): 账号对象。
- `refreshWindow` (`time.Duration`): 参数 `refreshWindow`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (r *OpenAITokenRefresher) Refresh(ctx context.Context, account *Account) (map[string]any, error)`

- 定义位置: [backend/internal/service/token_refresher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresher.go:112)
- 作用: Refresh 执行token刷新 保留原有credentials中的所有字段，只更新token相关字段
- 源码注释: Refresh 执行token刷新 保留原有credentials中的所有字段，只更新token相关字段

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `map[string]any`
- `error`

## `OpenAIWSClientCloseError`

### `func (e *OpenAIWSClientCloseError) Error() string`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:189)
- 作用: `OpenAIWSClientCloseError` 的内部方法 `Error`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

### `func (e *OpenAIWSClientCloseError) Unwrap() error`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:199)
- 作用: `OpenAIWSClientCloseError` 的内部方法 `Unwrap`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `error`

### `func (e *OpenAIWSClientCloseError) StatusCode() coderws.StatusCode`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:206)
- 作用: `OpenAIWSClientCloseError` 的内部方法 `StatusCode`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `coderws.StatusCode`

### `func (e *OpenAIWSClientCloseError) Reason() string`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:213)
- 作用: `OpenAIWSClientCloseError` 的内部方法 `Reason`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

## `OpsMetricsCollector`

### `func (c *OpsMetricsCollector) Start()`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:86)
- 作用: 启动该服务的后台循环、调度器或初始化流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (c *OpsMetricsCollector) Stop()`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:98)
- 作用: 停止该服务的后台循环、调度器或运行状态。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (c *OpsMetricsCollector) run()`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:109)
- 作用: `OpsMetricsCollector` 的内部方法 `run`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (c *OpsMetricsCollector) getInterval() time.Duration`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:126)
- 作用: `OpsMetricsCollector` 的内部方法 `getInterval`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Duration`

### `func (c *OpsMetricsCollector) collectOnce()`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:158)
- 作用: `OpsMetricsCollector` 的内部方法 `collectOnce`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (c *OpsMetricsCollector) isMonitoringEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:222)
- 作用: `OpsMetricsCollector` 的内部方法 `isMonitoringEnabled`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (c *OpsMetricsCollector) collectAndPersist(ctx context.Context) error`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:252)
- 作用: `OpsMetricsCollector` 的内部方法 `collectAndPersist`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `error`

### `func (c *OpsMetricsCollector) collectConcurrencyQueueDepth(parentCtx context.Context) *int`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:366)
- 作用: `OpsMetricsCollector` 的内部方法 `collectConcurrencyQueueDepth`，用于处理该服务职责范围内的子流程。

参数:
- `parentCtx` (`context.Context`): 参数 `parentCtx`，类型 `context.Context`，具体语义需要结合调用上下文。
返回值:
- `*int`

### `func (c *OpsMetricsCollector) queryUsageCounts(ctx context.Context, start, end time.Time) (successCount int64, tokenConsumed int64, err error)`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:435)
- 作用: `OpsMetricsCollector` 的内部方法 `queryUsageCounts`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `start` (`time.Time`): 时间范围、切片或处理流程的起点。
- `end` (`time.Time`): 时间范围、切片或处理流程的终点。
返回值:
- `successCount int64`
- `tokenConsumed int64`
- `err error`

### `func (c *OpsMetricsCollector) queryUsageLatency(ctx context.Context, start, end time.Time) (duration opsCollectedPercentiles, ttft opsCollectedPercentiles, err error)`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:453)
- 作用: `OpsMetricsCollector` 的内部方法 `queryUsageLatency`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `start` (`time.Time`): 时间范围、切片或处理流程的起点。
- `end` (`time.Time`): 时间范围、切片或处理流程的终点。
返回值:
- `duration opsCollectedPercentiles`
- `ttft opsCollectedPercentiles`
- `err error`

### `func (c *OpsMetricsCollector) queryErrorCounts(ctx context.Context, start, end time.Time) (errorTotal int64, businessLimited int64, errorSLA int64, upstreamExcl429529 int64, upstream429 int64, upstream529 int64, err error)`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:523)
- 作用: `OpsMetricsCollector` 的内部方法 `queryErrorCounts`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `start` (`time.Time`): 时间范围、切片或处理流程的起点。
- `end` (`time.Time`): 时间范围、切片或处理流程的终点。
返回值:
- `errorTotal int64`
- `businessLimited int64`
- `errorSLA int64`
- `upstreamExcl429529 int64`
- `upstream429 int64`
- `upstream529 int64`
- `err error`

### `func (c *OpsMetricsCollector) queryAccountSwitchCount(ctx context.Context, start, end time.Time) (int64, error)`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:556)
- 作用: `OpsMetricsCollector` 的内部方法 `queryAccountSwitchCount`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `start` (`time.Time`): 时间范围、切片或处理流程的起点。
- `end` (`time.Time`): 时间范围、切片或处理流程的终点。
返回值:
- `int64`
- `error`

### `func (c *OpsMetricsCollector) collectSystemStats(ctx context.Context) (*opsCollectedSystemStats, error)`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:584)
- 作用: `OpsMetricsCollector` 的内部方法 `collectSystemStats`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*opsCollectedSystemStats`
- `error`

### `func (c *OpsMetricsCollector) tryCgroupCPUPercent(now time.Time) *float64`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:643)
- 作用: `OpsMetricsCollector` 的内部方法 `tryCgroupCPUPercent`，用于处理该服务职责范围内的子流程。

参数:
- `now` (`time.Time`): 当前时间。
返回值:
- `*float64`

### `func (c *OpsMetricsCollector) checkDB(ctx context.Context) bool`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:810)
- 作用: `OpsMetricsCollector` 的内部方法 `checkDB`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (c *OpsMetricsCollector) checkRedis(ctx context.Context) bool`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:824)
- 作用: `OpsMetricsCollector` 的内部方法 `checkRedis`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (c *OpsMetricsCollector) redisPoolStats() (total int, idle int, ok bool)`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:834)
- 作用: `OpsMetricsCollector` 的内部方法 `redisPoolStats`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `total int`
- `idle int`
- `ok bool`

### `func (c *OpsMetricsCollector) dbPoolStats() (active int, idle int)`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:845)
- 作用: `OpsMetricsCollector` 的内部方法 `dbPoolStats`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `active int`
- `idle int`

### `func (c *OpsMetricsCollector) tryAcquireLeaderLock(ctx context.Context) (func(), bool)`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:860)
- 作用: `OpsMetricsCollector` 的内部方法 `tryAcquireLeaderLock`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `func()`
- `bool`

### `func (c *OpsMetricsCollector) maybeLogSkip()`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:892)
- 作用: 按条件选择性执行 `maybeLogSkip`。

参数:
- 无参数。
返回值:
- 无返回值。

## `OpsOpenAITokenStatsFilter`

### `func (f *OpsOpenAITokenStatsFilter) IsTopNMode() bool`

- 定义位置: [backend/internal/service/ops_openai_token_stats_models.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_openai_token_stats_models.go:21)
- 作用: 判断 `TopNMode` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

## `OpsQueryMode`

### `func (m OpsQueryMode) IsValid() bool`

- 定义位置: [backend/internal/service/ops_query_mode.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_query_mode.go:33)
- 作用: 判断 `Valid` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

## `OpsRequestDetailFilter`

### `func (f *OpsRequestDetailFilter) Normalize() (page, pageSize int, startTime, endTime time.Time)`

- 定义位置: [backend/internal/service/ops_request_details.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_request_details.go:71)
- 作用: 规范化 `` 的输入或内部表示。

参数:
- 无参数。
返回值:
- `page int`
- `pageSize int`
- `startTime time.Time`
- `endTime time.Time`

## `OpsSystemLogSink`

### `func (s *OpsSystemLogSink) Start()`

- 定义位置: [backend/internal/service/ops_system_log_sink.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_system_log_sink.go:62)
- 作用: 启动该服务的后台循环、调度器或初始化流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpsSystemLogSink) Stop()`

- 定义位置: [backend/internal/service/ops_system_log_sink.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_system_log_sink.go:70)
- 作用: 停止该服务的后台循环、调度器或运行状态。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpsSystemLogSink) WriteLogEvent(event *logger.LogEvent)`

- 定义位置: [backend/internal/service/ops_system_log_sink.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_system_log_sink.go:78)
- 作用: `OpsSystemLogSink` 的内部方法 `WriteLogEvent`，用于处理该服务职责范围内的子流程。

参数:
- `event` (`*logger.LogEvent`): 参数 `event`，类型 `*logger.LogEvent`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *OpsSystemLogSink) shouldIndex(event *logger.LogEvent) bool`

- 定义位置: [backend/internal/service/ops_system_log_sink.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_system_log_sink.go:97)
- 作用: `OpsSystemLogSink` 的内部方法 `shouldIndex`，用于处理该服务职责范围内的子流程。

参数:
- `event` (`*logger.LogEvent`): 参数 `event`，类型 `*logger.LogEvent`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *OpsSystemLogSink) run()`

- 定义位置: [backend/internal/service/ops_system_log_sink.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_system_log_sink.go:120)
- 作用: `OpsSystemLogSink` 的内部方法 `run`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpsSystemLogSink) flushBatch(baseCtx context.Context, batch []*logger.LogEvent) (int, error)`

- 定义位置: [backend/internal/service/ops_system_log_sink.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_system_log_sink.go:184)
- 作用: `OpsSystemLogSink` 的内部方法 `flushBatch`，用于处理该服务职责范围内的子流程。

参数:
- `baseCtx` (`context.Context`): 参数 `baseCtx`，类型 `context.Context`，具体语义需要结合调用上下文。
- `batch` (`[]*logger.LogEvent`): 参数 `batch`，类型 `[]*logger.LogEvent`，具体语义需要结合调用上下文。
返回值:
- `int`
- `error`

### `func (s *OpsSystemLogSink) Health() OpsSystemLogSinkHealth`

- 定义位置: [backend/internal/service/ops_system_log_sink.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_system_log_sink.go:250)
- 作用: `OpsSystemLogSink` 的内部方法 `Health`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `OpsSystemLogSinkHealth`

## `PromoCode`

### `func (p *PromoCode) CanUse() bool`

- 定义位置: [backend/internal/service/promo_code.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/promo_code.go:38)
- 作用: CanUse 检查优惠码是否可用
- 源码注释: CanUse 检查优惠码是否可用

参数:
- 无参数。
返回值:
- `bool`

### `func (p *PromoCode) IsExpired() bool`

- 定义位置: [backend/internal/service/promo_code.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/promo_code.go:52)
- 作用: IsExpired 检查是否已过期
- 源码注释: IsExpired 检查是否已过期

参数:
- 无参数。
返回值:
- `bool`

## `PromptTooLongError`

### `func (e *PromptTooLongError) Error() string`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:122)
- 作用: `PromptTooLongError` 的内部方法 `Error`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

## `Proxy`

### `func (p *Proxy) IsActive() bool`

- 定义位置: [backend/internal/service/proxy.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/proxy.go:23)
- 作用: 判断 `Active` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (p *Proxy) URL() string`

- 定义位置: [backend/internal/service/proxy.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/proxy.go:27)
- 作用: `Proxy` 的内部方法 `URL`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

## `RedeemCode`

### `func (r *RedeemCode) IsUsed() bool`

- 定义位置: [backend/internal/service/redeem_code.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/redeem_code.go:27)
- 作用: 判断 `Used` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (r *RedeemCode) CanUse() bool`

- 定义位置: [backend/internal/service/redeem_code.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/redeem_code.go:31)
- 作用: 判断是否可以执行 `Use`。

参数:
- 无参数。
返回值:
- `bool`

## `RequestType`

### `func (t RequestType) IsValid() bool`

- 定义位置: [backend/internal/service/usage_log.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_log.go:23)
- 作用: 判断 `Valid` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (t RequestType) Normalize() RequestType`

- 定义位置: [backend/internal/service/usage_log.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_log.go:32)
- 作用: 规范化 `` 的输入或内部表示。

参数:
- 无参数。
返回值:
- `RequestType`

### `func (t RequestType) String() string`

- 定义位置: [backend/internal/service/usage_log.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_log.go:39)
- 作用: `RequestType` 的内部方法 `String`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

## `SchedulerBucket`

### `func (b SchedulerBucket) String() string`

- 定义位置: [backend/internal/service/scheduler_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_cache.go:23)
- 作用: `SchedulerBucket` 的内部方法 `String`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

## `SubscriptionMaintenanceQueue`

### `func (q *SubscriptionMaintenanceQueue) TryEnqueue(task func()) error`

- 定义位置: [backend/internal/service/subscription_maintenance_queue.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_maintenance_queue.go:54)
- 作用: TryEnqueue 尝试将任务入队。 当队列已满时返回 error（调用方应该选择跳过并记录告警/限频日志）。 当队列已关闭时返回 error，不会 panic。
- 源码注释: TryEnqueue 尝试将任务入队。 当队列已满时返回 error（调用方应该选择跳过并记录告警/限频日志）。 当队列已关闭时返回 error，不会 panic。

参数:
- `task` (`func()`): 参数 `task`，类型 `func()`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (q *SubscriptionMaintenanceQueue) Stop()`

- 定义位置: [backend/internal/service/subscription_maintenance_queue.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_maintenance_queue.go:77)
- 作用: 停止该服务的后台循环、调度器或运行状态。

参数:
- 无参数。
返回值:
- 无返回值。

## `SystemOperationLock`

### `func (l *SystemOperationLock) OperationID() string`

- 定义位置: [backend/internal/service/system_operation_lock_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/system_operation_lock_service.go:31)
- 作用: `SystemOperationLock` 的内部方法 `OperationID`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

## `UpstreamFailoverError`

### `func (e *UpstreamFailoverError) Error() string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:517)
- 作用: `UpstreamFailoverError` 的内部方法 `Error`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

## `UsageBillingCommand`

### `func (c *UsageBillingCommand) Normalize()`

- 定义位置: [backend/internal/service/usage_billing.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_billing.go:44)
- 作用: 规范化 `` 的输入或内部表示。

参数:
- 无参数。
返回值:
- 无返回值。

## `UsageLog`

### `func (u *UsageLog) TotalTokens() int`

- 定义位置: [backend/internal/service/usage_log.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_log.go:178)
- 作用: `UsageLog` 的内部方法 `TotalTokens`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `int`

### `func (u *UsageLog) EffectiveRequestType() RequestType`

- 定义位置: [backend/internal/service/usage_log.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_log.go:182)
- 作用: `UsageLog` 的内部方法 `EffectiveRequestType`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `RequestType`

### `func (u *UsageLog) SyncRequestTypeAndLegacyFields()`

- 定义位置: [backend/internal/service/usage_log.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_log.go:192)
- 作用: `UsageLog` 的内部方法 `SyncRequestTypeAndLegacyFields`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

## `UsageLogCreateError`

### `func (e *UsageLogCreateError) Error() string`

- 定义位置: [backend/internal/service/usage_log_create_result.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_log_create_result.go:18)
- 作用: `UsageLogCreateError` 的内部方法 `Error`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

### `func (e *UsageLogCreateError) Unwrap() error`

- 定义位置: [backend/internal/service/usage_log_create_result.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_log_create_result.go:25)
- 作用: `UsageLogCreateError` 的内部方法 `Unwrap`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `error`

## `UsageRecordSubmitMode`

### `func (m UsageRecordSubmitMode) String() string`

- 定义位置: [backend/internal/service/usage_record_worker_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_record_worker_pool.go:490)
- 作用: `UsageRecordSubmitMode` 的内部方法 `String`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

## `UsageRecordWorkerPool`

### `func (p *UsageRecordWorkerPool) Submit(task UsageRecordTask) UsageRecordSubmitMode`

- 定义位置: [backend/internal/service/usage_record_worker_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_record_worker_pool.go:145)
- 作用: Submit 提交一个使用量记录任务。 提交失败（队列满）时按 overflowPolicy 执行降级策略：drop/sample/sync。
- 源码注释: Submit 提交一个使用量记录任务。 提交失败（队列满）时按 overflowPolicy 执行降级策略：drop/sample/sync。

参数:
- `task` (`UsageRecordTask`): 参数 `task`，类型 `UsageRecordTask`，具体语义需要结合调用上下文。
返回值:
- `UsageRecordSubmitMode`

### `func (p *UsageRecordWorkerPool) Stats() UsageRecordWorkerPoolStats`

- 定义位置: [backend/internal/service/usage_record_worker_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_record_worker_pool.go:187)
- 作用: Stats 返回当前池状态与计数器。
- 源码注释: Stats 返回当前池状态与计数器。

参数:
- 无参数。
返回值:
- `UsageRecordWorkerPoolStats`

### `func (p *UsageRecordWorkerPool) Stop()`

- 定义位置: [backend/internal/service/usage_record_worker_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_record_worker_pool.go:207)
- 作用: Stop 停止池并等待队列任务完成。
- 源码注释: Stop 停止池并等待队列任务完成。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (p *UsageRecordWorkerPool) startAutoScaler()`

- 定义位置: [backend/internal/service/usage_record_worker_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_record_worker_pool.go:220)
- 作用: `UsageRecordWorkerPool` 的内部方法 `startAutoScaler`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (p *UsageRecordWorkerPool) autoScaleTick()`

- 定义位置: [backend/internal/service/usage_record_worker_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_record_worker_pool.go:242)
- 作用: `UsageRecordWorkerPool` 的内部方法 `autoScaleTick`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (p *UsageRecordWorkerPool) resizePool(current, target, queuePercent, waiting, runningPercent, queueSize int, action string)`

- 定义位置: [backend/internal/service/usage_record_worker_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_record_worker_pool.go:290)
- 作用: `UsageRecordWorkerPool` 的内部方法 `resizePool`，用于处理该服务职责范围内的子流程。

参数:
- `current` (`int`): 参数 `current`，类型 `int`，具体语义需要结合调用上下文。
- `target` (`int`): 参数 `target`，类型 `int`，具体语义需要结合调用上下文。
- `queuePercent` (`int`): 参数 `queuePercent`，类型 `int`，具体语义需要结合调用上下文。
- `waiting` (`int`): 参数 `waiting`，类型 `int`，具体语义需要结合调用上下文。
- `runningPercent` (`int`): 参数 `runningPercent`，类型 `int`，具体语义需要结合调用上下文。
- `queueSize` (`int`): 参数 `queueSize`，类型 `int`，具体语义需要结合调用上下文。
- `action` (`string`): 参数 `action`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (p *UsageRecordWorkerPool) shouldSyncFallback() bool`

- 定义位置: [backend/internal/service/usage_record_worker_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_record_worker_pool.go:309)
- 作用: `UsageRecordWorkerPool` 的内部方法 `shouldSyncFallback`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (p *UsageRecordWorkerPool) execute(task UsageRecordTask)`

- 定义位置: [backend/internal/service/usage_record_worker_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_record_worker_pool.go:317)
- 作用: `UsageRecordWorkerPool` 的内部方法 `execute`，用于处理该服务职责范围内的子流程。

参数:
- `task` (`UsageRecordTask`): 参数 `task`，类型 `UsageRecordTask`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (p *UsageRecordWorkerPool) logDrop(reason string)`

- 定义位置: [backend/internal/service/usage_record_worker_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_record_worker_pool.go:333)
- 作用: `UsageRecordWorkerPool` 的内部方法 `logDrop`，用于处理该服务职责范围内的子流程。

参数:
- `reason` (`string`): 参数 `reason`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

## `UsageRecordWorkerPoolStats`

### `func (s UsageRecordWorkerPoolStats) String() string`

- 定义位置: [backend/internal/service/usage_record_worker_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_record_worker_pool.go:494)
- 作用: `UsageRecordWorkerPoolStats` 的内部方法 `String`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

## `User`

### `func (u *User) IsAdmin() bool`

- 定义位置: [backend/internal/service/user.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user.go:65)
- 作用: 判断 `Admin` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (u *User) IsActive() bool`

- 定义位置: [backend/internal/service/user.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user.go:69)
- 作用: 判断 `Active` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (u *User) CanBindGroup(groupID int64, isExclusive bool) bool`

- 定义位置: [backend/internal/service/user.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user.go:77)
- 作用: CanBindGroup checks whether a user can bind to a given group. For standard groups: - Public groups (non-exclusive): all users can bind - Exclusive groups: only users with the group in AllowedGroups can bind
- 源码注释: CanBindGroup checks whether a user can bind to a given group. For standard groups: - Public groups (non-exclusive): all users can bind - Exclusive groups: only users with the group in AllowedGroups can bind

参数:
- `groupID` (`int64`): 目标分组 ID。
- `isExclusive` (`bool`): 布尔控制参数 `isExclusive`，用于开关或条件判断。
返回值:
- `bool`

### `func (u *User) SetPassword(password string) error`

- 定义位置: [backend/internal/service/user.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user.go:91)
- 作用: `User` 的内部方法 `SetPassword`，用于处理该服务职责范围内的子流程。

参数:
- `password` (`string`): 参数 `password`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (u *User) CheckPassword(password string) bool`

- 定义位置: [backend/internal/service/user.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user.go:100)
- 作用: 检查 `Password` 的状态、限制或前置条件。

参数:
- `password` (`string`): 参数 `password`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

## `UserSubscription`

### `func (s *UserSubscription) IsActive() bool`

- 定义位置: [backend/internal/service/user_subscription.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_subscription.go:34)
- 作用: 判断 `Active` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (s *UserSubscription) IsExpired() bool`

- 定义位置: [backend/internal/service/user_subscription.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_subscription.go:38)
- 作用: 判断 `Expired` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (s *UserSubscription) DaysRemaining() int`

- 定义位置: [backend/internal/service/user_subscription.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_subscription.go:42)
- 作用: `UserSubscription` 的内部方法 `DaysRemaining`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `int`

### `func (s *UserSubscription) IsWindowActivated() bool`

- 定义位置: [backend/internal/service/user_subscription.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_subscription.go:49)
- 作用: 判断 `WindowActivated` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (s *UserSubscription) NeedsDailyReset() bool`

- 定义位置: [backend/internal/service/user_subscription.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_subscription.go:53)
- 作用: `UserSubscription` 的内部方法 `NeedsDailyReset`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (s *UserSubscription) NeedsWeeklyReset() bool`

- 定义位置: [backend/internal/service/user_subscription.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_subscription.go:60)
- 作用: `UserSubscription` 的内部方法 `NeedsWeeklyReset`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (s *UserSubscription) NeedsMonthlyReset() bool`

- 定义位置: [backend/internal/service/user_subscription.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_subscription.go:67)
- 作用: `UserSubscription` 的内部方法 `NeedsMonthlyReset`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (s *UserSubscription) DailyResetTime() *time.Time`

- 定义位置: [backend/internal/service/user_subscription.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_subscription.go:74)
- 作用: `UserSubscription` 的内部方法 `DailyResetTime`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `*time.Time`

### `func (s *UserSubscription) WeeklyResetTime() *time.Time`

- 定义位置: [backend/internal/service/user_subscription.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_subscription.go:82)
- 作用: `UserSubscription` 的内部方法 `WeeklyResetTime`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `*time.Time`

### `func (s *UserSubscription) MonthlyResetTime() *time.Time`

- 定义位置: [backend/internal/service/user_subscription.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_subscription.go:90)
- 作用: `UserSubscription` 的内部方法 `MonthlyResetTime`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `*time.Time`

### `func (s *UserSubscription) CheckDailyLimit(group *Group, additionalCost float64) bool`

- 定义位置: [backend/internal/service/user_subscription.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_subscription.go:98)
- 作用: 检查 `DailyLimit` 的状态、限制或前置条件。

参数:
- `group` (`*Group`): 分组对象。
- `additionalCost` (`float64`): 参数 `additionalCost`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *UserSubscription) CheckWeeklyLimit(group *Group, additionalCost float64) bool`

- 定义位置: [backend/internal/service/user_subscription.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_subscription.go:105)
- 作用: 检查 `WeeklyLimit` 的状态、限制或前置条件。

参数:
- `group` (`*Group`): 分组对象。
- `additionalCost` (`float64`): 参数 `additionalCost`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *UserSubscription) CheckMonthlyLimit(group *Group, additionalCost float64) bool`

- 定义位置: [backend/internal/service/user_subscription.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_subscription.go:112)
- 作用: 检查 `MonthlyLimit` 的状态、限制或前置条件。

参数:
- `group` (`*Group`): 分组对象。
- `additionalCost` (`float64`): 参数 `additionalCost`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *UserSubscription) CheckAllLimits(group *Group, additionalCost float64) (daily, weekly, monthly bool)`

- 定义位置: [backend/internal/service/user_subscription.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_subscription.go:119)
- 作用: 检查 `AllLimits` 的状态、限制或前置条件。

参数:
- `group` (`*Group`): 分组对象。
- `additionalCost` (`float64`): 参数 `additionalCost`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `daily bool`
- `weekly bool`
- `monthly bool`

## `WeChatConnectOAuthConfig`

### `func (cfg WeChatConnectOAuthConfig) SupportsMode(mode string) bool`

- 定义位置: [backend/internal/service/settings_view.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/settings_view.go:294)
- 作用: `WeChatConnectOAuthConfig` 的内部方法 `SupportsMode`，用于处理该服务职责范围内的子流程。

参数:
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (cfg WeChatConnectOAuthConfig) ScopeForMode(mode string) string`

- 定义位置: [backend/internal/service/settings_view.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/settings_view.go:305)
- 作用: `WeChatConnectOAuthConfig` 的内部方法 `ScopeForMode`，用于处理该服务职责范围内的子流程。

参数:
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (cfg WeChatConnectOAuthConfig) AppIDForMode(mode string) string`

- 定义位置: [backend/internal/service/settings_view.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/settings_view.go:315)
- 作用: `WeChatConnectOAuthConfig` 的内部方法 `AppIDForMode`，用于处理该服务职责范围内的子流程。

参数:
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (cfg WeChatConnectOAuthConfig) AppSecretForMode(mode string) string`

- 定义位置: [backend/internal/service/settings_view.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/settings_view.go:325)
- 作用: `WeChatConnectOAuthConfig` 的内部方法 `AppSecretForMode`，用于处理该服务职责范围内的子流程。

参数:
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

## `accountWriteThrottle`

### `func (t *accountWriteThrottle) Allow(id int64, now time.Time) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:283)
- 作用: `accountWriteThrottle` 的内部方法 `Allow`，用于处理该服务职责范围内的子流程。

参数:
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `now` (`time.Time`): 当前时间。
返回值:
- `bool`

## `adminServiceImpl`

### `func (s *adminServiceImpl) ListUsers(ctx context.Context, page, pageSize int, filters UserListFilters, sortBy, sortOrder string) ([]User, int64, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:581)
- 作用: User management implementations
- 源码注释: User management implementations

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `page` (`int`): 参数 `page`，类型 `int`，具体语义需要结合调用上下文。
- `pageSize` (`int`): 参数 `pageSize`，类型 `int`，具体语义需要结合调用上下文。
- `filters` (`UserListFilters`): 筛选条件。
- `sortBy` (`string`): 参数 `sortBy`，类型 `string`，具体语义需要结合调用上下文。
- `sortOrder` (`string`): 参数 `sortOrder`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]User`
- `int64`
- `error`

### `func (s *adminServiceImpl) loadUserGroupRatesOneByOne(ctx context.Context, users []User)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:626)
- 作用: `adminServiceImpl` 的内部方法 `loadUserGroupRatesOneByOne`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `users` (`[]User`): 用户对象集合。
返回值:
- 无返回值。

### `func (s *adminServiceImpl) GetUser(ctx context.Context, id int64) (*User, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:640)
- 作用: 获取 `User` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*User`
- `error`

### `func (s *adminServiceImpl) CreateUser(ctx context.Context, input *CreateUserInput) (*User, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:663)
- 作用: 创建 `User` 相关数据或流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*CreateUserInput`): 参数 `input`，类型 `*CreateUserInput`，具体语义需要结合调用上下文。
返回值:
- `*User`
- `error`

### `func (s *adminServiceImpl) assignDefaultSubscriptions(ctx context.Context, userID int64)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:685)
- 作用: `adminServiceImpl` 的内部方法 `assignDefaultSubscriptions`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- 无返回值。

### `func (s *adminServiceImpl) UpdateUser(ctx context.Context, id int64, input *UpdateUserInput) (*User, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:702)
- 作用: 更新 `User` 相关状态或数据。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `input` (`*UpdateUserInput`): 参数 `input`，类型 `*UpdateUserInput`，具体语义需要结合调用上下文。
返回值:
- `*User`
- `error`

### `func (s *adminServiceImpl) DeleteUser(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:802)
- 作用: 删除 `User` 相关数据或缓存。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *adminServiceImpl) BatchUpdateConcurrency(ctx context.Context, userIDs []int64, value int, mode string) (int, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:821)
- 作用: `adminServiceImpl` 的内部方法 `BatchUpdateConcurrency`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userIDs` (`[]int64`): `userIDs` 对应的一组业务 ID。
- `value` (`int`): 待写入、待解析或待比较的值。
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `int`
- `error`

### `func (s *adminServiceImpl) UpdateUserBalance(ctx context.Context, userID int64, balance float64, operation string, notes string) (*User, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:854)
- 作用: 更新 `UserBalance` 相关状态或数据。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `balance` (`float64`): 参数 `balance`，类型 `float64`，具体语义需要结合调用上下文。
- `operation` (`string`): 参数 `operation`，类型 `string`，具体语义需要结合调用上下文。
- `notes` (`string`): 参数 `notes`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*User`
- `error`

### `func (s *adminServiceImpl) GetUserAPIKeys(ctx context.Context, userID int64, page, pageSize int, sortBy, sortOrder string) ([]APIKey, int64, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:919)
- 作用: 获取 `UserAPIKeys` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `page` (`int`): 参数 `page`，类型 `int`，具体语义需要结合调用上下文。
- `pageSize` (`int`): 参数 `pageSize`，类型 `int`，具体语义需要结合调用上下文。
- `sortBy` (`string`): 参数 `sortBy`，类型 `string`，具体语义需要结合调用上下文。
- `sortOrder` (`string`): 参数 `sortOrder`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]APIKey`
- `int64`
- `error`

### `func (s *adminServiceImpl) GetUserRPMStatus(ctx context.Context, userID int64) (*UserRPMStatus, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:928)
- 作用: 获取 `UserRPMStatus` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `*UserRPMStatus`
- `error`

### `func (s *adminServiceImpl) GetUserUsageStats(ctx context.Context, userID int64, period string) (any, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1003)
- 作用: 获取 `UserUsageStats` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `period` (`string`): 参数 `period`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `any`
- `error`

### `func (s *adminServiceImpl) GetUserBalanceHistory(ctx context.Context, userID int64, page, pageSize int, codeType string) ([]RedeemCode, int64, float64, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1015)
- 作用: GetUserBalanceHistory returns paginated balance/concurrency change records for a user.
- 源码注释: GetUserBalanceHistory returns paginated balance/concurrency change records for a user.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `page` (`int`): 参数 `page`，类型 `int`，具体语义需要结合调用上下文。
- `pageSize` (`int`): 参数 `pageSize`，类型 `int`，具体语义需要结合调用上下文。
- `codeType` (`string`): 参数 `codeType`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]RedeemCode`
- `int64`
- `float64`
- `error`

### `func (s *adminServiceImpl) getAllUserBalanceHistory(ctx context.Context, userID int64, params pagination.PaginationParams) ([]RedeemCode, int64, float64, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1046)
- 作用: `adminServiceImpl` 的内部方法 `getAllUserBalanceHistory`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `params` (`pagination.PaginationParams`): 分页、列表或查询参数对象。
返回值:
- `[]RedeemCode`
- `int64`
- `float64`
- `error`

### `func (s *adminServiceImpl) listRedeemBalanceHistoryForMerge(ctx context.Context, userID int64, needed int) ([]RedeemCode, int64, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1069)
- 作用: `adminServiceImpl` 的内部方法 `listRedeemBalanceHistoryForMerge`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `needed` (`int`): 参数 `needed`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `[]RedeemCode`
- `int64`
- `error`

### `func (s *adminServiceImpl) listAffiliateBalanceHistoryForMerge(ctx context.Context, userID int64, needed int) ([]RedeemCode, int64, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1098)
- 作用: `adminServiceImpl` 的内部方法 `listAffiliateBalanceHistoryForMerge`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `needed` (`int`): 参数 `needed`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `[]RedeemCode`
- `int64`
- `error`

### `func (s *adminServiceImpl) listAffiliateBalanceHistory(ctx context.Context, userID int64, params pagination.PaginationParams) ([]RedeemCode, int64, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1125)
- 作用: `adminServiceImpl` 的内部方法 `listAffiliateBalanceHistory`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `params` (`pagination.PaginationParams`): 分页、列表或查询参数对象。
返回值:
- `[]RedeemCode`
- `int64`
- `error`

### `func (s *adminServiceImpl) BindUserAuthIdentity(ctx context.Context, userID int64, input AdminBindAuthIdentityInput) (*AdminBoundAuthIdentity, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1226)
- 作用: `adminServiceImpl` 的内部方法 `BindUserAuthIdentity`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `input` (`AdminBindAuthIdentityInput`): 参数 `input`，类型 `AdminBindAuthIdentityInput`，具体语义需要结合调用上下文。
返回值:
- `*AdminBoundAuthIdentity`
- `error`

### `func (s *adminServiceImpl) ListGroups(ctx context.Context, page, pageSize int, platform, status, search string, isExclusive *bool, sortBy, sortOrder string) ([]Group, int64, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1555)
- 作用: Group management implementations
- 源码注释: Group management implementations

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `page` (`int`): 参数 `page`，类型 `int`，具体语义需要结合调用上下文。
- `pageSize` (`int`): 参数 `pageSize`，类型 `int`，具体语义需要结合调用上下文。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `status` (`string`): 状态值，通常用于筛选、判断或更新。
- `search` (`string`): 参数 `search`，类型 `string`，具体语义需要结合调用上下文。
- `isExclusive` (`*bool`): 布尔控制参数 `isExclusive`，用于开关或条件判断。
- `sortBy` (`string`): 参数 `sortBy`，类型 `string`，具体语义需要结合调用上下文。
- `sortOrder` (`string`): 参数 `sortOrder`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]Group`
- `int64`
- `error`

### `func (s *adminServiceImpl) GetAllGroups(ctx context.Context) ([]Group, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1564)
- 作用: 获取 `AllGroups` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]Group`
- `error`

### `func (s *adminServiceImpl) GetAllGroupsByPlatform(ctx context.Context, platform string) ([]Group, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1568)
- 作用: 获取 `AllGroupsByPlatform` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]Group`
- `error`

### `func (s *adminServiceImpl) GetGroup(ctx context.Context, id int64) (*Group, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1572)
- 作用: 获取 `Group` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*Group`
- `error`

### `func (s *adminServiceImpl) CreateGroup(ctx context.Context, input *CreateGroupInput) (*Group, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1576)
- 作用: 创建 `Group` 相关数据或流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*CreateGroupInput`): 参数 `input`，类型 `*CreateGroupInput`，具体语义需要结合调用上下文。
返回值:
- `*Group`
- `error`

### `func (s *adminServiceImpl) validateFallbackGroup(ctx context.Context, currentGroupID, fallbackGroupID int64) error`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1749)
- 作用: validateFallbackGroup 校验降级分组的有效性 currentGroupID: 当前分组 ID（新建时为 0） fallbackGroupID: 降级分组 ID
- 源码注释: validateFallbackGroup 校验降级分组的有效性 currentGroupID: 当前分组 ID（新建时为 0） fallbackGroupID: 降级分组 ID

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `currentGroupID` (`int64`): `currentGroupID` 对应的业务 ID。
- `fallbackGroupID` (`int64`): `fallbackGroupID` 对应的业务 ID。
返回值:
- `error`

### `func (s *adminServiceImpl) validateFallbackGroupOnInvalidRequest(ctx context.Context, currentGroupID int64, platform, subscriptionType string, fallbackGroupID int64) error`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1788)
- 作用: validateFallbackGroupOnInvalidRequest 校验无效请求兜底分组的有效性 currentGroupID: 当前分组 ID（新建时为 0） platform/subscriptionType: 当前分组的有效平台/订阅类型 fallbackGroupID: 兜底分组 ID
- 源码注释: validateFallbackGroupOnInvalidRequest 校验无效请求兜底分组的有效性 currentGroupID: 当前分组 ID（新建时为 0） platform/subscriptionType: 当前分组的有效平台/订阅类型 fallbackGroupID: 兜底分组 ID

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `currentGroupID` (`int64`): `currentGroupID` 对应的业务 ID。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `subscriptionType` (`string`): 参数 `subscriptionType`，类型 `string`，具体语义需要结合调用上下文。
- `fallbackGroupID` (`int64`): `fallbackGroupID` 对应的业务 ID。
返回值:
- `error`

### `func (s *adminServiceImpl) UpdateGroup(ctx context.Context, id int64, input *UpdateGroupInput) (*Group, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1815)
- 作用: 更新 `Group` 相关状态或数据。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `input` (`*UpdateGroupInput`): 参数 `input`，类型 `*UpdateGroupInput`，具体语义需要结合调用上下文。
返回值:
- `*Group`
- `error`

### `func (s *adminServiceImpl) DeleteGroup(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2022)
- 作用: 删除 `Group` 相关数据或缓存。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *adminServiceImpl) GetGroupAPIKeys(ctx context.Context, groupID int64, page, pageSize int) ([]APIKey, int64, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2059)
- 作用: 获取 `GroupAPIKeys` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
- `page` (`int`): 参数 `page`，类型 `int`，具体语义需要结合调用上下文。
- `pageSize` (`int`): 参数 `pageSize`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `[]APIKey`
- `int64`
- `error`

### `func (s *adminServiceImpl) GetGroupRateMultipliers(ctx context.Context, groupID int64) ([]UserGroupRateEntry, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2068)
- 作用: 获取 `GroupRateMultipliers` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
返回值:
- `[]UserGroupRateEntry`
- `error`

### `func (s *adminServiceImpl) ClearGroupRateMultipliers(ctx context.Context, groupID int64) error`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2075)
- 作用: `adminServiceImpl` 的内部方法 `ClearGroupRateMultipliers`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
返回值:
- `error`

### `func (s *adminServiceImpl) BatchSetGroupRateMultipliers(ctx context.Context, groupID int64, entries []GroupRateMultiplierInput) error`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2082)
- 作用: `adminServiceImpl` 的内部方法 `BatchSetGroupRateMultipliers`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
- `entries` (`[]GroupRateMultiplierInput`): 参数 `entries`，类型 `[]GroupRateMultiplierInput`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *adminServiceImpl) ClearGroupRPMOverrides(ctx context.Context, groupID int64) error`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2094)
- 作用: `adminServiceImpl` 的内部方法 `ClearGroupRPMOverrides`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
返回值:
- `error`

### `func (s *adminServiceImpl) BatchSetGroupRPMOverrides(ctx context.Context, groupID int64, entries []GroupRPMOverrideInput) error`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2108)
- 作用: `adminServiceImpl` 的内部方法 `BatchSetGroupRPMOverrides`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
- `entries` (`[]GroupRPMOverrideInput`): 参数 `entries`，类型 `[]GroupRPMOverrideInput`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *adminServiceImpl) UpdateGroupSortOrders(ctx context.Context, updates []GroupSortOrderUpdate) error`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2127)
- 作用: 更新 `GroupSortOrders` 相关状态或数据。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `updates` (`[]GroupSortOrderUpdate`): 参数 `updates`，类型 `[]GroupSortOrderUpdate`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *adminServiceImpl) AdminUpdateAPIKeyGroupID(ctx context.Context, keyID int64, groupID *int64) (*AdminUpdateAPIKeyGroupIDResult, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2133)
- 作用: AdminUpdateAPIKeyGroupID 管理员修改 API Key 分组绑定 groupID: nil=不修改, 指向0=解绑, 指向正整数=绑定到目标分组
- 源码注释: AdminUpdateAPIKeyGroupID 管理员修改 API Key 分组绑定 groupID: nil=不修改, 指向0=解绑, 指向正整数=绑定到目标分组

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `keyID` (`int64`): `keyID` 对应的业务 ID。
- `groupID` (`*int64`): 目标分组 ID。
返回值:
- `*AdminUpdateAPIKeyGroupIDResult`
- `error`

### `func (s *adminServiceImpl) AdminResetAPIKeyRateLimitUsage(ctx context.Context, keyID int64) (*APIKey, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2237)
- 作用: AdminResetAPIKeyRateLimitUsage resets all API key rate-limit usage windows.
- 源码注释: AdminResetAPIKeyRateLimitUsage resets all API key rate-limit usage windows.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `keyID` (`int64`): `keyID` 对应的业务 ID。
返回值:
- `*APIKey`
- `error`

### `func (s *adminServiceImpl) ReplaceUserGroup(ctx context.Context, userID, oldGroupID, newGroupID int64) (*ReplaceUserGroupResult, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2261)
- 作用: ReplaceUserGroup 替换用户的专属分组
- 源码注释: ReplaceUserGroup 替换用户的专属分组

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `oldGroupID` (`int64`): `oldGroupID` 对应的业务 ID。
- `newGroupID` (`int64`): `newGroupID` 对应的业务 ID。
返回值:
- `*ReplaceUserGroupResult`
- `error`

### `func (s *adminServiceImpl) ListAccounts(ctx context.Context, page, pageSize int, platform, accountType, status, search string, groupID int64, privacyMode string, sortBy, sortOrder string) ([]Account, int64, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2326)
- 作用: Account management implementations
- 源码注释: Account management implementations

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `page` (`int`): 参数 `page`，类型 `int`，具体语义需要结合调用上下文。
- `pageSize` (`int`): 参数 `pageSize`，类型 `int`，具体语义需要结合调用上下文。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `accountType` (`string`): 参数 `accountType`，类型 `string`，具体语义需要结合调用上下文。
- `status` (`string`): 状态值，通常用于筛选、判断或更新。
- `search` (`string`): 参数 `search`，类型 `string`，具体语义需要结合调用上下文。
- `groupID` (`int64`): 目标分组 ID。
- `privacyMode` (`string`): 参数 `privacyMode`，类型 `string`，具体语义需要结合调用上下文。
- `sortBy` (`string`): 参数 `sortBy`，类型 `string`，具体语义需要结合调用上下文。
- `sortOrder` (`string`): 参数 `sortOrder`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]Account`
- `int64`
- `error`

### `func (s *adminServiceImpl) GetAccount(ctx context.Context, id int64) (*Account, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2335)
- 作用: 获取 `Account` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*Account`
- `error`

### `func (s *adminServiceImpl) GetAccountsByIDs(ctx context.Context, ids []int64) ([]*Account, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2339)
- 作用: 获取 `AccountsByIDs` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `ids` (`[]int64`): 一组业务 ID，类型为 `[]int64`。
返回值:
- `[]*Account`
- `error`

### `func (s *adminServiceImpl) CreateAccount(ctx context.Context, input *CreateAccountInput) (*Account, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2352)
- 作用: 创建 `Account` 相关数据或流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*CreateAccountInput`): 参数 `input`，类型 `*CreateAccountInput`，具体语义需要结合调用上下文。
返回值:
- `*Account`
- `error`

### `func (s *adminServiceImpl) UpdateAccount(ctx context.Context, id int64, input *UpdateAccountInput) (*Account, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2456)
- 作用: 更新 `Account` 相关状态或数据。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `input` (`*UpdateAccountInput`): 参数 `input`，类型 `*UpdateAccountInput`，具体语义需要结合调用上下文。
返回值:
- `*Account`
- `error`

### `func (s *adminServiceImpl) BulkUpdateAccounts(ctx context.Context, input *BulkUpdateAccountsInput) (*BulkUpdateAccountsResult, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2584)
- 作用: BulkUpdateAccounts updates multiple accounts in one request. It merges credentials/extra keys instead of overwriting the whole object.
- 源码注释: BulkUpdateAccounts updates multiple accounts in one request. It merges credentials/extra keys instead of overwriting the whole object.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*BulkUpdateAccountsInput`): 参数 `input`，类型 `*BulkUpdateAccountsInput`，具体语义需要结合调用上下文。
返回值:
- `*BulkUpdateAccountsResult`
- `error`

### `func (s *adminServiceImpl) resolveBulkUpdateTargetIDs(ctx context.Context, filters *BulkUpdateAccountFilters) ([]int64, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2708)
- 作用: `adminServiceImpl` 的内部方法 `resolveBulkUpdateTargetIDs`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `filters` (`*BulkUpdateAccountFilters`): 筛选条件。
返回值:
- `[]int64`
- `error`

### `func (s *adminServiceImpl) DeleteAccount(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2757)
- 作用: 删除 `Account` 相关数据或缓存。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *adminServiceImpl) RefreshAccountCredentials(ctx context.Context, id int64) (*Account, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2764)
- 作用: 刷新 `AccountCredentials` 的缓存、会话或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*Account`
- `error`

### `func (s *adminServiceImpl) ClearAccountError(ctx context.Context, id int64) (*Account, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2773)
- 作用: `adminServiceImpl` 的内部方法 `ClearAccountError`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*Account`
- `error`

### `func (s *adminServiceImpl) SetAccountError(ctx context.Context, id int64, errorMsg string) error`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2792)
- 作用: `adminServiceImpl` 的内部方法 `SetAccountError`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `errorMsg` (`string`): 参数 `errorMsg`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *adminServiceImpl) SetAccountSchedulable(ctx context.Context, id int64, schedulable bool) (*Account, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2796)
- 作用: `adminServiceImpl` 的内部方法 `SetAccountSchedulable`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `schedulable` (`bool`): 参数 `schedulable`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*Account`
- `error`

### `func (s *adminServiceImpl) ListProxies(ctx context.Context, page, pageSize int, protocol, status, search string, sortBy, sortOrder string) ([]Proxy, int64, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2808)
- 作用: Proxy management implementations
- 源码注释: Proxy management implementations

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `page` (`int`): 参数 `page`，类型 `int`，具体语义需要结合调用上下文。
- `pageSize` (`int`): 参数 `pageSize`，类型 `int`，具体语义需要结合调用上下文。
- `protocol` (`string`): 参数 `protocol`，类型 `string`，具体语义需要结合调用上下文。
- `status` (`string`): 状态值，通常用于筛选、判断或更新。
- `search` (`string`): 参数 `search`，类型 `string`，具体语义需要结合调用上下文。
- `sortBy` (`string`): 参数 `sortBy`，类型 `string`，具体语义需要结合调用上下文。
- `sortOrder` (`string`): 参数 `sortOrder`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]Proxy`
- `int64`
- `error`

### `func (s *adminServiceImpl) ListProxiesWithAccountCount(ctx context.Context, page, pageSize int, protocol, status, search string, sortBy, sortOrder string) ([]ProxyWithAccountCount, int64, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2817)
- 作用: 列出 `ProxiesWithAccountCount` 相关结果集合。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `page` (`int`): 参数 `page`，类型 `int`，具体语义需要结合调用上下文。
- `pageSize` (`int`): 参数 `pageSize`，类型 `int`，具体语义需要结合调用上下文。
- `protocol` (`string`): 参数 `protocol`，类型 `string`，具体语义需要结合调用上下文。
- `status` (`string`): 状态值，通常用于筛选、判断或更新。
- `search` (`string`): 参数 `search`，类型 `string`，具体语义需要结合调用上下文。
- `sortBy` (`string`): 参数 `sortBy`，类型 `string`，具体语义需要结合调用上下文。
- `sortOrder` (`string`): 参数 `sortOrder`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]ProxyWithAccountCount`
- `int64`
- `error`

### `func (s *adminServiceImpl) GetAllProxies(ctx context.Context) ([]Proxy, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2827)
- 作用: 获取 `AllProxies` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]Proxy`
- `error`

### `func (s *adminServiceImpl) GetAllProxiesWithAccountCount(ctx context.Context) ([]ProxyWithAccountCount, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2831)
- 作用: 获取 `AllProxiesWithAccountCount` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]ProxyWithAccountCount`
- `error`

### `func (s *adminServiceImpl) GetProxy(ctx context.Context, id int64) (*Proxy, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2840)
- 作用: 获取 `Proxy` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*Proxy`
- `error`

### `func (s *adminServiceImpl) GetProxiesByIDs(ctx context.Context, ids []int64) ([]Proxy, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2844)
- 作用: 获取 `ProxiesByIDs` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `ids` (`[]int64`): 一组业务 ID，类型为 `[]int64`。
返回值:
- `[]Proxy`
- `error`

### `func (s *adminServiceImpl) CreateProxy(ctx context.Context, input *CreateProxyInput) (*Proxy, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2848)
- 作用: 创建 `Proxy` 相关数据或流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*CreateProxyInput`): 参数 `input`，类型 `*CreateProxyInput`，具体语义需要结合调用上下文。
返回值:
- `*Proxy`
- `error`

### `func (s *adminServiceImpl) UpdateProxy(ctx context.Context, id int64, input *UpdateProxyInput) (*Proxy, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2866)
- 作用: 更新 `Proxy` 相关状态或数据。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `input` (`*UpdateProxyInput`): 参数 `input`，类型 `*UpdateProxyInput`，具体语义需要结合调用上下文。
返回值:
- `*Proxy`
- `error`

### `func (s *adminServiceImpl) DeleteProxy(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2900)
- 作用: 删除 `Proxy` 相关数据或缓存。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *adminServiceImpl) BatchDeleteProxies(ctx context.Context, ids []int64) (*ProxyBatchDeleteResult, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2911)
- 作用: `adminServiceImpl` 的内部方法 `BatchDeleteProxies`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `ids` (`[]int64`): 一组业务 ID，类型为 `[]int64`。
返回值:
- `*ProxyBatchDeleteResult`
- `error`

### `func (s *adminServiceImpl) GetProxyAccounts(ctx context.Context, proxyID int64) ([]ProxyAccountSummary, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2946)
- 作用: 获取 `ProxyAccounts` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `proxyID` (`int64`): 目标代理 ID。
返回值:
- `[]ProxyAccountSummary`
- `error`

### `func (s *adminServiceImpl) CheckProxyExists(ctx context.Context, host string, port int, username, password string) (bool, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2950)
- 作用: 检查 `ProxyExists` 的状态、限制或前置条件。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `host` (`string`): 参数 `host`，类型 `string`，具体语义需要结合调用上下文。
- `port` (`int`): 参数 `port`，类型 `int`，具体语义需要结合调用上下文。
- `username` (`string`): 参数 `username`，类型 `string`，具体语义需要结合调用上下文。
- `password` (`string`): 参数 `password`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`
- `error`

### `func (s *adminServiceImpl) ListRedeemCodes(ctx context.Context, page, pageSize int, codeType, status, search string, sortBy, sortOrder string) ([]RedeemCode, int64, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2955)
- 作用: Redeem code management implementations
- 源码注释: Redeem code management implementations

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `page` (`int`): 参数 `page`，类型 `int`，具体语义需要结合调用上下文。
- `pageSize` (`int`): 参数 `pageSize`，类型 `int`，具体语义需要结合调用上下文。
- `codeType` (`string`): 参数 `codeType`，类型 `string`，具体语义需要结合调用上下文。
- `status` (`string`): 状态值，通常用于筛选、判断或更新。
- `search` (`string`): 参数 `search`，类型 `string`，具体语义需要结合调用上下文。
- `sortBy` (`string`): 参数 `sortBy`，类型 `string`，具体语义需要结合调用上下文。
- `sortOrder` (`string`): 参数 `sortOrder`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]RedeemCode`
- `int64`
- `error`

### `func (s *adminServiceImpl) GetRedeemCode(ctx context.Context, id int64) (*RedeemCode, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2964)
- 作用: 获取 `RedeemCode` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*RedeemCode`
- `error`

### `func (s *adminServiceImpl) GenerateRedeemCodes(ctx context.Context, input *GenerateRedeemCodesInput) ([]RedeemCode, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:2968)
- 作用: 生成 `RedeemCodes` 所需的标识、内容或衍生结果。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*GenerateRedeemCodesInput`): 参数 `input`，类型 `*GenerateRedeemCodesInput`，具体语义需要结合调用上下文。
返回值:
- `[]RedeemCode`
- `error`

### `func (s *adminServiceImpl) DeleteRedeemCode(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3012)
- 作用: 删除 `RedeemCode` 相关数据或缓存。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *adminServiceImpl) BatchDeleteRedeemCodes(ctx context.Context, ids []int64) (int64, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3016)
- 作用: `adminServiceImpl` 的内部方法 `BatchDeleteRedeemCodes`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `ids` (`[]int64`): 一组业务 ID，类型为 `[]int64`。
返回值:
- `int64`
- `error`

### `func (s *adminServiceImpl) ExpireRedeemCode(ctx context.Context, id int64) (*RedeemCode, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3026)
- 作用: `adminServiceImpl` 的内部方法 `ExpireRedeemCode`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*RedeemCode`
- `error`

### `func (s *adminServiceImpl) TestProxy(ctx context.Context, id int64) (*ProxyTestResult, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3038)
- 作用: `adminServiceImpl` 的内部方法 `TestProxy`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*ProxyTestResult`
- `error`

### `func (s *adminServiceImpl) CheckProxyQuality(ctx context.Context, id int64) (*ProxyQualityCheckResult, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3082)
- 作用: 检查 `ProxyQuality` 的状态、限制或前置条件。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*ProxyQualityCheckResult`
- `error`

### `func (s *adminServiceImpl) saveProxyQualitySnapshot(ctx context.Context, proxyID int64, result *ProxyQualityCheckResult, exitInfo *ProxyExitInfo)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3315)
- 作用: `adminServiceImpl` 的内部方法 `saveProxyQualitySnapshot`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `proxyID` (`int64`): 目标代理 ID。
- `result` (`*ProxyQualityCheckResult`): 参数 `result`，类型 `*ProxyQualityCheckResult`，具体语义需要结合调用上下文。
- `exitInfo` (`*ProxyExitInfo`): 参数 `exitInfo`，类型 `*ProxyExitInfo`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *adminServiceImpl) probeProxyLatency(ctx context.Context, proxy *Proxy)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3346)
- 作用: `adminServiceImpl` 的内部方法 `probeProxyLatency`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `proxy` (`*Proxy`): 参数 `proxy`，类型 `*Proxy`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *adminServiceImpl) checkMixedChannelRisk(ctx context.Context, currentAccountID int64, currentAccountPlatform string, groupIDs []int64) error`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3376)
- 作用: checkMixedChannelRisk 检查分组中是否存在混合渠道（Antigravity + Anthropic） 如果存在混合，返回错误提示用户确认
- 源码注释: checkMixedChannelRisk 检查分组中是否存在混合渠道（Antigravity + Anthropic） 如果存在混合，返回错误提示用户确认

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `currentAccountID` (`int64`): `currentAccountID` 对应的业务 ID。
- `currentAccountPlatform` (`string`): 参数 `currentAccountPlatform`，类型 `string`，具体语义需要结合调用上下文。
- `groupIDs` (`[]int64`): `groupIDs` 对应的一组业务 ID。
返回值:
- `error`

### `func (s *adminServiceImpl) validateGroupIDsExist(ctx context.Context, groupIDs []int64) error`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3423)
- 作用: `adminServiceImpl` 的内部方法 `validateGroupIDsExist`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupIDs` (`[]int64`): `groupIDs` 对应的一组业务 ID。
返回值:
- `error`

### `func (s *adminServiceImpl) CheckMixedChannelRisk(ctx context.Context, currentAccountID int64, currentAccountPlatform string, groupIDs []int64) error`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3453)
- 作用: CheckMixedChannelRisk checks whether target groups contain mixed channels for the current account platform.
- 源码注释: CheckMixedChannelRisk checks whether target groups contain mixed channels for the current account platform.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `currentAccountID` (`int64`): `currentAccountID` 对应的业务 ID。
- `currentAccountPlatform` (`string`): 参数 `currentAccountPlatform`，类型 `string`，具体语义需要结合调用上下文。
- `groupIDs` (`[]int64`): `groupIDs` 对应的一组业务 ID。
返回值:
- `error`

### `func (s *adminServiceImpl) attachProxyLatency(ctx context.Context, proxies []ProxyWithAccountCount)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3457)
- 作用: `adminServiceImpl` 的内部方法 `attachProxyLatency`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `proxies` (`[]ProxyWithAccountCount`): 参数 `proxies`，类型 `[]ProxyWithAccountCount`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *adminServiceImpl) saveProxyLatency(ctx context.Context, proxyID int64, info *ProxyLatencyInfo)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3498)
- 作用: `adminServiceImpl` 的内部方法 `saveProxyLatency`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `proxyID` (`int64`): 目标代理 ID。
- `info` (`*ProxyLatencyInfo`): 参数 `info`，类型 `*ProxyLatencyInfo`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *adminServiceImpl) ResetAccountQuota(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3552)
- 作用: `adminServiceImpl` 的内部方法 `ResetAccountQuota`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *adminServiceImpl) EnsureOpenAIPrivacy(ctx context.Context, account *Account) string`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3558)
- 作用: EnsureOpenAIPrivacy 检查 OpenAI OAuth 账号是否已设置 privacy_mode， 未设置则调用 disableOpenAITraining 并持久化到 Extra，返回设置的 mode 值。
- 源码注释: EnsureOpenAIPrivacy 检查 OpenAI OAuth 账号是否已设置 privacy_mode， 未设置则调用 disableOpenAITraining 并持久化到 Extra，返回设置的 mode 值。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `string`

### `func (s *adminServiceImpl) ForceOpenAIPrivacy(ctx context.Context, account *Account) string`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3591)
- 作用: ForceOpenAIPrivacy 强制重新设置 OpenAI OAuth 账号隐私，无论当前状态。
- 源码注释: ForceOpenAIPrivacy 强制重新设置 OpenAI OAuth 账号隐私，无论当前状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `string`

### `func (s *adminServiceImpl) EnsureAntigravityPrivacy(ctx context.Context, account *Account) string`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3630)
- 作用: EnsureAntigravityPrivacy 检查 Antigravity OAuth 账号隐私状态。 仅当 privacy_mode 已成功设置（"privacy_set"）时跳过； 未设置或之前失败（"privacy_set_failed"）均会重试。
- 源码注释: EnsureAntigravityPrivacy 检查 Antigravity OAuth 账号隐私状态。 仅当 privacy_mode 已成功设置（"privacy_set"）时跳过； 未设置或之前失败（"privacy_set_failed"）均会重试。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `string`

### `func (s *adminServiceImpl) ForceAntigravityPrivacy(ctx context.Context, account *Account) string`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3668)
- 作用: ForceAntigravityPrivacy 强制重新设置 Antigravity OAuth 账号隐私，无论当前状态。
- 源码注释: ForceAntigravityPrivacy 强制重新设置 Antigravity OAuth 账号隐私，无论当前状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `string`

## `antigravityClientWriter`

### `func (cw *antigravityClientWriter) Write(p []byte) bool`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:2988)
- 作用: Write 写入数据到客户端，写入失败时标记断开并返回 false
- 源码注释: Write 写入数据到客户端，写入失败时标记断开并返回 false

参数:
- `p` (`[]byte`): 字节数据 `p`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `bool`

### `func (cw *antigravityClientWriter) Fprintf(format string, args ...any) bool`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:3001)
- 作用: Fprintf 格式化写入数据到客户端，写入失败时标记断开并返回 false
- 源码注释: Fprintf 格式化写入数据到客户端，写入失败时标记断开并返回 false

参数:
- `format` (`string`): 参数 `format`，类型 `string`，具体语义需要结合调用上下文。
- `args` (`...any`): 参数 `args`，类型 `...any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (cw *antigravityClientWriter) Disconnected() bool`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:3013)
- 作用: `antigravityClientWriter` 的内部方法 `Disconnected`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (cw *antigravityClientWriter) markDisconnected()`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:3015)
- 作用: `antigravityClientWriter` 的内部方法 `markDisconnected`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

## `apiKeyAuthCacheConfig`

### `func (c apiKeyAuthCacheConfig) l1Enabled() bool`

- 定义位置: [backend/internal/service/api_key_auth_cache_impl.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_auth_cache_impl.go:43)
- 作用: `apiKeyAuthCacheConfig` 的内部方法 `l1Enabled`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (c apiKeyAuthCacheConfig) l2Enabled() bool`

- 定义位置: [backend/internal/service/api_key_auth_cache_impl.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_auth_cache_impl.go:47)
- 作用: `apiKeyAuthCacheConfig` 的内部方法 `l2Enabled`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (c apiKeyAuthCacheConfig) negativeEnabled() bool`

- 定义位置: [backend/internal/service/api_key_auth_cache_impl.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_auth_cache_impl.go:51)
- 作用: `apiKeyAuthCacheConfig` 的内部方法 `negativeEnabled`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (c apiKeyAuthCacheConfig) jitterTTL(ttl time.Duration) time.Duration`

- 定义位置: [backend/internal/service/api_key_auth_cache_impl.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_auth_cache_impl.go:57)
- 作用: jitterTTL 为缓存 TTL 添加抖动，避免多个请求在同一时刻同时过期触发集中回源。 这里直接使用 rand/v2 的顶层函数：并发安全，无需全局互斥锁。
- 源码注释: jitterTTL 为缓存 TTL 添加抖动，避免多个请求在同一时刻同时过期触发集中回源。 这里直接使用 rand/v2 的顶层函数：并发安全，无需全局互斥锁。

参数:
- `ttl` (`time.Duration`): 缓存、锁或会话的存活时间。
返回值:
- `time.Duration`

## `authPendingIdentityScopedKeyLockRegistry`

### `func (r *authPendingIdentityScopedKeyLockRegistry) lock(keys ...string) func()`

- 定义位置: [backend/internal/service/auth_pending_identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_pending_identity_service.go:101)
- 作用: `authPendingIdentityScopedKeyLockRegistry` 的内部方法 `lock`，用于处理该服务职责范围内的子流程。

参数:
- `keys` (`...string`): 参数 `keys`，类型 `...string`，具体语义需要结合调用上下文。
返回值:
- `func()`

## `bedrockEventStreamDecoder`

### `func (d *bedrockEventStreamDecoder) Decode() ([]byte, error)`

- 定义位置: [backend/internal/service/bedrock_stream.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_stream.go:251)
- 作用: Decode 读取下一个 EventStream 帧并返回 chunk 类型事件的 payload
- 源码注释: Decode 读取下一个 EventStream 帧并返回 chunk 类型事件的 payload

参数:
- 无参数。
返回值:
- `[]byte`
- `error`

## `billingCircuitBreaker`

### `func (b *billingCircuitBreaker) Allow() bool`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:891)
- 作用: `billingCircuitBreaker` 的内部方法 `Allow`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (b *billingCircuitBreaker) OnFailure(err error)`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:917)
- 作用: `billingCircuitBreaker` 的内部方法 `OnFailure`，用于处理该服务职责范围内的子流程。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (b *billingCircuitBreaker) OnSuccess()`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:944)
- 作用: `billingCircuitBreaker` 的内部方法 `OnSuccess`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

## `channelCache`

### `func (c *channelCache) matchWildcard(groupID int64, platform, modelLower string) *ChannelModelPricing`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:356)
- 作用: matchWildcard 在通配符定价中查找匹配项（最先匹配到优先）
- 源码注释: matchWildcard 在通配符定价中查找匹配项（最先匹配到优先）

参数:
- `groupID` (`int64`): 目标分组 ID。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `modelLower` (`string`): 参数 `modelLower`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*ChannelModelPricing`

### `func (c *channelCache) matchWildcardMapping(groupID int64, platform, modelLower string) string`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:368)
- 作用: matchWildcardMapping 在通配符映射中查找匹配项（最先匹配到优先）
- 源码注释: matchWildcardMapping 在通配符映射中查找匹配项（最先匹配到优先）

参数:
- `groupID` (`int64`): 目标分组 ID。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `modelLower` (`string`): 参数 `modelLower`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

## `coderOpenAIWSClientConn`

### `func (c *coderOpenAIWSClientConn) WriteJSON(ctx context.Context, value any) error`

- 定义位置: [backend/internal/service/openai_ws_client.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_client.go:240)
- 作用: `coderOpenAIWSClientConn` 的内部方法 `WriteJSON`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `value` (`any`): 待写入、待解析或待比较的值。
返回值:
- `error`

### `func (c *coderOpenAIWSClientConn) ReadMessage(ctx context.Context) ([]byte, error)`

- 定义位置: [backend/internal/service/openai_ws_client.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_client.go:250)
- 作用: `coderOpenAIWSClientConn` 的内部方法 `ReadMessage`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]byte`
- `error`

### `func (c *coderOpenAIWSClientConn) ReadFrame(ctx context.Context) (coderws.MessageType, []byte, error)`

- 定义位置: [backend/internal/service/openai_ws_client.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_client.go:270)
- 作用: `coderOpenAIWSClientConn` 的内部方法 `ReadFrame`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `coderws.MessageType`
- `[]byte`
- `error`

### `func (c *coderOpenAIWSClientConn) WriteFrame(ctx context.Context, msgType coderws.MessageType, payload []byte) error`

- 定义位置: [backend/internal/service/openai_ws_client.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_client.go:284)
- 作用: `coderOpenAIWSClientConn` 的内部方法 `WriteFrame`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `msgType` (`coderws.MessageType`): 参数 `msgType`，类型 `coderws.MessageType`，具体语义需要结合调用上下文。
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `error`

### `func (c *coderOpenAIWSClientConn) Ping(ctx context.Context) error`

- 定义位置: [backend/internal/service/openai_ws_client.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_client.go:294)
- 作用: `coderOpenAIWSClientConn` 的内部方法 `Ping`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `error`

### `func (c *coderOpenAIWSClientConn) Close() error`

- 定义位置: [backend/internal/service/openai_ws_client.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_client.go:304)
- 作用: `coderOpenAIWSClientConn` 的内部方法 `Close`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `error`

## `coderOpenAIWSClientDialer`

### `func (d *coderOpenAIWSClientDialer) Dial(ctx context.Context, wsURL string, headers http.Header, proxyURL string) (openAIWSClientConn, int, http.Header, error)`

- 定义位置: [backend/internal/service/openai_ws_client.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_client.go:69)
- 作用: `coderOpenAIWSClientDialer` 的内部方法 `Dial`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `wsURL` (`string`): 参数 `wsURL`，类型 `string`，具体语义需要结合调用上下文。
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
- `proxyURL` (`string`): 参数 `proxyURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `openAIWSClientConn`
- `int`
- `http.Header`
- `error`

### `func (d *coderOpenAIWSClientDialer) proxyHTTPClient(proxy string) (*http.Client, error)`

- 定义位置: [backend/internal/service/openai_ws_client.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_client.go:112)
- 作用: `coderOpenAIWSClientDialer` 的内部方法 `proxyHTTPClient`，用于处理该服务职责范围内的子流程。

参数:
- `proxy` (`string`): 参数 `proxy`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*http.Client`
- `error`

### `func (d *coderOpenAIWSClientDialer) cleanupProxyClientsLocked(nowUnixNano int64)`

- 定义位置: [backend/internal/service/openai_ws_client.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_client.go:152)
- 作用: `coderOpenAIWSClientDialer` 的内部方法 `cleanupProxyClientsLocked`，用于处理该服务职责范围内的子流程。

参数:
- `nowUnixNano` (`int64`): 参数 `nowUnixNano`，类型 `int64`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (d *coderOpenAIWSClientDialer) ensureProxyClientCapacityLocked()`

- 定义位置: [backend/internal/service/openai_ws_client.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_client.go:174)
- 作用: `coderOpenAIWSClientDialer` 的内部方法 `ensureProxyClientCapacityLocked`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (d *coderOpenAIWSClientDialer) SnapshotTransportMetrics() OpenAIWSTransportMetricsSnapshot`

- 定义位置: [backend/internal/service/openai_ws_client.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_client.go:216)
- 作用: `coderOpenAIWSClientDialer` 的内部方法 `SnapshotTransportMetrics`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `OpenAIWSTransportMetricsSnapshot`

## `defaultOpenAIAccountScheduler`

### `func (s *defaultOpenAIAccountScheduler) Select(ctx context.Context, req OpenAIAccountScheduleRequest) (*AccountSelectionResult, OpenAIAccountScheduleDecision, error)`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:243)
- 作用: 选择最合适的 `` 候选对象或路径。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`OpenAIAccountScheduleRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*AccountSelectionResult`
- `OpenAIAccountScheduleDecision`
- `error`

### `func (s *defaultOpenAIAccountScheduler) selectBySessionHash(ctx context.Context, req OpenAIAccountScheduleRequest) (*AccountSelectionResult, error)`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:314)
- 作用: `defaultOpenAIAccountScheduler` 的内部方法 `selectBySessionHash`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`OpenAIAccountScheduleRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*AccountSelectionResult`
- `error`

### `func (s *defaultOpenAIAccountScheduler) selectByLoadBalance(ctx context.Context, req OpenAIAccountScheduleRequest) (*AccountSelectionResult, int, int, float64, error)`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:589)
- 作用: `defaultOpenAIAccountScheduler` 的内部方法 `selectByLoadBalance`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`OpenAIAccountScheduleRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*AccountSelectionResult`
- `int`
- `int`
- `float64`
- `error`

### `func (s *defaultOpenAIAccountScheduler) isAccountTransportCompatible(account *Account, requiredTransport OpenAIUpstreamTransport) bool`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:882)
- 作用: `defaultOpenAIAccountScheduler` 的内部方法 `isAccountTransportCompatible`，用于处理该服务职责范围内的子流程。

参数:
- `account` (`*Account`): 账号对象。
- `requiredTransport` (`OpenAIUpstreamTransport`): 参数 `requiredTransport`，类型 `OpenAIUpstreamTransport`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *defaultOpenAIAccountScheduler) isAccountRequestCompatible(ctx context.Context, account *Account, req OpenAIAccountScheduleRequest) bool`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:892)
- 作用: `defaultOpenAIAccountScheduler` 的内部方法 `isAccountRequestCompatible`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `req` (`OpenAIAccountScheduleRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `bool`

### `func (s *defaultOpenAIAccountScheduler) ReportResult(accountID int64, success bool, firstTokenMs *int)`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:907)
- 作用: `defaultOpenAIAccountScheduler` 的内部方法 `ReportResult`，用于处理该服务职责范围内的子流程。

参数:
- `accountID` (`int64`): 目标账号 ID。
- `success` (`bool`): 参数 `success`，类型 `bool`，具体语义需要结合调用上下文。
- `firstTokenMs` (`*int`): 参数 `firstTokenMs`，类型 `*int`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *defaultOpenAIAccountScheduler) ReportSwitch()`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:914)
- 作用: `defaultOpenAIAccountScheduler` 的内部方法 `ReportSwitch`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *defaultOpenAIAccountScheduler) SnapshotMetrics() OpenAIAccountSchedulerMetricsSnapshot`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:921)
- 作用: `defaultOpenAIAccountScheduler` 的内部方法 `SnapshotMetrics`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `OpenAIAccountSchedulerMetricsSnapshot`

## `defaultOpenAIWSProtocolResolver`

### `func (r *defaultOpenAIWSProtocolResolver) Resolve(account *Account) OpenAIWSProtocolDecision`

- 定义位置: [backend/internal/service/openai_ws_protocol_resolver.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_protocol_resolver.go:35)
- 作用: 解析并确定 `` 的最终值或策略。

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `OpenAIWSProtocolDecision`

## `defaultOpenAIWSStateStore`

### `func (s *defaultOpenAIWSStateStore) BindResponseAccount(ctx context.Context, groupID int64, responseID string, accountID int64, ttl time.Duration) error`

- 定义位置: [backend/internal/service/openai_ws_state_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_state_store.go:94)
- 作用: `defaultOpenAIWSStateStore` 的内部方法 `BindResponseAccount`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
- `responseID` (`string`): `responseID` 对应的业务 ID。
- `accountID` (`int64`): 目标账号 ID。
- `ttl` (`time.Duration`): 缓存、锁或会话的存活时间。
返回值:
- `error`

### `func (s *defaultOpenAIWSStateStore) GetResponseAccount(ctx context.Context, groupID int64, responseID string) (int64, error)`

- 定义位置: [backend/internal/service/openai_ws_state_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_state_store.go:117)
- 作用: 获取 `ResponseAccount` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
- `responseID` (`string`): `responseID` 对应的业务 ID。
返回值:
- `int64`
- `error`

### `func (s *defaultOpenAIWSStateStore) DeleteResponseAccount(ctx context.Context, groupID int64, responseID string) error`

- 定义位置: [backend/internal/service/openai_ws_state_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_state_store.go:150)
- 作用: 删除 `ResponseAccount` 相关数据或缓存。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
- `responseID` (`string`): `responseID` 对应的业务 ID。
返回值:
- `error`

### `func (s *defaultOpenAIWSStateStore) BindResponseConn(responseID, connID string, ttl time.Duration)`

- 定义位置: [backend/internal/service/openai_ws_state_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_state_store.go:167)
- 作用: `defaultOpenAIWSStateStore` 的内部方法 `BindResponseConn`，用于处理该服务职责范围内的子流程。

参数:
- `responseID` (`string`): `responseID` 对应的业务 ID。
- `connID` (`string`): `connID` 对应的业务 ID。
- `ttl` (`time.Duration`): 缓存、锁或会话的存活时间。
返回值:
- 无返回值。

### `func (s *defaultOpenAIWSStateStore) GetResponseConn(responseID string) (string, bool)`

- 定义位置: [backend/internal/service/openai_ws_state_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_state_store.go:185)
- 作用: 获取 `ResponseConn` 相关数据或状态。

参数:
- `responseID` (`string`): `responseID` 对应的业务 ID。
返回值:
- `string`
- `bool`

### `func (s *defaultOpenAIWSStateStore) DeleteResponseConn(responseID string)`

- 定义位置: [backend/internal/service/openai_ws_state_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_state_store.go:202)
- 作用: 删除 `ResponseConn` 相关数据或缓存。

参数:
- `responseID` (`string`): `responseID` 对应的业务 ID。
返回值:
- 无返回值。

### `func (s *defaultOpenAIWSStateStore) BindSessionTurnState(groupID int64, sessionHash, turnState string, ttl time.Duration)`

- 定义位置: [backend/internal/service/openai_ws_state_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_state_store.go:212)
- 作用: `defaultOpenAIWSStateStore` 的内部方法 `BindSessionTurnState`，用于处理该服务职责范围内的子流程。

参数:
- `groupID` (`int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `turnState` (`string`): 参数 `turnState`，类型 `string`，具体语义需要结合调用上下文。
- `ttl` (`time.Duration`): 缓存、锁或会话的存活时间。
返回值:
- 无返回值。

### `func (s *defaultOpenAIWSStateStore) GetSessionTurnState(groupID int64, sessionHash string) (string, bool)`

- 定义位置: [backend/internal/service/openai_ws_state_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_state_store.go:230)
- 作用: 获取 `SessionTurnState` 相关数据或状态。

参数:
- `groupID` (`int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
返回值:
- `string`
- `bool`

### `func (s *defaultOpenAIWSStateStore) DeleteSessionTurnState(groupID int64, sessionHash string)`

- 定义位置: [backend/internal/service/openai_ws_state_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_state_store.go:247)
- 作用: 删除 `SessionTurnState` 相关数据或缓存。

参数:
- `groupID` (`int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
返回值:
- 无返回值。

### `func (s *defaultOpenAIWSStateStore) BindSessionConn(groupID int64, sessionHash, connID string, ttl time.Duration)`

- 定义位置: [backend/internal/service/openai_ws_state_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_state_store.go:257)
- 作用: `defaultOpenAIWSStateStore` 的内部方法 `BindSessionConn`，用于处理该服务职责范围内的子流程。

参数:
- `groupID` (`int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `connID` (`string`): `connID` 对应的业务 ID。
- `ttl` (`time.Duration`): 缓存、锁或会话的存活时间。
返回值:
- 无返回值。

### `func (s *defaultOpenAIWSStateStore) GetSessionConn(groupID int64, sessionHash string) (string, bool)`

- 定义位置: [backend/internal/service/openai_ws_state_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_state_store.go:275)
- 作用: 获取 `SessionConn` 相关数据或状态。

参数:
- `groupID` (`int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
返回值:
- `string`
- `bool`

### `func (s *defaultOpenAIWSStateStore) DeleteSessionConn(groupID int64, sessionHash string)`

- 定义位置: [backend/internal/service/openai_ws_state_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_state_store.go:292)
- 作用: 删除 `SessionConn` 相关数据或缓存。

参数:
- `groupID` (`int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
返回值:
- 无返回值。

### `func (s *defaultOpenAIWSStateStore) maybeCleanup()`

- 定义位置: [backend/internal/service/openai_ws_state_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_state_store.go:302)
- 作用: 按条件选择性执行 `maybeCleanup`。

参数:
- 无参数。
返回值:
- 无返回值。

## `fallbackLimiter`

### `func (l *fallbackLimiter) Allow() bool`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:891)
- 作用: `fallbackLimiter` 的内部方法 `Allow`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

## `limitedResponseWriter`

### `func (w *limitedResponseWriter) Header() http.Header`

- 定义位置: [backend/internal/service/ops_retry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_retry.go:72)
- 作用: `limitedResponseWriter` 的内部方法 `Header`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `http.Header`

### `func (w *limitedResponseWriter) WriteHeader(statusCode int)`

- 定义位置: [backend/internal/service/ops_retry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_retry.go:76)
- 作用: `limitedResponseWriter` 的内部方法 `WriteHeader`，用于处理该服务职责范围内的子流程。

参数:
- `statusCode` (`int`): HTTP 状态码或上游错误码。
返回值:
- 无返回值。

### `func (w *limitedResponseWriter) Write(p []byte) (int, error)`

- 定义位置: [backend/internal/service/ops_retry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_retry.go:83)
- 作用: `limitedResponseWriter` 的内部方法 `Write`，用于处理该服务职责范围内的子流程。

参数:
- `p` (`[]byte`): 字节数据 `p`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `int`
- `error`

### `func (w *limitedResponseWriter) Flush()`

- 定义位置: [backend/internal/service/ops_retry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_retry.go:102)
- 作用: `limitedResponseWriter` 的内部方法 `Flush`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (w *limitedResponseWriter) bodyBytes() []byte`

- 定义位置: [backend/internal/service/ops_retry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_retry.go:104)
- 作用: `limitedResponseWriter` 的内部方法 `bodyBytes`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `[]byte`

### `func (w *limitedResponseWriter) truncated() bool`

- 定义位置: [backend/internal/service/ops_retry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_retry.go:108)
- 作用: `limitedResponseWriter` 的内部方法 `truncated`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

## `openAIAccountCandidateHeap`

### `func (h openAIAccountCandidateHeap) Len() int`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:399)
- 作用: `openAIAccountCandidateHeap` 的内部方法 `Len`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `int`

### `func (h openAIAccountCandidateHeap) Less(i, j int) bool`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:403)
- 作用: `openAIAccountCandidateHeap` 的内部方法 `Less`，用于处理该服务职责范围内的子流程。

参数:
- `i` (`int`): 参数 `i`，类型 `int`，具体语义需要结合调用上下文。
- `j` (`int`): 参数 `j`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (h openAIAccountCandidateHeap) Swap(i, j int)`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:408)
- 作用: `openAIAccountCandidateHeap` 的内部方法 `Swap`，用于处理该服务职责范围内的子流程。

参数:
- `i` (`int`): 参数 `i`，类型 `int`，具体语义需要结合调用上下文。
- `j` (`int`): 参数 `j`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (h *openAIAccountCandidateHeap) Push(x any)`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:412)
- 作用: `openAIAccountCandidateHeap` 的内部方法 `Push`，用于处理该服务职责范围内的子流程。

参数:
- `x` (`any`): 参数 `x`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (h *openAIAccountCandidateHeap) Pop() any`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:420)
- 作用: `openAIAccountCandidateHeap` 的内部方法 `Pop`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `any`

## `openAIAccountRuntimeStats`

### `func (s *openAIAccountRuntimeStats) loadOrCreate(accountID int64) *openAIAccountRuntimeStat`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:134)
- 作用: `openAIAccountRuntimeStats` 的内部方法 `loadOrCreate`，用于处理该服务职责范围内的子流程。

参数:
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `*openAIAccountRuntimeStat`

### `func (s *openAIAccountRuntimeStats) report(accountID int64, success bool, firstTokenMs *int)`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:167)
- 作用: `openAIAccountRuntimeStats` 的内部方法 `report`，用于处理该服务职责范围内的子流程。

参数:
- `accountID` (`int64`): 目标账号 ID。
- `success` (`bool`): 参数 `success`，类型 `bool`，具体语义需要结合调用上下文。
- `firstTokenMs` (`*int`): 参数 `firstTokenMs`，类型 `*int`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *openAIAccountRuntimeStats) snapshot(accountID int64) (errorRate float64, ttft float64, hasTTFT bool)`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:200)
- 作用: `openAIAccountRuntimeStats` 的内部方法 `snapshot`，用于处理该服务职责范围内的子流程。

参数:
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `errorRate float64`
- `ttft float64`
- `hasTTFT bool`

### `func (s *openAIAccountRuntimeStats) size() int`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:220)
- 作用: `openAIAccountRuntimeStats` 的内部方法 `size`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `int`

## `openAIAccountSchedulerMetrics`

### `func (m *openAIAccountSchedulerMetrics) recordSelect(decision OpenAIAccountScheduleDecision)`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:95)
- 作用: `openAIAccountSchedulerMetrics` 的内部方法 `recordSelect`，用于处理该服务职责范围内的子流程。

参数:
- `decision` (`OpenAIAccountScheduleDecision`): 参数 `decision`，类型 `OpenAIAccountScheduleDecision`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (m *openAIAccountSchedulerMetrics) recordSwitch()`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:113)
- 作用: `openAIAccountSchedulerMetrics` 的内部方法 `recordSwitch`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

## `openAICompatSSEFrameParser`

### `func (p *openAICompatSSEFrameParser) AddLine(line string) (openAICompatSSEFrame, bool)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:4605)
- 作用: `openAICompatSSEFrameParser` 的内部方法 `AddLine`，用于处理该服务职责范围内的子流程。

参数:
- `line` (`string`): 参数 `line`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `openAICompatSSEFrame`
- `bool`

### `func (p *openAICompatSSEFrameParser) Finish() (openAICompatSSEFrame, bool)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:4622)
- 作用: `openAICompatSSEFrameParser` 的内部方法 `Finish`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `openAICompatSSEFrame`
- `bool`

### `func (p *openAICompatSSEFrameParser) dispatch() (openAICompatSSEFrame, bool)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:4626)
- 作用: `openAICompatSSEFrameParser` 的内部方法 `dispatch`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `openAICompatSSEFrame`
- `bool`

## `openAIImageOutputCounter`

### `func (c *openAIImageOutputCounter) Count() int`

- 定义位置: [backend/internal/service/image_output_accounting.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_output_accounting.go:21)
- 作用: `openAIImageOutputCounter` 的内部方法 `Count`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `int`

### `func (c *openAIImageOutputCounter) AddJSONResponse(body []byte)`

- 定义位置: [backend/internal/service/image_output_accounting.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_output_accounting.go:31)
- 作用: `openAIImageOutputCounter` 的内部方法 `AddJSONResponse`，用于处理该服务职责范围内的子流程。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- 无返回值。

### `func (c *openAIImageOutputCounter) AddSSEData(data []byte)`

- 定义位置: [backend/internal/service/image_output_accounting.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_output_accounting.go:40)
- 作用: `openAIImageOutputCounter` 的内部方法 `AddSSEData`，用于处理该服务职责范围内的子流程。

参数:
- `data` (`[]byte`): 待处理的数据载荷。
返回值:
- 无返回值。

### `func (c *openAIImageOutputCounter) AddSSEBody(body string)`

- 定义位置: [backend/internal/service/image_output_accounting.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_output_accounting.go:65)
- 作用: `openAIImageOutputCounter` 的内部方法 `AddSSEBody`，用于处理该服务职责范围内的子流程。

参数:
- `body` (`string`): 原始请求体或响应体字节内容。
返回值:
- 无返回值。

### `func (c *openAIImageOutputCounter) addDataArray(data gjson.Result)`

- 定义位置: [backend/internal/service/image_output_accounting.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_output_accounting.go:72)
- 作用: `openAIImageOutputCounter` 的内部方法 `addDataArray`，用于处理该服务职责范围内的子流程。

参数:
- `data` (`gjson.Result`): 待处理的数据载荷。
返回值:
- 无返回值。

### `func (c *openAIImageOutputCounter) addOutputArray(output gjson.Result)`

- 定义位置: [backend/internal/service/image_output_accounting.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_output_accounting.go:82)
- 作用: `openAIImageOutputCounter` 的内部方法 `addOutputArray`，用于处理该服务职责范围内的子流程。

参数:
- `output` (`gjson.Result`): 参数 `output`，类型 `gjson.Result`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (c *openAIImageOutputCounter) addImageOutputItem(item gjson.Result)`

- 定义位置: [backend/internal/service/image_output_accounting.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_output_accounting.go:92)
- 作用: `openAIImageOutputCounter` 的内部方法 `addImageOutputItem`，用于处理该服务职责范围内的子流程。

参数:
- `item` (`gjson.Result`): 参数 `item`，类型 `gjson.Result`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

## `openAIImagePointerInfo`

### `func (i openAIImagePointerInfo) identityKey() string`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:1275)
- 作用: `openAIImagePointerInfo` 的内部方法 `identityKey`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

## `openAIImageStatusError`

### `func (e *openAIImageStatusError) Error() string`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:1534)
- 作用: `openAIImageStatusError` 的内部方法 `Error`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

## `openAISSEDataAccumulator`

### `func (a *openAISSEDataAccumulator) AddLine(line string, fn func([]byte))`

- 定义位置: [backend/internal/service/openai_sse_data.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_sse_data.go:13)
- 作用: `openAISSEDataAccumulator` 的内部方法 `AddLine`，用于处理该服务职责范围内的子流程。

参数:
- `line` (`string`): 参数 `line`，类型 `string`，具体语义需要结合调用上下文。
- `fn` (`func([]byte)`): 字节数据 `fn`，通常是原始报文、二进制内容或序列化结果。
返回值:
- 无返回值。

### `func (a *openAISSEDataAccumulator) Flush(fn func([]byte))`

- 定义位置: [backend/internal/service/openai_sse_data.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_sse_data.go:27)
- 作用: `openAISSEDataAccumulator` 的内部方法 `Flush`，用于处理该服务职责范围内的子流程。

参数:
- `fn` (`func([]byte)`): 字节数据 `fn`，通常是原始报文、二进制内容或序列化结果。
返回值:
- 无返回值。

## `openAISelectionRNG`

### `func (r *openAISelectionRNG) nextUint64() uint64`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:490)
- 作用: `openAISelectionRNG` 的内部方法 `nextUint64`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `uint64`

### `func (r *openAISelectionRNG) nextFloat64() float64`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:500)
- 作用: `openAISelectionRNG` 的内部方法 `nextFloat64`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `float64`

## `openAITokenRuntimeMetricsStore`

### `func (m *openAITokenRuntimeMetricsStore) snapshot() OpenAITokenRuntimeMetrics`

- 定义位置: [backend/internal/service/openai_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_token_provider.go:50)
- 作用: `openAITokenRuntimeMetricsStore` 的内部方法 `snapshot`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `OpenAITokenRuntimeMetrics`

### `func (m *openAITokenRuntimeMetricsStore) touchNow()`

- 定义位置: [backend/internal/service/openai_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_token_provider.go:68)
- 作用: `openAITokenRuntimeMetricsStore` 的内部方法 `touchNow`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

## `openAIWSClientFrameConn`

### `func (c *openAIWSClientFrameConn) ReadFrame(ctx context.Context) (coderws.MessageType, []byte, error)`

- 定义位置: [backend/internal/service/openai_ws_v2_passthrough_adapter.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_v2_passthrough_adapter.go:198)
- 作用: `openAIWSClientFrameConn` 的内部方法 `ReadFrame`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `coderws.MessageType`
- `[]byte`
- `error`

### `func (c *openAIWSClientFrameConn) WriteFrame(ctx context.Context, msgType coderws.MessageType, payload []byte) error`

- 定义位置: [backend/internal/service/openai_ws_v2_passthrough_adapter.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_v2_passthrough_adapter.go:208)
- 作用: `openAIWSClientFrameConn` 的内部方法 `WriteFrame`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `msgType` (`coderws.MessageType`): 参数 `msgType`，类型 `coderws.MessageType`，具体语义需要结合调用上下文。
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `error`

### `func (c *openAIWSClientFrameConn) Close() error`

- 定义位置: [backend/internal/service/openai_ws_v2_passthrough_adapter.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_v2_passthrough_adapter.go:218)
- 作用: `openAIWSClientFrameConn` 的内部方法 `Close`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `error`

## `openAIWSConn`

### `func (c *openAIWSConn) tryAcquire() bool`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:257)
- 作用: `openAIWSConn` 的内部方法 `tryAcquire`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (c *openAIWSConn) acquire(ctx context.Context) error`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:280)
- 作用: `openAIWSConn` 的内部方法 `acquire`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `error`

### `func (c *openAIWSConn) release()`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:302)
- 作用: `openAIWSConn` 的内部方法 `release`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (c *openAIWSConn) close()`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:313)
- 作用: `openAIWSConn` 的内部方法 `close`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (c *openAIWSConn) writeJSONWithTimeout(parent context.Context, value any, timeout time.Duration) error`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:329)
- 作用: `openAIWSConn` 的内部方法 `writeJSONWithTimeout`，用于处理该服务职责范围内的子流程。

参数:
- `parent` (`context.Context`): 参数 `parent`，类型 `context.Context`，具体语义需要结合调用上下文。
- `value` (`any`): 待写入、待解析或待比较的值。
- `timeout` (`time.Duration`): 参数 `timeout`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (c *openAIWSConn) writeJSON(value any, writeCtx context.Context) error`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:352)
- 作用: `openAIWSConn` 的内部方法 `writeJSON`，用于处理该服务职责范围内的子流程。

参数:
- `value` (`any`): 待写入、待解析或待比较的值。
- `writeCtx` (`context.Context`): 参数 `writeCtx`，类型 `context.Context`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (c *openAIWSConn) readMessageWithTimeout(timeout time.Duration) ([]byte, error)`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:368)
- 作用: `openAIWSConn` 的内部方法 `readMessageWithTimeout`，用于处理该服务职责范围内的子流程。

参数:
- `timeout` (`time.Duration`): 参数 `timeout`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `error`

### `func (c *openAIWSConn) readMessageWithContextTimeout(parent context.Context, timeout time.Duration) ([]byte, error)`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:372)
- 作用: `openAIWSConn` 的内部方法 `readMessageWithContextTimeout`，用于处理该服务职责范围内的子流程。

参数:
- `parent` (`context.Context`): 参数 `parent`，类型 `context.Context`，具体语义需要结合调用上下文。
- `timeout` (`time.Duration`): 参数 `timeout`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `error`

### `func (c *openAIWSConn) readMessage(readCtx context.Context) ([]byte, error)`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:393)
- 作用: `openAIWSConn` 的内部方法 `readMessage`，用于处理该服务职责范围内的子流程。

参数:
- `readCtx` (`context.Context`): 参数 `readCtx`，类型 `context.Context`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `error`

### `func (c *openAIWSConn) pingWithTimeout(timeout time.Duration) error`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:410)
- 作用: `openAIWSConn` 的内部方法 `pingWithTimeout`，用于处理该服务职责范围内的子流程。

参数:
- `timeout` (`time.Duration`): 参数 `timeout`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (c *openAIWSConn) touch()`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:436)
- 作用: `openAIWSConn` 的内部方法 `touch`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (c *openAIWSConn) createdAt() time.Time`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:443)
- 作用: `openAIWSConn` 的内部方法 `createdAt`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Time`

### `func (c *openAIWSConn) lastUsedAt() time.Time`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:454)
- 作用: `openAIWSConn` 的内部方法 `lastUsedAt`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Time`

### `func (c *openAIWSConn) idleDuration(now time.Time) time.Duration`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:465)
- 作用: `openAIWSConn` 的内部方法 `idleDuration`，用于处理该服务职责范围内的子流程。

参数:
- `now` (`time.Time`): 当前时间。
返回值:
- `time.Duration`

### `func (c *openAIWSConn) age(now time.Time) time.Duration`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:476)
- 作用: `openAIWSConn` 的内部方法 `age`，用于处理该服务职责范围内的子流程。

参数:
- `now` (`time.Time`): 当前时间。
返回值:
- `time.Duration`

### `func (c *openAIWSConn) isLeased() bool`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:487)
- 作用: `openAIWSConn` 的内部方法 `isLeased`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (c *openAIWSConn) handshakeHeader(name string) string`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:494)
- 作用: `openAIWSConn` 的内部方法 `handshakeHeader`，用于处理该服务职责范围内的子流程。

参数:
- `name` (`string`): 名称字段或展示名称。
返回值:
- `string`

### `func (c *openAIWSConn) isPrewarmed() bool`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:501)
- 作用: `openAIWSConn` 的内部方法 `isPrewarmed`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (c *openAIWSConn) markPrewarmed()`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:508)
- 作用: `openAIWSConn` 的内部方法 `markPrewarmed`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

## `openAIWSConnLease`

### `func (l *openAIWSConnLease) activeConn() (*openAIWSConn, error)`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:84)
- 作用: `openAIWSConnLease` 的内部方法 `activeConn`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `*openAIWSConn`
- `error`

### `func (l *openAIWSConnLease) ConnID() string`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:94)
- 作用: `openAIWSConnLease` 的内部方法 `ConnID`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

### `func (l *openAIWSConnLease) QueueWaitDuration() time.Duration`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:101)
- 作用: `openAIWSConnLease` 的内部方法 `QueueWaitDuration`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Duration`

### `func (l *openAIWSConnLease) ConnPickDuration() time.Duration`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:108)
- 作用: `openAIWSConnLease` 的内部方法 `ConnPickDuration`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Duration`

### `func (l *openAIWSConnLease) Reused() bool`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:115)
- 作用: `openAIWSConnLease` 的内部方法 `Reused`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (l *openAIWSConnLease) HandshakeHeader(name string) string`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:122)
- 作用: `openAIWSConnLease` 的内部方法 `HandshakeHeader`，用于处理该服务职责范围内的子流程。

参数:
- `name` (`string`): 名称字段或展示名称。
返回值:
- `string`

### `func (l *openAIWSConnLease) HandshakeHeaders() http.Header`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:129)
- 作用: `openAIWSConnLease` 的内部方法 `HandshakeHeaders`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `http.Header`

### `func (l *openAIWSConnLease) IsPrewarmed() bool`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:136)
- 作用: 判断 `Prewarmed` 条件是否成立。

参数:
- 无参数。
返回值:
- `bool`

### `func (l *openAIWSConnLease) MarkPrewarmed()`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:143)
- 作用: `openAIWSConnLease` 的内部方法 `MarkPrewarmed`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (l *openAIWSConnLease) WriteJSON(value any, timeout time.Duration) error`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:150)
- 作用: `openAIWSConnLease` 的内部方法 `WriteJSON`，用于处理该服务职责范围内的子流程。

参数:
- `value` (`any`): 待写入、待解析或待比较的值。
- `timeout` (`time.Duration`): 参数 `timeout`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (l *openAIWSConnLease) WriteJSONWithContextTimeout(ctx context.Context, value any, timeout time.Duration) error`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:158)
- 作用: `openAIWSConnLease` 的内部方法 `WriteJSONWithContextTimeout`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `value` (`any`): 待写入、待解析或待比较的值。
- `timeout` (`time.Duration`): 参数 `timeout`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (l *openAIWSConnLease) WriteJSONContext(ctx context.Context, value any) error`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:166)
- 作用: `openAIWSConnLease` 的内部方法 `WriteJSONContext`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `value` (`any`): 待写入、待解析或待比较的值。
返回值:
- `error`

### `func (l *openAIWSConnLease) ReadMessage(timeout time.Duration) ([]byte, error)`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:174)
- 作用: `openAIWSConnLease` 的内部方法 `ReadMessage`，用于处理该服务职责范围内的子流程。

参数:
- `timeout` (`time.Duration`): 参数 `timeout`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `error`

### `func (l *openAIWSConnLease) ReadMessageContext(ctx context.Context) ([]byte, error)`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:182)
- 作用: `openAIWSConnLease` 的内部方法 `ReadMessageContext`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]byte`
- `error`

### `func (l *openAIWSConnLease) ReadMessageWithContextTimeout(ctx context.Context, timeout time.Duration) ([]byte, error)`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:190)
- 作用: `openAIWSConnLease` 的内部方法 `ReadMessageWithContextTimeout`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `timeout` (`time.Duration`): 参数 `timeout`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `error`

### `func (l *openAIWSConnLease) PingWithTimeout(timeout time.Duration) error`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:198)
- 作用: `openAIWSConnLease` 的内部方法 `PingWithTimeout`，用于处理该服务职责范围内的子流程。

参数:
- `timeout` (`time.Duration`): 参数 `timeout`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (l *openAIWSConnLease) MarkBroken()`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:206)
- 作用: `openAIWSConnLease` 的内部方法 `MarkBroken`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (l *openAIWSConnLease) Release()`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:213)
- 作用: `openAIWSConnLease` 的内部方法 `Release`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

## `openAIWSConnPool`

### `func (p *openAIWSConnPool) SnapshotMetrics() OpenAIWSPoolMetricsSnapshot`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:577)
- 作用: `openAIWSConnPool` 的内部方法 `SnapshotMetrics`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `OpenAIWSPoolMetricsSnapshot`

### `func (p *openAIWSConnPool) SnapshotTransportMetrics() OpenAIWSTransportMetricsSnapshot`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:594)
- 作用: `openAIWSConnPool` 的内部方法 `SnapshotTransportMetrics`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `OpenAIWSTransportMetricsSnapshot`

### `func (p *openAIWSConnPool) setClientDialerForTest(dialer openAIWSClientDialer)`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:604)
- 作用: `openAIWSConnPool` 的内部方法 `setClientDialerForTest`，用于处理该服务职责范围内的子流程。

参数:
- `dialer` (`openAIWSClientDialer`): 参数 `dialer`，类型 `openAIWSClientDialer`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (p *openAIWSConnPool) Close()`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:612)
- 作用: Close 停止后台 worker 并关闭所有空闲连接，应在优雅关闭时调用。
- 源码注释: Close 停止后台 worker 并关闭所有空闲连接，应在优雅关闭时调用。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (p *openAIWSConnPool) startBackgroundWorkers()`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:639)
- 作用: `openAIWSConnPool` 的内部方法 `startBackgroundWorkers`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (p *openAIWSConnPool) runBackgroundPingWorker()`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:659)
- 作用: `openAIWSConnPool` 的内部方法 `runBackgroundPingWorker`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (p *openAIWSConnPool) runBackgroundPingSweep()`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:675)
- 作用: `openAIWSConnPool` 的内部方法 `runBackgroundPingSweep`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (p *openAIWSConnPool) snapshotIdleConnsForPing() []openAIWSIdlePingCandidate`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:697)
- 作用: `openAIWSConnPool` 的内部方法 `snapshotIdleConnsForPing`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `[]openAIWSIdlePingCandidate`

### `func (p *openAIWSConnPool) runBackgroundCleanupWorker()`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:727)
- 作用: `openAIWSConnPool` 的内部方法 `runBackgroundCleanupWorker`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (p *openAIWSConnPool) runBackgroundCleanupSweep(now time.Time)`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:743)
- 作用: `openAIWSConnPool` 的内部方法 `runBackgroundCleanupSweep`，用于处理该服务职责范围内的子流程。

参数:
- `now` (`time.Time`): 当前时间。
返回值:
- 无返回值。

### `func (p *openAIWSConnPool) Acquire(ctx context.Context, req openAIWSAcquireRequest) (*openAIWSConnLease, error)`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:774)
- 作用: `openAIWSConnPool` 的内部方法 `Acquire`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`openAIWSAcquireRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*openAIWSConnLease`
- `error`

### `func (p *openAIWSConnPool) acquire(ctx context.Context, req openAIWSAcquireRequest, retry int) (*openAIWSConnLease, error)`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:781)
- 作用: `openAIWSConnPool` 的内部方法 `acquire`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`openAIWSAcquireRequest`): 请求参数对象，聚合当前操作所需的输入字段。
- `retry` (`int`): 参数 `retry`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*openAIWSConnLease`
- `error`

### `func (p *openAIWSConnPool) recordConnPickDuration(duration time.Duration)`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1065)
- 作用: `openAIWSConnPool` 的内部方法 `recordConnPickDuration`，用于处理该服务职责范围内的子流程。

参数:
- `duration` (`time.Duration`): 参数 `duration`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (p *openAIWSConnPool) pickOldestIdleConnLocked(ap *openAIWSAccountPool) *openAIWSConn`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1076)
- 作用: `openAIWSConnPool` 的内部方法 `pickOldestIdleConnLocked`，用于处理该服务职责范围内的子流程。

参数:
- `ap` (`*openAIWSAccountPool`): 参数 `ap`，类型 `*openAIWSAccountPool`，具体语义需要结合调用上下文。
返回值:
- `*openAIWSConn`

### `func (p *openAIWSConnPool) getOrCreateAccountPool(accountID int64) *openAIWSAccountPool`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1092)
- 作用: `openAIWSConnPool` 的内部方法 `getOrCreateAccountPool`，用于处理该服务职责范围内的子流程。

参数:
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `*openAIWSAccountPool`

### `func (p *openAIWSConnPool) ensureAccountPoolLocked(accountID int64) *openAIWSAccountPool`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1113)
- 作用: ensureAccountPoolLocked 兼容旧调用。
- 源码注释: ensureAccountPoolLocked 兼容旧调用。

参数:
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `*openAIWSAccountPool`

### `func (p *openAIWSConnPool) getAccountPool(accountID int64) (*openAIWSAccountPool, bool)`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1117)
- 作用: `openAIWSConnPool` 的内部方法 `getAccountPool`，用于处理该服务职责范围内的子流程。

参数:
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `*openAIWSAccountPool`
- `bool`

### `func (p *openAIWSConnPool) isConnPinnedLocked(ap *openAIWSAccountPool, connID string) bool`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1129)
- 作用: `openAIWSConnPool` 的内部方法 `isConnPinnedLocked`，用于处理该服务职责范围内的子流程。

参数:
- `ap` (`*openAIWSAccountPool`): 参数 `ap`，类型 `*openAIWSAccountPool`，具体语义需要结合调用上下文。
- `connID` (`string`): `connID` 对应的业务 ID。
返回值:
- `bool`

### `func (p *openAIWSConnPool) cleanupAccountLocked(ap *openAIWSAccountPool, now time.Time, maxConns int) []*openAIWSConn`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1136)
- 作用: `openAIWSConnPool` 的内部方法 `cleanupAccountLocked`，用于处理该服务职责范围内的子流程。

参数:
- `ap` (`*openAIWSAccountPool`): 参数 `ap`，类型 `*openAIWSAccountPool`，具体语义需要结合调用上下文。
- `now` (`time.Time`): 当前时间。
- `maxConns` (`int`): 参数 `maxConns`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `[]*openAIWSConn`

### `func (p *openAIWSConnPool) pickLeastBusyConnLocked(ap *openAIWSAccountPool, preferredConnID string) *openAIWSConn`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1219)
- 作用: `openAIWSConnPool` 的内部方法 `pickLeastBusyConnLocked`，用于处理该服务职责范围内的子流程。

参数:
- `ap` (`*openAIWSAccountPool`): 参数 `ap`，类型 `*openAIWSAccountPool`，具体语义需要结合调用上下文。
- `preferredConnID` (`string`): `preferredConnID` 对应的业务 ID。
返回值:
- `*openAIWSConn`

### `func (p *openAIWSConnPool) AccountPoolLoad(accountID int64) (inflight int, waiters int, conns int)`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1266)
- 作用: AccountPoolLoad 返回指定账号连接池的并发与排队快照。
- 源码注释: AccountPoolLoad 返回指定账号连接池的并发与排队快照。

参数:
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `inflight int`
- `waiters int`
- `conns int`

### `func (p *openAIWSConnPool) ensureTargetIdleAsync(accountID int64)`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1280)
- 作用: `openAIWSConnPool` 的内部方法 `ensureTargetIdleAsync`，用于处理该服务职责范围内的子流程。

参数:
- `accountID` (`int64`): 目标账号 ID。
返回值:
- 无返回值。

### `func (p *openAIWSConnPool) targetConnCountLocked(ap *openAIWSAccountPool, maxConns int) int`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1330)
- 作用: `openAIWSConnPool` 的内部方法 `targetConnCountLocked`，用于处理该服务职责范围内的子流程。

参数:
- `ap` (`*openAIWSAccountPool`): 参数 `ap`，类型 `*openAIWSAccountPool`，具体语义需要结合调用上下文。
- `maxConns` (`int`): 参数 `maxConns`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `int`

### `func (p *openAIWSConnPool) prewarmConns(accountID int64, req openAIWSAcquireRequest, total int)`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1370)
- 作用: `openAIWSConnPool` 的内部方法 `prewarmConns`，用于处理该服务职责范围内的子流程。

参数:
- `accountID` (`int64`): 目标账号 ID。
- `req` (`openAIWSAcquireRequest`): 请求参数对象，聚合当前操作所需的输入字段。
- `total` (`int`): 参数 `total`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (p *openAIWSConnPool) evictConn(accountID int64, connID string)`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1413)
- 作用: `openAIWSConnPool` 的内部方法 `evictConn`，用于处理该服务职责范围内的子流程。

参数:
- `accountID` (`int64`): 目标账号 ID。
- `connID` (`string`): `connID` 对应的业务 ID。
返回值:
- 无返回值。

### `func (p *openAIWSConnPool) PinConn(accountID int64, connID string) bool`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1435)
- 作用: `openAIWSConnPool` 的内部方法 `PinConn`，用于处理该服务职责范围内的子流程。

参数:
- `accountID` (`int64`): 目标账号 ID。
- `connID` (`string`): `connID` 对应的业务 ID。
返回值:
- `bool`

### `func (p *openAIWSConnPool) UnpinConn(accountID int64, connID string)`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1459)
- 作用: `openAIWSConnPool` 的内部方法 `UnpinConn`，用于处理该服务职责范围内的子流程。

参数:
- `accountID` (`int64`): 目标账号 ID。
- `connID` (`string`): `connID` 对应的业务 ID。
返回值:
- 无返回值。

### `func (p *openAIWSConnPool) dialConn(ctx context.Context, req openAIWSAcquireRequest) (*openAIWSConn, error)`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1484)
- 作用: `openAIWSConnPool` 的内部方法 `dialConn`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`openAIWSAcquireRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*openAIWSConn`
- `error`

### `func (p *openAIWSConnPool) nextConnID(accountID int64) string`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1507)
- 作用: `openAIWSConnPool` 的内部方法 `nextConnID`，用于处理该服务职责范围内的子流程。

参数:
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `string`

### `func (p *openAIWSConnPool) shouldHealthCheckConn(conn *openAIWSConn) bool`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1517)
- 作用: `openAIWSConnPool` 的内部方法 `shouldHealthCheckConn`，用于处理该服务职责范围内的子流程。

参数:
- `conn` (`*openAIWSConn`): 参数 `conn`，类型 `*openAIWSConn`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (p *openAIWSConnPool) maxConnsHardCap() int`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1524)
- 作用: `openAIWSConnPool` 的内部方法 `maxConnsHardCap`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `int`

### `func (p *openAIWSConnPool) dynamicMaxConnsEnabled() bool`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1531)
- 作用: `openAIWSConnPool` 的内部方法 `dynamicMaxConnsEnabled`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (p *openAIWSConnPool) modeRouterV2Enabled() bool`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1538)
- 作用: `openAIWSConnPool` 的内部方法 `modeRouterV2Enabled`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (p *openAIWSConnPool) maxConnsFactorByAccount(account *Account) float64`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1545)
- 作用: `openAIWSConnPool` 的内部方法 `maxConnsFactorByAccount`，用于处理该服务职责范围内的子流程。

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `float64`

### `func (p *openAIWSConnPool) effectiveMaxConnsByAccount(account *Account) int`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1562)
- 作用: `openAIWSConnPool` 的内部方法 `effectiveMaxConnsByAccount`，用于处理该服务职责范围内的子流程。

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `int`

### `func (p *openAIWSConnPool) minIdlePerAccount() int`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1597)
- 作用: `openAIWSConnPool` 的内部方法 `minIdlePerAccount`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `int`

### `func (p *openAIWSConnPool) maxIdlePerAccount() int`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1604)
- 作用: `openAIWSConnPool` 的内部方法 `maxIdlePerAccount`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `int`

### `func (p *openAIWSConnPool) maxConnAge() time.Duration`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1611)
- 作用: `openAIWSConnPool` 的内部方法 `maxConnAge`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Duration`

### `func (p *openAIWSConnPool) queueLimitPerConn() int`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1615)
- 作用: `openAIWSConnPool` 的内部方法 `queueLimitPerConn`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `int`

### `func (p *openAIWSConnPool) targetUtilization() float64`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1622)
- 作用: `openAIWSConnPool` 的内部方法 `targetUtilization`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `float64`

### `func (p *openAIWSConnPool) prewarmCooldown() time.Duration`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1632)
- 作用: `openAIWSConnPool` 的内部方法 `prewarmCooldown`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Duration`

### `func (p *openAIWSConnPool) shouldSuppressPrewarmLocked(ap *openAIWSAccountPool, now time.Time) bool`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1639)
- 作用: `openAIWSConnPool` 的内部方法 `shouldSuppressPrewarmLocked`，用于处理该服务职责范围内的子流程。

参数:
- `ap` (`*openAIWSAccountPool`): 参数 `ap`，类型 `*openAIWSAccountPool`，具体语义需要结合调用上下文。
- `now` (`time.Time`): 当前时间。
返回值:
- `bool`

### `func (p *openAIWSConnPool) dialTimeout() time.Duration`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1658)
- 作用: `openAIWSConnPool` 的内部方法 `dialTimeout`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Duration`

## `openAIWSDialError`

### `func (e *openAIWSDialError) Error() string`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:45)
- 作用: `openAIWSDialError` 的内部方法 `Error`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

### `func (e *openAIWSDialError) Unwrap() error`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:55)
- 作用: `openAIWSDialError` 的内部方法 `Unwrap`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `error`

## `openAIWSFallbackError`

### `func (e *openAIWSFallbackError) Error() string`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:77)
- 作用: `openAIWSFallbackError` 的内部方法 `Error`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

### `func (e *openAIWSFallbackError) Unwrap() error`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:87)
- 作用: `openAIWSFallbackError` 的内部方法 `Unwrap`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `error`

## `openAIWSIngressTurnError`

### `func (e *openAIWSIngressTurnError) Error() string`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:111)
- 作用: `openAIWSIngressTurnError` 的内部方法 `Error`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

### `func (e *openAIWSIngressTurnError) Unwrap() error`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:121)
- 作用: `openAIWSIngressTurnError` 的内部方法 `Unwrap`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `error`

## `openAIWSPassthroughUsageMeta`

### `func (m *openAIWSPassthroughUsageMeta) initFromFirstFrame(policyOutput []byte)`

- 定义位置: [backend/internal/service/openai_ws_v2_passthrough_adapter.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_v2_passthrough_adapter.go:145)
- 作用: `openAIWSPassthroughUsageMeta` 的内部方法 `initFromFirstFrame`，用于处理该服务职责范围内的子流程。

参数:
- `policyOutput` (`[]byte`): 字节数据 `policyOutput`，通常是原始报文、二进制内容或序列化结果。
返回值:
- 无返回值。

### `func (m *openAIWSPassthroughUsageMeta) updateSessionRequestModel(payload []byte)`

- 定义位置: [backend/internal/service/openai_ws_v2_passthrough_adapter.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_v2_passthrough_adapter.go:153)
- 作用: `openAIWSPassthroughUsageMeta` 的内部方法 `updateSessionRequestModel`，用于处理该服务职责范围内的子流程。

参数:
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- 无返回值。

### `func (m *openAIWSPassthroughUsageMeta) requestModelForFrame(payload []byte) string`

- 定义位置: [backend/internal/service/openai_ws_v2_passthrough_adapter.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_v2_passthrough_adapter.go:162)
- 作用: `openAIWSPassthroughUsageMeta` 的内部方法 `requestModelForFrame`，用于处理该服务职责范围内的子流程。

参数:
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `string`

### `func (m *openAIWSPassthroughUsageMeta) updateFromResponseCreate(policyOutput []byte, requestModelForFrame string)`

- 定义位置: [backend/internal/service/openai_ws_v2_passthrough_adapter.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_v2_passthrough_adapter.go:172)
- 作用: `openAIWSPassthroughUsageMeta` 的内部方法 `updateFromResponseCreate`，用于处理该服务职责范围内的子流程。

参数:
- `policyOutput` (`[]byte`): 字节数据 `policyOutput`，通常是原始报文、二进制内容或序列化结果。
- `requestModelForFrame` (`string`): 参数 `requestModelForFrame`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

## `openAIWSPolicyEnforcingFrameConn`

### `func (c *openAIWSPolicyEnforcingFrameConn) ReadFrame(ctx context.Context) (coderws.MessageType, []byte, error)`

- 定义位置: [backend/internal/service/openai_ws_v2_passthrough_adapter.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_v2_passthrough_adapter.go:41)
- 作用: `openAIWSPolicyEnforcingFrameConn` 的内部方法 `ReadFrame`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `coderws.MessageType`
- `[]byte`
- `error`

### `func (c *openAIWSPolicyEnforcingFrameConn) WriteFrame(ctx context.Context, msgType coderws.MessageType, payload []byte) error`

- 定义位置: [backend/internal/service/openai_ws_v2_passthrough_adapter.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_v2_passthrough_adapter.go:65)
- 作用: `openAIWSPolicyEnforcingFrameConn` 的内部方法 `WriteFrame`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `msgType` (`coderws.MessageType`): 参数 `msgType`，类型 `coderws.MessageType`，具体语义需要结合调用上下文。
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `error`

### `func (c *openAIWSPolicyEnforcingFrameConn) Close() error`

- 定义位置: [backend/internal/service/openai_ws_v2_passthrough_adapter.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_v2_passthrough_adapter.go:72)
- 作用: `openAIWSPolicyEnforcingFrameConn` 的内部方法 `Close`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `error`

## `opsCleanupDeletedCounts`

### `func (c opsCleanupDeletedCounts) String() string`

- 定义位置: [backend/internal/service/ops_cleanup_executor.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_cleanup_executor.go:38)
- 作用: `opsCleanupDeletedCounts` 的内部方法 `String`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

## `postUsageBillingParams`

### `func (p *postUsageBillingParams) shouldDeductAPIKeyQuota() bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:7917)
- 作用: `postUsageBillingParams` 的内部方法 `shouldDeductAPIKeyQuota`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (p *postUsageBillingParams) shouldUpdateRateLimits() bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:7921)
- 作用: `postUsageBillingParams` 的内部方法 `shouldUpdateRateLimits`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (p *postUsageBillingParams) shouldUpdateAccountQuota() bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:7925)
- 作用: `postUsageBillingParams` 的内部方法 `shouldUpdateAccountQuota`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

## `quotaDim`

### `func (d quotaDim) resolvedThreshold() float64`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:146)
- 作用: resolvedThreshold converts the user-facing "remaining" threshold into a usage-based trigger point. The threshold represents how much quota REMAINS when the alert fires: - Fixed ($): threshold=400, limit=1000 → fires when usage reaches 600 (remaining drops to 400) - Percentage (%): threshold=30, limit=1000 → fires when usage reaches 700 (remaining drops to 30%)
- 源码注释: resolvedThreshold converts the user-facing "remaining" threshold into a usage-based trigger point. The threshold represents how much quota REMAINS when the alert fires: - Fixed ($): threshold=400, limit=1000 → fires when usage reaches 600 (remaining drops to 400) - Percentage (%): threshold=30, limit=1000 → fires when usage reaches 700 (remaining drops to 30%)

参数:
- 无参数。
返回值:
- `float64`

## `slidingWindowLimiter`

### `func (l *slidingWindowLimiter) SetLimit(limit int)`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:938)
- 作用: `slidingWindowLimiter` 的内部方法 `SetLimit`，用于处理该服务职责范围内的子流程。

参数:
- `limit` (`int`): 参数 `limit`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (l *slidingWindowLimiter) Allow(now time.Time) bool`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:944)
- 作用: `slidingWindowLimiter` 的内部方法 `Allow`，用于处理该服务职责范围内的子流程。

参数:
- `now` (`time.Time`): 当前时间。
返回值:
- `bool`

## `userGroupRateResolver`

### `func (r *userGroupRateResolver) Resolve(ctx context.Context, userID, groupID int64, groupDefaultMultiplier float64) float64`

- 定义位置: [backend/internal/service/user_group_rate_resolver.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_group_rate_resolver.go:44)
- 作用: 解析并确定 `` 的最终值或策略。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `groupID` (`int64`): 目标分组 ID。
- `groupDefaultMultiplier` (`float64`): 参数 `groupDefaultMultiplier`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `float64`

## `visibleMethodLoadBalancer`

### `func (lb *visibleMethodLoadBalancer) GetInstanceConfig(ctx context.Context, instanceID int64) (map[string]string, error)`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:193)
- 作用: 获取 `InstanceConfig` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `instanceID` (`int64`): `instanceID` 对应的业务 ID。
返回值:
- `map[string]string`
- `error`

### `func (lb *visibleMethodLoadBalancer) SelectInstance(ctx context.Context, providerKey string, paymentType payment.PaymentType, strategy payment.Strategy, orderAmount float64) (*payment.InstanceSelection, error)`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:197)
- 作用: 选择最合适的 `Instance` 候选对象或路径。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `providerKey` (`string`): 参数 `providerKey`，类型 `string`，具体语义需要结合调用上下文。
- `paymentType` (`payment.PaymentType`): 参数 `paymentType`，类型 `payment.PaymentType`，具体语义需要结合调用上下文。
- `strategy` (`payment.Strategy`): 参数 `strategy`，类型 `payment.Strategy`，具体语义需要结合调用上下文。
- `orderAmount` (`float64`): 参数 `orderAmount`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `*payment.InstanceSelection`
- `error`

