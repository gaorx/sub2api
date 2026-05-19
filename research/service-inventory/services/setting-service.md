# SettingService

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:122)
- 作用: SettingService 系统设置服务
- 源码注释: SettingService 系统设置服务
- 方法数量: 95

## 相关构造/Provider 函数

### `func NewSettingService(settingRepo SettingRepository, cfg *config.Config) *SettingService`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:541)
- 作用: NewSettingService 创建系统设置服务实例

参数:
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*SettingService`

### `func ProvideSettingService(settingRepo SettingRepository, groupRepo GroupRepository, proxyRepo ProxyRepository, cfg *config.Config) *SettingService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:395)
- 作用: ProvideSettingService wires SettingService with group reader and proxy repo.

参数:
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
- `proxyRepo` (`ProxyRepository`): 参数 `proxyRepo`，类型 `ProxyRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*SettingService`

## 方法清单

### `func (s *SettingService) effectiveWeChatConnectOAuthConfig(settings map[string]string) WeChatConnectOAuthConfig`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:484)
- 作用: `SettingService` 的内部方法 `effectiveWeChatConnectOAuthConfig`，用于处理该服务职责范围内的子流程。

参数:
- `settings` (`map[string]string`): 参数 `settings`，类型 `map[string]string`，具体语义需要结合调用上下文。
返回值:
- `WeChatConnectOAuthConfig`

### `func (s *SettingService) SetDefaultSubscriptionGroupReader(reader DefaultSubscriptionGroupReader)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:549)
- 作用: SetDefaultSubscriptionGroupReader injects an optional group reader for default subscription validation.
- 源码注释: SetDefaultSubscriptionGroupReader injects an optional group reader for default subscription validation.

参数:
- `reader` (`DefaultSubscriptionGroupReader`): 参数 `reader`，类型 `DefaultSubscriptionGroupReader`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *SettingService) SetProxyRepository(repo ProxyRepository)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:554)
- 作用: SetProxyRepository injects a proxy repo for resolving websearch provider proxy URLs.
- 源码注释: SetProxyRepository injects a proxy repo for resolving websearch provider proxy URLs.

参数:
- `repo` (`ProxyRepository`): 参数 `repo`，类型 `ProxyRepository`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *SettingService) GetAllSettings(ctx context.Context) (*SystemSettings, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:559)
- 作用: GetAllSettings 获取所有系统设置
- 源码注释: GetAllSettings 获取所有系统设置

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*SystemSettings`
- `error`

### `func (s *SettingService) GetFrontendURL(ctx context.Context) string`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:569)
- 作用: GetFrontendURL 获取前端基础URL（数据库优先，fallback 到配置文件）
- 源码注释: GetFrontendURL 获取前端基础URL（数据库优先，fallback 到配置文件）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `string`

### `func (s *SettingService) GetPublicSettings(ctx context.Context) (*PublicSettings, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:578)
- 作用: GetPublicSettings 获取公开设置（无需登录）
- 源码注释: GetPublicSettings 获取公开设置（无需登录）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*PublicSettings`
- `error`

### `func (s *SettingService) GetChannelMonitorRuntime(ctx context.Context) ChannelMonitorRuntime`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:793)
- 作用: GetChannelMonitorRuntime reads the channel monitor feature flags directly from the settings store. Fail-open: on error returns Enabled=true with the default interval.
- 源码注释: GetChannelMonitorRuntime reads the channel monitor feature flags directly from the settings store. Fail-open: on error returns Enabled=true with the default interval.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `ChannelMonitorRuntime`

### `func (s *SettingService) GetAvailableChannelsRuntime(ctx context.Context) AvailableChannelsRuntime`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:816)
- 作用: GetAvailableChannelsRuntime reads the available-channels feature switch directly from the settings store. Fail-closed: on error returns Enabled=false, matching the opt-in default (unknown ↔ disabled).
- 源码注释: GetAvailableChannelsRuntime reads the available-channels feature switch directly from the settings store. Fail-closed: on error returns Enabled=false, matching the opt-in default (unknown ↔ disabled).

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `AvailableChannelsRuntime`

### `func (s *SettingService) GetAntigravityUserAgentVersion(ctx context.Context) string`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:828)
- 作用: GetAntigravityUserAgentVersion 返回 Antigravity 上游请求使用的版本号。 后台设置优先；为空、缺失或非法时回退到 ANTIGRAVITY_USER_AGENT_VERSION / 内置默认值。
- 源码注释: GetAntigravityUserAgentVersion 返回 Antigravity 上游请求使用的版本号。 后台设置优先；为空、缺失或非法时回退到 ANTIGRAVITY_USER_AGENT_VERSION / 内置默认值。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `string`

### `func (s *SettingService) SetOnUpdateCallback(callback func())`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:877)
- 作用: SetOnUpdateCallback sets a callback function to be called when settings are updated This is used for cache invalidation (e.g., HTML cache in frontend server)
- 源码注释: SetOnUpdateCallback sets a callback function to be called when settings are updated This is used for cache invalidation (e.g., HTML cache in frontend server)

参数:
- `callback` (`func()`): 参数 `callback`，类型 `func()`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *SettingService) SetVersion(version string)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:882)
- 作用: SetVersion sets the application version for injection into public settings
- 源码注释: SetVersion sets the application version for injection into public settings

参数:
- `version` (`string`): 参数 `version`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *SettingService) GetPublicSettingsForInjection(ctx context.Context) (any, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:957)
- 作用: GetPublicSettingsForInjection returns public settings in a format suitable for HTML injection. This implements the web.PublicSettingsProvider interface.
- 源码注释: GetPublicSettingsForInjection returns public settings in a format suitable for HTML injection. This implements the web.PublicSettingsProvider interface.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `any`
- `error`

### `func (s *SettingService) parseWeChatConnectOAuthConfig(settings map[string]string) (WeChatConnectOAuthConfig, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1021)
- 作用: `SettingService` 的内部方法 `parseWeChatConnectOAuthConfig`，用于处理该服务职责范围内的子流程。

