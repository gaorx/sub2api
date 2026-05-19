# BillingService

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:118)
- 作用: BillingService 计费服务
- 源码注释: BillingService 计费服务
- 方法数量: 24

## 相关构造/Provider 函数

### `func NewBillingService(cfg *config.Config, pricingService *PricingService) *BillingService`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:125)
- 作用: NewBillingService 创建计费服务实例

参数:
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `pricingService` (`*PricingService`): 参数 `pricingService`，类型 `*PricingService`，具体语义需要结合调用上下文。
返回值:
- `*BillingService`

## 方法清单

### `func (s *BillingService) initFallbackPricing()`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:140)
- 作用: initFallbackPricing 初始化硬编码回退价格（当动态价格不可用时使用） 价格单位：USD per token（与LiteLLM格式一致）
- 源码注释: initFallbackPricing 初始化硬编码回退价格（当动态价格不可用时使用） 价格单位：USD per token（与LiteLLM格式一致）

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *BillingService) getFallbackPricing(model string) *ModelPricing`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:264)
- 作用: getFallbackPricing 根据模型系列获取回退价格
- 源码注释: getFallbackPricing 根据模型系列获取回退价格

参数:
- `model` (`string`): 模型名称。
返回值:
- `*ModelPricing`

### `func (s *BillingService) GetModelPricing(model string) (*ModelPricing, error)`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:322)
- 作用: GetModelPricing 获取模型价格配置
- 源码注释: GetModelPricing 获取模型价格配置

参数:
- `model` (`string`): 模型名称。
返回值:
- `*ModelPricing`
- `error`

### `func (s *BillingService) GetModelPricingWithChannel(model string, channelPricing *ChannelModelPricing) (*ModelPricing, error)`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:367)
- 作用: GetModelPricingWithChannel 获取模型定价，渠道配置的价格覆盖默认值 仅覆盖渠道中非 nil 的价格字段，nil 字段使用默认定价
- 源码注释: GetModelPricingWithChannel 获取模型定价，渠道配置的价格覆盖默认值 仅覆盖渠道中非 nil 的价格字段，nil 字段使用默认定价

参数:
- `model` (`string`): 模型名称。
- `channelPricing` (`*ChannelModelPricing`): 参数 `channelPricing`，类型 `*ChannelModelPricing`，具体语义需要结合调用上下文。
返回值:
- `*ModelPricing`
- `error`

### `func (s *BillingService) CalculateCostUnified(input CostInput) (*CostBreakdown, error)`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:416)
- 作用: CalculateCostUnified 统一计费入口，支持三种计费模式。 使用 ModelPricingResolver 解析定价，然后根据 BillingMode 分发计算。
- 源码注释: CalculateCostUnified 统一计费入口，支持三种计费模式。 使用 ModelPricingResolver 解析定价，然后根据 BillingMode 分发计算。

参数:
- `input` (`CostInput`): 参数 `input`，类型 `CostInput`，具体语义需要结合调用上下文。
返回值:
- `*CostBreakdown`
- `error`

### `func (s *BillingService) calculateTokenCost(resolved *ResolvedPricing, input CostInput) (*CostBreakdown, error)`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:454)
- 作用: calculateTokenCost 按 token 区间计费
- 源码注释: calculateTokenCost 按 token 区间计费

参数:
- `resolved` (`*ResolvedPricing`): 参数 `resolved`，类型 `*ResolvedPricing`，具体语义需要结合调用上下文。
- `input` (`CostInput`): 参数 `input`，类型 `CostInput`，具体语义需要结合调用上下文。
返回值:
- `*CostBreakdown`
- `error`

### `func (s *BillingService) computeTokenBreakdown(pricing *ModelPricing, tokens UsageTokens, rateMultiplier float64, serviceTier string, applyLongCtx bool) *CostBreakdown`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:472)
- 作用: computeTokenBreakdown 是 token 计费的核心逻辑，由 calculateTokenCost 和 calculateCostInternal 共用。 applyLongCtx 控制是否检查长上下文定价（区间定价已自含上下文分层，不需要额外应用）。
- 源码注释: computeTokenBreakdown 是 token 计费的核心逻辑，由 calculateTokenCost 和 calculateCostInternal 共用。 applyLongCtx 控制是否检查长上下文定价（区间定价已自含上下文分层，不需要额外应用）。

参数:
- `pricing` (`*ModelPricing`): 参数 `pricing`，类型 `*ModelPricing`，具体语义需要结合调用上下文。
- `tokens` (`UsageTokens`): 参数 `tokens`，类型 `UsageTokens`，具体语义需要结合调用上下文。
- `rateMultiplier` (`float64`): 参数 `rateMultiplier`，类型 `float64`，具体语义需要结合调用上下文。
- `serviceTier` (`string`): 参数 `serviceTier`，类型 `string`，具体语义需要结合调用上下文。
- `applyLongCtx` (`bool`): 参数 `applyLongCtx`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*CostBreakdown`

