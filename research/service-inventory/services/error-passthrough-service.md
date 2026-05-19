# ErrorPassthroughService

- 定义位置: [backend/internal/service/error_passthrough_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/error_passthrough_service.go:43)
- 作用: ErrorPassthroughService 错误透传规则服务
- 源码注释: ErrorPassthroughService 错误透传规则服务
- 方法数量: 17

## 相关构造/Provider 函数

### `func NewErrorPassthroughService(repo ErrorPassthroughRepository, cache ErrorPassthroughCache) *ErrorPassthroughService`

- 定义位置: [backend/internal/service/error_passthrough_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/error_passthrough_service.go:63)
- 作用: NewErrorPassthroughService 创建错误透传规则服务

参数:
- `repo` (`ErrorPassthroughRepository`): 参数 `repo`，类型 `ErrorPassthroughRepository`，具体语义需要结合调用上下文。
- `cache` (`ErrorPassthroughCache`): 参数 `cache`，类型 `ErrorPassthroughCache`，具体语义需要结合调用上下文。
返回值:
- `*ErrorPassthroughService`

## 方法清单

### `func (s *ErrorPassthroughService) List(ctx context.Context) ([]*model.ErrorPassthroughRule, error)`

- 定义位置: [backend/internal/service/error_passthrough_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/error_passthrough_service.go:94)
- 作用: List 获取所有规则
- 源码注释: List 获取所有规则

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]*model.ErrorPassthroughRule`
- `error`

### `func (s *ErrorPassthroughService) GetByID(ctx context.Context, id int64) (*model.ErrorPassthroughRule, error)`

- 定义位置: [backend/internal/service/error_passthrough_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/error_passthrough_service.go:99)
- 作用: GetByID 根据 ID 获取规则
- 源码注释: GetByID 根据 ID 获取规则

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*model.ErrorPassthroughRule`
- `error`

### `func (s *ErrorPassthroughService) Create(ctx context.Context, rule *model.ErrorPassthroughRule) (*model.ErrorPassthroughRule, error)`

- 定义位置: [backend/internal/service/error_passthrough_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/error_passthrough_service.go:104)
- 作用: Create 创建规则
- 源码注释: Create 创建规则

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `rule` (`*model.ErrorPassthroughRule`): 参数 `rule`，类型 `*model.ErrorPassthroughRule`，具体语义需要结合调用上下文。
返回值:
- `*model.ErrorPassthroughRule`
- `error`

### `func (s *ErrorPassthroughService) Update(ctx context.Context, rule *model.ErrorPassthroughRule) (*model.ErrorPassthroughRule, error)`

- 定义位置: [backend/internal/service/error_passthrough_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/error_passthrough_service.go:123)
- 作用: Update 更新规则
- 源码注释: Update 更新规则

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `rule` (`*model.ErrorPassthroughRule`): 参数 `rule`，类型 `*model.ErrorPassthroughRule`，具体语义需要结合调用上下文。
返回值:
- `*model.ErrorPassthroughRule`
- `error`

### `func (s *ErrorPassthroughService) Delete(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/error_passthrough_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/error_passthrough_service.go:142)
- 作用: Delete 删除规则
- 源码注释: Delete 删除规则

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *ErrorPassthroughService) MatchRule(platform string, statusCode int, body []byte) *model.ErrorPassthroughRule`

- 定义位置: [backend/internal/service/error_passthrough_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/error_passthrough_service.go:157)
- 作用: MatchRule 匹配透传规则 返回第一个匹配的规则，如果没有匹配则返回 nil
- 源码注释: MatchRule 匹配透传规则 返回第一个匹配的规则，如果没有匹配则返回 nil

参数:
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `*model.ErrorPassthroughRule`

### `func (s *ErrorPassthroughService) getCachedRules() []*cachedPassthroughRule`

- 定义位置: [backend/internal/service/error_passthrough_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/error_passthrough_service.go:183)
- 作用: getCachedRules 获取缓存的规则列表（按优先级排序）
- 源码注释: getCachedRules 获取缓存的规则列表（按优先级排序）

参数:
- 无参数。
返回值:
- `[]*cachedPassthroughRule`

### `func (s *ErrorPassthroughService) refreshLocalCache(ctx context.Context) error`

- 定义位置: [backend/internal/service/error_passthrough_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/error_passthrough_service.go:205)
- 作用: refreshLocalCache 刷新本地缓存
- 源码注释: refreshLocalCache 刷新本地缓存

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `error`

### `func (s *ErrorPassthroughService) reloadRulesFromDB(ctx context.Context) error`

- 定义位置: [backend/internal/service/error_passthrough_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/error_passthrough_service.go:219)
- 作用: 从数据库加载（repo.List 已按 priority 排序） 注意：该方法会绕过 cache.Get，确保拿到数据库最新值。
- 源码注释: 从数据库加载（repo.List 已按 priority 排序） 注意：该方法会绕过 cache.Get，确保拿到数据库最新值。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `error`

### `func (s *ErrorPassthroughService) setLocalCache(rules []*model.ErrorPassthroughRule)`

- 定义位置: [backend/internal/service/error_passthrough_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/error_passthrough_service.go:239)
- 作用: setLocalCache 设置本地缓存，预计算小写值和 set 以避免运行时重复计算
- 源码注释: setLocalCache 设置本地缓存，预计算小写值和 set 以避免运行时重复计算

参数:
- `rules` (`[]*model.ErrorPassthroughRule`): 参数 `rules`，类型 `[]*model.ErrorPassthroughRule`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *ErrorPassthroughService) clearLocalCache()`

