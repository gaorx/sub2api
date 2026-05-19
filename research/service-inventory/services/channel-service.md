# ChannelService

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:142)
- 作用: ChannelService 渠道管理服务
- 源码注释: ChannelService 渠道管理服务
- 方法数量: 23

## 相关构造/Provider 函数

### `func NewChannelService(repo ChannelRepository, groupRepo GroupRepository, authCacheInvalidator APIKeyAuthCacheInvalidator, pricingService *PricingService) *ChannelService`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:155)
- 作用: NewChannelService 创建渠道服务实例。 pricingService 仅供 ListAvailable 在渠道未配置定价时回落到全局 LiteLLM 数据； 计费热路径走独立的 ModelPricingResolver，与此参数无关。可传 nil。

参数:
- `repo` (`ChannelRepository`): 参数 `repo`，类型 `ChannelRepository`，具体语义需要结合调用上下文。
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
- `authCacheInvalidator` (`APIKeyAuthCacheInvalidator`): 参数 `authCacheInvalidator`，类型 `APIKeyAuthCacheInvalidator`，具体语义需要结合调用上下文。
- `pricingService` (`*PricingService`): 参数 `pricingService`，类型 `*PricingService`，具体语义需要结合调用上下文。
返回值:
- `*ChannelService`

## 方法清单

### `func (s *ChannelService) ListAvailable(ctx context.Context) ([]AvailableChannel, error)`

- 定义位置: [backend/internal/service/channel_available.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_available.go:48)
- 作用: ListAvailable 返回所有渠道的可用视图：每个渠道附带关联分组信息与支持模型列表。 支持模型通过 (*Channel).SupportedModels() 计算（mapping ∪ pricing 并联）。 对于渠道未配置定价的模型，进一步用 PricingService 的全局 LiteLLM 数据合成 一份展示用定价，让用户看到默认价格而非"未配置"。 关联分组信息通过 groupRepo.ListActive 查询后按 ID 映射；渠道 GroupIDs 中未在活跃列表中 的分组（已停用或删除）会被忽略。 前置条件：s.groupRepo 必须非 nil（由 wire DI 保证）。直接 nil-deref 用于 fail-fast， 避免静默掩盖注入缺失。
- 源码注释: ListAvailable 返回所有渠道的可用视图：每个渠道附带关联分组信息与支持模型列表。 支持模型通过 (*Channel).SupportedModels() 计算（mapping ∪ pricing 并联）。 对于渠道未配置定价的模型，进一步用 PricingService 的全局 LiteLLM 数据合成 一份展示用定价，让用户看到默认价格而非"未配置"。 关联分组信息通过 groupRepo.ListActive 查询后按 ID 映射；渠道 GroupIDs 中未在活跃列表中 的分组（已停用或删除）会被忽略。 前置条件：s.groupRepo 必须非 nil（由 wire DI 保证）。直接 nil-deref 用于 fail-fast， 避免静默掩盖注入缺失。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]AvailableChannel`
- `error`

### `func (s *ChannelService) fillGlobalPricingFallback(models []SupportedModel)`

- 定义位置: [backend/internal/service/channel_available.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_available.go:109)
- 作用: fillGlobalPricingFallback 对未命中渠道定价的支持模型，从全局 LiteLLM 数据合成一份 展示用定价（按 token 计费）。仅用于「可用渠道」展示，不影响真实计费链路。 当 s.pricingService 为 nil（测试场景），跳过回落。
- 源码注释: fillGlobalPricingFallback 对未命中渠道定价的支持模型，从全局 LiteLLM 数据合成一份 展示用定价（按 token 计费）。仅用于「可用渠道」展示，不影响真实计费链路。 当 s.pricingService 为 nil（测试场景），跳过回落。

参数:
- `models` (`[]SupportedModel`): 参数 `models`，类型 `[]SupportedModel`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *ChannelService) loadCache(ctx context.Context) (*channelCache, error)`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:166)
- 作用: loadCache 加载或返回缓存的渠道数据
- 源码注释: loadCache 加载或返回缓存的渠道数据

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*channelCache`
- `error`

### `func (s *ChannelService) storeErrorCache()`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:259)
- 作用: storeErrorCache 存入短 TTL 空缓存，防止 DB 错误后紧密重试。 通过回退 loadedAt 使剩余 TTL = channelErrorTTL。
- 源码注释: storeErrorCache 存入短 TTL 空缓存，防止 DB 错误后紧密重试。 通过回退 loadedAt 使剩余 TTL = channelErrorTTL。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *ChannelService) buildCache(ctx context.Context) (*channelCache, error)`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:267)
- 作用: buildCache 从数据库构建渠道缓存。 使用独立 context 避免请求取消导致空值被长期缓存。
- 源码注释: buildCache 从数据库构建渠道缓存。 使用独立 context 避免请求取消导致空值被长期缓存。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*channelCache`
- `error`

### `func (s *ChannelService) fetchChannelData(ctx context.Context) ([]Channel, map[int64]string, error)`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:282)
- 作用: fetchChannelData 从数据库加载渠道列表和分组平台映射。
- 源码注释: fetchChannelData 从数据库加载渠道列表和分组平台映射。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]Channel`
- `map[int64]string`
- `error`

