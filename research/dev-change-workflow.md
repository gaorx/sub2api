# Sub2API 日常开发改动工作流调研

## 1. 总体结论

这个项目的日常开发不是“只改一个文件”就结束，而是典型的多层联动工作流：

```text
需求
 -> 找到所属层（schema / repo / service / handler / route / frontend）
 -> 修改领域模型 / 数据结构
 -> 修改 repository / service / handler
 -> 如涉及数据库，补 migration
 -> 重新生成 Ent / Wire
 -> 跑后端 / 前端测试
```

因为这个仓库是一个：

- 单体后端
- 前后端同仓
- 代码生成较多
- 启动时自动迁移数据库

所以开发时必须明确“改动属于哪一层”，否则容易漏步骤。

---

## 2. 仓库的主要改动层次

从开发角度，可以把改动分成这几层：

### 2.1 数据模型层

路径：

- `backend/ent/schema/*.go`
- `backend/internal/model/*`
- `backend/internal/service/*.go` 中的领域结构体

适合改：

- 新字段
- 新表
- 新关联
- 新枚举

### 2.2 数据库迁移层

路径：

- `backend/migrations/*.sql`

适合改：

- 真正的 DDL / DML
- 索引
- 数据回填

### 2.3 Repository 层

路径：

- `backend/internal/repository/*`

适合改：

- Ent 查询
- 原生 SQL
- Redis 缓存
- 上游客户端

### 2.4 Service 层

路径：

- `backend/internal/service/*`

适合改：

- 核心业务逻辑
- 调度
- 限速
- 计费
- 支付
- 规则判断

### 2.5 Handler / Route 层

路径：

- `backend/internal/handler/*`
- `backend/internal/server/routes/*`

适合改：

- HTTP 入参解析
- 输出格式
- API 接口新增

### 2.6 前端层

路径：

- `frontend/src/*`

适合改：

- 页面
- API 调用
- 状态管理
- 组件

---

## 3. 一类改动通常会牵动哪些地方

## 3.1 改数据库字段 / 表结构

通常需要改：

1. `backend/ent/schema/*.go`
2. `backend/migrations/*.sql`
3. `backend/internal/repository/*`
4. 可能还要改 `service` / `handler`
5. `cd backend && make generate`

如果前端需要展示，还要改：

6. `frontend/src/api/*`
7. `frontend/src/views/*` / `components/*`

## 3.2 改纯业务规则

例如：

- 限速规则
- 计费规则
- 调度规则

通常需要改：

1. `backend/internal/service/*`
2. 如果涉及缓存或 DB，再改 `repository`
3. 如果要暴露到 UI，再改 handler / frontend

## 3.3 新增一个接口

通常需要改：

1. `service`
2. `handler`
3. `routes`
4. 若有依赖注入变更，跑 `make generate`
5. 若前端要用，再改 `frontend/src/api` 和页面

## 3.4 改管理后台页面

通常需要改：

1. `frontend/src/views/admin/*`
2. `frontend/src/components/admin/*`
3. `frontend/src/api/admin/*`
4. 若后端没有接口，再补 handler / service / route

---

## 4. 典型开发工作流

### 4.1 新增一个业务字段

以“给 account 增加一个新开关”为例：

1. 改 `backend/ent/schema/account.go`
2. 新增 migration
3. `cd backend && make generate`
4. 更新 `service.Account` 相关 getter / helper
5. 更新 repository 的读写逻辑
6. 更新 handler DTO
7. 如有前端配置页，更新前端表单
8. 跑测试

### 4.2 新增一个 Redis 缓存能力

1. 在 `repository/*cache*.go` 实现缓存
2. 在 `service` 层定义接口或接入逻辑
3. 在 `wire.go` 里把 provider 挂上
4. 必要时 `make generate`

### 4.3 新增一个后台任务

1. 新建或扩展 `service/*Service`
2. 在 `service/wire.go` 提供启动函数
3. 在 `cmd/server/wire.go` 的 cleanup 链里接 Stop
4. 重新生成 Wire

---

## 5. 代码生成在工作流里的位置

这个项目至少有两类生成：

### 5.1 Ent 生成

来源：

- `backend/ent/schema`

结果：

- `backend/ent/*`

### 5.2 Wire 生成

来源：

- `backend/cmd/server/wire.go`
- `backend/internal/*/wire.go`

结果：

- `backend/cmd/server/wire_gen.go`

所以如果你改了：

- schema
- ProviderSet
- 构造函数签名

就很可能要重新生成。

---

## 6. 开发命令

### 6.1 后端代码生成

见 [backend/Makefile](/Users/gaorx/Works/my/sub2api/backend/Makefile:1)

```bash
cd backend
make generate
```

### 6.2 后端测试

```bash
cd backend
make test
make test-unit
make test-integration
```

### 6.3 仓库级构建

见 [Makefile](/Users/gaorx/Works/my/sub2api/Makefile:1)

```bash
make build
make test
```

### 6.4 前端测试

```bash
pnpm --dir frontend run lint:check
pnpm --dir frontend run typecheck
```

---

## 7. 开发时最容易漏的步骤

### 7.1 改了 schema 但没补 migration

后果：

- 代码能编译
- 数据库启动时报错

### 7.2 改了构造函数签名但没重新生成 Wire

后果：

- `wire_gen.go` 仍是旧依赖图
- 编译失败或运行依赖不一致

### 7.3 改了 handler / service 但忘了 route

后果：

- 接口实现了，但根本没有暴露出去

### 7.4 改了后端 DTO 但没同步前端

后果：

- 前端页面字段错位
- 请求 / 响应结构不匹配

---

## 8. 开发者视角下的推荐顺序

如果你要做一个中等规模改动，推荐按这个顺序：

1. 明确改动属于哪条业务链
2. 明确是否涉及数据库结构
3. 先改领域模型 / service 接口
4. 再改 repository / handler
5. 如有 schema 变化，补 migration
6. 重新生成 Ent / Wire
7. 跑后端测试
8. 再接前端
9. 跑前端 lint/typecheck

---

## 9. 一句话总结

Sub2API 的日常开发工作流本质上是：

> 先确定改动落在哪一层，再按 `schema -> migration -> repository -> service -> handler -> route -> frontend -> generate -> test` 的顺序推进。

