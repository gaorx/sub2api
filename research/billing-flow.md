# Sub2API 用户计费流程调研

## 1. 总体结论

Sub2API 的用户计费不是单点动作，而是一条完整链路：

```text
请求完成
 -> 计算 cost
 -> 生成 usage log
 -> 选择余额模式 / 订阅模式
 -> 原子落库扣费
 -> 异步更新缓存
 -> 更新 API Key / account 的额度和状态
 -> 触发余额/配额通知
```

它同时覆盖了：

- 余额扣费
- 订阅扣费
- API Key 总额度扣费
- API Key 速率额度扣费
- account 级额度累计

因此它不是“只减余额”，而是一个完整的结算系统。

---

## 2. 计费相关核心模块

主要模块：

- [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:1)
- [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:1)
- [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:1)
- [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1)
- [backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:1)
- [backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:1)
- [backend/internal/service/balance_notify_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/balance_notify_service.go:1)
- [backend/internal/service/usage_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/usage_service.go:1)

角色分工：

- `BillingService`
  负责把 token / image / per-request 转成金额。
- `BillingCacheService`
  负责余额、订阅、API Key rate limit 的缓存资格检查与异步缓存回写。
- `GatewayService` / `OpenAIGatewayService`
  负责请求后记录 usage 和触发最终扣费。
- `SubscriptionService`
  负责订阅用量增长和进度展示。
- `APIKeyService`
  负责 API Key quota / rate limit 的持久化更新。

---

## 3. 计费对象的层次

计费对象不是只有“用户”。

Sub2API 在一次请求里会同时涉及：

- `User`
- `APIKey`
- `Group`
- `Channel`
- `Account`
- `Subscription`

其中：

- `User`
  承担余额和订阅的最终扣费主体。
- `APIKey`
  承担 API Key 总额度和速率额度。
- `Group`
  决定是否是订阅模式，以及订阅额度边界。
- `Channel`
  影响模型映射和计费模型来源。
- `Account`
  可能还要累计自己的 quota。

---

## 4. 计费模式

系统有两种主模式：

### 4.1 余额模式

用户按实际 `ActualCost` 扣余额。

适用条件：

- `group` 不是订阅型
- 或者没有对应订阅记录

### 4.2 订阅模式

订阅模式下，扣的是订阅窗口额度，而不是余额。

适用条件：

- `group.IsSubscriptionType() == true`
- 且用户在这个 group 下有有效 `subscription`

订阅模式下仍然会：

- 记录 usage log
- 更新 API Key quota / rate limit
- 更新 account quota

但“用户余额扣减”替换成了“订阅用量增长”。

---

## 5. 计费发生在什么时候

计费不是在请求发出前发生，而是在请求完成后发生。

请求生命周期大致是：

```text
1. 选择 account
2. 转发上游
3. 读取上游响应
4. 解析 token / usage / image count
5. 计算 cost
6. 写 usage log
7. 扣费 / 更新额度 / 更新缓存
```

也就是说：

> 计费是“事后结算”。

这适合 LLM 网关，因为 token 用量通常只有请求完成后才知道。

---

## 6. 费用如何计算

### 6.1 统一入口

核心在 [backend/internal/service/billing_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_service.go:414) 的：

- `CalculateCostUnified`

### 6.2 输入

计费输入包含：

- 模型名
- token 统计
- 请求次数
- 图片尺寸
- rate multiplier
- service tier
- group/channel 定价信息

### 6.3 模式分发

`BillingService` 支持三种模式：

1. `token`
   按 token 区间计费。
2. `per_request`
   按次计费。
3. `image`
   图片计费。

### 6.4 token 计费算法

步骤：

1. 计算 total context
   - `InputTokens + CacheReadTokens`
2. 根据 model 和上下文长度选择价格区间
3. 计算：
   - input cost
   - output cost
   - cache creation cost
   - cache read cost
   - image output cost
4. 应用：
   - service tier multiplier
   - rate multiplier

