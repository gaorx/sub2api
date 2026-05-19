# OpenAIGatewayService

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:315)
- 作用: OpenAIGatewayService handles OpenAI API gateway operations
- 源码注释: OpenAIGatewayService handles OpenAI API gateway operations
- 方法数量: 175

## 相关构造/Provider 函数

### `func NewOpenAIGatewayService(accountRepo AccountRepository, usageLogRepo UsageLogRepository, usageBillingRepo UsageBillingRepository, userRepo UserRepository, userSubRepo UserSubscriptionRepository, userGroupRateRepo UserGroupRateRepository, cache GatewayCache, cfg *config.Config, schedulerSnapshot *SchedulerSnapshotService, concurrencyService *ConcurrencyService, billingService *BillingService, rateLimitService *RateLimitService, billingCacheService *BillingCacheService, httpUpstream HTTPUpstream, deferredService *DeferredService, openAITokenProvider *OpenAITokenProvider, resolver *ModelPricingResolver, channelService *ChannelService, balanceNotifyService *BalanceNotifyService, settingService *SettingService) *OpenAIGatewayService`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:359)
- 作用: NewOpenAIGatewayService creates a new OpenAIGatewayService

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `usageLogRepo` (`UsageLogRepository`): 参数 `usageLogRepo`，类型 `UsageLogRepository`，具体语义需要结合调用上下文。
- `usageBillingRepo` (`UsageBillingRepository`): 参数 `usageBillingRepo`，类型 `UsageBillingRepository`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `userSubRepo` (`UserSubscriptionRepository`): 参数 `userSubRepo`，类型 `UserSubscriptionRepository`，具体语义需要结合调用上下文。
- `userGroupRateRepo` (`UserGroupRateRepository`): 参数 `userGroupRateRepo`，类型 `UserGroupRateRepository`，具体语义需要结合调用上下文。
- `cache` (`GatewayCache`): 参数 `cache`，类型 `GatewayCache`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `schedulerSnapshot` (`*SchedulerSnapshotService`): 参数 `schedulerSnapshot`，类型 `*SchedulerSnapshotService`，具体语义需要结合调用上下文。
- `concurrencyService` (`*ConcurrencyService`): 参数 `concurrencyService`，类型 `*ConcurrencyService`，具体语义需要结合调用上下文。
- `billingService` (`*BillingService`): 参数 `billingService`，类型 `*BillingService`，具体语义需要结合调用上下文。
- `rateLimitService` (`*RateLimitService`): 参数 `rateLimitService`，类型 `*RateLimitService`，具体语义需要结合调用上下文。
- `billingCacheService` (`*BillingCacheService`): 参数 `billingCacheService`，类型 `*BillingCacheService`，具体语义需要结合调用上下文。
- `httpUpstream` (`HTTPUpstream`): 参数 `httpUpstream`，类型 `HTTPUpstream`，具体语义需要结合调用上下文。
- `deferredService` (`*DeferredService`): 参数 `deferredService`，类型 `*DeferredService`，具体语义需要结合调用上下文。
- `openAITokenProvider` (`*OpenAITokenProvider`): 参数 `openAITokenProvider`，类型 `*OpenAITokenProvider`，具体语义需要结合调用上下文。
- `resolver` (`*ModelPricingResolver`): 参数 `resolver`，类型 `*ModelPricingResolver`，具体语义需要结合调用上下文。
- `channelService` (`*ChannelService`): 参数 `channelService`，类型 `*ChannelService`，具体语义需要结合调用上下文。
- `balanceNotifyService` (`*BalanceNotifyService`): 参数 `balanceNotifyService`，类型 `*BalanceNotifyService`，具体语义需要结合调用上下文。
- `settingService` (`*SettingService`): 参数 `settingService`，类型 `*SettingService`，具体语义需要结合调用上下文。
返回值:
- `*OpenAIGatewayService`

## 方法清单

### `func (s *OpenAIGatewayService) openAIAdvancedSchedulerSettingRepo() SettingRepository`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:951)
- 作用: `OpenAIGatewayService` 的内部方法 `openAIAdvancedSchedulerSettingRepo`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `SettingRepository`

### `func (s *OpenAIGatewayService) isOpenAIAdvancedSchedulerEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:958)
- 作用: `OpenAIGatewayService` 的内部方法 `isOpenAIAdvancedSchedulerEnabled`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *OpenAIGatewayService) getOpenAIAccountScheduler(ctx context.Context) OpenAIAccountScheduler`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:994)
- 作用: `OpenAIGatewayService` 的内部方法 `getOpenAIAccountScheduler`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `OpenAIAccountScheduler`

### `func (s *OpenAIGatewayService) SelectAccountWithScheduler(ctx context.Context, groupID *int64, previousResponseID string, sessionHash string, requestedModel string, excludedIDs map[int64]struct{}, requiredTransport OpenAIUpstreamTransport, requireCompact bool) (*AccountSelectionResult, OpenAIAccountScheduleDecision, error)`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:1017)
- 作用: 选择最合适的 `AccountWithScheduler` 候选对象或路径。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `previousResponseID` (`string`): `previousResponseID` 对应的业务 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `excludedIDs` (`map[int64]struct{}`): 需要排除的 ID 集合，通常用于调度避让。
- `requiredTransport` (`OpenAIUpstreamTransport`): 参数 `requiredTransport`，类型 `OpenAIUpstreamTransport`，具体语义需要结合调用上下文。
- `requireCompact` (`bool`): 参数 `requireCompact`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*AccountSelectionResult`
- `OpenAIAccountScheduleDecision`
- `error`

### `func (s *OpenAIGatewayService) SelectAccountWithSchedulerForImages(ctx context.Context, groupID *int64, sessionHash string, requestedModel string, excludedIDs map[int64]struct{}, requiredCapability OpenAIImagesCapability) (*AccountSelectionResult, OpenAIAccountScheduleDecision, error)`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:1030)
- 作用: 选择最合适的 `AccountWithSchedulerForImages` 候选对象或路径。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `excludedIDs` (`map[int64]struct{}`): 需要排除的 ID 集合，通常用于调度避让。
- `requiredCapability` (`OpenAIImagesCapability`): 参数 `requiredCapability`，类型 `OpenAIImagesCapability`，具体语义需要结合调用上下文。
返回值:
- `*AccountSelectionResult`
- `OpenAIAccountScheduleDecision`
- `error`

### `func (s *OpenAIGatewayService) selectAccountWithScheduler(ctx context.Context, groupID *int64, previousResponseID string, sessionHash string, requestedModel string, excludedIDs map[int64]struct{}, requiredTransport OpenAIUpstreamTransport, requiredImageCapability OpenAIImagesCapability, requireCompact bool) (*AccountSelectionResult, OpenAIAccountScheduleDecision, error)`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:1049)
- 作用: `OpenAIGatewayService` 的内部方法 `selectAccountWithScheduler`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `previousResponseID` (`string`): `previousResponseID` 对应的业务 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `excludedIDs` (`map[int64]struct{}`): 需要排除的 ID 集合，通常用于调度避让。
- `requiredTransport` (`OpenAIUpstreamTransport`): 参数 `requiredTransport`，类型 `OpenAIUpstreamTransport`，具体语义需要结合调用上下文。
- `requiredImageCapability` (`OpenAIImagesCapability`): 参数 `requiredImageCapability`，类型 `OpenAIImagesCapability`，具体语义需要结合调用上下文。
- `requireCompact` (`bool`): 参数 `requireCompact`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*AccountSelectionResult`
- `OpenAIAccountScheduleDecision`
- `error`

### `func (s *OpenAIGatewayService) isOpenAIAccountTransportCompatible(account *Account, requiredTransport OpenAIUpstreamTransport) bool`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:1153)
- 作用: `OpenAIGatewayService` 的内部方法 `isOpenAIAccountTransportCompatible`，用于处理该服务职责范围内的子流程。

参数:
- `account` (`*Account`): 账号对象。
- `requiredTransport` (`OpenAIUpstreamTransport`): 参数 `requiredTransport`，类型 `OpenAIUpstreamTransport`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *OpenAIGatewayService) ReportOpenAIAccountScheduleResult(accountID int64, success bool, firstTokenMs *int)`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:1163)
- 作用: `OpenAIGatewayService` 的内部方法 `ReportOpenAIAccountScheduleResult`，用于处理该服务职责范围内的子流程。

参数:
- `accountID` (`int64`): 目标账号 ID。
- `success` (`bool`): 参数 `success`，类型 `bool`，具体语义需要结合调用上下文。
- `firstTokenMs` (`*int`): 参数 `firstTokenMs`，类型 `*int`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *OpenAIGatewayService) RecordOpenAIAccountSwitch()`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:1171)
- 作用: 记录 `OpenAIAccountSwitch` 相关事件、指标或使用量。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpenAIGatewayService) SnapshotOpenAIAccountSchedulerMetrics() OpenAIAccountSchedulerMetricsSnapshot`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:1179)
- 作用: `OpenAIGatewayService` 的内部方法 `SnapshotOpenAIAccountSchedulerMetrics`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `OpenAIAccountSchedulerMetricsSnapshot`