参数:
- `settings` (`map[string]string`): 参数 `settings`，类型 `map[string]string`，具体语义需要结合调用上下文。
返回值:
- `WeChatConnectOAuthConfig`
- `error`

### `func (s *SettingService) weChatOAuthCapabilitiesFromSettings(settings map[string]string) (bool, bool, bool, bool)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1062)
- 作用: `SettingService` 的内部方法 `weChatOAuthCapabilitiesFromSettings`，用于处理该服务职责范围内的子流程。

参数:
- `settings` (`map[string]string`): 参数 `settings`，类型 `map[string]string`，具体语义需要结合调用上下文。
返回值:
- `bool`
- `bool`
- `bool`
- `bool`

### `func (s *SettingService) emailOAuthBaseConfig(provider string) config.EmailOAuthProviderConfig`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1075)
- 作用: `SettingService` 的内部方法 `emailOAuthBaseConfig`，用于处理该服务职责范围内的子流程。

参数:
- `provider` (`string`): 参数 `provider`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `config.EmailOAuthProviderConfig`

### `func (s *SettingService) emailOAuthPublicEnabled(settings map[string]string, provider string) bool`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1139)
- 作用: `SettingService` 的内部方法 `emailOAuthPublicEnabled`，用于处理该服务职责范围内的子流程。

参数:
- `settings` (`map[string]string`): 参数 `settings`，类型 `map[string]string`，具体语义需要结合调用上下文。
- `provider` (`string`): 参数 `provider`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *SettingService) effectiveEmailOAuthConfig(settings map[string]string, provider string) config.EmailOAuthProviderConfig`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1144)
- 作用: `SettingService` 的内部方法 `effectiveEmailOAuthConfig`，用于处理该服务职责范围内的子流程。

参数:
- `settings` (`map[string]string`): 参数 `settings`，类型 `map[string]string`，具体语义需要结合调用上下文。
- `provider` (`string`): 参数 `provider`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `config.EmailOAuthProviderConfig`

### `func (s *SettingService) GetFrameSrcOrigins(ctx context.Context) ([]string, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1217)
- 作用: GetFrameSrcOrigins returns deduplicated http(s) origins from home_content URL, purchase_subscription_url, and all custom_menu_items URLs. Used by the router layer for CSP frame-src injection.
- 源码注释: GetFrameSrcOrigins returns deduplicated http(s) origins from home_content URL, purchase_subscription_url, and all custom_menu_items URLs. Used by the router layer for CSP frame-src injection.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]string`
- `error`

### `func (s *SettingService) UpdateSettings(ctx context.Context, settings *SystemSettings) error`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1314)
- 作用: UpdateSettings 更新系统设置
- 源码注释: UpdateSettings 更新系统设置

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `settings` (`*SystemSettings`): 参数 `settings`，类型 `*SystemSettings`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SettingService) OIDCSecurityWriteDefaults(ctx context.Context) (bool, bool, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1327)
- 作用: `SettingService` 的内部方法 `OIDCSecurityWriteDefaults`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`
- `bool`
- `error`

