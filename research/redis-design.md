# Sub2API Redis 使用与 Key 设计调研

## 1. 总体结论

Sub2API 对 Redis 的使用不是“简单缓存一下数据库结果”，而是覆盖了四类职责：

1. 短期缓存
   例如余额、订阅、API Key 鉴权结果、仪表盘数据。
2. 运行时状态
   例如 sticky session、并发槽位、会话限制、RPM 计数器、临时不可调度状态。
3. 分布式协调
   例如 leader lock、Pub/Sub 失效通知、刷新锁、兑换锁。
4. 轻量级事件/配额状态
   例如 websearch provider quota、密码重置冷却、验证码发送频率。

因此 Redis 在 Sub2API 中更接近“控制平面存储 + 热路径缓存”，而不是普通旁路缓存。

## 2. 设计风格

从 key 设计和实现方式看，项目有几条明显风格：

- key 前缀按业务域划分，命名非常直接
  例如 `billing:*`、`sched:*`、`concurrency:*`、`ops:*`
- 大部分 key 都是单值字符串或 Hash，少量用 Set / Sorted Set
- 需要原子语义时倾向于 Lua 脚本
- 多实例一致性依赖 Redis 作为共享状态
- 部分高频配置类缓存采用“Redis + 进程内 L1 cache + Pub/Sub 刷新”
- TTL 普遍明确，少量基础快照 key 采用无 TTL 持久化

## 3. Redis 在后端中的主要角色

### 3.1 认证与用户侧

- 邮箱验证码
- 找回密码 token
- refresh token 存储
- TOTP setup/login 临时会话
- API Key 鉴权缓存

### 3.2 网关运行时

- sticky session
- OAuth access token 缓存
- OAuth 刷新锁
- 账号并发槽位
- 用户/账号等待队列计数
- 会话限制
- RPM 计数器
- 临时不可调度状态
- 403 / timeout / internal500 计数器

### 3.3 计费与配额

- 用户余额缓存
- 用户订阅窗口缓存
- API Key 速率额度窗口缓存
- WebSearch provider 月度额度计数

### 3.4 运维与后台任务

- 调度快照
- 仪表盘缓存
- 配置缓存刷新通知
- 各类 ops leader lock
- 定时报表上次执行时间

## 4. Key 命名约定

项目没有统一的中央 key registry，但从代码里可以总结出以下约定：

- `xxx:yyy:{id}`
  最常见的层级式 key
- `xxx:yyy:{id}:{window}`
  时间窗口类计数器
- `sched:*`
  调度快照子系统专用
- `ops:*`
  运维后台和任务协调专用
- `oauth:*`
  OAuth token 和刷新锁
- `apikey:*`
  API Key 相关缓存或额度状态

数据结构选择也比较固定：

- `STRING`
  单值缓存、锁、时间戳、计数器
- `HASH`
  订阅窗口和 API Key 额度窗口
- `SET`
  token 集、bucket 集、flagged hash 集
- `ZSET`
  并发槽位、活跃会话、调度快照成员顺序
- `Pub/Sub channel`
  缓存失效广播

## 5. 逐类 Key 设计

## 5.1 API Key 相关

来源：

- [backend/internal/repository/api_key_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/api_key_cache.go:1)

### `apikey:ratelimit:{userID}`

用途：

- API Key 创建尝试次数限制

结构：

- `STRING`

值：

- 当前用户创建 API Key 的尝试次数

TTL：

- 24 小时

主要操作：

- `INCR`
- `EXPIRE`
- `GET`
- `DEL`

### `apikey:auth:{apiKey}`

用途：

- API Key 鉴权结果缓存

结构：

- `STRING`，内容为 JSON 序列化的 `APIKeyAuthCacheEntry`

值包含：

- 绑定的用户/分组
- 配额信息
- 鉴权热路径需要的快照

TTL：

- 由调用方传入，通常带 jitter

配套 Pub/Sub：

- channel: `auth:cache:invalidate`

用途：

- 多实例间广播某个 API Key 鉴权缓存需要失效

### 备注

`api_key_cache.go` 里还有两个方法：

- `IncrementDailyUsage`
- `SetDailyUsageExpiry`

它们直接把传入的 `apiKey string` 当作 Redis key 使用，没有额外前缀封装。  
从当前代码看，这更像遗留/兼容接口，不是当前 Redis key 体系的主设计点。

