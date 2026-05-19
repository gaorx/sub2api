# ContentModerationService

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:421)
- 作用: 处理 `Content Moderation` 相关业务逻辑的服务。
- 方法数量: 33

## 相关构造/Provider 函数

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

## 方法清单

### `func (s *ContentModerationService) GetConfig(ctx context.Context) (*ContentModerationConfigView, error)`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:496)
- 作用: 获取 `Config` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*ContentModerationConfigView`
- `error`

### `func (s *ContentModerationService) UpdateConfig(ctx context.Context, input UpdateContentModerationConfigInput) (*ContentModerationConfigView, error)`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:504)
- 作用: 更新 `Config` 相关状态或数据。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`UpdateContentModerationConfigInput`): 参数 `input`，类型 `UpdateContentModerationConfigInput`，具体语义需要结合调用上下文。
返回值:
- `*ContentModerationConfigView`
- `error`

### `func (s *ContentModerationService) TestAPIKeys(ctx context.Context, input TestContentModerationAPIKeysInput) (*TestContentModerationAPIKeysResult, error)`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:608)
- 作用: `ContentModerationService` 的内部方法 `TestAPIKeys`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`TestContentModerationAPIKeysInput`): 参数 `input`，类型 `TestContentModerationAPIKeysInput`，具体语义需要结合调用上下文。
返回值:
- `*TestContentModerationAPIKeysResult`
- `error`

### `func (s *ContentModerationService) Check(ctx context.Context, input ContentModerationCheckInput) (*ContentModerationDecision, error)`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:670)
- 作用: 检查 `` 的状态、限制或前置条件。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`ContentModerationCheckInput`): 参数 `input`，类型 `ContentModerationCheckInput`，具体语义需要结合调用上下文。
返回值:
- `*ContentModerationDecision`
- `error`

### `func (s *ContentModerationService) checkSync(ctx context.Context, input ContentModerationCheckInput, cfg *ContentModerationConfig, content ContentModerationInput, hashText string, queueDelay *int, allowBlock bool) *ContentModerationDecision`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:833)
- 作用: `ContentModerationService` 的内部方法 `checkSync`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`ContentModerationCheckInput`): 参数 `input`，类型 `ContentModerationCheckInput`，具体语义需要结合调用上下文。
- `cfg` (`*ContentModerationConfig`): 配置对象，提供当前流程所需的运行参数。
- `content` (`ContentModerationInput`): 参数 `content`，类型 `ContentModerationInput`，具体语义需要结合调用上下文。
- `hashText` (`string`): 布尔控制参数 `hashText`，用于开关或条件判断。
- `queueDelay` (`*int`): 参数 `queueDelay`，类型 `*int`，具体语义需要结合调用上下文。
- `allowBlock` (`bool`): 参数 `allowBlock`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*ContentModerationDecision`

### `func (s *ContentModerationService) enqueueAsync(input ContentModerationCheckInput, cfg *ContentModerationConfig, content ContentModerationInput, hashText string)`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:917)
- 作用: `ContentModerationService` 的内部方法 `enqueueAsync`，用于处理该服务职责范围内的子流程。

参数:
- `input` (`ContentModerationCheckInput`): 参数 `input`，类型 `ContentModerationCheckInput`，具体语义需要结合调用上下文。
- `cfg` (`*ContentModerationConfig`): 配置对象，提供当前流程所需的运行参数。
- `content` (`ContentModerationInput`): 参数 `content`，类型 `ContentModerationInput`，具体语义需要结合调用上下文。
- `hashText` (`string`): 布尔控制参数 `hashText`，用于开关或条件判断。
返回值:
- 无返回值。

### `func (s *ContentModerationService) worker(id int)`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:945)
- 作用: `ContentModerationService` 的内部方法 `worker`，用于处理该服务职责范围内的子流程。

参数:
- `id` (`int`): 通用主键或业务 ID，类型为 `int`。
返回值:
- 无返回值。

### `func (s *ContentModerationService) dequeueAsyncTask(ctx context.Context, idleWait time.Duration) (contentModerationTask, bool)`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:978)
- 作用: `ContentModerationService` 的内部方法 `dequeueAsyncTask`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `idleWait` (`time.Duration`): 参数 `idleWait`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `contentModerationTask`
- `bool`

### `func (s *ContentModerationService) ListLogs(ctx context.Context, filter ContentModerationLogFilter) ([]ContentModerationLog, *pagination.PaginationResult, error)`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:998)
- 作用: 列出 `Logs` 相关结果集合。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `filter` (`ContentModerationLogFilter`): 筛选条件。
返回值:
- `[]ContentModerationLog`
- `*pagination.PaginationResult`
- `error`

### `func (s *ContentModerationService) UnbanUser(ctx context.Context, userID int64) (*ContentModerationUnbanUserResult, error)`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1014)
- 作用: `ContentModerationService` 的内部方法 `UnbanUser`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `*ContentModerationUnbanUserResult`
- `error`

