# CRSSyncService

- 定义位置: [backend/internal/service/crs_sync_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/crs_sync_service.go:20)
- 作用: 处理 `C R S Sync` 相关业务逻辑的服务。
- 方法数量: 5

## 相关构造/Provider 函数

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

## 方法清单

### `func (s *CRSSyncService) fetchCRSExport(ctx context.Context, baseURL, username, password string) (*crsExportResponse, error)`

- 定义位置: [backend/internal/service/crs_sync_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/crs_sync_service.go:196)
- 作用: fetchCRSExport validates the connection parameters, authenticates with CRS, and returns the exported accounts. Shared by SyncFromCRS and PreviewFromCRS.
- 源码注释: fetchCRSExport validates the connection parameters, authenticates with CRS, and returns the exported accounts. Shared by SyncFromCRS and PreviewFromCRS.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `baseURL` (`string`): 参数 `baseURL`，类型 `string`，具体语义需要结合调用上下文。
- `username` (`string`): 参数 `username`，类型 `string`，具体语义需要结合调用上下文。
- `password` (`string`): 参数 `password`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*crsExportResponse`
- `error`

### `func (s *CRSSyncService) SyncFromCRS(ctx context.Context, input SyncFromCRSInput) (*SyncFromCRSResult, error)`

- 定义位置: [backend/internal/service/crs_sync_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/crs_sync_service.go:235)
- 作用: `CRSSyncService` 的内部方法 `SyncFromCRS`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`SyncFromCRSInput`): 参数 `input`，类型 `SyncFromCRSInput`，具体语义需要结合调用上下文。
返回值:
- `*SyncFromCRSResult`
- `error`

### `func (s *CRSSyncService) mapOrCreateProxy(ctx context.Context, enabled bool, cached *[]Proxy, src *crsProxy, defaultName string) (*int64, error)`

- 定义位置: [backend/internal/service/crs_sync_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/crs_sync_service.go:1022)
- 作用: `CRSSyncService` 的内部方法 `mapOrCreateProxy`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `enabled` (`bool`): 布尔控制参数 `enabled`，用于开关或条件判断。
- `cached` (`*[]Proxy`): 参数 `cached`，类型 `*[]Proxy`，具体语义需要结合调用上下文。
- `src` (`*crsProxy`): 参数 `src`，类型 `*crsProxy`，具体语义需要结合调用上下文。
- `defaultName` (`string`): 参数 `defaultName`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*int64`
- `error`

### `func (s *CRSSyncService) refreshOAuthToken(ctx context.Context, account *Account) map[string]any`

- 定义位置: [backend/internal/service/crs_sync_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/crs_sync_service.go:1225)
- 作用: refreshOAuthToken attempts to refresh OAuth token for a synced account Returns updated credentials or nil if refresh failed/not applicable
- 源码注释: refreshOAuthToken attempts to refresh OAuth token for a synced account Returns updated credentials or nil if refresh failed/not applicable

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `map[string]any`

### `func (s *CRSSyncService) PreviewFromCRS(ctx context.Context, input SyncFromCRSInput) (*PreviewFromCRSResult, error)`

- 定义位置: [backend/internal/service/crs_sync_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/crs_sync_service.go:1343)
- 作用: PreviewFromCRS connects to CRS, fetches all accounts, and classifies them as new or existing by batch-querying local crs_account_id mappings.
- 源码注释: PreviewFromCRS connects to CRS, fetches all accounts, and classifies them as new or existing by batch-querying local crs_account_id mappings.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`SyncFromCRSInput`): 参数 `input`，类型 `SyncFromCRSInput`，具体语义需要结合调用上下文。
返回值:
- `*PreviewFromCRSResult`
- `error`