### `func (s *OpenAIGatewayService) openAIWSSessionStickyTTL() time.Duration`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:1187)
- 作用: `OpenAIGatewayService` 的内部方法 `openAIWSSessionStickyTTL`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Duration`

### `func (s *OpenAIGatewayService) openAIWSLBTopK() int`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:1194)
- 作用: `OpenAIGatewayService` 的内部方法 `openAIWSLBTopK`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `int`

### `func (s *OpenAIGatewayService) openAIWSSchedulerWeights() GatewayOpenAIWSSchedulerScoreWeightsView`

- 定义位置: [backend/internal/service/openai_account_scheduler.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_account_scheduler.go:1201)
- 作用: `OpenAIGatewayService` 的内部方法 `openAIWSSchedulerWeights`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `GatewayOpenAIWSSchedulerScoreWeightsView`

### `func (s *OpenAIGatewayService) ForwardAsChatCompletions(ctx context.Context, c *gin.Context, account *Account, body []byte, promptCacheKey string, defaultMappedModel string) (*OpenAIForwardResult, error)`

- 定义位置: [backend/internal/service/openai_gateway_chat_completions.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_chat_completions.go:56)
- 作用: ForwardAsChatCompletions accepts a Chat Completions request body, converts it to OpenAI Responses API format, forwards to the OpenAI upstream, and converts the response back to Chat Completions format. 历史背景：该函数原本对所有 OpenAI 账号无差别走 CC→Responses 转换 + /v1/responses 端点——这在 OAuth（ChatGPT 内部 API 仅支持 Responses）和官方 APIKey 账号上是 正确的，但 sub2api 接入 DeepSeek/Kimi/GLM 等第三方 OpenAI 兼容上游后假设破裂： 这些上游普遍只支持 /v1/chat/completions，无 /v1/responses 端点。 当前路由策略（基于账号探测标记，详见 openai_compat.ShouldUseResponsesAPI）： - APIKey 账号 + 探测确认不支持 Responses → 走 forwardAsRawChatCompletions 直转上游 /v1/chat/completions，不做协议转换 - 其他所有情况（OAuth、APIKey 探测确认支持、未探测）→ 走原有 CC→Responses 转换路径（保留旧行为，存量未探测账号零兼容破坏）
- 源码注释: ForwardAsChatCompletions accepts a Chat Completions request body, converts it to OpenAI Responses API format, forwards to the OpenAI upstream, and converts the response back to Chat Completions format. 历史背景：该函数原本对所有 OpenAI 账号无差别走 CC→Responses 转换 + /v1/responses 端点——这在 OAuth（ChatGPT 内部 API 仅支持 Responses）和官方 APIKey 账号上是 正确的，但 sub2api 接入 DeepSeek/Kimi/GLM 等第三方 OpenAI 兼容上游后假设破裂： 这些上游普遍只支持 /v1/chat/completions，无 /v1/responses 端点。 当前路由策略（基于账号探测标记，详见 openai_compat.ShouldUseResponsesAPI）： - APIKey 账号 + 探测确认不支持 Responses → 走 forwardAsRawChatCompletions 直转上游 /v1/chat/completions，不做协议转换 - 其他所有情况（OAuth、APIKey 探测确认支持、未探测）→ 走原有 CC→Responses 转换路径（保留旧行为，存量未探测账号零兼容破坏）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `promptCacheKey` (`string`): 参数 `promptCacheKey`，类型 `string`，具体语义需要结合调用上下文。
- `defaultMappedModel` (`string`): 参数 `defaultMappedModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*OpenAIForwardResult`
- `error`

### `func (s *OpenAIGatewayService) handleChatCompletionsErrorResponse(resp *http.Response, c *gin.Context, account *Account) (*OpenAIForwardResult, error)`

- 定义位置: [backend/internal/service/openai_gateway_chat_completions.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_chat_completions.go:349)
- 作用: handleChatCompletionsErrorResponse reads an upstream error and returns it in OpenAI Chat Completions error format.
- 源码注释: handleChatCompletionsErrorResponse reads an upstream error and returns it in OpenAI Chat Completions error format.

参数:
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
返回值:
- `*OpenAIForwardResult`
- `error`

### `func (s *OpenAIGatewayService) handleChatBufferedStreamingResponse(resp *http.Response, c *gin.Context, originalModel string, billingModel string, upstreamModel string, startTime time.Time) (*OpenAIForwardResult, error)`

- 定义位置: [backend/internal/service/openai_gateway_chat_completions.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_chat_completions.go:360)
- 作用: handleChatBufferedStreamingResponse reads all Responses SSE events from the upstream, finds the terminal event, converts to a Chat Completions JSON response, and writes it to the client.
- 源码注释: handleChatBufferedStreamingResponse reads all Responses SSE events from the upstream, finds the terminal event, converts to a Chat Completions JSON response, and writes it to the client.

参数:
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
- `billingModel` (`string`): 参数 `billingModel`，类型 `string`，具体语义需要结合调用上下文。
- `upstreamModel` (`string`): 参数 `upstreamModel`，类型 `string`，具体语义需要结合调用上下文。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
返回值:
- `*OpenAIForwardResult`
- `error`

### `func (s *OpenAIGatewayService) handleChatStreamingResponse(resp *http.Response, c *gin.Context, originalModel string, billingModel string, upstreamModel string, includeUsage bool, startTime time.Time) (*OpenAIForwardResult, error)`

- 定义位置: [backend/internal/service/openai_gateway_chat_completions.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_chat_completions.go:404)
- 作用: handleChatStreamingResponse reads Responses SSE events from upstream, converts each to Chat Completions SSE chunks, and writes them to the client.
- 源码注释: handleChatStreamingResponse reads Responses SSE events from upstream, converts each to Chat Completions SSE chunks, and writes them to the client.

参数:
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
- `billingModel` (`string`): 参数 `billingModel`，类型 `string`，具体语义需要结合调用上下文。
- `upstreamModel` (`string`): 参数 `upstreamModel`，类型 `string`，具体语义需要结合调用上下文。
- `includeUsage` (`bool`): 参数 `includeUsage`，类型 `bool`，具体语义需要结合调用上下文。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
返回值:
- `*OpenAIForwardResult`
- `error`

### `func (s *OpenAIGatewayService) forwardAsRawChatCompletions(ctx context.Context, c *gin.Context, account *Account, body []byte, defaultMappedModel string) (*OpenAIForwardResult, error)`

- 定义位置: [backend/internal/service/openai_gateway_chat_completions_raw.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_chat_completions_raw.go:60)
- 作用: forwardAsRawChatCompletions 直转客户端的 Chat Completions 请求到上游 `{base_url}/v1/chat/completions`，**不**做 CC↔Responses 协议转换。 适用场景：account.platform=openai && account.type=apikey && 上游已被探测确认 不支持 /v1/responses 端点（如 DeepSeek/Kimi/GLM/Qwen 等第三方 OpenAI 兼容上游）。 与 ForwardAsChatCompletions 的关键差异： - 不调用 apicompat.ChatCompletionsToResponses，body 仅做模型 ID 改写 - 上游 URL 拼到 /v1/chat/completions 而非 /v1/responses - 流式响应 SSE 直接透传给客户端（上游 chunk 已是 CC 格式） - 非流式响应 JSON 直接透传，仅按需提取 usage - 不应用 codex OAuth transform（APIKey 路径无 OAuth） - 不注入 prompt_cache_key（OAuth 专属机制） 调用入口：openai_gateway_chat_completions.go::ForwardAsChatCompletions 在函数顶部按 openai_compat.ShouldUseResponsesAPI 分流。
- 源码注释: forwardAsRawChatCompletions 直转客户端的 Chat Completions 请求到上游 `{base_url}/v1/chat/completions`，**不**做 CC↔Responses 协议转换。 适用场景：account.platform=openai && account.type=apikey && 上游已被探测确认 不支持 /v1/responses 端点（如 DeepSeek/Kimi/GLM/Qwen 等第三方 OpenAI 兼容上游）。 与 ForwardAsChatCompletions 的关键差异： - 不调用 apicompat.ChatCompletionsToResponses，body 仅做模型 ID 改写 - 上游 URL 拼到 /v1/chat/completions 而非 /v1/responses - 流式响应 SSE 直接透传给客户端（上游 chunk 已是 CC 格式） - 非流式响应 JSON 直接透传，仅按需提取 usage - 不应用 codex OAuth transform（APIKey 路径无 OAuth） - 不注入 prompt_cache_key（OAuth 专属机制） 调用入口：openai_gateway_chat_completions.go::ForwardAsChatCompletions 在函数顶部按 openai_compat.ShouldUseResponsesAPI 分流。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `defaultMappedModel` (`string`): 参数 `defaultMappedModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*OpenAIForwardResult`
- `error`

### `func (s *OpenAIGatewayService) streamRawChatCompletions(c *gin.Context, resp *http.Response, originalModel string, billingModel string, upstreamModel string, reasoningEffort *string, serviceTier *string, startTime time.Time) (*OpenAIForwardResult, error)`

- 定义位置: [backend/internal/service/openai_gateway_chat_completions_raw.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_chat_completions_raw.go:234)
- 作用: streamRawChatCompletions 透传上游 CC SSE 流到客户端，并提取 usage（包括 末尾 [DONE] 之前的 chunk 中的 usage 字段，按 OpenAI CC 协议）。 usage 字段仅在客户端请求 stream_options.include_usage=true 时出现于上游响应中。 网关会对上游强制打开 include_usage 以保证计费完整，并原样向下游透传 usage， 让级联代理或下游计费系统也能拿到完整用量。
- 源码注释: streamRawChatCompletions 透传上游 CC SSE 流到客户端，并提取 usage（包括 末尾 [DONE] 之前的 chunk 中的 usage 字段，按 OpenAI CC 协议）。 usage 字段仅在客户端请求 stream_options.include_usage=true 时出现于上游响应中。 网关会对上游强制打开 include_usage 以保证计费完整，并原样向下游透传 usage， 让级联代理或下游计费系统也能拿到完整用量。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
- `billingModel` (`string`): 参数 `billingModel`，类型 `string`，具体语义需要结合调用上下文。
- `upstreamModel` (`string`): 参数 `upstreamModel`，类型 `string`，具体语义需要结合调用上下文。
- `reasoningEffort` (`*string`): 参数 `reasoningEffort`，类型 `*string`，具体语义需要结合调用上下文。
- `serviceTier` (`*string`): 参数 `serviceTier`，类型 `*string`，具体语义需要结合调用上下文。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
返回值:
- `*OpenAIForwardResult`
- `error`

### `func (s *OpenAIGatewayService) bufferRawChatCompletions(c *gin.Context, resp *http.Response, originalModel string, billingModel string, upstreamModel string, reasoningEffort *string, serviceTier *string, startTime time.Time) (*OpenAIForwardResult, error)`

- 定义位置: [backend/internal/service/openai_gateway_chat_completions_raw.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_chat_completions_raw.go:365)
- 作用: bufferRawChatCompletions 透传上游 CC 非流式 JSON 响应。
- 源码注释: bufferRawChatCompletions 透传上游 CC 非流式 JSON 响应。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
- `billingModel` (`string`): 参数 `billingModel`，类型 `string`，具体语义需要结合调用上下文。
- `upstreamModel` (`string`): 参数 `upstreamModel`，类型 `string`，具体语义需要结合调用上下文。
- `reasoningEffort` (`*string`): 参数 `reasoningEffort`，类型 `*string`，具体语义需要结合调用上下文。
- `serviceTier` (`*string`): 参数 `serviceTier`，类型 `*string`，具体语义需要结合调用上下文。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
返回值:
- `*OpenAIForwardResult`
- `error`

### `func (s *OpenAIGatewayService) ForwardAsAnthropic(ctx context.Context, c *gin.Context, account *Account, body []byte, promptCacheKey string, defaultMappedModel string) (*OpenAIForwardResult, error)`

- 定义位置: [backend/internal/service/openai_gateway_messages.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_messages.go:28)
- 作用: ForwardAsAnthropic accepts an Anthropic Messages request body, converts it to OpenAI Responses API format, forwards to the OpenAI upstream, and converts the response back to Anthropic Messages format. This enables Claude Code clients to access OpenAI models through the standard /v1/messages endpoint.
- 源码注释: ForwardAsAnthropic accepts an Anthropic Messages request body, converts it to OpenAI Responses API format, forwards to the OpenAI upstream, and converts the response back to Anthropic Messages format. This enables Claude Code clients to access OpenAI models through the standard /v1/messages endpoint.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `promptCacheKey` (`string`): 参数 `promptCacheKey`，类型 `string`，具体语义需要结合调用上下文。
- `defaultMappedModel` (`string`): 参数 `defaultMappedModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*OpenAIForwardResult`
- `error`

### `func (s *OpenAIGatewayService) handleAnthropicErrorResponse(resp *http.Response, c *gin.Context, account *Account) (*OpenAIForwardResult, error)`

- 定义位置: [backend/internal/service/openai_gateway_messages.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_messages.go:413)
- 作用: handleAnthropicErrorResponse reads an upstream error and returns it in Anthropic error format.
- 源码注释: handleAnthropicErrorResponse reads an upstream error and returns it in Anthropic error format.

参数:
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
返回值:
- `*OpenAIForwardResult`
- `error`

### `func (s *OpenAIGatewayService) handleAnthropicBufferedStreamingResponse(resp *http.Response, c *gin.Context, originalModel string, billingModel string, upstreamModel string, startTime time.Time) (*OpenAIForwardResult, error)`

- 定义位置: [backend/internal/service/openai_gateway_messages.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_messages.go:427)
- 作用: handleAnthropicBufferedStreamingResponse reads all Responses SSE events from the upstream streaming response, finds the terminal event (response.completed / response.incomplete / response.failed), converts the complete response to Anthropic Messages JSON format, and writes it to the client. This is used when the client requested stream=false but the upstream is always streaming.
- 源码注释: handleAnthropicBufferedStreamingResponse reads all Responses SSE events from the upstream streaming response, finds the terminal event (response.completed / response.incomplete / response.failed), converts the complete response to Anthropic Messages JSON format, and writes it to the client. This is used when the client requested stream=false but the upstream is always streaming.

参数:
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
- `billingModel` (`string`): 参数 `billingModel`，类型 `string`，具体语义需要结合调用上下文。
- `upstreamModel` (`string`): 参数 `upstreamModel`，类型 `string`，具体语义需要结合调用上下文。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
返回值:
- `*OpenAIForwardResult`
- `error`

### `func (s *OpenAIGatewayService) readOpenAICompatBufferedTerminal(resp *http.Response, logPrefix string, requestID string) (*apicompat.ResponsesResponse, OpenAIUsage, *apicompat.BufferedResponseAccumulator, error)`

- 定义位置: [backend/internal/service/openai_gateway_messages.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_messages.go:484)
- 作用: `OpenAIGatewayService` 的内部方法 `readOpenAICompatBufferedTerminal`，用于处理该服务职责范围内的子流程。

参数:
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `logPrefix` (`string`): 参数 `logPrefix`，类型 `string`，具体语义需要结合调用上下文。
- `requestID` (`string`): 请求唯一标识。
返回值:
- `*apicompat.ResponsesResponse`
- `OpenAIUsage`
- `*apicompat.BufferedResponseAccumulator`
- `error`

### `func (s *OpenAIGatewayService) handleAnthropicStreamingResponse(resp *http.Response, c *gin.Context, originalModel string, billingModel string, upstreamModel string, startTime time.Time) (*OpenAIForwardResult, error)`

- 定义位置: [backend/internal/service/openai_gateway_messages.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_messages.go:637)
- 作用: handleAnthropicStreamingResponse reads Responses SSE events from upstream, converts each to Anthropic SSE events, and writes them to the client. When StreamKeepaliveInterval is configured, it uses a goroutine + channel pattern to send Anthropic ping events during periods of upstream silence, preventing proxy/client timeout disconnections.
- 源码注释: handleAnthropicStreamingResponse reads Responses SSE events from upstream, converts each to Anthropic SSE events, and writes them to the client. When StreamKeepaliveInterval is configured, it uses a goroutine + channel pattern to send Anthropic ping events during periods of upstream silence, preventing proxy/client timeout disconnections.

参数:
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
- `billingModel` (`string`): 参数 `billingModel`，类型 `string`，具体语义需要结合调用上下文。
- `upstreamModel` (`string`): 参数 `upstreamModel`，类型 `string`，具体语义需要结合调用上下文。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
返回值:
- `*OpenAIForwardResult`
- `error`

### `func (s *OpenAIGatewayService) ResolveChannelMapping(ctx context.Context, groupID int64, model string) ChannelMappingResult`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:419)
- 作用: ResolveChannelMapping 解析渠道级模型映射（代理到 ChannelService）
- 源码注释: ResolveChannelMapping 解析渠道级模型映射（代理到 ChannelService）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
- `model` (`string`): 模型名称。
返回值:
- `ChannelMappingResult`

### `func (s *OpenAIGatewayService) IsModelRestricted(ctx context.Context, groupID int64, model string) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:427)
- 作用: IsModelRestricted 检查模型是否被渠道限制（代理到 ChannelService）
- 源码注释: IsModelRestricted 检查模型是否被渠道限制（代理到 ChannelService）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
- `model` (`string`): 模型名称。
返回值:
- `bool`

