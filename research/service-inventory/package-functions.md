# service 包级函数清单

共 1622 个包级函数（不含带 receiver 的方法，不含测试）。

## backend/internal/service/account.go

### `func parseTempUnschedString(value any) string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:327)
- 作用: 处理 `parseTempUnschedString` 相关的内部逻辑。

参数:
- `value` (`any`): 待写入、待解析或待比较的值。
返回值:
- `string`

### `func parseTempUnschedStrings(value any) []string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:335)
- 作用: 处理 `parseTempUnschedStrings` 相关的内部逻辑。

参数:
- `value` (`any`): 待写入、待解析或待比较的值。
返回值:
- `[]string`

### `func normalizeAccountNotes(value *string) *string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:365)
- 作用: 处理 `normalizeAccountNotes` 相关的内部逻辑。

参数:
- `value` (`*string`): 待写入、待解析或待比较的值。
返回值:
- `*string`

### `func parseTempUnschedInt(value any) int`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:376)
- 作用: 处理 `parseTempUnschedInt` 相关的内部逻辑。

参数:
- `value` (`any`): 待写入、待解析或待比较的值。
返回值:
- `int`

### `func normalizeOpenAICompactMode(mode string) string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:405)
- 作用: 处理 `normalizeOpenAICompactMode` 相关的内部逻辑。

参数:
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func stringMappingFromRaw(raw any) map[string]string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:416)
- 作用: 处理 `stringMappingFromRaw` 相关的内部逻辑。

参数:
- `raw` (`any`): 未经处理的原始输入字符串或字节数据。
返回值:
- `map[string]string`

### `func mapPtr(m map[string]any) uintptr`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:520)
- 作用: 处理 `mapPtr` 相关的内部逻辑。

参数:
- `m` (`map[string]any`): 参数 `m`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `uintptr`

### `func modelMappingSignature(rawMapping map[string]any) uint64`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:527)
- 作用: 处理 `modelMappingSignature` 相关的内部逻辑。

参数:
- `rawMapping` (`map[string]any`): 参数 `rawMapping`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `uint64`

### `func ensureAntigravityDefaultPassthrough(mapping map[string]string, model string)`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:551)
- 作用: 处理 `ensureAntigravityDefaultPassthrough` 相关的内部逻辑。

参数:
- `mapping` (`map[string]string`): 参数 `mapping`，类型 `map[string]string`，具体语义需要结合调用上下文。
- `model` (`string`): 模型名称。
返回值:
- 无返回值。

### `func ensureAntigravityDefaultPassthroughs(mapping map[string]string, models []string)`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:566)
- 作用: 处理 `ensureAntigravityDefaultPassthroughs` 相关的内部逻辑。

参数:
- `mapping` (`map[string]string`): 参数 `mapping`，类型 `map[string]string`，具体语义需要结合调用上下文。
- `models` (`[]string`): 参数 `models`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func normalizeRequestedModelForLookup(platform, requestedModel string) string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:572)
- 作用: 处理 `normalizeRequestedModelForLookup` 相关的内部逻辑。

参数:
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `string`

### `func mappingSupportsRequestedModel(mapping map[string]string, requestedModel string) bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:586)
- 作用: 处理 `mappingSupportsRequestedModel` 相关的内部逻辑。

参数:
- `mapping` (`map[string]string`): 参数 `mapping`，类型 `map[string]string`，具体语义需要结合调用上下文。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `bool`

### `func resolveRequestedModelInMapping(mapping map[string]string, requestedModel string) (mappedModel string, matched bool)`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:601)
- 作用: 处理 `resolveRequestedModelInMapping` 相关的内部逻辑。

参数:
- `mapping` (`map[string]string`): 参数 `mapping`，类型 `map[string]string`，具体语义需要结合调用上下文。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `mappedModel string`
- `matched bool`

### `func matchAntigravityWildcard(pattern, str string) bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:779)
- 作用: matchAntigravityWildcard 通配符匹配（仅支持末尾 *） 用于 model_mapping 的通配符匹配
- 源码注释: matchAntigravityWildcard 通配符匹配（仅支持末尾 *） 用于 model_mapping 的通配符匹配

参数:
- `pattern` (`string`): 参数 `pattern`，类型 `string`，具体语义需要结合调用上下文。
- `str` (`string`): 参数 `str`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func matchWildcard(pattern, str string) bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:789)
- 作用: matchWildcard 通用通配符匹配（仅支持末尾 *） 复用 Antigravity 的通配符逻辑，供其他平台使用
- 源码注释: matchWildcard 通用通配符匹配（仅支持末尾 *） 复用 Antigravity 的通配符逻辑，供其他平台使用

参数:
- `pattern` (`string`): 参数 `pattern`，类型 `string`，具体语义需要结合调用上下文。
- `str` (`string`): 参数 `str`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func matchWildcardMappingResult(mapping map[string]string, requestedModel string) (string, bool)`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:793)
- 作用: 处理 `matchWildcardMappingResult` 相关的内部逻辑。

参数:
- `mapping` (`map[string]string`): 参数 `mapping`，类型 `map[string]string`，具体语义需要结合调用上下文。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `string`
- `bool`

### `func parsePoolModeRetryCount(value any) int`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:873)
- 作用: 处理 `parsePoolModeRetryCount` 相关的内部逻辑。

参数:
- `value` (`any`): 待写入、待解析或待比较的值。
返回值:
- `int`

### `func isPoolModeRetryableStatus(statusCode int) bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:894)
- 作用: isPoolModeRetryableStatus 池模式下应触发同账号重试的状态码
- 源码注释: isPoolModeRetryableStatus 池模式下应触发同账号重试的状态码

参数:
- `statusCode` (`int`): HTTP 状态码或上游错误码。
返回值:
- `bool`

### `func normalizeOpenAIWSIngressMode(mode string) string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1185)
- 作用: 处理 `normalizeOpenAIWSIngressMode` 相关的内部逻辑。

参数:
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func normalizeOpenAIWSIngressDefaultMode(mode string) string`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1202)
- 作用: 处理 `normalizeOpenAIWSIngressDefaultMode` 相关的内部逻辑。

参数:
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func nextFixedDailyReset(hour int, tz *time.Location, after time.Time) time.Time`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1731)
- 作用: nextFixedDailyReset 计算在 after 之后的下一个每日固定重置时间点
- 源码注释: nextFixedDailyReset 计算在 after 之后的下一个每日固定重置时间点

参数:
- `hour` (`int`): 参数 `hour`，类型 `int`，具体语义需要结合调用上下文。
- `tz` (`*time.Location`): 参数 `tz`，类型 `*time.Location`，具体语义需要结合调用上下文。
- `after` (`time.Time`): 时间参数 `after`。
返回值:
- `time.Time`

### `func lastFixedDailyReset(hour int, tz *time.Location, now time.Time) time.Time`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1741)
- 作用: lastFixedDailyReset 计算 now 之前最近一次的每日固定重置时间点
- 源码注释: lastFixedDailyReset 计算 now 之前最近一次的每日固定重置时间点

参数:
- `hour` (`int`): 参数 `hour`，类型 `int`，具体语义需要结合调用上下文。
- `tz` (`*time.Location`): 参数 `tz`，类型 `*time.Location`，具体语义需要结合调用上下文。
- `now` (`time.Time`): 当前时间。
返回值:
- `time.Time`

### `func nextFixedWeeklyReset(day, hour int, tz *time.Location, after time.Time) time.Time`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1752)
- 作用: nextFixedWeeklyReset 计算在 after 之后的下一个每周固定重置时间点 day: 0=Sunday, 1=Monday, ..., 6=Saturday
- 源码注释: nextFixedWeeklyReset 计算在 after 之后的下一个每周固定重置时间点 day: 0=Sunday, 1=Monday, ..., 6=Saturday

参数:
- `day` (`int`): 参数 `day`，类型 `int`，具体语义需要结合调用上下文。
- `hour` (`int`): 参数 `hour`，类型 `int`，具体语义需要结合调用上下文。
- `tz` (`*time.Location`): 参数 `tz`，类型 `*time.Location`，具体语义需要结合调用上下文。
- `after` (`time.Time`): 时间参数 `after`。
返回值:
- `time.Time`

### `func lastFixedWeeklyReset(day, hour int, tz *time.Location, now time.Time) time.Time`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1765)
- 作用: lastFixedWeeklyReset 计算 now 之前最近一次的每周固定重置时间点
- 源码注释: lastFixedWeeklyReset 计算 now 之前最近一次的每周固定重置时间点

参数:
- `day` (`int`): 参数 `day`，类型 `int`，具体语义需要结合调用上下文。
- `hour` (`int`): 参数 `hour`，类型 `int`，具体语义需要结合调用上下文。
- `tz` (`*time.Location`): 参数 `tz`，类型 `*time.Location`，具体语义需要结合调用上下文。
- `now` (`time.Time`): 当前时间。
返回值:
- `time.Time`

### `func ComputeQuotaResetAt(extra map[string]any)`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1805)
- 作用: ComputeQuotaResetAt 根据当前配置计算并填充 extra 中的 quota_daily_reset_at / quota_weekly_reset_at 在保存账号配置时调用
- 源码注释: ComputeQuotaResetAt 根据当前配置计算并填充 extra 中的 quota_daily_reset_at / quota_weekly_reset_at 在保存账号配置时调用

参数:
- `extra` (`map[string]any`): 参数 `extra`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func ValidateQuotaResetConfig(extra map[string]any) error`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1849)
- 作用: ValidateQuotaResetConfig 校验配额固定重置时间配置的合法性
- 源码注释: ValidateQuotaResetConfig 校验配额固定重置时间配置的合法性

参数:
- `extra` (`map[string]any`): 参数 `extra`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func isPeriodExpired(periodStart time.Time, dur time.Duration) bool`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1901)
- 作用: isPeriodExpired 检查指定周期（自 periodStart 起经过 dur）是否已过期
- 源码注释: isPeriodExpired 检查指定周期（自 periodStart 起经过 dur）是否已过期

参数:
- `periodStart` (`time.Time`): 时间参数 `periodStart`。
- `dur` (`time.Duration`): 参数 `dur`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func parseExtraFloat64(value any) float64`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:2154)
- 作用: parseExtraFloat64 从 extra 字段解析 float64 值
- 源码注释: parseExtraFloat64 从 extra 字段解析 float64 值

参数:
- `value` (`any`): 待写入、待解析或待比较的值。
返回值:
- `float64`

### `func ParseExtraInt(value any) int`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:2179)
- 作用: parseExtraInt 从 extra 字段解析 int 值 ParseExtraInt 从 extra 字段的 any 值解析为 int。 支持 int, int64, float64, json.Number, string 类型，无法解析时返回 0。
- 源码注释: parseExtraInt 从 extra 字段解析 int 值 ParseExtraInt 从 extra 字段的 any 值解析为 int。 支持 int, int64, float64, json.Number, string 类型，无法解析时返回 0。

参数:
- `value` (`any`): 待写入、待解析或待比较的值。
返回值:
- `int`

### `func parseExtraInt(value any) int`

- 定义位置: [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:2183)
- 作用: 处理 `parseExtraInt` 相关的内部逻辑。

参数:
- `value` (`any`): 待写入、待解析或待比较的值。
返回值:
- `int`

## backend/internal/service/account_credentials_persistence.go

### `func persistAccountCredentials(ctx context.Context, repo AccountRepository, account *Account, credentials map[string]any) error`

- 定义位置: [backend/internal/service/account_credentials_persistence.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_credentials_persistence.go:9)
- 作用: 处理 `persistAccountCredentials` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `repo` (`AccountRepository`): 参数 `repo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `account` (`*Account`): 账号对象。
- `credentials` (`map[string]any`): 参数 `credentials`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func cloneCredentials(in map[string]any) map[string]any`

- 定义位置: [backend/internal/service/account_credentials_persistence.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_credentials_persistence.go:21)
- 作用: 处理 `cloneCredentials` 相关的内部逻辑。

参数:
- `in` (`map[string]any`): 参数 `in`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `map[string]any`

## backend/internal/service/account_expiry_service.go

### `func NewAccountExpiryService(accountRepo AccountRepository, interval time.Duration) *AccountExpiryService`

- 定义位置: [backend/internal/service/account_expiry_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_expiry_service.go:19)
- 作用: 构造 `AccountExpiryService` 实例。

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `interval` (`time.Duration`): 参数 `interval`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `*AccountExpiryService`

## backend/internal/service/account_service.go

### `func NewAccountService(accountRepo AccountRepository, groupRepo GroupRepository) *AccountService`

- 定义位置: [backend/internal/service/account_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_service.go:136)
- 作用: NewAccountService 创建账号服务实例
- 源码注释: NewAccountService 创建账号服务实例

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
返回值:
- `*AccountService`

## backend/internal/service/account_stats_pricing.go

### `func resolveAccountStatsCost(ctx context.Context, channelService *ChannelService, billingService *BillingService, accountID int64, groupID int64, upstreamModel string, tokens UsageTokens, requestCount int, totalCost float64) *float64`

- 定义位置: [backend/internal/service/account_stats_pricing.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_stats_pricing.go:19)
- 作用: resolveAccountStatsCost 计算账号统计定价费用。 返回 nil 表示不覆盖，使用默认公式（total_cost × account_rate_multiplier）。 优先级（先命中为准）： 1. 自定义规则（始终尝试，不依赖 ApplyPricingToAccountStats 开关） 2. ApplyPricingToAccountStats 启用时，直接使用本次请求的客户计费（倍率前的 totalCost） 3. 模型定价文件（LiteLLM）中上游模型的默认价格 4. nil → 走默认公式（total_cost × account_rate_multiplier） upstreamModel 是最终发往上游的模型 ID。 totalCost 是本次请求的客户计费（倍率前），用于优先级 2。
- 源码注释: resolveAccountStatsCost 计算账号统计定价费用。 返回 nil 表示不覆盖，使用默认公式（total_cost × account_rate_multiplier）。 优先级（先命中为准）： 1. 自定义规则（始终尝试，不依赖 ApplyPricingToAccountStats 开关） 2. ApplyPricingToAccountStats 启用时，直接使用本次请求的客户计费（倍率前的 totalCost） 3. 模型定价文件（LiteLLM）中上游模型的默认价格 4. nil → 走默认公式（total_cost × account_rate_multiplier） upstreamModel 是最终发往上游的模型 ID。 totalCost 是本次请求的客户计费（倍率前），用于优先级 2。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `channelService` (`*ChannelService`): 参数 `channelService`，类型 `*ChannelService`，具体语义需要结合调用上下文。
- `billingService` (`*BillingService`): 参数 `billingService`，类型 `*BillingService`，具体语义需要结合调用上下文。
- `accountID` (`int64`): 目标账号 ID。
- `groupID` (`int64`): 目标分组 ID。
- `upstreamModel` (`string`): 参数 `upstreamModel`，类型 `string`，具体语义需要结合调用上下文。
- `tokens` (`UsageTokens`): 参数 `tokens`，类型 `UsageTokens`，具体语义需要结合调用上下文。
- `requestCount` (`int`): 参数 `requestCount`，类型 `int`，具体语义需要结合调用上下文。
- `totalCost` (`float64`): 参数 `totalCost`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `*float64`

### `func tryModelFilePricing(billingService *BillingService, model string, tokens UsageTokens) *float64`

- 定义位置: [backend/internal/service/account_stats_pricing.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_stats_pricing.go:63)
- 作用: tryModelFilePricing 使用模型定价文件（LiteLLM/fallback）中的标准价格计算费用。
- 源码注释: tryModelFilePricing 使用模型定价文件（LiteLLM/fallback）中的标准价格计算费用。

参数:
- `billingService` (`*BillingService`): 参数 `billingService`，类型 `*BillingService`，具体语义需要结合调用上下文。
- `model` (`string`): 模型名称。
- `tokens` (`UsageTokens`): 参数 `tokens`，类型 `UsageTokens`，具体语义需要结合调用上下文。
返回值:
- `*float64`

### `func tryCustomRules(channel *Channel, accountID, groupID int64, platform, model string, tokens UsageTokens, requestCount int) *float64`

- 定义位置: [backend/internal/service/account_stats_pricing.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_stats_pricing.go:80)
- 作用: tryCustomRules 遍历自定义规则，按数组顺序先命中为准。
- 源码注释: tryCustomRules 遍历自定义规则，按数组顺序先命中为准。

参数:
- `channel` (`*Channel`): 参数 `channel`，类型 `*Channel`，具体语义需要结合调用上下文。
- `accountID` (`int64`): 目标账号 ID。
- `groupID` (`int64`): 目标分组 ID。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `model` (`string`): 模型名称。
- `tokens` (`UsageTokens`): 参数 `tokens`，类型 `UsageTokens`，具体语义需要结合调用上下文。
- `requestCount` (`int`): 参数 `requestCount`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*float64`

### `func matchAccountStatsRule(rule *AccountStatsPricingRule, accountID, groupID int64) bool`

- 定义位置: [backend/internal/service/account_stats_pricing.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_stats_pricing.go:101)
- 作用: matchAccountStatsRule 检查规则是否匹配指定的 accountID 和 groupID。 匹配条件：accountID ∈ rule.AccountIDs 或 groupID ∈ rule.GroupIDs。 如果规则的 AccountIDs 和 GroupIDs 都为空，视为不匹配。
- 源码注释: matchAccountStatsRule 检查规则是否匹配指定的 accountID 和 groupID。 匹配条件：accountID ∈ rule.AccountIDs 或 groupID ∈ rule.GroupIDs。 如果规则的 AccountIDs 和 GroupIDs 都为空，视为不匹配。

参数:
- `rule` (`*AccountStatsPricingRule`): 参数 `rule`，类型 `*AccountStatsPricingRule`，具体语义需要结合调用上下文。
- `accountID` (`int64`): 目标账号 ID。
- `groupID` (`int64`): 目标分组 ID。
返回值:
- `bool`

### `func findPricingForModel(pricingList []ChannelModelPricing, platform, modelLower string) *ChannelModelPricing`

- 定义位置: [backend/internal/service/account_stats_pricing.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_stats_pricing.go:120)
- 作用: findPricingForModel 在定价列表中查找匹配的模型定价。 先精确匹配，再通配符匹配（按配置顺序，先匹配先使用）。
- 源码注释: findPricingForModel 在定价列表中查找匹配的模型定价。 先精确匹配，再通配符匹配（按配置顺序，先匹配先使用）。

参数:
- `pricingList` (`[]ChannelModelPricing`): 参数 `pricingList`，类型 `[]ChannelModelPricing`，具体语义需要结合调用上下文。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `modelLower` (`string`): 参数 `modelLower`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*ChannelModelPricing`

### `func isPlatformMatch(queryPlatform, pricingPlatform string) bool`

- 定义位置: [backend/internal/service/account_stats_pricing.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_stats_pricing.go:154)
- 作用: isPlatformMatch 判断平台是否匹配（空平台视为不限平台）。
- 源码注释: isPlatformMatch 判断平台是否匹配（空平台视为不限平台）。

参数:
- `queryPlatform` (`string`): 参数 `queryPlatform`，类型 `string`，具体语义需要结合调用上下文。
- `pricingPlatform` (`string`): 参数 `pricingPlatform`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func calculateStatsCost(pricing *ChannelModelPricing, tokens UsageTokens, requestCount int) *float64`

- 定义位置: [backend/internal/service/account_stats_pricing.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_stats_pricing.go:162)
- 作用: calculateStatsCost 使用给定的定价计算费用（不含任何倍率，原始费用）。
- 源码注释: calculateStatsCost 使用给定的定价计算费用（不含任何倍率，原始费用）。

参数:
- `pricing` (`*ChannelModelPricing`): 参数 `pricing`，类型 `*ChannelModelPricing`，具体语义需要结合调用上下文。
- `tokens` (`UsageTokens`): 参数 `tokens`，类型 `UsageTokens`，具体语义需要结合调用上下文。
- `requestCount` (`int`): 参数 `requestCount`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*float64`

### `func calculatePerRequestStatsCost(pricing *ChannelModelPricing, requestCount int) *float64`

- 定义位置: [backend/internal/service/account_stats_pricing.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_stats_pricing.go:175)
- 作用: calculatePerRequestStatsCost 按次/图片计费。
- 源码注释: calculatePerRequestStatsCost 按次/图片计费。

参数:
- `pricing` (`*ChannelModelPricing`): 参数 `pricing`，类型 `*ChannelModelPricing`，具体语义需要结合调用上下文。
- `requestCount` (`int`): 参数 `requestCount`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*float64`

### `func calculateTokenStatsCost(pricing *ChannelModelPricing, tokens UsageTokens) *float64`

- 定义位置: [backend/internal/service/account_stats_pricing.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_stats_pricing.go:186)
- 作用: calculateTokenStatsCost Token 计费。 If the pricing has intervals, find the matching interval by total token count and use its prices instead of the flat pricing fields.
- 源码注释: calculateTokenStatsCost Token 计费。 If the pricing has intervals, find the matching interval by total token count and use its prices instead of the flat pricing fields.

参数:
- `pricing` (`*ChannelModelPricing`): 参数 `pricing`，类型 `*ChannelModelPricing`，具体语义需要结合调用上下文。
- `tokens` (`UsageTokens`): 参数 `tokens`，类型 `UsageTokens`，具体语义需要结合调用上下文。
返回值:
- `*float64`

### `func applyAccountStatsCost(ctx context.Context, usageLog *UsageLog, cs *ChannelService, bs *BillingService, accountID int64, groupID int64, upstreamModel, requestedModel string, tokens UsageTokens, totalCost float64)`

- 定义位置: [backend/internal/service/account_stats_pricing.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_stats_pricing.go:220)
- 作用: applyAccountStatsCost resolves the account stats cost for a usage log entry. It resolves the upstream model (falling back to the requested model) and calls the 4-level priority chain via resolveAccountStatsCost.
- 源码注释: applyAccountStatsCost resolves the account stats cost for a usage log entry. It resolves the upstream model (falling back to the requested model) and calls the 4-level priority chain via resolveAccountStatsCost.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `usageLog` (`*UsageLog`): 参数 `usageLog`，类型 `*UsageLog`，具体语义需要结合调用上下文。
- `cs` (`*ChannelService`): 参数 `cs`，类型 `*ChannelService`，具体语义需要结合调用上下文。
- `bs` (`*BillingService`): 参数 `bs`，类型 `*BillingService`，具体语义需要结合调用上下文。
- `accountID` (`int64`): 目标账号 ID。
- `groupID` (`int64`): 目标分组 ID。
- `upstreamModel` (`string`): 参数 `upstreamModel`，类型 `string`，具体语义需要结合调用上下文。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `tokens` (`UsageTokens`): 参数 `tokens`，类型 `UsageTokens`，具体语义需要结合调用上下文。
- `totalCost` (`float64`): 参数 `totalCost`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

## backend/internal/service/account_test_service.go

### `func isOpenAIImageModel(model string) bool`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:60)
- 作用: isOpenAIImageModel checks if the model is an OpenAI image generation model (e.g. gpt-image-2).
- 源码注释: isOpenAIImageModel checks if the model is an OpenAI image generation model (e.g. gpt-image-2).

参数:
- `model` (`string`): 模型名称。
返回值:
- `bool`

### `func NewAccountTestService(accountRepo AccountRepository, geminiTokenProvider *GeminiTokenProvider, claudeTokenProvider *ClaudeTokenProvider, antigravityGatewayService *AntigravityGatewayService, httpUpstream HTTPUpstream, cfg *config.Config, tlsFPProfileService *TLSFingerprintProfileService) *AccountTestService`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:76)
- 作用: NewAccountTestService creates a new AccountTestService
- 源码注释: NewAccountTestService creates a new AccountTestService

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `geminiTokenProvider` (`*GeminiTokenProvider`): 参数 `geminiTokenProvider`，类型 `*GeminiTokenProvider`，具体语义需要结合调用上下文。
- `claudeTokenProvider` (`*ClaudeTokenProvider`): 参数 `claudeTokenProvider`，类型 `*ClaudeTokenProvider`，具体语义需要结合调用上下文。
- `antigravityGatewayService` (`*AntigravityGatewayService`): 参数 `antigravityGatewayService`，类型 `*AntigravityGatewayService`，具体语义需要结合调用上下文。
- `httpUpstream` (`HTTPUpstream`): 参数 `httpUpstream`，类型 `HTTPUpstream`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `tlsFPProfileService` (`*TLSFingerprintProfileService`): 参数 `tlsFPProfileService`，类型 `*TLSFingerprintProfileService`，具体语义需要结合调用上下文。
返回值:
- `*AccountTestService`

### `func generateSessionString() (string, error)`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:117)
- 作用: generateSessionString generates a Claude Code style session string. The output format is determined by the UA version in claude.DefaultHeaders, ensuring consistency between the user_id format and the UA sent to upstream.
- 源码注释: generateSessionString generates a Claude Code style session string. The output format is determined by the UA version in claude.DefaultHeaders, ensuring consistency between the user_id format and the UA sent to upstream.

参数:
- 无参数。
返回值:
- `string`
- `error`

### `func createTestPayload(modelID string) (map[string]any, error)`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:129)
- 作用: createTestPayload creates a Claude Code style test request payload
- 源码注释: createTestPayload creates a Claude Code style test request payload

参数:
- `modelID` (`string`): `modelID` 对应的业务 ID。
返回值:
- `map[string]any`
- `error`

### `func createGeminiTestPayload(modelID string, prompt string) []byte`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:1039)
- 作用: createGeminiTestPayload creates a minimal test payload for Gemini API. Image models use the image-generation path so the frontend can preview the returned image.
- 源码注释: createGeminiTestPayload creates a minimal test payload for Gemini API. Image models use the image-generation path so the frontend can preview the returned image.

参数:
- `modelID` (`string`): `modelID` 对应的业务 ID。
- `prompt` (`string`): 参数 `prompt`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]byte`

### `func createOpenAITestPayload(modelID string, isOAuth bool) map[string]any`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:1172)
- 作用: createOpenAITestPayload creates a test payload for OpenAI Responses API
- 源码注释: createOpenAITestPayload creates a test payload for OpenAI Responses API

参数:
- `modelID` (`string`): `modelID` 对应的业务 ID。
- `isOAuth` (`bool`): 布尔控制参数 `isOAuth`，用于开关或条件判断。
返回值:
- `map[string]any`

### `func parseTestSSEOutput(body string) (responseText, errMsg string)`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:1566)
- 作用: parseTestSSEOutput extracts response text and error message from captured SSE output.
- 源码注释: parseTestSSEOutput extracts response text and error message from captured SSE output.

参数:
- `body` (`string`): 原始请求体或响应体字节内容。
返回值:
- `responseText string`
- `errMsg string`

## backend/internal/service/account_usage_service.go

### `func NewUsageCache() *UsageCache`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:127)
- 作用: NewUsageCache 创建 UsageCache 实例
- 源码注释: NewUsageCache 创建 UsageCache 实例

参数:
- 无参数。
返回值:
- `*UsageCache`

### `func NewAccountUsageService(accountRepo AccountRepository, usageLogRepo UsageLogRepository, usageFetcher ClaudeUsageFetcher, geminiQuotaService *GeminiQuotaService, antigravityQuotaFetcher *AntigravityQuotaFetcher, cache *UsageCache, identityCache IdentityCache, tlsFPProfileService *TLSFingerprintProfileService) *AccountUsageService`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:272)
- 作用: NewAccountUsageService 创建AccountUsageService实例
- 源码注释: NewAccountUsageService 创建AccountUsageService实例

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

### `func shouldRefreshOpenAICodexSnapshot(account *Account, usage *UsageInfo, now time.Time) bool`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:546)
- 作用: 处理 `shouldRefreshOpenAICodexSnapshot` 相关的内部逻辑。

参数:
- `account` (`*Account`): 账号对象。
- `usage` (`*UsageInfo`): 参数 `usage`，类型 `*UsageInfo`，具体语义需要结合调用上下文。
- `now` (`time.Time`): 当前时间。
返回值:
- `bool`

### `func isOpenAICodexSnapshotStale(account *Account, now time.Time) bool`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:562)
- 作用: 处理 `isOpenAICodexSnapshotStale` 相关的内部逻辑。

参数:
- `account` (`*Account`): 账号对象。
- `now` (`time.Time`): 当前时间。
返回值:
- `bool`

### `func extractOpenAICodexProbeUpdates(resp *http.Response) (map[string]any, error)`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:675)
- 作用: 处理 `extractOpenAICodexProbeUpdates` 相关的内部逻辑。

参数:
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
返回值:
- `map[string]any`
- `error`

### `func mergeAccountExtra(account *Account, updates map[string]any)`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:688)
- 作用: 处理 `mergeAccountExtra` 相关的内部逻辑。

参数:
- `account` (`*Account`): 账号对象。
- `updates` (`map[string]any`): 参数 `updates`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func recalcAntigravityRemainingSeconds(info *UsageInfo)`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:831)
- 作用: recalcAntigravityRemainingSeconds 重新计算 Antigravity UsageInfo 中各窗口的 RemainingSeconds 用于从缓存取出时更新倒计时，避免返回过时的剩余秒数
- 源码注释: recalcAntigravityRemainingSeconds 重新计算 Antigravity UsageInfo 中各窗口的 RemainingSeconds 用于从缓存取出时更新倒计时，避免返回过时的剩余秒数

参数:
- `info` (`*UsageInfo`): 参数 `info`，类型 `*UsageInfo`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func antigravityCacheTTL(info *UsageInfo) time.Duration`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:847)
- 作用: antigravityCacheTTL 根据 UsageInfo 内容决定缓存 TTL 403 forbidden 状态稳定，缓存与成功相同（3 分钟）； 其他错误（401/网络）可能快速恢复，缓存 1 分钟。
- 源码注释: antigravityCacheTTL 根据 UsageInfo 内容决定缓存 TTL 403 forbidden 状态稳定，缓存与成功相同（3 分钟）； 其他错误（401/网络）可能快速恢复，缓存 1 分钟。

参数:
- `info` (`*UsageInfo`): 参数 `info`，类型 `*UsageInfo`，具体语义需要结合调用上下文。
返回值:
- `time.Duration`

### `func buildAntigravityDegradedUsage(err error) *UsageInfo`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:861)
- 作用: buildAntigravityDegradedUsage 从 FetchQuota 错误构建降级 UsageInfo
- 源码注释: buildAntigravityDegradedUsage 从 FetchQuota 错误构建降级 UsageInfo

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `*UsageInfo`

### `func enrichUsageWithAccountError(info *UsageInfo, account *Account)`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:897)
- 作用: enrichUsageWithAccountError 结合账号错误状态修正 UsageInfo 场景 1（成功路径）：FetchAvailableModels 正常返回，但账号已因 403 被标记为 error， 需要在正常 usage 数据上附加 forbidden/validation 信息。 场景 2（降级路径）：被封号的账号 OAuth token 失效，FetchAvailableModels 返回 401， 降级逻辑设置了 needs_reauth，但账号实际是 403 封号/需验证，需覆盖为正确状态。
- 源码注释: enrichUsageWithAccountError 结合账号错误状态修正 UsageInfo 场景 1（成功路径）：FetchAvailableModels 正常返回，但账号已因 403 被标记为 error， 需要在正常 usage 数据上附加 forbidden/validation 信息。 场景 2（降级路径）：被封号的账号 OAuth token 失效，FetchAvailableModels 返回 401， 降级逻辑设置了 needs_reauth，但账号实际是 403 封号/需验证，需覆盖为正确状态。

参数:
- `info` (`*UsageInfo`): 参数 `info`，类型 `*UsageInfo`，具体语义需要结合调用上下文。
- `account` (`*Account`): 账号对象。
返回值:
- 无返回值。

### `func windowStatsFromAccountStats(stats *usagestats.AccountStats) *WindowStats`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:1041)
- 作用: 处理 `windowStatsFromAccountStats` 相关的内部逻辑。

参数:
- `stats` (`*usagestats.AccountStats`): 参数 `stats`，类型 `*usagestats.AccountStats`，具体语义需要结合调用上下文。
返回值:
- `*WindowStats`

### `func buildCodexUsageProgressFromExtra(extra map[string]any, window string, now time.Time) *UsageProgress`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:1054)
- 作用: 处理 `buildCodexUsageProgressFromExtra` 相关的内部逻辑。

参数:
- `extra` (`map[string]any`): 参数 `extra`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `window` (`string`): 参数 `window`，类型 `string`，具体语义需要结合调用上下文。
- `now` (`time.Time`): 当前时间。
返回值:
- `*UsageProgress`

### `func parseTime(s string) (time.Time, error)`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:1159)
- 作用: parseTime 尝试多种格式解析时间
- 源码注释: parseTime 尝试多种格式解析时间

参数:
- `s` (`string`): 参数 `s`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `time.Time`
- `error`

### `func buildGeminiUsageProgress(used, limit int64, resetAt time.Time, tokens int64, cost float64, now time.Time) *UsageProgress`

- 定义位置: [backend/internal/service/account_usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_usage_service.go:1308)
- 作用: 处理 `buildGeminiUsageProgress` 相关的内部逻辑。

参数:
- `used` (`int64`): 参数 `used`，类型 `int64`，具体语义需要结合调用上下文。
- `limit` (`int64`): 参数 `limit`，类型 `int64`，具体语义需要结合调用上下文。
- `resetAt` (`time.Time`): 时间参数 `resetAt`。
- `tokens` (`int64`): 参数 `tokens`，类型 `int64`，具体语义需要结合调用上下文。
- `cost` (`float64`): 成本、费用或扣费金额。
- `now` (`time.Time`): 当前时间。
返回值:
- `*UsageProgress`

## backend/internal/service/admin_service.go

### `func NewAdminService(userRepo UserRepository, groupRepo GroupRepository, accountRepo AccountRepository, proxyRepo ProxyRepository, apiKeyRepo APIKeyRepository, redeemCodeRepo RedeemCodeRepository, userGroupRateRepo UserGroupRateRepository, userRPMCache UserRPMCache, billingCacheService *BillingCacheService, proxyProber ProxyExitInfoProber, proxyLatencyCache ProxyLatencyCache, authCacheInvalidator APIKeyAuthCacheInvalidator, entClient *dbent.Client, settingService *SettingService, defaultSubAssigner DefaultSubscriptionAssigner, userSubRepo UserSubscriptionRepository, privacyClientFactory PrivacyClientFactory) AdminService`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:540)
- 作用: NewAdminService creates a new AdminService
- 源码注释: NewAdminService creates a new AdminService

参数:
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `proxyRepo` (`ProxyRepository`): 参数 `proxyRepo`，类型 `ProxyRepository`，具体语义需要结合调用上下文。
- `apiKeyRepo` (`APIKeyRepository`): 参数 `apiKeyRepo`，类型 `APIKeyRepository`，具体语义需要结合调用上下文。
- `redeemCodeRepo` (`RedeemCodeRepository`): 参数 `redeemCodeRepo`，类型 `RedeemCodeRepository`，具体语义需要结合调用上下文。
- `userGroupRateRepo` (`UserGroupRateRepository`): 参数 `userGroupRateRepo`，类型 `UserGroupRateRepository`，具体语义需要结合调用上下文。
- `userRPMCache` (`UserRPMCache`): 参数 `userRPMCache`，类型 `UserRPMCache`，具体语义需要结合调用上下文。
- `billingCacheService` (`*BillingCacheService`): 参数 `billingCacheService`，类型 `*BillingCacheService`，具体语义需要结合调用上下文。
- `proxyProber` (`ProxyExitInfoProber`): 参数 `proxyProber`，类型 `ProxyExitInfoProber`，具体语义需要结合调用上下文。
- `proxyLatencyCache` (`ProxyLatencyCache`): 参数 `proxyLatencyCache`，类型 `ProxyLatencyCache`，具体语义需要结合调用上下文。
- `authCacheInvalidator` (`APIKeyAuthCacheInvalidator`): 参数 `authCacheInvalidator`，类型 `APIKeyAuthCacheInvalidator`，具体语义需要结合调用上下文。
- `entClient` (`*dbent.Client`): 参数 `entClient`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
- `settingService` (`*SettingService`): 参数 `settingService`，类型 `*SettingService`，具体语义需要结合调用上下文。
- `defaultSubAssigner` (`DefaultSubscriptionAssigner`): 参数 `defaultSubAssigner`，类型 `DefaultSubscriptionAssigner`，具体语义需要结合调用上下文。
- `userSubRepo` (`UserSubscriptionRepository`): 参数 `userSubRepo`，类型 `UserSubscriptionRepository`，具体语义需要结合调用上下文。
- `privacyClientFactory` (`PrivacyClientFactory`): 参数 `privacyClientFactory`，类型 `PrivacyClientFactory`，具体语义需要结合调用上下文。
返回值:
- `AdminService`

### `func countAffiliateBalanceHistory(ctx context.Context, client *dbent.Client, userID int64) (int64, error)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1177)
- 作用: 处理 `countAffiliateBalanceHistory` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `client` (`*dbent.Client`): 参数 `client`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `int64`
- `error`

### `func mergeBalanceHistoryCodes(redeemCodes, affiliateCodes []RedeemCode, params pagination.PaginationParams) []RedeemCode`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1203)
- 作用: 处理 `mergeBalanceHistoryCodes` 相关的内部逻辑。

参数:
- `redeemCodes` (`[]RedeemCode`): 参数 `redeemCodes`，类型 `[]RedeemCode`，具体语义需要结合调用上下文。
- `affiliateCodes` (`[]RedeemCode`): 参数 `affiliateCodes`，类型 `[]RedeemCode`，具体语义需要结合调用上下文。
- `params` (`pagination.PaginationParams`): 分页、列表或查询参数对象。
返回值:
- `[]RedeemCode`

### `func redeemCodeHistoryTime(code RedeemCode) time.Time`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1219)
- 作用: 处理 `redeemCodeHistoryTime` 相关的内部逻辑。

参数:
- `code` (`RedeemCode`): 验证码、授权码、兑换码或其他短码。
返回值:
- `time.Time`

### `func compatibleAdminAuthIdentityProviderKeys(providerType, providerKey string) []string`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1371)
- 作用: 处理 `compatibleAdminAuthIdentityProviderKeys` 相关的内部逻辑。

参数:
- `providerType` (`string`): 参数 `providerType`，类型 `string`，具体语义需要结合调用上下文。
- `providerKey` (`string`): 参数 `providerKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]string`

### `func canonicalAdminAuthIdentityProviderKey(providerType, existingKey, requestedKey string) string`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1391)
- 作用: 处理 `canonicalAdminAuthIdentityProviderKey` 相关的内部逻辑。

参数:
- `providerType` (`string`): 参数 `providerType`，类型 `string`，具体语义需要结合调用上下文。
- `existingKey` (`string`): 参数 `existingKey`，类型 `string`，具体语义需要结合调用上下文。
- `requestedKey` (`string`): 参数 `requestedKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func adminAuthIdentityProviderKeyRank(providerType, providerKey string) int`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1410)
- 作用: 处理 `adminAuthIdentityProviderKeyRank` 相关的内部逻辑。

参数:
- `providerType` (`string`): 参数 `providerType`，类型 `string`，具体语义需要结合调用上下文。
- `providerKey` (`string`): 参数 `providerKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `int`

### `func selectOwnedAdminAuthIdentity(records []*dbent.AuthIdentity, userID int64) *dbent.AuthIdentity`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1426)
- 作用: 处理 `selectOwnedAdminAuthIdentity` 相关的内部逻辑。

参数:
- `records` (`[]*dbent.AuthIdentity`): 参数 `records`，类型 `[]*dbent.AuthIdentity`，具体语义需要结合调用上下文。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `*dbent.AuthIdentity`

### `func hasAdminAuthIdentityOwnershipConflict(records []*dbent.AuthIdentity, userID int64) bool`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1439)
- 作用: 处理 `hasAdminAuthIdentityOwnershipConflict` 相关的内部逻辑。

参数:
- `records` (`[]*dbent.AuthIdentity`): 参数 `records`，类型 `[]*dbent.AuthIdentity`，具体语义需要结合调用上下文。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `bool`

### `func selectOwnedAdminAuthIdentityChannel(records []*dbent.AuthIdentityChannel, userID int64) *dbent.AuthIdentityChannel`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1448)
- 作用: 处理 `selectOwnedAdminAuthIdentityChannel` 相关的内部逻辑。

参数:
- `records` (`[]*dbent.AuthIdentityChannel`): 参数 `records`，类型 `[]*dbent.AuthIdentityChannel`，具体语义需要结合调用上下文。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `*dbent.AuthIdentityChannel`

### `func hasAdminAuthIdentityChannelOwnershipConflict(records []*dbent.AuthIdentityChannel, userID int64) bool`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1461)
- 作用: 处理 `hasAdminAuthIdentityChannelOwnershipConflict` 相关的内部逻辑。

参数:
- `records` (`[]*dbent.AuthIdentityChannel`): 参数 `records`，类型 `[]*dbent.AuthIdentityChannel`，具体语义需要结合调用上下文。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `bool`

### `func normalizeAdminBindChannelInput(input *AdminBindAuthIdentityChannelInput) *AdminBindAuthIdentityChannelInput`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1470)
- 作用: 处理 `normalizeAdminBindChannelInput` 相关的内部逻辑。

参数:
- `input` (`*AdminBindAuthIdentityChannelInput`): 参数 `input`，类型 `*AdminBindAuthIdentityChannelInput`，具体语义需要结合调用上下文。
返回值:
- `*AdminBindAuthIdentityChannelInput`

### `func normalizeAdminAuthIdentityProviderType(input string) string`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1486)
- 作用: 处理 `normalizeAdminAuthIdentityProviderType` 相关的内部逻辑。

参数:
- `input` (`string`): 参数 `input`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func buildAdminBoundAuthIdentity(identity *dbent.AuthIdentity, channel *dbent.AuthIdentityChannel) *AdminBoundAuthIdentity`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1501)
- 作用: 处理 `buildAdminBoundAuthIdentity` 相关的内部逻辑。

参数:
- `identity` (`*dbent.AuthIdentity`): 参数 `identity`，类型 `*dbent.AuthIdentity`，具体语义需要结合调用上下文。
- `channel` (`*dbent.AuthIdentityChannel`): 参数 `channel`，类型 `*dbent.AuthIdentityChannel`，具体语义需要结合调用上下文。
返回值:
- `*AdminBoundAuthIdentity`

### `func cloneAdminAuthIdentityMetadata(input map[string]any) map[string]any`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1529)
- 作用: 处理 `cloneAdminAuthIdentityMetadata` 相关的内部逻辑。

参数:
- `input` (`map[string]any`): 参数 `input`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `map[string]any`

### `func normalizeLimit(limit *float64) *float64`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1731)
- 作用: normalizeLimit 将负数转换为 nil（表示无限制），0 保留（表示限额为零）
- 源码注释: normalizeLimit 将负数转换为 nil（表示无限制），0 保留（表示限额为零）

参数:
- `limit` (`*float64`): 参数 `limit`，类型 `*float64`，具体语义需要结合调用上下文。
返回值:
- `*float64`

### `func normalizePrice(price *float64) *float64`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:1739)
- 作用: normalizePrice 将负数转换为 nil（表示使用默认价格），0 保留（表示免费）
- 源码注释: normalizePrice 将负数转换为 nil（表示使用默认价格），0 保留（表示免费）

参数:
- `price` (`*float64`): 参数 `price`，类型 `*float64`，具体语义需要结合调用上下文。
返回值:
- `*float64`

### `func runProxyQualityTarget(ctx context.Context, client *http.Client, target proxyQualityTarget) ProxyQualityCheckItem`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3172)
- 作用: 处理 `runProxyQualityTarget` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `client` (`*http.Client`): 参数 `client`，类型 `*http.Client`，具体语义需要结合调用上下文。
- `target` (`proxyQualityTarget`): 参数 `target`，类型 `proxyQualityTarget`，具体语义需要结合调用上下文。
返回值:
- `ProxyQualityCheckItem`

### `func finalizeProxyQualityResult(result *ProxyQualityCheckResult)`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3238)
- 作用: 处理 `finalizeProxyQualityResult` 相关的内部逻辑。

参数:
- `result` (`*ProxyQualityCheckResult`): 参数 `result`，类型 `*ProxyQualityCheckResult`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func proxyQualityGrade(score int) string`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3257)
- 作用: 处理 `proxyQualityGrade` 相关的内部逻辑。

参数:
- `score` (`int`): 参数 `score`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func proxyQualityOverallStatus(result *ProxyQualityCheckResult) string`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3272)
- 作用: 处理 `proxyQualityOverallStatus` 相关的内部逻辑。

参数:
- `result` (`*ProxyQualityCheckResult`): 参数 `result`，类型 `*ProxyQualityCheckResult`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func proxyQualityFirstCFRay(result *ProxyQualityCheckResult) string`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3291)
- 作用: 处理 `proxyQualityFirstCFRay` 相关的内部逻辑。

参数:
- `result` (`*ProxyQualityCheckResult`): 参数 `result`，类型 `*ProxyQualityCheckResult`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func proxyQualityBaseConnectivityPass(result *ProxyQualityCheckResult) bool`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3303)
- 作用: 处理 `proxyQualityBaseConnectivityPass` 相关的内部逻辑。

参数:
- `result` (`*ProxyQualityCheckResult`): 参数 `result`，类型 `*ProxyQualityCheckResult`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func getAccountPlatform(accountPlatform string) string`

- 定义位置: [backend/internal/service/admin_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/admin_service.go:3528)
- 作用: getAccountPlatform 根据账号 platform 判断混合渠道检查用的平台标识
- 源码注释: getAccountPlatform 根据账号 platform 判断混合渠道检查用的平台标识

参数:
- `accountPlatform` (`string`): 参数 `accountPlatform`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/affiliate_service.go

### `func isValidAffiliateCodeFormat(code string) bool`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:48)
- 作用: isValidAffiliateCodeFormat validates code format for both binding (user input) and admin updates. Caller is expected to upper-case the input first.
- 源码注释: isValidAffiliateCodeFormat validates code format for both binding (user input) and admin updates. Caller is expected to upper-case the input first.

参数:
- `code` (`string`): 验证码、授权码、兑换码或其他短码。
返回值:
- `bool`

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

### `func roundTo(v float64, scale int) float64`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:440)
- 作用: 处理 `roundTo` 相关的内部逻辑。

参数:
- `v` (`float64`): 参数 `v`，类型 `float64`，具体语义需要结合调用上下文。
- `scale` (`int`): 参数 `scale`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `float64`

### `func maskEmail(email string) string`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:445)
- 作用: 处理 `maskEmail` 相关的内部逻辑。

参数:
- `email` (`string`): 邮箱地址。
返回值:
- `string`

### `func maskSegment(s string) string`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:469)
- 作用: 处理 `maskSegment` 相关的内部逻辑。

参数:
- `s` (`string`): 参数 `s`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func validateExclusiveRate(ratePercent *float64) error`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:497)
- 作用: validateExclusiveRate ensures a per-user override is finite and within [Min, Max]. nil is always valid (means "clear / fall back to global").
- 源码注释: validateExclusiveRate ensures a per-user override is finite and within [Min, Max]. nil is always valid (means "clear / fall back to global").

参数:
- `ratePercent` (`*float64`): 参数 `ratePercent`，类型 `*float64`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func normalizeAffiliateRecordFilter(filter AffiliateRecordFilter) AffiliateRecordFilter`

- 定义位置: [backend/internal/service/affiliate_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/affiliate_service.go:611)
- 作用: 处理 `normalizeAffiliateRecordFilter` 相关的内部逻辑。

参数:
- `filter` (`AffiliateRecordFilter`): 筛选条件。
返回值:
- `AffiliateRecordFilter`

## backend/internal/service/announcement_service.go

### `func NewAnnouncementService(announcementRepo AnnouncementRepository, readRepo AnnouncementReadRepository, userRepo UserRepository, userSubRepo UserSubscriptionRepository) *AnnouncementService`

- 定义位置: [backend/internal/service/announcement_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/announcement_service.go:21)
- 作用: 构造 `AnnouncementService` 实例。

参数:
- `announcementRepo` (`AnnouncementRepository`): 参数 `announcementRepo`，类型 `AnnouncementRepository`，具体语义需要结合调用上下文。
- `readRepo` (`AnnouncementReadRepository`): 参数 `readRepo`，类型 `AnnouncementReadRepository`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `userSubRepo` (`UserSubscriptionRepository`): 参数 `userSubRepo`，类型 `UserSubscriptionRepository`，具体语义需要结合调用上下文。
返回值:
- `*AnnouncementService`

### `func isValidAnnouncementStatus(status string) bool`

- 定义位置: [backend/internal/service/announcement_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/announcement_service.go:390)
- 作用: 处理 `isValidAnnouncementStatus` 相关的内部逻辑。

参数:
- `status` (`string`): 状态值，通常用于筛选、判断或更新。
返回值:
- `bool`

### `func isValidAnnouncementNotifyMode(mode string) bool`

- 定义位置: [backend/internal/service/announcement_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/announcement_service.go:399)
- 作用: 处理 `isValidAnnouncementNotifyMode` 相关的内部逻辑。

参数:
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

## backend/internal/service/anthropic_session.go

### `func AnthropicSessionTTL() time.Duration`

- 定义位置: [backend/internal/service/anthropic_session.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/anthropic_session.go:19)
- 作用: AnthropicSessionTTL 返回 Anthropic 会话缓存 TTL
- 源码注释: AnthropicSessionTTL 返回 Anthropic 会话缓存 TTL

参数:
- 无参数。
返回值:
- `time.Duration`

### `func BuildAnthropicDigestChain(parsed *ParsedRequest) string`

- 定义位置: [backend/internal/service/anthropic_session.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/anthropic_session.go:26)
- 作用: BuildAnthropicDigestChain 根据 Anthropic 请求生成摘要链 格式: s:<hash>-u:<hash>-a:<hash>-u:<hash>-... s = system, u = user, a = assistant
- 源码注释: BuildAnthropicDigestChain 根据 Anthropic 请求生成摘要链 格式: s:<hash>-u:<hash>-a:<hash>-u:<hash>-... s = system, u = user, a = assistant

参数:
- `parsed` (`*ParsedRequest`): 参数 `parsed`，类型 `*ParsedRequest`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func rolePrefix(role string) string`

- 定义位置: [backend/internal/service/anthropic_session.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/anthropic_session.go:58)
- 作用: rolePrefix 将 Anthropic 的 role 映射为单字符前缀
- 源码注释: rolePrefix 将 Anthropic 的 role 映射为单字符前缀

参数:
- `role` (`string`): 参数 `role`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func GenerateAnthropicDigestSessionKey(prefixHash, uuid string) string`

- 定义位置: [backend/internal/service/anthropic_session.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/anthropic_session.go:69)
- 作用: GenerateAnthropicDigestSessionKey 生成 Anthropic 摘要 fallback 的 sessionKey 组合 prefixHash 前 8 位 + uuid 前 8 位，确保不同会话产生不同的 sessionKey
- 源码注释: GenerateAnthropicDigestSessionKey 生成 Anthropic 摘要 fallback 的 sessionKey 组合 prefixHash 前 8 位 + uuid 前 8 位，确保不同会话产生不同的 sessionKey

参数:
- `prefixHash` (`string`): 参数 `prefixHash`，类型 `string`，具体语义需要结合调用上下文。
- `uuid` (`string`): 参数 `uuid`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/antigravity_credits_overages.go

### `func classifyAntigravity429(body []byte) antigravity429Category`

- 定义位置: [backend/internal/service/antigravity_credits_overages.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_credits_overages.go:97)
- 作用: classifyAntigravity429 将 Antigravity 的 429 响应归类为配额耗尽、限流或未知。
- 源码注释: classifyAntigravity429 将 Antigravity 的 429 响应归类为配额耗尽、限流或未知。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `antigravity429Category`

### `func injectEnabledCreditTypes(body []byte) []byte`

- 定义位置: [backend/internal/service/antigravity_credits_overages.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_credits_overages.go:114)
- 作用: injectEnabledCreditTypes 在已序列化的 v1internal JSON body 中注入 AI Credits 类型。
- 源码注释: injectEnabledCreditTypes 在已序列化的 v1internal JSON body 中注入 AI Credits 类型。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`

### `func resolveCreditsOveragesModelKey(ctx context.Context, account *Account, upstreamModelName, requestedModel string) string`

- 定义位置: [backend/internal/service/antigravity_credits_overages.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_credits_overages.go:128)
- 作用: resolveCreditsOveragesModelKey 解析当前请求对应的 overages 状态模型 key。
- 源码注释: resolveCreditsOveragesModelKey 解析当前请求对应的 overages 状态模型 key。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `upstreamModelName` (`string`): 参数 `upstreamModelName`，类型 `string`，具体语义需要结合调用上下文。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `string`

### `func shouldMarkCreditsExhausted(resp *http.Response, respBody []byte, reqErr error) bool`

- 定义位置: [backend/internal/service/antigravity_credits_overages.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_credits_overages.go:144)
- 作用: shouldMarkCreditsExhausted 判断一次 credits 请求失败是否应标记为 credits 耗尽。
- 源码注释: shouldMarkCreditsExhausted 判断一次 credits 请求失败是否应标记为 credits 耗尽。

参数:
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `respBody` (`[]byte`): 字节数据 `respBody`，通常是原始报文、二进制内容或序列化结果。
- `reqErr` (`error`): 参数 `reqErr`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `bool`

## backend/internal/service/antigravity_gateway_service.go

### `func IsAntigravityAccountSwitchError(err error) (*AntigravityAccountSwitchError, bool)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:107)
- 作用: IsAntigravityAccountSwitchError 检查错误是否为账号切换信号
- 源码注释: IsAntigravityAccountSwitchError 检查错误是否为账号切换信号

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `*AntigravityAccountSwitchError`
- `bool`

### `func resolveAntigravityForwardBaseURL() string`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:153)
- 作用: resolveAntigravityForwardBaseURL 解析转发用 base URL。 默认使用 daily（ForwardBaseURLs 的首个地址）；当环境变量为 prod 时使用第二个地址。
- 源码注释: resolveAntigravityForwardBaseURL 解析转发用 base URL。 默认使用 daily（ForwardBaseURLs 的首个地址）；当环境变量为 prod 时使用第二个地址。

参数:
- 无参数。
返回值:
- `string`

### `func shouldRetryAntigravityError(statusCode int) bool`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:810)
- 作用: shouldRetryAntigravityError 判断是否应该重试
- 源码注释: shouldRetryAntigravityError 判断是否应该重试

参数:
- `statusCode` (`int`): HTTP 状态码或上游错误码。
返回值:
- `bool`

### `func isURLLevelRateLimit(body []byte) bool`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:822)
- 作用: isURLLevelRateLimit 判断是否为 URL 级别的限流（应切换 URL 重试） "Resource has been exhausted" 是 URL/节点级别限流，切换 URL 可能成功 "exhausted your capacity on this model" 是账户/模型配额限流，切换 URL 无效
- 源码注释: isURLLevelRateLimit 判断是否为 URL 级别的限流（应切换 URL 重试） "Resource has been exhausted" 是 URL/节点级别限流，切换 URL 可能成功 "exhausted your capacity on this model" 是账户/模型配额限流，切换 URL 无效

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `bool`

### `func isAntigravityConnectionError(err error) bool`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:830)
- 作用: isAntigravityConnectionError 判断是否为连接错误（网络超时、DNS 失败、连接拒绝）
- 源码注释: isAntigravityConnectionError 判断是否为连接错误（网络超时、DNS 失败、连接拒绝）

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func shouldAntigravityFallbackToNextURL(err error, statusCode int) bool`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:848)
- 作用: shouldAntigravityFallbackToNextURL 判断是否应切换到下一个 URL 仅连接错误和 HTTP 429 触发 URL 降级
- 源码注释: shouldAntigravityFallbackToNextURL 判断是否应切换到下一个 URL 仅连接错误和 HTTP 429 触发 URL 降级

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
- `statusCode` (`int`): HTTP 状态码或上游错误码。
返回值:
- `bool`

### `func getSessionID(c *gin.Context) string`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:856)
- 作用: getSessionID 从 gin.Context 获取 session_id（用于日志追踪）
- 源码注释: getSessionID 从 gin.Context 获取 session_id（用于日志追踪）

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
返回值:
- `string`

### `func logPrefix(sessionID, accountName string) string`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:864)
- 作用: logPrefix 生成统一的日志前缀
- 源码注释: logPrefix 生成统一的日志前缀

参数:
- `sessionID` (`string`): 会话 ID。
- `accountName` (`string`): 参数 `accountName`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func NewAntigravityGatewayService(accountRepo AccountRepository, cache GatewayCache, schedulerSnapshot *SchedulerSnapshotService, tokenProvider *AntigravityTokenProvider, rateLimitService *RateLimitService, httpUpstream HTTPUpstream, settingService *SettingService, internal500Cache Internal500CounterCache) *AntigravityGatewayService`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:883)
- 作用: 构造 `AntigravityGatewayService` 实例。

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `cache` (`GatewayCache`): 参数 `cache`，类型 `GatewayCache`，具体语义需要结合调用上下文。
- `schedulerSnapshot` (`*SchedulerSnapshotService`): 参数 `schedulerSnapshot`，类型 `*SchedulerSnapshotService`，具体语义需要结合调用上下文。
- `tokenProvider` (`*AntigravityTokenProvider`): 参数 `tokenProvider`，类型 `*AntigravityTokenProvider`，具体语义需要结合调用上下文。
- `rateLimitService` (`*RateLimitService`): 参数 `rateLimitService`，类型 `*RateLimitService`，具体语义需要结合调用上下文。
- `httpUpstream` (`HTTPUpstream`): 参数 `httpUpstream`，类型 `HTTPUpstream`，具体语义需要结合调用上下文。
- `settingService` (`*SettingService`): 参数 `settingService`，类型 `*SettingService`，具体语义需要结合调用上下文。
- `internal500Cache` (`Internal500CounterCache`): 参数 `internal500Cache`，类型 `Internal500CounterCache`，具体语义需要结合调用上下文。
返回值:
- `*AntigravityGatewayService`

### `func mapAntigravityModel(account *Account, requestedModel string) string`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:962)
- 作用: mapAntigravityModel 获取映射后的模型名 完全依赖映射配置：账户映射（通配符）→ 默认映射兜底（DefaultAntigravityModelMapping） 注意：返回空字符串表示模型不被支持，调度时会过滤掉该账号
- 源码注释: mapAntigravityModel 获取映射后的模型名 完全依赖映射配置：账户映射（通配符）→ 默认映射兜底（DefaultAntigravityModelMapping） 注意：返回空字符串表示模型不被支持，调度时会过滤掉该账号

参数:
- `account` (`*Account`): 账号对象。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `string`

### `func applyThinkingModelSuffix(mappedModel string, thinkingEnabled bool) string`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:1002)
- 作用: applyThinkingModelSuffix 根据 thinking 配置调整模型名 当映射结果是 claude-sonnet-4-5 且请求开启了 thinking 时，改为 claude-sonnet-4-5-thinking
- 源码注释: applyThinkingModelSuffix 根据 thinking 配置调整模型名 当映射结果是 claude-sonnet-4-5 且请求开启了 thinking 时，改为 claude-sonnet-4-5-thinking

参数:
- `mappedModel` (`string`): 映射后的模型名称。
- `thinkingEnabled` (`bool`): 参数 `thinkingEnabled`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func testConnectionHandleError(_ context.Context, prefix string, account *Account, statusCode int, _ http.Header, body []byte, requestedModel string, _ int64, _ string, _ bool) *handleModelRateLimitResult`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:1113)
- 作用: testConnectionHandleError 是 TestConnection 使用的轻量 handleError 回调。 仅记录日志，不做 ops 错误追踪或粘性会话清除。
- 源码注释: testConnectionHandleError 是 TestConnection 使用的轻量 handleError 回调。 仅记录日志，不做 ops 错误追踪或粘性会话清除。

参数:
- `_` (`context.Context`): 参数 `_`，类型 `context.Context`，具体语义需要结合调用上下文。
- `prefix` (`string`): 参数 `prefix`，类型 `string`，具体语义需要结合调用上下文。
- `account` (`*Account`): 账号对象。
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `_` (`http.Header`): 参数 `_`，类型 `http.Header`，具体语义需要结合调用上下文。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `_` (`int64`): 参数 `_`，类型 `int64`，具体语义需要结合调用上下文。
- `_` (`string`): 参数 `_`，类型 `string`，具体语义需要结合调用上下文。
- `_` (`bool`): 参数 `_`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*handleModelRateLimitResult`

### `func extractTextFromSSEResponse(respBody []byte) string`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:1178)
- 作用: extractTextFromSSEResponse 从 SSE 流式响应中提取文本
- 源码注释: extractTextFromSSEResponse 从 SSE 流式响应中提取文本

参数:
- `respBody` (`[]byte`): 字节数据 `respBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `string`

### `func injectIdentityPatchToGeminiRequest(body []byte) ([]byte, error)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:1246)
- 作用: injectIdentityPatchToGeminiRequest 为 Gemini 格式请求注入身份提示词 如果请求中已包含 "You are Antigravity" 则不重复注入
- 源码注释: injectIdentityPatchToGeminiRequest 为 Gemini 格式请求注入身份提示词 如果请求中已包含 "You are Antigravity" 则不重复注入

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`
- `error`

### `func isModelNotFoundError(statusCode int, body []byte) bool`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:1321)
- 作用: isModelNotFoundError 检测是否为模型不存在的 404 错误
- 源码注释: isModelNotFoundError 检测是否为模型不存在的 404 错误

参数:
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `bool`

### `func isSignatureRelatedError(respBody []byte) bool`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:1775)
- 作用: 处理 `isSignatureRelatedError` 相关的内部逻辑。

参数:
- `respBody` (`[]byte`): 字节数据 `respBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `bool`

### `func isPromptTooLongError(respBody []byte) bool`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:1797)
- 作用: isPromptTooLongError 检测是否为 prompt too long 错误
- 源码注释: isPromptTooLongError 检测是否为 prompt too long 错误

参数:
- `respBody` (`[]byte`): 字节数据 `respBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `bool`

### `func isPassthroughErrorMessage(msg string) bool`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:1809)
- 作用: isPassthroughErrorMessage 检查错误消息是否在透传白名单中
- 源码注释: isPassthroughErrorMessage 检查错误消息是否在透传白名单中

参数:
- `msg` (`string`): 参数 `msg`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func getPassthroughOrDefault(upstreamMsg, defaultMsg string) string`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:1820)
- 作用: getPassthroughOrDefault 若消息在白名单内则返回原始消息，否则返回默认消息
- 源码注释: getPassthroughOrDefault 若消息在白名单内则返回原始消息，否则返回默认消息

参数:
- `upstreamMsg` (`string`): 参数 `upstreamMsg`，类型 `string`，具体语义需要结合调用上下文。
- `defaultMsg` (`string`): 参数 `defaultMsg`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func extractAntigravityErrorMessage(body []byte) string`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:1827)
- 作用: 处理 `extractAntigravityErrorMessage` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `string`

### `func stripThinkingFromClaudeRequest(req *antigravity.ClaudeRequest) (bool, error)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:1852)
- 作用: stripThinkingFromClaudeRequest converts thinking blocks to text blocks in a Claude Messages request. This preserves the thinking content while avoiding signature validation errors. Note: redacted_thinking blocks are removed because they cannot be converted to text. It also disables top-level `thinking` to avoid upstream structural constraints for thinking mode.
- 源码注释: stripThinkingFromClaudeRequest converts thinking blocks to text blocks in a Claude Messages request. This preserves the thinking content while avoiding signature validation errors. Note: redacted_thinking blocks are removed because they cannot be converted to text. It also disables top-level `thinking` to avoid upstream structural constraints for thinking mode.

参数:
- `req` (`*antigravity.ClaudeRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `bool`
- `error`

### `func stripSignatureSensitiveBlocksFromClaudeRequest(req *antigravity.ClaudeRequest) (bool, error)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:1938)
- 作用: stripSignatureSensitiveBlocksFromClaudeRequest is a stronger retry degradation that additionally converts tool blocks to plain text. Use this only after a thinking-only retry still fails with signature errors.
- 源码注释: stripSignatureSensitiveBlocksFromClaudeRequest is a stronger retry degradation that additionally converts tool blocks to plain text. Use this only after a thinking-only retry still fails with signature errors.

参数:
- `req` (`*antigravity.ClaudeRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `bool`
- `error`

### `func isGoogleProjectConfigError(lowerMsg string) bool`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:2483)
- 作用: isGoogleProjectConfigError 判断（已提取的小写）错误消息是否属于 Google 服务端配置类问题。 只精确匹配已知的服务端侧错误，避免对客户端请求错误做无意义重试。 适用于所有走 Google 后端的平台（Antigravity、Gemini）。
- 源码注释: isGoogleProjectConfigError 判断（已提取的小写）错误消息是否属于 Google 服务端配置类问题。 只精确匹配已知的服务端侧错误，避免对客户端请求错误做无意义重试。 适用于所有走 Google 后端的平台（Antigravity、Gemini）。

参数:
- `lowerMsg` (`string`): 参数 `lowerMsg`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func tempUnscheduleGoogleConfigError(ctx context.Context, repo AccountRepository, accountID int64, logPrefix string)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:2493)
- 作用: tempUnscheduleGoogleConfigError 对服务端配置类 400 错误触发临时封禁， 避免短时间内反复调度到同一个有问题的账号。
- 源码注释: tempUnscheduleGoogleConfigError 对服务端配置类 400 错误触发临时封禁， 避免短时间内反复调度到同一个有问题的账号。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `repo` (`AccountRepository`): 参数 `repo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `accountID` (`int64`): 目标账号 ID。
- `logPrefix` (`string`): 参数 `logPrefix`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func tempUnscheduleEmptyResponse(ctx context.Context, repo AccountRepository, accountID int64, logPrefix string)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:2508)
- 作用: tempUnscheduleEmptyResponse 对空流式响应触发临时封禁， 避免短时间内反复调度到同一个返回空响应的账号。
- 源码注释: tempUnscheduleEmptyResponse 对空流式响应触发临时封禁， 避免短时间内反复调度到同一个返回空响应的账号。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `repo` (`AccountRepository`): 参数 `repo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `accountID` (`int64`): 目标账号 ID。
- `logPrefix` (`string`): 参数 `logPrefix`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func sleepAntigravityBackoffWithContext(ctx context.Context, attempt int) bool`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:2520)
- 作用: sleepAntigravityBackoffWithContext 带 context 取消检查的退避等待 返回 true 表示正常完成等待，false 表示 context 已取消
- 源码注释: sleepAntigravityBackoffWithContext 带 context 取消检查的退避等待 返回 true 表示正常完成等待，false 表示 context 已取消

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `attempt` (`int`): 参数 `attempt`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func isSingleAccountRetry(ctx context.Context) bool`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:2545)
- 作用: isSingleAccountRetry 检查 context 中是否设置了单账号退避重试标记
- 源码注释: isSingleAccountRetry 检查 context 中是否设置了单账号退避重试标记

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func setModelRateLimitByModelName(ctx context.Context, repo AccountRepository, accountID int64, modelName, prefix string, statusCode int, resetAt time.Time, afterSmartRetry bool) bool`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:2553)
- 作用: setModelRateLimitByModelName 使用官方模型 ID 设置模型级限流 直接使用上游返回的模型 ID（如 claude-sonnet-4-5）作为限流 key 返回是否已成功设置（若模型名为空或 repo 为 nil 将返回 false）
- 源码注释: setModelRateLimitByModelName 使用官方模型 ID 设置模型级限流 直接使用上游返回的模型 ID（如 claude-sonnet-4-5）作为限流 key 返回是否已成功设置（若模型名为空或 repo 为 nil 将返回 false）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `repo` (`AccountRepository`): 参数 `repo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `accountID` (`int64`): 目标账号 ID。
- `modelName` (`string`): 参数 `modelName`，类型 `string`，具体语义需要结合调用上下文。
- `prefix` (`string`): 参数 `prefix`，类型 `string`，具体语义需要结合调用上下文。
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `resetAt` (`time.Time`): 时间参数 `resetAt`。
- `afterSmartRetry` (`bool`): 参数 `afterSmartRetry`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func antigravityFallbackCooldownSeconds() (time.Duration, bool)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:2570)
- 作用: 处理 `antigravityFallbackCooldownSeconds` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `time.Duration`
- `bool`

### `func parseAntigravitySmartRetryInfo(body []byte) *antigravitySmartRetryInfo`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:2604)
- 作用: parseAntigravitySmartRetryInfo 解析 Google RPC RetryInfo 和 ErrorInfo 信息 返回解析结果，如果解析失败或不满足条件返回 nil 支持两种情况： 1. 429 RESOURCE_EXHAUSTED + RATE_LIMIT_EXCEEDED： - error.status == "RESOURCE_EXHAUSTED" - error.details[].reason == "RATE_LIMIT_EXCEEDED" 2. 503 UNAVAILABLE + MODEL_CAPACITY_EXHAUSTED： - error.status == "UNAVAILABLE" - error.details[].reason == "MODEL_CAPACITY_EXHAUSTED" 必须满足以下条件才会返回有效值： - error.details[] 中存在 @type == "type.googleapis.com/google.rpc.RetryInfo" 的元素 - 该元素包含 retryDelay 字段，格式为 "数字s"（如 "0.201506475s"）
- 源码注释: parseAntigravitySmartRetryInfo 解析 Google RPC RetryInfo 和 ErrorInfo 信息 返回解析结果，如果解析失败或不满足条件返回 nil 支持两种情况： 1. 429 RESOURCE_EXHAUSTED + RATE_LIMIT_EXCEEDED： - error.status == "RESOURCE_EXHAUSTED" - error.details[].reason == "RATE_LIMIT_EXCEEDED" 2. 503 UNAVAILABLE + MODEL_CAPACITY_EXHAUSTED： - error.status == "UNAVAILABLE" - error.details[].reason == "MODEL_CAPACITY_EXHAUSTED" 必须满足以下条件才会返回有效值： - error.details[] 中存在 @type == "type.googleapis.com/google.rpc.RetryInfo" 的元素 - 该元素包含 retryDelay 字段，格式为 "数字s"（如 "0.201506475s"）

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `*antigravitySmartRetryInfo`

### `func shouldTriggerAntigravitySmartRetry(account *Account, respBody []byte) (shouldRetry bool, shouldRateLimitModel bool, waitDuration time.Duration, modelName string, isModelCapacityExhausted bool)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:2714)
- 作用: shouldTriggerAntigravitySmartRetry 判断是否应该触发智能重试 返回： - shouldRetry: 是否应该智能重试（retryDelay < antigravityRateLimitThreshold，或 MODEL_CAPACITY_EXHAUSTED） - shouldRateLimitModel: 是否应该限流模型并切换账号（仅 RATE_LIMIT_EXCEEDED 且 retryDelay >= 阈值） - waitDuration: 等待时间 - modelName: 限流的模型名称 - isModelCapacityExhausted: 是否为模型容量不足（MODEL_CAPACITY_EXHAUSTED）
- 源码注释: shouldTriggerAntigravitySmartRetry 判断是否应该触发智能重试 返回： - shouldRetry: 是否应该智能重试（retryDelay < antigravityRateLimitThreshold，或 MODEL_CAPACITY_EXHAUSTED） - shouldRateLimitModel: 是否应该限流模型并切换账号（仅 RATE_LIMIT_EXCEEDED 且 retryDelay >= 阈值） - waitDuration: 等待时间 - modelName: 限流的模型名称 - isModelCapacityExhausted: 是否为模型容量不足（MODEL_CAPACITY_EXHAUSTED）

参数:
- `account` (`*Account`): 账号对象。
- `respBody` (`[]byte`): 字节数据 `respBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `shouldRetry bool`
- `shouldRateLimitModel bool`
- `waitDuration time.Duration`
- `modelName string`
- `isModelCapacityExhausted bool`

### `func newAntigravityClientWriter(w gin.ResponseWriter, flusher http.Flusher, prefix string) *antigravityClientWriter`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:2983)
- 作用: 处理 `newAntigravityClientWriter` 相关的内部逻辑。

参数:
- `w` (`gin.ResponseWriter`): 参数 `w`，类型 `gin.ResponseWriter`，具体语义需要结合调用上下文。
- `flusher` (`http.Flusher`): 参数 `flusher`，类型 `http.Flusher`，具体语义需要结合调用上下文。
- `prefix` (`string`): 参数 `prefix`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*antigravityClientWriter`

### `func handleStreamReadError(err error, clientDisconnected bool, prefix string) (disconnect bool, handled bool)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:3022)
- 作用: handleStreamReadError 处理上游读取错误的通用逻辑。 返回 (clientDisconnect, handled)：handled=true 表示错误已处理，调用方应返回已收集的 usage。
- 源码注释: handleStreamReadError 处理上游读取错误的通用逻辑。 返回 (clientDisconnect, handled)：handled=true 表示错误已处理，调用方应返回已收集的 usage。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
- `clientDisconnected` (`bool`): 参数 `clientDisconnected`，类型 `bool`，具体语义需要结合调用上下文。
- `prefix` (`string`): 参数 `prefix`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `disconnect bool`
- `handled bool`

### `func getOrCreateGeminiParts(response map[string]any) (result map[string]any, existingParts []any, setParts func([]any))`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:3425)
- 作用: getOrCreateGeminiParts 获取 Gemini 响应的 parts 结构，返回深拷贝和更新回调
- 源码注释: getOrCreateGeminiParts 获取 Gemini 响应的 parts 结构，返回深拷贝和更新回调

参数:
- `response` (`map[string]any`): 参数 `response`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `result map[string]any`
- `existingParts []any`
- `setParts func([]any)`

### `func mergeCollectedPartsToResponse(response map[string]any, collectedParts []map[string]any) map[string]any`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:3470)
- 作用: mergeCollectedPartsToResponse 将收集的所有 parts 合并到 Gemini 响应中 这个函数会合并所有类型的 parts：text、thinking、functionCall、inlineData 等 保持原始顺序，只合并连续的普通 text parts
- 源码注释: mergeCollectedPartsToResponse 将收集的所有 parts 合并到 Gemini 响应中 这个函数会合并所有类型的 parts：text、thinking、functionCall、inlineData 等 保持原始顺序，只合并连续的普通 text parts

参数:
- `response` (`map[string]any`): 参数 `response`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `collectedParts` (`[]map[string]any`): 参数 `collectedParts`，类型 `[]map[string]any`，具体语义需要结合调用上下文。
返回值:
- `map[string]any`

### `func mergeImagePartsToResponse(response map[string]any, imageParts []map[string]any) map[string]any`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:3520)
- 作用: mergeImagePartsToResponse 将收集到的图片 parts 合并到 Gemini 响应中
- 源码注释: mergeImagePartsToResponse 将收集到的图片 parts 合并到 Gemini 响应中

参数:
- `response` (`map[string]any`): 参数 `response`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `imageParts` (`[]map[string]any`): 参数 `imageParts`，类型 `[]map[string]any`，具体语义需要结合调用上下文。
返回值:
- `map[string]any`

### `func mergeTextPartsToResponse(response map[string]any, textParts []string) map[string]any`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:3545)
- 作用: mergeTextPartsToResponse 将收集到的文本合并到 Gemini 响应中
- 源码注释: mergeTextPartsToResponse 将收集到的文本合并到 Gemini 响应中

参数:
- `response` (`map[string]any`): 参数 `response`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `textParts` (`[]string`): 参数 `textParts`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `map[string]any`

### `func isImageGenerationModel(model string) bool`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:4085)
- 作用: isImageGenerationModel 判断模型是否为图片生成模型 支持的模型：gemini-3.1-flash-image, gemini-3-pro-image, gemini-2.5-flash-image 等
- 源码注释: isImageGenerationModel 判断模型是否为图片生成模型 支持的模型：gemini-3.1-flash-image, gemini-3-pro-image, gemini-2.5-flash-image 等

参数:
- `model` (`string`): 模型名称。
返回值:
- `bool`

### `func cleanGeminiRequest(body []byte) ([]byte, error)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:4103)
- 作用: cleanGeminiRequest 清理 Gemini 请求体中的 Schema
- 源码注释: cleanGeminiRequest 清理 Gemini 请求体中的 Schema

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`
- `error`

### `func filterEmptyPartsFromGeminiRequest(body []byte) ([]byte, error)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:4156)
- 作用: filterEmptyPartsFromGeminiRequest 过滤掉 parts 为空的消息 Gemini API 不接受空 parts，需要在请求前过滤
- 源码注释: filterEmptyPartsFromGeminiRequest 过滤掉 parts 为空的消息 Gemini API 不接受空 parts，需要在请求前过滤

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`
- `error`

## backend/internal/service/antigravity_internal500_penalty.go

### `func isAntigravityInternalServerError(statusCode int, body []byte) bool`

- 定义位置: [backend/internal/service/antigravity_internal500_penalty.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_internal500_penalty.go:22)
- 作用: isAntigravityInternalServerError 检测特定的 INTERNAL 500 错误 必须同时匹配 error.code==500, error.message=="Internal error encountered.", error.status=="INTERNAL"
- 源码注释: isAntigravityInternalServerError 检测特定的 INTERNAL 500 错误 必须同时匹配 error.code==500, error.message=="Internal error encountered.", error.status=="INTERNAL"

参数:
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `bool`

## backend/internal/service/antigravity_oauth_service.go

### `func NewAntigravityOAuthService(proxyRepo ProxyRepository) *AntigravityOAuthService`

- 定义位置: [backend/internal/service/antigravity_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_oauth_service.go:18)
- 作用: 构造 `AntigravityOAuthService` 实例。

参数:
- `proxyRepo` (`ProxyRepository`): 参数 `proxyRepo`，类型 `ProxyRepository`，具体语义需要结合调用上下文。
返回值:
- `*AntigravityOAuthService`

### `func isNonRetryableAntigravityOAuthError(err error) bool`

- 定义位置: [backend/internal/service/antigravity_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_oauth_service.go:261)
- 作用: 处理 `isNonRetryableAntigravityOAuthError` 相关的内部逻辑。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func tryOnboardProjectID(ctx context.Context, client *antigravity.Client, accessToken string, loadRaw map[string]any) (string, error)`

- 定义位置: [backend/internal/service/antigravity_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_oauth_service.go:395)
- 作用: 处理 `tryOnboardProjectID` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `client` (`*antigravity.Client`): 参数 `client`，类型 `*antigravity.Client`，具体语义需要结合调用上下文。
- `accessToken` (`string`): 上游访问令牌。
- `loadRaw` (`map[string]any`): 参数 `loadRaw`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func resolveDefaultTierID(loadRaw map[string]any) string`

- 定义位置: [backend/internal/service/antigravity_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_oauth_service.go:408)
- 作用: 处理 `resolveDefaultTierID` 相关的内部逻辑。

参数:
- `loadRaw` (`map[string]any`): 参数 `loadRaw`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/antigravity_privacy_service.go

### `func setAntigravityPrivacy(ctx context.Context, accessToken, projectID, proxyURL string) string`

- 定义位置: [backend/internal/service/antigravity_privacy_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_privacy_service.go:23)
- 作用: setAntigravityPrivacy 调用 Antigravity API 设置隐私并验证结果。 流程： 1. setUserSettings 清空设置 → 检查返回值 {"userSettings":{}} 2. fetchUserInfo 二次验证隐私是否已生效（需要 project_id） 返回 privacy_mode 值："privacy_set" 成功，"privacy_set_failed" 失败，空串表示无法执行。
- 源码注释: setAntigravityPrivacy 调用 Antigravity API 设置隐私并验证结果。 流程： 1. setUserSettings 清空设置 → 检查返回值 {"userSettings":{}} 2. fetchUserInfo 二次验证隐私是否已生效（需要 project_id） 返回 privacy_mode 值："privacy_set" 成功，"privacy_set_failed" 失败，空串表示无法执行。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accessToken` (`string`): 上游访问令牌。
- `projectID` (`string`): `projectID` 对应的业务 ID。
- `proxyURL` (`string`): 参数 `proxyURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func applyAntigravityPrivacyMode(account *Account, mode string)`

- 定义位置: [backend/internal/service/antigravity_privacy_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_privacy_service.go:71)
- 作用: 处理 `applyAntigravityPrivacyMode` 相关的内部逻辑。

参数:
- `account` (`*Account`): 账号对象。
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

## backend/internal/service/antigravity_quota_fetcher.go

### `func NewAntigravityQuotaFetcher(proxyRepo ProxyRepository) *AntigravityQuotaFetcher`

- 定义位置: [backend/internal/service/antigravity_quota_fetcher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_quota_fetcher.go:34)
- 作用: NewAntigravityQuotaFetcher 创建 AntigravityQuotaFetcher
- 源码注释: NewAntigravityQuotaFetcher 创建 AntigravityQuotaFetcher

参数:
- `proxyRepo` (`ProxyRepository`): 参数 `proxyRepo`，类型 `ProxyRepository`，具体语义需要结合调用上下文。
返回值:
- `*AntigravityQuotaFetcher`

### `func normalizeTier(raw string) string`

- 定义位置: [backend/internal/service/antigravity_quota_fetcher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_quota_fetcher.go:111)
- 作用: normalizeTier 将原始 tier 字符串归一化为 FREE/PRO/ULTRA/UNKNOWN
- 源码注释: normalizeTier 将原始 tier 字符串归一化为 FREE/PRO/ULTRA/UNKNOWN

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `string`

### `func classifyForbiddenType(body string) string`

- 定义位置: [backend/internal/service/antigravity_quota_fetcher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_quota_fetcher.go:220)
- 作用: classifyForbiddenType 根据 403 响应体判断禁止类型
- 源码注释: classifyForbiddenType 根据 403 响应体判断禁止类型

参数:
- `body` (`string`): 原始请求体或响应体字节内容。
返回值:
- `string`

### `func extractValidationURL(body string) string`

- 定义位置: [backend/internal/service/antigravity_quota_fetcher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_quota_fetcher.go:239)
- 作用: extractValidationURL 从 403 响应 JSON 中提取验证/申诉链接
- 源码注释: extractValidationURL 从 403 响应 JSON 中提取验证/申诉链接

参数:
- `body` (`string`): 原始请求体或响应体字节内容。
返回值:
- `string`

## backend/internal/service/antigravity_quota_scope.go

### `func normalizeAntigravityModelName(model string) string`

- 定义位置: [backend/internal/service/antigravity_quota_scope.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_quota_scope.go:9)
- 作用: 处理 `normalizeAntigravityModelName` 相关的内部逻辑。

参数:
- `model` (`string`): 模型名称。
返回值:
- `string`

### `func resolveAntigravityModelKey(requestedModel string) string`

- 定义位置: [backend/internal/service/antigravity_quota_scope.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_quota_scope.go:17)
- 作用: resolveAntigravityModelKey 根据请求的模型名解析限流 key 返回空字符串表示无法解析
- 源码注释: resolveAntigravityModelKey 根据请求的模型名解析限流 key 返回空字符串表示无法解析

参数:
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `string`

## backend/internal/service/antigravity_subscription_service.go

### `func NormalizeAntigravitySubscription(resp *antigravity.LoadCodeAssistResponse) AntigravitySubscriptionResult`

- 定义位置: [backend/internal/service/antigravity_subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_subscription_service.go:20)
- 作用: NormalizeAntigravitySubscription 从 LoadCodeAssistResponse 提取 plan_type + 异常状态。 使用 GetTier()（返回 tier ID）+ TierIDToPlanType 映射。
- 源码注释: NormalizeAntigravitySubscription 从 LoadCodeAssistResponse 提取 plan_type + 异常状态。 使用 GetTier()（返回 tier ID）+ TierIDToPlanType 映射。

参数:
- `resp` (`*antigravity.LoadCodeAssistResponse`): 响应对象、上游响应或待填充的输出结构。
返回值:
- `AntigravitySubscriptionResult`

## backend/internal/service/antigravity_token_provider.go

### `func NewAntigravityTokenProvider(accountRepo AccountRepository, tokenCache AntigravityTokenCache, antigravityOAuthService *AntigravityOAuthService) *AntigravityTokenProvider`

- 定义位置: [backend/internal/service/antigravity_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_token_provider.go:38)
- 作用: 构造 `AntigravityTokenProvider` 实例。

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `tokenCache` (`AntigravityTokenCache`): 参数 `tokenCache`，类型 `AntigravityTokenCache`，具体语义需要结合调用上下文。
- `antigravityOAuthService` (`*AntigravityOAuthService`): 参数 `antigravityOAuthService`，类型 `*AntigravityOAuthService`，具体语义需要结合调用上下文。
返回值:
- `*AntigravityTokenProvider`

### `func AntigravityTokenCacheKey(account *Account) string`

- 定义位置: [backend/internal/service/antigravity_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_token_provider.go:233)
- 作用: 处理 `AntigravityTokenCacheKey` 相关的内部逻辑。

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `string`

## backend/internal/service/antigravity_token_refresher.go

### `func NewAntigravityTokenRefresher(antigravityOAuthService *AntigravityOAuthService) *AntigravityTokenRefresher`

- 定义位置: [backend/internal/service/antigravity_token_refresher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_token_refresher.go:22)
- 作用: 构造 `AntigravityTokenRefresher` 实例。

参数:
- `antigravityOAuthService` (`*AntigravityOAuthService`): 参数 `antigravityOAuthService`，类型 `*AntigravityOAuthService`，具体语义需要结合调用上下文。
返回值:
- `*AntigravityTokenRefresher`

## backend/internal/service/api_key.go

### `func IsWindowExpired(windowStart *time.Time, duration time.Duration) bool`

- 定义位置: [backend/internal/service/api_key.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key.go:26)
- 作用: IsWindowExpired returns true if the window starting at windowStart has exceeded the given duration. A nil windowStart is treated as expired — no initialized window means any accumulated usage is stale.
- 源码注释: IsWindowExpired returns true if the window starting at windowStart has exceeded the given duration. A nil windowStart is treated as expired — no initialized window means any accumulated usage is stale.

参数:
- `windowStart` (`*time.Time`): 时间参数 `windowStart`。
- `duration` (`time.Duration`): 参数 `duration`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `bool`

## backend/internal/service/api_key_auth_cache_impl.go

### `func newAPIKeyAuthCacheConfig(cfg *config.Config) apiKeyAuthCacheConfig`

- 定义位置: [backend/internal/service/api_key_auth_cache_impl.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_auth_cache_impl.go:28)
- 作用: 处理 `newAPIKeyAuthCacheConfig` 相关的内部逻辑。

参数:
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `apiKeyAuthCacheConfig`

## backend/internal/service/api_key_service.go

### `func NewAPIKeyService(apiKeyRepo APIKeyRepository, userRepo UserRepository, groupRepo GroupRepository, userSubRepo UserSubscriptionRepository, userGroupRateRepo UserGroupRateRepository, cache APIKeyCache, cfg *config.Config) *APIKeyService`

- 定义位置: [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:212)
- 作用: NewAPIKeyService 创建API Key服务实例
- 源码注释: NewAPIKeyService 创建API Key服务实例

参数:
- `apiKeyRepo` (`APIKeyRepository`): 参数 `apiKeyRepo`，类型 `APIKeyRepository`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
- `userSubRepo` (`UserSubscriptionRepository`): 参数 `userSubRepo`，类型 `UserSubscriptionRepository`，具体语义需要结合调用上下文。
- `userGroupRateRepo` (`UserGroupRateRepository`): 参数 `userGroupRateRepo`，类型 `UserGroupRateRepository`，具体语义需要结合调用上下文。
- `cache` (`APIKeyCache`): 参数 `cache`，类型 `APIKeyCache`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*APIKeyService`

## backend/internal/service/auth_email_binding.go

### `func normalizeEmailForIdentityBinding(email string) (string, error)`

- 定义位置: [backend/internal/service/auth_email_binding.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_email_binding.go:134)
- 作用: 处理 `normalizeEmailForIdentityBinding` 相关的内部逻辑。

参数:
- `email` (`string`): 邮箱地址。
返回值:
- `string`
- `error`

### `func hasBindableEmailIdentitySubject(email string) bool`

- 定义位置: [backend/internal/service/auth_email_binding.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_email_binding.go:145)
- 作用: 处理 `hasBindableEmailIdentitySubject` 相关的内部逻辑。

参数:
- `email` (`string`): 邮箱地址。
返回值:
- `bool`

### `func replaceBoundEmailAuthIdentityWithClient(ctx context.Context, client *dbent.Client, userID int64, oldEmail string, newEmail string, source string) error`

- 定义位置: [backend/internal/service/auth_email_binding.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_email_binding.go:231)
- 作用: 处理 `replaceBoundEmailAuthIdentityWithClient` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `client` (`*dbent.Client`): 参数 `client`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
- `userID` (`int64`): 目标用户 ID。
- `oldEmail` (`string`): 参数 `oldEmail`，类型 `string`，具体语义需要结合调用上下文。
- `newEmail` (`string`): 参数 `newEmail`，类型 `string`，具体语义需要结合调用上下文。
- `source` (`string`): 参数 `source`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func ensureBoundEmailAuthIdentityWithClient(ctx context.Context, client *dbent.Client, userID int64, subject string, source string) error`

- 定义位置: [backend/internal/service/auth_email_binding.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_email_binding.go:260)
- 作用: 处理 `ensureBoundEmailAuthIdentityWithClient` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `client` (`*dbent.Client`): 参数 `client`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
- `userID` (`int64`): 目标用户 ID。
- `subject` (`string`): 参数 `subject`，类型 `string`，具体语义需要结合调用上下文。
- `source` (`string`): 参数 `source`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func normalizeBoundEmailAuthIdentitySubject(email string) string`

- 定义位置: [backend/internal/service/auth_email_binding.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_email_binding.go:313)
- 作用: 处理 `normalizeBoundEmailAuthIdentitySubject` 相关的内部逻辑。

参数:
- `email` (`string`): 邮箱地址。
返回值:
- `string`

## backend/internal/service/auth_oauth_email_flow.go

### `func normalizeOAuthSignupSource(signupSource string) string`

- 定义位置: [backend/internal/service/auth_oauth_email_flow.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_oauth_email_flow.go:16)
- 作用: 处理 `normalizeOAuthSignupSource` 相关的内部逻辑。

参数:
- `signupSource` (`string`): 参数 `signupSource`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func oauthEmailFlowStringValue(value *string) string`

- 定义位置: [backend/internal/service/auth_oauth_email_flow.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_oauth_email_flow.go:428)
- 作用: 处理 `oauthEmailFlowStringValue` 相关的内部逻辑。

参数:
- `value` (`*string`): 待写入、待解析或待比较的值。
返回值:
- `string`

## backend/internal/service/auth_pending_identity_service.go

### `func newAuthPendingIdentityScopedKeyLockRegistry() *authPendingIdentityScopedKeyLockRegistry`

- 定义位置: [backend/internal/service/auth_pending_identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_pending_identity_service.go:95)
- 作用: 处理 `newAuthPendingIdentityScopedKeyLockRegistry` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `*authPendingIdentityScopedKeyLockRegistry`

### `func normalizeAuthPendingIdentityLockKeys(keys ...string) []string`

- 定义位置: [backend/internal/service/auth_pending_identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_pending_identity_service.go:141)
- 作用: 处理 `normalizeAuthPendingIdentityLockKeys` 相关的内部逻辑。

参数:
- `keys` (`...string`): 参数 `keys`，类型 `...string`，具体语义需要结合调用上下文。
返回值:
- `[]string`

### `func authPendingIdentityAdvisoryLockHash(key string) int64`

- 定义位置: [backend/internal/service/auth_pending_identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_pending_identity_service.go:166)
- 作用: 处理 `authPendingIdentityAdvisoryLockHash` 相关的内部逻辑。

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `int64`

### `func lockAuthPendingIdentityKeys(ctx context.Context, client *dbent.Client, keys ...string) (func(), error)`

- 定义位置: [backend/internal/service/auth_pending_identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_pending_identity_service.go:172)
- 作用: 处理 `lockAuthPendingIdentityKeys` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `client` (`*dbent.Client`): 参数 `client`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
- `keys` (`...string`): 参数 `keys`，类型 `...string`，具体语义需要结合调用上下文。
返回值:
- `func()`
- `error`

### `func pendingIdentityAdoptionLockKeys(pendingAuthSessionID int64, identityID *int64) []string`

- 定义位置: [backend/internal/service/auth_pending_identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_pending_identity_service.go:191)
- 作用: 处理 `pendingIdentityAdoptionLockKeys` 相关的内部逻辑。

参数:
- `pendingAuthSessionID` (`int64`): `pendingAuthSessionID` 对应的业务 ID。
- `identityID` (`*int64`): `identityID` 对应的业务 ID。
返回值:
- `[]string`

### `func NewAuthPendingIdentityService(entClient *dbent.Client) *AuthPendingIdentityService`

- 定义位置: [backend/internal/service/auth_pending_identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_pending_identity_service.go:199)
- 作用: 构造 `AuthPendingIdentityService` 实例。

参数:
- `entClient` (`*dbent.Client`): 参数 `entClient`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
返回值:
- `*AuthPendingIdentityService`

### `func sanitizePendingAuthLocalFlowState(localFlowState map[string]any) map[string]any`

- 定义位置: [backend/internal/service/auth_pending_identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_pending_identity_service.go:399)
- 作用: 处理 `sanitizePendingAuthLocalFlowState` 相关的内部逻辑。

参数:
- `localFlowState` (`map[string]any`): 参数 `localFlowState`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `map[string]any`

### `func validatePendingSessionState(session *dbent.PendingAuthSession, browserSessionKey string, expiredErr error, consumedErr error) error`

- 定义位置: [backend/internal/service/auth_pending_identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_pending_identity_service.go:422)
- 作用: 处理 `validatePendingSessionState` 相关的内部逻辑。

参数:
- `session` (`*dbent.PendingAuthSession`): 参数 `session`，类型 `*dbent.PendingAuthSession`，具体语义需要结合调用上下文。
- `browserSessionKey` (`string`): 参数 `browserSessionKey`，类型 `string`，具体语义需要结合调用上下文。
- `expiredErr` (`error`): 参数 `expiredErr`，类型 `error`，具体语义需要结合调用上下文。
- `consumedErr` (`error`): 参数 `consumedErr`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func copyPendingMap(in map[string]any) map[string]any`

- 定义位置: [backend/internal/service/auth_pending_identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_pending_identity_service.go:518)
- 作用: 处理 `copyPendingMap` 相关的内部逻辑。

参数:
- `in` (`map[string]any`): 参数 `in`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `map[string]any`

### `func randomOpaqueToken(byteLen int) (string, error)`

- 定义位置: [backend/internal/service/auth_pending_identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_pending_identity_service.go:529)
- 作用: 处理 `randomOpaqueToken` 相关的内部逻辑。

参数:
- `byteLen` (`int`): 参数 `byteLen`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func hashPendingAuthCode(code string) string`

- 定义位置: [backend/internal/service/auth_pending_identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_pending_identity_service.go:540)
- 作用: 处理 `hashPendingAuthCode` 相关的内部逻辑。

参数:
- `code` (`string`): 验证码、授权码、兑换码或其他短码。
返回值:
- `string`

## backend/internal/service/auth_service.go

### `func NewAuthService(entClient *dbent.Client, userRepo UserRepository, redeemRepo RedeemCodeRepository, refreshTokenCache RefreshTokenCache, cfg *config.Config, settingService *SettingService, emailService *EmailService, turnstileService *TurnstileService, emailQueueService *EmailQueueService, promoService *PromoService, defaultSubAssigner DefaultSubscriptionAssigner, affiliateService *AffiliateService) *AuthService`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:90)
- 作用: NewAuthService 创建认证服务实例
- 源码注释: NewAuthService 创建认证服务实例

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

### `func authSourceSignupSettings(defaults *AuthSourceDefaultSettings, signupSource string) (ProviderDefaultGrantSettings, bool)`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:764)
- 作用: 处理 `authSourceSignupSettings` 相关的内部逻辑。

参数:
- `defaults` (`*AuthSourceDefaultSettings`): 参数 `defaults`，类型 `*AuthSourceDefaultSettings`，具体语义需要结合调用上下文。
- `signupSource` (`string`): 参数 `signupSource`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `ProviderDefaultGrantSettings`
- `bool`

### `func emailAuthIdentitySource(metadata map[string]any) string`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:885)
- 作用: 处理 `emailAuthIdentitySource` 相关的内部逻辑。

参数:
- `metadata` (`map[string]any`): 元数据映射。
返回值:
- `string`

### `func inferLegacySignupSource(email string) string`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:992)
- 作用: 处理 `inferLegacySignupSource` 相关的内部逻辑。

参数:
- `email` (`string`): 邮箱地址。
返回值:
- `string`

### `func buildEmailSuffixNotAllowedError(whitelist []string) error`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:1017)
- 作用: 处理 `buildEmailSuffixNotAllowedError` 相关的内部逻辑。

参数:
- `whitelist` (`[]string`): 参数 `whitelist`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func randomHexString(byteLength int) (string, error)`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:1074)
- 作用: 处理 `randomHexString` 相关的内部逻辑。

参数:
- `byteLength` (`int`): 参数 `byteLength`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func isReservedEmail(email string) bool`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:1085)
- 作用: 处理 `isReservedEmail` 相关的内部逻辑。

参数:
- `email` (`string`): 邮箱地址。
返回值:
- `bool`

### `func hashToken(token string) string`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:1548)
- 作用: hashToken 计算Token的SHA256哈希
- 源码注释: hashToken 计算Token的SHA256哈希

参数:
- `token` (`string`): 访问令牌、临时令牌或通用 token。
返回值:
- `string`

### `func resolvedTokenVersion(user *User) int64`

- 定义位置: [backend/internal/service/auth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/auth_service.go:1553)
- 作用: 处理 `resolvedTokenVersion` 相关的内部逻辑。

参数:
- `user` (`*User`): 用户对象。
返回值:
- `int64`

## backend/internal/service/backup_service.go

### `func NewBackupService(settingRepo SettingRepository, cfg *config.Config, encryptor SecretEncryptor, storeFactory BackupObjectStoreFactory, dumper DBDumper) *BackupService`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:134)
- 作用: 构造 `BackupService` 实例。

参数:
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `encryptor` (`SecretEncryptor`): 参数 `encryptor`，类型 `SecretEncryptor`，具体语义需要结合调用上下文。
- `storeFactory` (`BackupObjectStoreFactory`): 参数 `storeFactory`，类型 `BackupObjectStoreFactory`，具体语义需要结合调用上下文。
- `dumper` (`DBDumper`): 参数 `dumper`，类型 `DBDumper`，具体语义需要结合调用上下文。
返回值:
- `*BackupService`

## backend/internal/service/balance_notify_service.go

### `func NewBalanceNotifyService(emailService *EmailService, settingRepo SettingRepository, accountRepo AccountQuotaReader) *BalanceNotifyService`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:48)
- 作用: NewBalanceNotifyService creates a new BalanceNotifyService.
- 源码注释: NewBalanceNotifyService creates a new BalanceNotifyService.

参数:
- `emailService` (`*EmailService`): 参数 `emailService`，类型 `*EmailService`，具体语义需要结合调用上下文。
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `accountRepo` (`AccountQuotaReader`): 参数 `accountRepo`，类型 `AccountQuotaReader`，具体语义需要结合调用上下文。
返回值:
- `*BalanceNotifyService`

### `func resolveBalanceThreshold(threshold float64, thresholdType string, totalRecharged float64) float64`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:58)
- 作用: resolveBalanceThreshold returns the effective balance threshold. For percentage type, it computes threshold = totalRecharged * percentage / 100.
- 源码注释: resolveBalanceThreshold returns the effective balance threshold. For percentage type, it computes threshold = totalRecharged * percentage / 100.

参数:
- `threshold` (`float64`): 参数 `threshold`，类型 `float64`，具体语义需要结合调用上下文。
- `thresholdType` (`string`): 参数 `thresholdType`，类型 `string`，具体语义需要结合调用上下文。
- `totalRecharged` (`float64`): 参数 `totalRecharged`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `float64`

### `func crossedDownward(oldV, newV, threshold float64) bool`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:112)
- 作用: crossedDownward returns true when oldV was at-or-above threshold but newV dropped below it.
- 源码注释: crossedDownward returns true when oldV was at-or-above threshold but newV dropped below it.

参数:
- `oldV` (`float64`): 参数 `oldV`，类型 `float64`，具体语义需要结合调用上下文。
- `newV` (`float64`): 参数 `newV`，类型 `float64`，具体语义需要结合调用上下文。
- `threshold` (`float64`): 参数 `threshold`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func buildQuotaDims(account *Account) []quotaDim`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:157)
- 作用: buildQuotaDims returns the three quota dimensions for notification checking.
- 源码注释: buildQuotaDims returns the three quota dimensions for notification checking.

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `[]quotaDim`

### `func buildQuotaDimsFromState(account *Account, state *AccountQuotaState) []quotaDim`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:167)
- 作用: buildQuotaDimsFromState builds quota dimensions using DB transaction state instead of account snapshot. Notification settings (enabled, threshold, thresholdType) come from the account; usage values from quotaState.
- 源码注释: buildQuotaDimsFromState builds quota dimensions using DB transaction state instead of account snapshot. Notification settings (enabled, threshold, thresholdType) come from the account; usage values from quotaState.

参数:
- `account` (`*Account`): 账号对象。
- `state` (`*AccountQuotaState`): 参数 `state`，类型 `*AccountQuotaState`，具体语义需要结合调用上下文。
返回值:
- `[]quotaDim`

### `func filterVerifiedEmails(entries []NotifyEmailEntry) []string`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:299)
- 作用: filterVerifiedEmails returns deduplicated, non-disabled, verified emails.
- 源码注释: filterVerifiedEmails returns deduplicated, non-disabled, verified emails.

参数:
- `entries` (`[]NotifyEmailEntry`): 参数 `entries`，类型 `[]NotifyEmailEntry`，具体语义需要结合调用上下文。
返回值:
- `[]string`

### `func sanitizeEmailHeader(s string) string`

- 定义位置: [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:378)
- 作用: sanitizeEmailHeader removes CR/LF characters to prevent SMTP header injection.
- 源码注释: sanitizeEmailHeader removes CR/LF characters to prevent SMTP header injection.

参数:
- `s` (`string`): 参数 `s`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/bedrock_request.go

### `func BedrockCrossRegionPrefix(region string) string`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:22)
- 作用: BedrockCrossRegionPrefix 根据 AWS Region 返回 Bedrock 跨区域推理的模型 ID 前缀 参考: https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-support.html
- 源码注释: BedrockCrossRegionPrefix 根据 AWS Region 返回 Bedrock 跨区域推理的模型 ID 前缀 参考: https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-support.html

参数:
- `region` (`string`): 参数 `region`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func AdjustBedrockModelRegionPrefix(modelID, region string) string`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:48)
- 作用: AdjustBedrockModelRegionPrefix 将模型 ID 的区域前缀替换为与当前 AWS Region 匹配的前缀 例如 region=eu-west-1 时，"us.anthropic.claude-opus-4-6-v1" → "eu.anthropic.claude-opus-4-6-v1" 特殊值 region="global" 强制使用 global. 前缀
- 源码注释: AdjustBedrockModelRegionPrefix 将模型 ID 的区域前缀替换为与当前 AWS Region 匹配的前缀 例如 region=eu-west-1 时，"us.anthropic.claude-opus-4-6-v1" → "eu.anthropic.claude-opus-4-6-v1" 特殊值 region="global" 强制使用 global. 前缀

参数:
- `modelID` (`string`): `modelID` 对应的业务 ID。
- `region` (`string`): 参数 `region`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func bedrockRuntimeRegion(account *Account) string`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:69)
- 作用: 处理 `bedrockRuntimeRegion` 相关的内部逻辑。

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `string`

### `func shouldForceBedrockGlobal(account *Account) bool`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:79)
- 作用: 处理 `shouldForceBedrockGlobal` 相关的内部逻辑。

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `bool`

### `func isRegionalBedrockModelID(modelID string) bool`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:83)
- 作用: 处理 `isRegionalBedrockModelID` 相关的内部逻辑。

参数:
- `modelID` (`string`): `modelID` 对应的业务 ID。
返回值:
- `bool`

### `func isLikelyBedrockModelID(modelID string) bool`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:92)
- 作用: 处理 `isLikelyBedrockModelID` 相关的内部逻辑。

参数:
- `modelID` (`string`): `modelID` 对应的业务 ID。
返回值:
- `bool`

### `func normalizeBedrockModelID(modelID string) (normalized string, shouldAdjustRegion bool, ok bool)`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:119)
- 作用: 处理 `normalizeBedrockModelID` 相关的内部逻辑。

参数:
- `modelID` (`string`): `modelID` 对应的业务 ID。
返回值:
- `normalized string`
- `shouldAdjustRegion bool`
- `ok bool`

### `func ResolveBedrockModelID(account *Account, requestedModel string) (string, bool)`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:139)
- 作用: ResolveBedrockModelID resolves a requested Claude model into a Bedrock model ID. It applies account model_mapping first, then default Bedrock aliases, and finally adjusts Anthropic cross-region prefixes to match the account region.
- 源码注释: ResolveBedrockModelID resolves a requested Claude model into a Bedrock model ID. It applies account model_mapping first, then default Bedrock aliases, and finally adjusts Anthropic cross-region prefixes to match the account region.

参数:
- `account` (`*Account`): 账号对象。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `string`
- `bool`

### `func BuildBedrockURL(region, modelID string, stream bool) string`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:162)
- 作用: BuildBedrockURL 构建 Bedrock InvokeModel 的 URL stream=true 时使用 invoke-with-response-stream 端点 modelID 中的特殊字符会被 URL 编码（与 litellm 的 urllib.parse.quote(safe="") 对齐）
- 源码注释: BuildBedrockURL 构建 Bedrock InvokeModel 的 URL stream=true 时使用 invoke-with-response-stream 端点 modelID 中的特殊字符会被 URL 编码（与 litellm 的 urllib.parse.quote(safe="") 对齐）

参数:
- `region` (`string`): 参数 `region`，类型 `string`，具体语义需要结合调用上下文。
- `modelID` (`string`): `modelID` 对应的业务 ID。
- `stream` (`bool`): 是否以流式方式处理请求或响应。
返回值:
- `string`

### `func PrepareBedrockRequestBody(body []byte, modelID string, betaHeader string) ([]byte, error)`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:182)
- 作用: PrepareBedrockRequestBody 处理请求体以适配 Bedrock API 1. 注入 anthropic_version 2. 注入 anthropic_beta（从客户端 anthropic-beta 头解析） 3. 移除 Bedrock 不支持的字段（model, stream, output_format, output_config） 4. 移除工具定义中的 custom 字段（Claude Code 会发送 custom: {defer_loading: true}） 5. 清理 cache_control 中 Bedrock 不支持的字段（scope, ttl）
- 源码注释: PrepareBedrockRequestBody 处理请求体以适配 Bedrock API 1. 注入 anthropic_version 2. 注入 anthropic_beta（从客户端 anthropic-beta 头解析） 3. 移除 Bedrock 不支持的字段（model, stream, output_format, output_config） 4. 移除工具定义中的 custom 字段（Claude Code 会发送 custom: {defer_loading: true}） 5. 清理 cache_control 中 Bedrock 不支持的字段（scope, ttl）

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `modelID` (`string`): `modelID` 对应的业务 ID。
- `betaHeader` (`string`): 参数 `betaHeader`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `error`

### `func PrepareBedrockRequestBodyWithTokens(body []byte, modelID string, betaTokens []string) ([]byte, error)`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:188)
- 作用: PrepareBedrockRequestBodyWithTokens prepares a Bedrock request using pre-resolved beta tokens.
- 源码注释: PrepareBedrockRequestBodyWithTokens prepares a Bedrock request using pre-resolved beta tokens.

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `modelID` (`string`): `modelID` 对应的业务 ID。
- `betaTokens` (`[]string`): 参数 `betaTokens`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `error`

### `func ResolveBedrockBetaTokens(betaHeader string, body []byte, modelID string) []string`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:242)
- 作用: ResolveBedrockBetaTokens computes the final Bedrock beta token list before policy filtering.
- 源码注释: ResolveBedrockBetaTokens computes the final Bedrock beta token list before policy filtering.

参数:
- `betaHeader` (`string`): 参数 `betaHeader`，类型 `string`，具体语义需要结合调用上下文。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `modelID` (`string`): `modelID` 对应的业务 ID。
返回值:
- `[]string`

### `func convertOutputFormatToInlineSchema(body []byte) []byte`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:251)
- 作用: convertOutputFormatToInlineSchema 将 output_format 中的 JSON schema 内联到最后一条 user message Bedrock Invoke 不支持 output_format 参数，litellm 的做法是将 schema 追加到用户消息中 参考: litellm AmazonAnthropicClaudeMessagesConfig._convert_output_format_to_inline_schema()
- 源码注释: convertOutputFormatToInlineSchema 将 output_format 中的 JSON schema 内联到最后一条 user message Bedrock Invoke 不支持 output_format 参数，litellm 的做法是将 schema 追加到用户消息中 参考: litellm AmazonAnthropicClaudeMessagesConfig._convert_output_format_to_inline_schema()

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`

### `func removeCustomFieldFromTools(body []byte) []byte`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:309)
- 作用: removeCustomFieldFromTools 移除 tools 数组中每个工具定义的 custom 字段
- 源码注释: removeCustomFieldFromTools 移除 tools 数组中每个工具定义的 custom 字段

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`

### `func isBedrockClaude45OrNewer(modelID string) bool`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:331)
- 作用: isBedrockClaude45OrNewer 判断 Bedrock 模型 ID 是否为 Claude 4.5 或更新版本 Claude 4.5+ 支持 cache_control 中的 ttl 字段（"5m" 和 "1h"）
- 源码注释: isBedrockClaude45OrNewer 判断 Bedrock 模型 ID 是否为 Claude 4.5 或更新版本 Claude 4.5+ 支持 cache_control 中的 ttl 字段（"5m" 和 "1h"）

参数:
- `modelID` (`string`): `modelID` 对应的业务 ID。
返回值:
- `bool`

### `func sanitizeBedrockCacheControl(body []byte, modelID string) []byte`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:346)
- 作用: sanitizeBedrockCacheControl 清理 system 和 messages 中 cache_control 里 Bedrock 不支持的字段： - scope：Bedrock 不支持（如 "global" 跨请求缓存） - ttl：仅 Claude 4.5+ 支持 "5m" 和 "1h"，旧模型需要移除
- 源码注释: sanitizeBedrockCacheControl 清理 system 和 messages 中 cache_control 里 Bedrock 不支持的字段： - scope：Bedrock 不支持（如 "global" 跨请求缓存） - ttl：仅 Claude 4.5+ 支持 "5m" 和 "1h"，旧模型需要移除

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `modelID` (`string`): `modelID` 对应的业务 ID。
返回值:
- `[]byte`

### `func deleteCacheControlUnsupportedFields(body []byte, basePath string, cc gjson.Result, isClaude45 bool) []byte`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:393)
- 作用: deleteCacheControlUnsupportedFields 删除给定 cache_control 路径下 Bedrock 不支持的字段
- 源码注释: deleteCacheControlUnsupportedFields 删除给定 cache_control 路径下 Bedrock 不支持的字段

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `basePath` (`string`): 参数 `basePath`，类型 `string`，具体语义需要结合调用上下文。
- `cc` (`gjson.Result`): 参数 `cc`，类型 `gjson.Result`，具体语义需要结合调用上下文。
- `isClaude45` (`bool`): 布尔控制参数 `isClaude45`，用于开关或条件判断。
返回值:
- `[]byte`

### `func parseAnthropicBetaHeader(header string) []string`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:418)
- 作用: parseAnthropicBetaHeader 解析 anthropic-beta 头的逗号分隔字符串为 token 列表
- 源码注释: parseAnthropicBetaHeader 解析 anthropic-beta 头的逗号分隔字符串为 token 列表

参数:
- `header` (`string`): 参数 `header`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]string`

### `func autoInjectBedrockBetaTokens(tokens []string, body []byte, modelID string) []string`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:472)
- 作用: autoInjectBedrockBetaTokens 根据请求体内容自动补齐必要的 beta token 参考 litellm: AnthropicModelInfo.get_anthropic_beta_list() 和 AmazonAnthropicClaudeMessagesConfig._get_tool_search_beta_header_for_bedrock() 客户端（特别是非 Claude Code 客户端）可能只在 body 中启用了功能而不在 header 中带对应 beta token， 这里通过检测请求体特征自动补齐，确保 Bedrock Invoke 不会因缺少必要 beta 头而 400。
- 源码注释: autoInjectBedrockBetaTokens 根据请求体内容自动补齐必要的 beta token 参考 litellm: AnthropicModelInfo.get_anthropic_beta_list() 和 AmazonAnthropicClaudeMessagesConfig._get_tool_search_beta_header_for_bedrock() 客户端（特别是非 Claude Code 客户端）可能只在 body 中启用了功能而不在 header 中带对应 beta token， 这里通过检测请求体特征自动补齐，确保 Bedrock Invoke 不会因缺少必要 beta 头而 400。

参数:
- `tokens` (`[]string`): 参数 `tokens`，类型 `[]string`，具体语义需要结合调用上下文。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `modelID` (`string`): `modelID` 对应的业务 ID。
返回值:
- `[]string`

### `func isBedrockToolSearchType(toolType string) bool`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:532)
- 作用: 处理 `isBedrockToolSearchType` 相关的内部逻辑。

参数:
- `toolType` (`string`): 参数 `toolType`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func hasCodeExecutionAllowedCallers(tool gjson.Result) bool`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:536)
- 作用: 处理 `hasCodeExecutionAllowedCallers` 相关的内部逻辑。

参数:
- `tool` (`gjson.Result`): 参数 `tool`，类型 `gjson.Result`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func hasInputExamples(tool gjson.Result) bool`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:544)
- 作用: 处理 `hasInputExamples` 相关的内部逻辑。

参数:
- `tool` (`gjson.Result`): 参数 `tool`，类型 `gjson.Result`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func containsStringInJSONArray(result gjson.Result, target string) bool`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:552)
- 作用: 处理 `containsStringInJSONArray` 相关的内部逻辑。

参数:
- `result` (`gjson.Result`): 参数 `result`，类型 `gjson.Result`，具体语义需要结合调用上下文。
- `target` (`string`): 参数 `target`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func bedrockModelSupportsToolSearch(modelID string) bool`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:566)
- 作用: bedrockModelSupportsToolSearch 判断 Bedrock 模型是否支持 tool search 目前仅 Claude Opus/Sonnet 4.5+ 支持，Haiku 不支持
- 源码注释: bedrockModelSupportsToolSearch 判断 Bedrock 模型是否支持 tool search 目前仅 Claude Opus/Sonnet 4.5+ 支持，Haiku 不支持

参数:
- `modelID` (`string`): `modelID` 对应的业务 ID。
返回值:
- `bool`

### `func filterBedrockBetaTokens(tokens []string) []string`

- 定义位置: [backend/internal/service/bedrock_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_request.go:585)
- 作用: filterBedrockBetaTokens 过滤并转换 beta token 列表，仅保留 Bedrock Invoke 支持的 token 1. 应用转换规则（如 advanced-tool-use → tool-search-tool） 2. 过滤掉 Bedrock 不支持的 token（如 output-128k, files-api, structured-outputs 等） 3. 自动关联 tool-examples（当 tool-search-tool 存在时）
- 源码注释: filterBedrockBetaTokens 过滤并转换 beta token 列表，仅保留 Bedrock Invoke 支持的 token 1. 应用转换规则（如 advanced-tool-use → tool-search-tool） 2. 过滤掉 Bedrock 不支持的 token（如 output-128k, files-api, structured-outputs 等） 3. 自动关联 tool-examples（当 tool-search-tool 存在时）

参数:
- `tokens` (`[]string`): 参数 `tokens`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `[]string`

## backend/internal/service/bedrock_signer.go

### `func NewBedrockSigner(accessKeyID, secretAccessKey, sessionToken, region string) *BedrockSigner`

- 定义位置: [backend/internal/service/bedrock_signer.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_signer.go:23)
- 作用: NewBedrockSigner 创建 BedrockSigner
- 源码注释: NewBedrockSigner 创建 BedrockSigner

参数:
- `accessKeyID` (`string`): `accessKeyID` 对应的业务 ID。
- `secretAccessKey` (`string`): 参数 `secretAccessKey`，类型 `string`，具体语义需要结合调用上下文。
- `sessionToken` (`string`): 参数 `sessionToken`，类型 `string`，具体语义需要结合调用上下文。
- `region` (`string`): 参数 `region`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*BedrockSigner`

### `func NewBedrockSignerFromAccount(account *Account) (*BedrockSigner, error)`

- 定义位置: [backend/internal/service/bedrock_signer.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_signer.go:36)
- 作用: NewBedrockSignerFromAccount 从 Account 凭证创建 BedrockSigner
- 源码注释: NewBedrockSignerFromAccount 从 Account 凭证创建 BedrockSigner

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `*BedrockSigner`
- `error`

### `func sha256Hash(data []byte) string`

- 定义位置: [backend/internal/service/bedrock_signer.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_signer.go:64)
- 作用: 处理 `sha256Hash` 相关的内部逻辑。

参数:
- `data` (`[]byte`): 待处理的数据载荷。
返回值:
- `string`

## backend/internal/service/bedrock_stream.go

### `func extractBedrockChunkData(payload []byte) []byte`

- 定义位置: [backend/internal/service/bedrock_stream.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_stream.go:182)
- 作用: extractBedrockChunkData 从 Bedrock EventStream payload 中提取 Claude SSE 事件数据 Bedrock payload 格式：{"bytes":"<base64-encoded-json>"}
- 源码注释: extractBedrockChunkData 从 Bedrock EventStream payload 中提取 Claude SSE 事件数据 Bedrock payload 格式：{"bytes":"<base64-encoded-json>"}

参数:
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `[]byte`

### `func transformBedrockInvocationMetrics(data []byte) []byte`

- 定义位置: [backend/internal/service/bedrock_stream.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_stream.go:204)
- 作用: transformBedrockInvocationMetrics 将 Bedrock 特有的 amazon-bedrock-invocationMetrics 转换为标准 Anthropic usage 格式，并从 SSE 数据中移除该字段。 Bedrock Invoke 返回的 message_delta 事件可能包含： {"type":"message_delta","delta":{...},"amazon-bedrock-invocationMetrics":{"inputTokenCount":150,"outputTokenCount":42}} 转换为： {"type":"message_delta","delta":{...},"usage":{"input_tokens":150,"output_tokens":42}}
- 源码注释: transformBedrockInvocationMetrics 将 Bedrock 特有的 amazon-bedrock-invocationMetrics 转换为标准 Anthropic usage 格式，并从 SSE 数据中移除该字段。 Bedrock Invoke 返回的 message_delta 事件可能包含： {"type":"message_delta","delta":{...},"amazon-bedrock-invocationMetrics":{"inputTokenCount":150,"outputTokenCount":42}} 转换为： {"type":"message_delta","delta":{...},"usage":{"input_tokens":150,"output_tokens":42}}

参数:
- `data` (`[]byte`): 待处理的数据载荷。
返回值:
- `[]byte`

### `func newBedrockEventStreamDecoder(r io.Reader) *bedrockEventStreamDecoder`

- 定义位置: [backend/internal/service/bedrock_stream.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_stream.go:244)
- 作用: 处理 `newBedrockEventStreamDecoder` 相关的内部逻辑。

参数:
- `r` (`io.Reader`): 参数 `r`，类型 `io.Reader`，具体语义需要结合调用上下文。
返回值:
- `*bedrockEventStreamDecoder`

### `func extractEventStreamHeaderValue(headers []byte, targetName string) string`

- 定义位置: [backend/internal/service/bedrock_stream.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_stream.go:325)
- 作用: extractEventStreamHeaderValue 从 EventStream headers 二进制数据中提取指定 header 的字符串值 EventStream header 格式： [name_length: 1 byte][name: variable][value_type: 1 byte][value: variable] value_type = 7 表示 string 类型，前 2 bytes 为长度
- 源码注释: extractEventStreamHeaderValue 从 EventStream headers 二进制数据中提取指定 header 的字符串值 EventStream header 格式： [name_length: 1 byte][name: variable][value_type: 1 byte][value: variable] value_type = 7 表示 string 类型，前 2 bytes 为长度

参数:
- `headers` (`[]byte`): 字节数据 `headers`，通常是原始报文、二进制内容或序列化结果。
- `targetName` (`string`): 参数 `targetName`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func bedrockReadUint32(b []byte) uint32`

- 定义位置: [backend/internal/service/bedrock_stream.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_stream.go:408)
- 作用: 处理 `bedrockReadUint32` 相关的内部逻辑。

参数:
- `b` (`[]byte`): 字节数据 `b`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `uint32`

### `func bedrockReadUint16(b []byte) uint16`

- 定义位置: [backend/internal/service/bedrock_stream.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_stream.go:412)
- 作用: 处理 `bedrockReadUint16` 相关的内部逻辑。

参数:
- `b` (`[]byte`): 字节数据 `b`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `uint16`

## backend/internal/service/billing_cache_service.go

### `func NewBillingCacheService(cache BillingCache, userRepo UserRepository, subRepo UserSubscriptionRepository, apiKeyRepo APIKeyRepository, userRPMCache UserRPMCache, userGroupRateRepo UserGroupRateRepository, cfg *config.Config) *BillingCacheService`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:112)
- 作用: NewBillingCacheService 创建计费缓存服务
- 源码注释: NewBillingCacheService 创建计费缓存服务

参数:
- `cache` (`BillingCache`): 参数 `cache`，类型 `BillingCache`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `subRepo` (`UserSubscriptionRepository`): 参数 `subRepo`，类型 `UserSubscriptionRepository`，具体语义需要结合调用上下文。
- `apiKeyRepo` (`APIKeyRepository`): 参数 `apiKeyRepo`，类型 `APIKeyRepository`，具体语义需要结合调用上下文。
- `userRPMCache` (`UserRPMCache`): 参数 `userRPMCache`，类型 `UserRPMCache`，具体语义需要结合调用上下文。
- `userGroupRateRepo` (`UserGroupRateRepository`): 参数 `userGroupRateRepo`，类型 `UserGroupRateRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*BillingCacheService`

### `func cacheWriteKindName(kind cacheWriteKind) string`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:227)
- 作用: cacheWriteKindName 用于日志中的任务类型标识，便于排查丢弃原因。
- 源码注释: cacheWriteKindName 用于日志中的任务类型标识，便于排查丢弃原因。

参数:
- `kind` (`cacheWriteKind`): 参数 `kind`，类型 `cacheWriteKind`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func newBillingCircuitBreaker(cfg config.CircuitBreakerConfig) *billingCircuitBreaker`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:867)
- 作用: 处理 `newBillingCircuitBreaker` 相关的内部逻辑。

参数:
- `cfg` (`config.CircuitBreakerConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*billingCircuitBreaker`

### `func circuitStateString(state billingCircuitBreakerState) string`

- 定义位置: [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:966)
- 作用: 处理 `circuitStateString` 相关的内部逻辑。

参数:
- `state` (`billingCircuitBreakerState`): 参数 `state`，类型 `billingCircuitBreakerState`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/billing_service.go

### `func normalizeBillingServiceTier(serviceTier string) string`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:68)
- 作用: 处理 `normalizeBillingServiceTier` 相关的内部逻辑。

参数:
- `serviceTier` (`string`): 参数 `serviceTier`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func usePriorityServiceTierPricing(serviceTier string, pricing *ModelPricing) bool`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:72)
- 作用: 处理 `usePriorityServiceTierPricing` 相关的内部逻辑。

参数:
- `serviceTier` (`string`): 参数 `serviceTier`，类型 `string`，具体语义需要结合调用上下文。
- `pricing` (`*ModelPricing`): 参数 `pricing`，类型 `*ModelPricing`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func serviceTierCostMultiplier(serviceTier string) float64`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:79)
- 作用: 处理 `serviceTierCostMultiplier` 相关的内部逻辑。

参数:
- `serviceTier` (`string`): 参数 `serviceTier`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `float64`

### `func NewBillingService(cfg *config.Config, pricingService *PricingService) *BillingService`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:125)
- 作用: NewBillingService 创建计费服务实例
- 源码注释: NewBillingService 创建计费服务实例

参数:
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `pricingService` (`*PricingService`): 参数 `pricingService`，类型 `*PricingService`，具体语义需要结合调用上下文。
返回值:
- `*BillingService`

### `func isOpenAIGPT54Model(model string) bool`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:649)
- 作用: 处理 `isOpenAIGPT54Model` 相关的内部逻辑。

参数:
- `model` (`string`): 模型名称。
返回值:
- `bool`

## backend/internal/service/channel.go

### `func FindMatchingInterval(intervals []PricingInterval, totalTokens int) *PricingInterval`

- 定义位置: [backend/internal/service/channel.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel.go:146)
- 作用: FindMatchingInterval 在区间列表中查找匹配 totalTokens 的区间。 区间为左开右闭 (min, max]：min 不含，max 包含。 第一个区间 min=0 时，0 token 不匹配任何区间（回退到默认价格）。
- 源码注释: FindMatchingInterval 在区间列表中查找匹配 totalTokens 的区间。 区间为左开右闭 (min, max]：min 不含，max 包含。 第一个区间 min=0 时，0 token 不匹配任何区间（回退到默认价格）。

参数:
- `intervals` (`[]PricingInterval`): 参数 `intervals`，类型 `[]PricingInterval`，具体语义需要结合调用上下文。
- `totalTokens` (`int`): 参数 `totalTokens`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*PricingInterval`

### `func deepCopyFeaturesConfig(src map[string]any) map[string]any`

- 定义位置: [backend/internal/service/channel.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel.go:252)
- 作用: deepCopyFeaturesConfig creates a deep copy of FeaturesConfig to prevent cache pollution.
- 源码注释: deepCopyFeaturesConfig creates a deep copy of FeaturesConfig to prevent cache pollution.

参数:
- `src` (`map[string]any`): 参数 `src`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `map[string]any`

### `func ValidateIntervals(intervals []PricingInterval) error`

- 定义位置: [backend/internal/service/channel.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel.go:268)
- 作用: ValidateIntervals 校验区间列表的合法性。 规则：MinTokens >= 0；MaxTokens 若非 nil 则 > 0 且 > MinTokens； 所有价格字段 >= 0；区间按 MinTokens 排序后无重叠（(min, max] 语义）； 无界区间（MaxTokens=nil）必须是最后一个。间隙允许（回退默认价格）。
- 源码注释: ValidateIntervals 校验区间列表的合法性。 规则：MinTokens >= 0；MaxTokens 若非 nil 则 > 0 且 > MinTokens； 所有价格字段 >= 0；区间按 MinTokens 排序后无重叠（(min, max] 语义）； 无界区间（MaxTokens=nil）必须是最后一个。间隙允许（回退默认价格）。

参数:
- `intervals` (`[]PricingInterval`): 参数 `intervals`，类型 `[]PricingInterval`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func validateSingleInterval(iv *PricingInterval, idx int) error`

- 定义位置: [backend/internal/service/channel.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel.go:287)
- 作用: validateSingleInterval 校验单个区间的字段合法性
- 源码注释: validateSingleInterval 校验单个区间的字段合法性

参数:
- `iv` (`*PricingInterval`): 参数 `iv`，类型 `*PricingInterval`，具体语义需要结合调用上下文。
- `idx` (`int`): 参数 `idx`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func validateIntervalPrices(iv *PricingInterval, idx int) error`

- 定义位置: [backend/internal/service/channel.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel.go:304)
- 作用: validateIntervalPrices 校验区间内所有价格字段 >= 0
- 源码注释: validateIntervalPrices 校验区间内所有价格字段 >= 0

参数:
- `iv` (`*PricingInterval`): 参数 `iv`，类型 `*PricingInterval`，具体语义需要结合调用上下文。
- `idx` (`int`): 参数 `idx`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func validateIntervalOverlap(sorted []PricingInterval) error`

- 定义位置: [backend/internal/service/channel.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel.go:324)
- 作用: validateIntervalOverlap 校验排序后的区间列表无重叠，且无界区间在最后
- 源码注释: validateIntervalOverlap 校验排序后的区间列表无重叠，且无界区间在最后

参数:
- `sorted` (`[]PricingInterval`): 参数 `sorted`，类型 `[]PricingInterval`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func formatMaxTokensLabel(max *int) string`

- 定义位置: [backend/internal/service/channel.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel.go:345)
- 作用: 处理 `formatMaxTokensLabel` 相关的内部逻辑。

参数:
- `max` (`*int`): 参数 `max`，类型 `*int`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func splitWildcardSuffix(pattern string) (prefix string, isWildcard bool)`

- 定义位置: [backend/internal/service/channel.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel.go:378)
- 作用: splitWildcardSuffix 将模型模式拆分为 (prefix, isWildcard)。 "claude-opus-*"  → ("claude-opus-", true) "claude-opus-4"  → ("claude-opus-4", false) "*"              → ("", true) 注意：返回的 prefix 保持原始大小写，由调用方按需 ToLower。
- 源码注释: splitWildcardSuffix 将模型模式拆分为 (prefix, isWildcard)。 "claude-opus-*"  → ("claude-opus-", true) "claude-opus-4"  → ("claude-opus-4", false) "*"              → ("", true) 注意：返回的 prefix 保持原始大小写，由调用方按需 ToLower。

参数:
- `pattern` (`string`): 参数 `pattern`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `prefix string`
- `isWildcard bool`

### `func buildPricingIndex(pricings []ChannelModelPricing) map[string]*platformPricingIndex`

- 定义位置: [backend/internal/service/channel.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel.go:422)
- 作用: buildPricingIndex 对渠道的定价列表做一次扫描，按 platform 聚合为查找索引。 索引值是定价条目的 Clone 指针，调用方可安全按需返回副本而不污染缓存。 通配符后缀条目（如 "claude-*"）不被索引（它们是模式，不是具体模型名）。 同一平台中以大小写不敏感方式去重，先出现者保留原始大小写。
- 源码注释: buildPricingIndex 对渠道的定价列表做一次扫描，按 platform 聚合为查找索引。 索引值是定价条目的 Clone 指针，调用方可安全按需返回副本而不污染缓存。 通配符后缀条目（如 "claude-*"）不被索引（它们是模式，不是具体模型名）。 同一平台中以大小写不敏感方式去重，先出现者保留原始大小写。

参数:
- `pricings` (`[]ChannelModelPricing`): 参数 `pricings`，类型 `[]ChannelModelPricing`，具体语义需要结合调用上下文。
返回值:
- `map[string]*platformPricingIndex`

## backend/internal/service/channel_available.go

### `func synthesizePricingFromLiteLLM(lp *LiteLLMModelPricing) *ChannelModelPricing`

- 定义位置: [backend/internal/service/channel_available.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_available.go:130)
- 作用: synthesizePricingFromLiteLLM 把 LiteLLM 的定价数据转成 ChannelModelPricing 形态， 仅用于展示。BillingMode 固定为 token；图片场景的 OutputCostPerImageToken 也归到 ImageOutputPrice 字段（与渠道侧"图片输出按 token 计价"语义一致）。 LiteLLM 中字段 0 视为未配置，不带入展示。
- 源码注释: synthesizePricingFromLiteLLM 把 LiteLLM 的定价数据转成 ChannelModelPricing 形态， 仅用于展示。BillingMode 固定为 token；图片场景的 OutputCostPerImageToken 也归到 ImageOutputPrice 字段（与渠道侧"图片输出按 token 计价"语义一致）。 LiteLLM 中字段 0 视为未配置，不带入展示。

参数:
- `lp` (`*LiteLLMModelPricing`): 参数 `lp`，类型 `*LiteLLMModelPricing`，具体语义需要结合调用上下文。
返回值:
- `*ChannelModelPricing`

### `func nonZeroPtr(v float64) *float64`

- 定义位置: [backend/internal/service/channel_available.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_available.go:144)
- 作用: 处理 `nonZeroPtr` 相关的内部逻辑。

参数:
- `v` (`float64`): 参数 `v`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `*float64`

## backend/internal/service/channel_monitor_aggregator.go

### `func collectMonitorIndexes(monitors []*ChannelMonitor) ([]int64, map[int64]string, map[int64][]string)`

- 定义位置: [backend/internal/service/channel_monitor_aggregator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_aggregator.go:81)
- 作用: collectMonitorIndexes 把 monitors 列表按 ID 展开为聚合查询所需的三个索引结构。
- 源码注释: collectMonitorIndexes 把 monitors 列表按 ID 展开为聚合查询所需的三个索引结构。

参数:
- `monitors` (`[]*ChannelMonitor`): 参数 `monitors`，类型 `[]*ChannelMonitor`，具体语义需要结合调用上下文。
返回值:
- `[]int64`
- `map[int64]string`
- `map[int64][]string`

### `func pickLatest(rows []*ChannelMonitorLatest, model string) *ChannelMonitorLatest`

- 定义位置: [backend/internal/service/channel_monitor_aggregator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_aggregator.go:118)
- 作用: pickLatest 从 latest 切片中挑出指定 model 对应项，未命中返回 nil。
- 源码注释: pickLatest 从 latest 切片中挑出指定 model 对应项，未命中返回 nil。

参数:
- `rows` (`[]*ChannelMonitorLatest`): 参数 `rows`，类型 `[]*ChannelMonitorLatest`，具体语义需要结合调用上下文。
- `model` (`string`): 模型名称。
返回值:
- `*ChannelMonitorLatest`

### `func indexLatestByModel(rows []*ChannelMonitorLatest) map[string]*ChannelMonitorLatest`

- 定义位置: [backend/internal/service/channel_monitor_aggregator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_aggregator.go:177)
- 作用: indexLatestByModel 把 latest 切片按 model 索引（小工具，避免在 hot path 重复写）。
- 源码注释: indexLatestByModel 把 latest 切片按 model 索引（小工具，避免在 hot path 重复写）。

参数:
- `rows` (`[]*ChannelMonitorLatest`): 参数 `rows`，类型 `[]*ChannelMonitorLatest`，具体语义需要结合调用上下文。
返回值:
- `map[string]*ChannelMonitorLatest`

### `func indexAvailabilityByModel(rows []*ChannelMonitorAvailability) map[string]*ChannelMonitorAvailability`

- 定义位置: [backend/internal/service/channel_monitor_aggregator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_aggregator.go:186)
- 作用: indexAvailabilityByModel 把 availability 切片按 model 索引。
- 源码注释: indexAvailabilityByModel 把 availability 切片按 model 索引。

参数:
- `rows` (`[]*ChannelMonitorAvailability`): 参数 `rows`，类型 `[]*ChannelMonitorAvailability`，具体语义需要结合调用上下文。
返回值:
- `map[string]*ChannelMonitorAvailability`

### `func buildStatusSummary(latestByModel map[string]*ChannelMonitorLatest, availByModel map[string]*ChannelMonitorAvailability, primary string, extras []string) MonitorStatusSummary`

- 定义位置: [backend/internal/service/channel_monitor_aggregator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_aggregator.go:196)
- 作用: buildStatusSummary 由 latest + availability 字典构造 MonitorStatusSummary。 不做任何 IO，纯组装，便于在 batch 与单 monitor 路径复用。
- 源码注释: buildStatusSummary 由 latest + availability 字典构造 MonitorStatusSummary。 不做任何 IO，纯组装，便于在 batch 与单 monitor 路径复用。

参数:
- `latestByModel` (`map[string]*ChannelMonitorLatest`): 参数 `latestByModel`，类型 `map[string]*ChannelMonitorLatest`，具体语义需要结合调用上下文。
- `availByModel` (`map[string]*ChannelMonitorAvailability`): 参数 `availByModel`，类型 `map[string]*ChannelMonitorAvailability`，具体语义需要结合调用上下文。
- `primary` (`string`): 参数 `primary`，类型 `string`，具体语义需要结合调用上下文。
- `extras` (`[]string`): 参数 `extras`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `MonitorStatusSummary`

### `func buildUserViewFromSummary(m *ChannelMonitor, summary MonitorStatusSummary, primaryLatest *ChannelMonitorLatest, timelineEntries []*ChannelMonitorHistoryEntry) *UserMonitorView`

- 定义位置: [backend/internal/service/channel_monitor_aggregator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_aggregator.go:225)
- 作用: buildUserViewFromSummary 用预聚合好的 MonitorStatusSummary + 主模型 latest + timeline 装填 UserMonitorView（无 IO）。 primaryLatest 可能为 nil（该监控尚无历史）；timelineEntries 可能为空。
- 源码注释: buildUserViewFromSummary 用预聚合好的 MonitorStatusSummary + 主模型 latest + timeline 装填 UserMonitorView（无 IO）。 primaryLatest 可能为 nil（该监控尚无历史）；timelineEntries 可能为空。

参数:
- `m` (`*ChannelMonitor`): 参数 `m`，类型 `*ChannelMonitor`，具体语义需要结合调用上下文。
- `summary` (`MonitorStatusSummary`): 参数 `summary`，类型 `MonitorStatusSummary`，具体语义需要结合调用上下文。
- `primaryLatest` (`*ChannelMonitorLatest`): 参数 `primaryLatest`，类型 `*ChannelMonitorLatest`，具体语义需要结合调用上下文。
- `timelineEntries` (`[]*ChannelMonitorHistoryEntry`): 参数 `timelineEntries`，类型 `[]*ChannelMonitorHistoryEntry`，具体语义需要结合调用上下文。
返回值:
- `*UserMonitorView`

### `func buildTimelinePoints(entries []*ChannelMonitorHistoryEntry) []UserMonitorTimelinePoint`

- 定义位置: [backend/internal/service/channel_monitor_aggregator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_aggregator.go:250)
- 作用: buildTimelinePoints 把 history entry 裁剪为 timeline 点（去除 message/ID/Model，减小响应体）。
- 源码注释: buildTimelinePoints 把 history entry 裁剪为 timeline 点（去除 message/ID/Model，减小响应体）。

参数:
- `entries` (`[]*ChannelMonitorHistoryEntry`): 参数 `entries`，类型 `[]*ChannelMonitorHistoryEntry`，具体语义需要结合调用上下文。
返回值:
- `[]UserMonitorTimelinePoint`

### `func mergeModelDetails(m *ChannelMonitor, latest []*ChannelMonitorLatest, availMap map[int]map[string]*ChannelMonitorAvailability) []ModelDetail`

- 定义位置: [backend/internal/service/channel_monitor_aggregator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_aggregator.go:265)
- 作用: mergeModelDetails 合并 latest + availability 三个窗口为 ModelDetail 列表。 复用 indexLatestByModel，避免在多处重复写 build map 逻辑。
- 源码注释: mergeModelDetails 合并 latest + availability 三个窗口为 ModelDetail 列表。 复用 indexLatestByModel，避免在多处重复写 build map 逻辑。

参数:
- `m` (`*ChannelMonitor`): 参数 `m`，类型 `*ChannelMonitor`，具体语义需要结合调用上下文。
- `latest` (`[]*ChannelMonitorLatest`): 参数 `latest`，类型 `[]*ChannelMonitorLatest`，具体语义需要结合调用上下文。
- `availMap` (`map[int]map[string]*ChannelMonitorAvailability`): 参数 `availMap`，类型 `map[int]map[string]*ChannelMonitorAvailability`，具体语义需要结合调用上下文。
返回值:
- `[]ModelDetail`

## backend/internal/service/channel_monitor_challenge.go

### `func generateChallenge() monitorChallenge`

- 定义位置: [backend/internal/service/channel_monitor_challenge.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_challenge.go:37)
- 作用: generateChallenge 生成一次随机算术 challenge： - 随机两个 [monitorChallengeMin, monitorChallengeMax] 整数 - 50% 加 / 50% 减；减法用 max - min 保证非负 - 渲染 few-shot 模板 不强求加密随机：math/rand/v2 足够分散，避免 crypto/rand 的开销。
- 源码注释: generateChallenge 生成一次随机算术 challenge： - 随机两个 [monitorChallengeMin, monitorChallengeMax] 整数 - 50% 加 / 50% 减；减法用 max - min 保证非负 - 渲染 few-shot 模板 不强求加密随机：math/rand/v2 足够分散，避免 crypto/rand 的开销。

参数:
- 无参数。
返回值:
- `monitorChallenge`

### `func randIntInRange(minVal, maxVal int) int`

- 定义位置: [backend/internal/service/channel_monitor_challenge.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_challenge.go:61)
- 作用: randIntInRange 返回 [min, max] 闭区间的随机整数。
- 源码注释: randIntInRange 返回 [min, max] 闭区间的随机整数。

参数:
- `minVal` (`int`): 参数 `minVal`，类型 `int`，具体语义需要结合调用上下文。
- `maxVal` (`int`): 参数 `maxVal`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `int`

### `func validateChallenge(responseText, expected string) bool`

- 定义位置: [backend/internal/service/channel_monitor_challenge.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_challenge.go:69)
- 作用: validateChallenge 在响应文本中查找 expected 整数答案，返回是否通过校验。
- 源码注释: validateChallenge 在响应文本中查找 expected 整数答案，返回是否通过校验。

参数:
- `responseText` (`string`): 参数 `responseText`，类型 `string`，具体语义需要结合调用上下文。
- `expected` (`string`): 参数 `expected`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

## backend/internal/service/channel_monitor_checker.go

### `func newSSRFSafeHTTPClient(timeout time.Duration) *http.Client`

- 定义位置: [backend/internal/service/channel_monitor_checker.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_checker.go:28)
- 作用: newSSRFSafeHTTPClient 返回一个使用 safeDialContext 的 http.Client。 仅供监控模块对外发起请求使用——所有目标都应是公网 endpoint。
- 源码注释: newSSRFSafeHTTPClient 返回一个使用 safeDialContext 的 http.Client。 仅供监控模块对外发起请求使用——所有目标都应是公网 endpoint。

参数:
- `timeout` (`time.Duration`): 参数 `timeout`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `*http.Client`

### `func runCheckForModel(ctx context.Context, provider, endpoint, apiKey, model string, opts *CheckOptions) *CheckResult`

- 定义位置: [backend/internal/service/channel_monitor_checker.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_checker.go:56)
- 作用: runCheckForModel 对单个 (provider, model) 做一次完整检测。 不返回 error：所有失败都包装进 CheckResult.Status=error/failed。 opts 承载模板 / 监控快照带来的自定义配置。nil 等同于 "off + 无 extra headers"。
- 源码注释: runCheckForModel 对单个 (provider, model) 做一次完整检测。 不返回 error：所有失败都包装进 CheckResult.Status=error/failed。 opts 承载模板 / 监控快照带来的自定义配置。nil 等同于 "off + 无 extra headers"。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `provider` (`string`): 参数 `provider`，类型 `string`，具体语义需要结合调用上下文。
- `endpoint` (`string`): 参数 `endpoint`，类型 `string`，具体语义需要结合调用上下文。
- `apiKey` (`string`): API Key 对象。
- `model` (`string`): 模型名称。
- `opts` (`*CheckOptions`): 参数 `opts`，类型 `*CheckOptions`，具体语义需要结合调用上下文。
返回值:
- `*CheckResult`

### `func finalizeOperationalOrDegraded(res *CheckResult, latency time.Duration, latencyMs int) *CheckResult`

- 定义位置: [backend/internal/service/channel_monitor_checker.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_checker.go:109)
- 作用: finalizeOperationalOrDegraded 负责走到最后一步的 operational/degraded 判定。 拆出来是为了让 runCheckForModel 不超过 30 行。
- 源码注释: finalizeOperationalOrDegraded 负责走到最后一步的 operational/degraded 判定。 拆出来是为了让 runCheckForModel 不超过 30 行。

参数:
- `res` (`*CheckResult`): 参数 `res`，类型 `*CheckResult`，具体语义需要结合调用上下文。
- `latency` (`time.Duration`): 参数 `latency`，类型 `time.Duration`，具体语义需要结合调用上下文。
- `latencyMs` (`int`): 参数 `latencyMs`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*CheckResult`

### `func bodyOverrideMode(opts *CheckOptions) string`

- 定义位置: [backend/internal/service/channel_monitor_checker.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_checker.go:120)
- 作用: bodyOverrideMode 归一取 opts.BodyOverrideMode，nil opts / 空串都视为 off。
- 源码注释: bodyOverrideMode 归一取 opts.BodyOverrideMode，nil opts / 空串都视为 off。

参数:
- `opts` (`*CheckOptions`): 参数 `opts`，类型 `*CheckOptions`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func pingEndpointOrigin(ctx context.Context, endpoint string) *int`

- 定义位置: [backend/internal/service/channel_monitor_checker.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_checker.go:129)
- 作用: pingEndpointOrigin 对 endpoint 的 origin (scheme://host) 发起 HEAD 请求，返回耗时。 失败时返回 nil（不影响主状态判定）。
- 源码注释: pingEndpointOrigin 对 endpoint 的 origin (scheme://host) 发起 HEAD 请求，返回耗时。 失败时返回 nil（不影响主状态判定）。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `endpoint` (`string`): 参数 `endpoint`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*int`

### `func isSupportedProvider(p string) bool`

- 定义位置: [backend/internal/service/channel_monitor_checker.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_checker.go:220)
- 作用: isSupportedProvider 校验 provider 字符串是否在 adapter 表中。 供 validate.go 的 validateProvider 复用，避免两份 switch 漂移。
- 源码注释: isSupportedProvider 校验 provider 字符串是否在 adapter 表中。 供 validate.go 的 validateProvider 复用，避免两份 switch 漂移。

参数:
- `p` (`string`): 参数 `p`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func callProvider(ctx context.Context, provider, endpoint, apiKey, model, prompt string, opts *CheckOptions) (extractedText, rawBody string, status int, err error)`

- 定义位置: [backend/internal/service/channel_monitor_checker.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_checker.go:233)
- 作用: callProvider 通过 providerAdapters 分发到具体实现。 opts 承载用户的自定义 headers / body 覆盖（可为 nil）。 返回值： - extractedText: 按 textPath 抽出的成功文本，仅在 status 2xx 时有意义；非 2xx 时通常为空串 - rawBody: 完整响应体的字符串形式（已被 monitorResponseMaxBytes 截断），用于错误路径保留上游真实回包 - status: HTTP 状态码 - err: 网络 / 序列化错误
- 源码注释: callProvider 通过 providerAdapters 分发到具体实现。 opts 承载用户的自定义 headers / body 覆盖（可为 nil）。 返回值： - extractedText: 按 textPath 抽出的成功文本，仅在 status 2xx 时有意义；非 2xx 时通常为空串 - rawBody: 完整响应体的字符串形式（已被 monitorResponseMaxBytes 截断），用于错误路径保留上游真实回包 - status: HTTP 状态码 - err: 网络 / 序列化错误

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `provider` (`string`): 参数 `provider`，类型 `string`，具体语义需要结合调用上下文。
- `endpoint` (`string`): 参数 `endpoint`，类型 `string`，具体语义需要结合调用上下文。
- `apiKey` (`string`): API Key 对象。
- `model` (`string`): 模型名称。
- `prompt` (`string`): 参数 `prompt`，类型 `string`，具体语义需要结合调用上下文。
- `opts` (`*CheckOptions`): 参数 `opts`，类型 `*CheckOptions`，具体语义需要结合调用上下文。
返回值:
- `extractedText string`
- `rawBody string`
- `status int`
- `err error`

### `func mergeHeaders(base map[string]string, opts *CheckOptions) map[string]string`

- 定义位置: [backend/internal/service/channel_monitor_checker.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_checker.go:253)
- 作用: mergeHeaders 把用户自定义 headers 合并到 adapter 默认 headers 上。 用户值覆盖默认；命中黑名单（hop-by-hop / 由 http.Client 自管的）的 key 静默丢弃。
- 源码注释: mergeHeaders 把用户自定义 headers 合并到 adapter 默认 headers 上。 用户值覆盖默认；命中黑名单（hop-by-hop / 由 http.Client 自管的）的 key 静默丢弃。

参数:
- `base` (`map[string]string`): 参数 `base`，类型 `map[string]string`，具体语义需要结合调用上下文。
- `opts` (`*CheckOptions`): 参数 `opts`，类型 `*CheckOptions`，具体语义需要结合调用上下文。
返回值:
- `map[string]string`

### `func buildRequestBody(adapter providerAdapter, provider, model, prompt string, opts *CheckOptions) ([]byte, error)`

- 定义位置: [backend/internal/service/channel_monitor_checker.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_checker.go:278)
- 作用: buildRequestBody 根据 body_override_mode 构造请求 body。 - off:     adapter 默认 body - merge:   adapter 默认 body 与 BodyOverride 浅合并；BodyOverride 中命中 bodyMergeKeyDenyList[provider] 的 key 会被静默丢弃，避免破坏 challenge / model 路由 - replace: 直接 marshal BodyOverride 作为完整 body 任何 mode 返回的 []byte 都已经是合法 JSON，可直接送入 postRawJSON。
- 源码注释: buildRequestBody 根据 body_override_mode 构造请求 body。 - off:     adapter 默认 body - merge:   adapter 默认 body 与 BodyOverride 浅合并；BodyOverride 中命中 bodyMergeKeyDenyList[provider] 的 key 会被静默丢弃，避免破坏 challenge / model 路由 - replace: 直接 marshal BodyOverride 作为完整 body 任何 mode 返回的 []byte 都已经是合法 JSON，可直接送入 postRawJSON。

参数:
- `adapter` (`providerAdapter`): 参数 `adapter`，类型 `providerAdapter`，具体语义需要结合调用上下文。
- `provider` (`string`): 参数 `provider`，类型 `string`，具体语义需要结合调用上下文。
- `model` (`string`): 模型名称。
- `prompt` (`string`): 参数 `prompt`，类型 `string`，具体语义需要结合调用上下文。
- `opts` (`*CheckOptions`): 参数 `opts`，类型 `*CheckOptions`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `error`

### `func postRawJSON(ctx context.Context, fullURL string, payload []byte, headers map[string]string) ([]byte, int, error)`

- 定义位置: [backend/internal/service/channel_monitor_checker.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_checker.go:331)
- 作用: postRawJSON 发送 POST + 已序列化好的 JSON 字节，限制响应体大小，返回响应字节、HTTP status、错误。 adapter 自行 marshal 是为了精确控制字段顺序与类型，所以这里直接收 []byte 而不是 any。
- 源码注释: postRawJSON 发送 POST + 已序列化好的 JSON 字节，限制响应体大小，返回响应字节、HTTP status、错误。 adapter 自行 marshal 是为了精确控制字段顺序与类型，所以这里直接收 []byte 而不是 any。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `fullURL` (`string`): 参数 `fullURL`，类型 `string`，具体语义需要结合调用上下文。
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
- `headers` (`map[string]string`): 参数 `headers`，类型 `map[string]string`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `int`
- `error`

### `func joinURL(base, path string) string`

- 定义位置: [backend/internal/service/channel_monitor_checker.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_checker.go:357)
- 作用: joinURL 把 base origin 与 path 拼成完整 URL。 容忍 base 末尾有/无斜杠，path 必带前导斜杠。
- 源码注释: joinURL 把 base origin 与 path 拼成完整 URL。 容忍 base 末尾有/无斜杠，path 必带前导斜杠。

参数:
- `base` (`string`): 参数 `base`，类型 `string`，具体语义需要结合调用上下文。
- `path` (`string`): 参数 `path`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func extractOrigin(endpoint string) (string, error)`

- 定义位置: [backend/internal/service/channel_monitor_checker.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_checker.go:366)
- 作用: extractOrigin 从一个 endpoint URL 中提取 scheme://host[:port] 部分。
- 源码注释: extractOrigin 从一个 endpoint URL 中提取 scheme://host[:port] 部分。

参数:
- `endpoint` (`string`): 参数 `endpoint`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func sanitizeErrorMessage(msg string) string`

- 定义位置: [backend/internal/service/channel_monitor_checker.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_checker.go:405)
- 作用: sanitizeErrorMessage 擦除错误/响应文本中可能泄露的 API key。 处理两类来源： 1. URL query 中的 ?key= / ?api_key= 等（Go *url.Error 会回填完整 URL） 2. 上游 HTTP body 文本里直接出现的 sk-* / AIza* / JWT 等密钥碎片 注意：与 gemini_messages_compat_service.go 的 sanitizeUpstreamErrorMessage 关注点类似但参数集更广， 监控模块独立维护，避免互相耦合。
- 源码注释: sanitizeErrorMessage 擦除错误/响应文本中可能泄露的 API key。 处理两类来源： 1. URL query 中的 ?key= / ?api_key= 等（Go *url.Error 会回填完整 URL） 2. 上游 HTTP body 文本里直接出现的 sk-* / AIza* / JWT 等密钥碎片 注意：与 gemini_messages_compat_service.go 的 sanitizeUpstreamErrorMessage 关注点类似但参数集更广， 监控模块独立维护，避免互相耦合。

参数:
- `msg` (`string`): 参数 `msg`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func truncateMessage(msg string) string`

- 定义位置: [backend/internal/service/channel_monitor_checker.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_checker.go:417)
- 作用: truncateMessage 把消息按 monitorMessageMaxBytes 截断，避免 DB 列溢出与日志过长。
- 源码注释: truncateMessage 把消息按 monitorMessageMaxBytes 截断，避免 DB 列溢出与日志过长。

参数:
- `msg` (`string`): 参数 `msg`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func truncateForErrorBody(body string) string`

- 定义位置: [backend/internal/service/channel_monitor_checker.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_checker.go:432)
- 作用: truncateForErrorBody 把上游错误响应 body 压到 monitorErrorBodySnippetMaxBytes 以内， 并顺手把连续空白折成一个空格：上游 HTML 错误页常含大量缩进/换行，保留会浪费预算。 被 truncateMessage 做最终总截断兜底，所以这里只负责 body 自身的精简。
- 源码注释: truncateForErrorBody 把上游错误响应 body 压到 monitorErrorBodySnippetMaxBytes 以内， 并顺手把连续空白折成一个空格：上游 HTML 错误页常含大量缩进/换行，保留会浪费预算。 被 truncateMessage 做最终总截断兜底，所以这里只负责 body 自身的精简。

参数:
- `body` (`string`): 原始请求体或响应体字节内容。
返回值:
- `string`

## backend/internal/service/channel_monitor_runner.go

### `func NewChannelMonitorRunner(svc *ChannelMonitorService, settingService *SettingService) *ChannelMonitorRunner`

- 定义位置: [backend/internal/service/channel_monitor_runner.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_runner.go:79)
- 作用: NewChannelMonitorRunner 构造调度器。Start 在 wire 中调用一次。 settingService 用于在每次 fire 前读取功能开关；传 nil 时视为总是启用（兼容测试）。 pool 在构造时即建好：避免 Start 在 mu 内赋值、fire/Stop 在 mu 外读取的竞态隐患， 且 pond.NewPool 创建本身近似零开销，提前建池不会浪费资源。
- 源码注释: NewChannelMonitorRunner 构造调度器。Start 在 wire 中调用一次。 settingService 用于在每次 fire 前读取功能开关；传 nil 时视为总是启用（兼容测试）。 pool 在构造时即建好：避免 Start 在 mu 内赋值、fire/Stop 在 mu 外读取的竞态隐患， 且 pond.NewPool 创建本身近似零开销，提前建池不会浪费资源。

参数:
- `svc` (`*ChannelMonitorService`): 参数 `svc`，类型 `*ChannelMonitorService`，具体语义需要结合调用上下文。
- `settingService` (`*SettingService`): 参数 `settingService`，类型 `*SettingService`，具体语义需要结合调用上下文。
返回值:
- `*ChannelMonitorRunner`

### `func newChannelMonitorRunner(svc monitorRunnerSvc, settingService *SettingService) *ChannelMonitorRunner`

- 定义位置: [backend/internal/service/channel_monitor_runner.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_runner.go:84)
- 作用: newChannelMonitorRunner 内部构造，接受最小化接口，便于单元测试注入 stub。
- 源码注释: newChannelMonitorRunner 内部构造，接受最小化接口，便于单元测试注入 stub。

参数:
- `svc` (`monitorRunnerSvc`): 参数 `svc`，类型 `monitorRunnerSvc`，具体语义需要结合调用上下文。
- `settingService` (`*SettingService`): 参数 `settingService`，类型 `*SettingService`，具体语义需要结合调用上下文。
返回值:
- `*ChannelMonitorRunner`

## backend/internal/service/channel_monitor_service.go

### `func NewChannelMonitorService(repo ChannelMonitorRepository, encryptor SecretEncryptor) *ChannelMonitorService`

- 定义位置: [backend/internal/service/channel_monitor_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_service.go:70)
- 作用: NewChannelMonitorService 创建渠道监控服务实例。
- 源码注释: NewChannelMonitorService 创建渠道监控服务实例。

参数:
- `repo` (`ChannelMonitorRepository`): 参数 `repo`，类型 `ChannelMonitorRepository`，具体语义需要结合调用上下文。
- `encryptor` (`SecretEncryptor`): 参数 `encryptor`，类型 `SecretEncryptor`，具体语义需要结合调用上下文。
返回值:
- `*ChannelMonitorService`

### `func validateCreateParams(p ChannelMonitorCreateParams) error`

- 定义位置: [backend/internal/service/channel_monitor_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_service.go:149)
- 作用: validateCreateParams 把 Create 入参的所有校验聚拢为一个函数，避免 Create 主体超过 30 行。
- 源码注释: validateCreateParams 把 Create 入参的所有校验聚拢为一个函数，避免 Create 主体超过 30 行。

参数:
- `p` (`ChannelMonitorCreateParams`): 参数 `p`，类型 `ChannelMonitorCreateParams`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func applyMonitorUpdate(existing *ChannelMonitor, p ChannelMonitorUpdateParams) error`

- 定义位置: [backend/internal/service/channel_monitor_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_service.go:471)
- 作用: applyMonitorUpdate 把 update params 中非 nil 的字段应用到 existing 上。 APIKey 字段在调用方单独处理（涉及加密）。 行数稍超过 30：这是逐字段平铺的 dispatcher，每个 if 都是 1-3 行的"非 nil 则覆盖"模式， 拆分反而会增加跳转噪音、影响可读性，故保留为单函数。
- 源码注释: applyMonitorUpdate 把 update params 中非 nil 的字段应用到 existing 上。 APIKey 字段在调用方单独处理（涉及加密）。 行数稍超过 30：这是逐字段平铺的 dispatcher，每个 if 都是 1-3 行的"非 nil 则覆盖"模式， 拆分反而会增加跳转噪音、影响可读性，故保留为单函数。

参数:
- `existing` (`*ChannelMonitor`): 参数 `existing`，类型 `*ChannelMonitor`，具体语义需要结合调用上下文。
- `p` (`ChannelMonitorUpdateParams`): 参数 `p`，类型 `ChannelMonitorUpdateParams`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func applyMonitorAdvancedUpdate(existing *ChannelMonitor, p ChannelMonitorUpdateParams) error`

- 定义位置: [backend/internal/service/channel_monitor_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_service.go:509)
- 作用: applyMonitorAdvancedUpdate 处理自定义请求快照相关字段，从 applyMonitorUpdate 拆出避免过长。
- 源码注释: applyMonitorAdvancedUpdate 处理自定义请求快照相关字段，从 applyMonitorUpdate 拆出避免过长。

参数:
- `existing` (`*ChannelMonitor`): 参数 `existing`，类型 `*ChannelMonitor`，具体语义需要结合调用上下文。
- `p` (`ChannelMonitorUpdateParams`): 参数 `p`，类型 `ChannelMonitorUpdateParams`，具体语义需要结合调用上下文。
返回值:
- `error`

## backend/internal/service/channel_monitor_ssrf.go

### `func mustParseCIDRs(cidrs []string) []*net.IPNet`

- 定义位置: [backend/internal/service/channel_monitor_ssrf.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_ssrf.go:47)
- 作用: mustParseCIDRs 在包初始化时解析 CIDR 字符串，失败 panic。
- 源码注释: mustParseCIDRs 在包初始化时解析 CIDR 字符串，失败 panic。

参数:
- `cidrs` (`[]string`): 参数 `cidrs`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `[]*net.IPNet`

### `func isBlockedHostname(hostname string) bool`

- 定义位置: [backend/internal/service/channel_monitor_ssrf.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_ssrf.go:60)
- 作用: isBlockedHostname 判断 hostname 是否命中黑名单。
- 源码注释: isBlockedHostname 判断 hostname 是否命中黑名单。

参数:
- `hostname` (`string`): 参数 `hostname`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func isPrivateIP(ip net.IP) bool`

- 定义位置: [backend/internal/service/channel_monitor_ssrf.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_ssrf.go:69)
- 作用: isPrivateIP 判断 IP 是否落在禁止段（loopback/RFC1918/link-local/ULA 等）。
- 源码注释: isPrivateIP 判断 IP 是否落在禁止段（loopback/RFC1918/link-local/ULA 等）。

参数:
- `ip` (`net.IP`): 参数 `ip`，类型 `net.IP`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func isPrivateOrLoopbackHost(ctx context.Context, hostname string) (bool, error)`

- 定义位置: [backend/internal/service/channel_monitor_ssrf.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_ssrf.go:88)
- 作用: isPrivateOrLoopbackHost 解析 hostname 的所有 A/AAAA 记录， 任一 IP 落在私网/loopback 段即认为不安全。 hostname 是 IP 字面量时也走同一路径。
- 源码注释: isPrivateOrLoopbackHost 解析 hostname 的所有 A/AAAA 记录， 任一 IP 落在私网/loopback 段即认为不安全。 hostname 是 IP 字面量时也走同一路径。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `hostname` (`string`): 参数 `hostname`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`
- `error`

### `func safeDialContext(ctx context.Context, network, address string) (net.Conn, error)`

- 定义位置: [backend/internal/service/channel_monitor_ssrf.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_ssrf.go:114)
- 作用: safeDialContext 在真实 dial 前再次校验目标 IP，防止 DNS rebinding。 解析 hostname 后逐个 IP 尝试连接，命中私网即拒绝（即便 validateEndpoint 时返回的是公网 IP）。
- 源码注释: safeDialContext 在真实 dial 前再次校验目标 IP，防止 DNS rebinding。 解析 hostname 后逐个 IP 尝试连接，命中私网即拒绝（即便 validateEndpoint 时返回的是公网 IP）。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `network` (`string`): 参数 `network`，类型 `string`，具体语义需要结合调用上下文。
- `address` (`string`): 参数 `address`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `net.Conn`
- `error`

## backend/internal/service/channel_monitor_template_service.go

### `func NewChannelMonitorRequestTemplateService(repo ChannelMonitorRequestTemplateRepository) *ChannelMonitorRequestTemplateService`

- 定义位置: [backend/internal/service/channel_monitor_template_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_template_service.go:43)
- 作用: NewChannelMonitorRequestTemplateService 创建模板 service。
- 源码注释: NewChannelMonitorRequestTemplateService 创建模板 service。

参数:
- `repo` (`ChannelMonitorRequestTemplateRepository`): 参数 `repo`，类型 `ChannelMonitorRequestTemplateRepository`，具体语义需要结合调用上下文。
返回值:
- `*ChannelMonitorRequestTemplateService`

### `func validateTemplateCreateParams(p ChannelMonitorRequestTemplateCreateParams) error`

- 定义位置: [backend/internal/service/channel_monitor_template_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_template_service.go:140)
- 作用: validateTemplateCreateParams 聚合 create 入参校验，避免函数超过 30 行。
- 源码注释: validateTemplateCreateParams 聚合 create 入参校验，避免函数超过 30 行。

参数:
- `p` (`ChannelMonitorRequestTemplateCreateParams`): 参数 `p`，类型 `ChannelMonitorRequestTemplateCreateParams`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func applyTemplateUpdate(existing *ChannelMonitorRequestTemplate, p ChannelMonitorRequestTemplateUpdateParams) error`

- 定义位置: [backend/internal/service/channel_monitor_template_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_template_service.go:157)
- 作用: applyTemplateUpdate 把 update params 中非 nil 字段应用到 existing 上。
- 源码注释: applyTemplateUpdate 把 update params 中非 nil 字段应用到 existing 上。

参数:
- `existing` (`*ChannelMonitorRequestTemplate`): 参数 `existing`，类型 `*ChannelMonitorRequestTemplate`，具体语义需要结合调用上下文。
- `p` (`ChannelMonitorRequestTemplateUpdateParams`): 参数 `p`，类型 `ChannelMonitorRequestTemplateUpdateParams`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func validateBodyModeParams(mode string, body map[string]any) error`

- 定义位置: [backend/internal/service/channel_monitor_template_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_template_service.go:192)
- 作用: validateBodyModeParams 校验 body_override_mode 合法，且 merge/replace 模式下 body_override 非空。
- 源码注释: validateBodyModeParams 校验 body_override_mode 合法，且 merge/replace 模式下 body_override 非空。

参数:
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
- `body` (`map[string]any`): 原始请求体或响应体字节内容。
返回值:
- `error`

### `func IsForbiddenHeaderName(name string) bool`

- 定义位置: [backend/internal/service/channel_monitor_template_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_template_service.go:220)
- 作用: IsForbiddenHeaderName 对外暴露，checker 运行时也会再过滤一次做兜底。
- 源码注释: IsForbiddenHeaderName 对外暴露，checker 运行时也会再过滤一次做兜底。

参数:
- `name` (`string`): 名称字段或展示名称。
返回值:
- `bool`

### `func validateExtraHeaders(h map[string]string) error`

- 定义位置: [backend/internal/service/channel_monitor_template_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_template_service.go:225)
- 作用: validateExtraHeaders 校验 header 名字格式 + 黑名单。保存时就拒绝非法 header，早失败。
- 源码注释: validateExtraHeaders 校验 header 名字格式 + 黑名单。保存时就拒绝非法 header，早失败。

参数:
- `h` (`map[string]string`): 参数 `h`，类型 `map[string]string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func emptyHeadersIfNil(h map[string]string) map[string]string`

- 定义位置: [backend/internal/service/channel_monitor_template_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_template_service.go:238)
- 作用: emptyHeadersIfNil 把 nil map 归一成空 map（repo 层写库时 JSONB 需要非 nil）。
- 源码注释: emptyHeadersIfNil 把 nil map 归一成空 map（repo 层写库时 JSONB 需要非 nil）。

参数:
- `h` (`map[string]string`): 参数 `h`，类型 `map[string]string`，具体语义需要结合调用上下文。
返回值:
- `map[string]string`

### `func defaultBodyMode(mode string) string`

- 定义位置: [backend/internal/service/channel_monitor_template_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_template_service.go:246)
- 作用: defaultBodyMode 空串归一为 off。
- 源码注释: defaultBodyMode 空串归一为 off。

参数:
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/channel_monitor_validate.go

### `func validateProvider(p string) error`

- 定义位置: [backend/internal/service/channel_monitor_validate.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_validate.go:14)
- 作用: validateProvider 校验 provider 字符串。 唯一来源于 providerAdapters：新增 provider 只需要在 channel_monitor_checker.go 注册 adapter。
- 源码注释: validateProvider 校验 provider 字符串。 唯一来源于 providerAdapters：新增 provider 只需要在 channel_monitor_checker.go 注册 adapter。

参数:
- `p` (`string`): 参数 `p`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func validateInterval(sec int) error`

- 定义位置: [backend/internal/service/channel_monitor_validate.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_validate.go:22)
- 作用: validateInterval 校验 interval_seconds 范围。
- 源码注释: validateInterval 校验 interval_seconds 范围。

参数:
- `sec` (`int`): 参数 `sec`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func validateEndpoint(ep string) error`

- 定义位置: [backend/internal/service/channel_monitor_validate.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_validate.go:37)
- 作用: validateEndpoint 校验 endpoint： - scheme 强制 https（拒绝 http，避免明文凭证 + 部分 SSRF 利用面） - 必须为 origin（无 path/query/fragment），防止用户填 https://api.openai.com/v1 导致 joinURL 拼出 /v1/v1/chat/completions - hostname 不能是 localhost/metadata 等已知元数据 hostname - 解析所有 IP，任一落在 loopback/RFC1918/link-local/ULA 段即拒绝（防 SSRF） 错误信息不暴露具体 IP / hostname，避免泄露内网拓扑。
- 源码注释: validateEndpoint 校验 endpoint： - scheme 强制 https（拒绝 http，避免明文凭证 + 部分 SSRF 利用面） - 必须为 origin（无 path/query/fragment），防止用户填 https://api.openai.com/v1 导致 joinURL 拼出 /v1/v1/chat/completions - hostname 不能是 localhost/metadata 等已知元数据 hostname - 解析所有 IP，任一落在 loopback/RFC1918/link-local/ULA 段即拒绝（防 SSRF） 错误信息不暴露具体 IP / hostname，避免泄露内网拓扑。

参数:
- `ep` (`string`): 参数 `ep`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func normalizeEndpoint(ep string) string`

- 定义位置: [backend/internal/service/channel_monitor_validate.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_validate.go:74)
- 作用: normalizeEndpoint 去除前后空白与末尾 `/`，保证存储统一为 origin。 validateEndpoint 已确保格式合法（仅 origin），这里只做最终归一化。
- 源码注释: normalizeEndpoint 去除前后空白与末尾 `/`，保证存储统一为 origin。 validateEndpoint 已确保格式合法（仅 origin），这里只做最终归一化。

参数:
- `ep` (`string`): 参数 `ep`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func normalizeModels(in []string) []string`

- 定义位置: [backend/internal/service/channel_monitor_validate.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_validate.go:81)
- 作用: normalizeModels 去除空白、重复模型名。保留输入顺序（map 的迭代顺序无关）。
- 源码注释: normalizeModels 去除空白、重复模型名。保留输入顺序（map 的迭代顺序无关）。

参数:
- `in` (`[]string`): 参数 `in`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `[]string`

## backend/internal/service/channel_service.go

### `func NewChannelService(repo ChannelRepository, groupRepo GroupRepository, authCacheInvalidator APIKeyAuthCacheInvalidator, pricingService *PricingService) *ChannelService`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:155)
- 作用: NewChannelService 创建渠道服务实例。 pricingService 仅供 ListAvailable 在渠道未配置定价时回落到全局 LiteLLM 数据； 计费热路径走独立的 ModelPricingResolver，与此参数无关。可传 nil。
- 源码注释: NewChannelService 创建渠道服务实例。 pricingService 仅供 ListAvailable 在渠道未配置定价时回落到全局 LiteLLM 数据； 计费热路径走独立的 ModelPricingResolver，与此参数无关。可传 nil。

参数:
- `repo` (`ChannelRepository`): 参数 `repo`，类型 `ChannelRepository`，具体语义需要结合调用上下文。
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
- `authCacheInvalidator` (`APIKeyAuthCacheInvalidator`): 参数 `authCacheInvalidator`，类型 `APIKeyAuthCacheInvalidator`，具体语义需要结合调用上下文。
- `pricingService` (`*PricingService`): 参数 `pricingService`，类型 `*PricingService`，具体语义需要结合调用上下文。
返回值:
- `*ChannelService`

### `func newEmptyChannelCache() *channelCache`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:193)
- 作用: newEmptyChannelCache 创建空的渠道缓存（所有 map 已初始化）
- 源码注释: newEmptyChannelCache 创建空的渠道缓存（所有 map 已初始化）

参数:
- 无参数。
返回值:
- `*channelCache`

### `func expandPricingToCache(cache *channelCache, ch *Channel, gid int64, platform string)`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:208)
- 作用: expandPricingToCache 将渠道的模型定价展开到缓存（按分组+平台维度）。 各平台严格独立：antigravity 分组只匹配 antigravity 定价，不会匹配 anthropic/gemini 的定价。 查找时通过 lookupPricingAcrossPlatforms() 在本平台内查找。
- 源码注释: expandPricingToCache 将渠道的模型定价展开到缓存（按分组+平台维度）。 各平台严格独立：antigravity 分组只匹配 antigravity 定价，不会匹配 anthropic/gemini 的定价。 查找时通过 lookupPricingAcrossPlatforms() 在本平台内查找。

参数:
- `cache` (`*channelCache`): 参数 `cache`，类型 `*channelCache`，具体语义需要结合调用上下文。
- `ch` (`*Channel`): 参数 `ch`，类型 `*Channel`，具体语义需要结合调用上下文。
- `gid` (`int64`): 参数 `gid`，类型 `int64`，具体语义需要结合调用上下文。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func expandMappingToCache(cache *channelCache, ch *Channel, gid int64, platform string)`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:234)
- 作用: expandMappingToCache 将渠道的模型映射展开到缓存（按分组+平台维度）。 各平台严格独立：antigravity 分组只匹配 antigravity 映射。
- 源码注释: expandMappingToCache 将渠道的模型映射展开到缓存（按分组+平台维度）。 各平台严格独立：antigravity 分组只匹配 antigravity 映射。

参数:
- `cache` (`*channelCache`): 参数 `cache`，类型 `*channelCache`，具体语义需要结合调用上下文。
- `ch` (`*Channel`): 参数 `ch`，类型 `*Channel`，具体语义需要结合调用上下文。
- `gid` (`int64`): 参数 `gid`，类型 `int64`，具体语义需要结合调用上下文。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func populateChannelCache(channels []Channel, groupPlatforms map[int64]string) *channelCache`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:311)
- 作用: populateChannelCache 将渠道列表和分组平台映射填充到缓存快照中。 装填时对每个 Channel 统一归一化 BillingModelSource，让缓存命中的所有下游 （gateway routing / billing / 未来任何 cache-backed 读路径）都拿到已归一化的实体， 避免"每个出口各自记得 normalize"反模式。
- 源码注释: populateChannelCache 将渠道列表和分组平台映射填充到缓存快照中。 装填时对每个 Channel 统一归一化 BillingModelSource，让缓存命中的所有下游 （gateway routing / billing / 未来任何 cache-backed 读路径）都拿到已归一化的实体， 避免"每个出口各自记得 normalize"反模式。

参数:
- `channels` (`[]Channel`): 参数 `channels`，类型 `[]Channel`，具体语义需要结合调用上下文。
- `groupPlatforms` (`map[int64]string`): 参数 `groupPlatforms`，类型 `map[int64]string`，具体语义需要结合调用上下文。
返回值:
- `*channelCache`

### `func isPlatformPricingMatch(groupPlatform, pricingPlatform string) bool`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:336)
- 作用: isPlatformPricingMatch 判断定价条目的平台是否匹配分组平台。 各平台（antigravity / anthropic / gemini / openai）严格独立，不跨平台匹配。
- 源码注释: isPlatformPricingMatch 判断定价条目的平台是否匹配分组平台。 各平台（antigravity / anthropic / gemini / openai）严格独立，不跨平台匹配。

参数:
- `groupPlatform` (`string`): 参数 `groupPlatform`，类型 `string`，具体语义需要结合调用上下文。
- `pricingPlatform` (`string`): 参数 `pricingPlatform`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func matchingPlatforms(groupPlatform string) []string`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:342)
- 作用: matchingPlatforms 返回分组平台对应的可匹配平台列表。 各平台严格独立，只返回自身。
- 源码注释: matchingPlatforms 返回分组平台对应的可匹配平台列表。 各平台严格独立，只返回自身。

参数:
- `groupPlatform` (`string`): 参数 `groupPlatform`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]string`

### `func lookupPricingAcrossPlatforms(cache *channelCache, groupID int64, groupPlatform, modelLower string) *ChannelModelPricing`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:381)
- 作用: lookupPricingAcrossPlatforms 在分组平台内查找模型定价。 各平台严格独立，只在本平台内查找（先精确匹配，再通配符）。
- 源码注释: lookupPricingAcrossPlatforms 在分组平台内查找模型定价。 各平台严格独立，只在本平台内查找（先精确匹配，再通配符）。

参数:
- `cache` (`*channelCache`): 参数 `cache`，类型 `*channelCache`，具体语义需要结合调用上下文。
- `groupID` (`int64`): 目标分组 ID。
- `groupPlatform` (`string`): 参数 `groupPlatform`，类型 `string`，具体语义需要结合调用上下文。
- `modelLower` (`string`): 参数 `modelLower`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*ChannelModelPricing`

### `func lookupMappingAcrossPlatforms(cache *channelCache, groupID int64, groupPlatform, modelLower string) string`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:399)
- 作用: lookupMappingAcrossPlatforms 在分组平台内查找模型映射。 逻辑与 lookupPricingAcrossPlatforms 相同：先精确查找，再通配符。
- 源码注释: lookupMappingAcrossPlatforms 在分组平台内查找模型映射。 逻辑与 lookupPricingAcrossPlatforms 相同：先精确查找，再通配符。

参数:
- `cache` (`*channelCache`): 参数 `cache`，类型 `*channelCache`，具体语义需要结合调用上下文。
- `groupID` (`int64`): 目标分组 ID。
- `groupPlatform` (`string`): 参数 `groupPlatform`，类型 `string`，具体语义需要结合调用上下文。
- `modelLower` (`string`): 参数 `modelLower`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func resolveMapping(lk *channelLookup, groupID int64, model string) ChannelMappingResult`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:528)
- 作用: resolveMapping 基于已查找的渠道信息解析模型映射。 antigravity 分组依次尝试所有匹配平台，确保跨平台同名映射各自独立。
- 源码注释: resolveMapping 基于已查找的渠道信息解析模型映射。 antigravity 分组依次尝试所有匹配平台，确保跨平台同名映射各自独立。

参数:
- `lk` (`*channelLookup`): 参数 `lk`，类型 `*channelLookup`，具体语义需要结合调用上下文。
- `groupID` (`int64`): 目标分组 ID。
- `model` (`string`): 模型名称。
返回值:
- `ChannelMappingResult`

### `func checkRestricted(lk *channelLookup, groupID int64, model string) bool`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:548)
- 作用: checkRestricted 基于已查找的渠道信息检查模型是否被限制。 只在本平台的定价列表中查找。
- 源码注释: checkRestricted 基于已查找的渠道信息检查模型是否被限制。 只在本平台的定价列表中查找。

参数:
- `lk` (`*channelLookup`): 参数 `lk`，类型 `*channelLookup`，具体语义需要结合调用上下文。
- `groupID` (`int64`): 目标分组 ID。
- `model` (`string`): 模型名称。
返回值:
- `bool`

### `func ReplaceModelInBody(body []byte, newModel string) []byte`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:561)
- 作用: ReplaceModelInBody 替换请求体 JSON 中的 model 字段。
- 源码注释: ReplaceModelInBody 替换请求体 JSON 中的 model 字段。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `newModel` (`string`): 参数 `newModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]byte`

### `func validateChannelConfig(pricing []ChannelModelPricing, mapping map[string]map[string]string) error`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:577)
- 作用: validateChannelConfig 校验渠道的定价和映射配置（冲突检测 + 区间校验 + 计费模式校验）。 Create 和 Update 共用此函数，避免重复。
- 源码注释: validateChannelConfig 校验渠道的定价和映射配置（冲突检测 + 区间校验 + 计费模式校验）。 Create 和 Update 共用此函数，避免重复。

参数:
- `pricing` (`[]ChannelModelPricing`): 参数 `pricing`，类型 `[]ChannelModelPricing`，具体语义需要结合调用上下文。
- `mapping` (`map[string]map[string]string`): 参数 `mapping`，类型 `map[string]map[string]string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func validatePricingEntries(pricing []ChannelModelPricing) error`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:586)
- 作用: validatePricingEntries 校验定价条目（冲突检测 + 区间校验 + 计费模式校验）， 同时用于主渠道定价和 account_stats_pricing_rules 的内部定价。
- 源码注释: validatePricingEntries 校验定价条目（冲突检测 + 区间校验 + 计费模式校验）， 同时用于主渠道定价和 account_stats_pricing_rules 的内部定价。

参数:
- `pricing` (`[]ChannelModelPricing`): 参数 `pricing`，类型 `[]ChannelModelPricing`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func validatePricingBillingMode(pricing []ChannelModelPricing) error`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:597)
- 作用: validatePricingBillingMode 校验计费模式配置：按次/图片模式必须配价格或区间，所有价格字段不能为负，区间至少有一个价格字段。
- 源码注释: validatePricingBillingMode 校验计费模式配置：按次/图片模式必须配价格或区间，所有价格字段不能为负，区间至少有一个价格字段。

参数:
- `pricing` (`[]ChannelModelPricing`): 参数 `pricing`，类型 `[]ChannelModelPricing`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func checkBillingModeRequirements(p ChannelModelPricing) error`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:612)
- 作用: 处理 `checkBillingModeRequirements` 相关的内部逻辑。

参数:
- `p` (`ChannelModelPricing`): 参数 `p`，类型 `ChannelModelPricing`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func checkPricesNotNegative(p ChannelModelPricing) error`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:624)
- 作用: 处理 `checkPricesNotNegative` 相关的内部逻辑。

参数:
- `p` (`ChannelModelPricing`): 参数 `p`，类型 `ChannelModelPricing`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func checkIntervalsHavePrices(p ChannelModelPricing) error`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:644)
- 作用: 处理 `checkIntervalsHavePrices` 相关的内部逻辑。

参数:
- `p` (`ChannelModelPricing`): 参数 `p`，类型 `ChannelModelPricing`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func formatMaxTokens(max *int) string`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:659)
- 作用: 处理 `formatMaxTokens` 相关的内部逻辑。

参数:
- `max` (`*int`): 参数 `max`，类型 `*int`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func conflictsBetween(a, b modelEntry) bool`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:901)
- 作用: conflictsBetween 检查两个模型模式是否冲突
- 源码注释: conflictsBetween 检查两个模型模式是否冲突

参数:
- `a` (`modelEntry`): 参数 `a`，类型 `modelEntry`，具体语义需要结合调用上下文。
- `b` (`modelEntry`): 参数 `b`，类型 `modelEntry`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func toModelEntry(pattern string) modelEntry`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:916)
- 作用: toModelEntry 将模型名转换为 modelEntry
- 源码注释: toModelEntry 将模型名转换为 modelEntry

参数:
- `pattern` (`string`): 参数 `pattern`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `modelEntry`

### `func validateNoConflictingModels(pricingList []ChannelModelPricing) error`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:923)
- 作用: validateNoConflictingModels 检查定价列表中是否有冲突模型模式（同一平台下）。 冲突包括：精确重复、通配符之间的前缀包含、通配符与精确名的前缀匹配。
- 源码注释: validateNoConflictingModels 检查定价列表中是否有冲突模型模式（同一平台下）。 冲突包括：精确重复、通配符之间的前缀包含、通配符与精确名的前缀匹配。

参数:
- `pricingList` (`[]ChannelModelPricing`): 参数 `pricingList`，类型 `[]ChannelModelPricing`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func validateNoConflictingMappings(mapping map[string]map[string]string) error`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:939)
- 作用: validateNoConflictingMappings 检查模型映射中是否有冲突的源模式
- 源码注释: validateNoConflictingMappings 检查模型映射中是否有冲突的源模式

参数:
- `mapping` (`map[string]map[string]string`): 参数 `mapping`，类型 `map[string]map[string]string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func validatePricingIntervals(pricingList []ChannelModelPricing) error`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:952)
- 作用: 处理 `validatePricingIntervals` 相关的内部逻辑。

参数:
- `pricingList` (`[]ChannelModelPricing`): 参数 `pricingList`，类型 `[]ChannelModelPricing`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func detectConflicts(entries []modelEntry, platform, errCode, label string) error`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:966)
- 作用: detectConflicts 在一组 modelEntry 中检测冲突，返回带有 errCode 和 label 的错误
- 源码注释: detectConflicts 在一组 modelEntry 中检测冲突，返回带有 errCode 和 label 的错误

参数:
- `entries` (`[]modelEntry`): 参数 `entries`，类型 `[]modelEntry`，具体语义需要结合调用上下文。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `errCode` (`string`): 参数 `errCode`，类型 `string`，具体语义需要结合调用上下文。
- `label` (`string`): 参数 `label`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

## backend/internal/service/claude_code_validator.go

### `func NewClaudeCodeValidator() *ClaudeCodeValidator`

- 定义位置: [backend/internal/service/claude_code_validator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/claude_code_validator.go:51)
- 作用: NewClaudeCodeValidator 创建验证器实例
- 源码注释: NewClaudeCodeValidator 创建验证器实例

参数:
- 无参数。
返回值:
- `*ClaudeCodeValidator`

### `func normalizePrompt(text string) string`

- 定义位置: [backend/internal/service/claude_code_validator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/claude_code_validator.go:188)
- 作用: normalizePrompt 标准化提示词文本（去除多余空白）
- 源码注释: normalizePrompt 标准化提示词文本（去除多余空白）

参数:
- `text` (`string`): 参数 `text`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func diceCoefficient(a, b string) float64`

- 定义位置: [backend/internal/service/claude_code_validator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/claude_code_validator.go:196)
- 作用: diceCoefficient 计算两个字符串的 Dice 系数（Sørensen–Dice coefficient） 这是 string-similarity 库使用的算法 公式: 2 * |intersection| / (|bigrams(a)| + |bigrams(b)|)
- 源码注释: diceCoefficient 计算两个字符串的 Dice 系数（Sørensen–Dice coefficient） 这是 string-similarity 库使用的算法 公式: 2 * |intersection| / (|bigrams(a)| + |bigrams(b)|)

参数:
- `a` (`string`): 参数 `a`，类型 `string`，具体语义需要结合调用上下文。
- `b` (`string`): 参数 `b`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `float64`

### `func getBigrams(s string) map[string]int`

- 定义位置: [backend/internal/service/claude_code_validator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/claude_code_validator.go:239)
- 作用: getBigrams 获取字符串的所有 bigrams（相邻字符对）
- 源码注释: getBigrams 获取字符串的所有 bigrams（相邻字符对）

参数:
- `s` (`string`): 参数 `s`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `map[string]int`

### `func IsClaudeCodeClient(ctx context.Context) bool`

- 定义位置: [backend/internal/service/claude_code_validator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/claude_code_validator.go:263)
- 作用: IsClaudeCodeClient 从 context 中获取 Claude Code 客户端标识
- 源码注释: IsClaudeCodeClient 从 context 中获取 Claude Code 客户端标识

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func SetClaudeCodeClient(ctx context.Context, isClaudeCode bool) context.Context`

- 定义位置: [backend/internal/service/claude_code_validator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/claude_code_validator.go:271)
- 作用: SetClaudeCodeClient 将 Claude Code 客户端标识设置到 context 中
- 源码注释: SetClaudeCodeClient 将 Claude Code 客户端标识设置到 context 中

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `isClaudeCode` (`bool`): 布尔控制参数 `isClaudeCode`，用于开关或条件判断。
返回值:
- `context.Context`

### `func SetClaudeCodeVersion(ctx context.Context, version string) context.Context`

- 定义位置: [backend/internal/service/claude_code_validator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/claude_code_validator.go:282)
- 作用: SetClaudeCodeVersion 将 Claude Code 版本号设置到 context 中
- 源码注释: SetClaudeCodeVersion 将 Claude Code 版本号设置到 context 中

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `version` (`string`): 参数 `version`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `context.Context`

### `func GetClaudeCodeVersion(ctx context.Context) string`

- 定义位置: [backend/internal/service/claude_code_validator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/claude_code_validator.go:287)
- 作用: GetClaudeCodeVersion 从 context 中获取 Claude Code 版本号
- 源码注释: GetClaudeCodeVersion 从 context 中获取 Claude Code 版本号

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `string`

### `func CompareVersions(a, b string) int`

- 定义位置: [backend/internal/service/claude_code_validator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/claude_code_validator.go:296)
- 作用: CompareVersions 比较两个 semver 版本号 返回: -1 (a < b), 0 (a == b), 1 (a > b)
- 源码注释: CompareVersions 比较两个 semver 版本号 返回: -1 (a < b), 0 (a == b), 1 (a > b)

参数:
- `a` (`string`): 参数 `a`，类型 `string`，具体语义需要结合调用上下文。
- `b` (`string`): 参数 `b`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `int`

### `func parseSemver(v string) [3]int`

- 定义位置: [backend/internal/service/claude_code_validator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/claude_code_validator.go:311)
- 作用: parseSemver 解析 semver 版本号为 [major, minor, patch]
- 源码注释: parseSemver 解析 semver 版本号为 [major, minor, patch]

参数:
- `v` (`string`): 参数 `v`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[3]int`

## backend/internal/service/claude_token_provider.go

### `func NewClaudeTokenProvider(accountRepo AccountRepository, tokenCache ClaudeTokenCache, oauthService *OAuthService) *ClaudeTokenProvider`

- 定义位置: [backend/internal/service/claude_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/claude_token_provider.go:30)
- 作用: 构造 `ClaudeTokenProvider` 实例。

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `tokenCache` (`ClaudeTokenCache`): 参数 `tokenCache`，类型 `ClaudeTokenCache`，具体语义需要结合调用上下文。
- `oauthService` (`*OAuthService`): 参数 `oauthService`，类型 `*OAuthService`，具体语义需要结合调用上下文。
返回值:
- `*ClaudeTokenProvider`

## backend/internal/service/codex_image_generation_bridge.go

### `func boolOverridePtr(v bool) *bool`

- 定义位置: [backend/internal/service/codex_image_generation_bridge.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/codex_image_generation_bridge.go:7)
- 作用: 处理 `boolOverridePtr` 相关的内部逻辑。

参数:
- `v` (`bool`): 参数 `v`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*bool`

### `func boolOverrideFromMap(values map[string]any, keys ...string) *bool`

- 定义位置: [backend/internal/service/codex_image_generation_bridge.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/codex_image_generation_bridge.go:11)
- 作用: 处理 `boolOverrideFromMap` 相关的内部逻辑。

参数:
- `values` (`map[string]any`): 参数 `values`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `keys` (`...string`): 参数 `keys`，类型 `...string`，具体语义需要结合调用上下文。
返回值:
- `*bool`

### `func platformBoolOverride(values map[string]any, key string, platform string) *bool`

- 定义位置: [backend/internal/service/codex_image_generation_bridge.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/codex_image_generation_bridge.go:23)
- 作用: 处理 `platformBoolOverride` 相关的内部逻辑。

参数:
- `values` (`map[string]any`): 参数 `values`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `key` (`string`): 键名、缓存 key 或映射键。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*bool`

## backend/internal/service/concurrency_service.go

### `func initRequestIDPrefix() string`

- 定义位置: [backend/internal/service/concurrency_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/concurrency_service.go:56)
- 作用: 处理 `initRequestIDPrefix` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `string`

### `func RequestIDPrefix() string`

- 定义位置: [backend/internal/service/concurrency_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/concurrency_service.go:65)
- 作用: 处理 `RequestIDPrefix` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `string`

### `func generateRequestID() string`

- 定义位置: [backend/internal/service/concurrency_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/concurrency_service.go:69)
- 作用: 处理 `generateRequestID` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `string`

### `func NewConcurrencyService(cache ConcurrencyCache) *ConcurrencyService`

- 定义位置: [backend/internal/service/concurrency_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/concurrency_service.go:92)
- 作用: NewConcurrencyService creates a new ConcurrencyService
- 源码注释: NewConcurrencyService creates a new ConcurrencyService

参数:
- `cache` (`ConcurrencyCache`): 参数 `cache`，类型 `ConcurrencyCache`，具体语义需要结合调用上下文。
返回值:
- `*ConcurrencyService`

### `func CalculateMaxWait(userConcurrency int) int`

- 定义位置: [backend/internal/service/concurrency_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/concurrency_service.go:280)
- 作用: CalculateMaxWait calculates the maximum wait queue size for a user maxWait = userConcurrency + defaultExtraWaitSlots
- 源码注释: CalculateMaxWait calculates the maximum wait queue size for a user maxWait = userConcurrency + defaultExtraWaitSlots

参数:
- `userConcurrency` (`int`): 参数 `userConcurrency`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `int`

## backend/internal/service/content_moderation.go

### `func ContentModerationDefaultThresholds() map[string]float64`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:96)
- 作用: 处理 `ContentModerationDefaultThresholds` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `map[string]float64`

### `func ContentModerationCategories() []string`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:114)
- 作用: 处理 `ContentModerationCategories` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `[]string`

### `func NewContentModerationService(settingRepo SettingRepository, repo ContentModerationRepository, hashCache ContentModerationHashCache, groupRepo GroupRepository, userRepo UserRepository, authCacheInvalidator APIKeyAuthCacheInvalidator, emailService *EmailService) *ContentModerationService`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:465)
- 作用: 构造 `ContentModerationService` 实例。

参数:
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `repo` (`ContentModerationRepository`): 参数 `repo`，类型 `ContentModerationRepository`，具体语义需要结合调用上下文。
- `hashCache` (`ContentModerationHashCache`): 布尔控制参数 `hashCache`，用于开关或条件判断。
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `authCacheInvalidator` (`APIKeyAuthCacheInvalidator`): 参数 `authCacheInvalidator`，类型 `APIKeyAuthCacheInvalidator`，具体语义需要结合调用上下文。
- `emailService` (`*EmailService`): 参数 `emailService`，类型 `*EmailService`，具体语义需要结合调用上下文。
返回值:
- `*ContentModerationService`

### `func defaultContentModerationConfig() *ContentModerationConfig`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1430)
- 作用: 处理 `defaultContentModerationConfig` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `*ContentModerationConfig`

### `func contentModerationLogGroupID(groupID *int64) int64`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1549)
- 作用: 处理 `contentModerationLogGroupID` 相关的内部逻辑。

参数:
- `groupID` (`*int64`): 目标分组 ID。
返回值:
- `int64`

### `func contentModerationFreezeDurationForHTTPStatus(httpStatus int) time.Duration`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1643)
- 作用: 处理 `contentModerationFreezeDurationForHTTPStatus` 相关的内部逻辑。

参数:
- `httpStatus` (`int`): 参数 `httpStatus`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `time.Duration`

### `func moderationAPIKeyHash(key string) string`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1763)
- 作用: 处理 `moderationAPIKeyHash` 相关的内部逻辑。

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `string`

### `func buildModerationTestInput(prompt string, images []string) (any, int, error)`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1772)
- 作用: 处理 `buildModerationTestInput` 相关的内部逻辑。

参数:
- `prompt` (`string`): 参数 `prompt`，类型 `string`，具体语义需要结合调用上下文。
- `images` (`[]string`): 参数 `images`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `any`
- `int`
- `error`

### `func contentModerationTestHasAuditInput(prompt string, images []string) bool`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1807)
- 作用: 处理 `contentModerationTestHasAuditInput` 相关的内部逻辑。

参数:
- `prompt` (`string`): 参数 `prompt`，类型 `string`，具体语义需要结合调用上下文。
- `images` (`[]string`): 参数 `images`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func validateModerationTestImageDataURL(value string) error`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1819)
- 作用: 处理 `validateModerationTestImageDataURL` 相关的内部逻辑。

参数:
- `value` (`string`): 待写入、待解析或待比较的值。
返回值:
- `error`

### `func buildContentModerationTestAuditResult(result *moderationAPIResult, thresholds map[string]float64) *ContentModerationTestAuditResult`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1840)
- 作用: 处理 `buildContentModerationTestAuditResult` 相关的内部逻辑。

参数:
- `result` (`*moderationAPIResult`): 参数 `result`，类型 `*moderationAPIResult`，具体语义需要结合调用上下文。
- `thresholds` (`map[string]float64`): 参数 `thresholds`，类型 `map[string]float64`，具体语义需要结合调用上下文。
返回值:
- `*ContentModerationTestAuditResult`

### `func evaluateModerationScores(scores map[string]float64, thresholds map[string]float64) (bool, string, float64)`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1885)
- 作用: 处理 `evaluateModerationScores` 相关的内部逻辑。

参数:
- `scores` (`map[string]float64`): 参数 `scores`，类型 `map[string]float64`，具体语义需要结合调用上下文。
- `thresholds` (`map[string]float64`): 参数 `thresholds`，类型 `map[string]float64`，具体语义需要结合调用上下文。
返回值:
- `bool`
- `string`
- `float64`

### `func mergeContentModerationThresholds(base map[string]float64, override map[string]float64) map[string]float64`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1908)
- 作用: 处理 `mergeContentModerationThresholds` 相关的内部逻辑。

参数:
- `base` (`map[string]float64`): 参数 `base`，类型 `map[string]float64`，具体语义需要结合调用上下文。
- `override` (`map[string]float64`): 参数 `override`，类型 `map[string]float64`，具体语义需要结合调用上下文。
返回值:
- `map[string]float64`

### `func normalizeInt64IDs(ids []int64) []int64`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1927)
- 作用: 处理 `normalizeInt64IDs` 相关的内部逻辑。

参数:
- `ids` (`[]int64`): 一组业务 ID，类型为 `[]int64`。
返回值:
- `[]int64`

### `func normalizeModerationAPIKeys(keys []string) []string`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1947)
- 作用: 处理 `normalizeModerationAPIKeys` 相关的内部逻辑。

参数:
- `keys` (`[]string`): 参数 `keys`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `[]string`

### `func deleteModerationAPIKeysByHash(keys []string, hashes []string) []string`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1967)
- 作用: 处理 `deleteModerationAPIKeysByHash` 相关的内部逻辑。

参数:
- `keys` (`[]string`): 参数 `keys`，类型 `[]string`，具体语义需要结合调用上下文。
- `hashes` (`[]string`): 布尔控制参数 `hashes`，用于开关或条件判断。
返回值:
- `[]string`

### `func normalizeContentModerationAPIKeysMode(mode string) string`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1989)
- 作用: 处理 `normalizeContentModerationAPIKeysMode` 相关的内部逻辑。

参数:
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func normalizeContentModerationHash(inputHash string) string`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1998)
- 作用: 处理 `normalizeContentModerationHash` 相关的内部逻辑。

参数:
- `inputHash` (`string`): 参数 `inputHash`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func cloneFloatMap(in map[string]float64) map[string]float64`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:2009)
- 作用: 处理 `cloneFloatMap` 相关的内部逻辑。

参数:
- `in` (`map[string]float64`): 参数 `in`，类型 `map[string]float64`，具体语义需要结合调用上下文。
返回值:
- `map[string]float64`

### `func cloneInt64Ptr(in *int64) *int64`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:2020)
- 作用: 处理 `cloneInt64Ptr` 相关的内部逻辑。

参数:
- `in` (`*int64`): 参数 `in`，类型 `*int64`，具体语义需要结合调用上下文。
返回值:
- `*int64`

### `func trimRunes(text string, max int) string`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:2028)
- 作用: 处理 `trimRunes` 相关的内部逻辑。

参数:
- `text` (`string`): 参数 `text`，类型 `string`，具体语义需要结合调用上下文。
- `max` (`int`): 参数 `max`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func maskSecretTail(secret string) string`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:2039)
- 作用: 处理 `maskSecretTail` 相关的内部逻辑。

参数:
- `secret` (`string`): 参数 `secret`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/content_moderation_email.go

### `func buildContentModerationViolationEmailBody(siteName string, log *ContentModerationLog, cfg *ContentModerationConfig) string`

- 定义位置: [backend/internal/service/content_moderation_email.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation_email.go:10)
- 作用: 处理 `buildContentModerationViolationEmailBody` 相关的内部逻辑。

参数:
- `siteName` (`string`): 参数 `siteName`，类型 `string`，具体语义需要结合调用上下文。
- `log` (`*ContentModerationLog`): 参数 `log`，类型 `*ContentModerationLog`，具体语义需要结合调用上下文。
- `cfg` (`*ContentModerationConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `string`

### `func buildContentModerationAccountDisabledEmailBody(siteName string, log *ContentModerationLog, cfg *ContentModerationConfig) string`

- 定义位置: [backend/internal/service/content_moderation_email.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation_email.go:63)
- 作用: 处理 `buildContentModerationAccountDisabledEmailBody` 相关的内部逻辑。

参数:
- `siteName` (`string`): 参数 `siteName`，类型 `string`，具体语义需要结合调用上下文。
- `log` (`*ContentModerationLog`): 参数 `log`，类型 `*ContentModerationLog`，具体语义需要结合调用上下文。
- `cfg` (`*ContentModerationConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `string`

### `func defaultContentModerationString(value string, fallback string) string`

- 定义位置: [backend/internal/service/content_moderation_email.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation_email.go:112)
- 作用: 处理 `defaultContentModerationString` 相关的内部逻辑。

参数:
- `value` (`string`): 待写入、待解析或待比较的值。
- `fallback` (`string`): 参数 `fallback`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/content_moderation_input.go

### `func ExtractContentModerationText(protocol string, body []byte) string`

- 定义位置: [backend/internal/service/content_moderation_input.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation_input.go:12)
- 作用: 从输入中提取 `ContentModerationText`。

参数:
- `protocol` (`string`): 参数 `protocol`，类型 `string`，具体语义需要结合调用上下文。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `string`

### `func ExtractContentModerationInput(protocol string, body []byte) ContentModerationInput`

- 定义位置: [backend/internal/service/content_moderation_input.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation_input.go:16)
- 作用: 从输入中提取 `ContentModerationInput`。

参数:
- `protocol` (`string`): 参数 `protocol`，类型 `string`，具体语义需要结合调用上下文。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `ContentModerationInput`

### `func collectLastRoleMessage(messages gjson.Result, role string, parts *[]string, images *[]string)`

- 定义位置: [backend/internal/service/content_moderation_input.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation_input.go:47)
- 作用: 处理 `collectLastRoleMessage` 相关的内部逻辑。

参数:
- `messages` (`gjson.Result`): 参数 `messages`，类型 `gjson.Result`，具体语义需要结合调用上下文。
- `role` (`string`): 参数 `role`，类型 `string`，具体语义需要结合调用上下文。
- `parts` (`*[]string`): 参数 `parts`，类型 `*[]string`，具体语义需要结合调用上下文。
- `images` (`*[]string`): 参数 `images`，类型 `*[]string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func collectLastAnthropicUserMessage(messages gjson.Result, parts *[]string, images *[]string)`

- 定义位置: [backend/internal/service/content_moderation_input.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation_input.go:69)
- 作用: 处理 `collectLastAnthropicUserMessage` 相关的内部逻辑。

参数:
- `messages` (`gjson.Result`): 参数 `messages`，类型 `gjson.Result`，具体语义需要结合调用上下文。
- `parts` (`*[]string`): 参数 `parts`，类型 `*[]string`，具体语义需要结合调用上下文。
- `images` (`*[]string`): 参数 `images`，类型 `*[]string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func collectAnthropicUserContentValue(value gjson.Result, parts *[]string, images *[]string)`

- 定义位置: [backend/internal/service/content_moderation_input.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation_input.go:91)
- 作用: 处理 `collectAnthropicUserContentValue` 相关的内部逻辑。

参数:
- `value` (`gjson.Result`): 待写入、待解析或待比较的值。
- `parts` (`*[]string`): 参数 `parts`，类型 `*[]string`，具体语义需要结合调用上下文。
- `images` (`*[]string`): 参数 `images`，类型 `*[]string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func isAnthropicSystemReminderText(text string) bool`

- 定义位置: [backend/internal/service/content_moderation_input.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation_input.go:120)
- 作用: 处理 `isAnthropicSystemReminderText` 相关的内部逻辑。

参数:
- `text` (`string`): 参数 `text`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func collectLastResponsesInput(input gjson.Result, parts *[]string, images *[]string)`

- 定义位置: [backend/internal/service/content_moderation_input.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation_input.go:124)
- 作用: 处理 `collectLastResponsesInput` 相关的内部逻辑。

参数:
- `input` (`gjson.Result`): 参数 `input`，类型 `gjson.Result`，具体语义需要结合调用上下文。
- `parts` (`*[]string`): 参数 `parts`，类型 `*[]string`，具体语义需要结合调用上下文。
- `images` (`*[]string`): 参数 `images`，类型 `*[]string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func isResponsesUserTextItem(item gjson.Result) bool`

- 定义位置: [backend/internal/service/content_moderation_input.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation_input.go:154)
- 作用: 处理 `isResponsesUserTextItem` 相关的内部逻辑。

参数:
- `item` (`gjson.Result`): 参数 `item`，类型 `gjson.Result`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func responseItemHasModerationText(item gjson.Result) bool`

- 定义位置: [backend/internal/service/content_moderation_input.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation_input.go:165)
- 作用: 处理 `responseItemHasModerationText` 相关的内部逻辑。

参数:
- `item` (`gjson.Result`): 参数 `item`，类型 `gjson.Result`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func collectLastGeminiContent(contents gjson.Result, parts *[]string, images *[]string)`

- 定义位置: [backend/internal/service/content_moderation_input.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation_input.go:175)
- 作用: 处理 `collectLastGeminiContent` 相关的内部逻辑。

参数:
- `contents` (`gjson.Result`): 参数 `contents`，类型 `gjson.Result`，具体语义需要结合调用上下文。
- `parts` (`*[]string`): 参数 `parts`，类型 `*[]string`，具体语义需要结合调用上下文。
- `images` (`*[]string`): 参数 `images`，类型 `*[]string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func collectContentValue(value gjson.Result, parts *[]string, images *[]string)`

- 定义位置: [backend/internal/service/content_moderation_input.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation_input.go:204)
- 作用: 处理 `collectContentValue` 相关的内部逻辑。

参数:
- `value` (`gjson.Result`): 待写入、待解析或待比较的值。
- `parts` (`*[]string`): 参数 `parts`，类型 `*[]string`，具体语义需要结合调用上下文。
- `images` (`*[]string`): 参数 `images`，类型 `*[]string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func addGeminiModerationImage(images *[]string, part gjson.Result)`

- 定义位置: [backend/internal/service/content_moderation_input.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation_input.go:241)
- 作用: 处理 `addGeminiModerationImage` 相关的内部逻辑。

参数:
- `images` (`*[]string`): 参数 `images`，类型 `*[]string`，具体语义需要结合调用上下文。
- `part` (`gjson.Result`): 参数 `part`，类型 `gjson.Result`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func addModerationImageData(images *[]string, mimeType string, data string)`

- 定义位置: [backend/internal/service/content_moderation_input.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation_input.go:260)
- 作用: 处理 `addModerationImageData` 相关的内部逻辑。

参数:
- `images` (`*[]string`): 参数 `images`，类型 `*[]string`，具体语义需要结合调用上下文。
- `mimeType` (`string`): 参数 `mimeType`，类型 `string`，具体语义需要结合调用上下文。
- `data` (`string`): 待处理的数据载荷。
返回值:
- 无返回值。

### `func addModerationImage(images *[]string, image string)`

- 定义位置: [backend/internal/service/content_moderation_input.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation_input.go:269)
- 作用: 处理 `addModerationImage` 相关的内部逻辑。

参数:
- `images` (`*[]string`): 参数 `images`，类型 `*[]string`，具体语义需要结合调用上下文。
- `image` (`string`): 参数 `image`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func normalizeModerationImages(images []string) []string`

- 定义位置: [backend/internal/service/content_moderation_input.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation_input.go:279)
- 作用: 处理 `normalizeModerationImages` 相关的内部逻辑。

参数:
- `images` (`[]string`): 参数 `images`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `[]string`

### `func limitContentModerationImages(images []string) []string`

- 定义位置: [backend/internal/service/content_moderation_input.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation_input.go:296)
- 作用: 处理 `limitContentModerationImages` 相关的内部逻辑。

参数:
- `images` (`[]string`): 参数 `images`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `[]string`

### `func addModerationText(parts *[]string, text string)`

- 定义位置: [backend/internal/service/content_moderation_input.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation_input.go:307)
- 作用: 处理 `addModerationText` 相关的内部逻辑。

参数:
- `parts` (`*[]string`): 参数 `parts`，类型 `*[]string`，具体语义需要结合调用上下文。
- `text` (`string`): 参数 `text`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func normalizeContentModerationText(text string) string`

- 定义位置: [backend/internal/service/content_moderation_input.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation_input.go:318)
- 作用: 处理 `normalizeContentModerationText` 相关的内部逻辑。

参数:
- `text` (`string`): 参数 `text`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/content_moderation_redact.go

### `func redactContentModerationSecrets(text string) string`

- 定义位置: [backend/internal/service/content_moderation_redact.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation_redact.go:20)
- 作用: 处理 `redactContentModerationSecrets` 相关的内部逻辑。

参数:
- `text` (`string`): 参数 `text`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/crs_sync_service.go

### `func NewCRSSyncService(accountRepo AccountRepository, proxyRepo ProxyRepository, oauthService *OAuthService, openaiOAuthService *OpenAIOAuthService, geminiOAuthService *GeminiOAuthService, cfg *config.Config) *CRSSyncService`

- 定义位置: [backend/internal/service/crs_sync_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/crs_sync_service.go:29)
- 作用: 构造 `CRSSyncService` 实例。

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `proxyRepo` (`ProxyRepository`): 参数 `proxyRepo`，类型 `ProxyRepository`，具体语义需要结合调用上下文。
- `oauthService` (`*OAuthService`): 参数 `oauthService`，类型 `*OAuthService`，具体语义需要结合调用上下文。
- `openaiOAuthService` (`*OpenAIOAuthService`): 参数 `openaiOAuthService`，类型 `*OpenAIOAuthService`，具体语义需要结合调用上下文。
- `geminiOAuthService` (`*GeminiOAuthService`): 参数 `geminiOAuthService`，类型 `*GeminiOAuthService`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*CRSSyncService`

### `func mergeMap(existing map[string]any, updates map[string]any) map[string]any`

- 定义位置: [backend/internal/service/crs_sync_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/crs_sync_service.go:1011)
- 作用: 处理 `mergeMap` 相关的内部逻辑。

参数:
- `existing` (`map[string]any`): 参数 `existing`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `updates` (`map[string]any`): 参数 `updates`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `map[string]any`

### `func defaultProxyName(base, protocol, host string, port int) string`

- 定义位置: [backend/internal/service/crs_sync_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/crs_sync_service.go:1076)
- 作用: 处理 `defaultProxyName` 相关的内部逻辑。

参数:
- `base` (`string`): 参数 `base`，类型 `string`，具体语义需要结合调用上下文。
- `protocol` (`string`): 参数 `protocol`，类型 `string`，具体语义需要结合调用上下文。
- `host` (`string`): 参数 `host`，类型 `string`，具体语义需要结合调用上下文。
- `port` (`int`): 参数 `port`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func defaultName(name, id string) string`

- 定义位置: [backend/internal/service/crs_sync_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/crs_sync_service.go:1084)
- 作用: 处理 `defaultName` 相关的内部逻辑。

参数:
- `name` (`string`): 名称字段或展示名称。
- `id` (`string`): 通用主键或业务 ID，类型为 `string`。
返回值:
- `string`

### `func clampPriority(priority int) int`

- 定义位置: [backend/internal/service/crs_sync_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/crs_sync_service.go:1091)
- 作用: 处理 `clampPriority` 相关的内部逻辑。

参数:
- `priority` (`int`): 参数 `priority`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `int`

### `func sanitizeCredentialsMap(input map[string]any) map[string]any`

- 定义位置: [backend/internal/service/crs_sync_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/crs_sync_service.go:1098)
- 作用: 处理 `sanitizeCredentialsMap` 相关的内部逻辑。

参数:
- `input` (`map[string]any`): 参数 `input`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `map[string]any`

### `func mapCRSStatus(isActive bool, status string) string`

- 定义位置: [backend/internal/service/crs_sync_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/crs_sync_service.go:1112)
- 作用: 处理 `mapCRSStatus` 相关的内部逻辑。

参数:
- `isActive` (`bool`): 布尔控制参数 `isActive`，用于开关或条件判断。
- `status` (`string`): 状态值，通常用于筛选、判断或更新。
返回值:
- `string`

### `func normalizeBaseURL(raw string, allowlist []string, allowPrivate bool) (string, error)`

- 定义位置: [backend/internal/service/crs_sync_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/crs_sync_service.go:1122)
- 作用: 处理 `normalizeBaseURL` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
- `allowlist` (`[]string`): 参数 `allowlist`，类型 `[]string`，具体语义需要结合调用上下文。
- `allowPrivate` (`bool`): 参数 `allowPrivate`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func cleanBaseURL(credentials map[string]any, suffixToRemove string)`

- 定义位置: [backend/internal/service/crs_sync_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/crs_sync_service.go:1138)
- 作用: cleanBaseURL removes trailing suffix from base_url in credentials Used for both Claude and OpenAI accounts to remove /v1
- 源码注释: cleanBaseURL removes trailing suffix from base_url in credentials Used for both Claude and OpenAI accounts to remove /v1

参数:
- `credentials` (`map[string]any`): 参数 `credentials`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `suffixToRemove` (`string`): 参数 `suffixToRemove`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func crsLogin(ctx context.Context, client *http.Client, baseURL, username, password string) (string, error)`

- 定义位置: [backend/internal/service/crs_sync_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/crs_sync_service.go:1147)
- 作用: 处理 `crsLogin` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `client` (`*http.Client`): 参数 `client`，类型 `*http.Client`，具体语义需要结合调用上下文。
- `baseURL` (`string`): 参数 `baseURL`，类型 `string`，具体语义需要结合调用上下文。
- `username` (`string`): 参数 `username`，类型 `string`，具体语义需要结合调用上下文。
- `password` (`string`): 参数 `password`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func crsExportAccounts(ctx context.Context, client *http.Client, baseURL, adminToken string) (*crsExportResponse, error)`

- 定义位置: [backend/internal/service/crs_sync_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/crs_sync_service.go:1188)
- 作用: 处理 `crsExportAccounts` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `client` (`*http.Client`): 参数 `client`，类型 `*http.Client`，具体语义需要结合调用上下文。
- `baseURL` (`string`): 参数 `baseURL`，类型 `string`，具体语义需要结合调用上下文。
- `adminToken` (`string`): 参数 `adminToken`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*crsExportResponse`
- `error`

### `func buildSelectedSet(ids []string) map[string]struct{}`

- 定义位置: [backend/internal/service/crs_sync_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/crs_sync_service.go:1305)
- 作用: buildSelectedSet converts a slice of selected CRS account IDs to a set for O(1) lookup. Returns nil if ids is nil (field not sent → backward compatible: create all). Returns an empty map if ids is non-nil but empty (user selected none → create none).
- 源码注释: buildSelectedSet converts a slice of selected CRS account IDs to a set for O(1) lookup. Returns nil if ids is nil (field not sent → backward compatible: create all). Returns an empty map if ids is non-nil but empty (user selected none → create none).

参数:
- `ids` (`[]string`): 一组业务 ID，类型为 `[]string`。
返回值:
- `map[string]struct{}`

### `func shouldCreateAccount(crsID string, selectedSet map[string]struct{}) bool`

- 定义位置: [backend/internal/service/crs_sync_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/crs_sync_service.go:1318)
- 作用: shouldCreateAccount checks if a new CRS account should be created based on user selection. Returns true if selectedSet is nil (backward compatible: create all) or if crsID is in the set.
- 源码注释: shouldCreateAccount checks if a new CRS account should be created based on user selection. Returns true if selectedSet is nil (backward compatible: create all) or if crsID is in the set.

参数:
- `crsID` (`string`): `crsID` 对应的业务 ID。
- `selectedSet` (`map[string]struct{}`): 参数 `selectedSet`，类型 `map[string]struct{}`，具体语义需要结合调用上下文。
返回值:
- `bool`

## backend/internal/service/dashboard_aggregation_service.go

### `func NewDashboardAggregationService(repo DashboardAggregationRepository, timingWheel *TimingWheelService, cfg *config.Config) *DashboardAggregationService`

- 定义位置: [backend/internal/service/dashboard_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_aggregation_service.go:52)
- 作用: NewDashboardAggregationService 创建聚合服务。
- 源码注释: NewDashboardAggregationService 创建聚合服务。

参数:
- `repo` (`DashboardAggregationRepository`): 参数 `repo`，类型 `DashboardAggregationRepository`，具体语义需要结合调用上下文。
- `timingWheel` (`*TimingWheelService`): 参数 `timingWheel`，类型 `*TimingWheelService`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*DashboardAggregationService`

### `func truncateToDayUTC(t time.Time) time.Time`

- 定义位置: [backend/internal/service/dashboard_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_aggregation_service.go:319)
- 作用: 处理 `truncateToDayUTC` 相关的内部逻辑。

参数:
- `t` (`time.Time`): 时间参数 `t`。
返回值:
- `time.Time`

## backend/internal/service/dashboard_service.go

### `func NewDashboardService(usageRepo UsageLogRepository, aggRepo DashboardAggregationRepository, cache DashboardStatsCache, cfg *config.Config) *DashboardService`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:56)
- 作用: 构造 `DashboardService` 实例。

参数:
- `usageRepo` (`UsageLogRepository`): 参数 `usageRepo`，类型 `UsageLogRepository`，具体语义需要结合调用上下文。
- `aggRepo` (`DashboardAggregationRepository`): 参数 `aggRepo`，类型 `DashboardAggregationRepository`，具体语义需要结合调用上下文。
- `cache` (`DashboardStatsCache`): 参数 `cache`，类型 `DashboardStatsCache`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*DashboardService`

### `func parseStatsUpdatedAt(raw string) time.Time`

- 定义位置: [backend/internal/service/dashboard_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/dashboard_service.go:333)
- 作用: 处理 `parseStatsUpdatedAt` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `time.Time`

## backend/internal/service/data_management_service.go

### `func NewDataManagementService() *DataManagementService`

- 定义位置: [backend/internal/service/data_management_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/data_management_service.go:61)
- 作用: 构造 `DataManagementService` 实例。

参数:
- 无参数。
返回值:
- `*DataManagementService`

### `func NewDataManagementServiceWithOptions(socketPath string, dialTimeout time.Duration) *DataManagementService`

- 定义位置: [backend/internal/service/data_management_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/data_management_service.go:65)
- 作用: 构造 `DataManagementServiceWithOptions` 实例。

参数:
- `socketPath` (`string`): 参数 `socketPath`，类型 `string`，具体语义需要结合调用上下文。
- `dialTimeout` (`time.Duration`): 参数 `dialTimeout`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `*DataManagementService`

## backend/internal/service/deferred_service.go

### `func NewDeferredService(accountRepo AccountRepository, timingWheel *TimingWheelService, interval time.Duration) *DeferredService`

- 定义位置: [backend/internal/service/deferred_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/deferred_service.go:20)
- 作用: NewDeferredService creates a new DeferredService instance
- 源码注释: NewDeferredService creates a new DeferredService instance

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `timingWheel` (`*TimingWheelService`): 参数 `timingWheel`，类型 `*TimingWheelService`，具体语义需要结合调用上下文。
- `interval` (`time.Duration`): 参数 `interval`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `*DeferredService`

## backend/internal/service/digest_session_store.go

### `func NewDigestSessionStore() *DigestSessionStore`

- 定义位置: [backend/internal/service/digest_session_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/digest_session_store.go:27)
- 作用: NewDigestSessionStore 创建内存摘要会话存储
- 源码注释: NewDigestSessionStore 创建内存摘要会话存储

参数:
- 无参数。
返回值:
- `*DigestSessionStore`

### `func buildNS(groupID int64, prefixHash string) string`

- 定义位置: [backend/internal/service/digest_session_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/digest_session_store.go:67)
- 作用: buildNS 构建 namespace 前缀
- 源码注释: buildNS 构建 namespace 前缀

参数:
- `groupID` (`int64`): 目标分组 ID。
- `prefixHash` (`string`): 参数 `prefixHash`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/email_queue_service.go

### `func NewEmailQueueService(emailService *EmailService, workers int) *EmailQueueService`

- 定义位置: [backend/internal/service/email_queue_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_queue_service.go:36)
- 作用: NewEmailQueueService 创建邮件队列服务
- 源码注释: NewEmailQueueService 创建邮件队列服务

参数:
- `emailService` (`*EmailService`): 参数 `emailService`，类型 `*EmailService`，具体语义需要结合调用上下文。
- `workers` (`int`): 参数 `workers`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*EmailQueueService`

## backend/internal/service/email_service.go

### `func NewEmailService(settingRepo SettingRepository, cache EmailCache) *EmailService`

- 定义位置: [backend/internal/service/email_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_service.go:102)
- 作用: NewEmailService 创建邮件服务实例
- 源码注释: NewEmailService 创建邮件服务实例

参数:
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `cache` (`EmailCache`): 参数 `cache`，类型 `EmailCache`，具体语义需要结合调用上下文。
返回值:
- `*EmailService`

## backend/internal/service/error_passthrough_runtime.go

### `func BindErrorPassthroughService(c *gin.Context, svc *ErrorPassthroughService)`

- 定义位置: [backend/internal/service/error_passthrough_runtime.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/error_passthrough_runtime.go:8)
- 作用: BindErrorPassthroughService 将错误透传服务绑定到请求上下文，供 service 层在非 failover 场景下复用规则。
- 源码注释: BindErrorPassthroughService 将错误透传服务绑定到请求上下文，供 service 层在非 failover 场景下复用规则。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `svc` (`*ErrorPassthroughService`): 参数 `svc`，类型 `*ErrorPassthroughService`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func getBoundErrorPassthroughService(c *gin.Context) *ErrorPassthroughService`

- 定义位置: [backend/internal/service/error_passthrough_runtime.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/error_passthrough_runtime.go:15)
- 作用: 处理 `getBoundErrorPassthroughService` 相关的内部逻辑。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
返回值:
- `*ErrorPassthroughService`

### `func applyErrorPassthroughRule(c *gin.Context, platform string, upstreamStatus int, responseBody []byte, defaultStatus int, defaultErrType string, defaultErrMsg string) (status int, errType string, errMsg string, matched bool)`

- 定义位置: [backend/internal/service/error_passthrough_runtime.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/error_passthrough_runtime.go:31)
- 作用: applyErrorPassthroughRule 按规则改写错误响应；未命中时返回默认响应参数。
- 源码注释: applyErrorPassthroughRule 按规则改写错误响应；未命中时返回默认响应参数。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `upstreamStatus` (`int`): 参数 `upstreamStatus`，类型 `int`，具体语义需要结合调用上下文。
- `responseBody` (`[]byte`): 字节数据 `responseBody`，通常是原始报文、二进制内容或序列化结果。
- `defaultStatus` (`int`): 参数 `defaultStatus`，类型 `int`，具体语义需要结合调用上下文。
- `defaultErrType` (`string`): 参数 `defaultErrType`，类型 `string`，具体语义需要结合调用上下文。
- `defaultErrMsg` (`string`): 参数 `defaultErrMsg`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `status int`
- `errType string`
- `errMsg string`
- `matched bool`

## backend/internal/service/error_passthrough_service.go

### `func NewErrorPassthroughService(repo ErrorPassthroughRepository, cache ErrorPassthroughCache) *ErrorPassthroughService`

- 定义位置: [backend/internal/service/error_passthrough_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/error_passthrough_service.go:63)
- 作用: NewErrorPassthroughService 创建错误透传规则服务
- 源码注释: NewErrorPassthroughService 创建错误透传规则服务

参数:
- `repo` (`ErrorPassthroughRepository`): 参数 `repo`，类型 `ErrorPassthroughRepository`，具体语义需要结合调用上下文。
- `cache` (`ErrorPassthroughCache`): 参数 `cache`，类型 `ErrorPassthroughCache`，具体语义需要结合调用上下文。
返回值:
- `*ErrorPassthroughService`

### `func ensureBodyLower(body []byte, bodyLower *string, done *bool) string`

- 定义位置: [backend/internal/service/error_passthrough_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/error_passthrough_service.go:311)
- 作用: ensureBodyLower 延迟初始化 body 的小写版本，只做一次转换，限制 8KB
- 源码注释: ensureBodyLower 延迟初始化 body 的小写版本，只做一次转换，限制 8KB

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `bodyLower` (`*string`): 参数 `bodyLower`，类型 `*string`，具体语义需要结合调用上下文。
- `done` (`*bool`): 参数 `done`，类型 `*bool`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/gateway_billing_block.go

### `func computeClaudeCodeFingerprint(body []byte, version string) string`

- 定义位置: [backend/internal/service/gateway_billing_block.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_billing_block.go:27)
- 作用: computeClaudeCodeFingerprint 复刻真实 Claude Code CLI 的 cc_version 指纹算法： 1. 取 messages 中第一条 role=user 的纯文本（首块 text） 2. 取该文本的第 4、7、20 字符（不足以 '0' 补齐） 3. SHA256(SALT + chars + cc_version) 取 hex 前 3 字符 算法来自 Parrot src/transform/cc_mimicry.py:compute_fingerprint，与官方 CLI 字节对齐。 任何偏差都会导致 cc_version=X.Y.Z.{fp} 在上游侧与真实 CLI 不一致。
- 源码注释: computeClaudeCodeFingerprint 复刻真实 Claude Code CLI 的 cc_version 指纹算法： 1. 取 messages 中第一条 role=user 的纯文本（首块 text） 2. 取该文本的第 4、7、20 字符（不足以 '0' 补齐） 3. SHA256(SALT + chars + cc_version) 取 hex 前 3 字符 算法来自 Parrot src/transform/cc_mimicry.py:compute_fingerprint，与官方 CLI 字节对齐。 任何偏差都会导致 cc_version=X.Y.Z.{fp} 在上游侧与真实 CLI 不一致。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `version` (`string`): 参数 `version`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func extractFirstUserText(body []byte) string`

- 定义位置: [backend/internal/service/gateway_billing_block.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_billing_block.go:44)
- 作用: extractFirstUserText 提取 messages 中第一条 user 消息的首段 text 内容。 兼容 string 和 []block 两种 content 格式。
- 源码注释: extractFirstUserText 提取 messages 中第一条 user 消息的首段 text 内容。 兼容 string 和 []block 两种 content 格式。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `string`

### `func buildBillingAttributionBlockJSON(body []byte, cliVersion string) ([]byte, error)`

- 定义位置: [backend/internal/service/gateway_billing_block.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_billing_block.go:85)
- 作用: buildBillingAttributionBlockJSON 构造 system 数组的 billing attribution block。 形态严格对齐真实 Claude Code CLI： {"type":"text","text":"x-anthropic-billing-header: cc_version=2.1.92.{fp}; cc_entrypoint=cli; cch=00000;"} cch=00000 是签名占位符，由 signBillingHeaderCCH 在 buildUpstreamRequest 阶段 替换为基于完整 body 的 xxhash64 5 位十六进制摘要。 此 block 不带 cache_control（与真实 CLI 一致；cache breakpoint 由后续的 Claude Code prompt block 承担）。
- 源码注释: buildBillingAttributionBlockJSON 构造 system 数组的 billing attribution block。 形态严格对齐真实 Claude Code CLI： {"type":"text","text":"x-anthropic-billing-header: cc_version=2.1.92.{fp}; cc_entrypoint=cli; cch=00000;"} cch=00000 是签名占位符，由 signBillingHeaderCCH 在 buildUpstreamRequest 阶段 替换为基于完整 body 的 xxhash64 5 位十六进制摘要。 此 block 不带 cache_control（与真实 CLI 一致；cache breakpoint 由后续的 Claude Code prompt block 承担）。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `cliVersion` (`string`): 参数 `cliVersion`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `error`

## backend/internal/service/gateway_billing_header.go

### `func syncBillingHeaderVersion(body []byte, userAgent string) []byte`

- 定义位置: [backend/internal/service/gateway_billing_header.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_billing_header.go:26)
- 作用: syncBillingHeaderVersion rewrites cc_version in x-anthropic-billing-header system text blocks to match the version extracted from userAgent. Only touches system array blocks whose text starts with "x-anthropic-billing-header".
- 源码注释: syncBillingHeaderVersion rewrites cc_version in x-anthropic-billing-header system text blocks to match the version extracted from userAgent. Only touches system array blocks whose text starts with "x-anthropic-billing-header".

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `userAgent` (`string`): 参数 `userAgent`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]byte`

### `func signBillingHeaderCCH(body []byte) []byte`

- 定义位置: [backend/internal/service/gateway_billing_header.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_billing_header.go:60)
- 作用: signBillingHeaderCCH computes the xxHash64-based CCH signature for the request body and replaces the cch=00000 placeholder with the computed 5-hex-char hash. The body must contain the placeholder when this function is called.
- 源码注释: signBillingHeaderCCH computes the xxHash64-based CCH signature for the request body and replaces the cch=00000 placeholder with the computed 5-hex-char hash. The body must contain the placeholder when this function is called.

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`

### `func xxHash64Seeded(data []byte, seed uint64) uint64`

- 定义位置: [backend/internal/service/gateway_billing_header.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_billing_header.go:69)
- 作用: xxHash64Seeded computes xxHash64 of data with a custom seed.
- 源码注释: xxHash64Seeded computes xxHash64 of data with a custom seed.

参数:
- `data` (`[]byte`): 待处理的数据载荷。
- `seed` (`uint64`): 参数 `seed`，类型 `uint64`，具体语义需要结合调用上下文。
返回值:
- `uint64`

## backend/internal/service/gateway_forward_as_chat_completions.go

### `func extractCCReasoningEffortFromBody(body []byte) *string`

- 定义位置: [backend/internal/service/gateway_forward_as_chat_completions.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_forward_as_chat_completions.go:200)
- 作用: extractCCReasoningEffortFromBody reads reasoning effort from a Chat Completions request body. It checks both nested (reasoning.effort) and flat (reasoning_effort) formats used by OpenAI-compatible clients.
- 源码注释: extractCCReasoningEffortFromBody reads reasoning effort from a Chat Completions request body. It checks both nested (reasoning.effort) and flat (reasoning_effort) formats used by OpenAI-compatible clients.

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `*string`

### `func writeGatewayCCError(c *gin.Context, statusCode int, errType, message string)`

- 定义位置: [backend/internal/service/gateway_forward_as_chat_completions.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_forward_as_chat_completions.go:494)
- 作用: writeGatewayCCError writes an error in OpenAI Chat Completions format for the Anthropic-upstream CC forwarding path.
- 源码注释: writeGatewayCCError writes an error in OpenAI Chat Completions format for the Anthropic-upstream CC forwarding path.

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `errType` (`string`): 参数 `errType`，类型 `string`，具体语义需要结合调用上下文。
- `message` (`string`): 错误信息、提示语或日志文本。
返回值:
- 无返回值。

## backend/internal/service/gateway_forward_as_responses.go

### `func ExtractResponsesReasoningEffortFromBody(body []byte) *string`

- 定义位置: [backend/internal/service/gateway_forward_as_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_forward_as_responses.go:193)
- 作用: ExtractResponsesReasoningEffortFromBody reads Responses API reasoning.effort and normalizes it for usage logging.
- 源码注释: ExtractResponsesReasoningEffortFromBody reads Responses API reasoning.effort and normalizes it for usage logging.

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `*string`

### `func mergeAnthropicUsage(dst *ClaudeUsage, src apicompat.AnthropicUsage)`

- 定义位置: [backend/internal/service/gateway_forward_as_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_forward_as_responses.go:205)
- 作用: 处理 `mergeAnthropicUsage` 相关的内部逻辑。

参数:
- `dst` (`*ClaudeUsage`): 参数 `dst`，类型 `*ClaudeUsage`，具体语义需要结合调用上下文。
- `src` (`apicompat.AnthropicUsage`): 参数 `src`，类型 `apicompat.AnthropicUsage`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func appendRawJSON(existing json.RawMessage, fragment string) json.RawMessage`

- 定义位置: [backend/internal/service/gateway_forward_as_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_forward_as_responses.go:508)
- 作用: appendRawJSON appends a JSON fragment string to existing raw JSON.
- 源码注释: appendRawJSON appends a JSON fragment string to existing raw JSON.

参数:
- `existing` (`json.RawMessage`): 参数 `existing`，类型 `json.RawMessage`，具体语义需要结合调用上下文。
- `fragment` (`string`): 参数 `fragment`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `json.RawMessage`

### `func writeResponsesError(c *gin.Context, statusCode int, code, message string)`

- 定义位置: [backend/internal/service/gateway_forward_as_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_forward_as_responses.go:516)
- 作用: writeResponsesError writes an error response in OpenAI Responses API format.
- 源码注释: writeResponsesError writes an error response in OpenAI Responses API format.

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `code` (`string`): 验证码、授权码、兑换码或其他短码。
- `message` (`string`): 错误信息、提示语或日志文本。
返回值:
- 无返回值。

### `func mapUpstreamStatusCode(code int) int`

- 定义位置: [backend/internal/service/gateway_forward_as_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_forward_as_responses.go:526)
- 作用: mapUpstreamStatusCode maps upstream HTTP status codes to appropriate client-facing codes.
- 源码注释: mapUpstreamStatusCode maps upstream HTTP status codes to appropriate client-facing codes.

参数:
- `code` (`int`): 验证码、授权码、兑换码或其他短码。
返回值:
- `int`

## backend/internal/service/gateway_messages_cache.go

### `func stripMessageCacheControl(body []byte) []byte`

- 定义位置: [backend/internal/service/gateway_messages_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_messages_cache.go:19)
- 作用: stripMessageCacheControl 移除 $.messages[*].content[*].cache_control。 与 Parrot _strip_message_cache_control 语义一致。 旧策略为什么整体清空：客户端（特别是 Claude Code）经常把 cache_control 打在 "当前最后一条 user message" 上；下一轮对话 messages 追加后，原本的最后一条 变成中间某条，cache_control 还挂着就导致"前缀签名变化"，破坏缓存命中。 统一由代理重新打断点（addMessageCacheBreakpoints）才能在多轮间稳定。
- 源码注释: stripMessageCacheControl 移除 $.messages[*].content[*].cache_control。 与 Parrot _strip_message_cache_control 语义一致。 旧策略为什么整体清空：客户端（特别是 Claude Code）经常把 cache_control 打在 "当前最后一条 user message" 上；下一轮对话 messages 追加后，原本的最后一条 变成中间某条，cache_control 还挂着就导致"前缀签名变化"，破坏缓存命中。 统一由代理重新打断点（addMessageCacheBreakpoints）才能在多轮间稳定。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`

### `func addMessageCacheBreakpoints(body []byte) []byte`

- 定义位置: [backend/internal/service/gateway_messages_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_messages_cache.go:60)
- 作用: addMessageCacheBreakpoints 在 messages 上注入两个稳定的 cache 断点： 1. 最后一条 message 2. 当 messages 数量 ≥ 4 时，倒数第二个 role=user 的 message 与 Parrot add_cache_breakpoints 一致。两个断点 + system prompt block 的断点 + tools[-1] 的断点共同构成最多 4 个断点（Anthropic 上限）。 cache_control ttl 策略： - 若目标 block 已有 cache_control.ttl → 不覆盖 - 否则写入 {"type":"ephemeral","ttl": claude.DefaultCacheControlTTL} 调用前应先 stripMessageCacheControl 以保证幂等和稳定。
- 源码注释: addMessageCacheBreakpoints 在 messages 上注入两个稳定的 cache 断点： 1. 最后一条 message 2. 当 messages 数量 ≥ 4 时，倒数第二个 role=user 的 message 与 Parrot add_cache_breakpoints 一致。两个断点 + system prompt block 的断点 + tools[-1] 的断点共同构成最多 4 个断点（Anthropic 上限）。 cache_control ttl 策略： - 若目标 block 已有 cache_control.ttl → 不覆盖 - 否则写入 {"type":"ephemeral","ttl": claude.DefaultCacheControlTTL} 调用前应先 stripMessageCacheControl 以保证幂等和稳定。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`

### `func injectCacheControlOnLastContentBlock(body []byte, idx int, msg *gjson.Result) []byte`

- 定义位置: [backend/internal/service/gateway_messages_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_messages_cache.go:113)
- 作用: injectCacheControlOnLastContentBlock 把 cache_control 断点打在 messages[idx] 的最后一个 content block 上。若 content 是 string，先升级成单块 text 数组 （对齐 Parrot _inject_cache_on_msg 的行为）。 msg 是调用方已持有的 gjson.Result 快照，用于省一次 GetBytes。
- 源码注释: injectCacheControlOnLastContentBlock 把 cache_control 断点打在 messages[idx] 的最后一个 content block 上。若 content 是 string，先升级成单块 text 数组 （对齐 Parrot _inject_cache_on_msg 的行为）。 msg 是调用方已持有的 gjson.Result 快照，用于省一次 GetBytes。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `idx` (`int`): 参数 `idx`，类型 `int`，具体语义需要结合调用上下文。
- `msg` (`*gjson.Result`): 参数 `msg`，类型 `*gjson.Result`，具体语义需要结合调用上下文。
返回值:
- `[]byte`

### `func mustJSONString(s string) string`

- 定义位置: [backend/internal/service/gateway_messages_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_messages_cache.go:159)
- 作用: mustJSONString 把一个 Go string 序列化为合法 JSON string（含引号）， 用于 sjson.SetRawBytes 场景下手工拼 JSON。
- 源码注释: mustJSONString 把一个 Go string 序列化为合法 JSON string（含引号）， 用于 sjson.SetRawBytes 场景下手工拼 JSON。

参数:
- `s` (`string`): 参数 `s`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/gateway_request.go

### `func NormalizeSessionUserAgent(raw string) string`

- 定义位置: [backend/internal/service/gateway_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_request.go:89)
- 作用: NormalizeSessionUserAgent reduces UA noise for sticky-session and digest hashing. It preserves the set of product names from Product/Version tokens while discarding version-only changes and incidental comments.
- 源码注释: NormalizeSessionUserAgent reduces UA noise for sticky-session and digest hashing. It preserves the set of product names from Product/Version tokens while discarding version-only changes and incidental comments.

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `string`

### `func normalizeSessionUserAgentFallback(raw string) string`

- 定义位置: [backend/internal/service/gateway_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_request.go:123)
- 作用: 处理 `normalizeSessionUserAgentFallback` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `string`

### `func ParseGatewayRequest(body []byte, protocol string) (*ParsedRequest, error)`

- 定义位置: [backend/internal/service/gateway_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_request.go:132)
- 作用: ParseGatewayRequest 解析网关请求体并返回结构化结果。 protocol 指定请求协议格式（domain.PlatformAnthropic / domain.PlatformGemini）， 不同协议使用不同的 system/messages 字段名。
- 源码注释: ParseGatewayRequest 解析网关请求体并返回结构化结果。 protocol 指定请求协议格式（domain.PlatformAnthropic / domain.PlatformGemini）， 不同协议使用不同的 system/messages 字段名。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `protocol` (`string`): 参数 `protocol`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*ParsedRequest`
- `error`

### `func sliceRawFromBody(body []byte, r gjson.Result) []byte`

- 定义位置: [backend/internal/service/gateway_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_request.go:248)
- 作用: sliceRawFromBody 返回 Result.Raw 对应的原始字节切片。 优先使用 Result.Index 直接从 body 切片，避免对大字段（如 messages）产生额外拷贝。 当 Index 不可用时，退化为复制（理论上极少发生）。
- 源码注释: sliceRawFromBody 返回 Result.Raw 对应的原始字节切片。 优先使用 Result.Index 直接从 body 切片，避免对大字段（如 messages）产生额外拷贝。 当 Index 不可用时，退化为复制（理论上极少发生）。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `r` (`gjson.Result`): 参数 `r`，类型 `gjson.Result`，具体语义需要结合调用上下文。
返回值:
- `[]byte`

### `func stripEmptyTextBlocksFromSlice(blocks []any) ([]any, bool)`

- 定义位置: [backend/internal/service/gateway_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_request.go:261)
- 作用: stripEmptyTextBlocksFromSlice removes empty text blocks from a content slice (including nested tool_result content). Returns (cleaned slice, true) if any blocks were removed, or (original, false) if unchanged.
- 源码注释: stripEmptyTextBlocksFromSlice removes empty text blocks from a content slice (including nested tool_result content). Returns (cleaned slice, true) if any blocks were removed, or (original, false) if unchanged.

参数:
- `blocks` (`[]any`): 参数 `blocks`，类型 `[]any`，具体语义需要结合调用上下文。
返回值:
- `[]any`
- `bool`

### `func StripEmptyTextBlocks(body []byte) []byte`

- 定义位置: [backend/internal/service/gateway_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_request.go:319)
- 作用: StripEmptyTextBlocks removes empty text blocks from the request body (including nested tool_result content). This is a lightweight pre-filter for the initial request path to prevent upstream 400 errors. Returns the original body unchanged if no empty text blocks are found.
- 源码注释: StripEmptyTextBlocks removes empty text blocks from the request body (including nested tool_result content). This is a lightweight pre-filter for the initial request path to prevent upstream 400 errors. Returns the original body unchanged if no empty text blocks are found.

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`

### `func FilterThinkingBlocks(body []byte) []byte`

- 定义位置: [backend/internal/service/gateway_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_request.go:379)
- 作用: FilterThinkingBlocks removes thinking blocks from request body Returns filtered body or original body if filtering fails (fail-safe) This prevents 400 errors from invalid thinking block signatures 策略： - 当 thinking.type 不是 "enabled"/"adaptive"：移除所有 thinking 相关块 - 当 thinking.type 是 "enabled"/"adaptive"：仅移除缺失/无效 signature 的 thinking 块（避免 400） (blocks with missing/empty/dummy signatures that would cause 400 errors)
- 源码注释: FilterThinkingBlocks removes thinking blocks from request body Returns filtered body or original body if filtering fails (fail-safe) This prevents 400 errors from invalid thinking block signatures 策略： - 当 thinking.type 不是 "enabled"/"adaptive"：移除所有 thinking 相关块 - 当 thinking.type 是 "enabled"/"adaptive"：仅移除缺失/无效 signature 的 thinking 块（避免 400） (blocks with missing/empty/dummy signatures that would cause 400 errors)

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`

### `func FilterThinkingBlocksForRetry(body []byte) []byte`

- 定义位置: [backend/internal/service/gateway_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_request.go:397)
- 作用: FilterThinkingBlocksForRetry strips thinking-related constructs for retry scenarios. Why: - Upstreams may reject historical `thinking`/`redacted_thinking` blocks due to invalid/missing signatures. - Anthropic extended thinking has a structural constraint: when top-level `thinking` is enabled and the final message is an assistant prefill, the assistant content must start with a thinking block. - If we remove thinking blocks but keep top-level `thinking` enabled, we can trigger: "Expected `thinking` or `redacted_thinking`, but found `text`" Strategy (B: preserve content as text): - Disable top-level `thinking` (remove `thinking` field). - Convert `thinking` blocks to `text` blocks (preserve the thinking content). - Remove `redacted_thinking` blocks (cannot be converted to text). - Ensure no message ends up with empty content.
- 源码注释: FilterThinkingBlocksForRetry strips thinking-related constructs for retry scenarios. Why: - Upstreams may reject historical `thinking`/`redacted_thinking` blocks due to invalid/missing signatures. - Anthropic extended thinking has a structural constraint: when top-level `thinking` is enabled and the final message is an assistant prefill, the assistant content must start with a thinking block. - If we remove thinking blocks but keep top-level `thinking` enabled, we can trigger: "Expected `thinking` or `redacted_thinking`, but found `text`" Strategy (B: preserve content as text): - Disable top-level `thinking` (remove `thinking` field). - Convert `thinking` blocks to `text` blocks (preserve the thinking content). - Remove `redacted_thinking` blocks (cannot be converted to text). - Ensure no message ends up with empty content.

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`

### `func removeThinkingDependentContextStrategies(body []byte) []byte`

- 定义位置: [backend/internal/service/gateway_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_request.go:629)
- 作用: removeThinkingDependentContextStrategies 从 context_management.edits 中移除 需要 thinking 启用的策略（如 clear_thinking_20251015）。 当顶层 "thinking" 字段被禁用时必须调用，否则上游会返回 "strategy requires thinking to be enabled or adaptive"。
- 源码注释: removeThinkingDependentContextStrategies 从 context_management.edits 中移除 需要 thinking 启用的策略（如 clear_thinking_20251015）。 当顶层 "thinking" 字段被禁用时必须调用，否则上游会返回 "strategy requires thinking to be enabled or adaptive"。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`

### `func FilterSignatureSensitiveBlocksForRetry(body []byte) []byte`

- 定义位置: [backend/internal/service/gateway_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_request.go:677)
- 作用: FilterSignatureSensitiveBlocksForRetry is a stronger retry filter for cases where upstream errors indicate signature/thought_signature validation issues involving tool blocks. This performs everything in FilterThinkingBlocksForRetry, plus: - Convert `tool_use` blocks to text (name/id/input) so we stop sending structured tool calls. - Convert `tool_result` blocks to text so we keep tool results visible without tool semantics. Use this only when needed: converting tool blocks to text changes model behaviour and can increase the risk of prompt injection (tool output becomes plain conversation text).
- 源码注释: FilterSignatureSensitiveBlocksForRetry is a stronger retry filter for cases where upstream errors indicate signature/thought_signature validation issues involving tool blocks. This performs everything in FilterThinkingBlocksForRetry, plus: - Convert `tool_use` blocks to text (name/id/input) so we stop sending structured tool calls. - Convert `tool_result` blocks to text so we keep tool results visible without tool semantics. Use this only when needed: converting tool blocks to text changes model behaviour and can increase the risk of prompt injection (tool output becomes plain conversation text).

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`

### `func filterThinkingBlocksInternal(body []byte, _ bool) []byte`

- 定义位置: [backend/internal/service/gateway_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_request.go:860)
- 作用: filterThinkingBlocksInternal removes invalid thinking blocks from request 策略： - 当 thinking.type 不是 "enabled"/"adaptive"：移除所有 thinking 相关块 - 当 thinking.type 是 "enabled"/"adaptive"：仅移除缺失/无效 signature 的 thinking 块
- 源码注释: filterThinkingBlocksInternal removes invalid thinking blocks from request 策略： - 当 thinking.type 不是 "enabled"/"adaptive"：移除所有 thinking 相关块 - 当 thinking.type 是 "enabled"/"adaptive"：仅移除缺失/无效 signature 的 thinking 块

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `_` (`bool`): 参数 `_`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `[]byte`

### `func NormalizeClaudeOutputEffort(raw string) *string`

- 定义位置: [backend/internal/service/gateway_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_request.go:959)
- 作用: NormalizeClaudeOutputEffort normalizes Claude's output_config.effort value. Returns nil for empty or unrecognized values.
- 源码注释: NormalizeClaudeOutputEffort normalizes Claude's output_config.effort value. Returns nil for empty or unrecognized values.

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `*string`

### `func isThinkingBudgetConstraintError(errMsg string) bool`

- 定义位置: [backend/internal/service/gateway_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_request.go:991)
- 作用: isThinkingBudgetConstraintError detects whether an upstream error message indicates a budget_tokens constraint violation (e.g. "budget_tokens >= 1024"). Matches three conditions (all must be true): 1. Contains "budget_tokens" or "budget tokens" 2. Contains "thinking" 3. Contains ">= 1024" or "greater than or equal to 1024" or ("1024" + "input should be")
- 源码注释: isThinkingBudgetConstraintError detects whether an upstream error message indicates a budget_tokens constraint violation (e.g. "budget_tokens >= 1024"). Matches three conditions (all must be true): 1. Contains "budget_tokens" or "budget tokens" 2. Contains "thinking" 3. Contains ">= 1024" or "greater than or equal to 1024" or ("1024" + "input should be")

参数:
- `errMsg` (`string`): 参数 `errMsg`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func RectifyThinkingBudget(body []byte) ([]byte, bool)`

- 定义位置: [backend/internal/service/gateway_request.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_request.go:1020)
- 作用: RectifyThinkingBudget modifies the request body to fix budget_tokens constraint errors. It sets thinking.budget_tokens = 32000, thinking.type = "enabled" (unless adaptive), and ensures max_tokens >= 32001. Returns (modified body, true) if changes were applied, or (original body, false) if not.
- 源码注释: RectifyThinkingBudget modifies the request body to fix budget_tokens constraint errors. It sets thinking.budget_tokens = 32000, thinking.type = "enabled" (unless adaptive), and ensures max_tokens >= 32001. Returns (modified body, true) if changes were applied, or (original body, false) if not.

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`
- `bool`

## backend/internal/service/gateway_service.go

### `func GatewayWindowCostPrefetchStats() (cacheHit, cacheMiss, batchSQL, fallback, errCount int64)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:100)
- 作用: 处理 `GatewayWindowCostPrefetchStats` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `cacheHit int64`
- `cacheMiss int64`
- `batchSQL int64`
- `fallback int64`
- `errCount int64`

### `func GatewayUserGroupRateCacheStats() (cacheHit, cacheMiss, load, singleflightShared, fallback int64)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:108)
- 作用: 处理 `GatewayUserGroupRateCacheStats` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `cacheHit int64`
- `cacheMiss int64`
- `load int64`
- `singleflightShared int64`
- `fallback int64`

### `func GatewayModelsListCacheStats() (cacheHit, cacheMiss, store int64)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:116)
- 作用: 处理 `GatewayModelsListCacheStats` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `cacheHit int64`
- `cacheMiss int64`
- `store int64`

### `func openAIStreamEventIsTerminal(data string) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:120)
- 作用: 处理 `openAIStreamEventIsTerminal` 相关的内部逻辑。

参数:
- `data` (`string`): 待处理的数据载荷。
返回值:
- `bool`

### `func anthropicStreamEventIsTerminal(eventName, data string) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:136)
- 作用: 处理 `anthropicStreamEventIsTerminal` 相关的内部逻辑。

参数:
- `eventName` (`string`): 参数 `eventName`，类型 `string`，具体语义需要结合调用上下文。
- `data` (`string`): 待处理的数据载荷。
返回值:
- `bool`

### `func cloneStringSlice(src []string) []string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:150)
- 作用: 处理 `cloneStringSlice` 相关的内部逻辑。

参数:
- `src` (`[]string`): 参数 `src`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `[]string`

### `func IsForceCacheBilling(ctx context.Context) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:160)
- 作用: IsForceCacheBilling 检查是否启用强制缓存计费
- 源码注释: IsForceCacheBilling 检查是否启用强制缓存计费

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func WithForceCacheBilling(ctx context.Context) context.Context`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:166)
- 作用: WithForceCacheBilling 返回带有强制缓存计费标记的上下文
- 源码注释: WithForceCacheBilling 返回带有强制缓存计费标记的上下文

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `context.Context`

### `func parseDebugEnvBool(raw string) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:184)
- 作用: 处理 `parseDebugEnvBool` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `bool`

### `func shortSessionHash(sessionHash string) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:193)
- 作用: 处理 `shortSessionHash` 相关的内部逻辑。

参数:
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
返回值:
- `string`

### `func redactAuthHeaderValue(v string) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:203)
- 作用: 处理 `redactAuthHeaderValue` 相关的内部逻辑。

参数:
- `v` (`string`): 参数 `v`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func safeHeaderValueForLog(key string, v string) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:215)
- 作用: 处理 `safeHeaderValueForLog` 相关的内部逻辑。

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
- `v` (`string`): 参数 `v`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func extractSystemPreviewFromBody(body []byte) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:225)
- 作用: 处理 `extractSystemPreviewFromBody` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `string`

### `func buildClaudeMimicDebugLine(req *http.Request, body []byte, account *Account, tokenType string, mimicClaudeCode bool) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:254)
- 作用: 处理 `buildClaudeMimicDebugLine` 相关的内部逻辑。

参数:
- `req` (`*http.Request`): 请求参数对象，聚合当前操作所需的输入字段。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `account` (`*Account`): 账号对象。
- `tokenType` (`string`): 参数 `tokenType`，类型 `string`，具体语义需要结合调用上下文。
- `mimicClaudeCode` (`bool`): 参数 `mimicClaudeCode`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func logClaudeMimicDebug(req *http.Request, body []byte, account *Account, tokenType string, mimicClaudeCode bool)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:318)
- 作用: 处理 `logClaudeMimicDebug` 相关的内部逻辑。

参数:
- `req` (`*http.Request`): 请求参数对象，聚合当前操作所需的输入字段。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `account` (`*Account`): 账号对象。
- `tokenType` (`string`): 参数 `tokenType`，类型 `string`，具体语义需要结合调用上下文。
- `mimicClaudeCode` (`bool`): 参数 `mimicClaudeCode`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func isClaudeCodeCredentialScopeError(msg string) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:326)
- 作用: 处理 `isClaudeCodeCredentialScopeError` 相关的内部逻辑。

参数:
- `msg` (`string`): 参数 `msg`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func derefGroupID(groupID *int64) int64`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:404)
- 作用: derefGroupID safely dereferences *int64 to int64, returning 0 if nil
- 源码注释: derefGroupID safely dereferences *int64 to int64, returning 0 if nil

参数:
- `groupID` (`*int64`): 目标分组 ID。
返回值:
- `int64`

### `func resolveUserGroupRateCacheTTL(cfg *config.Config) time.Duration`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:411)
- 作用: 处理 `resolveUserGroupRateCacheTTL` 相关的内部逻辑。

参数:
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `time.Duration`

### `func resolveModelsListCacheTTL(cfg *config.Config) time.Duration`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:418)
- 作用: 处理 `resolveModelsListCacheTTL` 相关的内部逻辑。

参数:
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `time.Duration`

### `func modelsListCacheKey(groupID *int64, platform string) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:425)
- 作用: 处理 `modelsListCacheKey` 相关的内部逻辑。

参数:
- `groupID` (`*int64`): 目标分组 ID。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func prefetchedStickyGroupIDFromContext(ctx context.Context) (int64, bool)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:429)
- 作用: 处理 `prefetchedStickyGroupIDFromContext` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `int64`
- `bool`

### `func prefetchedStickyAccountIDFromContext(ctx context.Context, groupID *int64) int64`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:433)
- 作用: 处理 `prefetchedStickyAccountIDFromContext` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
返回值:
- `int64`

### `func shouldClearStickySession(account *Account, requestedModel string) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:451)
- 作用: shouldClearStickySession 检查账号是否处于不可调度状态，需要清理粘性会话绑定。 委托 IsSchedulable() 判断账号级可调度性（状态、配额、过载、限流等）， 额外检查模型级限流。 shouldClearStickySession checks if an account is in an unschedulable state and the sticky session binding should be cleared. Delegates to IsSchedulable() for account-level checks, plus model-level rate limiting.
- 源码注释: shouldClearStickySession 检查账号是否处于不可调度状态，需要清理粘性会话绑定。 委托 IsSchedulable() 判断账号级可调度性（状态、配额、过载、限流等）， 额外检查模型级限流。 shouldClearStickySession checks if an account is in an unschedulable state and the sticky session binding should be cleared. Delegates to IsSchedulable() for account-level checks, plus model-level rate limiting.

参数:
- `account` (`*Account`): 账号对象。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `bool`

### `func NewGatewayService(accountRepo AccountRepository, groupRepo GroupRepository, usageLogRepo UsageLogRepository, usageBillingRepo UsageBillingRepository, userRepo UserRepository, userSubRepo UserSubscriptionRepository, userGroupRateRepo UserGroupRateRepository, cache GatewayCache, cfg *config.Config, schedulerSnapshot *SchedulerSnapshotService, concurrencyService *ConcurrencyService, billingService *BillingService, rateLimitService *RateLimitService, billingCacheService *BillingCacheService, identityService *IdentityService, httpUpstream HTTPUpstream, deferredService *DeferredService, claudeTokenProvider *ClaudeTokenProvider, sessionLimitCache SessionLimitCache, rpmCache RPMCache, digestStore *DigestSessionStore, settingService *SettingService, tlsFPProfileService *TLSFingerprintProfileService, channelService *ChannelService, resolver *ModelPricingResolver, balanceNotifyService *BalanceNotifyService) *GatewayService`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:576)
- 作用: NewGatewayService creates a new GatewayService
- 源码注释: NewGatewayService creates a new GatewayService

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
- `usageLogRepo` (`UsageLogRepository`): 参数 `usageLogRepo`，类型 `UsageLogRepository`，具体语义需要结合调用上下文。
- `usageBillingRepo` (`UsageBillingRepository`): 参数 `usageBillingRepo`，类型 `UsageBillingRepository`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `userSubRepo` (`UserSubscriptionRepository`): 参数 `userSubRepo`，类型 `UserSubscriptionRepository`，具体语义需要结合调用上下文。
- `userGroupRateRepo` (`UserGroupRateRepository`): 参数 `userGroupRateRepo`，类型 `UserGroupRateRepository`，具体语义需要结合调用上下文。
- `cache` (`GatewayCache`): 参数 `cache`，类型 `GatewayCache`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `schedulerSnapshot` (`*SchedulerSnapshotService`): 参数 `schedulerSnapshot`，类型 `*SchedulerSnapshotService`，具体语义需要结合调用上下文。
- `concurrencyService` (`*ConcurrencyService`): 参数 `concurrencyService`，类型 `*ConcurrencyService`，具体语义需要结合调用上下文。
- `billingService` (`*BillingService`): 参数 `billingService`，类型 `*BillingService`，具体语义需要结合调用上下文。
- `rateLimitService` (`*RateLimitService`): 参数 `rateLimitService`，类型 `*RateLimitService`，具体语义需要结合调用上下文。
- `billingCacheService` (`*BillingCacheService`): 参数 `billingCacheService`，类型 `*BillingCacheService`，具体语义需要结合调用上下文。
- `identityService` (`*IdentityService`): 参数 `identityService`，类型 `*IdentityService`，具体语义需要结合调用上下文。
- `httpUpstream` (`HTTPUpstream`): 参数 `httpUpstream`，类型 `HTTPUpstream`，具体语义需要结合调用上下文。
- `deferredService` (`*DeferredService`): 参数 `deferredService`，类型 `*DeferredService`，具体语义需要结合调用上下文。
- `claudeTokenProvider` (`*ClaudeTokenProvider`): 参数 `claudeTokenProvider`，类型 `*ClaudeTokenProvider`，具体语义需要结合调用上下文。
- `sessionLimitCache` (`SessionLimitCache`): 参数 `sessionLimitCache`，类型 `SessionLimitCache`，具体语义需要结合调用上下文。
- `rpmCache` (`RPMCache`): 参数 `rpmCache`，类型 `RPMCache`，具体语义需要结合调用上下文。
- `digestStore` (`*DigestSessionStore`): 参数 `digestStore`，类型 `*DigestSessionStore`，具体语义需要结合调用上下文。
- `settingService` (`*SettingService`): 参数 `settingService`，类型 `*SettingService`，具体语义需要结合调用上下文。
- `tlsFPProfileService` (`*TLSFingerprintProfileService`): 参数 `tlsFPProfileService`，类型 `*TLSFingerprintProfileService`，具体语义需要结合调用上下文。
- `channelService` (`*ChannelService`): 参数 `channelService`，类型 `*ChannelService`，具体语义需要结合调用上下文。
- `resolver` (`*ModelPricingResolver`): 参数 `resolver`，类型 `*ModelPricingResolver`，具体语义需要结合调用上下文。
- `balanceNotifyService` (`*BalanceNotifyService`): 参数 `balanceNotifyService`，类型 `*BalanceNotifyService`，具体语义需要结合调用上下文。
返回值:
- `*GatewayService`

### `func sanitizeSystemText(text string) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:910)
- 作用: sanitizeSystemText rewrites only the fixed OpenCode identity sentence (if present). We intentionally avoid broad keyword replacement in system prompts to prevent accidentally changing user-provided instructions.
- 源码注释: sanitizeSystemText rewrites only the fixed OpenCode identity sentence (if present). We intentionally avoid broad keyword replacement in system prompts to prevent accidentally changing user-provided instructions.

参数:
- `text` (`string`): 参数 `text`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func marshalAnthropicSystemTextBlock(text string, includeCacheControl bool) ([]byte, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:925)
- 作用: 处理 `marshalAnthropicSystemTextBlock` 相关的内部逻辑。

参数:
- `text` (`string`): 参数 `text`，类型 `string`，具体语义需要结合调用上下文。
- `includeCacheControl` (`bool`): 参数 `includeCacheControl`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `error`

### `func marshalAnthropicMetadata(userID string) ([]byte, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:939)
- 作用: 处理 `marshalAnthropicMetadata` 相关的内部逻辑。

参数:
- `userID` (`string`): 目标用户 ID。
返回值:
- `[]byte`
- `error`

### `func buildJSONArrayRaw(items [][]byte) []byte`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:943)
- 作用: 处理 `buildJSONArrayRaw` 相关的内部逻辑。

参数:
- `items` (`[][]byte`): 字节数据 `items`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `[]byte`

### `func setJSONValueBytes(body []byte, path string, value any) ([]byte, bool)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:966)
- 作用: 处理 `setJSONValueBytes` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `path` (`string`): 参数 `path`，类型 `string`，具体语义需要结合调用上下文。
- `value` (`any`): 待写入、待解析或待比较的值。
返回值:
- `[]byte`
- `bool`

### `func setJSONRawBytes(body []byte, path string, raw []byte) ([]byte, bool)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:974)
- 作用: 处理 `setJSONRawBytes` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `path` (`string`): 参数 `path`，类型 `string`，具体语义需要结合调用上下文。
- `raw` (`[]byte`): 未经处理的原始输入字符串或字节数据。
返回值:
- `[]byte`
- `bool`

### `func deleteJSONPathBytes(body []byte, path string) ([]byte, bool)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:982)
- 作用: 处理 `deleteJSONPathBytes` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `path` (`string`): 参数 `path`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `bool`

### `func normalizeClaudeOAuthSystemBody(body []byte, opts claudeOAuthNormalizeOptions) ([]byte, bool)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:990)
- 作用: 处理 `normalizeClaudeOAuthSystemBody` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `opts` (`claudeOAuthNormalizeOptions`): 参数 `opts`，类型 `claudeOAuthNormalizeOptions`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `bool`

### `func ensureClaudeOAuthMetadataUserID(body []byte, userID string) ([]byte, bool)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:1040)
- 作用: 处理 `ensureClaudeOAuthMetadataUserID` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `userID` (`string`): 目标用户 ID。
返回值:
- `[]byte`
- `bool`

### `func normalizeClaudeOAuthRequestBody(body []byte, modelID string, opts claudeOAuthNormalizeOptions) ([]byte, string)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:1070)
- 作用: 处理 `normalizeClaudeOAuthRequestBody` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `modelID` (`string`): `modelID` 对应的业务 ID。
- `opts` (`claudeOAuthNormalizeOptions`): 参数 `opts`，类型 `claudeOAuthNormalizeOptions`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `string`

### `func hashBodyForSessionSeed(body []byte) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:1316)
- 作用: hashBodyForSessionSeed 为 sessionID 提供一个稳定但仅对本次请求特征化的种子。 复用 SHA-256 + 截断，与 generateSessionUUID 的输入格式对齐。
- 源码注释: hashBodyForSessionSeed 为 sessionID 提供一个稳定但仅对本次请求特征化的种子。 复用 SHA-256 + 截断，与 generateSessionUUID 的输入格式对齐。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `string`

### `func GenerateSessionUUID(seed string) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:1325)
- 作用: GenerateSessionUUID creates a deterministic UUID4 from a seed string.
- 源码注释: GenerateSessionUUID creates a deterministic UUID4 from a seed string.

参数:
- `seed` (`string`): 参数 `seed`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func generateSessionUUID(seed string) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:1329)
- 作用: 处理 `generateSessionUUID` 相关的内部逻辑。

参数:
- `seed` (`string`): 参数 `seed`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func windowCostFromPrefetchContext(ctx context.Context, accountID int64) (float64, bool)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2392)
- 作用: 处理 `windowCostFromPrefetchContext` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `float64`
- `bool`

### `func rpmFromPrefetchContext(ctx context.Context, accountID int64) (int, bool)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2582)
- 作用: 处理 `rpmFromPrefetchContext` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `int`
- `bool`

### `func filterByMinPriority(accounts []accountWithLoad) []accountWithLoad`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2723)
- 作用: filterByMinPriority 过滤出优先级最小的账号集合
- 源码注释: filterByMinPriority 过滤出优先级最小的账号集合

参数:
- `accounts` (`[]accountWithLoad`): 账号对象集合。
返回值:
- `[]accountWithLoad`

### `func filterByMinLoadRate(accounts []accountWithLoad) []accountWithLoad`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2743)
- 作用: filterByMinLoadRate 过滤出负载率最低的账号集合
- 源码注释: filterByMinLoadRate 过滤出负载率最低的账号集合

参数:
- `accounts` (`[]accountWithLoad`): 账号对象集合。
返回值:
- `[]accountWithLoad`

### `func selectByLRU(accounts []accountWithLoad, preferOAuth bool) *accountWithLoad`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2764)
- 作用: selectByLRU 从集合中选择最久未用的账号 如果有多个账号具有相同的最小 LastUsedAt，则随机选择一个
- 源码注释: selectByLRU 从集合中选择最久未用的账号 如果有多个账号具有相同的最小 LastUsedAt，则随机选择一个

参数:
- `accounts` (`[]accountWithLoad`): 账号对象集合。
- `preferOAuth` (`bool`): 参数 `preferOAuth`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*accountWithLoad`

### `func sortAccountsByPriorityAndLastUsed(accounts []*Account, preferOAuth bool)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2822)
- 作用: 处理 `sortAccountsByPriorityAndLastUsed` 相关的内部逻辑。

参数:
- `accounts` (`[]*Account`): 账号对象集合。
- `preferOAuth` (`bool`): 参数 `preferOAuth`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func shuffleWithinSortGroups(accounts []accountWithLoad)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2847)
- 作用: shuffleWithinSortGroups 对排序后的 accountWithLoad 切片，按 (Priority, LoadRate, LastUsedAt) 分组后组内随机打乱。 防止并发请求读取同一快照时，确定性排序导致所有请求命中相同账号。
- 源码注释: shuffleWithinSortGroups 对排序后的 accountWithLoad 切片，按 (Priority, LoadRate, LastUsedAt) 分组后组内随机打乱。 防止并发请求读取同一快照时，确定性排序导致所有请求命中相同账号。

参数:
- `accounts` (`[]accountWithLoad`): 账号对象集合。
返回值:
- 无返回值。

### `func sameAccountWithLoadGroup(a, b accountWithLoad) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2867)
- 作用: sameAccountWithLoadGroup 判断两个 accountWithLoad 是否属于同一排序组
- 源码注释: sameAccountWithLoadGroup 判断两个 accountWithLoad 是否属于同一排序组

参数:
- `a` (`accountWithLoad`): 参数 `a`，类型 `accountWithLoad`，具体语义需要结合调用上下文。
- `b` (`accountWithLoad`): 参数 `b`，类型 `accountWithLoad`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func shuffleWithinPriorityAndLastUsed(accounts []*Account, preferOAuth bool)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2883)
- 作用: shuffleWithinPriorityAndLastUsed 对排序后的 []*Account 切片，按 (Priority, LastUsedAt) 分组后组内随机打乱。 注意：当 preferOAuth=true 时，需要保证 OAuth 账号在同组内仍然优先，否则会把排序时的偏好打散掉。 因此这里采用"组内分区 + 分区内 shuffle"的方式： - 先把同组账号按 (OAuth / 非 OAuth) 拆成两段，保持 OAuth 段在前； - 再分别在各段内随机打散，避免热点。
- 源码注释: shuffleWithinPriorityAndLastUsed 对排序后的 []*Account 切片，按 (Priority, LastUsedAt) 分组后组内随机打乱。 注意：当 preferOAuth=true 时，需要保证 OAuth 账号在同组内仍然优先，否则会把排序时的偏好打散掉。 因此这里采用"组内分区 + 分区内 shuffle"的方式： - 先把同组账号按 (OAuth / 非 OAuth) 拆成两段，保持 OAuth 段在前； - 再分别在各段内随机打散，避免热点。

参数:
- `accounts` (`[]*Account`): 账号对象集合。
- `preferOAuth` (`bool`): 参数 `preferOAuth`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func sameAccountGroup(a, b *Account) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2923)
- 作用: sameAccountGroup 判断两个 Account 是否属于同一排序组（Priority + LastUsedAt）
- 源码注释: sameAccountGroup 判断两个 Account 是否属于同一排序组（Priority + LastUsedAt）

参数:
- `a` (`*Account`): 参数 `a`，类型 `*Account`，具体语义需要结合调用上下文。
- `b` (`*Account`): 参数 `b`，类型 `*Account`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func sameLastUsedAt(a, b *time.Time) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2931)
- 作用: sameLastUsedAt 判断两个 LastUsedAt 是否相同（精度到秒）
- 源码注释: sameLastUsedAt 判断两个 LastUsedAt 是否相同（精度到秒）

参数:
- `a` (`*time.Time`): 时间参数 `a`。
- `b` (`*time.Time`): 时间参数 `b`。
返回值:
- `bool`

### `func sortAccountsByPriorityOnly(accounts []*Account, preferOAuth bool)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2956)
- 作用: sortAccountsByPriorityOnly 仅按优先级排序
- 源码注释: sortAccountsByPriorityOnly 仅按优先级排序

参数:
- `accounts` (`[]*Account`): 账号对象集合。
- `preferOAuth` (`bool`): 参数 `preferOAuth`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func shuffleWithinPriority(accounts []*Account)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2970)
- 作用: shuffleWithinPriority 在同优先级内随机打乱顺序
- 源码注释: shuffleWithinPriority 在同优先级内随机打乱顺序

参数:
- `accounts` (`[]*Account`): 账号对象集合。
返回值:
- 无返回值。

### `func isPlatformFilteredForSelection(acc *Account, platform string, allowMixedScheduling bool) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:3639)
- 作用: 处理 `isPlatformFilteredForSelection` 相关的内部逻辑。

参数:
- `acc` (`*Account`): 参数 `acc`，类型 `*Account`，具体语义需要结合调用上下文。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `allowMixedScheduling` (`bool`): 参数 `allowMixedScheduling`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func appendSelectionFailureSampleID(samples []int64, id int64) []int64`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:3655)
- 作用: 处理 `appendSelectionFailureSampleID` 相关的内部逻辑。

参数:
- `samples` (`[]int64`): 参数 `samples`，类型 `[]int64`，具体语义需要结合调用上下文。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `[]int64`

### `func appendSelectionFailureRateSample(samples []string, accountID int64, remaining time.Duration) []string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:3663)
- 作用: 处理 `appendSelectionFailureRateSample` 相关的内部逻辑。

参数:
- `samples` (`[]string`): 参数 `samples`，类型 `[]string`，具体语义需要结合调用上下文。
- `accountID` (`int64`): 目标账号 ID。
- `remaining` (`time.Duration`): 参数 `remaining`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `[]string`

### `func summarizeSelectionFailureStats(stats selectionFailureStats) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:3671)
- 作用: 处理 `summarizeSelectionFailureStats` 相关的内部逻辑。

参数:
- `stats` (`selectionFailureStats`): 参数 `stats`，类型 `selectionFailureStats`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func retryBackoffDelay(attempt int) time.Duration`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:3821)
- 作用: 处理 `retryBackoffDelay` 相关的内部逻辑。

参数:
- `attempt` (`int`): 参数 `attempt`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `time.Duration`

### `func sleepWithContext(ctx context.Context, d time.Duration) error`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:3833)
- 作用: 处理 `sleepWithContext` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `d` (`time.Duration`): 参数 `d`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func isClaudeCodeClient(userAgent string, metadataUserID string) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:3863)
- 作用: isClaudeCodeClient 判断请求是否来自真正的 Claude Code 客户端。 判定条件： 1. User-Agent 匹配 claude-cli/X.Y.Z（大小写不敏感） 2. metadata.user_id 符合 Claude Code 格式（legacy 或 JSON 格式） 只检查 metadata.user_id 非空不够严格：第三方工具（opencode 等）可能伪造 UA 并附带任意 metadata.user_id 字符串，从而绕过 mimicry。必须通过 ParseMetadataUserID 验证格式才能确认是真正的 Claude Code 客户端。
- 源码注释: isClaudeCodeClient 判断请求是否来自真正的 Claude Code 客户端。 判定条件： 1. User-Agent 匹配 claude-cli/X.Y.Z（大小写不敏感） 2. metadata.user_id 符合 Claude Code 格式（legacy 或 JSON 格式） 只检查 metadata.user_id 非空不够严格：第三方工具（opencode 等）可能伪造 UA 并附带任意 metadata.user_id 字符串，从而绕过 mimicry。必须通过 ParseMetadataUserID 验证格式才能确认是真正的 Claude Code 客户端。

参数:
- `userAgent` (`string`): 参数 `userAgent`，类型 `string`，具体语义需要结合调用上下文。
- `metadataUserID` (`string`): `metadataUserID` 对应的业务 ID。
返回值:
- `bool`

### `func normalizeSystemParam(system any) any`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:3873)
- 作用: normalizeSystemParam 将 json.RawMessage 类型的 system 参数转为标准 Go 类型（string / []any / nil）， 避免 type switch 中 json.RawMessage（底层 []byte）无法匹配 case string / case []any / case nil 的问题。 这是 Go 的 typed nil 陷阱：(json.RawMessage, nil) ≠ (nil, nil)。
- 源码注释: normalizeSystemParam 将 json.RawMessage 类型的 system 参数转为标准 Go 类型（string / []any / nil）， 避免 type switch 中 json.RawMessage（底层 []byte）无法匹配 case string / case []any / case nil 的问题。 这是 Go 的 typed nil 陷阱：(json.RawMessage, nil) ≠ (nil, nil)。

参数:
- `system` (`any`): 参数 `system`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- `any`

### `func systemIncludesClaudeCodePrompt(system any) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:3890)
- 作用: systemIncludesClaudeCodePrompt 检查 system 中是否已包含 Claude Code 提示词 使用前缀匹配支持多种变体（标准版、Agent SDK 版等）
- 源码注释: systemIncludesClaudeCodePrompt 检查 system 中是否已包含 Claude Code 提示词 使用前缀匹配支持多种变体（标准版、Agent SDK 版等）

参数:
- `system` (`any`): 参数 `system`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func hasClaudeCodePrefix(text string) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:3908)
- 作用: hasClaudeCodePrefix 检查文本是否以 Claude Code 提示词的特征前缀开头
- 源码注释: hasClaudeCodePrefix 检查文本是否以 Claude Code 提示词的特征前缀开头

参数:
- `text` (`string`): 参数 `text`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func injectClaudeCodePrompt(body []byte, system any) []byte`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:3919)
- 作用: injectClaudeCodePrompt 在 system 开头注入 Claude Code 提示词 处理 null、字符串、数组三种格式
- 源码注释: injectClaudeCodePrompt 在 system 开头注入 Claude Code 提示词 处理 null、字符串、数组三种格式

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `system` (`any`): 参数 `system`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- `[]byte`

### `func rewriteSystemForNonClaudeCode(body []byte, system any) []byte`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:4026)
- 作用: rewriteSystemForNonClaudeCode 将非 Claude Code 客户端的 system prompt 迁移至 messages， system 字段仅保留 Claude Code 标识提示词。 Anthropic 基于 system 参数内容检测第三方应用，仅前置追加 Claude Code 提示词 无法通过检测，因为后续内容仍为非 Claude Code 格式。 策略：将原始 system prompt 提取并注入为 user/assistant 消息对，system 仅保留 Claude Code 标识。
- 源码注释: rewriteSystemForNonClaudeCode 将非 Claude Code 客户端的 system prompt 迁移至 messages， system 字段仅保留 Claude Code 标识提示词。 Anthropic 基于 system 参数内容检测第三方应用，仅前置追加 Claude Code 提示词 无法通过检测，因为后续内容仍为非 Claude Code 格式。 策略：将原始 system prompt 提取并注入为 user/assistant 消息对，system 仅保留 Claude Code 标识。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `system` (`any`): 参数 `system`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- `[]byte`

### `func collectCacheControlPaths(body []byte) (invalidThinking []cacheControlPath, messagePaths []string, toolPaths []string, systemPaths []string)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:4109)
- 作用: 处理 `collectCacheControlPaths` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `invalidThinking []cacheControlPath`
- `messagePaths []string`
- `toolPaths []string`
- `systemPaths []string`

### `func enforceCacheControlLimit(body []byte) []byte`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:4175)
- 作用: enforceCacheControlLimit 强制执行 cache_control 块数量限制（最多 4 个） 超限时优先移除工具断点，再移除 messages 断点，最后才移除 system 断点。
- 源码注释: enforceCacheControlLimit 强制执行 cache_control 块数量限制（最多 4 个） 超限时优先移除工具断点，再移除 messages 断点，最后才移除 system 断点。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`

### `func injectAnthropicCacheControlTTL1h(body []byte) []byte`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:4260)
- 作用: injectAnthropicCacheControlTTL1h 将已有 ephemeral cache_control 块的 ttl 强制写为 1h。 仅修改已经存在的 cache_control，不新增缓存断点。
- 源码注释: injectAnthropicCacheControlTTL1h 将已有 ephemeral cache_control 块的 ttl 强制写为 1h。 仅修改已经存在的 cache_control，不新增缓存断点。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`

### `func forceEphemeralCacheControlTTL(body []byte, ttl string) []byte`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:4264)
- 作用: 处理 `forceEphemeralCacheControlTTL` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `ttl` (`string`): 缓存、锁或会话的存活时间。
返回值:
- `[]byte`

### `func extractAnthropicSSEDataLine(line string) (string, bool)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:5445)
- 作用: 处理 `extractAnthropicSSEDataLine` 相关的内部逻辑。

参数:
- `line` (`string`): 参数 `line`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `bool`

### `func parseClaudeUsageFromResponseBody(body []byte) *ClaudeUsage`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:5530)
- 作用: 处理 `parseClaudeUsageFromResponseBody` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `*ClaudeUsage`

### `func writeAnthropicPassthroughResponseHeaders(dst http.Header, src http.Header, filter *responseheaders.CompiledHeaderFilter)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:5591)
- 作用: 处理 `writeAnthropicPassthroughResponseHeaders` 相关的内部逻辑。

参数:
- `dst` (`http.Header`): 参数 `dst`，类型 `http.Header`，具体语义需要结合调用上下文。
- `src` (`http.Header`): 参数 `src`，类型 `http.Header`，具体语义需要结合调用上下文。
- `filter` (`*responseheaders.CompiledHeaderFilter`): 筛选条件。
返回值:
- 无返回值。

### `func requestNeedsBetaFeatures(body []byte) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6253)
- 作用: 处理 `requestNeedsBetaFeatures` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `bool`

### `func defaultAPIKeyBetaHeader(body []byte) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6265)
- 作用: 处理 `defaultAPIKeyBetaHeader` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `string`

### `func applyClaudeOAuthHeaderDefaults(req *http.Request)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6273)
- 作用: 处理 `applyClaudeOAuthHeaderDefaults` 相关的内部逻辑。

参数:
- `req` (`*http.Request`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- 无返回值。

### `func mergeAnthropicBeta(required []string, incoming string) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6290)
- 作用: 处理 `mergeAnthropicBeta` 相关的内部逻辑。

参数:
- `required` (`[]string`): 参数 `required`，类型 `[]string`，具体语义需要结合调用上下文。
- `incoming` (`string`): 参数 `incoming`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func mergeAnthropicBetaDropping(required []string, incoming string, drop map[string]struct{}) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6315)
- 作用: 处理 `mergeAnthropicBetaDropping` 相关的内部逻辑。

参数:
- `required` (`[]string`): 参数 `required`，类型 `[]string`，具体语义需要结合调用上下文。
- `incoming` (`string`): 参数 `incoming`，类型 `string`，具体语义需要结合调用上下文。
- `drop` (`map[string]struct{}`): 参数 `drop`，类型 `map[string]struct{}`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func stripBetaTokens(header string, tokens []string) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6335)
- 作用: stripBetaTokens removes the given beta tokens from a comma-separated header value.
- 源码注释: stripBetaTokens removes the given beta tokens from a comma-separated header value.

参数:
- `header` (`string`): 参数 `header`，类型 `string`，具体语义需要结合调用上下文。
- `tokens` (`[]string`): 参数 `tokens`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func stripBetaTokensWithSet(header string, drop map[string]struct{}) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6342)
- 作用: 处理 `stripBetaTokensWithSet` 相关的内部逻辑。

参数:
- `header` (`string`): 参数 `header`，类型 `string`，具体语义需要结合调用上下文。
- `drop` (`map[string]struct{}`): 参数 `drop`，类型 `map[string]struct{}`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func mergeDropSets(policySet map[string]struct{}, extra ...string) map[string]struct{}`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6415)
- 作用: mergeDropSets merges the static defaultDroppedBetasSet with dynamic policy filter tokens. Returns defaultDroppedBetasSet directly when policySet is empty (zero allocation).
- 源码注释: mergeDropSets merges the static defaultDroppedBetasSet with dynamic policy filter tokens. Returns defaultDroppedBetasSet directly when policySet is empty (zero allocation).

参数:
- `policySet` (`map[string]struct{}`): 参数 `policySet`，类型 `map[string]struct{}`，具体语义需要结合调用上下文。
- `extra` (`...string`): 参数 `extra`，类型 `...string`，具体语义需要结合调用上下文。
返回值:
- `map[string]struct{}`

### `func betaPolicyScopeMatches(scope string, isOAuth bool, isBedrock bool) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6451)
- 作用: betaPolicyScopeMatches checks whether a rule's scope matches the current account type.
- 源码注释: betaPolicyScopeMatches checks whether a rule's scope matches the current account type.

参数:
- `scope` (`string`): 参数 `scope`，类型 `string`，具体语义需要结合调用上下文。
- `isOAuth` (`bool`): 布尔控制参数 `isOAuth`，用于开关或条件判断。
- `isBedrock` (`bool`): 布尔控制参数 `isBedrock`，用于开关或条件判断。
返回值:
- `bool`

### `func matchModelWhitelist(model string, whitelist []string) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6468)
- 作用: matchModelWhitelist checks if a model matches any pattern in the whitelist. Reuses matchModelPattern from group.go which supports exact and wildcard prefix matching.
- 源码注释: matchModelWhitelist checks if a model matches any pattern in the whitelist. Reuses matchModelPattern from group.go which supports exact and wildcard prefix matching.

参数:
- `model` (`string`): 模型名称。
- `whitelist` (`[]string`): 参数 `whitelist`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func resolveRuleAction(rule BetaPolicyRule, model string) (action, errorMessage string)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6480)
- 作用: resolveRuleAction determines the effective action and error message for a rule given the request model. When ModelWhitelist is empty, the rule's primary Action/ErrorMessage applies unconditionally. When non-empty, Action applies to matching models; FallbackAction/FallbackErrorMessage applies to others.
- 源码注释: resolveRuleAction determines the effective action and error message for a rule given the request model. When ModelWhitelist is empty, the rule's primary Action/ErrorMessage applies unconditionally. When non-empty, Action applies to matching models; FallbackAction/FallbackErrorMessage applies to others.

参数:
- `rule` (`BetaPolicyRule`): 参数 `rule`，类型 `BetaPolicyRule`，具体语义需要结合调用上下文。
- `model` (`string`): 模型名称。
返回值:
- `action string`
- `errorMessage string`

### `func droppedBetaSet(extra ...string) map[string]struct{}`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6494)
- 作用: droppedBetaSet returns claude.DroppedBetas as a set, with optional extra tokens.
- 源码注释: droppedBetaSet returns claude.DroppedBetas as a set, with optional extra tokens.

参数:
- `extra` (`...string`): 参数 `extra`，类型 `...string`，具体语义需要结合调用上下文。
返回值:
- `map[string]struct{}`

### `func containsBetaToken(header, token string) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6506)
- 作用: containsBetaToken checks if a comma-separated header value contains the given token.
- 源码注释: containsBetaToken checks if a comma-separated header value contains the given token.

参数:
- `header` (`string`): 参数 `header`，类型 `string`，具体语义需要结合调用上下文。
- `token` (`string`): 访问令牌、临时令牌或通用 token。
返回值:
- `bool`

### `func filterBetaTokens(tokens []string, filterSet map[string]struct{}) []string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6518)
- 作用: 处理 `filterBetaTokens` 相关的内部逻辑。

参数:
- `tokens` (`[]string`): 参数 `tokens`，类型 `[]string`，具体语义需要结合调用上下文。
- `filterSet` (`map[string]struct{}`): 参数 `filterSet`，类型 `map[string]struct{}`，具体语义需要结合调用上下文。
返回值:
- `[]string`

### `func buildBetaTokenSet(tokens []string) map[string]struct{}`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6590)
- 作用: 处理 `buildBetaTokenSet` 相关的内部逻辑。

参数:
- `tokens` (`[]string`): 参数 `tokens`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `map[string]struct{}`

### `func applyClaudeCodeMimicHeaders(req *http.Request, isStream bool)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6606)
- 作用: applyClaudeCodeMimicHeaders forces "Claude Code-like" request headers. This mirrors opencode-anthropic-auth behavior: do not trust downstream headers when using Claude Code-scoped OAuth credentials.
- 源码注释: applyClaudeCodeMimicHeaders forces "Claude Code-like" request headers. This mirrors opencode-anthropic-auth behavior: do not trust downstream headers when using Claude Code-scoped OAuth credentials.

参数:
- `req` (`*http.Request`): 请求参数对象，聚合当前操作所需的输入字段。
- `isStream` (`bool`): 布尔控制参数 `isStream`，用于开关或条件判断。
返回值:
- 无返回值。

### `func truncateForLog(b []byte, maxBytes int) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6632)
- 作用: 处理 `truncateForLog` 相关的内部逻辑。

参数:
- `b` (`[]byte`): 字节数据 `b`，通常是原始报文、二进制内容或序列化结果。
- `maxBytes` (`int`): 参数 `maxBytes`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func matchSignaturePatterns(respBody []byte, patterns []string) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6682)
- 作用: matchSignaturePatterns 检查响应体是否匹配自定义关键词列表（不区分大小写）。
- 源码注释: matchSignaturePatterns 检查响应体是否匹配自定义关键词列表（不区分大小写）。

参数:
- `respBody` (`[]byte`): 字节数据 `respBody`，通常是原始报文、二进制内容或序列化结果。
- `patterns` (`[]string`): 参数 `patterns`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func sanitizeStreamError(err error) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6770)
- 作用: sanitizeStreamError 返回不含网络地址的客户端可见错误描述。 默认 (*net.OpError).Error() 会拼接 Source/Addr 字段，泄露内部 IP/端口与上游 服务器地址（例如 "read tcp 10.0.0.1:54321->52.1.2.3:443: read: connection reset by peer"）。该函数只保留可识别的错误类别，原始 err 仍在调用点写入日志。
- 源码注释: sanitizeStreamError 返回不含网络地址的客户端可见错误描述。 默认 (*net.OpError).Error() 会拼接 Source/Addr 字段，泄露内部 IP/端口与上游 服务器地址（例如 "read tcp 10.0.0.1:54321->52.1.2.3:443: read: connection reset by peer"）。该函数只保留可识别的错误类别，原始 err 仍在调用点写入日志。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func ExtractUpstreamErrorMessage(body []byte) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6811)
- 作用: ExtractUpstreamErrorMessage 从上游响应体中提取错误消息 支持 Claude 风格的错误格式：{"type":"error","error":{"type":"...","message":"..."}}
- 源码注释: ExtractUpstreamErrorMessage 从上游响应体中提取错误消息 支持 Claude 风格的错误格式：{"type":"error","error":{"type":"...","message":"..."}}

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `string`

### `func extractUpstreamErrorMessage(body []byte) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6815)
- 作用: 处理 `extractUpstreamErrorMessage` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `string`

### `func extractUpstreamErrorCode(body []byte) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6837)
- 作用: 处理 `extractUpstreamErrorCode` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `string`

### `func isCountTokensUnsupported404(statusCode int, body []byte) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6860)
- 作用: 处理 `isCountTokensUnsupported404` 相关的内部逻辑。

参数:
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `bool`

### `func mergeSSEUsagePatch(usage *ClaudeUsage, patch *sseUsagePatch)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:7645)
- 作用: 处理 `mergeSSEUsagePatch` 相关的内部逻辑。

参数:
- `usage` (`*ClaudeUsage`): 参数 `usage`，类型 `*ClaudeUsage`，具体语义需要结合调用上下文。
- `patch` (`*sseUsagePatch`): 参数 `patch`，类型 `*sseUsagePatch`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func parseSSEUsageInt(value any) (int, bool)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:7670)
- 作用: 处理 `parseSSEUsageInt` 相关的内部逻辑。

参数:
- `value` (`any`): 待写入、待解析或待比较的值。
返回值:
- `int`
- `bool`

### `func applyCacheTTLOverride(usage *ClaudeUsage, target string) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:7699)
- 作用: applyCacheTTLOverride 将所有 cache creation tokens 归入指定的 TTL 类型。 target 为 "5m" 或 "1h"。返回 true 表示发生了变更。
- 源码注释: applyCacheTTLOverride 将所有 cache creation tokens 归入指定的 TTL 类型。 target 为 "5m" 或 "1h"。返回 true 表示发生了变更。

参数:
- `usage` (`*ClaudeUsage`): 参数 `usage`，类型 `*ClaudeUsage`，具体语义需要结合调用上下文。
- `target` (`string`): 参数 `target`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func rewriteCacheCreationJSON(usageObj map[string]any, target string) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:7728)
- 作用: rewriteCacheCreationJSON 在 JSON usage 对象中重写 cache_creation 嵌套对象的 TTL 分类。 usageObj 是 usage JSON 对象（map[string]any）。
- 源码注释: rewriteCacheCreationJSON 在 JSON usage 对象中重写 cache_creation 嵌套对象的 TTL 分类。 usageObj 是 usage JSON 对象（map[string]any）。

参数:
- `usageObj` (`map[string]any`): 参数 `usageObj`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `target` (`string`): 参数 `target`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func postUsageBilling(ctx context.Context, p *postUsageBillingParams, deps *billingDeps)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:7932)
- 作用: postUsageBilling is the legacy fallback billing path used when the unified billing repo is unavailable (nil). Production uses applyUsageBilling → repo.Apply for atomic billing. This path only runs in tests or degraded mode.
- 源码注释: postUsageBilling is the legacy fallback billing path used when the unified billing repo is unavailable (nil). Production uses applyUsageBilling → repo.Apply for atomic billing. This path only runs in tests or degraded mode.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `p` (`*postUsageBillingParams`): 参数 `p`，类型 `*postUsageBillingParams`，具体语义需要结合调用上下文。
- `deps` (`*billingDeps`): 参数 `deps`，类型 `*billingDeps`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func resolveUsageBillingRequestID(ctx context.Context, upstreamRequestID string) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:7979)
- 作用: 处理 `resolveUsageBillingRequestID` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `upstreamRequestID` (`string`): `upstreamRequestID` 对应的业务 ID。
返回值:
- `string`

### `func resolveUsageBillingPayloadFingerprint(ctx context.Context, requestPayloadHash string) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:7994)
- 作用: 处理 `resolveUsageBillingPayloadFingerprint` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `requestPayloadHash` (`string`): 参数 `requestPayloadHash`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func buildUsageBillingCommand(requestID string, usageLog *UsageLog, p *postUsageBillingParams) *UsageBillingCommand`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8009)
- 作用: 处理 `buildUsageBillingCommand` 相关的内部逻辑。

参数:
- `requestID` (`string`): 请求唯一标识。
- `usageLog` (`*UsageLog`): 参数 `usageLog`，类型 `*UsageLog`，具体语义需要结合调用上下文。
- `p` (`*postUsageBillingParams`): 参数 `p`，类型 `*postUsageBillingParams`，具体语义需要结合调用上下文。
返回值:
- `*UsageBillingCommand`

### `func applyUsageBilling(ctx context.Context, requestID string, usageLog *UsageLog, p *postUsageBillingParams, deps *billingDeps, repo UsageBillingRepository) (bool, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8066)
- 作用: 处理 `applyUsageBilling` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `requestID` (`string`): 请求唯一标识。
- `usageLog` (`*UsageLog`): 参数 `usageLog`，类型 `*UsageLog`，具体语义需要结合调用上下文。
- `p` (`*postUsageBillingParams`): 参数 `p`，类型 `*postUsageBillingParams`，具体语义需要结合调用上下文。
- `deps` (`*billingDeps`): 参数 `deps`，类型 `*billingDeps`，具体语义需要结合调用上下文。
- `repo` (`UsageBillingRepository`): 参数 `repo`，类型 `UsageBillingRepository`，具体语义需要结合调用上下文。
返回值:
- `bool`
- `error`

### `func finalizePostUsageBilling(p *postUsageBillingParams, deps *billingDeps, result *UsageBillingApplyResult)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8100)
- 作用: 处理 `finalizePostUsageBilling` 相关的内部逻辑。

参数:
- `p` (`*postUsageBillingParams`): 参数 `p`，类型 `*postUsageBillingParams`，具体语义需要结合调用上下文。
- `deps` (`*billingDeps`): 参数 `deps`，类型 `*billingDeps`，具体语义需要结合调用上下文。
- `result` (`*UsageBillingApplyResult`): 参数 `result`，类型 `*UsageBillingApplyResult`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func notifyBalanceLow(p *postUsageBillingParams, deps *billingDeps, result *UsageBillingApplyResult)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8128)
- 作用: notifyBalanceLow sends balance low notification after deduction. When result.NewBalance is available (from DB transaction RETURNING), it is used directly to reconstruct oldBalance, avoiding stale Redis reads and concurrent-deduction races.
- 源码注释: notifyBalanceLow sends balance low notification after deduction. When result.NewBalance is available (from DB transaction RETURNING), it is used directly to reconstruct oldBalance, avoiding stale Redis reads and concurrent-deduction races.

参数:
- `p` (`*postUsageBillingParams`): 参数 `p`，类型 `*postUsageBillingParams`，具体语义需要结合调用上下文。
- `deps` (`*billingDeps`): 参数 `deps`，类型 `*billingDeps`，具体语义需要结合调用上下文。
- `result` (`*UsageBillingApplyResult`): 参数 `result`，类型 `*UsageBillingApplyResult`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func resolveOldBalance(p *postUsageBillingParams, result *UsageBillingApplyResult) float64`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8158)
- 作用: resolveOldBalance returns the pre-deduction balance. Prefers the DB transaction result (newBalance + cost) over snapshot.
- 源码注释: resolveOldBalance returns the pre-deduction balance. Prefers the DB transaction result (newBalance + cost) over snapshot.

参数:
- `p` (`*postUsageBillingParams`): 参数 `p`，类型 `*postUsageBillingParams`，具体语义需要结合调用上下文。
- `result` (`*UsageBillingApplyResult`): 参数 `result`，类型 `*UsageBillingApplyResult`，具体语义需要结合调用上下文。
返回值:
- `float64`

### `func notifyAccountQuota(p *postUsageBillingParams, deps *billingDeps, result *UsageBillingApplyResult)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8169)
- 作用: notifyAccountQuota sends account quota threshold notification after increment. When result.QuotaState is available (from DB transaction RETURNING), it is passed directly to avoid a separate DB read that may see stale or concurrently-modified data.
- 源码注释: notifyAccountQuota sends account quota threshold notification after increment. When result.QuotaState is available (from DB transaction RETURNING), it is passed directly to avoid a separate DB read that may see stale or concurrently-modified data.

参数:
- `p` (`*postUsageBillingParams`): 参数 `p`，类型 `*postUsageBillingParams`，具体语义需要结合调用上下文。
- `deps` (`*billingDeps`): 参数 `deps`，类型 `*billingDeps`，具体语义需要结合调用上下文。
- `result` (`*UsageBillingApplyResult`): 参数 `result`，类型 `*UsageBillingApplyResult`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func detachedBillingContext(ctx context.Context) (context.Context, context.CancelFunc)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8197)
- 作用: 处理 `detachedBillingContext` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `context.Context`
- `context.CancelFunc`

### `func detachStreamUpstreamContext(ctx context.Context, stream bool) (context.Context, context.CancelFunc)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8205)
- 作用: 处理 `detachStreamUpstreamContext` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `stream` (`bool`): 是否以流式方式处理请求或响应。
返回值:
- `context.Context`
- `context.CancelFunc`

### `func detachUpstreamContext(ctx context.Context) (context.Context, context.CancelFunc)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8215)
- 作用: 处理 `detachUpstreamContext` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `context.Context`
- `context.CancelFunc`

### `func writeUsageLogBestEffort(ctx context.Context, repo UsageLogRepository, usageLog *UsageLog, logKey string)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8243)
- 作用: 处理 `writeUsageLogBestEffort` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `repo` (`UsageLogRepository`): 参数 `repo`，类型 `UsageLogRepository`，具体语义需要结合调用上下文。
- `usageLog` (`*UsageLog`): 参数 `usageLog`，类型 `*UsageLog`，具体语义需要结合调用上下文。
- `logKey` (`string`): 参数 `logKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func resolveBillingMode(result *ForwardResult, cost *CostBreakdown) *string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8677)
- 作用: resolveBillingMode 根据计费结果和请求类型确定计费模式。
- 源码注释: resolveBillingMode 根据计费结果和请求类型确定计费模式。

参数:
- `result` (`*ForwardResult`): 参数 `result`，类型 `*ForwardResult`，具体语义需要结合调用上下文。
- `cost` (`*CostBreakdown`): 成本、费用或扣费金额。
返回值:
- `*string`

### `func optionalSubscriptionID(subscription *UserSubscription) *int64`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8690)
- 作用: 处理 `optionalSubscriptionID` 相关的内部逻辑。

参数:
- `subscription` (`*UserSubscription`): 参数 `subscription`，类型 `*UserSubscription`，具体语义需要结合调用上下文。
返回值:
- `*int64`

### `func billingModelForRestriction(source, requestedModel, channelMappedModel string) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8744)
- 作用: billingModelForRestriction 根据计费基准确定限制检查使用的模型。 upstream 返回空（需逐账号检查）。
- 源码注释: billingModelForRestriction 根据计费基准确定限制检查使用的模型。 upstream 返回空（需逐账号检查）。

参数:
- `source` (`string`): 参数 `source`，类型 `string`，具体语义需要结合调用上下文。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `channelMappedModel` (`string`): 参数 `channelMappedModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func resolveAccountUpstreamModel(account *Account, requestedModel string) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8771)
- 作用: resolveAccountUpstreamModel 确定账号将请求模型映射为什么上游模型。
- 源码注释: resolveAccountUpstreamModel 确定账号将请求模型映射为什么上游模型。

参数:
- `account` (`*Account`): 账号对象。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `string`

### `func reconcileCachedTokens(usage map[string]any) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:9473)
- 作用: reconcileCachedTokens 兼容 Kimi 等上游： 将 OpenAI 风格的 cached_tokens 映射到 Claude 标准的 cache_read_input_tokens
- 源码注释: reconcileCachedTokens 兼容 Kimi 等上游： 将 OpenAI 风格的 cached_tokens 映射到 Claude 标准的 cache_read_input_tokens

参数:
- `usage` (`map[string]any`): 参数 `usage`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

## backend/internal/service/gateway_tool_rewrite.go

### `func buildDynamicToolMap(toolNames []string) map[string]string`

- 定义位置: [backend/internal/service/gateway_tool_rewrite.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_tool_rewrite.go:62)
- 作用: buildDynamicToolMap 构造 tools 的动态假名映射。 与 Parrot _build_dynamic_tool_map 语义等价： - tools 数量 ≤ dynamicToolMapThreshold 时返回 nil（不做动态映射，走静态 fallback） - 同一组 tool_names 在同进程内映射稳定（保证 cache 命中） Parrot 用 `random.Random(hash(tuple(tool_names)))` 作 seed + shuffle 前缀池； Go 无法字节级复刻 Python hash，但"稳定性"和"前缀池打散"两个不变量都保留： 用 fnv64a(strings.Join(names, "\x00")) 作 seed 喂 math/rand.New。 字节级不同不影响上游判定（Anthropic 不会验证我们的随机种子算法）。
- 源码注释: buildDynamicToolMap 构造 tools 的动态假名映射。 与 Parrot _build_dynamic_tool_map 语义等价： - tools 数量 ≤ dynamicToolMapThreshold 时返回 nil（不做动态映射，走静态 fallback） - 同一组 tool_names 在同进程内映射稳定（保证 cache 命中） Parrot 用 `random.Random(hash(tuple(tool_names)))` 作 seed + shuffle 前缀池； Go 无法字节级复刻 Python hash，但"稳定性"和"前缀池打散"两个不变量都保留： 用 fnv64a(strings.Join(names, "\x00")) 作 seed 喂 math/rand.New。 字节级不同不影响上游判定（Anthropic 不会验证我们的随机种子算法）。

参数:
- `toolNames` (`[]string`): 参数 `toolNames`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `map[string]string`

### `func sanitizeToolName(name string, dynamic map[string]string) string`

- 定义位置: [backend/internal/service/gateway_tool_rewrite.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_tool_rewrite.go:94)
- 作用: sanitizeToolName 把真名转成假名。 与 Parrot _sanitize_tool_name 语义一致：动态映射优先，再走静态前缀映射。
- 源码注释: sanitizeToolName 把真名转成假名。 与 Parrot _sanitize_tool_name 语义一致：动态映射优先，再走静态前缀映射。

参数:
- `name` (`string`): 名称字段或展示名称。
- `dynamic` (`map[string]string`): 参数 `dynamic`，类型 `map[string]string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func shouldMimicToolName(toolType string) bool`

- 定义位置: [backend/internal/service/gateway_tool_rewrite.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_tool_rewrite.go:111)
- 作用: shouldMimicToolName 指示某个 tool 是否需要重命名。 server tool（type != "" 且不是 "function" / "custom"）是 Anthropic 协议语义的一部分， 比如 "web_search_20250305" / "computer_20250124"；误改会导致上游拒绝。
- 源码注释: shouldMimicToolName 指示某个 tool 是否需要重命名。 server tool（type != "" 且不是 "function" / "custom"）是 Anthropic 协议语义的一部分， 比如 "web_search_20250305" / "computer_20250124"；误改会导致上游拒绝。

参数:
- `toolType` (`string`): 参数 `toolType`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func buildToolNameRewriteFromBody(body []byte) *ToolNameRewrite`

- 定义位置: [backend/internal/service/gateway_tool_rewrite.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_tool_rewrite.go:122)
- 作用: buildToolNameRewriteFromBody 扫描 body 的 tools[*].name，构造 ToolNameRewrite 并返回它。若不需要混淆（tools 数量不足 + 没有匹配静态前缀的工具）返回 nil。 注意：只扫描，不改 body。真正的 body 改写在 applyToolNameRewriteToBody。
- 源码注释: buildToolNameRewriteFromBody 扫描 body 的 tools[*].name，构造 ToolNameRewrite 并返回它。若不需要混淆（tools 数量不足 + 没有匹配静态前缀的工具）返回 nil。 注意：只扫描，不改 body。真正的 body 改写在 applyToolNameRewriteToBody。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `*ToolNameRewrite`

### `func applyToolNameRewriteToBody(body []byte, rw *ToolNameRewrite) []byte`

- 定义位置: [backend/internal/service/gateway_tool_rewrite.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_tool_rewrite.go:178)
- 作用: applyToolNameRewriteToBody 把已构造的 ToolNameRewrite 应用到 body 上： - 改写 $.tools[*].name（仅对 shouldMimicToolName 通过的 tool） - 改写 $.tool_choice.name（仅当 $.tool_choice.type == "tool"） - 改写 $.messages[*].content[*].name（仅当 type == "tool_use"） - 在 $.tools[last].cache_control 上打 ephemeral 缓存断点 响应侧 bytes.Replace 会连带还原假名 → 真名。
- 源码注释: applyToolNameRewriteToBody 把已构造的 ToolNameRewrite 应用到 body 上： - 改写 $.tools[*].name（仅对 shouldMimicToolName 通过的 tool） - 改写 $.tool_choice.name（仅当 $.tool_choice.type == "tool"） - 改写 $.messages[*].content[*].name（仅当 type == "tool_use"） - 在 $.tools[last].cache_control 上打 ephemeral 缓存断点 响应侧 bytes.Replace 会连带还原假名 → 真名。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `rw` (`*ToolNameRewrite`): 参数 `rw`，类型 `*ToolNameRewrite`，具体语义需要结合调用上下文。
返回值:
- `[]byte`

### `func applyToolsLastCacheBreakpoint(body []byte) []byte`

- 定义位置: [backend/internal/service/gateway_tool_rewrite.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_tool_rewrite.go:258)
- 作用: applyToolsLastCacheBreakpoint 在 tools 数组最后一个工具上注入 cache_control 断点，对齐 Parrot `tools[-1]["cache_control"] = {"type":"ephemeral","ttl":"1h"}` 行为，但 ttl 按本仓规则： - 客户端已为该 tool 显式设置 cache_control.ttl → 完全透传不覆盖 - 否则注入 {"type":"ephemeral","ttl": claude.DefaultCacheControlTTL} 纯副作用函数，tools 不存在或为空数组时 no-op。
- 源码注释: applyToolsLastCacheBreakpoint 在 tools 数组最后一个工具上注入 cache_control 断点，对齐 Parrot `tools[-1]["cache_control"] = {"type":"ephemeral","ttl":"1h"}` 行为，但 ttl 按本仓规则： - 客户端已为该 tool 显式设置 cache_control.ttl → 完全透传不覆盖 - 否则注入 {"type":"ephemeral","ttl": claude.DefaultCacheControlTTL} 纯副作用函数，tools 不存在或为空数组时 no-op。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`

### `func restoreToolNamesInBytes(data []byte, rw *ToolNameRewrite) []byte`

- 定义位置: [backend/internal/service/gateway_tool_rewrite.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_tool_rewrite.go:294)
- 作用: restoreToolNamesInBytes 对 bytes chunk 做逆向还原：假名 → 真名。 按 ReverseOrdered 的假名长度倒序逐个 bytes.Replace，防止子串冲突 （与 Parrot _restore_tool_names_in_chunk 的 sorted(..., reverse=True) 等价）。 再做静态前缀还原（cc_sess_ → sessions_ / cc_ses_ → session_）。 rw 可为 nil；nil 时仍会做静态前缀还原。
- 源码注释: restoreToolNamesInBytes 对 bytes chunk 做逆向还原：假名 → 真名。 按 ReverseOrdered 的假名长度倒序逐个 bytes.Replace，防止子串冲突 （与 Parrot _restore_tool_names_in_chunk 的 sorted(..., reverse=True) 等价）。 再做静态前缀还原（cc_sess_ → sessions_ / cc_ses_ → session_）。 rw 可为 nil；nil 时仍会做静态前缀还原。

参数:
- `data` (`[]byte`): 待处理的数据载荷。
- `rw` (`*ToolNameRewrite`): 参数 `rw`，类型 `*ToolNameRewrite`，具体语义需要结合调用上下文。
返回值:
- `[]byte`

### `func replaceAllBytes(data []byte, from, to string) []byte`

- 定义位置: [backend/internal/service/gateway_tool_rewrite.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_tool_rewrite.go:311)
- 作用: replaceAllBytes 是 bytes.ReplaceAll 的便捷封装，避免每个调用点各自做 []byte 转换。
- 源码注释: replaceAllBytes 是 bytes.ReplaceAll 的便捷封装，避免每个调用点各自做 []byte 转换。

参数:
- `data` (`[]byte`): 待处理的数据载荷。
- `from` (`string`): 参数 `from`，类型 `string`，具体语义需要结合调用上下文。
- `to` (`string`): 参数 `to`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]byte`

### `func toolNameRewriteFromContext(c interface {
	Get(string) (any, bool)
}) *ToolNameRewrite`

- 定义位置: [backend/internal/service/gateway_tool_rewrite.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_tool_rewrite.go:320)
- 作用: toolNameRewriteFromContext 从 gin.Context 取出请求阶段保存的工具名映射。 找不到（c==nil 或 key 不存在或类型不对）时返回 nil；调用方必须能处理 nil。
- 源码注释: toolNameRewriteFromContext 从 gin.Context 取出请求阶段保存的工具名映射。 找不到（c==nil 或 key 不存在或类型不对）时返回 nil；调用方必须能处理 nil。

参数:
- `c` (`interface {
	Get(string) (any, bool)
}`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
返回值:
- `*ToolNameRewrite`

### `func reverseToolNamesIfPresent(c interface {
	Get(string) (any, bool)
}, chunk []byte) []byte`

- 定义位置: [backend/internal/service/gateway_tool_rewrite.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_tool_rewrite.go:336)
- 作用: reverseToolNamesIfPresent 是响应侧 5 处注入点的统一封装：从 c 取出 mapping 并对 chunk 做 bytes 级假名→真名替换。c 没有 mapping 时仍会做静态前缀还原。
- 源码注释: reverseToolNamesIfPresent 是响应侧 5 处注入点的统一封装：从 c 取出 mapping 并对 chunk 做 bytes 级假名→真名替换。c 没有 mapping 时仍会做静态前缀还原。

参数:
- `c` (`interface {
	Get(string) (any, bool)
}`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `chunk` (`[]byte`): 字节数据 `chunk`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `[]byte`

## backend/internal/service/gateway_websearch_emulation.go

### `func SetWebSearchManager(m *websearch.Manager)`

- 定义位置: [backend/internal/service/gateway_websearch_emulation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_websearch_emulation.go:42)
- 作用: SetWebSearchManager wires the websearch.Manager into the gateway (goroutine-safe).
- 源码注释: SetWebSearchManager wires the websearch.Manager into the gateway (goroutine-safe).

参数:
- `m` (`*websearch.Manager`): 参数 `m`，类型 `*websearch.Manager`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func getWebSearchManager() *websearch.Manager`

- 定义位置: [backend/internal/service/gateway_websearch_emulation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_websearch_emulation.go:46)
- 作用: 处理 `getWebSearchManager` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `*websearch.Manager`

### `func isOnlyWebSearchToolInBody(body []byte) bool`

- 定义位置: [backend/internal/service/gateway_websearch_emulation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_websearch_emulation.go:84)
- 作用: isOnlyWebSearchToolInBody checks if the body contains exactly one web_search tool.
- 源码注释: isOnlyWebSearchToolInBody checks if the body contains exactly one web_search tool.

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `bool`

### `func isWebSearchToolJSON(tool gjson.Result) bool`

- 定义位置: [backend/internal/service/gateway_websearch_emulation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_websearch_emulation.go:96)
- 作用: 处理 `isWebSearchToolJSON` 相关的内部逻辑。

参数:
- `tool` (`gjson.Result`): 参数 `tool`，类型 `gjson.Result`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func extractSearchQueryFromBody(body []byte) string`

- 定义位置: [backend/internal/service/gateway_websearch_emulation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_websearch_emulation.go:109)
- 作用: extractSearchQueryFromBody extracts the last user message text as the search query.
- 源码注释: extractSearchQueryFromBody extracts the last user message text as the search query.

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `string`

### `func extractWebSearchTextFromContent(content gjson.Result) string`

- 定义位置: [backend/internal/service/gateway_websearch_emulation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_websearch_emulation.go:125)
- 作用: 处理 `extractWebSearchTextFromContent` 相关的内部逻辑。

参数:
- `content` (`gjson.Result`): 参数 `content`，类型 `gjson.Result`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func doWebSearch(ctx context.Context, account *Account, query string) (*websearch.SearchResponse, string, error)`

- 定义位置: [backend/internal/service/gateway_websearch_emulation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_websearch_emulation.go:187)
- 作用: 处理 `doWebSearch` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `query` (`string`): 参数 `query`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*websearch.SearchResponse`
- `string`
- `error`

### `func resolveAccountProxyURL(account *Account) string`

- 定义位置: [backend/internal/service/gateway_websearch_emulation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_websearch_emulation.go:203)
- 作用: 处理 `resolveAccountProxyURL` 相关的内部逻辑。

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `string`

### `func writeWebSearchStreamResponse(c *gin.Context, query string, resp *websearch.SearchResponse, model string, startTime time.Time) (*ForwardResult, error)`

- 定义位置: [backend/internal/service/gateway_websearch_emulation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_websearch_emulation.go:212)
- 作用: 处理 `writeWebSearchStreamResponse` 相关的内部逻辑。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `query` (`string`): 参数 `query`，类型 `string`，具体语义需要结合调用上下文。
- `resp` (`*websearch.SearchResponse`): 响应对象、上游响应或待填充的输出结构。
- `model` (`string`): 模型名称。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
返回值:
- `*ForwardResult`
- `error`

### `func setSSEHeaders(c *gin.Context)`

- 定义位置: [backend/internal/service/gateway_websearch_emulation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_websearch_emulation.go:238)
- 作用: 处理 `setSSEHeaders` 相关的内部逻辑。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
返回值:
- 无返回值。

### `func writeSSEMessageStart(w http.ResponseWriter, msgID, model string) error`

- 定义位置: [backend/internal/service/gateway_websearch_emulation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_websearch_emulation.go:246)
- 作用: 处理 `writeSSEMessageStart` 相关的内部逻辑。

参数:
- `w` (`http.ResponseWriter`): 参数 `w`，类型 `http.ResponseWriter`，具体语义需要结合调用上下文。
- `msgID` (`string`): `msgID` 对应的业务 ID。
- `model` (`string`): 模型名称。
返回值:
- `error`

### `func writeSSEServerToolUse(w http.ResponseWriter, toolUseID, query string, index int) error`

- 定义位置: [backend/internal/service/gateway_websearch_emulation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_websearch_emulation.go:258)
- 作用: 处理 `writeSSEServerToolUse` 相关的内部逻辑。

参数:
- `w` (`http.ResponseWriter`): 参数 `w`，类型 `http.ResponseWriter`，具体语义需要结合调用上下文。
- `toolUseID` (`string`): `toolUseID` 对应的业务 ID。
- `query` (`string`): 参数 `query`，类型 `string`，具体语义需要结合调用上下文。
- `index` (`int`): 参数 `index`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func writeSSEToolResult(w http.ResponseWriter, toolUseID string, results []websearch.SearchResult, index int) error`

- 定义位置: [backend/internal/service/gateway_websearch_emulation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_websearch_emulation.go:272)
- 作用: 处理 `writeSSEToolResult` 相关的内部逻辑。

参数:
- `w` (`http.ResponseWriter`): 参数 `w`，类型 `http.ResponseWriter`，具体语义需要结合调用上下文。
- `toolUseID` (`string`): `toolUseID` 对应的业务 ID。
- `results` (`[]websearch.SearchResult`): 参数 `results`，类型 `[]websearch.SearchResult`，具体语义需要结合调用上下文。
- `index` (`int`): 参数 `index`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func writeSSETextBlock(w http.ResponseWriter, text string, index int) error`

- 定义位置: [backend/internal/service/gateway_websearch_emulation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_websearch_emulation.go:286)
- 作用: 处理 `writeSSETextBlock` 相关的内部逻辑。

参数:
- `w` (`http.ResponseWriter`): 参数 `w`，类型 `http.ResponseWriter`，具体语义需要结合调用上下文。
- `text` (`string`): 参数 `text`，类型 `string`，具体语义需要结合调用上下文。
- `index` (`int`): 参数 `index`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func writeSSEMessageEnd(w http.ResponseWriter, outputTokens int) error`

- 定义位置: [backend/internal/service/gateway_websearch_emulation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_websearch_emulation.go:302)
- 作用: 处理 `writeSSEMessageEnd` 相关的内部逻辑。

参数:
- `w` (`http.ResponseWriter`): 参数 `w`，类型 `http.ResponseWriter`，具体语义需要结合调用上下文。
- `outputTokens` (`int`): 参数 `outputTokens`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func flushSSEJSON(w http.ResponseWriter, event string, data any) error`

- 定义位置: [backend/internal/service/gateway_websearch_emulation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_websearch_emulation.go:314)
- 作用: flushSSEJSON marshals data to JSON and writes an SSE event.
- 源码注释: flushSSEJSON marshals data to JSON and writes an SSE event.

参数:
- `w` (`http.ResponseWriter`): 参数 `w`，类型 `http.ResponseWriter`，具体语义需要结合调用上下文。
- `event` (`string`): 参数 `event`，类型 `string`，具体语义需要结合调用上下文。
- `data` (`any`): 待处理的数据载荷。
返回值:
- `error`

### `func writeWebSearchNonStreamResponse(c *gin.Context, query string, resp *websearch.SearchResponse, model string, startTime time.Time) (*ForwardResult, error)`

- 定义位置: [backend/internal/service/gateway_websearch_emulation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_websearch_emulation.go:330)
- 作用: 处理 `writeWebSearchNonStreamResponse` 相关的内部逻辑。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `query` (`string`): 参数 `query`，类型 `string`，具体语义需要结合调用上下文。
- `resp` (`*websearch.SearchResponse`): 响应对象、上游响应或待填充的输出结构。
- `model` (`string`): 模型名称。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
返回值:
- `*ForwardResult`
- `error`

### `func buildSearchResultBlocks(results []websearch.SearchResult) []map[string]string`

- 定义位置: [backend/internal/service/gateway_websearch_emulation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_websearch_emulation.go:365)
- 作用: 处理 `buildSearchResultBlocks` 相关的内部逻辑。

参数:
- `results` (`[]websearch.SearchResult`): 参数 `results`，类型 `[]websearch.SearchResult`，具体语义需要结合调用上下文。
返回值:
- `[]map[string]string`

### `func buildTextSummary(query string, results []websearch.SearchResult) string`

- 定义位置: [backend/internal/service/gateway_websearch_emulation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_websearch_emulation.go:384)
- 作用: 处理 `buildTextSummary` 相关的内部逻辑。

参数:
- `query` (`string`): 参数 `query`，类型 `string`，具体语义需要结合调用上下文。
- `results` (`[]websearch.SearchResult`): 参数 `results`，类型 `[]websearch.SearchResult`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/gemini_messages_compat_service.go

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

### `func isGeminiSignatureRelatedError(respBody []byte) bool`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:1093)
- 作用: 处理 `isGeminiSignatureRelatedError` 相关的内部逻辑。

参数:
- `respBody` (`[]byte`): 字节数据 `respBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `bool`

### `func sleepGeminiBackoff(attempt int)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:1670)
- 作用: 处理 `sleepGeminiBackoff` 相关的内部逻辑。

参数:
- `attempt` (`int`): 参数 `attempt`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func sanitizeUpstreamErrorMessage(msg string) string`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:1691)
- 作用: 处理 `sanitizeUpstreamErrorMessage` 相关的内部逻辑。

参数:
- `msg` (`string`): 参数 `msg`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func mapGeminiErrorBodyToClaudeError(body []byte) *claudeErrorMapping`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:1866)
- 作用: 处理 `mapGeminiErrorBodyToClaudeError` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `*claudeErrorMapping`

### `func mapGeminiStatusToClaudeErrorType(status string) string`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:1908)
- 作用: 处理 `mapGeminiStatusToClaudeErrorType` 相关的内部逻辑。

参数:
- `status` (`string`): 状态值，通常用于筛选、判断或更新。
返回值:
- `string`

### `func writeSSE(w io.Writer, event string, data any)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2211)
- 作用: 处理 `writeSSE` 相关的内部逻辑。

参数:
- `w` (`io.Writer`): 参数 `w`，类型 `io.Writer`，具体语义需要结合调用上下文。
- `event` (`string`): 参数 `event`，类型 `string`，具体语义需要结合调用上下文。
- `data` (`any`): 待处理的数据载荷。
返回值:
- 无返回值。

### `func randomHex(nBytes int) string`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2219)
- 作用: 处理 `randomHex` 相关的内部逻辑。

参数:
- `nBytes` (`int`): 参数 `nBytes`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func unwrapIfNeeded(isOAuth bool, raw []byte) []byte`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2244)
- 作用: 处理 `unwrapIfNeeded` 相关的内部逻辑。

参数:
- `isOAuth` (`bool`): 布尔控制参数 `isOAuth`，用于开关或条件判断。
- `raw` (`[]byte`): 未经处理的原始输入字符串或字节数据。
返回值:
- `[]byte`

### `func collectGeminiSSE(body io.Reader, isOAuth bool) (map[string]any, *ClaudeUsage, error)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2255)
- 作用: 处理 `collectGeminiSSE` 相关的内部逻辑。

参数:
- `body` (`io.Reader`): 原始请求体或响应体字节内容。
- `isOAuth` (`bool`): 布尔控制参数 `isOAuth`，用于开关或条件判断。
返回值:
- `map[string]any`
- `*ClaudeUsage`
- `error`

### `func pickGeminiCollectResult(last map[string]any, lastWithParts map[string]any) map[string]any`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2317)
- 作用: 处理 `pickGeminiCollectResult` 相关的内部逻辑。

参数:
- `last` (`map[string]any`): 参数 `last`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `lastWithParts` (`map[string]any`): 参数 `lastWithParts`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `map[string]any`

### `func mergeCollectedTextParts(response map[string]any, textParts []string) map[string]any`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2330)
- 作用: mergeCollectedTextParts merges all collected text chunks into the final response. This fixes the issue where non-streaming responses only returned the last chunk instead of the complete aggregated text.
- 源码注释: mergeCollectedTextParts merges all collected text chunks into the final response. This fixes the issue where non-streaming responses only returned the last chunk instead of the complete aggregated text.

参数:
- `response` (`map[string]any`): 参数 `response`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `textParts` (`[]string`): 参数 `textParts`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `map[string]any`

### `func isGeminiInsufficientScope(headers http.Header, body []byte) bool`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2409)
- 作用: 处理 `isGeminiInsufficientScope` 相关的内部逻辑。

参数:
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `bool`

### `func estimateGeminiCountTokens(reqBody []byte) int`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2417)
- 作用: 处理 `estimateGeminiCountTokens` 相关的内部逻辑。

参数:
- `reqBody` (`[]byte`): 字节数据 `reqBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `int`

### `func estimateTokensForText(s string) int`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2445)
- 作用: 处理 `estimateTokensForText` 相关的内部逻辑。

参数:
- `s` (`string`): 参数 `s`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `int`

### `func unwrapGeminiResponse(raw []byte) ([]byte, error)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2678)
- 作用: unwrapGeminiResponse 解包 Gemini OAuth 响应中的 response 字段 使用 gjson 零拷贝提取，避免完整 Unmarshal+Marshal
- 源码注释: unwrapGeminiResponse 解包 Gemini OAuth 响应中的 response 字段 使用 gjson 零拷贝提取，避免完整 Unmarshal+Marshal

参数:
- `raw` (`[]byte`): 未经处理的原始输入字符串或字节数据。
返回值:
- `[]byte`
- `error`

### `func convertGeminiToClaudeMessage(geminiResp map[string]any, originalModel string, rawData []byte) (map[string]any, *ClaudeUsage)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2686)
- 作用: 处理 `convertGeminiToClaudeMessage` 相关的内部逻辑。

参数:
- `geminiResp` (`map[string]any`): 参数 `geminiResp`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
- `rawData` (`[]byte`): 字节数据 `rawData`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `map[string]any`
- `*ClaudeUsage`

### `func extractGeminiUsage(data []byte) *ClaudeUsage`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2751)
- 作用: 处理 `extractGeminiUsage` 相关的内部逻辑。

参数:
- `data` (`[]byte`): 待处理的数据载荷。
返回值:
- `*ClaudeUsage`

### `func asInt(v any) (int, bool)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2784)
- 作用: 处理 `asInt` 相关的内部逻辑。

参数:
- `v` (`any`): 参数 `v`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- `int`
- `bool`

### `func ParseGeminiRateLimitResetTime(body []byte) *int64`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2856)
- 作用: ParseGeminiRateLimitResetTime 解析 Gemini 格式的 429 响应，返回重置时间的 Unix 时间戳
- 源码注释: ParseGeminiRateLimitResetTime 解析 Gemini 格式的 429 响应，返回重置时间的 Unix 时间戳

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `*int64`

### `func looksLikeGeminiDailyQuota(message string) bool`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2897)
- 作用: 处理 `looksLikeGeminiDailyQuota` 相关的内部逻辑。

参数:
- `message` (`string`): 错误信息、提示语或日志文本。
返回值:
- `bool`

### `func nextGeminiDailyResetUnix() *int64`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2905)
- 作用: 处理 `nextGeminiDailyResetUnix` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `*int64`

### `func ensureGeminiFunctionCallThoughtSignatures(body []byte) []byte`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2911)
- 作用: 处理 `ensureGeminiFunctionCallThoughtSignatures` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`

### `func extractGeminiFinishReason(geminiResp map[string]any) string`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2963)
- 作用: 处理 `extractGeminiFinishReason` 相关的内部逻辑。

参数:
- `geminiResp` (`map[string]any`): 参数 `geminiResp`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func extractGeminiParts(geminiResp map[string]any) []map[string]any`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2974)
- 作用: 处理 `extractGeminiParts` 相关的内部逻辑。

参数:
- `geminiResp` (`map[string]any`): 参数 `geminiResp`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `[]map[string]any`

### `func computeGeminiTextDelta(seen, incoming string) (delta, newSeen string)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:2995)
- 作用: 处理 `computeGeminiTextDelta` 相关的内部逻辑。

参数:
- `seen` (`string`): 参数 `seen`，类型 `string`，具体语义需要结合调用上下文。
- `incoming` (`string`): 参数 `incoming`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `delta string`
- `newSeen string`

### `func mapGeminiFinishReasonToClaudeStopReason(finishReason string) string`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:3013)
- 作用: 处理 `mapGeminiFinishReasonToClaudeStopReason` 相关的内部逻辑。

参数:
- `finishReason` (`string`): 参数 `finishReason`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func convertClaudeMessagesToGeminiGenerateContent(body []byte) ([]byte, error)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:3024)
- 作用: 处理 `convertClaudeMessagesToGeminiGenerateContent` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`
- `error`

### `func stripGeminiFunctionIDs(req map[string]any)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:3059)
- 作用: 处理 `stripGeminiFunctionIDs` 相关的内部逻辑。

参数:
- `req` (`map[string]any`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- 无返回值。

### `func extractClaudeSystemText(system any) string`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:3089)
- 作用: 处理 `extractClaudeSystemText` 相关的内部逻辑。

参数:
- `system` (`any`): 参数 `system`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func convertClaudeMessagesToGeminiContents(messages any, toolUseIDToName map[string]string) ([]any, error)`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:3113)
- 作用: 处理 `convertClaudeMessagesToGeminiContents` 相关的内部逻辑。

参数:
- `messages` (`any`): 参数 `messages`，类型 `any`，具体语义需要结合调用上下文。
- `toolUseIDToName` (`map[string]string`): 参数 `toolUseIDToName`，类型 `map[string]string`，具体语义需要结合调用上下文。
返回值:
- `[]any`
- `error`

### `func extractClaudeContentText(v any) string`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:3222)
- 作用: 处理 `extractClaudeContentText` 相关的内部逻辑。

参数:
- `v` (`any`): 参数 `v`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func convertClaudeToolsToGeminiTools(tools any) []any`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:3246)
- 作用: 处理 `convertClaudeToolsToGeminiTools` 相关的内部逻辑。

参数:
- `tools` (`any`): 参数 `tools`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- `[]any`

### `func normalizeGeminiRequestForAIStudio(body []byte) []byte`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:3323)
- 作用: 处理 `normalizeGeminiRequestForAIStudio` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`

### `func isClaudeWebSearchToolMap(tool map[string]any) bool`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:3363)
- 作用: 处理 `isClaudeWebSearchToolMap` 相关的内部逻辑。

参数:
- `tool` (`map[string]any`): 参数 `tool`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func cleanToolSchema(schema any) any`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:3379)
- 作用: cleanToolSchema 清理工具的 JSON Schema，移除 Gemini 不支持的字段
- 源码注释: cleanToolSchema 清理工具的 JSON Schema，移除 Gemini 不支持的字段

参数:
- `schema` (`any`): 参数 `schema`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- `any`

### `func convertClaudeGenerationConfig(req map[string]any) map[string]any`

- 定义位置: [backend/internal/service/gemini_messages_compat_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_messages_compat_service.go:3413)
- 作用: 处理 `convertClaudeGenerationConfig` 相关的内部逻辑。

参数:
- `req` (`map[string]any`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `map[string]any`

## backend/internal/service/gemini_native_signature_cleaner.go

### `func CleanGeminiNativeThoughtSignatures(body []byte) []byte`

- 定义位置: [backend/internal/service/gemini_native_signature_cleaner.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_native_signature_cleaner.go:21)
- 作用: CleanGeminiNativeThoughtSignatures 从 Gemini 原生 API 请求中替换 thoughtSignature 字段为 dummy 签名， 以避免跨账号签名验证错误。 当粘性会话切换账号时（例如原账号异常、不可调度等），旧账号返回的 thoughtSignature 会导致新账号的签名验证失败。通过替换为 dummy 签名，跳过签名验证。 CleanGeminiNativeThoughtSignatures replaces thoughtSignature fields with dummy signature in Gemini native API requests to avoid cross-account signature validation errors. When sticky session switches accounts (e.g., original account becomes unavailable), thoughtSignatures from the old account will cause validation failures on the new account. By replacing with dummy signature, we skip signature validation.
- 源码注释: CleanGeminiNativeThoughtSignatures 从 Gemini 原生 API 请求中替换 thoughtSignature 字段为 dummy 签名， 以避免跨账号签名验证错误。 当粘性会话切换账号时（例如原账号异常、不可调度等），旧账号返回的 thoughtSignature 会导致新账号的签名验证失败。通过替换为 dummy 签名，跳过签名验证。 CleanGeminiNativeThoughtSignatures replaces thoughtSignature fields with dummy signature in Gemini native API requests to avoid cross-account signature validation errors. When sticky session switches accounts (e.g., original account becomes unavailable), thoughtSignatures from the old account will cause validation failures on the new account. By replacing with dummy signature, we skip signature validation.

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`

### `func replaceThoughtSignaturesRecursive(data any) any`

- 定义位置: [backend/internal/service/gemini_native_signature_cleaner.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_native_signature_cleaner.go:47)
- 作用: replaceThoughtSignaturesRecursive 递归遍历数据结构，将所有 thoughtSignature 字段替换为 dummy 签名
- 源码注释: replaceThoughtSignaturesRecursive 递归遍历数据结构，将所有 thoughtSignature 字段替换为 dummy 签名

参数:
- `data` (`any`): 待处理的数据载荷。
返回值:
- `any`

## backend/internal/service/gemini_oauth_service.go

### `func NewGeminiOAuthService(proxyRepo ProxyRepository, oauthClient GeminiOAuthClient, codeAssist GeminiCliCodeAssistClient, driveClient geminicli.DriveClient, cfg *config.Config) *GeminiOAuthService`

- 定义位置: [backend/internal/service/gemini_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_oauth_service.go:66)
- 作用: 构造 `GeminiOAuthService` 实例。

参数:
- `proxyRepo` (`ProxyRepository`): 参数 `proxyRepo`，类型 `ProxyRepository`，具体语义需要结合调用上下文。
- `oauthClient` (`GeminiOAuthClient`): 参数 `oauthClient`，类型 `GeminiOAuthClient`，具体语义需要结合调用上下文。
- `codeAssist` (`GeminiCliCodeAssistClient`): 参数 `codeAssist`，类型 `GeminiCliCodeAssistClient`，具体语义需要结合调用上下文。
- `driveClient` (`geminicli.DriveClient`): 参数 `driveClient`，类型 `geminicli.DriveClient`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*GeminiOAuthService`

### `func validateTierID(tierID string) error`

- 定义位置: [backend/internal/service/gemini_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_oauth_service.go:211)
- 作用: validateTierID validates tier_id format and length
- 源码注释: validateTierID validates tier_id format and length

参数:
- `tierID` (`string`): `tierID` 对应的业务 ID。
返回值:
- `error`

### `func canonicalGeminiTierID(raw string) string`

- 定义位置: [backend/internal/service/gemini_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_oauth_service.go:225)
- 作用: 处理 `canonicalGeminiTierID` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `string`

### `func canonicalGeminiTierIDForOAuthType(oauthType, tierID string) string`

- 定义位置: [backend/internal/service/gemini_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_oauth_service.go:274)
- 作用: 处理 `canonicalGeminiTierIDForOAuthType` 相关的内部逻辑。

参数:
- `oauthType` (`string`): 参数 `oauthType`，类型 `string`，具体语义需要结合调用上下文。
- `tierID` (`string`): `tierID` 对应的业务 ID。
返回值:
- `string`

### `func extractTierIDFromAllowedTiers(allowedTiers []geminicli.AllowedTier) string`

- 定义位置: [backend/internal/service/gemini_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_oauth_service.go:311)
- 作用: extractTierIDFromAllowedTiers extracts tierID from LoadCodeAssist response Prioritizes IsDefault tier, falls back to first non-empty tier
- 源码注释: extractTierIDFromAllowedTiers extracts tierID from LoadCodeAssist response Prioritizes IsDefault tier, falls back to first non-empty tier

参数:
- `allowedTiers` (`[]geminicli.AllowedTier`): 参数 `allowedTiers`，类型 `[]geminicli.AllowedTier`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func inferGoogleOneTier(storageBytes int64) string`

- 定义位置: [backend/internal/service/gemini_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_oauth_service.go:333)
- 作用: inferGoogleOneTier infers Google One tier from Drive storage limit
- 源码注释: inferGoogleOneTier infers Google One tier from Drive storage limit

参数:
- `storageBytes` (`int64`): 参数 `storageBytes`，类型 `int64`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func isNonRetryableGeminiOAuthError(err error) bool`

- 定义位置: [backend/internal/service/gemini_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_oauth_service.go:717)
- 作用: 处理 `isNonRetryableGeminiOAuthError` 相关的内部逻辑。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func fetchProjectIDFromResourceManager(ctx context.Context, accessToken, proxyURL string) (string, error)`

- 定义位置: [backend/internal/service/gemini_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_oauth_service.go:1033)
- 作用: 处理 `fetchProjectIDFromResourceManager` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accessToken` (`string`): 上游访问令牌。
- `proxyURL` (`string`): 参数 `proxyURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

## backend/internal/service/gemini_quota.go

### `func NewGeminiQuotaService(cfg *config.Config, settingRepo SettingRepository) *GeminiQuotaService`

- 定义位置: [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:88)
- 作用: 构造 `GeminiQuotaService` 实例。

参数:
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
返回值:
- `*GeminiQuotaService`

### `func newGeminiQuotaPolicy() *GeminiQuotaPolicy`

- 定义位置: [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:188)
- 作用: 处理 `newGeminiQuotaPolicy` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `*GeminiQuotaPolicy`

### `func normalizeGeminiTierID(tierID string) string`

- 定义位置: [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:317)
- 作用: 处理 `normalizeGeminiTierID` 相关的内部逻辑。

参数:
- `tierID` (`string`): `tierID` 对应的业务 ID。
返回值:
- `string`

### `func clampGeminiQuotaInt64WithUnlimited(value int64) int64`

- 定义位置: [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:346)
- 作用: 处理 `clampGeminiQuotaInt64WithUnlimited` 相关的内部逻辑。

参数:
- `value` (`int64`): 待写入、待解析或待比较的值。
返回值:
- `int64`

### `func clampGeminiQuotaInt(value int) int`

- 定义位置: [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:353)
- 作用: 处理 `clampGeminiQuotaInt` 相关的内部逻辑。

参数:
- `value` (`int`): 待写入、待解析或待比较的值。
返回值:
- `int`

### `func clampGeminiQuotaRPM(value int64) int64`

- 定义位置: [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:360)
- 作用: 处理 `clampGeminiQuotaRPM` 相关的内部逻辑。

参数:
- `value` (`int64`): 待写入、待解析或待比较的值。
返回值:
- `int64`

### `func geminiCooldownForTier(tierID string) time.Duration`

- 定义位置: [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:367)
- 作用: 处理 `geminiCooldownForTier` 相关的内部逻辑。

参数:
- `tierID` (`string`): `tierID` 对应的业务 ID。
返回值:
- `time.Duration`

### `func geminiQuotaTierKeyForAccount(account *Account) string`

- 定义位置: [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:372)
- 作用: 处理 `geminiQuotaTierKeyForAccount` 相关的内部逻辑。

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `string`

### `func geminiModelClassFromName(model string) geminiModelClass`

- 定义位置: [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:400)
- 作用: 处理 `geminiModelClassFromName` 相关的内部逻辑。

参数:
- `model` (`string`): 模型名称。
返回值:
- `geminiModelClass`

### `func geminiAggregateUsage(stats []usagestats.ModelStat) GeminiUsageTotals`

- 定义位置: [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:408)
- 作用: 处理 `geminiAggregateUsage` 相关的内部逻辑。

参数:
- `stats` (`[]usagestats.ModelStat`): 参数 `stats`，类型 `[]usagestats.ModelStat`，具体语义需要结合调用上下文。
返回值:
- `GeminiUsageTotals`

### `func geminiQuotaLocation() *time.Location`

- 定义位置: [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:425)
- 作用: 处理 `geminiQuotaLocation` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `*time.Location`

### `func geminiDailyWindowStart(now time.Time) time.Time`

- 定义位置: [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:433)
- 作用: 处理 `geminiDailyWindowStart` 相关的内部逻辑。

参数:
- `now` (`time.Time`): 当前时间。
返回值:
- `time.Time`

### `func geminiDailyResetTime(now time.Time) time.Time`

- 定义位置: [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:439)
- 作用: 处理 `geminiDailyResetTime` 相关的内部逻辑。

参数:
- `now` (`time.Time`): 当前时间。
返回值:
- `time.Time`

## backend/internal/service/gemini_session.go

### `func shortHash(data []byte) string`

- 定义位置: [backend/internal/service/gemini_session.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_session.go:16)
- 作用: shortHash 使用 XXHash64 + Base36 生成短 hash（16 字符） XXHash64 比 SHA256 快约 10 倍，Base36 比 Hex 短约 20%
- 源码注释: shortHash 使用 XXHash64 + Base36 生成短 hash（16 字符） XXHash64 比 SHA256 快约 10 倍，Base36 比 Hex 短约 20%

参数:
- `data` (`[]byte`): 待处理的数据载荷。
返回值:
- `string`

### `func BuildGeminiDigestChain(req *antigravity.GeminiRequest) string`

- 定义位置: [backend/internal/service/gemini_session.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_session.go:24)
- 作用: BuildGeminiDigestChain 根据 Gemini 请求生成摘要链 格式: s:<hash>-u:<hash>-m:<hash>-u:<hash>-... s = systemInstruction, u = user, m = model
- 源码注释: BuildGeminiDigestChain 根据 Gemini 请求生成摘要链 格式: s:<hash>-u:<hash>-m:<hash>-u:<hash>-... s = systemInstruction, u = user, m = model

参数:
- `req` (`*antigravity.GeminiRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `string`

### `func GenerateGeminiPrefixHash(userID, apiKeyID int64, ip, userAgent, platform, model string) string`

- 定义位置: [backend/internal/service/gemini_session.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_session.go:53)
- 作用: GenerateGeminiPrefixHash 生成前缀 hash（用于分区隔离） 组合: userID + apiKeyID + ip + userAgent + platform + model 返回 16 字符的 Base64 编码的 SHA256 前缀
- 源码注释: GenerateGeminiPrefixHash 生成前缀 hash（用于分区隔离） 组合: userID + apiKeyID + ip + userAgent + platform + model 返回 16 字符的 Base64 编码的 SHA256 前缀

参数:
- `userID` (`int64`): 目标用户 ID。
- `apiKeyID` (`int64`): 目标 API Key 的 ID。
- `ip` (`string`): 参数 `ip`，类型 `string`，具体语义需要结合调用上下文。
- `userAgent` (`string`): 参数 `userAgent`，类型 `string`，具体语义需要结合调用上下文。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `model` (`string`): 模型名称。
返回值:
- `string`

### `func ParseGeminiSessionValue(value string) (uuid string, accountID int64, ok bool)`

- 定义位置: [backend/internal/service/gemini_session.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_session.go:70)
- 作用: ParseGeminiSessionValue 解析 Gemini 会话缓存值 格式: {uuid}:{accountID}
- 源码注释: ParseGeminiSessionValue 解析 Gemini 会话缓存值 格式: {uuid}:{accountID}

参数:
- `value` (`string`): 待写入、待解析或待比较的值。
返回值:
- `uuid string`
- `accountID int64`
- `ok bool`

### `func FormatGeminiSessionValue(uuid string, accountID int64) string`

- 定义位置: [backend/internal/service/gemini_session.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_session.go:92)
- 作用: FormatGeminiSessionValue 格式化 Gemini 会话缓存值 格式: {uuid}:{accountID}
- 源码注释: FormatGeminiSessionValue 格式化 Gemini 会话缓存值 格式: {uuid}:{accountID}

参数:
- `uuid` (`string`): 参数 `uuid`，类型 `string`，具体语义需要结合调用上下文。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `string`

### `func GenerateGeminiDigestSessionKey(prefixHash, uuid string) string`

- 定义位置: [backend/internal/service/gemini_session.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_session.go:102)
- 作用: GenerateGeminiDigestSessionKey 生成 Gemini 摘要 fallback 的 sessionKey 组合 prefixHash 前 8 位 + uuid 前 8 位，确保不同会话产生不同的 sessionKey 用于在 SelectAccountWithLoadAwareness 中保持粘性会话
- 源码注释: GenerateGeminiDigestSessionKey 生成 Gemini 摘要 fallback 的 sessionKey 组合 prefixHash 前 8 位 + uuid 前 8 位，确保不同会话产生不同的 sessionKey 用于在 SelectAccountWithLoadAwareness 中保持粘性会话

参数:
- `prefixHash` (`string`): 参数 `prefixHash`，类型 `string`，具体语义需要结合调用上下文。
- `uuid` (`string`): 参数 `uuid`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/gemini_token_provider.go

### `func NewGeminiTokenProvider(accountRepo AccountRepository, tokenCache GeminiTokenCache, geminiOAuthService *GeminiOAuthService) *GeminiTokenProvider`

- 定义位置: [backend/internal/service/gemini_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_token_provider.go:28)
- 作用: 构造 `GeminiTokenProvider` 实例。

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `tokenCache` (`GeminiTokenCache`): 参数 `tokenCache`，类型 `GeminiTokenCache`，具体语义需要结合调用上下文。
- `geminiOAuthService` (`*GeminiOAuthService`): 参数 `geminiOAuthService`，类型 `*GeminiOAuthService`，具体语义需要结合调用上下文。
返回值:
- `*GeminiTokenProvider`

### `func GeminiTokenCacheKey(account *Account) string`

- 定义位置: [backend/internal/service/gemini_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_token_provider.go:178)
- 作用: 处理 `GeminiTokenCacheKey` 相关的内部逻辑。

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `string`

## backend/internal/service/gemini_token_refresher.go

### `func NewGeminiTokenRefresher(geminiOAuthService *GeminiOAuthService) *GeminiTokenRefresher`

- 定义位置: [backend/internal/service/gemini_token_refresher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_token_refresher.go:12)
- 作用: 构造 `GeminiTokenRefresher` 实例。

参数:
- `geminiOAuthService` (`*GeminiOAuthService`): 参数 `geminiOAuthService`，类型 `*GeminiOAuthService`，具体语义需要结合调用上下文。
返回值:
- `*GeminiTokenRefresher`

## backend/internal/service/group.go

### `func IsGroupContextValid(group *Group) bool`

- 定义位置: [backend/internal/service/group.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/group.go:115)
- 作用: IsGroupContextValid reports whether a group from context has the fields required for routing decisions.
- 源码注释: IsGroupContextValid reports whether a group from context has the fields required for routing decisions.

参数:
- `group` (`*Group`): 分组对象。
返回值:
- `bool`

### `func matchModelPattern(pattern, model string) bool`

- 定义位置: [backend/internal/service/group.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/group.go:155)
- 作用: matchModelPattern 检查模型是否匹配模式 支持 * 通配符，如 "claude-opus-*" 匹配 "claude-opus-4-20250514"
- 源码注释: matchModelPattern 检查模型是否匹配模式 支持 * 通配符，如 "claude-opus-*" 匹配 "claude-opus-4-20250514"

参数:
- `pattern` (`string`): 参数 `pattern`，类型 `string`，具体语义需要结合调用上下文。
- `model` (`string`): 模型名称。
返回值:
- `bool`

## backend/internal/service/group_capacity_service.go

### `func NewGroupCapacityService(accountRepo AccountRepository, groupRepo GroupRepository, concurrencyService *ConcurrencyService, sessionLimitCache SessionLimitCache, rpmCache RPMCache) *GroupCapacityService`

- 定义位置: [backend/internal/service/group_capacity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/group_capacity_service.go:29)
- 作用: NewGroupCapacityService creates a new GroupCapacityService.
- 源码注释: NewGroupCapacityService creates a new GroupCapacityService.

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
- `concurrencyService` (`*ConcurrencyService`): 参数 `concurrencyService`，类型 `*ConcurrencyService`，具体语义需要结合调用上下文。
- `sessionLimitCache` (`SessionLimitCache`): 参数 `sessionLimitCache`，类型 `SessionLimitCache`，具体语义需要结合调用上下文。
- `rpmCache` (`RPMCache`): 参数 `rpmCache`，类型 `RPMCache`，具体语义需要结合调用上下文。
返回值:
- `*GroupCapacityService`

## backend/internal/service/group_service.go

### `func NewGroupService(groupRepo GroupRepository, authCacheInvalidator APIKeyAuthCacheInvalidator) *GroupService`

- 定义位置: [backend/internal/service/group_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/group_service.go:76)
- 作用: NewGroupService 创建分组服务实例
- 源码注释: NewGroupService 创建分组服务实例

参数:
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
- `authCacheInvalidator` (`APIKeyAuthCacheInvalidator`): 参数 `authCacheInvalidator`，类型 `APIKeyAuthCacheInvalidator`，具体语义需要结合调用上下文。
返回值:
- `*GroupService`

## backend/internal/service/header_util.go

### `func init()`

- 定义位置: [backend/internal/service/header_util.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/header_util.go:77)
- 作用: 处理 `init` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- 无返回值。

### `func resolveWireCasing(key string) string`

- 定义位置: [backend/internal/service/header_util.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/header_util.go:86)
- 作用: resolveWireCasing 将 Go canonical key（如 X-Stainless-Os）映射为真实 wire casing（如 X-Stainless-OS）。 如果 map 中没有对应条目，返回原始 key 不变。
- 源码注释: resolveWireCasing 将 Go canonical key（如 X-Stainless-Os）映射为真实 wire casing（如 X-Stainless-OS）。 如果 map 中没有对应条目，返回原始 key 不变。

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `string`

### `func setHeaderRaw(h http.Header, key, value string)`

- 定义位置: [backend/internal/service/header_util.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/header_util.go:98)
- 作用: setHeaderRaw sets a header bypassing Go's canonical-case normalization. The key is stored exactly as provided, preserving original casing. It first removes any existing value under the canonical key, the wire casing key, and the exact raw key, preventing duplicates from any source.
- 源码注释: setHeaderRaw sets a header bypassing Go's canonical-case normalization. The key is stored exactly as provided, preserving original casing. It first removes any existing value under the canonical key, the wire casing key, and the exact raw key, preventing duplicates from any source.

参数:
- `h` (`http.Header`): 参数 `h`，类型 `http.Header`，具体语义需要结合调用上下文。
- `key` (`string`): 键名、缓存 key 或映射键。
- `value` (`string`): 待写入、待解析或待比较的值。
返回值:
- 无返回值。

### `func addHeaderRaw(h http.Header, key, value string)`

- 定义位置: [backend/internal/service/header_util.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/header_util.go:108)
- 作用: addHeaderRaw appends a header value bypassing Go's canonical-case normalization.
- 源码注释: addHeaderRaw appends a header value bypassing Go's canonical-case normalization.

参数:
- `h` (`http.Header`): 参数 `h`，类型 `http.Header`，具体语义需要结合调用上下文。
- `key` (`string`): 键名、缓存 key 或映射键。
- `value` (`string`): 待写入、待解析或待比较的值。
返回值:
- 无返回值。

### `func getHeaderRaw(h http.Header, key string) string`

- 定义位置: [backend/internal/service/header_util.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/header_util.go:117)
- 作用: getHeaderRaw reads a header value, trying multiple key forms to handle the mismatch between Go canonical keys, wire casing keys, and raw keys: 1. exact key as provided 2. wire casing form (from headerWireCasing) 3. Go canonical form (via http.Header.Get)
- 源码注释: getHeaderRaw reads a header value, trying multiple key forms to handle the mismatch between Go canonical keys, wire casing keys, and raw keys: 1. exact key as provided 2. wire casing form (from headerWireCasing) 3. Go canonical form (via http.Header.Get)

参数:
- `h` (`http.Header`): 参数 `h`，类型 `http.Header`，具体语义需要结合调用上下文。
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `string`

### `func sortHeadersByWireOrder(h http.Header) []string`

- 定义位置: [backend/internal/service/header_util.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/header_util.go:134)
- 作用: sortHeadersByWireOrder 按照真实 Claude CLI 的 header 顺序返回排序后的 key 列表。 在 headerWireOrder 中定义的 key 按其顺序排列，未定义的 key 追加到末尾。
- 源码注释: sortHeadersByWireOrder 按照真实 Claude CLI 的 header 顺序返回排序后的 key 列表。 在 headerWireOrder 中定义的 key 按其顺序排列，未定义的 key 追加到末尾。

参数:
- `h` (`http.Header`): 参数 `h`，类型 `http.Header`，具体语义需要结合调用上下文。
返回值:
- `[]string`

## backend/internal/service/idempotency.go

### `func DefaultIdempotencyConfig() IdempotencyConfig`

- 定义位置: [backend/internal/service/idempotency.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency.go:69)
- 作用: 处理 `DefaultIdempotencyConfig` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `IdempotencyConfig`

### `func SetDefaultIdempotencyCoordinator(svc *IdempotencyCoordinator)`

- 定义位置: [backend/internal/service/idempotency.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency.go:106)
- 作用: 处理 `SetDefaultIdempotencyCoordinator` 相关的内部逻辑。

参数:
- `svc` (`*IdempotencyCoordinator`): 参数 `svc`，类型 `*IdempotencyCoordinator`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func DefaultIdempotencyCoordinator() *IdempotencyCoordinator`

- 定义位置: [backend/internal/service/idempotency.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency.go:112)
- 作用: 处理 `DefaultIdempotencyCoordinator` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `*IdempotencyCoordinator`

### `func DefaultWriteIdempotencyTTL() time.Duration`

- 定义位置: [backend/internal/service/idempotency.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency.go:118)
- 作用: 处理 `DefaultWriteIdempotencyTTL` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `time.Duration`

### `func DefaultSystemOperationIdempotencyTTL() time.Duration`

- 定义位置: [backend/internal/service/idempotency.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency.go:126)
- 作用: 处理 `DefaultSystemOperationIdempotencyTTL` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `time.Duration`

### `func NewIdempotencyCoordinator(repo IdempotencyRepository, cfg IdempotencyConfig) *IdempotencyCoordinator`

- 定义位置: [backend/internal/service/idempotency.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency.go:134)
- 作用: 构造 `IdempotencyCoordinator` 实例。

参数:
- `repo` (`IdempotencyRepository`): 参数 `repo`，类型 `IdempotencyRepository`，具体语义需要结合调用上下文。
- `cfg` (`IdempotencyConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*IdempotencyCoordinator`

### `func NormalizeIdempotencyKey(raw string) (string, error)`

- 定义位置: [backend/internal/service/idempotency.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency.go:141)
- 作用: 规范化 `IdempotencyKey` 的输入或内部表示。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `string`
- `error`

### `func HashIdempotencyKey(key string) string`

- 定义位置: [backend/internal/service/idempotency.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency.go:157)
- 作用: 判断是否具备 `hIdempotencyKey`。

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `string`

### `func BuildIdempotencyFingerprint(method, route, actorScope string, payload any) (string, error)`

- 定义位置: [backend/internal/service/idempotency.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency.go:162)
- 作用: 构建 `IdempotencyFingerprint` 所需的数据结构、请求或中间结果。

参数:
- `method` (`string`): 参数 `method`，类型 `string`，具体语义需要结合调用上下文。
- `route` (`string`): 参数 `route`，类型 `string`，具体语义需要结合调用上下文。
- `actorScope` (`string`): 参数 `actorScope`，类型 `string`，具体语义需要结合调用上下文。
- `payload` (`any`): 参数 `payload`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func RetryAfterSecondsFromError(err error) int`

- 定义位置: [backend/internal/service/idempotency.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency.go:183)
- 作用: 处理 `RetryAfterSecondsFromError` 相关的内部逻辑。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `int`

## backend/internal/service/idempotency_cleanup_service.go

### `func NewIdempotencyCleanupService(repo IdempotencyRepository, cfg *config.Config) *IdempotencyCleanupService`

- 定义位置: [backend/internal/service/idempotency_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency_cleanup_service.go:23)
- 作用: 构造 `IdempotencyCleanupService` 实例。

参数:
- `repo` (`IdempotencyRepository`): 参数 `repo`，类型 `IdempotencyRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*IdempotencyCleanupService`

## backend/internal/service/idempotency_observability.go

### `func GetIdempotencyMetricsSnapshot() IdempotencyMetricsSnapshot`

- 定义位置: [backend/internal/service/idempotency_observability.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency_observability.go:37)
- 作用: GetIdempotencyMetricsSnapshot 返回当前幂等指标快照。
- 源码注释: GetIdempotencyMetricsSnapshot 返回当前幂等指标快照。

参数:
- 无参数。
返回值:
- `IdempotencyMetricsSnapshot`

### `func recordIdempotencyClaim(endpoint, scope string, attrs map[string]string)`

- 定义位置: [backend/internal/service/idempotency_observability.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency_observability.go:50)
- 作用: 处理 `recordIdempotencyClaim` 相关的内部逻辑。

参数:
- `endpoint` (`string`): 参数 `endpoint`，类型 `string`，具体语义需要结合调用上下文。
- `scope` (`string`): 参数 `scope`，类型 `string`，具体语义需要结合调用上下文。
- `attrs` (`map[string]string`): 参数 `attrs`，类型 `map[string]string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func recordIdempotencyReplay(endpoint, scope string, attrs map[string]string)`

- 定义位置: [backend/internal/service/idempotency_observability.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency_observability.go:55)
- 作用: 处理 `recordIdempotencyReplay` 相关的内部逻辑。

参数:
- `endpoint` (`string`): 参数 `endpoint`，类型 `string`，具体语义需要结合调用上下文。
- `scope` (`string`): 参数 `scope`，类型 `string`，具体语义需要结合调用上下文。
- `attrs` (`map[string]string`): 参数 `attrs`，类型 `map[string]string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func recordIdempotencyConflict(endpoint, scope string, attrs map[string]string)`

- 定义位置: [backend/internal/service/idempotency_observability.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency_observability.go:60)
- 作用: 处理 `recordIdempotencyConflict` 相关的内部逻辑。

参数:
- `endpoint` (`string`): 参数 `endpoint`，类型 `string`，具体语义需要结合调用上下文。
- `scope` (`string`): 参数 `scope`，类型 `string`，具体语义需要结合调用上下文。
- `attrs` (`map[string]string`): 参数 `attrs`，类型 `map[string]string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func recordIdempotencyRetryBackoff(endpoint, scope string, attrs map[string]string)`

- 定义位置: [backend/internal/service/idempotency_observability.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency_observability.go:65)
- 作用: 处理 `recordIdempotencyRetryBackoff` 相关的内部逻辑。

参数:
- `endpoint` (`string`): 参数 `endpoint`，类型 `string`，具体语义需要结合调用上下文。
- `scope` (`string`): 参数 `scope`，类型 `string`，具体语义需要结合调用上下文。
- `attrs` (`map[string]string`): 参数 `attrs`，类型 `map[string]string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func recordIdempotencyProcessingDuration(endpoint, scope string, duration time.Duration, attrs map[string]string)`

- 定义位置: [backend/internal/service/idempotency_observability.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency_observability.go:70)
- 作用: 处理 `recordIdempotencyProcessingDuration` 相关的内部逻辑。

参数:
- `endpoint` (`string`): 参数 `endpoint`，类型 `string`，具体语义需要结合调用上下文。
- `scope` (`string`): 参数 `scope`，类型 `string`，具体语义需要结合调用上下文。
- `duration` (`time.Duration`): 参数 `duration`，类型 `time.Duration`，具体语义需要结合调用上下文。
- `attrs` (`map[string]string`): 参数 `attrs`，类型 `map[string]string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func RecordIdempotencyStoreUnavailable(endpoint, scope, strategy string)`

- 定义位置: [backend/internal/service/idempotency_observability.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency_observability.go:80)
- 作用: RecordIdempotencyStoreUnavailable 记录幂等存储不可用事件（用于降级路径观测）。
- 源码注释: RecordIdempotencyStoreUnavailable 记录幂等存储不可用事件（用于降级路径观测）。

参数:
- `endpoint` (`string`): 参数 `endpoint`，类型 `string`，具体语义需要结合调用上下文。
- `scope` (`string`): 参数 `scope`，类型 `string`，具体语义需要结合调用上下文。
- `strategy` (`string`): 参数 `strategy`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func logIdempotencyAudit(endpoint, scope, keyHash, stateTransition string, replayed bool, attrs map[string]string)`

- 定义位置: [backend/internal/service/idempotency_observability.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency_observability.go:89)
- 作用: 处理 `logIdempotencyAudit` 相关的内部逻辑。

参数:
- `endpoint` (`string`): 参数 `endpoint`，类型 `string`，具体语义需要结合调用上下文。
- `scope` (`string`): 参数 `scope`，类型 `string`，具体语义需要结合调用上下文。
- `keyHash` (`string`): 参数 `keyHash`，类型 `string`，具体语义需要结合调用上下文。
- `stateTransition` (`string`): 参数 `stateTransition`，类型 `string`，具体语义需要结合调用上下文。
- `replayed` (`bool`): 参数 `replayed`，类型 `bool`，具体语义需要结合调用上下文。
- `attrs` (`map[string]string`): 参数 `attrs`，类型 `map[string]string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func logIdempotencyMetric(name, endpoint, scope, value string, attrs map[string]string)`

- 定义位置: [backend/internal/service/idempotency_observability.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency_observability.go:108)
- 作用: 处理 `logIdempotencyMetric` 相关的内部逻辑。

参数:
- `name` (`string`): 名称字段或展示名称。
- `endpoint` (`string`): 参数 `endpoint`，类型 `string`，具体语义需要结合调用上下文。
- `scope` (`string`): 参数 `scope`，类型 `string`，具体语义需要结合调用上下文。
- `value` (`string`): 待写入、待解析或待比较的值。
- `attrs` (`map[string]string`): 参数 `attrs`，类型 `map[string]string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func appendSortedAttrs(builder *strings.Builder, attrs map[string]string)`

- 定义位置: [backend/internal/service/idempotency_observability.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency_observability.go:125)
- 作用: 处理 `appendSortedAttrs` 相关的内部逻辑。

参数:
- `builder` (`*strings.Builder`): 参数 `builder`，类型 `*strings.Builder`，具体语义需要结合调用上下文。
- `attrs` (`map[string]string`): 参数 `attrs`，类型 `map[string]string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func safeAuditField(v string) string`

- 定义位置: [backend/internal/service/idempotency_observability.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency_observability.go:142)
- 作用: 处理 `safeAuditField` 相关的内部逻辑。

参数:
- `v` (`string`): 参数 `v`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func resetIdempotencyMetricsForTest()`

- 定义位置: [backend/internal/service/idempotency_observability.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency_observability.go:155)
- 作用: 处理 `resetIdempotencyMetricsForTest` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- 无返回值。

### `func builderWriteString(builder *strings.Builder, value string)`

- 定义位置: [backend/internal/service/idempotency_observability.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency_observability.go:165)
- 作用: 处理 `builderWriteString` 相关的内部逻辑。

参数:
- `builder` (`*strings.Builder`): 参数 `builder`，类型 `*strings.Builder`，具体语义需要结合调用上下文。
- `value` (`string`): 待写入、待解析或待比较的值。
返回值:
- 无返回值。

### `func builderWriteByte(builder *strings.Builder, value byte)`

- 定义位置: [backend/internal/service/idempotency_observability.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/idempotency_observability.go:169)
- 作用: 处理 `builderWriteByte` 相关的内部逻辑。

参数:
- `builder` (`*strings.Builder`): 参数 `builder`，类型 `*strings.Builder`，具体语义需要结合调用上下文。
- `value` (`byte`): 待写入、待解析或待比较的值。
返回值:
- 无返回值。

## backend/internal/service/identity_service.go

### `func NewIdentityService(cache IdentityCache) *IdentityService`

- 定义位置: [backend/internal/service/identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/identity_service.go:70)
- 作用: NewIdentityService 创建新的IdentityService
- 源码注释: NewIdentityService 创建新的IdentityService

参数:
- `cache` (`IdentityCache`): 参数 `cache`，类型 `IdentityCache`，具体语义需要结合调用上下文。
返回值:
- `*IdentityService`

### `func mergeHeadersIntoFingerprint(fp *Fingerprint, headers http.Header)`

- 定义位置: [backend/internal/service/identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/identity_service.go:147)
- 作用: mergeHeadersIntoFingerprint 将请求头中实际存在的字段合并到现有指纹中（用于版本升级场景） 关键语义：请求中有的字段 → 用新值覆盖；缺失的头 → 保留缓存中的已有值 与 createFingerprintFromHeaders 的区别：后者用于首次创建，缺失头回退到 defaultFingerprint； 本函数用于升级更新，缺失头保留缓存值，避免将已知的真实值退化为硬编码默认值
- 源码注释: mergeHeadersIntoFingerprint 将请求头中实际存在的字段合并到现有指纹中（用于版本升级场景） 关键语义：请求中有的字段 → 用新值覆盖；缺失的头 → 保留缓存中的已有值 与 createFingerprintFromHeaders 的区别：后者用于首次创建，缺失头回退到 defaultFingerprint； 本函数用于升级更新，缺失头保留缓存值，避免将已知的真实值退化为硬编码默认值

参数:
- `fp` (`*Fingerprint`): 参数 `fp`，类型 `*Fingerprint`，具体语义需要结合调用上下文。
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func mergeHeader(headers http.Header, key string, target *string)`

- 定义位置: [backend/internal/service/identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/identity_service.go:162)
- 作用: mergeHeader 如果请求头中存在该字段则更新目标值，否则保留原值
- 源码注释: mergeHeader 如果请求头中存在该字段则更新目标值，否则保留原值

参数:
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
- `key` (`string`): 键名、缓存 key 或映射键。
- `target` (`*string`): 参数 `target`，类型 `*string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func getHeaderOrDefault(headers http.Header, key, defaultValue string) string`

- 定义位置: [backend/internal/service/identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/identity_service.go:169)
- 作用: getHeaderOrDefault 获取header值，如果不存在则返回默认值
- 源码注释: getHeaderOrDefault 获取header值，如果不存在则返回默认值

参数:
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
- `key` (`string`): 键名、缓存 key 或映射键。
- `defaultValue` (`string`): 参数 `defaultValue`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func generateRandomUUID() string`

- 定义位置: [backend/internal/service/identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/identity_service.go:344)
- 作用: generateRandomUUID 生成随机 UUID v4 格式字符串
- 源码注释: generateRandomUUID 生成随机 UUID v4 格式字符串

参数:
- 无参数。
返回值:
- `string`

### `func generateClientID() string`

- 定义位置: [backend/internal/service/identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/identity_service.go:361)
- 作用: generateClientID 生成64位十六进制客户端ID（32字节随机数）
- 源码注释: generateClientID 生成64位十六进制客户端ID（32字节随机数）

参数:
- 无参数。
返回值:
- `string`

### `func generateUUIDFromSeed(seed string) string`

- 定义位置: [backend/internal/service/identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/identity_service.go:374)
- 作用: generateUUIDFromSeed 从种子生成确定性UUID v4格式字符串
- 源码注释: generateUUIDFromSeed 从种子生成确定性UUID v4格式字符串

参数:
- `seed` (`string`): 参数 `seed`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func parseUserAgentVersion(ua string) (major, minor, patch int, ok bool)`

- 定义位置: [backend/internal/service/identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/identity_service.go:388)
- 作用: parseUserAgentVersion 解析user-agent版本号 例如：claude-cli/2.1.2 -> (2, 1, 2)
- 源码注释: parseUserAgentVersion 解析user-agent版本号 例如：claude-cli/2.1.2 -> (2, 1, 2)

参数:
- `ua` (`string`): 参数 `ua`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `major int`
- `minor int`
- `patch int`
- `ok bool`

### `func extractProduct(ua string) string`

- 定义位置: [backend/internal/service/identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/identity_service.go:402)
- 作用: extractProduct 提取 User-Agent 中 "/" 前的产品名 例如：claude-cli/2.1.22 (external, cli) -> "claude-cli"
- 源码注释: extractProduct 提取 User-Agent 中 "/" 前的产品名 例如：claude-cli/2.1.22 (external, cli) -> "claude-cli"

参数:
- `ua` (`string`): 参数 `ua`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func isNewerVersion(newUA, cachedUA string) bool`

- 定义位置: [backend/internal/service/identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/identity_service.go:411)
- 作用: isNewerVersion 比较版本号，判断newUA是否比cachedUA更新 要求产品名一致（防止浏览器 UA 如 Mozilla/5.0 误判为更新版本）
- 源码注释: isNewerVersion 比较版本号，判断newUA是否比cachedUA更新 要求产品名一致（防止浏览器 UA 如 Mozilla/5.0 误判为更新版本）

参数:
- `newUA` (`string`): 参数 `newUA`，类型 `string`，具体语义需要结合调用上下文。
- `cachedUA` (`string`): 参数 `cachedUA`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

## backend/internal/service/image_billing_multiplier.go

### `func resolveImageRateMultiplier(apiKey *APIKey, effectiveGroupMultiplier float64) float64`

- 定义位置: [backend/internal/service/image_billing_multiplier.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_billing_multiplier.go:3)
- 作用: 处理 `resolveImageRateMultiplier` 相关的内部逻辑。

参数:
- `apiKey` (`*APIKey`): API Key 对象。
- `effectiveGroupMultiplier` (`float64`): 参数 `effectiveGroupMultiplier`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `float64`

## backend/internal/service/image_generation_intent.go

### `func ImageGenerationPermissionMessage() string`

- 定义位置: [backend/internal/service/image_generation_intent.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_generation_intent.go:17)
- 作用: ImageGenerationPermissionMessage returns the stable end-user error text for disabled groups.
- 源码注释: ImageGenerationPermissionMessage returns the stable end-user error text for disabled groups.

参数:
- 无参数。
返回值:
- `string`

### `func GroupAllowsImageGeneration(group *Group) bool`

- 定义位置: [backend/internal/service/image_generation_intent.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_generation_intent.go:22)
- 作用: GroupAllowsImageGeneration preserves ungrouped-key behavior and enforces the flag when a group is present.
- 源码注释: GroupAllowsImageGeneration preserves ungrouped-key behavior and enforces the flag when a group is present.

参数:
- `group` (`*Group`): 分组对象。
返回值:
- `bool`

### `func IsImageGenerationIntent(endpoint string, requestedModel string, body []byte) bool`

- 定义位置: [backend/internal/service/image_generation_intent.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_generation_intent.go:27)
- 作用: IsImageGenerationIntent classifies requests that can produce generated images.
- 源码注释: IsImageGenerationIntent classifies requests that can produce generated images.

参数:
- `endpoint` (`string`): 参数 `endpoint`，类型 `string`，具体语义需要结合调用上下文。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `bool`

### `func IsImageGenerationIntentMap(endpoint string, requestedModel string, reqBody map[string]any) bool`

- 定义位置: [backend/internal/service/image_generation_intent.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_generation_intent.go:47)
- 作用: IsImageGenerationIntentMap is the map-backed variant used after service-side request mutation.
- 源码注释: IsImageGenerationIntentMap is the map-backed variant used after service-side request mutation.

参数:
- `endpoint` (`string`): 参数 `endpoint`，类型 `string`，具体语义需要结合调用上下文。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func IsImageGenerationEndpoint(endpoint string) bool`

- 定义位置: [backend/internal/service/image_generation_intent.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_generation_intent.go:67)
- 作用: IsImageGenerationEndpoint identifies dedicated generated-image endpoints.
- 源码注释: IsImageGenerationEndpoint identifies dedicated generated-image endpoints.

参数:
- `endpoint` (`string`): 参数 `endpoint`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func normalizeImageGenerationEndpoint(endpoint string) string`

- 定义位置: [backend/internal/service/image_generation_intent.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_generation_intent.go:76)
- 作用: 处理 `normalizeImageGenerationEndpoint` 相关的内部逻辑。

参数:
- `endpoint` (`string`): 参数 `endpoint`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func openAIJSONToolsContainImageGeneration(tools gjson.Result) bool`

- 定义位置: [backend/internal/service/image_generation_intent.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_generation_intent.go:88)
- 作用: 处理 `openAIJSONToolsContainImageGeneration` 相关的内部逻辑。

参数:
- `tools` (`gjson.Result`): 参数 `tools`，类型 `gjson.Result`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func openAIJSONToolChoiceSelectsImageGeneration(choice gjson.Result) bool`

- 定义位置: [backend/internal/service/image_generation_intent.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_generation_intent.go:103)
- 作用: 处理 `openAIJSONToolChoiceSelectsImageGeneration` 相关的内部逻辑。

参数:
- `choice` (`gjson.Result`): 参数 `choice`，类型 `gjson.Result`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func openAIAnyToolChoiceSelectsImageGeneration(choice any) bool`

- 定义位置: [backend/internal/service/image_generation_intent.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_generation_intent.go:125)
- 作用: 处理 `openAIAnyToolChoiceSelectsImageGeneration` 相关的内部逻辑。

参数:
- `choice` (`any`): 参数 `choice`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func getAPIKeyFromContext(c interface{ Get(string) (any, bool) }) *APIKey`

- 定义位置: [backend/internal/service/image_generation_intent.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_generation_intent.go:143)
- 作用: 处理 `getAPIKeyFromContext` 相关的内部逻辑。

参数:
- `c` (`interface{ Get(string) (any, bool) }`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
返回值:
- `*APIKey`

### `func apiKeyGroup(apiKey *APIKey) *Group`

- 定义位置: [backend/internal/service/image_generation_intent.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_generation_intent.go:155)
- 作用: 处理 `apiKeyGroup` 相关的内部逻辑。

参数:
- `apiKey` (`*APIKey`): API Key 对象。
返回值:
- `*Group`

### `func cloneRequestMapForImageIntent(body []byte) map[string]any`

- 定义位置: [backend/internal/service/image_generation_intent.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_generation_intent.go:162)
- 作用: 处理 `cloneRequestMapForImageIntent` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `map[string]any`

### `func resolveOpenAIResponsesImageBillingConfig(reqBody map[string]any, fallbackModel string) (string, string, error)`

- 定义位置: [backend/internal/service/image_generation_intent.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_generation_intent.go:173)
- 作用: 处理 `resolveOpenAIResponsesImageBillingConfig` 相关的内部逻辑。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `fallbackModel` (`string`): 参数 `fallbackModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `string`
- `error`

### `func resolveOpenAIResponsesImageBillingConfigFromBody(body []byte, fallbackModel string) (string, string, error)`

- 定义位置: [backend/internal/service/image_generation_intent.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_generation_intent.go:209)
- 作用: 处理 `resolveOpenAIResponsesImageBillingConfigFromBody` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `fallbackModel` (`string`): 参数 `fallbackModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `string`
- `error`

### `func isOpenAIImageBillingModelAlias(model string) bool`

- 定义位置: [backend/internal/service/image_generation_intent.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_generation_intent.go:214)
- 作用: 处理 `isOpenAIImageBillingModelAlias` 相关的内部逻辑。

参数:
- `model` (`string`): 模型名称。
返回值:
- `bool`

## backend/internal/service/image_output_accounting.go

### `func newOpenAIImageOutputCounter() *openAIImageOutputCounter`

- 定义位置: [backend/internal/service/image_output_accounting.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_output_accounting.go:17)
- 作用: 处理 `newOpenAIImageOutputCounter` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `*openAIImageOutputCounter`

### `func hashOpenAIImageOutputResult(result string) string`

- 定义位置: [backend/internal/service/image_output_accounting.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_output_accounting.go:130)
- 作用: 处理 `hashOpenAIImageOutputResult` 相关的内部逻辑。

参数:
- `result` (`string`): 参数 `result`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func countOpenAIResponseImageOutputsFromJSONBytes(body []byte) int`

- 定义位置: [backend/internal/service/image_output_accounting.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_output_accounting.go:139)
- 作用: 处理 `countOpenAIResponseImageOutputsFromJSONBytes` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `int`

### `func countOpenAIImageOutputsFromSSEBody(body string) int`

- 定义位置: [backend/internal/service/image_output_accounting.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/image_output_accounting.go:145)
- 作用: 处理 `countOpenAIImageOutputsFromSSEBody` 相关的内部逻辑。

参数:
- `body` (`string`): 原始请求体或响应体字节内容。
返回值:
- `int`

## backend/internal/service/metadata_userid.go

### `func ParseMetadataUserID(raw string) *ParsedUserID`

- 定义位置: [backend/internal/service/metadata_userid.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/metadata_userid.go:35)
- 作用: ParseMetadataUserID parses a metadata.user_id string in either format. Returns nil if the input cannot be parsed.
- 源码注释: ParseMetadataUserID parses a metadata.user_id string in either format. Returns nil if the input cannot be parsed.

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `*ParsedUserID`

### `func FormatMetadataUserID(deviceID, accountUUID, sessionID, uaVersion string) string`

- 定义位置: [backend/internal/service/metadata_userid.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/metadata_userid.go:74)
- 作用: FormatMetadataUserID builds a metadata.user_id string in the format appropriate for the given CLI version. Components are the rewritten values (not necessarily the originals).
- 源码注释: FormatMetadataUserID builds a metadata.user_id string in the format appropriate for the given CLI version. Components are the rewritten values (not necessarily the originals).

参数:
- `deviceID` (`string`): `deviceID` 对应的业务 ID。
- `accountUUID` (`string`): `accountUUID` 对应的业务 ID。
- `sessionID` (`string`): 会话 ID。
- `uaVersion` (`string`): 参数 `uaVersion`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func IsNewMetadataFormatVersion(version string) bool`

- 定义位置: [backend/internal/service/metadata_userid.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/metadata_userid.go:89)
- 作用: IsNewMetadataFormatVersion returns true if the given CLI version uses the new JSON metadata.user_id format (>= 2.1.78).
- 源码注释: IsNewMetadataFormatVersion returns true if the given CLI version uses the new JSON metadata.user_id format (>= 2.1.78).

参数:
- `version` (`string`): 参数 `version`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func ExtractCLIVersion(ua string) string`

- 定义位置: [backend/internal/service/metadata_userid.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/metadata_userid.go:98)
- 作用: ExtractCLIVersion extracts the Claude Code version from a User-Agent string. Returns "" if the UA doesn't match the expected pattern.
- 源码注释: ExtractCLIVersion extracts the Claude Code version from a User-Agent string. Returns "" if the UA doesn't match the expected pattern.

参数:
- `ua` (`string`): 参数 `ua`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/model_pricing_resolver.go

### `func NewModelPricingResolver(channelService *ChannelService, billingService *BillingService) *ModelPricingResolver`

- 定义位置: [backend/internal/service/model_pricing_resolver.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/model_pricing_resolver.go:47)
- 作用: NewModelPricingResolver 创建定价解析器实例
- 源码注释: NewModelPricingResolver 创建定价解析器实例

参数:
- `channelService` (`*ChannelService`): 参数 `channelService`，类型 `*ChannelService`，具体语义需要结合调用上下文。
- `billingService` (`*BillingService`): 参数 `billingService`，类型 `*BillingService`，具体语义需要结合调用上下文。
返回值:
- `*ModelPricingResolver`

### `func filterValidIntervals(intervals []PricingInterval) []PricingInterval`

- 定义位置: [backend/internal/service/model_pricing_resolver.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/model_pricing_resolver.go:184)
- 作用: filterValidIntervals 过滤掉所有价格字段都为空的无效 interval。 前端可能创建了只有 min/max 但无价格的空 interval。
- 源码注释: filterValidIntervals 过滤掉所有价格字段都为空的无效 interval。 前端可能创建了只有 min/max 但无价格的空 interval。

参数:
- `intervals` (`[]PricingInterval`): 参数 `intervals`，类型 `[]PricingInterval`，具体语义需要结合调用上下文。
返回值:
- `[]PricingInterval`

### `func intervalToModelPricing(iv *PricingInterval, supportsCacheBreakdown bool) *ModelPricing`

- 定义位置: [backend/internal/service/model_pricing_resolver.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/model_pricing_resolver.go:212)
- 作用: intervalToModelPricing 将区间定价转换为 ModelPricing
- 源码注释: intervalToModelPricing 将区间定价转换为 ModelPricing

参数:
- `iv` (`*PricingInterval`): 参数 `iv`，类型 `*PricingInterval`，具体语义需要结合调用上下文。
- `supportsCacheBreakdown` (`bool`): 参数 `supportsCacheBreakdown`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*ModelPricing`

## backend/internal/service/model_rate_limit.go

### `func resolveFinalAntigravityModelKey(ctx context.Context, account *Account, requestedModel string) string`

- 定义位置: [backend/internal/service/model_rate_limit.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/model_rate_limit.go:68)
- 作用: 处理 `resolveFinalAntigravityModelKey` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `string`

## backend/internal/service/notify_email_entry.go

### `func ParseNotifyEmails(raw string) []NotifyEmailEntry`

- 定义位置: [backend/internal/service/notify_email_entry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/notify_email_entry.go:22)
- 作用: parseNotifyEmails parses a JSON string into []NotifyEmailEntry. It auto-detects the format: - Old format ["email1","email2"] → converted to [{email, disabled:false, verified:true}, ...] - New format [{email,disabled,verified}, ...] → parsed directly Returns nil on empty/invalid input.
- 源码注释: parseNotifyEmails parses a JSON string into []NotifyEmailEntry. It auto-detects the format: - Old format ["email1","email2"] → converted to [{email, disabled:false, verified:true}, ...] - New format [{email,disabled,verified}, ...] → parsed directly Returns nil on empty/invalid input.

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `[]NotifyEmailEntry`

### `func isOldStringArrayFormat(raw string) bool`

- 定义位置: [backend/internal/service/notify_email_entry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/notify_email_entry.go:61)
- 作用: isOldStringArrayFormat checks if the JSON is a string array like ["email1","email2"].
- 源码注释: isOldStringArrayFormat checks if the JSON is a string array like ["email1","email2"].

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `bool`

### `func MarshalNotifyEmails(entries []NotifyEmailEntry) string`

- 定义位置: [backend/internal/service/notify_email_entry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/notify_email_entry.go:72)
- 作用: marshalNotifyEmails serializes []NotifyEmailEntry to JSON string.
- 源码注释: marshalNotifyEmails serializes []NotifyEmailEntry to JSON string.

参数:
- `entries` (`[]NotifyEmailEntry`): 参数 `entries`，类型 `[]NotifyEmailEntry`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/oauth_refresh_api.go

### `func NewOAuthRefreshAPI(accountRepo AccountRepository, tokenCache GeminiTokenCache, lockTTL ...time.Duration) *OAuthRefreshAPI`

- 定义位置: [backend/internal/service/oauth_refresh_api.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/oauth_refresh_api.go:43)
- 作用: NewOAuthRefreshAPI 创建统一刷新 API 可选传入 lockTTL 覆盖默认的 60s 分布式锁 TTL
- 源码注释: NewOAuthRefreshAPI 创建统一刷新 API 可选传入 lockTTL 覆盖默认的 60s 分布式锁 TTL

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `tokenCache` (`GeminiTokenCache`): 参数 `tokenCache`，类型 `GeminiTokenCache`，具体语义需要结合调用上下文。
- `lockTTL` (`...time.Duration`): 参数 `lockTTL`，类型 `...time.Duration`，具体语义需要结合调用上下文。
返回值:
- `*OAuthRefreshAPI`

### `func isInvalidGrantError(err error) bool`

- 定义位置: [backend/internal/service/oauth_refresh_api.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/oauth_refresh_api.go:169)
- 作用: isInvalidGrantError 检查错误是否为 invalid_grant
- 源码注释: isInvalidGrantError 检查错误是否为 invalid_grant

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func MergeCredentials(oldCreds, newCreds map[string]any) map[string]any`

- 定义位置: [backend/internal/service/oauth_refresh_api.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/oauth_refresh_api.go:196)
- 作用: MergeCredentials 将旧 credentials 中不存在于新 map 的字段保留到新 map 中
- 源码注释: MergeCredentials 将旧 credentials 中不存在于新 map 的字段保留到新 map 中

参数:
- `oldCreds` (`map[string]any`): 参数 `oldCreds`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `newCreds` (`map[string]any`): 参数 `newCreds`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `map[string]any`

### `func BuildClaudeAccountCredentials(tokenInfo *TokenInfo) map[string]any`

- 定义位置: [backend/internal/service/oauth_refresh_api.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/oauth_refresh_api.go:210)
- 作用: BuildClaudeAccountCredentials 为 Claude 平台构建 OAuth credentials map 消除 Claude 平台没有 BuildAccountCredentials 方法的问题
- 源码注释: BuildClaudeAccountCredentials 为 Claude 平台构建 OAuth credentials map 消除 Claude 平台没有 BuildAccountCredentials 方法的问题

参数:
- `tokenInfo` (`*TokenInfo`): 参数 `tokenInfo`，类型 `*TokenInfo`，具体语义需要结合调用上下文。
返回值:
- `map[string]any`

## backend/internal/service/oauth_service.go

### `func NewOAuthService(proxyRepo ProxyRepository, oauthClient ClaudeOAuthClient) *OAuthService`

- 定义位置: [backend/internal/service/oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/oauth_service.go:36)
- 作用: NewOAuthService creates a new OAuth service
- 源码注释: NewOAuthService creates a new OAuth service

参数:
- `proxyRepo` (`ProxyRepository`): 参数 `proxyRepo`，类型 `ProxyRepository`，具体语义需要结合调用上下文。
- `oauthClient` (`ClaudeOAuthClient`): 参数 `oauthClient`，类型 `ClaudeOAuthClient`，具体语义需要结合调用上下文。
返回值:
- `*OAuthService`

## backend/internal/service/openai_account_scheduler.go

### `func newOpenAIAccountRuntimeStats() *openAIAccountRuntimeStats`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:130)
- 作用: 处理 `newOpenAIAccountRuntimeStats` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `*openAIAccountRuntimeStats`

### `func updateEWMAAtomic(target *atomic.Uint64, sample float64, alpha float64)`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:156)
- 作用: 处理 `updateEWMAAtomic` 相关的内部逻辑。

参数:
- `target` (`*atomic.Uint64`): 参数 `target`，类型 `*atomic.Uint64`，具体语义需要结合调用上下文。
- `sample` (`float64`): 参数 `sample`，类型 `float64`，具体语义需要结合调用上下文。
- `alpha` (`float64`): 参数 `alpha`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func newDefaultOpenAIAccountScheduler(service *OpenAIGatewayService, stats *openAIAccountRuntimeStats) OpenAIAccountScheduler`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:233)
- 作用: 处理 `newDefaultOpenAIAccountScheduler` 相关的内部逻辑。

参数:
- `service` (`*OpenAIGatewayService`): 参数 `service`，类型 `*OpenAIGatewayService`，具体语义需要结合调用上下文。
- `stats` (`*openAIAccountRuntimeStats`): 参数 `stats`，类型 `*openAIAccountRuntimeStats`，具体语义需要结合调用上下文。
返回值:
- `OpenAIAccountScheduler`

### `func isOpenAIAccountCandidateBetter(left openAIAccountCandidateScore, right openAIAccountCandidateScore) bool`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:428)
- 作用: 处理 `isOpenAIAccountCandidateBetter` 相关的内部逻辑。

参数:
- `left` (`openAIAccountCandidateScore`): 参数 `left`，类型 `openAIAccountCandidateScore`，具体语义需要结合调用上下文。
- `right` (`openAIAccountCandidateScore`): 参数 `right`，类型 `openAIAccountCandidateScore`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func selectTopKOpenAICandidates(candidates []openAIAccountCandidateScore, topK int) []openAIAccountCandidateScore`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:444)
- 作用: 处理 `selectTopKOpenAICandidates` 相关的内部逻辑。

参数:
- `candidates` (`[]openAIAccountCandidateScore`): 参数 `candidates`，类型 `[]openAIAccountCandidateScore`，具体语义需要结合调用上下文。
- `topK` (`int`): 参数 `topK`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `[]openAIAccountCandidateScore`

### `func newOpenAISelectionRNG(seed uint64) openAISelectionRNG`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:483)
- 作用: 处理 `newOpenAISelectionRNG` 相关的内部逻辑。

参数:
- `seed` (`uint64`): 参数 `seed`，类型 `uint64`，具体语义需要结合调用上下文。
返回值:
- `openAISelectionRNG`

### `func deriveOpenAISelectionSeed(req OpenAIAccountScheduleRequest) uint64`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:505)
- 作用: 处理 `deriveOpenAISelectionSeed` 相关的内部逻辑。

参数:
- `req` (`OpenAIAccountScheduleRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `uint64`

### `func buildOpenAIWeightedSelectionOrder(candidates []openAIAccountCandidateScore, req OpenAIAccountScheduleRequest) []openAIAccountCandidateScore`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:534)
- 作用: 处理 `buildOpenAIWeightedSelectionOrder` 相关的内部逻辑。

参数:
- `candidates` (`[]openAIAccountCandidateScore`): 参数 `candidates`，类型 `[]openAIAccountCandidateScore`，具体语义需要结合调用上下文。
- `req` (`OpenAIAccountScheduleRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `[]openAIAccountCandidateScore`

### `func resetOpenAIAdvancedSchedulerSettingCacheForTest()`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:1012)
- 作用: 处理 `resetOpenAIAdvancedSchedulerSettingCacheForTest` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- 无返回值。

### `func cloneExcludedAccountIDs(excludedIDs map[int64]struct{}) map[int64]struct{}`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:1142)
- 作用: 处理 `cloneExcludedAccountIDs` 相关的内部逻辑。

参数:
- `excludedIDs` (`map[int64]struct{}`): 需要排除的 ID 集合，通常用于调度避让。
返回值:
- `map[int64]struct{}`

### `func clamp01(value float64) float64`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:1228)
- 作用: 处理 `clamp01` 相关的内部逻辑。

参数:
- `value` (`float64`): 待写入、待解析或待比较的值。
返回值:
- `float64`

### `func calcLoadSkewByMoments(sum float64, sumSquares float64, count int) float64`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:1239)
- 作用: 处理 `calcLoadSkewByMoments` 相关的内部逻辑。

参数:
- `sum` (`float64`): 参数 `sum`，类型 `float64`，具体语义需要结合调用上下文。
- `sumSquares` (`float64`): 参数 `sumSquares`，类型 `float64`，具体语义需要结合调用上下文。
- `count` (`int`): 参数 `count`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `float64`

## backend/internal/service/openai_apikey_responses_probe.go

### `func openaiResponsesProbePayload(modelID string) []byte`

- 定义位置: [backend/internal/service/openai_apikey_responses_probe.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_apikey_responses_probe.go:27)
- 作用: openaiResponsesProbePayload 是探测使用的最小 Responses 请求体。 仅作能力探测，不期望响应内容质量；Stream=false 减少 SSE 解析开销。 注意：探测的目标是区分"端点存在"与"端点不存在"——只要上游返回非 404 的 4xx/5xx（如 400 invalid_request_error / 401 unauthorized / 422 等）， 都视为"端点存在 → 支持 Responses"。仅 404 / 405 视为"端点不存在"。
- 源码注释: openaiResponsesProbePayload 是探测使用的最小 Responses 请求体。 仅作能力探测，不期望响应内容质量；Stream=false 减少 SSE 解析开销。 注意：探测的目标是区分"端点存在"与"端点不存在"——只要上游返回非 404 的 4xx/5xx（如 400 invalid_request_error / 401 unauthorized / 422 等）， 都视为"端点存在 → 支持 Responses"。仅 404 / 405 视为"端点不存在"。

参数:
- `modelID` (`string`): `modelID` 对应的业务 ID。
返回值:
- `[]byte`

### `func isResponsesEndpointSupportedByStatus(status int) bool`

- 定义位置: [backend/internal/service/openai_apikey_responses_probe.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_apikey_responses_probe.go:143)
- 作用: isResponsesEndpointSupportedByStatus 根据探测响应的 HTTP 状态码判定上游 是否暴露 /v1/responses 端点。 关键观察：第三方 OpenAI 兼容上游（DeepSeek/Kimi 等）对未知端点统一返回 404 或 405；而 OpenAI 官方/有 Responses 实现的上游会因为请求体最简（缺字段） 返回 400/422 等业务错误，但端点本身存在。 因此：仅 404 和 405 视为"端点不存在"，其他 status 视为"端点存在"。 5xx 也视为"端点存在"——上游偶发故障不应误判为不支持。
- 源码注释: isResponsesEndpointSupportedByStatus 根据探测响应的 HTTP 状态码判定上游 是否暴露 /v1/responses 端点。 关键观察：第三方 OpenAI 兼容上游（DeepSeek/Kimi 等）对未知端点统一返回 404 或 405；而 OpenAI 官方/有 Responses 实现的上游会因为请求体最简（缺字段） 返回 400/422 等业务错误，但端点本身存在。 因此：仅 404 和 405 视为"端点不存在"，其他 status 视为"端点存在"。 5xx 也视为"端点存在"——上游偶发故障不应误判为不支持。

参数:
- `status` (`int`): 状态值，通常用于筛选、判断或更新。
返回值:
- `bool`

## backend/internal/service/openai_client_restriction_detector.go

### `func NewOpenAICodexClientRestrictionDetector(cfg *config.Config) *OpenAICodexClientRestrictionDetector`

- 定义位置: [backend/internal/service/openai_client_restriction_detector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_client_restriction_detector.go:39)
- 作用: 构造 `OpenAICodexClientRestrictionDetector` 实例。

参数:
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*OpenAICodexClientRestrictionDetector`

## backend/internal/service/openai_client_transport.go

### `func SetOpenAIClientTransport(c *gin.Context, transport OpenAIClientTransport)`

- 定义位置: [backend/internal/service/openai_client_transport.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_client_transport.go:21)
- 作用: SetOpenAIClientTransport 标记当前请求的客户端入站协议。
- 源码注释: SetOpenAIClientTransport 标记当前请求的客户端入站协议。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `transport` (`OpenAIClientTransport`): 参数 `transport`，类型 `OpenAIClientTransport`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func GetOpenAIClientTransport(c *gin.Context) OpenAIClientTransport`

- 定义位置: [backend/internal/service/openai_client_transport.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_client_transport.go:33)
- 作用: GetOpenAIClientTransport 读取当前请求的客户端入站协议。
- 源码注释: GetOpenAIClientTransport 读取当前请求的客户端入站协议。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
返回值:
- `OpenAIClientTransport`

### `func normalizeOpenAIClientTransport(transport OpenAIClientTransport) OpenAIClientTransport`

- 定义位置: [backend/internal/service/openai_client_transport.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_client_transport.go:52)
- 作用: 处理 `normalizeOpenAIClientTransport` 相关的内部逻辑。

参数:
- `transport` (`OpenAIClientTransport`): 参数 `transport`，类型 `OpenAIClientTransport`，具体语义需要结合调用上下文。
返回值:
- `OpenAIClientTransport`

### `func resolveOpenAIWSDecisionByClientTransport(decision OpenAIWSProtocolDecision, clientTransport OpenAIClientTransport) OpenAIWSProtocolDecision`

- 定义位置: [backend/internal/service/openai_client_transport.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_client_transport.go:63)
- 作用: 处理 `resolveOpenAIWSDecisionByClientTransport` 相关的内部逻辑。

参数:
- `decision` (`OpenAIWSProtocolDecision`): 参数 `decision`，类型 `OpenAIWSProtocolDecision`，具体语义需要结合调用上下文。
- `clientTransport` (`OpenAIClientTransport`): 参数 `clientTransport`，类型 `OpenAIClientTransport`，具体语义需要结合调用上下文。
返回值:
- `OpenAIWSProtocolDecision`

## backend/internal/service/openai_codex_instructions_template.go

### `func applyForcedCodexInstructionsTemplate(reqBody map[string]any, templateText string, data forcedCodexInstructionsTemplateData) (bool, error)`

- 定义位置: [backend/internal/service/openai_codex_instructions_template.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_instructions_template.go:18)
- 作用: 处理 `applyForcedCodexInstructionsTemplate` 相关的内部逻辑。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `templateText` (`string`): 参数 `templateText`，类型 `string`，具体语义需要结合调用上下文。
- `data` (`forcedCodexInstructionsTemplateData`): 待处理的数据载荷。
返回值:
- `bool`
- `error`

### `func renderForcedCodexInstructionsTemplate(templateText string, data forcedCodexInstructionsTemplateData) (string, error)`

- 定义位置: [backend/internal/service/openai_codex_instructions_template.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_instructions_template.go:40)
- 作用: 处理 `renderForcedCodexInstructionsTemplate` 相关的内部逻辑。

参数:
- `templateText` (`string`): 参数 `templateText`，类型 `string`，具体语义需要结合调用上下文。
- `data` (`forcedCodexInstructionsTemplateData`): 待处理的数据载荷。
返回值:
- `string`
- `error`

## backend/internal/service/openai_codex_transform.go

### `func applyCodexOAuthTransform(reqBody map[string]any, isCodexCLI bool, isCompact bool) codexTransformResult`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:103)
- 作用: 处理 `applyCodexOAuthTransform` 相关的内部逻辑。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `isCodexCLI` (`bool`): 布尔控制参数 `isCodexCLI`，用于开关或条件判断。
- `isCompact` (`bool`): 布尔控制参数 `isCompact`，用于开关或条件判断。
返回值:
- `codexTransformResult`

### `func applyCodexOAuthTransformWithOptions(reqBody map[string]any, opts codexOAuthTransformOptions) codexTransformResult`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:110)
- 作用: 处理 `applyCodexOAuthTransformWithOptions` 相关的内部逻辑。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `opts` (`codexOAuthTransformOptions`): 参数 `opts`，类型 `codexOAuthTransformOptions`，具体语义需要结合调用上下文。
返回值:
- `codexTransformResult`

### `func normalizeCodexToolChoice(reqBody map[string]any) bool`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:256)
- 作用: 处理 `normalizeCodexToolChoice` 相关的内部逻辑。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func codexToolsContainType(rawTools any, toolType string) bool`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:302)
- 作用: 处理 `codexToolsContainType` 相关的内部逻辑。

参数:
- `rawTools` (`any`): 参数 `rawTools`，类型 `any`，具体语义需要结合调用上下文。
- `toolType` (`string`): 参数 `toolType`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func codexToolsContainFunctionName(rawTools any, name string) bool`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:319)
- 作用: 处理 `codexToolsContainFunctionName` 相关的内部逻辑。

参数:
- `rawTools` (`any`): 参数 `rawTools`，类型 `any`，具体语义需要结合调用上下文。
- `name` (`string`): 名称字段或展示名称。
返回值:
- `bool`

### `func normalizeCodexToolRoleMessages(input []any) ([]any, bool)`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:346)
- 作用: 处理 `normalizeCodexToolRoleMessages` 相关的内部逻辑。

参数:
- `input` (`[]any`): 参数 `input`，类型 `[]any`，具体语义需要结合调用上下文。
返回值:
- `[]any`
- `bool`

### `func normalizeCodexMessageContentText(input []any) ([]any, bool)`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:406)
- 作用: 处理 `normalizeCodexMessageContentText` 相关的内部逻辑。

参数:
- `input` (`[]any`): 参数 `input`，类型 `[]any`，具体语义需要结合调用上下文。
返回值:
- `[]any`
- `bool`

### `func stringifyCodexContentText(value any) string`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:475)
- 作用: 处理 `stringifyCodexContentText` 相关的内部逻辑。

参数:
- `value` (`any`): 待写入、待解析或待比较的值。
返回值:
- `string`

### `func normalizeCodexModel(model string) string`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:489)
- 作用: 处理 `normalizeCodexModel` 相关的内部逻辑。

参数:
- `model` (`string`): 模型名称。
返回值:
- `string`

### `func normalizeKnownCodexModel(model string) (string, bool)`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:500)
- 作用: 处理 `normalizeKnownCodexModel` 相关的内部逻辑。

参数:
- `model` (`string`): 模型名称。
返回值:
- `string`
- `bool`

### `func codexModelLookupKey(modelID string) string`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:536)
- 作用: 处理 `codexModelLookupKey` 相关的内部逻辑。

参数:
- `modelID` (`string`): `modelID` 对应的业务 ID。
返回值:
- `string`

### `func isKnownCodexModelSuffix(suffix string) bool`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:548)
- 作用: 处理 `isKnownCodexModelSuffix` 相关的内部逻辑。

参数:
- `suffix` (`string`): 参数 `suffix`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func isCodexDateSuffix(suffix string) bool`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:556)
- 作用: 处理 `isCodexDateSuffix` 相关的内部逻辑。

参数:
- `suffix` (`string`): 参数 `suffix`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func isCodexSparkModel(model string) bool`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:571)
- 作用: 处理 `isCodexSparkModel` 相关的内部逻辑。

参数:
- `model` (`string`): 模型名称。
返回值:
- `bool`

### `func hasOpenAIImageGenerationTool(reqBody map[string]any) bool`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:575)
- 作用: 处理 `hasOpenAIImageGenerationTool` 相关的内部逻辑。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func hasOpenAIInputImage(reqBody map[string]any) bool`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:596)
- 作用: 处理 `hasOpenAIInputImage` 相关的内部逻辑。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func hasOpenAIInputImageValue(value any) bool`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:603)
- 作用: 处理 `hasOpenAIInputImageValue` 相关的内部逻辑。

参数:
- `value` (`any`): 待写入、待解析或待比较的值。
返回值:
- `bool`

### `func validateCodexSparkInput(reqBody map[string]any, model string) error`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:623)
- 作用: 处理 `validateCodexSparkInput` 相关的内部逻辑。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `model` (`string`): 模型名称。
返回值:
- `error`

### `func normalizeOpenAIResponsesImageGenerationTools(reqBody map[string]any) bool`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:630)
- 作用: 处理 `normalizeOpenAIResponsesImageGenerationTools` 相关的内部逻辑。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func ensureOpenAIResponsesImageGenerationTool(reqBody map[string]any) bool`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:670)
- 作用: 处理 `ensureOpenAIResponsesImageGenerationTool` 相关的内部逻辑。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func applyCodexImageGenerationBridgeInstructions(reqBody map[string]any) bool`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:708)
- 作用: 处理 `applyCodexImageGenerationBridgeInstructions` 相关的内部逻辑。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func applyCodexSparkImageUnsupportedInstructions(reqBody map[string]any) bool`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:731)
- 作用: 处理 `applyCodexSparkImageUnsupportedInstructions` 相关的内部逻辑。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func validateOpenAIResponsesImageModel(reqBody map[string]any, model string) error`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:748)
- 作用: 处理 `validateOpenAIResponsesImageModel` 相关的内部逻辑。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `model` (`string`): 模型名称。
返回值:
- `error`

### `func normalizeOpenAIResponsesImageOnlyModel(reqBody map[string]any) bool`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:759)
- 作用: 处理 `normalizeOpenAIResponsesImageOnlyModel` 相关的内部逻辑。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func normalizeOpenAIModelForUpstream(account *Account, model string) string`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:835)
- 作用: 处理 `normalizeOpenAIModelForUpstream` 相关的内部逻辑。

参数:
- `account` (`*Account`): 账号对象。
- `model` (`string`): 模型名称。
返回值:
- `string`

### `func SupportsVerbosity(model string) bool`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:842)
- 作用: 处理 `SupportsVerbosity` 相关的内部逻辑。

参数:
- `model` (`string`): 模型名称。
返回值:
- `bool`

### `func getNormalizedCodexModel(modelID string) string`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:865)
- 作用: 处理 `getNormalizedCodexModel` 相关的内部逻辑。

参数:
- `modelID` (`string`): `modelID` 对应的业务 ID。
返回值:
- `string`

### `func extractTextFromContent(content any) string`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:878)
- 作用: extractTextFromContent extracts plain text from a content value that is either a Go string or a []any of text-like content-part maps.
- 源码注释: extractTextFromContent extracts plain text from a content value that is either a Go string or a []any of text-like content-part maps.

参数:
- `content` (`any`): 参数 `content`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func extractSystemMessagesFromInput(reqBody map[string]any) bool`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:906)
- 作用: extractSystemMessagesFromInput scans the input array for items with role=="system", removes them, and merges their content into reqBody["instructions"]. If instructions is already non-empty, extracted content is prepended with "\n\n". Returns true if any system messages were extracted.
- 源码注释: extractSystemMessagesFromInput scans the input array for items with role=="system", removes them, and merges their content into reqBody["instructions"]. If instructions is already non-empty, extracted content is prepended with "\n\n". Returns true if any system messages were extracted.

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func extractPromptLikeInstructionsFromInput(reqBody map[string]any) string`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:944)
- 作用: 处理 `extractPromptLikeInstructionsFromInput` 相关的内部逻辑。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func applyInstructions(reqBody map[string]any, isCodexCLI bool) bool`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:967)
- 作用: applyInstructions 处理 instructions 字段：仅在 instructions 为空时填充默认值。
- 源码注释: applyInstructions 处理 instructions 字段：仅在 instructions 为空时填充默认值。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `isCodexCLI` (`bool`): 布尔控制参数 `isCodexCLI`，用于开关或条件判断。
返回值:
- `bool`

### `func isInstructionsEmpty(reqBody map[string]any) bool`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:977)
- 作用: isInstructionsEmpty 检查 instructions 字段是否为空 处理以下情况：字段不存在、nil、空字符串、纯空白字符串
- 源码注释: isInstructionsEmpty 检查 instructions 字段是否为空 处理以下情况：字段不存在、nil、空字符串、纯空白字符串

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func filterCodexInput(input []any, preserveReferences bool) []any`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:999)
- 作用: filterCodexInput 按需过滤 item_reference 与 id。 preserveReferences 为 true 时保持引用与 id，以满足续链请求对上下文的依赖。
- 源码注释: filterCodexInput 按需过滤 item_reference 与 id。 preserveReferences 为 true 时保持引用与 id，以满足续链请求对上下文的依赖。

参数:
- `input` (`[]any`): 参数 `input`，类型 `[]any`，具体语义需要结合调用上下文。
- `preserveReferences` (`bool`): 参数 `preserveReferences`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `[]any`

### `func filterCodexInputWithOptions(input []any, opts codexInputFilterOptions) []any`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:1005)
- 作用: 处理 `filterCodexInputWithOptions` 相关的内部逻辑。

参数:
- `input` (`[]any`): 参数 `input`，类型 `[]any`，具体语义需要结合调用上下文。
- `opts` (`codexInputFilterOptions`): 参数 `opts`，类型 `codexInputFilterOptions`，具体语义需要结合调用上下文。
返回值:
- `[]any`

### `func isCodexToolCallItemType(typ string) bool`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:1117)
- 作用: 处理 `isCodexToolCallItemType` 相关的内部逻辑。

参数:
- `typ` (`string`): 参数 `typ`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func codexInputItemRequiresName(typ string) bool`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:1135)
- 作用: 处理 `codexInputItemRequiresName` 相关的内部逻辑。

参数:
- `typ` (`string`): 参数 `typ`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func normalizeCodexTools(reqBody map[string]any) bool`

- 定义位置: [backend/internal/service/openai_codex_transform.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_codex_transform.go:1144)
- 作用: 处理 `normalizeCodexTools` 相关的内部逻辑。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

## backend/internal/service/openai_compact_probe.go

### `func normalizeAccountTestMode(mode string) string`

- 定义位置: [backend/internal/service/openai_compact_probe.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_compact_probe.go:17)
- 作用: 处理 `normalizeAccountTestMode` 相关的内部逻辑。

参数:
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func createOpenAICompactProbePayload(model string) map[string]any`

- 定义位置: [backend/internal/service/openai_compact_probe.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_compact_probe.go:26)
- 作用: 处理 `createOpenAICompactProbePayload` 相关的内部逻辑。

参数:
- `model` (`string`): 模型名称。
返回值:
- `map[string]any`

### `func shouldMarkOpenAICompactUnsupported(status int, body []byte) bool`

- 定义位置: [backend/internal/service/openai_compact_probe.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_compact_probe.go:40)
- 作用: 处理 `shouldMarkOpenAICompactUnsupported` 相关的内部逻辑。

参数:
- `status` (`int`): 状态值，通常用于筛选、判断或更新。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `bool`

### `func buildOpenAICompactProbeExtraUpdates(resp *http.Response, body []byte, probeErr error, now time.Time) map[string]any`

- 定义位置: [backend/internal/service/openai_compact_probe.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_compact_probe.go:63)
- 作用: 处理 `buildOpenAICompactProbeExtraUpdates` 相关的内部逻辑。

参数:
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `probeErr` (`error`): 参数 `probeErr`，类型 `error`，具体语义需要结合调用上下文。
- `now` (`time.Time`): 当前时间。
返回值:
- `map[string]any`

### `func mergeExtraUpdates(base map[string]any, more map[string]any) map[string]any`

- 定义位置: [backend/internal/service/openai_compact_probe.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_compact_probe.go:101)
- 作用: 处理 `mergeExtraUpdates` 相关的内部逻辑。

参数:
- `base` (`map[string]any`): 参数 `base`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `more` (`map[string]any`): 参数 `more`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `map[string]any`

### `func compactProbeSessionID(accountID int64) string`

- 定义位置: [backend/internal/service/openai_compact_probe.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_compact_probe.go:115)
- 作用: 处理 `compactProbeSessionID` 相关的内部逻辑。

参数:
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `string`

## backend/internal/service/openai_compat_model.go

### `func NormalizeOpenAICompatRequestedModel(model string) string`

- 定义位置: [backend/internal/service/openai_compat_model.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_compat_model.go:9)
- 作用: 规范化 `OpenAICompatRequestedModel` 的输入或内部表示。

参数:
- `model` (`string`): 模型名称。
返回值:
- `string`

### `func applyOpenAICompatModelNormalization(req *apicompat.AnthropicRequest)`

- 定义位置: [backend/internal/service/openai_compat_model.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_compat_model.go:22)
- 作用: 处理 `applyOpenAICompatModelNormalization` 相关的内部逻辑。

参数:
- `req` (`*apicompat.AnthropicRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- 无返回值。

### `func splitOpenAICompatReasoningModel(model string) (normalizedModel string, reasoningEffort string, ok bool)`

- 定义位置: [backend/internal/service/openai_compat_model.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_compat_model.go:52)
- 作用: 处理 `splitOpenAICompatReasoningModel` 相关的内部逻辑。

参数:
- `model` (`string`): 模型名称。
返回值:
- `normalizedModel string`
- `reasoningEffort string`
- `ok bool`

### `func openAIReasoningEffortToClaudeOutputEffort(effort string) string`

- 定义位置: [backend/internal/service/openai_compat_model.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_compat_model.go:94)
- 作用: 处理 `openAIReasoningEffortToClaudeOutputEffort` 相关的内部逻辑。

参数:
- `effort` (`string`): 参数 `effort`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/openai_compat_prompt_cache_key.go

### `func shouldAutoInjectPromptCacheKeyForCompat(model string) bool`

- 定义位置: [backend/internal/service/openai_compat_prompt_cache_key.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_compat_prompt_cache_key.go:14)
- 作用: 处理 `shouldAutoInjectPromptCacheKeyForCompat` 相关的内部逻辑。

参数:
- `model` (`string`): 模型名称。
返回值:
- `bool`

### `func deriveCompatPromptCacheKey(req *apicompat.ChatCompletionsRequest, mappedModel string) string`

- 定义位置: [backend/internal/service/openai_compat_prompt_cache_key.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_compat_prompt_cache_key.go:25)
- 作用: 处理 `deriveCompatPromptCacheKey` 相关的内部逻辑。

参数:
- `req` (`*apicompat.ChatCompletionsRequest`): 请求参数对象，聚合当前操作所需的输入字段。
- `mappedModel` (`string`): 映射后的模型名称。
返回值:
- `string`

### `func deriveAnthropicCompatPromptCacheKey(req *apicompat.AnthropicRequest, mappedModel string) string`

- 定义位置: [backend/internal/service/openai_compat_prompt_cache_key.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_compat_prompt_cache_key.go:72)
- 作用: 处理 `deriveAnthropicCompatPromptCacheKey` 相关的内部逻辑。

参数:
- `req` (`*apicompat.AnthropicRequest`): 请求参数对象，聚合当前操作所需的输入字段。
- `mappedModel` (`string`): 映射后的模型名称。
返回值:
- `string`

### `func deriveAnthropicCacheControlPromptCacheKey(req *apicompat.AnthropicRequest) string`

- 定义位置: [backend/internal/service/openai_compat_prompt_cache_key.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_compat_prompt_cache_key.go:116)
- 作用: 处理 `deriveAnthropicCacheControlPromptCacheKey` 相关的内部逻辑。

参数:
- `req` (`*apicompat.AnthropicRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `string`

### `func normalizeCompatSeedJSON(v json.RawMessage) string`

- 定义位置: [backend/internal/service/openai_compat_prompt_cache_key.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_compat_prompt_cache_key.go:168)
- 作用: 处理 `normalizeCompatSeedJSON` 相关的内部逻辑。

参数:
- `v` (`json.RawMessage`): 参数 `v`，类型 `json.RawMessage`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/openai_content_session_seed.go

### `func deriveOpenAIContentSessionSeed(body []byte) string`

- 定义位置: [backend/internal/service/openai_content_session_seed.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_content_session_seed.go:19)
- 作用: deriveOpenAIContentSessionSeed builds a stable session seed from an OpenAI-format request body. Only fields constant across conversation turns are included: model, tools/functions definitions, system/developer prompts, instructions (Responses API), and the first user message. Supports both Chat Completions (messages) and Responses API (input).
- 源码注释: deriveOpenAIContentSessionSeed builds a stable session seed from an OpenAI-format request body. Only fields constant across conversation turns are included: model, tools/functions definitions, system/developer prompts, instructions (Responses API), and the first user message. Supports both Chat Completions (messages) and Responses API (input).

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `string`

## backend/internal/service/openai_gateway_chat_completions.go

### `func normalizeResponsesRequestServiceTier(req *apicompat.ResponsesRequest)`

- 定义位置: [backend/internal/service/openai_gateway_chat_completions.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_chat_completions.go:312)
- 作用: 处理 `normalizeResponsesRequestServiceTier` 相关的内部逻辑。

参数:
- `req` (`*apicompat.ResponsesRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- 无返回值。

### `func normalizeResponsesBodyServiceTier(body []byte) ([]byte, string, error)`

- 定义位置: [backend/internal/service/openai_gateway_chat_completions.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_chat_completions.go:319)
- 作用: 处理 `normalizeResponsesBodyServiceTier` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`
- `string`
- `error`

### `func normalizedOpenAIServiceTierValue(raw string) string`

- 定义位置: [backend/internal/service/openai_gateway_chat_completions.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_chat_completions.go:339)
- 作用: 处理 `normalizedOpenAIServiceTierValue` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `string`

### `func writeChatCompletionsError(c *gin.Context, statusCode int, errType, message string)`

- 定义位置: [backend/internal/service/openai_gateway_chat_completions.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_chat_completions.go:712)
- 作用: writeChatCompletionsError writes an error response in OpenAI Chat Completions format.
- 源码注释: writeChatCompletionsError writes an error response in OpenAI Chat Completions format.

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `errType` (`string`): 参数 `errType`，类型 `string`，具体语义需要结合调用上下文。
- `message` (`string`): 错误信息、提示语或日志文本。
返回值:
- 无返回值。

## backend/internal/service/openai_gateway_chat_completions_raw.go

### `func ensureOpenAIChatStreamUsage(body []byte) ([]byte, error)`

- 定义位置: [backend/internal/service/openai_gateway_chat_completions_raw.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_chat_completions_raw.go:327)
- 作用: ensureOpenAIChatStreamUsage 确保 raw Chat Completions 流式请求会让上游返回 usage。 usage 也会继续向下游透传，支持级联代理和下游计费系统。
- 源码注释: ensureOpenAIChatStreamUsage 确保 raw Chat Completions 流式请求会让上游返回 usage。 usage 也会继续向下游透传，支持级联代理和下游计费系统。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`
- `error`

### `func isOpenAIChatUsageOnlyStreamChunk(payload string) bool`

- 定义位置: [backend/internal/service/openai_gateway_chat_completions_raw.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_chat_completions_raw.go:335)
- 作用: 处理 `isOpenAIChatUsageOnlyStreamChunk` 相关的内部逻辑。

参数:
- `payload` (`string`): 参数 `payload`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func extractCCStreamUsage(payload string) *OpenAIUsage`

- 定义位置: [backend/internal/service/openai_gateway_chat_completions_raw.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_chat_completions_raw.go:349)
- 作用: extractCCStreamUsage 从单个 CC 流式 chunk 的 payload 中提取 usage 字段。 CC 协议中 usage 仅出现在末尾 chunk（且仅当 include_usage 生效时）， 但上游可能在多个 chunk 中重复——总是用最新值。
- 源码注释: extractCCStreamUsage 从单个 CC 流式 chunk 的 payload 中提取 usage 字段。 CC 协议中 usage 仅出现在末尾 chunk（且仅当 include_usage 生效时）， 但上游可能在多个 chunk 中重复——总是用最新值。

参数:
- `payload` (`string`): 参数 `payload`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*OpenAIUsage`

### `func buildOpenAIChatCompletionsURL(base string) string`

- 定义位置: [backend/internal/service/openai_gateway_chat_completions_raw.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_chat_completions_raw.go:428)
- 作用: buildOpenAIChatCompletionsURL 拼接上游 Chat Completions 端点 URL。 - base 已是 /chat/completions：原样返回 - base 以 /v1 结尾：追加 /chat/completions - 其他情况：追加 /v1/chat/completions 与 buildOpenAIResponsesURL 是姐妹函数。
- 源码注释: buildOpenAIChatCompletionsURL 拼接上游 Chat Completions 端点 URL。 - base 已是 /chat/completions：原样返回 - base 以 /v1 结尾：追加 /chat/completions - 其他情况：追加 /v1/chat/completions 与 buildOpenAIResponsesURL 是姐妹函数。

参数:
- `base` (`string`): 参数 `base`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/openai_gateway_messages.go

### `func ensureCodexOAuthInstructionsField(reqBody map[string]any)`

- 定义位置: [backend/internal/service/openai_gateway_messages.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_messages.go:398)
- 作用: 处理 `ensureCodexOAuthInstructionsField` 相关的内部逻辑。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func isOpenAICompatResponsesTerminalEvent(eventType string) bool`

- 定义位置: [backend/internal/service/openai_gateway_messages.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_messages.go:470)
- 作用: 处理 `isOpenAICompatResponsesTerminalEvent` 相关的内部逻辑。

参数:
- `eventType` (`string`): 参数 `eventType`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func isOpenAICompatDoneSentinelLine(line string) bool`

- 定义位置: [backend/internal/service/openai_gateway_messages.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_messages.go:479)
- 作用: 处理 `isOpenAICompatDoneSentinelLine` 相关的内部逻辑。

参数:
- `line` (`string`): 参数 `line`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func writeAnthropicError(c *gin.Context, statusCode int, errType, message string)`

- 定义位置: [backend/internal/service/openai_gateway_messages.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_messages.go:944)
- 作用: writeAnthropicError writes an error response in Anthropic Messages API format.
- 源码注释: writeAnthropicError writes an error response in Anthropic Messages API format.

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `errType` (`string`): 参数 `errType`，类型 `string`，具体语义需要结合调用上下文。
- `message` (`string`): 错误信息、提示语或日志文本。
返回值:
- 无返回值。

### `func copyOpenAIUsageFromResponsesUsage(usage *apicompat.ResponsesUsage) OpenAIUsage`

- 定义位置: [backend/internal/service/openai_gateway_messages.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_messages.go:954)
- 作用: 处理 `copyOpenAIUsageFromResponsesUsage` 相关的内部逻辑。

参数:
- `usage` (`*apicompat.ResponsesUsage`): 参数 `usage`，类型 `*apicompat.ResponsesUsage`，具体语义需要结合调用上下文。
返回值:
- `OpenAIUsage`

## backend/internal/service/openai_gateway_service.go

### `func newAccountWriteThrottle(minInterval time.Duration) *accountWriteThrottle`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:276)
- 作用: 处理 `newAccountWriteThrottle` 相关的内部逻辑。

参数:
- `minInterval` (`time.Duration`): 参数 `minInterval`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `*accountWriteThrottle`

### `func NewOpenAIGatewayService(accountRepo AccountRepository, usageLogRepo UsageLogRepository, usageBillingRepo UsageBillingRepository, userRepo UserRepository, userSubRepo UserSubscriptionRepository, userGroupRateRepo UserGroupRateRepository, cache GatewayCache, cfg *config.Config, schedulerSnapshot *SchedulerSnapshotService, concurrencyService *ConcurrencyService, billingService *BillingService, rateLimitService *RateLimitService, billingCacheService *BillingCacheService, httpUpstream HTTPUpstream, deferredService *DeferredService, openAITokenProvider *OpenAITokenProvider, resolver *ModelPricingResolver, channelService *ChannelService, balanceNotifyService *BalanceNotifyService, settingService *SettingService) *OpenAIGatewayService`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:359)
- 作用: NewOpenAIGatewayService creates a new OpenAIGatewayService
- 源码注释: NewOpenAIGatewayService creates a new OpenAIGatewayService

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `usageLogRepo` (`UsageLogRepository`): 参数 `usageLogRepo`，类型 `UsageLogRepository`，具体语义需要结合调用上下文。
- `usageBillingRepo` (`UsageBillingRepository`): 参数 `usageBillingRepo`，类型 `UsageBillingRepository`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `userSubRepo` (`UserSubscriptionRepository`): 参数 `userSubRepo`，类型 `UserSubscriptionRepository`，具体语义需要结合调用上下文。
- `userGroupRateRepo` (`UserGroupRateRepository`): 参数 `userGroupRateRepo`，类型 `UserGroupRateRepository`，具体语义需要结合调用上下文。
- `cache` (`GatewayCache`): 参数 `cache`，类型 `GatewayCache`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `schedulerSnapshot` (`*SchedulerSnapshotService`): 参数 `schedulerSnapshot`，类型 `*SchedulerSnapshotService`，具体语义需要结合调用上下文。
- `concurrencyService` (`*ConcurrencyService`): 参数 `concurrencyService`，类型 `*ConcurrencyService`，具体语义需要结合调用上下文。
- `billingService` (`*BillingService`): 参数 `billingService`，类型 `*BillingService`，具体语义需要结合调用上下文。
- `rateLimitService` (`*RateLimitService`): 参数 `rateLimitService`，类型 `*RateLimitService`，具体语义需要结合调用上下文。
- `billingCacheService` (`*BillingCacheService`): 参数 `billingCacheService`，类型 `*BillingCacheService`，具体语义需要结合调用上下文。
- `httpUpstream` (`HTTPUpstream`): 参数 `httpUpstream`，类型 `HTTPUpstream`，具体语义需要结合调用上下文。
- `deferredService` (`*DeferredService`): 参数 `deferredService`，类型 `*DeferredService`，具体语义需要结合调用上下文。
- `openAITokenProvider` (`*OpenAITokenProvider`): 参数 `openAITokenProvider`，类型 `*OpenAITokenProvider`，具体语义需要结合调用上下文。
- `resolver` (`*ModelPricingResolver`): 参数 `resolver`，类型 `*ModelPricingResolver`，具体语义需要结合调用上下文。
- `channelService` (`*ChannelService`): 参数 `channelService`，类型 `*ChannelService`，具体语义需要结合调用上下文。
- `balanceNotifyService` (`*BalanceNotifyService`): 参数 `balanceNotifyService`，类型 `*BalanceNotifyService`，具体语义需要结合调用上下文。
- `settingService` (`*SettingService`): 参数 `settingService`，类型 `*SettingService`，具体语义需要结合调用上下文。
返回值:
- `*OpenAIGatewayService`

### `func classifyOpenAIWSReconnectReason(err error) (string, bool)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:574)
- 作用: 处理 `classifyOpenAIWSReconnectReason` 相关的内部逻辑。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `string`
- `bool`

### `func resolveOpenAIWSFallbackErrorResponse(err error) (statusCode int, errType string, clientMessage string, upstreamMessage string, ok bool)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:620)
- 作用: 处理 `resolveOpenAIWSFallbackErrorResponse` 相关的内部逻辑。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `statusCode int`
- `errType string`
- `clientMessage string`
- `upstreamMessage string`
- `ok bool`

### `func SnapshotOpenAICompatibilityFallbackMetrics() OpenAICompatibilityFallbackMetricsSnapshot`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:857)
- 作用: 处理 `SnapshotOpenAICompatibilityFallbackMetrics` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `OpenAICompatibilityFallbackMetricsSnapshot`

### `func getAPIKeyIDFromContext(c *gin.Context) int64`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:887)
- 作用: 处理 `getAPIKeyIDFromContext` 相关的内部逻辑。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
返回值:
- `int64`

### `func isolateOpenAISessionID(apiKeyID int64, raw string) string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:905)
- 作用: isolateOpenAISessionID 将 apiKeyID 混入 session 标识符， 确保不同 API Key 的用户即使使用相同的原始 session_id/conversation_id， 到达上游的标识符也不同，防止跨用户会话碰撞。
- 源码注释: isolateOpenAISessionID 将 apiKeyID 混入 session 标识符， 确保不同 API Key 的用户即使使用相同的原始 session_id/conversation_id， 到达上游的标识符也不同，防止跨用户会话碰撞。

参数:
- `apiKeyID` (`int64`): 目标 API Key 的 ID。
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `string`

### `func logCodexCLIOnlyDetection(ctx context.Context, c *gin.Context, account *Account, apiKeyID int64, result CodexClientRestrictionDetectionResult, body []byte)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:916)
- 作用: 处理 `logCodexCLIOnlyDetection` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `apiKeyID` (`int64`): 目标 API Key 的 ID。
- `result` (`CodexClientRestrictionDetectionResult`): 参数 `result`，类型 `CodexClientRestrictionDetectionResult`，具体语义需要结合调用上下文。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- 无返回值。

### `func appendCodexCLIOnlyRejectedRequestFields(fields []zap.Field, c *gin.Context, body []byte) []zap.Field`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:947)
- 作用: 处理 `appendCodexCLIOnlyRejectedRequestFields` 相关的内部逻辑。

参数:
- `fields` (`[]zap.Field`): 参数 `fields`，类型 `[]zap.Field`，具体语义需要结合调用上下文。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]zap.Field`

### `func snapshotCodexCLIOnlyHeaders(header http.Header) map[string]string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:980)
- 作用: 处理 `snapshotCodexCLIOnlyHeaders` 相关的内部逻辑。

参数:
- `header` (`http.Header`): 参数 `header`，类型 `http.Header`，具体语义需要结合调用上下文。
返回值:
- `map[string]string`

### `func hashSensitiveValueForLog(raw string) string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:995)
- 作用: 处理 `hashSensitiveValueForLog` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `string`

### `func logOpenAIInstructionsRequiredDebug(ctx context.Context, c *gin.Context, account *Account, upstreamStatusCode int, upstreamMsg string, requestBody []byte, upstreamBody []byte)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1004)
- 作用: 处理 `logOpenAIInstructionsRequiredDebug` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `upstreamStatusCode` (`int`): 参数 `upstreamStatusCode`，类型 `int`，具体语义需要结合调用上下文。
- `upstreamMsg` (`string`): 参数 `upstreamMsg`，类型 `string`，具体语义需要结合调用上下文。
- `requestBody` (`[]byte`): 字节数据 `requestBody`，通常是原始报文、二进制内容或序列化结果。
- `upstreamBody` (`[]byte`): 字节数据 `upstreamBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- 无返回值。

### `func isOpenAIInstructionsRequiredError(upstreamStatusCode int, upstreamMsg string, upstreamBody []byte) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1049)
- 作用: 处理 `isOpenAIInstructionsRequiredError` 相关的内部逻辑。

参数:
- `upstreamStatusCode` (`int`): 参数 `upstreamStatusCode`，类型 `int`，具体语义需要结合调用上下文。
- `upstreamMsg` (`string`): 参数 `upstreamMsg`，类型 `string`，具体语义需要结合调用上下文。
- `upstreamBody` (`[]byte`): 字节数据 `upstreamBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `bool`

### `func isOpenAITransientProcessingError(upstreamStatusCode int, upstreamMsg string, upstreamBody []byte) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1103)
- 作用: 处理 `isOpenAITransientProcessingError` 相关的内部逻辑。

参数:
- `upstreamStatusCode` (`int`): 参数 `upstreamStatusCode`，类型 `int`，具体语义需要结合调用上下文。
- `upstreamMsg` (`string`): 参数 `upstreamMsg`，类型 `string`，具体语义需要结合调用上下文。
- `upstreamBody` (`[]byte`): 字节数据 `upstreamBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `bool`

### `func explicitOpenAISessionID(c *gin.Context, body []byte) string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1149)
- 作用: 处理 `explicitOpenAISessionID` 相关的内部逻辑。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `string`

### `func resolveOpenAIUpstreamOriginator(c *gin.Context, isOfficialClient bool) string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1222)
- 作用: 处理 `resolveOpenAIUpstreamOriginator` 相关的内部逻辑。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `isOfficialClient` (`bool`): 布尔控制参数 `isOfficialClient`，用于开关或条件判断。
返回值:
- `string`

### `func noAvailableOpenAISelectionError(requestedModel string, compactBlocked bool) error`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1264)
- 作用: noAvailableOpenAISelectionError builds the standard "no account available" error while preserving the compact-specific error when applicable.
- 源码注释: noAvailableOpenAISelectionError builds the standard "no account available" error while preserving the compact-specific error when applicable.

参数:
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `compactBlocked` (`bool`): 参数 `compactBlocked`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func openAICompactSupportTier(account *Account) int`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1276)
- 作用: openAICompactSupportTier classifies an OpenAI account by compact capability. 0 = explicitly unsupported, 1 = unknown / not yet probed, 2 = explicitly supported.
- 源码注释: openAICompactSupportTier classifies an OpenAI account by compact capability. 0 = explicitly unsupported, 1 = unknown / not yet probed, 2 = explicitly supported.

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `int`

### `func isOpenAIAccountEligibleForRequest(account *Account, requestedModel string, requireCompact bool) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1292)
- 作用: isOpenAIAccountEligibleForRequest centralises the schedulable / OpenAI / model / compact-support checks used during account selection.
- 源码注释: isOpenAIAccountEligibleForRequest centralises the schedulable / OpenAI / model / compact-support checks used during account selection.

参数:
- `account` (`*Account`): 账号对象。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `requireCompact` (`bool`): 参数 `requireCompact`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func prioritizeOpenAICompactAccounts(accounts []*Account) []*Account`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1308)
- 作用: prioritizeOpenAICompactAccounts re-orders a slice so that accounts with known compact support are tried first, followed by unknown, then explicitly unsupported. The relative order within each tier is preserved.
- 源码注释: prioritizeOpenAICompactAccounts re-orders a slice so that accounts with known compact support are tried first, followed by unknown, then explicitly unsupported. The relative order within each tier is preserved.

参数:
- `accounts` (`[]*Account`): 账号对象集合。
返回值:
- `[]*Account`

### `func resolveOpenAIAccountUpstreamModelForRequest(account *Account, requestedModel string, requireCompact bool) string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1335)
- 作用: resolveOpenAIAccountUpstreamModelForRequest resolves the upstream model that would be sent for a given request, honouring compact-only mappings when the caller is on the /responses/compact path.
- 源码注释: resolveOpenAIAccountUpstreamModelForRequest resolves the upstream model that would be sent for a given request, honouring compact-only mappings when the caller is on the /responses/compact path.

参数:
- `account` (`*Account`): 账号对象。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `requireCompact` (`bool`): 参数 `requireCompact`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func logOpenAIPassthroughInstructionsRejected(ctx context.Context, c *gin.Context, account *Account, reqModel string, rejectReason string, body []byte)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:3074)
- 作用: 处理 `logOpenAIPassthroughInstructionsRejected` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `reqModel` (`string`): 参数 `reqModel`，类型 `string`，具体语义需要结合调用上下文。
- `rejectReason` (`string`): 参数 `rejectReason`，类型 `string`，具体语义需要结合调用上下文。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- 无返回值。

### `func shouldFailoverOpenAIPassthroughResponse(statusCode int) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:3216)
- 作用: 处理 `shouldFailoverOpenAIPassthroughResponse` 相关的内部逻辑。

参数:
- `statusCode` (`int`): HTTP 状态码或上游错误码。
返回值:
- `bool`

### `func isOpenAIPassthroughAllowedRequestHeader(lowerKey string, allowTimeoutHeaders bool) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:3321)
- 作用: 处理 `isOpenAIPassthroughAllowedRequestHeader` 相关的内部逻辑。

参数:
- `lowerKey` (`string`): 参数 `lowerKey`，类型 `string`，具体语义需要结合调用上下文。
- `allowTimeoutHeaders` (`bool`): 参数 `allowTimeoutHeaders`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func isOpenAIPassthroughTimeoutHeader(lowerKey string) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:3331)
- 作用: 处理 `isOpenAIPassthroughTimeoutHeader` 相关的内部逻辑。

参数:
- `lowerKey` (`string`): 参数 `lowerKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func collectOpenAIPassthroughTimeoutHeaders(h http.Header) []string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:3344)
- 作用: 处理 `collectOpenAIPassthroughTimeoutHeaders` 相关的内部逻辑。

参数:
- `h` (`http.Header`): 参数 `h`，类型 `http.Header`，具体语义需要结合调用上下文。
返回值:
- `[]string`

### `func openAIStreamClientOutputStarted(c *gin.Context, localStarted bool) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:3375)
- 作用: 处理 `openAIStreamClientOutputStarted` 相关的内部逻辑。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `localStarted` (`bool`): 参数 `localStarted`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func openAIStreamEventIsPreamble(eventType string) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:3382)
- 作用: 处理 `openAIStreamEventIsPreamble` 相关的内部逻辑。

参数:
- `eventType` (`string`): 参数 `eventType`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func openAIStreamDataStartsClientOutput(data, eventType string) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:3391)
- 作用: 处理 `openAIStreamDataStartsClientOutput` 相关的内部逻辑。

参数:
- `data` (`string`): 待处理的数据载荷。
- `eventType` (`string`): 参数 `eventType`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func openAIStreamFailedEventShouldFailover(payload []byte, message string) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:3402)
- 作用: 处理 `openAIStreamFailedEventShouldFailover` 相关的内部逻辑。

参数:
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
- `message` (`string`): 错误信息、提示语或日志文本。
返回值:
- `bool`

### `func writeOpenAIPassthroughResponseHeaders(dst http.Header, src http.Header, filter *responseheaders.CompiledHeaderFilter)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:3767)
- 作用: 处理 `writeOpenAIPassthroughResponseHeaders` 相关的内部逻辑。

参数:
- `dst` (`http.Header`): 参数 `dst`，类型 `http.Header`，具体语义需要结合调用上下文。
- `src` (`http.Header`): 参数 `src`，类型 `http.Header`，具体语义需要结合调用上下文。
- `filter` (`*responseheaders.CompiledHeaderFilter`): 筛选条件。
返回值:
- 无返回值。

### `func extractOpenAISSEDataLine(line string) (string, bool)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:4567)
- 作用: extractOpenAISSEDataLine 低开销提取 SSE `data:` 行内容。 兼容 `data: xxx` 与 `data:xxx` 两种格式。
- 源码注释: extractOpenAISSEDataLine 低开销提取 SSE `data:` 行内容。 兼容 `data: xxx` 与 `data:xxx` 两种格式。

参数:
- `line` (`string`): 参数 `line`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `bool`

### `func extractOpenAISSEEventLine(line string) (string, bool)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:4581)
- 作用: 处理 `extractOpenAISSEEventLine` 相关的内部逻辑。

参数:
- `line` (`string`): 参数 `line`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `bool`

### `func openAICompatPayloadWithEventType(payload, eventType string) string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:4636)
- 作用: 处理 `openAICompatPayloadWithEventType` 相关的内部逻辑。

参数:
- `payload` (`string`): 参数 `payload`，类型 `string`，具体语义需要结合调用上下文。
- `eventType` (`string`): 参数 `eventType`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func extractOpenAIUsageFromJSONBytes(body []byte) (OpenAIUsage, bool)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:4718)
- 作用: 处理 `extractOpenAIUsageFromJSONBytes` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `OpenAIUsage`
- `bool`

### `func isEventStreamResponse(header http.Header) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:4790)
- 作用: 处理 `isEventStreamResponse` 相关的内部逻辑。

参数:
- `header` (`http.Header`): 参数 `header`，类型 `http.Header`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func extractOpenAISSETerminalEvent(body string) (string, []byte, bool)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:4854)
- 作用: 处理 `extractOpenAISSETerminalEvent` 相关的内部逻辑。

参数:
- `body` (`string`): 原始请求体或响应体字节内容。
返回值:
- `string`
- `[]byte`
- `bool`

### `func extractOpenAISSEErrorMessage(payload []byte) string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:4874)
- 作用: 处理 `extractOpenAISSEErrorMessage` 相关的内部逻辑。

参数:
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `string`

### `func extractCodexFinalResponse(body string) ([]byte, bool)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:4903)
- 作用: 处理 `extractCodexFinalResponse` 相关的内部逻辑。

参数:
- `body` (`string`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`
- `bool`

### `func reconstructResponseOutputFromSSE(bodyText string) ([]byte, bool)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:4925)
- 作用: reconstructResponseOutputFromSSE scans raw SSE body text for delta events and returns a JSON-encoded output array reconstructed from accumulated deltas. Returns (nil, false) if no content was found in deltas.
- 源码注释: reconstructResponseOutputFromSSE scans raw SSE body text for delta events and returns a JSON-encoded output array reconstructed from accumulated deltas. Returns (nil, false) if no content was found in deltas.

参数:
- `bodyText` (`string`): 参数 `bodyText`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `bool`

### `func extractImageGenerationOutputFromSSEData(data []byte, seen map[string]struct{}) (json.RawMessage, bool)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:4961)
- 作用: 处理 `extractImageGenerationOutputFromSSEData` 相关的内部逻辑。

参数:
- `data` (`[]byte`): 待处理的数据载荷。
- `seen` (`map[string]struct{}`): 参数 `seen`，类型 `map[string]struct{}`，具体语义需要结合调用上下文。
返回值:
- `json.RawMessage`
- `bool`

### `func buildOpenAIResponsesURL(base string) string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5030)
- 作用: buildOpenAIResponsesURL 组装 OpenAI Responses 端点。 - base 以 /v1 结尾：追加 /responses - base 已是 /responses：原样返回 - 其他情况：追加 /v1/responses
- 源码注释: buildOpenAIResponsesURL 组装 OpenAI Responses 端点。 - base 以 /v1 结尾：追加 /responses - base 已是 /responses：原样返回 - 其他情况：追加 /v1/responses

参数:
- `base` (`string`): 参数 `base`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func trimOpenAIEncryptedReasoningItems(reqBody map[string]any) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5041)
- 作用: 处理 `trimOpenAIEncryptedReasoningItems` 相关的内部逻辑。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func sanitizeEncryptedReasoningInputItem(item any) (next any, changed bool, keep bool)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5121)
- 作用: 处理 `sanitizeEncryptedReasoningInputItem` 相关的内部逻辑。

参数:
- `item` (`any`): 参数 `item`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- `next any`
- `changed bool`
- `keep bool`

### `func IsOpenAIResponsesCompactPathForTest(c *gin.Context) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5144)
- 作用: 判断 `OpenAIResponsesCompactPathForTest` 条件是否成立。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
返回值:
- `bool`

### `func OpenAICompactSessionSeedKeyForTest() string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5148)
- 作用: 处理 `OpenAICompactSessionSeedKeyForTest` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `string`

### `func NormalizeOpenAICompactRequestBodyForTest(body []byte) ([]byte, bool, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5152)
- 作用: 规范化 `OpenAICompactRequestBodyForTest` 的输入或内部表示。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`
- `bool`
- `error`

### `func isOpenAIResponsesCompactPath(c *gin.Context) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5156)
- 作用: 处理 `isOpenAIResponsesCompactPath` 相关的内部逻辑。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
返回值:
- `bool`

### `func normalizeOpenAICompactRequestBody(body []byte) ([]byte, bool, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5161)
- 作用: 处理 `normalizeOpenAICompactRequestBody` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`
- `bool`
- `error`

### `func resolveOpenAICompactSessionID(c *gin.Context) string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5196)
- 作用: 处理 `resolveOpenAICompactSessionID` 相关的内部逻辑。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
返回值:
- `string`

### `func openAIResponsesRequestPathSuffix(c *gin.Context) string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5213)
- 作用: 处理 `openAIResponsesRequestPathSuffix` 相关的内部逻辑。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
返回值:
- `string`

### `func appendOpenAIResponsesRequestPathSuffix(baseURL, suffix string) string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5235)
- 作用: 处理 `appendOpenAIResponsesRequestPathSuffix` 相关的内部逻辑。

参数:
- `baseURL` (`string`): 参数 `baseURL`，类型 `string`，具体语义需要结合调用上下文。
- `suffix` (`string`): 参数 `suffix`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func isUsagePricingUnavailableError(err error) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5524)
- 作用: 处理 `isUsagePricingUnavailableError` 相关的内部逻辑。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func ParseCodexRateLimitHeaders(headers http.Header) *OpenAICodexUsageSnapshot`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5610)
- 作用: ParseCodexRateLimitHeaders extracts Codex usage limits from response headers. Exported for use in ratelimit_service when handling OpenAI 429 responses.
- 源码注释: ParseCodexRateLimitHeaders extracts Codex usage limits from response headers. Exported for use in ratelimit_service when handling OpenAI 429 responses.

参数:
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
返回值:
- `*OpenAICodexUsageSnapshot`

### `func codexSnapshotBaseTime(snapshot *OpenAICodexUsageSnapshot, fallback time.Time) time.Time`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5676)
- 作用: 处理 `codexSnapshotBaseTime` 相关的内部逻辑。

参数:
- `snapshot` (`*OpenAICodexUsageSnapshot`): 参数 `snapshot`，类型 `*OpenAICodexUsageSnapshot`，具体语义需要结合调用上下文。
- `fallback` (`time.Time`): 时间参数 `fallback`。
返回值:
- `time.Time`

### `func codexResetAtRFC3339(base time.Time, resetAfterSeconds *int) *string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5690)
- 作用: 处理 `codexResetAtRFC3339` 相关的内部逻辑。

参数:
- `base` (`time.Time`): 时间参数 `base`。
- `resetAfterSeconds` (`*int`): 参数 `resetAfterSeconds`，类型 `*int`，具体语义需要结合调用上下文。
返回值:
- `*string`

### `func buildCodexUsageExtraUpdates(snapshot *OpenAICodexUsageSnapshot, fallbackNow time.Time) map[string]any`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5702)
- 作用: 处理 `buildCodexUsageExtraUpdates` 相关的内部逻辑。

参数:
- `snapshot` (`*OpenAICodexUsageSnapshot`): 参数 `snapshot`，类型 `*OpenAICodexUsageSnapshot`，具体语义需要结合调用上下文。
- `fallbackNow` (`time.Time`): 时间参数 `fallbackNow`。
返回值:
- `map[string]any`

### `func getOpenAIReasoningEffortFromReqBody(reqBody map[string]any) (value string, present bool)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5799)
- 作用: 处理 `getOpenAIReasoningEffortFromReqBody` 相关的内部逻辑。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `value string`
- `present bool`

### `func deriveOpenAIReasoningEffortFromModel(model string) string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5819)
- 作用: 处理 `deriveOpenAIReasoningEffortFromModel` 相关的内部逻辑。

参数:
- `model` (`string`): 模型名称。
返回值:
- `string`

### `func extractOpenAIRequestMetaFromBody(body []byte) (model string, stream bool, promptCacheKey string)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5845)
- 作用: 处理 `extractOpenAIRequestMetaFromBody` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `model string`
- `stream bool`
- `promptCacheKey string`

### `func normalizeOpenAIPassthroughOAuthBody(body []byte, compact bool) ([]byte, bool, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5859)
- 作用: normalizeOpenAIPassthroughOAuthBody 将透传 OAuth 请求体收敛为旧链路关键行为： 1) 删除 ChatGPT internal API 不支持的顶层 Responses 参数 2) store=false 3) 非 compact 保持 stream=true；compact 强制 stream=false
- 源码注释: normalizeOpenAIPassthroughOAuthBody 将透传 OAuth 请求体收敛为旧链路关键行为： 1) 删除 ChatGPT internal API 不支持的顶层 Responses 参数 2) store=false 3) 非 compact 保持 stream=true；compact 强制 stream=false

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `compact` (`bool`): 参数 `compact`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `bool`
- `error`

### `func detectOpenAIPassthroughInstructionsRejectReason(reqModel string, body []byte) string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5918)
- 作用: 处理 `detectOpenAIPassthroughInstructionsRejectReason` 相关的内部逻辑。

参数:
- `reqModel` (`string`): 参数 `reqModel`，类型 `string`，具体语义需要结合调用上下文。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `string`

### `func extractOpenAIReasoningEffortFromBody(body []byte, requestedModel string) *string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5937)
- 作用: 处理 `extractOpenAIReasoningEffortFromBody` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `*string`

### `func extractOpenAIServiceTier(reqBody map[string]any) *string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5957)
- 作用: 处理 `extractOpenAIServiceTier` 相关的内部逻辑。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `*string`

### `func extractOpenAIServiceTierFromBody(body []byte) *string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5968)
- 作用: 处理 `extractOpenAIServiceTierFromBody` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `*string`

### `func normalizeOpenAIServiceTier(raw string) *string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5975)
- 作用: 处理 `normalizeOpenAIServiceTier` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `*string`

### `func evaluateOpenAIFastPolicyWithSettings(settings *OpenAIFastPolicySettings, account *Account, model, tier string) (action, errMsg string)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:6045)
- 作用: evaluateOpenAIFastPolicyWithSettings is the pure-function core extracted so long-lived sessions (e.g. WS) can prefetch settings once and avoid hitting the settingService on every frame. See WSSession entry and openAIFastPolicySettingsFromContext for the caching glue.
- 源码注释: evaluateOpenAIFastPolicyWithSettings is the pure-function core extracted so long-lived sessions (e.g. WS) can prefetch settings once and avoid hitting the settingService on every frame. See WSSession entry and openAIFastPolicySettingsFromContext for the caching glue.

参数:
- `settings` (`*OpenAIFastPolicySettings`): 参数 `settings`，类型 `*OpenAIFastPolicySettings`，具体语义需要结合调用上下文。
- `account` (`*Account`): 账号对象。
- `model` (`string`): 模型名称。
- `tier` (`string`): 参数 `tier`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `action string`
- `errMsg string`

### `func withOpenAIFastPolicyContext(ctx context.Context, settings *OpenAIFastPolicySettings) context.Context`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:6084)
- 作用: withOpenAIFastPolicyContext 将一份 settings 快照绑定到 context，供该 ctx 衍生 goroutine 中的 evaluateOpenAIFastPolicy 复用。
- 源码注释: withOpenAIFastPolicyContext 将一份 settings 快照绑定到 context，供该 ctx 衍生 goroutine 中的 evaluateOpenAIFastPolicy 复用。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `settings` (`*OpenAIFastPolicySettings`): 参数 `settings`，类型 `*OpenAIFastPolicySettings`，具体语义需要结合调用上下文。
返回值:
- `context.Context`

### `func openAIFastPolicySettingsFromContext(ctx context.Context) *OpenAIFastPolicySettings`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:6091)
- 作用: 处理 `openAIFastPolicySettingsFromContext` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*OpenAIFastPolicySettings`

### `func writeOpenAIFastPolicyBlockedResponse(c *gin.Context, err *OpenAIFastBlockedError)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:6153)
- 作用: writeOpenAIFastPolicyBlockedResponse writes a 403 JSON response for a request blocked by the OpenAI fast policy.
- 源码注释: writeOpenAIFastPolicyBlockedResponse writes a 403 JSON response for a request blocked by the OpenAI fast policy.

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `err` (`*OpenAIFastBlockedError`): 参数 `err`，类型 `*OpenAIFastBlockedError`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func newOpenAIFastPolicyWSEventID() string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:6244)
- 作用: newOpenAIFastPolicyWSEventID returns a Realtime-style event_id for a server-emitted error event. Matches the loose "evt_<rand>" convention used by upstream Realtime servers; the exact value is not load-bearing and is only required for client-side log correlation. We reuse the existing google/uuid dependency rather than pulling a new one.
- 源码注释: newOpenAIFastPolicyWSEventID returns a Realtime-style event_id for a server-emitted error event. Matches the loose "evt_<rand>" convention used by upstream Realtime servers; the exact value is not load-bearing and is only required for client-side log correlation. We reuse the existing google/uuid dependency rather than pulling a new one.

参数:
- 无参数。
返回值:
- `string`

### `func buildOpenAIFastPolicyBlockedWSEvent(err *OpenAIFastBlockedError) []byte`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:6274)
- 作用: buildOpenAIFastPolicyBlockedWSEvent renders an OpenAI Realtime/Responses style "error" event payload for a request blocked by the OpenAI fast policy. The shape mirrors Realtime error events as observed in upstream traces and per the spec's server "error" event: { "event_id": "evt_<random>", "type": "error", "error": { "type": "invalid_request_error", "code": "policy_violation", "message": "..." } } event_id lets clients correlate the rejection in their logs; "code" gives programmatic clients a stable identifier (HTTP-side equivalent is the 403 permission_error JSON body).
- 源码注释: buildOpenAIFastPolicyBlockedWSEvent renders an OpenAI Realtime/Responses style "error" event payload for a request blocked by the OpenAI fast policy. The shape mirrors Realtime error events as observed in upstream traces and per the spec's server "error" event: { "event_id": "evt_<random>", "type": "error", "error": { "type": "invalid_request_error", "code": "policy_violation", "message": "..." } } event_id lets clients correlate the rejection in their logs; "code" gives programmatic clients a stable identifier (HTTP-side equivalent is the 403 permission_error JSON body).

参数:
- `err` (`*OpenAIFastBlockedError`): 参数 `err`，类型 `*OpenAIFastBlockedError`，具体语义需要结合调用上下文。
返回值:
- `[]byte`

### `func sanitizeEmptyBase64InputImagesInOpenAIBody(body []byte) ([]byte, bool, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:6296)
- 作用: 处理 `sanitizeEmptyBase64InputImagesInOpenAIBody` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`
- `bool`
- `error`

### `func sanitizeEmptyBase64InputImagesInOpenAIRequestBodyMap(reqBody map[string]any) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:6315)
- 作用: 处理 `sanitizeEmptyBase64InputImagesInOpenAIRequestBodyMap` 相关的内部逻辑。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func sanitizeEmptyBase64InputImagesInOpenAIInput(input any) (any, bool)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:6331)
- 作用: 处理 `sanitizeEmptyBase64InputImagesInOpenAIInput` 相关的内部逻辑。

参数:
- `input` (`any`): 参数 `input`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- `any`
- `bool`

### `func shouldDropEmptyBase64InputImagePart(part any) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:6384)
- 作用: 处理 `shouldDropEmptyBase64InputImagePart` 相关的内部逻辑。

参数:
- `part` (`any`): 参数 `part`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func isEmptyBase64DataURI(raw string) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:6397)
- 作用: 处理 `isEmptyBase64DataURI` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `bool`

### `func getOpenAIRequestBodyMap(c *gin.Context, body []byte) (map[string]any, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:6413)
- 作用: 处理 `getOpenAIRequestBodyMap` 相关的内部逻辑。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `map[string]any`
- `error`

### `func extractOpenAIReasoningEffort(reqBody map[string]any, requestedModel string) *string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:6432)
- 作用: 处理 `extractOpenAIReasoningEffort` 相关的内部逻辑。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `*string`

### `func normalizeOpenAIReasoningEffort(raw string) string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:6447)
- 作用: 处理 `normalizeOpenAIReasoningEffort` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `string`

## backend/internal/service/openai_images.go

### `func parseOpenAIImagesJSONRequest(body []byte, req *OpenAIImagesRequest) error`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:226)
- 作用: 处理 `parseOpenAIImagesJSONRequest` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `req` (`*OpenAIImagesRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `error`

### `func parseOpenAIImagesMultipartRequest(body []byte, contentType string, req *OpenAIImagesRequest) error`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:309)
- 作用: 处理 `parseOpenAIImagesMultipartRequest` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `contentType` (`string`): 参数 `contentType`，类型 `string`，具体语义需要结合调用上下文。
- `req` (`*OpenAIImagesRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `error`

### `func parseOpenAIImageDimensions(_ textproto.MIMEHeader) (int, int)`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:439)
- 作用: 处理 `parseOpenAIImageDimensions` 相关的内部逻辑。

参数:
- `_` (`textproto.MIMEHeader`): 参数 `_`，类型 `textproto.MIMEHeader`，具体语义需要结合调用上下文。
返回值:
- `int`
- `int`

### `func applyOpenAIImagesDefaults(req *OpenAIImagesRequest)`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:443)
- 作用: 处理 `applyOpenAIImagesDefaults` 相关的内部逻辑。

参数:
- `req` (`*OpenAIImagesRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- 无返回值。

### `func isOpenAIImageGenerationModel(model string) bool`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:457)
- 作用: 处理 `isOpenAIImageGenerationModel` 相关的内部逻辑。

参数:
- `model` (`string`): 模型名称。
返回值:
- `bool`

### `func validateOpenAIImagesModel(model string) error`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:461)
- 作用: 处理 `validateOpenAIImagesModel` 相关的内部逻辑。

参数:
- `model` (`string`): 模型名称。
返回值:
- `error`

### `func normalizeOpenAIImagesEndpointPath(path string) string`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:472)
- 作用: 处理 `normalizeOpenAIImagesEndpointPath` 相关的内部逻辑。

参数:
- `path` (`string`): 参数 `path`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func classifyOpenAIImagesCapability(req *OpenAIImagesRequest) OpenAIImagesCapability`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:484)
- 作用: 处理 `classifyOpenAIImagesCapability` 相关的内部逻辑。

参数:
- `req` (`*OpenAIImagesRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `OpenAIImagesCapability`

### `func hasOpenAINativeImageOptions(exists func(path string) bool) bool`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:507)
- 作用: 处理 `hasOpenAINativeImageOptions` 相关的内部逻辑。

参数:
- `exists` (`func(path string) bool`): 参数 `exists`，类型 `func(path string) bool`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func isOpenAINativeImageOption(name string) bool`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:525)
- 作用: 处理 `isOpenAINativeImageOption` 相关的内部逻辑。

参数:
- `name` (`string`): 名称字段或展示名称。
返回值:
- `bool`

### `func normalizeOpenAIImageSizeTier(size string) string`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:534)
- 作用: 处理 `normalizeOpenAIImageSizeTier` 相关的内部逻辑。

参数:
- `size` (`string`): 参数 `size`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func parseOpenAIImageSizeDimensions(size string) (int, int, bool)`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:558)
- 作用: 处理 `parseOpenAIImageSizeDimensions` 相关的内部逻辑。

参数:
- `size` (`string`): 参数 `size`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `int`
- `int`
- `bool`

### `func classifyUnknownOpenAIImageSizeTier(width int, height int) string`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:578)
- 作用: 处理 `classifyUnknownOpenAIImageSizeTier` 相关的内部逻辑。

参数:
- `width` (`int`): 参数 `width`，类型 `int`，具体语义需要结合调用上下文。
- `height` (`int`): 参数 `height`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func buildOpenAIImagesURL(base string, endpoint string) string`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:797)
- 作用: 处理 `buildOpenAIImagesURL` 相关的内部逻辑。

参数:
- `base` (`string`): 参数 `base`，类型 `string`，具体语义需要结合调用上下文。
- `endpoint` (`string`): 参数 `endpoint`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func rewriteOpenAIImagesModel(body []byte, contentType string, model string) ([]byte, string, error)`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:809)
- 作用: 处理 `rewriteOpenAIImagesModel` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `contentType` (`string`): 参数 `contentType`，类型 `string`，具体语义需要结合调用上下文。
- `model` (`string`): 模型名称。
返回值:
- `[]byte`
- `string`
- `error`

### `func rewriteOpenAIImagesMultipartModel(body []byte, contentType string, model string) ([]byte, string, error)`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:826)
- 作用: 处理 `rewriteOpenAIImagesMultipartModel` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `contentType` (`string`): 参数 `contentType`，类型 `string`，具体语义需要结合调用上下文。
- `model` (`string`): 模型名称。
返回值:
- `[]byte`
- `string`
- `error`

### `func cloneMultipartHeader(src textproto.MIMEHeader) textproto.MIMEHeader`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:885)
- 作用: 处理 `cloneMultipartHeader` 相关的内部逻辑。

参数:
- `src` (`textproto.MIMEHeader`): 参数 `src`，类型 `textproto.MIMEHeader`，具体语义需要结合调用上下文。
返回值:
- `textproto.MIMEHeader`

### `func extractOpenAIImagesBillableCountFromJSONBytes(body []byte) int`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:1132)
- 作用: 处理 `extractOpenAIImagesBillableCountFromJSONBytes` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `int`

### `func mergeOpenAIUsage(dst *OpenAIUsage, body []byte)`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:1155)
- 作用: 处理 `mergeOpenAIUsage` 相关的内部逻辑。

参数:
- `dst` (`*OpenAIUsage`): 参数 `dst`，类型 `*OpenAIUsage`，具体语义需要结合调用上下文。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- 无返回值。

### `func extractOpenAIImageCountFromJSONBytes(body []byte) int`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:1175)
- 作用: 处理 `extractOpenAIImageCountFromJSONBytes` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `int`

### `func collectOpenAIImagePointers(body []byte) []openAIImagePointerInfo`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:1187)
- 作用: 处理 `collectOpenAIImagePointers` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]openAIImagePointerInfo`

### `func openAIImagePointerMatches(body []byte) []string`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:1210)
- 作用: 处理 `openAIImagePointerMatches` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]string`

### `func mergeOpenAIImagePointerInfos(existing []openAIImagePointerInfo, next []openAIImagePointerInfo) []openAIImagePointerInfo`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:1239)
- 作用: 处理 `mergeOpenAIImagePointerInfos` 相关的内部逻辑。

参数:
- `existing` (`[]openAIImagePointerInfo`): 参数 `existing`，类型 `[]openAIImagePointerInfo`，具体语义需要结合调用上下文。
- `next` (`[]openAIImagePointerInfo`): 参数 `next`，类型 `[]openAIImagePointerInfo`，具体语义需要结合调用上下文。
返回值:
- `[]openAIImagePointerInfo`

### `func mergeOpenAIImagePointerInfo(existing, next openAIImagePointerInfo) openAIImagePointerInfo`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:1292)
- 作用: 处理 `mergeOpenAIImagePointerInfo` 相关的内部逻辑。

参数:
- `existing` (`openAIImagePointerInfo`): 参数 `existing`，类型 `openAIImagePointerInfo`，具体语义需要结合调用上下文。
- `next` (`openAIImagePointerInfo`): 参数 `next`，类型 `openAIImagePointerInfo`，具体语义需要结合调用上下文。
返回值:
- `openAIImagePointerInfo`

### `func resolveOpenAIImageBytes(ctx context.Context, client *req.Client, headers http.Header, conversationID string, pointer openAIImagePointerInfo) ([]byte, error)`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:1312)
- 作用: 处理 `resolveOpenAIImageBytes` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `client` (`*req.Client`): 参数 `client`，类型 `*req.Client`，具体语义需要结合调用上下文。
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
- `conversationID` (`string`): `conversationID` 对应的业务 ID。
- `pointer` (`openAIImagePointerInfo`): 参数 `pointer`，类型 `openAIImagePointerInfo`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `error`

### `func normalizeOpenAIImageBase64(raw string) string`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:1335)
- 作用: 处理 `normalizeOpenAIImageBase64` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `string`

### `func collectOpenAIImageInlineAssets(body []byte, fallbackPrompt string) []openAIImagePointerInfo`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:1356)
- 作用: 处理 `collectOpenAIImageInlineAssets` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `fallbackPrompt` (`string`): 参数 `fallbackPrompt`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]openAIImagePointerInfo`

### `func walkOpenAIImageInlineAssets(node any, prompt string, out *[]openAIImagePointerInfo)`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:1369)
- 作用: 处理 `walkOpenAIImageInlineAssets` 相关的内部逻辑。

参数:
- `node` (`any`): 参数 `node`，类型 `any`，具体语义需要结合调用上下文。
- `prompt` (`string`): 参数 `prompt`，类型 `string`，具体语义需要结合调用上下文。
- `out` (`*[]openAIImagePointerInfo`): 参数 `out`，类型 `*[]openAIImagePointerInfo`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func firstNonEmptyString(values ...any) string`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:1403)
- 作用: 处理 `firstNonEmptyString` 相关的内部逻辑。

参数:
- `values` (`...any`): 参数 `values`，类型 `...any`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func isLikelyOpenAIImageDownloadURL(raw string) bool`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:1412)
- 作用: 处理 `isLikelyOpenAIImageDownloadURL` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `bool`

### `func fetchOpenAIImageDownloadURL(ctx context.Context, client *req.Client, headers http.Header, conversationID string, pointer string) (string, error)`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:1431)
- 作用: 处理 `fetchOpenAIImageDownloadURL` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `client` (`*req.Client`): 参数 `client`，类型 `*req.Client`，具体语义需要结合调用上下文。
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
- `conversationID` (`string`): `conversationID` 对应的业务 ID。
- `pointer` (`string`): 参数 `pointer`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func downloadOpenAIImageBytes(ctx context.Context, client *req.Client, headers http.Header, downloadURL string) ([]byte, error)`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:1492)
- 作用: 处理 `downloadOpenAIImageBytes` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `client` (`*req.Client`): 参数 `client`，类型 `*req.Client`，具体语义需要结合调用上下文。
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
- `downloadURL` (`string`): 参数 `downloadURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `error`

### `func newOpenAIImageStatusError(resp *req.Response, fallback string) error`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:1547)
- 作用: 处理 `newOpenAIImageStatusError` 相关的内部逻辑。

参数:
- `resp` (`*req.Response`): 响应对象、上游响应或待填充的输出结构。
- `fallback` (`string`): 参数 `fallback`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func isOpenAIImageTransientConversationNotFoundError(err error) bool`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:1592)
- 作用: 处理 `isOpenAIImageTransientConversationNotFoundError` 相关的内部逻辑。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func cloneHTTPHeader(src http.Header) http.Header`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:1611)
- 作用: 处理 `cloneHTTPHeader` 相关的内部逻辑。

参数:
- `src` (`http.Header`): 参数 `src`，类型 `http.Header`，具体语义需要结合调用上下文。
返回值:
- `http.Header`

### `func headerToMap(header http.Header) map[string]string`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:1621)
- 作用: 处理 `headerToMap` 相关的内部逻辑。

参数:
- `header` (`http.Header`): 参数 `header`，类型 `http.Header`，具体语义需要结合调用上下文。
返回值:
- `map[string]string`

### `func dedupeStrings(values []string) []string`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:1635)
- 作用: 处理 `dedupeStrings` 相关的内部逻辑。

参数:
- `values` (`[]string`): 参数 `values`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `[]string`

## backend/internal/service/openai_images_responses.go

### `func openAIResponsesImageResultKey(itemID string, result openAIResponsesImageResult) string`

- 定义位置: [backend/internal/service/openai_images_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images_responses.go:32)
- 作用: 处理 `openAIResponsesImageResultKey` 相关的内部逻辑。

参数:
- `itemID` (`string`): `itemID` 对应的业务 ID。
- `result` (`openAIResponsesImageResult`): 参数 `result`，类型 `openAIResponsesImageResult`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func appendOpenAIResponsesImageResultDedup(results *[]openAIResponsesImageResult, seen map[string]struct{}, itemID string, result openAIResponsesImageResult) bool`

- 定义位置: [backend/internal/service/openai_images_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images_responses.go:39)
- 作用: 处理 `appendOpenAIResponsesImageResultDedup` 相关的内部逻辑。

参数:
- `results` (`*[]openAIResponsesImageResult`): 参数 `results`，类型 `*[]openAIResponsesImageResult`，具体语义需要结合调用上下文。
- `seen` (`map[string]struct{}`): 参数 `seen`，类型 `map[string]struct{}`，具体语义需要结合调用上下文。
- `itemID` (`string`): `itemID` 对应的业务 ID。
- `result` (`openAIResponsesImageResult`): 参数 `result`，类型 `openAIResponsesImageResult`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func mergeOpenAIResponsesImageMeta(dst *openAIResponsesImageResult, src openAIResponsesImageResult)`

- 定义位置: [backend/internal/service/openai_images_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images_responses.go:54)
- 作用: 处理 `mergeOpenAIResponsesImageMeta` 相关的内部逻辑。

参数:
- `dst` (`*openAIResponsesImageResult`): 参数 `dst`，类型 `*openAIResponsesImageResult`，具体语义需要结合调用上下文。
- `src` (`openAIResponsesImageResult`): 参数 `src`，类型 `openAIResponsesImageResult`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func extractOpenAIResponsesImageMetaFromLifecycleEvent(payload []byte) (openAIResponsesImageResult, int64, bool)`

- 定义位置: [backend/internal/service/openai_images_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images_responses.go:75)
- 作用: 处理 `extractOpenAIResponsesImageMetaFromLifecycleEvent` 相关的内部逻辑。

参数:
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `openAIResponsesImageResult`
- `int64`
- `bool`

### `func buildOpenAIImagesStreamPartialPayload(eventType string, b64 string, partialImageIndex int64, responseFormat string, createdAt int64, meta openAIResponsesImageResult) []byte`

- 定义位置: [backend/internal/service/openai_images_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images_responses.go:97)
- 作用: 处理 `buildOpenAIImagesStreamPartialPayload` 相关的内部逻辑。

参数:
- `eventType` (`string`): 参数 `eventType`，类型 `string`，具体语义需要结合调用上下文。
- `b64` (`string`): 参数 `b64`，类型 `string`，具体语义需要结合调用上下文。
- `partialImageIndex` (`int64`): 参数 `partialImageIndex`，类型 `int64`，具体语义需要结合调用上下文。
- `responseFormat` (`string`): 参数 `responseFormat`，类型 `string`，具体语义需要结合调用上下文。
- `createdAt` (`int64`): 参数 `createdAt`，类型 `int64`，具体语义需要结合调用上下文。
- `meta` (`openAIResponsesImageResult`): 参数 `meta`，类型 `openAIResponsesImageResult`，具体语义需要结合调用上下文。
返回值:
- `[]byte`

### `func buildOpenAIImagesStreamCompletedPayload(eventType string, img openAIResponsesImageResult, responseFormat string, createdAt int64, usageRaw []byte) []byte`

- 定义位置: [backend/internal/service/openai_images_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images_responses.go:135)
- 作用: 处理 `buildOpenAIImagesStreamCompletedPayload` 相关的内部逻辑。

参数:
- `eventType` (`string`): 参数 `eventType`，类型 `string`，具体语义需要结合调用上下文。
- `img` (`openAIResponsesImageResult`): 参数 `img`，类型 `openAIResponsesImageResult`，具体语义需要结合调用上下文。
- `responseFormat` (`string`): 参数 `responseFormat`，类型 `string`，具体语义需要结合调用上下文。
- `createdAt` (`int64`): 参数 `createdAt`，类型 `int64`，具体语义需要结合调用上下文。
- `usageRaw` (`[]byte`): 字节数据 `usageRaw`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `[]byte`

### `func openAIImageOutputMIMEType(outputFormat string) string`

- 定义位置: [backend/internal/service/openai_images_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images_responses.go:174)
- 作用: 处理 `openAIImageOutputMIMEType` 相关的内部逻辑。

参数:
- `outputFormat` (`string`): 参数 `outputFormat`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func openAIImageUploadToDataURL(upload OpenAIImagesUpload) (string, error)`

- 定义位置: [backend/internal/service/openai_images_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images_responses.go:193)
- 作用: 处理 `openAIImageUploadToDataURL` 相关的内部逻辑。

参数:
- `upload` (`OpenAIImagesUpload`): 参数 `upload`，类型 `OpenAIImagesUpload`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func buildOpenAIImagesResponsesRequest(parsed *OpenAIImagesRequest, toolModel string) ([]byte, error)`

- 定义位置: [backend/internal/service/openai_images_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images_responses.go:204)
- 作用: 处理 `buildOpenAIImagesResponsesRequest` 相关的内部逻辑。

参数:
- `parsed` (`*OpenAIImagesRequest`): 参数 `parsed`，类型 `*OpenAIImagesRequest`，具体语义需要结合调用上下文。
- `toolModel` (`string`): 参数 `toolModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `error`

### `func extractOpenAIImagesFromResponsesCompleted(payload []byte) ([]openAIResponsesImageResult, int64, []byte, openAIResponsesImageResult, error)`

- 定义位置: [backend/internal/service/openai_images_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images_responses.go:289)
- 作用: 处理 `extractOpenAIImagesFromResponsesCompleted` 相关的内部逻辑。

参数:
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `[]openAIResponsesImageResult`
- `int64`
- `[]byte`
- `openAIResponsesImageResult`
- `error`

### `func extractOpenAIImageFromResponsesOutputItemDone(payload []byte) (openAIResponsesImageResult, string, bool, error)`

- 定义位置: [backend/internal/service/openai_images_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images_responses.go:335)
- 作用: 处理 `extractOpenAIImageFromResponsesOutputItemDone` 相关的内部逻辑。

参数:
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `openAIResponsesImageResult`
- `string`
- `bool`
- `error`

### `func collectOpenAIImagesFromResponsesBody(body []byte) ([]openAIResponsesImageResult, int64, []byte, openAIResponsesImageResult, bool, error)`

- 定义位置: [backend/internal/service/openai_images_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images_responses.go:361)
- 作用: 处理 `collectOpenAIImagesFromResponsesBody` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]openAIResponsesImageResult`
- `int64`
- `[]byte`
- `openAIResponsesImageResult`
- `bool`
- `error`

### `func buildOpenAIImagesAPIResponse(results []openAIResponsesImageResult, createdAt int64, usageRaw []byte, firstMeta openAIResponsesImageResult, responseFormat string) ([]byte, error)`

- 定义位置: [backend/internal/service/openai_images_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images_responses.go:442)
- 作用: 处理 `buildOpenAIImagesAPIResponse` 相关的内部逻辑。

参数:
- `results` (`[]openAIResponsesImageResult`): 参数 `results`，类型 `[]openAIResponsesImageResult`，具体语义需要结合调用上下文。
- `createdAt` (`int64`): 参数 `createdAt`，类型 `int64`，具体语义需要结合调用上下文。
- `usageRaw` (`[]byte`): 字节数据 `usageRaw`，通常是原始报文、二进制内容或序列化结果。
- `firstMeta` (`openAIResponsesImageResult`): 参数 `firstMeta`，类型 `openAIResponsesImageResult`，具体语义需要结合调用上下文。
- `responseFormat` (`string`): 参数 `responseFormat`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `error`

### `func openAIImagesStreamPrefix(parsed *OpenAIImagesRequest) string`

- 定义位置: [backend/internal/service/openai_images_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images_responses.go:492)
- 作用: 处理 `openAIImagesStreamPrefix` 相关的内部逻辑。

参数:
- `parsed` (`*OpenAIImagesRequest`): 参数 `parsed`，类型 `*OpenAIImagesRequest`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func buildOpenAIImagesStreamErrorBody(message string) []byte`

- 定义位置: [backend/internal/service/openai_images_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images_responses.go:499)
- 作用: 处理 `buildOpenAIImagesStreamErrorBody` 相关的内部逻辑。

参数:
- `message` (`string`): 错误信息、提示语或日志文本。
返回值:
- `[]byte`

## backend/internal/service/openai_messages_bridge.go

### `func isOpenAICompatMessagesBridgeBody(body []byte) bool`

- 定义位置: [backend/internal/service/openai_messages_bridge.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_bridge.go:13)
- 作用: 处理 `isOpenAICompatMessagesBridgeBody` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `bool`

### `func isOpenAICompatMessagesBridgeRequestBody(reqBody map[string]any) bool`

- 定义位置: [backend/internal/service/openai_messages_bridge.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_bridge.go:23)
- 作用: 处理 `isOpenAICompatMessagesBridgeRequestBody` 相关的内部逻辑。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func isOpenAICompatMessagesBridgePromptCacheKey(key string) bool`

- 定义位置: [backend/internal/service/openai_messages_bridge.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_bridge.go:33)
- 作用: 处理 `isOpenAICompatMessagesBridgePromptCacheKey` 相关的内部逻辑。

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `bool`

### `func setOpenAICompatMessagesBridgeContext(c *gin.Context, enabled bool)`

- 定义位置: [backend/internal/service/openai_messages_bridge.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_bridge.go:40)
- 作用: 处理 `setOpenAICompatMessagesBridgeContext` 相关的内部逻辑。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `enabled` (`bool`): 布尔控制参数 `enabled`，用于开关或条件判断。
返回值:
- 无返回值。

### `func isOpenAICompatMessagesBridgeContext(c *gin.Context) bool`

- 定义位置: [backend/internal/service/openai_messages_bridge.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_bridge.go:47)
- 作用: 处理 `isOpenAICompatMessagesBridgeContext` 相关的内部逻辑。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
返回值:
- `bool`

## backend/internal/service/openai_messages_continuation.go

### `func openAICompatContinuationEnabled(account *Account, model string) bool`

- 定义位置: [backend/internal/service/openai_messages_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_continuation.go:23)
- 作用: 处理 `openAICompatContinuationEnabled` 相关的内部逻辑。

参数:
- `account` (`*Account`): 账号对象。
- `model` (`string`): 模型名称。
返回值:
- `bool`

### `func trimAnthropicCompatResponsesInputToLatestTurn(req *apicompat.ResponsesRequest)`

- 定义位置: [backend/internal/service/openai_messages_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_continuation.go:30)
- 作用: 处理 `trimAnthropicCompatResponsesInputToLatestTurn` 相关的内部逻辑。

参数:
- `req` (`*apicompat.ResponsesRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- 无返回值。

### `func latestAnthropicCompatResponsesInputTurnStart(items []apicompat.ResponsesInputItem) int`

- 定义位置: [backend/internal/service/openai_messages_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_continuation.go:50)
- 作用: 处理 `latestAnthropicCompatResponsesInputTurnStart` 相关的内部逻辑。

参数:
- `items` (`[]apicompat.ResponsesInputItem`): 参数 `items`，类型 `[]apicompat.ResponsesInputItem`，具体语义需要结合调用上下文。
返回值:
- `int`

### `func expandAnthropicCompatResponsesInputToolCallStart(items []apicompat.ResponsesInputItem, start int) int`

- 定义位置: [backend/internal/service/openai_messages_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_continuation.go:73)
- 作用: 处理 `expandAnthropicCompatResponsesInputToolCallStart` 相关的内部逻辑。

参数:
- `items` (`[]apicompat.ResponsesInputItem`): 参数 `items`，类型 `[]apicompat.ResponsesInputItem`，具体语义需要结合调用上下文。
- `start` (`int`): 时间范围、切片或处理流程的起点。
返回值:
- `int`

### `func isOpenAICompatPreviousResponseNotFound(statusCode int, upstreamMsg string, upstreamBody []byte) bool`

- 定义位置: [backend/internal/service/openai_messages_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_continuation.go:107)
- 作用: 处理 `isOpenAICompatPreviousResponseNotFound` 相关的内部逻辑。

参数:
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `upstreamMsg` (`string`): 参数 `upstreamMsg`，类型 `string`，具体语义需要结合调用上下文。
- `upstreamBody` (`[]byte`): 字节数据 `upstreamBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `bool`

### `func isOpenAICompatPreviousResponseUnsupported(statusCode int, upstreamMsg string, upstreamBody []byte) bool`

- 定义位置: [backend/internal/service/openai_messages_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_continuation.go:124)
- 作用: 处理 `isOpenAICompatPreviousResponseUnsupported` 相关的内部逻辑。

参数:
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `upstreamMsg` (`string`): 参数 `upstreamMsg`，类型 `string`，具体语义需要结合调用上下文。
- `upstreamBody` (`[]byte`): 字节数据 `upstreamBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `bool`

### `func openAICompatSessionResponseKey(c *gin.Context, account *Account, promptCacheKey string) string`

- 定义位置: [backend/internal/service/openai_messages_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_continuation.go:144)
- 作用: 处理 `openAICompatSessionResponseKey` 相关的内部逻辑。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `promptCacheKey` (`string`): 参数 `promptCacheKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/openai_messages_digest_session.go

### `func buildOpenAICompatAnthropicDigestChain(req *apicompat.AnthropicRequest) string`

- 定义位置: [backend/internal/service/openai_messages_digest_session.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_digest_session.go:17)
- 作用: 处理 `buildOpenAICompatAnthropicDigestChain` 相关的内部逻辑。

参数:
- `req` (`*apicompat.AnthropicRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `string`

### `func openAICompatAnthropicDigestNamespace(account *Account, cAPIKeyID int64) string`

- 定义位置: [backend/internal/service/openai_messages_digest_session.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_digest_session.go:40)
- 作用: 处理 `openAICompatAnthropicDigestNamespace` 相关的内部逻辑。

参数:
- `account` (`*Account`): 账号对象。
- `cAPIKeyID` (`int64`): `cAPIKeyID` 对应的业务 ID。
返回值:
- `string`

### `func promptCacheKeyFromAnthropicDigest(digestChain string) string`

- 定义位置: [backend/internal/service/openai_messages_digest_session.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_digest_session.go:93)
- 作用: 处理 `promptCacheKeyFromAnthropicDigest` 相关的内部逻辑。

参数:
- `digestChain` (`string`): 参数 `digestChain`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func promptCacheKeyFromAnthropicMetadataSession(req *apicompat.AnthropicRequest) string`

- 定义位置: [backend/internal/service/openai_messages_digest_session.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_digest_session.go:100)
- 作用: 处理 `promptCacheKeyFromAnthropicMetadataSession` 相关的内部逻辑。

参数:
- `req` (`*apicompat.AnthropicRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `string`

### `func cloneAnthropicRequestForDigest(req *apicompat.AnthropicRequest) *apicompat.AnthropicRequest`

- 定义位置: [backend/internal/service/openai_messages_digest_session.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_digest_session.go:123)
- 作用: 处理 `cloneAnthropicRequestForDigest` 相关的内部逻辑。

参数:
- `req` (`*apicompat.AnthropicRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*apicompat.AnthropicRequest`

## backend/internal/service/openai_messages_dispatch.go

### `func normalizeOpenAIMessagesDispatchMappedModel(model string) string`

- 定义位置: [backend/internal/service/openai_messages_dispatch.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_dispatch.go:11)
- 作用: 处理 `normalizeOpenAIMessagesDispatchMappedModel` 相关的内部逻辑。

参数:
- `model` (`string`): 模型名称。
返回值:
- `string`

### `func normalizeOpenAIMessagesDispatchModelConfig(cfg OpenAIMessagesDispatchModelConfig) OpenAIMessagesDispatchModelConfig`

- 定义位置: [backend/internal/service/openai_messages_dispatch.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_dispatch.go:16)
- 作用: 处理 `normalizeOpenAIMessagesDispatchModelConfig` 相关的内部逻辑。

参数:
- `cfg` (`OpenAIMessagesDispatchModelConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `OpenAIMessagesDispatchModelConfig`

### `func claudeMessagesDispatchFamily(model string) string`

- 定义位置: [backend/internal/service/openai_messages_dispatch.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_dispatch.go:41)
- 作用: 处理 `claudeMessagesDispatchFamily` 相关的内部逻辑。

参数:
- `model` (`string`): 模型名称。
返回值:
- `string`

### `func sanitizeGroupMessagesDispatchFields(g *Group)`

- 定义位置: [backend/internal/service/openai_messages_dispatch.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_dispatch.go:93)
- 作用: 处理 `sanitizeGroupMessagesDispatchFields` 相关的内部逻辑。

参数:
- `g` (`*Group`): 参数 `g`，类型 `*Group`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

## backend/internal/service/openai_messages_replay_guard.go

### `func applyAnthropicCompatFullReplayGuard(req *apicompat.AnthropicRequest) bool`

- 定义位置: [backend/internal/service/openai_messages_replay_guard.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_replay_guard.go:11)
- 作用: 处理 `applyAnthropicCompatFullReplayGuard` 相关的内部逻辑。

参数:
- `req` (`*apicompat.AnthropicRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `bool`

### `func expandAnthropicCompatTrimBoundary(messages []apicompat.AnthropicMessage, start int) int`

- 定义位置: [backend/internal/service/openai_messages_replay_guard.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_replay_guard.go:26)
- 作用: 处理 `expandAnthropicCompatTrimBoundary` 相关的内部逻辑。

参数:
- `messages` (`[]apicompat.AnthropicMessage`): 参数 `messages`，类型 `[]apicompat.AnthropicMessage`，具体语义需要结合调用上下文。
- `start` (`int`): 时间范围、切片或处理流程的起点。
返回值:
- `int`

### `func anthropicCompatMessageToolIDs(msg apicompat.AnthropicMessage) ([]string, []string)`

- 定义位置: [backend/internal/service/openai_messages_replay_guard.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_replay_guard.go:69)
- 作用: 处理 `anthropicCompatMessageToolIDs` 相关的内部逻辑。

参数:
- `msg` (`apicompat.AnthropicMessage`): 参数 `msg`，类型 `apicompat.AnthropicMessage`，具体语义需要结合调用上下文。
返回值:
- `[]string`
- `[]string`

## backend/internal/service/openai_messages_todo_guard.go

### `func appendOpenAICompatClaudeCodeTodoGuard(req *apicompat.ResponsesRequest) bool`

- 定义位置: [backend/internal/service/openai_messages_todo_guard.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_todo_guard.go:15)
- 作用: 处理 `appendOpenAICompatClaudeCodeTodoGuard` 相关的内部逻辑。

参数:
- `req` (`*apicompat.ResponsesRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `bool`

### `func appendOpenAICompatClaudeCodeTodoGuardToRequestBody(reqBody map[string]any) bool`

- 定义位置: [backend/internal/service/openai_messages_todo_guard.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_todo_guard.go:59)
- 作用: 处理 `appendOpenAICompatClaudeCodeTodoGuardToRequestBody` 相关的内部逻辑。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func responsesInputItemsContainText(items []apicompat.ResponsesInputItem, needle string) bool`

- 定义位置: [backend/internal/service/openai_messages_todo_guard.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_todo_guard.go:96)
- 作用: 处理 `responsesInputItemsContainText` 相关的内部逻辑。

参数:
- `items` (`[]apicompat.ResponsesInputItem`): 参数 `items`，类型 `[]apicompat.ResponsesInputItem`，具体语义需要结合调用上下文。
- `needle` (`string`): 参数 `needle`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func inputContainsText(input []any, needle string) bool`

- 定义位置: [backend/internal/service/openai_messages_todo_guard.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_todo_guard.go:109)
- 作用: 处理 `inputContainsText` 相关的内部逻辑。

参数:
- `input` (`[]any`): 参数 `input`，类型 `[]any`，具体语义需要结合调用上下文。
- `needle` (`string`): 参数 `needle`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

## backend/internal/service/openai_model_alias.go

### `func lastOpenAIModelSegment(model string) string`

- 定义位置: [backend/internal/service/openai_model_alias.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_model_alias.go:5)
- 作用: 处理 `lastOpenAIModelSegment` 相关的内部逻辑。

参数:
- `model` (`string`): 模型名称。
返回值:
- `string`

### `func canonicalizeOpenAIModelAliasSpelling(model string) string`

- 定义位置: [backend/internal/service/openai_model_alias.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_model_alias.go:17)
- 作用: 处理 `canonicalizeOpenAIModelAliasSpelling` 相关的内部逻辑。

参数:
- `model` (`string`): 模型名称。
返回值:
- `string`

### `func normalizeKnownOpenAICodexModel(model string) string`

- 定义位置: [backend/internal/service/openai_model_alias.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_model_alias.go:52)
- 作用: 处理 `normalizeKnownOpenAICodexModel` 相关的内部逻辑。

参数:
- `model` (`string`): 模型名称。
返回值:
- `string`

### `func appendUsageBillingModelCandidate(candidates []string, seen map[string]struct{}, model string) []string`

- 定义位置: [backend/internal/service/openai_model_alias.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_model_alias.go:93)
- 作用: 处理 `appendUsageBillingModelCandidate` 相关的内部逻辑。

参数:
- `candidates` (`[]string`): 参数 `candidates`，类型 `[]string`，具体语义需要结合调用上下文。
- `seen` (`map[string]struct{}`): 参数 `seen`，类型 `map[string]struct{}`，具体语义需要结合调用上下文。
- `model` (`string`): 模型名称。
返回值:
- `[]string`

### `func usageBillingModelCandidates(primary string, alternates ...string) []string`

- 定义位置: [backend/internal/service/openai_model_alias.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_model_alias.go:121)
- 作用: 处理 `usageBillingModelCandidates` 相关的内部逻辑。

参数:
- `primary` (`string`): 参数 `primary`，类型 `string`，具体语义需要结合调用上下文。
- `alternates` (`...string`): 参数 `alternates`，类型 `...string`，具体语义需要结合调用上下文。
返回值:
- `[]string`

### `func firstUsageBillingModel(candidates []string) string`

- 定义位置: [backend/internal/service/openai_model_alias.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_model_alias.go:130)
- 作用: 处理 `firstUsageBillingModel` 相关的内部逻辑。

参数:
- `candidates` (`[]string`): 参数 `candidates`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/openai_model_mapping.go

### `func resolveOpenAIForwardModel(account *Account, requestedModel, defaultMappedModel string) string`

- 定义位置: [backend/internal/service/openai_model_mapping.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_model_mapping.go:8)
- 作用: resolveOpenAIForwardModel 解析 OpenAI 兼容转发使用的模型。 defaultMappedModel 只服务于 /v1/messages 的 Claude 系列显式调度映射， 不作为普通 OpenAI 请求的未知模型兜底。
- 源码注释: resolveOpenAIForwardModel 解析 OpenAI 兼容转发使用的模型。 defaultMappedModel 只服务于 /v1/messages 的 Claude 系列显式调度映射， 不作为普通 OpenAI 请求的未知模型兜底。

参数:
- `account` (`*Account`): 账号对象。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `defaultMappedModel` (`string`): 参数 `defaultMappedModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func resolveOpenAICompactForwardModel(account *Account, model string) string`

- 定义位置: [backend/internal/service/openai_model_mapping.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_model_mapping.go:26)
- 作用: resolveOpenAICompactForwardModel determines the compact-only upstream model for /responses/compact requests. It never affects normal /responses traffic. When no compact-specific mapping matches, the input model is returned as-is.
- 源码注释: resolveOpenAICompactForwardModel determines the compact-only upstream model for /responses/compact requests. It never affects normal /responses traffic. When no compact-specific mapping matches, the input model is returned as-is.

参数:
- `account` (`*Account`): 账号对象。
- `model` (`string`): 模型名称。
返回值:
- `string`

## backend/internal/service/openai_oauth_service.go

### `func NewOpenAIOAuthService(proxyRepo ProxyRepository, oauthClient OpenAIOAuthClient) *OpenAIOAuthService`

- 定义位置: [backend/internal/service/openai_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_oauth_service.go:24)
- 作用: NewOpenAIOAuthService creates a new OpenAI OAuth service
- 源码注释: NewOpenAIOAuthService creates a new OpenAI OAuth service

参数:
- `proxyRepo` (`ProxyRepository`): 参数 `proxyRepo`，类型 `ProxyRepository`，具体语义需要结合调用上下文。
- `oauthClient` (`OpenAIOAuthClient`): 参数 `oauthClient`，类型 `OpenAIOAuthClient`，具体语义需要结合调用上下文。
返回值:
- `*OpenAIOAuthService`

### `func normalizeOpenAIOAuthPlatform(platform string) string`

- 定义位置: [backend/internal/service/openai_oauth_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_oauth_service.go:377)
- 作用: 处理 `normalizeOpenAIOAuthPlatform` 相关的内部逻辑。

参数:
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/openai_previous_response_id.go

### `func ClassifyOpenAIPreviousResponseIDKind(id string) string`

- 定义位置: [backend/internal/service/openai_previous_response_id.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_previous_response_id.go:21)
- 作用: ClassifyOpenAIPreviousResponseIDKind classifies previous_response_id to improve diagnostics.
- 源码注释: ClassifyOpenAIPreviousResponseIDKind classifies previous_response_id to improve diagnostics.

参数:
- `id` (`string`): 通用主键或业务 ID，类型为 `string`。
返回值:
- `string`

### `func IsOpenAIPreviousResponseIDLikelyMessageID(id string) bool`

- 定义位置: [backend/internal/service/openai_previous_response_id.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_previous_response_id.go:35)
- 作用: 判断 `OpenAIPreviousResponseIDLikelyMessageID` 条件是否成立。

参数:
- `id` (`string`): 通用主键或业务 ID，类型为 `string`。
返回值:
- `bool`

## backend/internal/service/openai_privacy_service.go

### `func shouldSkipOpenAIPrivacyEnsure(extra map[string]any) bool`

- 定义位置: [backend/internal/service/openai_privacy_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_privacy_service.go:25)
- 作用: 处理 `shouldSkipOpenAIPrivacyEnsure` 相关的内部逻辑。

参数:
- `extra` (`map[string]any`): 参数 `extra`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func disableOpenAITraining(ctx context.Context, clientFactory PrivacyClientFactory, accessToken, proxyURL string) string`

- 定义位置: [backend/internal/service/openai_privacy_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_privacy_service.go:40)
- 作用: disableOpenAITraining calls ChatGPT settings API to turn off "Improve the model for everyone". Returns privacy_mode value: "training_off" on success, "cf_blocked" / "failed" on failure.
- 源码注释: disableOpenAITraining calls ChatGPT settings API to turn off "Improve the model for everyone". Returns privacy_mode value: "training_off" on success, "cf_blocked" / "failed" on failure.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `clientFactory` (`PrivacyClientFactory`): 参数 `clientFactory`，类型 `PrivacyClientFactory`，具体语义需要结合调用上下文。
- `accessToken` (`string`): 上游访问令牌。
- `proxyURL` (`string`): 参数 `proxyURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func fetchChatGPTAccountInfo(ctx context.Context, clientFactory PrivacyClientFactory, accessToken, proxyURL, orgID string) *ChatGPTAccountInfo`

- 定义位置: [backend/internal/service/openai_privacy_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_privacy_service.go:102)
- 作用: fetchChatGPTAccountInfo calls ChatGPT backend-api to get account info (plan_type, etc.). Used as fallback when id_token doesn't contain these fields (e.g., Mobile RT). orgID is used to match the correct account when multiple accounts exist (e.g., personal + team). Returns nil on any failure (best-effort, non-blocking).
- 源码注释: fetchChatGPTAccountInfo calls ChatGPT backend-api to get account info (plan_type, etc.). Used as fallback when id_token doesn't contain these fields (e.g., Mobile RT). orgID is used to match the correct account when multiple accounts exist (e.g., personal + team). Returns nil on any failure (best-effort, non-blocking).

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `clientFactory` (`PrivacyClientFactory`): 参数 `clientFactory`，类型 `PrivacyClientFactory`，具体语义需要结合调用上下文。
- `accessToken` (`string`): 上游访问令牌。
- `proxyURL` (`string`): 参数 `proxyURL`，类型 `string`，具体语义需要结合调用上下文。
- `orgID` (`string`): `orgID` 对应的业务 ID。
返回值:
- `*ChatGPTAccountInfo`

### `func fillAccountInfo(info *ChatGPTAccountInfo, acct map[string]any)`

- 定义位置: [backend/internal/service/openai_privacy_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_privacy_service.go:203)
- 作用: fillAccountInfo 从单个 account 对象中提取 plan_type 和 subscription_expires_at
- 源码注释: fillAccountInfo 从单个 account 对象中提取 plan_type 和 subscription_expires_at

参数:
- `info` (`*ChatGPTAccountInfo`): 参数 `info`，类型 `*ChatGPTAccountInfo`，具体语义需要结合调用上下文。
- `acct` (`map[string]any`): 参数 `acct`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func extractPlanType(acct map[string]any) string`

- 定义位置: [backend/internal/service/openai_privacy_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_privacy_service.go:209)
- 作用: extractPlanType 从单个 account 对象中提取 plan_type
- 源码注释: extractPlanType 从单个 account 对象中提取 plan_type

参数:
- `acct` (`map[string]any`): 参数 `acct`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func extractEntitlementExpiresAt(acct map[string]any) string`

- 定义位置: [backend/internal/service/openai_privacy_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_privacy_service.go:225)
- 作用: extractEntitlementExpiresAt 从 entitlement 中提取 expires_at。 预期为 RFC3339 字符串格式，如 "2026-05-02T20:32:12+00:00"。
- 源码注释: extractEntitlementExpiresAt 从 entitlement 中提取 expires_at。 预期为 RFC3339 字符串格式，如 "2026-05-02T20:32:12+00:00"。

参数:
- `acct` (`map[string]any`): 参数 `acct`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func truncate(s string, n int) string`

- 定义位置: [backend/internal/service/openai_privacy_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_privacy_service.go:234)
- 作用: 处理 `truncate` 相关的内部逻辑。

参数:
- `s` (`string`): 参数 `s`，类型 `string`，具体语义需要结合调用上下文。
- `n` (`int`): 参数 `n`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/openai_sse_data.go

### `func forEachOpenAISSEDataPayload(body string, fn func([]byte))`

- 定义位置: [backend/internal/service/openai_sse_data.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_sse_data.go:35)
- 作用: 处理 `forEachOpenAISSEDataPayload` 相关的内部逻辑。

参数:
- `body` (`string`): 原始请求体或响应体字节内容。
- `fn` (`func([]byte)`): 字节数据 `fn`，通常是原始报文、二进制内容或序列化结果。
返回值:
- 无返回值。

### `func emitOpenAISSEDataPayloads(lines []string, fn func([]byte))`

- 定义位置: [backend/internal/service/openai_sse_data.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_sse_data.go:46)
- 作用: 处理 `emitOpenAISSEDataPayloads` 相关的内部逻辑。

参数:
- `lines` (`[]string`): 参数 `lines`，类型 `[]string`，具体语义需要结合调用上下文。
- `fn` (`func([]byte)`): 字节数据 `fn`，通常是原始报文、二进制内容或序列化结果。
返回值:
- 无返回值。

### `func emitOpenAISSEDataPayload(data string, fn func([]byte))`

- 定义位置: [backend/internal/service/openai_sse_data.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_sse_data.go:64)
- 作用: 处理 `emitOpenAISSEDataPayload` 相关的内部逻辑。

参数:
- `data` (`string`): 待处理的数据载荷。
- `fn` (`func([]byte)`): 字节数据 `fn`，通常是原始报文、二进制内容或序列化结果。
返回值:
- 无返回值。

## backend/internal/service/openai_sticky_compat.go

### `func openAIStickyCompatStats() (legacyReadFallbackTotal, legacyReadFallbackHit, legacyDualWriteTotal int64)`

- 定义位置: [backend/internal/service/openai_sticky_compat.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_sticky_compat.go:26)
- 作用: 处理 `openAIStickyCompatStats` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `legacyReadFallbackTotal int64`
- `legacyReadFallbackHit int64`
- `legacyDualWriteTotal int64`

### `func DeriveSessionHashFromSeed(seed string) string`

- 定义位置: [backend/internal/service/openai_sticky_compat.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_sticky_compat.go:34)
- 作用: DeriveSessionHashFromSeed computes the current-format sticky-session hash from an arbitrary seed string.
- 源码注释: DeriveSessionHashFromSeed computes the current-format sticky-session hash from an arbitrary seed string.

参数:
- `seed` (`string`): 参数 `seed`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func deriveOpenAISessionHashes(sessionID string) (currentHash string, legacyHash string)`

- 定义位置: [backend/internal/service/openai_sticky_compat.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_sticky_compat.go:39)
- 作用: 处理 `deriveOpenAISessionHashes` 相关的内部逻辑。

参数:
- `sessionID` (`string`): 会话 ID。
返回值:
- `currentHash string`
- `legacyHash string`

### `func withOpenAILegacySessionHash(ctx context.Context, legacyHash string) context.Context`

- 定义位置: [backend/internal/service/openai_sticky_compat.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_sticky_compat.go:51)
- 作用: 处理 `withOpenAILegacySessionHash` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `legacyHash` (`string`): 参数 `legacyHash`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `context.Context`

### `func openAILegacySessionHashFromContext(ctx context.Context) string`

- 定义位置: [backend/internal/service/openai_sticky_compat.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_sticky_compat.go:62)
- 作用: 处理 `openAILegacySessionHashFromContext` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `string`

### `func attachOpenAILegacySessionHashToGin(c *gin.Context, legacyHash string)`

- 定义位置: [backend/internal/service/openai_sticky_compat.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_sticky_compat.go:70)
- 作用: 处理 `attachOpenAILegacySessionHashToGin` 相关的内部逻辑。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `legacyHash` (`string`): 参数 `legacyHash`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

## backend/internal/service/openai_token_provider.go

### `func NewOpenAITokenProvider(accountRepo AccountRepository, tokenCache OpenAITokenCache, openAIOAuthService *OpenAIOAuthService) *OpenAITokenProvider`

- 定义位置: [backend/internal/service/openai_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_token_provider.go:89)
- 作用: 构造 `OpenAITokenProvider` 实例。

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `tokenCache` (`OpenAITokenCache`): 参数 `tokenCache`，类型 `OpenAITokenCache`，具体语义需要结合调用上下文。
- `openAIOAuthService` (`*OpenAIOAuthService`): 参数 `openAIOAuthService`，类型 `*OpenAIOAuthService`，具体语义需要结合调用上下文。
返回值:
- `*OpenAITokenProvider`

### `func jitterLockWait(base time.Duration) time.Duration`

- 定义位置: [backend/internal/service/openai_token_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_token_provider.go:315)
- 作用: 处理 `jitterLockWait` 相关的内部逻辑。

参数:
- `base` (`time.Duration`): 参数 `base`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `time.Duration`

## backend/internal/service/openai_tool_continuation.go

### `func NeedsToolContinuation(reqBody map[string]any) bool`

- 定义位置: [backend/internal/service/openai_tool_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_continuation.go:26)
- 作用: NeedsToolContinuation 判定请求是否需要工具调用续链处理。 满足以下任一信号即视为续链：previous_response_id、input 内包含工具输出/item_reference、 或显式声明 tools/tool_choice。
- 源码注释: NeedsToolContinuation 判定请求是否需要工具调用续链处理。 满足以下任一信号即视为续链：previous_response_id、input 内包含工具输出/item_reference、 或显式声明 tools/tool_choice。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func AnalyzeToolContinuationSignals(reqBody map[string]any) ToolContinuationSignals`

- 定义位置: [backend/internal/service/openai_tool_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_continuation.go:57)
- 作用: AnalyzeToolContinuationSignals 单次遍历 input，提取 function_call_output/tool_call/item_reference 相关信号。
- 源码注释: AnalyzeToolContinuationSignals 单次遍历 input，提取 function_call_output/tool_call/item_reference 相关信号。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `ToolContinuationSignals`

### `func ValidateFunctionCallOutputContext(reqBody map[string]any) FunctionCallOutputValidation`

- 定义位置: [backend/internal/service/openai_tool_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_continuation.go:129)
- 作用: ValidateFunctionCallOutputContext 为 handler 提供低开销校验结果： 1) 无 function_call_output 直接返回 2) 若已存在 tool_call/function_call 上下文则提前返回 3) 仅在无工具上下文时才构建 call_id / item_reference 集合
- 源码注释: ValidateFunctionCallOutputContext 为 handler 提供低开销校验结果： 1) 无 function_call_output 直接返回 2) 若已存在 tool_call/function_call 上下文则提前返回 3) 仅在无工具上下文时才构建 call_id / item_reference 集合

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `FunctionCallOutputValidation`

### `func HasFunctionCallOutput(reqBody map[string]any) bool`

- 定义位置: [backend/internal/service/openai_tool_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_continuation.go:205)
- 作用: HasFunctionCallOutput 判断 input 是否包含 function_call_output，用于触发续链校验。
- 源码注释: HasFunctionCallOutput 判断 input 是否包含 function_call_output，用于触发续链校验。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func HasToolCallContext(reqBody map[string]any) bool`

- 定义位置: [backend/internal/service/openai_tool_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_continuation.go:211)
- 作用: HasToolCallContext 判断 input 是否包含带 call_id 的 tool_call/function_call， 用于判断 function_call_output 是否具备可关联的上下文。
- 源码注释: HasToolCallContext 判断 input 是否包含带 call_id 的 tool_call/function_call， 用于判断 function_call_output 是否具备可关联的上下文。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func FunctionCallOutputCallIDs(reqBody map[string]any) []string`

- 定义位置: [backend/internal/service/openai_tool_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_continuation.go:217)
- 作用: FunctionCallOutputCallIDs 提取 input 中 function_call_output 的 call_id 集合。 仅返回非空 call_id，用于与 item_reference.id 做匹配校验。
- 源码注释: FunctionCallOutputCallIDs 提取 input 中 function_call_output 的 call_id 集合。 仅返回非空 call_id，用于与 item_reference.id 做匹配校验。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `[]string`

### `func HasFunctionCallOutputMissingCallID(reqBody map[string]any) bool`

- 定义位置: [backend/internal/service/openai_tool_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_continuation.go:222)
- 作用: HasFunctionCallOutputMissingCallID 判断是否存在缺少 call_id 的 function_call_output。
- 源码注释: HasFunctionCallOutputMissingCallID 判断是否存在缺少 call_id 的 function_call_output。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func HasItemReferenceForCallIDs(reqBody map[string]any, callIDs []string) bool`

- 定义位置: [backend/internal/service/openai_tool_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_continuation.go:228)
- 作用: HasItemReferenceForCallIDs 判断 item_reference.id 是否覆盖所有 call_id。 用于仅依赖引用项完成续链场景的校验。
- 源码注释: HasItemReferenceForCallIDs 判断 item_reference.id 是否覆盖所有 call_id。 用于仅依赖引用项完成续链场景的校验。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `callIDs` (`[]string`): `callIDs` 对应的一组业务 ID。
返回值:
- `bool`

### `func hasNonEmptyString(value any) bool`

- 定义位置: [backend/internal/service/openai_tool_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_continuation.go:265)
- 作用: hasNonEmptyString 判断字段是否为非空字符串。
- 源码注释: hasNonEmptyString 判断字段是否为非空字符串。

参数:
- `value` (`any`): 待写入、待解析或待比较的值。
返回值:
- `bool`

### `func hasToolsSignal(reqBody map[string]any) bool`

- 定义位置: [backend/internal/service/openai_tool_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_continuation.go:271)
- 作用: hasToolsSignal 判断 tools 字段是否显式声明（存在且不为空）。
- 源码注释: hasToolsSignal 判断 tools 字段是否显式声明（存在且不为空）。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func hasToolChoiceSignal(reqBody map[string]any) bool`

- 定义位置: [backend/internal/service/openai_tool_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_continuation.go:283)
- 作用: hasToolChoiceSignal 判断 tool_choice 是否显式声明（非空或非 nil）。
- 源码注释: hasToolChoiceSignal 判断 tool_choice 是否显式声明（非空或非 nil）。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `bool`

## backend/internal/service/openai_tool_corrector.go

### `func NewCodexToolCorrector() *CodexToolCorrector`

- 定义位置: [backend/internal/service/openai_tool_corrector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_corrector.go:55)
- 作用: NewCodexToolCorrector 创建新的工具修正器
- 源码注释: NewCodexToolCorrector 创建新的工具修正器

参数:
- 无参数。
返回值:
- `*CodexToolCorrector`

### `func mayContainToolCallPayload(data []byte) bool`

- 定义位置: [backend/internal/service/openai_tool_corrector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_corrector.go:135)
- 作用: 处理 `mayContainToolCallPayload` 相关的内部逻辑。

参数:
- `data` (`[]byte`): 待处理的数据载荷。
返回值:
- `bool`

### `func moveJSONField(input, from, to string) (string, bool)`

- 定义位置: [backend/internal/service/openai_tool_corrector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_corrector.go:308)
- 作用: 处理 `moveJSONField` 相关的内部逻辑。

参数:
- `input` (`string`): 参数 `input`，类型 `string`，具体语义需要结合调用上下文。
- `from` (`string`): 参数 `from`，类型 `string`，具体语义需要结合调用上下文。
- `to` (`string`): 参数 `to`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `bool`

### `func deleteJSONField(input, path string) (string, bool)`

- 定义位置: [backend/internal/service/openai_tool_corrector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_corrector.go:327)
- 作用: 处理 `deleteJSONField` 相关的内部逻辑。

参数:
- `input` (`string`): 参数 `input`，类型 `string`，具体语义需要结合调用上下文。
- `path` (`string`): 参数 `path`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `bool`

### `func CorrectToolName(name string) (string, bool)`

- 定义位置: [backend/internal/service/openai_tool_corrector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_corrector.go:378)
- 作用: CorrectToolName 直接修正工具名称（用于非 SSE 场景）
- 源码注释: CorrectToolName 直接修正工具名称（用于非 SSE 场景）

参数:
- `name` (`string`): 名称字段或展示名称。
返回值:
- `string`
- `bool`

### `func GetToolNameMapping() map[string]string`

- 定义位置: [backend/internal/service/openai_tool_corrector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_tool_corrector.go:386)
- 作用: GetToolNameMapping 获取工具名称映射表
- 源码注释: GetToolNameMapping 获取工具名称映射表

参数:
- 无参数。
返回值:
- `map[string]string`

## backend/internal/service/openai_ws_client.go

### `func newDefaultOpenAIWSClientDialer() openAIWSClientDialer`

- 定义位置: [backend/internal/service/openai_ws_client.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_client.go:51)
- 作用: 处理 `newDefaultOpenAIWSClientDialer` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `openAIWSClientDialer`

### `func closeOpenAIWSProxyClient(client *http.Client)`

- 定义位置: [backend/internal/service/openai_ws_client.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_client.go:207)
- 作用: 处理 `closeOpenAIWSProxyClient` 相关的内部逻辑。

参数:
- `client` (`*http.Client`): 参数 `client`，类型 `*http.Client`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

## backend/internal/service/openai_ws_forwarder.go

### `func wrapOpenAIWSFallback(reason string, err error) error`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:94)
- 作用: 处理 `wrapOpenAIWSFallback` 相关的内部逻辑。

参数:
- `reason` (`string`): 参数 `reason`，类型 `string`，具体语义需要结合调用上下文。
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func wrapOpenAIWSIngressTurnError(stage string, cause error, wroteDownstream bool) error`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:128)
- 作用: 处理 `wrapOpenAIWSIngressTurnError` 相关的内部逻辑。

参数:
- `stage` (`string`): 参数 `stage`，类型 `string`，具体语义需要结合调用上下文。
- `cause` (`error`): 参数 `cause`，类型 `error`，具体语义需要结合调用上下文。
- `wroteDownstream` (`bool`): 参数 `wroteDownstream`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func isOpenAIWSIngressTurnRetryable(err error) bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:139)
- 作用: 处理 `isOpenAIWSIngressTurnRetryable` 相关的内部逻辑。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func openAIWSIngressTurnRetryReason(err error) string`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:158)
- 作用: 处理 `openAIWSIngressTurnRetryReason` 相关的内部逻辑。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func isOpenAIWSIngressPreviousResponseNotFound(err error) bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:169)
- 作用: 处理 `isOpenAIWSIngressPreviousResponseNotFound` 相关的内部逻辑。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func NewOpenAIWSClientCloseError(statusCode coderws.StatusCode, reason string, err error) error`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:181)
- 作用: NewOpenAIWSClientCloseError 创建一个客户端 WS 关闭错误。
- 源码注释: NewOpenAIWSClientCloseError 创建一个客户端 WS 关闭错误。

参数:
- `statusCode` (`coderws.StatusCode`): HTTP 状态码或上游错误码。
- `reason` (`string`): 参数 `reason`，类型 `string`，具体语义需要结合调用上下文。
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func normalizeOpenAIWSLogValue(value string) string`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:230)
- 作用: 处理 `normalizeOpenAIWSLogValue` 相关的内部逻辑。

参数:
- `value` (`string`): 待写入、待解析或待比较的值。
返回值:
- `string`

### `func truncateOpenAIWSLogValue(value string, maxLen int) string`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:238)
- 作用: 处理 `truncateOpenAIWSLogValue` 相关的内部逻辑。

参数:
- `value` (`string`): 待写入、待解析或待比较的值。
- `maxLen` (`int`): 参数 `maxLen`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func openAIWSHeaderValueForLog(headers http.Header, key string) string`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:249)
- 作用: 处理 `openAIWSHeaderValueForLog` 相关的内部逻辑。

参数:
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `string`

### `func hasOpenAIWSHeader(headers http.Header, key string) bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:256)
- 作用: 处理 `hasOpenAIWSHeader` 相关的内部逻辑。

参数:
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `bool`

### `func resolveOpenAIWSSessionHeaders(c *gin.Context, promptCacheKey string) openAIWSSessionHeaderResolution`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:270)
- 作用: 处理 `resolveOpenAIWSSessionHeaders` 相关的内部逻辑。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `promptCacheKey` (`string`): 参数 `promptCacheKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `openAIWSSessionHeaderResolution`

### `func shouldLogOpenAIWSEvent(idx int, eventType string) bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:300)
- 作用: 处理 `shouldLogOpenAIWSEvent` 相关的内部逻辑。

参数:
- `idx` (`int`): 参数 `idx`，类型 `int`，具体语义需要结合调用上下文。
- `eventType` (`string`): 参数 `eventType`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func shouldLogOpenAIWSBufferedEvent(idx int) bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:313)
- 作用: 处理 `shouldLogOpenAIWSBufferedEvent` 相关的内部逻辑。

参数:
- `idx` (`int`): 参数 `idx`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func openAIWSEventMayContainModel(eventType string) bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:323)
- 作用: 处理 `openAIWSEventMayContainModel` 相关的内部逻辑。

参数:
- `eventType` (`string`): 参数 `eventType`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func openAIWSEventMayContainToolCalls(eventType string) bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:355)
- 作用: 处理 `openAIWSEventMayContainToolCalls` 相关的内部逻辑。

参数:
- `eventType` (`string`): 参数 `eventType`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func openAIWSEventShouldParseUsage(eventType string) bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:371)
- 作用: 处理 `openAIWSEventShouldParseUsage` 相关的内部逻辑。

参数:
- `eventType` (`string`): 参数 `eventType`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func parseOpenAIWSEventEnvelope(message []byte) (eventType string, responseID string, response gjson.Result)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:375)
- 作用: 处理 `parseOpenAIWSEventEnvelope` 相关的内部逻辑。

参数:
- `message` (`[]byte`): 错误信息、提示语或日志文本。
返回值:
- `eventType string`
- `responseID string`
- `response gjson.Result`

### `func openAIWSMessageLikelyContainsToolCalls(message []byte) bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:389)
- 作用: 处理 `openAIWSMessageLikelyContainsToolCalls` 相关的内部逻辑。

参数:
- `message` (`[]byte`): 错误信息、提示语或日志文本。
返回值:
- `bool`

### `func parseOpenAIWSResponseUsageFromCompletedEvent(message []byte, usage *OpenAIUsage)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:398)
- 作用: 处理 `parseOpenAIWSResponseUsageFromCompletedEvent` 相关的内部逻辑。

参数:
- `message` (`[]byte`): 错误信息、提示语或日志文本。
- `usage` (`*OpenAIUsage`): 参数 `usage`，类型 `*OpenAIUsage`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func parseOpenAIWSErrorEventFields(message []byte) (code string, errType string, errMessage string)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:413)
- 作用: 处理 `parseOpenAIWSErrorEventFields` 相关的内部逻辑。

参数:
- `message` (`[]byte`): 错误信息、提示语或日志文本。
返回值:
- `code string`
- `errType string`
- `errMessage string`

### `func summarizeOpenAIWSErrorEventFieldsFromRaw(codeRaw, errTypeRaw, errMessageRaw string) (code string, errType string, errMessage string)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:421)
- 作用: 处理 `summarizeOpenAIWSErrorEventFieldsFromRaw` 相关的内部逻辑。

参数:
- `codeRaw` (`string`): 参数 `codeRaw`，类型 `string`，具体语义需要结合调用上下文。
- `errTypeRaw` (`string`): 参数 `errTypeRaw`，类型 `string`，具体语义需要结合调用上下文。
- `errMessageRaw` (`string`): 参数 `errMessageRaw`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `code string`
- `errType string`
- `errMessage string`

### `func summarizeOpenAIWSErrorEventFields(message []byte) (code string, errType string, errMessage string)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:428)
- 作用: 处理 `summarizeOpenAIWSErrorEventFields` 相关的内部逻辑。

参数:
- `message` (`[]byte`): 错误信息、提示语或日志文本。
返回值:
- `code string`
- `errType string`
- `errMessage string`

### `func summarizeOpenAIWSPayloadKeySizes(payload map[string]any, topN int) string`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:435)
- 作用: 处理 `summarizeOpenAIWSPayloadKeySizes` 相关的内部逻辑。

参数:
- `payload` (`map[string]any`): 参数 `payload`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `topN` (`int`): 参数 `topN`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func estimateOpenAIWSPayloadValueSize(value any, depth int) int`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:466)
- 作用: 处理 `estimateOpenAIWSPayloadValueSize` 相关的内部逻辑。

参数:
- `value` (`any`): 待写入、待解析或待比较的值。
- `depth` (`int`): 参数 `depth`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `int`

### `func openAIWSPayloadString(payload map[string]any, key string) string`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:536)
- 作用: 处理 `openAIWSPayloadString` 相关的内部逻辑。

参数:
- `payload` (`map[string]any`): 参数 `payload`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `string`

### `func openAIWSPayloadStringFromRaw(payload []byte, key string) string`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:556)
- 作用: 处理 `openAIWSPayloadStringFromRaw` 相关的内部逻辑。

参数:
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `string`

### `func openAIWSPayloadBoolFromRaw(payload []byte, key string, defaultValue bool) bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:563)
- 作用: 处理 `openAIWSPayloadBoolFromRaw` 相关的内部逻辑。

参数:
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
- `key` (`string`): 键名、缓存 key 或映射键。
- `defaultValue` (`bool`): 参数 `defaultValue`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func openAIWSSessionHashesFromID(sessionID string) (string, string)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:577)
- 作用: 处理 `openAIWSSessionHashesFromID` 相关的内部逻辑。

参数:
- `sessionID` (`string`): 会话 ID。
返回值:
- `string`
- `string`

### `func extractOpenAIWSImageURL(value any) string`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:581)
- 作用: 处理 `extractOpenAIWSImageURL` 相关的内部逻辑。

参数:
- `value` (`any`): 待写入、待解析或待比较的值。
返回值:
- `string`

### `func summarizeOpenAIWSInput(input any) string`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:593)
- 作用: 处理 `summarizeOpenAIWSInput` 相关的内部逻辑。

参数:
- `input` (`any`): 参数 `input`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func dropOpenAIWSPayloadKey(payload map[string]any, key string, removed *[]string)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:676)
- 作用: 处理 `dropOpenAIWSPayloadKey` 相关的内部逻辑。

参数:
- `payload` (`map[string]any`): 参数 `payload`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `key` (`string`): 键名、缓存 key 或映射键。
- `removed` (`*[]string`): 参数 `removed`，类型 `*[]string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func applyOpenAIWSRetryPayloadStrategy(payload map[string]any, attempt int) (strategy string, removedKeys []string)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:690)
- 作用: applyOpenAIWSRetryPayloadStrategy 在 WS 连续失败时仅移除无语义字段， 避免重试成功却改变原始请求语义。 注意：prompt_cache_key 不应在重试中移除；它常用于会话稳定标识（session_id 兜底）。
- 源码注释: applyOpenAIWSRetryPayloadStrategy 在 WS 连续失败时仅移除无语义字段， 避免重试成功却改变原始请求语义。 注意：prompt_cache_key 不应在重试中移除；它常用于会话稳定标识（session_id 兜底）。

参数:
- `payload` (`map[string]any`): 参数 `payload`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `attempt` (`int`): 参数 `attempt`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `strategy string`
- `removedKeys []string`

### `func logOpenAIWSModeInfo(format string, args ...any)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:710)
- 作用: 处理 `logOpenAIWSModeInfo` 相关的内部逻辑。

参数:
- `format` (`string`): 参数 `format`，类型 `string`，具体语义需要结合调用上下文。
- `args` (`...any`): 参数 `args`，类型 `...any`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func isOpenAIWSModeDebugEnabled() bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:714)
- 作用: 处理 `isOpenAIWSModeDebugEnabled` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `bool`

### `func logOpenAIWSModeDebug(format string, args ...any)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:718)
- 作用: 处理 `logOpenAIWSModeDebug` 相关的内部逻辑。

参数:
- `format` (`string`): 参数 `format`，类型 `string`，具体语义需要结合调用上下文。
- `args` (`...any`): 参数 `args`，类型 `...any`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func logOpenAIWSBindResponseAccountWarn(groupID, accountID int64, responseID string, err error)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:725)
- 作用: 处理 `logOpenAIWSBindResponseAccountWarn` 相关的内部逻辑。

参数:
- `groupID` (`int64`): 目标分组 ID。
- `accountID` (`int64`): 目标账号 ID。
- `responseID` (`string`): `responseID` 对应的业务 ID。
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func summarizeOpenAIWSReadCloseError(err error) (status string, reason string)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:738)
- 作用: 处理 `summarizeOpenAIWSReadCloseError` 相关的内部逻辑。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `status string`
- `reason string`

### `func unwrapOpenAIWSDialBaseError(err error) error`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:758)
- 作用: 处理 `unwrapOpenAIWSDialBaseError` 相关的内部逻辑。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func openAIWSDialRespHeaderForLog(err error, key string) string`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:769)
- 作用: 处理 `openAIWSDialRespHeaderForLog` 相关的内部逻辑。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `string`

### `func classifyOpenAIWSDialError(err error) string`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:777)
- 作用: 处理 `classifyOpenAIWSDialError` 相关的内部逻辑。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func summarizeOpenAIWSDialError(err error) (statusCode int, dialClass string, closeStatus string, closeReason string, respServer string, respVia string, respCFRay string, respRequestID string)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:819)
- 作用: 处理 `summarizeOpenAIWSDialError` 相关的内部逻辑。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `statusCode int`
- `dialClass string`
- `closeStatus string`
- `closeReason string`
- `respServer string`
- `respVia string`
- `respCFRay string`
- `respRequestID string`

### `func isOpenAIWSClientDisconnectError(err error) bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:852)
- 作用: 处理 `isOpenAIWSClientDisconnectError` 相关的内部逻辑。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func classifyOpenAIWSReadFallbackReason(err error) string`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:875)
- 作用: 处理 `classifyOpenAIWSReadFallbackReason` 相关的内部逻辑。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func sortedKeys(m map[string]any) []string`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:889)
- 作用: 处理 `sortedKeys` 相关的内部逻辑。

参数:
- `m` (`map[string]any`): 参数 `m`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `[]string`

### `func setOpenAIWSTurnMetadata(payload map[string]any, turnMetadata string)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1210)
- 作用: 处理 `setOpenAIWSTurnMetadata` 相关的内部逻辑。

参数:
- `payload` (`map[string]any`): 参数 `payload`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `turnMetadata` (`string`): 参数 `turnMetadata`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func shouldForceNewConnOnStoreDisabled(mode, lastFailureReason string) bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1301)
- 作用: 处理 `shouldForceNewConnOnStoreDisabled` 相关的内部逻辑。

参数:
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
- `lastFailureReason` (`string`): 参数 `lastFailureReason`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func dropPreviousResponseIDFromRawPayload(payload []byte) ([]byte, bool, error)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1318)
- 作用: 处理 `dropPreviousResponseIDFromRawPayload` 相关的内部逻辑。

参数:
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `[]byte`
- `bool`
- `error`

### `func dropPreviousResponseIDFromRawPayloadWithDeleteFn(payload []byte, deleteFn func([]byte, string) ([]byte, error)) ([]byte, bool, error)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1322)
- 作用: 处理 `dropPreviousResponseIDFromRawPayloadWithDeleteFn` 相关的内部逻辑。

参数:
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
- `deleteFn` (`func([]byte, string) ([]byte, error)`): 字节数据 `deleteFn`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `[]byte`
- `bool`
- `error`

### `func setPreviousResponseIDToRawPayload(payload []byte, previousResponseID string) ([]byte, error)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1348)
- 作用: 处理 `setPreviousResponseIDToRawPayload` 相关的内部逻辑。

参数:
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
- `previousResponseID` (`string`): `previousResponseID` 对应的业务 ID。
返回值:
- `[]byte`
- `error`

### `func shouldInferIngressFunctionCallOutputPreviousResponseID(storeDisabled bool, turn int, signals ToolContinuationSignals, currentPreviousResponseID string, expectedPreviousResponseID string) bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1370)
- 作用: 处理 `shouldInferIngressFunctionCallOutputPreviousResponseID` 相关的内部逻辑。

参数:
- `storeDisabled` (`bool`): 参数 `storeDisabled`，类型 `bool`，具体语义需要结合调用上下文。
- `turn` (`int`): 参数 `turn`，类型 `int`，具体语义需要结合调用上下文。
- `signals` (`ToolContinuationSignals`): 参数 `signals`，类型 `ToolContinuationSignals`，具体语义需要结合调用上下文。
- `currentPreviousResponseID` (`string`): `currentPreviousResponseID` 对应的业务 ID。
- `expectedPreviousResponseID` (`string`): `expectedPreviousResponseID` 对应的业务 ID。
返回值:
- `bool`

### `func alignStoreDisabledPreviousResponseID(payload []byte, expectedPreviousResponseID string) ([]byte, bool, error)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1397)
- 作用: 处理 `alignStoreDisabledPreviousResponseID` 相关的内部逻辑。

参数:
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
- `expectedPreviousResponseID` (`string`): `expectedPreviousResponseID` 对应的业务 ID。
返回值:
- `[]byte`
- `bool`
- `error`

### `func cloneOpenAIWSPayloadBytes(payload []byte) []byte`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1427)
- 作用: 处理 `cloneOpenAIWSPayloadBytes` 相关的内部逻辑。

参数:
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `[]byte`

### `func cloneOpenAIWSRawMessages(items []json.RawMessage) []json.RawMessage`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1436)
- 作用: 处理 `cloneOpenAIWSRawMessages` 相关的内部逻辑。

参数:
- `items` (`[]json.RawMessage`): 参数 `items`，类型 `[]json.RawMessage`，具体语义需要结合调用上下文。
返回值:
- `[]json.RawMessage`

### `func normalizeOpenAIWSJSONForCompare(raw []byte) ([]byte, error)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1447)
- 作用: 处理 `normalizeOpenAIWSJSONForCompare` 相关的内部逻辑。

参数:
- `raw` (`[]byte`): 未经处理的原始输入字符串或字节数据。
返回值:
- `[]byte`
- `error`

### `func normalizeOpenAIWSJSONForCompareOrRaw(raw []byte) []byte`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1459)
- 作用: 处理 `normalizeOpenAIWSJSONForCompareOrRaw` 相关的内部逻辑。

参数:
- `raw` (`[]byte`): 未经处理的原始输入字符串或字节数据。
返回值:
- `[]byte`

### `func normalizeOpenAIWSPayloadWithoutInputAndPreviousResponseID(payload []byte) ([]byte, error)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1467)
- 作用: 处理 `normalizeOpenAIWSPayloadWithoutInputAndPreviousResponseID` 相关的内部逻辑。

参数:
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `[]byte`
- `error`

### `func openAIWSExtractNormalizedInputSequence(payload []byte) ([]json.RawMessage, bool, error)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1480)
- 作用: 处理 `openAIWSExtractNormalizedInputSequence` 相关的内部逻辑。

参数:
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `[]json.RawMessage`
- `bool`
- `error`

### `func openAIWSInputIsPrefixExtended(previousPayload, currentPayload []byte) (bool, error)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1506)
- 作用: 处理 `openAIWSInputIsPrefixExtended` 相关的内部逻辑。

参数:
- `previousPayload` (`[]byte`): 字节数据 `previousPayload`，通常是原始报文、二进制内容或序列化结果。
- `currentPayload` (`[]byte`): 字节数据 `currentPayload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `bool`
- `error`

### `func openAIWSRawItemsHasPrefix(items []json.RawMessage, prefix []json.RawMessage) bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1538)
- 作用: 处理 `openAIWSRawItemsHasPrefix` 相关的内部逻辑。

参数:
- `items` (`[]json.RawMessage`): 参数 `items`，类型 `[]json.RawMessage`，具体语义需要结合调用上下文。
- `prefix` (`[]json.RawMessage`): 参数 `prefix`，类型 `[]json.RawMessage`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func openAIWSRawItemsHasFunctionCallOutput(items []json.RawMessage) bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1555)
- 作用: 处理 `openAIWSRawItemsHasFunctionCallOutput` 相关的内部逻辑。

参数:
- `items` (`[]json.RawMessage`): 参数 `items`，类型 `[]json.RawMessage`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func buildOpenAIWSReplayInputSequence(previousFullInput []json.RawMessage, previousFullInputExists bool, currentPayload []byte, hasPreviousResponseID bool) ([]json.RawMessage, bool, error)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1564)
- 作用: 处理 `buildOpenAIWSReplayInputSequence` 相关的内部逻辑。

参数:
- `previousFullInput` (`[]json.RawMessage`): 参数 `previousFullInput`，类型 `[]json.RawMessage`，具体语义需要结合调用上下文。
- `previousFullInputExists` (`bool`): 参数 `previousFullInputExists`，类型 `bool`，具体语义需要结合调用上下文。
- `currentPayload` (`[]byte`): 字节数据 `currentPayload`，通常是原始报文、二进制内容或序列化结果。
- `hasPreviousResponseID` (`bool`): `hasPreviousResponseID` 对应的业务 ID。
返回值:
- `[]json.RawMessage`
- `bool`
- `error`

### `func setOpenAIWSPayloadInputSequence(payload []byte, fullInput []json.RawMessage, fullInputExists bool) ([]byte, error)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1592)
- 作用: 处理 `setOpenAIWSPayloadInputSequence` 相关的内部逻辑。

参数:
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
- `fullInput` (`[]json.RawMessage`): 参数 `fullInput`，类型 `[]json.RawMessage`，具体语义需要结合调用上下文。
- `fullInputExists` (`bool`): 参数 `fullInputExists`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `error`

### `func shouldKeepIngressPreviousResponseID(previousPayload []byte, currentPayload []byte, lastTurnResponseID string, hasFunctionCallOutput bool) (bool, string, error)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1612)
- 作用: 处理 `shouldKeepIngressPreviousResponseID` 相关的内部逻辑。

参数:
- `previousPayload` (`[]byte`): 字节数据 `previousPayload`，通常是原始报文、二进制内容或序列化结果。
- `currentPayload` (`[]byte`): 字节数据 `currentPayload`，通常是原始报文、二进制内容或序列化结果。
- `lastTurnResponseID` (`string`): `lastTurnResponseID` 对应的业务 ID。
- `hasFunctionCallOutput` (`bool`): 布尔控制参数 `hasFunctionCallOutput`，用于开关或条件判断。
返回值:
- `bool`
- `string`
- `error`

### `func buildOpenAIWSIngressPreviousTurnStrictState(payload []byte) (*openAIWSIngressPreviousTurnStrictState, error)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1654)
- 作用: 处理 `buildOpenAIWSIngressPreviousTurnStrictState` 相关的内部逻辑。

参数:
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `*openAIWSIngressPreviousTurnStrictState`
- `error`

### `func shouldKeepIngressPreviousResponseIDWithStrictState(previousState *openAIWSIngressPreviousTurnStrictState, currentPayload []byte, lastTurnResponseID string, hasFunctionCallOutput bool) (bool, string, error)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1667)
- 作用: 处理 `shouldKeepIngressPreviousResponseIDWithStrictState` 相关的内部逻辑。

参数:
- `previousState` (`*openAIWSIngressPreviousTurnStrictState`): 参数 `previousState`，类型 `*openAIWSIngressPreviousTurnStrictState`，具体语义需要结合调用上下文。
- `currentPayload` (`[]byte`): 字节数据 `currentPayload`，通常是原始报文、二进制内容或序列化结果。
- `lastTurnResponseID` (`string`): `lastTurnResponseID` 对应的业务 ID。
- `hasFunctionCallOutput` (`bool`): 布尔控制参数 `hasFunctionCallOutput`，用于开关或条件判断。
返回值:
- `bool`
- `string`
- `error`

### `func payloadAsJSON(payload map[string]any) string`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:3836)
- 作用: 处理 `payloadAsJSON` 相关的内部逻辑。

参数:
- `payload` (`map[string]any`): 参数 `payload`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func payloadAsJSONBytes(payload map[string]any) []byte`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:3840)
- 作用: 处理 `payloadAsJSONBytes` 相关的内部逻辑。

参数:
- `payload` (`map[string]any`): 参数 `payload`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `[]byte`

### `func isOpenAIWSTerminalEvent(eventType string) bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:3851)
- 作用: 处理 `isOpenAIWSTerminalEvent` 相关的内部逻辑。

参数:
- `eventType` (`string`): 参数 `eventType`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func isOpenAIWSTokenEvent(eventType string) bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:3860)
- 作用: 处理 `isOpenAIWSTokenEvent` 相关的内部逻辑。

参数:
- `eventType` (`string`): 参数 `eventType`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func replaceOpenAIWSMessageModel(message []byte, fromModel, toModel string) []byte`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:3881)
- 作用: 处理 `replaceOpenAIWSMessageModel` 相关的内部逻辑。

参数:
- `message` (`[]byte`): 错误信息、提示语或日志文本。
- `fromModel` (`string`): 参数 `fromModel`，类型 `string`，具体语义需要结合调用上下文。
- `toModel` (`string`): 参数 `toModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]byte`

### `func populateOpenAIUsageFromResponseJSON(body []byte, usage *OpenAIUsage)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:3911)
- 作用: 处理 `populateOpenAIUsageFromResponseJSON` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `usage` (`*OpenAIUsage`): 参数 `usage`，类型 `*OpenAIUsage`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func getOpenAIGroupIDFromContext(c *gin.Context) int64`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:3926)
- 作用: 处理 `getOpenAIGroupIDFromContext` 相关的内部逻辑。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
返回值:
- `int64`

### `func classifyOpenAIWSAcquireError(err error) string`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:4031)
- 作用: 处理 `classifyOpenAIWSAcquireError` 相关的内部逻辑。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func isOpenAIWSRateLimitError(codeRaw, errTypeRaw, msgRaw string) bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:4062)
- 作用: 处理 `isOpenAIWSRateLimitError` 相关的内部逻辑。

参数:
- `codeRaw` (`string`): 参数 `codeRaw`，类型 `string`，具体语义需要结合调用上下文。
- `errTypeRaw` (`string`): 参数 `errTypeRaw`，类型 `string`，具体语义需要结合调用上下文。
- `msgRaw` (`string`): 参数 `msgRaw`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func classifyOpenAIWSErrorEventFromRaw(codeRaw, errTypeRaw, msgRaw string) (string, bool)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:4092)
- 作用: 处理 `classifyOpenAIWSErrorEventFromRaw` 相关的内部逻辑。

参数:
- `codeRaw` (`string`): 参数 `codeRaw`，类型 `string`，具体语义需要结合调用上下文。
- `errTypeRaw` (`string`): 参数 `errTypeRaw`，类型 `string`，具体语义需要结合调用上下文。
- `msgRaw` (`string`): 参数 `msgRaw`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `bool`

### `func classifyOpenAIWSErrorEvent(message []byte) (string, bool)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:4138)
- 作用: 处理 `classifyOpenAIWSErrorEvent` 相关的内部逻辑。

参数:
- `message` (`[]byte`): 错误信息、提示语或日志文本。
返回值:
- `string`
- `bool`

### `func openAIWSErrorHTTPStatusFromRaw(codeRaw, errTypeRaw string) int`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:4145)
- 作用: 处理 `openAIWSErrorHTTPStatusFromRaw` 相关的内部逻辑。

参数:
- `codeRaw` (`string`): 参数 `codeRaw`，类型 `string`，具体语义需要结合调用上下文。
- `errTypeRaw` (`string`): 参数 `errTypeRaw`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `int`

### `func openAIWSErrorHTTPStatus(message []byte) int`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:4169)
- 作用: 处理 `openAIWSErrorHTTPStatus` 相关的内部逻辑。

参数:
- `message` (`[]byte`): 错误信息、提示语或日志文本。
返回值:
- `int`

## backend/internal/service/openai_ws_pool.go

### `func newOpenAIWSConn(id string, _ int64, ws openAIWSClientConn, handshakeHeaders http.Header) *openAIWSConn`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:242)
- 作用: 处理 `newOpenAIWSConn` 相关的内部逻辑。

参数:
- `id` (`string`): 通用主键或业务 ID，类型为 `string`。
- `_` (`int64`): 参数 `_`，类型 `int64`，具体语义需要结合调用上下文。
- `ws` (`openAIWSClientConn`): 参数 `ws`，类型 `openAIWSClientConn`，具体语义需要结合调用上下文。
- `handshakeHeaders` (`http.Header`): 参数 `handshakeHeaders`，类型 `http.Header`，具体语义需要结合调用上下文。
返回值:
- `*openAIWSConn`

### `func newOpenAIWSConnPool(cfg *config.Config) *openAIWSConnPool`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:567)
- 作用: 处理 `newOpenAIWSConnPool` 相关的内部逻辑。

参数:
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*openAIWSConnPool`

### `func accountPoolLoadLocked(ap *openAIWSAccountPool) (inflight int, waiters int)`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1249)
- 作用: 处理 `accountPoolLoadLocked` 相关的内部逻辑。

参数:
- `ap` (`*openAIWSAccountPool`): 参数 `ap`，类型 `*openAIWSAccountPool`，具体语义需要结合调用上下文。
返回值:
- `inflight int`
- `waiters int`

### `func cloneOpenAIWSAcquireRequest(req openAIWSAcquireRequest) openAIWSAcquireRequest`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1665)
- 作用: 处理 `cloneOpenAIWSAcquireRequest` 相关的内部逻辑。

参数:
- `req` (`openAIWSAcquireRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `openAIWSAcquireRequest`

### `func cloneOpenAIWSAcquireRequestPtr(req *openAIWSAcquireRequest) *openAIWSAcquireRequest`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1674)
- 作用: 处理 `cloneOpenAIWSAcquireRequestPtr` 相关的内部逻辑。

参数:
- `req` (`*openAIWSAcquireRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*openAIWSAcquireRequest`

### `func cloneHeader(src http.Header) http.Header`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1682)
- 作用: 处理 `cloneHeader` 相关的内部逻辑。

参数:
- `src` (`http.Header`): 参数 `src`，类型 `http.Header`，具体语义需要结合调用上下文。
返回值:
- `http.Header`

### `func closeOpenAIWSConns(conns []*openAIWSConn)`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1699)
- 作用: 处理 `closeOpenAIWSConns` 相关的内部逻辑。

参数:
- `conns` (`[]*openAIWSConn`): 参数 `conns`，类型 `[]*openAIWSConn`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func stringsTrim(value string) string`

- 定义位置: [backend/internal/service/openai_ws_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_pool.go:1711)
- 作用: 处理 `stringsTrim` 相关的内部逻辑。

参数:
- `value` (`string`): 待写入、待解析或待比较的值。
返回值:
- `string`

## backend/internal/service/openai_ws_protocol_resolver.go

### `func NewOpenAIWSProtocolResolver(cfg *config.Config) OpenAIWSProtocolResolver`

- 定义位置: [backend/internal/service/openai_ws_protocol_resolver.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_protocol_resolver.go:31)
- 作用: NewOpenAIWSProtocolResolver 创建默认协议决策器。
- 源码注释: NewOpenAIWSProtocolResolver 创建默认协议决策器。

参数:
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `OpenAIWSProtocolResolver`

### `func openAIWSHTTPDecision(reason string) OpenAIWSProtocolDecision`

- 定义位置: [backend/internal/service/openai_ws_protocol_resolver.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_protocol_resolver.go:115)
- 作用: 处理 `openAIWSHTTPDecision` 相关的内部逻辑。

参数:
- `reason` (`string`): 参数 `reason`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `OpenAIWSProtocolDecision`

## backend/internal/service/openai_ws_state_store.go

### `func NewOpenAIWSStateStore(cache GatewayCache) OpenAIWSStateStore`

- 定义位置: [backend/internal/service/openai_ws_state_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_state_store.go:82)
- 作用: NewOpenAIWSStateStore 创建默认 WS 状态存储。
- 源码注释: NewOpenAIWSStateStore 创建默认 WS 状态存储。

参数:
- `cache` (`GatewayCache`): 参数 `cache`，类型 `GatewayCache`，具体语义需要结合调用上下文。
返回值:
- `OpenAIWSStateStore`

### `func cleanupExpiredAccountBindings(bindings map[string]openAIWSAccountBinding, now time.Time, maxScan int)`

- 定义位置: [backend/internal/service/openai_ws_state_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_state_store.go:333)
- 作用: 处理 `cleanupExpiredAccountBindings` 相关的内部逻辑。

参数:
- `bindings` (`map[string]openAIWSAccountBinding`): 参数 `bindings`，类型 `map[string]openAIWSAccountBinding`，具体语义需要结合调用上下文。
- `now` (`time.Time`): 当前时间。
- `maxScan` (`int`): 参数 `maxScan`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func cleanupExpiredConnBindings(bindings map[string]openAIWSConnBinding, now time.Time, maxScan int)`

- 定义位置: [backend/internal/service/openai_ws_state_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_state_store.go:349)
- 作用: 处理 `cleanupExpiredConnBindings` 相关的内部逻辑。

参数:
- `bindings` (`map[string]openAIWSConnBinding`): 参数 `bindings`，类型 `map[string]openAIWSConnBinding`，具体语义需要结合调用上下文。
- `now` (`time.Time`): 当前时间。
- `maxScan` (`int`): 参数 `maxScan`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func cleanupExpiredTurnStateBindings(bindings map[string]openAIWSTurnStateBinding, now time.Time, maxScan int)`

- 定义位置: [backend/internal/service/openai_ws_state_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_state_store.go:365)
- 作用: 处理 `cleanupExpiredTurnStateBindings` 相关的内部逻辑。

参数:
- `bindings` (`map[string]openAIWSTurnStateBinding`): 参数 `bindings`，类型 `map[string]openAIWSTurnStateBinding`，具体语义需要结合调用上下文。
- `now` (`time.Time`): 当前时间。
- `maxScan` (`int`): 参数 `maxScan`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func cleanupExpiredSessionConnBindings(bindings map[string]openAIWSSessionConnBinding, now time.Time, maxScan int)`

- 定义位置: [backend/internal/service/openai_ws_state_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_state_store.go:381)
- 作用: 处理 `cleanupExpiredSessionConnBindings` 相关的内部逻辑。

参数:
- `bindings` (`map[string]openAIWSSessionConnBinding`): 参数 `bindings`，类型 `map[string]openAIWSSessionConnBinding`，具体语义需要结合调用上下文。
- `now` (`time.Time`): 当前时间。
- `maxScan` (`int`): 参数 `maxScan`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func ensureBindingCapacity(bindings map[string]T, incomingKey string, maxEntries int)`

- 定义位置: [backend/internal/service/openai_ws_state_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_state_store.go:397)
- 作用: 处理 `ensureBindingCapacity` 相关的内部逻辑。

参数:
- `bindings` (`map[string]T`): 参数 `bindings`，类型 `map[string]T`，具体语义需要结合调用上下文。
- `incomingKey` (`string`): 参数 `incomingKey`，类型 `string`，具体语义需要结合调用上下文。
- `maxEntries` (`int`): 参数 `maxEntries`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func normalizeOpenAIWSResponseID(responseID string) string`

- 定义位置: [backend/internal/service/openai_ws_state_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_state_store.go:411)
- 作用: 处理 `normalizeOpenAIWSResponseID` 相关的内部逻辑。

参数:
- `responseID` (`string`): `responseID` 对应的业务 ID。
返回值:
- `string`

### `func openAIWSResponseAccountCacheKey(responseID string) string`

- 定义位置: [backend/internal/service/openai_ws_state_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_state_store.go:415)
- 作用: 处理 `openAIWSResponseAccountCacheKey` 相关的内部逻辑。

参数:
- `responseID` (`string`): `responseID` 对应的业务 ID。
返回值:
- `string`

### `func normalizeOpenAIWSTTL(ttl time.Duration) time.Duration`

- 定义位置: [backend/internal/service/openai_ws_state_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_state_store.go:420)
- 作用: 处理 `normalizeOpenAIWSTTL` 相关的内部逻辑。

参数:
- `ttl` (`time.Duration`): 缓存、锁或会话的存活时间。
返回值:
- `time.Duration`

### `func openAIWSSessionTurnStateKey(groupID int64, sessionHash string) string`

- 定义位置: [backend/internal/service/openai_ws_state_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_state_store.go:427)
- 作用: 处理 `openAIWSSessionTurnStateKey` 相关的内部逻辑。

参数:
- `groupID` (`int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
返回值:
- `string`

### `func withOpenAIWSStateStoreRedisTimeout(ctx context.Context) (context.Context, context.CancelFunc)`

- 定义位置: [backend/internal/service/openai_ws_state_store.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_state_store.go:435)
- 作用: 处理 `withOpenAIWSStateStoreRedisTimeout` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `context.Context`
- `context.CancelFunc`

## backend/internal/service/openai_ws_v2_passthrough_adapter.go

### `func openAIWSPassthroughPolicyModelForFrame(account *Account, payload []byte) string`

- 定义位置: [backend/internal/service/openai_ws_v2_passthrough_adapter.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_v2_passthrough_adapter.go:84)
- 作用: openAIWSPassthroughPolicyModelForFrame returns the upstream-perspective model name that should be passed to evaluateOpenAIFastPolicy for a single passthrough WS frame. Mirrors the HTTP-side normalization (account.GetMappedModel + normalizeOpenAIModelForUpstream) so the WS path matches model whitelists identically.
- 源码注释: openAIWSPassthroughPolicyModelForFrame returns the upstream-perspective model name that should be passed to evaluateOpenAIFastPolicy for a single passthrough WS frame. Mirrors the HTTP-side normalization (account.GetMappedModel + normalizeOpenAIModelForUpstream) so the WS path matches model whitelists identically.

参数:
- `account` (`*Account`): 账号对象。
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `string`

### `func openAIWSPassthroughPolicyModelFromSessionFrame(account *Account, payload []byte) string`

- 定义位置: [backend/internal/service/openai_ws_v2_passthrough_adapter.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_v2_passthrough_adapter.go:112)
- 作用: openAIWSPassthroughPolicyModelFromSessionFrame returns the upstream model derived from a session.update frame's session.model field. Returns "" when the frame is not a session.update event or carries no session.model. Used by the per-frame policy filter (client→upstream direction) to keep capturedSessionModel in sync with the session-level model the client may rotate mid-session. Realtime / Responses WS lets the client change the session model after the WS handshake via: {"type":"session.update","session":{"model":"gpt-5.5", ...}} If we only capture the model from the very first frame, a client can ship gpt-4o on the first response.create (whitelisted as pass), then session.update to gpt-5.5, then send response.create without "model" so the per-frame resolver returns "" and the stale capturedSessionModel falls back to gpt-4o — defeating the gpt-5.5 fast-policy filter.
- 源码注释: openAIWSPassthroughPolicyModelFromSessionFrame returns the upstream model derived from a session.update frame's session.model field. Returns "" when the frame is not a session.update event or carries no session.model. Used by the per-frame policy filter (client→upstream direction) to keep capturedSessionModel in sync with the session-level model the client may rotate mid-session. Realtime / Responses WS lets the client change the session model after the WS handshake via: {"type":"session.update","session":{"model":"gpt-5.5", ...}} If we only capture the model from the very first frame, a client can ship gpt-4o on the first response.create (whitelisted as pass), then session.update to gpt-5.5, then send response.create without "model" so the per-frame resolver returns "" and the stale capturedSessionModel falls back to gpt-4o — defeating the gpt-5.5 fast-policy filter.

参数:
- `account` (`*Account`): 账号对象。
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `string`

### `func newOpenAIWSPassthroughUsageMeta(initialRequestModel string, firstFrame []byte) *openAIWSPassthroughUsageMeta`

- 定义位置: [backend/internal/service/openai_ws_v2_passthrough_adapter.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_v2_passthrough_adapter.go:135)
- 作用: 处理 `newOpenAIWSPassthroughUsageMeta` 相关的内部逻辑。

参数:
- `initialRequestModel` (`string`): 参数 `initialRequestModel`，类型 `string`，具体语义需要结合调用上下文。
- `firstFrame` (`[]byte`): 字节数据 `firstFrame`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `*openAIWSPassthroughUsageMeta`

### `func openAIWSPassthroughRequestModelForFrame(payload []byte) string`

- 定义位置: [backend/internal/service/openai_ws_v2_passthrough_adapter.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_v2_passthrough_adapter.go:180)
- 作用: 处理 `openAIWSPassthroughRequestModelForFrame` 相关的内部逻辑。

参数:
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `string`

### `func openAIWSPassthroughRequestModelFromSessionFrame(payload []byte) string`

- 定义位置: [backend/internal/service/openai_ws_v2_passthrough_adapter.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_v2_passthrough_adapter.go:187)
- 作用: 处理 `openAIWSPassthroughRequestModelFromSessionFrame` 相关的内部逻辑。

参数:
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `string`

### `func openaiwsv2RelayMessageTypeName(msgType coderws.MessageType) string`

- 定义位置: [backend/internal/service/openai_ws_v2_passthrough_adapter.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_v2_passthrough_adapter.go:646)
- 作用: 处理 `openaiwsv2RelayMessageTypeName` 相关的内部逻辑。

参数:
- `msgType` (`coderws.MessageType`): 参数 `msgType`，类型 `coderws.MessageType`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func relayErrorText(err error) string`

- 定义位置: [backend/internal/service/openai_ws_v2_passthrough_adapter.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_v2_passthrough_adapter.go:657)
- 作用: 处理 `relayErrorText` 相关的内部逻辑。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func openAIWSFirstTokenMsForLog(firstTokenMs *int) int`

- 定义位置: [backend/internal/service/openai_ws_v2_passthrough_adapter.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_v2_passthrough_adapter.go:664)
- 作用: 处理 `openAIWSFirstTokenMsForLog` 相关的内部逻辑。

参数:
- `firstTokenMs` (`*int`): 参数 `firstTokenMs`，类型 `*int`，具体语义需要结合调用上下文。
返回值:
- `int`

### `func logOpenAIWSV2Passthrough(format string, args ...any)`

- 定义位置: [backend/internal/service/openai_ws_v2_passthrough_adapter.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_v2_passthrough_adapter.go:671)
- 作用: 处理 `logOpenAIWSV2Passthrough` 相关的内部逻辑。

参数:
- `format` (`string`): 参数 `format`，类型 `string`，具体语义需要结合调用上下文。
- `args` (`...any`): 参数 `args`，类型 `...any`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

## backend/internal/service/ops_advisory_lock.go

### `func hashAdvisoryLockID(key string) int64`

- 定义位置: [backend/internal/service/ops_advisory_lock.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_advisory_lock.go:10)
- 作用: 处理 `hashAdvisoryLockID` 相关的内部逻辑。

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `int64`

### `func tryAcquireDBAdvisoryLock(ctx context.Context, db *sql.DB, lockID int64) (func(), bool)`

- 定义位置: [backend/internal/service/ops_advisory_lock.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_advisory_lock.go:16)
- 作用: 处理 `tryAcquireDBAdvisoryLock` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `db` (`*sql.DB`): 参数 `db`，类型 `*sql.DB`，具体语义需要结合调用上下文。
- `lockID` (`int64`): `lockID` 对应的业务 ID。
返回值:
- `func()`
- `bool`

## backend/internal/service/ops_aggregation_service.go

### `func NewOpsAggregationService(opsRepo OpsRepository, settingRepo SettingRepository, db *sql.DB, redisClient *redis.Client, cfg *config.Config) *OpsAggregationService`

- 定义位置: [backend/internal/service/ops_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_aggregation_service.go:74)
- 作用: 构造 `OpsAggregationService` 实例。

参数:
- `opsRepo` (`OpsRepository`): 参数 `opsRepo`，类型 `OpsRepository`，具体语义需要结合调用上下文。
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `db` (`*sql.DB`): 参数 `db`，类型 `*sql.DB`，具体语义需要结合调用上下文。
- `redisClient` (`*redis.Client`): 参数 `redisClient`，类型 `*redis.Client`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*OpsAggregationService`

### `func utcFloorToHour(t time.Time) time.Time`

- 定义位置: [backend/internal/service/ops_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_aggregation_service.go:433)
- 作用: 处理 `utcFloorToHour` 相关的内部逻辑。

参数:
- `t` (`time.Time`): 时间参数 `t`。
返回值:
- `time.Time`

### `func utcFloorToDay(t time.Time) time.Time`

- 定义位置: [backend/internal/service/ops_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_aggregation_service.go:437)
- 作用: 处理 `utcFloorToDay` 相关的内部逻辑。

参数:
- `t` (`time.Time`): 时间参数 `t`。
返回值:
- `time.Time`

### `func minTime(a, b time.Time) time.Time`

- 定义位置: [backend/internal/service/ops_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_aggregation_service.go:443)
- 作用: 处理 `minTime` 相关的内部逻辑。

参数:
- `a` (`time.Time`): 时间参数 `a`。
- `b` (`time.Time`): 时间参数 `b`。
返回值:
- `time.Time`

## backend/internal/service/ops_alert_evaluator_service.go

### `func NewOpsAlertEvaluatorService(opsService *OpsService, opsRepo OpsRepository, emailService *EmailService, redisClient *redis.Client, cfg *config.Config) *OpsAlertEvaluatorService`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:64)
- 作用: 构造 `OpsAlertEvaluatorService` 实例。

参数:
- `opsService` (`*OpsService`): 参数 `opsService`，类型 `*OpsService`，具体语义需要结合调用上下文。
- `opsRepo` (`OpsRepository`): 参数 `opsRepo`，类型 `OpsRepository`，具体语义需要结合调用上下文。
- `emailService` (`*EmailService`): 参数 `emailService`，类型 `*EmailService`，具体语义需要结合调用上下文。
- `redisClient` (`*redis.Client`): 参数 `redisClient`，类型 `*redis.Client`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*OpsAlertEvaluatorService`

### `func requiredSustainedBreaches(sustainedMinutes int, interval time.Duration) int`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:374)
- 作用: 处理 `requiredSustainedBreaches` 相关的内部逻辑。

参数:
- `sustainedMinutes` (`int`): 参数 `sustainedMinutes`，类型 `int`，具体语义需要结合调用上下文。
- `interval` (`time.Duration`): 参数 `interval`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `int`

### `func parseOpsAlertRuleScope(filters map[string]any) (platform string, groupID *int64, region *string)`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:388)
- 作用: 处理 `parseOpsAlertRuleScope` 相关的内部逻辑。

参数:
- `filters` (`map[string]any`): 筛选条件。
返回值:
- `platform string`
- `groupID *int64`
- `region *string`

### `func compareMetric(value float64, operator string, threshold float64) bool`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:588)
- 作用: 处理 `compareMetric` 相关的内部逻辑。

参数:
- `value` (`float64`): 待写入、待解析或待比较的值。
- `operator` (`string`): 参数 `operator`，类型 `string`，具体语义需要结合调用上下文。
- `threshold` (`float64`): 参数 `threshold`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func buildOpsAlertDimensions(platform string, groupID *int64) map[string]any`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:607)
- 作用: 处理 `buildOpsAlertDimensions` 相关的内部逻辑。

参数:
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `groupID` (`*int64`): 目标分组 ID。
返回值:
- `map[string]any`

### `func buildOpsAlertDescription(rule *OpsAlertRule, value float64, windowMinutes int, platform string, groupID *int64) string`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:621)
- 作用: 处理 `buildOpsAlertDescription` 相关的内部逻辑。

参数:
- `rule` (`*OpsAlertRule`): 参数 `rule`，类型 `*OpsAlertRule`，具体语义需要结合调用上下文。
- `value` (`float64`): 待写入、待解析或待比较的值。
- `windowMinutes` (`int`): 参数 `windowMinutes`，类型 `int`，具体语义需要结合调用上下文。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `groupID` (`*int64`): 目标分组 ID。
返回值:
- `string`

### `func buildOpsAlertEmailBody(rule *OpsAlertRule, event *OpsAlertEvent) string`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:702)
- 作用: 处理 `buildOpsAlertEmailBody` 相关的内部逻辑。

参数:
- `rule` (`*OpsAlertRule`): 参数 `rule`，类型 `*OpsAlertRule`，具体语义需要结合调用上下文。
- `event` (`*OpsAlertEvent`): 参数 `event`，类型 `*OpsAlertEvent`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func shouldSendOpsAlertEmailByMinSeverity(minSeverity string, ruleSeverity string) bool`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:735)
- 作用: 处理 `shouldSendOpsAlertEmailByMinSeverity` 相关的内部逻辑。

参数:
- `minSeverity` (`string`): 参数 `minSeverity`，类型 `string`，具体语义需要结合调用上下文。
- `ruleSeverity` (`string`): 参数 `ruleSeverity`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func opsEmailSeverityForOps(severity string) string`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:759)
- 作用: 处理 `opsEmailSeverityForOps` 相关的内部逻辑。

参数:
- `severity` (`string`): 参数 `severity`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func isOpsAlertSilenced(now time.Time, rule *OpsAlertRule, event *OpsAlertEvent, silencing OpsAlertSilencingSettings) bool`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:770)
- 作用: 处理 `isOpsAlertSilenced` 相关的内部逻辑。

参数:
- `now` (`time.Time`): 当前时间。
- `rule` (`*OpsAlertRule`): 参数 `rule`，类型 `*OpsAlertRule`，具体语义需要结合调用上下文。
- `event` (`*OpsAlertEvent`): 参数 `event`，类型 `*OpsAlertEvent`，具体语义需要结合调用上下文。
- `silencing` (`OpsAlertSilencingSettings`): 参数 `silencing`，类型 `OpsAlertSilencingSettings`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func htmlEscape(s string) string`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:909)
- 作用: 处理 `htmlEscape` 相关的内部逻辑。

参数:
- `s` (`string`): 参数 `s`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func newSlidingWindowLimiter(limit int, window time.Duration) *slidingWindowLimiter`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:927)
- 作用: 处理 `newSlidingWindowLimiter` 相关的内部逻辑。

参数:
- `limit` (`int`): 参数 `limit`，类型 `int`，具体语义需要结合调用上下文。
- `window` (`time.Duration`): 参数 `window`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `*slidingWindowLimiter`

### `func computeGroupAvailableRatio(group *GroupAvailability) float64`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:969)
- 作用: computeGroupAvailableRatio returns the available percentage for a group. Formula: (AvailableCount / TotalAccounts) * 100. Returns 0 when TotalAccounts is 0.
- 源码注释: computeGroupAvailableRatio returns the available percentage for a group. Formula: (AvailableCount / TotalAccounts) * 100. Returns 0 when TotalAccounts is 0.

参数:
- `group` (`*GroupAvailability`): 分组对象。
返回值:
- `float64`

### `func countAccountsByCondition(accounts map[int64]*AccountAvailability, condition func(*AccountAvailability) bool) int64`

- 定义位置: [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:977)
- 作用: countAccountsByCondition counts accounts that satisfy the given condition.
- 源码注释: countAccountsByCondition counts accounts that satisfy the given condition.

参数:
- `accounts` (`map[int64]*AccountAvailability`): 账号对象集合。
- `condition` (`func(*AccountAvailability) bool`): 参数 `condition`，类型 `func(*AccountAvailability) bool`，具体语义需要结合调用上下文。
返回值:
- `int64`

## backend/internal/service/ops_cleanup_executor.go

### `func opsCleanupPlan(now time.Time, days int) (cutoff time.Time, truncate, ok bool)`

- 定义位置: [backend/internal/service/ops_cleanup_executor.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_cleanup_executor.go:56)
- 作用: opsCleanupPlan 把"保留天数"翻译成具体的清理动作。 - days < 0  → 跳过该项清理（ok=false），保留兼容老数据 - days == 0 → TRUNCATE TABLE（O(1) 全清），truncate=true - days > 0  → 批量 DELETE 早于 now-N天 的行，cutoff = now - N 天
- 源码注释: opsCleanupPlan 把"保留天数"翻译成具体的清理动作。 - days < 0  → 跳过该项清理（ok=false），保留兼容老数据 - days == 0 → TRUNCATE TABLE（O(1) 全清），truncate=true - days > 0  → 批量 DELETE 早于 now-N天 的行，cutoff = now - N 天

参数:
- `now` (`time.Time`): 当前时间。
- `days` (`int`): 参数 `days`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `cutoff time.Time`
- `truncate bool`
- `ok bool`

### `func opsCleanupRunOne(ctx context.Context, db *sql.DB, truncate bool, cutoff time.Time, table, timeCol string, castDate bool, batchSize int) (int64, error)`

- 定义位置: [backend/internal/service/ops_cleanup_executor.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_cleanup_executor.go:66)
- 作用: 处理 `opsCleanupRunOne` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `db` (`*sql.DB`): 参数 `db`，类型 `*sql.DB`，具体语义需要结合调用上下文。
- `truncate` (`bool`): 参数 `truncate`，类型 `bool`，具体语义需要结合调用上下文。
- `cutoff` (`time.Time`): 时间参数 `cutoff`。
- `table` (`string`): 参数 `table`，类型 `string`，具体语义需要结合调用上下文。
- `timeCol` (`string`): 参数 `timeCol`，类型 `string`，具体语义需要结合调用上下文。
- `castDate` (`bool`): 参数 `castDate`，类型 `bool`，具体语义需要结合调用上下文。
- `batchSize` (`int`): 参数 `batchSize`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `int64`
- `error`

### `func deleteOldRowsByID(ctx context.Context, db *sql.DB, table string, timeColumn string, cutoff time.Time, batchSize int, castCutoffToDate bool) (int64, error)`

- 定义位置: [backend/internal/service/ops_cleanup_executor.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_cleanup_executor.go:81)
- 作用: 处理 `deleteOldRowsByID` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `db` (`*sql.DB`): 参数 `db`，类型 `*sql.DB`，具体语义需要结合调用上下文。
- `table` (`string`): 参数 `table`，类型 `string`，具体语义需要结合调用上下文。
- `timeColumn` (`string`): 参数 `timeColumn`，类型 `string`，具体语义需要结合调用上下文。
- `cutoff` (`time.Time`): 时间参数 `cutoff`。
- `batchSize` (`int`): 参数 `batchSize`，类型 `int`，具体语义需要结合调用上下文。
- `castCutoffToDate` (`bool`): 参数 `castCutoffToDate`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `int64`
- `error`

### `func truncateOpsTable(ctx context.Context, db *sql.DB, table string) (int64, error)`

- 定义位置: [backend/internal/service/ops_cleanup_executor.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_cleanup_executor.go:135)
- 作用: truncateOpsTable 用 TRUNCATE TABLE 清空指定表，先 SELECT COUNT(*) 取得清空前行数用于 heartbeat。
- 源码注释: truncateOpsTable 用 TRUNCATE TABLE 清空指定表，先 SELECT COUNT(*) 取得清空前行数用于 heartbeat。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `db` (`*sql.DB`): 参数 `db`，类型 `*sql.DB`，具体语义需要结合调用上下文。
- `table` (`string`): 参数 `table`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `int64`
- `error`

### `func isMissingRelationError(err error) bool`

- 定义位置: [backend/internal/service/ops_cleanup_executor.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_cleanup_executor.go:158)
- 作用: 处理 `isMissingRelationError` 相关的内部逻辑。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `bool`

## backend/internal/service/ops_cleanup_service.go

### `func NewOpsCleanupService(opsRepo OpsRepository, db *sql.DB, redisClient *redis.Client, cfg *config.Config, channelMonitorSvc *ChannelMonitorService, settingRepo SettingRepository) *OpsCleanupService`

- 定义位置: [backend/internal/service/ops_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_cleanup_service.go:66)
- 作用: 构造 `OpsCleanupService` 实例。

参数:
- `opsRepo` (`OpsRepository`): 参数 `opsRepo`，类型 `OpsRepository`，具体语义需要结合调用上下文。
- `db` (`*sql.DB`): 参数 `db`，类型 `*sql.DB`，具体语义需要结合调用上下文。
- `redisClient` (`*redis.Client`): 参数 `redisClient`，类型 `*redis.Client`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `channelMonitorSvc` (`*ChannelMonitorService`): 参数 `channelMonitorSvc`，类型 `*ChannelMonitorService`，具体语义需要结合调用上下文。
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
返回值:
- `*OpsCleanupService`

## backend/internal/service/ops_health_score.go

### `func computeDashboardHealthScore(now time.Time, overview *OpsDashboardOverview) int`

- 定义位置: [backend/internal/service/ops_health_score.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_health_score.go:15)
- 作用: computeDashboardHealthScore computes a 0-100 health score from the metrics returned by the dashboard overview. Design goals: - Backend-owned scoring (UI only displays). - Layered scoring: Business Health (70%) + Infrastructure Health (30%) - Avoids double-counting (e.g., DB failure affects both infra and business metrics) - Conservative + stable: penalize clear degradations; avoid overreacting to missing/idle data.
- 源码注释: computeDashboardHealthScore computes a 0-100 health score from the metrics returned by the dashboard overview. Design goals: - Backend-owned scoring (UI only displays). - Layered scoring: Business Health (70%) + Infrastructure Health (30%) - Avoids double-counting (e.g., DB failure affects both infra and business metrics) - Conservative + stable: penalize clear degradations; avoid overreacting to missing/idle data.

参数:
- `now` (`time.Time`): 当前时间。
- `overview` (`*OpsDashboardOverview`): 参数 `overview`，类型 `*OpsDashboardOverview`，具体语义需要结合调用上下文。
返回值:
- `int`

### `func computeBusinessHealth(overview *OpsDashboardOverview) float64`

- 定义位置: [backend/internal/service/ops_health_score.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_health_score.go:36)
- 作用: computeBusinessHealth calculates business health score (0-100) Components: Error Rate (50%) + TTFT (50%)
- 源码注释: computeBusinessHealth calculates business health score (0-100) Components: Error Rate (50%) + TTFT (50%)

参数:
- `overview` (`*OpsDashboardOverview`): 参数 `overview`，类型 `*OpsDashboardOverview`，具体语义需要结合调用上下文。
返回值:
- `float64`

### `func computeInfraHealth(now time.Time, overview *OpsDashboardOverview) float64`

- 定义位置: [backend/internal/service/ops_health_score.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_health_score.go:71)
- 作用: computeInfraHealth calculates infrastructure health score (0-100) Components: Storage (40%) + Compute Resources (30%) + Background Jobs (30%)
- 源码注释: computeInfraHealth calculates infrastructure health score (0-100) Components: Storage (40%) + Compute Resources (30%) + Background Jobs (30%)

参数:
- `now` (`time.Time`): 当前时间。
- `overview` (`*OpsDashboardOverview`): 参数 `overview`，类型 `*OpsDashboardOverview`，具体语义需要结合调用上下文。
返回值:
- `float64`

### `func clampFloat64(v float64, min float64, max float64) float64`

- 定义位置: [backend/internal/service/ops_health_score.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_health_score.go:135)
- 作用: 处理 `clampFloat64` 相关的内部逻辑。

参数:
- `v` (`float64`): 参数 `v`，类型 `float64`，具体语义需要结合调用上下文。
- `min` (`float64`): 参数 `min`，类型 `float64`，具体语义需要结合调用上下文。
- `max` (`float64`): 参数 `max`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `float64`

## backend/internal/service/ops_log_runtime.go

### `func defaultOpsRuntimeLogConfig(cfg *config.Config) *OpsRuntimeLogConfig`

- 定义位置: [backend/internal/service/ops_log_runtime.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_log_runtime.go:16)
- 作用: 处理 `defaultOpsRuntimeLogConfig` 相关的内部逻辑。

参数:
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*OpsRuntimeLogConfig`

### `func normalizeOpsRuntimeLogConfig(cfg *OpsRuntimeLogConfig, defaults *OpsRuntimeLogConfig)`

- 定义位置: [backend/internal/service/ops_log_runtime.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_log_runtime.go:41)
- 作用: 处理 `normalizeOpsRuntimeLogConfig` 相关的内部逻辑。

参数:
- `cfg` (`*OpsRuntimeLogConfig`): 配置对象，提供当前流程所需的运行参数。
- `defaults` (`*OpsRuntimeLogConfig`): 参数 `defaults`，类型 `*OpsRuntimeLogConfig`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func validateOpsRuntimeLogConfig(cfg *OpsRuntimeLogConfig) error`

- 定义位置: [backend/internal/service/ops_log_runtime.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_log_runtime.go:64)
- 作用: 处理 `validateOpsRuntimeLogConfig` 相关的内部逻辑。

参数:
- `cfg` (`*OpsRuntimeLogConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `error`

### `func applyOpsRuntimeLogConfig(cfg *OpsRuntimeLogConfig) error`

- 定义位置: [backend/internal/service/ops_log_runtime.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_log_runtime.go:215)
- 作用: 处理 `applyOpsRuntimeLogConfig` 相关的内部逻辑。

参数:
- `cfg` (`*OpsRuntimeLogConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `error`

## backend/internal/service/ops_metrics_collector.go

### `func NewOpsMetricsCollector(opsRepo OpsRepository, settingRepo SettingRepository, accountRepo AccountRepository, concurrencyService *ConcurrencyService, db *sql.DB, redisClient *redis.Client, cfg *config.Config) *OpsMetricsCollector`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:65)
- 作用: 构造 `OpsMetricsCollector` 实例。

参数:
- `opsRepo` (`OpsRepository`): 参数 `opsRepo`，类型 `OpsRepository`，具体语义需要结合调用上下文。
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `concurrencyService` (`*ConcurrencyService`): 参数 `concurrencyService`，类型 `*ConcurrencyService`，具体语义需要结合调用上下文。
- `db` (`*sql.DB`): 参数 `db`，类型 `*sql.DB`，具体语义需要结合调用上下文。
- `redisClient` (`*redis.Client`): 参数 `redisClient`，类型 `*redis.Client`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*OpsMetricsCollector`

### `func readCgroupMemoryBytes() (usedBytes uint64, totalBytes uint64, ok bool)`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:696)
- 作用: 处理 `readCgroupMemoryBytes` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `usedBytes uint64`
- `totalBytes uint64`
- `ok bool`

### `func readCgroupCPUUsageNanos() (usageNanos uint64, ok bool)`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:727)
- 作用: 处理 `readCgroupCPUUsageNanos` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `usageNanos uint64`
- `ok bool`

### `func readCgroupCPULimitCores() float64`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:755)
- 作用: 处理 `readCgroupCPULimitCores` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `float64`

### `func readUintFile(path string) (uint64, bool)`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:778)
- 作用: 处理 `readUintFile` 相关的内部逻辑。

参数:
- `path` (`string`): 参数 `path`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `uint64`
- `bool`

### `func readIntFile(path string) (int64, bool)`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:794)
- 作用: 处理 `readIntFile` 相关的内部逻辑。

参数:
- `path` (`string`): 参数 `path`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `int64`
- `bool`

### `func floatToIntPtr(v sql.NullFloat64) *int`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:904)
- 作用: 处理 `floatToIntPtr` 相关的内部逻辑。

参数:
- `v` (`sql.NullFloat64`): 参数 `v`，类型 `sql.NullFloat64`，具体语义需要结合调用上下文。
返回值:
- `*int`

### `func roundTo1DP(v float64) float64`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:912)
- 作用: 处理 `roundTo1DP` 相关的内部逻辑。

参数:
- `v` (`float64`): 参数 `v`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `float64`

### `func truncateString(s string, max int) string`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:916)
- 作用: 处理 `truncateString` 相关的内部逻辑。

参数:
- `s` (`string`): 参数 `s`，类型 `string`，具体语义需要结合调用上下文。
- `max` (`int`): 参数 `max`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func boolPtr(v bool) *bool`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:930)
- 作用: 处理 `boolPtr` 相关的内部逻辑。

参数:
- `v` (`bool`): 参数 `v`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*bool`

### `func intPtr(v int) *int`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:935)
- 作用: 处理 `intPtr` 相关的内部逻辑。

参数:
- `v` (`int`): 参数 `v`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*int`

### `func float64Ptr(v float64) *float64`

- 定义位置: [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:940)
- 作用: 处理 `float64Ptr` 相关的内部逻辑。

参数:
- `v` (`float64`): 参数 `v`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `*float64`

## backend/internal/service/ops_query_mode.go

### `func ParseOpsQueryMode(raw string) OpsQueryMode`

- 定义位置: [backend/internal/service/ops_query_mode.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_query_mode.go:21)
- 作用: 解析 `OpsQueryMode` 输入并转换为内部表示。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `OpsQueryMode`

### `func shouldFallbackOpsPreagg(filter *OpsDashboardFilter, err error) bool`

- 定义位置: [backend/internal/service/ops_query_mode.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_query_mode.go:42)
- 作用: 处理 `shouldFallbackOpsPreagg` 相关的内部逻辑。

参数:
- `filter` (`*OpsDashboardFilter`): 筛选条件。
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func cloneOpsFilterWithMode(filter *OpsDashboardFilter, mode OpsQueryMode) *OpsDashboardFilter`

- 定义位置: [backend/internal/service/ops_query_mode.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_query_mode.go:48)
- 作用: 处理 `cloneOpsFilterWithMode` 相关的内部逻辑。

参数:
- `filter` (`*OpsDashboardFilter`): 筛选条件。
- `mode` (`OpsQueryMode`): 参数 `mode`，类型 `OpsQueryMode`，具体语义需要结合调用上下文。
返回值:
- `*OpsDashboardFilter`

## backend/internal/service/ops_retry.go

### `func newLimitedResponseWriter(limit int) *limitedResponseWriter`

- 定义位置: [backend/internal/service/ops_retry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_retry.go:62)
- 作用: 处理 `newLimitedResponseWriter` 相关的内部逻辑。

参数:
- `limit` (`int`): 参数 `limit`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*limitedResponseWriter`

### `func detectOpsRetryType(path string) opsRetryRequestType`

- 定义位置: [backend/internal/service/ops_retry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_retry.go:388)
- 作用: 处理 `detectOpsRetryType` 相关的内部逻辑。

参数:
- `path` (`string`): 参数 `path`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `opsRetryRequestType`

### `func extractRetryModelAndStream(reqType opsRetryRequestType, errorLog *OpsErrorLogDetail, body []byte) (model string, stream bool, err error)`

- 定义位置: [backend/internal/service/ops_retry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_retry.go:528)
- 作用: 处理 `extractRetryModelAndStream` 相关的内部逻辑。

参数:
- `reqType` (`opsRetryRequestType`): 参数 `reqType`，类型 `opsRetryRequestType`，具体语义需要结合调用上下文。
- `errorLog` (`*OpsErrorLogDetail`): 参数 `errorLog`，类型 `*OpsErrorLogDetail`，具体语义需要结合调用上下文。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `model string`
- `stream bool`
- `err error`

### `func newOpsRetryContext(ctx context.Context, errorLog *OpsErrorLogDetail) (*gin.Context, *limitedResponseWriter)`

- 定义位置: [backend/internal/service/ops_retry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_retry.go:640)
- 作用: 处理 `newOpsRetryContext` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `errorLog` (`*OpsErrorLogDetail`): 参数 `errorLog`，类型 `*OpsErrorLogDetail`，具体语义需要结合调用上下文。
返回值:
- `*gin.Context`
- `*limitedResponseWriter`

### `func extractUpstreamRequestID(c *gin.Context) string`

- 定义位置: [backend/internal/service/ops_retry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_retry.go:681)
- 作用: 处理 `extractUpstreamRequestID` 相关的内部逻辑。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
返回值:
- `string`

### `func extractResponsePreview(w *limitedResponseWriter) (preview string, truncated bool)`

- 定义位置: [backend/internal/service/ops_retry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_retry.go:697)
- 作用: 处理 `extractResponsePreview` 相关的内部逻辑。

参数:
- `w` (`*limitedResponseWriter`): 参数 `w`，类型 `*limitedResponseWriter`，具体语义需要结合调用上下文。
返回值:
- `preview string`
- `truncated bool`

### `func containsInt64(items []int64, needle int64) bool`

- 定义位置: [backend/internal/service/ops_retry.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_retry.go:711)
- 作用: 处理 `containsInt64` 相关的内部逻辑。

参数:
- `items` (`[]int64`): 参数 `items`，类型 `[]int64`，具体语义需要结合调用上下文。
- `needle` (`int64`): 参数 `needle`，类型 `int64`，具体语义需要结合调用上下文。
返回值:
- `bool`

## backend/internal/service/ops_scheduled_report_service.go

### `func NewOpsScheduledReportService(opsService *OpsService, userService *UserService, emailService *EmailService, redisClient *redis.Client, cfg *config.Config) *OpsScheduledReportService`

- 定义位置: [backend/internal/service/ops_scheduled_report_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_scheduled_report_service.go:58)
- 作用: 构造 `OpsScheduledReportService` 实例。

参数:
- `opsService` (`*OpsService`): 参数 `opsService`，类型 `*OpsService`，具体语义需要结合调用上下文。
- `userService` (`*UserService`): 参数 `userService`，类型 `*UserService`，具体语义需要结合调用上下文。
- `emailService` (`*EmailService`): 参数 `emailService`，类型 `*EmailService`，具体语义需要结合调用上下文。
- `redisClient` (`*redis.Client`): 参数 `redisClient`，类型 `*redis.Client`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*OpsScheduledReportService`

### `func buildOpsSummaryEmailHTML(title string, start, end time.Time, overview *OpsDashboardOverview) string`

- 定义位置: [backend/internal/service/ops_scheduled_report_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_scheduled_report_service.go:423)
- 作用: 处理 `buildOpsSummaryEmailHTML` 相关的内部逻辑。

参数:
- `title` (`string`): 参数 `title`，类型 `string`，具体语义需要结合调用上下文。
- `start` (`time.Time`): 时间范围、切片或处理流程的起点。
- `end` (`time.Time`): 时间范围、切片或处理流程的终点。
- `overview` (`*OpsDashboardOverview`): 参数 `overview`，类型 `*OpsDashboardOverview`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func buildOpsErrorDigestEmailHTML(title string, start, end time.Time, list *OpsErrorLogList) string`

- 定义位置: [backend/internal/service/ops_scheduled_report_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_scheduled_report_service.go:492)
- 作用: 处理 `buildOpsErrorDigestEmailHTML` 相关的内部逻辑。

参数:
- `title` (`string`): 参数 `title`，类型 `string`，具体语义需要结合调用上下文。
- `start` (`time.Time`): 时间范围、切片或处理流程的起点。
- `end` (`time.Time`): 时间范围、切片或处理流程的终点。
- `list` (`*OpsErrorLogList`): 参数 `list`，类型 `*OpsErrorLogList`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func buildOpsAccountHealthEmailHTML(title string, start, end time.Time, avail *OpsAccountAvailability) string`

- 定义位置: [backend/internal/service/ops_scheduled_report_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_scheduled_report_service.go:538)
- 作用: 处理 `buildOpsAccountHealthEmailHTML` 相关的内部逻辑。

参数:
- `title` (`string`): 参数 `title`，类型 `string`，具体语义需要结合调用上下文。
- `start` (`time.Time`): 时间范围、切片或处理流程的起点。
- `end` (`time.Time`): 时间范围、切片或处理流程的终点。
- `avail` (`*OpsAccountAvailability`): 参数 `avail`，类型 `*OpsAccountAvailability`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func normalizeEmails(in []string) []string`

- 定义位置: [backend/internal/service/ops_scheduled_report_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_scheduled_report_service.go:703)
- 作用: 处理 `normalizeEmails` 相关的内部逻辑。

参数:
- `in` (`[]string`): 参数 `in`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `[]string`

## backend/internal/service/ops_service.go

### `func PrepareOpsRequestBodyForQueue(raw []byte) (requestBodyJSON *string, truncated bool, requestBodyBytes *int)`

- 定义位置: [backend/internal/service/ops_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_service.go:25)
- 作用: PrepareOpsRequestBodyForQueue 在入队前对请求体执行脱敏与裁剪，返回可直接写入 OpsInsertErrorLogInput 的字段。 该方法用于避免异步队列持有大块原始请求体，减少错误风暴下的内存放大风险。
- 源码注释: PrepareOpsRequestBodyForQueue 在入队前对请求体执行脱敏与裁剪，返回可直接写入 OpsInsertErrorLogInput 的字段。 该方法用于避免异步队列持有大块原始请求体，减少错误风暴下的内存放大风险。

参数:
- `raw` (`[]byte`): 未经处理的原始输入字符串或字节数据。
返回值:
- `requestBodyJSON *string`
- `truncated bool`
- `requestBodyBytes *int`

### `func NewOpsService(opsRepo OpsRepository, settingRepo SettingRepository, cfg *config.Config, accountRepo AccountRepository, userRepo UserRepository, concurrencyService *ConcurrencyService, gatewayService *GatewayService, openAIGatewayService *OpenAIGatewayService, geminiCompatService *GeminiMessagesCompatService, antigravityGatewayService *AntigravityGatewayService, systemLogSink *OpsSystemLogSink) *OpsService`

- 定义位置: [backend/internal/service/ops_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_service.go:77)
- 作用: 构造 `OpsService` 实例。

参数:
- `opsRepo` (`OpsRepository`): 参数 `opsRepo`，类型 `OpsRepository`，具体语义需要结合调用上下文。
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `concurrencyService` (`*ConcurrencyService`): 参数 `concurrencyService`，类型 `*ConcurrencyService`，具体语义需要结合调用上下文。
- `gatewayService` (`*GatewayService`): 参数 `gatewayService`，类型 `*GatewayService`，具体语义需要结合调用上下文。
- `openAIGatewayService` (`*OpenAIGatewayService`): 参数 `openAIGatewayService`，类型 `*OpenAIGatewayService`，具体语义需要结合调用上下文。
- `geminiCompatService` (`*GeminiMessagesCompatService`): 参数 `geminiCompatService`，类型 `*GeminiMessagesCompatService`，具体语义需要结合调用上下文。
- `antigravityGatewayService` (`*AntigravityGatewayService`): 参数 `antigravityGatewayService`，类型 `*AntigravityGatewayService`，具体语义需要结合调用上下文。
- `systemLogSink` (`*OpsSystemLogSink`): 参数 `systemLogSink`，类型 `*OpsSystemLogSink`，具体语义需要结合调用上下文。
返回值:
- `*OpsService`

### `func sanitizeOpsUpstreamErrors(entry *OpsInsertErrorLogInput) error`

- 定义位置: [backend/internal/service/ops_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_service.go:273)
- 作用: 处理 `sanitizeOpsUpstreamErrors` 相关的内部逻辑。

参数:
- `entry` (`*OpsInsertErrorLogInput`): 参数 `entry`，类型 `*OpsInsertErrorLogInput`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func sanitizeAndTrimRequestBody(raw []byte, maxBytes int) (jsonString string, truncated bool, bytesLen int)`

- 定义位置: [backend/internal/service/ops_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_service.go:424)
- 作用: 处理 `sanitizeAndTrimRequestBody` 相关的内部逻辑。

参数:
- `raw` (`[]byte`): 未经处理的原始输入字符串或字节数据。
- `maxBytes` (`int`): 参数 `maxBytes`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `jsonString string`
- `truncated bool`
- `bytesLen int`

### `func redactSensitiveJSON(v any) any`

- 定义位置: [backend/internal/service/ops_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_service.go:498)
- 作用: 处理 `redactSensitiveJSON` 相关的内部逻辑。

参数:
- `v` (`any`): 参数 `v`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- `any`

### `func isSensitiveKey(key string) bool`

- 定义位置: [backend/internal/service/ops_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_service.go:521)
- 作用: 处理 `isSensitiveKey` 相关的内部逻辑。

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `bool`

### `func trimConversationArrays(root map[string]any, maxBytes int) (map[string]any, bool)`

- 定义位置: [backend/internal/service/ops_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_service.go:618)
- 作用: 处理 `trimConversationArrays` 相关的内部逻辑。

参数:
- `root` (`map[string]any`): 参数 `root`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `maxBytes` (`int`): 参数 `maxBytes`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `map[string]any`
- `bool`

### `func trimArrayField(root map[string]any, field string, maxBytes int) (map[string]any, bool)`

- 定义位置: [backend/internal/service/ops_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_service.go:629)
- 作用: 处理 `trimArrayField` 相关的内部逻辑。

参数:
- `root` (`map[string]any`): 参数 `root`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `field` (`string`): 参数 `field`，类型 `string`，具体语义需要结合调用上下文。
- `maxBytes` (`int`): 参数 `maxBytes`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `map[string]any`
- `bool`

### `func shrinkToEssentials(root map[string]any) map[string]any`

- 定义位置: [backend/internal/service/ops_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_service.go:687)
- 作用: 处理 `shrinkToEssentials` 相关的内部逻辑。

参数:
- `root` (`map[string]any`): 参数 `root`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `map[string]any`

### `func shallowCopyMap(m map[string]any) map[string]any`

- 定义位置: [backend/internal/service/ops_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_service.go:720)
- 作用: 处理 `shallowCopyMap` 相关的内部逻辑。

参数:
- `m` (`map[string]any`): 参数 `m`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `map[string]any`

### `func sanitizeErrorBodyForStorage(raw string, maxBytes int) (sanitized string, truncated bool)`

- 定义位置: [backend/internal/service/ops_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_service.go:728)
- 作用: 处理 `sanitizeErrorBodyForStorage` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
- `maxBytes` (`int`): 参数 `maxBytes`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `sanitized string`
- `truncated bool`

## backend/internal/service/ops_settings.go

### `func defaultOpsEmailNotificationConfig() *OpsEmailNotificationConfig`

- 定义位置: [backend/internal/service/ops_settings.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_settings.go:110)
- 作用: 处理 `defaultOpsEmailNotificationConfig` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `*OpsEmailNotificationConfig`

### `func normalizeOpsEmailNotificationConfig(cfg *OpsEmailNotificationConfig)`

- 定义位置: [backend/internal/service/ops_settings.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_settings.go:137)
- 作用: 处理 `normalizeOpsEmailNotificationConfig` 相关的内部逻辑。

参数:
- `cfg` (`*OpsEmailNotificationConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- 无返回值。

### `func validateOpsEmailNotificationConfig(cfg *OpsEmailNotificationConfig) error`

- 定义位置: [backend/internal/service/ops_settings.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_settings.go:169)
- 作用: 处理 `validateOpsEmailNotificationConfig` 相关的内部逻辑。

参数:
- `cfg` (`*OpsEmailNotificationConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `error`

### `func defaultOpsAlertRuntimeSettings() *OpsAlertRuntimeSettings`

- 定义位置: [backend/internal/service/ops_settings.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_settings.go:199)
- 作用: 处理 `defaultOpsAlertRuntimeSettings` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `*OpsAlertRuntimeSettings`

### `func normalizeOpsDistributedLockSettings(s *OpsDistributedLockSettings, defaultKey string, defaultTTLSeconds int)`

- 定义位置: [backend/internal/service/ops_settings.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_settings.go:216)
- 作用: 处理 `normalizeOpsDistributedLockSettings` 相关的内部逻辑。

参数:
- `s` (`*OpsDistributedLockSettings`): 参数 `s`，类型 `*OpsDistributedLockSettings`，具体语义需要结合调用上下文。
- `defaultKey` (`string`): 参数 `defaultKey`，类型 `string`，具体语义需要结合调用上下文。
- `defaultTTLSeconds` (`int`): 参数 `defaultTTLSeconds`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func normalizeOpsAlertSilencingSettings(s *OpsAlertSilencingSettings)`

- 定义位置: [backend/internal/service/ops_settings.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_settings.go:229)
- 作用: 处理 `normalizeOpsAlertSilencingSettings` 相关的内部逻辑。

参数:
- `s` (`*OpsAlertSilencingSettings`): 参数 `s`，类型 `*OpsAlertSilencingSettings`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func validateOpsDistributedLockSettings(s OpsDistributedLockSettings) error`

- 定义位置: [backend/internal/service/ops_settings.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_settings.go:244)
- 作用: 处理 `validateOpsDistributedLockSettings` 相关的内部逻辑。

参数:
- `s` (`OpsDistributedLockSettings`): 参数 `s`，类型 `OpsDistributedLockSettings`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func validateOpsAlertSilencingSettings(s OpsAlertSilencingSettings) error`

- 定义位置: [backend/internal/service/ops_settings.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_settings.go:254)
- 作用: 处理 `validateOpsAlertSilencingSettings` 相关的内部逻辑。

参数:
- `s` (`OpsAlertSilencingSettings`): 参数 `s`，类型 `OpsAlertSilencingSettings`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func defaultOpsAdvancedSettings() *OpsAdvancedSettings`

- 定义位置: [backend/internal/service/ops_settings.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_settings.go:360)
- 作用: 处理 `defaultOpsAdvancedSettings` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `*OpsAdvancedSettings`

### `func normalizeOpsAdvancedSettings(cfg *OpsAdvancedSettings)`

- 定义位置: [backend/internal/service/ops_settings.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_settings.go:383)
- 作用: 处理 `normalizeOpsAdvancedSettings` 相关的内部逻辑。

参数:
- `cfg` (`*OpsAdvancedSettings`): 配置对象，提供当前流程所需的运行参数。
返回值:
- 无返回值。

### `func validateOpsAdvancedSettings(cfg *OpsAdvancedSettings) error`

- 定义位置: [backend/internal/service/ops_settings.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_settings.go:408)
- 作用: 处理 `validateOpsAdvancedSettings` 相关的内部逻辑。

参数:
- `cfg` (`*OpsAdvancedSettings`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `error`

### `func defaultOpsMetricThresholds() *OpsMetricThresholds`

- 定义位置: [backend/internal/service/ops_settings.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_settings.go:500)
- 作用: 处理 `defaultOpsMetricThresholds` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `*OpsMetricThresholds`

## backend/internal/service/ops_system_log_service.go

### `func marshalSystemLogCleanupConditions(filter *OpsSystemLogCleanupFilter) string`

- 定义位置: [backend/internal/service/ops_system_log_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_system_log_service.go:87)
- 作用: 处理 `marshalSystemLogCleanupConditions` 相关的内部逻辑。

参数:
- `filter` (`*OpsSystemLogCleanupFilter`): 筛选条件。
返回值:
- `string`

## backend/internal/service/ops_system_log_sink.go

### `func NewOpsSystemLogSink(opsRepo OpsRepository) *OpsSystemLogSink`

- 定义位置: [backend/internal/service/ops_system_log_sink.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_system_log_sink.go:48)
- 作用: 构造 `OpsSystemLogSink` 实例。

参数:
- `opsRepo` (`OpsRepository`): 参数 `opsRepo`，类型 `OpsRepository`，具体语义需要结合调用上下文。
返回值:
- `*OpsSystemLogSink`

### `func copyMap(in map[string]any) map[string]any`

- 定义位置: [backend/internal/service/ops_system_log_sink.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_system_log_sink.go:273)
- 作用: 处理 `copyMap` 相关的内部逻辑。

参数:
- `in` (`map[string]any`): 参数 `in`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `map[string]any`

### `func asString(v any) string`

- 定义位置: [backend/internal/service/ops_system_log_sink.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_system_log_sink.go:284)
- 作用: 处理 `asString` 相关的内部逻辑。

参数:
- `v` (`any`): 参数 `v`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func asInt64Ptr(v any) *int64`

- 定义位置: [backend/internal/service/ops_system_log_sink.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_system_log_sink.go:295)
- 作用: 处理 `asInt64Ptr` 相关的内部逻辑。

参数:
- `v` (`any`): 参数 `v`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- `*int64`

## backend/internal/service/ops_upstream_context.go

### `func setOpsUpstreamRequestBody(c *gin.Context, body []byte)`

- 定义位置: [backend/internal/service/ops_upstream_context.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_upstream_context.go:41)
- 作用: 处理 `setOpsUpstreamRequestBody` 相关的内部逻辑。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- 无返回值。

### `func SetOpsLatencyMs(c *gin.Context, key string, value int64)`

- 定义位置: [backend/internal/service/ops_upstream_context.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_upstream_context.go:49)
- 作用: 处理 `SetOpsLatencyMs` 相关的内部逻辑。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `key` (`string`): 键名、缓存 key 或映射键。
- `value` (`int64`): 待写入、待解析或待比较的值。
返回值:
- 无返回值。

### `func SetOpsUpstreamError(c *gin.Context, upstreamStatusCode int, upstreamMessage, upstreamDetail string)`

- 定义位置: [backend/internal/service/ops_upstream_context.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_upstream_context.go:59)
- 作用: SetOpsUpstreamError is the exported wrapper for setOpsUpstreamError, used by handler-layer code (e.g. failover-exhausted paths) that needs to record the original upstream status code before mapping it to a client-facing code.
- 源码注释: SetOpsUpstreamError is the exported wrapper for setOpsUpstreamError, used by handler-layer code (e.g. failover-exhausted paths) that needs to record the original upstream status code before mapping it to a client-facing code.

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `upstreamStatusCode` (`int`): 参数 `upstreamStatusCode`，类型 `int`，具体语义需要结合调用上下文。
- `upstreamMessage` (`string`): 参数 `upstreamMessage`，类型 `string`，具体语义需要结合调用上下文。
- `upstreamDetail` (`string`): 参数 `upstreamDetail`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func setOpsUpstreamError(c *gin.Context, upstreamStatusCode int, upstreamMessage, upstreamDetail string)`

- 定义位置: [backend/internal/service/ops_upstream_context.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_upstream_context.go:63)
- 作用: 处理 `setOpsUpstreamError` 相关的内部逻辑。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `upstreamStatusCode` (`int`): 参数 `upstreamStatusCode`，类型 `int`，具体语义需要结合调用上下文。
- `upstreamMessage` (`string`): 参数 `upstreamMessage`，类型 `string`，具体语义需要结合调用上下文。
- `upstreamDetail` (`string`): 参数 `upstreamDetail`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func appendOpsUpstreamError(c *gin.Context, ev OpsUpstreamErrorEvent)`

- 定义位置: [backend/internal/service/ops_upstream_context.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_upstream_context.go:114)
- 作用: 处理 `appendOpsUpstreamError` 相关的内部逻辑。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `ev` (`OpsUpstreamErrorEvent`): 参数 `ev`，类型 `OpsUpstreamErrorEvent`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func checkSkipMonitoringForUpstreamEvent(c *gin.Context, ev *OpsUpstreamErrorEvent)`

- 定义位置: [backend/internal/service/ops_upstream_context.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_upstream_context.go:165)
- 作用: checkSkipMonitoringForUpstreamEvent checks whether the upstream error event matches a passthrough rule with skip_monitoring=true and, if so, sets the OpsSkipPassthroughKey on the context.  This ensures intermediate retry / failover errors (which never go through the final applyErrorPassthroughRule path) can still suppress ops_error_logs recording.
- 源码注释: checkSkipMonitoringForUpstreamEvent checks whether the upstream error event matches a passthrough rule with skip_monitoring=true and, if so, sets the OpsSkipPassthroughKey on the context.  This ensures intermediate retry / failover errors (which never go through the final applyErrorPassthroughRule path) can still suppress ops_error_logs recording.

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `ev` (`*OpsUpstreamErrorEvent`): 参数 `ev`，类型 `*OpsUpstreamErrorEvent`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func marshalOpsUpstreamErrors(events []*OpsUpstreamErrorEvent) *string`

- 定义位置: [backend/internal/service/ops_upstream_context.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_upstream_context.go:189)
- 作用: 处理 `marshalOpsUpstreamErrors` 相关的内部逻辑。

参数:
- `events` (`[]*OpsUpstreamErrorEvent`): 参数 `events`，类型 `[]*OpsUpstreamErrorEvent`，具体语义需要结合调用上下文。
返回值:
- `*string`

### `func ParseOpsUpstreamErrors(raw string) ([]*OpsUpstreamErrorEvent, error)`

- 定义位置: [backend/internal/service/ops_upstream_context.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_upstream_context.go:202)
- 作用: 解析 `OpsUpstreamErrors` 输入并转换为内部表示。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `[]*OpsUpstreamErrorEvent`
- `error`

### `func safeUpstreamURL(rawURL string) string`

- 定义位置: [backend/internal/service/ops_upstream_context.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_upstream_context.go:216)
- 作用: safeUpstreamURL returns scheme + host + path from a URL, stripping query/fragment to avoid leaking sensitive query parameters (e.g. OAuth tokens).
- 源码注释: safeUpstreamURL returns scheme + host + path from a URL, stripping query/fragment to avoid leaking sensitive query parameters (e.g. OAuth tokens).

参数:
- `rawURL` (`string`): 参数 `rawURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/parse_integral_number_unit.go

### `func parseIntegralNumber(raw any) (int, bool)`

- 定义位置: [backend/internal/service/parse_integral_number_unit.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/parse_integral_number_unit.go:16)
- 作用: parseIntegralNumber 将 JSON 解码后的数字安全转换为 int。 仅接受“整数值”的输入，小数/NaN/Inf/越界值都会返回 false。 说明： - 该函数当前仅用于 unit 测试中的 map-based 解析逻辑验证，因此放在 unit build tag 下， 避免在默认构建中触发 unused lint。
- 源码注释: parseIntegralNumber 将 JSON 解码后的数字安全转换为 int。 仅接受“整数值”的输入，小数/NaN/Inf/越界值都会返回 false。 说明： - 该函数当前仅用于 unit 测试中的 map-based 解析逻辑验证，因此放在 unit build tag 下， 避免在默认构建中触发 unused lint。

参数:
- `raw` (`any`): 未经处理的原始输入字符串或字节数据。
返回值:
- `int`
- `bool`

## backend/internal/service/payment_amounts.go

### `func normalizeBalanceRechargeMultiplier(multiplier float64) float64`

- 定义位置: [backend/internal/service/payment_amounts.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_amounts.go:12)
- 作用: 处理 `normalizeBalanceRechargeMultiplier` 相关的内部逻辑。

参数:
- `multiplier` (`float64`): 参数 `multiplier`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `float64`

### `func calculateCreditedBalance(paymentAmount, multiplier float64) float64`

- 定义位置: [backend/internal/service/payment_amounts.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_amounts.go:19)
- 作用: 处理 `calculateCreditedBalance` 相关的内部逻辑。

参数:
- `paymentAmount` (`float64`): 参数 `paymentAmount`，类型 `float64`，具体语义需要结合调用上下文。
- `multiplier` (`float64`): 参数 `multiplier`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `float64`

### `func calculateGatewayRefundAmount(orderAmount, payAmount, refundAmount float64, currency string) float64`

- 定义位置: [backend/internal/service/payment_amounts.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_amounts.go:26)
- 作用: 处理 `calculateGatewayRefundAmount` 相关的内部逻辑。

参数:
- `orderAmount` (`float64`): 参数 `orderAmount`，类型 `float64`，具体语义需要结合调用上下文。
- `payAmount` (`float64`): 参数 `payAmount`，类型 `float64`，具体语义需要结合调用上下文。
- `refundAmount` (`float64`): 参数 `refundAmount`，类型 `float64`，具体语义需要结合调用上下文。
- `currency` (`string`): 参数 `currency`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `float64`

## backend/internal/service/payment_config_limits.go

### `func pcGroupByPaymentType(instances []*dbent.PaymentProviderInstance) map[string][]*dbent.PaymentProviderInstance`

- 定义位置: [backend/internal/service/payment_config_limits.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_limits.go:170)
- 作用: pcGroupByPaymentType groups instances by user-facing payment type. For Stripe providers, ALL sub-types (card, link, alipay, wxpay) map to "stripe" because the user sees a single "Stripe" button, not individual sub-methods. Uses a seen set to avoid counting one instance twice.
- 源码注释: pcGroupByPaymentType groups instances by user-facing payment type. For Stripe providers, ALL sub-types (card, link, alipay, wxpay) map to "stripe" because the user sees a single "Stripe" button, not individual sub-methods. Uses a seen set to avoid counting one instance twice.

参数:
- `instances` (`[]*dbent.PaymentProviderInstance`): 参数 `instances`，类型 `[]*dbent.PaymentProviderInstance`，具体语义需要结合调用上下文。
返回值:
- `map[string][]*dbent.PaymentProviderInstance`

### `func pcInstanceTypeLimits(inst *dbent.PaymentProviderInstance, pt string) (payment.ChannelLimits, bool)`

- 定义位置: [backend/internal/service/payment_config_limits.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_limits.go:198)
- 作用: pcInstanceTypeLimits extracts per-type limits from a provider instance. Returns (limits, true) if configured; (zero, false) if unlimited. For Stripe instances, limits are stored under "stripe" key regardless of sub-types.
- 源码注释: pcInstanceTypeLimits extracts per-type limits from a provider instance. Returns (limits, true) if configured; (zero, false) if unlimited. For Stripe instances, limits are stored under "stripe" key regardless of sub-types.

参数:
- `inst` (`*dbent.PaymentProviderInstance`): 参数 `inst`，类型 `*dbent.PaymentProviderInstance`，具体语义需要结合调用上下文。
- `pt` (`string`): 参数 `pt`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `payment.ChannelLimits`
- `bool`

### `func unionFloat(agg float64, limited bool, val float64, wantMin bool) (float64, bool)`

- 定义位置: [backend/internal/service/payment_config_limits.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_limits.go:216)
- 作用: unionFloat merges a single limit value into the aggregate using UNION semantics. - For "min" fields (wantMin=true): keeps the lowest non-zero value - For "max"/"cap" fields (wantMin=false): keeps the highest non-zero value - If any value is 0 (unlimited), the result is unlimited. Returns (aggregated value, still limited).
- 源码注释: unionFloat merges a single limit value into the aggregate using UNION semantics. - For "min" fields (wantMin=true): keeps the lowest non-zero value - For "max"/"cap" fields (wantMin=false): keeps the highest non-zero value - If any value is 0 (unlimited), the result is unlimited. Returns (aggregated value, still limited).

参数:
- `agg` (`float64`): 参数 `agg`，类型 `float64`，具体语义需要结合调用上下文。
- `limited` (`bool`): 参数 `limited`，类型 `bool`，具体语义需要结合调用上下文。
- `val` (`float64`): 参数 `val`，类型 `float64`，具体语义需要结合调用上下文。
- `wantMin` (`bool`): 参数 `wantMin`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `float64`
- `bool`

### `func pcAggregateMethodLimits(pt string, instances []*dbent.PaymentProviderInstance) MethodLimits`

- 定义位置: [backend/internal/service/payment_config_limits.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_limits.go:243)
- 作用: pcAggregateMethodLimits computes the UNION (least restrictive) of limits across all provider instances for a given payment type. Since the load balancer can route an order to any available instance, the user should see the widest possible range: - SingleMin: lowest floor across instances; 0 if any is unlimited - SingleMax: highest ceiling across instances; 0 if any is unlimited - DailyLimit: highest cap across instances; 0 if any is unlimited
- 源码注释: pcAggregateMethodLimits computes the UNION (least restrictive) of limits across all provider instances for a given payment type. Since the load balancer can route an order to any available instance, the user should see the widest possible range: - SingleMin: lowest floor across instances; 0 if any is unlimited - SingleMax: highest ceiling across instances; 0 if any is unlimited - DailyLimit: highest cap across instances; 0 if any is unlimited

参数:
- `pt` (`string`): 参数 `pt`，类型 `string`，具体语义需要结合调用上下文。
- `instances` (`[]*dbent.PaymentProviderInstance`): 参数 `instances`，类型 `[]*dbent.PaymentProviderInstance`，具体语义需要结合调用上下文。
返回值:
- `MethodLimits`

### `func pcComputeGlobalRange(methods map[string]MethodLimits) (globalMin, globalMax float64)`

- 定义位置: [backend/internal/service/payment_config_limits.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_limits.go:271)
- 作用: pcComputeGlobalRange computes the widest [min, max] across all methods. Uses the same union logic: lowest min, highest max, 0 if any is unlimited.
- 源码注释: pcComputeGlobalRange computes the widest [min, max] across all methods. Uses the same union logic: lowest min, highest max, 0 if any is unlimited.

参数:
- `methods` (`map[string]MethodLimits`): 参数 `methods`，类型 `map[string]MethodLimits`，具体语义需要结合调用上下文。
返回值:
- `globalMin float64`
- `globalMax float64`

## backend/internal/service/payment_config_plans.go

### `func validatePlanRequired(name string, groupID int64, price float64, validityDays int, validityUnit string, originalPrice *float64) error`

- 定义位置: [backend/internal/service/payment_config_plans.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_plans.go:15)
- 作用: validatePlanRequired checks that all required fields for a plan are provided.
- 源码注释: validatePlanRequired checks that all required fields for a plan are provided.

参数:
- `name` (`string`): 名称字段或展示名称。
- `groupID` (`int64`): 目标分组 ID。
- `price` (`float64`): 参数 `price`，类型 `float64`，具体语义需要结合调用上下文。
- `validityDays` (`int`): 参数 `validityDays`，类型 `int`，具体语义需要结合调用上下文。
- `validityUnit` (`string`): 参数 `validityUnit`，类型 `string`，具体语义需要结合调用上下文。
- `originalPrice` (`*float64`): 参数 `originalPrice`，类型 `*float64`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func validatePlanPatch(req UpdatePlanRequest) error`

- 定义位置: [backend/internal/service/payment_config_plans.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_plans.go:38)
- 作用: validatePlanPatch validates only the non-nil fields in a patch update.
- 源码注释: validatePlanPatch validates only the non-nil fields in a patch update.

参数:
- `req` (`UpdatePlanRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `error`

## backend/internal/service/payment_config_providers.go

### `func isSensitiveProviderConfigField(providerKey, fieldName string) bool`

- 定义位置: [backend/internal/service/payment_config_providers.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_providers.go:132)
- 作用: 处理 `isSensitiveProviderConfigField` 相关的内部逻辑。

参数:
- `providerKey` (`string`): 参数 `providerKey`，类型 `string`，具体语义需要结合调用上下文。
- `fieldName` (`string`): 参数 `fieldName`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func hasPendingOrderProtectedConfigChange(providerKey string, currentConfig, nextConfig map[string]string) bool`

- 定义位置: [backend/internal/service/payment_config_providers.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_providers.go:141)
- 作用: 处理 `hasPendingOrderProtectedConfigChange` 相关的内部逻辑。

参数:
- `providerKey` (`string`): 参数 `providerKey`，类型 `string`，具体语义需要结合调用上下文。
- `currentConfig` (`map[string]string`): 参数 `currentConfig`，类型 `map[string]string`，具体语义需要结合调用上下文。
- `nextConfig` (`map[string]string`): 参数 `nextConfig`，类型 `map[string]string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func providerConfigFieldValue(config map[string]string, fieldName string) string`

- 定义位置: [backend/internal/service/payment_config_providers.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_providers.go:154)
- 作用: 处理 `providerConfigFieldValue` 相关的内部逻辑。

参数:
- `config` (`map[string]string`): 参数 `config`，类型 `map[string]string`，具体语义需要结合调用上下文。
- `fieldName` (`string`): 参数 `fieldName`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func validateProviderRequest(providerKey, name, supportedTypes string) error`

- 定义位置: [backend/internal/service/payment_config_providers.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_providers.go:209)
- 作用: 处理 `validateProviderRequest` 相关的内部逻辑。

参数:
- `providerKey` (`string`): 参数 `providerKey`，类型 `string`，具体语义需要结合调用上下文。
- `name` (`string`): 名称字段或展示名称。
- `supportedTypes` (`string`): 参数 `supportedTypes`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

## backend/internal/service/payment_config_service.go

### `func NewPaymentConfigService(entClient *dbent.Client, settingRepo SettingRepository, encryptionKey []byte) *PaymentConfigService`

- 定义位置: [backend/internal/service/payment_config_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_service.go:182)
- 作用: NewPaymentConfigService creates a new PaymentConfigService.
- 源码注释: NewPaymentConfigService creates a new PaymentConfigService.

参数:
- `entClient` (`*dbent.Client`): 参数 `entClient`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `encryptionKey` (`[]byte`): 字节数据 `encryptionKey`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `*PaymentConfigService`

### `func formatBoolOrEmpty(v *bool) string`

- 定义位置: [backend/internal/service/payment_config_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_service.go:330)
- 作用: 处理 `formatBoolOrEmpty` 相关的内部逻辑。

参数:
- `v` (`*bool`): 参数 `v`，类型 `*bool`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func formatPositiveFloat(v *float64) string`

- 定义位置: [backend/internal/service/payment_config_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_service.go:337)
- 作用: 处理 `formatPositiveFloat` 相关的内部逻辑。

参数:
- `v` (`*float64`): 参数 `v`，类型 `*float64`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func formatNonNegativeFloat(v *float64) string`

- 定义位置: [backend/internal/service/payment_config_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_service.go:344)
- 作用: 处理 `formatNonNegativeFloat` 相关的内部逻辑。

参数:
- `v` (`*float64`): 参数 `v`，类型 `*float64`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func formatPositiveInt(v *int) string`

- 定义位置: [backend/internal/service/payment_config_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_service.go:351)
- 作用: 处理 `formatPositiveInt` 相关的内部逻辑。

参数:
- `v` (`*int`): 参数 `v`，类型 `*int`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func derefStr(v *string) string`

- 定义位置: [backend/internal/service/payment_config_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_service.go:358)
- 作用: 处理 `derefStr` 相关的内部逻辑。

参数:
- `v` (`*string`): 参数 `v`，类型 `*string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func splitTypes(s string) []string`

- 定义位置: [backend/internal/service/payment_config_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_service.go:365)
- 作用: 处理 `splitTypes` 相关的内部逻辑。

参数:
- `s` (`string`): 参数 `s`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]string`

### `func joinTypes(types []string) string`

- 定义位置: [backend/internal/service/payment_config_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_service.go:380)
- 作用: 处理 `joinTypes` 相关的内部逻辑。

参数:
- `types` (`[]string`): 参数 `types`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func pcParseFloat(s string, defaultVal float64) float64`

- 定义位置: [backend/internal/service/payment_config_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_service.go:384)
- 作用: 处理 `pcParseFloat` 相关的内部逻辑。

参数:
- `s` (`string`): 参数 `s`，类型 `string`，具体语义需要结合调用上下文。
- `defaultVal` (`float64`): 参数 `defaultVal`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `float64`

### `func pcParseInt(s string, defaultVal int) int`

- 定义位置: [backend/internal/service/payment_config_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_service.go:395)
- 作用: 处理 `pcParseInt` 相关的内部逻辑。

参数:
- `s` (`string`): 参数 `s`，类型 `string`，具体语义需要结合调用上下文。
- `defaultVal` (`int`): 参数 `defaultVal`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `int`

### `func buildVisibleMethodSourceAvailability(instances []*dbent.PaymentProviderInstance) map[string]bool`

- 定义位置: [backend/internal/service/payment_config_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_service.go:406)
- 作用: 处理 `buildVisibleMethodSourceAvailability` 相关的内部逻辑。

参数:
- `instances` (`[]*dbent.PaymentProviderInstance`): 参数 `instances`，类型 `[]*dbent.PaymentProviderInstance`，具体语义需要结合调用上下文。
返回值:
- `map[string]bool`

### `func applyVisibleMethodRoutingToEnabledTypes(base []string, vals map[string]string, available map[string]bool) []string`

- 定义位置: [backend/internal/service/payment_config_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_service.go:432)
- 作用: 处理 `applyVisibleMethodRoutingToEnabledTypes` 相关的内部逻辑。

参数:
- `base` (`[]string`): 参数 `base`，类型 `[]string`，具体语义需要结合调用上下文。
- `vals` (`map[string]string`): 参数 `vals`，类型 `map[string]string`，具体语义需要结合调用上下文。
- `available` (`map[string]bool`): 参数 `available`，类型 `map[string]bool`，具体语义需要结合调用上下文。
返回值:
- `[]string`

### `func visibleMethodShouldBeExposed(method string, vals map[string]string, available map[string]bool) bool`

- 定义位置: [backend/internal/service/payment_config_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_service.go:472)
- 作用: 处理 `visibleMethodShouldBeExposed` 相关的内部逻辑。

参数:
- `method` (`string`): 参数 `method`，类型 `string`，具体语义需要结合调用上下文。
- `vals` (`map[string]string`): 参数 `vals`，类型 `map[string]string`，具体语义需要结合调用上下文。
- `available` (`map[string]bool`): 参数 `available`，类型 `map[string]bool`，具体语义需要结合调用上下文。
返回值:
- `bool`

## backend/internal/service/payment_currency.go

### `func paymentProviderConfigCurrency(providerKey string, cfg map[string]string) string`

- 定义位置: [backend/internal/service/payment_currency.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_currency.go:10)
- 作用: 处理 `paymentProviderConfigCurrency` 相关的内部逻辑。

参数:
- `providerKey` (`string`): 参数 `providerKey`，类型 `string`，具体语义需要结合调用上下文。
- `cfg` (`map[string]string`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `string`

### `func PaymentOrderCurrency(order *dbent.PaymentOrder) string`

- 定义位置: [backend/internal/service/payment_currency.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_currency.go:21)
- 作用: 处理 `PaymentOrderCurrency` 相关的内部逻辑。

参数:
- `order` (`*dbent.PaymentOrder`): 参数 `order`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/payment_fulfillment.go

### `func parseLegacyPaymentOrderID(orderID string, lookupErr error) (int64, bool)`

- 定义位置: [backend/internal/service/payment_fulfillment.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_fulfillment.go:51)
- 作用: 处理 `parseLegacyPaymentOrderID` 相关的内部逻辑。

参数:
- `orderID` (`string`): 支付订单 ID。
- `lookupErr` (`error`): 参数 `lookupErr`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `int64`
- `bool`

### `func paymentAmountToleranceForCurrency(currency string) float64`

- 定义位置: [backend/internal/service/payment_fulfillment.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_fulfillment.go:111)
- 作用: 处理 `paymentAmountToleranceForCurrency` 相关的内部逻辑。

参数:
- `currency` (`string`): 参数 `currency`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `float64`

### `func isValidProviderAmount(amount float64) bool`

- 定义位置: [backend/internal/service/payment_fulfillment.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_fulfillment.go:119)
- 作用: 处理 `isValidProviderAmount` 相关的内部逻辑。

参数:
- `amount` (`float64`): 金额值。
返回值:
- `bool`

### `func validateProviderNotificationMetadata(order *dbent.PaymentOrder, providerKey string, metadata map[string]string) error`

- 定义位置: [backend/internal/service/payment_fulfillment.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_fulfillment.go:123)
- 作用: 处理 `validateProviderNotificationMetadata` 相关的内部逻辑。

参数:
- `order` (`*dbent.PaymentOrder`): 参数 `order`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
- `providerKey` (`string`): 参数 `providerKey`，类型 `string`，具体语义需要结合调用上下文。
- `metadata` (`map[string]string`): 元数据映射。
返回值:
- `error`

### `func expectedNotificationProviderKey(registry *payment.Registry, orderPaymentType string, orderProviderKey string, instanceProviderKey string) string`

- 定义位置: [backend/internal/service/payment_fulfillment.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_fulfillment.go:127)
- 作用: 处理 `expectedNotificationProviderKey` 相关的内部逻辑。

参数:
- `registry` (`*payment.Registry`): 参数 `registry`，类型 `*payment.Registry`，具体语义需要结合调用上下文。
- `orderPaymentType` (`string`): 参数 `orderPaymentType`，类型 `string`，具体语义需要结合调用上下文。
- `orderProviderKey` (`string`): 参数 `orderProviderKey`，类型 `string`，具体语义需要结合调用上下文。
- `instanceProviderKey` (`string`): 参数 `instanceProviderKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func resolveRedeemAction(existing *RedeemCode, lookupErr error) redeemAction`

- 定义位置: [backend/internal/service/payment_fulfillment.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_fulfillment.go:263)
- 作用: resolveRedeemAction decides the idempotency action based on an existing redeem code lookup. existing is the result of GetByCode; lookupErr is the error from that call.
- 源码注释: resolveRedeemAction decides the idempotency action based on an existing redeem code lookup. existing is the result of GetByCode; lookupErr is the error from that call.

参数:
- `existing` (`*RedeemCode`): 参数 `existing`，类型 `*RedeemCode`，具体语义需要结合调用上下文。
- `lookupErr` (`error`): 参数 `lookupErr`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `redeemAction`

## backend/internal/service/payment_order.go

### `func buildPaymentOrderProviderSnapshot(sel *payment.InstanceSelection, req CreateOrderRequest) map[string]any`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:252)
- 作用: 处理 `buildPaymentOrderProviderSnapshot` 相关的内部逻辑。

参数:
- `sel` (`*payment.InstanceSelection`): 参数 `sel`，类型 `*payment.InstanceSelection`，具体语义需要结合调用上下文。
- `req` (`CreateOrderRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `map[string]any`

### `func paymentOrderSnapshotWxpayAppID(sel *payment.InstanceSelection, req CreateOrderRequest) string`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:310)
- 作用: 处理 `paymentOrderSnapshotWxpayAppID` 相关的内部逻辑。

参数:
- `sel` (`*payment.InstanceSelection`): 参数 `sel`，类型 `*payment.InstanceSelection`，具体语义需要结合调用上下文。
- `req` (`CreateOrderRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `string`

### `func requestNeedsWeChatJSAPICompatibility(req CreateOrderRequest) bool`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:374)
- 作用: 处理 `requestNeedsWeChatJSAPICompatibility` 相关的内部逻辑。

参数:
- `req` (`CreateOrderRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `bool`

### `func buildProviderCreatePaymentRequest(req CreateOrderRequest, sel *payment.InstanceSelection, orderID, amount, subject string) payment.CreatePaymentRequest`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:479)
- 作用: 处理 `buildProviderCreatePaymentRequest` 相关的内部逻辑。

参数:
- `req` (`CreateOrderRequest`): 请求参数对象，聚合当前操作所需的输入字段。
- `sel` (`*payment.InstanceSelection`): 参数 `sel`，类型 `*payment.InstanceSelection`，具体语义需要结合调用上下文。
- `orderID` (`string`): 支付订单 ID。
- `amount` (`string`): 金额值。
- `subject` (`string`): 参数 `subject`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `payment.CreatePaymentRequest`

### `func selectedInstanceSupportedTypes(sel *payment.InstanceSelection) string`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:493)
- 作用: 处理 `selectedInstanceSupportedTypes` 相关的内部逻辑。

参数:
- `sel` (`*payment.InstanceSelection`): 参数 `sel`，类型 `*payment.InstanceSelection`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func calculateCreateOrderPayAmount(limitAmount, feeRate float64, currency string) (string, float64, error)`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:578)
- 作用: 处理 `calculateCreateOrderPayAmount` 相关的内部逻辑。

参数:
- `limitAmount` (`float64`): 参数 `limitAmount`，类型 `float64`，具体语义需要结合调用上下文。
- `feeRate` (`float64`): 参数 `feeRate`，类型 `float64`，具体语义需要结合调用上下文。
- `currency` (`string`): 参数 `currency`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `float64`
- `error`

### `func validateCreateOrderAmountCurrency(amount float64, currency string) error`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:595)
- 作用: 处理 `validateCreateOrderAmountCurrency` 相关的内部逻辑。

参数:
- `amount` (`float64`): 金额值。
- `currency` (`string`): 参数 `currency`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func validateSelectedCreateOrderAmountCurrency(payAmount string, sel *payment.InstanceSelection) error`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:604)
- 作用: 处理 `validateSelectedCreateOrderAmountCurrency` 相关的内部逻辑。

参数:
- `payAmount` (`string`): 参数 `payAmount`，类型 `string`，具体语义需要结合调用上下文。
- `sel` (`*payment.InstanceSelection`): 参数 `sel`，类型 `*payment.InstanceSelection`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func requiresWeChatJSAPICompatibleSelection(req CreateOrderRequest, sel *payment.InstanceSelection) bool`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:616)
- 作用: 处理 `requiresWeChatJSAPICompatibleSelection` 相关的内部逻辑。

参数:
- `req` (`CreateOrderRequest`): 请求参数对象，聚合当前操作所需的输入字段。
- `sel` (`*payment.InstanceSelection`): 参数 `sel`，类型 `*payment.InstanceSelection`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func classifyCreatePaymentError(req CreateOrderRequest, providerKey string, err error) error`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:642)
- 作用: 处理 `classifyCreatePaymentError` 相关的内部逻辑。

参数:
- `req` (`CreateOrderRequest`): 请求参数对象，聚合当前操作所需的输入字段。
- `providerKey` (`string`): 参数 `providerKey`，类型 `string`，具体语义需要结合调用上下文。
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func buildCreateOrderResponse(order *dbent.PaymentOrder, req CreateOrderRequest, payAmount float64, sel *payment.InstanceSelection, pr *payment.CreatePaymentResponse, resultType payment.CreatePaymentResultType) *CreateOrderResponse`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:659)
- 作用: 处理 `buildCreateOrderResponse` 相关的内部逻辑。

参数:
- `order` (`*dbent.PaymentOrder`): 参数 `order`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
- `req` (`CreateOrderRequest`): 请求参数对象，聚合当前操作所需的输入字段。
- `payAmount` (`float64`): 参数 `payAmount`，类型 `float64`，具体语义需要结合调用上下文。
- `sel` (`*payment.InstanceSelection`): 参数 `sel`，类型 `*payment.InstanceSelection`，具体语义需要结合调用上下文。
- `pr` (`*payment.CreatePaymentResponse`): 参数 `pr`，类型 `*payment.CreatePaymentResponse`，具体语义需要结合调用上下文。
- `resultType` (`payment.CreatePaymentResultType`): 参数 `resultType`，类型 `payment.CreatePaymentResultType`，具体语义需要结合调用上下文。
返回值:
- `*CreateOrderResponse`

### `func buildWeChatPaymentOAuthStartURL(req CreateOrderRequest, scope string) (string, error)`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:684)
- 作用: 处理 `buildWeChatPaymentOAuthStartURL` 相关的内部逻辑。

参数:
- `req` (`CreateOrderRequest`): 请求参数对象，聚合当前操作所需的输入字段。
- `scope` (`string`): 参数 `scope`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func paymentRedirectPathFromURL(rawURL string) string`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:710)
- 作用: 处理 `paymentRedirectPathFromURL` 相关的内部逻辑。

参数:
- `rawURL` (`string`): 参数 `rawURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func normalizePaymentRedirectPath(path string) string`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:735)
- 作用: 处理 `normalizePaymentRedirectPath` 相关的内部逻辑。

参数:
- `path` (`string`): 参数 `path`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/payment_order_expiry_service.go

### `func NewPaymentOrderExpiryService(paymentSvc *PaymentService, interval time.Duration) *PaymentOrderExpiryService`

- 定义位置: [backend/internal/service/payment_order_expiry_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_expiry_service.go:21)
- 作用: 构造 `PaymentOrderExpiryService` 实例。

参数:
- `paymentSvc` (`*PaymentService`): 参数 `paymentSvc`，类型 `*PaymentService`，具体语义需要结合调用上下文。
- `interval` (`time.Duration`): 参数 `interval`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `*PaymentOrderExpiryService`

## backend/internal/service/payment_order_lifecycle.go

### `func cancelRateLimitWindowStart(cfg *PaymentConfig) time.Time`

- 定义位置: [backend/internal/service/payment_order_lifecycle.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_lifecycle.go:58)
- 作用: 处理 `cancelRateLimitWindowStart` 相关的内部逻辑。

参数:
- `cfg` (`*PaymentConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `time.Time`

### `func requeryPaidOrderOnce(ctx context.Context, prov payment.Provider, queryRef string) (*payment.QueryOrderResponse, bool)`

- 定义位置: [backend/internal/service/payment_order_lifecycle.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_lifecycle.go:191)
- 作用: 处理 `requeryPaidOrderOnce` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `prov` (`payment.Provider`): 参数 `prov`，类型 `payment.Provider`，具体语义需要结合调用上下文。
- `queryRef` (`string`): 参数 `queryRef`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*payment.QueryOrderResponse`
- `bool`

### `func paymentOrderQueryReference(order *dbent.PaymentOrder, prov payment.Provider) string`

- 定义位置: [backend/internal/service/payment_order_lifecycle.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_lifecycle.go:206)
- 作用: 处理 `paymentOrderQueryReference` 相关的内部逻辑。

参数:
- `order` (`*dbent.PaymentOrder`): 参数 `order`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
- `prov` (`payment.Provider`): 参数 `prov`，类型 `payment.Provider`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func paymentOrderShouldPersistUpstreamTradeNo(queryRef, upstreamTradeNo, currentTradeNo string) bool`

- 定义位置: [backend/internal/service/payment_order_lifecycle.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_lifecycle.go:238)
- 作用: 处理 `paymentOrderShouldPersistUpstreamTradeNo` 相关的内部逻辑。

参数:
- `queryRef` (`string`): 参数 `queryRef`，类型 `string`，具体语义需要结合调用上下文。
- `upstreamTradeNo` (`string`): 参数 `upstreamTradeNo`，类型 `string`，具体语义需要结合调用上下文。
- `currentTradeNo` (`string`): 参数 `currentTradeNo`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func normalizeOrderLookupOutTradeNo(raw string) (string, error)`

- 定义位置: [backend/internal/service/payment_order_lifecycle.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_lifecycle.go:300)
- 作用: 处理 `normalizeOrderLookupOutTradeNo` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `string`
- `error`

### `func paymentOrderAllowsRegistryFallback(order *dbent.PaymentOrder) bool`

- 定义位置: [backend/internal/service/payment_order_lifecycle.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_lifecycle.go:367)
- 作用: 处理 `paymentOrderAllowsRegistryFallback` 相关的内部逻辑。

参数:
- `order` (`*dbent.PaymentOrder`): 参数 `order`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func paymentOrderFallbackProviderKey(registry *payment.Registry, order *dbent.PaymentOrder) string`

- 定义位置: [backend/internal/service/payment_order_lifecycle.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_lifecycle.go:383)
- 作用: 处理 `paymentOrderFallbackProviderKey` 相关的内部逻辑。

参数:
- `registry` (`*payment.Registry`): 参数 `registry`，类型 `*payment.Registry`，具体语义需要结合调用上下文。
- `order` (`*dbent.PaymentOrder`): 参数 `order`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func psStringValue(value *string) string`

- 定义位置: [backend/internal/service/payment_order_lifecycle.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_lifecycle.go:416)
- 作用: 处理 `psStringValue` 相关的内部逻辑。

参数:
- `value` (`*string`): 待写入、待解析或待比较的值。
返回值:
- `string`

## backend/internal/service/payment_order_provider_snapshot.go

### `func psOrderProviderSnapshot(order *dbent.PaymentOrder) *paymentOrderProviderSnapshot`

- 定义位置: [backend/internal/service/payment_order_provider_snapshot.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_provider_snapshot.go:23)
- 作用: 处理 `psOrderProviderSnapshot` 相关的内部逻辑。

参数:
- `order` (`*dbent.PaymentOrder`): 参数 `order`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
返回值:
- `*paymentOrderProviderSnapshot`

### `func psSnapshotStringValue(value any) string`

- 定义位置: [backend/internal/service/payment_order_provider_snapshot.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_provider_snapshot.go:49)
- 作用: 处理 `psSnapshotStringValue` 相关的内部逻辑。

参数:
- `value` (`any`): 待写入、待解析或待比较的值。
返回值:
- `string`

### `func psSnapshotIntValue(value any) int`

- 定义位置: [backend/internal/service/payment_order_provider_snapshot.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_provider_snapshot.go:58)
- 作用: 处理 `psSnapshotIntValue` 相关的内部逻辑。

参数:
- `value` (`any`): 待写入、待解析或待比较的值。
返回值:
- `int`

### `func expectedNotificationProviderKeyForOrder(registry *payment.Registry, order *dbent.PaymentOrder, instanceProviderKey string) string`

- 定义位置: [backend/internal/service/payment_order_provider_snapshot.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_provider_snapshot.go:116)
- 作用: 处理 `expectedNotificationProviderKeyForOrder` 相关的内部逻辑。

参数:
- `registry` (`*payment.Registry`): 参数 `registry`，类型 `*payment.Registry`，具体语义需要结合调用上下文。
- `order` (`*dbent.PaymentOrder`): 参数 `order`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
- `instanceProviderKey` (`string`): 参数 `instanceProviderKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func validateProviderSnapshotMetadata(order *dbent.PaymentOrder, providerKey string, metadata map[string]string) error`

- 定义位置: [backend/internal/service/payment_order_provider_snapshot.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_provider_snapshot.go:129)
- 作用: 处理 `validateProviderSnapshotMetadata` 相关的内部逻辑。

参数:
- `order` (`*dbent.PaymentOrder`): 参数 `order`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
- `providerKey` (`string`): 参数 `providerKey`，类型 `string`，具体语义需要结合调用上下文。
- `metadata` (`map[string]string`): 元数据映射。
返回值:
- `error`

### `func providerMerchantIdentityMetadata(prov payment.Provider) map[string]string`

- 定义位置: [backend/internal/service/payment_order_provider_snapshot.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_provider_snapshot.go:228)
- 作用: 处理 `providerMerchantIdentityMetadata` 相关的内部逻辑。

参数:
- `prov` (`payment.Provider`): 参数 `prov`，类型 `payment.Provider`，具体语义需要结合调用上下文。
返回值:
- `map[string]string`

## backend/internal/service/payment_refund.go

### `func psFilterLegacyOrderProviderInstances(orderPaymentType string, instances []*dbent.PaymentProviderInstance) []*dbent.PaymentProviderInstance`

- 定义位置: [backend/internal/service/payment_refund.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_refund.go:111)
- 作用: 处理 `psFilterLegacyOrderProviderInstances` 相关的内部逻辑。

参数:
- `orderPaymentType` (`string`): 参数 `orderPaymentType`，类型 `string`，具体语义需要结合调用上下文。
- `instances` (`[]*dbent.PaymentProviderInstance`): 参数 `instances`，类型 `[]*dbent.PaymentProviderInstance`，具体语义需要结合调用上下文。
返回值:
- `[]*dbent.PaymentProviderInstance`

### `func psLegacyOrderMatchesInstance(orderPaymentType string, inst *dbent.PaymentProviderInstance) bool`

- 定义位置: [backend/internal/service/payment_refund.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_refund.go:127)
- 作用: 处理 `psLegacyOrderMatchesInstance` 相关的内部逻辑。

参数:
- `orderPaymentType` (`string`): 参数 `orderPaymentType`，类型 `string`，具体语义需要结合调用上下文。
- `inst` (`*dbent.PaymentProviderInstance`): 参数 `inst`，类型 `*dbent.PaymentProviderInstance`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func formatGatewayRefundAmount(amount float64, order *dbent.PaymentOrder) string`

- 定义位置: [backend/internal/service/payment_refund.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_refund.go:355)
- 作用: 处理 `formatGatewayRefundAmount` 相关的内部逻辑。

参数:
- `amount` (`float64`): 金额值。
- `order` (`*dbent.PaymentOrder`): 参数 `order`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func validateRefundProviderResponse(resp *payment.RefundResponse) error`

- 定义位置: [backend/internal/service/payment_refund.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_refund.go:359)
- 作用: 处理 `validateRefundProviderResponse` 相关的内部逻辑。

参数:
- `resp` (`*payment.RefundResponse`): 响应对象、上游响应或待填充的输出结构。
返回值:
- `error`

## backend/internal/service/payment_resume_lookup.go

### `func invalidResumeTokenMatchError() error`

- 定义位置: [backend/internal/service/payment_resume_lookup.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_lookup.go:61)
- 作用: 处理 `invalidResumeTokenMatchError` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `error`

## backend/internal/service/payment_resume_service.go

### `func NewPaymentResumeService(signingKey []byte, verifyFallbacks ...[]byte) *PaymentResumeService`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:80)
- 作用: 构造 `PaymentResumeService` 实例。

参数:
- `signingKey` (`[]byte`): 字节数据 `signingKey`，通常是原始报文、二进制内容或序列化结果。
- `verifyFallbacks` (`...[]byte`): 字节数据 `verifyFallbacks`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `*PaymentResumeService`

### `func NormalizeVisibleMethod(method string) string`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:116)
- 作用: 规范化 `VisibleMethod` 的输入或内部表示。

参数:
- `method` (`string`): 参数 `method`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func NormalizeVisibleMethods(methods []string) []string`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:120)
- 作用: 规范化 `VisibleMethods` 的输入或内部表示。

参数:
- `methods` (`[]string`): 参数 `methods`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `[]string`

### `func NormalizePaymentSource(source string) string`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:140)
- 作用: 规范化 `PaymentSource` 的输入或内部表示。

参数:
- `source` (`string`): 参数 `source`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func NormalizeVisibleMethodSource(method, source string) string`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:151)
- 作用: 规范化 `VisibleMethodSource` 的输入或内部表示。

参数:
- `method` (`string`): 参数 `method`，类型 `string`，具体语义需要结合调用上下文。
- `source` (`string`): 参数 `source`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func VisibleMethodProviderKeyForSource(method, source string) (string, bool)`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:171)
- 作用: 处理 `VisibleMethodProviderKeyForSource` 相关的内部逻辑。

参数:
- `method` (`string`): 参数 `method`，类型 `string`，具体语义需要结合调用上下文。
- `source` (`string`): 参数 `source`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `bool`

### `func newVisibleMethodLoadBalancer(inner payment.LoadBalancer, configService *PaymentConfigService) payment.LoadBalancer`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:186)
- 作用: 处理 `newVisibleMethodLoadBalancer` 相关的内部逻辑。

参数:
- `inner` (`payment.LoadBalancer`): 参数 `inner`，类型 `payment.LoadBalancer`，具体语义需要结合调用上下文。
- `configService` (`*PaymentConfigService`): 参数 `configService`，类型 `*PaymentConfigService`，具体语义需要结合调用上下文。
返回值:
- `payment.LoadBalancer`

### `func visibleMethodEnabledSettingKey(method string) string`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:213)
- 作用: 处理 `visibleMethodEnabledSettingKey` 相关的内部逻辑。

参数:
- `method` (`string`): 参数 `method`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func visibleMethodSourceSettingKey(method string) string`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:224)
- 作用: 处理 `visibleMethodSourceSettingKey` 相关的内部逻辑。

参数:
- `method` (`string`): 参数 `method`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func CanonicalizeReturnURL(raw string, srcHost string, srcURL string) (string, error)`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:235)
- 作用: 判断是否可以执行 `onicalizeReturnURL`。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
- `srcHost` (`string`): 参数 `srcHost`，类型 `string`，具体语义需要结合调用上下文。
- `srcURL` (`string`): 参数 `srcURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func allowedReturnURLHost(returnURLHost string, requestHost string, refererURL string) bool`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:260)
- 作用: 处理 `allowedReturnURLHost` 相关的内部逻辑。

参数:
- `returnURLHost` (`string`): 参数 `returnURLHost`，类型 `string`，具体语义需要结合调用上下文。
- `requestHost` (`string`): 参数 `requestHost`，类型 `string`，具体语义需要结合调用上下文。
- `refererURL` (`string`): 参数 `refererURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func buildPaymentReturnURL(base string, orderID int64, outTradeNo string, resumeToken string) (string, error)`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:276)
- 作用: 处理 `buildPaymentReturnURL` 相关的内部逻辑。

参数:
- `base` (`string`): 参数 `base`，类型 `string`，具体语义需要结合调用上下文。
- `orderID` (`int64`): 支付订单 ID。
- `outTradeNo` (`string`): 参数 `outTradeNo`，类型 `string`，具体语义需要结合调用上下文。
- `resumeToken` (`string`): 参数 `resumeToken`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func sameOriginHost(returnURLHost string, requestHost string) bool`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:307)
- 作用: 处理 `sameOriginHost` 相关的内部逻辑。

参数:
- `returnURLHost` (`string`): 参数 `returnURLHost`，类型 `string`，具体语义需要结合调用上下文。
- `requestHost` (`string`): 参数 `requestHost`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func splitHostPortDefault(raw string) (string, string)`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:325)
- 作用: 处理 `splitHostPortDefault` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `string`
- `string`

### `func validatePaymentResumeExpiry(expiresAt int64, code, message string) error`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:458)
- 作用: 处理 `validatePaymentResumeExpiry` 相关的内部逻辑。

参数:
- `expiresAt` (`int64`): 参数 `expiresAt`，类型 `int64`，具体语义需要结合调用上下文。
- `code` (`string`): 验证码、授权码、兑换码或其他短码。
- `message` (`string`): 错误信息、提示语或日志文本。
返回值:
- `error`

### `func signPaymentResumePayload(payload string, key []byte) string`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:472)
- 作用: 处理 `signPaymentResumePayload` 相关的内部逻辑。

参数:
- `payload` (`string`): 参数 `payload`，类型 `string`，具体语义需要结合调用上下文。
- `key` (`[]byte`): 键名、缓存 key 或映射键。
返回值:
- `string`

## backend/internal/service/payment_service.go

### `func generateOutTradeNo() string`

- 定义位置: [backend/internal/service/payment_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_service.go:57)
- 作用: generateOutTradeNo creates a unique external order ID for payment providers. Format: sub2_20250409aB3kX9mQ (prefix + date + 8-char random)
- 源码注释: generateOutTradeNo creates a unique external order ID for payment providers. Format: sub2_20250409aB3kX9mQ (prefix + date + 8-char random)

参数:
- 无参数。
返回值:
- `string`

### `func generateRandomString(n int) string`

- 定义位置: [backend/internal/service/payment_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_service.go:63)
- 作用: 处理 `generateRandomString` 相关的内部逻辑。

参数:
- `n` (`int`): 参数 `n`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func NewPaymentService(entClient *dbent.Client, registry *payment.Registry, loadBalancer payment.LoadBalancer, redeemService *RedeemService, subscriptionSvc *SubscriptionService, configService *PaymentConfigService, userRepo UserRepository, groupRepo GroupRepository, affiliateService *AffiliateService) *PaymentService`

- 定义位置: [backend/internal/service/payment_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_service.go:191)
- 作用: 构造 `PaymentService` 实例。

参数:
- `entClient` (`*dbent.Client`): 参数 `entClient`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
- `registry` (`*payment.Registry`): 参数 `registry`，类型 `*payment.Registry`，具体语义需要结合调用上下文。
- `loadBalancer` (`payment.LoadBalancer`): 参数 `loadBalancer`，类型 `payment.LoadBalancer`，具体语义需要结合调用上下文。
- `redeemService` (`*RedeemService`): 参数 `redeemService`，类型 `*RedeemService`，具体语义需要结合调用上下文。
- `subscriptionSvc` (`*SubscriptionService`): 参数 `subscriptionSvc`，类型 `*SubscriptionService`，具体语义需要结合调用上下文。
- `configService` (`*PaymentConfigService`): 参数 `configService`，类型 `*PaymentConfigService`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
- `affiliateService` (`*AffiliateService`): 参数 `affiliateService`，类型 `*AffiliateService`，具体语义需要结合调用上下文。
返回值:
- `*PaymentService`

### `func psIsRefundStatus(s string) bool`

- 定义位置: [backend/internal/service/payment_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_service.go:247)
- 作用: 处理 `psIsRefundStatus` 相关的内部逻辑。

参数:
- `s` (`string`): 参数 `s`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func psErrMsg(err error) string`

- 定义位置: [backend/internal/service/payment_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_service.go:255)
- 作用: 处理 `psErrMsg` 相关的内部逻辑。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func psNilIfEmpty(s string) *string`

- 定义位置: [backend/internal/service/payment_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_service.go:262)
- 作用: 处理 `psNilIfEmpty` 相关的内部逻辑。

参数:
- `s` (`string`): 参数 `s`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*string`

### `func NewLegacyAwarePaymentResumeService(legacyKey []byte) *PaymentResumeService`

- 定义位置: [backend/internal/service/payment_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_service.go:276)
- 作用: 构造 `LegacyAwarePaymentResumeService` 实例。

参数:
- `legacyKey` (`[]byte`): 字节数据 `legacyKey`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `*PaymentResumeService`

### `func psNewPaymentResumeService(configService *PaymentConfigService) *PaymentResumeService`

- 定义位置: [backend/internal/service/payment_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_service.go:280)
- 作用: 处理 `psNewPaymentResumeService` 相关的内部逻辑。

参数:
- `configService` (`*PaymentConfigService`): 参数 `configService`，类型 `*PaymentConfigService`，具体语义需要结合调用上下文。
返回值:
- `*PaymentResumeService`

### `func newLegacyAwarePaymentResumeService(legacyKey []byte) *PaymentResumeService`

- 定义位置: [backend/internal/service/payment_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_service.go:284)
- 作用: 处理 `newLegacyAwarePaymentResumeService` 相关的内部逻辑。

参数:
- `legacyKey` (`[]byte`): 字节数据 `legacyKey`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `*PaymentResumeService`

### `func psResumeLegacyVerificationKey(configService *PaymentConfigService) []byte`

- 定义位置: [backend/internal/service/payment_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_service.go:289)
- 作用: 处理 `psResumeLegacyVerificationKey` 相关的内部逻辑。

参数:
- `configService` (`*PaymentConfigService`): 参数 `configService`，类型 `*PaymentConfigService`，具体语义需要结合调用上下文。
返回值:
- `[]byte`

### `func resolvePaymentResumeSigningKeys(legacyKey []byte) ([]byte, [][]byte)`

- 定义位置: [backend/internal/service/payment_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_service.go:296)
- 作用: 处理 `resolvePaymentResumeSigningKeys` 相关的内部逻辑。

参数:
- `legacyKey` (`[]byte`): 字节数据 `legacyKey`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `[]byte`
- `[][]byte`

### `func parsePaymentResumeSigningKey(raw string) []byte`

- 定义位置: [backend/internal/service/payment_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_service.go:310)
- 作用: 处理 `parsePaymentResumeSigningKey` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `[]byte`

### `func psSliceContains(sl []string, s string) bool`

- 定义位置: [backend/internal/service/payment_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_service.go:323)
- 作用: 处理 `psSliceContains` 相关的内部逻辑。

参数:
- `sl` (`[]string`): 参数 `sl`，类型 `[]string`，具体语义需要结合调用上下文。
- `s` (`string`): 参数 `s`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func psComputeValidityDays(days int, unit string) int`

- 定义位置: [backend/internal/service/payment_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_service.go:338)
- 作用: 处理 `psComputeValidityDays` 相关的内部逻辑。

参数:
- `days` (`int`): 参数 `days`，类型 `int`，具体语义需要结合调用上下文。
- `unit` (`string`): 参数 `unit`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `int`

### `func psStartOfDayUTC(t time.Time) time.Time`

- 定义位置: [backend/internal/service/payment_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_service.go:349)
- 作用: 处理 `psStartOfDayUTC` 相关的内部逻辑。

参数:
- `t` (`time.Time`): 时间参数 `t`。
返回值:
- `time.Time`

### `func applyPagination(pageSize, page int) (size, pg int)`

- 定义位置: [backend/internal/service/payment_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_service.go:354)
- 作用: 处理 `applyPagination` 相关的内部逻辑。

参数:
- `pageSize` (`int`): 参数 `pageSize`，类型 `int`，具体语义需要结合调用上下文。
- `page` (`int`): 参数 `page`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `size int`
- `pg int`

## backend/internal/service/payment_stats.go

### `func computeBasicStats(st *DashboardStats, orders []*dbent.PaymentOrder, todayStart time.Time)`

- 定义位置: [backend/internal/service/payment_stats.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_stats.go:56)
- 作用: 处理 `computeBasicStats` 相关的内部逻辑。

参数:
- `st` (`*DashboardStats`): 参数 `st`，类型 `*DashboardStats`，具体语义需要结合调用上下文。
- `orders` (`[]*dbent.PaymentOrder`): 参数 `orders`，类型 `[]*dbent.PaymentOrder`，具体语义需要结合调用上下文。
- `todayStart` (`time.Time`): 时间参数 `todayStart`。
返回值:
- 无返回值。

### `func buildDailySeries(orders []*dbent.PaymentOrder, since time.Time, days int) []DailyStats`

- 定义位置: [backend/internal/service/payment_stats.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_stats.go:75)
- 作用: 处理 `buildDailySeries` 相关的内部逻辑。

参数:
- `orders` (`[]*dbent.PaymentOrder`): 参数 `orders`，类型 `[]*dbent.PaymentOrder`，具体语义需要结合调用上下文。
- `since` (`time.Time`): 时间参数 `since`。
- `days` (`int`): 参数 `days`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `[]DailyStats`

### `func buildMethodDistribution(orders []*dbent.PaymentOrder) []PaymentMethodStat`

- 定义位置: [backend/internal/service/payment_stats.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_stats.go:103)
- 作用: 处理 `buildMethodDistribution` 相关的内部逻辑。

参数:
- `orders` (`[]*dbent.PaymentOrder`): 参数 `orders`，类型 `[]*dbent.PaymentOrder`，具体语义需要结合调用上下文。
返回值:
- `[]PaymentMethodStat`

### `func buildTopUsers(orders []*dbent.PaymentOrder) []TopUserStat`

- 定义位置: [backend/internal/service/payment_stats.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_stats.go:122)
- 作用: 处理 `buildTopUsers` 相关的内部逻辑。

参数:
- `orders` (`[]*dbent.PaymentOrder`): 参数 `orders`，类型 `[]*dbent.PaymentOrder`，具体语义需要结合调用上下文。
返回值:
- `[]TopUserStat`

## backend/internal/service/payment_visible_method_instances.go

### `func enabledVisibleMethodsForProvider(providerKey, supportedTypes string) []string`

- 定义位置: [backend/internal/service/payment_visible_method_instances.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_visible_method_instances.go:15)
- 作用: 处理 `enabledVisibleMethodsForProvider` 相关的内部逻辑。

参数:
- `providerKey` (`string`): 参数 `providerKey`，类型 `string`，具体语义需要结合调用上下文。
- `supportedTypes` (`string`): 参数 `supportedTypes`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]string`

### `func providerSupportsVisibleMethod(inst *dbent.PaymentProviderInstance, method string) bool`

- 定义位置: [backend/internal/service/payment_visible_method_instances.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_visible_method_instances.go:63)
- 作用: 处理 `providerSupportsVisibleMethod` 相关的内部逻辑。

参数:
- `inst` (`*dbent.PaymentProviderInstance`): 参数 `inst`，类型 `*dbent.PaymentProviderInstance`，具体语义需要结合调用上下文。
- `method` (`string`): 参数 `method`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func filterEnabledVisibleMethodInstances(instances []*dbent.PaymentProviderInstance, method string) []*dbent.PaymentProviderInstance`

- 定义位置: [backend/internal/service/payment_visible_method_instances.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_visible_method_instances.go:76)
- 作用: 处理 `filterEnabledVisibleMethodInstances` 相关的内部逻辑。

参数:
- `instances` (`[]*dbent.PaymentProviderInstance`): 参数 `instances`，类型 `[]*dbent.PaymentProviderInstance`，具体语义需要结合调用上下文。
- `method` (`string`): 参数 `method`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]*dbent.PaymentProviderInstance`

### `func filterVisibleMethodInstancesByProviderKey(instances []*dbent.PaymentProviderInstance, method string, providerKey string) []*dbent.PaymentProviderInstance`

- 定义位置: [backend/internal/service/payment_visible_method_instances.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_visible_method_instances.go:86)
- 作用: 处理 `filterVisibleMethodInstancesByProviderKey` 相关的内部逻辑。

参数:
- `instances` (`[]*dbent.PaymentProviderInstance`): 参数 `instances`，类型 `[]*dbent.PaymentProviderInstance`，具体语义需要结合调用上下文。
- `method` (`string`): 参数 `method`，类型 `string`，具体语义需要结合调用上下文。
- `providerKey` (`string`): 参数 `providerKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]*dbent.PaymentProviderInstance`

### `func distinctVisibleMethodProviderKeys(instances []*dbent.PaymentProviderInstance) []string`

- 定义位置: [backend/internal/service/payment_visible_method_instances.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_visible_method_instances.go:100)
- 作用: 处理 `distinctVisibleMethodProviderKeys` 相关的内部逻辑。

参数:
- `instances` (`[]*dbent.PaymentProviderInstance`): 参数 `instances`，类型 `[]*dbent.PaymentProviderInstance`，具体语义需要结合调用上下文。
返回值:
- `[]string`

### `func selectVisibleMethodInstanceByProviderKey(instances []*dbent.PaymentProviderInstance, providerKey string) *dbent.PaymentProviderInstance`

- 定义位置: [backend/internal/service/payment_visible_method_instances.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_visible_method_instances.go:121)
- 作用: 处理 `selectVisibleMethodInstanceByProviderKey` 相关的内部逻辑。

参数:
- `instances` (`[]*dbent.PaymentProviderInstance`): 参数 `instances`，类型 `[]*dbent.PaymentProviderInstance`，具体语义需要结合调用上下文。
- `providerKey` (`string`): 参数 `providerKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*dbent.PaymentProviderInstance`

## backend/internal/service/payment_webhook_provider.go

### `func psHasPinnedProviderInstance(order *dbent.PaymentOrder) bool`

- 定义位置: [backend/internal/service/payment_webhook_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_webhook_provider.go:115)
- 作用: 处理 `psHasPinnedProviderInstance` 相关的内部逻辑。

参数:
- `order` (`*dbent.PaymentOrder`): 参数 `order`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
返回值:
- `bool`

## backend/internal/service/pricing_service.go

### `func NewPricingService(cfg *config.Config, remoteClient PricingRemoteClient) *PricingService`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:116)
- 作用: NewPricingService 创建价格服务
- 源码注释: NewPricingService 创建价格服务

参数:
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `remoteClient` (`PricingRemoteClient`): 参数 `remoteClient`，类型 `PricingRemoteClient`，具体语义需要结合调用上下文。
返回值:
- `*PricingService`

### `func normalizeModelNameForPricing(model string) string`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:610)
- 作用: 处理 `normalizeModelNameForPricing` 相关的内部逻辑。

参数:
- `model` (`string`): 模型名称。
返回值:
- `string`

### `func lastSegment(model string) string`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:634)
- 作用: 处理 `lastSegment` 相关的内部逻辑。

参数:
- `model` (`string`): 模型名称。
返回值:
- `string`

### `func isNumeric(s string) bool`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:907)
- 作用: isNumeric 检查字符串是否为纯数字
- 源码注释: isNumeric 检查字符串是否为纯数字

参数:
- `s` (`string`): 参数 `s`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

## backend/internal/service/promo_service.go

### `func NewPromoService(promoRepo PromoCodeRepository, userRepo UserRepository, billingCacheService *BillingCacheService, entClient *dbent.Client, authCacheInvalidator APIKeyAuthCacheInvalidator) *PromoService`

- 定义位置: [backend/internal/service/promo_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/promo_service.go:35)
- 作用: NewPromoService 创建优惠码服务实例
- 源码注释: NewPromoService 创建优惠码服务实例

参数:
- `promoRepo` (`PromoCodeRepository`): 参数 `promoRepo`，类型 `PromoCodeRepository`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `billingCacheService` (`*BillingCacheService`): 参数 `billingCacheService`，类型 `*BillingCacheService`，具体语义需要结合调用上下文。
- `entClient` (`*dbent.Client`): 参数 `entClient`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
- `authCacheInvalidator` (`APIKeyAuthCacheInvalidator`): 参数 `authCacheInvalidator`，类型 `APIKeyAuthCacheInvalidator`，具体语义需要结合调用上下文。
返回值:
- `*PromoService`

## backend/internal/service/proxy_service.go

### `func NewProxyService(proxyRepo ProxyRepository) *ProxyService`

- 定义位置: [backend/internal/service/proxy_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/proxy_service.go:61)
- 作用: NewProxyService 创建代理服务实例
- 源码注释: NewProxyService 创建代理服务实例

参数:
- `proxyRepo` (`ProxyRepository`): 参数 `proxyRepo`，类型 `ProxyRepository`，具体语义需要结合调用上下文。
返回值:
- `*ProxyService`

## backend/internal/service/ratelimit_service.go

### `func NewRateLimitService(accountRepo AccountRepository, usageRepo UsageLogRepository, cfg *config.Config, geminiQuotaService *GeminiQuotaService, tempUnschedCache TempUnschedCache) *RateLimitService`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:70)
- 作用: NewRateLimitService 创建RateLimitService实例
- 源码注释: NewRateLimitService 创建RateLimitService实例

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `usageRepo` (`UsageLogRepository`): 参数 `usageRepo`，类型 `UsageLogRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `geminiQuotaService` (`*GeminiQuotaService`): 参数 `geminiQuotaService`，类型 `*GeminiQuotaService`，具体语义需要结合调用上下文。
- `tempUnschedCache` (`TempUnschedCache`): 参数 `tempUnschedCache`，类型 `TempUnschedCache`，具体语义需要结合调用上下文。
返回值:
- `*RateLimitService`

### `func geminiDailyLimit(quota GeminiQuota, modelClass geminiModelClass) int64`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:581)
- 作用: 处理 `geminiDailyLimit` 相关的内部逻辑。

参数:
- `quota` (`GeminiQuota`): 参数 `quota`，类型 `GeminiQuota`，具体语义需要结合调用上下文。
- `modelClass` (`geminiModelClass`): 参数 `modelClass`，类型 `geminiModelClass`，具体语义需要结合调用上下文。
返回值:
- `int64`

### `func geminiMinuteLimit(quota GeminiQuota, modelClass geminiModelClass) int64`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:593)
- 作用: 处理 `geminiMinuteLimit` 相关的内部逻辑。

参数:
- `quota` (`GeminiQuota`): 参数 `quota`，类型 `GeminiQuota`，具体语义需要结合调用上下文。
- `modelClass` (`geminiModelClass`): 参数 `modelClass`，类型 `geminiModelClass`，具体语义需要结合调用上下文。
返回值:
- `int64`

### `func geminiUsedRequests(quota GeminiQuota, modelClass geminiModelClass, totals GeminiUsageTotals, daily bool) int64`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:605)
- 作用: 处理 `geminiUsedRequests` 相关的内部逻辑。

参数:
- `quota` (`GeminiQuota`): 参数 `quota`，类型 `GeminiQuota`，具体语义需要结合调用上下文。
- `modelClass` (`geminiModelClass`): 参数 `modelClass`，类型 `geminiModelClass`，具体语义需要结合调用上下文。
- `totals` (`GeminiUsageTotals`): 参数 `totals`，类型 `GeminiUsageTotals`，具体语义需要结合调用上下文。
- `daily` (`bool`): 参数 `daily`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `int64`

### `func buildForbiddenErrorMessage(prefix string, upstreamMsg string, responseBody []byte, fallback string) string`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:677)
- 作用: 处理 `buildForbiddenErrorMessage` 相关的内部逻辑。

参数:
- `prefix` (`string`): 参数 `prefix`，类型 `string`，具体语义需要结合调用上下文。
- `upstreamMsg` (`string`): 参数 `upstreamMsg`，类型 `string`，具体语义需要结合调用上下文。
- `responseBody` (`[]byte`): 字节数据 `responseBody`，通常是原始报文、二进制内容或序列化结果。
- `fallback` (`string`): 参数 `fallback`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func clampRateLimit429CooldownSeconds(seconds int) int`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:963)
- 作用: 处理 `clampRateLimit429CooldownSeconds` 相关的内部逻辑。

参数:
- `seconds` (`int`): 参数 `seconds`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `int`

### `func calculateOpenAI429ResetTime(headers http.Header) *time.Time`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:975)
- 作用: calculateOpenAI429ResetTime 从 OpenAI 429 响应头计算正确的重置时间 返回 nil 表示无法从响应头中确定重置时间
- 源码注释: calculateOpenAI429ResetTime 从 OpenAI 429 响应头计算正确的重置时间 返回 nil 表示无法从响应头中确定重置时间

参数:
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
返回值:
- `*time.Time`

### `func calculateAnthropic429ResetTime(headers http.Header) *anthropic429Result`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1042)
- 作用: calculateAnthropic429ResetTime parses Anthropic's per-window rate-limit headers to determine which window (5h or 7d) actually triggered the 429. Headers used: - anthropic-ratelimit-unified-5h-utilization / anthropic-ratelimit-unified-5h-surpassed-threshold - anthropic-ratelimit-unified-5h-reset - anthropic-ratelimit-unified-7d-utilization / anthropic-ratelimit-unified-7d-surpassed-threshold - anthropic-ratelimit-unified-7d-reset Returns nil when the per-window headers are absent (caller should fall back to the aggregated anthropic-ratelimit-unified-reset header).
- 源码注释: calculateAnthropic429ResetTime parses Anthropic's per-window rate-limit headers to determine which window (5h or 7d) actually triggered the 429. Headers used: - anthropic-ratelimit-unified-5h-utilization / anthropic-ratelimit-unified-5h-surpassed-threshold - anthropic-ratelimit-unified-5h-reset - anthropic-ratelimit-unified-7d-utilization / anthropic-ratelimit-unified-7d-surpassed-threshold - anthropic-ratelimit-unified-7d-reset Returns nil when the per-window headers are absent (caller should fall back to the aggregated anthropic-ratelimit-unified-reset header).

参数:
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
返回值:
- `*anthropic429Result`

### `func isAnthropicWindowExceeded(headers http.Header, window string) bool`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1096)
- 作用: isAnthropicWindowExceeded checks whether a given Anthropic rate-limit window (e.g. "5h" or "7d") has been exceeded, using utilization and surpassed-threshold headers.
- 源码注释: isAnthropicWindowExceeded checks whether a given Anthropic rate-limit window (e.g. "5h" or "7d") has been exceeded, using utilization and surpassed-threshold headers.

参数:
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
- `window` (`string`): 参数 `window`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func pickSooner(a, b *time.Time) *time.Time`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1117)
- 作用: pickSooner returns whichever of the two time pointers is earlier. If only one is non-nil, it is returned. If both are nil, returns nil.
- 源码注释: pickSooner returns whichever of the two time pointers is earlier. If only one is non-nil, it is returned. If both are nil, returns nil.

参数:
- `a` (`*time.Time`): 时间参数 `a`。
- `b` (`*time.Time`): 时间参数 `b`。
返回值:
- `*time.Time`

### `func parseOpenAIRateLimitResetTime(body []byte) *int64`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1159)
- 作用: parseOpenAIRateLimitResetTime 解析 OpenAI 格式的 429 响应，返回重置时间的 Unix 时间戳 OpenAI 的 usage_limit_reached 错误格式： { "error": { "message": "The usage limit has been reached", "type": "usage_limit_reached", "resets_at": 1769404154, "resets_in_seconds": 133107 } }
- 源码注释: parseOpenAIRateLimitResetTime 解析 OpenAI 格式的 429 响应，返回重置时间的 Unix 时间戳 OpenAI 的 usage_limit_reached 错误格式： { "error": { "message": "The usage limit has been reached", "type": "usage_limit_reached", "resets_at": 1769404154, "resets_in_seconds": 133107 } }

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `*int64`

### `func parseOpenAIRateLimitPlanType(body []byte) string`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1202)
- 作用: 处理 `parseOpenAIRateLimitPlanType` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `string`

### `func persistOpenAI429PlanType(ctx context.Context, repo AccountRepository, account *Account, body []byte)`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1222)
- 作用: 处理 `persistOpenAI429PlanType` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `repo` (`AccountRepository`): 参数 `repo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- 无返回值。

### `func hasRecoverableRuntimeState(account *Account) bool`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1479)
- 作用: 处理 `hasRecoverableRuntimeState` 相关的内部逻辑。

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `bool`

### `func hasNonEmptyMapValue(extra map[string]any, key string) bool`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1493)
- 作用: 处理 `hasNonEmptyMapValue` 相关的内部逻辑。

参数:
- `extra` (`map[string]any`): 参数 `extra`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `bool`

### `func wasTempUnschedByStatusCode(reason string, statusCode int) bool`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1626)
- 作用: 处理 `wasTempUnschedByStatusCode` 相关的内部逻辑。

参数:
- `reason` (`string`): 参数 `reason`，类型 `string`，具体语义需要结合调用上下文。
- `statusCode` (`int`): HTTP 状态码或上游错误码。
返回值:
- `bool`

### `func matchTempUnschedKeyword(bodyLower string, keywords []string) string`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1642)
- 作用: 处理 `matchTempUnschedKeyword` 相关的内部逻辑。

参数:
- `bodyLower` (`string`): 参数 `bodyLower`，类型 `string`，具体语义需要结合调用上下文。
- `keywords` (`[]string`): 参数 `keywords`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func truncateTempUnschedMessage(body []byte, maxBytes int) string`

- 定义位置: [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1701)
- 作用: 处理 `truncateTempUnschedMessage` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `maxBytes` (`int`): 参数 `maxBytes`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/redeem_code.go

### `func GenerateRedeemCode() (string, error)`

- 定义位置: [backend/internal/service/redeem_code.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/redeem_code.go:35)
- 作用: 生成 `RedeemCode` 所需的标识、内容或衍生结果。

参数:
- 无参数。
返回值:
- `string`
- `error`

## backend/internal/service/redeem_service.go

### `func ContextSkipRedeemAffiliate(ctx context.Context) context.Context`

- 定义位置: [backend/internal/service/redeem_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/redeem_service.go:37)
- 作用: ContextSkipRedeemAffiliate returns a context that suppresses the redeem-level affiliate rebate. Used by payment fulfillment which handles rebate separately via applyAffiliateRebateForOrder (with audit-log deduplication).
- 源码注释: ContextSkipRedeemAffiliate returns a context that suppresses the redeem-level affiliate rebate. Used by payment fulfillment which handles rebate separately via applyAffiliateRebateForOrder (with audit-log deduplication).

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `context.Context`

### `func NewRedeemService(redeemRepo RedeemCodeRepository, userRepo UserRepository, subscriptionService *SubscriptionService, cache RedeemCache, billingCacheService *BillingCacheService, entClient *dbent.Client, authCacheInvalidator APIKeyAuthCacheInvalidator, affiliateService *AffiliateService) *RedeemService`

- 定义位置: [backend/internal/service/redeem_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/redeem_service.go:97)
- 作用: NewRedeemService 创建兑换码服务实例
- 源码注释: NewRedeemService 创建兑换码服务实例

参数:
- `redeemRepo` (`RedeemCodeRepository`): 参数 `redeemRepo`，类型 `RedeemCodeRepository`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `subscriptionService` (`*SubscriptionService`): 参数 `subscriptionService`，类型 `*SubscriptionService`，具体语义需要结合调用上下文。
- `cache` (`RedeemCache`): 参数 `cache`，类型 `RedeemCache`，具体语义需要结合调用上下文。
- `billingCacheService` (`*BillingCacheService`): 参数 `billingCacheService`，类型 `*BillingCacheService`，具体语义需要结合调用上下文。
- `entClient` (`*dbent.Client`): 参数 `entClient`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
- `authCacheInvalidator` (`APIKeyAuthCacheInvalidator`): 参数 `authCacheInvalidator`，类型 `APIKeyAuthCacheInvalidator`，具体语义需要结合调用上下文。
- `affiliateService` (`*AffiliateService`): 参数 `affiliateService`，类型 `*AffiliateService`，具体语义需要结合调用上下文。
返回值:
- `*RedeemService`

## backend/internal/service/refresh_policy.go

### `func ClaudeProviderRefreshPolicy() ProviderRefreshPolicy`

- 定义位置: [backend/internal/service/refresh_policy.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/refresh_policy.go:32)
- 作用: 处理 `ClaudeProviderRefreshPolicy` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `ProviderRefreshPolicy`

### `func OpenAIProviderRefreshPolicy() ProviderRefreshPolicy`

- 定义位置: [backend/internal/service/refresh_policy.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/refresh_policy.go:40)
- 作用: 处理 `OpenAIProviderRefreshPolicy` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `ProviderRefreshPolicy`

### `func GeminiProviderRefreshPolicy() ProviderRefreshPolicy`

- 定义位置: [backend/internal/service/refresh_policy.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/refresh_policy.go:48)
- 作用: 处理 `GeminiProviderRefreshPolicy` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `ProviderRefreshPolicy`

### `func AntigravityProviderRefreshPolicy() ProviderRefreshPolicy`

- 定义位置: [backend/internal/service/refresh_policy.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/refresh_policy.go:56)
- 作用: 处理 `AntigravityProviderRefreshPolicy` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `ProviderRefreshPolicy`

### `func DefaultBackgroundRefreshPolicy() BackgroundRefreshPolicy`

- 定义位置: [backend/internal/service/refresh_policy.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/refresh_policy.go:80)
- 作用: 处理 `DefaultBackgroundRefreshPolicy` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `BackgroundRefreshPolicy`

## backend/internal/service/registration_email_policy.go

### `func RegistrationEmailSuffix(email string) string`

- 定义位置: [backend/internal/service/registration_email_policy.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/registration_email_policy.go:15)
- 作用: RegistrationEmailSuffix extracts normalized suffix in "@domain" form.
- 源码注释: RegistrationEmailSuffix extracts normalized suffix in "@domain" form.

参数:
- `email` (`string`): 邮箱地址。
返回值:
- `string`

### `func IsRegistrationEmailSuffixAllowed(email string, whitelist []string) bool`

- 定义位置: [backend/internal/service/registration_email_policy.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/registration_email_policy.go:25)
- 作用: IsRegistrationEmailSuffixAllowed checks whether an email is allowed by suffix whitelist. Empty whitelist means allow all.
- 源码注释: IsRegistrationEmailSuffixAllowed checks whether an email is allowed by suffix whitelist. Empty whitelist means allow all.

参数:
- `email` (`string`): 邮箱地址。
- `whitelist` (`[]string`): 参数 `whitelist`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func NormalizeRegistrationEmailSuffixWhitelist(raw []string) ([]string, error)`

- 定义位置: [backend/internal/service/registration_email_policy.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/registration_email_policy.go:42)
- 作用: NormalizeRegistrationEmailSuffixWhitelist normalizes and validates suffix whitelist items.
- 源码注释: NormalizeRegistrationEmailSuffixWhitelist normalizes and validates suffix whitelist items.

参数:
- `raw` (`[]string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `[]string`
- `error`

### `func ParseRegistrationEmailSuffixWhitelist(raw string) []string`

- 定义位置: [backend/internal/service/registration_email_policy.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/registration_email_policy.go:48)
- 作用: ParseRegistrationEmailSuffixWhitelist parses persisted JSON into normalized suffixes. Invalid entries are ignored to keep old misconfigurations from breaking runtime reads.
- 源码注释: ParseRegistrationEmailSuffixWhitelist parses persisted JSON into normalized suffixes. Invalid entries are ignored to keep old misconfigurations from breaking runtime reads.

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `[]string`

### `func normalizeRegistrationEmailSuffixWhitelist(raw []string, strict bool) ([]string, error)`

- 定义位置: [backend/internal/service/registration_email_policy.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/registration_email_policy.go:64)
- 作用: 处理 `normalizeRegistrationEmailSuffixWhitelist` 相关的内部逻辑。

参数:
- `raw` (`[]string`): 未经处理的原始输入字符串或字节数据。
- `strict` (`bool`): 参数 `strict`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `[]string`
- `error`

### `func normalizeRegistrationEmailSuffix(raw string) (string, error)`

- 定义位置: [backend/internal/service/registration_email_policy.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/registration_email_policy.go:95)
- 作用: 处理 `normalizeRegistrationEmailSuffix` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `string`
- `error`

### `func splitEmailForPolicy(raw string) (local string, domain string, ok bool)`

- 定义位置: [backend/internal/service/registration_email_policy.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/registration_email_policy.go:116)
- 作用: 处理 `splitEmailForPolicy` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `local string`
- `domain string`
- `ok bool`

## backend/internal/service/request_metadata.go

### `func RequestMetadataFallbackStats() (isMaxTokensOneHaiku, thinkingEnabled, prefetchedStickyAccount, prefetchedStickyGroup, singleAccountRetry, accountSwitchCount int64)`

- 定义位置: [backend/internal/service/request_metadata.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/request_metadata.go:32)
- 作用: 处理 `RequestMetadataFallbackStats` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `isMaxTokensOneHaiku int64`
- `thinkingEnabled int64`
- `prefetchedStickyAccount int64`
- `prefetchedStickyGroup int64`
- `singleAccountRetry int64`
- `accountSwitchCount int64`

### `func metadataFromContext(ctx context.Context) *RequestMetadata`

- 定义位置: [backend/internal/service/request_metadata.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/request_metadata.go:41)
- 作用: 处理 `metadataFromContext` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*RequestMetadata`

### `func updateRequestMetadata(ctx context.Context, bridgeOldKeys bool, update func(md *RequestMetadata), legacyBridge func(ctx context.Context) context.Context) context.Context`

- 定义位置: [backend/internal/service/request_metadata.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/request_metadata.go:49)
- 作用: 处理 `updateRequestMetadata` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `bridgeOldKeys` (`bool`): 参数 `bridgeOldKeys`，类型 `bool`，具体语义需要结合调用上下文。
- `update` (`func(md *RequestMetadata)`): 参数 `update`，类型 `func(md *RequestMetadata)`，具体语义需要结合调用上下文。
- `legacyBridge` (`func(ctx context.Context) context.Context`): 参数 `legacyBridge`，类型 `func(ctx context.Context) context.Context`，具体语义需要结合调用上下文。
返回值:
- `context.Context`

### `func WithIsMaxTokensOneHaikuRequest(ctx context.Context, value bool, bridgeOldKeys bool) context.Context`

- 定义位置: [backend/internal/service/request_metadata.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/request_metadata.go:71)
- 作用: 处理 `WithIsMaxTokensOneHaikuRequest` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `value` (`bool`): 待写入、待解析或待比较的值。
- `bridgeOldKeys` (`bool`): 参数 `bridgeOldKeys`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `context.Context`

### `func WithThinkingEnabled(ctx context.Context, value bool, bridgeOldKeys bool) context.Context`

- 定义位置: [backend/internal/service/request_metadata.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/request_metadata.go:80)
- 作用: 处理 `WithThinkingEnabled` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `value` (`bool`): 待写入、待解析或待比较的值。
- `bridgeOldKeys` (`bool`): 参数 `bridgeOldKeys`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `context.Context`

### `func WithPrefetchedStickySession(ctx context.Context, accountID, groupID int64, bridgeOldKeys bool) context.Context`

- 定义位置: [backend/internal/service/request_metadata.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/request_metadata.go:89)
- 作用: 处理 `WithPrefetchedStickySession` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
- `groupID` (`int64`): 目标分组 ID。
- `bridgeOldKeys` (`bool`): 参数 `bridgeOldKeys`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `context.Context`

### `func WithSingleAccountRetry(ctx context.Context, value bool, bridgeOldKeys bool) context.Context`

- 定义位置: [backend/internal/service/request_metadata.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/request_metadata.go:101)
- 作用: 处理 `WithSingleAccountRetry` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `value` (`bool`): 待写入、待解析或待比较的值。
- `bridgeOldKeys` (`bool`): 参数 `bridgeOldKeys`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `context.Context`

### `func WithAccountSwitchCount(ctx context.Context, value int, bridgeOldKeys bool) context.Context`

- 定义位置: [backend/internal/service/request_metadata.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/request_metadata.go:110)
- 作用: 处理 `WithAccountSwitchCount` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `value` (`int`): 待写入、待解析或待比较的值。
- `bridgeOldKeys` (`bool`): 参数 `bridgeOldKeys`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `context.Context`

### `func IsMaxTokensOneHaikuRequestFromContext(ctx context.Context) (bool, bool)`

- 定义位置: [backend/internal/service/request_metadata.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/request_metadata.go:119)
- 作用: 判断 `MaxTokensOneHaikuRequestFromContext` 条件是否成立。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`
- `bool`

### `func ThinkingEnabledFromContext(ctx context.Context) (bool, bool)`

- 定义位置: [backend/internal/service/request_metadata.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/request_metadata.go:133)
- 作用: 处理 `ThinkingEnabledFromContext` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`
- `bool`

### `func PrefetchedStickyGroupIDFromContext(ctx context.Context) (int64, bool)`

- 定义位置: [backend/internal/service/request_metadata.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/request_metadata.go:147)
- 作用: 处理 `PrefetchedStickyGroupIDFromContext` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `int64`
- `bool`

### `func PrefetchedStickyAccountIDFromContext(ctx context.Context) (int64, bool)`

- 定义位置: [backend/internal/service/request_metadata.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/request_metadata.go:166)
- 作用: 处理 `PrefetchedStickyAccountIDFromContext` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `int64`
- `bool`

### `func SingleAccountRetryFromContext(ctx context.Context) (bool, bool)`

- 定义位置: [backend/internal/service/request_metadata.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/request_metadata.go:185)
- 作用: 处理 `SingleAccountRetryFromContext` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`
- `bool`

### `func AccountSwitchCountFromContext(ctx context.Context) (int, bool)`

- 定义位置: [backend/internal/service/request_metadata.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/request_metadata.go:199)
- 作用: 处理 `AccountSwitchCountFromContext` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `int`
- `bool`

## backend/internal/service/response_header_filter.go

### `func compileResponseHeaderFilter(cfg *config.Config) *responseheaders.CompiledHeaderFilter`

- 定义位置: [backend/internal/service/response_header_filter.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/response_header_filter.go:8)
- 作用: 处理 `compileResponseHeaderFilter` 相关的内部逻辑。

参数:
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*responseheaders.CompiledHeaderFilter`

## backend/internal/service/scheduled_test_runner_service.go

### `func NewScheduledTestRunnerService(planRepo ScheduledTestPlanRepository, scheduledSvc *ScheduledTestService, accountTestSvc *AccountTestService, rateLimitSvc *RateLimitService, cfg *config.Config) *ScheduledTestRunnerService`

- 定义位置: [backend/internal/service/scheduled_test_runner_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduled_test_runner_service.go:29)
- 作用: NewScheduledTestRunnerService creates a new runner.
- 源码注释: NewScheduledTestRunnerService creates a new runner.

参数:
- `planRepo` (`ScheduledTestPlanRepository`): 参数 `planRepo`，类型 `ScheduledTestPlanRepository`，具体语义需要结合调用上下文。
- `scheduledSvc` (`*ScheduledTestService`): 参数 `scheduledSvc`，类型 `*ScheduledTestService`，具体语义需要结合调用上下文。
- `accountTestSvc` (`*AccountTestService`): 参数 `accountTestSvc`，类型 `*AccountTestService`，具体语义需要结合调用上下文。
- `rateLimitSvc` (`*RateLimitService`): 参数 `rateLimitSvc`，类型 `*RateLimitService`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*ScheduledTestRunnerService`

## backend/internal/service/scheduled_test_service.go

### `func NewScheduledTestService(planRepo ScheduledTestPlanRepository, resultRepo ScheduledTestResultRepository) *ScheduledTestService`

- 定义位置: [backend/internal/service/scheduled_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduled_test_service.go:20)
- 作用: NewScheduledTestService creates a new ScheduledTestService.
- 源码注释: NewScheduledTestService creates a new ScheduledTestService.

参数:
- `planRepo` (`ScheduledTestPlanRepository`): 参数 `planRepo`，类型 `ScheduledTestPlanRepository`，具体语义需要结合调用上下文。
- `resultRepo` (`ScheduledTestResultRepository`): 参数 `resultRepo`，类型 `ScheduledTestResultRepository`，具体语义需要结合调用上下文。
返回值:
- `*ScheduledTestService`

### `func computeNextRun(cronExpr string, from time.Time) (time.Time, error)`

- 定义位置: [backend/internal/service/scheduled_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduled_test_service.go:88)
- 作用: 处理 `computeNextRun` 相关的内部逻辑。

参数:
- `cronExpr` (`string`): 参数 `cronExpr`，类型 `string`，具体语义需要结合调用上下文。
- `from` (`time.Time`): 时间参数 `from`。
返回值:
- `time.Time`
- `error`

## backend/internal/service/scheduler_cache.go

### `func ParseSchedulerBucket(raw string) (SchedulerBucket, bool)`

- 定义位置: [backend/internal/service/scheduler_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_cache.go:27)
- 作用: 解析 `SchedulerBucket` 输入并转换为内部表示。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `SchedulerBucket`
- `bool`

## backend/internal/service/scheduler_snapshot_service.go

### `func NewSchedulerSnapshotService(cache SchedulerCache, outboxRepo SchedulerOutboxRepository, accountRepo AccountRepository, groupRepo GroupRepository, cfg *config.Config) *SchedulerSnapshotService`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:45)
- 作用: 构造 `SchedulerSnapshotService` 实例。

参数:
- `cache` (`SchedulerCache`): 参数 `cache`，类型 `SchedulerCache`，具体语义需要结合调用上下文。
- `outboxRepo` (`SchedulerOutboxRepository`): 参数 `outboxRepo`，类型 `SchedulerOutboxRepository`，具体语义需要结合调用上下文。
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*SchedulerSnapshotService`

### `func dedupeBuckets(in []SchedulerBucket) []SchedulerBucket`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:816)
- 作用: 处理 `dedupeBuckets` 相关的内部逻辑。

参数:
- `in` (`[]SchedulerBucket`): 参数 `in`，类型 `[]SchedulerBucket`，具体语义需要结合调用上下文。
返回值:
- `[]SchedulerBucket`

### `func derefAccounts(accounts []*Account) []Account`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:830)
- 作用: 处理 `derefAccounts` 相关的内部逻辑。

参数:
- `accounts` (`[]*Account`): 账号对象集合。
返回值:
- `[]Account`

### `func parseInt64Slice(value any) []int64`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:844)
- 作用: 处理 `parseInt64Slice` 相关的内部逻辑。

参数:
- `value` (`any`): 待写入、待解析或待比较的值。
返回值:
- `[]int64`

### `func toInt64(value any) (int64, bool)`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:858)
- 作用: 处理 `toInt64` 相关的内部逻辑。

参数:
- `value` (`any`): 待写入、待解析或待比较的值。
返回值:
- `int64`
- `bool`

### `func newFallbackLimiter(maxQPS int) *fallbackLimiter`

- 定义位置: [backend/internal/service/scheduler_snapshot_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/scheduler_snapshot_service.go:881)
- 作用: 处理 `newFallbackLimiter` 相关的内部逻辑。

参数:
- `maxQPS` (`int`): 参数 `maxQPS`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*fallbackLimiter`

## backend/internal/service/setting_service.go

### `func normalizeLoginAgreementMode(raw string) string`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:226)
- 作用: 处理 `normalizeLoginAgreementMode` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `string`

### `func defaultLoginAgreementDocuments() []LoginAgreementDocument`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:235)
- 作用: 处理 `defaultLoginAgreementDocuments` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `[]LoginAgreementDocument`

### `func normalizeLoginAgreementDocumentID(raw string) string`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:260)
- 作用: 处理 `normalizeLoginAgreementDocumentID` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `string`

### `func normalizeLoginAgreementDocuments(docs []LoginAgreementDocument) []LoginAgreementDocument`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:284)
- 作用: 处理 `normalizeLoginAgreementDocuments` 相关的内部逻辑。

参数:
- `docs` (`[]LoginAgreementDocument`): 参数 `docs`，类型 `[]LoginAgreementDocument`，具体语义需要结合调用上下文。
返回值:
- `[]LoginAgreementDocument`

### `func parseLoginAgreementDocuments(raw string) []LoginAgreementDocument`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:312)
- 作用: 处理 `parseLoginAgreementDocuments` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `[]LoginAgreementDocument`

### `func marshalLoginAgreementDocuments(docs []LoginAgreementDocument) (string, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:328)
- 作用: 处理 `marshalLoginAgreementDocuments` 相关的内部逻辑。

参数:
- `docs` (`[]LoginAgreementDocument`): 参数 `docs`，类型 `[]LoginAgreementDocument`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func buildLoginAgreementRevision(updatedAt string, docs []LoginAgreementDocument) string`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:340)
- 作用: 处理 `buildLoginAgreementRevision` 相关的内部逻辑。

参数:
- `updatedAt` (`string`): 参数 `updatedAt`，类型 `string`，具体语义需要结合调用上下文。
- `docs` (`[]LoginAgreementDocument`): 参数 `docs`，类型 `[]LoginAgreementDocument`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func normalizeWeChatConnectModeSetting(raw string) string`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:356)
- 作用: 处理 `normalizeWeChatConnectModeSetting` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `string`

### `func defaultWeChatConnectScopeForMode(mode string) string`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:367)
- 作用: 处理 `defaultWeChatConnectScopeForMode` 相关的内部逻辑。

参数:
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func normalizeWeChatConnectScopeSetting(raw, mode string) string`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:377)
- 作用: 处理 `normalizeWeChatConnectScopeSetting` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func parseWeChatConnectCapabilitySettings(settings map[string]string, enabled bool, mode string) (bool, bool, bool)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:395)
- 作用: 处理 `parseWeChatConnectCapabilitySettings` 相关的内部逻辑。

参数:
- `settings` (`map[string]string`): 参数 `settings`，类型 `map[string]string`，具体语义需要结合调用上下文。
- `enabled` (`bool`): 布尔控制参数 `enabled`，用于开关或条件判断。
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`
- `bool`
- `bool`

### `func normalizeWeChatConnectStoredMode(openEnabled, mpEnabled, mobileEnabled bool, mode string) string`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:423)
- 作用: 处理 `normalizeWeChatConnectStoredMode` 相关的内部逻辑。

参数:
- `openEnabled` (`bool`): 参数 `openEnabled`，类型 `bool`，具体语义需要结合调用上下文。
- `mpEnabled` (`bool`): 参数 `mpEnabled`，类型 `bool`，具体语义需要结合调用上下文。
- `mobileEnabled` (`bool`): 参数 `mobileEnabled`，类型 `bool`，具体语义需要结合调用上下文。
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func mergeWeChatConnectCapabilitySettings(settings map[string]string, base config.WeChatConnectConfig, enabled bool, mode string) (bool, bool, bool)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:451)
- 作用: 处理 `mergeWeChatConnectCapabilitySettings` 相关的内部逻辑。

参数:
- `settings` (`map[string]string`): 参数 `settings`，类型 `map[string]string`，具体语义需要结合调用上下文。
- `base` (`config.WeChatConnectConfig`): 参数 `base`，类型 `config.WeChatConnectConfig`，具体语义需要结合调用上下文。
- `enabled` (`bool`): 布尔控制参数 `enabled`，用于开关或条件判断。
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`
- `bool`
- `bool`

### `func NewSettingService(settingRepo SettingRepository, cfg *config.Config) *SettingService`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:541)
- 作用: NewSettingService 创建系统设置服务实例
- 源码注释: NewSettingService 创建系统设置服务实例

参数:
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*SettingService`

### `func parseChannelMonitorInterval(raw string) int`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:762)
- 作用: parseChannelMonitorInterval parses the stored string and clamps to [15, 3600]. Empty / invalid input falls back to channelMonitorIntervalFallback.
- 源码注释: parseChannelMonitorInterval parses the stored string and clamps to [15, 3600]. Empty / invalid input falls back to channelMonitorIntervalFallback.

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `int`

### `func clampChannelMonitorInterval(v int) int`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:771)
- 作用: clampChannelMonitorInterval clamps v to the allowed range. 0 means "not provided".
- 源码注释: clampChannelMonitorInterval clamps v to the allowed range. 0 means "not provided".

参数:
- `v` (`int`): 参数 `v`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `int`

### `func DefaultWeChatConnectScopesForMode(mode string) string`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1017)
- 作用: 处理 `DefaultWeChatConnectScopesForMode` 相关的内部逻辑。

参数:
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func mergeEmailOAuthBaseConfig(base, override config.EmailOAuthProviderConfig) config.EmailOAuthProviderConfig`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1107)
- 作用: 处理 `mergeEmailOAuthBaseConfig` 相关的内部逻辑。

参数:
- `base` (`config.EmailOAuthProviderConfig`): 参数 `base`，类型 `config.EmailOAuthProviderConfig`，具体语义需要结合调用上下文。
- `override` (`config.EmailOAuthProviderConfig`): 参数 `override`，类型 `config.EmailOAuthProviderConfig`，具体语义需要结合调用上下文。
返回值:
- `config.EmailOAuthProviderConfig`

### `func filterUserVisibleMenuItems(raw string) json.RawMessage`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1169)
- 作用: filterUserVisibleMenuItems filters out admin-only menu items from a raw JSON array string, returning only items with visibility != "admin".
- 源码注释: filterUserVisibleMenuItems filters out admin-only menu items from a raw JSON array string, returning only items with visibility != "admin".

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `json.RawMessage`

### `func safeRawJSONArray(raw string) json.RawMessage`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1204)
- 作用: safeRawJSONArray returns raw as json.RawMessage if it's valid JSON, otherwise "[]".
- 源码注释: safeRawJSONArray returns raw as json.RawMessage if it's valid JSON, otherwise "[]".

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `json.RawMessage`

### `func extractOriginFromURL(rawURL string) string`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1253)
- 作用: extractOriginFromURL returns the scheme+host origin from rawURL. Only http and https schemes are accepted.
- 源码注释: extractOriginFromURL returns the scheme+host origin from rawURL. Only http and https schemes are accepted.

参数:
- `rawURL` (`string`): 参数 `rawURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func parseCustomMenuItemURLs(raw string) []string`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1269)
- 作用: parseCustomMenuItemURLs extracts URLs from a raw JSON array of custom menu items.
- 源码注释: parseCustomMenuItemURLs extracts URLs from a raw JSON array of custom menu items.

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `[]string`

### `func oidcUsePKCECompatibilityDefault(base config.OIDCConnectConfig) bool`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1289)
- 作用: 处理 `oidcUsePKCECompatibilityDefault` 相关的内部逻辑。

参数:
- `base` (`config.OIDCConnectConfig`): 参数 `base`，类型 `config.OIDCConnectConfig`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func oidcValidateIDTokenCompatibilityDefault(base config.OIDCConnectConfig) bool`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1296)
- 作用: 处理 `oidcValidateIDTokenCompatibilityDefault` 相关的内部逻辑。

参数:
- `base` (`config.OIDCConnectConfig`): 参数 `base`，类型 `config.OIDCConnectConfig`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func oidcCompatibilityWriteDefault(base config.OIDCConnectConfig, configured bool, raw string, explicit bool, explicitValue bool) bool`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1303)
- 作用: 处理 `oidcCompatibilityWriteDefault` 相关的内部逻辑。

参数:
- `base` (`config.OIDCConnectConfig`): 参数 `base`，类型 `config.OIDCConnectConfig`，具体语义需要结合调用上下文。
- `configured` (`bool`): 参数 `configured`，类型 `bool`，具体语义需要结合调用上下文。
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
- `explicit` (`bool`): 参数 `explicit`，类型 `bool`，具体语义需要结合调用上下文。
- `explicitValue` (`bool`): 参数 `explicitValue`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func clampAffiliateRebateRate(value float64) float64`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2877)
- 作用: 处理 `clampAffiliateRebateRate` 相关的内部逻辑。

参数:
- `value` (`float64`): 待写入、待解析或待比较的值。
返回值:
- `float64`

### `func isFalseSettingValue(value string) bool`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2890)
- 作用: 处理 `isFalseSettingValue` 相关的内部逻辑。

参数:
- `value` (`string`): 待写入、待解析或待比较的值。
返回值:
- `bool`

### `func normalizeVisibleMethodSettingSource(method, source string, enabled bool) (string, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2899)
- 作用: 处理 `normalizeVisibleMethodSettingSource` 相关的内部逻辑。

参数:
- `method` (`string`): 参数 `method`，类型 `string`，具体语义需要结合调用上下文。
- `source` (`string`): 参数 `source`，类型 `string`，具体语义需要结合调用上下文。
- `enabled` (`bool`): 布尔控制参数 `enabled`，用于开关或条件判断。
返回值:
- `string`
- `error`

### `func parseDefaultSubscriptions(raw string) []DefaultSubscriptionSetting`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2916)
- 作用: 处理 `parseDefaultSubscriptions` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `[]DefaultSubscriptionSetting`

### `func parseProviderDefaultGrantSettings(settings map[string]string, keys authSourceDefaultKeySet) ProviderDefaultGrantSettings`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2941)
- 作用: 处理 `parseProviderDefaultGrantSettings` 相关的内部逻辑。

参数:
- `settings` (`map[string]string`): 参数 `settings`，类型 `map[string]string`，具体语义需要结合调用上下文。
- `keys` (`authSourceDefaultKeySet`): 参数 `keys`，类型 `authSourceDefaultKeySet`，具体语义需要结合调用上下文。
返回值:
- `ProviderDefaultGrantSettings`

### `func writeProviderDefaultGrantUpdates(updates map[string]string, keys authSourceDefaultKeySet, settings ProviderDefaultGrantSettings)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2969)
- 作用: 处理 `writeProviderDefaultGrantUpdates` 相关的内部逻辑。

参数:
- `updates` (`map[string]string`): 参数 `updates`，类型 `map[string]string`，具体语义需要结合调用上下文。
- `keys` (`authSourceDefaultKeySet`): 参数 `keys`，类型 `authSourceDefaultKeySet`，具体语义需要结合调用上下文。
- `settings` (`ProviderDefaultGrantSettings`): 参数 `settings`，类型 `ProviderDefaultGrantSettings`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func mergeProviderDefaultGrantSettings(globalDefaults ProviderDefaultGrantSettings, providerDefaults ProviderDefaultGrantSettings) ProviderDefaultGrantSettings`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2986)
- 作用: 处理 `mergeProviderDefaultGrantSettings` 相关的内部逻辑。

参数:
- `globalDefaults` (`ProviderDefaultGrantSettings`): 参数 `globalDefaults`，类型 `ProviderDefaultGrantSettings`，具体语义需要结合调用上下文。
- `providerDefaults` (`ProviderDefaultGrantSettings`): 参数 `providerDefaults`，类型 `ProviderDefaultGrantSettings`，具体语义需要结合调用上下文。
返回值:
- `ProviderDefaultGrantSettings`

### `func parseTablePreferences(defaultPageSizeRaw, optionsRaw string) (int, []int)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3008)
- 作用: 处理 `parseTablePreferences` 相关的内部逻辑。

参数:
- `defaultPageSizeRaw` (`string`): 参数 `defaultPageSizeRaw`，类型 `string`，具体语义需要结合调用上下文。
- `optionsRaw` (`string`): 参数 `optionsRaw`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `int`
- `[]int`

### `func normalizeTablePreferences(defaultPageSize int, options []int) (int, []int)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3022)
- 作用: 处理 `normalizeTablePreferences` 相关的内部逻辑。

参数:
- `defaultPageSize` (`int`): 参数 `defaultPageSize`，类型 `int`，具体语义需要结合调用上下文。
- `options` (`[]int`): 参数 `options`，类型 `[]int`，具体语义需要结合调用上下文。
返回值:
- `int`
- `[]int`

### `func scopesContainOpenID(scopes string) bool`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3640)
- 作用: 处理 `scopesContainOpenID` 相关的内部逻辑。

参数:
- `scopes` (`string`): 参数 `scopes`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func oidcDefaultDiscoveryURL(issuerURL string) string`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3656)
- 作用: 处理 `oidcDefaultDiscoveryURL` 相关的内部逻辑。

参数:
- `issuerURL` (`string`): 布尔控制参数 `issuerURL`，用于开关或条件判断。
返回值:
- `string`

### `func oidcResolveProviderMetadata(ctx context.Context, discoveryURL string) (*oidcProviderMetadata, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3664)
- 作用: 处理 `oidcResolveProviderMetadata` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `discoveryURL` (`string`): 参数 `discoveryURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*oidcProviderMetadata`
- `error`

## backend/internal/service/settings_view.go

### `func firstNonEmpty(values ...string) string`

- 定义位置: [backend/internal/service/settings_view.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/settings_view.go:5)
- 作用: 处理 `firstNonEmpty` 相关的内部逻辑。

参数:
- `values` (`...string`): 参数 `values`，类型 `...string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func DefaultStreamTimeoutSettings() *StreamTimeoutSettings`

- 定义位置: [backend/internal/service/settings_view.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/settings_view.go:357)
- 作用: DefaultStreamTimeoutSettings 返回默认的流超时配置
- 源码注释: DefaultStreamTimeoutSettings 返回默认的流超时配置

参数:
- 无参数。
返回值:
- `*StreamTimeoutSettings`

### `func DefaultRectifierSettings() *RectifierSettings`

- 定义位置: [backend/internal/service/settings_view.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/settings_view.go:377)
- 作用: DefaultRectifierSettings 返回默认的整流器配置（全部启用）
- 源码注释: DefaultRectifierSettings 返回默认的整流器配置（全部启用）

参数:
- 无参数。
返回值:
- `*RectifierSettings`

### `func DefaultOverloadCooldownSettings() *OverloadCooldownSettings`

- 定义位置: [backend/internal/service/settings_view.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/settings_view.go:430)
- 作用: DefaultOverloadCooldownSettings 返回默认的过载冷却配置（启用，10分钟）
- 源码注释: DefaultOverloadCooldownSettings 返回默认的过载冷却配置（启用，10分钟）

参数:
- 无参数。
返回值:
- `*OverloadCooldownSettings`

### `func DefaultRateLimit429CooldownSettings() *RateLimit429CooldownSettings`

- 定义位置: [backend/internal/service/settings_view.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/settings_view.go:438)
- 作用: DefaultRateLimit429CooldownSettings 返回默认的429回避配置（启用，5秒）
- 源码注释: DefaultRateLimit429CooldownSettings 返回默认的429回避配置（启用，5秒）

参数:
- 无参数。
返回值:
- `*RateLimit429CooldownSettings`

### `func DefaultBetaPolicySettings() *BetaPolicySettings`

- 定义位置: [backend/internal/service/settings_view.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/settings_view.go:446)
- 作用: DefaultBetaPolicySettings 返回默认的 Beta 策略配置
- 源码注释: DefaultBetaPolicySettings 返回默认的 Beta 策略配置

参数:
- 无参数。
返回值:
- `*BetaPolicySettings`

### `func DefaultOpenAIFastPolicySettings() *OpenAIFastPolicySettings`

- 定义位置: [backend/internal/service/settings_view.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/settings_view.go:503)
- 作用: DefaultOpenAIFastPolicySettings 返回默认的 OpenAI fast 策略配置。 默认对所有模型的 priority（fast）请求执行 filter，即剔除 service_tier 字段， 让上游按 normal 优先级处理。 为什么 ModelWhitelist 为空（=对所有模型生效）： codex 客户端的 service_tier=fast 是用户级开关，与 model 字段正交。即使 用户使用 gpt-4 + fast，priority 配额仍会被消耗。如果默认规则只锁 gpt-5.5*，"用 gpt-4 + fast 透传 priority 上游" 这条路径就会绕过策略。 与 codex 真实语义对齐，默认对所有模型生效；管理员若需要只针对特定 模型，可在 admin UI 中显式配置 model_whitelist。
- 源码注释: DefaultOpenAIFastPolicySettings 返回默认的 OpenAI fast 策略配置。 默认对所有模型的 priority（fast）请求执行 filter，即剔除 service_tier 字段， 让上游按 normal 优先级处理。 为什么 ModelWhitelist 为空（=对所有模型生效）： codex 客户端的 service_tier=fast 是用户级开关，与 model 字段正交。即使 用户使用 gpt-4 + fast，priority 配额仍会被消耗。如果默认规则只锁 gpt-5.5*，"用 gpt-4 + fast 透传 priority 上游" 这条路径就会绕过策略。 与 codex 真实语义对齐，默认对所有模型生效；管理员若需要只针对特定 模型，可在 admin UI 中显式配置 model_whitelist。

参数:
- 无参数。
返回值:
- `*OpenAIFastPolicySettings`

## backend/internal/service/sql_errors.go

### `func isSQLNoRowsError(err error) bool`

- 定义位置: [backend/internal/service/sql_errors.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/sql_errors.go:9)
- 作用: 处理 `isSQLNoRowsError` 相关的内部逻辑。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `bool`

## backend/internal/service/sse_scanner_buffer_pool.go

### `func getSSEScannerBuf64K() *sseScannerBuf64K`

- 定义位置: [backend/internal/service/sse_scanner_buffer_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/sse_scanner_buffer_pool.go:15)
- 作用: 处理 `getSSEScannerBuf64K` 相关的内部逻辑。

参数:
- 无参数。
返回值:
- `*sseScannerBuf64K`

### `func putSSEScannerBuf64K(buf *sseScannerBuf64K)`

- 定义位置: [backend/internal/service/sse_scanner_buffer_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/sse_scanner_buffer_pool.go:24)
- 作用: 处理 `putSSEScannerBuf64K` 相关的内部逻辑。

参数:
- `buf` (`*sseScannerBuf64K`): 参数 `buf`，类型 `*sseScannerBuf64K`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

## backend/internal/service/subscription_expiry_service.go

### `func NewSubscriptionExpiryService(userSubRepo UserSubscriptionRepository, interval time.Duration) *SubscriptionExpiryService`

- 定义位置: [backend/internal/service/subscription_expiry_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_expiry_service.go:19)
- 作用: 构造 `SubscriptionExpiryService` 实例。

参数:
- `userSubRepo` (`UserSubscriptionRepository`): 参数 `userSubRepo`，类型 `UserSubscriptionRepository`，具体语义需要结合调用上下文。
- `interval` (`time.Duration`): 参数 `interval`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `*SubscriptionExpiryService`

## backend/internal/service/subscription_maintenance_queue.go

### `func NewSubscriptionMaintenanceQueue(workerCount, queueSize int) *SubscriptionMaintenanceQueue`

- 定义位置: [backend/internal/service/subscription_maintenance_queue.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_maintenance_queue.go:19)
- 作用: 构造 `SubscriptionMaintenanceQueue` 实例。

参数:
- `workerCount` (`int`): 参数 `workerCount`，类型 `int`，具体语义需要结合调用上下文。
- `queueSize` (`int`): 参数 `queueSize`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*SubscriptionMaintenanceQueue`

## backend/internal/service/subscription_service.go

### `func NewSubscriptionService(groupRepo GroupRepository, userSubRepo UserSubscriptionRepository, billingCacheService *BillingCacheService, entClient *dbent.Client, cfg *config.Config) *SubscriptionService`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:59)
- 作用: NewSubscriptionService 创建订阅服务
- 源码注释: NewSubscriptionService 创建订阅服务

参数:
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
- `userSubRepo` (`UserSubscriptionRepository`): 参数 `userSubRepo`，类型 `UserSubscriptionRepository`，具体语义需要结合调用上下文。
- `billingCacheService` (`*BillingCacheService`): 参数 `billingCacheService`，类型 `*BillingCacheService`，具体语义需要结合调用上下文。
- `entClient` (`*dbent.Client`): 参数 `entClient`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*SubscriptionService`

### `func subCacheKey(userID, groupID int64) string`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:116)
- 作用: subCacheKey 生成订阅缓存 key（热路径，避免 fmt.Sprintf 开销）
- 源码注释: subCacheKey 生成订阅缓存 key（热路径，避免 fmt.Sprintf 开销）

参数:
- `userID` (`int64`): 目标用户 ID。
- `groupID` (`int64`): 目标分组 ID。
返回值:
- `string`

### `func detectAssignSemanticConflict(existing *UserSubscription, input *AssignSubscriptionInput) (string, bool)`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:430)
- 作用: 处理 `detectAssignSemanticConflict` 相关的内部逻辑。

参数:
- `existing` (`*UserSubscription`): 参数 `existing`，类型 `*UserSubscription`，具体语义需要结合调用上下文。
- `input` (`*AssignSubscriptionInput`): 参数 `input`，类型 `*AssignSubscriptionInput`，具体语义需要结合调用上下文。
返回值:
- `string`
- `bool`

### `func normalizeAssignValidityDays(days int) int`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:455)
- 作用: 处理 `normalizeAssignValidityDays` 相关的内部逻辑。

参数:
- `days` (`int`): 参数 `days`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `int`

### `func normalizeExpiredWindows(subs []UserSubscription)`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:650)
- 作用: normalizeExpiredWindows 将已过期窗口的数据清零（仅影响返回数据，不影响数据库） 这确保前端显示正确的当前窗口状态，而不是过期窗口的历史数据
- 源码注释: normalizeExpiredWindows 将已过期窗口的数据清零（仅影响返回数据，不影响数据库） 这确保前端显示正确的当前窗口状态，而不是过期窗口的历史数据

参数:
- `subs` (`[]UserSubscription`): 参数 `subs`，类型 `[]UserSubscription`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func normalizeSubscriptionStatus(subs []UserSubscription)`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:673)
- 作用: normalizeSubscriptionStatus 根据实际过期时间修正状态（仅影响返回数据，不影响数据库） 这确保前端显示正确的状态，即使定时任务尚未更新数据库
- 源码注释: normalizeSubscriptionStatus 根据实际过期时间修正状态（仅影响返回数据，不影响数据库） 这确保前端显示正确的状态，即使定时任务尚未更新数据库

参数:
- `subs` (`[]UserSubscription`): 参数 `subs`，类型 `[]UserSubscription`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func startOfDay(t time.Time) time.Time`

- 定义位置: [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:684)
- 作用: startOfDay 返回给定时间所在日期的零点（保持原时区）
- 源码注释: startOfDay 返回给定时间所在日期的零点（保持原时区）

参数:
- `t` (`time.Time`): 时间参数 `t`。
返回值:
- `time.Time`

## backend/internal/service/system_operation_lock_service.go

### `func NewSystemOperationLockService(repo IdempotencyRepository, cfg IdempotencyConfig) *SystemOperationLockService`

- 定义位置: [backend/internal/service/system_operation_lock_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/system_operation_lock_service.go:46)
- 作用: 构造 `SystemOperationLockService` 实例。

参数:
- `repo` (`IdempotencyRepository`): 参数 `repo`，类型 `IdempotencyRepository`，具体语义需要结合调用上下文。
- `cfg` (`IdempotencyConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*SystemOperationLockService`

## backend/internal/service/timing_wheel_service.go

### `func NewTimingWheelService() (*TimingWheelService, error)`

- 定义位置: [backend/internal/service/timing_wheel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/timing_wheel_service.go:21)
- 作用: NewTimingWheelService creates a new TimingWheelService instance
- 源码注释: NewTimingWheelService creates a new TimingWheelService instance

参数:
- 无参数。
返回值:
- `*TimingWheelService`
- `error`

## backend/internal/service/tls_fingerprint_profile_service.go

### `func NewTLSFingerprintProfileService(repo TLSFingerprintProfileRepository, cache TLSFingerprintProfileCache) *TLSFingerprintProfileService`

- 定义位置: [backend/internal/service/tls_fingerprint_profile_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/tls_fingerprint_profile_service.go:43)
- 作用: NewTLSFingerprintProfileService 创建 TLS 指纹模板服务
- 源码注释: NewTLSFingerprintProfileService 创建 TLS 指纹模板服务

参数:
- `repo` (`TLSFingerprintProfileRepository`): 参数 `repo`，类型 `TLSFingerprintProfileRepository`，具体语义需要结合调用上下文。
- `cache` (`TLSFingerprintProfileCache`): 参数 `cache`，类型 `TLSFingerprintProfileCache`，具体语义需要结合调用上下文。
返回值:
- `*TLSFingerprintProfileService`

## backend/internal/service/token_cache_invalidator.go

### `func NewCompositeTokenCacheInvalidator(cache GeminiTokenCache) *CompositeTokenCacheInvalidator`

- 定义位置: [backend/internal/service/token_cache_invalidator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_cache_invalidator.go:17)
- 作用: 构造 `CompositeTokenCacheInvalidator` 实例。

参数:
- `cache` (`GeminiTokenCache`): 参数 `cache`，类型 `GeminiTokenCache`，具体语义需要结合调用上下文。
返回值:
- `*CompositeTokenCacheInvalidator`

### `func CheckTokenVersion(ctx context.Context, account *Account, repo AccountRepository) (latestAccount *Account, isStale bool)`

- 定义位置: [backend/internal/service/token_cache_invalidator.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_cache_invalidator.go:75)
- 作用: CheckTokenVersion 检查 account 的 token 版本是否已过时，并返回最新的 account 用于解决异步刷新任务与请求线程的竞态条件： 如果刷新任务已更新 token 并删除缓存，此时请求线程的旧 account 对象不应写入缓存 返回值: - latestAccount: 从 DB 获取的最新 account（如果查询失败则返回 nil） - isStale: true 表示 token 已过时（应使用 latestAccount），false 表示可以使用当前 account
- 源码注释: CheckTokenVersion 检查 account 的 token 版本是否已过时，并返回最新的 account 用于解决异步刷新任务与请求线程的竞态条件： 如果刷新任务已更新 token 并删除缓存，此时请求线程的旧 account 对象不应写入缓存 返回值: - latestAccount: 从 DB 获取的最新 account（如果查询失败则返回 nil） - isStale: true 表示 token 已过时（应使用 latestAccount），false 表示可以使用当前 account

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `repo` (`AccountRepository`): 参数 `repo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
返回值:
- `latestAccount *Account`
- `isStale bool`

## backend/internal/service/token_cache_key.go

### `func OpenAITokenCacheKey(account *Account) string`

- 定义位置: [backend/internal/service/token_cache_key.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_cache_key.go:7)
- 作用: OpenAITokenCacheKey 生成 OpenAI OAuth 账号的缓存键 格式: "openai:account:{account_id}"
- 源码注释: OpenAITokenCacheKey 生成 OpenAI OAuth 账号的缓存键 格式: "openai:account:{account_id}"

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `string`

### `func ClaudeTokenCacheKey(account *Account) string`

- 定义位置: [backend/internal/service/token_cache_key.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_cache_key.go:13)
- 作用: ClaudeTokenCacheKey 生成 Claude (Anthropic) OAuth 账号的缓存键 格式: "claude:account:{account_id}"
- 源码注释: ClaudeTokenCacheKey 生成 Claude (Anthropic) OAuth 账号的缓存键 格式: "claude:account:{account_id}"

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `string`

## backend/internal/service/token_refresh_service.go

### `func NewTokenRefreshService(accountRepo AccountRepository, oauthService *OAuthService, openaiOAuthService *OpenAIOAuthService, geminiOAuthService *GeminiOAuthService, antigravityOAuthService *AntigravityOAuthService, cacheInvalidator TokenCacheInvalidator, schedulerCache SchedulerCache, cfg *config.Config, tempUnschedCache TempUnschedCache) *TokenRefreshService`

- 定义位置: [backend/internal/service/token_refresh_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresh_service.go:41)
- 作用: NewTokenRefreshService 创建token刷新服务
- 源码注释: NewTokenRefreshService 创建token刷新服务

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `oauthService` (`*OAuthService`): 参数 `oauthService`，类型 `*OAuthService`，具体语义需要结合调用上下文。
- `openaiOAuthService` (`*OpenAIOAuthService`): 参数 `openaiOAuthService`，类型 `*OpenAIOAuthService`，具体语义需要结合调用上下文。
- `geminiOAuthService` (`*GeminiOAuthService`): 参数 `geminiOAuthService`，类型 `*GeminiOAuthService`，具体语义需要结合调用上下文。
- `antigravityOAuthService` (`*AntigravityOAuthService`): 参数 `antigravityOAuthService`，类型 `*AntigravityOAuthService`，具体语义需要结合调用上下文。
- `cacheInvalidator` (`TokenCacheInvalidator`): 参数 `cacheInvalidator`，类型 `TokenCacheInvalidator`，具体语义需要结合调用上下文。
- `schedulerCache` (`SchedulerCache`): 参数 `schedulerCache`，类型 `SchedulerCache`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `tempUnschedCache` (`TempUnschedCache`): 参数 `tempUnschedCache`，类型 `TempUnschedCache`，具体语义需要结合调用上下文。
返回值:
- `*TokenRefreshService`

### `func isNonRetryableRefreshError(err error) bool`

- 定义位置: [backend/internal/service/token_refresh_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresh_service.go:414)
- 作用: isNonRetryableRefreshError 判断是否为不可重试的刷新错误 这些错误通常表示凭证已失效或配置确实缺失，需要用户重新授权 注意：missing_project_id 错误只在真正缺失（从未获取过）时返回，临时获取失败不会返回此错误
- 源码注释: isNonRetryableRefreshError 判断是否为不可重试的刷新错误 这些错误通常表示凭证已失效或配置确实缺失，需要用户重新授权 注意：missing_project_id 错误只在真正缺失（从未获取过）时返回，临时获取失败不会返回此错误

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `bool`

## backend/internal/service/token_refresher.go

### `func NewClaudeTokenRefresher(oauthService *OAuthService) *ClaudeTokenRefresher`

- 定义位置: [backend/internal/service/token_refresher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresher.go:29)
- 作用: NewClaudeTokenRefresher 创建Claude token刷新器
- 源码注释: NewClaudeTokenRefresher 创建Claude token刷新器

参数:
- `oauthService` (`*OAuthService`): 参数 `oauthService`，类型 `*OAuthService`，具体语义需要结合调用上下文。
返回值:
- `*ClaudeTokenRefresher`

### `func NewOpenAITokenRefresher(openaiOAuthService *OpenAIOAuthService, accountRepo AccountRepository) *OpenAITokenRefresher`

- 定义位置: [backend/internal/service/token_refresher.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/token_refresher.go:79)
- 作用: NewOpenAITokenRefresher 创建 OpenAI token刷新器
- 源码注释: NewOpenAITokenRefresher 创建 OpenAI token刷新器

参数:
- `openaiOAuthService` (`*OpenAIOAuthService`): 参数 `openaiOAuthService`，类型 `*OpenAIOAuthService`，具体语义需要结合调用上下文。
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
返回值:
- `*OpenAITokenRefresher`

## backend/internal/service/totp_service.go

### `func NewTotpService(userRepo UserRepository, encryptor SecretEncryptor, cache TotpCache, settingService *SettingService, emailService *EmailService, emailQueueService *EmailQueueService) *TotpService`

- 定义位置: [backend/internal/service/totp_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/totp_service.go:106)
- 作用: NewTotpService creates a new TOTP service
- 源码注释: NewTotpService creates a new TOTP service

参数:
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `encryptor` (`SecretEncryptor`): 参数 `encryptor`，类型 `SecretEncryptor`，具体语义需要结合调用上下文。
- `cache` (`TotpCache`): 参数 `cache`，类型 `TotpCache`，具体语义需要结合调用上下文。
- `settingService` (`*SettingService`): 参数 `settingService`，类型 `*SettingService`，具体语义需要结合调用上下文。
- `emailService` (`*EmailService`): 参数 `emailService`，类型 `*EmailService`，具体语义需要结合调用上下文。
- `emailQueueService` (`*EmailQueueService`): 参数 `emailQueueService`，类型 `*EmailQueueService`，具体语义需要结合调用上下文。
返回值:
- `*TotpService`

### `func MaskEmail(email string) string`

- 定义位置: [backend/internal/service/totp_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/totp_service.go:470)
- 作用: MaskEmail masks an email address for display
- 源码注释: MaskEmail masks an email address for display

参数:
- `email` (`string`): 邮箱地址。
返回值:
- `string`

### `func generateRandomToken(byteLength int) (string, error)`

- 定义位置: [backend/internal/service/totp_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/totp_service.go:498)
- 作用: generateRandomToken generates a random hex-encoded token
- 源码注释: generateRandomToken generates a random hex-encoded token

参数:
- `byteLength` (`int`): 参数 `byteLength`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

## backend/internal/service/turnstile_service.go

### `func NewTurnstileService(settingService *SettingService, verifier TurnstileVerifier) *TurnstileService`

- 定义位置: [backend/internal/service/turnstile_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/turnstile_service.go:39)
- 作用: NewTurnstileService 创建 Turnstile 服务实例
- 源码注释: NewTurnstileService 创建 Turnstile 服务实例

参数:
- `settingService` (`*SettingService`): 参数 `settingService`，类型 `*SettingService`，具体语义需要结合调用上下文。
- `verifier` (`TurnstileVerifier`): 参数 `verifier`，类型 `TurnstileVerifier`，具体语义需要结合调用上下文。
返回值:
- `*TurnstileService`

## backend/internal/service/update_service.go

### `func NewUpdateService(cache UpdateCache, githubClient GitHubReleaseClient, version, buildType string) *UpdateService`

- 定义位置: [backend/internal/service/update_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/update_service.go:57)
- 作用: NewUpdateService creates a new UpdateService
- 源码注释: NewUpdateService creates a new UpdateService

参数:
- `cache` (`UpdateCache`): 参数 `cache`，类型 `UpdateCache`，具体语义需要结合调用上下文。
- `githubClient` (`GitHubReleaseClient`): 参数 `githubClient`，类型 `GitHubReleaseClient`，具体语义需要结合调用上下文。
- `version` (`string`): 参数 `version`，类型 `string`，具体语义需要结合调用上下文。
- `buildType` (`string`): 参数 `buildType`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*UpdateService`

### `func validateDownloadURL(rawURL string) error`

- 定义位置: [backend/internal/service/update_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/update_service.go:321)
- 作用: validateDownloadURL checks if the URL is from an allowed domain SECURITY: This prevents SSRF and ensures downloads only come from trusted GitHub domains
- 源码注释: validateDownloadURL checks if the URL is from an allowed domain SECURITY: This prevents SSRF and ensures downloads only come from trusted GitHub domains

参数:
- `rawURL` (`string`): 参数 `rawURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func compareVersions(current, latest string) int`

- 定义位置: [backend/internal/service/update_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/update_service.go:515)
- 作用: compareVersions compares two semantic versions
- 源码注释: compareVersions compares two semantic versions

参数:
- `current` (`string`): 参数 `current`，类型 `string`，具体语义需要结合调用上下文。
- `latest` (`string`): 参数 `latest`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `int`

### `func parseVersion(v string) [3]int`

- 定义位置: [backend/internal/service/update_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/update_service.go:530)
- 作用: 处理 `parseVersion` 相关的内部逻辑。

参数:
- `v` (`string`): 参数 `v`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[3]int`

## backend/internal/service/upstream_response_limit.go

### `func resolveUpstreamResponseReadLimit(cfg *config.Config) int64`

- 定义位置: [backend/internal/service/upstream_response_limit.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/upstream_response_limit.go:19)
- 作用: 处理 `resolveUpstreamResponseReadLimit` 相关的内部逻辑。

参数:
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `int64`

### `func readUpstreamResponseBodyLimited(reader io.Reader, maxBytes int64) ([]byte, error)`

- 定义位置: [backend/internal/service/upstream_response_limit.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/upstream_response_limit.go:26)
- 作用: 处理 `readUpstreamResponseBodyLimited` 相关的内部逻辑。

参数:
- `reader` (`io.Reader`): 参数 `reader`，类型 `io.Reader`，具体语义需要结合调用上下文。
- `maxBytes` (`int64`): 参数 `maxBytes`，类型 `int64`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `error`

### `func ReadUpstreamResponseBody(reader io.Reader, cfg *config.Config, c *gin.Context, onTooLarge TooLargeWriter) ([]byte, error)`

- 定义位置: [backend/internal/service/upstream_response_limit.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/upstream_response_limit.go:49)
- 作用: ReadUpstreamResponseBody 读取上游非流式响应体。 超限时自动记录 ops error 并调用 onTooLarge 向客户端写错误。
- 源码注释: ReadUpstreamResponseBody 读取上游非流式响应体。 超限时自动记录 ops error 并调用 onTooLarge 向客户端写错误。

参数:
- `reader` (`io.Reader`): 参数 `reader`，类型 `io.Reader`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `onTooLarge` (`TooLargeWriter`): 参数 `onTooLarge`，类型 `TooLargeWriter`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `error`

### `func anthropicTooLargeError(c *gin.Context)`

- 定义位置: [backend/internal/service/upstream_response_limit.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/upstream_response_limit.go:65)
- 作用: anthropicTooLargeError 以 Anthropic Messages API 格式写入超限错误。
- 源码注释: anthropicTooLargeError 以 Anthropic Messages API 格式写入超限错误。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
返回值:
- 无返回值。

### `func openAITooLargeError(c *gin.Context)`

- 定义位置: [backend/internal/service/upstream_response_limit.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/upstream_response_limit.go:76)
- 作用: openAITooLargeError 以 OpenAI / Gemini 格式写入超限错误。
- 源码注释: openAITooLargeError 以 OpenAI / Gemini 格式写入超限错误。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
返回值:
- 无返回值。

## backend/internal/service/usage_billing.go

### `func buildUsageBillingFingerprint(c *UsageBillingCommand) string`

- 定义位置: [backend/internal/service/usage_billing.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_billing.go:54)
- 作用: 处理 `buildUsageBillingFingerprint` 相关的内部逻辑。

参数:
- `c` (`*UsageBillingCommand`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
返回值:
- `string`

### `func HashUsageRequestPayload(payload []byte) string`

- 定义位置: [backend/internal/service/usage_billing.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_billing.go:88)
- 作用: 判断是否具备 `hUsageRequestPayload`。

参数:
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `string`

### `func valueOrZero(v *int64) int64`

- 定义位置: [backend/internal/service/usage_billing.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_billing.go:96)
- 作用: 处理 `valueOrZero` 相关的内部逻辑。

参数:
- `v` (`*int64`): 参数 `v`，类型 `*int64`，具体语义需要结合调用上下文。
返回值:
- `int64`

## backend/internal/service/usage_cleanup_service.go

### `func NewUsageCleanupService(repo UsageCleanupRepository, timingWheel *TimingWheelService, dashboard *DashboardAggregationService, cfg *config.Config) *UsageCleanupService`

- 定义位置: [backend/internal/service/usage_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_cleanup_service.go:40)
- 作用: 构造 `UsageCleanupService` 实例。

参数:
- `repo` (`UsageCleanupRepository`): 参数 `repo`，类型 `UsageCleanupRepository`，具体语义需要结合调用上下文。
- `timingWheel` (`*TimingWheelService`): 参数 `timingWheel`，类型 `*TimingWheelService`，具体语义需要结合调用上下文。
- `dashboard` (`*DashboardAggregationService`): 参数 `dashboard`，类型 `*DashboardAggregationService`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*UsageCleanupService`

### `func describeUsageCleanupFilters(filters UsageCleanupFilters) string`

- 定义位置: [backend/internal/service/usage_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_cleanup_service.go:52)
- 作用: 处理 `describeUsageCleanupFilters` 相关的内部逻辑。

参数:
- `filters` (`UsageCleanupFilters`): 筛选条件。
返回值:
- `string`

### `func sanitizeUsageCleanupFilters(filters *UsageCleanupFilters)`

- 定义位置: [backend/internal/service/usage_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_cleanup_service.go:350)
- 作用: 处理 `sanitizeUsageCleanupFilters` 相关的内部逻辑。

参数:
- `filters` (`*UsageCleanupFilters`): 筛选条件。
返回值:
- 无返回值。

## backend/internal/service/usage_log.go

### `func RequestTypeFromInt16(v int16) RequestType`

- 定义位置: [backend/internal/service/usage_log.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_log.go:52)
- 作用: 处理 `RequestTypeFromInt16` 相关的内部逻辑。

参数:
- `v` (`int16`): 参数 `v`，类型 `int16`，具体语义需要结合调用上下文。
返回值:
- `RequestType`

### `func ParseUsageRequestType(value string) (RequestType, error)`

- 定义位置: [backend/internal/service/usage_log.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_log.go:56)
- 作用: 解析 `UsageRequestType` 输入并转换为内部表示。

参数:
- `value` (`string`): 待写入、待解析或待比较的值。
返回值:
- `RequestType`
- `error`

### `func RequestTypeFromLegacy(stream bool, openAIWSMode bool) RequestType`

- 定义位置: [backend/internal/service/usage_log.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_log.go:71)
- 作用: 处理 `RequestTypeFromLegacy` 相关的内部逻辑。

参数:
- `stream` (`bool`): 是否以流式方式处理请求或响应。
- `openAIWSMode` (`bool`): 参数 `openAIWSMode`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `RequestType`

### `func ApplyLegacyRequestFields(requestType RequestType, fallbackStream bool, fallbackOpenAIWSMode bool) (stream bool, openAIWSMode bool)`

- 定义位置: [backend/internal/service/usage_log.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_log.go:81)
- 作用: 应用 `LegacyRequestFields` 相关规则、配置或变换。

参数:
- `requestType` (`RequestType`): 参数 `requestType`，类型 `RequestType`，具体语义需要结合调用上下文。
- `fallbackStream` (`bool`): 参数 `fallbackStream`，类型 `bool`，具体语义需要结合调用上下文。
- `fallbackOpenAIWSMode` (`bool`): 参数 `fallbackOpenAIWSMode`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `stream bool`
- `openAIWSMode bool`

## backend/internal/service/usage_log_create_result.go

### `func MarkUsageLogCreateNotPersisted(err error) error`

- 定义位置: [backend/internal/service/usage_log_create_result.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_log_create_result.go:32)
- 作用: 处理 `MarkUsageLogCreateNotPersisted` 相关的内部逻辑。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func MarkUsageLogCreateDropped(err error) error`

- 定义位置: [backend/internal/service/usage_log_create_result.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_log_create_result.go:42)
- 作用: 处理 `MarkUsageLogCreateDropped` 相关的内部逻辑。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func IsUsageLogCreateNotPersisted(err error) bool`

- 定义位置: [backend/internal/service/usage_log_create_result.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_log_create_result.go:52)
- 作用: 判断 `UsageLogCreateNotPersisted` 条件是否成立。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func IsUsageLogCreateDropped(err error) bool`

- 定义位置: [backend/internal/service/usage_log_create_result.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_log_create_result.go:63)
- 作用: 判断 `UsageLogCreateDropped` 条件是否成立。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func ShouldBillAfterUsageLogCreate(inserted bool, err error) bool`

- 定义位置: [backend/internal/service/usage_log_create_result.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_log_create_result.go:74)
- 作用: 判断是否应当执行 `BillAfterUsageLogCreate`。

参数:
- `inserted` (`bool`): 参数 `inserted`，类型 `bool`，具体语义需要结合调用上下文。
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `bool`

## backend/internal/service/usage_log_helpers.go

### `func optionalTrimmedStringPtr(raw string) *string`

- 定义位置: [backend/internal/service/usage_log_helpers.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_log_helpers.go:5)
- 作用: 处理 `optionalTrimmedStringPtr` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `*string`

### `func optionalNonEqualStringPtr(value, compare string) *string`

- 定义位置: [backend/internal/service/usage_log_helpers.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_log_helpers.go:16)
- 作用: optionalNonEqualStringPtr returns a pointer to value if it is non-empty and differs from compare; otherwise nil. Used to store upstream_model only when it differs from the requested model.
- 源码注释: optionalNonEqualStringPtr returns a pointer to value if it is non-empty and differs from compare; otherwise nil. Used to store upstream_model only when it differs from the requested model.

参数:
- `value` (`string`): 待写入、待解析或待比较的值。
- `compare` (`string`): 参数 `compare`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*string`

### `func forwardResultBillingModel(requestedModel, upstreamModel string) string`

- 定义位置: [backend/internal/service/usage_log_helpers.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_log_helpers.go:23)
- 作用: 处理 `forwardResultBillingModel` 相关的内部逻辑。

参数:
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `upstreamModel` (`string`): 参数 `upstreamModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func optionalInt64Ptr(v int64) *int64`

- 定义位置: [backend/internal/service/usage_log_helpers.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_log_helpers.go:30)
- 作用: 处理 `optionalInt64Ptr` 相关的内部逻辑。

参数:
- `v` (`int64`): 参数 `v`，类型 `int64`，具体语义需要结合调用上下文。
返回值:
- `*int64`

## backend/internal/service/usage_record_worker_pool.go

### `func NewUsageRecordWorkerPool(cfg *config.Config) *UsageRecordWorkerPool`

- 定义位置: [backend/internal/service/usage_record_worker_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_record_worker_pool.go:109)
- 作用: NewUsageRecordWorkerPool 从配置构建使用量记录池。
- 源码注释: NewUsageRecordWorkerPool 从配置构建使用量记录池。

参数:
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*UsageRecordWorkerPool`

### `func NewUsageRecordWorkerPoolWithOptions(opts UsageRecordWorkerPoolOptions) *UsageRecordWorkerPool`

- 定义位置: [backend/internal/service/usage_record_worker_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_record_worker_pool.go:115)
- 作用: NewUsageRecordWorkerPoolWithOptions 根据给定参数构建使用量记录池。
- 源码注释: NewUsageRecordWorkerPoolWithOptions 根据给定参数构建使用量记录池。

参数:
- `opts` (`UsageRecordWorkerPoolOptions`): 参数 `opts`，类型 `UsageRecordWorkerPoolOptions`，具体语义需要结合调用上下文。
返回值:
- `*UsageRecordWorkerPool`

### `func usageRecordPoolOptionsFromConfig(cfg *config.Config) UsageRecordWorkerPoolOptions`

- 定义位置: [backend/internal/service/usage_record_worker_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_record_worker_pool.go:356)
- 作用: 处理 `usageRecordPoolOptionsFromConfig` 相关的内部逻辑。

参数:
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `UsageRecordWorkerPoolOptions`

### `func normalizeUsageRecordPoolOptions(opts UsageRecordWorkerPoolOptions) UsageRecordWorkerPoolOptions`

- 定义位置: [backend/internal/service/usage_record_worker_pool.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_record_worker_pool.go:419)
- 作用: 处理 `normalizeUsageRecordPoolOptions` 相关的内部逻辑。

参数:
- `opts` (`UsageRecordWorkerPoolOptions`): 参数 `opts`，类型 `UsageRecordWorkerPoolOptions`，具体语义需要结合调用上下文。
返回值:
- `UsageRecordWorkerPoolOptions`

## backend/internal/service/usage_service.go

### `func NewUsageService(usageRepo UsageLogRepository, userRepo UserRepository, entClient *dbent.Client, authCacheInvalidator APIKeyAuthCacheInvalidator) *UsageService`

- 定义位置: [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:64)
- 作用: NewUsageService 创建使用统计服务实例
- 源码注释: NewUsageService 创建使用统计服务实例

参数:
- `usageRepo` (`UsageLogRepository`): 参数 `usageRepo`，类型 `UsageLogRepository`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `entClient` (`*dbent.Client`): 参数 `entClient`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
- `authCacheInvalidator` (`APIKeyAuthCacheInvalidator`): 参数 `authCacheInvalidator`，类型 `APIKeyAuthCacheInvalidator`，具体语义需要结合调用上下文。
返回值:
- `*UsageService`

## backend/internal/service/user_attribute_service.go

### `func NewUserAttributeService(defRepo UserAttributeDefinitionRepository, valueRepo UserAttributeValueRepository) *UserAttributeService`

- 定义位置: [backend/internal/service/user_attribute_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_attribute_service.go:21)
- 作用: NewUserAttributeService creates a new service instance
- 源码注释: NewUserAttributeService creates a new service instance

参数:
- `defRepo` (`UserAttributeDefinitionRepository`): 参数 `defRepo`，类型 `UserAttributeDefinitionRepository`，具体语义需要结合调用上下文。
- `valueRepo` (`UserAttributeValueRepository`): 参数 `valueRepo`，类型 `UserAttributeValueRepository`，具体语义需要结合调用上下文。
返回值:
- `*UserAttributeService`

### `func validationError(msg string) error`

- 定义位置: [backend/internal/service/user_attribute_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_attribute_service.go:294)
- 作用: validationError creates a validation error with a custom message
- 源码注释: validationError creates a validation error with a custom message

参数:
- `msg` (`string`): 参数 `msg`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func isValidAttributeType(t UserAttributeType) bool`

- 定义位置: [backend/internal/service/user_attribute_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_attribute_service.go:298)
- 作用: 处理 `isValidAttributeType` 相关的内部逻辑。

参数:
- `t` (`UserAttributeType`): 参数 `t`，类型 `UserAttributeType`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func validateDefinitionPattern(def *UserAttributeDefinition) error`

- 定义位置: [backend/internal/service/user_attribute_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_attribute_service.go:308)
- 作用: 处理 `validateDefinitionPattern` 相关的内部逻辑。

参数:
- `def` (`*UserAttributeDefinition`): 参数 `def`，类型 `*UserAttributeDefinition`，具体语义需要结合调用上下文。
返回值:
- `error`

## backend/internal/service/user_group_rate_resolver.go

### `func newUserGroupRateResolver(repo UserGroupRateRepository, cache *gocache.Cache, cacheTTL time.Duration, sf *singleflight.Group, logComponent string) *userGroupRateResolver`

- 定义位置: [backend/internal/service/user_group_rate_resolver.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_group_rate_resolver.go:21)
- 作用: 处理 `newUserGroupRateResolver` 相关的内部逻辑。

参数:
- `repo` (`UserGroupRateRepository`): 参数 `repo`，类型 `UserGroupRateRepository`，具体语义需要结合调用上下文。
- `cache` (`*gocache.Cache`): 参数 `cache`，类型 `*gocache.Cache`，具体语义需要结合调用上下文。
- `cacheTTL` (`time.Duration`): 参数 `cacheTTL`，类型 `time.Duration`，具体语义需要结合调用上下文。
- `sf` (`*singleflight.Group`): 参数 `sf`，类型 `*singleflight.Group`，具体语义需要结合调用上下文。
- `logComponent` (`string`): 参数 `logComponent`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*userGroupRateResolver`

## backend/internal/service/user_msg_queue_service.go

### `func NewUserMessageQueueService(cache UserMsgQueueCache, rpmCache RPMCache, cfg *config.UserMessageQueueConfig) *UserMessageQueueService`

- 定义位置: [backend/internal/service/user_msg_queue_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_msg_queue_service.go:50)
- 作用: NewUserMessageQueueService 创建用户消息串行队列服务
- 源码注释: NewUserMessageQueueService 创建用户消息串行队列服务

参数:
- `cache` (`UserMsgQueueCache`): 参数 `cache`，类型 `UserMsgQueueCache`，具体语义需要结合调用上下文。
- `rpmCache` (`RPMCache`): 参数 `rpmCache`，类型 `RPMCache`，具体语义需要结合调用上下文。
- `cfg` (`*config.UserMessageQueueConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*UserMessageQueueService`

### `func IsRealUserMessage(parsed *ParsedRequest) bool`

- 定义位置: [backend/internal/service/user_msg_queue_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_msg_queue_service.go:64)
- 作用: IsRealUserMessage 检测是否为真实用户消息（非 tool_result） 与 claude-relay-service 的检测逻辑一致： 1. messages 非空 2. 最后一条消息 role == "user" 3. 最后一条消息 content（如果是数组）中不含 type:"tool_result" / "tool_use_result"
- 源码注释: IsRealUserMessage 检测是否为真实用户消息（非 tool_result） 与 claude-relay-service 的检测逻辑一致： 1. messages 非空 2. 最后一条消息 role == "user" 3. 最后一条消息 content（如果是数组）中不含 type:"tool_result" / "tool_use_result"

参数:
- `parsed` (`*ParsedRequest`): 参数 `parsed`，类型 `*ParsedRequest`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func applyJitter(d time.Duration, jitterPct float64) time.Duration`

- 定义位置: [backend/internal/service/user_msg_queue_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_msg_queue_service.go:302)
- 作用: applyJitter 对延迟值施加 ±jitterPct 的随机抖动 使用 math/rand/v2（Go 1.22+ 自动使用 crypto/rand 种子），与 nextBackoff 一致 例如 applyJitter(200ms, 0.15) 返回 170ms ~ 230ms
- 源码注释: applyJitter 对延迟值施加 ±jitterPct 的随机抖动 使用 math/rand/v2（Go 1.22+ 自动使用 crypto/rand 种子），与 nextBackoff 一致 例如 applyJitter(200ms, 0.15) 返回 170ms ~ 230ms

参数:
- `d` (`time.Duration`): 参数 `d`，类型 `time.Duration`，具体语义需要结合调用上下文。
- `jitterPct` (`float64`): 参数 `jitterPct`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `time.Duration`

### `func generateUMQRequestID() string`

- 定义位置: [backend/internal/service/user_msg_queue_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_msg_queue_service.go:312)
- 作用: generateUMQRequestID 生成唯一请求 ID（与 generateRequestID 一致的 fallback 模式）
- 源码注释: generateUMQRequestID 生成唯一请求 ID（与 generateRequestID 一致的 fallback 模式）

参数:
- 无参数。
返回值:
- `string`

## backend/internal/service/user_service.go

### `func NewUserService(userRepo UserRepository, settingRepo SettingRepository, authCacheInvalidator APIKeyAuthCacheInvalidator, billingCache BillingCache) *UserService`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:217)
- 作用: NewUserService 创建用户服务实例
- 源码注释: NewUserService 创建用户服务实例

参数:
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `authCacheInvalidator` (`APIKeyAuthCacheInvalidator`): 参数 `authCacheInvalidator`，类型 `APIKeyAuthCacheInvalidator`，具体语义需要结合调用上下文。
- `billingCache` (`BillingCache`): 参数 `billingCache`，类型 `BillingCache`，具体语义需要结合调用上下文。
返回值:
- `*UserService`

### `func disableIdentityBindAction(summary *UserIdentitySummary)`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:309)
- 作用: 处理 `disableIdentityBindAction` 相关的内部逻辑。

参数:
- `summary` (`*UserIdentitySummary`): 参数 `summary`，类型 `*UserIdentitySummary`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func applyUserAvatar(user *User, avatar *UserAvatar)`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:482)
- 作用: 处理 `applyUserAvatar` 相关的内部逻辑。

参数:
- `user` (`*User`): 用户对象。
- `avatar` (`*UserAvatar`): 参数 `avatar`，类型 `*UserAvatar`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func normalizeUserAvatarInput(raw string) (UpsertUserAvatarInput, error)`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:502)
- 作用: 处理 `normalizeUserAvatarInput` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `UpsertUserAvatarInput`
- `error`

### `func ValidateUserAvatar(raw string) error`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:528)
- 作用: 校验 `UserAvatar` 输入、配置或状态是否合法。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `error`

### `func normalizeInlineUserAvatarInput(raw string) (UpsertUserAvatarInput, error)`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:533)
- 作用: 处理 `normalizeInlineUserAvatarInput` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `UpsertUserAvatarInput`
- `error`

### `func compressInlineAvatar(decoded []byte) ([]byte, string, error)`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:576)
- 作用: 处理 `compressInlineAvatar` 相关的内部逻辑。

参数:
- `decoded` (`[]byte`): 字节数据 `decoded`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `[]byte`
- `string`
- `error`

### `func emailSignupSourceAllowsLogin(signupSource string) bool`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:734)
- 作用: 处理 `emailSignupSourceAllowsLogin` 相关的内部逻辑。

参数:
- `signupSource` (`string`): 参数 `signupSource`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func emailIdentitySupportsSignIn(record UserAuthIdentityRecord) bool`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:739)
- 作用: 处理 `emailIdentitySupportsSignIn` 相关的内部逻辑。

参数:
- `record` (`UserAuthIdentityRecord`): 参数 `record`，类型 `UserAuthIdentityRecord`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func buildUserIdentityBindAuthorizeURL(provider, redirectTo string) (string, error)`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:756)
- 作用: 处理 `buildUserIdentityBindAuthorizeURL` 相关的内部逻辑。

参数:
- `provider` (`string`): 参数 `provider`，类型 `string`，具体语义需要结合调用上下文。
- `redirectTo` (`string`): 参数 `redirectTo`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func normalizeUserIdentityProvider(provider string) string`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:785)
- 作用: 处理 `normalizeUserIdentityProvider` 相关的内部逻辑。

参数:
- `provider` (`string`): 参数 `provider`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func normalizeUserIdentityRedirect(raw string) (string, error)`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:800)
- 作用: 处理 `normalizeUserIdentityRedirect` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `string`
- `error`

### `func filterUserAuthIdentities(records []UserAuthIdentityRecord, provider string) []UserAuthIdentityRecord`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:811)
- 作用: 处理 `filterUserAuthIdentities` 相关的内部逻辑。

参数:
- `records` (`[]UserAuthIdentityRecord`): 参数 `records`，类型 `[]UserAuthIdentityRecord`，具体语义需要结合调用上下文。
- `provider` (`string`): 参数 `provider`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]UserAuthIdentityRecord`

### `func selectPrimaryUserAuthIdentity(records []UserAuthIdentityRecord) UserAuthIdentityRecord`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:824)
- 作用: 处理 `selectPrimaryUserAuthIdentity` 相关的内部逻辑。

参数:
- `records` (`[]UserAuthIdentityRecord`): 参数 `records`，类型 `[]UserAuthIdentityRecord`，具体语义需要结合调用上下文。
返回值:
- `UserAuthIdentityRecord`

### `func userAuthIdentitySortTime(record UserAuthIdentityRecord) time.Time`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:839)
- 作用: 处理 `userAuthIdentitySortTime` 相关的内部逻辑。

参数:
- `record` (`UserAuthIdentityRecord`): 参数 `record`，类型 `UserAuthIdentityRecord`，具体语义需要结合调用上下文。
返回值:
- `time.Time`

### `func userAuthIdentityDisplayName(record UserAuthIdentityRecord) string`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:852)
- 作用: 处理 `userAuthIdentityDisplayName` 相关的内部逻辑。

参数:
- `record` (`UserAuthIdentityRecord`): 参数 `record`，类型 `UserAuthIdentityRecord`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func firstStringIdentityValue(values map[string]any, keys ...string) string`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:869)
- 作用: 处理 `firstStringIdentityValue` 相关的内部逻辑。

参数:
- `values` (`map[string]any`): 参数 `values`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `keys` (`...string`): 参数 `keys`，类型 `...string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func maskEmailIdentity(email string) string`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:889)
- 作用: 处理 `maskEmailIdentity` 相关的内部逻辑。

参数:
- `email` (`string`): 邮箱地址。
返回值:
- `string`

### `func maskOpaqueIdentity(value string) string`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:901)
- 作用: 处理 `maskOpaqueIdentity` 相关的内部逻辑。

参数:
- `value` (`string`): 待写入、待解析或待比较的值。
返回值:
- `string`

### `func normalizeLoadedUserTokenVersion(user *User)`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:957)
- 作用: 处理 `normalizeLoadedUserTokenVersion` 相关的内部逻辑。

参数:
- `user` (`*User`): 用户对象。
返回值:
- 无返回值。

### `func userLastActiveFresh(lastActiveAt *time.Time, now time.Time) bool`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:1018)
- 作用: 处理 `userLastActiveFresh` 相关的内部逻辑。

参数:
- `lastActiveAt` (`*time.Time`): 时间参数 `lastActiveAt`。
- `now` (`time.Time`): 当前时间。
返回值:
- `bool`

### `func checkNotifyCodeRateLimit(ctx context.Context, cache EmailCache, userID int64, email string) error`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:1143)
- 作用: checkNotifyCodeRateLimit checks both email cooldown and user-level rate limit.
- 源码注释: checkNotifyCodeRateLimit checks both email cooldown and user-level rate limit.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cache` (`EmailCache`): 参数 `cache`，类型 `EmailCache`，具体语义需要结合调用上下文。
- `userID` (`int64`): 目标用户 ID。
- `email` (`string`): 邮箱地址。
返回值:
- `error`

### `func saveNotifyVerifyCode(ctx context.Context, cache EmailCache, email, code string) error`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:1158)
- 作用: saveNotifyVerifyCode saves the verification code to cache.
- 源码注释: saveNotifyVerifyCode saves the verification code to cache.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cache` (`EmailCache`): 参数 `cache`，类型 `EmailCache`，具体语义需要结合调用上下文。
- `email` (`string`): 邮箱地址。
- `code` (`string`): 验证码、授权码、兑换码或其他短码。
返回值:
- `error`

### `func verifyNotifyCode(ctx context.Context, cache EmailCache, email, code string) error`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:1194)
- 作用: verifyNotifyCode validates the verification code against the cached data.
- 源码注释: verifyNotifyCode validates the verification code against the cached data.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cache` (`EmailCache`): 参数 `cache`，类型 `EmailCache`，具体语义需要结合调用上下文。
- `email` (`string`): 邮箱地址。
- `code` (`string`): 验证码、授权码、兑换码或其他短码。
返回值:
- `error`

### `func buildNotifyVerifyEmailBody(code, siteName string) string`

- 定义位置: [backend/internal/service/user_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_service.go:1335)
- 作用: buildNotifyVerifyEmailBody builds the HTML email body for notify email verification.
- 源码注释: buildNotifyVerifyEmailBody builds the HTML email body for notify email verification.

参数:
- `code` (`string`): 验证码、授权码、兑换码或其他短码。
- `siteName` (`string`): 参数 `siteName`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

## backend/internal/service/vertex_service_account.go

### `func parseVertexServiceAccountKey(account *Account) (*vertexServiceAccountKey, error)`

- 定义位置: [backend/internal/service/vertex_service_account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/vertex_service_account.go:94)
- 作用: 处理 `parseVertexServiceAccountKey` 相关的内部逻辑。

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `*vertexServiceAccountKey`
- `error`

### `func parseVertexServiceAccountJSON(raw []byte) (*vertexServiceAccountKey, error)`

- 定义位置: [backend/internal/service/vertex_service_account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/vertex_service_account.go:116)
- 作用: 处理 `parseVertexServiceAccountJSON` 相关的内部逻辑。

参数:
- `raw` (`[]byte`): 未经处理的原始输入字符串或字节数据。
返回值:
- `*vertexServiceAccountKey`
- `error`

### `func vertexServiceAccountCacheKey(account *Account, key *vertexServiceAccountKey) string`

- 定义位置: [backend/internal/service/vertex_service_account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/vertex_service_account.go:135)
- 作用: 处理 `vertexServiceAccountCacheKey` 相关的内部逻辑。

参数:
- `account` (`*Account`): 账号对象。
- `key` (`*vertexServiceAccountKey`): 键名、缓存 key 或映射键。
返回值:
- `string`

### `func getVertexServiceAccountAccessToken(ctx context.Context, cache GeminiTokenCache, account *Account) (string, error)`

- 定义位置: [backend/internal/service/vertex_service_account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/vertex_service_account.go:149)
- 作用: getVertexServiceAccountAccessToken obtains an access token for a Vertex service account, using the shared cache and distributed lock to avoid redundant exchanges.
- 源码注释: getVertexServiceAccountAccessToken obtains an access token for a Vertex service account, using the shared cache and distributed lock to avoid redundant exchanges.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cache` (`GeminiTokenCache`): 参数 `cache`，类型 `GeminiTokenCache`，具体语义需要结合调用上下文。
- `account` (`*Account`): 账号对象。
返回值:
- `string`
- `error`

### `func vertexServiceAccountProxyURL(account *Account) string`

- 定义位置: [backend/internal/service/vertex_service_account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/vertex_service_account.go:188)
- 作用: 处理 `vertexServiceAccountProxyURL` 相关的内部逻辑。

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `string`

### `func newVertexServiceAccountHTTPClient(proxyURL string) (*http.Client, error)`

- 定义位置: [backend/internal/service/vertex_service_account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/vertex_service_account.go:195)
- 作用: 处理 `newVertexServiceAccountHTTPClient` 相关的内部逻辑。

参数:
- `proxyURL` (`string`): 参数 `proxyURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*http.Client`
- `error`

### `func exchangeVertexServiceAccountToken(ctx context.Context, key *vertexServiceAccountKey, proxyURL string) (string, time.Duration, error)`

- 定义位置: [backend/internal/service/vertex_service_account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/vertex_service_account.go:217)
- 作用: 处理 `exchangeVertexServiceAccountToken` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `key` (`*vertexServiceAccountKey`): 键名、缓存 key 或映射键。
- `proxyURL` (`string`): 参数 `proxyURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `time.Duration`
- `error`

### `func buildVertexGeminiURL(projectID, location, model, action string, stream bool) (string, error)`

- 定义位置: [backend/internal/service/vertex_service_account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/vertex_service_account.go:285)
- 作用: 处理 `buildVertexGeminiURL` 相关的内部逻辑。

参数:
- `projectID` (`string`): `projectID` 对应的业务 ID。
- `location` (`string`): 参数 `location`，类型 `string`，具体语义需要结合调用上下文。
- `model` (`string`): 模型名称。
- `action` (`string`): 参数 `action`，类型 `string`，具体语义需要结合调用上下文。
- `stream` (`bool`): 是否以流式方式处理请求或响应。
返回值:
- `string`
- `error`

### `func buildVertexAnthropicURL(projectID, location, model string, stream bool) (string, error)`

- 定义位置: [backend/internal/service/vertex_service_account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/vertex_service_account.go:325)
- 作用: 处理 `buildVertexAnthropicURL` 相关的内部逻辑。

参数:
- `projectID` (`string`): `projectID` 对应的业务 ID。
- `location` (`string`): 参数 `location`，类型 `string`，具体语义需要结合调用上下文。
- `model` (`string`): 模型名称。
- `stream` (`bool`): 是否以流式方式处理请求或响应。
返回值:
- `string`
- `error`

### `func normalizeVertexAnthropicModelID(model string) string`

- 定义位置: [backend/internal/service/vertex_service_account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/vertex_service_account.go:360)
- 作用: 处理 `normalizeVertexAnthropicModelID` 相关的内部逻辑。

参数:
- `model` (`string`): 模型名称。
返回值:
- `string`

### `func buildVertexAnthropicRequestBody(body []byte) ([]byte, error)`

- 定义位置: [backend/internal/service/vertex_service_account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/vertex_service_account.go:371)
- 作用: 处理 `buildVertexAnthropicRequestBody` 相关的内部逻辑。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`
- `error`

## backend/internal/service/websearch_config.go

### `func validateWebSearchConfig(cfg *WebSearchEmulationConfig) error`

- 定义位置: [backend/internal/service/websearch_config.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/websearch_config.go:43)
- 作用: 处理 `validateWebSearchConfig` 相关的内部逻辑。

参数:
- `cfg` (`*WebSearchEmulationConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `error`

### `func parseWebSearchConfigJSON(raw string) *WebSearchEmulationConfig`

- 定义位置: [backend/internal/service/websearch_config.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/websearch_config.go:123)
- 作用: 处理 `parseWebSearchConfigJSON` 相关的内部逻辑。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `*WebSearchEmulationConfig`

### `func TestWebSearch(ctx context.Context, query string) (*WebSearchTestResult, error)`

- 定义位置: [backend/internal/service/websearch_config.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/websearch_config.go:269)
- 作用: 处理 `TestWebSearch` 相关的内部逻辑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `query` (`string`): 参数 `query`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*WebSearchTestResult`
- `error`

### `func PopulateWebSearchUsage(ctx context.Context, cfg *WebSearchEmulationConfig) *WebSearchEmulationConfig`

- 定义位置: [backend/internal/service/websearch_config.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/websearch_config.go:291)
- 作用: PopulateWebSearchUsage returns a copy with quota usage populated from Redis (api_key kept as-is).
- 源码注释: PopulateWebSearchUsage returns a copy with quota usage populated from Redis (api_key kept as-is).

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cfg` (`*WebSearchEmulationConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*WebSearchEmulationConfig`

### `func ResetWebSearchUsage(ctx context.Context, providerType string) error`

- 定义位置: [backend/internal/service/websearch_config.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/websearch_config.go:313)
- 作用: ResetWebSearchUsage deletes the Redis quota key for the given provider type.
- 源码注释: ResetWebSearchUsage deletes the Redis quota key for the given provider type.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `providerType` (`string`): 参数 `providerType`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func SanitizeWebSearchConfig(ctx context.Context, cfg *WebSearchEmulationConfig) *WebSearchEmulationConfig`

- 定义位置: [backend/internal/service/websearch_config.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/websearch_config.go:322)
- 作用: SanitizeWebSearchConfig returns a copy with api_key fields masked and quota usage populated.
- 源码注释: SanitizeWebSearchConfig returns a copy with api_key fields masked and quota usage populated.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cfg` (`*WebSearchEmulationConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*WebSearchEmulationConfig`

## backend/internal/service/wire.go

### `func ProvidePricingService(cfg *config.Config, remoteClient PricingRemoteClient) (*PricingService, error)`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:24)
- 作用: ProvidePricingService creates and initializes PricingService
- 源码注释: ProvidePricingService creates and initializes PricingService

参数:
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `remoteClient` (`PricingRemoteClient`): 参数 `remoteClient`，类型 `PricingRemoteClient`，具体语义需要结合调用上下文。
返回值:
- `*PricingService`
- `error`

### `func ProvideUpdateService(cache UpdateCache, githubClient GitHubReleaseClient, buildInfo BuildInfo) *UpdateService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:34)
- 作用: ProvideUpdateService creates UpdateService with BuildInfo
- 源码注释: ProvideUpdateService creates UpdateService with BuildInfo

参数:
- `cache` (`UpdateCache`): 参数 `cache`，类型 `UpdateCache`，具体语义需要结合调用上下文。
- `githubClient` (`GitHubReleaseClient`): 参数 `githubClient`，类型 `GitHubReleaseClient`，具体语义需要结合调用上下文。
- `buildInfo` (`BuildInfo`): 参数 `buildInfo`，类型 `BuildInfo`，具体语义需要结合调用上下文。
返回值:
- `*UpdateService`

### `func ProvideEmailQueueService(emailService *EmailService) *EmailQueueService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:39)
- 作用: ProvideEmailQueueService creates EmailQueueService with default worker count
- 源码注释: ProvideEmailQueueService creates EmailQueueService with default worker count

参数:
- `emailService` (`*EmailService`): 参数 `emailService`，类型 `*EmailService`，具体语义需要结合调用上下文。
返回值:
- `*EmailQueueService`

### `func ProvideOAuthRefreshAPI(accountRepo AccountRepository, tokenCache GeminiTokenCache) *OAuthRefreshAPI`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:44)
- 作用: ProvideOAuthRefreshAPI creates OAuthRefreshAPI with the default lock TTL.
- 源码注释: ProvideOAuthRefreshAPI creates OAuthRefreshAPI with the default lock TTL.

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `tokenCache` (`GeminiTokenCache`): 参数 `tokenCache`，类型 `GeminiTokenCache`，具体语义需要结合调用上下文。
返回值:
- `*OAuthRefreshAPI`

### `func ProvideTokenRefreshService(accountRepo AccountRepository, oauthService *OAuthService, openaiOAuthService *OpenAIOAuthService, geminiOAuthService *GeminiOAuthService, antigravityOAuthService *AntigravityOAuthService, cacheInvalidator TokenCacheInvalidator, schedulerCache SchedulerCache, cfg *config.Config, tempUnschedCache TempUnschedCache, privacyClientFactory PrivacyClientFactory, proxyRepo ProxyRepository, refreshAPI *OAuthRefreshAPI) *TokenRefreshService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:49)
- 作用: ProvideTokenRefreshService creates and starts TokenRefreshService
- 源码注释: ProvideTokenRefreshService creates and starts TokenRefreshService

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `oauthService` (`*OAuthService`): 参数 `oauthService`，类型 `*OAuthService`，具体语义需要结合调用上下文。
- `openaiOAuthService` (`*OpenAIOAuthService`): 参数 `openaiOAuthService`，类型 `*OpenAIOAuthService`，具体语义需要结合调用上下文。
- `geminiOAuthService` (`*GeminiOAuthService`): 参数 `geminiOAuthService`，类型 `*GeminiOAuthService`，具体语义需要结合调用上下文。
- `antigravityOAuthService` (`*AntigravityOAuthService`): 参数 `antigravityOAuthService`，类型 `*AntigravityOAuthService`，具体语义需要结合调用上下文。
- `cacheInvalidator` (`TokenCacheInvalidator`): 参数 `cacheInvalidator`，类型 `TokenCacheInvalidator`，具体语义需要结合调用上下文。
- `schedulerCache` (`SchedulerCache`): 参数 `schedulerCache`，类型 `SchedulerCache`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `tempUnschedCache` (`TempUnschedCache`): 参数 `tempUnschedCache`，类型 `TempUnschedCache`，具体语义需要结合调用上下文。
- `privacyClientFactory` (`PrivacyClientFactory`): 参数 `privacyClientFactory`，类型 `PrivacyClientFactory`，具体语义需要结合调用上下文。
- `proxyRepo` (`ProxyRepository`): 参数 `proxyRepo`，类型 `ProxyRepository`，具体语义需要结合调用上下文。
- `refreshAPI` (`*OAuthRefreshAPI`): 参数 `refreshAPI`，类型 `*OAuthRefreshAPI`，具体语义需要结合调用上下文。
返回值:
- `*TokenRefreshService`

### `func ProvideClaudeTokenProvider(accountRepo AccountRepository, tokenCache GeminiTokenCache, oauthService *OAuthService, refreshAPI *OAuthRefreshAPI) *ClaudeTokenProvider`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:75)
- 作用: ProvideClaudeTokenProvider creates ClaudeTokenProvider with OAuthRefreshAPI injection
- 源码注释: ProvideClaudeTokenProvider creates ClaudeTokenProvider with OAuthRefreshAPI injection

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `tokenCache` (`GeminiTokenCache`): 参数 `tokenCache`，类型 `GeminiTokenCache`，具体语义需要结合调用上下文。
- `oauthService` (`*OAuthService`): 参数 `oauthService`，类型 `*OAuthService`，具体语义需要结合调用上下文。
- `refreshAPI` (`*OAuthRefreshAPI`): 参数 `refreshAPI`，类型 `*OAuthRefreshAPI`，具体语义需要结合调用上下文。
返回值:
- `*ClaudeTokenProvider`

### `func ProvideOpenAITokenProvider(accountRepo AccountRepository, tokenCache GeminiTokenCache, openaiOAuthService *OpenAIOAuthService, refreshAPI *OAuthRefreshAPI) *OpenAITokenProvider`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:89)
- 作用: ProvideOpenAITokenProvider creates OpenAITokenProvider with OAuthRefreshAPI injection
- 源码注释: ProvideOpenAITokenProvider creates OpenAITokenProvider with OAuthRefreshAPI injection

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `tokenCache` (`GeminiTokenCache`): 参数 `tokenCache`，类型 `GeminiTokenCache`，具体语义需要结合调用上下文。
- `openaiOAuthService` (`*OpenAIOAuthService`): 参数 `openaiOAuthService`，类型 `*OpenAIOAuthService`，具体语义需要结合调用上下文。
- `refreshAPI` (`*OAuthRefreshAPI`): 参数 `refreshAPI`，类型 `*OAuthRefreshAPI`，具体语义需要结合调用上下文。
返回值:
- `*OpenAITokenProvider`

### `func ProvideGeminiTokenProvider(accountRepo AccountRepository, tokenCache GeminiTokenCache, geminiOAuthService *GeminiOAuthService, refreshAPI *OAuthRefreshAPI) *GeminiTokenProvider`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:103)
- 作用: ProvideGeminiTokenProvider creates GeminiTokenProvider with OAuthRefreshAPI injection
- 源码注释: ProvideGeminiTokenProvider creates GeminiTokenProvider with OAuthRefreshAPI injection

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `tokenCache` (`GeminiTokenCache`): 参数 `tokenCache`，类型 `GeminiTokenCache`，具体语义需要结合调用上下文。
- `geminiOAuthService` (`*GeminiOAuthService`): 参数 `geminiOAuthService`，类型 `*GeminiOAuthService`，具体语义需要结合调用上下文。
- `refreshAPI` (`*OAuthRefreshAPI`): 参数 `refreshAPI`，类型 `*OAuthRefreshAPI`，具体语义需要结合调用上下文。
返回值:
- `*GeminiTokenProvider`

### `func ProvideAntigravityTokenProvider(accountRepo AccountRepository, tokenCache GeminiTokenCache, antigravityOAuthService *AntigravityOAuthService, refreshAPI *OAuthRefreshAPI, tempUnschedCache TempUnschedCache) *AntigravityTokenProvider`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:117)
- 作用: ProvideAntigravityTokenProvider creates AntigravityTokenProvider with OAuthRefreshAPI injection
- 源码注释: ProvideAntigravityTokenProvider creates AntigravityTokenProvider with OAuthRefreshAPI injection

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `tokenCache` (`GeminiTokenCache`): 参数 `tokenCache`，类型 `GeminiTokenCache`，具体语义需要结合调用上下文。
- `antigravityOAuthService` (`*AntigravityOAuthService`): 参数 `antigravityOAuthService`，类型 `*AntigravityOAuthService`，具体语义需要结合调用上下文。
- `refreshAPI` (`*OAuthRefreshAPI`): 参数 `refreshAPI`，类型 `*OAuthRefreshAPI`，具体语义需要结合调用上下文。
- `tempUnschedCache` (`TempUnschedCache`): 参数 `tempUnschedCache`，类型 `TempUnschedCache`，具体语义需要结合调用上下文。
返回值:
- `*AntigravityTokenProvider`

### `func ProvideDashboardAggregationService(repo DashboardAggregationRepository, timingWheel *TimingWheelService, cfg *config.Config) *DashboardAggregationService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:133)
- 作用: ProvideDashboardAggregationService 创建并启动仪表盘聚合服务
- 源码注释: ProvideDashboardAggregationService 创建并启动仪表盘聚合服务

参数:
- `repo` (`DashboardAggregationRepository`): 参数 `repo`，类型 `DashboardAggregationRepository`，具体语义需要结合调用上下文。
- `timingWheel` (`*TimingWheelService`): 参数 `timingWheel`，类型 `*TimingWheelService`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*DashboardAggregationService`

### `func ProvideUsageCleanupService(repo UsageCleanupRepository, timingWheel *TimingWheelService, dashboardAgg *DashboardAggregationService, cfg *config.Config) *UsageCleanupService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:140)
- 作用: ProvideUsageCleanupService 创建并启动使用记录清理任务服务
- 源码注释: ProvideUsageCleanupService 创建并启动使用记录清理任务服务

参数:
- `repo` (`UsageCleanupRepository`): 参数 `repo`，类型 `UsageCleanupRepository`，具体语义需要结合调用上下文。
- `timingWheel` (`*TimingWheelService`): 参数 `timingWheel`，类型 `*TimingWheelService`，具体语义需要结合调用上下文。
- `dashboardAgg` (`*DashboardAggregationService`): 参数 `dashboardAgg`，类型 `*DashboardAggregationService`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*UsageCleanupService`

### `func ProvideAccountExpiryService(accountRepo AccountRepository) *AccountExpiryService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:147)
- 作用: ProvideAccountExpiryService creates and starts AccountExpiryService.
- 源码注释: ProvideAccountExpiryService creates and starts AccountExpiryService.

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
返回值:
- `*AccountExpiryService`

### `func ProvideSubscriptionExpiryService(userSubRepo UserSubscriptionRepository) *SubscriptionExpiryService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:154)
- 作用: ProvideSubscriptionExpiryService creates and starts SubscriptionExpiryService.
- 源码注释: ProvideSubscriptionExpiryService creates and starts SubscriptionExpiryService.

参数:
- `userSubRepo` (`UserSubscriptionRepository`): 参数 `userSubRepo`，类型 `UserSubscriptionRepository`，具体语义需要结合调用上下文。
返回值:
- `*SubscriptionExpiryService`

### `func ProvideTimingWheelService() (*TimingWheelService, error)`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:161)
- 作用: ProvideTimingWheelService creates and starts TimingWheelService
- 源码注释: ProvideTimingWheelService creates and starts TimingWheelService

参数:
- 无参数。
返回值:
- `*TimingWheelService`
- `error`

### `func ProvideDeferredService(accountRepo AccountRepository, timingWheel *TimingWheelService) *DeferredService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:171)
- 作用: ProvideDeferredService creates and starts DeferredService
- 源码注释: ProvideDeferredService creates and starts DeferredService

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `timingWheel` (`*TimingWheelService`): 参数 `timingWheel`，类型 `*TimingWheelService`，具体语义需要结合调用上下文。
返回值:
- `*DeferredService`

### `func ProvideConcurrencyService(cache ConcurrencyCache, accountRepo AccountRepository, cfg *config.Config) *ConcurrencyService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:178)
- 作用: ProvideConcurrencyService creates ConcurrencyService and starts slot cleanup worker.
- 源码注释: ProvideConcurrencyService creates ConcurrencyService and starts slot cleanup worker.

参数:
- `cache` (`ConcurrencyCache`): 参数 `cache`，类型 `ConcurrencyCache`，具体语义需要结合调用上下文。
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*ConcurrencyService`

### `func ProvideUserMessageQueueService(cache UserMsgQueueCache, rpmCache RPMCache, cfg *config.Config) *UserMessageQueueService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:190)
- 作用: ProvideUserMessageQueueService 创建用户消息串行队列服务并启动清理 worker
- 源码注释: ProvideUserMessageQueueService 创建用户消息串行队列服务并启动清理 worker

参数:
- `cache` (`UserMsgQueueCache`): 参数 `cache`，类型 `UserMsgQueueCache`，具体语义需要结合调用上下文。
- `rpmCache` (`RPMCache`): 参数 `rpmCache`，类型 `RPMCache`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*UserMessageQueueService`

### `func ProvideSchedulerSnapshotService(cache SchedulerCache, outboxRepo SchedulerOutboxRepository, accountRepo AccountRepository, groupRepo GroupRepository, cfg *config.Config) *SchedulerSnapshotService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:199)
- 作用: ProvideSchedulerSnapshotService creates and starts SchedulerSnapshotService.
- 源码注释: ProvideSchedulerSnapshotService creates and starts SchedulerSnapshotService.

参数:
- `cache` (`SchedulerCache`): 参数 `cache`，类型 `SchedulerCache`，具体语义需要结合调用上下文。
- `outboxRepo` (`SchedulerOutboxRepository`): 参数 `outboxRepo`，类型 `SchedulerOutboxRepository`，具体语义需要结合调用上下文。
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*SchedulerSnapshotService`

### `func ProvideRateLimitService(accountRepo AccountRepository, usageRepo UsageLogRepository, cfg *config.Config, geminiQuotaService *GeminiQuotaService, tempUnschedCache TempUnschedCache, timeoutCounterCache TimeoutCounterCache, openAI403CounterCache OpenAI403CounterCache, settingService *SettingService, tokenCacheInvalidator TokenCacheInvalidator) *RateLimitService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:212)
- 作用: ProvideRateLimitService creates RateLimitService with optional dependencies.
- 源码注释: ProvideRateLimitService creates RateLimitService with optional dependencies.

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

### `func ProvideOpsMetricsCollector(opsRepo OpsRepository, settingRepo SettingRepository, accountRepo AccountRepository, concurrencyService *ConcurrencyService, db *sql.DB, redisClient *redis.Client, cfg *config.Config) *OpsMetricsCollector`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:232)
- 作用: ProvideOpsMetricsCollector creates and starts OpsMetricsCollector.
- 源码注释: ProvideOpsMetricsCollector creates and starts OpsMetricsCollector.

参数:
- `opsRepo` (`OpsRepository`): 参数 `opsRepo`，类型 `OpsRepository`，具体语义需要结合调用上下文。
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `concurrencyService` (`*ConcurrencyService`): 参数 `concurrencyService`，类型 `*ConcurrencyService`，具体语义需要结合调用上下文。
- `db` (`*sql.DB`): 参数 `db`，类型 `*sql.DB`，具体语义需要结合调用上下文。
- `redisClient` (`*redis.Client`): 参数 `redisClient`，类型 `*redis.Client`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*OpsMetricsCollector`

### `func ProvideOpsAggregationService(opsRepo OpsRepository, settingRepo SettingRepository, db *sql.DB, redisClient *redis.Client, cfg *config.Config) *OpsAggregationService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:247)
- 作用: ProvideOpsAggregationService creates and starts OpsAggregationService (hourly/daily pre-aggregation).
- 源码注释: ProvideOpsAggregationService creates and starts OpsAggregationService (hourly/daily pre-aggregation).

参数:
- `opsRepo` (`OpsRepository`): 参数 `opsRepo`，类型 `OpsRepository`，具体语义需要结合调用上下文。
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `db` (`*sql.DB`): 参数 `db`，类型 `*sql.DB`，具体语义需要结合调用上下文。
- `redisClient` (`*redis.Client`): 参数 `redisClient`，类型 `*redis.Client`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*OpsAggregationService`

### `func ProvideOpsAlertEvaluatorService(opsService *OpsService, opsRepo OpsRepository, emailService *EmailService, redisClient *redis.Client, cfg *config.Config) *OpsAlertEvaluatorService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:260)
- 作用: ProvideOpsAlertEvaluatorService creates and starts OpsAlertEvaluatorService.
- 源码注释: ProvideOpsAlertEvaluatorService creates and starts OpsAlertEvaluatorService.

参数:
- `opsService` (`*OpsService`): 参数 `opsService`，类型 `*OpsService`，具体语义需要结合调用上下文。
- `opsRepo` (`OpsRepository`): 参数 `opsRepo`，类型 `OpsRepository`，具体语义需要结合调用上下文。
- `emailService` (`*EmailService`): 参数 `emailService`，类型 `*EmailService`，具体语义需要结合调用上下文。
- `redisClient` (`*redis.Client`): 参数 `redisClient`，类型 `*redis.Client`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*OpsAlertEvaluatorService`

### `func ProvideOpsCleanupService(opsRepo OpsRepository, db *sql.DB, redisClient *redis.Client, cfg *config.Config, channelMonitorSvc *ChannelMonitorService, settingRepo SettingRepository, opsService *OpsService) *OpsCleanupService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:277)
- 作用: ProvideOpsCleanupService creates and starts OpsCleanupService (cron scheduled). channelMonitorSvc 让维护任务（聚合 + 历史/聚合软删）跟随 ops 清理 cron 一起跑， 共享 leader lock + heartbeat。 settingRepo 让 cleanup service 自己读 ops_advanced_settings.data_retention 覆盖 cfg； opsService 用来反向注入 cleanup hook，以便 UI 改清理设置时能 Reload cron。
- 源码注释: ProvideOpsCleanupService creates and starts OpsCleanupService (cron scheduled). channelMonitorSvc 让维护任务（聚合 + 历史/聚合软删）跟随 ops 清理 cron 一起跑， 共享 leader lock + heartbeat。 settingRepo 让 cleanup service 自己读 ops_advanced_settings.data_retention 覆盖 cfg； opsService 用来反向注入 cleanup hook，以便 UI 改清理设置时能 Reload cron。

参数:
- `opsRepo` (`OpsRepository`): 参数 `opsRepo`，类型 `OpsRepository`，具体语义需要结合调用上下文。
- `db` (`*sql.DB`): 参数 `db`，类型 `*sql.DB`，具体语义需要结合调用上下文。
- `redisClient` (`*redis.Client`): 参数 `redisClient`，类型 `*redis.Client`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `channelMonitorSvc` (`*ChannelMonitorService`): 参数 `channelMonitorSvc`，类型 `*ChannelMonitorService`，具体语义需要结合调用上下文。
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `opsService` (`*OpsService`): 参数 `opsService`，类型 `*OpsService`，具体语义需要结合调用上下文。
返回值:
- `*OpsCleanupService`

### `func ProvideOpsSystemLogSink(opsRepo OpsRepository) *OpsSystemLogSink`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:294)
- 作用: 提供或初始化 `OpsSystemLogSink` 依赖。

参数:
- `opsRepo` (`OpsRepository`): 参数 `opsRepo`，类型 `OpsRepository`，具体语义需要结合调用上下文。
返回值:
- `*OpsSystemLogSink`

### `func buildIdempotencyConfig(cfg *config.Config) IdempotencyConfig`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:301)
- 作用: 处理 `buildIdempotencyConfig` 相关的内部逻辑。

参数:
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `IdempotencyConfig`

### `func ProvideIdempotencyCoordinator(repo IdempotencyRepository, cfg *config.Config) *IdempotencyCoordinator`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:324)
- 作用: 提供或初始化 `IdempotencyCoordinator` 依赖。

参数:
- `repo` (`IdempotencyRepository`): 参数 `repo`，类型 `IdempotencyRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*IdempotencyCoordinator`

### `func ProvideSystemOperationLockService(repo IdempotencyRepository, cfg *config.Config) *SystemOperationLockService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:330)
- 作用: 提供或初始化 `SystemOperationLockService` 依赖。

参数:
- `repo` (`IdempotencyRepository`): 参数 `repo`，类型 `IdempotencyRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*SystemOperationLockService`

### `func ProvideIdempotencyCleanupService(repo IdempotencyRepository, cfg *config.Config) *IdempotencyCleanupService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:334)
- 作用: 提供或初始化 `IdempotencyCleanupService` 依赖。

参数:
- `repo` (`IdempotencyRepository`): 参数 `repo`，类型 `IdempotencyRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*IdempotencyCleanupService`

### `func ProvideScheduledTestService(planRepo ScheduledTestPlanRepository, resultRepo ScheduledTestResultRepository) *ScheduledTestService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:341)
- 作用: ProvideScheduledTestService creates ScheduledTestService.
- 源码注释: ProvideScheduledTestService creates ScheduledTestService.

参数:
- `planRepo` (`ScheduledTestPlanRepository`): 参数 `planRepo`，类型 `ScheduledTestPlanRepository`，具体语义需要结合调用上下文。
- `resultRepo` (`ScheduledTestResultRepository`): 参数 `resultRepo`，类型 `ScheduledTestResultRepository`，具体语义需要结合调用上下文。
返回值:
- `*ScheduledTestService`

### `func ProvideScheduledTestRunnerService(planRepo ScheduledTestPlanRepository, scheduledSvc *ScheduledTestService, accountTestSvc *AccountTestService, rateLimitSvc *RateLimitService, cfg *config.Config) *ScheduledTestRunnerService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:349)
- 作用: ProvideScheduledTestRunnerService creates and starts ScheduledTestRunnerService.
- 源码注释: ProvideScheduledTestRunnerService creates and starts ScheduledTestRunnerService.

参数:
- `planRepo` (`ScheduledTestPlanRepository`): 参数 `planRepo`，类型 `ScheduledTestPlanRepository`，具体语义需要结合调用上下文。
- `scheduledSvc` (`*ScheduledTestService`): 参数 `scheduledSvc`，类型 `*ScheduledTestService`，具体语义需要结合调用上下文。
- `accountTestSvc` (`*AccountTestService`): 参数 `accountTestSvc`，类型 `*AccountTestService`，具体语义需要结合调用上下文。
- `rateLimitSvc` (`*RateLimitService`): 参数 `rateLimitSvc`，类型 `*RateLimitService`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*ScheduledTestRunnerService`

### `func ProvideOpsScheduledReportService(opsService *OpsService, userService *UserService, emailService *EmailService, redisClient *redis.Client, cfg *config.Config) *OpsScheduledReportService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:362)
- 作用: ProvideOpsScheduledReportService creates and starts OpsScheduledReportService.
- 源码注释: ProvideOpsScheduledReportService creates and starts OpsScheduledReportService.

参数:
- `opsService` (`*OpsService`): 参数 `opsService`，类型 `*OpsService`，具体语义需要结合调用上下文。
- `userService` (`*UserService`): 参数 `userService`，类型 `*UserService`，具体语义需要结合调用上下文。
- `emailService` (`*EmailService`): 参数 `emailService`，类型 `*EmailService`，具体语义需要结合调用上下文。
- `redisClient` (`*redis.Client`): 参数 `redisClient`，类型 `*redis.Client`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*OpsScheduledReportService`

### `func ProvideAPIKeyAuthCacheInvalidator(apiKeyService *APIKeyService) APIKeyAuthCacheInvalidator`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:375)
- 作用: ProvideAPIKeyAuthCacheInvalidator 提供 API Key 认证缓存失效能力
- 源码注释: ProvideAPIKeyAuthCacheInvalidator 提供 API Key 认证缓存失效能力

参数:
- `apiKeyService` (`*APIKeyService`): 参数 `apiKeyService`，类型 `*APIKeyService`，具体语义需要结合调用上下文。
返回值:
- `APIKeyAuthCacheInvalidator`

### `func ProvideBackupService(settingRepo SettingRepository, cfg *config.Config, encryptor SecretEncryptor, storeFactory BackupObjectStoreFactory, dumper DBDumper) *BackupService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:382)
- 作用: ProvideBackupService creates and starts BackupService
- 源码注释: ProvideBackupService creates and starts BackupService

参数:
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `encryptor` (`SecretEncryptor`): 参数 `encryptor`，类型 `SecretEncryptor`，具体语义需要结合调用上下文。
- `storeFactory` (`BackupObjectStoreFactory`): 参数 `storeFactory`，类型 `BackupObjectStoreFactory`，具体语义需要结合调用上下文。
- `dumper` (`DBDumper`): 参数 `dumper`，类型 `DBDumper`，具体语义需要结合调用上下文。
返回值:
- `*BackupService`

### `func ProvideSettingService(settingRepo SettingRepository, groupRepo GroupRepository, proxyRepo ProxyRepository, cfg *config.Config) *SettingService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:395)
- 作用: ProvideSettingService wires SettingService with group reader and proxy repo.
- 源码注释: ProvideSettingService wires SettingService with group reader and proxy repo.

参数:
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
- `proxyRepo` (`ProxyRepository`): 参数 `proxyRepo`，类型 `ProxyRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*SettingService`

### `func ProvideBillingCacheService(cache BillingCache, userRepo UserRepository, subRepo UserSubscriptionRepository, apiKeyRepo APIKeyRepository, rpmCache UserRPMCache, rateRepo UserGroupRateRepository, cfg *config.Config) *BillingCacheService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:404)
- 作用: ProvideBillingCacheService wires BillingCacheService with its RPM dependencies.
- 源码注释: ProvideBillingCacheService wires BillingCacheService with its RPM dependencies.

参数:
- `cache` (`BillingCache`): 参数 `cache`，类型 `BillingCache`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `subRepo` (`UserSubscriptionRepository`): 参数 `subRepo`，类型 `UserSubscriptionRepository`，具体语义需要结合调用上下文。
- `apiKeyRepo` (`APIKeyRepository`): 参数 `apiKeyRepo`，类型 `APIKeyRepository`，具体语义需要结合调用上下文。
- `rpmCache` (`UserRPMCache`): 参数 `rpmCache`，类型 `UserRPMCache`，具体语义需要结合调用上下文。
- `rateRepo` (`UserGroupRateRepository`): 参数 `rateRepo`，类型 `UserGroupRateRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*BillingCacheService`

### `func ProvideAPIKeyService(apiKeyRepo APIKeyRepository, userRepo UserRepository, groupRepo GroupRepository, userSubRepo UserSubscriptionRepository, userGroupRateRepo UserGroupRateRepository, cache APIKeyCache, cfg *config.Config, billingCacheService *BillingCacheService) *APIKeyService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:417)
- 作用: ProvideAPIKeyService wires APIKeyService and connects rate-limit cache invalidation.
- 源码注释: ProvideAPIKeyService wires APIKeyService and connects rate-limit cache invalidation.

参数:
- `apiKeyRepo` (`APIKeyRepository`): 参数 `apiKeyRepo`，类型 `APIKeyRepository`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
- `userSubRepo` (`UserSubscriptionRepository`): 参数 `userSubRepo`，类型 `UserSubscriptionRepository`，具体语义需要结合调用上下文。
- `userGroupRateRepo` (`UserGroupRateRepository`): 参数 `userGroupRateRepo`，类型 `UserGroupRateRepository`，具体语义需要结合调用上下文。
- `cache` (`APIKeyCache`): 参数 `cache`，类型 `APIKeyCache`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `billingCacheService` (`*BillingCacheService`): 参数 `billingCacheService`，类型 `*BillingCacheService`，具体语义需要结合调用上下文。
返回值:
- `*APIKeyService`

### `func ProvidePaymentConfigService(entClient *dbent.Client, settingRepo SettingRepository, key payment.EncryptionKey) *PaymentConfigService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:527)
- 作用: ProvidePaymentConfigService wraps NewPaymentConfigService to accept the named payment.EncryptionKey type instead of raw []byte, avoiding Wire ambiguity.
- 源码注释: ProvidePaymentConfigService wraps NewPaymentConfigService to accept the named payment.EncryptionKey type instead of raw []byte, avoiding Wire ambiguity.

参数:
- `entClient` (`*dbent.Client`): 参数 `entClient`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `key` (`payment.EncryptionKey`): 键名、缓存 key 或映射键。
返回值:
- `*PaymentConfigService`

### `func ProvideBalanceNotifyService(emailService *EmailService, settingRepo SettingRepository, accountRepo AccountRepository) *BalanceNotifyService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:532)
- 作用: ProvideBalanceNotifyService creates BalanceNotifyService
- 源码注释: ProvideBalanceNotifyService creates BalanceNotifyService

参数:
- `emailService` (`*EmailService`): 参数 `emailService`，类型 `*EmailService`，具体语义需要结合调用上下文。
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
返回值:
- `*BalanceNotifyService`

### `func ProvidePaymentOrderExpiryService(paymentSvc *PaymentService) *PaymentOrderExpiryService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:537)
- 作用: ProvidePaymentOrderExpiryService creates and starts PaymentOrderExpiryService.
- 源码注释: ProvidePaymentOrderExpiryService creates and starts PaymentOrderExpiryService.

参数:
- `paymentSvc` (`*PaymentService`): 参数 `paymentSvc`，类型 `*PaymentService`，具体语义需要结合调用上下文。
返回值:
- `*PaymentOrderExpiryService`

### `func ProvideChannelMonitorService(repo ChannelMonitorRepository, encryptor SecretEncryptor) *ChannelMonitorService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:545)
- 作用: ProvideChannelMonitorService 创建渠道监控服务（CRUD + RunCheck + 用户视图聚合）。 加密器复用 wire 中已注入的 SecretEncryptor（AES-256-GCM）。
- 源码注释: ProvideChannelMonitorService 创建渠道监控服务（CRUD + RunCheck + 用户视图聚合）。 加密器复用 wire 中已注入的 SecretEncryptor（AES-256-GCM）。

参数:
- `repo` (`ChannelMonitorRepository`): 参数 `repo`，类型 `ChannelMonitorRepository`，具体语义需要结合调用上下文。
- `encryptor` (`SecretEncryptor`): 参数 `encryptor`，类型 `SecretEncryptor`，具体语义需要结合调用上下文。
返回值:
- `*ChannelMonitorService`

### `func ProvideChannelMonitorRunner(svc *ChannelMonitorService, settingService *SettingService) *ChannelMonitorRunner`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:556)
- 作用: ProvideChannelMonitorRunner 创建并启动渠道监控调度器。 通过 SetScheduler 注入回 service 后再 Start，确保启动时加载所有 enabled monitor， 后续 CRUD 也能即时同步任务表。Runner.Stop 由 cleanup function 调用。 settingService 用于 runner 每次 fire 读取功能开关。
- 源码注释: ProvideChannelMonitorRunner 创建并启动渠道监控调度器。 通过 SetScheduler 注入回 service 后再 Start，确保启动时加载所有 enabled monitor， 后续 CRUD 也能即时同步任务表。Runner.Stop 由 cleanup function 调用。 settingService 用于 runner 每次 fire 读取功能开关。

参数:
- `svc` (`*ChannelMonitorService`): 参数 `svc`，类型 `*ChannelMonitorService`，具体语义需要结合调用上下文。
- `settingService` (`*SettingService`): 参数 `settingService`，类型 `*SettingService`，具体语义需要结合调用上下文。
返回值:
- `*ChannelMonitorRunner`

