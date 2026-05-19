# ProxyService

- 定义位置: [backend/internal/service/proxy_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/proxy_service.go:56)
- 作用: ProxyService 代理管理服务
- 源码注释: ProxyService 代理管理服务
- 方法数量: 8

## 相关构造/Provider 函数

### `func NewProxyService(proxyRepo ProxyRepository) *ProxyService`

- 定义位置: [backend/internal/service/proxy_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/proxy_service.go:61)
- 作用: NewProxyService 创建代理服务实例

参数:
- `proxyRepo` (`ProxyRepository`): 参数 `proxyRepo`，类型 `ProxyRepository`，具体语义需要结合调用上下文。
返回值:
- `*ProxyService`

## 方法清单

### `func (s *ProxyService) Create(ctx context.Context, req CreateProxyRequest) (*Proxy, error)`

- 定义位置: [backend/internal/service/proxy_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/proxy_service.go:68)
- 作用: Create 创建代理
- 源码注释: Create 创建代理

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`CreateProxyRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*Proxy`
- `error`

### `func (s *ProxyService) GetByID(ctx context.Context, id int64) (*Proxy, error)`

- 定义位置: [backend/internal/service/proxy_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/proxy_service.go:88)
- 作用: GetByID 根据ID获取代理
- 源码注释: GetByID 根据ID获取代理

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*Proxy`
- `error`

### `func (s *ProxyService) List(ctx context.Context, params pagination.PaginationParams) ([]Proxy, *pagination.PaginationResult, error)`

- 定义位置: [backend/internal/service/proxy_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/proxy_service.go:97)
- 作用: List 获取代理列表
- 源码注释: List 获取代理列表

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `params` (`pagination.PaginationParams`): 分页、列表或查询参数对象。
返回值:
- `[]Proxy`
- `*pagination.PaginationResult`
- `error`

### `func (s *ProxyService) ListActive(ctx context.Context) ([]Proxy, error)`

- 定义位置: [backend/internal/service/proxy_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/proxy_service.go:106)
- 作用: ListActive 获取活跃代理列表
- 源码注释: ListActive 获取活跃代理列表

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]Proxy`
- `error`

### `func (s *ProxyService) Update(ctx context.Context, id int64, req UpdateProxyRequest) (*Proxy, error)`

- 定义位置: [backend/internal/service/proxy_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/proxy_service.go:115)
- 作用: Update 更新代理
- 源码注释: Update 更新代理

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `req` (`UpdateProxyRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*Proxy`
- `error`

### `func (s *ProxyService) Delete(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/proxy_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/proxy_service.go:158)
- 作用: Delete 删除代理
- 源码注释: Delete 删除代理

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *ProxyService) TestConnection(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/proxy_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/proxy_service.go:173)
- 作用: TestConnection 测试代理连接（需要实现具体测试逻辑）
- 源码注释: TestConnection 测试代理连接（需要实现具体测试逻辑）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *ProxyService) GetURL(ctx context.Context, id int64) (string, error)`

- 定义位置: [backend/internal/service/proxy_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/proxy_service.go:187)
- 作用: GetURL 获取代理URL
- 源码注释: GetURL 获取代理URL

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `string`
- `error`

