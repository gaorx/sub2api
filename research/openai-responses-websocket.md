# OpenAI Responses WebSocket / Realtime 适配层调研

## 1. 为什么这块值得单独成文

现有文档已经覆盖了 HTTP 请求如何走到 account，但 OpenAI Responses WebSocket v2 其实是另一套运行时系统。

它处理的不是普通 HTTP body 转发，而是：

- WebSocket ingress
- 首帧校验
- 多 turn 会话
- `previous_response_id` 续写
- 上游协议模式选择
- ctx-pool / passthrough 模式
- turn 级并发槽位
- 长连接 billing 与 usage 采集
- 客户端断开后的上游 drain

这块复杂度已经足够单独成文。

## 2. 对外入口

入口 handler 在 [backend/internal/handler/openai_gateway_handler.go](/Users/gaorx/Works/my/sub2api/backend/internal/handler/openai_gateway_handler.go:1077)：

- `ResponsesWebSocket`

路由入口包括：

- `GET /v1/responses`
- `GET /responses`
- `GET /backend-api/codex/responses`

前提是请求必须带：

- `Upgrade: websocket`

否则会返回 `426 Upgrade Required`。

## 3. HTTP Responses 与 WS Responses 的差异

同样叫 Responses API，HTTP 和 WS 的能力边界并不一样。

当前代码明确规定：

- HTTP 路径不支持 `previous_response_id`
- WS v2 才支持 `previous_response_id`

这在 handler 里直接做了校验：

- 如果 HTTP body 里出现 `previous_response_id`，直接 400
- 如果 WS 首帧里 `previous_response_id` 看起来像 `msg_*` 而不是 `resp_*`，直接 policy violation

所以：

- HTTP Responses 更像单轮请求
- WS Responses v2 才是真正的多轮 continuation 通道

## 4. 首帧处理

`ResponsesWebSocket` 的首帧流程非常严格：

1. 校验 upgrade
2. 从 context 取 `apiKey` / `auth subject`
3. `coder/websocket.Accept`
4. 读取首帧
5. 首帧必须是 text 或 binary
6. 首帧必须是合法 JSON
7. `model` 必填
8. `previous_response_id` 若存在必须是 `resp_*`
9. 做 content moderation
10. 做 image generation permission 检查

只有这些都过了，才会继续选 account。

这说明 WS ingress 不是“连接建了再说”，而是把首帧当成一次逻辑握手。

## 5. 首轮调度与长会话锚定

首帧通过后，会：

- 做 billing eligibility check
- 生成 session hash
- 调用 `SelectAccountWithScheduler`
- 获取 account slot
- 获取 access token
- 绑定 sticky session

这说明长连接也没有绕过调度系统，而是照样走 account scheduler，只是选中的 account 会成为后续 turn 的锚点。

## 6. 多 turn 的并发槽位管理

一个很细但很重要的设计是：

- 首轮前抢 user/account slot
- 每轮 turn 结束后释放
- 下一轮再重新抢

实现位置还是在 `ResponsesWebSocket` 的 hooks 里。

这意味着系统不想让“空闲但还连着的 WebSocket”长期占住并发资源。

这个设计比“整个 socket 生命周期占槽”更节省容量，但实现复杂度也更高。

## 7. `OpenAIWSIngressHooks`

handler 传给 service 的 hooks 非常关键，负责把业务约束挂到 transport 层上。

包括：

- `BeforeRequest`
- `BeforeTurn`
- `AfterTurn`

作用分别是：

- 每轮请求前再做内容安全或 payload 校验
- 每轮开始前重新获取并发槽位
- 每轮结束后释放槽位并记录 usage

这是一种明显的“协议转发层 + 业务钩子层”分离。

## 8. 上游协议决策器

定义在 [backend/internal/service/openai_ws_protocol_resolver.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_protocol_resolver.go:1)。

它决定某个 account 走：

- `http_sse`
- `responses_websockets`
- `responses_websockets_v2`

决策因素包括：

- account 是否 OpenAI
- 是否 force HTTP
- 全局 WS 开关
- OAuth / API key 各自开关
- account 级 WS mode
- 并发是否有效

这说明 WS 不是一刀切全局开启，而是 account 粒度、模式粒度可控。

## 9. 模式兼容：ctx-pool / passthrough / shared / dedicated