### `func (s *ChannelService) invalidateCache()`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:345)
- 作用: `ChannelService` 的内部方法 `invalidateCache`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *ChannelService) GetChannelForGroup(ctx context.Context, groupID int64) (*Channel, error)`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:415)
- 作用: GetChannelForGroup 获取分组关联的渠道（热路径 O(1)）
- 源码注释: GetChannelForGroup 获取分组关联的渠道（热路径 O(1)）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
返回值:
- `*Channel`
- `error`

### `func (s *ChannelService) GetGroupPlatform(ctx context.Context, groupID int64) string`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:430)
- 作用: GetGroupPlatform 获取分组的平台标识（从缓存）
- 源码注释: GetGroupPlatform 获取分组的平台标识（从缓存）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
返回值:
- `string`

### `func (s *ChannelService) lookupGroupChannel(ctx context.Context, groupID int64) (*channelLookup, error)`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:447)
- 作用: lookupGroupChannel 加载缓存并查找分组对应的渠道信息（公共热路径前置逻辑）。 返回 nil 且 err==nil 表示分组无活跃渠道；err!=nil 表示缓存加载失败。
- 源码注释: lookupGroupChannel 加载缓存并查找分组对应的渠道信息（公共热路径前置逻辑）。 返回 nil 且 err==nil 表示分组无活跃渠道；err!=nil 表示缓存加载失败。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
返回值:
- `*channelLookup`
- `error`

### `func (s *ChannelService) GetChannelModelPricing(ctx context.Context, groupID int64, model string) *ChannelModelPricing`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:465)
- 作用: GetChannelModelPricing 获取指定分组+模型的渠道定价（热路径 O(1)）。 各平台严格独立，只在本平台内查找定价。
- 源码注释: GetChannelModelPricing 获取指定分组+模型的渠道定价（热路径 O(1)）。 各平台严格独立，只在本平台内查找定价。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
- `model` (`string`): 模型名称。
返回值:
- `*ChannelModelPricing`

### `func (s *ChannelService) ResolveChannelMapping(ctx context.Context, groupID int64, model string) ChannelMappingResult`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:487)
- 作用: ResolveChannelMapping 解析渠道级模型映射（热路径 O(1)） 返回映射结果，包含映射后的模型名、渠道 ID、计费模型来源。
- 源码注释: ResolveChannelMapping 解析渠道级模型映射（热路径 O(1)） 返回映射结果，包含映射后的模型名、渠道 ID、计费模型来源。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
- `model` (`string`): 模型名称。
返回值:
- `ChannelMappingResult`

### `func (s *ChannelService) IsModelRestricted(ctx context.Context, groupID int64, model string) bool`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:501)
- 作用: IsModelRestricted 检查模型是否被渠道限制。 返回 true 表示模型被限制（不在允许列表中）。 如果渠道未启用模型限制或分组无渠道关联，返回 false。
- 源码注释: IsModelRestricted 检查模型是否被渠道限制。 返回 true 表示模型被限制（不在允许列表中）。 如果渠道未启用模型限制或分组无渠道关联，返回 false。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
- `model` (`string`): 模型名称。
返回值:
- `bool`

### `func (s *ChannelService) ResolveChannelMappingAndRestrict(ctx context.Context, groupID *int64, model string) (ChannelMappingResult, bool)`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:515)
- 作用: ResolveChannelMappingAndRestrict 解析渠道映射。 返回映射结果。模型限制检查已移至调度阶段（GatewayService.checkChannelPricingRestriction）， restricted 始终返回 false，保留签名兼容性。
- 源码注释: ResolveChannelMappingAndRestrict 解析渠道映射。 返回映射结果。模型限制检查已移至调度阶段（GatewayService.checkChannelPricingRestriction）， restricted 始终返回 false，保留签名兼容性。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `model` (`string`): 模型名称。
返回值:
- `ChannelMappingResult`
- `bool`

### `func (s *ChannelService) Create(ctx context.Context, input *CreateChannelInput) (*Channel, error)`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:669)
- 作用: Create 创建渠道
- 源码注释: Create 创建渠道

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*CreateChannelInput`): 参数 `input`，类型 `*CreateChannelInput`，具体语义需要结合调用上下文。
返回值:
- `*Channel`
- `error`