### 6.5 长上下文计费

OpenAI GPT-5.4 之类模型支持长上下文加价：

- 超过阈值后，超出部分按额外倍率计费

这是一个：

> 分段计费 + 超额加权

算法。

### 6.6 图片计费

图片计费优先走：

- 渠道定价

如果渠道定价不可用，再退回 group 图片价格配置。

---

## 7. usage log 先于扣费

在 [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8283) 和 [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5273) 中，流程都是：

1. 构造 `UsageLog`
2. 填入 token / cost / model / request metadata
3. 调 `applyUsageBilling`
4. 成功后再写 usage log

UsageLog 里会记录：

- `requested_model`
- `upstream_model`
- `channel_id`
- `model_mapping_chain`
- `billing_mode`
- `billing_type`
- `input_tokens`
- `output_tokens`
- `cache_creation_tokens`
- `cache_read_tokens`
- `image_output_tokens`
- `total_cost`
- `actual_cost`

它是后续对账、统计、风控和报表的事实来源。

---

## 8. 扣费路径

核心在 `applyUsageBilling` / `postUsageBilling`。

### 8.1 统一扣费动作

最终需要更新的对象可能有：

- 用户余额
- 订阅用量
- API Key quota
- API Key rate limit usage
- account quota

### 8.2 事务优先

生产路径优先走统一的 billing repo 原子应用。

如果 repo 不可用，会退回 legacy fallback：

- 直接调用 repo / cache 更新

### 8.3 余额模式

如果是余额模式：

- 从 `User.Balance` 扣 `ActualCost`

### 8.4 订阅模式

如果是订阅模式：

- 从 `UserSubscription` 的 daily/weekly/monthly usage 增长
- 使用 `ActualCost`

这样用户感知的计费速度和 group rate multiplier 一致。

### 8.5 API Key quota

如果 `APIKey.Quota > 0`：

- 增加 `quota_used`
- 超过后可把 key 标成 `quota_exhausted`

### 8.6 API Key rate limit

如果 API Key 配置了 5h/1d/7d 速率限制：

- 增加对应窗口 usage
- 如果窗口过期则重新起窗口

### 8.7 account quota

如果 account 是 `apikey` / `bedrock` 类型且配置了 quota：

- 累加 account 的 quota_used

---

## 9. BillingCacheService 的作用

[backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:1) 主要负责两件事：

### 9.1 请求前资格检查

`CheckBillingEligibility` 会检查：

- 余额是否足够
- 订阅是否有效
- API Key rate limit 是否超限
- RPM 是否超限

### 9.2 请求后缓存异步回写

它有一个固定大小 worker pool。

写入任务包括：

- 更新余额缓存
- 更新订阅缓存
- 扣减余额缓存
- 更新 API Key rate limit 缓存

这样可以把请求热路径里的写 Redis 变成：

- 先入队
- worker 异步刷
- 队列满时回退或丢弃非关键任务

---

## 10. 请求前资格检查

### 10.1 余额模式

`checkBalanceEligibility`：

- 直接读 balance 缓存
- `balance <= 0` 就拒绝

### 10.2 订阅模式

`checkSubscriptionEligibility`：

- 检查订阅状态是否 active
- 检查是否过期
- 检查日 / 周 / 月限额是否超标

### 10.3 API Key rate limit

`checkAPIKeyRateLimits`：

- 检查 5h / 1d / 7d 窗口 usage
- 若任一窗口超限，直接拒绝

### 10.4 RPM

`checkRPM`：

- 分组 override 优先
- 其次 group.rpm_limit
- 最后 user.rpm_limit 作为全局天花板

这是一种：

> override > group > user

的回退层级。

---

## 11. Gateway 侧的计费细节

在 [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8283) 里，`RecordUsage` / `RecordUsageWithLongContext` 是主入口。

### 11.1 先校正实际输入 token

对于 OpenAI 兼容请求：

- `input_tokens` 里可能包含 cache read tokens
- 实际输入计费要减去 `cache_read_input_tokens`

