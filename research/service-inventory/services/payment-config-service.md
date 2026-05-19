# PaymentConfigService

- 定义位置: [backend/internal/service/payment_config_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_service.go:175)
- 作用: PaymentConfigService manages payment configuration and CRUD for provider instances, channels, and subscription plans.
- 源码注释: PaymentConfigService manages payment configuration and CRUD for provider instances, channels, and subscription plans.
- 方法数量: 36

## 相关构造/Provider 函数

### `func NewPaymentConfigService(entClient *dbent.Client, settingRepo SettingRepository, encryptionKey []byte) *PaymentConfigService`

- 定义位置: [backend/internal/service/payment_config_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_service.go:182)
- 作用: NewPaymentConfigService creates a new PaymentConfigService.

参数:
- `entClient` (`*dbent.Client`): 参数 `entClient`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `encryptionKey` (`[]byte`): 字节数据 `encryptionKey`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `*PaymentConfigService`

### `func ProvidePaymentConfigService(entClient *dbent.Client, settingRepo SettingRepository, key payment.EncryptionKey) *PaymentConfigService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:527)
- 作用: ProvidePaymentConfigService wraps NewPaymentConfigService to accept the named payment.EncryptionKey type instead of raw []byte, avoiding Wire ambiguity.

参数:
- `entClient` (`*dbent.Client`): 参数 `entClient`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `key` (`payment.EncryptionKey`): 键名、缓存 key 或映射键。
返回值:
- `*PaymentConfigService`

## 方法清单

### `func (s *PaymentConfigService) GetAvailableMethodLimits(ctx context.Context) (*MethodLimitsResponse, error)`

- 定义位置: [backend/internal/service/payment_config_limits.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_limits.go:17)
- 作用: GetAvailableMethodLimits collects all payment types from enabled provider instances and returns limits for each, plus the global widest range. Stripe sub-types (card, link) are aggregated under "stripe".
- 源码注释: GetAvailableMethodLimits collects all payment types from enabled provider instances and returns limits for each, plus the global widest range. Stripe sub-types (card, link) are aggregated under "stripe".

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*MethodLimitsResponse`
- `error`

### `func (s *PaymentConfigService) pcApplyEnabledVisibleMethodInstances(ctx context.Context, typeInstances map[string][]*dbent.PaymentProviderInstance, instances []*dbent.PaymentProviderInstance) map[string][]*dbent.PaymentProviderInstance`

- 定义位置: [backend/internal/service/payment_config_limits.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_limits.go:41)
- 作用: `PaymentConfigService` 的内部方法 `pcApplyEnabledVisibleMethodInstances`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `typeInstances` (`map[string][]*dbent.PaymentProviderInstance`): 参数 `typeInstances`，类型 `map[string][]*dbent.PaymentProviderInstance`，具体语义需要结合调用上下文。
- `instances` (`[]*dbent.PaymentProviderInstance`): 参数 `instances`，类型 `[]*dbent.PaymentProviderInstance`，具体语义需要结合调用上下文。
返回值:
- `map[string][]*dbent.PaymentProviderInstance`

### `func (s *PaymentConfigService) GetMethodLimits(ctx context.Context, types []string) ([]MethodLimits, error)`

- 定义位置: [backend/internal/service/payment_config_limits.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_limits.go:77)
- 作用: GetMethodLimits returns per-payment-type limits from enabled provider instances.
- 源码注释: GetMethodLimits returns per-payment-type limits from enabled provider instances.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `types` (`[]string`): 参数 `types`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `[]MethodLimits`
- `error`

### `func (s *PaymentConfigService) ValidateMethodCurrencyConsistency(ctx context.Context, paymentType string) (string, error)`

- 定义位置: [backend/internal/service/payment_config_limits.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_limits.go:102)
- 作用: 校验 `MethodCurrencyConsistency` 输入、配置或状态是否合法。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `paymentType` (`string`): 参数 `paymentType`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func (s *PaymentConfigService) pcAggregateMethodCurrency(instances []*dbent.PaymentProviderInstance) (string, bool)`

- 定义位置: [backend/internal/service/payment_config_limits.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_limits.go:131)
- 作用: `PaymentConfigService` 的内部方法 `pcAggregateMethodCurrency`，用于处理该服务职责范围内的子流程。

