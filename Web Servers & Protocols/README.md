# Web Servers & Protocols 漏洞集合

> Web 服务器与网络协议层漏洞集中收纳目录（基础设施层）。Web 应用 / 面板 / CMS 漏洞见 `Web Applications`。

| 目录 | 漏洞 / 产品 | 类型 | 严重度 |
|------|------------|------|--------|
| [CVE-2026-42945 NGINX Rift](CVE-2026-42945%20NGINX%20Rift/README.md) | NGINX rewrite 模块：分配按原文长度 / 复制按转义展开 → 远程堆溢出 | 堆溢出 DoS / RCE | 官方 medium（第三方 9.2） |
| [CVE-2026-49975 HTTP2 Bomb](CVE-2026-49975%20HTTP2%20Bomb/README.md) | HTTP/2 协议：HPACK 索引放大 + `WINDOW_UPDATE` 停滞 → 多服务器（nginx / Apache / IIS / Envoy / Pingora）DoS | 协议级 DoS | 无 CVSS |
| [CVE-2026-123007 NGINX2Root](CVE-2026-123007%20NGINX2Root/README.md) | NGINX HTTP/2：流量控制整数下溢 → 堆越界读写 → worker 权限未认证 RCE，结合内核洞可容器逃逸（2.4.55 起的官方版本，修复 1.30.7/1.31.9） | HTTP/2 整数下溢 RCE | CVSS 8.1 |
| [CVE-2026-119618 Apache HTTP2 RCE](CVE-2026-119618%20Apache%20HTTP2%20RCE/README.md) | Apache httpd `mod_http2`：`assign_headers()` 写共享 stream 表 → APR pool 并发分配竞态 → 堆破坏 / RCE（2.4.55–2.4.70，修复 2.4.71） | 竞态堆破坏 RCE | CVSS 8.1 |
| [CVE-2026-123158 OpenSSH SSHole](CVE-2026-123158%20OpenSSH%20SSHole/README.md) | OpenSSH on musl/Alpine（无 PAM）：`crypt()` 超长密码返回 `*` 标记 → 锁定账户任意长密码认证绕过 → root（< 10.6p2） | 认证绕过 | CVSS 8.1 |

## 2026-12 微软 IIS 三连（补丁日 / 带外更新）

> 2026 年 12 月微软补丁周期内集中修复的三个 IIS 生态高危漏洞，均有公开 PoC，其中 NemesIIS 与 IIS 访问绕过已发现在野利用。

| 目录 | 漏洞 / 根因 | 严重度 |
|------|------------|--------|
| [CVE-2026-142748 NemesIIS](CVE-2026-142748%20NemesIIS/README.md) | .NET Framework ASP.NET 运行时编译：`#ExternalSource` 文件名未转义 + 旧式路径处理 + 无 Cookie 会话走私 → 单条 GET 预认证 RCE，默认站点通杀（< 12-08 .NET 更新） | CVSS 9.8 / 已入 KEV 级别在野 |
| [CVE-2026-105519 IIS Access Bypass](CVE-2026-105519%20IIS%20Access%20Bypass/README.md) | IIS 路径等价：授权判断用原始路径、资源定位用规范化路径 → 访问限制绕过 → 读 web.config + 伪造 ViewState RCE（12-10 带外补丁） | CVSS 8.1 / CISA KEV |
| [CVE-2026-145705 IIS2Bleed](CVE-2026-145705%20IIS2Bleed/README.md) | http.sys 多段 Range 计数时序缺陷 → 未认证越界读泄露 web.config/machineKey，显式 machineKey 站点可伪造 ViewState RCE，小分段可蓝屏（< 12-08 累积更新） | CVSS 7.5（研究团队按 RCE 评 9.8） |

## 免责声明

仅供**安全研究与授权测试**用途。请勿对未授权系统运行任何 PoC；始终遵循负责任的披露实践。
