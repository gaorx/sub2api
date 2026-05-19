# PaymentService

- 定义位置: [backend/internal/service/payment_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_service.go:176)
- 作用: 处理 `Payment` 相关业务逻辑的服务。
- 方法数量: 76

## 相关构造/Provider 函数

### `func NewPaymentService(entClient *dbent.Client, registry *payment.Registry, loadBalancer payment.LoadBalancer, redeemService *RedeemService, subscriptionSvc *SubscriptionService, configService *PaymentConfigService, userRepo UserRepository, groupRepo GroupRepository, affiliateService *AffiliateService) *PaymentService`

- 定义位置: [backend/internal/service/payment_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_service.go:191)
- 作用: 构造 `PaymentService` 实例。

参数:
- `entClient` (`*dbent.Client`): 参数 `entClient`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
- `registry` (`*payment.Registry`): 参数 `registry`，类型 `*payment.Registry`，具体语义需要结合调用上下文。
- `loadBalancer` (`payment.LoadBalancer`): 参数 `loadBalancer`，类型 `payment.LoadBalancer`，具体语义需要结合调用上下文。
- `redeemService` (`*RedeemService`): 参数 `redeemService`，类型 `*RedeemService`，具体语义需要结合调用上下文。
- `subscriptionSvc` (`*SubscriptionService`): 参数 `subscriptionSvc`，类型 `*SubscriptionService`，具体语义需要结合调用上下文。
- `configService` (`*PaymentConfigService`): 参数 `configService`，类型 `*PaymentConfigService`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
- `affiliateService` (`*AffiliateService`): 参数 `affiliateService`，类型 `*AffiliateService`，具体语义需要结合调用上下文。
返回值:
- `*PaymentService`

## 方法清单

### `func (s *PaymentService) HandlePaymentNotification(ctx context.Context, n *payment.PaymentNotification, pk string) error`

- 定义位置: [backend/internal/service/payment_fulfillment.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_fulfillment.go:31)
- 作用: 处理 `PaymentNotification` 相关流程或响应。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `n` (`*payment.PaymentNotification`): 参数 `n`，类型 `*payment.PaymentNotification`，具体语义需要结合调用上下文。
- `pk` (`string`): 参数 `pk`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *PaymentService) confirmPayment(ctx context.Context, oid int64, tradeNo string, paid float64, pk string, metadata map[string]string) error`

- 定义位置: [backend/internal/service/payment_fulfillment.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_fulfillment.go:70)
- 作用: `PaymentService` 的内部方法 `confirmPayment`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `oid` (`int64`): 支付订单 ID。
- `tradeNo` (`string`): 参数 `tradeNo`，类型 `string`，具体语义需要结合调用上下文。
- `paid` (`float64`): 参数 `paid`，类型 `float64`，具体语义需要结合调用上下文。
- `pk` (`string`): 参数 `pk`，类型 `string`，具体语义需要结合调用上下文。
- `metadata` (`map[string]string`): 元数据映射。
返回值:
- `error`

### `func (s *PaymentService) toPaid(ctx context.Context, o *dbent.PaymentOrder, tradeNo string, paid float64, pk string) error`

- 定义位置: [backend/internal/service/payment_fulfillment.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_fulfillment.go:142)
- 作用: `PaymentService` 的内部方法 `toPaid`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `o` (`*dbent.PaymentOrder`): 参数 `o`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
- `tradeNo` (`string`): 参数 `tradeNo`，类型 `string`，具体语义需要结合调用上下文。
- `paid` (`float64`): 参数 `paid`，类型 `float64`，具体语义需要结合调用上下文。
- `pk` (`string`): 参数 `pk`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *PaymentService) alreadyProcessed(ctx context.Context, o *dbent.PaymentOrder) error`

- 定义位置: [backend/internal/service/payment_fulfillment.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_fulfillment.go:181)
- 作用: `PaymentService` 的内部方法 `alreadyProcessed`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `o` (`*dbent.PaymentOrder`): 参数 `o`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *PaymentService) executeFulfillment(ctx context.Context, oid int64) error`

- 定义位置: [backend/internal/service/payment_fulfillment.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_fulfillment.go:210)
- 作用: `PaymentService` 的内部方法 `executeFulfillment`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `oid` (`int64`): 支付订单 ID。
返回值:
- `error`

### `func (s *PaymentService) ExecuteBalanceFulfillment(ctx context.Context, oid int64) error`

- 定义位置: [backend/internal/service/payment_fulfillment.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_fulfillment.go:221)
- 作用: `PaymentService` 的内部方法 `ExecuteBalanceFulfillment`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `oid` (`int64`): 支付订单 ID。
返回值:
- `error`

### `func (s *PaymentService) doBalance(ctx context.Context, o *dbent.PaymentOrder) error`

- 定义位置: [backend/internal/service/payment_fulfillment.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_fulfillment.go:273)
- 作用: `PaymentService` 的内部方法 `doBalance`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `o` (`*dbent.PaymentOrder`): 参数 `o`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *PaymentService) markCompleted(ctx context.Context, o *dbent.PaymentOrder, auditAction string) error`