参数:
- `instances` (`[]*dbent.PaymentProviderInstance`): 参数 `instances`，类型 `[]*dbent.PaymentProviderInstance`，具体语义需要结合调用上下文。
返回值:
- `string`
- `bool`

### `func (s *PaymentConfigService) pcInstancePaymentCurrency(inst *dbent.PaymentProviderInstance) string`

- 定义位置: [backend/internal/service/payment_config_limits.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_limits.go:152)
- 作用: `PaymentConfigService` 的内部方法 `pcInstancePaymentCurrency`，用于处理该服务职责范围内的子流程。

参数:
- `inst` (`*dbent.PaymentProviderInstance`): 参数 `inst`，类型 `*dbent.PaymentProviderInstance`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (s *PaymentConfigService) GetGroupPlatformMap(ctx context.Context, plans []*dbent.SubscriptionPlan) map[int64]string`

- 定义位置: [backend/internal/service/payment_config_plans.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_plans.go:74)
- 作用: GetGroupPlatformMap returns a map of group_id → platform for the given plans.
- 源码注释: GetGroupPlatformMap returns a map of group_id → platform for the given plans.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `plans` (`[]*dbent.SubscriptionPlan`): 参数 `plans`，类型 `[]*dbent.SubscriptionPlan`，具体语义需要结合调用上下文。
返回值:
- `map[int64]string`

### `func (s *PaymentConfigService) GetGroupInfoMap(ctx context.Context, plans []*dbent.SubscriptionPlan) map[int64]PlanGroupInfo`

- 定义位置: [backend/internal/service/payment_config_plans.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_plans.go:84)
- 作用: GetGroupInfoMap returns a map of group_id → PlanGroupInfo for the given plans.
- 源码注释: GetGroupInfoMap returns a map of group_id → PlanGroupInfo for the given plans.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `plans` (`[]*dbent.SubscriptionPlan`): 参数 `plans`，类型 `[]*dbent.SubscriptionPlan`，具体语义需要结合调用上下文。
返回值:
- `map[int64]PlanGroupInfo`

### `func (s *PaymentConfigService) ListPlans(ctx context.Context) ([]*dbent.SubscriptionPlan, error)`

- 定义位置: [backend/internal/service/payment_config_plans.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_plans.go:115)
- 作用: 列出 `Plans` 相关结果集合。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]*dbent.SubscriptionPlan`
- `error`

### `func (s *PaymentConfigService) ListPlansForSale(ctx context.Context) ([]*dbent.SubscriptionPlan, error)`

- 定义位置: [backend/internal/service/payment_config_plans.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_plans.go:119)
- 作用: 列出 `PlansForSale` 相关结果集合。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]*dbent.SubscriptionPlan`
- `error`

### `func (s *PaymentConfigService) CreatePlan(ctx context.Context, req CreatePlanRequest) (*dbent.SubscriptionPlan, error)`

- 定义位置: [backend/internal/service/payment_config_plans.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_plans.go:123)
- 作用: 创建 `Plan` 相关数据或流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`CreatePlanRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*dbent.SubscriptionPlan`
- `error`

### `func (s *PaymentConfigService) UpdatePlan(ctx context.Context, id int64, req UpdatePlanRequest) (*dbent.SubscriptionPlan, error)`

- 定义位置: [backend/internal/service/payment_config_plans.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_plans.go:141)
- 作用: UpdatePlan updates a subscription plan by ID (patch semantics). NOTE: This function exceeds 30 lines due to per-field nil-check patch update boilerplate plus a validation guard for non-nil fields.
- 源码注释: UpdatePlan updates a subscription plan by ID (patch semantics). NOTE: This function exceeds 30 lines due to per-field nil-check patch update boilerplate plus a validation guard for non-nil fields.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `req` (`UpdatePlanRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*dbent.SubscriptionPlan`
- `error`

### `func (s *PaymentConfigService) DeletePlan(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/payment_config_plans.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_plans.go:182)
- 作用: 删除 `Plan` 相关数据或缓存。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *PaymentConfigService) GetPlan(ctx context.Context, id int64) (*dbent.SubscriptionPlan, error)`

- 定义位置: [backend/internal/service/payment_config_plans.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_plans.go:195)
- 作用: GetPlan returns a subscription plan by ID.
- 源码注释: GetPlan returns a subscription plan by ID.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*dbent.SubscriptionPlan`
- `error`

