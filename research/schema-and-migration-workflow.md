# Sub2API 数据库 Schema 与 Migration 工作流调研

## 1. 总体结论

这个项目的数据库演进不是单靠 Ent，也不是完全手工数据库管理，而是两套机制配合：

1. `backend/ent/schema/*.go`
   定义代码层的 ORM 模型、字段、索引、关联关系。
2. `backend/migrations/*.sql`
   定义真正作用到数据库的结构变更和数据迁移。

更准确地说：

> 代码模型的来源是 `ent/schema`，  
> 生产数据库结构演进的最终来源是 `migrations/*.sql`。

所以这个项目里：

- 改 schema 时要改 `ent/schema`
- 真正改数据库时要新建 SQL migration
- 启动服务时会自动执行 migration

---

## 2. 相关文件

### 2.1 Schema 定义

- [backend/ent/schema](/Users/gaorx/Works/my/sub2api/backend/ent/schema)

这里按实体拆分文件，例如：

- `user.go`
- `account.go`
- `group.go`
- `usage_log.go`

这些文件描述：

- 字段
- index
- edge
- 注释
- mixin

### 2.2 Ent 代码生成入口

- [backend/ent/generate.go](/Users/gaorx/Works/my/sub2api/backend/ent/generate.go:1)

其中的 `go:generate` 命令会跑：

- `ent generate`

并启用了：

- `sql/upsert`
- `intercept`
- `sql/execquery`
- `sql/lock`

### 2.3 Migration 文件

- [backend/migrations](/Users/gaorx/Works/my/sub2api/backend/migrations)
- [backend/migrations/README.md](/Users/gaorx/Works/my/sub2api/backend/migrations/README.md:1)

这里是真正的数据库迁移目录。

### 2.4 Migration Runner

- [backend/internal/repository/migrations_runner.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/migrations_runner.go:1)

这个 runner 是项目自己的，不是 goose / atlas CLI 直接托管执行。

### 2.5 启动时执行入口

- [backend/internal/repository/ent.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/ent.go:1)

在初始化 Ent 时，服务启动会自动调用 migration runner。

### 2.6 开发命令

- [backend/Makefile](/Users/gaorx/Works/my/sub2api/backend/Makefile:1)

其中：

- `make generate`
  会重新生成 Ent 和 Wire

---

## 3. 开发期改 schema 的实际流程

在这个项目里，开发者如果要新增字段、索引、表或者关联，正确流程是：

### 第一步：修改 `backend/ent/schema/*.go`

你先改 Ent schema。

例如：

- 增加字段
- 改字段类型
- 增加 index
- 增加 edge

这一步的作用是：

- 让代码模型和 ORM 类型先表达出新的数据库结构

### 第二步：重新生成 Ent / Wire

运行：

```bash
cd backend
make generate
```

这会执行：

```bash
go generate ./ent
go generate ./cmd/server
```

结果是：

- `backend/ent/*` 生成代码更新
- `backend/cmd/server/wire_gen.go` 更新

### 第三步：新增 SQL migration

然后必须新增一个新的 migration 文件，例如：

```bash
touch backend/migrations/136_add_xxx.sql
```

把真实要执行的 SQL 写进去。

### 第四步：本地启动服务 / 测试

服务启动时会自动执行 migration。

你本地验证：

- migration 是否执行成功
- Ent 生成代码是否正常工作
- 新字段读写是否正常

---

## 4. 为什么不能只改 `ent/schema`

因为这个项目并没有把 Ent 的自动 migration 当成生产环境的 schema 管理方式。

在 [backend/internal/repository/ent.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/ent.go:1) 里有非常明确的注释：

- SQL migration 文件才是 schema 的权威来源
- Ent 更偏向 ORM 和类型安全

也就是说：

> `ent/schema` 只是代码模型层，  
> 真正改数据库结构，靠的是 `migrations/*.sql`。

如果只改 `ent/schema` 而不补 SQL migration：

- 代码会认为字段已经存在
- 但数据库实际可能还没有
- 启动后会在运行期报错

---

## 5. Migration 文件命名规则

见 [backend/migrations/README.md](/Users/gaorx/Works/my/sub2api/backend/migrations/README.md:1)

普通 migration：

```text
NNN_description.sql
```

例如：

```text
135_content_moderation.sql
```

并发索引 migration：

```text
NNN_description_notx.sql
```

例如：

```text
120_enforce_payment_orders_out_trade_no_unique_notx.sql
```

这个后缀非常重要，因为 runner 会根据它决定：

- 是否放在事务里执行

---

## 6. 普通 migration 和 `_notx` migration 的区别

### 6.1 普通 `*.sql`

执行方式：

- 整个文件内容放在一个事务里执行

适合：

- DDL
- DML
- 数据回填
- 表结构修改

### 6.2 `*_notx.sql`

执行方式：

- 非事务执行
- 按 statement 拆开逐条执行

适合：

- `CREATE INDEX CONCURRENTLY`
- `DROP INDEX CONCURRENTLY`