- 定义位置: [backend/internal/service/payment_fulfillment.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_fulfillment.go:302)
- 作用: `PaymentService` 的内部方法 `markCompleted`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `o` (`*dbent.PaymentOrder`): 参数 `o`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
- `auditAction` (`string`): 参数 `auditAction`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *PaymentService) ExecuteSubscriptionFulfillment(ctx context.Context, oid int64) error`

- 定义位置: [backend/internal/service/payment_fulfillment.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_fulfillment.go:316)
- 作用: `PaymentService` 的内部方法 `ExecuteSubscriptionFulfillment`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `oid` (`int64`): 支付订单 ID。
返回值:
- `error`

### `func (s *PaymentService) doSub(ctx context.Context, o *dbent.PaymentOrder) error`

- 定义位置: [backend/internal/service/payment_fulfillment.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_fulfillment.go:347)
- 作用: `PaymentService` 的内部方法 `doSub`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `o` (`*dbent.PaymentOrder`): 参数 `o`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *PaymentService) hasAuditLog(ctx context.Context, orderID int64, action string) bool`

- 定义位置: [backend/internal/service/payment_fulfillment.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_fulfillment.go:368)
- 作用: `PaymentService` 的内部方法 `hasAuditLog`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `orderID` (`int64`): 支付订单 ID。
- `action` (`string`): 参数 `action`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *PaymentService) applyAffiliateRebateForOrder(ctx context.Context, o *dbent.PaymentOrder) error`

- 定义位置: [backend/internal/service/payment_fulfillment.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_fulfillment.go:376)
- 作用: `PaymentService` 的内部方法 `applyAffiliateRebateForOrder`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `o` (`*dbent.PaymentOrder`): 参数 `o`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *PaymentService) tryClaimAffiliateRebateAudit(ctx context.Context, client *dbent.Client, orderID int64, baseAmount float64) (bool, error)`

- 定义位置: [backend/internal/service/payment_fulfillment.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_fulfillment.go:452)
- 作用: `PaymentService` 的内部方法 `tryClaimAffiliateRebateAudit`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `client` (`*dbent.Client`): 参数 `client`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
- `orderID` (`int64`): 支付订单 ID。
- `baseAmount` (`float64`): 参数 `baseAmount`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `bool`
- `error`

### `func (s *PaymentService) updateClaimedAffiliateRebateAudit(ctx context.Context, client *dbent.Client, orderID int64, action string, detail map[string]any) error`

- 定义位置: [backend/internal/service/payment_fulfillment.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_fulfillment.go:489)
- 作用: `PaymentService` 的内部方法 `updateClaimedAffiliateRebateAudit`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `client` (`*dbent.Client`): 参数 `client`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
- `orderID` (`int64`): 支付订单 ID。
- `action` (`string`): 参数 `action`，类型 `string`，具体语义需要结合调用上下文。
- `detail` (`map[string]any`): 参数 `detail`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *PaymentService) markFailed(ctx context.Context, oid int64, cause error)`

- 定义位置: [backend/internal/service/payment_fulfillment.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_fulfillment.go:513)
- 作用: `PaymentService` 的内部方法 `markFailed`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `oid` (`int64`): 支付订单 ID。
- `cause` (`error`): 参数 `cause`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *PaymentService) RetryFulfillment(ctx context.Context, oid int64) error`

- 定义位置: [backend/internal/service/payment_fulfillment.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_fulfillment.go:529)
- 作用: `PaymentService` 的内部方法 `RetryFulfillment`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `oid` (`int64`): 支付订单 ID。
返回值:
- `error`

### `func (s *PaymentService) CreateOrder(ctx context.Context, req CreateOrderRequest) (*CreateOrderResponse, error)`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:23)
- 作用: 创建 `Order` 相关数据或流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`CreateOrderRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*CreateOrderResponse`
- `error`

