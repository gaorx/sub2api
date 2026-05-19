# UpdateService

- 定义位置: [backend/internal/service/update_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/update_service.go:49)
- 作用: UpdateService handles software updates
- 源码注释: UpdateService handles software updates
- 方法数量: 10

## 相关构造/Provider 函数

### `func NewUpdateService(cache UpdateCache, githubClient GitHubReleaseClient, version, buildType string) *UpdateService`

- 定义位置: [backend/internal/service/update_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/update_service.go:57)
- 作用: NewUpdateService creates a new UpdateService

参数:
- `cache` (`UpdateCache`): 参数 `cache`，类型 `UpdateCache`，具体语义需要结合调用上下文。
- `githubClient` (`GitHubReleaseClient`): 参数 `githubClient`，类型 `GitHubReleaseClient`，具体语义需要结合调用上下文。
- `version` (`string`): 参数 `version`，类型 `string`，具体语义需要结合调用上下文。
- `buildType` (`string`): 参数 `buildType`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*UpdateService`

### `func ProvideUpdateService(cache UpdateCache, githubClient GitHubReleaseClient, buildInfo BuildInfo) *UpdateService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:34)
- 作用: ProvideUpdateService creates UpdateService with BuildInfo

参数:
- `cache` (`UpdateCache`): 参数 `cache`，类型 `UpdateCache`，具体语义需要结合调用上下文。
- `githubClient` (`GitHubReleaseClient`): 参数 `githubClient`，类型 `GitHubReleaseClient`，具体语义需要结合调用上下文。
- `buildInfo` (`BuildInfo`): 参数 `buildInfo`，类型 `BuildInfo`，具体语义需要结合调用上下文。
返回值:
- `*UpdateService`

## 方法清单

### `func (s *UpdateService) CheckUpdate(ctx context.Context, force bool) (*UpdateInfo, error)`

- 定义位置: [backend/internal/service/update_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/update_service.go:110)
- 作用: CheckUpdate checks for available updates
- 源码注释: CheckUpdate checks for available updates

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `force` (`bool`): 参数 `force`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*UpdateInfo`
- `error`

### `func (s *UpdateService) PerformUpdate(ctx context.Context) error`

- 定义位置: [backend/internal/service/update_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/update_service.go:142)
- 作用: PerformUpdate downloads and applies the update Uses atomic file replacement pattern for safe in-place updates
- 源码注释: PerformUpdate downloads and applies the update Uses atomic file replacement pattern for safe in-place updates

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `error`

### `func (s *UpdateService) Rollback() error`

- 定义位置: [backend/internal/service/update_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/update_service.go:253)
- 作用: Rollback restores the previous version
- 源码注释: Rollback restores the previous version

参数:
- 无参数。
返回值:
- `error`

### `func (s *UpdateService) fetchLatestRelease(ctx context.Context) (*UpdateInfo, error)`

- 定义位置: [backend/internal/service/update_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/update_service.go:276)
- 作用: `UpdateService` 的内部方法 `fetchLatestRelease`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*UpdateInfo`
- `error`

### `func (s *UpdateService) downloadFile(ctx context.Context, downloadURL, dest string) error`

- 定义位置: [backend/internal/service/update_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/update_service.go:309)
- 作用: `UpdateService` 的内部方法 `downloadFile`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `downloadURL` (`string`): 参数 `downloadURL`，类型 `string`，具体语义需要结合调用上下文。
- `dest` (`string`): 参数 `dest`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *UpdateService) getArchiveName() string`

- 定义位置: [backend/internal/service/update_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/update_service.go:313)
- 作用: `UpdateService` 的内部方法 `getArchiveName`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

### `func (s *UpdateService) verifyChecksum(ctx context.Context, filePath, checksumURL string) error`

- 定义位置: [backend/internal/service/update_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/update_service.go:345)
- 作用: `UpdateService` 的内部方法 `verifyChecksum`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `filePath` (`string`): 参数 `filePath`，类型 `string`，具体语义需要结合调用上下文。
- `checksumURL` (`string`): 参数 `checksumURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *UpdateService) extractBinary(archivePath, destPath string) error`

- 定义位置: [backend/internal/service/update_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/update_service.go:382)
- 作用: `UpdateService` 的内部方法 `extractBinary`，用于处理该服务职责范围内的子流程。

参数:
- `archivePath` (`string`): 参数 `archivePath`，类型 `string`，具体语义需要结合调用上下文。
- `destPath` (`string`): 参数 `destPath`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *UpdateService) getFromCache(ctx context.Context) (*UpdateInfo, error)`

- 定义位置: [backend/internal/service/update_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/update_service.go:470)
- 作用: `UpdateService` 的内部方法 `getFromCache`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*UpdateInfo`
- `error`

### `func (s *UpdateService) saveToCache(ctx context.Context, info *UpdateInfo)`

- 定义位置: [backend/internal/service/update_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/update_service.go:499)
- 作用: `UpdateService` 的内部方法 `saveToCache`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `info` (`*UpdateInfo`): 参数 `info`，类型 `*UpdateInfo`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

