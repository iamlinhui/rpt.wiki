# Dashboard 管理面板

服务端内置 Web Dashboard，提供实时监控和管理功能。

---

## 开启方式

在 `server.yml` 中配置：

```yaml
dashboardPort: 8000
dashboardUser: admin
dashboardPassword: admin
```

启动服务端后访问 `http://服务器IP:8000`，输入账号密码即可。

设置 `dashboardPort: 0` 关闭 Dashboard。

## 功能概览

### 服务状态卡片

| 指标 | 说明 |
|------|------|
| 运行时间 | 服务端已运行时长 |
| 在线客户端 | 当前已连接的客户端数量 |
| 历史连接数 | 累计客户端连接次数 |
| 服务端口 | serverPort / httpPort / httpsPort |

### 客户端列表

| 列 | 说明 |
|----|------|
| ClientKey | 客户端授权密钥（截断显示，hover 查看完整） |
| 远程地址 | 客户端的 IP:Port |
| 连接时间 | 客户端建立连接的时间 |
| 代理端口 | TCP/UDP 端口 + HTTP 域名（带颜色标签） |
| 活跃会话 | 当前正在使用的代理会话数 |
| 流量 | 入站 ↑ / 出站 ↓ 总流量 |
| 流速 | 入站 ↑ / 出站 ↓ 实时流速（5 秒滑动窗口平均） |
| 操作 | 踢出按钮 |

### HTTP 域名绑定

| 列 | 说明 |
|----|------|
| 域名 | 已绑定的域名 |
| ClientKey | 绑定此域名的客户端 |
| 状态 | 在线 / 离线 |
| Token | 是否配置了 Basic Auth |

## 流量统计说明

| 方向 | 含义 | 示例 |
|------|------|------|
| **↑ 入站** | 外部用户 → rpt-server 的流量 | HTTP 请求、RDP 键盘鼠标输入 |
| **↓ 出站** | rpt-server → 外部用户 的流量 | HTTP 响应、RDP 屏幕画面 |

> 入站和出站流量不对等是正常的。例如 RDP 场景，入站（键鼠输入）远小于出站（屏幕画面）。HTTP 场景同理，请求体远小于响应体。

## 流速计算

使用 **5 秒滑动窗口** 计算平均流速：

- 维护一个 5 个 slot 的环形缓冲区，每秒一个 slot
- 每次数据传输时记录到当前秒的 slot
- 读取时取 5 个 slot 的平均值

空闲时流速自然归零。

## REST API

所有 API 需要 Basic Auth 认证（与 Dashboard 登录凭据一致）。

### GET /api/status

```json
{
  "uptime": 86400000,
  "uptimeText": "1d 0h 0m",
  "totalConnections": 42,
  "onlineClients": 3,
  "serverPort": 6167,
  "httpPort": 80,
  "httpsPort": 443,
  "dashboardPort": 8000
}
```

### GET /api/clients

```json
[
  {
    "channelId": "abc123...",
    "clientKey": "b0cc39c7-1b78-4ff6-9486-020399f569e9",
    "remoteAddress": "/1.2.3.4:52341",
    "connectTime": "2026-04-26 10:00:00",
    "tcpPorts": [4389, 7379],
    "udpPorts": [4389],
    "domains": ["test.domain.com"],
    "activeSessions": 5,
    "bytesIn": 1048576,
    "bytesOut": 2097152,
    "bytesInText": "1.0 MB",
    "bytesOutText": "2.0 MB",
    "speedIn": 13200,
    "speedOut": 5600,
    "speedInText": "12.9 KB/s",
    "speedOutText": "5.5 KB/s"
  }
]
```

### DELETE /api/clients/{channelId}

```json
{
  "success": true,
  "message": "Client disconnected"
}
```

### GET /api/domains

```json
[
  {
    "domain": "test.domain.com",
    "clientKey": "b0cc39c7-...",
    "online": true,
    "token": true
  }
]
```

## 自动化监控

结合 REST API，可以实现自动化监控：

```bash
# 检查服务状态
curl -u admin:admin http://localhost:8000/api/status

# 获取在线客户端
curl -u admin:admin http://localhost:8000/api/clients

# 踢出客户端
curl -u admin:admin -X DELETE http://localhost:8000/api/clients/{channelId}
```

## 安全建议

| 建议 | 说明 |
|------|------|
| 修改默认密码 | 不要使用 `admin/admin` |
| 限制访问 IP | 使用防火墙限制 Dashboard 端口仅内网可访问 |
| 使用反向代理 | 通过 Nginx/Caddy 加上 HTTPS 再暴露 |
| 关闭不用的功能 | 不需要时设置 `dashboardPort: 0` |