### `func (s *PaymentService) validateOrderInput(ctx context.Context, req CreateOrderRequest, cfg *PaymentConfig) (*dbent.SubscriptionPlan, error)`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:112)
- 作用: `PaymentService` 的内部方法 `validateOrderInput`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`CreateOrderRequest`): 请求参数对象，聚合当前操作所需的输入字段。
- `cfg` (`*PaymentConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*dbent.SubscriptionPlan`
- `error`

### `func (s *PaymentService) validateSubOrder(ctx context.Context, req CreateOrderRequest) (*dbent.SubscriptionPlan, error)`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:129)
- 作用: `PaymentService` 的内部方法 `validateSubOrder`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`CreateOrderRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `*dbent.SubscriptionPlan`
- `error`

### `func (s *PaymentService) createOrderInTx(ctx context.Context, req CreateOrderRequest, user *User, plan *dbent.SubscriptionPlan, cfg *PaymentConfig, orderAmount, limitAmount, feeRate, payAmount float64, sel *payment.InstanceSelection) (*dbent.PaymentOrder, error)`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:147)
- 作用: `PaymentService` 的内部方法 `createOrderInTx`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`CreateOrderRequest`): 请求参数对象，聚合当前操作所需的输入字段。
- `user` (`*User`): 用户对象。
- `plan` (`*dbent.SubscriptionPlan`): 套餐对象。
- `cfg` (`*PaymentConfig`): 配置对象，提供当前流程所需的运行参数。
- `orderAmount` (`float64`): 参数 `orderAmount`，类型 `float64`，具体语义需要结合调用上下文。
- `limitAmount` (`float64`): 参数 `limitAmount`，类型 `float64`，具体语义需要结合调用上下文。
- `feeRate` (`float64`): 参数 `feeRate`，类型 `float64`，具体语义需要结合调用上下文。
- `payAmount` (`float64`): 参数 `payAmount`，类型 `float64`，具体语义需要结合调用上下文。
- `sel` (`*payment.InstanceSelection`): 参数 `sel`，类型 `*payment.InstanceSelection`，具体语义需要结合调用上下文。
返回值:
- `*dbent.PaymentOrder`
- `error`

### `func (s *PaymentService) allocateOutTradeNo(ctx context.Context, tx *dbent.Tx) (string, error)`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:222)
- 作用: `PaymentService` 的内部方法 `allocateOutTradeNo`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `tx` (`*dbent.Tx`): 参数 `tx`，类型 `*dbent.Tx`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func (s *PaymentService) checkPendingLimit(ctx context.Context, tx *dbent.Tx, userID int64, max int) error`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:237)
- 作用: `PaymentService` 的内部方法 `checkPendingLimit`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `tx` (`*dbent.Tx`): 参数 `tx`，类型 `*dbent.Tx`，具体语义需要结合调用上下文。
- `userID` (`int64`): 目标用户 ID。
- `max` (`int`): 参数 `max`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *PaymentService) checkDailyLimit(ctx context.Context, tx *dbent.Tx, userID int64, amount, limit float64) error`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:320)
- 作用: `PaymentService` 的内部方法 `checkDailyLimit`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `tx` (`*dbent.Tx`): 参数 `tx`，类型 `*dbent.Tx`，具体语义需要结合调用上下文。
- `userID` (`int64`): 目标用户 ID。
- `amount` (`float64`): 金额值。
- `limit` (`float64`): 参数 `limit`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *PaymentService) selectCreateOrderInstance(ctx context.Context, req CreateOrderRequest, cfg *PaymentConfig, payAmount float64) (*payment.InstanceSelection, error)`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:344)
- 作用: `PaymentService` 的内部方法 `selectCreateOrderInstance`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`CreateOrderRequest`): 请求参数对象，聚合当前操作所需的输入字段。
- `cfg` (`*PaymentConfig`): 配置对象，提供当前流程所需的运行参数。
- `payAmount` (`float64`): 参数 `payAmount`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `*payment.InstanceSelection`
- `error`

### `func (s *PaymentService) prepareCreateOrderSelectionContext(ctx context.Context, req CreateOrderRequest) (context.Context, error)`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:360)
- 作用: `PaymentService` 的内部方法 `prepareCreateOrderSelectionContext`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`CreateOrderRequest`): 请求参数对象，聚合当前操作所需的输入字段。
返回值:
- `context.Context`
- `error`

### `func (s *PaymentService) usesOfficialWxpayVisibleMethod(ctx context.Context) bool`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:381)
- 作用: `PaymentService` 的内部方法 `usesOfficialWxpayVisibleMethod`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *PaymentService) invokeProvider(ctx context.Context, order *dbent.PaymentOrder, req CreateOrderRequest, cfg *PaymentConfig, limitAmount float64, payAmountStr string, payAmount float64, plan *dbent.SubscriptionPlan, sel *payment.InstanceSelection) (*CreateOrderResponse, error)`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:395)
- 作用: `PaymentService` 的内部方法 `invokeProvider`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `order` (`*dbent.PaymentOrder`): 参数 `order`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
- `req` (`CreateOrderRequest`): 请求参数对象，聚合当前操作所需的输入字段。
- `cfg` (`*PaymentConfig`): 配置对象，提供当前流程所需的运行参数。
- `limitAmount` (`float64`): 参数 `limitAmount`，类型 `float64`，具体语义需要结合调用上下文。
- `payAmountStr` (`string`): 参数 `payAmountStr`，类型 `string`，具体语义需要结合调用上下文。
- `payAmount` (`float64`): 参数 `payAmount`，类型 `float64`，具体语义需要结合调用上下文。
- `plan` (`*dbent.SubscriptionPlan`): 套餐对象。
- `sel` (`*payment.InstanceSelection`): 参数 `sel`，类型 `*payment.InstanceSelection`，具体语义需要结合调用上下文。
返回值:
- `*CreateOrderResponse`
- `error`

### `func (s *PaymentService) buildPaymentSubject(plan *dbent.SubscriptionPlan, limitAmount float64, cfg *PaymentConfig, sel *payment.InstanceSelection) string`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:500)
- 作用: `PaymentService` 的内部方法 `buildPaymentSubject`，用于处理该服务职责范围内的子流程。

参数:
- `plan` (`*dbent.SubscriptionPlan`): 套餐对象。
- `limitAmount` (`float64`): 参数 `limitAmount`，类型 `float64`，具体语义需要结合调用上下文。
- `cfg` (`*PaymentConfig`): 配置对象，提供当前流程所需的运行参数。
- `sel` (`*payment.InstanceSelection`): 参数 `sel`，类型 `*payment.InstanceSelection`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (s *PaymentService) maybeBuildWeChatOAuthRequiredResponse(ctx context.Context, req CreateOrderRequest, amount, payAmount, feeRate float64) (*CreateOrderResponse, error)`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:520)
- 作用: 按条件选择性执行 `maybeBuildWeChatOAuthRequiredResponse`。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`CreateOrderRequest`): 请求参数对象，聚合当前操作所需的输入字段。
- `amount` (`float64`): 金额值。
- `payAmount` (`float64`): 参数 `payAmount`，类型 `float64`，具体语义需要结合调用上下文。
- `feeRate` (`float64`): 参数 `feeRate`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `*CreateOrderResponse`
- `error`

