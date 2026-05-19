# AntigravityGatewayService

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:872)
- 作用: AntigravityGatewayService 处理 Antigravity 平台的 API 转发
- 源码注释: AntigravityGatewayService 处理 Antigravity 平台的 API 转发
- 方法数量: 45

## 相关构造/Provider 函数

### `func NewAntigravityGatewayService(accountRepo AccountRepository, cache GatewayCache, schedulerSnapshot *SchedulerSnapshotService, tokenProvider *AntigravityTokenProvider, rateLimitService *RateLimitService, httpUpstream HTTPUpstream, settingService *SettingService, internal500Cache Internal500CounterCache) *AntigravityGatewayService`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:883)
- 作用: 构造 `AntigravityGatewayService` 实例。

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `cache` (`GatewayCache`): 参数 `cache`，类型 `GatewayCache`，具体语义需要结合调用上下文。
- `schedulerSnapshot` (`*SchedulerSnapshotService`): 参数 `schedulerSnapshot`，类型 `*SchedulerSnapshotService`，具体语义需要结合调用上下文。
- `tokenProvider` (`*AntigravityTokenProvider`): 参数 `tokenProvider`，类型 `*AntigravityTokenProvider`，具体语义需要结合调用上下文。
- `rateLimitService` (`*RateLimitService`): 参数 `rateLimitService`，类型 `*RateLimitService`，具体语义需要结合调用上下文。
- `httpUpstream` (`HTTPUpstream`): 参数 `httpUpstream`，类型 `HTTPUpstream`，具体语义需要结合调用上下文。
- `settingService` (`*SettingService`): 参数 `settingService`，类型 `*SettingService`，具体语义需要结合调用上下文。
- `internal500Cache` (`Internal500CounterCache`): 参数 `internal500Cache`，类型 `Internal500CounterCache`，具体语义需要结合调用上下文。
返回值:
- `*AntigravityGatewayService`

## 方法清单

### `func (s *AntigravityGatewayService) setCreditsExhausted(ctx context.Context, account *Account)`

- 定义位置: [backend/internal/service/antigravity_credits_overages.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_credits_overages.go:61)
- 作用: setCreditsExhausted 标记账号积分耗尽：写入 model_rate_limits["AICredits"] + 更新缓存。
- 源码注释: setCreditsExhausted 标记账号积分耗尽：写入 model_rate_limits["AICredits"] + 更新缓存。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- 无返回值。

### `func (s *AntigravityGatewayService) clearCreditsExhausted(ctx context.Context, account *Account)`

- 定义位置: [backend/internal/service/antigravity_credits_overages.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_credits_overages.go:76)
- 作用: clearCreditsExhausted 清除账号的 AICredits 限流 key。
- 源码注释: clearCreditsExhausted 清除账号的 AICredits 限流 key。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
返回值:
- 无返回值。

### `func (s *AntigravityGatewayService) attemptCreditsOveragesRetry(p antigravityRetryLoopParams, baseURL string, modelName string, waitDuration time.Duration, originalStatusCode int, respBody []byte) *creditsOveragesRetryResult`

- 定义位置: [backend/internal/service/antigravity_credits_overages.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_credits_overages.go:172)
- 作用: attemptCreditsOveragesRetry 在确认免费配额耗尽后，尝试注入 AI Credits 继续请求。
- 源码注释: attemptCreditsOveragesRetry 在确认免费配额耗尽后，尝试注入 AI Credits 继续请求。

