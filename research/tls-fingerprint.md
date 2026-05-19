# Sub2API 中的 TLS 指纹调研

## 1. 总体结论

Sub2API 里的 “TLS 指纹” 不是业务指纹，也不是浏览器 JS 层的指纹，而是：

> 在 TLS 握手阶段模拟特定客户端的 `ClientHello` 特征，让上游看到的连接更像某个真实客户端。

这个项目里它的主要目标是：

- 模拟 Claude Code / Node.js 客户端的 TLS 握手特征
- 降低某些上游基于 TLS 指纹做风控、差异化处理或识别第三方请求的概率
- 在代理场景下也保持一致的 TLS 握手形态

---

## 2. TLS 指纹是什么

TLS 指纹本质上是：

- TLS 版本
- cipher suites 顺序
- supported groups / curves
- signature algorithms
- ALPN
- extensions 顺序
- GREASE
- key share

这些参数组合起来，会形成：

- JA3
- JA4

之类的 TLS 握手指纹。

不同客户端（Chrome、Node.js、curl、Go 默认客户端）在 TLS 握手时的这些参数顺序和内容并不完全一样，所以服务端可以据此判断请求像谁发的。

---

## 3. 在这个项目里要解决什么问题

从代码注释和实现可以明确看出，Sub2API 引入 TLS 指纹主要是为了：

1. 模拟 Claude Code / Node.js 的握手
2. 让某些 Anthropic / Claude 相关账号的流量更接近官方客户端
3. 降低上游把请求识别成“非官方客户端 / 第三方代理”的概率

在代码中最直接的说明来自：

- [backend/internal/pkg/tlsfingerprint/dialer.go](/Users/gaorx/Works/my/sub2api/backend/internal/pkg/tlsfingerprint/dialer.go:1)
- [backend/ent/schema/tls_fingerprint_profile.go](/Users/gaorx/Works/my/sub2api/backend/ent/schema/tls_fingerprint_profile.go:1)

其中明确写了：

- 默认值来自 Claude Code / Node.js 24.x 抓包
- 模板用于模拟特定客户端的 TLS 握手特征

所以它主要是一个：

> 面向上游风控与客户端拟态的连接层能力。

---

## 4. 哪些请求路径会用到

TLS 指纹不是全局默认启用，而是按 account 决定。

相关逻辑在：

- [backend/internal/service/account.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/account.go:1387)

有两个关键方法：

- `IsTLSFingerprintEnabled()`
- `GetTLSFingerprintProfileID()`

说明：

- 只有当 account 打开 `enable_tls_fingerprint` 时才启用
- 可选绑定某个 profile id

在实际发请求时，`GatewayService` / `HTTPUpstream` 会根据 account 决定是否调用：

- `Do()`
- 或 `DoWithTLS()`

这意味着 TLS 指纹是：

> 账号级能力，而不是整站统一策略。

---

## 5. 运行时结构

这套能力的运行时链路大致是：

```text
Account
 -> TLSFingerprintProfileService.ResolveTLSProfile(account)
 -> tlsfingerprint.Profile
 -> http_upstream.buildUpstreamTransportWithTLSFingerprint()
 -> Transport.DialTLSContext
 -> utls 握手
 -> Upstream
```

也就是说，它并不修改 HTTP 层 header，而是直接接管：

- TCP 连接后的 TLS 握手过程

---

## 6. 核心实现模块

### 6.1 Profile 数据结构

定义在：

- [backend/internal/pkg/tlsfingerprint/dialer.go](/Users/gaorx/Works/my/sub2api/backend/internal/pkg/tlsfingerprint/dialer.go:19)

`Profile` 包含：

- `CipherSuites`
- `Curves`
- `PointFormats`
- `EnableGREASE`
- `SignatureAlgorithms`
- `ALPNProtocols`
- `SupportedVersions`
- `KeyShareGroups`
- `PSKModes`
- `Extensions`

这些就是构成 TLS 指纹的主要参数。