### `func (s *SettingService) UpdateSettingsWithAuthSourceDefaults(ctx context.Context, settings *SystemSettings, authDefaults *AuthSourceDefaultSettings) error`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1350)
- 作用: UpdateSettingsWithAuthSourceDefaults persists system settings and auth-source defaults in a single write.
- 源码注释: UpdateSettingsWithAuthSourceDefaults persists system settings and auth-source defaults in a single write.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `settings` (`*SystemSettings`): 参数 `settings`，类型 `*SystemSettings`，具体语义需要结合调用上下文。
- `authDefaults` (`*AuthSourceDefaultSettings`): 参数 `authDefaults`，类型 `*AuthSourceDefaultSettings`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SettingService) buildSystemSettingsUpdates(ctx context.Context, settings *SystemSettings) (map[string]string, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1371)
- 作用: `SettingService` 的内部方法 `buildSystemSettingsUpdates`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `settings` (`*SystemSettings`): 参数 `settings`，类型 `*SystemSettings`，具体语义需要结合调用上下文。
返回值:
- `map[string]string`
- `error`

### `func (s *SettingService) buildAuthSourceDefaultUpdates(ctx context.Context, settings *AuthSourceDefaultSettings) (map[string]string, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1668)
- 作用: `SettingService` 的内部方法 `buildAuthSourceDefaultUpdates`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `settings` (`*AuthSourceDefaultSettings`): 参数 `settings`，类型 `*AuthSourceDefaultSettings`，具体语义需要结合调用上下文。
返回值:
- `map[string]string`
- `error`

### `func (s *SettingService) refreshCachedSettings(settings *SystemSettings)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1697)
- 作用: `SettingService` 的内部方法 `refreshCachedSettings`，用于处理该服务职责范围内的子流程。

参数:
- `settings` (`*SystemSettings`): 参数 `settings`，类型 `*SystemSettings`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *SettingService) defaultRewriteMessageCacheControl() bool`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1742)
- 作用: `SettingService` 的内部方法 `defaultRewriteMessageCacheControl`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (s *SettingService) validateDefaultSubscriptionGroups(ctx context.Context, items []DefaultSubscriptionSetting) error`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1746)
- 作用: `SettingService` 的内部方法 `validateDefaultSubscriptionGroups`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `items` (`[]DefaultSubscriptionSetting`): 参数 `items`，类型 `[]DefaultSubscriptionSetting`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SettingService) GetEmailOAuthProviderConfig(ctx context.Context, provider string) (config.EmailOAuthProviderConfig, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1785)
- 作用: 获取 `EmailOAuthProviderConfig` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `provider` (`string`): 参数 `provider`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `config.EmailOAuthProviderConfig`
- `error`

### `func (s *SettingService) IsRegistrationEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1841)
- 作用: IsRegistrationEnabled 检查是否开放注册
- 源码注释: IsRegistrationEnabled 检查是否开放注册

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *SettingService) IsBackendModeEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1852)
- 作用: IsBackendModeEnabled checks if backend mode is enabled Uses in-process atomic.Value cache with 60s TTL, zero-lock hot path
- 源码注释: IsBackendModeEnabled checks if backend mode is enabled Uses in-process atomic.Value cache with 60s TTL, zero-lock hot path

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *SettingService) getGatewayForwardingSettingsCached(ctx context.Context) gatewayForwardingSettingsResult`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1900)
- 作用: `SettingService` 的内部方法 `getGatewayForwardingSettingsCached`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `gatewayForwardingSettingsResult`

### `func (s *SettingService) GetGatewayForwardingSettings(ctx context.Context) (fingerprintUnification, metadataPassthrough, cchSigning bool)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1981)
- 作用: GetGatewayForwardingSettings returns cached gateway forwarding settings. Uses in-process atomic.Value cache with 60s TTL, zero-lock hot path. Returns (fingerprintUnification, metadataPassthrough, cchSigning).
- 源码注释: GetGatewayForwardingSettings returns cached gateway forwarding settings. Uses in-process atomic.Value cache with 60s TTL, zero-lock hot path. Returns (fingerprintUnification, metadataPassthrough, cchSigning).

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `fingerprintUnification bool`
- `metadataPassthrough bool`
- `cchSigning bool`

### `func (s *SettingService) IsAnthropicCacheTTL1hInjectionEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1987)
- 作用: IsAnthropicCacheTTL1hInjectionEnabled 检查是否对 Anthropic OAuth/SetupToken 请求体注入 1h cache_control ttl。
- 源码注释: IsAnthropicCacheTTL1hInjectionEnabled 检查是否对 Anthropic OAuth/SetupToken 请求体注入 1h cache_control ttl。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *SettingService) IsRewriteMessageCacheControlEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1992)
- 作用: IsRewriteMessageCacheControlEnabled 检查是否启用 messages cache_control 改写。
- 源码注释: IsRewriteMessageCacheControlEnabled 检查是否启用 messages cache_control 改写。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *SettingService) IsEmailVerifyEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:1997)
- 作用: IsEmailVerifyEnabled 检查是否开启邮件验证
- 源码注释: IsEmailVerifyEnabled 检查是否开启邮件验证

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *SettingService) GetRegistrationEmailSuffixWhitelist(ctx context.Context) []string`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2006)
- 作用: GetRegistrationEmailSuffixWhitelist returns normalized registration email suffix whitelist.
- 源码注释: GetRegistrationEmailSuffixWhitelist returns normalized registration email suffix whitelist.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]string`

