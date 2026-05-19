# Payment 子系统调研

## 1. 总体判断

Sub2API 的支付系统不是“下单 + webhook”两三个接口，而是一个完整的可运营支付子系统：

- provider instance 配置中心
- 多 provider / 多通道选择
- 订单快照与审计
- 用户态下单、取消、退款申请
- 公共恢复路径与 resume token
- webhook 补单
- 订单过期与后台补偿

它更像“平台内建收银台能力”，而不是某个支付 SDK 的薄封装。

## 2. 数据模型

### 2.1 `payment_provider_instances`

定义见 [backend/ent/schema/payment_provider_instance.go](/Users/gaorx/Works/my/sub2api/backend/ent/schema/payment_provider_instance.go:1)。

核心字段：

- `provider_key`
- `name`
- `config`
- `supported_types`
- `enabled`
- `payment_mode`
- `sort_order`
- `limits`
- `refund_enabled`
- `allow_user_refund`

几个值得注意的点：

- `config` 存的是加密后的配置
- `supported_types` 允许一个 provider 实例支持多个支付方式
- `limits` 是每实例、每通道的限额 JSON
- 使用硬删除而不是软删除

这说明 provider instance 是“支付路由配置实体”，不是一次性静态常量。

### 2.2 `payment_orders`

定义见 [backend/ent/schema/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/ent/schema/payment_order.go:1)。

字段非常多，可以分几类看。

用户快照：

- `user_id`
- `user_email`
- `user_name`
- `user_notes`

金额与费用：

- `amount`
- `pay_amount`
- `fee_rate`
- `recharge_code`

支付链路：

- `out_trade_no`
- `payment_type`
- `payment_trade_no`
- `pay_url`
- `qr_code`
- `qr_code_img`

业务类型：

- `order_type`
- `plan_id`
- `subscription_group_id`
- `subscription_days`

provider 快照：

- `provider_instance_id`
- `provider_key`
- `provider_snapshot`

状态与退款：

- `status`
- `refund_amount`
- `refund_reason`
- `refund_at`
- `force_refund`
- `refund_requested_at`
- `refund_request_reason`
- `refund_requested_by`

时间节点：

- `expires_at`
- `paid_at`
- `completed_at`
- `failed_at`

来源信息：

- `client_ip`
- `src_host`
- `src_url`

这说明订单不是只记录支付结果，而是承担：

- 业务履约上下文
- provider 选择快照
- 用户来源审计
- 恢复与补偿所需的最小状态

## 3. 路由分层

支付路由在 [backend/internal/server/routes/payment.go](/Users/gaorx/Works/my/sub2api/backend/internal/server/routes/payment.go:1)。

分成四组：

### 3.1 用户态认证接口

- `GET /api/v1/payment/config`
- `GET /api/v1/payment/checkout-info`
- `GET /api/v1/payment/plans`
- `GET /api/v1/payment/channels`
- `GET /api/v1/payment/limits`
- `POST /api/v1/payment/orders`
- `POST /api/v1/payment/orders/verify`
- `GET /api/v1/payment/orders/my`
- `GET /api/v1/payment/orders/:id`
- `POST /api/v1/payment/orders/:id/cancel`
- `POST /api/v1/payment/orders/:id/refund-request`

### 3.2 公共恢复接口

- `POST /api/v1/payment/public/orders/verify`
- `POST /api/v1/payment/public/orders/resolve`

这里很关键，说明支付结果页不完全依赖已登录用户态。

### 3.3 webhook 接口

- `/payment/webhook/easypay`
- `/payment/webhook/alipay`
- `/payment/webhook/wxpay`
- `/payment/webhook/stripe`
- `/payment/webhook/airwallex`

### 3.4 管理后台接口

- 支付 dashboard
- config
- orders
- plans
- providers

## 4. Provider 注册与装载

`PaymentService` 定义在 [backend/internal/service/payment_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_service.go:1)。

它内部持有：

- `payment.Registry`
- `payment.LoadBalancer`
- `PaymentConfigService`
- `PaymentResumeService`