### `func (s *OpenAIGatewayService) ResolveChannelMappingAndRestrict(ctx context.Context, groupID *int64, model string) (ChannelMappingResult, bool)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:436)
- 作用: ResolveChannelMappingAndRestrict 解析渠道映射。 模型限制检查已移至调度阶段，restricted 始终返回 false。
- 源码注释: ResolveChannelMappingAndRestrict 解析渠道映射。 模型限制检查已移至调度阶段，restricted 始终返回 false。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `model` (`string`): 模型名称。
返回值:
- `ChannelMappingResult`
- `bool`

### `func (s *OpenAIGatewayService) isCodexImageGenerationBridgeEnabled(ctx context.Context, account *Account, apiKey *APIKey) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:443)
- 作用: `OpenAIGatewayService` 的内部方法 `isCodexImageGenerationBridgeEnabled`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `apiKey` (`*APIKey`): API Key 对象。
返回值:
- `bool`

### `func (s *OpenAIGatewayService) checkChannelPricingRestriction(ctx context.Context, groupID *int64, requestedModel string) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:458)
- 作用: `OpenAIGatewayService` 的内部方法 `checkChannelPricingRestriction`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `bool`

### `func (s *OpenAIGatewayService) isUpstreamModelRestrictedByChannel(ctx context.Context, groupID int64, account *Account, requestedModel string, requireCompact bool) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:470)
- 作用: `OpenAIGatewayService` 的内部方法 `isUpstreamModelRestrictedByChannel`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
- `account` (`*Account`): 账号对象。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `requireCompact` (`bool`): 参数 `requireCompact`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *OpenAIGatewayService) needsUpstreamChannelRestrictionCheck(ctx context.Context, groupID *int64) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:481)
- 作用: `OpenAIGatewayService` 的内部方法 `needsUpstreamChannelRestrictionCheck`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
返回值:
- `bool`

### `func (s *OpenAIGatewayService) ReplaceModelInBody(body []byte, newModel string) []byte`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:497)
- 作用: ReplaceModelInBody 替换请求体中的 JSON model 字段（通用 gjson/sjson 实现）。
- 源码注释: ReplaceModelInBody 替换请求体中的 JSON model 字段（通用 gjson/sjson 实现）。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `newModel` (`string`): 参数 `newModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]byte`

### `func (s *OpenAIGatewayService) getCodexSnapshotThrottle() *accountWriteThrottle`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:501)
- 作用: `OpenAIGatewayService` 的内部方法 `getCodexSnapshotThrottle`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `*accountWriteThrottle`

### `func (s *OpenAIGatewayService) billingDeps() *billingDeps`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:508)
- 作用: `OpenAIGatewayService` 的内部方法 `billingDeps`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `*billingDeps`

### `func (s *OpenAIGatewayService) CloseOpenAIWSPool()`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:521)
- 作用: CloseOpenAIWSPool 关闭 OpenAI WebSocket 连接池的后台 worker 和空闲连接。 应在应用优雅关闭时调用。
- 源码注释: CloseOpenAIWSPool 关闭 OpenAI WebSocket 连接池的后台 worker 和空闲连接。 应在应用优雅关闭时调用。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpenAIGatewayService) logOpenAIWSModeBootstrap()`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:527)
- 作用: `OpenAIGatewayService` 的内部方法 `logOpenAIWSModeBootstrap`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpenAIGatewayService) getCodexClientRestrictionDetector() CodexClientRestrictionDetector`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:552)
- 作用: `OpenAIGatewayService` 的内部方法 `getCodexClientRestrictionDetector`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `CodexClientRestrictionDetector`

### `func (s *OpenAIGatewayService) getOpenAIWSProtocolResolver() OpenAIWSProtocolResolver`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:563)
- 作用: `OpenAIGatewayService` 的内部方法 `getOpenAIWSProtocolResolver`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `OpenAIWSProtocolResolver`

### `func (s *OpenAIGatewayService) writeOpenAIWSFallbackErrorResponse(c *gin.Context, account *Account, wsErr error) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:713)
- 作用: `OpenAIGatewayService` 的内部方法 `writeOpenAIWSFallbackErrorResponse`，用于处理该服务职责范围内的子流程。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `wsErr` (`error`): 参数 `wsErr`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *OpenAIGatewayService) openAIWSRetryBackoff(attempt int) time.Duration`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:748)
- 作用: `OpenAIGatewayService` 的内部方法 `openAIWSRetryBackoff`，用于处理该服务职责范围内的子流程。

参数:
- `attempt` (`int`): 参数 `attempt`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `time.Duration`

### `func (s *OpenAIGatewayService) openAIWSRetryTotalBudget() time.Duration`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:810)
- 作用: `OpenAIGatewayService` 的内部方法 `openAIWSRetryTotalBudget`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Duration`

### `func (s *OpenAIGatewayService) recordOpenAIWSRetryAttempt(backoff time.Duration)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:821)
- 作用: `OpenAIGatewayService` 的内部方法 `recordOpenAIWSRetryAttempt`，用于处理该服务职责范围内的子流程。

参数:
- `backoff` (`time.Duration`): 参数 `backoff`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *OpenAIGatewayService) recordOpenAIWSRetryExhausted()`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:831)
- 作用: `OpenAIGatewayService` 的内部方法 `recordOpenAIWSRetryExhausted`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpenAIGatewayService) recordOpenAIWSNonRetryableFastFallback()`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:838)
- 作用: `OpenAIGatewayService` 的内部方法 `recordOpenAIWSNonRetryableFastFallback`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *OpenAIGatewayService) SnapshotOpenAIWSRetryMetrics() OpenAIWSRetryMetricsSnapshot`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:845)
- 作用: `OpenAIGatewayService` 的内部方法 `SnapshotOpenAIWSRetryMetrics`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `OpenAIWSRetryMetricsSnapshot`

### `func (s *OpenAIGatewayService) detectCodexClientRestriction(c *gin.Context, account *Account) CodexClientRestrictionDetectionResult`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:883)
- 作用: `OpenAIGatewayService` 的内部方法 `detectCodexClientRestriction`，用于处理该服务职责范围内的子流程。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
返回值:
- `CodexClientRestrictionDetectionResult`

### `func (s *OpenAIGatewayService) ExtractSessionID(c *gin.Context, body []byte) string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1135)
- 作用: ExtractSessionID extracts the raw session ID from headers or body without hashing. Used by ForwardAsAnthropic to pass as prompt_cache_key for upstream cache.
- 源码注释: ExtractSessionID extracts the raw session ID from headers or body without hashing. Used by ForwardAsAnthropic to pass as prompt_cache_key for upstream cache.

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `string`

### `func (s *OpenAIGatewayService) GenerateExplicitSessionHash(c *gin.Context, body []byte) string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1167)
- 作用: GenerateExplicitSessionHash generates a sticky-session hash only from explicit client session signals. It intentionally skips content-derived fallback and is used by stateless endpoints such as /v1/images.
- 源码注释: GenerateExplicitSessionHash generates a sticky-session hash only from explicit client session signals. It intentionally skips content-derived fallback and is used by stateless endpoints such as /v1/images.

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `string`

### `func (s *OpenAIGatewayService) GenerateSessionHash(c *gin.Context, body []byte) string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1185)
- 作用: GenerateSessionHash generates a sticky-session hash for OpenAI requests. Priority: 1. Header: session_id 2. Header: conversation_id 3. Body:   prompt_cache_key (opencode) 4. Body:   content-based fallback (model + system + tools + first user message)
- 源码注释: GenerateSessionHash generates a sticky-session hash for OpenAI requests. Priority: 1. Header: session_id 2. Header: conversation_id 3. Body:   prompt_cache_key (opencode) 4. Body:   content-based fallback (model + system + tools + first user message)

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `string`

### `func (s *OpenAIGatewayService) GenerateSessionHashWithFallback(c *gin.Context, body []byte, fallbackSeed string) string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1206)
- 作用: GenerateSessionHashWithFallback 先按常规信号生成会话哈希； 当未携带 session_id/conversation_id/prompt_cache_key 时，使用 fallbackSeed 生成稳定哈希。 该方法用于 WS ingress，避免会话信号缺失时发生跨账号漂移。
- 源码注释: GenerateSessionHashWithFallback 先按常规信号生成会话哈希； 当未携带 session_id/conversation_id/prompt_cache_key 时，使用 fallbackSeed 生成稳定哈希。 该方法用于 WS ingress，避免会话信号缺失时发生跨账号漂移。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `fallbackSeed` (`string`): 参数 `fallbackSeed`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (s *OpenAIGatewayService) BindStickySession(ctx context.Context, groupID *int64, sessionHash string, accountID int64) error`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1235)
- 作用: BindStickySession sets session -> account binding with standard TTL.
- 源码注释: BindStickySession sets session -> account binding with standard TTL.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `error`

### `func (s *OpenAIGatewayService) SelectAccount(ctx context.Context, groupID *int64, sessionHash string) (*Account, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1247)
- 作用: SelectAccount selects an OpenAI account with sticky session support
- 源码注释: SelectAccount selects an OpenAI account with sticky session support

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
返回值:
- `*Account`
- `error`

### `func (s *OpenAIGatewayService) SelectAccountForModel(ctx context.Context, groupID *int64, sessionHash string, requestedModel string) (*Account, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1252)
- 作用: SelectAccountForModel selects an account supporting the requested model
- 源码注释: SelectAccountForModel selects an account supporting the requested model

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `*Account`
- `error`

### `func (s *OpenAIGatewayService) SelectAccountForModelWithExclusions(ctx context.Context, groupID *int64, sessionHash string, requestedModel string, excludedIDs map[int64]struct{}) (*Account, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1258)
- 作用: SelectAccountForModelWithExclusions selects an account supporting the requested model while excluding specified accounts. SelectAccountForModelWithExclusions 选择支持指定模型的账号，同时排除指定的账号。
- 源码注释: SelectAccountForModelWithExclusions selects an account supporting the requested model while excluding specified accounts. SelectAccountForModelWithExclusions 选择支持指定模型的账号，同时排除指定的账号。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `excludedIDs` (`map[int64]struct{}`): 需要排除的 ID 集合，通常用于调度避让。
返回值:
- `*Account`
- `error`

### `func (s *OpenAIGatewayService) selectAccountForModelWithExclusions(ctx context.Context, groupID *int64, sessionHash string, requestedModel string, excludedIDs map[int64]struct{}, requireCompact bool, stickyAccountID int64) (*Account, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1346)
- 作用: `OpenAIGatewayService` 的内部方法 `selectAccountForModelWithExclusions`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `excludedIDs` (`map[int64]struct{}`): 需要排除的 ID 集合，通常用于调度避让。
- `requireCompact` (`bool`): 参数 `requireCompact`，类型 `bool`，具体语义需要结合调用上下文。
- `stickyAccountID` (`int64`): `stickyAccountID` 对应的业务 ID。
返回值:
- `*Account`
- `error`

### `func (s *OpenAIGatewayService) tryStickySessionHit(ctx context.Context, groupID *int64, sessionHash, requestedModel string, excludedIDs map[int64]struct{}, requireCompact bool, stickyAccountID int64) *Account`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1389)
- 作用: tryStickySessionHit 尝试从粘性会话获取账号。 如果命中且账号可用则返回账号；如果账号不可用则清理会话并返回 nil。 tryStickySessionHit attempts to get account from sticky session. Returns account if hit and usable; clears session and returns nil if account is unavailable.
- 源码注释: tryStickySessionHit 尝试从粘性会话获取账号。 如果命中且账号可用则返回账号；如果账号不可用则清理会话并返回 nil。 tryStickySessionHit attempts to get account from sticky session. Returns account if hit and usable; clears session and returns nil if account is unavailable.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `excludedIDs` (`map[int64]struct{}`): 需要排除的 ID 集合，通常用于调度避让。
- `requireCompact` (`bool`): 参数 `requireCompact`，类型 `bool`，具体语义需要结合调用上下文。
- `stickyAccountID` (`int64`): `stickyAccountID` 对应的业务 ID。
返回值:
- `*Account`

