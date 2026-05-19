# Sub2API 核心概念设计说明

## 1. 概览

Sub2API 的核心对象不是只有“账号”或“API Key”，而是一个分层对象链：

```text
User
  -> APIKey
  -> Group
  -> Channel
  -> Account
```

其中：

- `User`
  是平台用户。
- `APIKey`
  是用户对外消费的凭证。
- `Group`
  是权限、配额和产品边界。
- `Channel`
  是挂在 group 上的模型映射与定价层。
- `Account`
  是真实向上游发请求的账号资源。

这五个对象一起构成了系统的主业务骨架。

---

## 2. User

### 职责

`User` 是平台用户实体，不是上游账号。

它负责：

- 平台登录
- 余额
- 角色
- 通知偏好
- TOTP
- 可访问分组
- 所有 API Key、订阅、订单、身份绑定的归属主体

### 关键设计

- `User` 和 `Account` 完全分离
  - `User` 是“消费方”
  - `Account` 是“供给方”
- 一个用户可以有多个登录身份
  - email / GitHub / Google / WeChat / OIDC / LinuxDo
- 用户的可见范围通过 `allowed_groups` 控制

### 主要字段语义

- `email`
  登录邮箱
- `password_hash`
  登录密码哈希
- `role`
  `admin` 或 `user`
- `balance`
  余额
- `concurrency`
  用户并发上限
- `status`
  用户状态
- `totp_enabled`
  是否启用 2FA
- `signup_source`
  注册来源
- `rpm_limit`
  用户级 RPM 限制

### 在系统中的作用

User 是所有平台业务的根：

- API Key 归属它
- 订阅归属它
- 支付订单归属它
- 使用记录归属它
- 身份绑定归属它

---

## 3. APIKey

### 职责

`APIKey` 是用户真正拿去请求网关的凭证。

它负责：

- 鉴权
- 绑定 group
- IP 白名单/黑名单
- 总额度
- 5h / 1d / 7d 速率额度

### 设计意义

API Key 不是简单 token，而是一个“消费合同”：

- 谁可以用
- 能走哪个 group
- 能跑多快
- 能花多少钱
- 能在哪些 IP 上用

### 关键字段语义

- `key`
  对外展示或认证使用的 key
- `group_id`
  可选绑定 group
- `quota`
  总额度
- `quota_used`
  已使用额度
- `rate_limit_5h/1d/7d`
  三个固定窗口额度
- `usage_5h/1d/7d`
  当前窗口内的累计使用
- `window_5h_start/1d_start/7d_start`
  当前窗口起点

### 限制逻辑

API Key 的限制主要有两类：

1. 配额限制
   总额度是否用完。
2. 固定窗口速率限制
   5h / 1d / 7d 窗口是否超限。

判断逻辑是：

- 窗口没过期，比较 usage
- 窗口过期，usage 归零

### 在系统中的作用

API Key 决定“一个请求是否能进入系统”，以及进入后能挂在哪个 group 上。

---

## 4. Group

### 职责

`Group` 是系统最重要的“产品边界”和“策略边界”。

它同时承担：

- 用户权限范围
- 订阅范围
- 调度范围
- 计费倍率范围
- 模型能力范围
- RPM 约束范围

### 设计意义

`Group` 不是标签，也不是简单分组，而是：

> 一个带有平台约束、计费约束、模型约束和订阅约束的策略容器。

### 关键字段语义

- `platform`
  分组对应平台
- `rate_multiplier`
  分组倍率
- `subscription_type`
  `standard` 或 `subscription`
- `daily_limit_usd/weekly_limit_usd/monthly_limit_usd`
  订阅窗口额度
- `allow_image_generation`
  是否允许图片能力
- `claude_code_only`
  是否仅允许 Claude Code 客户端
- `model_routing`
  模型到账号的优先列表
- `supported_model_scopes`
  支持的模型范围
- `allow_messages_dispatch`
  OpenAI messages 是否允许调度到此 group
- `rpm_limit`
  分组级 RPM 上限

### Group 的主要职责边界

#### 对外

- 定义这个 group 下用户能看到什么、买什么、用什么

#### 对内

- 决定可选账号池
- 决定模型路由
- 决定计费倍率
- 决定限流与订阅策略

### 在系统中的作用

Group 是 API Key 和 Account 之间最关键的一层：

```text
APIKey -> Group -> Account
```

它把“消费侧”和“供给侧”连接起来。

---

## 5. Channel

### 职责

`Channel` 是挂在 group 上的一层“模型映射 + 定价 + 功能”策略层。