### `func (s *SettingService) IsPromoCodeEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2015)
- 作用: IsPromoCodeEnabled 检查是否启用优惠码功能
- 源码注释: IsPromoCodeEnabled 检查是否启用优惠码功能

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *SettingService) IsInvitationCodeEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2024)
- 作用: IsInvitationCodeEnabled 检查是否启用邀请码注册功能
- 源码注释: IsInvitationCodeEnabled 检查是否启用邀请码注册功能

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *SettingService) GetCustomMenuItemsRaw(ctx context.Context) string`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2033)
- 作用: GetCustomMenuItemsRaw returns the raw JSON string of custom_menu_items setting.
- 源码注释: GetCustomMenuItemsRaw returns the raw JSON string of custom_menu_items setting.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `string`

### `func (s *SettingService) IsAffiliateEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2042)
- 作用: IsAffiliateEnabled 检查是否启用邀请返利功能（总开关）
- 源码注释: IsAffiliateEnabled 检查是否启用邀请返利功能（总开关）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *SettingService) GetAffiliateRebateRatePercent(ctx context.Context) float64`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2053)
- 作用: GetAffiliateRebateRatePercent 读取并 clamp 全局返利比例。 解析失败、缺失或越界都回退到 AffiliateRebateRateDefault — 该比例从不抛错， 调用方只关心一个可用的数值。
- 源码注释: GetAffiliateRebateRatePercent 读取并 clamp 全局返利比例。 解析失败、缺失或越界都回退到 AffiliateRebateRateDefault — 该比例从不抛错， 调用方只关心一个可用的数值。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `float64`

### `func (s *SettingService) GetAffiliateRebateFreezeHours(ctx context.Context) int`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2067)
- 作用: GetAffiliateRebateFreezeHours 返回返利冻结期（小时）。 返回 0 表示不冻结（向后兼容）。
- 源码注释: GetAffiliateRebateFreezeHours 返回返利冻结期（小时）。 返回 0 表示不冻结（向后兼容）。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `int`

### `func (s *SettingService) GetAffiliateRebateDurationDays(ctx context.Context) int`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2084)
- 作用: GetAffiliateRebateDurationDays 返回返利有效期（天）。 返回 0 表示永久有效。
- 源码注释: GetAffiliateRebateDurationDays 返回返利有效期（天）。 返回 0 表示永久有效。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `int`

### `func (s *SettingService) GetAffiliateRebatePerInviteeCap(ctx context.Context) float64`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2101)
- 作用: GetAffiliateRebatePerInviteeCap 返回单人返利上限。 返回 0 表示无上限。
- 源码注释: GetAffiliateRebatePerInviteeCap 返回单人返利上限。 返回 0 表示无上限。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `float64`

### `func (s *SettingService) IsPasswordResetEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2115)
- 作用: IsPasswordResetEnabled 检查是否启用密码重置功能 要求：必须同时开启邮件验证
- 源码注释: IsPasswordResetEnabled 检查是否启用密码重置功能 要求：必须同时开启邮件验证

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *SettingService) IsTotpEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2128)
- 作用: IsTotpEnabled 检查是否启用 TOTP 双因素认证功能
- 源码注释: IsTotpEnabled 检查是否启用 TOTP 双因素认证功能

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *SettingService) IsTotpEncryptionKeyConfigured() bool`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2138)
- 作用: IsTotpEncryptionKeyConfigured 检查 TOTP 加密密钥是否已手动配置 只有手动配置了密钥才允许在管理后台启用 TOTP 功能
- 源码注释: IsTotpEncryptionKeyConfigured 检查 TOTP 加密密钥是否已手动配置 只有手动配置了密钥才允许在管理后台启用 TOTP 功能

参数:
- 无参数。
返回值:
- `bool`

### `func (s *SettingService) GetSiteName(ctx context.Context) string`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2143)
- 作用: GetSiteName 获取网站名称
- 源码注释: GetSiteName 获取网站名称

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `string`

### `func (s *SettingService) GetDefaultConcurrency(ctx context.Context) int`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2152)
- 作用: GetDefaultConcurrency 获取默认并发量
- 源码注释: GetDefaultConcurrency 获取默认并发量

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `int`

### `func (s *SettingService) GetDefaultBalance(ctx context.Context) float64`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2164)
- 作用: GetDefaultBalance 获取默认余额
- 源码注释: GetDefaultBalance 获取默认余额

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `float64`

### `func (s *SettingService) GetDefaultUserRPMLimit(ctx context.Context) int`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2176)
- 作用: GetDefaultUserRPMLimit 获取新用户默认 RPM 限制（0 = 不限制）。未配置则返回 0。
- 源码注释: GetDefaultUserRPMLimit 获取新用户默认 RPM 限制（0 = 不限制）。未配置则返回 0。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `int`

### `func (s *SettingService) GetDefaultSubscriptions(ctx context.Context) []DefaultSubscriptionSetting`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2188)
- 作用: GetDefaultSubscriptions 获取新用户默认订阅配置列表。
- 源码注释: GetDefaultSubscriptions 获取新用户默认订阅配置列表。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]DefaultSubscriptionSetting`