参数:
- `p` (`antigravityRetryLoopParams`): 参数 `p`，类型 `antigravityRetryLoopParams`，具体语义需要结合调用上下文。
- `baseURL` (`string`): 参数 `baseURL`，类型 `string`，具体语义需要结合调用上下文。
- `modelName` (`string`): 参数 `modelName`，类型 `string`，具体语义需要结合调用上下文。
- `waitDuration` (`time.Duration`): 参数 `waitDuration`，类型 `time.Duration`，具体语义需要结合调用上下文。
- `originalStatusCode` (`int`): 参数 `originalStatusCode`，类型 `int`，具体语义需要结合调用上下文。
- `respBody` (`[]byte`): 字节数据 `respBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `*creditsOveragesRetryResult`

### `func (s *AntigravityGatewayService) handleCreditsRetryFailure(ctx context.Context, prefix string, modelKey string, account *Account, creditsResp *http.Response, reqErr error)`

- 定义位置: [backend/internal/service/antigravity_credits_overages.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_credits_overages.go:207)
- 作用: `AntigravityGatewayService` 的内部方法 `handleCreditsRetryFailure`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `prefix` (`string`): 参数 `prefix`，类型 `string`，具体语义需要结合调用上下文。
- `modelKey` (`string`): 参数 `modelKey`，类型 `string`，具体语义需要结合调用上下文。
- `account` (`*Account`): 账号对象。
- `creditsResp` (`*http.Response`): 参数 `creditsResp`，类型 `*http.Response`，具体语义需要结合调用上下文。
- `reqErr` (`error`): 参数 `reqErr`，类型 `error`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *AntigravityGatewayService) handleSmartRetry(p antigravityRetryLoopParams, resp *http.Response, respBody []byte, baseURL string, urlIdx int, availableURLs []string) *smartRetryResult`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:184)
- 作用: handleSmartRetry 处理 OAuth 账号的智能重试逻辑 将 429/503 限流处理逻辑抽取为独立函数，减少 antigravityRetryLoop 的复杂度
- 源码注释: handleSmartRetry 处理 OAuth 账号的智能重试逻辑 将 429/503 限流处理逻辑抽取为独立函数，减少 antigravityRetryLoop 的复杂度

参数:
- `p` (`antigravityRetryLoopParams`): 参数 `p`，类型 `antigravityRetryLoopParams`，具体语义需要结合调用上下文。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `respBody` (`[]byte`): 字节数据 `respBody`，通常是原始报文、二进制内容或序列化结果。
- `baseURL` (`string`): 参数 `baseURL`，类型 `string`，具体语义需要结合调用上下文。
- `urlIdx` (`int`): 参数 `urlIdx`，类型 `int`，具体语义需要结合调用上下文。
- `availableURLs` (`[]string`): 参数 `availableURLs`，类型 `[]string`，具体语义需要结合调用上下文。
返回值:
- `*smartRetryResult`

### `func (s *AntigravityGatewayService) handleSingleAccountRetryInPlace(p antigravityRetryLoopParams, resp *http.Response, respBody []byte, baseURL string, waitDuration time.Duration, modelName string) *smartRetryResult`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:438)
- 作用: handleSingleAccountRetryInPlace 单账号 503 退避重试的原地重试逻辑。 在多账号场景下，收到 503 + 长 retryDelay（≥ 7s）时会设置模型限流 + 切换账号； 但在单账号场景下，设限流毫无意义（因为切换回来的还是同一个账号，还要等限流过期）。 此方法改为在 Service 层原地等待 + 重试，避免双重等待问题： 旧流程：Service 设限流 → Handler 退避等待 → Service 等限流过期 → 再请求（总耗时 = 退避 + 限流） 新流程：Service 直接等 retryDelay → 重试 → 成功/再等 → 重试...（总耗时 ≈ 实际 retryDelay × 重试次数） 约束： - 单次等待不超过 antigravitySingleAccountSmartRetryMaxWait - 总累计等待不超过 antigravitySingleAccountSmartRetryTotalMaxWait - 最多重试 antigravitySingleAccountSmartRetryMaxAttempts 次
- 源码注释: handleSingleAccountRetryInPlace 单账号 503 退避重试的原地重试逻辑。 在多账号场景下，收到 503 + 长 retryDelay（≥ 7s）时会设置模型限流 + 切换账号； 但在单账号场景下，设限流毫无意义（因为切换回来的还是同一个账号，还要等限流过期）。 此方法改为在 Service 层原地等待 + 重试，避免双重等待问题： 旧流程：Service 设限流 → Handler 退避等待 → Service 等限流过期 → 再请求（总耗时 = 退避 + 限流） 新流程：Service 直接等 retryDelay → 重试 → 成功/再等 → 重试...（总耗时 ≈ 实际 retryDelay × 重试次数） 约束： - 单次等待不超过 antigravitySingleAccountSmartRetryMaxWait - 总累计等待不超过 antigravitySingleAccountSmartRetryTotalMaxWait - 最多重试 antigravitySingleAccountSmartRetryMaxAttempts 次

