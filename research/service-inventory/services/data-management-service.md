# DataManagementService

- 定义位置: [backend/internal/service/data_management_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/data_management_service.go:57)
- 作用: 处理 `Data Management` 相关业务逻辑的服务。
- 方法数量: 20

## 相关构造/Provider 函数

### `func NewDataManagementService() *DataManagementService`

- 定义位置: [backend/internal/service/data_management_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/data_management_service.go:61)
- 作用: 构造 `DataManagementService` 实例。

参数:
- 无参数。
返回值:
- `*DataManagementService`

## 方法清单

### `func (s *DataManagementService) GetConfig(ctx context.Context) (DataManagementConfig, error)`

- 定义位置: [backend/internal/service/data_management_grpc.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/data_management_grpc.go:170)
- 作用: 获取 `Config` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `DataManagementConfig`
- `error`

### `func (s *DataManagementService) UpdateConfig(ctx context.Context, cfg DataManagementConfig) (DataManagementConfig, error)`

- 定义位置: [backend/internal/service/data_management_grpc.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/data_management_grpc.go:175)
- 作用: 更新 `Config` 相关状态或数据。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cfg` (`DataManagementConfig`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `DataManagementConfig`
- `error`

### `func (s *DataManagementService) ListSourceProfiles(ctx context.Context, sourceType string) ([]DataManagementSourceProfile, error)`

- 定义位置: [backend/internal/service/data_management_grpc.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/data_management_grpc.go:180)
- 作用: 列出 `SourceProfiles` 相关结果集合。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `sourceType` (`string`): 参数 `sourceType`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]DataManagementSourceProfile`
- `error`

### `func (s *DataManagementService) CreateSourceProfile(ctx context.Context, input DataManagementCreateSourceProfileInput) (DataManagementSourceProfile, error)`

- 定义位置: [backend/internal/service/data_management_grpc.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/data_management_grpc.go:185)
- 作用: 创建 `SourceProfile` 相关数据或流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`DataManagementCreateSourceProfileInput`): 参数 `input`，类型 `DataManagementCreateSourceProfileInput`，具体语义需要结合调用上下文。
返回值:
- `DataManagementSourceProfile`
- `error`

### `func (s *DataManagementService) UpdateSourceProfile(ctx context.Context, input DataManagementUpdateSourceProfileInput) (DataManagementSourceProfile, error)`

- 定义位置: [backend/internal/service/data_management_grpc.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/data_management_grpc.go:190)
- 作用: 更新 `SourceProfile` 相关状态或数据。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`DataManagementUpdateSourceProfileInput`): 参数 `input`，类型 `DataManagementUpdateSourceProfileInput`，具体语义需要结合调用上下文。
返回值:
- `DataManagementSourceProfile`
- `error`

### `func (s *DataManagementService) DeleteSourceProfile(ctx context.Context, sourceType, profileID string) error`

- 定义位置: [backend/internal/service/data_management_grpc.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/data_management_grpc.go:195)
- 作用: 删除 `SourceProfile` 相关数据或缓存。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `sourceType` (`string`): 参数 `sourceType`，类型 `string`，具体语义需要结合调用上下文。
- `profileID` (`string`): `profileID` 对应的业务 ID。
返回值:
- `error`

### `func (s *DataManagementService) SetActiveSourceProfile(ctx context.Context, sourceType, profileID string) (DataManagementSourceProfile, error)`

- 定义位置: [backend/internal/service/data_management_grpc.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/data_management_grpc.go:200)
- 作用: `DataManagementService` 的内部方法 `SetActiveSourceProfile`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `sourceType` (`string`): 参数 `sourceType`，类型 `string`，具体语义需要结合调用上下文。
- `profileID` (`string`): `profileID` 对应的业务 ID。
返回值:
- `DataManagementSourceProfile`
- `error`

### `func (s *DataManagementService) ValidateS3(ctx context.Context, cfg DataManagementS3Config) (DataManagementTestS3Result, error)`

- 定义位置: [backend/internal/service/data_management_grpc.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/data_management_grpc.go:205)
- 作用: 校验 `S3` 输入、配置或状态是否合法。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `cfg` (`DataManagementS3Config`): 配置对象，提供当前流程所需的运行参数。
返回值:
- `DataManagementTestS3Result`
- `error`

### `func (s *DataManagementService) ListS3Profiles(ctx context.Context) ([]DataManagementS3Profile, error)`

- 定义位置: [backend/internal/service/data_management_grpc.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/data_management_grpc.go:210)
- 作用: 列出 `S3Profiles` 相关结果集合。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `[]DataManagementS3Profile`
- `error`