### `func (s *SettingService) GetAuthSourceDefaultSettings(ctx context.Context) (*AuthSourceDefaultSettings, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2196)
- 作用: 获取 `AuthSourceDefaultSettings` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*AuthSourceDefaultSettings`
- `error`

### `func (s *SettingService) ResolveAuthSourceGrantSettings(ctx context.Context, signupSource string, firstBind bool) (ProviderDefaultGrantSettings, bool, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2247)
- 作用: 解析并确定 `AuthSourceGrantSettings` 的最终值或策略。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `signupSource` (`string`): 参数 `signupSource`，类型 `string`，具体语义需要结合调用上下文。
- `firstBind` (`bool`): 参数 `firstBind`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `ProviderDefaultGrantSettings`
- `bool`
- `error`

### `func (s *SettingService) UpdateAuthSourceDefaultSettings(ctx context.Context, settings *AuthSourceDefaultSettings) error`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2275)
- 作用: 更新 `AuthSourceDefaultSettings` 相关状态或数据。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `settings` (`*AuthSourceDefaultSettings`): 参数 `settings`，类型 `*AuthSourceDefaultSettings`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SettingService) InitializeDefaultSettings(ctx context.Context) error`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2291)
- 作用: InitializeDefaultSettings 初始化默认设置
- 源码注释: InitializeDefaultSettings 初始化默认设置

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `error`

### `func (s *SettingService) parseSettings(settings map[string]string) *SystemSettings`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:2473)
- 作用: parseSettings 解析设置到结构体
- 源码注释: parseSettings 解析设置到结构体

参数:
- `settings` (`map[string]string`): 参数 `settings`，类型 `map[string]string`，具体语义需要结合调用上下文。
返回值:
- `*SystemSettings`

### `func (s *SettingService) getStringOrDefault(settings map[string]string, key, defaultValue string) string`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3053)
- 作用: getStringOrDefault 获取字符串值或默认值
- 源码注释: getStringOrDefault 获取字符串值或默认值

参数:
- `settings` (`map[string]string`): 参数 `settings`，类型 `map[string]string`，具体语义需要结合调用上下文。
- `key` (`string`): 键名、缓存 key 或映射键。
- `defaultValue` (`string`): 参数 `defaultValue`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (s *SettingService) IsTurnstileEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3061)
- 作用: IsTurnstileEnabled 检查是否启用 Turnstile 验证
- 源码注释: IsTurnstileEnabled 检查是否启用 Turnstile 验证

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *SettingService) GetTurnstileSecretKey(ctx context.Context) string`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3070)
- 作用: GetTurnstileSecretKey 获取 Turnstile Secret Key
- 源码注释: GetTurnstileSecretKey 获取 Turnstile Secret Key

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `string`

### `func (s *SettingService) IsIdentityPatchEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3079)
- 作用: IsIdentityPatchEnabled 检查是否启用身份补丁（Claude -> Gemini systemInstruction 注入）
- 源码注释: IsIdentityPatchEnabled 检查是否启用身份补丁（Claude -> Gemini systemInstruction 注入）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *SettingService) GetIdentityPatchPrompt(ctx context.Context) string`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3089)
- 作用: GetIdentityPatchPrompt 获取自定义身份补丁提示词（为空表示使用内置默认模板）
- 源码注释: GetIdentityPatchPrompt 获取自定义身份补丁提示词（为空表示使用内置默认模板）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `string`

### `func (s *SettingService) GenerateAdminAPIKey(ctx context.Context) (string, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3098)
- 作用: GenerateAdminAPIKey 生成新的管理员 API Key
- 源码注释: GenerateAdminAPIKey 生成新的管理员 API Key

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `string`
- `error`

