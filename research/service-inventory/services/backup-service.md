# BackupService

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:107)
- 作用: BackupService 数据库备份恢复服务
- 源码注释: BackupService 数据库备份恢复服务
- 方法数量: 30

## 相关构造/Provider 函数

### `func NewBackupService(settingRepo SettingRepository, cfg *config.Config, encryptor SecretEncryptor, storeFactory BackupObjectStoreFactory, dumper DBDumper) *BackupService`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:134)
- 作用: 构造 `BackupService` 实例。

参数:
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `encryptor` (`SecretEncryptor`): 参数 `encryptor`，类型 `SecretEncryptor`，具体语义需要结合调用上下文。
- `storeFactory` (`BackupObjectStoreFactory`): 参数 `storeFactory`，类型 `BackupObjectStoreFactory`，具体语义需要结合调用上下文。
- `dumper` (`DBDumper`): 参数 `dumper`，类型 `DBDumper`，具体语义需要结合调用上下文。
返回值:
- `*BackupService`

### `func ProvideBackupService(settingRepo SettingRepository, cfg *config.Config, encryptor SecretEncryptor, storeFactory BackupObjectStoreFactory, dumper DBDumper) *BackupService`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:382)
- 作用: ProvideBackupService creates and starts BackupService

参数:
- `settingRepo` (`SettingRepository`): 参数 `settingRepo`，类型 `SettingRepository`，具体语义需要结合调用上下文。
- `cfg` (`*config.Config`): 配置对象，提供当前流程所需的运行参数。
- `encryptor` (`SecretEncryptor`): 参数 `encryptor`，类型 `SecretEncryptor`，具体语义需要结合调用上下文。
- `storeFactory` (`BackupObjectStoreFactory`): 参数 `storeFactory`，类型 `BackupObjectStoreFactory`，具体语义需要结合调用上下文。
- `dumper` (`DBDumper`): 参数 `dumper`，类型 `DBDumper`，具体语义需要结合调用上下文。
返回值:
- `*BackupService`

## 方法清单

### `func (s *BackupService) Start()`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:154)
- 作用: Start 启动定时备份调度器并清理孤立记录
- 源码注释: Start 启动定时备份调度器并清理孤立记录

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *BackupService) recoverStaleRecords()`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:177)
- 作用: recoverStaleRecords 启动时将孤立的 running 记录标记为 failed
- 源码注释: recoverStaleRecords 启动时将孤立的 running 记录标记为 failed

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *BackupService) Stop()`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:204)
- 作用: Stop 停止定时备份并等待活跃操作完成
- 源码注释: Stop 停止定时备份并等待活跃操作完成

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *BackupService) GetS3Config(ctx context.Context) (*BackupS3Config, error)`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:239)
- 作用: 获取 `S3Config` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*BackupS3Config`
- `error`

### `func (s *BackupService) UpdateS3Config(ctx context.Context, cfg BackupS3Config) (*BackupS3Config, error)`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:252)
- 作用: 更新 `S3Config` 相关状态或数据。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cfg` (`BackupS3Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*BackupS3Config`
- `error`

### `func (s *BackupService) TestS3Connection(ctx context.Context, cfg BackupS3Config) error`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:286)
- 作用: `BackupService` 的内部方法 `TestS3Connection`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cfg` (`BackupS3Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `error`

### `func (s *BackupService) GetSchedule(ctx context.Context) (*BackupScheduleConfig, error)`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:308)
- 作用: 获取 `Schedule` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*BackupScheduleConfig`
- `error`

### `func (s *BackupService) UpdateSchedule(ctx context.Context, cfg BackupScheduleConfig) (*BackupScheduleConfig, error)`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:320)
- 作用: 更新 `Schedule` 相关状态或数据。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cfg` (`BackupScheduleConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `*BackupScheduleConfig`
- `error`

### `func (s *BackupService) applyCronSchedule(cfg *BackupScheduleConfig) error`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:352)
- 作用: `BackupService` 的内部方法 `applyCronSchedule`，用于处理该服务职责范围内的子流程。

参数:
- `cfg` (`*BackupScheduleConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `error`

### `func (s *BackupService) removeCronSchedule()`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:377)
- 作用: `BackupService` 的内部方法 `removeCronSchedule`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *BackupService) runScheduledBackup()`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:387)
- 作用: `BackupService` 的内部方法 `runScheduledBackup`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *BackupService) CreateBackup(ctx context.Context, triggeredBy string, expireDays int) (*BackupRecord, error)`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:426)
- 作用: CreateBackup 创建全量数据库备份并上传到 S3（流式处理） expireDays: 备份过期天数，0=永不过期，默认14天
- 源码注释: CreateBackup 创建全量数据库备份并上传到 S3（流式处理） expireDays: 备份过期天数，0=永不过期，默认14天

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `triggeredBy` (`string`): 参数 `triggeredBy`，类型 `string`，具体语义需要结合调用上下文。
- `expireDays` (`int`): 参数 `expireDays`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*BackupRecord`
- `error`

### `func (s *BackupService) StartBackup(ctx context.Context, triggeredBy string, expireDays int) (*BackupRecord, error)`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:543)
- 作用: StartBackup 异步创建备份，立即返回 running 状态的记录
- 源码注释: StartBackup 异步创建备份，立即返回 running 状态的记录

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `triggeredBy` (`string`): 参数 `triggeredBy`，类型 `string`，具体语义需要结合调用上下文。
- `expireDays` (`int`): 参数 `expireDays`，类型 `int`，具体语义需要结合调用上下文。
返回值:
- `*BackupRecord`
- `error`