### `func (s *BillingService) computeCacheCreationCost(pricing *ModelPricing, tokens UsageTokens) float64`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:546)
- 作用: computeCacheCreationCost 计算缓存创建费用（支持 5m/1h 分类或标准计费）。
- 源码注释: computeCacheCreationCost 计算缓存创建费用（支持 5m/1h 分类或标准计费）。

参数:
- `pricing` (`*ModelPricing`): 参数 `pricing`，类型 `*ModelPricing`，具体语义需要结合调用上下文。
- `tokens` (`UsageTokens`): 参数 `tokens`，类型 `UsageTokens`，具体语义需要结合调用上下文。
返回值:
- `float64`

### `func (s *BillingService) calculatePerRequestCost(resolved *ResolvedPricing, input CostInput) (*CostBreakdown, error)`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:559)
- 作用: calculatePerRequestCost 按次/图片计费
- 源码注释: calculatePerRequestCost 按次/图片计费

参数:
- `resolved` (`*ResolvedPricing`): 参数 `resolved`，类型 `*ResolvedPricing`，具体语义需要结合调用上下文。
- `input` (`CostInput`): 参数 `input`，类型 `CostInput`，具体语义需要结合调用上下文。
返回值:
- `*CostBreakdown`
- `error`

### `func (s *BillingService) CalculateCost(model string, tokens UsageTokens, rateMultiplier float64) (*CostBreakdown, error)`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:591)
- 作用: CalculateCost 计算使用费用
- 源码注释: CalculateCost 计算使用费用

参数:
- `model` (`string`): 模型名称。
- `tokens` (`UsageTokens`): 参数 `tokens`，类型 `UsageTokens`，具体语义需要结合调用上下文。
- `rateMultiplier` (`float64`): 参数 `rateMultiplier`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `*CostBreakdown`
- `error`

### `func (s *BillingService) CalculateCostWithServiceTier(model string, tokens UsageTokens, rateMultiplier float64, serviceTier string) (*CostBreakdown, error)`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:595)
- 作用: `BillingService` 的内部方法 `CalculateCostWithServiceTier`，用于处理该服务职责范围内的子流程。