### 6.2 Profile 持久化模型

领域模型在：

- [backend/internal/model/tls_fingerprint_profile.go](/Users/gaorx/Works/my/sub2api/backend/internal/model/tls_fingerprint_profile.go:1)

数据库 schema 在：

- [backend/ent/schema/tls_fingerprint_profile.go](/Users/gaorx/Works/my/sub2api/backend/ent/schema/tls_fingerprint_profile.go:1)

这说明 TLS 指纹不是硬编码一套，而是支持后台维护模板。

### 6.3 Profile 服务

管理服务在：

- [backend/internal/service/tls_fingerprint_profile_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/tls_fingerprint_profile_service.go:1)

它负责：

- CRUD 模板
- 本地热缓存
- Redis 缓存与失效通知
- 把模板转换成运行时 `tlsfingerprint.Profile`
- 根据 account 解析最终 profile

### 6.4 上游传输层接入

接入点在：

- [backend/internal/repository/http_upstream.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/http_upstream.go:776)

关键函数：

- `buildUpstreamTransportWithTLSFingerprint`

它会创建一个 `http.Transport`，但不走默认 TLS，而是覆盖：

- `DialTLSContext`

这意味着 TLS 握手完全由自定义 dialer 接管。

---

## 7. 用了什么库实现

最核心的库是：

- `github.com/refraction-networking/utls`

在代码里以：

- `utls "github.com/refraction-networking/utls"`

引入。

`uTLS` 的作用是：

- 允许自定义 `ClientHello`
- 模拟不同客户端的 TLS 握手特征
- 比标准库 `crypto/tls` 更适合做指纹拟态

此外还用了：

- `golang.org/x/net/proxy`

用途：

- 在 SOCKS5 代理下先建隧道，再做自定义 TLS 握手

也就是说：

- `utls` 负责“像谁”
- `x/net/proxy` 负责“怎么穿过代理”

---

## 8. 支持哪些连接场景

Sub2API 的 TLS 指纹实现并不只支持直连，还支持代理链路。

### 8.1 直连

使用：

- `NewDialer`

流程：

```text
TCP Dial
 -> utls TLS Handshake
```

### 8.2 HTTP / HTTPS 代理

使用：

- `NewHTTPProxyDialer`

流程：

```text
TCP 连接代理
 -> 发送 CONNECT
 -> 建立 tunnel
 -> 在 tunnel 上做 utls 握手
```

### 8.3 SOCKS5 代理

使用：

- `NewSOCKS5ProxyDialer`

流程：

```text
SOCKS5 建 tunnel
 -> 在 tunnel 上做 utls 握手
```

这很重要，因为如果只在直连时能保留指纹，而走代理时退回默认 TLS，那这个功能就不完整了。Sub2API 明显考虑到了这点。

---

## 9. 默认模板是什么

在 [backend/internal/pkg/tlsfingerprint/dialer.go](/Users/gaorx/Works/my/sub2api/backend/internal/pkg/tlsfingerprint/dialer.go:55) 里可以看到：

- 默认模板来自 Claude Code / Node.js 24.x 抓包
- 注释里甚至给了 JA3 / JA4 值

这意味着系统内置的默认目标不是 Chrome，也不是 Go 标准库，而是：

> Node.js / Claude Code 风格的 TLS 握手。

这是和业务目标高度匹配的。

---

## 10. account 如何启用

账号上有两个相关配置：

### 10.1 `enable_tls_fingerprint`

作用：

- 是否启用 TLS 指纹伪装

### 10.2 `tls_fingerprint_profile_id`

作用：

- 绑定某个后台维护的模板

如果启用了 TLS 指纹但没有绑定 profile：

- 会退回到内置默认 profile

如果 profile id 是 `-1`：

- 代码支持随机选择一个 profile

这个设计说明：

- 默认值够用
- 但也允许按账号做精细化差异

---

## 11. ResolveTLSProfile 的逻辑