### `func (s *PaymentService) maybeBuildWeChatOAuthRequiredResponseForSelection(ctx context.Context, req CreateOrderRequest, amount, payAmount, feeRate float64, sel *payment.InstanceSelection) (*CreateOrderResponse, error)`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:524)
- 作用: 按条件选择性执行 `maybeBuildWeChatOAuthRequiredResponseForSelection`。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`CreateOrderRequest`): 请求参数对象，聚合当前操作所需的输入字段。
- `amount` (`float64`): 金额值。
- `payAmount` (`float64`): 参数 `payAmount`，类型 `float64`，具体语义需要结合调用上下文。
- `feeRate` (`float64`): 参数 `feeRate`，类型 `float64`，具体语义需要结合调用上下文。
- `sel` (`*payment.InstanceSelection`): 参数 `sel`，类型 `*payment.InstanceSelection`，具体语义需要结合调用上下文。
返回值:
- `*CreateOrderResponse`
- `error`

### `func (s *PaymentService) buildWeChatOAuthRequiredResponse(ctx context.Context, req CreateOrderRequest, amount, payAmount, feeRate float64) (*CreateOrderResponse, error)`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:534)
- 作用: `PaymentService` 的内部方法 `buildWeChatOAuthRequiredResponse`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`CreateOrderRequest`): 请求参数对象，聚合当前操作所需的输入字段。
- `amount` (`float64`): 金额值。
- `payAmount` (`float64`): 参数 `payAmount`，类型 `float64`，具体语义需要结合调用上下文。
- `feeRate` (`float64`): 参数 `feeRate`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `*CreateOrderResponse`
- `error`

### `func (s *PaymentService) validateSelectedCreateOrderInstance(ctx context.Context, req CreateOrderRequest, sel *payment.InstanceSelection) error`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:563)
- 作用: `PaymentService` 的内部方法 `validateSelectedCreateOrderInstance`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `req` (`CreateOrderRequest`): 请求参数对象，聚合当前操作所需的输入字段。
- `sel` (`*payment.InstanceSelection`): 参数 `sel`，类型 `*payment.InstanceSelection`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *PaymentService) getWeChatPaymentOAuthCredential(ctx context.Context) (string, string, error)`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:623)
- 作用: `PaymentService` 的内部方法 `getWeChatPaymentOAuthCredential`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `string`
- `string`
- `error`

### `func (s *PaymentService) GetOrder(ctx context.Context, orderID, userID int64) (*dbent.PaymentOrder, error)`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:751)
- 作用: 获取 `Order` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `orderID` (`int64`): 支付订单 ID。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `*dbent.PaymentOrder`
- `error`

### `func (s *PaymentService) GetOrderByID(ctx context.Context, orderID int64) (*dbent.PaymentOrder, error)`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:762)
- 作用: 获取 `OrderByID` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `orderID` (`int64`): 支付订单 ID。
返回值:
- `*dbent.PaymentOrder`
- `error`

### `func (s *PaymentService) GetUserOrders(ctx context.Context, userID int64, p OrderListParams) ([]*dbent.PaymentOrder, int, error)`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:770)
- 作用: 获取 `UserOrders` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `p` (`OrderListParams`): 参数 `p`，类型 `OrderListParams`，具体语义需要结合调用上下文。
返回值:
- `[]*dbent.PaymentOrder`
- `int`
- `error`

### `func (s *PaymentService) AdminListOrders(ctx context.Context, userID int64, p OrderListParams) ([]*dbent.PaymentOrder, int, error)`

- 定义位置: [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:794)
- 作用: AdminListOrders returns a paginated list of orders. If userID > 0, filters by user.
- 源码注释: AdminListOrders returns a paginated list of orders. If userID > 0, filters by user.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `p` (`OrderListParams`): 参数 `p`，类型 `OrderListParams`，具体语义需要结合调用上下文。
返回值:
- `[]*dbent.PaymentOrder`
- `int`
- `error`

### `func (s *PaymentService) checkCancelRateLimit(ctx context.Context, userID int64, cfg *PaymentConfig) error`

- 定义位置: [backend/internal/service/payment_order_lifecycle.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_lifecycle.go:31)
- 作用: `PaymentService` 的内部方法 `checkCancelRateLimit`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `cfg` (`*PaymentConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `error`

