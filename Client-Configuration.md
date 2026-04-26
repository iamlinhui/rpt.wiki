# 客户端配置

客户端配置文件 `client.yml` 完整参数说明。

---

## 完整配置示例

```yaml
# 服务端连接信息
serverIp: 123.45.67.89
serverPort: 6167

# SSL 证书路径
clientCaPath: ca.crt
clientCertPath: client.crt
clientKeyPath: pkcs8_client.key

# 授权密钥
clientKey: b0cc39c7-1b78-4ff6-9486-020399f569e9

# 端口映射配置
config:
  # TCP 代理：远程桌面
  - proxyType: TCP
    localIp: 127.0.0.1
    localPort: 3389
    remotePort: 4389
    description: rdp-tcp

  # UDP 代理：远程桌面 UDP
  - proxyType: UDP
    localIp: 127.0.0.1
    localPort: 3389
    remotePort: 4389
    description: rdp-udp

  # TCP 代理：Redis
  - proxyType: TCP
    localIp: 127.0.0.1
    localPort: 6379
    remotePort: 7379
    description: redis

  # HTTP 代理：Web 应用
  - proxyType: HTTP
    localIp: 127.0.0.1
    localPort: 8080
    domain: test.domain.com
    token: admin:admin
    description: tomcat
```

## 参数说明

### 连接配置

| 参数 | 类型 | 说明 |
|------|------|------|
| `serverIp` | String | 服务端公网 IP 或域名 |
| `serverPort` | int | 服务端通讯端口（与 server.yml 的 `serverPort` 一致） |
| `clientKey` | String | 客户端授权密钥（与 server.yml 的 `token[].clientKey` 对应） |

### SSL 证书

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `clientCaPath` | String | `ca.crt` | CA 根证书路径 |
| `clientCertPath` | String | `client.crt` | 客户端证书路径 |
| `clientKeyPath` | String | `pkcs8_client.key` | 客户端私钥路径（PKCS#8 格式） |

### 映射配置 `config[]`

| 参数 | 类型 | 适用类型 | 说明 |
|------|------|---------|------|
| `proxyType` | String | 所有 | 代理类型：`TCP` / `UDP` / `HTTP` |
| `localIp` | String | 所有 | 内网目标服务 IP |
| `localPort` | int | 所有 | 内网目标服务端口 |
| `remotePort` | int | TCP/UDP | 服务端暴露的端口号 |
| `domain` | String | HTTP | 访问域名（支持 `*.domain.com` 通配符） |
| `token` | String | HTTP | HTTP Basic 认证 `用户名:密码`（可选） |
| `description` | String | 所有 | 描述信息（仅用于标识） |

## 三种代理类型

### TCP 代理

最常用的类型，适合任何基于 TCP 的协议。

```yaml
- proxyType: TCP
  localIp: 127.0.0.1
  localPort: 3389      # 内网 RDP 端口
  remotePort: 4389     # 公网暴露端口
  description: rdp
```

**访问方式：** `公网IP:4389` → 转发到 → `127.0.0.1:3389`

**适用场景：** 远程桌面 (RDP)、SSH、数据库 (MySQL/Redis/PostgreSQL)、FTP、SMTP 等。

### UDP 代理

适合基于 UDP 的协议，服务端会自动管理虚拟会话（60 秒超时回收）。

```yaml
- proxyType: UDP
  localIp: 127.0.0.1
  localPort: 3389      # 内网 UDP 端口
  remotePort: 4389     # 公网暴露端口
  description: rdp-udp
```

**访问方式：** `公网IP:4389 (UDP)` → 转发到 → `127.0.0.1:3389 (UDP)`

**适用场景：** DNS 转发、游戏服务器、RDP UDP 传输优化、VoIP 等。

> 💡 Windows RDP 同时使用 TCP 和 UDP，建议同时配置两条规则（相同端口号）。

### HTTP 代理

多个客户端共用服务端 80/443 端口，通过 Host 域名区分路由。

```yaml
- proxyType: HTTP
  localIp: 127.0.0.1
  localPort: 8080      # 内网 Web 服务端口
  domain: test.domain.com
  token: admin:admin   # 可选：Basic Auth 认证
  description: tomcat
```

**访问方式：** `http://test.domain.com` → 域名路由 → `127.0.0.1:8080`

**前提条件：**
1. 服务端需开启 `httpPort` 或 `httpsPort`
2. 域名 DNS 需解析到服务端公网 IP（A 记录）

**特性：**
- 支持 WebSocket（首个 HTTP 请求后自动协议升级）
- 支持 HTTP/2
- 支持 Basic Auth 认证（`token: 用户名:密码`）
- HTTP 自动重定向到 HTTPS（如果同时开启了 httpPort 和 httpsPort）

## 类型对比

| 类型 | 端口 | 域名 | 认证 | 适用场景 |
|------|------|------|------|----------|
| **TCP** | 需要 `remotePort` | 不需要 | 无 | RDP、SSH、数据库 |
| **UDP** | 需要 `remotePort` | 不需要 | 无 | DNS、游戏、VoIP |
| **HTTP** | 复用 80/443 | 需要 `domain` | 可选 Basic Auth | Web 应用、API |

## 常见配置模板

### 远程桌面（RDP）

```yaml
config:
  - proxyType: TCP
    localIp: 127.0.0.1
    localPort: 3389
    remotePort: 4389
    description: rdp-tcp
  - proxyType: UDP
    localIp: 127.0.0.1
    localPort: 3389
    remotePort: 4389
    description: rdp-udp
```

### SSH 远程访问

```yaml
config:
  - proxyType: TCP
    localIp: 127.0.0.1
    localPort: 22
    remotePort: 4022
    description: ssh
```

### 数据库远程连接

```yaml
config:
  - proxyType: TCP
    localIp: 127.0.0.1
    localPort: 3306
    remotePort: 4306
    description: mysql
  - proxyType: TCP
    localIp: 127.0.0.1
    localPort: 6379
    remotePort: 7379
    description: redis
```

### 多域名 Web 服务

```yaml
config:
  - proxyType: HTTP
    localIp: 127.0.0.1
    localPort: 8080
    domain: app.domain.com
    description: main-app
  - proxyType: HTTP
    localIp: 127.0.0.1
    localPort: 3000
    domain: api.domain.com
    token: admin:secret
    description: api-server
```

### 代理非本机服务

```yaml
config:
  - proxyType: TCP
    localIp: 192.168.1.100    # 内网其他机器
    localPort: 3389
    remotePort: 4389
    description: other-pc-rdp
```

## 启动命令

**Java 客户端：**

```bash
java -jar rpt-client-2.6.1.jar -c client.yml
```

**Go 客户端：**

```bash
./rpt-client-go -config client.yml
```

