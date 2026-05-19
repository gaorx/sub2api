# 用户请求到 Account 的全流程调研

## 1. 总体结论

Sub2API 的“用户请求代理到 account”不是简单的 HTTP 转发，而是一条完整的网关流水线：

```text
Client
 -> Gin Router
 -> Middleware / Auth
 -> Handler
 -> Gateway Service
 -> Account Selection / Concurrency / Rate Limit / Billing Check
 -> HTTP Upstream / TLS Fingerprint / Proxy
 -> Upstream Account
 -> Response Transform
 -> Usage Record
 -> Billing / Cache / Notification
```

它同时支持：

- Claude 兼容请求
- OpenAI 兼容请求
- Gemini 原生兼容请求
- Antigravity 专用请求
- Responses / Chat Completions / WebSocket / SSE

---

## 2. 相关技术栈与库

### 2.1 Web 框架

- `gin-gonic/gin`

用途：

- 路由
- 中间件
- 请求上下文
- 响应写入

### 2.2 HTTP 客户端与代理

- 标准库 `net/http`
- `github.com/Wei-Shaw/sub2api/internal/repository/http_upstream.go`
- `github.com/Wei-Shaw/sub2api/internal/pkg/proxyutil`
- `github.com/Wei-Shaw/sub2api/internal/pkg/proxyurl`

用途：

- 上游请求
- 代理支持
- 连接池复用
- 代理协议配置

### 2.3 TLS 指纹

- `github.com/Wei-Shaw/sub2api/internal/pkg/tlsfingerprint`

用途：

- 模拟 Claude Code / Node.js 等客户端的 TLS 握手特征

### 2.4 并发与调度

- `golang.org/x/sync/singleflight`
- Redis `ZSET` / `STRING`

用途：

- 避免重复加载
- 账号并发槽位
- Sticky session
- 负载控制

### 2.5 配置与解析

- `gjson`
- `sjson`
- `encoding/json`

用途：

- 请求体 / 响应体局部修改
- SSE / JSON 混合处理
- 模型字段替换

### 2.6 WebSocket / SSE

- 标准库 `net/http`
- Gin
- 自定义 WS forwarder

用途：

- OpenAI Responses WS
- OpenAI WS v2
- SSE 流式转发

---

## 3. 请求入口

入口路由在：

- `/v1/messages`
- `/v1/responses`
- `/v1/chat/completions`
- `/v1beta/models/*`
- `/backend-api/codex/responses`
- `/antigravity/v1/*`
- `/antigravity/v1beta/*`

对应的 handler 主要是：

- `GatewayHandler`
- `OpenAIGatewayHandler`

这些 handler 不直接做复杂业务，而是负责：

- 读取请求
- 调 service
- 写响应
- 处理流式返回

---

## 4. Handler 到 Service 的进入点

请求进来后，一般会先经过：

- JWT / APIKey 鉴权
- group 归属检查
- 入口 body size 限制
- request id 生成
- ops error logger
- inbound endpoint normalization

然后进入 handler 的核心方法：

- `Messages`
- `Responses`
- `ChatCompletions`
- `Images`
- `GeminiV1BetaModels`

handler 会调用：

- `GatewayService`
- `OpenAIGatewayService`
- `GeminiMessagesCompatService`
- `AntigravityGatewayService`

---

## 5. Account 选择流程

### 5.1 目标

从一批可用账号中选择一个最合适的 account 发请求。

### 5.2 核心参与者

- `GatewayService`
- `OpenAIGatewayService`
- `GeminiMessagesCompatService`
- `ConcurrencyService`
- `SchedulerSnapshotService`
- `RateLimitService`
- `ChannelService`
- `BillingCacheService`

### 5.3 筛选顺序

典型筛选链如下：

1. 平台是否匹配
2. account 是否 active
3. account 是否 schedulable
4. 模型是否支持
5. 模型级限流是否命中
6. 配额是否超限
7. window cost 是否允许
8. RPM 是否允许
9. session 限制是否允许
10. 并发槽位是否可获取

### 5.4 调度算法特点

不是简单 round-robin，而是组合策略：

- sticky session 优先
- 负载率过滤
- 优先级排序
- LRU 倾向
- 并发 / RPM / quota 联合门控

---

## 6. 并发控制流程

### 6.1 账号并发

实际请求发到 account 前，会先尝试：

- `ConcurrencyService.AcquireAccountSlot()`

底层是：

- Redis `ZSET`
- `concurrency:account:{accountID}`

### 6.2 用户并发

某些路径也会做：

- `ConcurrencyService.AcquireUserSlot()`

底层是：

- `concurrency:user:{userID}`

### 6.3 等待队列

如果并发满了，系统不会无限排队，而是：

- 允许有限等待
- 超过最大等待数则拒绝

---

## 7. Sticky Session

如果请求带有 session hash，系统会尝试：

1. 先从 Redis 查 sticky account
2. 如果 sticky account 仍然可调度：
   - 优先复用
3. 如果不可调度：
   - 删除 sticky binding
   - 重新调度

相关 key：

- `sticky_session:{groupID}:{sessionHash}`

---

## 8. 上游请求构建

### 8.1 请求体转换

不同协议会先被转换成内部统一表示，再构造上游请求。

### 8.2 可能发生的转换

- model 替换
- system prompt 注入
- billing attribution block 注入
- tool call 结构调整
- cache control / reasoning / compact 相关字段修改
- image / websearch / MCP 相关字段调整