### `func (s *PaymentConfigService) validateProviderConfig(providerKey string, config map[string]string) error`

- 定义位置: [backend/internal/service/payment_config_providers.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_providers.go:26)
- 作用: validateProviderConfig runs the provider's constructor to surface config-level errors at save time (e.g. wxpay missing certSerial), instead of only failing when an order is created. Returns the structured ApplicationError from the constructor so the frontend i18n layer can localize it. Only validates enabled instances — a disabled instance may be a half-filled draft the admin will complete later.
- 源码注释: validateProviderConfig runs the provider's constructor to surface config-level errors at save time (e.g. wxpay missing certSerial), instead of only failing when an order is created. Returns the structured ApplicationError from the constructor so the frontend i18n layer can localize it. Only validates enabled instances — a disabled instance may be a half-filled draft the admin will complete later.

参数:
- `providerKey` (`string`): 参数 `providerKey`，类型 `string`，具体语义需要结合调用上下文。
- `config` (`map[string]string`): 参数 `config`，类型 `map[string]string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *PaymentConfigService) ListProviderInstances(ctx context.Context) ([]*dbent.PaymentProviderInstance, error)`

- 定义位置: [backend/internal/service/payment_config_providers.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_providers.go:33)
- 作用: 列出 `ProviderInstances` 相关结果集合。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]*dbent.PaymentProviderInstance`
- `error`

### `func (s *PaymentConfigService) ListProviderInstancesWithConfig(ctx context.Context) ([]ProviderInstanceResponse, error)`

- 定义位置: [backend/internal/service/payment_config_providers.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_providers.go:53)
- 作用: ListProviderInstancesWithConfig returns provider instances with decrypted config.
- 源码注释: ListProviderInstancesWithConfig returns provider instances with decrypted config.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]ProviderInstanceResponse`
- `error`

### `func (s *PaymentConfigService) decryptAndMaskConfig(providerKey, encrypted string) (map[string]string, error)`

- 定义位置: [backend/internal/service/payment_config_providers.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_providers.go:80)
- 作用: decryptAndMaskConfig returns the stored config with sensitive fields omitted. Admin UIs display masked placeholders for these; the raw values never leave the server. Callers that need the full config (e.g. payment runtime) must use decryptConfig directly.
- 源码注释: decryptAndMaskConfig returns the stored config with sensitive fields omitted. Admin UIs display masked placeholders for these; the raw values never leave the server. Callers that need the full config (e.g. payment runtime) must use decryptConfig directly.

参数:
- `providerKey` (`string`): 参数 `providerKey`，类型 `string`，具体语义需要结合调用上下文。
- `encrypted` (`string`): 参数 `encrypted`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `map[string]string`
- `error`

### `func (s *PaymentConfigService) countPendingOrders(ctx context.Context, providerInstanceID int64) (int, error)`

- 定义位置: [backend/internal/service/payment_config_providers.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_providers.go:163)
- 作用: `PaymentConfigService` 的内部方法 `countPendingOrders`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `providerInstanceID` (`int64`): `providerInstanceID` 对应的业务 ID。
返回值:
- `int`
- `error`

### `func (s *PaymentConfigService) countPendingOrdersByPlan(ctx context.Context, planID int64) (int, error)`

- 定义位置: [backend/internal/service/payment_config_providers.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_providers.go:171)
- 作用: `PaymentConfigService` 的内部方法 `countPendingOrdersByPlan`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `planID` (`int64`): 订阅套餐 ID。
返回值:
- `int`
- `error`

### `func (s *PaymentConfigService) CreateProviderInstance(ctx context.Context, req CreateProviderInstanceRequest) (*dbent.PaymentProviderInstance, error)`

- 定义位置: [backend/internal/service/payment_config_providers.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_providers.go:183)
- 作用: 创建 `ProviderInstance` 相关数据或流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`CreateProviderInstanceRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*dbent.PaymentProviderInstance`
- `error`

