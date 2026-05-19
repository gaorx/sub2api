# Sub2API 的代码生成与 Wire 装配链路调研

## 1. 总体结论

这个项目有两条关键生成链：

1. Ent ORM 生成链
2. Wire 依赖注入生成链

它们分别解决不同问题：

- Ent：把 schema 变成强类型 ORM 代码
- Wire：把 provider set 变成应用启动装配代码

所以开发时需要理解：

> 改 `schema` 影响 Ent 生成，  
> 改 provider / constructor 影响 Wire 生成。

---

## 2. Ent 代码生成链

## 2.1 入口

入口在：

- [backend/ent/generate.go](/Users/gaorx/Works/my/sub2api/backend/ent/generate.go:1)

内容大意是：

```go
//go:generate go run ... ent generate ...
```

### 2.2 来源

Ent 的输入来源是：

- `backend/ent/schema/*.go`

这些文件定义：

- 表
- 字段
- 索引
- 关联

### 2.3 输出

输出到：

- `backend/ent/*`

例如：

- entity 类型
- query builder
- create/update builder
- edge 访问器
- predicate
- generated schema helpers

### 2.4 启用的 feature

项目启用了：

- `sql/upsert`
- `intercept`
- `sql/execquery`
- `sql/lock`

说明：

- 需要 upsert 能力
- 需要 interception
- 需要透传原生 SQL
- 需要锁语义

---

## 3. Wire 代码生成链

## 3.1 入口

后端入口在：

- [backend/cmd/server/wire.go](/Users/gaorx/Works/my/sub2api/backend/cmd/server/wire.go:1)

它定义了：

- `initializeApplication()`
- `wire.Build(...)`

### 3.2 输入

输入是各层 `ProviderSet`：

- `config.ProviderSet`
- `repository.ProviderSet`
- `service.ProviderSet`
- `payment.ProviderSet`
- `middleware.ProviderSet`
- `handler.ProviderSet`
- `server.ProviderSet`

以及少量手工 provider：

- `providePrivacyClientFactory`
- `provideServiceBuildInfo`
- `provideCleanup`

### 3.3 输出

输出是：

- `backend/cmd/server/wire_gen.go`

这是最终真实执行的装配代码。

---

## 4. ProviderSet 是怎么分层的

## 4.1 Config 层

见：

- [backend/internal/config/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/config/wire.go:1)

作用：

- 提供 `*config.Config`

## 4.2 Repository 层

见：

- `backend/internal/repository/wire.go`

作用：

- 提供数据库 repo
- Redis cache
- HTTP upstream
- OAuth client

## 4.3 Service 层

见：

- [backend/internal/service/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/wire.go:1)

作用：

- 提供业务服务
- 启动后台 worker
- 封装一些默认策略和依赖拼接

## 4.4 Handler 层

见：

- [backend/internal/handler/wire.go](/Users/gaorx/Works/my/sub2api/backend/internal/handler/wire.go:1)

作用：

- 组装顶层 handlers
- 组装 admin handlers

## 4.5 Server 层

见：

- `backend/internal/server/http.go`
- `backend/internal/server/router.go`

作用：

- 提供 router
- 提供 http.Server

---

## 5. 运行时真正执行的是谁

开发时我们改的是：

- `wire.go`

但运行时真正被编译进去的是：

- `wire_gen.go`

所以：

- `wire.go` 是声明式依赖图
- `wire_gen.go` 是生成后的具体构造过程

这点非常重要。

---

## 6. 什么时候要重新生成 Ent

通常在你改了这些东西之后：

- `backend/ent/schema/*.go`

例如：

- 新字段
- 新 index
- 新 edge
- 改字段类型

就要重新跑：

```bash
cd backend
make generate
```

---

## 7. 什么时候要重新生成 Wire

通常在你改了这些东西之后：

- provider 构造函数签名
- `ProviderSet`
- 某个 `NewXXXService(...)` 的依赖参数
- 新增 / 删除 service / repo / handler

就要重新生成 Wire。

例如：

- 给 `NewGatewayService` 多加一个参数
- 在 `service.ProviderSet` 里新增一个 provider

否则：

- `wire_gen.go` 还是旧版本
- 编译就会失败

---

## 8. 项目里怎么触发生成

见：

- [backend/Makefile](/Users/gaorx/Works/my/sub2api/backend/Makefile:1)

命令：

```bash
cd backend
make generate
```

它会执行：

```bash
go generate ./ent
go generate ./cmd/server
```

对应两条链：

- Ent 生成
- Wire 生成

---

## 9. 为什么项目选择 Wire

这个项目依赖很多，尤其 `initializeApplication()` 里的对象图非常大。

选择 Wire 的好处是：

- 编译期检查依赖关系
- 不需要运行时反射容器
- 对 Go 单体项目比较稳

适合这种：

- repo 多
- service 多
- handler 多
- 后台 worker 多

的大型单体服务。

---

## 10. 为什么项目选择 Ent

Ent 在这个项目里适合做：

- 强类型 entity
- 查询构建
- relation 表达
- 代码生成

但项目没有把 Ent 作为数据库迁移执行器的唯一来源。

它更像：

- ORM / model generation 工具

而不是：

- 生产 schema 自动演进工具

---

## 11. 这两条生成链之间的关系

Ent 和 Wire 是相互独立但常常连锁的：

### 11.1 只改 schema

需要：

- Ent 生成

通常不一定需要：

- Wire 生成

### 11.2 改 Service 构造函数

需要：

- Wire 生成

通常不需要：

- Ent 生成

### 11.3 改 repo / service 同时引入新实体

可能两边都要：

- Ent 生成
- Wire 生成

---

## 12. 常见问题

### 12.1 改了 schema 代码却不生效

原因通常是：

- 没跑 `make generate`

### 12.2 改了 provider 签名编译报错

原因通常是：

- `wire_gen.go` 还没更新

### 12.3 生成后数据库还是不对

原因通常是：

- 你只改了 Ent schema
- 没补 SQL migration

---

## 13. 一句话总结

Sub2API 的代码生成与装配链路可以概括为：

> Ent 负责从 `ent/schema` 生成 ORM 代码，Wire 负责从各层 `ProviderSet` 生成应用装配代码；开发时改 schema 要重新生成 Ent，改依赖图要重新生成 Wire，很多中大型改动两者都要一起跑。

