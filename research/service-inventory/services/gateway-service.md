# GatewayService

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:537)
- 作用: GatewayService handles API gateway operations
- 源码注释: GatewayService handles API gateway operations
- 方法数量: 136

## 相关构造/Provider 函数

### `func NewGatewayService(accountRepo AccountRepository, groupRepo GroupRepository, usageLogRepo UsageLogRepository, usageBillingRepo UsageBillingRepository, userRepo UserRepository, userSubRepo UserSubscriptionRepository, userGroupRateRepo UserGroupRateRepository, cache GatewayCache, cfg *config.Config, schedulerSnapshot *SchedulerSnapshotService, concurrencyService *ConcurrencyService, billingService *BillingService, rateLimitService *RateLimitService, billingCacheService *BillingCacheService, identityService *IdentityService, httpUpstream HTTPUpstream, deferredService *DeferredService, claudeTokenProvider *ClaudeTokenProvider, sessionLimitCache SessionLimitCache, rpmCache RPMCache, digestStore *DigestSessionStore, settingService *SettingService, tlsFPProfileService *TLSFingerprintProfileService, channelService *ChannelService, resolver *ModelPricingResolver, balanceNotifyService *BalanceNotifyService) *GatewayService`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:576)
- 作用: NewGatewayService creates a new GatewayService

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `groupRepo` (`GroupRepository`): 参数 `groupRepo`，类型 `GroupRepository`，具体语义需要结合调用上下文。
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
- `identityService` (`*IdentityService`): 参数 `identityService`，类型 `*IdentityService`，具体语义需要结合调用上下文。
- `httpUpstream` (`HTTPUpstream`): 参数 `httpUpstream`，类型 `HTTPUpstream`，具体语义需要结合调用上下文。
- `deferredService` (`*DeferredService`): 参数 `deferredService`，类型 `*DeferredService`，具体语义需要结合调用上下文。
- `claudeTokenProvider` (`*ClaudeTokenProvider`): 参数 `claudeTokenProvider`，类型 `*ClaudeTokenProvider`，具体语义需要结合调用上下文。
- `sessionLimitCache` (`SessionLimitCache`): 参数 `sessionLimitCache`，类型 `SessionLimitCache`，具体语义需要结合调用上下文。
- `rpmCache` (`RPMCache`): 参数 `rpmCache`，类型 `RPMCache`，具体语义需要结合调用上下文。
- `digestStore` (`*DigestSessionStore`): 参数 `digestStore`，类型 `*DigestSessionStore`，具体语义需要结合调用上下文。
- `settingService` (`*SettingService`): 参数 `settingService`，类型 `*SettingService`，具体语义需要结合调用上下文。
- `tlsFPProfileService` (`*TLSFingerprintProfileService`): 参数 `tlsFPProfileService`，类型 `*TLSFingerprintProfileService`，具体语义需要结合调用上下文。
- `channelService` (`*ChannelService`): 参数 `channelService`，类型 `*ChannelService`，具体语义需要结合调用上下文。
- `resolver` (`*ModelPricingResolver`): 参数 `resolver`，类型 `*ModelPricingResolver`，具体语义需要结合调用上下文。
- `balanceNotifyService` (`*BalanceNotifyService`): 参数 `balanceNotifyService`，类型 `*BalanceNotifyService`，具体语义需要结合调用上下文。
返回值:
- `*GatewayService`

## 方法清单

### `func (s *GatewayService) handleBedrockStreamingResponse(ctx context.Context, resp *http.Response, c *gin.Context, account *Account, startTime time.Time, model string) (*streamingResult, error)`

- 定义位置: [backend/internal/service/bedrock_stream.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/bedrock_stream.go:25)
- 作用: handleBedrockStreamingResponse 处理 Bedrock InvokeModelWithResponseStream 的 EventStream 响应 Bedrock 返回 AWS EventStream 二进制格式，每个事件的 payload 中 chunk.bytes 是 base64 编码的 Claude SSE 事件 JSON。本方法解码后转换为标准 SSE 格式写入客户端。
- 源码注释: handleBedrockStreamingResponse 处理 Bedrock InvokeModelWithResponseStream 的 EventStream 响应 Bedrock 返回 AWS EventStream 二进制格式，每个事件的 payload 中 chunk.bytes 是 base64 编码的 Claude SSE 事件 JSON。本方法解码后转换为标准 SSE 格式写入客户端。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `model` (`string`): 模型名称。
返回值:
- `*streamingResult`
- `error`

### `func (s *GatewayService) ForwardAsChatCompletions(ctx context.Context, c *gin.Context, account *Account, body []byte, parsed *ParsedRequest) (*ForwardResult, error)`

- 定义位置: [backend/internal/service/gateway_forward_as_chat_completions.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_forward_as_chat_completions.go:29)
- 作用: ForwardAsChatCompletions accepts an OpenAI Chat Completions API request body, converts it to Anthropic Messages format (chained via Responses format), forwards to the Anthropic upstream, and converts the response back to Chat Completions format. This enables Chat Completions clients to access Anthropic models through Anthropic platform groups.
- 源码注释: ForwardAsChatCompletions accepts an OpenAI Chat Completions API request body, converts it to Anthropic Messages format (chained via Responses format), forwards to the Anthropic upstream, and converts the response back to Chat Completions format. This enables Chat Completions clients to access Anthropic models through Anthropic platform groups.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `parsed` (`*ParsedRequest`): 参数 `parsed`，类型 `*ParsedRequest`，具体语义需要结合调用上下文。
返回值:
- `*ForwardResult`
- `error`

### `func (s *GatewayService) handleCCBufferedFromAnthropic(resp *http.Response, c *gin.Context, originalModel string, mappedModel string, reasoningEffort *string, startTime time.Time) (*ForwardResult, error)`

- 定义位置: [backend/internal/service/gateway_forward_as_chat_completions.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_forward_as_chat_completions.go:217)
- 作用: handleCCBufferedFromAnthropic reads Anthropic SSE events, assembles the full response, then converts Anthropic → Responses → Chat Completions.
- 源码注释: handleCCBufferedFromAnthropic reads Anthropic SSE events, assembles the full response, then converts Anthropic → Responses → Chat Completions.

参数:
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
- `mappedModel` (`string`): 映射后的模型名称。
- `reasoningEffort` (`*string`): 参数 `reasoningEffort`，类型 `*string`，具体语义需要结合调用上下文。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
返回值:
- `*ForwardResult`
- `error`

### `func (s *GatewayService) handleCCStreamingFromAnthropic(resp *http.Response, c *gin.Context, originalModel string, mappedModel string, reasoningEffort *string, startTime time.Time, includeUsage bool) (*ForwardResult, error)`

- 定义位置: [backend/internal/service/gateway_forward_as_chat_completions.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_forward_as_chat_completions.go:343)
- 作用: handleCCStreamingFromAnthropic reads Anthropic SSE events, converts each to Responses events, then to Chat Completions chunks, and writes them.
- 源码注释: handleCCStreamingFromAnthropic reads Anthropic SSE events, converts each to Responses events, then to Chat Completions chunks, and writes them.

参数:
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
- `mappedModel` (`string`): 映射后的模型名称。
- `reasoningEffort` (`*string`): 参数 `reasoningEffort`，类型 `*string`，具体语义需要结合调用上下文。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `includeUsage` (`bool`): 参数 `includeUsage`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*ForwardResult`
- `error`

### `func (s *GatewayService) ForwardAsResponses(ctx context.Context, c *gin.Context, account *Account, body []byte, parsed *ParsedRequest) (*ForwardResult, error)`

- 定义位置: [backend/internal/service/gateway_forward_as_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_forward_as_responses.go:31)
- 作用: ForwardAsResponses accepts an OpenAI Responses API request body, converts it to Anthropic Messages format, forwards to the Anthropic upstream, and converts the response back to Responses format. This enables OpenAI Responses API clients to access Anthropic models through Anthropic platform groups. The method follows the same pattern as OpenAIGatewayService.ForwardAsAnthropic but in reverse direction: Responses → Anthropic upstream → Responses.
- 源码注释: ForwardAsResponses accepts an OpenAI Responses API request body, converts it to Anthropic Messages format, forwards to the Anthropic upstream, and converts the response back to Responses format. This enables OpenAI Responses API clients to access Anthropic models through Anthropic platform groups. The method follows the same pattern as OpenAIGatewayService.ForwardAsAnthropic but in reverse direction: Responses → Anthropic upstream → Responses.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `parsed` (`*ParsedRequest`): 参数 `parsed`，类型 `*ParsedRequest`，具体语义需要结合调用上下文。
返回值:
- `*ForwardResult`
- `error`

### `func (s *GatewayService) handleResponsesBufferedStreamingResponse(resp *http.Response, c *gin.Context, originalModel string, mappedModel string, reasoningEffort *string, startTime time.Time) (*ForwardResult, error)`

- 定义位置: [backend/internal/service/gateway_forward_as_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_forward_as_responses.go:226)
- 作用: handleResponsesBufferedStreamingResponse reads all Anthropic SSE events from the upstream streaming response, assembles them into a complete Anthropic response, converts to Responses API JSON format, and writes it to the client.
- 源码注释: handleResponsesBufferedStreamingResponse reads all Anthropic SSE events from the upstream streaming response, assembles them into a complete Anthropic response, converts to Responses API JSON format, and writes it to the client.

参数:
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
- `mappedModel` (`string`): 映射后的模型名称。
- `reasoningEffort` (`*string`): 参数 `reasoningEffort`，类型 `*string`，具体语义需要结合调用上下文。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
返回值:
- `*ForwardResult`
- `error`

### `func (s *GatewayService) handleResponsesStreamingResponse(resp *http.Response, c *gin.Context, originalModel string, mappedModel string, reasoningEffort *string, startTime time.Time) (*ForwardResult, error)`

- 定义位置: [backend/internal/service/gateway_forward_as_responses.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_forward_as_responses.go:360)
- 作用: handleResponsesStreamingResponse reads Anthropic SSE events from upstream, converts each to Responses SSE events, and writes them to the client.
- 源码注释: handleResponsesStreamingResponse reads Anthropic SSE events from upstream, converts each to Responses SSE events, and writes them to the client.

参数:
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
- `mappedModel` (`string`): 映射后的模型名称。
- `reasoningEffort` (`*string`): 参数 `reasoningEffort`，类型 `*string`，具体语义需要结合调用上下文。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
返回值:
- `*ForwardResult`
- `error`

### `func (s *GatewayService) rewriteMessageCacheControlIfEnabled(ctx context.Context, body []byte) []byte`

- 定义位置: [backend/internal/service/gateway_messages_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_messages_cache.go:90)
- 作用: rewriteMessageCacheControlIfEnabled 按系统设置决定是否执行旧版 messages 缓存断点改写。
- 源码注释: rewriteMessageCacheControlIfEnabled 按系统设置决定是否执行旧版 messages 缓存断点改写。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`