## 5.2 计费与配额缓存

来源：

- [backend/internal/repository/billing_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/billing_cache.go:1)

### `billing:balance:{userID}`

用途：

- 用户余额缓存

结构：

- `STRING`

值：

- 用户当前余额，浮点数文本

TTL：

- 约 5 分钟，带最多 30 秒负向 jitter

设计意图：

- 降低余额查询压力
- 用 jitter 防止缓存雪崩

### `billing:sub:{userID}:{groupID}`

用途：

- 用户在某个分组上的订阅窗口缓存

结构：

- `HASH`

字段：

- `status`
- `expires_at`
- `daily_usage`
- `weekly_usage`
- `monthly_usage`
- `version`

TTL：

- 约 5 分钟，带 jitter

特点：

- `UpdateSubscriptionUsage` 使用 Lua 原子递增三个 usage 字段

### `apikey:rate:{keyID}`

用途：

- API Key 额度/速率窗口缓存

结构：

- `HASH`

字段：

- `usage_5h`
- `usage_1d`
- `usage_7d`
- `window_5h`
- `window_1d`
- `window_7d`

TTL：

- 7 天

特点：

- Lua 脚本会按窗口是否过期决定“累加”还是“重置为本次 cost”
- 语义上是对数据库额度窗口逻辑的 Redis 加速版

## 5.3 Sticky Session

来源：

- [backend/internal/repository/gateway_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/gateway_cache.go:1)

### `sticky_session:{groupID}:{sessionHash}`

用途：

- 记录某个会话在某个分组下绑定到哪个 account

结构：

- `STRING`

值：

- `accountID`

TTL：

- 调用方传入
- 常见值是 1 小时左右

用途说明：

- 让同一 session 后续请求尽量命中同一账号
- 保持会话上下文稳定

## 5.4 OAuth Token 与刷新锁

来源：

- [backend/internal/repository/gemini_token_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/gemini_token_cache.go:1)

### `oauth:token:{cacheKey}`

用途：

- 缓存 OAuth access token

结构：

- `STRING`

值：

- access token 明文

TTL：

- 调用方按 token 剩余生命周期设置

### `oauth:refresh_lock:{cacheKey}`

用途：

- 防止多实例/多协程同时刷新同一账号 token

结构：

- `STRING`

值：

- 固定值 `1`

写入方式：

- `SETNX + TTL`

语义：

- 典型分布式短锁

## 5.5 身份信息缓存

来源：

- [backend/internal/repository/identity_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/identity_cache.go:1)

### `fingerprint:{accountID}`

用途：

- 账号身份指纹缓存

结构：

- `STRING(JSON)`

值：

- `Fingerprint` 对象

TTL：

- 7 天

### `masked_session:{accountID}`

用途：

- 缓存脱敏后的 session ID

结构：

- `STRING`

TTL：

- 15 分钟

## 5.6 并发槽位与等待队列

来源：

- [backend/internal/repository/concurrency_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/concurrency_cache.go:1)

这是项目里最典型的“Redis 作为运行时控制平面”的实现之一。

### `concurrency:account:{accountID}`

用途：

- 跟踪某个账号当前占用的并发槽位

结构：

- `ZSET`

member：

- `requestID`

score：

- Redis 服务器时间戳（秒）

TTL：

- 默认 15 分钟，可配置

特点：

- Lua 脚本里先 `ZREMRANGEBYSCORE` 清理过期槽位
- 再 `ZCARD` 判断是否还能获取槽位

### `concurrency:user:{userID}`

用途：

- 跟踪某个用户当前占用的并发槽位

结构：

- `ZSET`

语义：

- 与账号级并发槽位逻辑完全类似，只是维度换成用户

### `concurrency:wait:{userID}`

用途：

- 用户级等待队列长度计数

结构：

- `STRING`

值：

- 当前等待数

TTL：

- 等待队列 TTL，通常与 slot TTL 或 fallback wait timeout 对齐

### `wait:account:{accountID}`

用途：

- 账号级等待队列长度计数

结构：

- `STRING`

设计特点：

- 每次 `INCR` 都会刷新 TTL，避免长流量场景下等待队列 key 提前失效

### 额外说明

并发控制子系统还会通过 `SCAN` 扫描这些 key，用于：