### `func (s *PaymentConfigService) UpdateProviderInstance(ctx context.Context, id int64, req UpdateProviderInstanceRequest) (*dbent.PaymentProviderInstance, error)`

- 定义位置: [backend/internal/service/payment_config_providers.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_providers.go:223)
- 作用: UpdateProviderInstance updates a provider instance by ID (patch semantics). NOTE: This function exceeds 30 lines due to per-field nil-check patch update boilerplate and pending-order safety checks.
- 源码注释: UpdateProviderInstance updates a provider instance by ID (patch semantics). NOTE: This function exceeds 30 lines due to per-field nil-check patch update boilerplate and pending-order safety checks.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `req` (`UpdateProviderInstanceRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*dbent.PaymentProviderInstance`
- `error`

### `func (s *PaymentConfigService) GetUserRefundEligibleInstanceIDs(ctx context.Context) ([]string, error)`

- 定义位置: [backend/internal/service/payment_config_providers.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_providers.go:381)
- 作用: GetUserRefundEligibleInstanceIDs returns provider instance IDs that allow user refund.
- 源码注释: GetUserRefundEligibleInstanceIDs returns provider instance IDs that allow user refund.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]string`
- `error`

### `func (s *PaymentConfigService) mergeConfig(ctx context.Context, id int64, newConfig map[string]string) (map[string]string, error)`

- 定义位置: [backend/internal/service/payment_config_providers.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_providers.go:397)
- 作用: `PaymentConfigService` 的内部方法 `mergeConfig`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `newConfig` (`map[string]string`): 参数 `newConfig`，类型 `map[string]string`，具体语义需要结合调用上下文。
返回值:
- `map[string]string`
- `error`

### `func (s *PaymentConfigService) decryptConfig(stored string) (map[string]string, error)`

- 定义位置: [backend/internal/service/payment_config_providers.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_providers.go:429)
- 作用: decryptConfig parses a stored provider config. New records are plaintext JSON; legacy records are AES-256-GCM ciphertext ("iv:authTag:ciphertext"). Values that cannot be parsed as either — including legacy ciphertext with no/invalid TOTP_ENCRYPTION_KEY — are treated as empty, letting the admin re-enter the config via the UI to complete the migration. TODO(deprecated-legacy-ciphertext): The AES fallback branch is a transitional shim for pre-plaintext records. Remove it (and the encryptionKey field) after a few releases once all live deployments have re-saved their provider configs.
- 源码注释: decryptConfig parses a stored provider config. New records are plaintext JSON; legacy records are AES-256-GCM ciphertext ("iv:authTag:ciphertext"). Values that cannot be parsed as either — including legacy ciphertext with no/invalid TOTP_ENCRYPTION_KEY — are treated as empty, letting the admin re-enter the config via the UI to complete the migration. TODO(deprecated-legacy-ciphertext): The AES fallback branch is a transitional shim for pre-plaintext records. Remove it (and the encryptionKey field) after a few releases once all live deployments have re-saved their provider configs.

参数:
- `stored` (`string`): 参数 `stored`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `map[string]string`
- `error`

### `func (s *PaymentConfigService) DeleteProviderInstance(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/payment_config_providers.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_providers.go:451)
- 作用: 删除 `ProviderInstance` 相关数据或缓存。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *PaymentConfigService) encryptConfig(cfg map[string]string) (string, error)`

- 定义位置: [backend/internal/service/payment_config_providers.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_providers.go:466)
- 作用: encryptConfig serialises a provider config for storage. New records are written as plaintext JSON; the historical AES-GCM wrapping has been dropped but decryptConfig still accepts old ciphertext during migration.
- 源码注释: encryptConfig serialises a provider config for storage. New records are written as plaintext JSON; the historical AES-GCM wrapping has been dropped but decryptConfig still accepts old ciphertext during migration.

参数:
- `cfg` (`map[string]string`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `string`
- `error`

### `func (s *PaymentConfigService) IsPaymentEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/payment_config_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_service.go:187)
- 作用: IsPaymentEnabled returns whether the payment system is enabled.
- 源码注释: IsPaymentEnabled returns whether the payment system is enabled.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *PaymentConfigService) GetPaymentConfig(ctx context.Context) (*PaymentConfig, error)`

- 定义位置: [backend/internal/service/payment_config_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_service.go:196)
- 作用: GetPaymentConfig returns the full payment configuration.
- 源码注释: GetPaymentConfig returns the full payment configuration.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*PaymentConfig`
- `error`