参数:
- `p` (`antigravityRetryLoopParams`): 参数 `p`，类型 `antigravityRetryLoopParams`，具体语义需要结合调用上下文。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `respBody` (`[]byte`): 字节数据 `respBody`，通常是原始报文、二进制内容或序列化结果。
- `baseURL` (`string`): 参数 `baseURL`，类型 `string`，具体语义需要结合调用上下文。
- `waitDuration` (`time.Duration`): 参数 `waitDuration`，类型 `time.Duration`，具体语义需要结合调用上下文。
- `modelName` (`string`): 参数 `modelName`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `*smartRetryResult`

### `func (s *AntigravityGatewayService) antigravityRetryLoop(p antigravityRetryLoopParams) (*antigravityRetryLoopResult, error)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:554)
- 作用: antigravityRetryLoop 执行带 URL fallback 的重试循环
- 源码注释: antigravityRetryLoop 执行带 URL fallback 的重试循环

参数:
- `p` (`antigravityRetryLoopParams`): 参数 `p`，类型 `antigravityRetryLoopParams`，具体语义需要结合调用上下文。
返回值:
- `*antigravityRetryLoopResult`
- `error`

### `func (s *AntigravityGatewayService) GetTokenProvider() *AntigravityTokenProvider`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:906)
- 作用: GetTokenProvider 返回 token provider
- 源码注释: GetTokenProvider 返回 token provider

参数:
- 无参数。
返回值:
- `*AntigravityTokenProvider`

### `func (s *AntigravityGatewayService) getLogConfig() (logBody bool, maxBytes int)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:912)
- 作用: getLogConfig 获取上游错误日志配置 返回是否记录日志体和最大字节数
- 源码注释: getLogConfig 获取上游错误日志配置 返回是否记录日志体和最大字节数

参数:
- 无参数。
返回值:
- `logBody bool`
- `maxBytes int`

### `func (s *AntigravityGatewayService) getUpstreamErrorDetail(body []byte) string`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:925)
- 作用: getUpstreamErrorDetail 获取上游错误详情（用于日志记录）
- 源码注释: getUpstreamErrorDetail 获取上游错误详情（用于日志记录）

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `string`

### `func (s *AntigravityGatewayService) checkErrorPolicy(ctx context.Context, account *Account, statusCode int, body []byte) ErrorPolicyResult`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:934)
- 作用: checkErrorPolicy nil 安全的包装
- 源码注释: checkErrorPolicy nil 安全的包装

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `ErrorPolicyResult`

### `func (s *AntigravityGatewayService) applyErrorPolicy(p antigravityRetryLoopParams, statusCode int, headers http.Header, respBody []byte) (handled bool, outStatus int, retErr error)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:943)
- 作用: applyErrorPolicy 应用错误策略结果，返回是否应终止当前循环及应返回的状态码。 ErrorPolicySkipped 时 outStatus 为 500（前端约定：未命中的错误返回 500）。
- 源码注释: applyErrorPolicy 应用错误策略结果，返回是否应终止当前循环及应返回的状态码。 ErrorPolicySkipped 时 outStatus 为 500（前端约定：未命中的错误返回 500）。