### 8.3 关键工具

- `gjson`
- `sjson`
- `json.RawMessage`

这些工具用于：

- 精准修改 JSON 局部字段
- 避免全量 decode/encode

---

## 9. HTTP Upstream 层

核心实现：

- [backend/internal/repository/http_upstream.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/http_upstream.go:1)

### 9.1 主要职责

- 管理上游 `http.Client`
- 复用连接池
- 支持代理
- 支持 TLS fingerprint
- 跟踪请求 in-flight
- 包装响应体以便释放计数

### 9.2 技术点

#### 连接池复用

使用标准库 `http.Transport`：

- `MaxIdleConns`
- `MaxConnsPerHost`
- `IdleConnTimeout`
- `ResponseHeaderTimeout`

#### 客户端缓存

按隔离模式缓存客户端：

- proxy
- account
- account_proxy

#### 空闲回收

客户端 entry 会记录：

- `lastUsed`
- `inFlight`

用于 LRU + 空闲回收。

---

## 10. 代理请求

### 10.1 代理来源

proxy 可能来自：

- account 的 `ProxyID`
- provider 的 proxy URL
- 请求级 proxy override

### 10.2 代理配置

通过：

- `proxyutil.ConfigureTransportProxy`

支持：

- HTTP
- HTTPS
- SOCKS5
- SOCKS5H

### 10.3 代理失效处理

websearch / upstream 层会把某些代理错误标记为：

- unavailable

然后短期跳过。

---

## 11. TLS Fingerprint

### 11.1 作用

某些账号需要模拟特定客户端 TLS 握手特征。

### 11.2 实现

如果有 TLS profile：

- 走 `DoWithTLS()`
- 使用 `tlsfingerprint.Profile`

### 11.3 适用场景

- Claude Code
- OpenAI / Codex 某些客户端特征模拟
- 需要规避上游风控的场景

---

## 12. 实际发往 account 的执行流程

### 12.1 发送

当 account 选定并通过并发槽位后：

- `httpUpstream.Do()` 或 `DoWithTLS()`
- 真正发 HTTP 请求到上游

### 12.2 响应处理

响应可能是：

- 普通 JSON
- 流式 SSE
- WebSocket

### 12.3 响应体包装

返回的 `resp.Body` 会被包装：

- 当 body close 时，自动减少 in-flight 计数
- 更新 `lastUsed`

这很关键，因为流式请求不能提前释放槽位。

---

## 13. 响应转化

### 13.1 OpenAI / Anthropic / Gemini 互转

handler/service 会根据协议做：

- 字段替换
- model 映射回填
- SSE 转 JSON
- JSON 转 SSE
- 错误格式适配

### 13.2 原因

不同客户端预期不同：

- Claude SDK
- OpenAI SDK
- Gemini SDK/CLI
- Codex CLI

系统必须“看起来像”目标协议。

---

## 14. 计费与记录

请求完成后会进入：

- usage 解析
- cost 计算
- usage log 写入
- billing apply

具体流程见：

- [research/billing-flow.md](/Users/gaorx/Works/my/sub2api/research/billing-flow.md:1)

这里的关键是：

> 请求发往 account 只是开始，真正的“用户请求完成”要等 usage / billing 也落定。

---

## 15. 错误与重试

### 15.1 普通重试

标准指数退避：

- 300ms 起步
- 每次翻倍
- 上限 3s
- 总重试预算 10s

### 15.2 什么时候 failover

通常在以下错误上考虑切换 account：

- 401
- 403
- 429
- 529
- 5xx

### 15.3 什么时候只重试不切换

- 短 retryDelay
- 账号级模型容量不足但可继续等待
- 某些 protocol 的局部可恢复错误

---

## 16. WebSocket / SSE

### 16.1 使用场景

- OpenAI Responses WebSocket
- OpenAI WS v2
- SSE stream forwarding

### 16.2 技术点

- 流式响应会持续占用并发槽位
- 因此 `resp.Body` close 的时机极其重要
- 某些路径会在客户端断开后继续 drain upstream，以便完成 billing

---

## 17. 这条链路里用到的库

### 17.1 Gin

- 路由
- 中间件
- handler

### 17.2 标准库 `net/http`

- 上游转发
- Response / Request
- Transport / Client

### 17.3 `tlsfingerprint`

- TLS 指纹模拟

### 17.4 `proxyutil` / `proxyurl`

- 代理解析和 transport 配置

### 17.5 `gjson` / `sjson`

- JSON 局部读写

### 17.6 `singleflight`

- 降低重复计算 / 重复加载

### 17.7 Redis

- 并发槽位
- sticky session
- auth cache
- window state
- leader lock

---

## 18. 结论

用户请求到 account 的完整代理流程可以概括为：

```text
HTTP Request
 -> Auth / Group Check
 -> Request Normalize
 -> Account Selection
 -> Concurrency Acquire
 -> Build Upstream Request
 -> Proxy / TLS Fingerprint
 -> HTTP Upstream to Account
 -> Response Transform
 -> Usage + Billing
 -> Cache Update + Notification
```

它的技术实现组合是：

- `gin`
- `net/http`
- `http.Transport`
- `proxyutil`
- `tlsfingerprint`
- `gjson/sjson`
- `singleflight`
- `Redis`

这条链路的设计重点不是“把请求转过去”，而是：

> 在可调度、可计费、可恢复、可观测的前提下，把用户请求代理到合适的 account。