### `func (s *ChannelService) GetByID(ctx context.Context, id int64) (*Channel, error)`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:722)
- 作用: GetByID 获取渠道详情。返回前统一把空 BillingModelSource 回填为 ChannelMapped， 让所有 handler 无需重复处理历史空值。
- 源码注释: GetByID 获取渠道详情。返回前统一把空 BillingModelSource 回填为 ChannelMapped， 让所有 handler 无需重复处理历史空值。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*Channel`
- `error`

### `func (s *ChannelService) Update(ctx context.Context, id int64, input *UpdateChannelInput) (*Channel, error)`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:732)
- 作用: Update 更新渠道
- 源码注释: Update 更新渠道

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `input` (`*UpdateChannelInput`): 参数 `input`，类型 `*UpdateChannelInput`，具体语义需要结合调用上下文。
返回值:
- `*Channel`
- `error`

### `func (s *ChannelService) applyUpdateInput(ctx context.Context, channel *Channel, input *UpdateChannelInput) error`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:769)
- 作用: applyUpdateInput 将更新请求的字段应用到渠道实体上。
- 源码注释: applyUpdateInput 将更新请求的字段应用到渠道实体上。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `channel` (`*Channel`): 参数 `channel`，类型 `*Channel`，具体语义需要结合调用上下文。
- `input` (`*UpdateChannelInput`): 参数 `input`，类型 `*UpdateChannelInput`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *ChannelService) checkGroupConflicts(ctx context.Context, channelID int64, groupIDs []int64) error`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:821)
- 作用: checkGroupConflicts 检查待关联的分组是否已属于其他渠道。 channelID 为当前渠道 ID（Create 时传 0）。
- 源码注释: checkGroupConflicts 检查待关联的分组是否已属于其他渠道。 channelID 为当前渠道 ID（Create 时传 0）。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `channelID` (`int64`): `channelID` 对应的业务 ID。
- `groupIDs` (`[]int64`): `groupIDs` 对应的一组业务 ID。
返回值:
- `error`

### `func (s *ChannelService) getOldGroupIDs(ctx context.Context, channelID int64) []int64`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:836)
- 作用: getOldGroupIDs 获取渠道更新前的关联分组 ID（用于失效 auth 缓存）。
- 源码注释: getOldGroupIDs 获取渠道更新前的关联分组 ID（用于失效 auth 缓存）。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `channelID` (`int64`): `channelID` 对应的业务 ID。
返回值:
- `[]int64`

### `func (s *ChannelService) invalidateAuthCacheForGroups(ctx context.Context, groupIDSets ...[]int64)`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:848)
- 作用: invalidateAuthCacheForGroups 对新旧分组去重后逐个失效 auth 缓存。
- 源码注释: invalidateAuthCacheForGroups 对新旧分组去重后逐个失效 auth 缓存。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupIDSets` (`...[]int64`): 参数 `groupIDSets`，类型 `...[]int64`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *ChannelService) Delete(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:865)
- 作用: Delete 删除渠道
- 源码注释: Delete 删除渠道

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *ChannelService) List(ctx context.Context, params pagination.PaginationParams, status, search string) ([]Channel, *pagination.PaginationResult, error)`

- 定义位置: [backend/internal/service/channel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_service.go:882)
- 作用: List 获取渠道列表
- 源码注释: List 获取渠道列表

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `params` (`pagination.PaginationParams`): 分页、列表或查询参数对象。
- `status` (`string`): 状态值，通常用于筛选、判断或更新。
- `search` (`string`): 参数 `search`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]Channel`
- `*pagination.PaginationResult`
- `error`