- 定义位置: [backend/internal/service/error_passthrough_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/error_passthrough_service.go:275)
- 作用: clearLocalCache 清空本地缓存，避免刷新失败时继续命中陈旧规则。
- 源码注释: clearLocalCache 清空本地缓存，避免刷新失败时继续命中陈旧规则。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *ErrorPassthroughService) newCacheRefreshContext() (context.Context, context.CancelFunc)`

- 定义位置: [backend/internal/service/error_passthrough_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/error_passthrough_service.go:282)
- 作用: newCacheRefreshContext 为写路径缓存同步创建独立上下文，避免受请求取消影响。
- 源码注释: newCacheRefreshContext 为写路径缓存同步创建独立上下文，避免受请求取消影响。

参数:
- 无参数。
返回值:
- `context.Context`
- `context.CancelFunc`

### `func (s *ErrorPassthroughService) invalidateAndNotify(ctx context.Context)`

- 定义位置: [backend/internal/service/error_passthrough_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/error_passthrough_service.go:287)
- 作用: invalidateAndNotify 使缓存失效并通知其他实例
- 源码注释: invalidateAndNotify 使缓存失效并通知其他实例

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- 无返回值。

### `func (s *ErrorPassthroughService) platformMatchesCached(rule *cachedPassthroughRule, lowerPlatform string) bool`

- 定义位置: [backend/internal/service/error_passthrough_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/error_passthrough_service.go:325)
- 作用: platformMatchesCached 使用预计算的小写平台检查是否匹配
- 源码注释: platformMatchesCached 使用预计算的小写平台检查是否匹配

参数:
- `rule` (`*cachedPassthroughRule`): 参数 `rule`，类型 `*cachedPassthroughRule`，具体语义需要结合调用上下文。
- `lowerPlatform` (`string`): 参数 `lowerPlatform`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *ErrorPassthroughService) ruleMatchesOptimized(rule *cachedPassthroughRule, statusCode int, body []byte, bodyLower *string, bodyLowerDone *bool) bool`

- 定义位置: [backend/internal/service/error_passthrough_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/error_passthrough_service.go:338)
- 作用: ruleMatchesOptimized 优化的规则匹配，支持短路和延迟 body 转换
- 源码注释: ruleMatchesOptimized 优化的规则匹配，支持短路和延迟 body 转换

参数:
- `rule` (`*cachedPassthroughRule`): 参数 `rule`，类型 `*cachedPassthroughRule`，具体语义需要结合调用上下文。
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `bodyLower` (`*string`): 参数 `bodyLower`，类型 `*string`，具体语义需要结合调用上下文。
- `bodyLowerDone` (`*bool`): 参数 `bodyLowerDone`，类型 `*bool`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *ErrorPassthroughService) containsIntSet(set map[int]struct{}, val int) bool`

- 定义位置: [backend/internal/service/error_passthrough_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/error_passthrough_service.go:374)
- 作用: containsIntSet 使用 map 查找替代线性扫描
- 源码注释: containsIntSet 使用 map 查找替代线性扫描

参数:
- `set` (`map[int]struct{}`): 参数 `set`，类型 `map[int]struct{}`，具体语义需要结合调用上下文。
- `val` (`int`): 参数 `val`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *ErrorPassthroughService) containsAnyKeywordCached(bodyLower string, lowerKeywords []string) bool`

- 定义位置: [backend/internal/service/error_passthrough_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/error_passthrough_service.go:380)
- 作用: containsAnyKeywordCached 使用预计算的小写关键词检查匹配
- 源码注释: containsAnyKeywordCached 使用预计算的小写关键词检查匹配

参数:
- `bodyLower` (`string`): 参数 `bodyLower`，类型 `string`，具体语义需要结合调用上下文。
- `lowerKeywords` (`[]string`): 参数 `lowerKeywords`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `bool`

