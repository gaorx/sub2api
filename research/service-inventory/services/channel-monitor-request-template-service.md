# ChannelMonitorRequestTemplateService

- 定义位置: [backend/internal/service/channel_monitor_template_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_template_service.go:38)
- 作用: ChannelMonitorRequestTemplateService 模板管理 service。
- 源码注释: ChannelMonitorRequestTemplateService 模板管理 service。
- 方法数量: 8

## 相关构造/Provider 函数

### `func NewChannelMonitorRequestTemplateService(repo ChannelMonitorRequestTemplateRepository) *ChannelMonitorRequestTemplateService`

- 定义位置: [backend/internal/service/channel_monitor_template_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_template_service.go:43)
- 作用: NewChannelMonitorRequestTemplateService 创建模板 service。

参数:
- `repo` (`ChannelMonitorRequestTemplateRepository`): 参数 `repo`，类型 `ChannelMonitorRequestTemplateRepository`，具体语义需要结合调用上下文。
返回值:
- `*ChannelMonitorRequestTemplateService`

## 方法清单

### `func (s *ChannelMonitorRequestTemplateService) List(ctx context.Context, params ChannelMonitorRequestTemplateListParams) ([]*ChannelMonitorRequestTemplate, error)`

- 定义位置: [backend/internal/service/channel_monitor_template_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_template_service.go:50)
- 作用: List 按 provider 过滤（空串 = 全部），不分页（模板量级小）。
- 源码注释: List 按 provider 过滤（空串 = 全部），不分页（模板量级小）。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `params` (`ChannelMonitorRequestTemplateListParams`): 分页、列表或查询参数对象。
返回值:
- `[]*ChannelMonitorRequestTemplate`
- `error`

### `func (s *ChannelMonitorRequestTemplateService) Get(ctx context.Context, id int64) (*ChannelMonitorRequestTemplate, error)`

- 定义位置: [backend/internal/service/channel_monitor_template_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_template_service.go:60)
- 作用: Get 返回单个模板。
- 源码注释: Get 返回单个模板。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*ChannelMonitorRequestTemplate`
- `error`

### `func (s *ChannelMonitorRequestTemplateService) Create(ctx context.Context, p ChannelMonitorRequestTemplateCreateParams) (*ChannelMonitorRequestTemplate, error)`

- 定义位置: [backend/internal/service/channel_monitor_template_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_template_service.go:65)
- 作用: Create 创建模板（会校验 headers 黑名单和 body 模式匹配）。
- 源码注释: Create 创建模板（会校验 headers 黑名单和 body 模式匹配）。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `p` (`ChannelMonitorRequestTemplateCreateParams`): 参数 `p`，类型 `ChannelMonitorRequestTemplateCreateParams`，具体语义需要结合调用上下文。
返回值:
- `*ChannelMonitorRequestTemplate`
- `error`

### `func (s *ChannelMonitorRequestTemplateService) Update(ctx context.Context, id int64, p ChannelMonitorRequestTemplateUpdateParams) (*ChannelMonitorRequestTemplate, error)`

- 定义位置: [backend/internal/service/channel_monitor_template_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_template_service.go:84)
- 作用: Update 更新模板（provider 不可改）。
- 源码注释: Update 更新模板（provider 不可改）。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `p` (`ChannelMonitorRequestTemplateUpdateParams`): 参数 `p`，类型 `ChannelMonitorRequestTemplateUpdateParams`，具体语义需要结合调用上下文。
返回值:
- `*ChannelMonitorRequestTemplate`
- `error`

### `func (s *ChannelMonitorRequestTemplateService) Delete(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/channel_monitor_template_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_template_service.go:99)
- 作用: Delete 删除模板。关联监控的 template_id 会被 SET NULL，监控保留快照继续跑。
- 源码注释: Delete 删除模板。关联监控的 template_id 会被 SET NULL，监控保留快照继续跑。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *ChannelMonitorRequestTemplateService) ApplyToMonitors(ctx context.Context, id int64, monitorIDs []int64) (int64, error)`

- 定义位置: [backend/internal/service/channel_monitor_template_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_template_service.go:109)
- 作用: ApplyToMonitors 把模板当前配置应用到 monitorIDs 列表里的关联监控。 monitorIDs 必须非空且每个 id 都必须当前 template_id = id；不满足条件的会被 SQL WHERE 过滤掉。 返回实际被覆盖的监控数。
- 源码注释: ApplyToMonitors 把模板当前配置应用到 monitorIDs 列表里的关联监控。 monitorIDs 必须非空且每个 id 都必须当前 template_id = id；不满足条件的会被 SQL WHERE 过滤掉。 返回实际被覆盖的监控数。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `monitorIDs` (`[]int64`): `monitorIDs` 对应的一组业务 ID。
返回值:
- `int64`
- `error`

### `func (s *ChannelMonitorRequestTemplateService) CountAssociatedMonitors(ctx context.Context, id int64) (int64, error)`

- 定义位置: [backend/internal/service/channel_monitor_template_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_template_service.go:124)
- 作用: CountAssociatedMonitors 返回关联监控数。
- 源码注释: CountAssociatedMonitors 返回关联监控数。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `int64`
- `error`

### `func (s *ChannelMonitorRequestTemplateService) ListAssociatedMonitors(ctx context.Context, id int64) ([]*AssociatedMonitorBrief, error)`

- 定义位置: [backend/internal/service/channel_monitor_template_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/channel_monitor_template_service.go:130)
- 作用: ListAssociatedMonitors 返回模板关联的所有监控简略信息。 给前端 apply picker 用，handler 直接吐 JSON 不再做 join。
- 源码注释: ListAssociatedMonitors 返回模板关联的所有监控简略信息。 给前端 apply picker 用，handler 直接吐 JSON 不再做 join。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `[]*AssociatedMonitorBrief`
- `error`