### `func (s *OpenAIGatewayService) selectBestAccount(ctx context.Context, groupID *int64, accounts []Account, requestedModel string, excludedIDs map[int64]struct{}, requireCompact bool) (*Account, bool)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1448)
- 作用: selectBestAccount 从候选账号中选择最佳账号（优先级 + LRU）。 返回 nil 表示无可用账号。 selectBestAccount selects the best account from candidates (priority + LRU). Returns nil if no available account. The second return reports whether at least one candidate was filtered out solely because it lacks compact support (only meaningful when requireCompact=true).
- 源码注释: selectBestAccount 从候选账号中选择最佳账号（优先级 + LRU）。 返回 nil 表示无可用账号。 selectBestAccount selects the best account from candidates (priority + LRU). Returns nil if no available account. The second return reports whether at least one candidate was filtered out solely because it lacks compact support (only meaningful when requireCompact=true).

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `accounts` (`[]Account`): 账号对象集合。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `excludedIDs` (`map[int64]struct{}`): 需要排除的 ID 集合，通常用于调度避让。
- `requireCompact` (`bool`): 参数 `requireCompact`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*Account`
- `bool`

### `func (s *OpenAIGatewayService) isBetterAccount(candidate, current *Account) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1514)
- 作用: isBetterAccount 判断 candidate 是否比 current 更优。 规则：优先级更高（数值更小）优先；同优先级时，未使用过的优先，其次是最久未使用的。 isBetterAccount checks if candidate is better than current. Rules: higher priority (lower value) wins; same priority: never used > least recently used.
- 源码注释: isBetterAccount 判断 candidate 是否比 current 更优。 规则：优先级更高（数值更小）优先；同优先级时，未使用过的优先，其次是最久未使用的。 isBetterAccount checks if candidate is better than current. Rules: higher priority (lower value) wins; same priority: never used > least recently used.

参数:
- `candidate` (`*Account`): 参数 `candidate`，类型 `*Account`，具体语义需要结合调用上下文。
- `current` (`*Account`): 参数 `current`，类型 `*Account`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *OpenAIGatewayService) SelectAccountWithLoadAwareness(ctx context.Context, groupID *int64, sessionHash string, requestedModel string, excludedIDs map[int64]struct{}) (*AccountSelectionResult, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1543)
- 作用: SelectAccountWithLoadAwareness selects an account with load-awareness and wait plan.
- 源码注释: SelectAccountWithLoadAwareness selects an account with load-awareness and wait plan.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `excludedIDs` (`map[int64]struct{}`): 需要排除的 ID 集合，通常用于调度避让。
返回值:
- `*AccountSelectionResult`
- `error`

### `func (s *OpenAIGatewayService) selectAccountWithLoadAwareness(ctx context.Context, groupID *int64, sessionHash string, requestedModel string, excludedIDs map[int64]struct{}, requireCompact bool) (*AccountSelectionResult, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1547)
- 作用: `OpenAIGatewayService` 的内部方法 `selectAccountWithLoadAwareness`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `excludedIDs` (`map[int64]struct{}`): 需要排除的 ID 集合，通常用于调度避让。
- `requireCompact` (`bool`): 参数 `requireCompact`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*AccountSelectionResult`
- `error`

### `func (s *OpenAIGatewayService) listSchedulableAccounts(ctx context.Context, groupID *int64) ([]Account, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1818)
- 作用: `OpenAIGatewayService` 的内部方法 `listSchedulableAccounts`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
返回值:
- `[]Account`
- `error`

### `func (s *OpenAIGatewayService) tryAcquireAccountSlot(ctx context.Context, accountID int64, maxConcurrency int) (*AcquireResult, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1838)
- 作用: `OpenAIGatewayService` 的内部方法 `tryAcquireAccountSlot`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
- `maxConcurrency` (`int`): 参数 `maxConcurrency`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*AcquireResult`
- `error`

### `func (s *OpenAIGatewayService) resolveFreshSchedulableOpenAIAccount(ctx context.Context, account *Account, requestedModel string, requireCompact bool) *Account`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1845)
- 作用: `OpenAIGatewayService` 的内部方法 `resolveFreshSchedulableOpenAIAccount`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `requireCompact` (`bool`): 参数 `requireCompact`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*Account`

### `func (s *OpenAIGatewayService) recheckSelectedOpenAIAccountFromDB(ctx context.Context, account *Account, requestedModel string, requireCompact bool) *Account`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1865)
- 作用: `OpenAIGatewayService` 的内部方法 `recheckSelectedOpenAIAccountFromDB`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `requireCompact` (`bool`): 参数 `requireCompact`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*Account`

### `func (s *OpenAIGatewayService) getSchedulableAccount(ctx context.Context, accountID int64) (*Account, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1886)
- 作用: `OpenAIGatewayService` 的内部方法 `getSchedulableAccount`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `*Account`
- `error`

### `func (s *OpenAIGatewayService) hydrateSelectedAccount(ctx context.Context, account *Account) (*Account, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1902)
- 作用: `OpenAIGatewayService` 的内部方法 `hydrateSelectedAccount`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `*Account`
- `error`

### `func (s *OpenAIGatewayService) newSelectionResult(ctx context.Context, account *Account, acquired bool, release func(), waitPlan *AccountWaitPlan) (*AccountSelectionResult, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1916)
- 作用: `OpenAIGatewayService` 的内部方法 `newSelectionResult`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `acquired` (`bool`): 参数 `acquired`，类型 `bool`，具体语义需要结合调用上下文。
- `release` (`func()`): 参数 `release`，类型 `func()`，具体语义需要结合调用上下文。
- `waitPlan` (`*AccountWaitPlan`): 参数 `waitPlan`，类型 `*AccountWaitPlan`，具体语义需要结合调用上下文。
返回值:
- `*AccountSelectionResult`
- `error`

### `func (s *OpenAIGatewayService) schedulingConfig() config.GatewaySchedulingConfig`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1929)
- 作用: `OpenAIGatewayService` 的内部方法 `schedulingConfig`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `config.GatewaySchedulingConfig`

### `func (s *OpenAIGatewayService) GetAccessToken(ctx context.Context, account *Account) (string, string, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1944)
- 作用: GetAccessToken gets the access token for an OpenAI account
- 源码注释: GetAccessToken gets the access token for an OpenAI account

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `string`
- `string`
- `error`

### `func (s *OpenAIGatewayService) shouldFailoverUpstreamError(statusCode int) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1972)
- 作用: `OpenAIGatewayService` 的内部方法 `shouldFailoverUpstreamError`，用于处理该服务职责范围内的子流程。

参数:
- `statusCode` (`int`): HTTP 状态码或上游错误码。
返回值:
- `bool`

### `func (s *OpenAIGatewayService) shouldFailoverOpenAIUpstreamResponse(statusCode int, upstreamMsg string, upstreamBody []byte) bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1981)
- 作用: `OpenAIGatewayService` 的内部方法 `shouldFailoverOpenAIUpstreamResponse`，用于处理该服务职责范围内的子流程。

参数:
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `upstreamMsg` (`string`): 参数 `upstreamMsg`，类型 `string`，具体语义需要结合调用上下文。
- `upstreamBody` (`[]byte`): 字节数据 `upstreamBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `bool`

### `func (s *OpenAIGatewayService) handleFailoverSideEffects(ctx context.Context, resp *http.Response, account *Account)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1988)
- 作用: `OpenAIGatewayService` 的内部方法 `handleFailoverSideEffects`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `account` (`*Account`): 账号对象。
返回值:
- 无返回值。

### `func (s *OpenAIGatewayService) Forward(ctx context.Context, c *gin.Context, account *Account, body []byte) (*OpenAIForwardResult, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:1994)
- 作用: Forward forwards request to OpenAI API
- 源码注释: Forward forwards request to OpenAI API

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `*OpenAIForwardResult`
- `error`

### `func (s *OpenAIGatewayService) forwardOpenAIPassthrough(ctx context.Context, c *gin.Context, account *Account, body []byte, reqModel string, reasoningEffort *string, reqStream bool, startTime time.Time) (*OpenAIForwardResult, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:2832)
- 作用: `OpenAIGatewayService` 的内部方法 `forwardOpenAIPassthrough`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `reqModel` (`string`): 参数 `reqModel`，类型 `string`，具体语义需要结合调用上下文。
- `reasoningEffort` (`*string`): 参数 `reasoningEffort`，类型 `*string`，具体语义需要结合调用上下文。
- `reqStream` (`bool`): 参数 `reqStream`，类型 `bool`，具体语义需要结合调用上下文。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
返回值:
- `*OpenAIForwardResult`
- `error`

### `func (s *OpenAIGatewayService) buildUpstreamRequestOpenAIPassthrough(ctx context.Context, c *gin.Context, account *Account, body []byte, token string) (*http.Request, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:3105)
- 作用: `OpenAIGatewayService` 的内部方法 `buildUpstreamRequestOpenAIPassthrough`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `token` (`string`): 访问令牌、临时令牌或通用 token。
返回值:
- `*http.Request`
- `error`

### `func (s *OpenAIGatewayService) handleFailoverErrorResponsePassthrough(ctx context.Context, resp *http.Response, c *gin.Context, account *Account, requestBody []byte) error`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:3225)
- 作用: `OpenAIGatewayService` 的内部方法 `handleFailoverErrorResponsePassthrough`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `requestBody` (`[]byte`): 字节数据 `requestBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `error`

### `func (s *OpenAIGatewayService) handleErrorResponsePassthrough(ctx context.Context, resp *http.Response, c *gin.Context, account *Account, requestBody []byte) error`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:3268)
- 作用: `OpenAIGatewayService` 的内部方法 `handleErrorResponsePassthrough`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `requestBody` (`[]byte`): 字节数据 `requestBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `error`

### `func (s *OpenAIGatewayService) isOpenAIPassthroughTimeoutHeadersAllowed() bool`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:3340)
- 作用: `OpenAIGatewayService` 的内部方法 `isOpenAIPassthroughTimeoutHeadersAllowed`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (s *OpenAIGatewayService) newOpenAIStreamFailoverError(c *gin.Context, account *Account, passthrough bool, upstreamRequestID string, payload []byte, message string) *UpstreamFailoverError`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:3432)
- 作用: `OpenAIGatewayService` 的内部方法 `newOpenAIStreamFailoverError`，用于处理该服务职责范围内的子流程。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `passthrough` (`bool`): 参数 `passthrough`，类型 `bool`，具体语义需要结合调用上下文。
- `upstreamRequestID` (`string`): `upstreamRequestID` 对应的业务 ID。
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
- `message` (`string`): 错误信息、提示语或日志文本。
返回值:
- `*UpstreamFailoverError`

### `func (s *OpenAIGatewayService) handleStreamingResponsePassthrough(ctx context.Context, resp *http.Response, c *gin.Context, account *Account, startTime time.Time, originalModel string, mappedModel string) (*openaiStreamingResultPassthrough, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:3482)
- 作用: `OpenAIGatewayService` 的内部方法 `handleStreamingResponsePassthrough`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
- `mappedModel` (`string`): 映射后的模型名称。
返回值:
- `*openaiStreamingResultPassthrough`
- `error`

### `func (s *OpenAIGatewayService) handleNonStreamingResponsePassthrough(ctx context.Context, resp *http.Response, c *gin.Context, originalModel string, mappedModel string) (*openaiNonStreamingResultPassthrough, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:3655)
- 作用: `OpenAIGatewayService` 的内部方法 `handleNonStreamingResponsePassthrough`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
- `mappedModel` (`string`): 映射后的模型名称。
返回值:
- `*openaiNonStreamingResultPassthrough`
- `error`

### `func (s *OpenAIGatewayService) handlePassthroughSSEToJSON(resp *http.Response, c *gin.Context, body []byte, originalModel string, mappedModel string) (*openaiNonStreamingResultPassthrough, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:3709)
- 作用: handlePassthroughSSEToJSON converts an SSE response body into a JSON response for the passthrough path. It mirrors handleSSEToJSON while preserving passthrough payloads, except compact-only model remapping may rewrite model fields back to the original requested model.
- 源码注释: handlePassthroughSSEToJSON converts an SSE response body into a JSON response for the passthrough path. It mirrors handleSSEToJSON while preserving passthrough payloads, except compact-only model remapping may rewrite model fields back to the original requested model.

参数:
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
- `mappedModel` (`string`): 映射后的模型名称。
返回值:
- `*openaiNonStreamingResultPassthrough`
- `error`

### `func (s *OpenAIGatewayService) buildUpstreamRequest(ctx context.Context, c *gin.Context, account *Account, body []byte, token string, isStream bool, promptCacheKey string, isCodexCLI bool) (*http.Request, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:3815)
- 作用: `OpenAIGatewayService` 的内部方法 `buildUpstreamRequest`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `token` (`string`): 访问令牌、临时令牌或通用 token。
- `isStream` (`bool`): 布尔控制参数 `isStream`，用于开关或条件判断。
- `promptCacheKey` (`string`): 参数 `promptCacheKey`，类型 `string`，具体语义需要结合调用上下文。
- `isCodexCLI` (`bool`): 布尔控制参数 `isCodexCLI`，用于开关或条件判断。
返回值:
- `*http.Request`
- `error`