### `func (s *PaymentService) CancelOrder(ctx context.Context, orderID, userID int64) (string, error)`

- 定义位置: [backend/internal/service/payment_order_lifecycle.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_lifecycle.go:93)
- 作用: 判断是否可以执行 `celOrder`。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `orderID` (`int64`): 支付订单 ID。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `string`
- `error`

### `func (s *PaymentService) AdminCancelOrder(ctx context.Context, orderID int64) (string, error)`

- 定义位置: [backend/internal/service/payment_order_lifecycle.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_lifecycle.go:107)
- 作用: `PaymentService` 的内部方法 `AdminCancelOrder`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `orderID` (`int64`): 支付订单 ID。
返回值:
- `string`
- `error`

### `func (s *PaymentService) cancelCore(ctx context.Context, o *dbent.PaymentOrder, fs, op, ad string) (string, error)`

- 定义位置: [backend/internal/service/payment_order_lifecycle.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_lifecycle.go:118)
- 作用: `PaymentService` 的内部方法 `cancelCore`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `o` (`*dbent.PaymentOrder`): 参数 `o`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
- `fs` (`string`): 参数 `fs`，类型 `string`，具体语义需要结合调用上下文。
- `op` (`string`): 参数 `op`，类型 `string`，具体语义需要结合调用上下文。
- `ad` (`string`): 参数 `ad`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func (s *PaymentService) checkPaid(ctx context.Context, o *dbent.PaymentOrder) string`

- 定义位置: [backend/internal/service/payment_order_lifecycle.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_lifecycle.go:138)
- 作用: `PaymentService` 的内部方法 `checkPaid`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `o` (`*dbent.PaymentOrder`): 参数 `o`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (s *PaymentService) VerifyOrderByOutTradeNo(ctx context.Context, outTradeNo string, userID int64) (*dbent.PaymentOrder, error)`

- 定义位置: [backend/internal/service/payment_order_lifecycle.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_lifecycle.go:255)
- 作用: VerifyOrderByOutTradeNo actively queries the upstream provider to check if a payment was made, and processes it if so. This handles the case where the provider's notify callback was missed (e.g. EasyPay popup mode).
- 源码注释: VerifyOrderByOutTradeNo actively queries the upstream provider to check if a payment was made, and processes it if so. This handles the case where the provider's notify callback was missed (e.g. EasyPay popup mode).

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `outTradeNo` (`string`): 参数 `outTradeNo`，类型 `string`，具体语义需要结合调用上下文。
- `userID` (`int64`): 目标用户 ID。
返回值:
- `*dbent.PaymentOrder`
- `error`

### `func (s *PaymentService) VerifyOrderPublic(ctx context.Context, outTradeNo string) (*dbent.PaymentOrder, error)`