这是 PostgreSQL 的约束要求：  
`CONCURRENTLY` 不能在事务块里执行。

---

## 7. Migration Runner 的执行逻辑

核心在：

- [backend/internal/repository/migrations_runner.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/migrations_runner.go:1)

整体流程如下：

```text
1. 获取 PostgreSQL advisory lock
2. 确保 schema_migrations 表存在
3. 扫描 migrations/*.sql
4. 按文件名排序
5. 对每个文件：
   - 读取内容
   - 计算 SHA256 checksum
   - 检查是否已经执行过
   - 如果执行过，校验 checksum
   - 如果未执行，按 tx / non-tx 方式执行
   - 写入 schema_migrations
6. 释放 advisory lock
```

这说明：

- 它支持多实例部署
- 通过 advisory lock 避免多个实例同时迁移
- 通过 checksum 防止 migration 被篡改

---

## 8. 启动时什么时候执行 migration

在：

- [backend/internal/repository/ent.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/ent.go:1)

`InitEnt()` 会先：

1. 初始化时区
2. 打开 PostgreSQL 连接
3. 执行 migration
4. 再创建 Ent client

也就是说：

> migration 是服务启动流程的一部分。

这不是一个需要你单独手跑的 migrator 进程。

---

## 9. `schema_migrations` 表的作用

runner 会维护一张表：

```sql
schema_migrations (
  filename,
  checksum,
  applied_at
)
```

它的作用：

- 记录哪些 migration 已经执行
- 记录执行时的 checksum
- 检查后续文件是否被修改

因此它不仅是“版本号记录表”，还是：

> migration 不可变性的审计表。

---

## 10. 为什么不能改旧 migration

这个项目的迁移原则是：

> 一旦某个 migration 在任何环境执行过，就不能再修改。

原因：

- runner 会重新算文件 SHA256
- 和 `schema_migrations.checksum` 比较
- 不一致就直接报错

这样设计的目的是：

- 保证各环境数据库结构一致
- 防止历史 migration 被偷偷改掉
- 确保可审计、可复现

所以正确做法永远是：

- 不改旧 migration
- 新增一个新的 migration 修正问题

---

## 11. 这个项目里谁才是 schema 的 truth source

严格区分的话：

### 11.1 代码模型的 truth source

- `backend/ent/schema/*.go`

它定义：

- Go 层实体
- 字段
- 关联
- ORM 行为

### 11.2 数据库结构演进的 truth source

- `backend/migrations/*.sql`

它定义：

- 真正要执行到 PostgreSQL 上的变更

所以项目实际上是“双源协同”：

- 代码看 `ent/schema`
- 数据库看 `migrations/*.sql`

但是如果问“生产数据库最终按谁执行”：

> 最终以 `migrations/*.sql` 为准。

---

## 12. 开发者应该怎么操作

一个推荐流程如下：

### 场景：新增一个字段

1. 修改 `backend/ent/schema/xxx.go`
2. `cd backend && make generate`
3. 新增 migration 文件
4. 写 `ALTER TABLE ... ADD COLUMN ...`
5. 启动服务验证自动迁移
6. 测试 CRUD / 查询 / handler / service 是否正常

### 场景：新增索引

1. 修改 `ent/schema` 中的 index 定义
2. `make generate`
3. 新增 migration
4. 如果是普通索引可写在 `*.sql`
5. 如果是并发索引，必须写在 `*_notx.sql`

### 场景：做数据回填

1. 先改 `ent/schema`
2. 再新增 migration
3. migration 里写 `UPDATE ...`
4. 必要时加 `IF NOT EXISTS` / 幂等判断

---

## 13. 这个工作流的优点

### 13.1 生产更安全

- 不依赖 ORM 自动迁移
- SQL 可审查
- 启动自动执行但带锁和 checksum 校验

### 13.2 支持复杂迁移

- 数据回填
- 并发索引
- 兼容历史 checksum 白名单
- Atlas baseline 对齐

### 13.3 代码与数据库同时演进

- `ent/schema` 保证代码类型安全
- `migrations/*.sql` 保证数据库结构稳定演进

---

## 14. 风险点

### 14.1 容易忘记“补 migration”

如果只改了 `ent/schema` 而没写 SQL migration：

- 编译可能过
- 运行时可能炸

### 14.2 `ent/schema` 和 SQL migration 可能漂移

如果 SQL 写了，但 schema 没同步更新：

- ORM 层和数据库实际结构会不一致

### 14.3 自动启动迁移意味着上线时 migration 必须足够稳

因为它不是人工分阶段执行，而是启动时自动跑，所以 migration 必须：

- 幂等
- 低风险
- 对线上长事务和锁敏感

---

## 15. 一句话总结

Sub2API 的数据库 schema 演进工作流是：

> 先改 `ent/schema` 表达代码模型，再用新的 `migrations/*.sql` 真正修改 PostgreSQL，服务启动时由自定义 migration runner 自动执行并用 checksum 保证不可变性。

