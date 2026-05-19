# PaymentResumeService

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:70)
- 作用: 处理 `Payment Resume` 相关业务逻辑的服务。
- 方法数量: 10

## 相关构造/Provider 函数

### `func NewPaymentResumeService(signingKey []byte, verifyFallbacks ...[]byte) *PaymentResumeService`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:80)
- 作用: 构造 `PaymentResumeService` 实例。

参数:
- `signingKey` (`[]byte`): 字节数据 `signingKey`，通常是原始报文、二进制内容或序列化结果。
- `verifyFallbacks` (`...[]byte`): 字节数据 `verifyFallbacks`，通常是原始报文、二进制内容或序列化结果。
返回值:
- `*PaymentResumeService`

## 方法清单

### `func (s *PaymentResumeService) isSigningConfigured() bool`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:105)
- 作用: `PaymentResumeService` 的内部方法 `isSigningConfigured`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `bool`

### `func (s *PaymentResumeService) ensureSigningKey() error`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:109)
- 作用: `PaymentResumeService` 的内部方法 `ensureSigningKey`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `error`

### `func (s *PaymentResumeService) CreateToken(claims ResumeTokenClaims) (string, error)`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:332)
- 作用: 创建 `Token` 相关数据或流程。

参数:
- `claims` (`ResumeTokenClaims`): 参数 `claims`，类型 `ResumeTokenClaims`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func (s *PaymentResumeService) ParseToken(token string) (*ResumeTokenClaims, error)`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:348)
- 作用: 解析 `Token` 输入并转换为内部表示。

参数:
- `token` (`string`): 访问令牌、临时令牌或通用 token。
返回值:
- `*ResumeTokenClaims`
- `error`

### `func (s *PaymentResumeService) CreateWeChatPaymentResumeToken(claims WeChatPaymentResumeClaims) (string, error)`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:365)
- 作用: 创建 `WeChatPaymentResumeToken` 相关数据或流程。

参数:
- `claims` (`WeChatPaymentResumeClaims`): 参数 `claims`，类型 `WeChatPaymentResumeClaims`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func (s *PaymentResumeService) ParseWeChatPaymentResumeToken(token string) (*WeChatPaymentResumeClaims, error)`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:392)
- 作用: 解析 `WeChatPaymentResumeToken` 输入并转换为内部表示。

参数:
- `token` (`string`): 访问令牌、临时令牌或通用 token。
返回值:
- `*WeChatPaymentResumeClaims`
- `error`

### `func (s *PaymentResumeService) createSignedToken(claims any) (string, error)`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:422)
- 作用: `PaymentResumeService` 的内部方法 `createSignedToken`，用于处理该服务职责范围内的子流程。

参数:
- `claims` (`any`): 参数 `claims`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- `string`
- `error`

### `func (s *PaymentResumeService) parseSignedToken(token string, dest any) error`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:431)
- 作用: `PaymentResumeService` 的内部方法 `parseSignedToken`，用于处理该服务职责范围内的子流程。

参数:
- `token` (`string`): 访问令牌、临时令牌或通用 token。
- `dest` (`any`): 参数 `dest`，类型 `any`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *PaymentResumeService) verifySignature(payload string, signature string) bool`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:446)
- 作用: `PaymentResumeService` 的内部方法 `verifySignature`，用于处理该服务职责范围内的子流程。

参数:
- `payload` (`string`): 参数 `payload`，类型 `string`，具体语义需要结合调用上下文。
- `signature` (`string`): 参数 `signature`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `bool`

### `func (s *PaymentResumeService) sign(payload string) string`

- 定义位置: [backend/internal/service/payment_resume_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/payment_resume_service.go:468)
- 作用: `PaymentResumeService` 的内部方法 `sign`，用于处理该服务职责范围内的子流程。

参数:
- `payload` (`string`): 参数 `payload`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

