# AccountTestService

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:65)
- 作用: AccountTestService handles account testing operations
- 源码注释: AccountTestService handles account testing operations
- 方法数量: 24

## 相关构造/Provider 函数

### `func NewAccountTestService(accountRepo AccountRepository, geminiTokenProvider *GeminiTokenProvider, claudeTokenProvider *ClaudeTokenProvider, antigravityGatewayService *AntigravityGatewayService, httpUpstream HTTPUpstream, cfg *config.Config, tlsFPProfileService *TLSFingerprintProfileService) *AccountTestService`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:76)
- 作用: NewAccountTestService creates a new AccountTestService

参数:
- `accountRepo` (`AccountRepository`): 参数 `accountRepo`，类型 `AccountRepository`，具体语义需要结合调用上下文。
- `geminiTokenProvider` (`*GeminiTokenProvider`): 参数 `geminiTokenProvider`，类型 `*GeminiTokenProvider`，具体语义需要结合调用上下文。
- `claudeTokenProvider` (`*ClaudeTokenProvider`): 参数 `claudeTokenProvider`，类型 `*ClaudeTokenProvider`，具体语义需要结合调用上下文。
- `antigravityGatewayService` (`*AntigravityGatewayService`): 参数 `antigravityGatewayService`，类型 `*AntigravityGatewayService`，具体语义需要结合调用上下文。
- `httpUpstream` (`HTTPUpstream`): 参数 `httpUpstream`，类型 `HTTPUpstream`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `tlsFPProfileService` (`*TLSFingerprintProfileService`): 参数 `tlsFPProfileService`，类型 `*TLSFingerprintProfileService`，具体语义需要结合调用上下文。
返回值:
- `*AccountTestService`

## 方法清单

### `func (s *AccountTestService) validateUpstreamBaseURL(raw string) (string, error)`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:96)
- 作用: `AccountTestService` 的内部方法 `validateUpstreamBaseURL`，用于处理该服务职责范围内的子流程。

参数:
- `raw` (`string`): 未经处理的原始输入字符串或字节数据。
返回值:
- `string`
- `error`

### `func (s *AccountTestService) TestAccountConnection(c *gin.Context, accountID int64, modelID string, prompt string, mode string) error`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:173)
- 作用: TestAccountConnection tests an account's connection by sending a test request All account types use full Claude Code client characteristics, only auth header differs modelID is optional - if empty, defaults to claude.DefaultTestModel mode is optional - "compact" routes OpenAI accounts to the /responses/compact probe path
- 源码注释: TestAccountConnection tests an account's connection by sending a test request All account types use full Claude Code client characteristics, only auth header differs modelID is optional - if empty, defaults to claude.DefaultTestModel mode is optional - "compact" routes OpenAI accounts to the /responses/compact probe path

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `accountID` (`int64`): 目标账号 ID。
- `modelID` (`string`): `modelID` 对应的业务 ID。
- `prompt` (`string`): 参数 `prompt`，类型 `string`，具体语义需要结合调用上下文。
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AccountTestService) testClaudeAccountConnection(c *gin.Context, account *Account, modelID string) error`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:199)
- 作用: testClaudeAccountConnection tests an Anthropic Claude account's connection
- 源码注释: testClaudeAccountConnection tests an Anthropic Claude account's connection

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `modelID` (`string`): `modelID` 对应的业务 ID。
返回值:
- `error`

### `func (s *AccountTestService) testClaudeVertexServiceAccountConnection(c *gin.Context, ctx context.Context, account *Account, testModelID string) error`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:323)
- 作用: `AccountTestService` 的内部方法 `testClaudeVertexServiceAccountConnection`，用于处理该服务职责范围内的子流程。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `testModelID` (`string`): `testModelID` 对应的业务 ID。
返回值:
- `error`

### `func (s *AccountTestService) testBedrockAccountConnection(c *gin.Context, ctx context.Context, account *Account, testModelID string) error`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:392)
- 作用: testBedrockAccountConnection tests a Bedrock (SigV4 or API Key) account using non-streaming invoke
- 源码注释: testBedrockAccountConnection tests a Bedrock (SigV4 or API Key) account using non-streaming invoke

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `testModelID` (`string`): `testModelID` 对应的业务 ID。
返回值:
- `error`

### `func (s *AccountTestService) testOpenAIAccountConnection(c *gin.Context, account *Account, modelID string, prompt string, mode string) error`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:495)
- 作用: testOpenAIAccountConnection tests an OpenAI account's connection
- 源码注释: testOpenAIAccountConnection tests an OpenAI account's connection

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `modelID` (`string`): `modelID` 对应的业务 ID。
- `prompt` (`string`): 参数 `prompt`，类型 `string`，具体语义需要结合调用上下文。
- `mode` (`string`): 参数 `mode`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AccountTestService) testOpenAICompactConnection(c *gin.Context, account *Account, testModelID string) error`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:642)
- 作用: testOpenAICompactConnection probes /responses/compact and persists the resulting capability state on the account.
- 源码注释: testOpenAICompactConnection probes /responses/compact and persists the resulting capability state on the account.

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `testModelID` (`string`): `testModelID` 对应的业务 ID。
返回值:
- `error`