### `func (s *GatewayService) isRewriteMessageCacheControlEnabled(ctx context.Context) bool`

- 定义位置: [backend/internal/service/gateway_messages_cache.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_messages_cache.go:98)
- 作用: `GatewayService` 的内部方法 `isRewriteMessageCacheControlEnabled`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `bool`

### `func (s *GatewayService) debugModelRoutingEnabled() bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:170)
- 作用: `GatewayService` 的内部方法 `debugModelRoutingEnabled`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (s *GatewayService) debugClaudeMimicEnabled() bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:177)
- 作用: `GatewayService` 的内部方法 `debugClaudeMimicEnabled`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (s *GatewayService) TempUnscheduleRetryableError(ctx context.Context, accountID int64, failoverErr *UpstreamFailoverError)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:523)
- 作用: TempUnscheduleRetryableError 对 RetryableOnSameAccount 类型的 failover 错误触发临时封禁。 由 handler 层在同账号重试全部用尽、切换账号时调用。
- 源码注释: TempUnscheduleRetryableError 对 RetryableOnSameAccount 类型的 failover 错误触发临时封禁。 由 handler 层在同账号重试全部用尽、切换账号时调用。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
- `failoverErr` (`*UpstreamFailoverError`): 参数 `failoverErr`，类型 `*UpstreamFailoverError`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *GatewayService) GenerateSessionHash(parsed *ParsedRequest) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:655)
- 作用: GenerateSessionHash 从预解析请求计算粘性会话 hash
- 源码注释: GenerateSessionHash 从预解析请求计算粘性会话 hash

参数:
- `parsed` (`*ParsedRequest`): 参数 `parsed`，类型 `*ParsedRequest`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (s *GatewayService) BindStickySession(ctx context.Context, groupID *int64, sessionHash string, accountID int64) error`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:739)
- 作用: BindStickySession sets session -> account binding with standard TTL.
- 源码注释: BindStickySession sets session -> account binding with standard TTL.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `error`

### `func (s *GatewayService) GetCachedSessionAccountID(ctx context.Context, groupID *int64, sessionHash string) (int64, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:748)
- 作用: GetCachedSessionAccountID retrieves the account ID bound to a sticky session. Returns 0 if no binding exists or on error.
- 源码注释: GetCachedSessionAccountID retrieves the account ID bound to a sticky session. Returns 0 if no binding exists or on error.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
返回值:
- `int64`
- `error`

### `func (s *GatewayService) FindGeminiSession(_ context.Context, groupID int64, prefixHash, digestChain string) (uuid string, accountID int64, matchedChain string, found bool)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:761)
- 作用: FindGeminiSession 查找 Gemini 会话（基于内容摘要链的 Fallback 匹配） 返回最长匹配的会话信息（uuid, accountID）
- 源码注释: FindGeminiSession 查找 Gemini 会话（基于内容摘要链的 Fallback 匹配） 返回最长匹配的会话信息（uuid, accountID）

参数:
- `_` (`context.Context`): 参数 `_`，类型 `context.Context`，具体语义需要结合调用上下文。
- `groupID` (`int64`): 目标分组 ID。
- `prefixHash` (`string`): 参数 `prefixHash`，类型 `string`，具体语义需要结合调用上下文。
- `digestChain` (`string`): 参数 `digestChain`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `uuid string`
- `accountID int64`
- `matchedChain string`
- `found bool`

### `func (s *GatewayService) SaveGeminiSession(_ context.Context, groupID int64, prefixHash, digestChain, uuid string, accountID int64, oldDigestChain string) error`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:769)
- 作用: SaveGeminiSession 保存 Gemini 会话。oldDigestChain 为 Find 返回的 matchedChain，用于删旧 key。
- 源码注释: SaveGeminiSession 保存 Gemini 会话。oldDigestChain 为 Find 返回的 matchedChain，用于删旧 key。

参数:
- `_` (`context.Context`): 参数 `_`，类型 `context.Context`，具体语义需要结合调用上下文。
- `groupID` (`int64`): 目标分组 ID。
- `prefixHash` (`string`): 参数 `prefixHash`，类型 `string`，具体语义需要结合调用上下文。
- `digestChain` (`string`): 参数 `digestChain`，类型 `string`，具体语义需要结合调用上下文。
- `uuid` (`string`): 参数 `uuid`，类型 `string`，具体语义需要结合调用上下文。
- `accountID` (`int64`): 目标账号 ID。
- `oldDigestChain` (`string`): 参数 `oldDigestChain`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *GatewayService) FindAnthropicSession(_ context.Context, groupID int64, prefixHash, digestChain string) (uuid string, accountID int64, matchedChain string, found bool)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:778)
- 作用: FindAnthropicSession 查找 Anthropic 会话（基于内容摘要链的 Fallback 匹配）
- 源码注释: FindAnthropicSession 查找 Anthropic 会话（基于内容摘要链的 Fallback 匹配）

参数:
- `_` (`context.Context`): 参数 `_`，类型 `context.Context`，具体语义需要结合调用上下文。
- `groupID` (`int64`): 目标分组 ID。
- `prefixHash` (`string`): 参数 `prefixHash`，类型 `string`，具体语义需要结合调用上下文。
- `digestChain` (`string`): 参数 `digestChain`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `uuid string`
- `accountID int64`
- `matchedChain string`
- `found bool`

### `func (s *GatewayService) SaveAnthropicSession(_ context.Context, groupID int64, prefixHash, digestChain, uuid string, accountID int64, oldDigestChain string) error`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:786)
- 作用: SaveAnthropicSession 保存 Anthropic 会话
- 源码注释: SaveAnthropicSession 保存 Anthropic 会话

参数:
- `_` (`context.Context`): 参数 `_`，类型 `context.Context`，具体语义需要结合调用上下文。
- `groupID` (`int64`): 目标分组 ID。
- `prefixHash` (`string`): 参数 `prefixHash`，类型 `string`，具体语义需要结合调用上下文。
- `digestChain` (`string`): 参数 `digestChain`，类型 `string`，具体语义需要结合调用上下文。
- `uuid` (`string`): 参数 `uuid`，类型 `string`，具体语义需要结合调用上下文。
- `accountID` (`int64`): 目标账号 ID。
- `oldDigestChain` (`string`): 参数 `oldDigestChain`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *GatewayService) extractCacheableContent(parsed *ParsedRequest) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:794)
- 作用: `GatewayService` 的内部方法 `extractCacheableContent`，用于处理该服务职责范围内的子流程。

参数:
- `parsed` (`*ParsedRequest`): 参数 `parsed`，类型 `*ParsedRequest`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (s *GatewayService) extractTextFromSystem(system any) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:837)
- 作用: `GatewayService` 的内部方法 `extractTextFromSystem`，用于处理该服务职责范围内的子流程。

参数:
- `system` (`any`): 参数 `system`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (s *GatewayService) extractTextFromContent(content any) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:855)
- 作用: `GatewayService` 的内部方法 `extractTextFromContent`，用于处理该服务职责范围内的子流程。

参数:
- `content` (`any`): 参数 `content`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (s *GatewayService) hashContent(content string) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:875)
- 作用: `GatewayService` 的内部方法 `hashContent`，用于处理该服务职责范围内的子流程。

参数:
- `content` (`string`): 参数 `content`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (s *GatewayService) replaceModelInBody(body []byte, newModel string) []byte`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:897)
- 作用: replaceModelInBody 替换请求体中的model字段 优先使用定点修改，尽量保持客户端原始字段顺序。
- 源码注释: replaceModelInBody 替换请求体中的model字段 优先使用定点修改，尽量保持客户端原始字段顺序。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `newModel` (`string`): 参数 `newModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]byte`

### `func (s *GatewayService) buildOAuthMetadataUserID(parsed *ParsedRequest, account *Account, fp *Fingerprint) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:1163)
- 作用: `GatewayService` 的内部方法 `buildOAuthMetadataUserID`，用于处理该服务职责范围内的子流程。