- 启动时清理非当前进程前缀的旧槽位
- 清理僵尸槽位

## 5.7 会话限制与窗口费用

来源：

- [backend/internal/repository/session_limit_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/session_limit_cache.go:1)

### `session_limit:account:{accountID}`

用途：

- 跟踪账号级活跃会话数

结构：

- `ZSET`

member：

- `sessionUUID`

score：

- 最近活跃时间戳

TTL：

- `idleTimeout + 60s`

特点：

- 用 `ZREMRANGEBYSCORE` 清除超时会话
- 可实现最大活跃 session 数控制

### `window_cost:account:{accountID}`

用途：

- 缓存账号 5h 窗口费用

结构：

- `STRING`

TTL：

- 30 秒

用途说明：

- 减少频繁聚合 DB 成本统计的开销

## 5.8 RPM 计数器

来源：

- [backend/internal/repository/rpm_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/rpm_cache.go:1)
- [backend/internal/repository/user_rpm_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/user_rpm_cache.go:1)

### `rpm:{accountID}:{minuteTimestamp}`

用途：

- 账号级每分钟请求数计数

结构：

- `STRING`

TTL：

- 120 秒

特点：

- 使用 Redis `TIME` 获取服务器时间，避免多实例时间漂移
- 使用 `TxPipeline(INCR + EXPIRE)` 保证原子性

### `rpm:ug:{userID}:{groupID}:{minuteTimestamp}`

用途：

- 用户在某个分组上的每分钟请求数计数

结构：

- `STRING`

TTL：

- 120 秒

### `rpm:u:{userID}:{minuteTimestamp}`

用途：

- 用户级每分钟请求数计数

结构：

- `STRING`

TTL：

- 120 秒

## 5.9 Redeem 相关

来源：

- [backend/internal/repository/redeem_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/redeem_cache.go:1)

### `redeem:ratelimit:{userID}`

用途：

- 兑换码尝试频率限制

结构：

- `STRING`

TTL：

- 24 小时

### `redeem:lock:{code}`

用途：

- 兑换码分布式锁

结构：

- `STRING`

实现：

- `SETNX + TTL`

语义：

- 防止同一个兑换码被并发重复核销

## 5.10 Refresh Token 相关

来源：

- [backend/internal/repository/refresh_token_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/refresh_token_cache.go:1)

### `refresh_token:{tokenHash}`

用途：

- refresh token 主记录

结构：

- `STRING(JSON)`

值：

- `RefreshTokenData`

TTL：

- token 生命周期

### `user_refresh_tokens:{userID}`

用途：

- 某个用户持有的 refresh token hash 集合

结构：

- `SET`

值：

- `tokenHash`

TTL：

- 与 refresh token 生命周期一致

### `token_family:{familyID}`

用途：

- refresh token family 集合

结构：

- `SET`

用途说明：

- 用于同族 token 的吊销、防重放控制

## 5.11 Email / Password Reset / Notify Code

来源：

- [backend/internal/repository/email_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/email_cache.go:1)

### `verify_code:{email}`

用途：

- 注册/登录邮箱验证码

结构：

- `STRING(JSON)`

值：

- `VerificationCodeData`

### `notify_verify:{email}`

用途：

- 通知邮箱验证验证码

结构：

- `STRING(JSON)`

### `password_reset:{email}`

用途：

- 找回密码 token

结构：

- `STRING(JSON)`

### `password_reset_sent:{email}`

用途：

- 找回密码邮件冷却标记

结构：

- `STRING`

值：

- 固定值 `1`

### `notify_code_user_rate:{userID}`

用途：

- 用户级通知邮箱验证码发送频率计数

结构：

- `STRING`

特点：

- `INCR` 后总是补 `EXPIRE`，避免进程在 `INCR` 与 `EXPIRE` 间崩溃造成孤儿 key

## 5.12 TOTP 相关

来源：

- [backend/internal/repository/totp_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/totp_cache.go:1)

### `totp:setup:{userID}`

用途：

- TOTP 开通流程中的临时 setup session

结构：

- `STRING(JSON)`

### `totp:login:{tempToken}`

用途：

- TOTP 登录二阶段临时会话

结构：

- `STRING(JSON)`

### `totp:attempts:{userID}`

用途：

- TOTP 验证失败次数

结构：

- `STRING`

TTL：

- 15 分钟

## 5.13 调度快照子系统

