# EmailService

- 定义位置: [backend/internal/service/email_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_service.go:96)
- 作用: EmailService 邮件服务
- 源码注释: EmailService 邮件服务
- 方法数量: 16

## 相关构造/Provider 函数

### `func NewEmailService(settingRepo SettingRepository, cache EmailCache) *EmailService`

- 定义位置: [backend/internal/service/email_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_service.go:102)
- 作用: NewEmailService 创建邮件服务实例

参数:
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `cache` (`EmailCache`): 参数 `cache`，类型 `EmailCache`，具体语义需要结合调用上下文。
返回值:
- `*EmailService`

## 方法清单

### `func (s *EmailService) GetSMTPConfig(ctx context.Context) (*SMTPConfig, error)`

- 定义位置: [backend/internal/service/email_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_service.go:110)
- 作用: GetSMTPConfig 从数据库获取SMTP配置
- 源码注释: GetSMTPConfig 从数据库获取SMTP配置

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*SMTPConfig`
- `error`

### `func (s *EmailService) SendEmail(ctx context.Context, to, subject, body string) error`

- 定义位置: [backend/internal/service/email_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_service.go:152)
- 作用: SendEmail 发送邮件（使用数据库中保存的配置）
- 源码注释: SendEmail 发送邮件（使用数据库中保存的配置）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `to` (`string`): 参数 `to`，类型 `string`，具体语义需要结合调用上下文。
- `subject` (`string`): 参数 `subject`，类型 `string`，具体语义需要结合调用上下文。
- `body` (`string`): 原始请求体或响应体字节内容。
返回值:
- `error`

### `func (s *EmailService) SendEmailWithConfig(config *SMTPConfig, to, subject, body string) error`

- 定义位置: [backend/internal/service/email_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_service.go:164)
- 作用: SendEmailWithConfig 使用指定配置发送邮件
- 源码注释: SendEmailWithConfig 使用指定配置发送邮件

参数:
- `config` (`*SMTPConfig`): 参数 `config`，类型 `*SMTPConfig`，具体语义需要结合调用上下文。
- `to` (`string`): 参数 `to`，类型 `string`，具体语义需要结合调用上下文。
- `subject` (`string`): 参数 `subject`，类型 `string`，具体语义需要结合调用上下文。
- `body` (`string`): 原始请求体或响应体字节内容。
返回值:
- `error`

### `func (s *EmailService) sendMailPlain(addr string, auth smtp.Auth, from, to string, msg []byte, host string) error`

- 定义位置: [backend/internal/service/email_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_service.go:188)
- 作用: sendMailPlain sends mail without TLS using a dialer with timeout.
- 源码注释: sendMailPlain sends mail without TLS using a dialer with timeout.

参数:
- `addr` (`string`): 参数 `addr`，类型 `string`，具体语义需要结合调用上下文。
- `auth` (`smtp.Auth`): 参数 `auth`，类型 `smtp.Auth`，具体语义需要结合调用上下文。
- `from` (`string`): 参数 `from`，类型 `string`，具体语义需要结合调用上下文。
- `to` (`string`): 参数 `to`，类型 `string`，具体语义需要结合调用上下文。
- `msg` (`[]byte`): 字节数据 `msg`，通常是原始报文、二进制内容或序列化结果。
- `host` (`string`): 参数 `host`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *EmailService) sendMailTLS(addr string, auth smtp.Auth, from, to string, msg []byte, host string) error`

- 定义位置: [backend/internal/service/email_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_service.go:235)
- 作用: sendMailTLS 使用TLS发送邮件
- 源码注释: sendMailTLS 使用TLS发送邮件

参数:
- `addr` (`string`): 参数 `addr`，类型 `string`，具体语义需要结合调用上下文。
- `auth` (`smtp.Auth`): 参数 `auth`，类型 `smtp.Auth`，具体语义需要结合调用上下文。
- `from` (`string`): 参数 `from`，类型 `string`，具体语义需要结合调用上下文。
- `to` (`string`): 参数 `to`，类型 `string`，具体语义需要结合调用上下文。
- `msg` (`[]byte`): 字节数据 `msg`，通常是原始报文、二进制内容或序列化结果。
- `host` (`string`): 参数 `host`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *EmailService) GenerateVerifyCode() (string, error)`

- 定义位置: [backend/internal/service/email_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_service.go:290)
- 作用: GenerateVerifyCode 生成6位数字验证码
- 源码注释: GenerateVerifyCode 生成6位数字验证码

参数:
- 无参数。
返回值:
- `string`
- `error`

### `func (s *EmailService) SendVerifyCode(ctx context.Context, email, siteName string) error`

- 定义位置: [backend/internal/service/email_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_service.go:304)
- 作用: SendVerifyCode 发送验证码邮件
- 源码注释: SendVerifyCode 发送验证码邮件

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `email` (`string`): 邮箱地址。
- `siteName` (`string`): 参数 `siteName`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *EmailService) VerifyCode(ctx context.Context, email, code string) error`

