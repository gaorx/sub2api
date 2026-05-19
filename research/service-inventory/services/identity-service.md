# IdentityService

- 定义位置: [backend/internal/service/identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/identity_service.go:65)
- 作用: IdentityService 管理OAuth账号的请求身份指纹
- 源码注释: IdentityService 管理OAuth账号的请求身份指纹
- 方法数量: 5

## 相关构造/Provider 函数

### `func NewIdentityService(cache IdentityCache) *IdentityService`

- 定义位置: [backend/internal/service/identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/identity_service.go:70)
- 作用: NewIdentityService 创建新的IdentityService

参数:
- `cache` (`IdentityCache`): 参数 `cache`，类型 `IdentityCache`，具体语义需要结合调用上下文。
返回值:
- `*IdentityService`

## 方法清单

### `func (s *IdentityService) GetOrCreateFingerprint(ctx context.Context, accountID int64, headers http.Header) (*Fingerprint, error)`

- 定义位置: [backend/internal/service/identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/identity_service.go:77)
- 作用: GetOrCreateFingerprint 获取或创建账号的指纹 如果缓存存在，检测user-agent版本，新版本则更新 如果缓存不存在，生成随机ClientID并从请求头创建指纹，然后缓存
- 源码注释: GetOrCreateFingerprint 获取或创建账号的指纹 如果缓存存在，检测user-agent版本，新版本则更新 如果缓存不存在，生成随机ClientID并从请求头创建指纹，然后缓存

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
返回值:
- `*Fingerprint`
- `error`

### `func (s *IdentityService) createFingerprintFromHeaders(headers http.Header) *Fingerprint`

- 定义位置: [backend/internal/service/identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/identity_service.go:122)
- 作用: createFingerprintFromHeaders 从请求头创建指纹
- 源码注释: createFingerprintFromHeaders 从请求头创建指纹

参数:
- `headers` (`http.Header`): 参数 `headers`，类型 `http.Header`，具体语义需要结合调用上下文。
返回值:
- `*Fingerprint`

### `func (s *IdentityService) ApplyFingerprint(req *http.Request, fp *Fingerprint)`

- 定义位置: [backend/internal/service/identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/identity_service.go:178)
- 作用: ApplyFingerprint 将指纹应用到请求头（覆盖原有的x-stainless-*头） 使用 setHeaderRaw 保持原始大小写（如 X-Stainless-OS 而非 X-Stainless-Os）
- 源码注释: ApplyFingerprint 将指纹应用到请求头（覆盖原有的x-stainless-*头） 使用 setHeaderRaw 保持原始大小写（如 X-Stainless-OS 而非 X-Stainless-Os）

参数:
- `req` (`*http.Request`): 请求参数对象，聚合当前操作所需的输入字段。
- `fp` (`*Fingerprint`): 参数 `fp`，类型 `*Fingerprint`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *IdentityService) RewriteUserID(body []byte, accountID int64, accountUUID, cachedClientID, fingerprintUA string) ([]byte, error)`

- 定义位置: [backend/internal/service/identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/identity_service.go:215)
- 作用: RewriteUserID 重写body中的metadata.user_id 支持旧拼接格式和新 JSON 格式的 user_id 解析， 根据 fingerprintUA 版本选择输出格式。 重要：此函数使用 json.RawMessage 保留其他字段的原始字节， 避免重新序列化导致 thinking 块等内容被修改。
- 源码注释: RewriteUserID 重写body中的metadata.user_id 支持旧拼接格式和新 JSON 格式的 user_id 解析， 根据 fingerprintUA 版本选择输出格式。 重要：此函数使用 json.RawMessage 保留其他字段的原始字节， 避免重新序列化导致 thinking 块等内容被修改。

参数:
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `accountID` (`int64`): 目标账号 ID。
- `accountUUID` (`string`): `accountUUID` 对应的业务 ID。
- `cachedClientID` (`string`): `cachedClientID` 对应的业务 ID。
- `fingerprintUA` (`string`): 参数 `fingerprintUA`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `error`

### `func (s *IdentityService) RewriteUserIDWithMasking(ctx context.Context, body []byte, account *Account, accountUUID, cachedClientID, fingerprintUA string) ([]byte, error)`

- 定义位置: [backend/internal/service/identity_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/identity_service.go:269)
- 作用: RewriteUserIDWithMasking 重写body中的metadata.user_id，支持会话ID伪装 如果账号启用了会话ID伪装（session_id_masking_enabled）， 则在完成常规重写后，将 session 部分替换为固定的伪装ID（15分钟内保持不变） 重要：此函数使用 json.RawMessage 保留其他字段的原始字节， 避免重新序列化导致 thinking 块等内容被修改。
- 源码注释: RewriteUserIDWithMasking 重写body中的metadata.user_id，支持会话ID伪装 如果账号启用了会话ID伪装（session_id_masking_enabled）， 则在完成常规重写后，将 session 部分替换为固定的伪装ID（15分钟内保持不变） 重要：此函数使用 json.RawMessage 保留其他字段的原始字节， 避免重新序列化导致 thinking 块等内容被修改。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `body` (`[]byte`): 原始请求体或响应体字节内容。
- `account` (`*Account`): 账号对象。
- `accountUUID` (`string`): `accountUUID` 对应的业务 ID。
- `cachedClientID` (`string`): `cachedClientID` 对应的业务 ID。
- `fingerprintUA` (`string`): 参数 `fingerprintUA`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]byte`
- `error`

