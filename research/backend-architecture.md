# 后端架构调研

## 1. 总体判断

Sub2API 后端是一个“分层单体 + 编译期依赖注入 + 多后台任务”的架构。

它的主要特点：

- 单个 Go 进程承载 HTTP API、嵌入式前端、后台 worker、调度和计费逻辑
- 使用 Wire 在编译期装配依赖
- 以 Gin 为 HTTP 入口
- 以 Service 层作为真实业务中心
- 以 Repository 层隔离数据库、Redis 和外部客户端
- 以 Ent + SQL migration 作为数据持久化方案

## 2. 启动链路

入口在 [backend/cmd/server/main.go](/Users/gaorx/Works/my/sub2api/backend/cmd/server/main.go:1)。

启动流程可分成三种模式：

1. `-version`
   输出版本信息。
2. `-setup`
   进入 CLI setup。
3. 正常服务模式
   先判断是否需要 setup，再决定启动 setup server 或 main server。

主流程：

```text
main
  -> bootstrap logger
  -> parse flags
  -> setup mode / version mode 判断
  -> NeedsSetup 判断
      -> setup server
      -> 或自动初始化
  -> runMainServer
      -> LoadForBootstrap
      -> initializeApplication (Wire)
      -> ListenAndServe
      -> graceful shutdown
```

这意味着 setup 不是独立程序，而是同一二进制的启动分支。

## 3. 依赖注入与应用装配

核心装配点在：

- [backend/cmd/server/wire.go](/Users/gaorx/Works/my/sub2api/backend/cmd/server/wire.go:1)
- [backend/cmd/server/wire_gen.go](/Users/gaorx/Works/my/sub2api/backend/cmd/server/wire_gen.go:1)

应用的 ProviderSet 大致按层划分：

- `config.ProviderSet`
- `repository.ProviderSet`
- `service.ProviderSet`
- `payment.ProviderSet`
- `middleware.ProviderSet`
- `handler.ProviderSet`
- `server.ProviderSet`

可以理解为：

```text
Config
  -> Repository
      -> Service
          -> Handler / Middleware
              -> Server
```

`wire_gen.go` 很长，但它非常有价值，因为它等价于系统的“真实对象图”。

从生成代码能看出：

- 后端不是少量服务，而是几十个 service 的组合
- 大量服务在启动时就被实例化并启动后台循环
- `settingService` 是多个子系统的联动中心
- `gatewayService` / `openAIGatewayService` 是请求路径核心

## 4. HTTP Server 与 Router

HTTP server 由 [backend/internal/server/http.go](/Users/gaorx/Works/my/sub2api/backend/internal/server/http.go:1) 提供。

主要职责：

- 根据配置创建 Gin engine
- 配置 trusted proxies
- 支持全局 request body size 限制
- 可选启用 h2c
- 设置 `ReadHeaderTimeout`、`IdleTimeout`

路由装配在 [backend/internal/server/router.go](/Users/gaorx/Works/my/sub2api/backend/internal/server/router.go:1)。

其中有两个重要点：

1. 统一注册中间件
2. 根据是否存在嵌入式前端，决定是否同时托管前端资源

Router 层注册的主要路由分区：

- 通用路由
- `/api/v1/auth`
- `/api/v1/user`
- `/api/v1/admin`
- `/api/v1/payment`
- `/v1`、`/v1beta`
- `/responses`、`/chat/completions`
- `/backend-api/codex`
- `/antigravity`

这里已经能看出系统同时承担两类接口：

- 平台后台 API
- 面向外部客户端的 AI 网关 API

## 5. Middleware 层

中间件主要位于 `backend/internal/server/middleware`。

从 router 和 route 注册可以看出后端中间件分成几类：

- 基础通用
  - Recovery
  - Logger
  - RequestLogger
  - CORS
  - SecurityHeaders
- 认证鉴权
  - JWTAuth
  - AdminAuth
  - APIKeyAuth
- 运行保护
  - RequestBodyLimit
  - BackendModeGuard
  - ClientRequestID
- 业务约束
  - RequireGroupAssignment
  - ForcePlatform

这层的作用不是只做技术切面，也承担协议和平台约束，例如：

- Anthropic 风格错误输出
- Google/Gemini 风格错误输出
- 未分组 API Key 的拦截
- 平台强制路由

说明中间件已经部分参与“协议兼容”。

## 6. Handler 分层

Handler 聚合定义在 [backend/internal/handler/handler.go](/Users/gaorx/Works/my/sub2api/backend/internal/handler/handler.go:1)。

大的分类有：

- `Auth`
- `User`
- `APIKey`
- `Usage`
- `Redeem`
- `Subscription`
- `Announcement`
- `ChannelMonitor`
- `Gateway`
- `OpenAIGateway`
- `Setting`
- `Totp`
- `Payment`
- `PaymentWebhook`
- `AvailableChannel`
- `Admin.*`