参数:
- `parsed` (`*ParsedRequest`): 参数 `parsed`，类型 `*ParsedRequest`，具体语义需要结合调用上下文。
- `account` (`*Account`): 账号对象。
- `fp` (`*Fingerprint`): 参数 `fp`，类型 `*Fingerprint`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (s *GatewayService) applyClaudeCodeOAuthMimicryToBody(ctx context.Context, c *gin.Context, account *Account, body []byte, systemRaw any, model string) []byte`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:1216)
- 作用: applyClaudeCodeOAuthMimicryToBody 将"非 Claude Code 客户端 + Claude OAuth 账号" 路径上原本只在 /v1/messages 里做的完整伪装应用到任意 body 上。 这是 /v1/messages 主路径上 rewriteSystemForNonClaudeCode + normalizeClaudeOAuthRequestBody 流程的通用版，供 OpenAI 协议兼容层 (ForwardAsChatCompletions / ForwardAsResponses) 复用。 未抽离之前，OpenAI 协议兼容层仅做 injectClaudeCodePrompt（前置追加）， 而仓内 /v1/messages 路径自己的注释明确说过"仅前置追加无法通过 Anthropic 第三方检测"；那条注释就是本函数存在的根因。 参数： - ctx / c：用于读取指纹和 gateway settings；c 可为 nil（如 count_tokens）。 - account：必须是 OAuth 账号，且调用方已判断不是 Claude Code 客户端。 - body：已经 marshal 成 Anthropic /v1/messages 格式的请求体。 - systemRaw：body 中原始 system 字段（用于判断是否需要 rewrite）。 - model：最终会发给上游的模型 ID（用于 haiku 旁路 + metadata 版本选择）。 返回：改写后的 body。即使中间任何一步失败，也会退化成原 body（不会 panic）。
- 源码注释: applyClaudeCodeOAuthMimicryToBody 将"非 Claude Code 客户端 + Claude OAuth 账号" 路径上原本只在 /v1/messages 里做的完整伪装应用到任意 body 上。 这是 /v1/messages 主路径上 rewriteSystemForNonClaudeCode + normalizeClaudeOAuthRequestBody 流程的通用版，供 OpenAI 协议兼容层 (ForwardAsChatCompletions / ForwardAsResponses) 复用。 未抽离之前，OpenAI 协议兼容层仅做 injectClaudeCodePrompt（前置追加）， 而仓内 /v1/messages 路径自己的注释明确说过"仅前置追加无法通过 Anthropic 第三方检测"；那条注释就是本函数存在的根因。 参数： - ctx / c：用于读取指纹和 gateway settings；c 可为 nil（如 count_tokens）。 - account：必须是 OAuth 账号，且调用方已判断不是 Claude Code 客户端。 - body：已经 marshal 成 Anthropic /v1/messages 格式的请求体。 - systemRaw：body 中原始 system 字段（用于判断是否需要 rewrite）。 - model：最终会发给上游的模型 ID（用于 haiku 旁路 + metadata 版本选择）。 返回：改写后的 body。即使中间任何一步失败，也会退化成原 body（不会 panic）。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `systemRaw` (`any`): 参数 `systemRaw`，类型 `any`，具体语义需要结合调用上下文。
- `model` (`string`): 模型名称。
返回值:
- `[]byte`

### `func (s *GatewayService) buildOAuthMetadataUserIDFromBody(ctx context.Context, account *Account, fp *Fingerprint, body []byte) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:1279)
- 作用: buildOAuthMetadataUserIDFromBody 是 buildOAuthMetadataUserID 的变体， 适用于调用方手上没有 ParsedRequest 的场景（如 OpenAI 协议兼容层）。 与 buildOAuthMetadataUserID 的唯一区别： - session hash 从 body 本体按同样规则重算，而不是读取 ParsedRequest 缓存值。 - 如果 body 里已经存在 metadata.user_id，则返回空（由 ensureClaudeOAuthMetadataUserID 自行决定是否覆盖）。
- 源码注释: buildOAuthMetadataUserIDFromBody 是 buildOAuthMetadataUserID 的变体， 适用于调用方手上没有 ParsedRequest 的场景（如 OpenAI 协议兼容层）。 与 buildOAuthMetadataUserID 的唯一区别： - session hash 从 body 本体按同样规则重算，而不是读取 ParsedRequest 缓存值。 - 如果 body 里已经存在 metadata.user_id，则返回空（由 ensureClaudeOAuthMetadataUserID 自行决定是否覆盖）。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `fp` (`*Fingerprint`): 参数 `fp`，类型 `*Fingerprint`，具体语义需要结合调用上下文。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `string`

### `func (s *GatewayService) SelectAccount(ctx context.Context, groupID *int64, sessionHash string) (*Account, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:1342)
- 作用: SelectAccount 选择账号（粘性会话+优先级）
- 源码注释: SelectAccount 选择账号（粘性会话+优先级）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
返回值:
- `*Account`
- `error`

### `func (s *GatewayService) SelectAccountForModel(ctx context.Context, groupID *int64, sessionHash string, requestedModel string) (*Account, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:1347)
- 作用: SelectAccountForModel 选择支持指定模型的账号（粘性会话+优先级+模型映射）
- 源码注释: SelectAccountForModel 选择支持指定模型的账号（粘性会话+优先级+模型映射）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `*Account`
- `error`

### `func (s *GatewayService) SelectAccountForModelWithExclusions(ctx context.Context, groupID *int64, sessionHash string, requestedModel string, excludedIDs map[int64]struct{}) (*Account, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:1352)
- 作用: SelectAccountForModelWithExclusions selects an account supporting the requested model while excluding specified accounts.
- 源码注释: SelectAccountForModelWithExclusions selects an account supporting the requested model while excluding specified accounts.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `excludedIDs` (`map[int64]struct{}`): 需要排除的 ID 集合，通常用于调度避让。
返回值:
- `*Account`
- `error`

### `func (s *GatewayService) SelectAccountWithLoadAwareness(ctx context.Context, groupID *int64, sessionHash string, requestedModel string, excludedIDs map[int64]struct{}, metadataUserID string, sub2apiUserID int64) (*AccountSelectionResult, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:1403)
- 作用: SelectAccountWithLoadAwareness selects account with load-awareness and wait plan. 调度流程文档见 docs/ACCOUNT_SCHEDULING_FLOW.md 。 metadataUserID: 用于客户端亲和调度，从中提取客户端 ID sub2apiUserID: 系统用户 ID，用于二维亲和调度
- 源码注释: SelectAccountWithLoadAwareness selects account with load-awareness and wait plan. 调度流程文档见 docs/ACCOUNT_SCHEDULING_FLOW.md 。 metadataUserID: 用于客户端亲和调度，从中提取客户端 ID sub2apiUserID: 系统用户 ID，用于二维亲和调度

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `excludedIDs` (`map[int64]struct{}`): 需要排除的 ID 集合，通常用于调度避让。
- `metadataUserID` (`string`): `metadataUserID` 对应的业务 ID。
- `sub2apiUserID` (`int64`): `sub2apiUserID` 对应的业务 ID。
返回值:
- `*AccountSelectionResult`
- `error`

### `func (s *GatewayService) tryAcquireByLegacyOrder(ctx context.Context, candidates []*Account, groupID *int64, sessionHash string, preferOAuth bool) (*AccountSelectionResult, bool, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2057)
- 作用: `GatewayService` 的内部方法 `tryAcquireByLegacyOrder`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `candidates` (`[]*Account`): 参数 `candidates`，类型 `[]*Account`，具体语义需要结合调用上下文。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `preferOAuth` (`bool`): 参数 `preferOAuth`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*AccountSelectionResult`
- `bool`
- `error`

### `func (s *GatewayService) schedulingConfig() config.GatewaySchedulingConfig`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2083)
- 作用: `GatewayService` 的内部方法 `schedulingConfig`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `config.GatewaySchedulingConfig`

### `func (s *GatewayService) withGroupContext(ctx context.Context, group *Group) context.Context`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2097)
- 作用: `GatewayService` 的内部方法 `withGroupContext`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `group` (`*Group`): 分组对象。
返回值:
- `context.Context`

### `func (s *GatewayService) groupFromContext(ctx context.Context, groupID int64) *Group`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2107)
- 作用: `GatewayService` 的内部方法 `groupFromContext`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
返回值:
- `*Group`

### `func (s *GatewayService) resolveGroupByID(ctx context.Context, groupID int64) (*Group, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2114)
- 作用: `GatewayService` 的内部方法 `resolveGroupByID`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
返回值:
- `*Group`
- `error`

### `func (s *GatewayService) ResolveGroupByID(ctx context.Context, groupID int64) (*Group, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2125)
- 作用: 解析并确定 `GroupByID` 的最终值或策略。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
返回值:
- `*Group`
- `error`

### `func (s *GatewayService) routingAccountIDsForRequest(ctx context.Context, groupID *int64, requestedModel string, platform string) []int64`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2129)
- 作用: `GatewayService` 的内部方法 `routingAccountIDsForRequest`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]int64`

### `func (s *GatewayService) resolveGatewayGroup(ctx context.Context, groupID *int64) (*Group, *int64, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2155)
- 作用: `GatewayService` 的内部方法 `resolveGatewayGroup`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
返回值:
- `*Group`
- `*int64`
- `error`

### `func (s *GatewayService) checkClaudeCodeRestriction(ctx context.Context, groupID *int64) (*Group, *int64, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2188)
- 作用: checkClaudeCodeRestriction 检查分组的 Claude Code 客户端限制 如果分组启用了 claude_code_only 且请求不是来自 Claude Code 客户端： - 有降级分组：返回降级分组的 ID - 无降级分组：返回 ErrClaudeCodeOnly 错误
- 源码注释: checkClaudeCodeRestriction 检查分组的 Claude Code 客户端限制 如果分组启用了 claude_code_only 且请求不是来自 Claude Code 客户端： - 有降级分组：返回降级分组的 ID - 无降级分组：返回 ErrClaudeCodeOnly 错误

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
返回值:
- `*Group`
- `*int64`
- `error`

### `func (s *GatewayService) resolvePlatform(ctx context.Context, groupID *int64, group *Group) (string, bool, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2206)
- 作用: `GatewayService` 的内部方法 `resolvePlatform`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `group` (`*Group`): 分组对象。
返回值:
- `string`
- `bool`
- `error`

### `func (s *GatewayService) listSchedulableAccounts(ctx context.Context, groupID *int64, platform string, hasForcePlatform bool) ([]Account, bool, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2224)
- 作用: `GatewayService` 的内部方法 `listSchedulableAccounts`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `hasForcePlatform` (`bool`): 布尔控制参数 `hasForcePlatform`，用于开关或条件判断。
返回值:
- `[]Account`
- `bool`
- `error`

### `func (s *GatewayService) IsSingleAntigravityAccountGroup(ctx context.Context, groupID *int64) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2324)
- 作用: IsSingleAntigravityAccountGroup 检查指定分组是否只有一个 antigravity 平台的可调度账号。 用于 Handler 层在首次请求时提前设置 SingleAccountRetry context， 避免单账号分组收到 503 时错误地设置模型限流标记导致后续请求连续快速失败。
- 源码注释: IsSingleAntigravityAccountGroup 检查指定分组是否只有一个 antigravity 平台的可调度账号。 用于 Handler 层在首次请求时提前设置 SingleAccountRetry context， 避免单账号分组收到 503 时错误地设置模型限流标记导致后续请求连续快速失败。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
返回值:
- `bool`