### `func (s *SettingService) GetAdminAPIKeyStatus(ctx context.Context) (maskedKey string, exists bool, err error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3117)
- 作用: GetAdminAPIKeyStatus 获取管理员 API Key 状态 返回脱敏的 key、是否存在、错误
- 源码注释: GetAdminAPIKeyStatus 获取管理员 API Key 状态 返回脱敏的 key、是否存在、错误

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `maskedKey string`
- `exists bool`
- `err error`

### `func (s *SettingService) GetAdminAPIKey(ctx context.Context) (string, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3141)
- 作用: GetAdminAPIKey 获取完整的管理员 API Key（仅供内部验证使用） 如果未配置返回空字符串和 nil 错误，只有数据库错误时才返回 error
- 源码注释: GetAdminAPIKey 获取完整的管理员 API Key（仅供内部验证使用） 如果未配置返回空字符串和 nil 错误，只有数据库错误时才返回 error

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `string`
- `error`

### `func (s *SettingService) DeleteAdminAPIKey(ctx context.Context) error`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3153)
- 作用: DeleteAdminAPIKey 删除管理员 API Key
- 源码注释: DeleteAdminAPIKey 删除管理员 API Key

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `error`

### `func (s *SettingService) IsModelFallbackEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3158)
- 作用: IsModelFallbackEnabled 检查是否启用模型兜底机制
- 源码注释: IsModelFallbackEnabled 检查是否启用模型兜底机制

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *SettingService) GetFallbackModel(ctx context.Context, platform string) string`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3167)
- 作用: GetFallbackModel 获取指定平台的兜底模型
- 源码注释: GetFallbackModel 获取指定平台的兜底模型

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (s *SettingService) GetLinuxDoConnectOAuthConfig(ctx context.Context) (config.LinuxDoConnectConfig, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3200)
- 作用: GetLinuxDoConnectOAuthConfig 返回用于登录的"最终生效" LinuxDo Connect 配置。 优先级： - 若对应系统设置键存在，则覆盖 config.yaml/env 的值 - 否则回退到 config.yaml/env 的值
- 源码注释: GetLinuxDoConnectOAuthConfig 返回用于登录的"最终生效" LinuxDo Connect 配置。 优先级： - 若对应系统设置键存在，则覆盖 config.yaml/env 的值 - 否则回退到 config.yaml/env 的值

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `config.LinuxDoConnectConfig`
- `error`

### `func (s *SettingService) GetWeChatConnectOAuthConfig(ctx context.Context) (WeChatConnectOAuthConfig, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3287)
- 作用: GetWeChatConnectOAuthConfig 返回用于登录的最终生效 WeChat Connect 配置。 WeChat Connect 已回归 DB 系统设置模型，不再回退到 config/env。
- 源码注释: GetWeChatConnectOAuthConfig 返回用于登录的最终生效 WeChat Connect 配置。 WeChat Connect 已回归 DB 系统设置模型，不再回退到 config/env。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `WeChatConnectOAuthConfig`
- `error`

### `func (s *SettingService) GetOverloadCooldownSettings(ctx context.Context) (*OverloadCooldownSettings, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3314)
- 作用: GetOverloadCooldownSettings 获取529过载冷却配置
- 源码注释: GetOverloadCooldownSettings 获取529过载冷却配置

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*OverloadCooldownSettings`
- `error`

### `func (s *SettingService) SetOverloadCooldownSettings(ctx context.Context, settings *OverloadCooldownSettings) error`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3343)
- 作用: SetOverloadCooldownSettings 设置529过载冷却配置
- 源码注释: SetOverloadCooldownSettings 设置529过载冷却配置

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `settings` (`*OverloadCooldownSettings`): 参数 `settings`，类型 `*OverloadCooldownSettings`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SettingService) GetRateLimit429CooldownSettings(ctx context.Context) (*RateLimit429CooldownSettings, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3365)
- 作用: GetRateLimit429CooldownSettings 获取429默认回避配置
- 源码注释: GetRateLimit429CooldownSettings 获取429默认回避配置

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*RateLimit429CooldownSettings`
- `error`

