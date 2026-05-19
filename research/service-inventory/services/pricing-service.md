# PricingService

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:102)
- 作用: PricingService 动态价格服务
- 源码注释: PricingService 动态价格服务
- 方法数量: 21

## 相关构造/Provider 函数

### `func NewPricingService(cfg *config.Config, remoteClient PricingRemoteClient) *PricingService`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:116)
- 作用: NewPricingService 创建价格服务

参数:
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `remoteClient` (`PricingRemoteClient`): 参数 `remoteClient`，类型 `PricingRemoteClient`，具体语义需要结合调用上下文。
返回值:
- `*PricingService`

### `func ProvidePricingService(cfg *config.Config, remoteClient PricingRemoteClient) (*PricingService, error)`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:24)
- 作用: ProvidePricingService creates and initializes PricingService

参数:
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `remoteClient` (`PricingRemoteClient`): 参数 `remoteClient`，类型 `PricingRemoteClient`，具体语义需要结合调用上下文。
返回值:
- `*PricingService`
- `error`

## 方法清单

### `func (s *PricingService) Initialize() error`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:127)
- 作用: Initialize 初始化价格服务
- 源码注释: Initialize 初始化价格服务

参数:
- 无参数。
返回值:
- `error`

### `func (s *PricingService) Stop()`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:149)
- 作用: Stop 停止价格服务
- 源码注释: Stop 停止价格服务

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *PricingService) startUpdateScheduler()`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:156)
- 作用: startUpdateScheduler 启动定时更新调度器
- 源码注释: startUpdateScheduler 启动定时更新调度器

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *PricingService) checkAndUpdatePricing() error`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:185)
- 作用: checkAndUpdatePricing 检查并更新价格数据
- 源码注释: checkAndUpdatePricing 检查并更新价格数据

参数:
- 无参数。
返回值:
- `error`

### `func (s *PricingService) syncWithRemote() error`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:242)
- 作用: syncWithRemote 与远程同步（基于哈希校验）
- 源码注释: syncWithRemote 与远程同步（基于哈希校验）

参数:
- 无参数。
返回值:
- `error`

### `func (s *PricingService) downloadPricingData() error`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:283)
- 作用: downloadPricingData 从远程下载价格数据
- 源码注释: downloadPricingData 从远程下载价格数据

参数:
- 无参数。
返回值:
- `error`

### `func (s *PricingService) parsePricingData(body []byte) (map[string]*LiteLLMModelPricing, error)`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:351)
- 作用: parsePricingData 解析价格数据（处理各种格式）
- 源码注释: parsePricingData 解析价格数据（处理各种格式）

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `map[string]*LiteLLMModelPricing`
- `error`

### `func (s *PricingService) loadPricingData(filePath string) error`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:432)
- 作用: loadPricingData 从本地文件加载价格数据
- 源码注释: loadPricingData 从本地文件加载价格数据

参数:
- `filePath` (`string`): 参数 `filePath`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *PricingService) useFallbackPricing() error`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:465)
- 作用: useFallbackPricing 使用回退价格文件
- 源码注释: useFallbackPricing 使用回退价格文件

参数:
- 无参数。
返回值:
- `error`

### `func (s *PricingService) fetchRemoteHash() (string, error)`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:489)
- 作用: fetchRemoteHash 从远程获取哈希值
- 源码注释: fetchRemoteHash 从远程获取哈希值

参数:
- 无参数。
返回值:
- `string`
- `error`

### `func (s *PricingService) validatePricingURL(raw string) (string, error)`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:505)
- 作用: `PricingService` 的内部方法 `validatePricingURL`，用于处理该服务职责范围内的子流程。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `string`
- `error`

### `func (s *PricingService) GetModelPricing(modelName string) *LiteLLMModelPricing`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:525)
- 作用: GetModelPricing 获取模型价格（带模糊匹配）
- 源码注释: GetModelPricing 获取模型价格（带模糊匹配）

参数:
- `modelName` (`string`): 参数 `modelName`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*LiteLLMModelPricing`