来源：

- [backend/internal/repository/scheduler_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/scheduler_cache.go:1)

这是项目中另一个非常重要的 Redis 子系统。

### `sched:buckets`

用途：

- 所有调度 bucket 的集合

结构：

- `SET`

成员：

- `bucket.String()` 结果

### `sched:outbox:watermark`

用途：

- scheduler outbox 消费水位

结构：

- `STRING`

### `sched:acc:{accountID}`

用途：

- account 全量调度快照

结构：

- `STRING(JSON)`

TTL：

- 无 TTL，持久化

### `sched:meta:{accountID}`

用途：

- account 元信息快照

结构：

- `STRING(JSON)`

用途说明：

- 调度热路径只需要较小字段集时，可读 meta 而不是完整 account

### `sched:active:{groupID}:{platform}:{mode}`

用途：

- 某 bucket 当前激活的快照版本

结构：

- `STRING`

值：

- 版本号

### `sched:ready:{groupID}:{platform}:{mode}`

用途：

- 某 bucket 是否已有可用快照

结构：

- `STRING`

值：

- 常见为 `"1"`

### `sched:ver:{groupID}:{platform}:{mode}`

用途：

- 某 bucket 的版本号生成器

结构：

- `STRING`

值：

- `INCR` 得到的新版本号

### `sched:{groupID}:{platform}:{mode}:v{version}`

用途：

- 某 bucket 的账号成员快照

结构：

- `ZSET`

member：

- `accountID`

score：

- 排序序号，保留数据库返回顺序语义

TTL：

- 当前激活版本通常无 TTL
- 被替换的旧版本会设置 60 秒宽限 TTL

### `sched:lock:{groupID}:{platform}:{mode}`

用途：

- bucket 级短锁

结构：

- `STRING`

实现：

- `SETNX + TTL`

## 5.14 临时不可调度与错误计数器

来源：

- [backend/internal/repository/temp_unsched_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/temp_unsched_cache.go:1)
- [backend/internal/repository/timeout_counter_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/timeout_counter_cache.go:1)
- [backend/internal/repository/openai_403_counter_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/openai_403_counter_cache.go:1)
- [backend/internal/repository/internal500_counter_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/internal500_counter_cache.go:1)

### `temp_unsched:account:{accountID}`

用途：

- 账号临时不可调度状态

结构：

- `STRING(JSON)`

值：

- `TempUnschedState`

特点：

- Lua 脚本确保“只延长不缩短”

### `timeout_count:account:{accountID}`

用途：

- 账号超时次数窗口计数

结构：

- `STRING`

TTL：

- 动态，由窗口分钟数转换，最少 60 秒

### `openai_403_count:account:{accountID}`

用途：

- OpenAI 403 次数窗口计数

结构：

- `STRING`

TTL：

- 由窗口分钟数决定

### `internal500_count:account:{accountID}`

用途：

- 连续 internal 500 计数

结构：

- `STRING`

TTL：

- 24 小时兜底

## 5.15 仪表盘、延迟、更新等普通缓存

来源：

- [backend/internal/repository/dashboard_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/dashboard_cache.go:1)
- [backend/internal/repository/proxy_latency_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/proxy_latency_cache.go:1)
- [backend/internal/repository/update_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/update_cache.go:1)

### `{prefix}dashboard:stats:v1`

用途：

- 仪表盘统计缓存

结构：

- `STRING`

说明：

- `prefix` 默认是 `sub2api:`
- 可通过配置覆盖

### `proxy:latency:{proxyID}`

用途：

- 代理出口延迟缓存

结构：

- `STRING(JSON)`

TTL：

- 无 TTL，持久化

### `update:latest`

用途：

- 最新版本信息缓存

结构：

- `STRING`

TTL：

- 调用方传入

## 5.16 内容风控与规则缓存

来源：

- [backend/internal/repository/content_moderation_hash_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/content_moderation_hash_cache.go:1)
- [backend/internal/repository/error_passthrough_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/error_passthrough_cache.go:1)
- [backend/internal/repository/tls_fingerprint_profile_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/tls_fingerprint_profile_cache.go:1)

### `content_moderation:flagged_hashes`

用途：

- 被标记输入 hash 的集合

结构：

- `SET`

特点：

- 无 TTL，除非后台手工清理

### `error_passthrough_rules`