### `func (s *AccountTestService) reconcileOpenAI429State(ctx context.Context, account *Account, headers http.Header, body []byte)`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:755)
- 作用: `AccountTestService` 的内部方法 `reconcileOpenAI429State`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
返回值:
- 无返回值。

### `func (s *AccountTestService) testGeminiAccountConnection(c *gin.Context, account *Account, modelID string, prompt string) error`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:791)
- 作用: testGeminiAccountConnection tests a Gemini account's connection
- 源码注释: testGeminiAccountConnection tests a Gemini account's connection

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `modelID` (`string`): `modelID` 对应的业务 ID。
- `prompt` (`string`): 参数 `prompt`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AccountTestService) routeAntigravityTest(c *gin.Context, account *Account, modelID string, prompt string) error`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:865)
- 作用: routeAntigravityTest 路由 Antigravity 账号的测试请求。 APIKey 类型走原生协议（与 gateway_handler 路由一致），OAuth/Upstream 走 CRS 中转。
- 源码注释: routeAntigravityTest 路由 Antigravity 账号的测试请求。 APIKey 类型走原生协议（与 gateway_handler 路由一致），OAuth/Upstream 走 CRS 中转。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `modelID` (`string`): `modelID` 对应的业务 ID。
- `prompt` (`string`): 参数 `prompt`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AccountTestService) testAntigravityAccountConnection(c *gin.Context, account *Account, modelID string) error`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:877)
- 作用: testAntigravityAccountConnection tests an Antigravity account's connection 支持 Claude 和 Gemini 两种协议，使用非流式请求
- 源码注释: testAntigravityAccountConnection tests an Antigravity account's connection 支持 Claude 和 Gemini 两种协议，使用非流式请求

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `account` (`*Account`): 账号对象。
- `modelID` (`string`): `modelID` 对应的业务 ID。
返回值:
- `error`

### `func (s *AccountTestService) buildGeminiAPIKeyRequest(ctx context.Context, account *Account, modelID string, payload []byte) (*http.Request, error)`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:916)
- 作用: buildGeminiAPIKeyRequest builds request for Gemini API Key accounts
- 源码注释: buildGeminiAPIKeyRequest builds request for Gemini API Key accounts

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `modelID` (`string`): `modelID` 对应的业务 ID。
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `*http.Request`
- `error`

### `func (s *AccountTestService) buildGeminiOAuthRequest(ctx context.Context, account *Account, modelID string, payload []byte) (*http.Request, error)`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:947)
- 作用: buildGeminiOAuthRequest builds request for Gemini OAuth accounts
- 源码注释: buildGeminiOAuthRequest builds request for Gemini OAuth accounts

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `modelID` (`string`): `modelID` 对应的业务 ID。
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `*http.Request`
- `error`

### `func (s *AccountTestService) buildGeminiServiceAccountRequest(ctx context.Context, account *Account, modelID string, payload []byte) (*http.Request, error)`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:984)
- 作用: `AccountTestService` 的内部方法 `buildGeminiServiceAccountRequest`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `modelID` (`string`): `modelID` 对应的业务 ID。
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `*http.Request`
- `error`