### `func (s *OpenAIGatewayService) handleErrorResponse(ctx context.Context, resp *http.Response, c *gin.Context, account *Account, requestBody []byte) (*OpenAIForwardResult, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:3921)
- 作用: `OpenAIGatewayService` 的内部方法 `handleErrorResponse`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `requestBody` (`[]byte`): 字节数据 `requestBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `*OpenAIForwardResult`
- `error`

### `func (s *OpenAIGatewayService) handleCompatErrorResponse(resp *http.Response, c *gin.Context, account *Account, writeError compatErrorWriter) (*OpenAIForwardResult, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:4078)
- 作用: handleCompatErrorResponse is the shared non-failover error handler for the Chat Completions and Anthropic Messages compat paths. It mirrors the logic of handleErrorResponse (passthrough rules, ShouldHandleErrorCode, rate-limit tracking, secondary failover) but delegates the final error write to the format-specific writer function.
- 源码注释: handleCompatErrorResponse is the shared non-failover error handler for the Chat Completions and Anthropic Messages compat paths. It mirrors the logic of handleErrorResponse (passthrough rules, ShouldHandleErrorCode, rate-limit tracking, secondary failover) but delegates the final error write to the format-specific writer function.

参数:
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `writeError` (`compatErrorWriter`): 参数 `writeError`，类型 `compatErrorWriter`，具体语义需要结合调用上下文。
返回值:
- `*OpenAIForwardResult`
- `error`

### `func (s *OpenAIGatewayService) handleStreamingResponse(ctx context.Context, resp *http.Response, c *gin.Context, account *Account, startTime time.Time, originalModel, mappedModel string) (*openaiStreamingResult, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:4196)
- 作用: `OpenAIGatewayService` 的内部方法 `handleStreamingResponse`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
- `mappedModel` (`string`): 映射后的模型名称。
返回值:
- `*openaiStreamingResult`
- `error`

### `func (s *OpenAIGatewayService) replaceModelInSSELine(line, fromModel, toModel string) string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:4651)
- 作用: `OpenAIGatewayService` 的内部方法 `replaceModelInSSELine`，用于处理该服务职责范围内的子流程。

参数:
- `line` (`string`): 参数 `line`，类型 `string`，具体语义需要结合调用上下文。
- `fromModel` (`string`): 参数 `fromModel`，类型 `string`，具体语义需要结合调用上下文。
- `toModel` (`string`): 参数 `toModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (s *OpenAIGatewayService) correctToolCallsInResponseBody(body []byte) []byte`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:4682)
- 作用: correctToolCallsInResponseBody 修正响应体中的工具调用
- 源码注释: correctToolCallsInResponseBody 修正响应体中的工具调用

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`

### `func (s *OpenAIGatewayService) parseSSEUsage(data string, usage *OpenAIUsage)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:4694)
- 作用: `OpenAIGatewayService` 的内部方法 `parseSSEUsage`，用于处理该服务职责范围内的子流程。

参数:
- `data` (`string`): 待处理的数据载荷。
- `usage` (`*OpenAIUsage`): 参数 `usage`，类型 `*OpenAIUsage`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *OpenAIGatewayService) parseSSEUsageBytes(data []byte, usage *OpenAIUsage)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:4698)
- 作用: `OpenAIGatewayService` 的内部方法 `parseSSEUsageBytes`，用于处理该服务职责范围内的子流程。

参数:
- `data` (`[]byte`): 待处理的数据载荷。
- `usage` (`*OpenAIUsage`): 参数 `usage`，类型 `*OpenAIUsage`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *OpenAIGatewayService) handleNonStreamingResponse(ctx context.Context, resp *http.Response, c *gin.Context, account *Account, originalModel, mappedModel string) (*openaiNonStreamingResult, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:4737)
- 作用: `OpenAIGatewayService` 的内部方法 `handleNonStreamingResponse`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
- `mappedModel` (`string`): 映射后的模型名称。
返回值:
- `*openaiNonStreamingResult`
- `error`

### `func (s *OpenAIGatewayService) handleSSEToJSON(resp *http.Response, c *gin.Context, body []byte, originalModel, mappedModel string) (*openaiNonStreamingResult, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:4795)
- 作用: `OpenAIGatewayService` 的内部方法 `handleSSEToJSON`，用于处理该服务职责范围内的子流程。

参数:
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
- `mappedModel` (`string`): 映射后的模型名称。
返回值:
- `*openaiNonStreamingResult`
- `error`

### `func (s *OpenAIGatewayService) writeOpenAINonStreamingProtocolError(resp *http.Response, c *gin.Context, message string) error`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:4886)
- 作用: `OpenAIGatewayService` 的内部方法 `writeOpenAINonStreamingProtocolError`，用于处理该服务职责范围内的子流程。

参数:
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `message` (`string`): 错误信息、提示语或日志文本。
返回值:
- `error`

### `func (s *OpenAIGatewayService) parseSSEUsageFromBody(body string) *OpenAIUsage`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:4988)
- 作用: `OpenAIGatewayService` 的内部方法 `parseSSEUsageFromBody`，用于处理该服务职责范围内的子流程。

参数:
- `body` (`string`): 原始请求体或响应体字节内容。
返回值:
- `*OpenAIUsage`

### `func (s *OpenAIGatewayService) replaceModelInSSEBody(body, fromModel, toModel string) string`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:4996)
- 作用: `OpenAIGatewayService` 的内部方法 `replaceModelInSSEBody`，用于处理该服务职责范围内的子流程。

参数:
- `body` (`string`): 原始请求体或响应体字节内容。
- `fromModel` (`string`): 参数 `fromModel`，类型 `string`，具体语义需要结合调用上下文。
- `toModel` (`string`): 参数 `toModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (s *OpenAIGatewayService) validateUpstreamBaseURL(raw string) (string, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5007)
- 作用: `OpenAIGatewayService` 的内部方法 `validateUpstreamBaseURL`，用于处理该服务职责范围内的子流程。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `string`
- `error`

### `func (s *OpenAIGatewayService) replaceModelInResponseBody(body []byte, fromModel, toModel string) []byte`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5244)
- 作用: `OpenAIGatewayService` 的内部方法 `replaceModelInResponseBody`，用于处理该服务职责范围内的子流程。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `fromModel` (`string`): 参数 `fromModel`，类型 `string`，具体语义需要结合调用上下文。
- `toModel` (`string`): 参数 `toModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]byte`

### `func (s *OpenAIGatewayService) RecordUsage(ctx context.Context, input *OpenAIRecordUsageInput) error`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5273)
- 作用: RecordUsage records usage and deducts balance
- 源码注释: RecordUsage records usage and deducts balance

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*OpenAIRecordUsageInput`): 参数 `input`，类型 `*OpenAIRecordUsageInput`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *OpenAIGatewayService) calculateOpenAIRecordUsageCost(ctx context.Context, result *OpenAIForwardResult, apiKey *APIKey, billingModels []string, multiplier float64, imageMultiplier float64, tokens UsageTokens, serviceTier string) (*CostBreakdown, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5489)
- 作用: `OpenAIGatewayService` 的内部方法 `calculateOpenAIRecordUsageCost`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `result` (`*OpenAIForwardResult`): 参数 `result`，类型 `*OpenAIForwardResult`，具体语义需要结合调用上下文。
- `apiKey` (`*APIKey`): API Key 对象。
- `billingModels` (`[]string`): 参数 `billingModels`，类型 `[]string`，具体语义需要结合调用上下文。
- `multiplier` (`float64`): 参数 `multiplier`，类型 `float64`，具体语义需要结合调用上下文。
- `imageMultiplier` (`float64`): 参数 `imageMultiplier`，类型 `float64`，具体语义需要结合调用上下文。
- `tokens` (`UsageTokens`): 参数 `tokens`，类型 `UsageTokens`，具体语义需要结合调用上下文。
- `serviceTier` (`string`): 参数 `serviceTier`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*CostBreakdown`
- `error`

### `func (s *OpenAIGatewayService) calculateOpenAIRecordUsageTokenCost(ctx context.Context, apiKey *APIKey, billingModel string, multiplier float64, tokens UsageTokens, serviceTier string) (*CostBreakdown, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5535)
- 作用: `OpenAIGatewayService` 的内部方法 `calculateOpenAIRecordUsageTokenCost`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `apiKey` (`*APIKey`): API Key 对象。
- `billingModel` (`string`): 参数 `billingModel`，类型 `string`，具体语义需要结合调用上下文。
- `multiplier` (`float64`): 参数 `multiplier`，类型 `float64`，具体语义需要结合调用上下文。
- `tokens` (`UsageTokens`): 参数 `tokens`，类型 `UsageTokens`，具体语义需要结合调用上下文。
- `serviceTier` (`string`): 参数 `serviceTier`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*CostBreakdown`
- `error`

### `func (s *OpenAIGatewayService) calculateOpenAIImageCost(ctx context.Context, billingModel string, apiKey *APIKey, result *OpenAIForwardResult, multiplier float64) *CostBreakdown`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5559)
- 作用: `OpenAIGatewayService` 的内部方法 `calculateOpenAIImageCost`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `billingModel` (`string`): 参数 `billingModel`，类型 `string`，具体语义需要结合调用上下文。
- `apiKey` (`*APIKey`): API Key 对象。
- `result` (`*OpenAIForwardResult`): 参数 `result`，类型 `*OpenAIForwardResult`，具体语义需要结合调用上下文。
- `multiplier` (`float64`): 参数 `multiplier`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `*CostBreakdown`

### `func (s *OpenAIGatewayService) resolveOpenAIChannelPricing(ctx context.Context, billingModel string, apiKey *APIKey) *ResolvedPricing`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5596)
- 作用: `OpenAIGatewayService` 的内部方法 `resolveOpenAIChannelPricing`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `billingModel` (`string`): 参数 `billingModel`，类型 `string`，具体语义需要结合调用上下文。
- `apiKey` (`*APIKey`): API Key 对象。
返回值:
- `*ResolvedPricing`

### `func (s *OpenAIGatewayService) updateCodexUsageSnapshot(ctx context.Context, accountID int64, snapshot *OpenAICodexUsageSnapshot)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5766)
- 作用: updateCodexUsageSnapshot saves the Codex usage snapshot to account's Extra field
- 源码注释: updateCodexUsageSnapshot saves the Codex usage snapshot to account's Extra field

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
- `snapshot` (`*OpenAICodexUsageSnapshot`): 参数 `snapshot`，类型 `*OpenAICodexUsageSnapshot`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *OpenAIGatewayService) UpdateCodexUsageSnapshotFromHeaders(ctx context.Context, accountID int64, headers http.Header)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:5790)
- 作用: 更新 `CodexUsageSnapshotFromHeaders` 相关状态或数据。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *OpenAIGatewayService) evaluateOpenAIFastPolicy(ctx context.Context, account *Account, model, serviceTier string) (action, errMsg string)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:6022)
- 作用: evaluateOpenAIFastPolicy returns the action and error message that should be applied for a request with the given account/model/service_tier. When the policy service is unavailable or no rule matches, it returns (BetaPolicyActionPass, "") so callers can short-circuit safely. Matching rules: - Scope filters by account type (all / oauth / apikey / bedrock) - ServiceTier must be empty (= any), "all", or equal the normalized tier - ModelWhitelist narrows the rule to specific models; FallbackAction handles the non-matching case (default: pass) 与 Claude BetaPolicy 的差异（保留首条匹配 short-circuit）： - BetaPolicy 处理的是 anthropic-beta header 中的 token 集合，不同 规则可能针对不同 token，filter 需要累加成 set；block 则 first-match。 - OpenAI fast policy 操作的是单个字段 service_tier：filter 即删字段， 没有可累加的对象。一次请求只携带一个 service_tier，规则的 tier 维度天然互斥；同一 (scope, tier) 下若多条规则的 model whitelist 发生重叠，admin 可通过规则顺序明确意图。因此采用 first-match 而 非 BetaPolicy 那样的"block 覆盖 filter 覆盖 pass"语义。
- 源码注释: evaluateOpenAIFastPolicy returns the action and error message that should be applied for a request with the given account/model/service_tier. When the policy service is unavailable or no rule matches, it returns (BetaPolicyActionPass, "") so callers can short-circuit safely. Matching rules: - Scope filters by account type (all / oauth / apikey / bedrock) - ServiceTier must be empty (= any), "all", or equal the normalized tier - ModelWhitelist narrows the rule to specific models; FallbackAction handles the non-matching case (default: pass) 与 Claude BetaPolicy 的差异（保留首条匹配 short-circuit）： - BetaPolicy 处理的是 anthropic-beta header 中的 token 集合，不同 规则可能针对不同 token，filter 需要累加成 set；block 则 first-match。 - OpenAI fast policy 操作的是单个字段 service_tier：filter 即删字段， 没有可累加的对象。一次请求只携带一个 service_tier，规则的 tier 维度天然互斥；同一 (scope, tier) 下若多条规则的 model whitelist 发生重叠，admin 可通过规则顺序明确意图。因此采用 first-match 而 非 BetaPolicy 那样的"block 覆盖 filter 覆盖 pass"语义。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `model` (`string`): 模型名称。
- `serviceTier` (`string`): 参数 `serviceTier`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `action string`
- `errMsg string`