用途：

- 错误透传规则缓存

结构：

- `STRING(JSON array)`

TTL：

- 24 小时

配套 Pub/Sub：

- `error_passthrough_rules_updated`

### `tls_fingerprint_profiles`

用途：

- TLS 指纹模板缓存

结构：

- `STRING(JSON array)`

TTL：

- 24 小时

配套 Pub/Sub：

- `tls_fingerprint_profiles_updated`

## 5.17 WebSearch 相关

来源：

- [backend/internal/pkg/websearch/manager.go](/Users/gaorx/Works/my/sub2api/backend/internal/pkg/websearch/manager.go:1)

### `websearch:quota:{providerType}`

用途：

- WebSearch provider 的已用额度计数

结构：

- `STRING`

值：

- 当前 provider 已消费次数

TTL：

- 按订阅日推导到下一次月度重置，再加 24h buffer
- 没有订阅日期时采用约 31 天默认 TTL

特点：

- Lua 脚本中 `INCR` 并在首次创建或 TTL 丢失时补 `EXPIRE`
- 请求失败会 `DECR` 回滚

### `websearch:proxy_unavailable:{proxyID}`

用途：

- 标记某个 provider proxy 暂时不可用

结构：

- `STRING`

值：

- 固定值 `"1"`

TTL：

- 5 分钟

用途说明：

- 某代理出问题后，短时间内不再选择它

## 5.18 用户消息队列（UMQ）

来源：

- [backend/internal/repository/user_msg_queue_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/user_msg_queue_cache.go:1)

这部分 key 设计带有 Redis Cluster 兼容考虑。

### `umq:{accountID}:lock`

准确来说代码会生成：

- `umq:{123}:lock`

用途：

- 账号级串行锁

结构：

- `STRING`

值：

- `requestID`

TTL：

- PX 毫秒锁超时

设计亮点：

- 用 `{accountID}` 作为 hash tag，保证同一账号相关 key 在 Redis Cluster 下落到同一 slot

### `umq:{accountID}:last`

用途：

- 记录该账号上一次完成请求的时间戳

结构：

- `STRING`

值：

- 毫秒时间戳

TTL：

- 60 秒

## 5.19 运维任务 Leader Lock

来源：

- [backend/internal/service/ops_metrics_collector.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_metrics_collector.go:1)
- [backend/internal/service/ops_aggregation_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_aggregation_service.go:1)
- [backend/internal/service/ops_alert_evaluator_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_alert_evaluator_service.go:1)
- [backend/internal/service/ops_cleanup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_cleanup_service.go:1)
- [backend/internal/service/ops_scheduled_report_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_scheduled_report_service.go:1)

这些 key 都用于多实例部署下确保只有一个实例执行某类后台任务。

### `ops:metrics:collector:leader`

用途：

- Ops metrics collector leader lock

TTL：

- 90 秒

### `ops:aggregation:hourly:leader`

用途：

- 小时级 ops 聚合任务 leader lock

TTL：

- 15 分钟

### `ops:aggregation:daily:leader`

用途：

- 日级 ops 聚合任务 leader lock

TTL：

- 10 分钟

### `ops:alert:evaluator:leader`

用途：

- 告警评估任务 leader lock

TTL：

- 90 秒

### `ops:cleanup:leader`

用途：

- Ops 清理任务 leader lock

TTL：

- 默认 30 分钟

### `ops:scheduled_reports:leader`

用途：

- 定时报表任务 leader lock

TTL：

- 默认 5 分钟

### 这些锁的实现特点

- 都是 `SETNX(key, instanceID, ttl)`
- 释放时通常会用 Lua 脚本检查 value 是否等于当前实例 ID，再删除
- 属于“best effort leader election”，不是严格分布式共识

## 5.20 定时报表状态

来源：

- [backend/internal/service/ops_scheduled_report_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/ops_scheduled_report_service.go:1)

### `ops:scheduled_reports:last_run:{reportType}`

用途：

- 记录某类定时报表上一次执行时间

结构：

- `STRING`

值：

- Unix 秒时间戳

TTL：

- 14 天

## 6. Redis 数据结构选择总结

### `STRING`

适用场景：

- 单值缓存
- 锁
- 计数器
- 时间戳
- JSON blob

示例：

- `billing:balance:*`
- `sticky_session:*`
- `oauth:token:*`
- `update:latest`

