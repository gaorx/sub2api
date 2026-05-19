# Sub2API 计费数据流调研

## 1. 总体结论

Sub2API 的计费数据流是一个“请求完成后再结算”的链路。

简化后：

```text
上游响应
 -> 解析 usage
 -> 计算 cost
 -> 生成 UsageLog
 -> 写入统一 billing command
 -> 更新 DB
 -> 更新 Redis cache
 -> 发送通知
```

数据流的核心原则：

- 事实数据先落库
- 热缓存异步回写
- 通知异步发送
- 失败时尽量 degrade，而不是阻塞主请求

---

## 2. 主数据对象

一次计费涉及的主数据对象：

- `UsageLog`
- `UsageBillingCommand`
- `UsageBillingApplyResult`
- `User`
- `APIKey`
- `Group`
- `Account`
- `UserSubscription`
- `CostBreakdown`

其中：

- `UsageLog`
  是审计与统计事实表。
- `UsageBillingCommand`
  是一次请求的原子扣费命令。
- `UsageBillingApplyResult`
  是扣费后的状态回传。
- `CostBreakdown`
  是费用计算结果。

---

## 3. 数据流总览

```text
1. 请求转发完成
2. 解析 token / image / service tier / model
3. Compute cost
4. Build UsageLog
5. Build UsageBillingCommand
6. Apply via UsageBillingRepository
7. Return UsageBillingApplyResult
8. Queue Redis cache writes
9. Trigger balance/quota notifications
```

---

## 4. 从上游响应到 UsageLog

### 4.1 输入来源

上游响应里可能包含：

- 输入 token
- 输出 token
- cache read / cache creation token
- image output token
- service tier
- reasoning effort
- response duration
- first token latency
- upstream model

### 4.2 解析后得到 `Result`

Gateway 侧的 `ForwardResult` 或 `OpenAIForwardResult` 会提供：

- `Usage`
- `Model`
- `UpstreamModel`
- `BillingModel`
- `ServiceTier`
- `ReasoningEffort`
- `Stream`
- `Duration`
- `ImageCount`
- `ImageSize`

### 4.3 构造 UsageLog

UsageLog 会填入：

- user / api key / account / group / subscription
- model / requested_model / upstream_model
- token counts
- cost breakdown
- billing mode
- stream / duration / first_token_ms
- request metadata

它是“计费事实”的主表。

---

## 5. 从 UsageLog 到 UsageBillingCommand

### 5.1 目的

`UsageBillingCommand` 用于把“一次请求”包装成一个可幂等应用的扣费命令。

### 5.2 关键字段

- `RequestID`
  一次请求的幂等 ID
- `RequestFingerprint`
  结合请求 payload / 关键字段构建的指纹
- `UserID`
- `AccountID`
- `APIKeyID`
- `SubscriptionID`
- `BalanceCost`
- `SubscriptionCost`
- `APIKeyQuotaCost`
- `APIKeyRateLimitCost`
- `AccountQuotaCost`

### 5.3 Normalize

`Normalize()` 会：

- trim requestID
- 若 fingerprint 为空，则自动构建

### 5.4 设计意义

这一步把计费从“日志记录”变成了“幂等结算命令”。

---

## 6. 数据库应用层

### 6.1 统一 Apply

`UsageBillingRepository.Apply()` 是主结算入口。

它会在一个事务里完成：

- 余额扣减
- 订阅 usage 增长
- APIKey quota 增长
- APIKey rate limit usage 增长
- account quota 增长

### 6.2 返回值

`UsageBillingApplyResult` 包含：

- `Applied`
- `APIKeyQuotaExhausted`
- `NewBalance`
- `QuotaState`

这些结果会被后续流程继续使用：

- `NewBalance` 用于余额通知
- `QuotaState` 用于 account quota 通知
- `APIKeyQuotaExhausted` 用于失效 auth cache

---

## 7. 成功后的缓存回写流

### 7.1 余额模式