### `func (s *OpenAIGatewayService) applyOpenAIFastPolicyToBody(ctx context.Context, account *Account, model string, body []byte) ([]byte, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:6112)
- 作用: applyOpenAIFastPolicyToBody applies the OpenAI fast policy to a raw request body. When action=filter it removes the service_tier field; when action=block it returns (body, *OpenAIFastBlockedError). On pass it normalizes the service_tier value (e.g. client alias "fast" → "priority"), rewriting the body so the upstream receives a slug it recognizes. Rationale for normalize-on-pass: chat-completions / messages 入口在调用本 函数之前已经通过 normalizeResponsesBodyServiceTier 把 service_tier 归一化 到了上游可识别值；passthrough（OpenAI 自动透传） / native /responses 等 入口没有这一前置步骤，pass 路径下若不在此处归一化，"fast" 就会被原样 透传到 OpenAI 上游导致 400/拒绝。把归一化收敛到本函数，所有入口行为一致。
- 源码注释: applyOpenAIFastPolicyToBody applies the OpenAI fast policy to a raw request body. When action=filter it removes the service_tier field; when action=block it returns (body, *OpenAIFastBlockedError). On pass it normalizes the service_tier value (e.g. client alias "fast" → "priority"), rewriting the body so the upstream receives a slug it recognizes. Rationale for normalize-on-pass: chat-completions / messages 入口在调用本 函数之前已经通过 normalizeResponsesBodyServiceTier 把 service_tier 归一化 到了上游可识别值；passthrough（OpenAI 自动透传） / native /responses 等 入口没有这一前置步骤，pass 路径下若不在此处归一化，"fast" 就会被原样 透传到 OpenAI 上游导致 400/拒绝。把归一化收敛到本函数，所有入口行为一致。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `model` (`string`): 模型名称。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`
- `error`

### `func (s *OpenAIGatewayService) applyOpenAIFastPolicyToWSResponseCreate(ctx context.Context, account *Account, model string, frame []byte) ([]byte, *OpenAIFastBlockedError, error)`

- 定义位置: [backend/internal/service/openai_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_gateway_service.go:6190)
- 作用: applyOpenAIFastPolicyToWSResponseCreate evaluates the OpenAI fast policy against a single client→upstream WebSocket frame whose top-level "type"=="response.create". It mirrors the HTTP-side applyOpenAIFastPolicyToBody contract but operates on a Realtime/Responses WS payload: - pass: returns frame unchanged (newBytes == frame, blocked == nil) - filter: returns a copy with top-level service_tier removed - block: returns (frame, *OpenAIFastBlockedError) Only frames whose "type" field strictly equals "response.create" are inspected/mutated. Any other frame type — including the empty string — passes through untouched. The OpenAI Realtime client-event spec requires "type" to be set, so an empty type is treated as a malformed frame we do not police; the upstream is the source of truth for rejecting it. service_tier lives at the top level of response.create — same as the Responses HTTP body shape (see openai_gateway_chat_completions.go:304 + extractOpenAIServiceTierFromBody at line 5593, and the test fixture at openai_ws_forwarder_ingress_session_test.go:402). We therefore only need to inspect / strip the top-level field; there is no nested form in the schema today. The caller is responsible for choosing the upstream model passed in — this helper does not re-derive it.
- 源码注释: applyOpenAIFastPolicyToWSResponseCreate evaluates the OpenAI fast policy against a single client→upstream WebSocket frame whose top-level "type"=="response.create". It mirrors the HTTP-side applyOpenAIFastPolicyToBody contract but operates on a Realtime/Responses WS payload: - pass: returns frame unchanged (newBytes == frame, blocked == nil) - filter: returns a copy with top-level service_tier removed - block: returns (frame, *OpenAIFastBlockedError) Only frames whose "type" field strictly equals "response.create" are inspected/mutated. Any other frame type — including the empty string — passes through untouched. The OpenAI Realtime client-event spec requires "type" to be set, so an empty type is treated as a malformed frame we do not police; the upstream is the source of truth for rejecting it. service_tier lives at the top level of response.create — same as the Responses HTTP body shape (see openai_gateway_chat_completions.go:304 + extractOpenAIServiceTierFromBody at line 5593, and the test fixture at openai_ws_forwarder_ingress_session_test.go:402). We therefore only need to inspect / strip the top-level field; there is no nested form in the schema today. The caller is responsible for choosing the upstream model passed in — this helper does not re-derive it.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `model` (`string`): 模型名称。
- `frame` (`[]byte`): 字节数据 `frame`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `[]byte`
- `*OpenAIFastBlockedError`
- `error`

### `func (s *OpenAIGatewayService) ParseOpenAIImagesRequest(c *gin.Context, body []byte) (*OpenAIImagesRequest, error)`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:178)
- 作用: 解析 `OpenAIImagesRequest` 输入并转换为内部表示。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `*OpenAIImagesRequest`
- `error`

### `func (s *OpenAIGatewayService) ForwardImages(ctx context.Context, c *gin.Context, account *Account, body []byte, parsed *OpenAIImagesRequest, channelMappedModel string) (*OpenAIForwardResult, error)`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:585)
- 作用: `OpenAIGatewayService` 的内部方法 `ForwardImages`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `parsed` (`*OpenAIImagesRequest`): 参数 `parsed`，类型 `*OpenAIImagesRequest`，具体语义需要结合调用上下文。
- `channelMappedModel` (`string`): 参数 `channelMappedModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*OpenAIForwardResult`
- `error`

### `func (s *OpenAIGatewayService) forwardOpenAIImagesAPIKey(ctx context.Context, c *gin.Context, account *Account, body []byte, parsed *OpenAIImagesRequest, channelMappedModel string) (*OpenAIForwardResult, error)`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:606)
- 作用: `OpenAIGatewayService` 的内部方法 `forwardOpenAIImagesAPIKey`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `parsed` (`*OpenAIImagesRequest`): 参数 `parsed`，类型 `*OpenAIImagesRequest`，具体语义需要结合调用上下文。
- `channelMappedModel` (`string`): 参数 `channelMappedModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*OpenAIForwardResult`
- `error`

### `func (s *OpenAIGatewayService) buildOpenAIImagesRequest(ctx context.Context, c *gin.Context, account *Account, body []byte, contentType string, token string, endpoint string) (*http.Request, error)`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:752)
- 作用: `OpenAIGatewayService` 的内部方法 `buildOpenAIImagesRequest`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `contentType` (`string`): 参数 `contentType`，类型 `string`，具体语义需要结合调用上下文。
- `token` (`string`): 访问令牌、临时令牌或通用 token。
- `endpoint` (`string`): 参数 `endpoint`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*http.Request`
- `error`

### `func (s *OpenAIGatewayService) handleOpenAIImagesNonStreamingResponse(resp *http.Response, c *gin.Context) (OpenAIUsage, int, error)`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:895)
- 作用: `OpenAIGatewayService` 的内部方法 `handleOpenAIImagesNonStreamingResponse`，用于处理该服务职责范围内的子流程。

参数:
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
返回值:
- `OpenAIUsage`
- `int`
- `error`

### `func (s *OpenAIGatewayService) handleOpenAIImagesStreamingResponse(resp *http.Response, c *gin.Context, startTime time.Time) (OpenAIUsage, int, *int, error)`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:913)
- 作用: `OpenAIGatewayService` 的内部方法 `handleOpenAIImagesStreamingResponse`，用于处理该服务职责范围内的子流程。

参数:
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
返回值:
- `OpenAIUsage`
- `int`
- `*int`
- `error`

### `func (s *OpenAIGatewayService) openAIImageStreamDataInterval() time.Duration`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:1118)
- 作用: `OpenAIGatewayService` 的内部方法 `openAIImageStreamDataInterval`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Duration`

### `func (s *OpenAIGatewayService) openAIImageStreamKeepaliveInterval() time.Duration`

- 定义位置: [backend/internal/service/openai_images.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images.go:1125)
- 作用: `OpenAIGatewayService` 的内部方法 `openAIImageStreamKeepaliveInterval`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Duration`

### `func (s *OpenAIGatewayService) writeOpenAIImagesStreamEvent(c *gin.Context, flusher http.Flusher, eventName string, payload []byte) error`

- 定义位置: [backend/internal/service/openai_images_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images_responses.go:508)
- 作用: `OpenAIGatewayService` 的内部方法 `writeOpenAIImagesStreamEvent`，用于处理该服务职责范围内的子流程。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `flusher` (`http.Flusher`): 参数 `flusher`，类型 `http.Flusher`，具体语义需要结合调用上下文。
- `eventName` (`string`): 参数 `eventName`，类型 `string`，具体语义需要结合调用上下文。
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `error`

### `func (s *OpenAIGatewayService) tryWriteOpenAIImagesStreamEvent(c *gin.Context, flusher http.Flusher, clientDisconnected *bool, lastWriteAt *time.Time, eventName string, payload []byte) bool`

- 定义位置: [backend/internal/service/openai_images_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images_responses.go:521)
- 作用: `OpenAIGatewayService` 的内部方法 `tryWriteOpenAIImagesStreamEvent`，用于处理该服务职责范围内的子流程。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `flusher` (`http.Flusher`): 参数 `flusher`，类型 `http.Flusher`，具体语义需要结合调用上下文。
- `clientDisconnected` (`*bool`): 参数 `clientDisconnected`，类型 `*bool`，具体语义需要结合调用上下文。
- `lastWriteAt` (`*time.Time`): 时间参数 `lastWriteAt`。
- `eventName` (`string`): 参数 `eventName`，类型 `string`，具体语义需要结合调用上下文。
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `bool`

### `func (s *OpenAIGatewayService) handleOpenAIImagesOAuthNonStreamingResponse(resp *http.Response, c *gin.Context, responseFormat string, fallbackModel string) (OpenAIUsage, int, error)`

- 定义位置: [backend/internal/service/openai_images_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images_responses.go:545)
- 作用: `OpenAIGatewayService` 的内部方法 `handleOpenAIImagesOAuthNonStreamingResponse`，用于处理该服务职责范围内的子流程。

参数:
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `responseFormat` (`string`): 参数 `responseFormat`，类型 `string`，具体语义需要结合调用上下文。
- `fallbackModel` (`string`): 参数 `fallbackModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `OpenAIUsage`
- `int`
- `error`

### `func (s *OpenAIGatewayService) handleOpenAIImagesOAuthStreamingResponse(resp *http.Response, c *gin.Context, startTime time.Time, responseFormat string, streamPrefix string, fallbackModel string) (OpenAIUsage, int, *int, error)`

- 定义位置: [backend/internal/service/openai_images_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images_responses.go:580)
- 作用: `OpenAIGatewayService` 的内部方法 `handleOpenAIImagesOAuthStreamingResponse`，用于处理该服务职责范围内的子流程。

参数:
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `responseFormat` (`string`): 参数 `responseFormat`，类型 `string`，具体语义需要结合调用上下文。
- `streamPrefix` (`string`): 参数 `streamPrefix`，类型 `string`，具体语义需要结合调用上下文。
- `fallbackModel` (`string`): 参数 `fallbackModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `OpenAIUsage`
- `int`
- `*int`
- `error`

### `func (s *OpenAIGatewayService) forwardOpenAIImagesOAuth(ctx context.Context, c *gin.Context, account *Account, parsed *OpenAIImagesRequest, channelMappedModel string) (*OpenAIForwardResult, error)`

- 定义位置: [backend/internal/service/openai_images_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_images_responses.go:915)
- 作用: `OpenAIGatewayService` 的内部方法 `forwardOpenAIImagesOAuth`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `parsed` (`*OpenAIImagesRequest`): 参数 `parsed`，类型 `*OpenAIImagesRequest`，具体语义需要结合调用上下文。
- `channelMappedModel` (`string`): 参数 `channelMappedModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*OpenAIForwardResult`
- `error`

### `func (s *OpenAIGatewayService) getOpenAICompatSessionResponseID(_ context.Context, c *gin.Context, account *Account, promptCacheKey string) string`

- 定义位置: [backend/internal/service/openai_messages_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_continuation.go:160)
- 作用: `OpenAIGatewayService` 的内部方法 `getOpenAICompatSessionResponseID`，用于处理该服务职责范围内的子流程。