### `func (s *SettingService) SetRateLimit429CooldownSettings(ctx context.Context, settings *RateLimit429CooldownSettings) error`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3393)
- 作用: SetRateLimit429CooldownSettings 设置429默认回避配置
- 源码注释: SetRateLimit429CooldownSettings 设置429默认回避配置

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `settings` (`*RateLimit429CooldownSettings`): 参数 `settings`，类型 `*RateLimit429CooldownSettings`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SettingService) GetOIDCConnectOAuthConfig(ctx context.Context) (config.OIDCConnectConfig, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3418)
- 作用: GetOIDCConnectOAuthConfig 返回用于登录的“最终生效” OIDC 配置。 优先级： - 若对应系统设置键存在，则覆盖 config.yaml/env 的值 - 否则回退到 config.yaml/env 的值
- 源码注释: GetOIDCConnectOAuthConfig 返回用于登录的“最终生效” OIDC 配置。 优先级： - 若对应系统设置键存在，则覆盖 config.yaml/env 的值 - 否则回退到 config.yaml/env 的值

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `config.OIDCConnectConfig`
- `error`

### `func (s *SettingService) GetStreamTimeoutSettings(ctx context.Context) (*StreamTimeoutSettings, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3691)
- 作用: GetStreamTimeoutSettings 获取流超时处理配置
- 源码注释: GetStreamTimeoutSettings 获取流超时处理配置

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*StreamTimeoutSettings`
- `error`

### `func (s *SettingService) IsUngroupedKeySchedulingAllowed(ctx context.Context) bool`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3740)
- 作用: IsUngroupedKeySchedulingAllowed 查询是否允许未分组 Key 调度
- 源码注释: IsUngroupedKeySchedulingAllowed 查询是否允许未分组 Key 调度

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *SettingService) GetClaudeCodeVersionBounds(ctx context.Context) (min, max string)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3752)
- 作用: GetClaudeCodeVersionBounds 获取 Claude Code 版本号上下限要求 使用进程内 atomic.Value 缓存，60 秒 TTL，热路径零锁开销 singleflight 防止缓存过期时 thundering herd 返回空字符串表示不做对应方向的版本检查
- 源码注释: GetClaudeCodeVersionBounds 获取 Claude Code 版本号上下限要求 使用进程内 atomic.Value 缓存，60 秒 TTL，热路径零锁开销 singleflight 防止缓存过期时 thundering herd 返回空字符串表示不做对应方向的版本检查

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `min string`
- `max string`

### `func (s *SettingService) GetRectifierSettings(ctx context.Context) (*RectifierSettings, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3806)
- 作用: GetRectifierSettings 获取请求整流器配置
- 源码注释: GetRectifierSettings 获取请求整流器配置

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*RectifierSettings`
- `error`

### `func (s *SettingService) SetRectifierSettings(ctx context.Context, settings *RectifierSettings) error`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3827)
- 作用: SetRectifierSettings 设置请求整流器配置
- 源码注释: SetRectifierSettings 设置请求整流器配置

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `settings` (`*RectifierSettings`): 参数 `settings`，类型 `*RectifierSettings`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SettingService) IsSignatureRectifierEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3841)
- 作用: IsSignatureRectifierEnabled 判断签名整流是否启用（总开关 && 签名子开关）
- 源码注释: IsSignatureRectifierEnabled 判断签名整流是否启用（总开关 && 签名子开关）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *SettingService) IsBudgetRectifierEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3850)
- 作用: IsBudgetRectifierEnabled 判断 Budget 整流是否启用（总开关 && Budget 子开关）
- 源码注释: IsBudgetRectifierEnabled 判断 Budget 整流是否启用（总开关 && Budget 子开关）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *SettingService) GetBetaPolicySettings(ctx context.Context) (*BetaPolicySettings, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3859)
- 作用: GetBetaPolicySettings 获取 Beta 策略配置
- 源码注释: GetBetaPolicySettings 获取 Beta 策略配置

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*BetaPolicySettings`
- `error`

### `func (s *SettingService) SetBetaPolicySettings(ctx context.Context, settings *BetaPolicySettings) error`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3880)
- 作用: SetBetaPolicySettings 设置 Beta 策略配置
- 源码注释: SetBetaPolicySettings 设置 Beta 策略配置

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `settings` (`*BetaPolicySettings`): 参数 `settings`，类型 `*BetaPolicySettings`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SettingService) GetOpenAIFastPolicySettings(ctx context.Context) (*OpenAIFastPolicySettings, error)`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3925)
- 作用: GetOpenAIFastPolicySettings 获取 OpenAI fast 策略配置
- 源码注释: GetOpenAIFastPolicySettings 获取 OpenAI fast 策略配置

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*OpenAIFastPolicySettings`
- `error`