它们的角色比较清晰：

- 接收 HTTP 请求
- 解析 DTO / query / path
- 调 service
- 写回协议兼容的响应

真正复杂的业务主要不在 handler，而在 service。

## 7. Route 设计

### 7.1 用户与后台 API

`/api/v1` 下是平台自身 API：

- auth
- user
- admin
- payment

这一部分是标准的后台系统接口设计。

### 7.2 网关 API

最关键的是 [backend/internal/server/routes/gateway.go](/Users/gaorx/Works/my/sub2api/backend/internal/server/routes/gateway.go:1)。

它暴露了多套兼容入口：

- `/v1/messages`
- `/v1/messages/count_tokens`
- `/v1/models`
- `/v1/usage`
- `/v1/responses`
- `/v1/responses/*subpath`
- `/v1/responses` `GET`（Responses WebSocket）
- `/v1/chat/completions`
- `/v1/images/generations`
- `/v1/images/edits`
- `/v1beta/models/...`
- `/responses`
- `/responses/*subpath`
- `/backend-api/codex/responses`
- `/antigravity/models`
- `/antigravity/v1/...`
- `/antigravity/v1beta/...`

这里的设计非常关键：

- 同一路径会根据 group platform 自动分发到不同 gateway handler
- 系统在“入口协议”和“目标平台”之间做了解耦
- Claude 风格输入未必只发往 Anthropic
- OpenAI 风格输入也不是简单直通 OpenAI
- Gemini 原生入口和 Antigravity Gemini 入口共用一套 handler 分发骨架

因此该项目的核心不是“转发某个 API”，而是“接住多种客户端协议，再根据业务配置调度上游”。

## 8. Service 层是系统中心

`backend/internal/service` 是整个后端最核心的目录。

从 `wire_gen.go` 和 `service/wire.go` 看，Service 层既包含同步业务服务，也包含后台 worker：

- 账号、用户、分组、API Key、订阅、支付等领域服务
- Gateway、OpenAI Gateway、Gemini 兼容服务
- Billing、Pricing、RateLimit、Concurrency 等运行时服务
- Dashboard、Ops、ChannelMonitor、ScheduledTest 等运维服务
- TokenRefresh、UsageCleanup、SchedulerSnapshot 等后台任务

这说明 service 层实际上承担了三个角色：

1. 领域服务
2. 应用服务
3. 进程内子系统

这是该项目后端最显著的架构特征。

## 9. Repository 层

Repository ProviderSet 在 [backend/internal/repository/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/wire.go:1)。

该层并不只是“数据库 CRUD”，而是更广义的基础设施适配层：

- Ent Repository
- SQL Repository
- Redis Cache
- Encryptor
- Upstream HTTP client
- OAuth client
- Pricing remote client
- GitHub release client
- Backup store / DB dumper

所以这里更接近“infrastructure adapters”，只是目录名沿用了 `repository`。

## 10. 数据访问与持久化

### 10.1 PostgreSQL

数据库初始化在 [backend/internal/repository/ent.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/ent.go:1)：

- 初始化时区
- 建立 PostgreSQL 连接
- 执行 SQL migration
- 创建 Ent client
- 启动时补齐 bootstrap secret
- SIMPLE 模式补齐默认分组

注意点：

- schema 权威来源是 `backend/migrations`，不是 Ent auto migration
- Ent 主要负责 ORM 和类型安全，不负责生产迁移主流程

### 10.2 Redis

Redis 初始化在 [backend/internal/repository/redis.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/redis.go:1)。

Redis 在本项目中用途非常广：

- API Key 缓存
- 余额和订阅缓存
- 限流状态
- 并发槽
- sticky session
- scheduler snapshot
- 临时不可调度标记
- TOTP / refresh token / redeem cache
- dashboard cache
- update cache

换句话说，Redis 在这里不是“可有可无的缓存”，而是运行时控制平面的重要组成部分。

## 11. 核心后端分层关系

可以把后端内部关系概括为：

```text
HTTP Request
  -> Middleware
  -> Handler
  -> Service
      -> Repository
          -> Postgres / Redis / External HTTP
      -> Runtime Coordinators
          -> Scheduler / Concurrency / Billing / RateLimit
  -> Response
```

其中最复杂的是 Service 内部：

```text
GatewayService / OpenAIGatewayService
  -> AccountRepository
  -> SchedulerSnapshotService
  -> ConcurrencyService
  -> RateLimitService
  -> BillingService
  -> BillingCacheService
  -> TokenProvider
  -> HTTPUpstream
  -> ChannelService / ModelPricingResolver
  -> UsageService / UsageRecordWorkerPool
  -> SettingService
```

这条链路说明 gateway 服务本质上是一个“运行时编排器”。

## 12. 网关请求生命周期

以典型请求为例，主流程大致如下：