它负责：

- 把请求模型映射到真正上游模型
- 定义模型价格
- 定义按次/按 token/按图片的计费方式
- 定义哪些模型能用
- 给 group 提供业务功能配置

### 设计意义

如果说 `Group` 是产品边界，那么 `Channel` 就是：

> 该产品边界下的“商业路由与定价规则”。

### 关键字段语义

- `BillingModelSource`
  计费模型来源：
  - `requested`
  - `upstream`
  - `channel_mapped`
- `RestrictModels`
  是否只允许定价表中的模型
- `Features`
  功能摘要，用于展示
- `FeaturesConfig`
  功能配置 JSON
- `ModelMapping`
  模型映射表
- `ModelPricing`
  模型定价表
- `AccountStatsPricingRules`
  账号统计定价规则

### 核心设计点

#### 1. 模型映射

`channel` 可以把用户请求的模型：

- 原样透传
- 映射成另一个模型
- 再映射到上游实际模型

#### 2. 定价独立

同一个模型可在不同 channel 上有不同定价。

#### 3. 按平台隔离

channel 的缓存和查找逻辑明确区分 platform，避免跨平台同名模型冲突。

### 在系统中的作用

Channel 是“业务价格表 + 模型路由表”。

它不直接管理账号，但会影响：

- 选什么模型
- 怎么计费
- 能不能调这个模型
- 用哪个 billing source 记账

---

## 6. Account

### 职责

`Account` 是真正向上游 AI 服务发请求的资源单元。

它负责：

- 持有上游凭证
- 承载平台类型
- 表达可调度性
- 记录过载 / 限流 / 临时摘除状态
- 表达并发能力
- 表达模型映射和额外能力

### 设计意义

`Account` 是系统调度的最小物理单位。

一个请求最终要落到某个 account 上执行，所以它是系统的“供给侧实体”。

### 关键字段语义

- `platform`
  上游平台
- `type`
  凭证类型：
  - oauth
  - setup-token
  - apikey
  - upstream
  - bedrock
  - service_account
- `credentials`
  上游凭证
- `extra`
  额外策略和能力
- `concurrency`
  并发上限
- `priority`
  调度优先级
- `rate_multiplier`
  账号倍率
- `status`
  当前状态
- `schedulable`
  是否可调度
- `rate_limit_reset_at`
  429 冷却结束时间
- `overload_until`
  529 / overload 冷却结束时间
- `temp_unschedulable_until`
  临时不可调度结束时间
- `session_window_*`
  会话窗口控制字段

### 账号状态机

账号是否可以被调度，最终由 `IsSchedulable()` 裁决。

一个账号会因为以下任一条件而不可调度：

- 不 active
- `schedulable=false`
- 已过期且启用了自动暂停
- 正在 `overload_until` 冷却中
- 正在 `rate_limit_reset_at` 冷却中
- 正在 `temp_unschedulable_until` 冷却中
- 配额已超限

### 账号能力分层

#### 认证能力

- OAuth
- API Key
- Setup Token
- Bedrock
- Service Account

#### 平台能力

- Anthropic
- OpenAI
- Gemini
- Antigravity

#### 附加能力

- model mapping
- privacy mode
- web search emulation
- session masking
- codex CLI only
- WS v2
- custom base url

### 在系统中的作用

Account 是调度器最终要选中的对象。

它决定：

- 这一请求能不能发出去
- 发到哪里
- 并发能不能承受
- 被限制多久

---

## 7. 五者关系

### 7.1 逻辑链路

```text
User
  -> APIKey
  -> Group
  -> Channel
  -> Account
```

### 7.2 含义

- `User`
  是消费者。
- `APIKey`
  是消费者的凭证。
- `Group`
  是消费者能使用的产品边界。
- `Channel`
  是这个产品边界下的模型和价格策略。
- `Account`
  是真正执行请求的上游资源。

### 7.3 一次请求的真实落点

```text
用户请求
 -> APIKey 鉴权
 -> 绑定 Group
 -> 通过 Channel 决定模型/价格
 -> 由调度器选择 Account
 -> 转发上游
 -> 记录 UsageLog
```

---

## 8. 设计总结

这个系统的概念设计是比较清晰的：

- `User` 管理“谁在用”
- `APIKey` 管理“凭什么用、用多少”
- `Group` 管理“能用什么产品”
- `Channel` 管理“这个产品怎么定价、怎么映射模型”
- `Account` 管理“实际拿什么账号去调用上游”

最关键的不是某一个对象，而是它们的分层关系。