### `func (s *SettingService) SetOpenAIFastPolicySettings(ctx context.Context, settings *OpenAIFastPolicySettings) error`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:3952)
- 作用: SetOpenAIFastPolicySettings 设置 OpenAI fast 策略配置
- 源码注释: SetOpenAIFastPolicySettings 设置 OpenAI fast 策略配置

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `settings` (`*OpenAIFastPolicySettings`): 参数 `settings`，类型 `*OpenAIFastPolicySettings`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SettingService) SetStreamTimeoutSettings(ctx context.Context, settings *StreamTimeoutSettings) error`

- 定义位置: [backend/internal/service/setting_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/setting_service.go:4003)
- 作用: SetStreamTimeoutSettings 设置流超时处理配置
- 源码注释: SetStreamTimeoutSettings 设置流超时处理配置

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `settings` (`*StreamTimeoutSettings`): 参数 `settings`，类型 `*StreamTimeoutSettings`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *SettingService) GetWebSearchEmulationConfig(ctx context.Context) (*WebSearchEmulationConfig, error)`

- 定义位置: [backend/internal/service/websearch_config.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/websearch_config.go:85)
- 作用: GetWebSearchEmulationConfig returns the configuration with in-process cache + singleflight.
- 源码注释: GetWebSearchEmulationConfig returns the configuration with in-process cache + singleflight.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*WebSearchEmulationConfig`
- `error`

### `func (s *SettingService) loadWebSearchConfigFromDB() (*WebSearchEmulationConfig, error)`

- 定义位置: [backend/internal/service/websearch_config.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/websearch_config.go:103)
- 作用: `SettingService` 的内部方法 `loadWebSearchConfigFromDB`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `*WebSearchEmulationConfig`
- `error`

### `func (s *SettingService) SaveWebSearchEmulationConfig(ctx context.Context, cfg *WebSearchEmulationConfig) error`

- 定义位置: [backend/internal/service/websearch_config.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/websearch_config.go:137)
- 作用: SaveWebSearchEmulationConfig validates and persists the configuration. Empty API keys in the input are preserved from the existing config.
- 源码注释: SaveWebSearchEmulationConfig validates and persists the configuration. Empty API keys in the input are preserved from the existing config.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cfg` (`*WebSearchEmulationConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `error`

### `func (s *SettingService) mergeExistingAPIKeys(ctx context.Context, cfg *WebSearchEmulationConfig)`

- 定义位置: [backend/internal/service/websearch_config.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/websearch_config.go:173)
- 作用: mergeExistingAPIKeys preserves API keys from the current config when incoming value is empty.
- 源码注释: mergeExistingAPIKeys preserves API keys from the current config when incoming value is empty.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cfg` (`*WebSearchEmulationConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- 无返回值。

### `func (s *SettingService) getWebSearchEmulationConfigRaw(ctx context.Context) (*WebSearchEmulationConfig, error)`

- 定义位置: [backend/internal/service/websearch_config.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/websearch_config.go:193)
- 作用: `SettingService` 的内部方法 `getWebSearchEmulationConfigRaw`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*WebSearchEmulationConfig`
- `error`

### `func (s *SettingService) IsWebSearchEmulationEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/websearch_config.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/websearch_config.go:202)
- 作用: IsWebSearchEmulationEnabled is a quick check for whether the global switch is on.
- 源码注释: IsWebSearchEmulationEnabled is a quick check for whether the global switch is on.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *SettingService) SetWebSearchManagerBuilder(ctx context.Context, builder WebSearchManagerBuilder)`

- 定义位置: [backend/internal/service/websearch_config.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/websearch_config.go:213)
- 作用: SetWebSearchManagerBuilder injects a callback that creates and wires a websearch.Manager. The infra layer (main/wire) provides this builder, keeping redis out of the service layer. Triggers initial build.
- 源码注释: SetWebSearchManagerBuilder injects a callback that creates and wires a websearch.Manager. The infra layer (main/wire) provides this builder, keeping redis out of the service layer. Triggers initial build.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `builder` (`WebSearchManagerBuilder`): 参数 `builder`，类型 `WebSearchManagerBuilder`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *SettingService) rebuildWebSearchManager(ctx context.Context)`

- 定义位置: [backend/internal/service/websearch_config.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/websearch_config.go:219)
- 作用: rebuildWebSearchManager reads the current config, resolves proxy URLs, and invokes the builder.
- 源码注释: rebuildWebSearchManager reads the current config, resolves proxy URLs, and invokes the builder.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- 无返回值。

### `func (s *SettingService) resolveProviderProxyURLs(ctx context.Context, cfg *WebSearchEmulationConfig) map[int64]string`

- 定义位置: [backend/internal/service/websearch_config.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/websearch_config.go:233)
- 作用: resolveProviderProxyURLs collects proxy IDs from providers and resolves them to URLs.
- 源码注释: resolveProviderProxyURLs collects proxy IDs from providers and resolves them to URLs.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cfg` (`*WebSearchEmulationConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `map[int64]string`

