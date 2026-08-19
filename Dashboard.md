# Dashboard 管理面板

服务端内置 Web Dashboard，提供实时监控和管理功能。

---

## 开启方式

在 `server.yml` 中配置：

```yaml
dashboardPort: 7476
dashboardUser: admin
dashboardPassword: admin
```

启动服务端后访问 `http://服务器IP:7476`，在登录页输入账号密码即可进入。设置 `dashboardPort: 0` 关闭 Dashboard。

> 若 `dashboardUser` 留空，则跳过鉴权直接放行（仅建议内网调试使用）。

## 鉴权机制

Dashboard 采用 **表单登录 + 签名 Cookie** 鉴权（非 HTTP Basic）：

- 浏览器访问任意页面未登录时，服务端返回登录页（`static/login.html`）
- 提交账号密码（表单字段 `user` / `pass`，标记字段 `RPT_LOGIN`）后，服务端校验通过即下发 `RPT_SESS` 会话 Cookie
- Cookie 值格式 `exp.nonce.sig`，其中 `sig = HMAC-SHA256(账号:密码, exp.nonce)`，常量时间比较，有效期 7 天
- Cookie 属性：`HttpOnly`、`SameSite=Lax`、`Path=/`
- 后续请求携带有效 `RPT_SESS` Cookie 即视为已登录

## 功能概览

### 服务状态卡片

| 指标 | 说明 |
|------|------|
| 运行时间 | 服务端已运行时长 |
| 在线客户端 | 当前已连接的客户端数量 |
| 历史连接数 | 累计客户端连接次数 |
| 服务端口 | serverPort / httpPort / dashboardPort |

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
| Token | 是否配置了认证 |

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

所有 API 需携带有效登录 Cookie（与 Dashboard 登录一致）；未登录将返回登录页。

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/status` | 服务状态 |
| GET | `/api/clients` | 在线客户端列表 |
| DELETE | `/api/clients/{channelId}` | 踢出指定客户端 |
| GET | `/api/domains` | HTTP 域名绑定列表 |

### GET /api/status

```json
{
  "uptime": 86400000,
  "uptimeText": "1d 0h 0m",
  "totalConnections": 42,
  "onlineClients": 3,
  "serverPort": 6167,
  "httpPort": 6234,
  "dashboardPort": 7476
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

REST API 使用 Cookie 鉴权，自动化脚本需先登录换取 Cookie，再携带该 Cookie 请求：

```bash
# 1. 登录，保存 Cookie 到 jar 文件
curl -c cookies.txt -X POST \
  -d 'RPT_LOGIN=1&user=admin&pass=admin' \
  http://localhost:7476/

# 2. 携带 Cookie 调用 API
curl -b cookies.txt http://localhost:7476/api/status
curl -b cookies.txt http://localhost:7476/api/clients
curl -b cookies.txt -X DELETE http://localhost:7476/api/clients/{channelId}
```

## 安全建议

| 建议 | 说明 |
|------|------|
| 修改默认密码 | 不要使用 `admin/admin` |
| 限制访问 IP | 使用防火墙限制 Dashboard 端口仅内网可访问 |
| 使用反向代理 | 通过 Nginx/Caddy 加上 HTTPS 再暴露 |
| 关闭不用的功能 | 不需要时设置 `dashboardPort: 0` |