### `func (s *GatewayService) isAccountAllowedForPlatform(account *Account, platform string, useMixed bool) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2332)
- 作用: `GatewayService` 的内部方法 `isAccountAllowedForPlatform`，用于处理该服务职责范围内的子流程。

参数:
- `account` (`*Account`): 账号对象。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `useMixed` (`bool`): 参数 `useMixed`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *GatewayService) isAccountSchedulableForSelection(account *Account) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2345)
- 作用: `GatewayService` 的内部方法 `isAccountSchedulableForSelection`，用于处理该服务职责范围内的子流程。

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `bool`

### `func (s *GatewayService) isAccountSchedulableForModelSelection(ctx context.Context, account *Account, requestedModel string) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2352)
- 作用: `GatewayService` 的内部方法 `isAccountSchedulableForModelSelection`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `bool`

### `func (s *GatewayService) isAccountInGroup(account *Account, groupID *int64) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2361)
- 作用: isAccountInGroup checks if the account belongs to the specified group. When groupID is nil, returns true only for ungrouped accounts (no group assignments).
- 源码注释: isAccountInGroup checks if the account belongs to the specified group. When groupID is nil, returns true only for ungrouped accounts (no group assignments).

参数:
- `account` (`*Account`): 账号对象。
- `groupID` (`*int64`): 目标分组 ID。
返回值:
- `bool`

### `func (s *GatewayService) tryAcquireAccountSlot(ctx context.Context, accountID int64, maxConcurrency int) (*AcquireResult, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2377)
- 作用: `GatewayService` 的内部方法 `tryAcquireAccountSlot`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
- `maxConcurrency` (`int`): 参数 `maxConcurrency`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*AcquireResult`
- `error`

### `func (s *GatewayService) withWindowCostPrefetch(ctx context.Context, accounts []Account) context.Context`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2404)
- 作用: `GatewayService` 的内部方法 `withWindowCostPrefetch`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accounts` (`[]Account`): 账号对象集合。
返回值:
- `context.Context`

### `func (s *GatewayService) isAccountSchedulableForQuota(account *Account) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2509)
- 作用: isAccountSchedulableForQuota 检查账号是否在配额限制内 适用于配置了 quota_limit 的 apikey 和 bedrock 类型账号
- 源码注释: isAccountSchedulableForQuota 检查账号是否在配额限制内 适用于配置了 quota_limit 的 apikey 和 bedrock 类型账号

参数:
- `account` (`*Account`): 账号对象。
返回值:
- `bool`

### `func (s *GatewayService) isAccountSchedulableForWindowCost(ctx context.Context, account *Account, isSticky bool) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2519)
- 作用: isAccountSchedulableForWindowCost 检查账号是否可根据窗口费用进行调度 仅适用于 Anthropic OAuth/SetupToken 账号 返回 true 表示可调度，false 表示不可调度
- 源码注释: isAccountSchedulableForWindowCost 检查账号是否可根据窗口费用进行调度 仅适用于 Anthropic OAuth/SetupToken 账号 返回 true 表示可调度，false 表示不可调度

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `isSticky` (`bool`): 布尔控制参数 `isSticky`，用于开关或条件判断。
返回值:
- `bool`

### `func (s *GatewayService) withRPMPrefetch(ctx context.Context, accounts []Account) context.Context`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2591)
- 作用: withRPMPrefetch 批量预取所有候选账号的 RPM 计数
- 源码注释: withRPMPrefetch 批量预取所有候选账号的 RPM 计数

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accounts` (`[]Account`): 账号对象集合。
返回值:
- `context.Context`

### `func (s *GatewayService) isAccountSchedulableForRPM(ctx context.Context, account *Account, isSticky bool) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2615)
- 作用: isAccountSchedulableForRPM 检查账号是否可根据 RPM 进行调度 仅适用于 Anthropic OAuth/SetupToken 账号
- 源码注释: isAccountSchedulableForRPM 检查账号是否可根据 RPM 进行调度 仅适用于 Anthropic OAuth/SetupToken 账号

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `isSticky` (`bool`): 布尔控制参数 `isSticky`，用于开关或条件判断。
返回值:
- `bool`

### `func (s *GatewayService) IncrementAccountRPM(ctx context.Context, accountID int64) error`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2651)
- 作用: IncrementAccountRPM increments the RPM counter for the given account. 已知 TOCTOU 竞态：调度时读取 RPM 计数与此处递增之间存在时间窗口， 高并发下可能短暂超出 RPM 限制。这是与 WindowCost 一致的 soft-limit 设计权衡——可接受的少量超额优于加锁带来的延迟和复杂度。
- 源码注释: IncrementAccountRPM increments the RPM counter for the given account. 已知 TOCTOU 竞态：调度时读取 RPM 计数与此处递增之间存在时间窗口， 高并发下可能短暂超出 RPM 限制。这是与 WindowCost 一致的 soft-limit 设计权衡——可接受的少量超额优于加锁带来的延迟和复杂度。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `error`

### `func (s *GatewayService) checkAndRegisterSession(ctx context.Context, account *Account, sessionID string) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2663)
- 作用: checkAndRegisterSession 检查并注册会话，用于会话数量限制 仅适用于 Anthropic OAuth/SetupToken 账号 sessionID: 会话标识符（使用粘性会话的 hash） 返回 true 表示允许（在限制内或会话已存在），false 表示拒绝（超出限制且是新会话）
- 源码注释: checkAndRegisterSession 检查并注册会话，用于会话数量限制 仅适用于 Anthropic OAuth/SetupToken 账号 sessionID: 会话标识符（使用粘性会话的 hash） 返回 true 表示允许（在限制内或会话已存在），false 表示拒绝（超出限制且是新会话）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `sessionID` (`string`): 会话 ID。
返回值:
- `bool`

### `func (s *GatewayService) getSchedulableAccount(ctx context.Context, accountID int64) (*Account, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2688)
- 作用: `GatewayService` 的内部方法 `getSchedulableAccount`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `*Account`
- `error`

### `func (s *GatewayService) hydrateSelectedAccount(ctx context.Context, account *Account) (*Account, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2695)
- 作用: `GatewayService` 的内部方法 `hydrateSelectedAccount`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `*Account`
- `error`

### `func (s *GatewayService) newSelectionResult(ctx context.Context, account *Account, acquired bool, release func(), waitPlan *AccountWaitPlan) (*AccountSelectionResult, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2709)
- 作用: `GatewayService` 的内部方法 `newSelectionResult`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `acquired` (`bool`): 参数 `acquired`，类型 `bool`，具体语义需要结合调用上下文。
- `release` (`func()`): 参数 `release`，类型 `func()`，具体语义需要结合调用上下文。
- `waitPlan` (`*AccountWaitPlan`): 参数 `waitPlan`，类型 `*AccountWaitPlan`，具体语义需要结合调用上下文。
返回值:
- `*AccountSelectionResult`
- `error`

### `func (s *GatewayService) sortCandidatesForFallback(accounts []*Account, preferOAuth bool, mode string)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2944)
- 作用: sortCandidatesForFallback 根据配置选择排序策略 mode: "last_used"(按最后使用时间) 或 "random"(随机)
- 源码注释: sortCandidatesForFallback 根据配置选择排序策略 mode: "last_used"(按最后使用时间) 或 "random"(随机)

参数:
- `accounts` (`[]*Account`): 账号对象集合。
- `preferOAuth` (`bool`): 参数 `preferOAuth`，类型 `bool`，具体语义需要结合调用上下文。
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *GatewayService) selectAccountForModelWithPlatform(ctx context.Context, groupID *int64, sessionHash string, requestedModel string, excludedIDs map[int64]struct{}, platform string) (*Account, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:2993)
- 作用: selectAccountForModelWithPlatform 选择单平台账户（完全隔离）
- 源码注释: selectAccountForModelWithPlatform 选择单平台账户（完全隔离）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `excludedIDs` (`map[int64]struct{}`): 需要排除的 ID 集合，通常用于调度避让。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*Account`
- `error`

### `func (s *GatewayService) selectAccountWithMixedScheduling(ctx context.Context, groupID *int64, sessionHash string, requestedModel string, excludedIDs map[int64]struct{}, nativePlatform string) (*Account, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:3253)
- 作用: selectAccountWithMixedScheduling 选择账户（支持混合调度） 查询原生平台账户 + 启用 mixed_scheduling 的 antigravity 账户
- 源码注释: selectAccountWithMixedScheduling 选择账户（支持混合调度） 查询原生平台账户 + 启用 mixed_scheduling 的 antigravity 账户

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `excludedIDs` (`map[int64]struct{}`): 需要排除的 ID 集合，通常用于调度避让。
- `nativePlatform` (`string`): 参数 `nativePlatform`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*Account`
- `error`

### `func (s *GatewayService) logDetailedSelectionFailure(ctx context.Context, groupID *int64, sessionHash string, requestedModel string, platform string, accounts []Account, excludedIDs map[int64]struct{}, allowMixedScheduling bool) selectionFailureStats`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:3530)
- 作用: `GatewayService` 的内部方法 `logDetailedSelectionFailure`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `accounts` (`[]Account`): 账号对象集合。
- `excludedIDs` (`map[int64]struct{}`): 需要排除的 ID 集合，通常用于调度避让。
- `allowMixedScheduling` (`bool`): 参数 `allowMixedScheduling`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `selectionFailureStats`

### `func (s *GatewayService) collectSelectionFailureStats(ctx context.Context, accounts []Account, requestedModel string, platform string, excludedIDs map[int64]struct{}, allowMixedScheduling bool) selectionFailureStats`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:3562)
- 作用: `GatewayService` 的内部方法 `collectSelectionFailureStats`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accounts` (`[]Account`): 账号对象集合。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `excludedIDs` (`map[int64]struct{}`): 需要排除的 ID 集合，通常用于调度避让。
- `allowMixedScheduling` (`bool`): 参数 `allowMixedScheduling`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `selectionFailureStats`