参数:
- `p` (`antigravityRetryLoopParams`): 参数 `p`，类型 `antigravityRetryLoopParams`，具体语义需要结合调用上下文。
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
- `respBody` (`[]byte`): 字节数据 `respBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `handled bool`
- `outStatus int`
- `retErr error`

### `func (s *AntigravityGatewayService) getMappedModel(account *Account, requestedModel string) string`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:996)
- 作用: getMappedModel 获取映射后的模型名 完全依赖映射配置：账户映射（通配符）→ 默认映射兜底
- 源码注释: getMappedModel 获取映射后的模型名 完全依赖映射配置：账户映射（通配符）→ 默认映射兜底

参数:
- `account` (`*Account`): 账号对象。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `string`

### `func (s *AntigravityGatewayService) IsModelSupported(requestedModel string) bool`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:1014)
- 作用: IsModelSupported 检查模型是否被支持 所有 claude- 和 gemini- 前缀的模型都能通过映射或透传支持
- 源码注释: IsModelSupported 检查模型是否被支持 所有 claude- 和 gemini- 前缀的模型都能通过映射或透传支持

参数:
- `requestedModel` (`string`): 客户端原始请求的模型名称。
返回值:
- `bool`

### `func (s *AntigravityGatewayService) TestConnection(ctx context.Context, account *Account, modelID string) (*TestConnectionResult, error)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:1028)
- 作用: TestConnection 测试 Antigravity 账号连接。 复用 antigravityRetryLoop 的完整重试 / credits overages / 智能重试逻辑， 与真实调度行为一致。差异：不做账号切换（测试指定账号）、不记录 ops 错误。
- 源码注释: TestConnection 测试 Antigravity 账号连接。 复用 antigravityRetryLoop 的完整重试 / credits overages / 智能重试逻辑， 与真实调度行为一致。差异：不做账号切换（测试指定账号）、不记录 ops 错误。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `modelID` (`string`): `modelID` 对应的业务 ID。
返回值:
- `*TestConnectionResult`
- `error`

### `func (s *AntigravityGatewayService) buildGeminiTestRequest(projectID, model string) ([]byte, error)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:1126)
- 作用: buildGeminiTestRequest 构建 Gemini 格式测试请求 使用最小 token 消耗：输入 "." + maxOutputTokens: 1
- 源码注释: buildGeminiTestRequest 构建 Gemini 格式测试请求 使用最小 token 消耗：输入 "." + maxOutputTokens: 1

参数:
- `projectID` (`string`): `projectID` 对应的业务 ID。
- `model` (`string`): 模型名称。
返回值:
- `[]byte`
- `error`

### `func (s *AntigravityGatewayService) buildClaudeTestRequest(projectID, mappedModel string) ([]byte, error)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:1152)
- 作用: buildClaudeTestRequest 构建 Claude 格式测试请求并转换为 Gemini 格式 使用最小 token 消耗：输入 "." + MaxTokens: 1
- 源码注释: buildClaudeTestRequest 构建 Claude 格式测试请求并转换为 Gemini 格式 使用最小 token 消耗：输入 "." + MaxTokens: 1

参数:
- `projectID` (`string`): `projectID` 对应的业务 ID。
- `mappedModel` (`string`): 映射后的模型名称。
返回值:
- `[]byte`
- `error`

### `func (s *AntigravityGatewayService) getClaudeTransformOptions(ctx context.Context) antigravity.TransformOptions`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:1167)
- 作用: `AntigravityGatewayService` 的内部方法 `getClaudeTransformOptions`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `antigravity.TransformOptions`

### `func (s *AntigravityGatewayService) wrapV1InternalRequest(projectID, model string, originalBody []byte) ([]byte, error)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:1292)
- 作用: wrapV1InternalRequest 包装请求为 v1internal 格式
- 源码注释: wrapV1InternalRequest 包装请求为 v1internal 格式

参数:
- `projectID` (`string`): `projectID` 对应的业务 ID。
- `model` (`string`): 模型名称。
- `originalBody` (`[]byte`): 字节数据 `originalBody`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `[]byte`
- `error`

### `func (s *AntigravityGatewayService) unwrapV1InternalResponse(body []byte) ([]byte, error)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:1312)
- 作用: unwrapV1InternalResponse 解包 v1internal 响应 使用 gjson 零拷贝提取 response 字段，避免 Unmarshal+Marshal 双重开销
- 源码注释: unwrapV1InternalResponse 解包 v1internal 响应 使用 gjson 零拷贝提取 response 字段，避免 Unmarshal+Marshal 双重开销

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `[]byte`
- `error`

