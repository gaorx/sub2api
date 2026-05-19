# UserMessageQueueService

- 定义位置: [backend/internal/service/user_msg_queue_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_msg_queue_service.go:41)
- 作用: UserMessageQueueService 用户消息串行队列服务 对真实用户消息实施账号级串行化 + RPM 自适应延迟
- 源码注释: UserMessageQueueService 用户消息串行队列服务 对真实用户消息实施账号级串行化 + RPM 自适应延迟
- 方法数量: 6

## 相关构造/Provider 函数

### `func NewUserMessageQueueService(cache UserMsgQueueCache, rpmCache RPMCache, cfg *config.UserMessageQueueConfig) *UserMessageQueueService`

- 定义位置: [backend/internal/service/user_msg_queue_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_msg_queue_service.go:50)
- 作用: NewUserMessageQueueService 创建用户消息串行队列服务

参数:
- `cache` (`UserMsgQueueCache`): 参数 `cache`，类型 `UserMsgQueueCache`，具体语义需要结合调用上下文。
- `rpmCache` (`RPMCache`): 参数 `rpmCache`，类型 `RPMCache`，具体语义需要结合调用上下文。
- `cfg` (`*config.UserMessageQueueConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*UserMessageQueueService`

### `func ProvideUserMessageQueueService(cache UserMsgQueueCache, rpmCache RPMCache, cfg *config.Config) *UserMessageQueueService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:190)
- 作用: ProvideUserMessageQueueService 创建用户消息串行队列服务并启动清理 worker

参数:
- `cache` (`UserMsgQueueCache`): 参数 `cache`，类型 `UserMsgQueueCache`，具体语义需要结合调用上下文。
- `rpmCache` (`RPMCache`): 参数 `rpmCache`，类型 `RPMCache`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*UserMessageQueueService`

## 方法清单

### `func (s *UserMessageQueueService) TryAcquire(ctx context.Context, accountID int64) (*QueueLockResult, error)`

- 定义位置: [backend/internal/service/user_msg_queue_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_msg_queue_service.go:105)
- 作用: TryAcquire 尝试立即获取串行锁
- 源码注释: TryAcquire 尝试立即获取串行锁

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
返回值:
- `*QueueLockResult`
- `error`

### `func (s *UserMessageQueueService) Release(ctx context.Context, accountID int64, requestID string) error`

- 定义位置: [backend/internal/service/user_msg_queue_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_msg_queue_service.go:129)
- 作用: Release 释放串行锁
- 源码注释: Release 释放串行锁

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
- `requestID` (`string`): 请求唯一标识。
返回值:
- `error`

### `func (s *UserMessageQueueService) EnforceDelay(ctx context.Context, accountID int64, baseRPM int) error`

- 定义位置: [backend/internal/service/user_msg_queue_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_msg_queue_service.go:146)
- 作用: EnforceDelay 根据 RPM 负载执行自适应延迟 使用 Redis TIME 确保与 releaseLockScript 记录的时间源一致
- 源码注释: EnforceDelay 根据 RPM 负载执行自适应延迟 使用 Redis TIME 确保与 releaseLockScript 记录的时间源一致

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
- `baseRPM` (`int`): 参数 `baseRPM`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *UserMessageQueueService) CalculateRPMAwareDelay(ctx context.Context, accountID int64, baseRPM int) time.Duration`

- 定义位置: [backend/internal/service/user_msg_queue_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_msg_queue_service.go:200)
- 作用: CalculateRPMAwareDelay 根据当前 RPM 负载计算自适应延迟 ratio = currentRPM / baseRPM ratio < 0.5  → MinDelay 0.5 ≤ ratio < 0.8 → 线性插值 MinDelay..MaxDelay ratio ≥ 0.8 → MaxDelay 返回值包含 ±15% 随机抖动（anti-detection + 避免惊群效应）
- 源码注释: CalculateRPMAwareDelay 根据当前 RPM 负载计算自适应延迟 ratio = currentRPM / baseRPM ratio < 0.5  → MinDelay 0.5 ≤ ratio < 0.8 → 线性插值 MinDelay..MaxDelay ratio ≥ 0.8 → MaxDelay 返回值包含 ±15% 随机抖动（anti-detection + 避免惊群效应）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `accountID` (`int64`): 目标账号 ID。
- `baseRPM` (`int`): 参数 `baseRPM`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `time.Duration`

### `func (s *UserMessageQueueService) StartCleanupWorker(interval time.Duration)`

- 定义位置: [backend/internal/service/user_msg_queue_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_msg_queue_service.go:245)
- 作用: StartCleanupWorker 启动孤儿锁清理 worker 定期 SCAN umq:*:lock 并清理 PTTL == -1 的异常锁（PTTL 检查在 cache.ScanLockKeys 内完成）
- 源码注释: StartCleanupWorker 启动孤儿锁清理 worker 定期 SCAN umq:*:lock 并清理 PTTL == -1 的异常锁（PTTL 检查在 cache.ScanLockKeys 内完成）

参数:
- `interval` (`time.Duration`): 参数 `interval`，类型 `time.Duration`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *UserMessageQueueService) Stop()`

- 定义位置: [backend/internal/service/user_msg_queue_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/user_msg_queue_service.go:291)
- 作用: Stop 停止后台 cleanup worker
- 源码注释: Stop 停止后台 cleanup worker

参数:
- 无参数。
返回值:
- 无返回值。