启动后不是静态注册 provider，而是从数据库读取 enabled provider instances，再动态构造 provider 并注册到 registry。

关键路径：

- `EnsureProviders`
- `RefreshProviders`
- `loadProviders`

意味着：

- provider 是运行时配置，不是编译期绑定
- 同种 provider 可以有多个实例
- 修改后台配置后可以刷新运行时支付路由

## 5. Provider 实例选择与限额

负载选择器在 [backend/internal/payment/load_balancer.go](/Users/gaorx/Works/my/sub2api/backend/internal/payment/load_balancer.go:1)。

`SelectInstance` 流程：

1. 查询 enabled instances
2. 过滤出支持该 payment type 的实例
3. 批量统计实例当日已用金额
4. 按 `single min/max` 和 `daily limit` 过滤
5. 再按策略选一个实例

当前策略：

- `round-robin`
- `least-amount`

而且它不是只支持“同 provider 内部选路”，还支持：

- 当 `providerKey` 为空时，跨 provider 选路

也就是：

- 同一个“用户可见支付方式”背后，可以映射到不同 provider

## 6. 可见支付方式与真实 provider 解耦

这块比较容易漏。

在 [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:1) 里有一层 `visibleMethodLoadBalancer`。

它把用户看到的支付方式，例如：

- `alipay`
- `wxpay`

再解析成后台当前生效的真实 provider 来源，例如：

- `official_alipay`
- `easypay_alipay`
- `official_wxpay`
- `easypay_wxpay`

这意味着：

- 前端按钮和后端 provider instance 不是一一硬编码关系
- 管理员可以切换同一支付方式背后的实现来源

## 7. 创建订单流程

主逻辑在 [backend/internal/service/payment_order.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order.go:1)。

大致流程：

1. 校验订单输入
2. 读取支付配置
3. 计算 `pay_amount`
4. 选择 provider instance
5. 校验实例币种与金额限制
6. 在事务里创建 `payment_orders`
7. 构造 `provider_snapshot`
8. 调用真实 provider 创建支付
9. 生成 `resume_token`
10. 返回 pay url / qr / client secret / jsapi payload 等

### 7.1 订单号

外部订单号 `out_trade_no` 形如：

- `sub2_YYYYMMDDxxxxxxxx`

由 `generateOutTradeNo()` 生成。

### 7.2 provider snapshot

`buildPaymentOrderProviderSnapshot()` 会把当时选中的 provider 关键信息写进订单快照。

这非常关键，因为后续：

- provider 配置可能变
- 可见支付方式来源可能切换
- 实例甚至可能被删除

但旧订单仍要能恢复、校验和补单。

## 8. Resume Token 机制

`PaymentResumeService` 定义在 [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:1)。

这块是支付子系统一个很有代表性的设计。

### 8.1 普通 resume token

`ResumeTokenClaims` 包含：

- `order_id`
- `user_id`
- `provider_instance_id`
- `provider_key`
- `payment_type`
- `canonical_return_url`
- `iat`
- `exp`

它是签名 token，不依赖用户登录态，用来在支付返回页恢复订单。

### 8.2 WeChat payment resume token

`WeChatPaymentResumeClaims` 单独存在，TTL 更短。

这是因为 WeChat in-app 支付流程还夹着 openid / scope / plan / redirect 等上下文。

### 8.3 为什么要单独做这层

因为支付完成回跳时，常见问题是：

- 用户未登录
- 页面刷新
- 回调丢失
- 第三方支付页只带少量参数

resume token 让系统可以走“签名恢复路径”，而不是全靠匿名 `out_trade_no`。

## 9. 公共恢复与公共校验

支付公共接口分两种：

### 9.1 旧兼容：按 `out_trade_no`

- `VerifyOrderPublic`

这是 persisted-state 兼容路径。

### 9.2 推荐：按 resume token

- `GetPublicOrderByResumeToken`
- `ResolveOrderPublicByResumeToken`

这个路径会校验 token claims 和订单快照是否匹配，安全性更高。

文档判断上可以把它理解为：

- `out_trade_no` 是 legacy lookup
- `resume_token` 是新标准恢复协议