### `func (s *AntigravityGatewayService) Forward(ctx context.Context, c *gin.Context, account *Account, body []byte, isStickySession bool) (*ForwardResult, error)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:1347)
- 作用: Forward 转发 Claude 协议请求（Claude → Gemini 转换） 限流处理流程: 请求 → antigravityRetryLoop → 预检查(remaining>0? → 切换账号) → 发送上游 ├─ 成功 → 正常返回 └─ 429/503 → handleSmartRetry ├─ retryDelay >= 7s → 设置模型限流 + 清除粘性绑定 → 切换账号 └─ retryDelay <  7s → 等待后重试 1 次 ├─ 成功 → 正常返回 └─ 失败 → 设置模型限流 + 清除粘性绑定 → 切换账号
- 源码注释: Forward 转发 Claude 协议请求（Claude → Gemini 转换） 限流处理流程: 请求 → antigravityRetryLoop → 预检查(remaining>0? → 切换账号) → 发送上游 ├─ 成功 → 正常返回 └─ 429/503 → handleSmartRetry ├─ retryDelay >= 7s → 设置模型限流 + 清除粘性绑定 → 切换账号 └─ retryDelay <  7s → 等待后重试 1 次 ├─ 成功 → 正常返回 └─ 失败 → 设置模型限流 + 清除粘性绑定 → 切换账号

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `isStickySession` (`bool`): 布尔控制参数 `isStickySession`，用于开关或条件判断。
返回值:
- `*ForwardResult`
- `error`

### `func (s *AntigravityGatewayService) ForwardGemini(ctx context.Context, c *gin.Context, account *Account, originalModel string, action string, stream bool, body []byte, isStickySession bool) (*ForwardResult, error)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:2080)
- 作用: ForwardGemini 转发 Gemini 协议请求 限流处理流程: 请求 → antigravityRetryLoop → 预检查(remaining>0? → 切换账号) → 发送上游 ├─ 成功 → 正常返回 └─ 429/503 → handleSmartRetry ├─ retryDelay >= 7s → 设置模型限流 + 清除粘性绑定 → 切换账号 └─ retryDelay <  7s → 等待后重试 1 次 ├─ 成功 → 正常返回 └─ 失败 → 设置模型限流 + 清除粘性绑定 → 切换账号
- 源码注释: ForwardGemini 转发 Gemini 协议请求 限流处理流程: 请求 → antigravityRetryLoop → 预检查(remaining>0? → 切换账号) → 发送上游 ├─ 成功 → 正常返回 └─ 429/503 → handleSmartRetry ├─ retryDelay >= 7s → 设置模型限流 + 清除粘性绑定 → 切换账号 └─ retryDelay <  7s → 等待后重试 1 次 ├─ 成功 → 正常返回 └─ 失败 → 设置模型限流 + 清除粘性绑定 → 切换账号

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
- `action` (`string`): 参数 `action`，类型 `string`，具体语义需要结合调用上下文。
- `stream` (`bool`): 是否以流式方式处理请求或响应。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `isStickySession` (`bool`): 布尔控制参数 `isStickySession`，用于开关或条件判断。
返回值:
- `*ForwardResult`
- `error`

### `func (s *AntigravityGatewayService) shouldFailoverUpstreamError(statusCode int) bool`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:2471)
- 作用: `AntigravityGatewayService` 的内部方法 `shouldFailoverUpstreamError`，用于处理该服务职责范围内的子流程。

参数:
- `statusCode` (`int`): HTTP 状态码或上游错误码。
返回值:
- `bool`

### `func (s *AntigravityGatewayService) handleModelRateLimit(p *handleModelRateLimitParams) *handleModelRateLimitResult`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:2772)
- 作用: handleModelRateLimit 处理模型级限流（在原有逻辑之前调用） 仅处理 429/503，解析模型名和 retryDelay - MODEL_CAPACITY_EXHAUSTED: 返回 Handled=true（实际重试由 handleSmartRetry 处理） - RATE_LIMIT_EXCEEDED + retryDelay < 阈值: 返回 ShouldRetry=true，由调用方等待后重试 - RATE_LIMIT_EXCEEDED + retryDelay >= 阈值: 设置模型限流 + 清除粘性会话 + 返回 SwitchError
- 源码注释: handleModelRateLimit 处理模型级限流（在原有逻辑之前调用） 仅处理 429/503，解析模型名和 retryDelay - MODEL_CAPACITY_EXHAUSTED: 返回 Handled=true（实际重试由 handleSmartRetry 处理） - RATE_LIMIT_EXCEEDED + retryDelay < 阈值: 返回 ShouldRetry=true，由调用方等待后重试 - RATE_LIMIT_EXCEEDED + retryDelay >= 阈值: 设置模型限流 + 清除粘性会话 + 返回 SwitchError