参数:
- `_` (`context.Context`): 参数 `_`，类型 `context.Context`，具体语义需要结合调用上下文。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `promptCacheKey` (`string`): 参数 `promptCacheKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (s *OpenAIGatewayService) bindOpenAICompatSessionResponseID(_ context.Context, c *gin.Context, account *Account, promptCacheKey, responseID string)`

- 定义位置: [backend/internal/service/openai_messages_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_continuation.go:191)
- 作用: `OpenAIGatewayService` 的内部方法 `bindOpenAICompatSessionResponseID`，用于处理该服务职责范围内的子流程。

参数:
- `_` (`context.Context`): 参数 `_`，类型 `context.Context`，具体语义需要结合调用上下文。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `promptCacheKey` (`string`): 参数 `promptCacheKey`，类型 `string`，具体语义需要结合调用上下文。
- `responseID` (`string`): `responseID` 对应的业务 ID。
返回值:
- 无返回值。

### `func (s *OpenAIGatewayService) deleteOpenAICompatSessionResponseID(_ context.Context, c *gin.Context, account *Account, promptCacheKey string)`

- 定义位置: [backend/internal/service/openai_messages_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_continuation.go:218)
- 作用: `OpenAIGatewayService` 的内部方法 `deleteOpenAICompatSessionResponseID`，用于处理该服务职责范围内的子流程。

参数:
- `_` (`context.Context`): 参数 `_`，类型 `context.Context`，具体语义需要结合调用上下文。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `promptCacheKey` (`string`): 参数 `promptCacheKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *OpenAIGatewayService) disableOpenAICompatSessionContinuation(_ context.Context, c *gin.Context, account *Account, promptCacheKey string)`

- 定义位置: [backend/internal/service/openai_messages_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_continuation.go:244)
- 作用: `OpenAIGatewayService` 的内部方法 `disableOpenAICompatSessionContinuation`，用于处理该服务职责范围内的子流程。

参数:
- `_` (`context.Context`): 参数 `_`，类型 `context.Context`，具体语义需要结合调用上下文。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `promptCacheKey` (`string`): 参数 `promptCacheKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *OpenAIGatewayService) isOpenAICompatSessionContinuationDisabled(_ context.Context, c *gin.Context, account *Account, promptCacheKey string) bool`

- 定义位置: [backend/internal/service/openai_messages_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_continuation.go:264)
- 作用: `OpenAIGatewayService` 的内部方法 `isOpenAICompatSessionContinuationDisabled`，用于处理该服务职责范围内的子流程。

参数:
- `_` (`context.Context`): 参数 `_`，类型 `context.Context`，具体语义需要结合调用上下文。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `promptCacheKey` (`string`): 参数 `promptCacheKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *OpenAIGatewayService) getOpenAICompatSessionTurnState(_ context.Context, c *gin.Context, account *Account, promptCacheKey string) string`

- 定义位置: [backend/internal/service/openai_messages_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_continuation.go:288)
- 作用: `OpenAIGatewayService` 的内部方法 `getOpenAICompatSessionTurnState`，用于处理该服务职责范围内的子流程。

参数:
- `_` (`context.Context`): 参数 `_`，类型 `context.Context`，具体语义需要结合调用上下文。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `promptCacheKey` (`string`): 参数 `promptCacheKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (s *OpenAIGatewayService) bindOpenAICompatSessionTurnState(_ context.Context, c *gin.Context, account *Account, promptCacheKey, turnState string)`

- 定义位置: [backend/internal/service/openai_messages_continuation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_continuation.go:311)
- 作用: `OpenAIGatewayService` 的内部方法 `bindOpenAICompatSessionTurnState`，用于处理该服务职责范围内的子流程。

参数:
- `_` (`context.Context`): 参数 `_`，类型 `context.Context`，具体语义需要结合调用上下文。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `promptCacheKey` (`string`): 参数 `promptCacheKey`，类型 `string`，具体语义需要结合调用上下文。
- `turnState` (`string`): 参数 `turnState`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *OpenAIGatewayService) findOpenAICompatAnthropicDigestPromptCacheKey(account *Account, cAPIKeyID int64, digestChain string) (promptCacheKey string, matchedChain string)`

- 定义位置: [backend/internal/service/openai_messages_digest_session.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_digest_session.go:47)
- 作用: `OpenAIGatewayService` 的内部方法 `findOpenAICompatAnthropicDigestPromptCacheKey`，用于处理该服务职责范围内的子流程。

参数:
- `account` (`*Account`): 账号对象。
- `cAPIKeyID` (`int64`): `cAPIKeyID` 对应的业务 ID。
- `digestChain` (`string`): 参数 `digestChain`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `promptCacheKey string`
- `matchedChain string`

### `func (s *OpenAIGatewayService) bindOpenAICompatAnthropicDigestPromptCacheKey(account *Account, cAPIKeyID int64, digestChain, promptCacheKey, oldDigestChain string)`

- 定义位置: [backend/internal/service/openai_messages_digest_session.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_messages_digest_session.go:75)
- 作用: `OpenAIGatewayService` 的内部方法 `bindOpenAICompatAnthropicDigestPromptCacheKey`，用于处理该服务职责范围内的子流程。

参数:
- `account` (`*Account`): 账号对象。
- `cAPIKeyID` (`int64`): `cAPIKeyID` 对应的业务 ID。
- `digestChain` (`string`): 参数 `digestChain`，类型 `string`，具体语义需要结合调用上下文。
- `promptCacheKey` (`string`): 参数 `promptCacheKey`，类型 `string`，具体语义需要结合调用上下文。
- `oldDigestChain` (`string`): 参数 `oldDigestChain`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *OpenAIGatewayService) openAISessionHashReadOldFallbackEnabled() bool`

- 定义位置: [backend/internal/service/openai_sticky_compat.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_sticky_compat.go:77)
- 作用: `OpenAIGatewayService` 的内部方法 `openAISessionHashReadOldFallbackEnabled`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (s *OpenAIGatewayService) openAISessionHashDualWriteOldEnabled() bool`

- 定义位置: [backend/internal/service/openai_sticky_compat.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_sticky_compat.go:84)
- 作用: `OpenAIGatewayService` 的内部方法 `openAISessionHashDualWriteOldEnabled`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (s *OpenAIGatewayService) openAISessionCacheKey(sessionHash string) string`

- 定义位置: [backend/internal/service/openai_sticky_compat.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_sticky_compat.go:91)
- 作用: `OpenAIGatewayService` 的内部方法 `openAISessionCacheKey`，用于处理该服务职责范围内的子流程。

参数:
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
返回值:
- `string`

### `func (s *OpenAIGatewayService) openAILegacySessionCacheKey(ctx context.Context, sessionHash string) string`

- 定义位置: [backend/internal/service/openai_sticky_compat.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_sticky_compat.go:99)
- 作用: `OpenAIGatewayService` 的内部方法 `openAILegacySessionCacheKey`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
返回值:
- `string`

### `func (s *OpenAIGatewayService) openAIStickyLegacyTTL(ttl time.Duration) time.Duration`

- 定义位置: [backend/internal/service/openai_sticky_compat.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_sticky_compat.go:111)
- 作用: `OpenAIGatewayService` 的内部方法 `openAIStickyLegacyTTL`，用于处理该服务职责范围内的子流程。

参数:
- `ttl` (`time.Duration`): 缓存、锁或会话的存活时间。
返回值:
- `time.Duration`

### `func (s *OpenAIGatewayService) getStickySessionAccountID(ctx context.Context, groupID *int64, sessionHash string) (int64, error)`

- 定义位置: [backend/internal/service/openai_sticky_compat.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_sticky_compat.go:122)
- 作用: `OpenAIGatewayService` 的内部方法 `getStickySessionAccountID`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
返回值:
- `int64`
- `error`

### `func (s *OpenAIGatewayService) setStickySessionAccountID(ctx context.Context, groupID *int64, sessionHash string, accountID int64, ttl time.Duration) error`

- 定义位置: [backend/internal/service/openai_sticky_compat.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_sticky_compat.go:154)
- 作用: `OpenAIGatewayService` 的内部方法 `setStickySessionAccountID`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `accountID` (`int64`): 目标账号 ID。
- `ttl` (`time.Duration`): 缓存、锁或会话的存活时间。
返回值:
- `error`

### `func (s *OpenAIGatewayService) refreshStickySessionTTL(ctx context.Context, groupID *int64, sessionHash string, ttl time.Duration) error`

- 定义位置: [backend/internal/service/openai_sticky_compat.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_sticky_compat.go:181)
- 作用: `OpenAIGatewayService` 的内部方法 `refreshStickySessionTTL`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `ttl` (`time.Duration`): 缓存、锁或会话的存活时间。
返回值:
- `error`

### `func (s *OpenAIGatewayService) deleteStickySessionAccountID(ctx context.Context, groupID *int64, sessionHash string) error`

- 定义位置: [backend/internal/service/openai_sticky_compat.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_sticky_compat.go:202)
- 作用: `OpenAIGatewayService` 的内部方法 `deleteStickySessionAccountID`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
返回值:
- `error`

### `func (s *OpenAIGatewayService) getOpenAIWSConnPool() *openAIWSConnPool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:901)
- 作用: `OpenAIGatewayService` 的内部方法 `getOpenAIWSConnPool`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `*openAIWSConnPool`

### `func (s *OpenAIGatewayService) getOpenAIWSPassthroughDialer() openAIWSClientDialer`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:913)
- 作用: `OpenAIGatewayService` 的内部方法 `getOpenAIWSPassthroughDialer`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `openAIWSClientDialer`

### `func (s *OpenAIGatewayService) SnapshotOpenAIWSPoolMetrics() OpenAIWSPoolMetricsSnapshot`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:925)
- 作用: `OpenAIGatewayService` 的内部方法 `SnapshotOpenAIWSPoolMetrics`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `OpenAIWSPoolMetricsSnapshot`

### `func (s *OpenAIGatewayService) SnapshotOpenAIWSPerformanceMetrics() OpenAIWSPerformanceMetricsSnapshot`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:939)
- 作用: `OpenAIGatewayService` 的内部方法 `SnapshotOpenAIWSPerformanceMetrics`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `OpenAIWSPerformanceMetricsSnapshot`

### `func (s *OpenAIGatewayService) getOpenAIWSStateStore() OpenAIWSStateStore`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:952)
- 作用: `OpenAIGatewayService` 的内部方法 `getOpenAIWSStateStore`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `OpenAIWSStateStore`

### `func (s *OpenAIGatewayService) openAIWSResponseStickyTTL() time.Duration`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:964)
- 作用: `OpenAIGatewayService` 的内部方法 `openAIWSResponseStickyTTL`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Duration`

### `func (s *OpenAIGatewayService) openAIWSIngressPreviousResponseRecoveryEnabled() bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:974)
- 作用: `OpenAIGatewayService` 的内部方法 `openAIWSIngressPreviousResponseRecoveryEnabled`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (s *OpenAIGatewayService) openAIWSReadTimeout() time.Duration`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:981)
- 作用: `OpenAIGatewayService` 的内部方法 `openAIWSReadTimeout`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Duration`

### `func (s *OpenAIGatewayService) openAIWSPassthroughIdleTimeout() time.Duration`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:988)
- 作用: `OpenAIGatewayService` 的内部方法 `openAIWSPassthroughIdleTimeout`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Duration`

### `func (s *OpenAIGatewayService) openAIWSWriteTimeout() time.Duration`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:995)
- 作用: `OpenAIGatewayService` 的内部方法 `openAIWSWriteTimeout`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Duration`

### `func (s *OpenAIGatewayService) openAIWSEventFlushBatchSize() int`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1002)
- 作用: `OpenAIGatewayService` 的内部方法 `openAIWSEventFlushBatchSize`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `int`

### `func (s *OpenAIGatewayService) openAIWSEventFlushInterval() time.Duration`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1009)
- 作用: `OpenAIGatewayService` 的内部方法 `openAIWSEventFlushInterval`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Duration`

### `func (s *OpenAIGatewayService) openAIWSPayloadLogSampleRate() float64`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1019)
- 作用: `OpenAIGatewayService` 的内部方法 `openAIWSPayloadLogSampleRate`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `float64`

### `func (s *OpenAIGatewayService) shouldLogOpenAIWSPayloadSchema(attempt int) bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1033)
- 作用: `OpenAIGatewayService` 的内部方法 `shouldLogOpenAIWSPayloadSchema`，用于处理该服务职责范围内的子流程。

参数:
- `attempt` (`int`): 参数 `attempt`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *OpenAIGatewayService) shouldEmitOpenAIWSPayloadSchema(attempt int) bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1048)
- 作用: `OpenAIGatewayService` 的内部方法 `shouldEmitOpenAIWSPayloadSchema`，用于处理该服务职责范围内的子流程。

参数:
- `attempt` (`int`): 参数 `attempt`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *OpenAIGatewayService) openAIWSDialTimeout() time.Duration`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1055)
- 作用: `OpenAIGatewayService` 的内部方法 `openAIWSDialTimeout`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Duration`