### `func (s *GatewayService) diagnoseSelectionFailure(ctx context.Context, acc *Account, requestedModel string, platform string, excludedIDs map[int64]struct{}, allowMixedScheduling bool) selectionFailureDiagnosis`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:3600)
- 作用: `GatewayService` 的内部方法 `diagnoseSelectionFailure`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `acc` (`*Account`): 参数 `acc`，类型 `*Account`，具体语义需要结合调用上下文。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
- `excludedIDs` (`map[int64]struct{}`): 需要排除的 ID 集合，通常用于调度避让。
- `allowMixedScheduling` (`bool`): 参数 `allowMixedScheduling`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `selectionFailureDiagnosis`

### `func (s *GatewayService) isModelSupportedByAccountWithContext(ctx context.Context, account *Account, requestedModel string) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:3686)
- 作用: isModelSupportedByAccountWithContext 根据账户平台检查模型支持（带 context） 对于 Antigravity 平台，会先获取映射后的最终模型名（包括 thinking 后缀）再检查支持
- 源码注释: isModelSupportedByAccountWithContext 根据账户平台检查模型支持（带 context） 对于 Antigravity 平台，会先获取映射后的最终模型名（包括 thinking 后缀）再检查支持

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `bool`

### `func (s *GatewayService) isModelSupportedByAccount(account *Account, requestedModel string) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:3710)
- 作用: isModelSupportedByAccount 根据账户平台检查模型支持（无 context，用于非 Antigravity 平台）
- 源码注释: isModelSupportedByAccount 根据账户平台检查模型支持（无 context，用于非 Antigravity 平台）

参数:
- `account` (`*Account`): 账号对象。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `bool`

### `func (s *GatewayService) GetAccessToken(ctx context.Context, account *Account) (string, string, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:3738)
- 作用: GetAccessToken 获取账号凭证
- 源码注释: GetAccessToken 获取账号凭证

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `string`
- `string`
- `error`

### `func (s *GatewayService) getOAuthToken(ctx context.Context, account *Account) (string, string, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:3768)
- 作用: `GatewayService` 的内部方法 `getOAuthToken`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `string`
- `string`
- `error`

### `func (s *GatewayService) shouldRetryUpstreamError(account *Account, statusCode int) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:3801)
- 作用: `GatewayService` 的内部方法 `shouldRetryUpstreamError`，用于处理该服务职责范围内的子流程。

参数:
- `account` (`*Account`): 账号对象。
- `statusCode` (`int`): HTTP 状态码或上游错误码。
返回值:
- `bool`

### `func (s *GatewayService) shouldFailoverUpstreamError(statusCode int) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:3812)
- 作用: shouldFailoverUpstreamError determines whether an upstream error should trigger account failover.
- 源码注释: shouldFailoverUpstreamError determines whether an upstream error should trigger account failover.

参数:
- `statusCode` (`int`): HTTP 状态码或上游错误码。
返回值:
- `bool`

### `func (s *GatewayService) shouldInjectAnthropicCacheTTL1h(ctx context.Context, account *Account) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:4332)
- 作用: `GatewayService` 的内部方法 `shouldInjectAnthropicCacheTTL1h`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `bool`

### `func (s *GatewayService) Forward(ctx context.Context, c *gin.Context, account *Account, parsed *ParsedRequest) (*ForwardResult, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:4340)
- 作用: Forward 转发请求到Claude API
- 源码注释: Forward 转发请求到Claude API

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `parsed` (`*ParsedRequest`): 参数 `parsed`，类型 `*ParsedRequest`，具体语义需要结合调用上下文。
返回值:
- `*ForwardResult`
- `error`

### `func (s *GatewayService) forwardAnthropicAPIKeyPassthrough(ctx context.Context, c *gin.Context, account *Account, body []byte, reqModel string, originalModel string, reqStream bool, startTime time.Time) (*ForwardResult, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:4970)
- 作用: `GatewayService` 的内部方法 `forwardAnthropicAPIKeyPassthrough`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `reqModel` (`string`): 参数 `reqModel`，类型 `string`，具体语义需要结合调用上下文。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
- `reqStream` (`bool`): 参数 `reqStream`，类型 `bool`，具体语义需要结合调用上下文。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
返回值:
- `*ForwardResult`
- `error`

### `func (s *GatewayService) forwardAnthropicAPIKeyPassthroughWithInput(ctx context.Context, c *gin.Context, account *Account, input anthropicPassthroughForwardInput) (*ForwardResult, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:4989)
- 作用: `GatewayService` 的内部方法 `forwardAnthropicAPIKeyPassthroughWithInput`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `input` (`anthropicPassthroughForwardInput`): 参数 `input`，类型 `anthropicPassthroughForwardInput`，具体语义需要结合调用上下文。
返回值:
- `*ForwardResult`
- `error`

### `func (s *GatewayService) buildUpstreamRequestAnthropicAPIKeyPassthrough(ctx context.Context, c *gin.Context, account *Account, body []byte, token string) (*http.Request, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:5214)
- 作用: `GatewayService` 的内部方法 `buildUpstreamRequestAnthropicAPIKeyPassthrough`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `token` (`string`): 访问令牌、临时令牌或通用 token。
返回值:
- `*http.Request`
- `error`

### `func (s *GatewayService) handleStreamingResponseAnthropicAPIKeyPassthrough(ctx context.Context, resp *http.Response, c *gin.Context, account *Account, startTime time.Time, model string) (*streamingResult, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:5266)
- 作用: `GatewayService` 的内部方法 `handleStreamingResponseAnthropicAPIKeyPassthrough`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `model` (`string`): 模型名称。
返回值:
- `*streamingResult`
- `error`

### `func (s *GatewayService) parseSSEUsagePassthrough(data string, usage *ClaudeUsage)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:5459)
- 作用: `GatewayService` 的内部方法 `parseSSEUsagePassthrough`，用于处理该服务职责范围内的子流程。

参数:
- `data` (`string`): 待处理的数据载荷。
- `usage` (`*ClaudeUsage`): 参数 `usage`，类型 `*ClaudeUsage`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *GatewayService) handleNonStreamingResponseAnthropicAPIKeyPassthrough(ctx context.Context, resp *http.Response, c *gin.Context, account *Account) (*ClaudeUsage, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:5564)
- 作用: `GatewayService` 的内部方法 `handleNonStreamingResponseAnthropicAPIKeyPassthrough`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
返回值:
- `*ClaudeUsage`
- `error`

### `func (s *GatewayService) forwardBedrock(ctx context.Context, c *gin.Context, account *Account, parsed *ParsedRequest, startTime time.Time) (*ForwardResult, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:5608)
- 作用: forwardBedrock 转发请求到 AWS Bedrock
- 源码注释: forwardBedrock 转发请求到 AWS Bedrock

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `parsed` (`*ParsedRequest`): 参数 `parsed`，类型 `*ParsedRequest`，具体语义需要结合调用上下文。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
返回值:
- `*ForwardResult`
- `error`

### `func (s *GatewayService) executeBedrockUpstream(ctx context.Context, c *gin.Context, account *Account, body []byte, modelID string, region string, stream bool, signer *BedrockSigner, apiKey string, proxyURL string) (*http.Response, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:5720)
- 作用: executeBedrockUpstream 执行 Bedrock 上游请求（含重试逻辑）
- 源码注释: executeBedrockUpstream 执行 Bedrock 上游请求（含重试逻辑）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `modelID` (`string`): `modelID` 对应的业务 ID。
- `region` (`string`): 参数 `region`，类型 `string`，具体语义需要结合调用上下文。
- `stream` (`bool`): 是否以流式方式处理请求或响应。
- `signer` (`*BedrockSigner`): 参数 `signer`，类型 `*BedrockSigner`，具体语义需要结合调用上下文。
- `apiKey` (`string`): API Key 对象。
- `proxyURL` (`string`): 参数 `proxyURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*http.Response`
- `error`

### `func (s *GatewayService) handleBedrockUpstreamErrors(ctx context.Context, resp *http.Response, c *gin.Context, account *Account) (*ForwardResult, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:5824)
- 作用: handleBedrockUpstreamErrors 处理 Bedrock 上游 4xx/5xx 错误（failover + 错误响应）
- 源码注释: handleBedrockUpstreamErrors 处理 Bedrock 上游 4xx/5xx 错误（failover + 错误响应）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
返回值:
- `*ForwardResult`
- `error`

### `func (s *GatewayService) buildUpstreamRequestBedrock(ctx context.Context, body []byte, modelID string, region string, stream bool, signer *BedrockSigner) (*http.Request, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:5885)
- 作用: buildUpstreamRequestBedrock 构建 Bedrock 上游请求
- 源码注释: buildUpstreamRequestBedrock 构建 Bedrock 上游请求

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `modelID` (`string`): `modelID` 对应的业务 ID。
- `region` (`string`): 参数 `region`，类型 `string`，具体语义需要结合调用上下文。
- `stream` (`bool`): 是否以流式方式处理请求或响应。
- `signer` (`*BedrockSigner`): 参数 `signer`，类型 `*BedrockSigner`，具体语义需要结合调用上下文。
返回值:
- `*http.Request`
- `error`

### `func (s *GatewayService) buildUpstreamRequestBedrockAPIKey(ctx context.Context, body []byte, modelID string, region string, stream bool, apiKey string) (*http.Request, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:5912)
- 作用: buildUpstreamRequestBedrockAPIKey 构建 Bedrock API Key (Bearer Token) 上游请求
- 源码注释: buildUpstreamRequestBedrockAPIKey 构建 Bedrock API Key (Bearer Token) 上游请求

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `modelID` (`string`): `modelID` 对应的业务 ID。
- `region` (`string`): 参数 `region`，类型 `string`，具体语义需要结合调用上下文。
- `stream` (`bool`): 是否以流式方式处理请求或响应。
- `apiKey` (`string`): API Key 对象。
返回值:
- `*http.Request`
- `error`

### `func (s *GatewayService) handleBedrockNonStreamingResponse(ctx context.Context, resp *http.Response, c *gin.Context, account *Account) (*ClaudeUsage, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:5936)
- 作用: handleBedrockNonStreamingResponse 处理 Bedrock 非流式响应 Bedrock InvokeModel 非流式响应的 body 格式与 Claude API 兼容
- 源码注释: handleBedrockNonStreamingResponse 处理 Bedrock 非流式响应 Bedrock InvokeModel 非流式响应的 body 格式与 Claude API 兼容

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
返回值:
- `*ClaudeUsage`
- `error`