参数:
- `p` (`*handleModelRateLimitParams`): 参数 `p`，类型 `*handleModelRateLimitParams`，具体语义需要结合调用上下文。
返回值:
- `*handleModelRateLimitResult`

### `func (s *AntigravityGatewayService) setModelRateLimitAndClearSession(p *handleModelRateLimitParams, info *antigravitySmartRetryInfo)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:2817)
- 作用: setModelRateLimitAndClearSession 设置模型限流并清除粘性会话
- 源码注释: setModelRateLimitAndClearSession 设置模型限流并清除粘性会话

参数:
- `p` (`*handleModelRateLimitParams`): 参数 `p`，类型 `*handleModelRateLimitParams`，具体语义需要结合调用上下文。
- `info` (`*antigravitySmartRetryInfo`): 参数 `info`，类型 `*antigravitySmartRetryInfo`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *AntigravityGatewayService) updateAccountModelRateLimitInCache(ctx context.Context, account *Account, modelKey string, resetAt time.Time)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:2837)
- 作用: updateAccountModelRateLimitInCache 立即更新 Redis 中账号的模型限流状态
- 源码注释: updateAccountModelRateLimitInCache 立即更新 Redis 中账号的模型限流状态

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `modelKey` (`string`): 参数 `modelKey`，类型 `string`，具体语义需要结合调用上下文。
- `resetAt` (`time.Time`): 时间参数 `resetAt`。
返回值:
- 无返回值。

### `func (s *AntigravityGatewayService) handleUpstreamError(ctx context.Context, prefix string, account *Account, statusCode int, headers http.Header, body []byte, requestedModel string, groupID int64, sessionHash string, isStickySession bool) *handleModelRateLimitResult`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:2864)
- 作用: `AntigravityGatewayService` 的内部方法 `handleUpstreamError`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `prefix` (`string`): 参数 `prefix`，类型 `string`，具体语义需要结合调用上下文。
- `account` (`*Account`): 账号对象。
- `statusCode` (`int`): HTTP 状态码或上游错误码。
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `requestedModel` (`string`): 客户端原始请求的模型名称。
- `groupID` (`int64`): 目标分组 ID。
- `sessionHash` (`string`): 会话哈希，用于粘性会话或上下文绑定。
- `isStickySession` (`bool`): 布尔控制参数 `isStickySession`，用于开关或条件判断。
返回值:
- `*handleModelRateLimitResult`

### `func (s *AntigravityGatewayService) getDefaultRateLimitDuration() time.Duration`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:2949)
- 作用: getDefaultRateLimitDuration 获取默认限流时间
- 源码注释: getDefaultRateLimitDuration 获取默认限流时间

参数:
- 无参数。
返回值:
- `time.Duration`

### `func (s *AntigravityGatewayService) resolveResetTime(resetAt *int64, defaultDur time.Duration) time.Time`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:2961)
- 作用: resolveResetTime 根据解析的重置时间或默认时长计算重置时间点
- 源码注释: resolveResetTime 根据解析的重置时间或默认时长计算重置时间点

参数:
- `resetAt` (`*int64`): 参数 `resetAt`，类型 `*int64`，具体语义需要结合调用上下文。
- `defaultDur` (`time.Duration`): 参数 `defaultDur`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- `time.Time`

### `func (s *AntigravityGatewayService) handleGeminiStreamingResponse(c *gin.Context, resp *http.Response, startTime time.Time) (*antigravityStreamResult, error)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:3034)
- 作用: `AntigravityGatewayService` 的内部方法 `handleGeminiStreamingResponse`，用于处理该服务职责范围内的子流程。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
返回值:
- `*antigravityStreamResult`
- `error`