```text
客户端请求
  -> APIKeyAuth
  -> 路由分发到 GatewayHandler / OpenAIGatewayHandler
  -> 解析协议体
  -> 根据 API Key 绑定的 group 判断 platform
  -> 根据模型、分组、策略选择账号
  -> 获取/刷新 token
  -> 应用渠道映射、计费模型解析
  -> 转发上游
  -> 解析流式或非流式响应
  -> 记录 usage / billing / ops 指标
  -> 返回客户端
```

请求过程中会同时触达多个运行时子系统：

- 调度
- 限流
- 并发
- 计费
- 监控
- 错误透传
- 风控

所以这不是普通 BFF，而是高状态密度的网关后端。

## 13. 双 Gateway 结构

从代码上看，至少存在两个核心网关服务：

- `GatewayService`
  偏 Anthropic/Gemini/antigravity 兼容路径
- `OpenAIGatewayService`
  偏 OpenAI / Codex 兼容路径

这是一种很务实的拆分：

- 避免把所有协议路径塞进一个超巨型服务
- 不同平台的 header、token、流式事件、响应转换逻辑可以局部收敛

但这两个服务依然共享很多运行时能力：

- 账号池
- 调度快照
- 限流
- 计费
- 渠道定价
- usage 记录

所以它们是“协议侧拆分”，不是“业务侧完全分离”。

## 14. 配置系统

配置定义集中在 [backend/internal/config/config.go](/Users/gaorx/Works/my/sub2api/backend/internal/config/config.go:1)。

配置体量很大，说明系统可调参数非常多，主要涵盖：

- server
- log
- cors
- security
- billing
- database / redis
- jwt / totp
- OAuth provider
- rate limit
- pricing
- gateway
- dashboard
- concurrency
- token refresh
- update
- idempotency

判断上这是一套“平台型配置”，而不是简单服务配置。

## 15. 后台任务与常驻服务

从 `wire.go`、`wire_gen.go` 和 cleanup 列表看，系统启动后会拉起大量后台服务：

- `TokenRefreshService`
- `AccountExpiryService`
- `SubscriptionExpiryService`
- `UsageCleanupService`
- `IdempotencyCleanupService`
- `PricingService`
- `EmailQueueService`
- `BillingCacheService`
- `UsageRecordWorkerPool`
- `SchedulerSnapshotService`
- `OpsMetricsCollector`
- `OpsAggregationService`
- `OpsAlertEvaluatorService`
- `OpsCleanupService`
- `OpsScheduledReportService`
- `ScheduledTestRunnerService`
- `BackupService`
- `PaymentOrderExpiryService`
- `ChannelMonitorRunner`

这说明该进程并不是“请求到来才工作”的纯 API 服务，而是一个长期在线的控制平面。

## 16. 嵌入式前端

在 `embed` build tag 下，后端会把 `frontend/dist` 编译产物嵌入二进制，逻辑在 [backend/internal/web/embed_on.go](/Users/gaorx/Works/my/sub2api/backend/internal/web/embed_on.go:1)。

它不是简单文件托管，而是做了两件事：

1. 动态注入 public settings
2. 动态注入 CSP nonce

因此前端和后端之间并不只是 HTTP API 关系，后端还负责前端首屏配置注入。

## 17. 架构优点

### 17.1 对产品形态匹配

这个系统要同时处理：

- 多平台 AI 网关
- 商业化计费
- 平台管理后台
- 运维监控

单体架构让这些强耦合能力能在一个进程内闭环。

### 17.2 依赖注入清晰

Wire 让依赖关系在编译期收敛，虽然对象图很大，但仍然可追踪。

### 17.3 运行时状态集中

调度、配额、限流、计费都依赖共享状态；放在同一服务内避免了跨服务一致性成本。

## 18. 架构风险与维护点

### 18.1 Service 层过大

复杂性大量堆积在 `internal/service`。长期看，关键服务会继续膨胀，尤其是：

- `GatewayService`
- `OpenAIGatewayService`
- `AdminService`
- `OpsService`
- `SettingService`

### 18.2 进程职责过多

一个进程同时承担：

- API 服务
- 网关
- 调度器
- 监控聚合
- 定时任务
- 支付相关后台流程

这会带来资源竞争和故障域混合。

### 18.3 Redis 依赖重

很多关键路径依赖 Redis。如果 Redis 退化，影响可能不是“缓存 miss”，而是调度、并发和限流语义受损。

## 19. 结论

Sub2API 后端不是“普通后台 + 转发接口”，而是一个运行时密集型的 AI 网关平台内核。

它的真实核心是三层：

1. 协议兼容入口
2. 账号调度与配额控制
3. 商业化与运维控制平面

从代码结构上看，后续如果要继续演进，最值得做的不是拆数据库，而是先把超大 service 按子系统进一步收束边界。
