# 前端与部署调研

## 1. 前端定位

前端位于 `frontend/`，是一个 Vue 3 单页应用，既服务普通用户，也服务管理员。

它不是独立 SaaS 前端，而是与后端强耦合的控制台：

- 登录、注册、OAuth、TOTP
- 用户控制台
- 管理后台
- 支付与订阅
- 渠道与监控配置
- setup 向导

## 2. 技术栈

根据 [frontend/package.json](/Users/gaorx/Works/my/sub2api/frontend/package.json:1)：

- Vue 3
- Vite
- Pinia
- Vue Router
- Vue I18n
- TailwindCSS
- Vitest

附加组件较多，说明前端不只是表单页：

- chart.js
- vue-chartjs
- @tanstack/vue-virtual
- driver.js
- axios
- marked
- Stripe / Airwallex SDK

## 3. 前端目录结构

主要结构：

```text
frontend/src/api          API 调用封装
frontend/src/components   组件
frontend/src/composables  组合式逻辑
frontend/src/stores       Pinia store
frontend/src/views        页面级视图
frontend/src/router       路由
frontend/src/i18n         国际化
frontend/src/utils        工具函数
```

这是典型的 Vue 业务应用结构。

## 4. 启动与初始化

入口在 [frontend/src/main.ts](/Users/gaorx/Works/my/sub2api/frontend/src/main.ts:1)。

前端启动流程：

```text
bootstrap
  -> 初始化主题 class
  -> createApp
  -> 安装 Pinia
  -> 从后端注入配置初始化 app store
  -> 初始化 i18n
  -> 安装 router 与 i18n
  -> router ready 后 mount
  -> mount
```

关键点是：

- 前端在 mount 前读取后端注入的 `window.__APP_CONFIG__`
- 网站标题和公共设置在首屏就能生效
- 主题也会在应用挂载前根据本地设置或系统偏好预先写入 `html.dark`

这和纯静态 SPA 不同，说明它被设计为“由后端托管并注入运行配置”的应用。

## 5. 路由结构

路由定义在 [frontend/src/router/index.ts](/Users/gaorx/Works/my/sub2api/frontend/src/router/index.ts:1)。

从路由可以看出前端同时覆盖四类页面：

1. setup 页面
2. 公共页面
3. 用户页面
4. 管理页面

这也对应了后端的四类 API 面。

## 6. 前后端集成方式

前后端集成不是完全独立部署式，而是两层关系并存：

### 6.1 API 调用

前端通过 `/api/v1/...` 调用后端业务 API。

### 6.2 后端首屏注入

在 `embed` 模式下，后端通过 [backend/internal/web/embed_on.go](/Users/gaorx/Works/my/sub2api/backend/internal/web/embed_on.go:1)：

- 读取嵌入的 `dist/index.html`
- 注入 `window.__APP_CONFIG__`
- 注入 CSP nonce
- 可根据设置刷新 HTML 缓存
- 支持用 `data/public` 下的本地文件覆盖嵌入资源

因此前端并非只是一堆静态资源，后端对首页 HTML 有运行时改写。

## 7. Setup 形态

项目支持首次安装 setup 流程。

后端判断是否需要 setup：

- 没有 `config.yaml`
- 没有 `.installed`

若需要：

- 可以启动 setup server
- 或在 Docker 下通过环境变量自动 setup

这意味着前端还承担“安装向导 UI”角色，而不是只在系统初始化完成后使用。

## 8. 部署形态

项目支持三种主要形态：

### 8.1 单二进制 / systemd

从 README 和 `deploy/install.sh` 可以看出，项目支持下载安装 release 二进制，并以 systemd 管理。

适合：

- 传统 Linux 服务器
- 想减少容器依赖的部署方式

### 8.2 Docker Compose

参考 [deploy/docker-compose.yml](/Users/gaorx/Works/my/sub2api/deploy/docker-compose.yml:1)。

Compose 方案包含：

- `sub2api`
- `postgres`
- `redis`

并且默认启用：

- `AUTO_SETUP=true`
- 环境变量初始化
- 数据卷持久化

这是当前最完整、最直接的部署方式。

### 8.3 Standalone Compose

仓库还提供 [deploy/docker-compose.standalone.yml](/Users/gaorx/Works/my/sub2api/deploy/docker-compose.standalone.yml:1)，只启动 `sub2api` 应用容器，把 PostgreSQL / Redis 作为外部依赖接入。

适合：

- 已有托管数据库与 Redis
- 只想容器化应用本体

### 8.4 本地开发形态

仓库同时保留 `frontend/` 和 `backend/` 独立开发结构，说明开发阶段可以：

- 单独跑前端 Vite
- 单独跑 Go 后端
- 最终在生产用嵌入式前端合并交付

## 9. 配置与数据目录

setup 代码表明配置与安装锁文件的数据目录优先级为：

1. `DATA_DIR`
2. `/app/data`
3. 当前目录

该目录会承载：

- `config.yaml`
- `.installed`

但要注意，嵌入式前端的本地覆盖目录不是 `DATA_DIR/public`，而是当前工作目录下固定的 `data/public`。两者职责不同：

- `DATA_DIR`：setup / 配置文件 / 安装锁
- `data/public`：覆盖嵌入式前端静态资源

这和 Docker volume 设计是对应的。

## 10. 嵌入式前端的工程意义

嵌入式前端方案有几个实际好处：

- 交付物简单，后端二进制即可提供完整 UI
- 避免前后端版本漂移
- 可以直接由后端注入公有配置
- CSP 管控更集中
- 可以基于设置动态扩展 `frame-src`，承载 iframe 页面与支付页面

代价是：

- 首页 HTML 已不是纯静态文件
- 前端构建与后端发布耦合更强

## 11. 部署架构关系

典型生产部署关系：

```text
Browser
  -> Reverse Proxy (optional)
  -> Sub2API server
      -> Postgres
      -> Redis
      -> Upstream AI providers
```

其中 Sub2API server 自己承担：

- HTTP API
- 静态前端服务
- 后台任务
- 调度控制面

## 12. 运行模式

项目存在至少两种运行模式：

- `standard`
- `simple`

`simple` 模式会弱化部分计费与校验逻辑，并在启动时自动补默认分组，适合更轻量的中继场景。

这说明后端本身支持“平台完整版”和“简化代理版”两种定位。

## 13. 自定义页面与 iframe 扩展

这部分在现有文档里容易被忽略，但从 README、`HomeView.vue`、`CustomPageView.vue` 和 CSP 注入逻辑可以确认，前端不仅是后台 UI，还支持：

- 自定义首页内容
- 用外部 URL 作为首页 iframe
- 在用户 / 管理侧边栏挂自定义 iframe 页面
- 通过后端设置动态扩展 `frame-src`

## 14. 前端与后端耦合度判断

耦合度较高，但这是合理耦合，不是坏味道：

- 前端强依赖后端配置注入
- 管理台深度依赖后端业务模型
- setup 页面直接对应后端初始化逻辑
- 支付、监控、渠道等页面与后端接口一一对应

这更像“一个完整平台的 Web Console”，而不是对外开放的独立前端产品。

## 15. 结论

前端和部署形态都服务于同一个目标：

> 让 Sub2API 以尽量低的部署复杂度，交付一个可直接运营的 AI 网关平台。

因此它选择了：

- Vue 单页应用做统一控制台
- 后端嵌入前端做统一交付
- Docker Compose 做最主流部署路径
- setup 向导和 auto setup 降低初始门槛

这套方案对自托管平台软件是成立的，而且和后端单体控制平面的设计保持一致。