### `func (s *DataManagementService) CreateS3Profile(ctx context.Context, input DataManagementCreateS3ProfileInput) (DataManagementS3Profile, error)`

- 定义位置: [backend/internal/service/data_management_grpc.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/data_management_grpc.go:215)
- 作用: 创建 `S3Profile` 相关数据或流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`DataManagementCreateS3ProfileInput`): 参数 `input`，类型 `DataManagementCreateS3ProfileInput`，具体语义需要结合调用上下文。
返回值:
- `DataManagementS3Profile`
- `error`

### `func (s *DataManagementService) UpdateS3Profile(ctx context.Context, input DataManagementUpdateS3ProfileInput) (DataManagementS3Profile, error)`

- 定义位置: [backend/internal/service/data_management_grpc.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/data_management_grpc.go:220)
- 作用: 更新 `S3Profile` 相关状态或数据。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`DataManagementUpdateS3ProfileInput`): 参数 `input`，类型 `DataManagementUpdateS3ProfileInput`，具体语义需要结合调用上下文。
返回值:
- `DataManagementS3Profile`
- `error`

### `func (s *DataManagementService) DeleteS3Profile(ctx context.Context, profileID string) error`

- 定义位置: [backend/internal/service/data_management_grpc.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/data_management_grpc.go:225)
- 作用: 删除 `S3Profile` 相关数据或缓存。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `profileID` (`string`): `profileID` 对应的业务 ID。
返回值:
- `error`

### `func (s *DataManagementService) SetActiveS3Profile(ctx context.Context, profileID string) (DataManagementS3Profile, error)`

- 定义位置: [backend/internal/service/data_management_grpc.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/data_management_grpc.go:230)
- 作用: `DataManagementService` 的内部方法 `SetActiveS3Profile`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `profileID` (`string`): `profileID` 对应的业务 ID。
返回值:
- `DataManagementS3Profile`
- `error`

### `func (s *DataManagementService) CreateBackupJob(ctx context.Context, input DataManagementCreateBackupJobInput) (DataManagementBackupJob, error)`

- 定义位置: [backend/internal/service/data_management_grpc.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/data_management_grpc.go:235)
- 作用: 创建 `BackupJob` 相关数据或流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`DataManagementCreateBackupJobInput`): 参数 `input`，类型 `DataManagementCreateBackupJobInput`，具体语义需要结合调用上下文。
返回值:
- `DataManagementBackupJob`
- `error`

### `func (s *DataManagementService) ListBackupJobs(ctx context.Context, input DataManagementListBackupJobsInput) (DataManagementListBackupJobsResult, error)`

- 定义位置: [backend/internal/service/data_management_grpc.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/data_management_grpc.go:240)
- 作用: 列出 `BackupJobs` 相关结果集合。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`DataManagementListBackupJobsInput`): 参数 `input`，类型 `DataManagementListBackupJobsInput`，具体语义需要结合调用上下文。
返回值:
- `DataManagementListBackupJobsResult`
- `error`

### `func (s *DataManagementService) GetBackupJob(ctx context.Context, jobID string) (DataManagementBackupJob, error)`

- 定义位置: [backend/internal/service/data_management_grpc.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/data_management_grpc.go:245)
- 作用: 获取 `BackupJob` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `jobID` (`string`): `jobID` 对应的业务 ID。
返回值:
- `DataManagementBackupJob`
- `error`

### `func (s *DataManagementService) deprecatedError() error`

- 定义位置: [backend/internal/service/data_management_grpc.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/data_management_grpc.go:250)
- 作用: `DataManagementService` 的内部方法 `deprecatedError`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `error`

### `func (s *DataManagementService) SocketPath() string`

- 定义位置: [backend/internal/service/data_management_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/data_management_service.go:76)
- 作用: `DataManagementService` 的内部方法 `SocketPath`，用于处理该服务职责范围内的子流程。

参数:
- 无参数。
返回值:
- `string`

### `func (s *DataManagementService) GetAgentHealth(ctx context.Context) DataManagementAgentHealth`

- 定义位置: [backend/internal/service/data_management_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/data_management_service.go:83)
- 作用: 获取 `AgentHealth` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `DataManagementAgentHealth`

### `func (s *DataManagementService) EnsureAgentEnabled(ctx context.Context) error`

- 定义位置: [backend/internal/service/data_management_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/data_management_service.go:92)
- 作用: `DataManagementService` 的内部方法 `EnsureAgentEnabled`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
返回值:
- `error`