### `func (s *AntigravityGatewayService) handleGeminiStreamToNonStreaming(c *gin.Context, resp *http.Response, startTime time.Time) (*antigravityStreamResult, error)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:3237)
- 作用: handleGeminiStreamToNonStreaming 读取上游流式响应，合并为非流式响应返回给客户端 Gemini 流式响应是增量的，需要累积所有 chunk 的内容
- 源码注释: handleGeminiStreamToNonStreaming 读取上游流式响应，合并为非流式响应返回给客户端 Gemini 流式响应是增量的，需要累积所有 chunk 的内容

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
返回值:
- `*antigravityStreamResult`
- `error`

### `func (s *AntigravityGatewayService) writeClaudeError(c *gin.Context, status int, errType, message string) error`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:3585)
- 作用: `AntigravityGatewayService` 的内部方法 `writeClaudeError`，用于处理该服务职责范围内的子流程。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `status` (`int`): 状态值，通常用于筛选、判断或更新。
- `errType` (`string`): 参数 `errType`，类型 `string`，具体语义需要结合调用上下文。
- `message` (`string`): 错误信息、提示语或日志文本。
返回值:
- `error`

### `func (s *AntigravityGatewayService) WriteMappedClaudeError(c *gin.Context, account *Account, upstreamStatus int, upstreamRequestID string, body []byte) error`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:3594)
- 作用: WriteMappedClaudeError 导出版本，供 handler 层使用（如 fallback 错误处理）
- 源码注释: WriteMappedClaudeError 导出版本，供 handler 层使用（如 fallback 错误处理）

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `upstreamStatus` (`int`): 参数 `upstreamStatus`，类型 `int`，具体语义需要结合调用上下文。
- `upstreamRequestID` (`string`): `upstreamRequestID` 对应的业务 ID。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `error`

### `func (s *AntigravityGatewayService) writeMappedClaudeError(c *gin.Context, account *Account, upstreamStatus int, upstreamRequestID string, body []byte) error`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:3598)
- 作用: `AntigravityGatewayService` 的内部方法 `writeMappedClaudeError`，用于处理该服务职责范围内的子流程。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `upstreamStatus` (`int`): 参数 `upstreamStatus`，类型 `int`，具体语义需要结合调用上下文。
- `upstreamRequestID` (`string`): `upstreamRequestID` 对应的业务 ID。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `error`

### `func (s *AntigravityGatewayService) writeGoogleError(c *gin.Context, status int, message string) error`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:3675)
- 作用: `AntigravityGatewayService` 的内部方法 `writeGoogleError`，用于处理该服务职责范围内的子流程。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `status` (`int`): 状态值，通常用于筛选、判断或更新。
- `message` (`string`): 错误信息、提示语或日志文本。
返回值:
- `error`

### `func (s *AntigravityGatewayService) handleClaudeStreamToNonStreaming(c *gin.Context, resp *http.Response, startTime time.Time, originalModel string) (*antigravityStreamResult, error)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:3702)
- 作用: handleClaudeStreamToNonStreaming 收集上游流式响应，转换为 Claude 非流式格式返回 用于处理客户端非流式请求但上游只支持流式的情况
- 源码注释: handleClaudeStreamToNonStreaming 收集上游流式响应，转换为 Claude 非流式格式返回 用于处理客户端非流式请求但上游只支持流式的情况

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
返回值:
- `*antigravityStreamResult`
- `error`

### `func (s *AntigravityGatewayService) handleClaudeStreamingResponse(c *gin.Context, resp *http.Response, startTime time.Time, originalModel string) (*antigravityStreamResult, error)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:3874)
- 作用: handleClaudeStreamingResponse 处理 Claude 流式响应（Gemini SSE → Claude SSE 转换）
- 源码注释: handleClaudeStreamingResponse 处理 Claude 流式响应（Gemini SSE → Claude SSE 转换）

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
- `originalModel` (`string`): 原始模型名称，通常用于保留显示或回写用途。
返回值:
- `*antigravityStreamResult`
- `error`

### `func (s *AntigravityGatewayService) extractImageSize(body []byte) string`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:4067)
- 作用: extractImageSize 从 Gemini 请求中提取 image_size 参数
- 源码注释: extractImageSize 从 Gemini 请求中提取 image_size 参数

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `string`

