# Sub2API 限速与调度约束调研

## 1. 总体结论

Sub2API 对“上游 account 调用限制”不是单一限流器，而是一个多层组合系统。

它至少同时包含以下几层：

1. 入口接口限流
   主要针对注册、登录、验证码等平台接口。
2. API Key / 用户 / 分组侧额度限制
   限制某个消费者的总调用速率和成本。
3. account 侧并发控制
   防止同一上游账号同时承载过多请求。
4. account 侧 RPM / 会话数 / 窗口费用限制
   控制单账号在分钟级、5h 窗口或 session 维度的承载能力。
5. 上游错误驱动的冷却与摘除
   例如 429、403、529、超时、Antigravity INTERNAL 500。
6. 模型级限流
   不是整个账号都不可用，而是“该账号上的某个模型暂时不可调度”。

所以更准确地说，这个系统做的不是传统意义上的“rate limiter”，而是：

> 一个以账号可调度性为核心的多维约束系统。

## 2. 关键模块

限速与约束相关的核心模块主要是：

- [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1)
- [backend/internal/service/concurrency_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/concurrency_service.go:1)
- [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:1)
- [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1)
- [backend/internal/service/gemini_quota.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gemini_quota.go:1)
- [backend/internal/service/model_rate_limit.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/model_rate_limit.go:1)
- [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1)
- [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:1)
- [backend/internal/service/user_msg_queue_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_msg_queue_service.go:1)

如果按职责划分：

- `RateLimitService`
  负责错误驱动冷却、Gemini 配额预检查、403/429/529/timeout 处理。
- `ConcurrencyService`
  负责账号和用户级并发槽位管理。
- `GatewayService` / `OpenAIGatewayService`
  在调度前真正执行“是否允许选这个账号”的判断。
- `BillingCacheService`
  负责 API Key / 用户 / 分组侧额度与 RPM 消费状态。
- `Account`
  提供“账号当前是否仍可调度”的本地判断逻辑。

## 3. 限制不是只在一个地方发生

一个账号是否能被选中，至少会经过这些判断：

```text
账号是否 active
-> 是否 schedulable
-> 是否 expired
-> 是否 overload 冷却中
-> 是否 rate_limit_reset_at 尚未恢复
-> 是否 temp_unschedulable
-> 是否账号总/日/周 quota 超限
-> 是否模型级 rate limit 命中
-> 是否 RPM 超限
-> 是否窗口费用超限
-> 是否 session 数超限
-> 是否并发槽位已满
```

所以“限速”在这个项目里本质上是“账号可调度性裁决”。

## 4. 第一层：平台入口限流

这层不是上游 account 限制，但属于系统的外层限速。

在 [backend/internal/server/routes/auth.go](/Users/gaorx/Works/my/sub2api/backend/internal/server/routes/auth.go:1) 中：

- `register`
- `login`
- `login/2fa`
- `send-verify-code`
- `refresh`
- `validate-promo-code`
- `forgot-password`
- `reset-password`

都挂了 Redis 限流器。

特点：

- 针对高风险入口
- Redis 故障时多数采用 fail-close
- 主要保护平台自身，不直接参与账号调度

## 5. 第二层：消费者侧限制

消费者侧不是限制 account，而是限制“谁在消费”。

### 5.1 API Key 配额与窗口速率

见 [backend/internal/service/api_key.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/api_key.go:1)。

API Key 具备：

- 总额度 `Quota`
- 5h 窗口额度 `RateLimit5h`
- 1d 窗口额度 `RateLimit1d`
- 7d 窗口额度 `RateLimit7d`

算法：

- 固定窗口
- `Window5hStart` / `Window1dStart` / `Window7dStart` 记录窗口起点
- 若窗口过期，则对应 usage 视为 0
- 否则比较当前 usage 是否超限

本质：

- 这是“消费端速率/成本限制”
- 不是上游账号限制，但会阻止请求进入 account 调度

### 5.2 分组 RPM / 用户 RPM

在 [backend/internal/service/billing_cache_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/billing_cache_service.go:1) 里定义了：

- `ErrGroupRPMExceeded`
- `ErrUserRPMExceeded`

项目支持：

- 分组级 RPM 限制
- 用户级 RPM 限制

这些限制依赖 Redis 分钟计数器：

- `rpm:ug:{userID}:{groupID}:{minute}`
- `rpm:u:{userID}:{minute}`

算法：