### `func (s *GatewayService) buildUpstreamRequest(ctx context.Context, c *gin.Context, account *Account, body []byte, token, tokenType, modelID string, reqStream bool, mimicClaudeCode bool) (*http.Request, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:5961)
- 作用: `GatewayService` 的内部方法 `buildUpstreamRequest`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `token` (`string`): 访问令牌、临时令牌或通用 token。
- `tokenType` (`string`): 参数 `tokenType`，类型 `string`，具体语义需要结合调用上下文。
- `modelID` (`string`): `modelID` 对应的业务 ID。
- `reqStream` (`bool`): 参数 `reqStream`，类型 `bool`，具体语义需要结合调用上下文。
- `mimicClaudeCode` (`bool`): 参数 `mimicClaudeCode`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*http.Request`
- `error`

### `func (s *GatewayService) buildUpstreamRequestAnthropicVertex(ctx context.Context, c *gin.Context, account *Account, body []byte, token string, modelID string, reqStream bool) (*http.Request, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6152)
- 作用: `GatewayService` 的内部方法 `buildUpstreamRequestAnthropicVertex`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `token` (`string`): 访问令牌、临时令牌或通用 token。
- `modelID` (`string`): `modelID` 对应的业务 ID。
- `reqStream` (`bool`): 参数 `reqStream`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*http.Request`
- `error`

### `func (s *GatewayService) getBetaHeader(modelID string, clientBetaHeader string) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6208)
- 作用: getBetaHeader 处理anthropic-beta header 对于OAuth账号，需要确保包含oauth-2025-04-20
- 源码注释: getBetaHeader 处理anthropic-beta header 对于OAuth账号，需要确保包含oauth-2025-04-20

参数:
- `modelID` (`string`): `modelID` 对应的业务 ID。
- `clientBetaHeader` (`string`): 参数 `clientBetaHeader`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (s *GatewayService) evaluateBetaPolicy(ctx context.Context, betaHeader string, account *Account, model string) betaPolicyResult`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6378)
- 作用: evaluateBetaPolicy loads settings once and evaluates all rules against the given request.
- 源码注释: evaluateBetaPolicy loads settings once and evaluates all rules against the given request.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `betaHeader` (`string`): 参数 `betaHeader`，类型 `string`，具体语义需要结合调用上下文。
- `account` (`*Account`): 账号对象。
- `model` (`string`): 模型名称。
返回值:
- `betaPolicyResult`

### `func (s *GatewayService) getBetaPolicyFilterSet(ctx context.Context, c *gin.Context, account *Account, model string) map[string]struct{}`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6439)
- 作用: getBetaPolicyFilterSet returns the beta policy filter set, using the gin context cache if available. In the /v1/messages path, Forward() evaluates the policy first and caches the result; buildUpstreamRequest reuses it (zero extra DB calls). In the count_tokens path, this evaluates on demand (one DB call).
- 源码注释: getBetaPolicyFilterSet returns the beta policy filter set, using the gin context cache if available. In the /v1/messages path, Forward() evaluates the policy first and caches the result; buildUpstreamRequest reuses it (zero extra DB calls). In the count_tokens path, this evaluates on demand (one DB call).

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `model` (`string`): 模型名称。
返回值:
- `map[string]struct{}`

### `func (s *GatewayService) resolveBedrockBetaTokensForRequest(ctx context.Context, account *Account, betaHeader string, body []byte, modelID string) ([]string, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6531)
- 作用: `GatewayService` 的内部方法 `resolveBedrockBetaTokensForRequest`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `betaHeader` (`string`): 参数 `betaHeader`，类型 `string`，具体语义需要结合调用上下文。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `modelID` (`string`): `modelID` 对应的业务 ID。
返回值:
- `[]string`
- `error`

### `func (s *GatewayService) checkBetaPolicyBlockForTokens(ctx context.Context, tokens []string, account *Account, model string) *BetaBlockedError`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6560)
- 作用: checkBetaPolicyBlockForTokens 检查 token 列表中是否有被管理员 block 规则命中的 token。 用于补充 evaluateBetaPolicy 对 header 的检查，覆盖 body 自动注入的 token。
- 源码注释: checkBetaPolicyBlockForTokens 检查 token 列表中是否有被管理员 block 规则命中的 token。 用于补充 evaluateBetaPolicy 对 header 的检查，覆盖 body 自动注入的 token。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `tokens` (`[]string`): 参数 `tokens`，类型 `[]string`，具体语义需要结合调用上下文。
- `account` (`*Account`): 账号对象。
- `model` (`string`): 模型名称。
返回值:
- `*BetaBlockedError`

### `func (s *GatewayService) shouldRectifySignatureError(ctx context.Context, account *Account, respBody []byte) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6648)
- 作用: shouldRectifySignatureError 统一判断是否应触发签名整流（strip thinking blocks 并重试）。 根据账号类型检查对应的开关和匹配模式。
- 源码注释: shouldRectifySignatureError 统一判断是否应触发签名整流（strip thinking blocks 并重试）。 根据账号类型检查对应的开关和匹配模式。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `respBody` (`[]byte`): 字节数据 `respBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `bool`

### `func (s *GatewayService) isSignatureErrorPattern(ctx context.Context, account *Account, respBody []byte) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6667)
- 作用: isSignatureErrorPattern 仅做模式匹配，不检查开关。 用于已进入重试流程后的二阶段检测（此时开关已在首次调用时验证过）。
- 源码注释: isSignatureErrorPattern 仅做模式匹配，不检查开关。 用于已进入重试流程后的二阶段检测（此时开关已在首次调用时验证过）。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `respBody` (`[]byte`): 字节数据 `respBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `bool`

### `func (s *GatewayService) isThinkingBlockSignatureError(respBody []byte) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6701)
- 作用: isThinkingBlockSignatureError 检测是否是thinking block相关错误 这类错误可以通过过滤thinking blocks并重试来解决
- 源码注释: isThinkingBlockSignatureError 检测是否是thinking block相关错误 这类错误可以通过过滤thinking blocks并重试来解决

参数:
- `respBody` (`[]byte`): 字节数据 `respBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `bool`

### `func (s *GatewayService) shouldFailoverOn400(respBody []byte) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6739)
- 作用: `GatewayService` 的内部方法 `shouldFailoverOn400`，用于处理该服务职责范围内的子流程。

参数:
- `respBody` (`[]byte`): 字节数据 `respBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `bool`

### `func (s *GatewayService) handleErrorResponse(ctx context.Context, resp *http.Response, c *gin.Context, account *Account) (*ForwardResult, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:6874)
- 作用: `GatewayService` 的内部方法 `handleErrorResponse`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
返回值:
- `*ForwardResult`
- `error`

### `func (s *GatewayService) handleRetryExhaustedSideEffects(ctx context.Context, resp *http.Response, account *Account)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:7023)
- 作用: `GatewayService` 的内部方法 `handleRetryExhaustedSideEffects`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `account` (`*Account`): 账号对象。
返回值:
- 无返回值。

### `func (s *GatewayService) handleFailoverSideEffects(ctx context.Context, resp *http.Response, account *Account)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:7037)
- 作用: `GatewayService` 的内部方法 `handleFailoverSideEffects`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `account` (`*Account`): 账号对象。
返回值:
- 无返回值。

### `func (s *GatewayService) handleRetryExhaustedError(ctx context.Context, resp *http.Response, c *gin.Context, account *Account) (*ForwardResult, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:7045)
- 作用: handleRetryExhaustedError 处理重试耗尽后的错误 OAuth 403：标记账号异常 API Key 未配置错误码：仅返回错误，不标记账号
- 源码注释: handleRetryExhaustedError 处理重试耗尽后的错误 OAuth 403：标记账号异常 API Key 未配置错误码：仅返回错误，不标记账号

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
返回值:
- `*ForwardResult`
- `error`

### `func (s *GatewayService) handleStreamingResponse(ctx context.Context, resp *http.Response, c *gin.Context, account *Account, startTime time.Time, originalModel, mappedModel string, mimicClaudeCode bool) (*streamingResult, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:7147)
- 作用: `GatewayService` 的内部方法 `handleStreamingResponse`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
- `mappedModel` (`string`): 映射后的模型名称。
- `mimicClaudeCode` (`bool`): 参数 `mimicClaudeCode`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*streamingResult`
- `error`

### `func (s *GatewayService) parseSSEUsage(data string, usage *ClaudeUsage)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:7537)
- 作用: `GatewayService` 的内部方法 `parseSSEUsage`，用于处理该服务职责范围内的子流程。

参数:
- `data` (`string`): 待处理的数据载荷。
- `usage` (`*ClaudeUsage`): 参数 `usage`，类型 `*ClaudeUsage`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *GatewayService) extractSSEUsagePatch(event map[string]any) *sseUsagePatch`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:7567)
- 作用: `GatewayService` 的内部方法 `extractSSEUsagePatch`，用于处理该服务职责范围内的子流程。

参数:
- `event` (`map[string]any`): 参数 `event`，类型 `map[string]any`，具体语义需要结合调用上下文。
返回值:
- `*sseUsagePatch`

### `func (s *GatewayService) resolveCacheTTLUsageOverrideTarget(ctx context.Context, account *Account) (string, bool)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:7756)
- 作用: `GatewayService` 的内部方法 `resolveCacheTTLUsageOverrideTarget`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- `string`
- `bool`

### `func (s *GatewayService) handleNonStreamingResponse(ctx context.Context, resp *http.Response, c *gin.Context, account *Account, originalModel, mappedModel string) (*ClaudeUsage, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:7769)
- 作用: `GatewayService` 的内部方法 `handleNonStreamingResponse`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
- `mappedModel` (`string`): 映射后的模型名称。
返回值:
- `*ClaudeUsage`
- `error`

### `func (s *GatewayService) replaceModelInResponseBody(body []byte, fromModel, toModel string) []byte`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:7843)
- 作用: replaceModelInResponseBody 替换响应体中的model字段 使用 gjson/sjson 精确替换，避免全量 JSON 反序列化
- 源码注释: replaceModelInResponseBody 替换响应体中的model字段 使用 gjson/sjson 精确替换，避免全量 JSON 反序列化

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `fromModel` (`string`): 参数 `fromModel`，类型 `string`，具体语义需要结合调用上下文。
- `toModel` (`string`): 参数 `toModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]byte`

