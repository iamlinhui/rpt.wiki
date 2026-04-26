# RPT - Reverse Proxy Tool

**RPT** 是一款基于 Netty 的高性能内网穿透工具，通过在公网服务器与内网客户端之间建立 SSL 加密隧道，将内网服务暴露到公网。

---

## 📖 文档导航

| 文档 | 说明 |
|------|------|
| [快速开始](Quick-Start) | 5 分钟上手，从零到运行 |
| [服务端配置](Server-Configuration) | server.yml 完整参数说明 |
| [客户端配置](Client-Configuration) | client.yml 完整参数说明 |
| [部署指南](Deployment-Guide) | Docker / Systemd / Windows 服务 / 生产环境部署 |
| [Dashboard 管理面板](Dashboard) | Web 管理面板使用与 REST API |
| [Go 客户端](Go-Client) | Go 轻量级客户端编译与使用 |
| [桌面客户端](Desktop-Client) | GUI 桌面客户端使用说明 |
| [SSL 证书](SSL-Certificates) | 证书生成、分发与替换 |
| [架构设计](Architecture) | 项目架构、协议设计与技术细节 |
| [常见问题](FAQ) | 常见问题与排查指南 |

---

## ✨ 功能特性

| 特性 | 说明 |
|------|------|
| 🔌 **TCP 代理** | RDP 远程桌面、SSH、FTP、数据库等任何 TCP 协议 |
| 📡 **UDP 代理** | DNS 转发、游戏服务器等 UDP 协议 |
| 🌐 **HTTP 端口复用** | 多客户端共用 80/443 端口，域名路由 |
| 🔒 **SSL 双向认证** | mTLS 双向证书验证，数据加密传输 |
| 🌍 **IP 地域过滤** | MaxMind GeoIP 国家级访问限制 |
| 🔑 **Token 端口授权** | 每个客户端独立密钥 + 端口范围限制 |
| ⬆️ **协议升级** | WebSocket / HTTP2 自动支持 |
| 📊 **Dashboard** | 实时监控面板（流量/流速/踢出） |
| ⚡ **零拷贝传输** | ByteBuf retainedSlice 堆外内存直传 |
| 🔄 **断线自动重连** | 指数退避 + 心跳保活 |
| 🖥️ **桌面客户端** | Wails GUI，开箱即用 |
| 🐳 **Docker** | 一键容器化部署 |
| 🐹 **Go 客户端** | 轻量级，无需 JVM |

---

## 🏗️ 技术栈

| 组件 | 技术 |
|------|------|
| 服务端 | Java 8+, Netty 4.1, Protostuff, OpenSSL |
| Java 客户端 | Java 8+, Netty 4.1 |
| Go 客户端 | Go 1.20+ |
| 桌面客户端 | Wails (Go + Web) |
| IP 地域库 | MaxMind GeoIP2 |

---

## 📦 项目结构

```
rpt/
├── rpt-base/          # 公共模块（协议、编解码、工具类）
├── rpt-server/        # 服务端（部署在公网服务器）
├── rpt-client/        # Java 客户端（部署在内网）
├── rpt-client-go/     # Go 客户端（轻量级替代）
├── rpt-desktop/       # JavaFX 桌面客户端
├── rpt-desktop-go/    # Wails 桌面客户端
└── doc/               # 文档资源
```

