# Sub2API 调研索引

本目录整理了对 `sub2api` 项目的代码级调研结果，重点覆盖后端架构、系统抽象、前端结构与部署运行形态。

文档列表：

- [project-overview.md](/Users/gaorx/Works/my/sub2api/research/project-overview.md)
  项目定位、技术栈、整体模块边界、核心能力概览。
- [backend-architecture.md](/Users/gaorx/Works/my/sub2api/research/backend-architecture.md)
  后端启动链路、依赖注入、HTTP 分层、核心请求路径、后台任务与基础设施。
- [system-abstractions.md](/Users/gaorx/Works/my/sub2api/research/system-abstractions.md)
  领域对象、核心关系、调度/计费/风控/支付等抽象模型。
- [core-concepts.md](/Users/gaorx/Works/my/sub2api/research/core-concepts.md)
  `User / APIKey / Group / Channel / Account` 等核心概念的职责边界、状态机与相互关系。
- [database-schema.md](/Users/gaorx/Works/my/sub2api/research/database-schema.md)
  主业务数据库表结构、字段含义、表间关联与迁移补充说明。
- [schema-and-migration-workflow.md](/Users/gaorx/Works/my/sub2api/research/schema-and-migration-workflow.md)
  开发期如何修改 `ent/schema`、如何新增 migration、启动时如何自动执行迁移，以及 schema 演进工作流。
- [dev-change-workflow.md](/Users/gaorx/Works/my/sub2api/research/dev-change-workflow.md)
  日常开发改动时，各层代码通常如何联动修改，以及常见容易漏掉的步骤。
- [codegen-and-wire.md](/Users/gaorx/Works/my/sub2api/research/codegen-and-wire.md)
  Ent 代码生成和 Wire 依赖注入装配链路的设计与开发期使用方式。
- [redis-design.md](/Users/gaorx/Works/my/sub2api/research/redis-design.md)
  后端对 Redis 的使用方式、key 命名、数据结构、TTL、分布式锁与运行时状态设计。
- [rate-limit-and-throttling.md](/Users/gaorx/Works/my/sub2api/research/rate-limit-and-throttling.md)
  系统如何对上游 account、消费者和请求路径实施限速、冷却、并发门控与平台特化约束。
- [billing-flow.md](/Users/gaorx/Works/my/sub2api/research/billing-flow.md)
  用户计费的完整流程：费用计算、usage log、扣费、订阅/余额/API Key/account 联动与缓存回写。
- [billing-state-machine.md](/Users/gaorx/Works/my/sub2api/research/billing-state-machine.md)
  计费过程中各对象的状态机与状态转移。
- [billing-data-flow.md](/Users/gaorx/Works/my/sub2api/research/billing-data-flow.md)
  从上游响应到 usage log、扣费、缓存回写和通知的数据流。
- [request-to-account-flow.md](/Users/gaorx/Works/my/sub2api/research/request-to-account-flow.md)
  用户请求进入网关后如何被路由、调度、代理到上游 account，以及使用到的技术和库。
- [tls-fingerprint.md](/Users/gaorx/Works/my/sub2api/research/tls-fingerprint.md)
  TLS 指纹是什么、解决什么问题、如何配置，以及 `utls` + `http.Transport` 的实现方式。
- [service-inventory/README.md](/Users/gaorx/Works/my/sub2api/research/service-inventory/README.md)
  `backend/internal/service` 的 Service、方法、包级函数与辅助 receiver 方法清单。
- [frontend-and-deployment.md](/Users/gaorx/Works/my/sub2api/research/frontend-and-deployment.md)
  前端结构、前后端集成方式、嵌入式前端、初始化与部署方式。
- [auth-identity-and-pending-oauth.md](/Users/gaorx/Works/my/sub2api/research/auth-identity-and-pending-oauth.md)
  认证身份体系、canonical identity / channel identity、pending OAuth 工作流与 OIDC/WeChat 特化逻辑。
- [payment-subsystem.md](/Users/gaorx/Works/my/sub2api/research/payment-subsystem.md)
  支付 provider instance、订单生命周期、resume token、webhook、履约与退款体系。
- [ops-observability.md](/Users/gaorx/Works/my/sub2api/research/ops-observability.md)
  Ops 监控、指标采集、预聚合、告警、重试、系统日志与实时 WebSocket 推送。
- [openai-responses-websocket.md](/Users/gaorx/Works/my/sub2api/research/openai-responses-websocket.md)
  OpenAI Responses WebSocket v2 / Realtime 入口、协议决策、relay、continuation 与 usage 采集。
- [background-workers-and-lifecycle.md](/Users/gaorx/Works/my/sub2api/research/background-workers-and-lifecycle.md)
  Wire 启动的常驻 worker、runtime reload、分布式 leader lock 与 graceful shutdown 设计。
- [research-audit-2026-05-19.md](/Users/gaorx/Works/my/sub2api/research/research-audit-2026-05-19.md)
  本轮对调研资料的审校结果：已修正的问题、确认的遗漏点，以及建议后续补充的专题。

建议阅读顺序：

1. `project-overview.md`
2. `backend-architecture.md`
3. `system-abstractions.md`
4. `core-concepts.md`
5. `database-schema.md`
6. `schema-and-migration-workflow.md`
7. `dev-change-workflow.md`
8. `codegen-and-wire.md`
9. `redis-design.md`
10. `rate-limit-and-throttling.md`
11. `billing-flow.md`
12. `billing-state-machine.md`
13. `billing-data-flow.md`
14. `request-to-account-flow.md`
15. `tls-fingerprint.md`
16. `service-inventory/README.md`
17. `frontend-and-deployment.md`
18. `auth-identity-and-pending-oauth.md`
19. `payment-subsystem.md`
20. `background-workers-and-lifecycle.md`
21. `ops-observability.md`
22. `openai-responses-websocket.md`
23. `research-audit-2026-05-19.md`