### `func (s *GatewayService) getUserGroupRateMultiplier(ctx context.Context, userID, groupID int64, groupDefaultMultiplier float64) float64`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:7854)
- 作用: `GatewayService` 的内部方法 `getUserGroupRateMultiplier`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `groupID` (`int64`): 目标分组 ID。
- `groupDefaultMultiplier` (`float64`): 参数 `groupDefaultMultiplier`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `float64`

### `func (s *GatewayService) billingDeps() *billingDeps`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8232)
- 作用: `GatewayService` 的内部方法 `billingDeps`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `*billingDeps`

### `func (s *GatewayService) RecordUsage(ctx context.Context, input *RecordUsageInput) error`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8283)
- 作用: RecordUsage 记录使用量并扣费（或更新订阅用量）
- 源码注释: RecordUsage 记录使用量并扣费（或更新订阅用量）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*RecordUsageInput`): 参数 `input`，类型 `*RecordUsageInput`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *GatewayService) RecordUsageWithLongContext(ctx context.Context, input *RecordUsageLongContextInput) error`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8324)
- 作用: RecordUsageWithLongContext 记录使用量并扣费，支持长上下文双倍计费（用于 Gemini）
- 源码注释: RecordUsageWithLongContext 记录使用量并扣费，支持长上下文双倍计费（用于 Gemini）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*RecordUsageLongContextInput`): 参数 `input`，类型 `*RecordUsageLongContextInput`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *GatewayService) recordUsageCore(ctx context.Context, input *recordUsageCoreInput, opts *recordUsageOpts) error`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8366)
- 作用: recordUsageCore 是 RecordUsage 和 RecordUsageWithLongContext 的统一实现。 opts 中的字段控制两者之间的差异行为： - ParsedRequest != nil → 启用 Claude Max 缓存计费策略 - LongContextThreshold > 0 → Token 计费回退走 CalculateCostWithLongContext
- 源码注释: recordUsageCore 是 RecordUsage 和 RecordUsageWithLongContext 的统一实现。 opts 中的字段控制两者之间的差异行为： - ParsedRequest != nil → 启用 Claude Max 缓存计费策略 - LongContextThreshold > 0 → Token 计费回退走 CalculateCostWithLongContext

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*recordUsageCoreInput`): 参数 `input`，类型 `*recordUsageCoreInput`，具体语义需要结合调用上下文。
- `opts` (`*recordUsageOpts`): 参数 `opts`，类型 `*recordUsageOpts`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *GatewayService) calculateRecordUsageCost(ctx context.Context, result *ForwardResult, apiKey *APIKey, billingModel string, multiplier float64, imageMultiplier float64, opts *recordUsageOpts) *CostBreakdown`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8477)
- 作用: calculateRecordUsageCost 根据请求类型和选项计算费用。
- 源码注释: calculateRecordUsageCost 根据请求类型和选项计算费用。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `result` (`*ForwardResult`): 参数 `result`，类型 `*ForwardResult`，具体语义需要结合调用上下文。
- `apiKey` (`*APIKey`): API Key 对象。
- `billingModel` (`string`): 参数 `billingModel`，类型 `string`，具体语义需要结合调用上下文。
- `multiplier` (`float64`): 参数 `multiplier`，类型 `float64`，具体语义需要结合调用上下文。
- `imageMultiplier` (`float64`): 参数 `imageMultiplier`，类型 `float64`，具体语义需要结合调用上下文。
- `opts` (`*recordUsageOpts`): 参数 `opts`，类型 `*recordUsageOpts`，具体语义需要结合调用上下文。
返回值:
- `*CostBreakdown`

### `func (s *GatewayService) resolveChannelPricing(ctx context.Context, billingModel string, apiKey *APIKey) *ResolvedPricing`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8497)
- 作用: resolveChannelPricing 检查指定模型是否存在渠道级别定价。 返回非 nil 的 ResolvedPricing 表示有渠道定价，nil 表示走默认定价路径。
- 源码注释: resolveChannelPricing 检查指定模型是否存在渠道级别定价。 返回非 nil 的 ResolvedPricing 表示有渠道定价，nil 表示走默认定价路径。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `billingModel` (`string`): 参数 `billingModel`，类型 `string`，具体语义需要结合调用上下文。
- `apiKey` (`*APIKey`): API Key 对象。
返回值:
- `*ResolvedPricing`

### `func (s *GatewayService) calculateImageCost(ctx context.Context, result *ForwardResult, apiKey *APIKey, billingModel string, multiplier float64) *CostBreakdown`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8510)
- 作用: calculateImageCost 计算图片生成费用：渠道级别定价优先，否则走按次计费。
- 源码注释: calculateImageCost 计算图片生成费用：渠道级别定价优先，否则走按次计费。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `result` (`*ForwardResult`): 参数 `result`，类型 `*ForwardResult`，具体语义需要结合调用上下文。
- `apiKey` (`*APIKey`): API Key 对象。
- `billingModel` (`string`): 参数 `billingModel`，类型 `string`，具体语义需要结合调用上下文。
- `multiplier` (`float64`): 参数 `multiplier`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- `*CostBreakdown`

### `func (s *GatewayService) calculateTokenCost(ctx context.Context, result *ForwardResult, apiKey *APIKey, billingModel string, multiplier float64, opts *recordUsageOpts) *CostBreakdown`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8554)
- 作用: calculateTokenCost 计算 Token 计费：根据 opts 决定走普通/长上下文/渠道统一计费。
- 源码注释: calculateTokenCost 计算 Token 计费：根据 opts 决定走普通/长上下文/渠道统一计费。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `result` (`*ForwardResult`): 参数 `result`，类型 `*ForwardResult`，具体语义需要结合调用上下文。
- `apiKey` (`*APIKey`): API Key 对象。
- `billingModel` (`string`): 参数 `billingModel`，类型 `string`，具体语义需要结合调用上下文。
- `multiplier` (`float64`): 参数 `multiplier`，类型 `float64`，具体语义需要结合调用上下文。
- `opts` (`*recordUsageOpts`): 参数 `opts`，类型 `*recordUsageOpts`，具体语义需要结合调用上下文。
返回值:
- `*CostBreakdown`

### `func (s *GatewayService) buildRecordUsageLog(ctx context.Context, input *recordUsageCoreInput, result *ForwardResult, apiKey *APIKey, user *User, account *Account, subscription *UserSubscription, requestedModel string, multiplier float64, imageMultiplier float64, accountRateMultiplier float64, billingType int8, cacheTTLOverridden bool, cost *CostBreakdown, opts *recordUsageOpts) *UsageLog`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8605)
- 作用: buildRecordUsageLog 构建使用日志并设置计费模式。
- 源码注释: buildRecordUsageLog 构建使用日志并设置计费模式。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*recordUsageCoreInput`): 参数 `input`，类型 `*recordUsageCoreInput`，具体语义需要结合调用上下文。
- `result` (`*ForwardResult`): 参数 `result`，类型 `*ForwardResult`，具体语义需要结合调用上下文。
- `apiKey` (`*APIKey`): API Key 对象。
- `user` (`*User`): 用户对象。
- `account` (`*Account`): 账号对象。
- `subscription` (`*UserSubscription`): 参数 `subscription`，类型 `*UserSubscription`，具体语义需要结合调用上下文。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `multiplier` (`float64`): 参数 `multiplier`，类型 `float64`，具体语义需要结合调用上下文。
- `imageMultiplier` (`float64`): 参数 `imageMultiplier`，类型 `float64`，具体语义需要结合调用上下文。
- `accountRateMultiplier` (`float64`): 参数 `accountRateMultiplier`，类型 `float64`，具体语义需要结合调用上下文。
- `billingType` (`int8`): 参数 `billingType`，类型 `int8`，具体语义需要结合调用上下文。
- `cacheTTLOverridden` (`bool`): 参数 `cacheTTLOverridden`，类型 `bool`，具体语义需要结合调用上下文。
- `cost` (`*CostBreakdown`): 成本、费用或扣费金额。
- `opts` (`*recordUsageOpts`): 参数 `opts`，类型 `*recordUsageOpts`，具体语义需要结合调用上下文。
返回值:
- `*UsageLog`

### `func (s *GatewayService) ResolveChannelMapping(ctx context.Context, groupID int64, model string) ChannelMappingResult`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8698)
- 作用: ResolveChannelMapping 委托渠道服务解析模型映射
- 源码注释: ResolveChannelMapping 委托渠道服务解析模型映射

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
- `model` (`string`): 模型名称。
返回值:
- `ChannelMappingResult`

### `func (s *GatewayService) ReplaceModelInBody(body []byte, newModel string) []byte`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8706)
- 作用: ReplaceModelInBody 替换请求体中的模型名（导出供 handler 使用）
- 源码注释: ReplaceModelInBody 替换请求体中的模型名（导出供 handler 使用）

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `newModel` (`string`): 参数 `newModel`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]byte`

### `func (s *GatewayService) IsModelRestricted(ctx context.Context, groupID int64, model string) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8711)
- 作用: IsModelRestricted 检查模型是否被渠道限制
- 源码注释: IsModelRestricted 检查模型是否被渠道限制

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
- `model` (`string`): 模型名称。
返回值:
- `bool`

### `func (s *GatewayService) ResolveChannelMappingAndRestrict(ctx context.Context, groupID *int64, model string) (ChannelMappingResult, bool)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8720)
- 作用: ResolveChannelMappingAndRestrict 解析渠道映射。 模型限制检查已移至调度阶段（checkChannelPricingRestriction），restricted 始终返回 false。
- 源码注释: ResolveChannelMappingAndRestrict 解析渠道映射。 模型限制检查已移至调度阶段（checkChannelPricingRestriction），restricted 始终返回 false。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `model` (`string`): 模型名称。
返回值:
- `ChannelMappingResult`
- `bool`