- 定义位置: [backend/internal/service/payment_order_lifecycle.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_lifecycle.go:286)
- 作用: VerifyOrderPublic returns the currently persisted public order state without triggering any upstream reconciliation. Signed resume-token recovery is the only public recovery path allowed to query upstream state.
- 源码注释: VerifyOrderPublic returns the currently persisted public order state without triggering any upstream reconciliation. Signed resume-token recovery is the only public recovery path allowed to query upstream state.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `outTradeNo` (`string`): 参数 `outTradeNo`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*dbent.PaymentOrder`
- `error`

### `func (s *PaymentService) ExpireTimedOutOrders(ctx context.Context) (int, error)`

- 定义位置: [backend/internal/service/payment_order_lifecycle.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_lifecycle.go:321)
- 作用: `PaymentService` 的内部方法 `ExpireTimedOutOrders`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `int`
- `error`

### `func (s *PaymentService) getOrderProvider(ctx context.Context, o *dbent.PaymentOrder) (payment.Provider, error)`

- 定义位置: [backend/internal/service/payment_order_lifecycle.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_lifecycle.go:345)
- 作用: getOrderProvider creates a provider using the order's original instance config. Falls back to registry lookup if instance ID is missing (legacy orders).
- 源码注释: getOrderProvider creates a provider using the order's original instance config. Falls back to registry lookup if instance ID is missing (legacy orders).

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `o` (`*dbent.PaymentOrder`): 参数 `o`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
返回值:
- `payment.Provider`
- `error`

### `func (s *PaymentService) createProviderFromInstance(ctx context.Context, inst *dbent.PaymentProviderInstance) (payment.Provider, error)`

- 定义位置: [backend/internal/service/payment_order_lifecycle.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_lifecycle.go:395)
- 作用: `PaymentService` 的内部方法 `createProviderFromInstance`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `inst` (`*dbent.PaymentProviderInstance`): 参数 `inst`，类型 `*dbent.PaymentProviderInstance`，具体语义需要结合调用上下文。
返回值:
- `payment.Provider`
- `error`

### `func (s *PaymentService) resolveSnapshotOrderProviderInstance(ctx context.Context, order *dbent.PaymentOrder, snapshot *paymentOrderProviderSnapshot) (*dbent.PaymentProviderInstance, error)`

- 定义位置: [backend/internal/service/payment_order_provider_snapshot.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_provider_snapshot.go:79)
- 作用: `PaymentService` 的内部方法 `resolveSnapshotOrderProviderInstance`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `order` (`*dbent.PaymentOrder`): 参数 `order`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
- `snapshot` (`*paymentOrderProviderSnapshot`): 参数 `snapshot`，类型 `*paymentOrderProviderSnapshot`，具体语义需要结合调用上下文。
返回值:
- `*dbent.PaymentProviderInstance`
- `error`

### `func (s *PaymentService) getOrderProviderInstance(ctx context.Context, o *dbent.PaymentOrder) (*dbent.PaymentProviderInstance, error)`

- 定义位置: [backend/internal/service/payment_refund.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_refund.go:25)
- 作用: getOrderProviderInstance looks up the provider instance that processed this order. For legacy orders without provider_instance_id, it resolves only when the historical instance is uniquely identifiable from the stored order fields.
- 源码注释: getOrderProviderInstance looks up the provider instance that processed this order. For legacy orders without provider_instance_id, it resolves only when the historical instance is uniquely identifiable from the stored order fields.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `o` (`*dbent.PaymentOrder`): 参数 `o`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
返回值:
- `*dbent.PaymentProviderInstance`
- `error`

### `func (s *PaymentService) getRefundOrderProviderInstance(ctx context.Context, o *dbent.PaymentOrder) (*dbent.PaymentProviderInstance, error)`

- 定义位置: [backend/internal/service/payment_refund.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_refund.go:49)
- 作用: getRefundOrderProviderInstance resolves the provider instance for refund paths. Refunds must be pinned to an explicit historical binding, so legacy "best-effort" provider guessing is intentionally not allowed here.
- 源码注释: getRefundOrderProviderInstance resolves the provider instance for refund paths. Refunds must be pinned to an explicit historical binding, so legacy "best-effort" provider guessing is intentionally not allowed here.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `o` (`*dbent.PaymentOrder`): 参数 `o`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
返回值:
- `*dbent.PaymentProviderInstance`
- `error`

### `func (s *PaymentService) resolveUniqueLegacyOrderProviderInstance(ctx context.Context, o *dbent.PaymentOrder) (*dbent.PaymentProviderInstance, error)`

- 定义位置: [backend/internal/service/payment_refund.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_refund.go:77)
- 作用: `PaymentService` 的内部方法 `resolveUniqueLegacyOrderProviderInstance`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `o` (`*dbent.PaymentOrder`): 参数 `o`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
返回值:
- `*dbent.PaymentProviderInstance`
- `error`

### `func (s *PaymentService) RequestRefund(ctx context.Context, oid, uid int64, reason string) error`

- 定义位置: [backend/internal/service/payment_refund.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_refund.go:150)
- 作用: `PaymentService` 的内部方法 `RequestRefund`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `oid` (`int64`): 支付订单 ID。
- `uid` (`int64`): 参数 `uid`，类型 `int64`，具体语义需要结合调用上下文。
- `reason` (`string`): 参数 `reason`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *PaymentService) validateRefundRequest(ctx context.Context, oid, uid int64) (*dbent.PaymentOrder, error)`

- 定义位置: [backend/internal/service/payment_refund.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_refund.go:176)
- 作用: `PaymentService` 的内部方法 `validateRefundRequest`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `oid` (`int64`): 支付订单 ID。
- `uid` (`int64`): 参数 `uid`，类型 `int64`，具体语义需要结合调用上下文。
返回值:
- `*dbent.PaymentOrder`
- `error`

### `func (s *PaymentService) PrepareRefund(ctx context.Context, oid int64, amt float64, reason string, force, deduct bool) (*RefundPlan, *RefundResult, error)`

