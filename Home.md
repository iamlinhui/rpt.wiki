# RPT - Reverse Proxy Tool

**RPT** 是一款基于 Netty 的高性能内网穿透 / 反向代理 / 正向代理工具，通过在公网服务器与内网客户端之间建立 SSL 双向认证（mTLS）加密隧道，将内网服务暴露到公网；支持 TCP/UDP 上层协议、HTTP 域名复用与 SOCKS5 动态代理，内置 Dashboard 监控面板。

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
| 🔌 **TCP 代理** | 支持任何 TCP 上层协议：RDP 远程桌面、SSH、FTP、数据库连接等 |
| 📡 **UDP 代理** | 支持任何 UDP 上层协议：DNS 转发、游戏服务器代理等 |
| 🌐 **HTTP 端口复用** | 多个客户端共用服务端 HTTP 端口，通过域名区分路由 |
| 🧦 **SOCKS5 动态代理** | 标准 SOCKS5 协议代理，目标地址由客户端按连接动态指定，支持账密认证 |
| 🔒 **SSL 双向认证** | 客户端与服务端双向 SSL 验证，数据加密传输 |
| 🌍 **IP 地域过滤** | 基于 MaxMind GeoIP 数据库限制访问来源国家 |
| 🔑 **Token 授权** | 每个客户端独立密钥，可限制端口绑定范围 |
| ⬆️ **协议升级** | HTTP 请求支持升级为 WebSocket、HTTP/2 |
| 📊 **Dashboard** | 内置 Web 管理面板，实时监控在线客户端、流量统计、流速监控 |
| ⚡ **零拷贝传输** | 基于 Netty ByteBuf retainedSlice 全链路零拷贝，堆外内存直接转发 |
| 🔀 **多路复用 + 通道级背压** | k 条逻辑通道复用 n 条 TLS 隧道，per-channel 水位线缓冲区防止慢通道队头阻塞，PAUSE/RESUME 协议实现双向背压 |
| 🔄 **断线自动重连** | 客户端指数退避自动重连 + 心跳保活，网络波动后自动恢复隧道 |
| 🖥️ **桌面客户端** | 基于 Wails 的 GUI 桌面客户端，开箱即用 |
| 🐳 **Docker 部署** | 提供 Docker 镜像，一键启动 |
| 🐹 **Go 客户端** | 轻量级 Go 实现，无需 JVM 环境 |

---

## 🏗️ 技术栈

| 组件 | 技术 |
|------|------|
| 服务端 | Java 8+, Netty 4.1, Protostuff |
| Java 客户端 | Java 8+, Netty 4.1 |
| Go 客户端 | Go 1.20+ |
| 桌面客户端 | Wails (Go + Web 前端) |
| 序列化 | Protostuff / JSON |
| 配置文件 | YAML (SnakeYAML / Jackson) |
| 日志 | Logback |
| IP 地域库 | MaxMind GeoIP2 |
| 构建工具 | Maven / Go Modules |

---

## 📦 项目结构

```
rpt/
├── rpt-base/          # 基础模块 - 公共协议、编解码、工具类
├── rpt-server/        # 服务端 (Java) - 部署在公网服务器
├── rpt-client/        # 客户端 (Java) - 部署在内网机器
├── rpt-client-go/     # 客户端 (Go) - 轻量级 Go 实现
├── rpt-desktop-go/    # 桌面客户端 (Wails + Go)
└── doc/               # 文档资源
```

> Maven 聚合工程只构建 `rpt-base` / `rpt-server` / `rpt-client` 三个 Java 模块；`rpt-client-go` 与 `rpt-desktop-go` 为独立的 Go Module（通过 `go.work` 组织）。
