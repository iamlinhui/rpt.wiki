# 客户端配置

客户端配置文件 `client.yml` 完整参数说明。

> 配置类：`cn.holmes.rpt.base.config.ClientConfig` / `RemoteConfig`（`rpt-base` 模块）。Java 客户端与 Go 客户端共用同一份配置格式。

---

## 完整配置示例

以下为仓库自带示例（`rpt-client/src/main/resources/client.yml` 与 `rpt-client-go/conf/client.yml` 内容一致）：

```yaml
# 服务端连接信息
serverIp: 127.0.0.1
serverPort: 6167

# SSL 证书路径
clientCaPath: ca.crt
clientCertPath: client.crt
clientKeyPath: pkcs8_client.key

# 授权密钥
clientKey: b0cc39c7-1b78-4ff6-9486-020399f569e9

# 多路复用配置（可选，以下为默认值）
tunnelCount: 4           # 共享数据隧道数量，默认 4
highWater: 262144         # 高水位（字节），默认 256KB
lowWater: 65536           # 低水位（字节），默认 64KB
capacity: 4194304         # 硬上限（字节），默认 4MB

# 端口映射配置
config:
  # TCP 代理：远程桌面
  - proxyType: TCP
    localIp: 127.0.0.1
    localPort: 3389
    remotePort: 4389
    description: rdp

  # UDP 代理：远程桌面 UDP
  - proxyType: UDP
    localIp: 127.0.0.1
    localPort: 3389
    remotePort: 4389
    description: rdp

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
    domain: localhost
    token: admin:admin           # 可选：登录凭据 (user:pass)，Cookie 会话验证
    description: tomcat

  # SOCKS5 代理：动态目标代理
  - proxyType: SOCKS5
    remotePort: 5080             # SOCKS5 监听端口
    token: admin:admin           # 可选：账密认证 (user:pass)
    description: socks5
```

## 参数说明

### 连接配置

| 参数 | 类型 | 说明 |
|------|------|------|
| `serverIp` | String | 服务端公网 IP 或域名 |
| `serverPort` | int | 服务端通讯端口（与 server.yml 的 `serverPort` 一致） |
| `clientKey` | String | 客户端授权密钥（与 server.yml 的 `token[].clientKey` 对应） |

### 多路复用与背压（可选）

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `tunnelCount` | int | `4` | 共享数据隧道数量 |
| `highWater` | long | `262144` (256KB) | 单通道积压达此值时向服务端发 TYPE_PAUSE |
| `lowWater` | long | `65536` (64KB) | 单通道积压排空到此值时发 TYPE_RESUME |
| `capacity` | long | `4194304` (4MB) | 单通道积压硬上限，触及即关闭该通道 |

> 以上参数均为可选，不配置时使用默认值。详见 [MUX 技术方案](https://github.com/iamlinhui/rpt/blob/tunnel_new/doc/MUX.md)。

### SSL 证书

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `clientCaPath` | String | `ca.crt` | CA 根证书路径 |
| `clientCertPath` | String | `client.crt` | 客户端证书路径 |
| `clientKeyPath` | String | `pkcs8_client.key` | 客户端私钥路径（PKCS#8 格式） |

### 映射配置 `config[]`

| 参数 | 类型 | 适用类型 | 说明 |
|------|------|---------|------|
| `proxyType` | String | 所有 | 代理类型：`TCP` / `UDP` / `HTTP` / `SOCKS5` |
| `localIp` | String | TCP/UDP/HTTP | 内网目标服务 IP（SOCKS5 由客户端动态指定，无需配置） |
| `localPort` | int | TCP/UDP/HTTP | 内网目标服务端口（SOCKS5 由客户端动态指定，无需配置） |
| `remotePort` | int | TCP/UDP/SOCKS5 | 服务端暴露的端口号 |
| `domain` | String | HTTP | 访问域名（支持 `*.domain.com` 通配符） |
| `token` | String | HTTP/SOCKS5 | 认证凭据 `用户名:密码`，未配置则无需认证（可选） |
| `description` | String | 所有 | 描述信息（仅用于标识） |

## 四种代理类型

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

多个客户端共用服务端 `httpPort` 端口，通过 Host 域名区分路由。

```yaml
- proxyType: HTTP
  localIp: 127.0.0.1
  localPort: 8080      # 内网 Web 服务端口
  domain: test.domain.com
  token: admin:admin   # 可选：登录凭据 (user:pass)
  description: tomcat
```

**访问方式：** `http://test.domain.com` → 域名路由 → `127.0.0.1:8080`

**前提条件：**
1. 服务端需开启 `httpPort`
2. 域名 DNS 需解析到服务端公网 IP（A 记录）

**特性：**
- 支持 WebSocket（首个 HTTP 请求后自动协议升级）
- 支持 HTTP/2
- 支持 Cookie 会话验证（`token: 用户名:密码` 作为登录凭据，登录后下发 `RPT_SESS` 签名 Cookie，详见下文）

> **HTTP 认证方式**：配置了 `token` 的域名，未认证访问会返回登录页（`static/login.html`）；提交表单（`user`/`pass` + 标记字段 `RPT_LOGIN`）校验通过后，服务端 302 跳转并下发 `RPT_SESS` Cookie（值格式 `exp.nonce.sig`，`sig = HMAC-SHA256(token, exp.nonce)`，有效期 7 天，`HttpOnly`/`SameSite=Lax`）。每个域名的 `token` 既是登录凭据，也是该域名的 HMAC 签名密钥——不同域名凭据互不通用。未配置 `token` 的域名直接放行。该机制与 [Dashboard](Dashboard#鉴权机制) 共用同一套 `AuthGuard`。

### SOCKS5 代理

在服务端暴露一个标准 SOCKS5 监听端口，目标地址由 SOCKS5 客户端按连接动态指定，适合任意 TCP 目标的动态代理。

```yaml
- proxyType: SOCKS5
  remotePort: 5080     # SOCKS5 监听端口
  token: admin:admin   # 可选：账密认证 (user:pass)
  description: socks5
```

**访问方式：** 将浏览器 / 客户端的 SOCKS5 代理指向 `公网IP:5080`，由 SOCKS5 客户端按连接指定目标地址，经 SSL 隧道由内网客户端代为连接。

**特性：**
- 标准 SOCKS5 协议
- 目标 `IP:Port` 由客户端按连接动态指定，无需在 `client.yml` 预配置 `localIp` / `localPort`
- 可选账密认证（`token: 用户名:密码`，未配置则开放代理）

## 类型对比

| 类型 | 端口 | 域名 | 认证 | 适用场景 |
|------|------|------|------|----------|
| **TCP** | 需要 `remotePort` | 不需要 | 无 | RDP、SSH、数据库 |
| **UDP** | 需要 `remotePort` | 不需要 | 无 | DNS、游戏、VoIP |
| **HTTP** | 复用服务端 `httpPort` | 需要 `domain` | 可选 Cookie 会话验证 | Web 应用、API |
| **SOCKS5** | 需要 `remotePort` | 不需要 | 可选账密认证 | 任意 TCP 目标的动态代理 |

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

### SOCKS5 代理服务器

```yaml
config:
  - proxyType: SOCKS5
    remotePort: 5080
    token: admin:admin   # 不配置则开放代理
    description: socks5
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
java -jar rpt-client-2.8.0.jar -c client.yml
```

**Go 客户端：**

```bash
./rpt-client-go -c client.yml
```