- 固定 1 分钟窗口
- 当前分钟内 `INCR`
- 超过阈值直接拒绝

### 5.3 余额 / 订阅配额

`BillingCacheService` 还会检查：

- 用户余额是否足够
- 某个 group 上的 subscription 是否有效
- subscription 的日/周/月配额是否超限

这层限制的是“这个用户/这个 key 是否还能继续消费”。

## 6. 第三层：账号级并发限制

核心在 [backend/internal/service/concurrency_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/concurrency_service.go:1)。

### 6.1 结构

系统同时限制：

- `account` 并发
- `user` 并发

其底层 Redis 结构是：

- `concurrency:account:{accountID}` -> `ZSET`
- `concurrency:user:{userID}` -> `ZSET`

每个成员是一个 `requestID`，score 是时间戳。

### 6.2 算法

不是 token bucket / leaky bucket，而是：

> 基于有序集合活跃槽位数的并发门控。

具体做法：

1. 先清理过期槽位
   `ZREMRANGEBYSCORE`
2. 查看当前槽位数
   `ZCARD`
3. 若 `< maxConcurrency`，则写入当前请求槽位
4. 请求结束后显式 `ZREM`

这是典型的“占坑式并发控制”。

### 6.3 特点

- 适合长连接 / 长流式请求
- 比普通 QPS 限流更贴近 LLM 网关场景
- TTL 兜底可以处理异常退出未释放槽位

### 6.4 等待队列

除了并发槽位，还存在：

- 用户等待队列
- 账号等待队列

本质是单独的 Redis 计数器，不是严格排队队列。

作用：

- 限制“等待中的请求数”别无限堆积
- 若等待数超过阈值，直接拒绝，不继续排队

所以它是：

> 有界等待，而不是无限排队。

## 7. 第四层：账号自身可调度状态

核心在 [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:107) 的 `IsSchedulable()`。

一个账号会因为以下状态而不可调度：

- `status != active`
- `schedulable == false`
- 已过期且 `auto_pause_on_expired`
- `overload_until` 还没到
- `rate_limit_reset_at` 还没到
- `temp_unschedulable_until` 还没到
- `quota` 超限（API Key / Bedrock 类账号）

也就是说，很多限速/冷却最终都会折叠成：

- 设置 `rate_limit_reset_at`
- 设置 `overload_until`
- 设置 `temp_unschedulable_until`
- 设置 `status=error`

这几个字段就是账号调度状态机的关键落点。

## 8. 第五层：Gemini 配额预检查

核心在 [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:300) 的：

- `PreCheckUsage`
- `PreCheckUsageBatch`

### 8.1 目标

在真正打到 Gemini 上游前，先根据本地 usage log 判断：

- 这个账号今天是否已经达到 RPD
- 这个账号当前分钟是否已经达到 RPM

### 8.2 算法

不是 Redis 计数器，而是：

- 从 usage log 聚合近期请求数
- 做本地缓存 1 分钟
- 单账号或批量预检查

支持两类配额：

- shared pool
- per-model pool

### 8.3 为什么这么做

因为 Gemini 配额更多是“账号日/分钟能力”而不是简单 QPS。  
预检查的目的不是精确结算，而是：

> 减少明显必然失败的上游请求，避免把 429 压到上游。

### 8.4 命中后的行为

若达到 RPD/RPM：

- 返回 `false`
- 当前账号在本次调度中被跳过
- 不会直接把账号标成 `rate_limited`

这很重要：  
它是“本地保守跳过”，不是“上游已确认限流”。

## 9. 第六层：模型级限流

核心在 [backend/internal/service/model_rate_limit.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/model_rate_limit.go:1)。

### 9.1 含义

不是整个账号都不能用，而是：

> 某个账号上的某个模型，暂时不能再调度。

这在 Antigravity 上尤其重要。

### 9.2 存储方式

存放在 `Account.Extra["model_rate_limits"]` 中。

每个模型 scope 下记录：

- `rate_limit_reset_at`

### 9.3 判断方式

请求某个模型时：

1. 先算出实际模型 key
   - 对 Antigravity 还会考虑 thinking suffix
2. 查该模型是否仍处于限流时间窗内
3. 若未恢复，则该账号对这个模型不可调度

### 9.4 适用场景

- 某模型被上游单独限流
- 多模型共享一个账号，但不能因为一个模型受限就把整个账号摘除

这属于非常精细的调度约束。

## 10. 第七层：429 限流处理

核心在 [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:824) 的 `handle429`。

