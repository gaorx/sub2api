# PromoService

- 定义位置: [backend/internal/service/promo_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/promo_service.go:26)
- 作用: PromoService 优惠码服务
- 源码注释: PromoService 优惠码服务
- 方法数量: 11

## 相关构造/Provider 函数

### `func NewPromoService(promoRepo PromoCodeRepository, userRepo UserRepository, billingCacheService *BillingCacheService, entClient *dbent.Client, authCacheInvalidator APIKeyAuthCacheInvalidator) *PromoService`

- 定义位置: [backend/internal/service/promo_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/promo_service.go:35)
- 作用: NewPromoService 创建优惠码服务实例

参数:
- `promoRepo` (`PromoCodeRepository`): 参数 `promoRepo`，类型 `PromoCodeRepository`，具体语义需要结合调用上下文。
- `userRepo` (`UserRepository`): 参数 `userRepo`，类型 `UserRepository`，具体语义需要结合调用上下文。
- `billingCacheService` (`*BillingCacheService`): 参数 `billingCacheService`，类型 `*BillingCacheService`，具体语义需要结合调用上下文。
- `entClient` (`*dbent.Client`): 参数 `entClient`，类型 `*dbent.Client`，具体语义需要结合调用上下文。
- `authCacheInvalidator` (`APIKeyAuthCacheInvalidator`): 参数 `authCacheInvalidator`，类型 `APIKeyAuthCacheInvalidator`，具体语义需要结合调用上下文。
返回值:
- `*PromoService`

## 方法清单

### `func (s *PromoService) ValidatePromoCode(ctx context.Context, code string) (*PromoCode, error)`

- 定义位置: [backend/internal/service/promo_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/promo_service.go:53)
- 作用: ValidatePromoCode 验证优惠码（注册前调用） 返回 nil, nil 表示空码（不报错）
- 源码注释: ValidatePromoCode 验证优惠码（注册前调用） 返回 nil, nil 表示空码（不报错）

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `code` (`string`): 验证码、授权码、兑换码或其他短码。
返回值:
- `*PromoCode`
- `error`

### `func (s *PromoService) validatePromoCodeStatus(promoCode *PromoCode) error`

- 定义位置: [backend/internal/service/promo_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/promo_service.go:73)
- 作用: validatePromoCodeStatus 验证优惠码状态
- 源码注释: validatePromoCodeStatus 验证优惠码状态

参数:
- `promoCode` (`*PromoCode`): 参数 `promoCode`，类型 `*PromoCode`，具体语义需要结合调用上下文。
返回值:
- `error`

### `func (s *PromoService) ApplyPromoCode(ctx context.Context, userID int64, code string) error`

- 定义位置: [backend/internal/service/promo_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/promo_service.go:91)
- 作用: ApplyPromoCode 应用优惠码（注册成功后调用） 使用事务和行锁确保并发安全
- 源码注释: ApplyPromoCode 应用优惠码（注册成功后调用） 使用事务和行锁确保并发安全

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `code` (`string`): 验证码、授权码、兑换码或其他短码。
返回值:
- `error`

### `func (s *PromoService) invalidatePromoCaches(ctx context.Context, userID int64, bonusAmount float64)`

- 定义位置: [backend/internal/service/promo_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/promo_service.go:165)
- 作用: `PromoService` 的内部方法 `invalidatePromoCaches`，用于处理该服务职责范围内的子流程。

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `userID` (`int64`): 目标用户 ID。
- `bonusAmount` (`float64`): 参数 `bonusAmount`，类型 `float64`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *PromoService) GenerateRandomCode() (string, error)`

- 定义位置: [backend/internal/service/promo_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/promo_service.go:173)
- 作用: GenerateRandomCode 生成随机优惠码
- 源码注释: GenerateRandomCode 生成随机优惠码

参数:
- 无参数。
返回值:
- `string`
- `error`

### `func (s *PromoService) Create(ctx context.Context, input *CreatePromoCodeInput) (*PromoCode, error)`

- 定义位置: [backend/internal/service/promo_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/promo_service.go:182)
- 作用: Create 创建优惠码
- 源码注释: Create 创建优惠码

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `input` (`*CreatePromoCodeInput`): 参数 `input`，类型 `*CreatePromoCodeInput`，具体语义需要结合调用上下文。
返回值:
- `*PromoCode`
- `error`

### `func (s *PromoService) GetByID(ctx context.Context, id int64) (*PromoCode, error)`

- 定义位置: [backend/internal/service/promo_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/promo_service.go:211)
- 作用: GetByID 根据ID获取优惠码
- 源码注释: GetByID 根据ID获取优惠码

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `*PromoCode`
- `error`

### `func (s *PromoService) Update(ctx context.Context, id int64, input *UpdatePromoCodeInput) (*PromoCode, error)`

- 定义位置: [backend/internal/service/promo_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/promo_service.go:220)
- 作用: Update 更新优惠码
- 源码注释: Update 更新优惠码

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
- `input` (`*UpdatePromoCodeInput`): 参数 `input`，类型 `*UpdatePromoCodeInput`，具体语义需要结合调用上下文。
返回值:
- `*PromoCode`
- `error`

### `func (s *PromoService) Delete(ctx context.Context, id int64) error`

- 定义位置: [backend/internal/service/promo_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/promo_service.go:253)
- 作用: Delete 删除优惠码
- 源码注释: Delete 删除优惠码

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `id` (`int64`): 通用主键或业务 ID，类型为 `int64`。
返回值:
- `error`

### `func (s *PromoService) List(ctx context.Context, params pagination.PaginationParams, status, search string) ([]PromoCode, *pagination.PaginationResult, error)`

- 定义位置: [backend/internal/service/promo_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/promo_service.go:261)
- 作用: List 获取优惠码列表
- 源码注释: List 获取优惠码列表

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `params` (`pagination.PaginationParams`): 分页、列表或查询参数对象。
- `status` (`string`): 状态值，通常用于筛选、判断或更新。
- `search` (`string`): 参数 `search`，类型 `string`，具体语义需要结合调用上下文。
返回值:
- `[]PromoCode`
- `*pagination.PaginationResult`
- `error`

### `func (s *PromoService) ListUsages(ctx context.Context, promoCodeID int64, params pagination.PaginationParams) ([]PromoCodeUsage, *pagination.PaginationResult, error)`

- 定义位置: [backend/internal/service/promo_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/promo_service.go:266)
- 作用: ListUsages 获取使用记录
- 源码注释: ListUsages 获取使用记录

参数:
- `ctx` (`context.Context`): 请求上下文，用于超时控制、取消信号和日志链路传递。
- `promoCodeID` (`int64`): `promoCodeID` 对应的业务 ID。
- `params` (`pagination.PaginationParams`): 分页、列表或查询参数对象。
返回值:
- `[]PromoCodeUsage`
- `*pagination.PaginationResult`
- `error`