### 11.2 选择 billing model

优先级大致是：

1. `result.BillingModel`
2. `ChannelMappedModel`
3. `OriginalModel`
4. upstream / forward result model

### 11.3 计算 rate multiplier

主要由：

- group rate multiplier
- user-group rate multiplier
- account rate multiplier

共同作用。

### 11.4 写 usage log

`UsageLog` 记录完成后，再进入统一扣费。

### 11.5 调用 applyUsageBilling

这是最终的扣费动作。

---

## 12. OpenAI Gateway 的计费细节

`OpenAIGatewayService.RecordUsage` 和 `GatewayService.RecordUsage` 逻辑相似，但更偏 OpenAI 兼容协议。

### 12.1 使用 token 和 image 计费

OpenAI 侧会区分：

- token usage
- image output tokens
- service tier

### 12.2 Channel 定价优先

如果 `ChannelService` 给出渠道定价：

- 优先使用渠道定价

否则：

- 退回 `BillingService` 的默认计费

### 12.3 先结算，再回写缓存

成功结算后：

- 余额缓存异步扣减
- 订阅缓存异步更新
- API Key rate limit 缓存异步更新

---

## 13. 订阅如何计费

[backend/internal/service/subscription_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/subscription_service.go:890) 的 `RecordUsage` 会把消费量写进订阅。

### 13.1 进度结构

订阅有三层窗口：

- daily
- weekly
- monthly

### 13.2 计费行为

- 每次请求增加对应 window usage
- progress 页面根据 window start 计算剩余时间和百分比

### 13.3 特点

- 订阅是“窗口额度”
- 不是单纯固定次数
- 以美元为单位统计

---

## 14. API Key quota / rate limit 的计费行为

[backend/internal/service/api_key_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key_service.go:825)

### 14.1 总额度

`UpdateQuotaUsed`：

- 增加 `quota_used`
- 若达到 quota：
  - key 状态变成 `quota_exhausted`
  - 失效 auth cache

### 14.2 速率额度

`UpdateRateLimitUsage`：

- 增加 5h / 1d / 7d usage

### 14.3 资格检查顺序

在请求前，`BillingCacheService.CheckBillingEligibility` 会先检查这些。

也就是说：

> API Key quota / rate limit 既是“请求前拦截”，也是“请求后累加”的结果。

---

## 15. account quota 的计费行为

如果 account 是 `apikey` 或 `bedrock` 类型，且配置了 quota：

- 请求后会累加 account quota used
- 超过后会影响可调度性

这层主要用于上游资源的成本控制，而不是用户侧计费。

---

## 16. 缓存为什么要异步写

原因很简单：

- 主链路不能被 Redis 慢写拖慢
- 结算后缓存写入不影响用户响应
- worker pool 可以平滑高峰

因此缓存更新是“最终一致”：

- DB / 统一 billing repo 是主事实
- Redis cache 是热路径加速层

---

## 17. 关键设计点

### 17.1 实际扣费用 `ActualCost`

在很多地方真正扣的是：

- `ActualCost`

它已经应用了：

- group multiplier
- user-group multiplier
- account multiplier
- service tier
- 长上下文规则

### 17.2 `TotalCost` 和 `ActualCost` 的区别

- `TotalCost`
  原始费用
- `ActualCost`
  应用倍率后的最终费用

### 17.3 余额模式和订阅模式的差异

- 余额模式扣 `User.Balance`
- 订阅模式扣 `UserSubscription` 窗口 usage

---

## 18. 结论

Sub2API 的用户计费流程可以概括为：

```text
请求完成
 -> 算 cost
 -> 写 usage log
 -> applyUsageBilling
 -> 余额/订阅/API Key/account 多对象同步扣费
 -> Redis 缓存异步回写
 -> 通知余额低 / 配额接近耗尽
```

它是一个：

> 事后结算、事实表驱动、缓存异步回写、多对象联动的计费系统。