### `func (s *AccountTestService) buildCodeAssistRequest(ctx context.Context, accessToken, projectID, modelID string, payload []byte) (*http.Request, error)`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:1006)
- 作用: buildCodeAssistRequest builds request for Google Code Assist API (used by Gemini CLI and Antigravity)
- 源码注释: buildCodeAssistRequest builds request for Google Code Assist API (used by Gemini CLI and Antigravity)

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accessToken` (`string`): 上游访问令牌。
- `projectID` (`string`): `projectID` 对应的业务 ID。
- `modelID` (`string`): `modelID` 对应的业务 ID。
- `payload` (`[]byte`): 字节数据 `payload`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `*http.Request`
- `error`

### `func (s *AccountTestService) processGeminiStream(c *gin.Context, body io.Reader) error`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:1091)
- 作用: processGeminiStream processes SSE stream from Gemini API
- 源码注释: processGeminiStream processes SSE stream from Gemini API

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `body` (`io.Reader`): 原始请求体或响应体字节内容。
返回值:
- `error`

### `func (s *AccountTestService) processClaudeStream(c *gin.Context, body io.Reader) error`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:1201)
- 作用: processClaudeStream processes the SSE stream from Claude API
- 源码注释: processClaudeStream processes the SSE stream from Claude API

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `body` (`io.Reader`): 原始请求体或响应体字节内容。
返回值:
- `error`

### `func (s *AccountTestService) processOpenAIStream(c *gin.Context, body io.Reader) error`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:1255)
- 作用: processOpenAIStream processes the SSE stream from OpenAI Responses API
- 源码注释: processOpenAIStream processes the SSE stream from OpenAI Responses API

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `body` (`io.Reader`): 原始请求体或响应体字节内容。
返回值:
- `error`

### `func (s *AccountTestService) testOpenAIImageAPIKey(c *gin.Context, ctx context.Context, account *Account, modelID, prompt string) error`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:1325)
- 作用: testOpenAIImageAPIKey tests OpenAI image generation using an API Key account.
- 源码注释: testOpenAIImageAPIKey tests OpenAI image generation using an API Key account.

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `modelID` (`string`): `modelID` 对应的业务 ID。
- `prompt` (`string`): 参数 `prompt`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AccountTestService) testOpenAIImageOAuth(c *gin.Context, ctx context.Context, account *Account, modelID, prompt string) error`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:1418)
- 作用: testOpenAIImageOAuth tests OpenAI image generation using an OAuth account via Codex /responses API.
- 源码注释: testOpenAIImageOAuth tests OpenAI image generation using an OAuth account via Codex /responses API.

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `account` (`*Account`): 账号对象。
- `modelID` (`string`): `modelID` 对应的业务 ID。
- `prompt` (`string`): 参数 `prompt`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AccountTestService) sendEvent(c *gin.Context, event TestEvent)`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:1516)
- 作用: `AccountTestService` 的内部方法 `sendEvent`，用于处理该服务职责范围内的子流程。

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `event` (`TestEvent`): 参数 `event`，类型 `TestEvent`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *AccountTestService) sendErrorAndEnd(c *gin.Context, errorMsg string) error`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:1526)
- 作用: sendErrorAndEnd sends an error event and ends the stream
- 源码注释: sendErrorAndEnd sends an error event and ends the stream

参数:
- `c` (`*gin.Context`): Gin 请求上下文，封装了当前 HTTP 请求、响应写入器和上下文数据。
- `errorMsg` (`string`): 参数 `errorMsg`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *AccountTestService) RunTestBackground(ctx context.Context, accountID int64, modelID string) (*ScheduledTestResult, error)`

- 定义位置: [backend/internal/service/account_test_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account_test_service.go:1534)
- 作用: RunTestBackground executes an account test in-memory (no real HTTP client), capturing SSE output via httptest.NewRecorder, then parses the result.
- 源码注释: RunTestBackground executes an account test in-memory (no real HTTP client), capturing SSE output via httptest.NewRecorder, then parses the result.

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
- `modelID` (`string`): `modelID` 对应的业务 ID。
返回值:
- `*ScheduledTestResult`
- `error`

### `func (s *AccountTestService) ProbeOpenAIAPIKeyResponsesSupport(ctx context.Context, accountID int64)`

- 定义位置: [backend/internal/service/openai_apikey_responses_probe.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/openai_apikey_responses_probe.go:62)
- 作用: ProbeOpenAIAPIKeyResponsesSupport 探测 OpenAI APIKey 账号上游是否支持 /v1/responses 端点，并将结果持久化到 accounts.extra.openai_responses_supported。 调用时机：账号创建/更新后，且仅当 platform=openai && type=apikey 时。 探测策略（参见包文档 internal/pkg/openai_compat）： - 上游 404 / 405 → 不支持，写 false - 上游 2xx / 其他 4xx（401/422/400 等）/ 5xx → 支持，写 true - 网络层失败（连接错误、超时）→ 不写标记，保持 unknown （后续请求仍按"现状即证据"默认走 Responses） 该方法是幂等的：重复调用会以最新探测结果覆盖标记。 关于失败处理：探测本身的失败不应阻塞账号创建——账号能创建/更新成功就够了， 探测结果只影响后续路由优化。所有错误都仅记录日志，不向调用方传播。
- 源码注释: ProbeOpenAIAPIKeyResponsesSupport 探测 OpenAI APIKey 账号上游是否支持 /v1/responses 端点，并将结果持久化到 accounts.extra.openai_responses_supported。 调用时机：账号创建/更新后，且仅当 platform=openai && type=apikey 时。 探测策略（参见包文档 internal/pkg/openai_compat）： - 上游 404 / 405 → 不支持，写 false - 上游 2xx / 其他 4xx（401/422/400 等）/ 5xx → 支持，写 true - 网络层失败（连接错误、超时）→ 不写标记，保持 unknown （后续请求仍按"现状即证据"默认走 Responses） 该方法是幂等的：重复调用会以最新探测结果覆盖标记。 关于失败处理：探测本身的失败不应阻塞账号创建——账号能创建/更新成功就够了， 探测结果只影响后续路由优化。所有错误都仅记录日志，不向调用方传播。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- 无返回值。