从 resolver 和 tests 可以看出，WS v2 还区分 ingress 模式：

- `ctx_pool`
- `passthrough`
- `shared`
- `dedicated`
- `off`

其中旧值 `shared/dedicated` 会兼容映射到新逻辑。

这反映出这块协议层还在演进，项目保留了兼容层。

## 10. `openai_ws_v2` 子包不是完整业务层

`backend/internal/service/openai_ws_v2/` 里只有：

- `entry.go`
- `passthrough_relay.go`
- `caddy_adapter.go`
- `metrics.go`

说明它承担的是：

- 纯 relay / frame pumping / usage extraction

而不是完整的调度、鉴权、billing。

也就是说：

- handler + `OpenAIGatewayService` 负责编排
- `openai_ws_v2` 负责数据面 relay

## 11. Relay 核心

核心入口是 [RunEntry](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_v2/entry.go:1)，最终进入 [Relay](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_v2/passthrough_relay.go:1)。

`Relay` 负责：

- 把首帧写到上游
- 并发启动 client->upstream 与 upstream->client 两条泵
- 维护 idle watchdog
- 记录 frame 计数
- 提取 usage / terminal event / first token latency
- 处理客户端断开后的短窗口 upstream drain

这是一个标准的双向 tunnel，但做了 AI 协议特化。

## 12. 参考 Caddy 设计

`caddy_adapter.go` 里明确写了：

- 采用 Caddy reverse proxy 的双向隧道思想

所以这一层不是随手写的 websocket proxy，而是借鉴了成熟反向代理的收敛模型。

## 13. `previous_response_id` 的恢复语义

这块是本系统最复杂的部分之一。

从大量测试名可以看出，系统专门处理：

- `previous_response_id` 缺失
- `previous_response_id` 不匹配
- `previous_response_not_found`
- 恢复重试时移除 `previous_response_id`
- duplicate `previous_response_id` 清理
- function_call_output 场景是否允许自动恢复

可以理解为：

- `previous_response_id` 是 turn continuation 的锚
- 但一旦上游连接失效或上下文丢失，系统要判断是否还能安全恢复

## 14. function_call_output 与自动续写

代码和测试都非常强调：

- 某些 `function_call_output` 请求如果没有匹配上下文，不能盲目自动补 continuation
- 有些恢复场景必须保留 `previous_response_id`
- 有些场景则必须删掉后重试

这说明项目已经在处理 OpenAI Realtime/Responses 里“工具调用跨轮继续”的边界问题。

## 15. 客户端断开后的上游 drain

`Relay` 里有一个很成熟的策略：

- 客户端断开后，不立刻粗暴停掉上游
- 在短窗口内继续读上游，尽量拿到延迟 usage / terminal event

价值：

- 避免客户端早退导致计费丢失
- 提高 usage 记录完整性

这是 AI 流式协议里很有价值的细节。

## 16. 与 billing / usage 的耦合

每轮 turn 结束后，`AfterTurn` 会：

- 更新 Codex usage snapshot
- 上报 schedule result
- 异步写 usage record

并且 usage 记录会带：

- inbound endpoint
- upstream endpoint
- user agent
- IP
- request payload hash
- channel usage fields

这说明 WS v2 已经完全接入主计费链路，不是旁路实验功能。

## 17. OpenAI WS pool 的生命周期

在应用 cleanup 里还有：

- `OpenAIWSPool -> CloseOpenAIWSPool()`

说明 `OpenAIGatewayService` 内部还维护了上游 WS 连接池或复用结构，且进程退出时要显式回收。

这也解释了为什么 WS 逻辑会比普通 HTTP handler 更像一个子系统。

## 18. 架构判断

这套 OpenAI Responses WebSocket 适配层的本质是：

> 在现有账号调度、计费、风控体系之上，叠加了一层支持多 turn continuation 的 Realtime ingress 编排与 relay 数据面。

优点：

- 支持真正的多轮 continuation
- 不把长连接空闲时间白白占住并发
- 能做有限的自动恢复
- usage 与 scheduling 数据仍然完整

代价：

- 状态机复杂
- `previous_response_id` 相关边界很多
- handler / service / relay 层协作成本高

但这块正是项目与“普通 HTTP 中转站”拉开差距的地方。