### `func (s *OpenAIGatewayService) openAIWSAcquireTimeout() time.Duration`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1062)
- 作用: `OpenAIGatewayService` 的内部方法 `openAIWSAcquireTimeout`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Duration`

### `func (s *OpenAIGatewayService) buildOpenAIResponsesWSURL(account *Account) (string, error)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1072)
- 作用: `OpenAIGatewayService` 的内部方法 `buildOpenAIResponsesWSURL`，用于处理该服务职责范围内的子流程。

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `string`
- `error`

### `func (s *OpenAIGatewayService) buildOpenAIWSHeaders(c *gin.Context, account *Account, token string, decision OpenAIWSProtocolDecision, isCodexCLI bool, turnState string, turnMetadata string, promptCacheKey string) (http.Header, openAIWSSessionHeaderResolution)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1112)
- 作用: `OpenAIGatewayService` 的内部方法 `buildOpenAIWSHeaders`，用于处理该服务职责范围内的子流程。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `token` (`string`): 访问令牌、临时令牌或通用 token。
- `decision` (`OpenAIWSProtocolDecision`): 参数 `decision`，类型 `OpenAIWSProtocolDecision`，具体语义需要结合调用上下文。
- `isCodexCLI` (`bool`): 布尔控制参数 `isCodexCLI`，用于开关或条件判断。
- `turnState` (`string`): 参数 `turnState`，类型 `string`，具体语义需要结合调用上下文。
- `turnMetadata` (`string`): 参数 `turnMetadata`，类型 `string`，具体语义需要结合调用上下文。
- `promptCacheKey` (`string`): 参数 `promptCacheKey`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `http.Header`
- `openAIWSSessionHeaderResolution`

### `func (s *OpenAIGatewayService) buildOpenAIWSCreatePayload(reqBody map[string]any, account *Account) map[string]any`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1189)
- 作用: `OpenAIGatewayService` 的内部方法 `buildOpenAIWSCreatePayload`，用于处理该服务职责范围内的子流程。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `account` (`*Account`): 账号对象。
返回值:
- `map[string]any`

### `func (s *OpenAIGatewayService) isOpenAIWSStoreRecoveryAllowed(account *Account) bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1237)
- 作用: `OpenAIGatewayService` 的内部方法 `isOpenAIWSStoreRecoveryAllowed`，用于处理该服务职责范围内的子流程。

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `bool`

### `func (s *OpenAIGatewayService) isOpenAIWSStoreDisabledInRequest(reqBody map[string]any, account *Account) bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1247)
- 作用: `OpenAIGatewayService` 的内部方法 `isOpenAIWSStoreDisabledInRequest`，用于处理该服务职责范围内的子流程。

参数:
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `account` (`*Account`): 账号对象。
返回值:
- `bool`

### `func (s *OpenAIGatewayService) isOpenAIWSStoreDisabledInRequestRaw(reqBody []byte, account *Account) bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1265)
- 作用: `OpenAIGatewayService` 的内部方法 `isOpenAIWSStoreDisabledInRequestRaw`，用于处理该服务职责范围内的子流程。

参数:
- `reqBody` (`[]byte`): 字节数据 `reqBody`，通常是原始报文、二进制内容或序列化结果。
- `account` (`*Account`): 账号对象。
返回值:
- `bool`

### `func (s *OpenAIGatewayService) openAIWSStoreDisabledConnMode() string`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1282)
- 作用: `OpenAIGatewayService` 的内部方法 `openAIWSStoreDisabledConnMode`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

### `func (s *OpenAIGatewayService) forwardOpenAIWSV2(ctx context.Context, c *gin.Context, account *Account, reqBody map[string]any, token string, decision OpenAIWSProtocolDecision, isCodexCLI bool, reqStream bool, originalModel string, mappedModel string, startTime time.Time, attempt int, lastFailureReason string) (*OpenAIForwardResult, error)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:1701)
- 作用: `OpenAIGatewayService` 的内部方法 `forwardOpenAIWSV2`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `token` (`string`): 访问令牌、临时令牌或通用 token。
- `decision` (`OpenAIWSProtocolDecision`): 参数 `decision`，类型 `OpenAIWSProtocolDecision`，具体语义需要结合调用上下文。
- `isCodexCLI` (`bool`): 布尔控制参数 `isCodexCLI`，用于开关或条件判断。
- `reqStream` (`bool`): 参数 `reqStream`，类型 `bool`，具体语义需要结合调用上下文。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
- `mappedModel` (`string`): 映射后的模型名称。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `attempt` (`int`): 参数 `attempt`，类型 `int`，具体语义需要结合调用上下文。
- `lastFailureReason` (`string`): 参数 `lastFailureReason`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*OpenAIForwardResult`
- `error`

### `func (s *OpenAIGatewayService) ProxyResponsesWebSocketFromClient(ctx context.Context, c *gin.Context, clientConn *coderws.Conn, account *Account, token string, firstClientMessage []byte, hooks *OpenAIWSIngressHooks) error`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:2371)
- 作用: ProxyResponsesWebSocketFromClient 处理客户端入站 WebSocket（OpenAI Responses WS Mode）并转发到上游。 当前实现按“单请求 -> 终止事件 -> 下一请求”的顺序代理，适配 Codex CLI 的 turn 模式。
- 源码注释: ProxyResponsesWebSocketFromClient 处理客户端入站 WebSocket（OpenAI Responses WS Mode）并转发到上游。 当前实现按“单请求 -> 终止事件 -> 下一请求”的顺序代理，适配 Codex CLI 的 turn 模式。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `clientConn` (`*coderws.Conn`): 参数 `clientConn`，类型 `*coderws.Conn`，具体语义需要结合调用上下文。
- `account` (`*Account`): 账号对象。
- `token` (`string`): 访问令牌、临时令牌或通用 token。
- `firstClientMessage` (`[]byte`): 字节数据 `firstClientMessage`，通常是原始报文、二进制内容或序列化结果。
- `hooks` (`*OpenAIWSIngressHooks`): 参数 `hooks`，类型 `*OpenAIWSIngressHooks`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *OpenAIGatewayService) isOpenAIWSGeneratePrewarmEnabled() bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:3670)
- 作用: `OpenAIGatewayService` 的内部方法 `isOpenAIWSGeneratePrewarmEnabled`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (s *OpenAIGatewayService) performOpenAIWSGeneratePrewarm(ctx context.Context, lease *openAIWSConnLease, decision OpenAIWSProtocolDecision, payload map[string]any, previousResponseID string, reqBody map[string]any, account *Account, stateStore OpenAIWSStateStore, groupID int64) error`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:3676)
- 作用: performOpenAIWSGeneratePrewarm 在 WSv2 下执行可选的 generate=false 预热。 预热默认关闭，仅在配置开启后生效；失败时按可恢复错误回退到 HTTP。
- 源码注释: performOpenAIWSGeneratePrewarm 在 WSv2 下执行可选的 generate=false 预热。 预热默认关闭，仅在配置开启后生效；失败时按可恢复错误回退到 HTTP。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `lease` (`*openAIWSConnLease`): 参数 `lease`，类型 `*openAIWSConnLease`，具体语义需要结合调用上下文。
- `decision` (`OpenAIWSProtocolDecision`): 参数 `decision`，类型 `OpenAIWSProtocolDecision`，具体语义需要结合调用上下文。
- `payload` (`map[string]any`): 参数 `payload`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `previousResponseID` (`string`): `previousResponseID` 对应的业务 ID。
- `reqBody` (`map[string]any`): 参数 `reqBody`，类型 `map[string]any`，具体语义需要结合调用上下文。
- `account` (`*Account`): 账号对象。
- `stateStore` (`OpenAIWSStateStore`): 参数 `stateStore`，类型 `OpenAIWSStateStore`，具体语义需要结合调用上下文。
- `groupID` (`int64`): 目标分组 ID。
返回值:
- `error`

### `func (s *OpenAIGatewayService) SelectAccountByPreviousResponseID(ctx context.Context, groupID *int64, previousResponseID string, requestedModel string, excludedIDs map[int64]struct{}, requireCompact bool) (*AccountSelectionResult, error)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:3943)
- 作用: SelectAccountByPreviousResponseID 按 previous_response_id 命中账号粘连。 未命中或账号不可用时返回 (nil, nil)，由调用方继续走常规调度。
- 源码注释: SelectAccountByPreviousResponseID 按 previous_response_id 命中账号粘连。 未命中或账号不可用时返回 (nil, nil)，由调用方继续走常规调度。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `previousResponseID` (`string`): `previousResponseID` 对应的业务 ID。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `excludedIDs` (`map[int64]struct{}`): 需要排除的 ID 集合，通常用于调度避让。
- `requireCompact` (`bool`): 参数 `requireCompact`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*AccountSelectionResult`
- `error`

### `func (s *OpenAIGatewayService) persistOpenAIWSRateLimitSignal(ctx context.Context, account *Account, headers http.Header, responseBody []byte, codeRaw, errTypeRaw, msgRaw string)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:4082)
- 作用: `OpenAIGatewayService` 的内部方法 `persistOpenAIWSRateLimitSignal`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
- `responseBody` (`[]byte`): 字节数据 `responseBody`，通常是原始报文、二进制内容或序列化结果。
- `codeRaw` (`string`): 参数 `codeRaw`，类型 `string`，具体语义需要结合调用上下文。
- `errTypeRaw` (`string`): 参数 `errTypeRaw`，类型 `string`，具体语义需要结合调用上下文。
- `msgRaw` (`string`): 参数 `msgRaw`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *OpenAIGatewayService) openAIWSFallbackCooldown() time.Duration`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:4177)
- 作用: `OpenAIGatewayService` 的内部方法 `openAIWSFallbackCooldown`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `time.Duration`

### `func (s *OpenAIGatewayService) isOpenAIWSFallbackCooling(accountID int64) bool`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:4188)
- 作用: `OpenAIGatewayService` 的内部方法 `isOpenAIWSFallbackCooling`，用于处理该服务职责范围内的子流程。

参数:
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `bool`

### `func (s *OpenAIGatewayService) markOpenAIWSFallbackCooling(accountID int64, _ string)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:4212)
- 作用: `OpenAIGatewayService` 的内部方法 `markOpenAIWSFallbackCooling`，用于处理该服务职责范围内的子流程。

参数:
- `accountID` (`int64`): 目标账号 ID。
- `_` (`string`): 参数 `_`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *OpenAIGatewayService) clearOpenAIWSFallbackCooling(accountID int64)`

- 定义位置: [backend/internal/service/openai_ws_forwarder.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_forwarder.go:4223)
- 作用: `OpenAIGatewayService` 的内部方法 `clearOpenAIWSFallbackCooling`，用于处理该服务职责范围内的子流程。

参数:
- `accountID` (`int64`): 目标账号 ID。
返回值:
- 无返回值。

### `func (s *OpenAIGatewayService) proxyResponsesWebSocketV2Passthrough(ctx context.Context, c *gin.Context, clientConn *coderws.Conn, account *Account, token string, firstClientMessage []byte, hooks *OpenAIWSIngressHooks, wsDecision OpenAIWSProtocolDecision) error`

- 定义位置: [backend/internal/service/openai_ws_v2_passthrough_adapter.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_v2_passthrough_adapter.go:227)
- 作用: `OpenAIGatewayService` 的内部方法 `proxyResponsesWebSocketV2Passthrough`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `clientConn` (`*coderws.Conn`): 参数 `clientConn`，类型 `*coderws.Conn`，具体语义需要结合调用上下文。
- `account` (`*Account`): 账号对象。
- `token` (`string`): 访问令牌、临时令牌或通用 token。
- `firstClientMessage` (`[]byte`): 字节数据 `firstClientMessage`，通常是原始报文、二进制内容或序列化结果。
- `hooks` (`*OpenAIWSIngressHooks`): 参数 `hooks`，类型 `*OpenAIWSIngressHooks`，具体语义需要结合调用上下文。
- `wsDecision` (`OpenAIWSProtocolDecision`): 参数 `wsDecision`，类型 `OpenAIWSProtocolDecision`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *OpenAIGatewayService) mapOpenAIWSPassthroughDialError(err error, statusCode int, handshakeHeaders http.Header) error`

- 定义位置: [backend/internal/service/openai_ws_v2_passthrough_adapter.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_ws_v2_passthrough_adapter.go:594)
- 作用: `OpenAIGatewayService` 的内部方法 `mapOpenAIWSPassthroughDialError`，用于处理该服务职责范围内的子流程。

参数:
- `err` (`error`): 参数 `err`，类型 `error`，具体语义需要结合调用上下文。
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `handshakeHeaders` (`http.Header`): 参数 `handshakeHeaders`，类型 `http.Header`，具体语义需要结合调用上下文。
返回值:
- `error`