### 10.1 基本思想

收到上游 429 后，不是简单地“重试一下”，而是尽量推断：

- 限流持续到什么时候
- 是账号级限流还是模型级限流
- 是真实 rate limit 还是非严格意义的 429

### 10.2 OpenAI

优先从响应头解析：

- Codex 相关 limit headers

算法：

- 计算 5h/7d 哪个窗口真正耗尽
- 选取对应 reset time
- 写入 `rate_limit_reset_at`

### 10.3 Anthropic

读取 per-window 头：

- 5h
- 7d

算法：

- 判断哪个窗口 exceeded
- 优先使用对应窗口 reset time
- 同时更新 session window

### 10.4 Gemini / Antigravity

尝试从响应体解析 reset time。

### 10.5 无法解析 reset time 时

调用 `apply429FallbackRateLimit`：

- 用默认或配置的 fallback cooldown
- 直接把账号标记为 rate-limited 到某个时刻

### 10.6 算法特征

这不是令牌桶，而是：

> 基于上游反馈时间窗的冷却式限流。

也可以理解为：

- 上游告诉你何时恢复
- 本地把这个恢复时间持久化
- 调度器在此之前跳过该账号

## 11. 第八层：403 禁止访问处理

核心在 [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:704)。

### 11.1 普通平台

403 通常直接视为认证/权限问题：

- 调 `SetError`
- 永久摘除账号

### 11.2 OpenAI 403

OpenAI 特殊处理：

- 先递增连续 403 计数器
- 若达到阈值 3 次 -> `SetError` 永久摘除
- 若未达阈值 -> `SetTempUnschedulable`，临时冷却 10 分钟

这说明 OpenAI 403 采用的是：

> 渐进式惩罚算法

而不是一次 403 直接封号。

### 11.3 Antigravity 403

区分：

- validation required
- violation
- generic forbidden

处理方式基本都偏永久禁用。

## 12. 第九层：529 / overload 处理

在 `RateLimitService.handle529` 中，529 会被视为：

- 服务过载
- 应进入短期 overload cooldown

最终落地到：

- `overload_until`

所以 529 的语义不是认证失败，也不是额度耗尽，而是：

> 上游暂时过载，账号短时摘除。

## 13. 第十层：临时不可调度规则

核心在：

- [backend/internal/service/temp_unsched.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/temp_unsched.go:1)
- [backend/internal/service/ratelimit_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ratelimit_service.go:1558)

### 13.1 配置方式

账号可以配置：

- `temp_unschedulable_enabled`
- `temp_unschedulable_rules`

规则包含：

- `error_code`
- `keywords`
- `duration_minutes`
- `description`

### 13.2 算法

当错误码和关键词匹配：

- 设置 `temp_unschedulable_until`
- 设置原因
- Redis 侧也会缓存状态

所以这是一种：

> 基于错误模式匹配的可配置冷却算法。

与硬编码的 429/403 不同，它允许管理员把某类上游错误映射成临时摘除。

## 14. 第十一层：超时惩罚

核心在 `RateLimitService.HandleStreamTimeout`。

当流式请求超时或相关异常触发时，系统会：

- 递增 timeout counter
- 根据策略设置 temp unschedulable
- 或在更严重情况下走 error / disable 路径

所以超时不是只记录日志，而是直接参与账号可调度性。

## 15. 第十二层：Antigravity 特殊限速策略

Antigravity 是最复杂的一条链路。

核心在 [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:1)。

### 15.1 429 / 503 智能重试

它并不是一律切账号，而是根据上游返回的 retryDelay 决策：

- retryDelay < 7s
  等待后在同账号上智能重试
- retryDelay >= 7s
  认为这个模型进入了更长时间限流
  - 给模型设置限流
  - 清理 sticky session
  - 切换账号

这是一个非常明确的阈值算法。

### 15.2 URL 级限流

某些响应被识别为 URL 级别限流时：

- 优先切换 base URL
- 不一定立即放弃账号

### 15.3 MODEL_CAPACITY_EXHAUSTED

如果是模型容量耗尽：

- 可能采用全局 cooldown 去重
- 避免同一模型被多个 goroutine 同时疯狂重试

### 15.4 INTERNAL 500 渐进惩罚

见 [backend/internal/service/antigravity_internal500_penalty.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_internal500_penalty.go:1)

算法：