如果是余额模式：

```text
DB 扣余额
 -> QueueDeductBalance(userID, actualCost)
 -> Redis: billing:balance:{userID}
```

### 7.2 订阅模式

如果是订阅模式：

```text
DB 增加订阅用量
 -> QueueUpdateSubscriptionUsage(userID, groupID, actualCost)
 -> Redis: billing:sub:{userID}:{groupID}
```

### 7.3 API Key rate limit

若 API Key 配置了 rate limits：

```text
DB 增加 rate limit usage
 -> QueueUpdateAPIKeyRateLimitUsage(apiKeyID, actualCost)
 -> Redis: apikey:rate:{keyID}
```

### 7.4 account quota

account quota 主要是 DB 计数，不是主 Redis 缓存回写对象。

---

## 8. 通知数据流

### 8.1 余额低通知

触发链路：

```text
ApplyUsageBilling 返回 NewBalance
 -> reconstruct oldBalance
 -> CheckBalanceAfterDeduction
 -> 判断是否跨阈值
 -> 发邮件
```

### 8.2 account quota 通知

触发链路：

```text
ApplyUsageBilling 返回 QuotaState
 -> CheckAccountQuotaAfterIncrement
 -> 计算日/周/总阈值
 -> 判断是否跨阈值
 -> 发邮件
```

---

## 9. 简易模式数据流

当系统处于 `simple` 模式时：

- 仍然会记录 usage log
- 但不会真正扣费
- 不会走完整的 billing apply

这时数据流变成：

```text
Request Completed
 -> UsageLog
 -> Best-effort write
 -> lastUsed 更新
 -> 结束
```

---

## 10. 失败与回退数据流

### 10.1 `UsageBillingRepository` 不可用

如果统一 billing repo 不可用：

- 走 legacy fallback
- 直接调用 repo / cache 的单步更新

### 10.2 Cache 写队列满

如果 `BillingCacheService` 的队列满：

- 关键路径回退同步写
- 非关键任务丢弃并打日志

### 10.3 日志写失败

如果 usage log best-effort 写失败：

- 不阻断用户请求
- 但会记录 warning

---

## 11. 计费数据流的并发控制

这个系统避免在请求热路径中进行大量同步写 Redis 的方式是：

- 统一 billing repo 负责 DB 原子事务
- `BillingCacheService` 负责异步 cache 回写
- 通知异步执行
- `DeferredService` 负责 lastUsed 更新

也就是说，数据流设计是：

> 主链路同步，副链路异步。

---

## 12. 数据流和状态机的对应关系

### 12.1 User

```text
oldBalance -> newBalance
```

### 12.2 Subscription

```text
usage + cost
```

### 12.3 APIKey

```text
quota_used + cost
rate_limit_usage + cost
status maybe quota_exhausted
```

### 12.4 Account

```text
quota_used + cost
```

---

## 13. 一次完整请求的字段流

```text
request body
 -> parsed request
 -> upstream result
 -> token usage
 -> cost breakdown
 -> usage log
 -> billing command
 -> billing apply result
 -> cache update
 -> notification
```

---

## 14. 最重要的设计点

### 14.1 事实表优先

UsageLog 是审计与分析的核心事实表。

### 14.2 结算命令幂等

`RequestID + RequestFingerprint` 让重复请求不会重复扣费。

### 14.3 缓存回写异步化

Redis 只是热缓存，不是事实源。

### 14.4 通知不阻断主流程

余额提醒和 quota 提醒都在异步 goroutine 中完成。

---

## 15. 结论

Sub2API 的计费数据流可以概括为：

```text
上游响应
 -> 计算 cost
 -> 生成 UsageLog
 -> 原子扣费
 -> 异步缓存回写
 -> 异步通知
```

这条链路的核心是：

- `UsageLog`
- `UsageBillingCommand`
- `UsageBillingApplyResult`
- `BillingCacheService`
- `BalanceNotifyService`