### `func (s *BackupService) executeBackup(record *BackupRecord, objectStore BackupObjectStore)`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:635)
- 作用: executeBackup 后台执行备份（独立于 HTTP context）
- 源码注释: executeBackup 后台执行备份（独立于 HTTP context）

参数:
- `record` (`*BackupRecord`): 参数 `record`，类型 `*BackupRecord`，具体语义需要结合调用上下文。
- `objectStore` (`BackupObjectStore`): 参数 `objectStore`，类型 `BackupObjectStore`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *BackupService) RestoreBackup(ctx context.Context, backupID string) error`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:711)
- 作用: RestoreBackup 从 S3 下载备份并流式恢复到数据库
- 源码注释: RestoreBackup 从 S3 下载备份并流式恢复到数据库

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `backupID` (`string`): `backupID` 对应的业务 ID。
返回值:
- `error`

### `func (s *BackupService) StartRestore(ctx context.Context, backupID string) (*BackupRecord, error)`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:765)
- 作用: StartRestore 异步恢复备份，立即返回
- 源码注释: StartRestore 异步恢复备份，立即返回

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `backupID` (`string`): `backupID` 对应的业务 ID。
返回值:
- `*BackupRecord`
- `error`

### `func (s *BackupService) executeRestore(record *BackupRecord, objectStore BackupObjectStore)`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:834)
- 作用: executeRestore 后台执行恢复
- 源码注释: executeRestore 后台执行恢复

参数:
- `record` (`*BackupRecord`): 参数 `record`，类型 `*BackupRecord`，具体语义需要结合调用上下文。
- `objectStore` (`BackupObjectStore`): 参数 `objectStore`，类型 `BackupObjectStore`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *BackupService) ListBackups(ctx context.Context) ([]BackupRecord, error)`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:872)
- 作用: 列出 `Backups` 相关结果集合。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]BackupRecord`
- `error`

### `func (s *BackupService) GetBackupRecord(ctx context.Context, backupID string) (*BackupRecord, error)`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:884)
- 作用: 获取 `BackupRecord` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `backupID` (`string`): `backupID` 对应的业务 ID。
返回值:
- `*BackupRecord`
- `error`

### `func (s *BackupService) DeleteBackup(ctx context.Context, backupID string) error`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:897)
- 作用: 删除 `Backup` 相关数据或缓存。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `backupID` (`string`): `backupID` 对应的业务 ID。
返回值:
- `error`

### `func (s *BackupService) GetBackupDownloadURL(ctx context.Context, backupID string) (string, error)`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:934)
- 作用: GetBackupDownloadURL 获取备份文件预签名下载 URL
- 源码注释: GetBackupDownloadURL 获取备份文件预签名下载 URL

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `backupID` (`string`): `backupID` 对应的业务 ID。
返回值:
- `string`
- `error`

### `func (s *BackupService) loadS3Config(ctx context.Context) (*BackupS3Config, error)`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:961)
- 作用: `BackupService` 的内部方法 `loadS3Config`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `*BackupS3Config`
- `error`

### `func (s *BackupService) getOrCreateStore(ctx context.Context, cfg *BackupS3Config) (BackupObjectStore, error)`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:983)
- 作用: `BackupService` 的内部方法 `getOrCreateStore`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cfg` (`*BackupS3Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `BackupObjectStore`
- `error`

### `func (s *BackupService) buildS3Key(cfg *BackupS3Config, fileName string) string`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:1004)
- 作用: `BackupService` 的内部方法 `buildS3Key`，用于处理该服务职责范围内的子流程。

参数:
- `cfg` (`*BackupS3Config`): 配置对象，提供当前流程所需的运行参数。
- `fileName` (`string`): 参数 `fileName`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `string`

### `func (s *BackupService) loadRecords(ctx context.Context) ([]BackupRecord, error)`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:1013)
- 作用: loadRecords 加载备份记录，区分"无数据"和"数据损坏"
- 源码注释: loadRecords 加载备份记录，区分"无数据"和"数据损坏"

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]BackupRecord`
- `error`

### `func (s *BackupService) loadRecordsLocked(ctx context.Context) ([]BackupRecord, error)`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:1020)
- 作用: loadRecordsLocked 在已持有 recordsMu 锁的情况下加载记录
- 源码注释: loadRecordsLocked 在已持有 recordsMu 锁的情况下加载记录

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]BackupRecord`
- `error`

### `func (s *BackupService) saveRecordsLocked(ctx context.Context, records []BackupRecord) error`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:1033)
- 作用: saveRecordsLocked 在已持有 recordsMu 锁的情况下保存记录
- 源码注释: saveRecordsLocked 在已持有 recordsMu 锁的情况下保存记录

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `records` (`[]BackupRecord`): 参数 `records`，类型 `[]BackupRecord`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *BackupService) saveRecord(ctx context.Context, record *BackupRecord) error`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:1042)
- 作用: saveRecord 保存单条记录（带互斥锁保护）
- 源码注释: saveRecord 保存单条记录（带互斥锁保护）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `record` (`*BackupRecord`): 参数 `record`，类型 `*BackupRecord`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *BackupService) cleanupOldBackups(ctx context.Context, schedule *BackupScheduleConfig) error`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:1069)
- 作用: `BackupService` 的内部方法 `cleanupOldBackups`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `schedule` (`*BackupScheduleConfig`): 参数 `schedule`，类型 `*BackupScheduleConfig`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *BackupService) deleteS3Object(ctx context.Context, key string) error`

- 定义位置: [backend/internal/service/backup_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/backup_service.go:1127)
- 作用: `BackupService` 的内部方法 `deleteS3Object`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `key` (`string`): 键名、缓存 key 或映射键。
返回值:
- `error`