参数:
- `model` (`string`): 模型名称。
- `tokens` (`UsageTokens`): 参数 `tokens`，类型 `UsageTokens`，具体语义需要结合调用上下文。
- `rateMultiplier` (`float64`): 参数 `rateMultiplier`，类型 `float64`，具体语义需要结合调用上下文。
- `serviceTier` (`string`): 参数 `serviceTier`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*CostBreakdown`
- `error`

### `func (s *BillingService) calculateCostInternal(model string, tokens UsageTokens, rateMultiplier float64, serviceTier string, channelPricing *ChannelModelPricing) (*CostBreakdown, error)`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:599)
- 作用: `BillingService` 的内部方法 `calculateCostInternal`，用于处理该服务职责范围内的子流程。

参数:
- `model` (`string`): 模型名称。
- `tokens` (`UsageTokens`): 参数 `tokens`，类型 `UsageTokens`，具体语义需要结合调用上下文。
- `rateMultiplier` (`float64`): 参数 `rateMultiplier`，类型 `float64`，具体语义需要结合调用上下文。
- `serviceTier` (`string`): 参数 `serviceTier`，类型 `string`，具体语义需要结合调用上下文。
- `channelPricing` (`*ChannelModelPricing`): 参数 `channelPricing`，类型 `*ChannelModelPricing`，具体语义需要结合调用上下文。
返回值:
- `*CostBreakdown`
- `error`

### `func (s *BillingService) applyModelSpecificPricingPolicy(model string, pricing *ModelPricing) *ModelPricing`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:615)
- 作用: `BillingService` 的内部方法 `applyModelSpecificPricingPolicy`，用于处理该服务职责范围内的子流程。

参数:
- `model` (`string`): 模型名称。
- `pricing` (`*ModelPricing`): 参数 `pricing`，类型 `*ModelPricing`，具体语义需要结合调用上下文。
返回值:
- `*ModelPricing`

### `func (s *BillingService) shouldApplySessionLongContextPricing(tokens UsageTokens, pricing *ModelPricing) bool`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:638)
- 作用: `BillingService` 的内部方法 `shouldApplySessionLongContextPricing`，用于处理该服务职责范围内的子流程。

参数:
- `tokens` (`UsageTokens`): 参数 `tokens`，类型 `UsageTokens`，具体语义需要结合调用上下文。
- `pricing` (`*ModelPricing`): 参数 `pricing`，类型 `*ModelPricing`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *BillingService) CalculateCostWithConfig(model string, tokens UsageTokens) (*CostBreakdown, error)`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:658)
- 作用: CalculateCostWithConfig 使用配置中的默认倍率计算费用
- 源码注释: CalculateCostWithConfig 使用配置中的默认倍率计算费用

参数:
- `model` (`string`): 模型名称。
- `tokens` (`UsageTokens`): 参数 `tokens`，类型 `UsageTokens`，具体语义需要结合调用上下文。
返回值:
- `*CostBreakdown`
- `error`

### `func (s *BillingService) CalculateCostWithLongContext(model string, tokens UsageTokens, rateMultiplier float64, threshold int, extraMultiplier float64) (*CostBreakdown, error)`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:673)
- 作用: CalculateCostWithLongContext 计算费用，支持长上下文双倍计费 threshold: 阈值（如 200000），超过此值的部分按 extraMultiplier 倍计费 extraMultiplier: 超出部分的倍率（如 2.0 表示双倍） 示例：缓存 210k + 输入 10k = 220k，阈值 200k，倍率 2.0 拆分为：范围内 (200k, 0) + 范围外 (10k, 10k) 范围内正常计费，范围外 × 2 计费
- 源码注释: CalculateCostWithLongContext 计算费用，支持长上下文双倍计费 threshold: 阈值（如 200000），超过此值的部分按 extraMultiplier 倍计费 extraMultiplier: 超出部分的倍率（如 2.0 表示双倍） 示例：缓存 210k + 输入 10k = 220k，阈值 200k，倍率 2.0 拆分为：范围内 (200k, 0) + 范围外 (10k, 10k) 范围内正常计费，范围外 × 2 计费

参数:
- `model` (`string`): 模型名称。
- `tokens` (`UsageTokens`): 参数 `tokens`，类型 `UsageTokens`，具体语义需要结合调用上下文。
- `rateMultiplier` (`float64`): 参数 `rateMultiplier`，类型 `float64`，具体语义需要结合调用上下文。
- `threshold` (`int`): 参数 `threshold`，类型 `int`，具体语义需要结合调用上下文。
- `extraMultiplier` (`float64`): 参数 `extraMultiplier`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `*CostBreakdown`
- `error`

### `func (s *BillingService) ListSupportedModels() []string`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:741)
- 作用: ListSupportedModels 列出所有支持的模型（现在总是返回true，因为有模糊匹配）
- 源码注释: ListSupportedModels 列出所有支持的模型（现在总是返回true，因为有模糊匹配）

