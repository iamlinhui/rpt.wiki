# 服务端配置

服务端配置文件 `server.yml` 完整参数说明。

---

## 完整配置示例

```yaml
# 服务端绑定 IP（0.0.0.0 监听所有网卡）
serverIp: 0.0.0.0

# 服务端与客户端通讯端口
serverPort: 6167

# SSL 证书路径
serverCaPath: ca.crt
serverCertPath: server.crt
serverKeyPath: pkcs8_server.key

# HTTP 重定向端口（为 0 不开启）
httpPort: 80

# HTTPS 复用端口（为 0 不开启）
httpsPort: 443

# 域名 SSL 证书（httpsPort 为 0 时不生效）
domainCert: domain.crt
domainKey: pkcs8_domain.key

# IP 地域过滤
ipFilter: true

# Dashboard 管理面板
dashboardPort: 8000
dashboardUser: admin
dashboardPassword: admin

# 客户端授权 Token
token:
  - clientKey: b0cc39c7-1b78-4ff6-9486-020399f569e9
    minPort: 4000
    maxPort: 8000
  - clientKey: 4befea7e-a61c-4979-b012-47659bab6f21
    minPort: 9000
    maxPort: 9999
```

## 参数说明

### 基础配置

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `serverIp` | String | `0.0.0.0` | 服务端绑定 IP。`0.0.0.0` 表示监听所有网卡 |
| `serverPort` | int | `6167` | 服务端与客户端的通讯端口，需在防火墙开放 |

### SSL 证书

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `serverCaPath` | String | `ca.crt` | CA 根证书路径 |
| `serverCertPath` | String | `server.crt` | 服务端证书路径 |
| `serverKeyPath` | String | `pkcs8_server.key` | 服务端私钥路径（PKCS#8 格式） |

> 证书文件在生产环境部署时放在 `conf/` 目录下，通过 `-Xbootclasspath/a:./conf` 加载。详见 [SSL 证书](SSL-Certificates)。

### HTTP/HTTPS 代理

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `httpPort` | int | `0` | HTTP 端口。为 0 不开启。开启后客户端可配置 `proxyType: HTTP` |
| `httpsPort` | int | `0` | HTTPS 端口。为 0 不开启。需配置域名证书 |
| `domainCert` | String | `server.crt` | 域名 SSL 证书公钥。仅 `httpsPort > 0` 时生效 |
| `domainKey` | String | `pkcs8_server.key` | 域名 SSL 证书私钥。仅 `httpsPort > 0` 时生效 |

> `httpPort` 开启后，HTTP 请求会自动重定向到 HTTPS（如果 `httpsPort` 也开启了）。

### 安全配置

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `ipFilter` | boolean | `false` | 是否启用 IP 地域过滤。需要 `Country.mmdb` 文件 |

启用后，连接 TCP/UDP 暴露端口的外部 IP 必须与服务器所在国家一致。GeoIP 数据库下载见 [FAQ](FAQ)。

### Dashboard

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `dashboardPort` | int | `0` | Dashboard 端口。为 0 不开启 |
| `dashboardUser` | String | - | Dashboard 登录账号 |
| `dashboardPassword` | String | - | Dashboard 登录密码 |

详见 [Dashboard 管理面板](Dashboard)。

### Token 授权

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `token[].clientKey` | String | - | 客户端授权密钥（UUID 格式） |
| `token[].minPort` | int | `1024` | 允许绑定的最小端口号 |
| `token[].maxPort` | int | `65535` | 允许绑定的最大端口号 |

每个 `clientKey` 可以限制其绑定的端口范围，防止客户端绑定到关键端口（如 22、80 等）。

### 端口范围示例

```yaml
token:
  # 运维团队：允许 4000-8000 端口
  - clientKey: b0cc39c7-1b78-4ff6-9486-020399f569e9
    minPort: 4000
    maxPort: 8000

  # 开发团队：仅允许 9000-9999 端口
  - clientKey: 4befea7e-a61c-4979-b012-47659bab6f21
    minPort: 9000
    maxPort: 9999
```

## 端口规划建议

| 端口 | 用途 | 说明 |
|------|------|------|
| 6167 | 控制连接 | 服务端与客户端通讯，**必须开放** |
| 80 | HTTP 代理 | 可选，HTTP 域名路由 |
| 443 | HTTPS 代理 | 可选，HTTPS 域名路由 |
| 8000 | Dashboard | 可选，建议仅绑定内网 |
| 4000-8000 | TCP/UDP 暴露 | 按 token 配置分配 |

## 启动命令

```bash
# 基础启动
java -jar rpt-server-2.6.1.jar -c server.yml

# 生产环境（配置在 conf/ 目录）
java -server -XX:+UseG1GC -XX:MaxGCPauseMillis=200 \
     -Xbootclasspath/a:./conf \
     -jar rpt-server-2.6.1.jar
```