### `func (s *AntigravityGatewayService) ForwardUpstream(ctx context.Context, c *gin.Context, account *Account, body []byte) (*ForwardResult, error)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:4207)
- 作用: ForwardUpstream 使用 base_url + /v1/messages + 双 header 认证透传上游 Claude 请求
- 源码注释: ForwardUpstream 使用 base_url + /v1/messages + 双 header 认证透传上游 Claude 请求

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `*ForwardResult`
- `error`

### `func (s *AntigravityGatewayService) streamUpstreamResponse(c *gin.Context, resp *http.Response, startTime time.Time) *antigravityStreamResult`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:4337)
- 作用: streamUpstreamResponse 透传上游 SSE 流并提取 Claude usage
- 源码注释: streamUpstreamResponse 透传上游 SSE 流并提取 Claude usage

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `resp` (`*http.Response`): 响应对象、上游响应或待填充的输出结构。
- `startTime` (`time.Time`): 统计、查询或过滤的开始时间。
返回值:
- `*antigravityStreamResult`

### `func (s *AntigravityGatewayService) extractSSEUsage(line string, usage *ClaudeUsage)`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:4471)
- 作用: extractSSEUsage 从 SSE data 行中提取 Claude usage（用于流式透传场景）
- 源码注释: extractSSEUsage 从 SSE data 行中提取 Claude usage（用于流式透传场景）

参数:
- `line` (`string`): 参数 `line`，类型 `string`，具体语义需要结合调用上下文。
- `usage` (`*ClaudeUsage`): 参数 `usage`，类型 `*ClaudeUsage`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *AntigravityGatewayService) extractClaudeUsage(body []byte) *ClaudeUsage`

- 定义位置: [backend/internal/service/antigravity_gateway_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_gateway_service.go:4508)
- 作用: extractClaudeUsage 从非流式 Claude 响应提取 usage
- 源码注释: extractClaudeUsage 从非流式 Claude 响应提取 usage

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- `*ClaudeUsage`

### `func (s *AntigravityGatewayService) applyInternal500Penalty(ctx context.Context, prefix string, account *Account, count int64)`

- 定义位置: [backend/internal/service/antigravity_internal500_penalty.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_internal500_penalty.go:35)
- 作用: applyInternal500Penalty 根据连续 INTERNAL 500 轮次数应用渐进惩罚 count=1: temp_unschedulable 10 分钟 count=2: temp_unschedulable 10 小时 count>=3: SetError 永久禁用
- 源码注释: applyInternal500Penalty 根据连续 INTERNAL 500 轮次数应用渐进惩罚 count=1: temp_unschedulable 10 分钟 count=2: temp_unschedulable 10 小时 count>=3: SetError 永久禁用

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `prefix` (`string`): 参数 `prefix`，类型 `string`，具体语义需要结合调用上下文。
- `account` (`*Account`): 账号对象。
- `count` (`int64`): 参数 `count`，类型 `int64`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *AntigravityGatewayService) handleInternal500RetryExhausted(ctx context.Context, prefix string, account *Account)`

- 定义位置: [backend/internal/service/antigravity_internal500_penalty.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_internal500_penalty.go:71)
- 作用: handleInternal500RetryExhausted 处理 INTERNAL 500 重试耗尽：递增计数器并应用惩罚
- 源码注释: handleInternal500RetryExhausted 处理 INTERNAL 500 重试耗尽：递增计数器并应用惩罚

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `prefix` (`string`): 参数 `prefix`，类型 `string`，具体语义需要结合调用上下文。
- `account` (`*Account`): 账号对象。
返回值:
- 无返回值。

### `func (s *AntigravityGatewayService) resetInternal500Counter(ctx context.Context, prefix string, accountID int64)`

- 定义位置: [backend/internal/service/antigravity_internal500_penalty.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/antigravity_internal500_penalty.go:87)
- 作用: resetInternal500Counter 成功响应时清零 INTERNAL 500 计数器
- 源码注释: resetInternal500Counter 成功响应时清零 INTERNAL 500 计数器

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `prefix` (`string`): 参数 `prefix`，类型 `string`，具体语义需要结合调用上下文。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- 无返回值。