- 定义位置: [backend/internal/service/email_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_service.go:343)
- 作用: VerifyCode 验证验证码
- 源码注释: VerifyCode 验证验证码

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `email` (`string`): 邮箱地址。
- `code` (`string`): 验证码、授权码、兑换码或其他短码。
返回值:
- `error`

### `func (s *EmailService) buildVerifyCodeEmailBody(code, siteName string) string`

- 定义位置: [backend/internal/service/email_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_service.go:378)
- 作用: buildVerifyCodeEmailBody 构建验证码邮件HTML内容
- 源码注释: buildVerifyCodeEmailBody 构建验证码邮件HTML内容

参数:
- `code` (`string`): 验证码、授权码、兑换码或其他短码。
- `siteName` (`string`): 参数 `siteName`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (s *EmailService) TestSMTPConnectionWithConfig(config *SMTPConfig) error`

- 定义位置: [backend/internal/service/email_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_service.go:418)
- 作用: TestSMTPConnectionWithConfig 使用指定配置测试SMTP连接
- 源码注释: TestSMTPConnectionWithConfig 使用指定配置测试SMTP连接

参数:
- `config` (`*SMTPConfig`): 参数 `config`，类型 `*SMTPConfig`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *EmailService) GeneratePasswordResetToken() (string, error)`

- 定义位置: [backend/internal/service/email_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_service.go:463)
- 作用: GeneratePasswordResetToken generates a secure 32-byte random token (64 hex characters)
- 源码注释: GeneratePasswordResetToken generates a secure 32-byte random token (64 hex characters)

参数:
- 无参数。
返回值:
- `string`
- `error`

### `func (s *EmailService) SendPasswordResetEmail(ctx context.Context, email, siteName, resetURL string) error`

- 定义位置: [backend/internal/service/email_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_service.go:472)
- 作用: SendPasswordResetEmail sends a password reset email with a reset link
- 源码注释: SendPasswordResetEmail sends a password reset email with a reset link

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `email` (`string`): 邮箱地址。
- `siteName` (`string`): 参数 `siteName`，类型 `string`，具体语义需要结合调用上下文。
- `resetURL` (`string`): 参数 `resetURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *EmailService) SendPasswordResetEmailWithCooldown(ctx context.Context, email, siteName, resetURL string) error`

- 定义位置: [backend/internal/service/email_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_service.go:519)
- 作用: SendPasswordResetEmailWithCooldown sends password reset email with cooldown check (called by queue worker) This method wraps SendPasswordResetEmail with email cooldown to prevent email bombing
- 源码注释: SendPasswordResetEmailWithCooldown sends password reset email with cooldown check (called by queue worker) This method wraps SendPasswordResetEmail with email cooldown to prevent email bombing

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `email` (`string`): 邮箱地址。
- `siteName` (`string`): 参数 `siteName`，类型 `string`，具体语义需要结合调用上下文。
- `resetURL` (`string`): 参数 `resetURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *EmailService) VerifyPasswordResetToken(ctx context.Context, email, token string) error`

- 定义位置: [backend/internal/service/email_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_service.go:540)
- 作用: VerifyPasswordResetToken verifies the password reset token without consuming it
- 源码注释: VerifyPasswordResetToken verifies the password reset token without consuming it

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `email` (`string`): 邮箱地址。
- `token` (`string`): 访问令牌、临时令牌或通用 token。
返回值:
- `error`

### `func (s *EmailService) ConsumePasswordResetToken(ctx context.Context, email, token string) error`

- 定义位置: [backend/internal/service/email_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_service.go:555)
- 作用: ConsumePasswordResetToken verifies and deletes the token (one-time use)
- 源码注释: ConsumePasswordResetToken verifies and deletes the token (one-time use)

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `email` (`string`): 邮箱地址。
- `token` (`string`): 访问令牌、临时令牌或通用 token。
返回值:
- `error`

### `func (s *EmailService) buildPasswordResetEmailBody(resetURL, siteName string) string`

- 定义位置: [backend/internal/service/email_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_service.go:569)
- 作用: buildPasswordResetEmailBody builds the HTML content for password reset email
- 源码注释: buildPasswordResetEmailBody builds the HTML content for password reset email

参数:
- `resetURL` (`string`): 参数 `resetURL`，类型 `string`，具体语义需要结合调用上下文。
- `siteName` (`string`): 参数 `siteName`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