### `func (s *PricingService) buildModelLookupCandidates(modelLower string) []string`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:579)
- 作用: `PricingService` 的内部方法 `buildModelLookupCandidates`，用于处理该服务职责范围内的子流程。

参数:
- `modelLower` (`string`): 参数 `modelLower`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]string`

### `func (s *PricingService) extractBaseName(model string) string`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:642)
- 作用: extractBaseName 提取基础模型名称（去掉日期版本号）
- 源码注释: extractBaseName 提取基础模型名称（去掉日期版本号）

参数:
- `model` (`string`): 模型名称。
返回值:
- `string`

### `func (s *PricingService) matchByModelFamily(model string) *LiteLLMModelPricing`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:661)
- 作用: matchByModelFamily 基于模型系列匹配
- 源码注释: matchByModelFamily 基于模型系列匹配

参数:
- `model` (`string`): 模型名称。
返回值:
- `*LiteLLMModelPricing`

### `func (s *PricingService) matchOpenAIModel(model string) *LiteLLMModelPricing`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:771)
- 作用: matchOpenAIModel OpenAI 模型回退匹配策略 回退顺序： 1. gpt-5.3-codex-spark* -> gpt-5.1-codex（按业务要求固定计费） 2. gpt-5.2-codex -> gpt-5.2（去掉后缀如 -codex, -mini, -max 等） 3. gpt-5.2-20251222 -> gpt-5.2（去掉日期版本号） 4. gpt-5.3-codex -> gpt-5.2-codex 5. gpt-5.4* -> 业务静态兜底价 6. 最终回退到 DefaultTestModel (gpt-5.1-codex)
- 源码注释: matchOpenAIModel OpenAI 模型回退匹配策略 回退顺序： 1. gpt-5.3-codex-spark* -> gpt-5.1-codex（按业务要求固定计费） 2. gpt-5.2-codex -> gpt-5.2（去掉后缀如 -codex, -mini, -max 等） 3. gpt-5.2-20251222 -> gpt-5.2（去掉日期版本号） 4. gpt-5.3-codex -> gpt-5.2-codex 5. gpt-5.4* -> 业务静态兜底价 6. 最终回退到 DefaultTestModel (gpt-5.1-codex)

参数:
- `model` (`string`): 模型名称。
返回值:
- `*LiteLLMModelPricing`

### `func (s *PricingService) generateOpenAIModelVariants(model string, datePattern *regexp.Regexp) []string`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:846)
- 作用: generateOpenAIModelVariants 生成 OpenAI 模型的回退变体列表
- 源码注释: generateOpenAIModelVariants 生成 OpenAI 模型的回退变体列表

参数:
- `model` (`string`): 模型名称。
- `datePattern` (`*regexp.Regexp`): 参数 `datePattern`，类型 `*regexp.Regexp`，具体语义需要结合调用上下文。
返回值:
- `[]string`

### `func (s *PricingService) GetStatus() map[string]any`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:880)
- 作用: GetStatus 获取服务状态
- 源码注释: GetStatus 获取服务状态

参数:
- 无参数。
返回值:
- `map[string]any`

### `func (s *PricingService) ForceUpdate() error`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:892)
- 作用: ForceUpdate 强制更新
- 源码注释: ForceUpdate 强制更新

参数:
- 无参数。
返回值:
- `error`

### `func (s *PricingService) getPricingFilePath() string`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:897)
- 作用: getPricingFilePath 获取价格文件路径
- 源码注释: getPricingFilePath 获取价格文件路径

参数:
- 无参数。
返回值:
- `string`

### `func (s *PricingService) getHashFilePath() string`

- 定义位置: [backend/internal/service/pricing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/pricing_service.go:902)
- 作用: getHashFilePath 获取哈希文件路径
- 源码注释: getHashFilePath 获取哈希文件路径

参数:
- 无参数。
返回值:
- `string`