- 定义位置: [backend/internal/service/payment_refund.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_refund.go:201)
- 作用: `PaymentService` 的内部方法 `PrepareRefund`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `oid` (`int64`): 支付订单 ID。
- `amt` (`float64`): 参数 `amt`，类型 `float64`，具体语义需要结合调用上下文。
- `reason` (`string`): 参数 `reason`，类型 `string`，具体语义需要结合调用上下文。
- `force` (`bool`): 参数 `force`，类型 `bool`，具体语义需要结合调用上下文。
- `deduct` (`bool`): 参数 `deduct`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*RefundPlan`
- `*RefundResult`
- `error`

### `func (s *PaymentService) prepDeduct(ctx context.Context, o *dbent.PaymentOrder, p *RefundPlan, force bool) *RefundResult`

- 定义位置: [backend/internal/service/payment_refund.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_refund.go:250)
- 作用: `PaymentService` 的内部方法 `prepDeduct`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `o` (`*dbent.PaymentOrder`): 参数 `o`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
- `p` (`*RefundPlan`): 参数 `p`，类型 `*RefundPlan`，具体语义需要结合调用上下文。
- `force` (`bool`): 参数 `force`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*RefundResult`

### `func (s *PaymentService) ExecuteRefund(ctx context.Context, p *RefundPlan) (*RefundResult, error)`

- 定义位置: [backend/internal/service/payment_refund.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_refund.go:276)
- 作用: `PaymentService` 的内部方法 `ExecuteRefund`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `p` (`*RefundPlan`): 参数 `p`，类型 `*RefundPlan`，具体语义需要结合调用上下文。
返回值:
- `*RefundResult`
- `error`

### `func (s *PaymentService) gwRefund(ctx context.Context, p *RefundPlan) error`

- 定义位置: [backend/internal/service/payment_refund.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_refund.go:325)
- 作用: `PaymentService` 的内部方法 `gwRefund`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `p` (`*RefundPlan`): 参数 `p`，类型 `*RefundPlan`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *PaymentService) getRefundProvider(ctx context.Context, o *dbent.PaymentOrder) (payment.Provider, error)`

- 定义位置: [backend/internal/service/payment_refund.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_refund.go:376)
- 作用: getRefundProvider creates a provider using the order's original instance config. Delegates to getOrderProvider which handles instance lookup and fallback.
- 源码注释: getRefundProvider creates a provider using the order's original instance config. Delegates to getOrderProvider which handles instance lookup and fallback.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `o` (`*dbent.PaymentOrder`): 参数 `o`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
返回值:
- `payment.Provider`
- `error`

### `func (s *PaymentService) handleGwFail(ctx context.Context, p *RefundPlan, gErr error) (*RefundResult, error)`

- 定义位置: [backend/internal/service/payment_refund.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_refund.go:387)
- 作用: `PaymentService` 的内部方法 `handleGwFail`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `p` (`*RefundPlan`): 参数 `p`，类型 `*RefundPlan`，具体语义需要结合调用上下文。
- `gErr` (`error`): 参数 `gErr`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `*RefundResult`
- `error`

### `func (s *PaymentService) markRefundOk(ctx context.Context, p *RefundPlan) (*RefundResult, error)`

- 定义位置: [backend/internal/service/payment_refund.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_refund.go:399)
- 作用: `PaymentService` 的内部方法 `markRefundOk`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `p` (`*RefundPlan`): 参数 `p`，类型 `*RefundPlan`，具体语义需要结合调用上下文。
返回值:
- `*RefundResult`
- `error`

### `func (s *PaymentService) RollbackRefund(ctx context.Context, p *RefundPlan, gErr error) bool`

- 定义位置: [backend/internal/service/payment_refund.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_refund.go:413)
- 作用: `PaymentService` 的内部方法 `RollbackRefund`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `p` (`*RefundPlan`): 参数 `p`，类型 `*RefundPlan`，具体语义需要结合调用上下文。
- `gErr` (`error`): 参数 `gErr`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *PaymentService) restoreStatus(ctx context.Context, p *RefundPlan)`

- 定义位置: [backend/internal/service/payment_refund.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_refund.go:431)
- 作用: `PaymentService` 的内部方法 `restoreStatus`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `p` (`*RefundPlan`): 参数 `p`，类型 `*RefundPlan`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *PaymentService) GetPublicOrderByResumeToken(ctx context.Context, token string) (*dbent.PaymentOrder, error)`

- 定义位置: [backend/internal/service/payment_resume_lookup.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_lookup.go:12)
- 作用: 获取 `PublicOrderByResumeToken` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `token` (`string`): 访问令牌、临时令牌或通用 token。
返回值:
- `*dbent.PaymentOrder`
- `error`

### `func (s *PaymentService) ParseWeChatPaymentResumeToken(token string) (*WeChatPaymentResumeClaims, error)`

- 定义位置: [backend/internal/service/payment_resume_lookup.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_lookup.go:65)
- 作用: 解析 `WeChatPaymentResumeToken` 输入并转换为内部表示。

参数:
- `token` (`string`): 访问令牌、临时令牌或通用 token。
返回值:
- `*WeChatPaymentResumeClaims`
- `error`

### `func (s *PaymentService) EnsureProviders(ctx context.Context)`

- 定义位置: [backend/internal/service/payment_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_service.go:200)
- 作用: EnsureProviders lazily initializes the provider registry on first call.
- 源码注释: EnsureProviders lazily initializes the provider registry on first call.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- 无返回值。

### `func (s *PaymentService) RefreshProviders(ctx context.Context)`

- 定义位置: [backend/internal/service/payment_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_service.go:210)
- 作用: RefreshProviders clears and re-registers all providers from the database.
- 源码注释: RefreshProviders clears and re-registers all providers from the database.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- 无返回值。

### `func (s *PaymentService) loadProviders(ctx context.Context)`

- 定义位置: [backend/internal/service/payment_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_service.go:218)
- 作用: `PaymentService` 的内部方法 `loadProviders`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- 无返回值。

### `func (s *PaymentService) paymentResume() *PaymentResumeService`

- 定义位置: [backend/internal/service/payment_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_service.go:269)
- 作用: `PaymentService` 的内部方法 `paymentResume`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `*PaymentResumeService`

### `func (s *PaymentService) GetDashboardStats(ctx context.Context, days int) (*DashboardStats, error)`

- 定义位置: [backend/internal/service/payment_stats.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_stats.go:19)
- 作用: 获取 `DashboardStats` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `days` (`int`): 参数 `days`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*DashboardStats`
- `error`

