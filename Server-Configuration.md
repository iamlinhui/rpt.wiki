# 服务端配置

服务端配置文件 `server.yml` 完整参数说明。

> 配置类：`cn.holmes.rpt.base.config.ServerConfig`（位于 `rpt-base` 模块，服务端与客户端共用）。

---

## 完整配置示例

以下为仓库自带示例 `rpt-server/src/main/resources/server.yml`：

```yaml
# 服务端绑定 IP（0.0.0.0 监听所有网卡）
serverIp: 0.0.0.0

# 服务端与客户端通讯端口
serverPort: 6167

# HTTP 重定向端口（为 0 不开启，默认 0）
httpPort: 6234

# SSL 证书路径
serverCaPath: ca.crt
serverCertPath: server.crt
serverKeyPath: pkcs8_server.key

# 限制连接暴露端口的 IP 必须属于这些国家 (ISO 码,逗号分隔,如 CN,HK)。留空 = 关闭国家过滤(放行所有)
ipFilterCountry: CN,HK

# Dashboard 管理面板端口（为 0 不开启，默认 0）
dashboardPort: 7476
dashboardUser: admin
dashboardPassword: admin

# 通道级背压（可选，以下为默认值）
highWater: 262144       # 高水位（字节），默认 256KB
lowWater: 65536         # 低水位（字节），默认 64KB
capacity: 4194304       # 硬上限（字节），默认 4MB

# 客户端授权 Token 列表
token:
  - clientKey: b0cc39c7-1b78-4ff6-9486-020399f569e9
    minPort: 4000    # 允许绑定的最小端口 (默认 1024)
    maxPort: 8000    # 允许绑定的最大端口 (默认 65535)
  - clientKey: 4befea7e-a61c-4979-b012-47659bab6f21
    minPort: 9000
    maxPort: 9999
```

## 参数说明

### 基础配置

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `serverIp` | String | `0.0.0.0` | 服务端绑定 IP。`0.0.0.0` 表示监听所有网卡 |
| `serverPort` | int | `6167` | 服务端与客户端的 mTLS 通讯端口，需在防火墙开放 |

### SSL 证书

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `serverCaPath` | String | `ca.crt` | CA 根证书路径 |
| `serverCertPath` | String | `server.crt` | 服务端证书路径 |
| `serverKeyPath` | String | `pkcs8_server.key` | 服务端私钥路径（PKCS#8 格式） |

> 证书文件在生产环境部署时放在 `conf/` 目录下，通过 `-Xbootclasspath/a:./conf` 加载。详见 [SSL 证书](SSL-Certificates)。

### HTTP 代理

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `httpPort` | int | `0` | HTTP 端口。为 0 不开启。开启后客户端可配置 `proxyType: HTTP`，多客户端共用此端口、按域名路由 |

> 服务端在 `httpPort` 上提供 **明文 HTTP** 反向代理（域名路由）。控制通道（`serverPort`）的 mTLS 加密与 HTTP 代理端口相互独立。

### 安全配置

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `ipFilterCountry` | String | 空 | 允许访问的国家 ISO 码（逗号分隔，如 `CN,HK`）；留空 = 关闭国家过滤（放行所有） |

启用后，连接 TCP/UDP/SOCKS5 暴露端口的外部 IP 必须属于白名单国家。需要 `Country.mmdb` GeoIP 数据库文件。GeoIP 数据库下载见 [常见问题](FAQ#ip-地域过滤)。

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

每个 `clientKey` 可以限制其绑定的端口范围，防止客户端绑定到关键端口（如 22、80 等）。服务端还会强制拒绝 `< 1024` 或 `> 65535` 的端口。

### 通道级背压（可选）

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `highWater` | long | `262144` (256KB) | 单通道积压达此值时向对端发 TYPE_PAUSE |
| `lowWater` | long | `65536` (64KB) | 单通道积压排空到此值时发 TYPE_RESUME |
| `capacity` | long | `4194304` (4MB) | 单通道积压硬上限，触及即关闭该通道 |

> 以上参数均为可选，不配置时使用默认值。详见 [MUX 技术方案](https://github.com/iamlinhui/rpt/blob/tunnel_new/doc/MUX.md)。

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
| 6167 | 控制连接 | 服务端与客户端 mTLS 通讯，**必须开放** |
| 6234 | HTTP 代理 | 可选，HTTP 域名路由（按 `httpPort` 配置） |
| 7476 | Dashboard | 可选，建议仅绑定内网（按 `dashboardPort` 配置） |
| 4000-9999 | TCP/UDP/SOCKS5 暴露 | 按 token 配置分配 |

## 启动命令

```bash
# 基础启动
java -jar rpt-server-2.8.0.jar -c server.yml

# 生产环境（配置在 conf/ 目录）
java -server -XX:+UseG1GC -XX:MaxGCPauseMillis=200 \
     -Xbootclasspath/a:./conf \
     -jar rpt-server-2.8.0.jar
```
