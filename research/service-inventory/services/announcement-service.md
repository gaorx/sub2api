# AnnouncementService

- 定义位置: [backend/internal/service/announcement_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/announcement_service.go:14)
- 作用: 处理 `Announcement` 相关业务逻辑的服务。
- 方法数量: 8

## 相关构造/Provider 函数

### `func NewAnnouncementService(announcementRepo AnnouncementRepository, readRepo AnnouncementReadRepository, userRepo UserRepository, userSubRepo UserSubscriptionRepository) *AnnouncementService`

- 定义位置: [backend/internal/service/announcement_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/announcement_service.go:21)
- 作用: 构造 `AnnouncementService` 实例。

参数:
- `announcementRepo` (`AnnouncementRepository`): 参数 `announcementRepo`，类型 `AnnouncementRepository`，具体语义需要结合调用上下文。
- `readRepo` (`AnnouncementReadRepository`): 参数 `readRepo`，类型 `AnnouncementReadRepository`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `userSubRepo` (`UserSubscriptionRepository`): 参数 `userSubRepo`，类型 `UserSubscriptionRepository`，具体语义需要结合调用上下文。
返回值:
- `*AnnouncementService`

## 方法清单

### `func (s *AnnouncementService) Create(ctx context.Context, input *CreateAnnouncementInput) (*Announcement, error)`

- 定义位置: [backend/internal/service/announcement_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/announcement_service.go:71)
- 作用: 创建 `` 相关数据或流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*CreateAnnouncementInput`): 参数 `input`，类型 `*CreateAnnouncementInput`，具体语义需要结合调用上下文。
返回值:
- `*Announcement`
- `error`

### `func (s *AnnouncementService) Update(ctx context.Context, id int64, input *UpdateAnnouncementInput) (*Announcement, error)`

- 定义位置: [backend/internal/service/announcement_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/announcement_service.go:132)
- 作用: 更新 `` 相关状态或数据。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `input` (`*UpdateAnnouncementInput`): 参数 `input`，类型 `*UpdateAnnouncementInput`，具体语义需要结合调用上下文。
返回值:
- `*Announcement`
- `error`

### `func (s *AnnouncementService) Delete(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/announcement_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/announcement_service.go:203)
- 作用: 删除 `` 相关数据或缓存。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *AnnouncementService) GetByID(ctx context.Context, id int64) (*Announcement, error)`

- 定义位置: [backend/internal/service/announcement_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/announcement_service.go:210)
- 作用: 获取 `ByID` 相关数据或状态。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*Announcement`
- `error`

### `func (s *AnnouncementService) List(ctx context.Context, params pagination.PaginationParams, filters AnnouncementListFilters) ([]Announcement, *pagination.PaginationResult, error)`

- 定义位置: [backend/internal/service/announcement_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/announcement_service.go:214)
- 作用: 列出 `` 相关结果集合。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `params` (`pagination.PaginationParams`): 分页、列表或查询参数对象。
- `filters` (`AnnouncementListFilters`): 筛选条件。
返回值:
- `[]Announcement`
- `*pagination.PaginationResult`
- `error`

### `func (s *AnnouncementService) ListForUser(ctx context.Context, userID int64, unreadOnly bool) ([]UserAnnouncement, error)`

- 定义位置: [backend/internal/service/announcement_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/announcement_service.go:218)
- 作用: 列出 `ForUser` 相关结果集合。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `unreadOnly` (`bool`): 参数 `unreadOnly`，类型 `bool`，具体语义需要结合调用上下文。
返回值:
- `[]UserAnnouncement`
- `error`

### `func (s *AnnouncementService) MarkRead(ctx context.Context, userID, announcementID int64) error`

- 定义位置: [backend/internal/service/announcement_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/announcement_service.go:292)
- 作用: `AnnouncementService` 的内部方法 `MarkRead`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `announcementID` (`int64`): `announcementID` 对应的业务 ID。
返回值:
- `error`

### `func (s *AnnouncementService) ListUserReadStatus(ctx context.Context, announcementID int64, params pagination.PaginationParams, search string) ([]AnnouncementUserReadStatus, *pagination.PaginationResult, error)`

- 定义位置: [backend/internal/service/announcement_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/announcement_service.go:328)
- 作用: 列出 `UserReadStatus` 相关结果集合。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `announcementID` (`int64`): `announcementID` 对应的业务 ID。
- `params` (`pagination.PaginationParams`): 分页、列表或查询参数对象。
- `search` (`string`): 参数 `search`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]AnnouncementUserReadStatus`
- `*pagination.PaginationResult`
- `error`