### `func (s *PaymentConfigService) parsePaymentConfig(vals map[string]string) *PaymentConfig`

- 定义位置: [backend/internal/service/payment_config_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_service.go:218)
- 作用: `PaymentConfigService` 的内部方法 `parsePaymentConfig`，用于处理该服务职责范围内的子流程。

参数:
- `vals` (`map[string]string`): 参数 `vals`，类型 `map[string]string`，具体语义需要结合调用上下文。
返回值:
- `*PaymentConfig`

### `func (s *PaymentConfigService) getStripePublishableKey(ctx context.Context) string`

- 定义位置: [backend/internal/service/payment_config_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_service.go:258)
- 作用: getStripePublishableKey finds the publishable key from the first enabled Stripe provider instance.
- 源码注释: getStripePublishableKey finds the publishable key from the first enabled Stripe provider instance.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `string`

### `func (s *PaymentConfigService) UpdatePaymentConfig(ctx context.Context, req UpdatePaymentConfigRequest) error`

- 定义位置: [backend/internal/service/payment_config_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_config_service.go:281)
- 作用: UpdatePaymentConfig updates the payment configuration settings. NOTE: This function exceeds 30 lines because each field requires an independent nil-check before serialisation — this is inherent to patch-style update patterns and cannot be meaningfully decomposed without introducing unnecessary abstraction.
- 源码注释: UpdatePaymentConfig updates the payment configuration settings. NOTE: This function exceeds 30 lines because each field requires an independent nil-check before serialisation — this is inherent to patch-style update patterns and cannot be meaningfully decomposed without introducing unnecessary abstraction.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`UpdatePaymentConfigRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `error`

### `func (s *PaymentConfigService) validateVisibleMethodEnablementConflicts(ctx context.Context, excludeID int64, providerKey string, supportedTypes string, enabled bool) error`

- 定义位置: [backend/internal/service/payment_visible_method_instances.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_visible_method_instances.go:134)
- 作用: `PaymentConfigService` 的内部方法 `validateVisibleMethodEnablementConflicts`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `excludeID` (`int64`): `excludeID` 对应的业务 ID。
- `providerKey` (`string`): 参数 `providerKey`，类型 `string`，具体语义需要结合调用上下文。
- `supportedTypes` (`string`): 参数 `supportedTypes`，类型 `string`，具体语义需要结合调用上下文。
- `enabled` (`bool`): 布尔控制参数 `enabled`，用于开关或条件判断。
返回值:
- `error`

### `func (s *PaymentConfigService) resolveVisibleMethodSourceProviderKey(ctx context.Context, method string) (string, error)`

- 定义位置: [backend/internal/service/payment_visible_method_instances.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_visible_method_instances.go:148)
- 作用: `PaymentConfigService` 的内部方法 `resolveVisibleMethodSourceProviderKey`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `method` (`string`): 参数 `method`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func (s *PaymentConfigService) resolveVisibleMethodProviderKey(ctx context.Context, method string, matching []*dbent.PaymentProviderInstance) (string, error)`

- 定义位置: [backend/internal/service/payment_visible_method_instances.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_visible_method_instances.go:180)
- 作用: `PaymentConfigService` 的内部方法 `resolveVisibleMethodProviderKey`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `method` (`string`): 参数 `method`，类型 `string`，具体语义需要结合调用上下文。
- `matching` (`[]*dbent.PaymentProviderInstance`): 参数 `matching`，类型 `[]*dbent.PaymentProviderInstance`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func (s *PaymentConfigService) resolveEnabledVisibleMethodInstance(ctx context.Context, method string) (*dbent.PaymentProviderInstance, error)`

- 定义位置: [backend/internal/service/payment_visible_method_instances.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_visible_method_instances.go:209)
- 作用: `PaymentConfigService` 的内部方法 `resolveEnabledVisibleMethodInstance`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `method` (`string`): 参数 `method`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*dbent.PaymentProviderInstance`
- `error`

