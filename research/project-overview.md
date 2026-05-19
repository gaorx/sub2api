# Sub2API 项目总览

## 1. 项目定位

Sub2API 是一个面向 AI 订阅额度分发场景的 API Gateway 平台。它并不是单纯的“接口转发器”，而是把以下能力整合在一起：

- 上游账号管理
- 用户与 API Key 管理
- 分组与配额控制
- 模型映射与渠道定价
- 多平台请求兼容层
- 调度、限流、并发控制
- 用量记录、计费、运营监控
- 自带支付、订阅、风控和后台管理界面
- setup 初始化向导与嵌入式前端交付
- iframe 扩展页 / 自定义页面承载能力

从产品形态看，它更接近“带运营后台的 AI 中继平台”。

## 2. 仓库结构

仓库是一个典型的前后端分离但可嵌入部署的 monorepo：

```text
backend/     Go 后端
frontend/    Vue 3 管理台与用户台
deploy/      Docker Compose、systemd、安装脚本
docs/        补充文档
research/    本次调研输出
```

其中后端是系统核心，前端主要消费后端 API，并可被编译后嵌入后端二进制。

## 3. 技术栈

根据仓库和 README：

- 后端：Go, Gin, Wire, Ent, PostgreSQL, Redis
- 前端：Vue 3, Vite, Pinia, Vue Router, TailwindCSS
- 部署：Docker Compose、systemd、单二进制安装

## 4. 整体架构视角

可以把系统拆成 6 个大块：

```text
浏览器前端
    |
    v
Gin HTTP API + Embedded Frontend
    |
    v
Handler / Middleware 层
    |
    v
Service 层
    |
    +--> Repository + Ent/Postgres
    +--> Redis Cache / Lock / Snapshot
    +--> Upstream HTTP Clients
    +--> Background Workers
```

系统的关键并不在 CRUD，而在几个“高动态”的运行时子系统：

- 网关兼容层
- 账号调度层
- 计费与配额层
- 监控与后台任务层

## 5. 代码分层概览

后端目录结构基本反映了设计分层：

```text
backend/cmd/server            应用入口
backend/internal/config       配置加载与校验
backend/internal/server       HTTP server、router、middleware
backend/internal/handler      HTTP handler
backend/internal/service      核心业务逻辑
backend/internal/repository   数据访问、缓存、外部基础设施封装
backend/internal/domain       领域常量和领域定义
backend/ent                   ORM 生成代码
backend/ent/schema            数据模型 schema
backend/migrations            SQL 迁移
backend/internal/pkg          协议适配、HTTP、OAuth、日志等通用能力
```

这是比较标准的“分层单体”结构，但服务层内部已经出现明显的子系统化趋势。

## 6. 系统核心能力

从代码和 README 看，Sub2API 的核心能力可以概括为：

### 6.1 网关兼容

- Claude 风格 `/v1/messages`
- OpenAI 风格 `/v1/responses`、`/chat/completions`、`/images/generations`、`/images/edits`
- Gemini 原生 `/v1beta/models/...`
- `/responses`、`/chat/completions` 这类无 `/v1` 前缀别名
- `backend-api/codex/responses` 直连别名
- antigravity 平台专用路由

说明系统不是只代理一种上游协议，而是在做多协议输入兼容和多平台输出转发。

### 6.2 账号调度

- 一个分组可关联多个上游账号
- 账号有平台、类型、优先级、并发、限流、状态等属性
- 支持 sticky session、负载感知、临时不可调度、过载退避

这意味着“账号池”而不是“单账号直连”才是系统的基础运行模型。

### 6.3 商业化能力

- 用户余额
- API Key 配额
- 分组倍率
- 订阅配额
- 支付与充值
- 邀请返利

这部分已经不是附属模块，而是平台业务主线之一。

### 6.4 运维与监控

- 仪表盘
- 请求错误与上游错误日志
- 实时并发和流量
- 聚合统计
- 定时测试
- 渠道监控
- 备份
- 在线更新
- 自定义首页 / 自定义 iframe 页面配置

说明该系统设计目标是“长期运营的平台软件”，而不是只供开发调试的代理工具。

## 7. 架构判断

从整体上看，Sub2API 适合被定义为：

> 一个以网关转发为核心、以调度和计费为骨架、以后台运营能力为补强的分层单体平台。

它不是微服务架构，也不是纯 DDD 实现，而是非常务实的工程化单体：

- 用 Wire 做编译期依赖注入
- 用 Ent 管理结构化数据
- 用 Redis 承载缓存、限流、调度快照和会话状态
- 把复杂性集中在 service 层

这类架构的优点是：

- 交付简单
- 功能集中
- 对单团队维护友好
- 调度与计费逻辑不需要跨服务分布式事务

缺点也明显：

- `service` 层体量很大
- 单体进程职责偏多
- 某些核心服务已经非常复杂，维护门槛高

后面几份文档会详细展开这些问题。