参数:
- 无参数。
返回值:
- `[]string`

### `func (s *BillingService) IsModelSupported(model string) bool`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:751)
- 作用: IsModelSupported 检查模型是否支持（现在总是返回true，因为有模糊匹配回退）
- 源码注释: IsModelSupported 检查模型是否支持（现在总是返回true，因为有模糊匹配回退）

参数:
- `model` (`string`): 模型名称。
返回值:
- `bool`

### `func (s *BillingService) GetEstimatedCost(model string, estimatedInputTokens, estimatedOutputTokens int) (float64, error)`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:761)
- 作用: GetEstimatedCost 估算费用（用于前端展示）
- 源码注释: GetEstimatedCost 估算费用（用于前端展示）

参数:
- `model` (`string`): 模型名称。
- `estimatedInputTokens` (`int`): 参数 `estimatedInputTokens`，类型 `int`，具体语义需要结合调用上下文。
- `estimatedOutputTokens` (`int`): 参数 `estimatedOutputTokens`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `float64`
- `error`

### `func (s *BillingService) GetPricingServiceStatus() map[string]any`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:776)
- 作用: GetPricingServiceStatus 获取价格服务状态
- 源码注释: GetPricingServiceStatus 获取价格服务状态

参数:
- 无参数。
返回值:
- `map[string]any`

### `func (s *BillingService) ForceUpdatePricing() error`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:788)
- 作用: ForceUpdatePricing 强制更新价格数据
- 源码注释: ForceUpdatePricing 强制更新价格数据

参数:
- 无参数。
返回值:
- `error`

### `func (s *BillingService) CalculateImageCost(model string, imageSize string, imageCount int, groupConfig *ImagePriceConfig, rateMultiplier float64) *CostBreakdown`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:808)
- 作用: CalculateImageCost 计算图片生成费用 model: 请求的模型名称（用于获取 LiteLLM 默认价格） imageSize: 图片尺寸 "1K", "2K", "4K" imageCount: 生成的图片数量 groupConfig: 分组配置的价格（可能为 nil，表示使用默认值） rateMultiplier: 费率倍数
- 源码注释: CalculateImageCost 计算图片生成费用 model: 请求的模型名称（用于获取 LiteLLM 默认价格） imageSize: 图片尺寸 "1K", "2K", "4K" imageCount: 生成的图片数量 groupConfig: 分组配置的价格（可能为 nil，表示使用默认值） rateMultiplier: 费率倍数

参数:
- `model` (`string`): 模型名称。
- `imageSize` (`string`): 参数 `imageSize`，类型 `string`，具体语义需要结合调用上下文。
- `imageCount` (`int`): 参数 `imageCount`，类型 `int`，具体语义需要结合调用上下文。
- `groupConfig` (`*ImagePriceConfig`): 参数 `groupConfig`，类型 `*ImagePriceConfig`，具体语义需要结合调用上下文。
- `rateMultiplier` (`float64`): 参数 `rateMultiplier`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `*CostBreakdown`

### `func (s *BillingService) getImageUnitPrice(model string, imageSize string, groupConfig *ImagePriceConfig) float64`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:833)
- 作用: getImageUnitPrice 获取图片单价
- 源码注释: getImageUnitPrice 获取图片单价

参数:
- `model` (`string`): 模型名称。
- `imageSize` (`string`): 参数 `imageSize`，类型 `string`，具体语义需要结合调用上下文。
- `groupConfig` (`*ImagePriceConfig`): 参数 `groupConfig`，类型 `*ImagePriceConfig`，具体语义需要结合调用上下文。
返回值:
- `float64`

### `func (s *BillingService) getDefaultImagePrice(model string, imageSize string) float64`

- 定义位置: [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:857)
- 作用: getDefaultImagePrice 获取 LiteLLM 默认图片价格
- 源码注释: getDefaultImagePrice 获取 LiteLLM 默认图片价格

参数:
- `model` (`string`): 模型名称。
- `imageSize` (`string`): 参数 `imageSize`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `float64`