### `func (s *GatewayService) checkChannelPricingRestriction(ctx context.Context, groupID *int64, requestedModel string) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8730)
- 作用: checkChannelPricingRestriction 根据渠道计费基准检查模型是否受定价列表限制。 供调度阶段预检查（requested / channel_mapped）。 upstream 需逐账号检查，此处返回 false。
- 源码注释: checkChannelPricingRestriction 根据渠道计费基准检查模型是否受定价列表限制。 供调度阶段预检查（requested / channel_mapped）。 upstream 需逐账号检查，此处返回 false。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `bool`

### `func (s *GatewayService) isUpstreamModelRestrictedByChannel(ctx context.Context, groupID int64, account *Account, requestedModel string) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8759)
- 作用: isUpstreamModelRestrictedByChannel 检查账号映射后的上游模型是否受渠道定价限制。 仅在 BillingModelSource="upstream" 且 RestrictModels=true 时由调度循环调用。
- 源码注释: isUpstreamModelRestrictedByChannel 检查账号映射后的上游模型是否受渠道定价限制。 仅在 BillingModelSource="upstream" 且 RestrictModels=true 时由调度循环调用。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`int64`): 目标分组 ID。
- `account` (`*Account`): 账号对象。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `bool`

### `func (s *GatewayService) needsUpstreamChannelRestrictionCheck(ctx context.Context, groupID *int64) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8779)
- 作用: needsUpstreamChannelRestrictionCheck 判断是否需要在调度循环中逐账号检查上游模型的渠道限制。
- 源码注释: needsUpstreamChannelRestrictionCheck 判断是否需要在调度循环中逐账号检查上游模型的渠道限制。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
返回值:
- `bool`

### `func (s *GatewayService) isStickyAccountUpstreamRestricted(ctx context.Context, groupID *int64, account *Account, requestedModel string) bool`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8797)
- 作用: isStickyAccountUpstreamRestricted 检查粘性会话命中的账号是否受 upstream 渠道限制。 合并 needsUpstreamChannelRestrictionCheck + isUpstreamModelRestrictedByChannel 两步调用， 供 sticky session 条件链使用，避免内联多个函数调用导致行过长。
- 源码注释: isStickyAccountUpstreamRestricted 检查粘性会话命中的账号是否受 upstream 渠道限制。 合并 needsUpstreamChannelRestrictionCheck + isUpstreamModelRestrictedByChannel 两步调用， 供 sticky session 条件链使用，避免内联多个函数调用导致行过长。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `account` (`*Account`): 账号对象。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `bool`

### `func (s *GatewayService) ForwardCountTokens(ctx context.Context, c *gin.Context, account *Account, parsed *ParsedRequest) error`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:8809)
- 作用: ForwardCountTokens 转发 count_tokens 请求到上游 API 特点：不记录使用量、仅支持非流式响应
- 源码注释: ForwardCountTokens 转发 count_tokens 请求到上游 API 特点：不记录使用量、仅支持非流式响应

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `parsed` (`*ParsedRequest`): 参数 `parsed`，类型 `*ParsedRequest`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *GatewayService) forwardCountTokensAnthropicAPIKeyPassthrough(ctx context.Context, c *gin.Context, account *Account, body []byte) error`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:9000)
- 作用: `GatewayService` 的内部方法 `forwardCountTokensAnthropicAPIKeyPassthrough`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `error`

### `func (s *GatewayService) buildCountTokensRequestAnthropicAPIKeyPassthrough(ctx context.Context, c *gin.Context, account *Account, body []byte, token string) (*http.Request, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:9115)
- 作用: `GatewayService` 的内部方法 `buildCountTokensRequestAnthropicAPIKeyPassthrough`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `token` (`string`): 访问令牌、临时令牌或通用 token。
返回值:
- `*http.Request`
- `error`

### `func (s *GatewayService) buildCountTokensRequest(ctx context.Context, c *gin.Context, account *Account, body []byte, token, tokenType, modelID string, mimicClaudeCode bool) (*http.Request, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:9167)
- 作用: buildCountTokensRequest 构建 count_tokens 上游请求
- 源码注释: buildCountTokensRequest 构建 count_tokens 上游请求

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `token` (`string`): 访问令牌、临时令牌或通用 token。
- `tokenType` (`string`): 参数 `tokenType`，类型 `string`，具体语义需要结合调用上下文。
- `modelID` (`string`): `modelID` 对应的业务 ID。
- `mimicClaudeCode` (`bool`): 参数 `mimicClaudeCode`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `*http.Request`
- `error`

### `func (s *GatewayService) countTokensError(c *gin.Context, status int, errType, message string)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:9322)
- 作用: countTokensError 返回 count_tokens 错误响应
- 源码注释: countTokensError 返回 count_tokens 错误响应

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `status` (`int`): 状态值，通常用于筛选、判断或更新。
- `errType` (`string`): 参数 `errType`，类型 `string`，具体语义需要结合调用上下文。
- `message` (`string`): 错误信息、提示语或日志文本。
返回值:
- 无返回值。

### `func (s *GatewayService) buildCustomRelayURL(baseURL, path string, account *Account) string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:9334)
- 作用: buildCustomRelayURL 构建自定义中继转发 URL 在 path 后附加 beta=true 和可选的 proxy 查询参数
- 源码注释: buildCustomRelayURL 构建自定义中继转发 URL 在 path 后附加 beta=true 和可选的 proxy 查询参数

参数:
- `baseURL` (`string`): 参数 `baseURL`，类型 `string`，具体语义需要结合调用上下文。
- `path` (`string`): 参数 `path`，类型 `string`，具体语义需要结合调用上下文。
- `account` (`*Account`): 账号对象。
返回值:
- `string`

### `func (s *GatewayService) validateUpstreamBaseURL(raw string) (string, error)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:9345)
- 作用: `GatewayService` 的内部方法 `validateUpstreamBaseURL`，用于处理该服务职责范围内的子流程。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `string`
- `error`

### `func (s *GatewayService) GetAvailableModels(ctx context.Context, groupID *int64, platform string) []string`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:9366)
- 作用: GetAvailableModels returns the list of models available for a group It aggregates model_mapping keys from all schedulable accounts in the group
- 源码注释: GetAvailableModels returns the list of models available for a group It aggregates model_mapping keys from all schedulable accounts in the group

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `groupID` (`*int64`): 目标分组 ID。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]string`

### `func (s *GatewayService) InvalidateAvailableModelsCache(groupID *int64, platform string)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:9439)
- 作用: `GatewayService` 的内部方法 `InvalidateAvailableModelsCache`，用于处理该服务职责范围内的子流程。

参数:
- `groupID` (`*int64`): 目标分组 ID。
- `platform` (`string`): 参数 `platform`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *GatewayService) initDebugGatewayBodyFile(path string)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:9496)
- 作用: initDebugGatewayBodyFile 初始化网关调试日志文件。 - "1"/"true" 等布尔值 → 当前目录下 gateway_debug.log - 已有目录路径        → 该目录下 gateway_debug.log - 其他               → 视为完整文件路径
- 源码注释: initDebugGatewayBodyFile 初始化网关调试日志文件。 - "1"/"true" 等布尔值 → 当前目录下 gateway_debug.log - 已有目录路径        → 该目录下 gateway_debug.log - 其他               → 视为完整文件路径

参数:
- `path` (`string`): 参数 `path`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *GatewayService) debugLogGatewaySnapshot(tag string, headers http.Header, body []byte, extra map[string]string)`

- 定义位置: [backend/internal/service/gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_service.go:9532)
- 作用: debugLogGatewaySnapshot 将网关请求的完整快照（headers + body）写入独立的调试日志文件， 用于对比客户端原始请求和上游转发请求。 启用方式（环境变量）： SUB2API_DEBUG_GATEWAY_BODY=1                          # 写入 gateway_debug.log SUB2API_DEBUG_GATEWAY_BODY=/tmp/gateway_debug.log     # 写入指定路径 tag: "CLIENT_ORIGINAL" 或 "UPSTREAM_FORWARD"
- 源码注释: debugLogGatewaySnapshot 将网关请求的完整快照（headers + body）写入独立的调试日志文件， 用于对比客户端原始请求和上游转发请求。 启用方式（环境变量）： SUB2API_DEBUG_GATEWAY_BODY=1                          # 写入 gateway_debug.log SUB2API_DEBUG_GATEWAY_BODY=/tmp/gateway_debug.log     # 写入指定路径 tag: "CLIENT_ORIGINAL" 或 "UPSTREAM_FORWARD"

参数:
- `tag` (`string`): 参数 `tag`，类型 `string`，具体语义需要结合调用上下文。
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `extra` (`map[string]string`): 参数 `extra`，类型 `map[string]string`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *GatewayService) shouldEmulateWebSearch(ctx context.Context, account *Account, groupID *int64, body []byte) bool`

- 定义位置: [backend/internal/service/gateway_websearch_emulation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_websearch_emulation.go:54)
- 作用: shouldEmulateWebSearch checks whether a request should be intercepted. Judgment chain: manager exists → only web_search tool → global enabled → account/channel enabled. Account-level mode: "enabled" (force on), "disabled" (force off), "default" (follow channel).
- 源码注释: shouldEmulateWebSearch checks whether a request should be intercepted. Judgment chain: manager exists → only web_search tool → global enabled → account/channel enabled. Account-level mode: "enabled" (force on), "disabled" (force off), "default" (follow channel).

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `groupID` (`*int64`): 目标分组 ID。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `bool`

### `func (s *GatewayService) handleWebSearchEmulation(ctx context.Context, c *gin.Context, account *Account, parsed *ParsedRequest) (*ForwardResult, error)`

- 定义位置: [backend/internal/service/gateway_websearch_emulation.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/gateway_websearch_emulation.go:143)
- 作用: handleWebSearchEmulation intercepts a web-search-only request, calls a third-party search API, and constructs an Anthropic-format response.
- 源码注释: handleWebSearchEmulation intercepts a web-search-only request, calls a third-party search API, and constructs an Anthropic-format response.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `parsed` (`*ParsedRequest`): 参数 `parsed`，类型 `*ParsedRequest`，具体语义需要结合调用上下文。
返回值:
- `*ForwardResult`
- `error`