### `func (s *PaymentService) writeAuditLog(ctx context.Context, oid int64, action, op string, detail map[string]any)`

- 定义位置: [backend/internal/service/payment_stats.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_stats.go:153)
- 作用: `PaymentService` 的内部方法 `writeAuditLog`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `oid` (`int64`): 支付订单 ID。
- `action` (`string`): 参数 `action`，类型 `string`，具体语义需要结合调用上下文。
- `op` (`string`): 参数 `op`，类型 `string`，具体语义需要结合调用上下文。
- `detail` (`map[string]any`): 参数 `detail`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *PaymentService) GetOrderAuditLogs(ctx context.Context, oid int64) ([]*dbent.PaymentAuditLog, error)`

- 定义位置: [backend/internal/service/payment_stats.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_stats.go:161)
- 作用: 获取 `OrderAuditLogs` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `oid` (`int64`): 支付订单 ID。
返回值:
- `[]*dbent.PaymentAuditLog`
- `error`

### `func (s *PaymentService) GetWebhookProvider(ctx context.Context, providerKey, outTradeNo string) (payment.Provider, error)`

- 定义位置: [backend/internal/service/payment_webhook_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_webhook_provider.go:18)
- 作用: GetWebhookProvider returns the provider instance that should verify a webhook. It resolves the original provider instance from the order whenever possible and only falls back to a registry provider for legacy/single-instance scenarios.
- 源码注释: GetWebhookProvider returns the provider instance that should verify a webhook. It resolves the original provider instance from the order whenever possible and only falls back to a registry provider for legacy/single-instance scenarios.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `providerKey` (`string`): 参数 `providerKey`，类型 `string`，具体语义需要结合调用上下文。
- `outTradeNo` (`string`): 参数 `outTradeNo`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `payment.Provider`
- `error`

### `func (s *PaymentService) GetWebhookProviders(ctx context.Context, providerKey, outTradeNo string) ([]payment.Provider, error)`

- 定义位置: [backend/internal/service/payment_webhook_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_webhook_provider.go:32)
- 作用: GetWebhookProviders returns provider candidates that can verify the webhook. Official WeChat Pay may require multiple candidates because the callback body cannot be bound to a merchant before decryption.
- 源码注释: GetWebhookProviders returns provider candidates that can verify the webhook. Official WeChat Pay may require multiple candidates because the callback body cannot be bound to a merchant before decryption.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `providerKey` (`string`): 参数 `providerKey`，类型 `string`，具体语义需要结合调用上下文。
- `outTradeNo` (`string`): 参数 `outTradeNo`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]payment.Provider`
- `error`

### `func (s *PaymentService) getPinnedOrderProvider(ctx context.Context, o *dbent.PaymentOrder) (payment.Provider, error)`

- 定义位置: [backend/internal/service/payment_webhook_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_webhook_provider.go:85)
- 作用: `PaymentService` 的内部方法 `getPinnedOrderProvider`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `o` (`*dbent.PaymentOrder`): 参数 `o`，类型 `*dbent.PaymentOrder`，具体语义需要结合调用上下文。
返回值:
- `payment.Provider`
- `error`

### `func (s *PaymentService) webhookRegistryFallbackAllowed(ctx context.Context, providerKey string) bool`

- 定义位置: [backend/internal/service/payment_webhook_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_webhook_provider.go:96)
- 作用: `PaymentService` 的内部方法 `webhookRegistryFallbackAllowed`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `providerKey` (`string`): 参数 `providerKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *PaymentService) getEnabledWebhookProvidersByKey(ctx context.Context, providerKey string) ([]payment.Provider, error)`

- 定义位置: [backend/internal/service/payment_webhook_provider.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_webhook_provider.go:119)
- 作用: `PaymentService` 的内部方法 `getEnabledWebhookProvidersByKey`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `providerKey` (`string`): 参数 `providerKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]payment.Provider`
- `error`