### `func (s *ContentModerationService) DeleteFlaggedInputHash(ctx context.Context, inputHash string) (*ContentModerationDeleteHashResult, error)`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1043)
- 作用: 删除 `FlaggedInputHash` 相关数据或缓存。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `inputHash` (`string`): 参数 `inputHash`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*ContentModerationDeleteHashResult`
- `error`

### `func (s *ContentModerationService) ClearFlaggedInputHashes(ctx context.Context) (*ContentModerationClearHashesResult, error)`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1061)
- 作用: `ContentModerationService` 的内部方法 `ClearFlaggedInputHashes`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*ContentModerationClearHashesResult`
- `error`

### `func (s *ContentModerationService) GetStatus(ctx context.Context) (*ContentModerationRuntimeStatus, error)`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1072)
- 作用: 获取 `Status` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*ContentModerationRuntimeStatus`
- `error`

### `func (s *ContentModerationService) cleanupWorker()`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1132)
- 作用: `ContentModerationService` 的内部方法 `cleanupWorker`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *ContentModerationService) runCleanupOnce()`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1142)
- 作用: `ContentModerationService` 的内部方法 `runCleanupOnce`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *ContentModerationService) loadConfig(ctx context.Context) (*ContentModerationConfig, error)`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1169)
- 作用: `ContentModerationService` 的内部方法 `loadConfig`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*ContentModerationConfig`
- `error`

### `func (s *ContentModerationService) isRiskControlEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1190)
- 作用: `ContentModerationService` 的内部方法 `isRiskControlEnabled`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *ContentModerationService) validateConfig(ctx context.Context, cfg *ContentModerationConfig) error`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1198)
- 作用: `ContentModerationService` 的内部方法 `validateConfig`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cfg` (`*ContentModerationConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `error`

### `func (s *ContentModerationService) callModeration(ctx context.Context, cfg *ContentModerationConfig, input any) (*moderationAPIResult, error)`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1224)
- 作用: `ContentModerationService` 的内部方法 `callModeration`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cfg` (`*ContentModerationConfig`): 配置对象，提供当前流程所需的运行参数。
- `input` (`any`): 参数 `input`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- `*moderationAPIResult`
- `error`

### `func (s *ContentModerationService) callModerationOnceWithInput(ctx context.Context, cfg *ContentModerationConfig, apiKey string, input any, httpStatus *int) (*moderationAPIResult, error)`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1265)
- 作用: `ContentModerationService` 的内部方法 `callModerationOnceWithInput`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cfg` (`*ContentModerationConfig`): 配置对象，提供当前流程所需的运行参数。
- `apiKey` (`string`): API Key 对象。
- `input` (`any`): 参数 `input`，类型 `any`，具体语义需要结合调用上下文。
- `httpStatus` (`*int`): 参数 `httpStatus`，类型 `*int`，具体语义需要结合调用上下文。
返回值:
- `*moderationAPIResult`
- `error`

### `func (s *ContentModerationService) buildLog(input ContentModerationCheckInput, cfg *ContentModerationConfig, action string, flagged bool, highestCategory string, highestScore float64, scores map[string]float64, text string, latency *int, queueDelay *int, errText string) *ContentModerationLog`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1317)
- 作用: `ContentModerationService` 的内部方法 `buildLog`，用于处理该服务职责范围内的子流程。

参数:
- `input` (`ContentModerationCheckInput`): 参数 `input`，类型 `ContentModerationCheckInput`，具体语义需要结合调用上下文。
- `cfg` (`*ContentModerationConfig`): 配置对象，提供当前流程所需的运行参数。
- `action` (`string`): 参数 `action`，类型 `string`，具体语义需要结合调用上下文。
- `flagged` (`bool`): 参数 `flagged`，类型 `bool`，具体语义需要结合调用上下文。
- `highestCategory` (`string`): 参数 `highestCategory`，类型 `string`，具体语义需要结合调用上下文。
- `highestScore` (`float64`): 参数 `highestScore`，类型 `float64`，具体语义需要结合调用上下文。
- `scores` (`map[string]float64`): 参数 `scores`，类型 `map[string]float64`，具体语义需要结合调用上下文。
- `text` (`string`): 参数 `text`，类型 `string`，具体语义需要结合调用上下文。
- `latency` (`*int`): 参数 `latency`，类型 `*int`，具体语义需要结合调用上下文。
- `queueDelay` (`*int`): 参数 `queueDelay`，类型 `*int`，具体语义需要结合调用上下文。
- `errText` (`string`): 参数 `errText`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*ContentModerationLog`

### `func (s *ContentModerationService) applyFlaggedSideEffects(ctx context.Context, cfg *ContentModerationConfig, log *ContentModerationLog)`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1351)
- 作用: `ContentModerationService` 的内部方法 `applyFlaggedSideEffects`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cfg` (`*ContentModerationConfig`): 配置对象，提供当前流程所需的运行参数。
- `log` (`*ContentModerationLog`): 参数 `log`，类型 `*ContentModerationLog`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *ContentModerationService) sendViolationEmail(ctx context.Context, cfg *ContentModerationConfig, log *ContentModerationLog) error`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1405)
- 作用: `ContentModerationService` 的内部方法 `sendViolationEmail`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cfg` (`*ContentModerationConfig`): 配置对象，提供当前流程所需的运行参数。
- `log` (`*ContentModerationLog`): 参数 `log`，类型 `*ContentModerationLog`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *ContentModerationService) sendAccountDisabledEmail(ctx context.Context, cfg *ContentModerationConfig, log *ContentModerationLog) error`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1412)
- 作用: `ContentModerationService` 的内部方法 `sendAccountDisabledEmail`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cfg` (`*ContentModerationConfig`): 配置对象，提供当前流程所需的运行参数。
- `log` (`*ContentModerationLog`): 参数 `log`，类型 `*ContentModerationLog`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *ContentModerationService) siteName(ctx context.Context) string`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1419)
- 作用: `ContentModerationService` 的内部方法 `siteName`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `string`

