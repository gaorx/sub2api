# TimingWheelService

- 定义位置: [backend/internal/service/timing_wheel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/timing_wheel_service.go:15)
- 作用: TimingWheelService wraps go-zero's TimingWheel for task scheduling
- 源码注释: TimingWheelService wraps go-zero's TimingWheel for task scheduling
- 方法数量: 5

## 相关构造/Provider 函数

### `func NewTimingWheelService() (*TimingWheelService, error)`

- 定义位置: [backend/internal/service/timing_wheel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/timing_wheel_service.go:21)
- 作用: NewTimingWheelService creates a new TimingWheelService instance

参数:
- 无参数。
返回值:
- `*TimingWheelService`
- `error`

### `func ProvideTimingWheelService() (*TimingWheelService, error)`

- 定义位置: [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:161)
- 作用: ProvideTimingWheelService creates and starts TimingWheelService

参数:
- 无参数。
返回值:
- `*TimingWheelService`
- `error`

## 方法清单

### `func (s *TimingWheelService) Start()`

- 定义位置: [backend/internal/service/timing_wheel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/timing_wheel_service.go:36)
- 作用: Start starts the timing wheel
- 源码注释: Start starts the timing wheel

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *TimingWheelService) Stop()`

- 定义位置: [backend/internal/service/timing_wheel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/timing_wheel_service.go:41)
- 作用: Stop stops the timing wheel
- 源码注释: Stop stops the timing wheel

参数:
- 无参数。
返回值:
- 无返回值。

### `func (s *TimingWheelService) Schedule(name string, delay time.Duration, fn func())`

- 定义位置: [backend/internal/service/timing_wheel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/timing_wheel_service.go:49)
- 作用: Schedule schedules a one-time task
- 源码注释: Schedule schedules a one-time task

参数:
- `name` (`string`): 名称字段或展示名称。
- `delay` (`time.Duration`): 参数 `delay`，类型 `time.Duration`，具体语义需要结合调用上下文。
- `fn` (`func()`): 参数 `fn`，类型 `func()`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *TimingWheelService) ScheduleRecurring(name string, interval time.Duration, fn func())`

- 定义位置: [backend/internal/service/timing_wheel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/timing_wheel_service.go:56)
- 作用: ScheduleRecurring schedules a recurring task
- 源码注释: ScheduleRecurring schedules a recurring task

参数:
- `name` (`string`): 名称字段或展示名称。
- `interval` (`time.Duration`): 参数 `interval`，类型 `time.Duration`，具体语义需要结合调用上下文。
- `fn` (`func()`): 参数 `fn`，类型 `func()`，具体语义需要结合调用上下文。
返回值:
- 无返回值。

### `func (s *TimingWheelService) Cancel(name string)`

- 定义位置: [backend/internal/service/timing_wheel_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/timing_wheel_service.go:70)
- 作用: Cancel cancels a scheduled task
- 源码注释: Cancel cancels a scheduled task

参数:
- `name` (`string`): 名称字段或展示名称。
返回值:
- 无返回值。

