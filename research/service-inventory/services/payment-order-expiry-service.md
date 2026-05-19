# PaymentOrderExpiryService

- 定义位置: [backend/internal/service/payment_order_expiry_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_expiry_service.go:13)
- 作用: PaymentOrderExpiryService periodically expires timed-out payment orders.
- 源码注释: PaymentOrderExpiryService periodically expires timed-out payment orders.
- 方法数量: 3

## 相关构造/Provider 函数

### `func NewPaymentOrderExpiryService(paymentSvc *PaymentService, interval time.Duration) *PaymentOrderExpiryService`

- 定义位置: [backend/internal/service/payment_order_expiry_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_expiry_service.go:21)
- 作用: 构造 `PaymentOrderExpiryService` 实例。

参数:
- `paymentSvc` (`*PaymentService`): 参数 `paymentSvc`，类型 `*PaymentService`，具体语义需要结合调用上下文。
- `interval` (`time.Duration`): 参数 `interval`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `*PaymentOrderExpiryService`

### `func ProvidePaymentOrderExpiryService(paymentSvc *PaymentService) *PaymentOrderExpiryService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:537)
- 作用: ProvidePaymentOrderExpiryService creates and starts PaymentOrderExpiryService.

参数:
- `paymentSvc` (`*PaymentService`): 参数 `paymentSvc`，类型 `*PaymentService`，具体语义需要结合调用上下文。
返回值:
- `*PaymentOrderExpiryService`

## 方法清单

### `func (s *PaymentOrderExpiryService) Start()`

- 定义位置: [backend/internal/service/payment_order_expiry_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_expiry_service.go:29)
- 作用: 启动该服务的后台循环、调度器或初始化流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *PaymentOrderExpiryService) Stop()`

- 定义位置: [backend/internal/service/payment_order_expiry_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_expiry_service.go:51)
- 作用: 停止该服务的后台循环、调度器或运行状态。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *PaymentOrderExpiryService) runOnce()`

- 定义位置: [backend/internal/service/payment_order_expiry_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_expiry_service.go:61)
- 作用: `PaymentOrderExpiryService` 的内部方法 `runOnce`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