- 第 1 轮连续 INTERNAL 500 -> 临时不可调度 30 分钟
- 第 2 轮 -> 临时不可调度 2 小时
- 第 3 轮及以上 -> 永久禁用

这是一个典型的：

> 分级惩罚 / escalation 策略

## 16. 第十三层：重试与退避

在 [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:3792) 中，普通上游重试采用：

- 最大尝试次数 `5`
- 指数退避
- `300ms * 2^(n-1)`
- 最大退避 `3s`
- 总重试预算 `10s`

这是一套标准的：

> capped exponential backoff

但它不是账户限速器本身，而是临时错误时的请求侧缓冲机制。

## 17. 第十四层：用户消息串行队列（UMQ）

核心在 [backend/internal/service/user_msg_queue_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_msg_queue_service.go:1)。

### 17.1 串行锁

对真实用户消息，系统可启用账号级串行化：

- 账号同一时刻只允许一个真实用户消息推进

### 17.2 RPM 感知延迟

根据当前 RPM 负载，计算延迟：

- ratio < 0.5 -> 最小延迟
- 0.5 <= ratio < 0.8 -> 线性插值
- ratio >= 0.8 -> 最大延迟

最后再加 ±15% 抖动。

这是一种：

> 基于负载比例的自适应延迟算法

不是简单拒绝，而是通过延迟平滑流量。

## 18. 第十五层：Gateway 真实筛选逻辑

在 `GatewayService` 和 `OpenAIGatewayService` 里，账号筛选顺序大致是：

1. 账号活跃性
2. 平台匹配
3. 模型支持
4. 模型级限流未命中
5. quota 未超限
6. window cost 可调度
7. RPM 可调度
8. session 限制通过
9. account concurrency slot 获取成功

所以一个账号在调度时，不只是“并发是否满”，而是一个多条件联合判定。

## 19. 这里用到的主要算法总结

### 19.1 并发控制

- 算法：活跃槽位计数
- 结构：`ZSET`
- 适用对象：账号 / 用户

### 19.2 RPM

- 算法：固定 1 分钟窗口计数
- 结构：Redis `INCR + EXPIRE`
- 适用对象：账号 / 用户 / 分组

### 19.3 API Key 额度窗口

- 算法：固定窗口
- 窗口：5h / 1d / 7d
- 结构：DB 字段 + Redis Hash 缓存

### 19.4 Gemini 配额预检查

- 算法：usage log 聚合 + 1 分钟本地缓存
- 窗口：分钟 / 每日
- 适用对象：Gemini account

### 19.5 429 冷却

- 算法：基于上游 reset time 的 cooldown
- 落点：`rate_limit_reset_at`

### 19.6 529 冷却

- 算法：固定过载冷却
- 落点：`overload_until`

### 19.7 403 渐进惩罚

- 算法：计数阈值 + 临时冷却 + 永久禁用
- 适用对象：OpenAI 403

### 19.8 临时不可调度规则

- 算法：错误码 + 关键词匹配
- 落点：`temp_unschedulable_until`

### 19.9 Antigravity 模型限流

- 算法：基于 retryDelay 阈值的模型级摘除
- 适用对象：模型，而非整个账号

### 19.10 指数退避

- 算法：exponential backoff with cap
- 用途：请求重试，而不是账号配额管理

## 20. 最关键的设计思想

Sub2API 并没有把“限制上游 account 调用”理解成一个 `rate_limit(account_id)` 函数。

它的思路是：

> 根据账号当前状态、近期错误、窗口配额、实时并发、会话数、RPM 和模型能力，决定这个账号此刻是否还能被调度。

所以“限速”在这个系统里最终表现为两类结果：

1. 本次请求不选这个账号
2. 一段时间内都不再选这个账号或这个模型

## 21. 结论

如果只用一句话总结：

> Sub2API 对上游 account 的限制采用的是“多层门控 + 状态驱动冷却 + 平台特化策略”的组合方案，而不是单一令牌桶或漏桶。

其中最重要的状态字段是：

- `rate_limit_reset_at`
- `overload_until`
- `temp_unschedulable_until`
- `status`
- `model_rate_limits`

最重要的运行时控制器是：

- `RateLimitService`
- `ConcurrencyService`
- `GatewayService` / `OpenAIGatewayService`

如果你后面还要继续深入，我建议下一步再补一份：

- “账号调度状态机”专题

把 `active -> temp_unsched -> rate_limited -> overloaded -> error` 这些状态转移单独画出来，会更容易看清整个系统的运行逻辑。