### `HASH`

适用场景：

- 有固定字段的窗口缓存

示例：

- `billing:sub:*`
- `apikey:rate:*`

### `SET`

适用场景：

- 唯一成员集合
- 成员查重

示例：

- `content_moderation:flagged_hashes`
- `user_refresh_tokens:*`
- `token_family:*`
- `sched:buckets`

### `ZSET`

适用场景：

- 需要按时间戳或顺序排序的活跃集合

示例：

- `concurrency:account:*`
- `concurrency:user:*`
- `session_limit:account:*`
- `sched:{bucket}:v{version}`

### `Pub/Sub`

适用场景：

- 多实例缓存失效通知

示例：

- `auth:cache:invalidate`
- `error_passthrough_rules_updated`
- `tls_fingerprint_profiles_updated`

## 7. TTL 设计总结

项目中的 TTL 有明显分层：

### 短 TTL

- 秒到几分钟
- 适合热点运行时状态

示例：

- `window_cost:account:*` 30s
- `masked_session:*` 15m
- `totp:attempts:*` 15m

### 中 TTL

- 几分钟到几小时
- 适合热缓存和 sticky 状态

示例：

- `billing:balance:*` 约 5m
- `billing:sub:*` 约 5m
- `sticky_session:*` 常见 1h

### 长 TTL

- 天级
- 适合额度窗口、身份指纹等

示例：

- `apikey:rate:*` 7d
- `fingerprint:*` 7d
- `error_passthrough_rules` 24h

### 无 TTL

- 适合快照、模板缓存、稳定配置副本

示例：

- `sched:acc:*`
- `sched:meta:*`
- `proxy:latency:*`
- `content_moderation:flagged_hashes`

## 8. 典型业务路径里的 Redis 参与点

### 8.1 API 请求进入网关

```text
API Key -> apikey:auth:* -> sticky_session:* -> concurrency:* -> rpm:* -> session_limit:* -> billing:* -> usage
```

说明：

- Redis 贯穿网关热路径
- 不是单点优化，而是主流程一部分

### 8.2 OAuth 账号使用

```text
account -> oauth:token:* -> oauth:refresh_lock:* -> token refresh
```

说明：

- Redis 防止同账号 token 刷新风暴

### 8.3 调度快照读取

```text
sched:ready:* -> sched:active:* -> sched:{bucket}:v{version} -> sched:meta:{accountID}
```

说明：

- 调度服务先读 bucket 状态，再读 snapshot，再读 account meta

### 8.4 多实例配置变更

```text
实例A更新规则 -> Redis缓存重写 -> Pub/Sub广播 -> 实例B/C清理L1 cache
```

说明：

- Redis 在这里承担进程间失效通知总线角色

## 9. 设计优点

- key 命名直接，排障容易
- 热路径状态和业务缓存分层明确
- Lua 脚本使用得比较克制，但用在了真正需要原子性的地方
- 调度、并发、会话限制都选了适合的 Redis 结构，不是“一律 string”
- 多实例失效通知已经覆盖关键配置缓存

## 10. 风险与注意点

### 10.1 Redis 故障影响面大

Redis 不只是缓存：

- 会影响鉴权热路径
- 会影响 sticky session
- 会影响并发控制
- 会影响分布式 leader lock
- 会影响 token refresh 协调

所以 Redis 实际上是核心依赖。

### 10.2 存在少量无 TTL 持久 key

如：

- `sched:acc:*`
- `sched:meta:*`
- `proxy:latency:*`
- `content_moderation:flagged_hashes`

这些 key 需要依靠业务逻辑清理或覆盖，长期运行下应关注体量。

### 10.3 key registry 分散

虽然各模块命名清晰，但定义散落在多个文件，没有统一注册表。  
本次文档本身可以视作对这一点的补充。

## 11. 结论

Sub2API 的 Redis 使用可以概括为：

> Redis 既是缓存层，也是运行时状态层，还是多实例协调层。

最关键的几组 key 是：

- `apikey:auth:*`
- `sticky_session:*`
- `concurrency:*`
- `sched:*`
- `billing:*`
- `oauth:*`
- `ops:*`

如果要继续深入这个项目，后续最值得画出来的是两张图：

1. 网关请求的 Redis 交互时序图
2. 调度快照子系统 `sched:*` 的读写流程图

