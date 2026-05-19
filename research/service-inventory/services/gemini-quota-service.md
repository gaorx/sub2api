# GeminiQuotaService

- 定义位置: [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:80)
- 作用: 处理 `Gemini Quota` 相关业务逻辑的服务。
- 方法数量: 4

## 相关构造/Provider 函数

### `func NewGeminiQuotaService(cfg *config.Config, settingRepo SettingRepository) *GeminiQuotaService`

- 定义位置: [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:88)
- 作用: 构造 `GeminiQuotaService` 实例。

参数:
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
返回值:
- `*GeminiQuotaService`

## 方法清单

### `func (s *GeminiQuotaService) Policy(ctx context.Context) *GeminiQuotaPolicy`

- 定义位置: [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:95)
- 作用: `GeminiQuotaService` 的内部方法 `Policy`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*GeminiQuotaPolicy`

### `func (s *GeminiQuotaService) QuotaForAccount(ctx context.Context, account *Account) (GeminiQuota, bool)`

- 定义位置: [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:156)
- 作用: `GeminiQuotaService` 的内部方法 `QuotaForAccount`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `GeminiQuota`
- `bool`

### `func (s *GeminiQuotaService) CooldownForTier(ctx context.Context, tierID string) time.Duration`

- 定义位置: [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:172)
- 作用: `GeminiQuotaService` 的内部方法 `CooldownForTier`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `tierID` (`string`): `tierID` 对应的业务 ID。
返回值:
- `time.Duration`

### `func (s *GeminiQuotaService) CooldownForAccount(ctx context.Context, account *Account) time.Duration`

- 定义位置: [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:177)
- 作用: `GeminiQuotaService` 的内部方法 `CooldownForAccount`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `time.Duration`

