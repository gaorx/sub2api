# Sub2API 计费状态机调研

## 1. 总体结论

Sub2API 的计费状态机不是单一对象的状态机，而是多个对象的联动状态机：

- `User` 的余额状态
- `UserSubscription` 的窗口状态
- `APIKey` 的 quota / rate limit 状态
- `Account` 的 quota 状态
- `UsageBillingCommand` 的一次性结算状态

一次请求完成后的“计费结果”，会同时驱动这些对象进入不同状态。

---

## 2. 计费主状态

可以把一次请求的计费过程抽象成以下状态：

```text
Ready
 -> PricingCalculated
 -> UsageLogged
 -> BillingApplied
 -> CacheQueued
 -> NotificationTriggered
 -> Done
```

失败时会走：

```text
Ready
 -> PricingCalculated
 -> UsageLogged
 -> BillingFailed
 -> FallbackOrRetry
```

---

## 3. User 余额状态机

### 3.1 状态

- `HasBalance`
- `LowBalance`
- `InsufficientBalance`

### 3.2 转移

#### 请求前

`BillingCacheService.CheckBillingEligibility` 会先检查余额：

- `balance > 0` -> 可继续
- `balance <= 0` -> `ErrInsufficientBalance`

#### 请求后

`applyUsageBilling` 成功后：

- `User.Balance` 被扣减
- `BillingCacheService.QueueDeductBalance()` 异步回写缓存

### 3.3 通知

`BalanceNotifyService.CheckBalanceAfterDeduction` 会判断：

- oldBalance >= threshold
- newBalance < threshold

若从“高于阈值”跌到“低于阈值”，则发送余额提醒。

### 3.4 设计意义

余额状态机表达的是：

> 用户还能不能继续按余额模式消费。

---

## 4. Subscription 状态机

### 4.1 状态

- `Active`
- `Expired`
- `Suspended`
- `Invalid`

### 4.2 转移

#### 请求前

订阅模式下，`BillingCacheService.CheckBillingEligibility` 会检查：

- `Status == active`
- `ExpiresAt` 未过期
- 日 / 周 / 月使用量未超限

若失败：

- 返回 `ErrSubscriptionInvalid`
- 或返回 `ErrDailyLimitExceeded`
- 或返回 `ErrWeeklyLimitExceeded`
- 或返回 `ErrMonthlyLimitExceeded`

#### 请求后

`SubscriptionService.RecordUsage` 会累加订阅用量。

### 4.3 进度状态

订阅进度是三个窗口：

- daily
- weekly
- monthly

每个窗口都有：

- `used`
- `remaining`
- `percentage`
- `resetsAt`

### 4.4 设计意义

订阅状态机表达的是：

> 这个用户在这个 group 下还能使用多少额度。

---

## 5. APIKey 状态机

### 5.1 状态

- `Active`
- `QuotaExhausted`
- `Expired`
- `Disabled`

### 5.2 转移

#### 请求前

`BillingCacheService.CheckBillingEligibility` 会检查：

- `HasRateLimits()`
- `quota`
- `window usage`

#### 请求后

`APIKeyService.UpdateQuotaUsed()` 发生两件事：

1. `quota_used += cost`
2. 若 `quota_used >= quota`：
   - status -> `quota_exhausted`
   - 失效 auth cache

`APIKeyService.UpdateRateLimitUsage()` 发生：

- 5h / 1d / 7d usage 增加

### 5.3 设计意义

API Key 状态机表达的是：

> 这个凭证还能不能继续消费，以及消费速度是否超过限定窗口。

---

## 6. Account 状态机

### 6.1 状态

- `Active`
- `Schedulable`
- `RateLimited`
- `Overloaded`
- `TempUnschedulable`
- `QuotaExceeded`
- `Error`

### 6.2 转移来源

#### 429

- 解析 reset time
- 设置 `RateLimitResetAt`

#### 529

- 设置 `OverloadUntil`

#### 403

- OpenAI：
  - 前 1~2 次：临时不可调度
  - 第 3 次：永久 error
- Antigravity：
  - validation / violation / generic 通常直接 error

#### 特殊错误模式

- 命中 temp unschedulable rules：
  - 设置 `TempUnschedulableUntil`

#### quota 超限

- API Key / Bedrock account 额度用完后，不再可调度

### 6.3 `IsSchedulable()` 统一裁决

一个 account 是否可调度，最终由以下条件联合决定：

- `status == active`
- `schedulable == true`
- 未过期
- 未 overload
- 未 rate limited
- 未 temp unschedulable
- 未 quota exceeded

### 6.4 设计意义

Account 状态机表达的是：

> 这个上游资源现在还能不能安全地接请求。

---

## 7. UsageBillingCommand 状态机

### 7.1 状态

- `Created`
- `Normalized`
- `Applied`
- `Skipped`
- `Rejected`

### 7.2 转移

#### Created -> Normalized

`Normalize()` 会：

- trim requestID
- 若缺少 request fingerprint，则构建 fingerprint

#### Normalized -> Applied

`UsageBillingRepository.Apply()` 成功。

#### Normalized -> Skipped

当 repo 不可用或命令不完整时，走 legacy fallback，或不走统一事务路径。

#### Normalized -> Rejected

当请求指纹冲突或请求 ID 缺失时，拒绝重复扣费。

### 7.3 设计意义

这是一次请求的“幂等计费状态机”。

---

## 8. 缓存回写状态机

### 8.1 状态

- `Queued`
- `Processed`
- `Dropped`
- `Closed`

### 8.2 来源

`BillingCacheService` 维护一个异步工作池：

- 队列未满 -> `Queued`
- worker 执行 -> `Processed`
- 队列满 -> `Dropped`
- 服务停止 -> `Closed`

### 8.3 设计意义

缓存回写不是强一致路径，而是：

> 请求完成后的热缓存同步层。

---

## 9. 通知状态机

### 9.1 余额通知

触发条件：

- oldBalance >= threshold
- newBalance < threshold

状态变化：

- `AboveThreshold` -> `CrossedDownward` -> `Notified`

### 9.2 account quota 通知

触发条件：

- 当前用量跨过阈值

状态变化：

- `BelowThreshold` -> `CrossedUpward` -> `Notified`

### 9.3 设计意义

通知状态机只负责“跨阈值事件”，不负责具体扣费。

---

## 10. 总状态转移图

```text
Request Completed
  -> Calculate Cost
  -> Build UsageLog
  -> Apply Billing
      -> User Balance Deducted OR Subscription Usage Incremented
      -> APIKey Quota Used Updated
      -> APIKey RateLimit Updated
      -> Account Quota Updated
  -> Queue Cache Writes
  -> Trigger Balance/Quota Notifications
  -> Done
```

若中途出现错误：

```text
Apply Billing Failed
  -> fallback / retry / degraded mode
  -> still record usage log when possible
```

---

## 11. 结论

Sub2API 的计费状态机是“多对象联动”的，而不是单对象的。

最关键的状态字段是：

- `User.Balance`
- `UserSubscription.{Status, ExpiresAt, Daily/Weekly/MonthlyUsage}`
- `APIKey.{Quota, QuotaUsed, Status, Usage5h/1d/7d}`
- `Account.{Status, RateLimitResetAt, OverloadUntil, TempUnschedulableUntil, Extra.model_rate_limits}`

核心状态裁决点是：

- `BillingCacheService.CheckBillingEligibility`
- `applyUsageBilling`
- `Account.IsSchedulable()`