### `func (s *ContentModerationService) nextUsableAPIKey(cfg *ContentModerationConfig) (string, bool)`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1577)
- 作用: `ContentModerationService` 的内部方法 `nextUsableAPIKey`，用于处理该服务职责范围内的子流程。

参数:
- `cfg` (`*ContentModerationConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `string`
- `bool`

### `func (s *ContentModerationService) isAPIKeyFrozen(key string, now time.Time) bool`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1593)
- 作用: `ContentModerationService` 的内部方法 `isAPIKeyFrozen`，用于处理该服务职责范围内的子流程。

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
- `now` (`time.Time`): 当前时间。
返回值:
- `bool`

### `func (s *ContentModerationService) markAPIKeySuccess(key string, latencyMS int, httpStatus int)`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1604)
- 作用: `ContentModerationService` 的内部方法 `markAPIKeySuccess`，用于处理该服务职责范围内的子流程。

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
- `latencyMS` (`int`): 参数 `latencyMS`，类型 `int`，具体语义需要结合调用上下文。
- `httpStatus` (`int`): 参数 `httpStatus`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *ContentModerationService) markAPIKeyError(key string, errText string, latencyMS int, httpStatus int)`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1622)
- 作用: `ContentModerationService` 的内部方法 `markAPIKeyError`，用于处理该服务职责范围内的子流程。

参数:
- `key` (`string`): 键名、缓存 key 或映射键。
- `errText` (`string`): 参数 `errText`，类型 `string`，具体语义需要结合调用上下文。
- `latencyMS` (`int`): 参数 `latencyMS`，类型 `int`，具体语义需要结合调用上下文。
- `httpStatus` (`int`): 参数 `httpStatus`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *ContentModerationService) ensureAPIKeyHealthLocked(hash string, masked string) *contentModerationKeyHealth`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1656)
- 作用: `ContentModerationService` 的内部方法 `ensureAPIKeyHealthLocked`，用于处理该服务职责范围内的子流程。

参数:
- `hash` (`string`): 布尔控制参数 `hash`，用于开关或条件判断。
- `masked` (`string`): 参数 `masked`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*contentModerationKeyHealth`

### `func (s *ContentModerationService) configView(cfg *ContentModerationConfig) *ContentModerationConfigView`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1671)
- 作用: `ContentModerationService` 的内部方法 `configView`，用于处理该服务职责范围内的子流程。

参数:
- `cfg` (`*ContentModerationConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*ContentModerationConfigView`

### `func (s *ContentModerationService) apiKeyStatuses(keys []string) []ContentModerationAPIKeyStatus`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1711)
- 作用: `ContentModerationService` 的内部方法 `apiKeyStatuses`，用于处理该服务职责范围内的子流程。

参数:
- `keys` (`[]string`): 参数 `keys`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `[]ContentModerationAPIKeyStatus`

### `func (s *ContentModerationService) apiKeyStatusForHash(index int, hash string, masked string, configured bool) ContentModerationAPIKeyStatus`

- 定义位置: [backend/internal/service/content_moderation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/content_moderation.go:1719)
- 作用: `ContentModerationService` 的内部方法 `apiKeyStatusForHash`，用于处理该服务职责范围内的子流程。

参数:
- `index` (`int`): 参数 `index`，类型 `int`，具体语义需要结合调用上下文。
- `hash` (`string`): 布尔控制参数 `hash`，用于开关或条件判断。
- `masked` (`string`): 参数 `masked`，类型 `string`，具体语义需要结合调用上下文。
- `configured` (`bool`): 参数 `configured`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `ContentModerationAPIKeyStatus`