## 10. Webhook 与支付确认

支付通知主逻辑在 [backend/internal/service/payment_fulfillment.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_fulfillment.go:1)。

入口是：

- `HandlePaymentNotification`

流程：

1. 只处理 success 通知
2. 按 `out_trade_no` 找订单
3. 必要时兼容 legacy `sub2_N` 风格
4. 校验 provider key 是否匹配
5. 校验 provider metadata 是否匹配
6. 校验 paid amount 是否匹配
7. 转到 `toPaid`
8. 再执行履约

### 10.1 一个重要设计判断

当 webhook 找不到订单时，返回的是 `ErrOrderNotFound`，调用方应给 provider 返回 2xx，不要让 provider 无穷重试。

这体现了很强的生产经验。

## 11. 订单生命周期

在 `PaymentService` 里可以看到状态常量：

- `PENDING`
- `PAID`
- `RECHARGING`
- `COMPLETED`
- `EXPIRED`
- `CANCELLED`
- `FAILED`
- `REFUND_REQUESTED`
- `REFUNDING`
- `PARTIALLY_REFUNDED`
- `REFUNDED`
- `REFUND_FAILED`

这些状态说明支付不是一步完成，而是：

- 支付成功
- 业务履约
- 退款申请
- 退款执行
- 异常重试

都是独立阶段。

## 12. 支付成功不等于履约完成

`toPaid()` 只把订单推进到 `PAID`，随后还会进入：

- `ExecuteBalanceFulfillment`
- `ExecuteSubscriptionFulfillment`

而履约过程可能失败，这时订单会进入 `FAILED`，之后还能重试。

也就是说：

- `payment success`
- `business fulfillment success`

是两个明确解耦的事务阶段。

## 13. 主动查单、取消与过期

生命周期逻辑在 [backend/internal/service/payment_order_lifecycle.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_order_lifecycle.go:1)。

这里包含：

- 用户取消
- 管理员取消
- 主动查单
- 过期处理
- provider 查询引用选择

### 13.1 主动查单

`checkPaid()` / `VerifyOrderByOutTradeNo()` 用来处理：

- webhook 没收到
- EasyPay popup 场景
- 前端主动轮询结果

### 13.2 过期 grace

即使订单已过期，如果 webhook 在 grace 窗口内回来，系统仍允许恢复。

这也是明显的生产经验设计。

## 14. 退款与审计

支付系统还有：

- `PaymentAuditLog`
- refund request / refund process
- `allow_user_refund`
- `refund_enabled`

以及管理员后台的：

- retry fulfillment
- process refund

说明支付子系统不是“收钱就结束”，而是做了事后治理能力。

## 15. PaymentOrderExpiryService

通过 [ProvidePaymentOrderExpiryService](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:536) 可以看到，订单过期清理是常驻后台任务。

这意味着：

- 订单生命周期不是靠请求触发收尾
- 系统会定期把超时未支付订单推进到过期态

## 16. 支持的 provider 类型

从 `internal/payment/provider` 目录和类型定义看，当前至少支持：

- EasyPay
- Alipay
- Wxpay
- Stripe
- Airwallex

而且这些 provider 不是完全统一能力：

- 有的支持 hosted redirect
- 有的支持 QR code
- 有的支持 JSAPI
- 有的支持 webhook 签名校验
- 有的支持退款 / cancel

所以 `PaymentService` 上面那层编排价值很大。

## 17. 架构判断

这套支付系统最值得注意的地方是：

> 它把“用户可见支付方式”“真实 provider 实例”“支付订单快照”“恢复协议”“履约状态机”做了清晰分层。

优点：

- 能灵活切换 provider
- 能保留订单历史一致性
- 能处理 webhook 丢失与页面刷新
- 能支撑退款、审计和运营后台

代价：

- provider / visible method / order snapshot 三层关系比较复杂
- 支付状态和业务履约状态分离，代码路径较长
- 公共恢复路径需要持续维护兼容性

但从平台软件视角看，这正是“内建支付系统”应该具备的复杂度。