在 [backend/internal/service/tls_fingerprint_profile_service.go](/Users/gaorx/Works/my/sub2api/backend/internal/service/tls_fingerprint_profile_service.go:177)：

逻辑大致是：

1. 如果 account 没启用 TLS 指纹
   - 返回 `nil`
2. 如果启用了且绑定了 profile id
   - 从本地缓存取 profile
3. 如果 profile id 是 `-1`
   - 随机选一个 profile
4. 否则
   - 返回内置默认 profile

因此：

- `nil` 表示完全不用 TLS 指纹
- 非 nil 表示接管握手

---

## 12. 如何接入 http.Transport

在 [backend/internal/repository/http_upstream.go](/Users/gaorx/Works/my/sub2api/backend/internal/repository/http_upstream.go:792) 中：

如果启用 TLS 指纹：

- 创建 `http.Transport`
- 关闭默认 TLS 路径
- 重写 `DialTLSContext`

并根据代理类型分别接不同 dialer：

- 直连 -> `tlsfingerprint.NewDialer`
- socks5 -> `tlsfingerprint.NewSOCKS5ProxyDialer`
- http/https -> `tlsfingerprint.NewHTTPProxyDialer`

这说明它不是在 `RoundTripper` 层 patch header，而是：

> 在连接建立阶段换了一条自定义握手路径。

---

## 13. 与普通代理请求的区别

如果不开 TLS 指纹：

- 走标准 `http.Transport`
- TLS 行为由 Go 默认实现决定

如果开 TLS 指纹：

- 走 `utls`
- `ClientHello` 顺序和字段变成 profile 指定值

差别不在 HTTP 语义，而在：

- TLS 握手层

---

## 14. 为什么这能帮助“像官方客户端”

很多上游风控或客户端识别会看：

- User-Agent
- header 模式
- 行为特征
- TLS 指纹

如果只改 User-Agent，不改 TLS，仍然可能被识别成：

- Go 默认客户端
- 第三方中继

而 Sub2API 在其他链路里已经有：

- header 拟态
- system prompt / billing block 拟态
- session / fingerprint 拟态

TLS 指纹就是把“连接层”这块补齐。

所以它完成的是：

> 把“看起来像官方客户端”从 HTTP 层延伸到 TLS 握手层。

---

## 15. Redis 在这里的作用

TLS 指纹本身不依赖 Redis 才能生效，但模板管理有缓存。

相关 key：

- `tls_fingerprint_profiles`
- `tls_fingerprint_profiles_updated`

作用：

- 缓存 profile 列表
- 多实例 Pub/Sub 刷新

因此：

- TLS 握手逻辑在本地内存和 `utls`
- 模板分发和刷新在 Redis

---

## 16. 管理能力

后台支持：

- 创建模板
- 更新模板
- 删除模板
- 绑定到 account

这些都由：

- `TLSFingerprintProfileService`
- repository
- Redis cache

共同完成。

因此它不是“开发时写死的实验功能”，而是产品化能力。

---

## 17. 这项功能的边界

它能做的：

- 改 TLS 握手特征
- 更接近特定客户端
- 在代理链路中保持自定义握手

它不能保证的：

- 绝对绕过所有风控
- 完整等价于官方客户端所有行为
- 替代 header、session、prompt、请求模式上的其他拟态逻辑

也就是说，TLS 指纹只是“拟态链路”中的一环。

---

## 18. 结论

Sub2API 的 TLS 指纹能力可以概括为：

> 基于 `utls` 的账号级 TLS 握手拟态系统，用于把上游连接伪装成 Claude Code / Node.js 风格客户端，并支持直连、HTTP 代理和 SOCKS5 代理三种链路。

它完成的核心功能是：

- 自定义 `ClientHello`
- 支持可配置 profile
- 通过 `http.Transport.DialTLSContext` 接入
- 在运行时按 account 动态启用

从工程角度看，这项能力已经做成了完整子系统：

- 数据模型
- 管理服务
- Redis 缓存
- 热路径解析
- 传输层接入

