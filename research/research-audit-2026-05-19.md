# 调研资料审校记录（2026-05-19）

## 1. 本轮已确认并修正的问题

### 1.1 文档链接绑定旧仓库路径

`research/` 下大量文档引用了旧的本地绝对路径 `/Users/gaorx/Repos/sub2api/...`，在当前工作区中会失效。

本轮已统一修正到当前仓库路径 `/Users/gaorx/Works/my/sub2api/...`，至少保证在当前环境下可点击跳转。

### 1.2 前端部署文档把两套目录机制混为一谈

[frontend-and-deployment.md](/Users/gaorx/Works/my/sub2api/research/frontend-and-deployment.md:1) 原先把 setup 数据目录和前端覆盖目录混在一起描述，这会误导后续改部署的人。

根据源码：

- `config.yaml` 和 `.installed` 走 `setup.GetDataDir()` 逻辑，优先级是 `DATA_DIR -> /app/data -> 当前目录`
- 嵌入式前端静态覆盖走 [backend/internal/web/embed_on.go](/Users/gaorx/Works/my/sub2api/backend/internal/web/embed_on.go:1) 中固定的 `data/public`

这两套目录现在已经在文档里拆开说明。

### 1.3 总览文档遗漏了部分实际暴露的网关入口

原有总览/后端架构文档提到了主路由，但遗漏了几类已经在代码中存在的入口：

- `/v1/images/edits`
- `/responses/*subpath`
- `GET /v1/responses` 与 `GET /responses`（Responses WebSocket）
- `/backend-api/codex/responses`
- `/antigravity/models`

这些遗漏会让人低估 OpenAI 兼容层和 Codex / Antigravity 适配面的范围，本轮已补上。

### 1.4 前端能力描述低估了 iframe / 自定义页面能力

原文提到了“嵌入式前端”，但没有明确点出这套系统还支持：

- 自定义首页内容
- 首页 iframe 模式
- 侧边栏自定义 iframe 页面
- 通过设置动态注入 CSP `frame-src`

这部分对“平台化能力”判断很关键，因此已经补到前端与总览文档中。

## 2. 本轮新增的缺口判断

下面这些主题在 `research/` 里不是完全没有提到，而是“已有零散信息，但还没有一份独立、收束的专题文档”：

- Auth Identity / Pending Auth / OAuth 渠道迁移体系
- 自定义页面、iframe、CSP 与前端设置注入机制
- 支付 provider instance / order 恢复 / webhook 恢复链路
- Channel / Available Channel / Channel Monitor 三套能力之间的关系
- OpenAI Responses WebSocket / openai_ws_v2 运行机制

如果后续还要继续扩展调研，我建议优先补这五块，因为它们都已经超出“普通 CRUD 后台”的范畴，而且对二次开发影响很大。

## 3. 本轮未判定为错误，但值得注意的点

### 3.1 大量代码链接仍是本地绝对路径

虽然本轮已经把旧路径改到当前工作区，但它们仍然是“机器绑定”的本地路径，不是仓库内可移植的相对链接。

这在当前 Codex / 本地终端环境里是可用的，但如果后面希望把这些调研文档直接推到 GitHub 或给其他人复用，建议再做一轮“绝对路径 -> 相对路径”的整理。

### 3.2 `service-inventory` 更像自动生成索引，不是人工校验文档

[service-inventory/README.md](/Users/gaorx/Works/my/sub2api/research/service-inventory/README.md:1) 从内容形态上看明显是自动生成的函数/方法清单，适合作为查阅入口，但不适合作为高置信度架构结论来源。

后续如果要引用其中结论，最好回到对应 `service` 源码再次确认。

## 4. 建议的后续补充顺序

1. 新增一份 `auth-identity-and-oauth-adoption.md`
2. 新增一份 `custom-pages-and-embedded-frontend.md`
3. 新增一份 `channel-and-monitoring-flow.md`
4. 新增一份 `openai-responses-ws.md`

这样能把目前最容易遗漏、但又最体现项目复杂度的部分补齐。
