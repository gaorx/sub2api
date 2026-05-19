# EmailQueueService

- 定义位置: [backend/internal/service/email_queue_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_queue_service.go:27)
- 作用: EmailQueueService 异步邮件队列服务
- 源码注释: EmailQueueService 异步邮件队列服务
- 方法数量: 6

## 相关构造/Provider 函数

### `func NewEmailQueueService(emailService *EmailService, workers int) *EmailQueueService`

- 定义位置: [backend/internal/service/email_queue_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_queue_service.go:36)
- 作用: NewEmailQueueService 创建邮件队列服务

参数:
- `emailService` (`*EmailService`): 参数 `emailService`，类型 `*EmailService`，具体语义需要结合调用上下文。
- `workers` (`int`): 参数 `workers`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*EmailQueueService`

### `func ProvideEmailQueueService(emailService *EmailService) *EmailQueueService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:39)
- 作用: ProvideEmailQueueService creates EmailQueueService with default worker count

参数:
- `emailService` (`*EmailService`): 参数 `emailService`，类型 `*EmailService`，具体语义需要结合调用上下文。
返回值:
- `*EmailQueueService`

## 方法清单

### `func (s *EmailQueueService) start()`

- 定义位置: [backend/internal/service/email_queue_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_queue_service.go:55)
- 作用: start 启动工作协程
- 源码注释: start 启动工作协程

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *EmailQueueService) worker(id int)`

- 定义位置: [backend/internal/service/email_queue_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_queue_service.go:64)
- 作用: worker 工作协程
- 源码注释: worker 工作协程

参数:
- `id` (`int`): 通用主键或业务 ID，类型为 `int`。
返回值:
- 无返回值。

### `func (s *EmailQueueService) processTask(workerID int, task EmailTask)`

- 定义位置: [backend/internal/service/email_queue_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_queue_service.go:79)
- 作用: processTask 处理任务
- 源码注释: processTask 处理任务

参数:
- `workerID` (`int`): `workerID` 对应的业务 ID。
- `task` (`EmailTask`): 参数 `task`，类型 `EmailTask`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *EmailQueueService) EnqueueVerifyCode(email, siteName string) error`

- 定义位置: [backend/internal/service/email_queue_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_queue_service.go:102)
- 作用: EnqueueVerifyCode 将验证码发送任务加入队列
- 源码注释: EnqueueVerifyCode 将验证码发送任务加入队列

参数:
- `email` (`string`): 邮箱地址。
- `siteName` (`string`): 参数 `siteName`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *EmailQueueService) EnqueuePasswordReset(email, siteName, resetURL string) error`

- 定义位置: [backend/internal/service/email_queue_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_queue_service.go:119)
- 作用: EnqueuePasswordReset 将密码重置邮件任务加入队列
- 源码注释: EnqueuePasswordReset 将密码重置邮件任务加入队列

参数:
- `email` (`string`): 邮箱地址。
- `siteName` (`string`): 参数 `siteName`，类型 `string`，具体语义需要结合调用上下文。
- `resetURL` (`string`): 参数 `resetURL`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *EmailQueueService) Stop()`

- 定义位置: [backend/internal/service/email_queue_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/email_queue_service.go:137)
- 作用: Stop 停止队列服务
- 源码注释: Stop 停止队列服务

参数:
- 无参数。
返回值:
- 无返回值。

