# 常见问题

---

## 连接问题

### Q: 客户端连接不上服务端？

1. **防火墙**：检查服务端是否开放了 `serverPort`（默认 6167）
2. **配置匹配**：检查 `client.yml` 的 `serverIp`、`serverPort` 是否正确
3. **密钥匹配**：检查 `clientKey` 是否在 server.yml 的 `token` 列表中
4. **证书**：确认 Server 和 Client 的 `ca.crt` 是同一个文件
5. **网络**：在客户端机器上 `telnet 公网IP 6167` 测试连通性

### Q: TCP/UDP 端口映射后无法访问？

1. **防火墙**：服务端需开放 `remotePort` 对应端口
2. **端口范围**：`remotePort` 需在 token 配置的 `minPort`~`maxPort` 范围内
3. **本地服务**：确认内网目标服务正常运行
4. **IP 过滤**：如果配置了 `ipFilterCountry`，确认访问者 IP 所在国家在白名单内
5. **端口冲突**：`remotePort` 不能与 `serverPort`、`httpPort`、`dashboardPort` 重复

### Q: 客户端频繁断线重连？

1. **网络不稳定**：检查客户端到服务端的网络质量
2. **心跳超时**：服务端 60s 未收到数据会断开，检查是否有防火墙在中间断开空闲连接
3. **NAT 超时**：部分运营商 NAT 超时较短，心跳间隔（30s）通常足够，如仍有问题可调整

## HTTP 代理

### Q: HTTP 代理如何配置域名？

1. 将域名 DNS A 记录解析到服务端公网 IP
2. 服务端开启 `httpPort`（如 6234）
3. 客户端配置 `proxyType: HTTP` + `domain: your.domain.com`
4. 通过 `http://your.domain.com:httpPort` 访问

### Q: 支持通配符域名吗？

支持。例如配置 `domain: *.domain.com`，则 `a.domain.com`、`b.domain.com` 等都会路由到该客户端。

### Q: 支持 WebSocket 吗？

**支持。** HTTP 代理在首个请求后会移除 HTTP 编解码器，退化为原始 TCP 透传，WebSocket 升级请求和后续帧都能正常转发。

### Q: 支持 HTTP/2 吗？

支持。HTTP 代理在首个请求后退化为原始 TCP 透传，支持协议升级。

## SOCKS5 代理

### Q: SOCKS5 代理如何配置？

```yaml
- proxyType: SOCKS5
  remotePort: 5080        # 服务端暴露的 SOCKS5 监听端口
  token: admin:admin      # 可选：账密认证
  description: socks5
```

将浏览器或客户端的 SOCKS5 代理指向 `公网IP:5080`，目标地址由 SOCKS5 客户端按连接动态指定，无需在 `client.yml` 预配置 `localIp` / `localPort`。

### Q: SOCKS5 不配置 token 会怎样？

不配置 `token` 则为开放代理，任何人都可使用该 SOCKS5 端口代理任意 TCP 目标。生产环境建议配置账密认证。

## 证书问题

### Q: SSL 握手失败？

1. **证书过期**：`openssl x509 -in server.crt -noout -dates` 检查有效期
2. **CA 不匹配**：Server 和 Client 必须由同一 CA 签发
3. **格式错误**：私钥必须是 PKCS#8 格式（`openssl pkcs8 -topk8 ...`）
4. **文件路径**：检查 yml 中的证书路径是否正确

## 性能问题

### Q: 流量显示入站和出站不对等？

这是正常的。不同协议的特性决定了流量不对等：

| 场景 | 入站 | 出站 | 原因 |
|------|------|------|------|
| RDP 远程桌面 | 小（键鼠输入） | 大（屏幕画面） | 屏幕数据远大于输入 |
| HTTP Web 浏览 | 小（请求） | 大（响应页面） | 响应体通常远大于请求 |
| 文件上传 | 大（文件数据） | 小（确认响应） | 数据单向传输 |

### Q: Dashboard 流速一直显示 0？

流速基于 5 秒滑动窗口计算。如果没有活跃的数据传输，流速就是 0。有数据传输时会实时更新。

## 桌面客户端

### Q: 支持哪些平台？

RPT 桌面客户端基于 [Wails](https://wails.io/)（Go + Web 前端）实现，支持 Windows、macOS、Linux。详见 [桌面客户端](Desktop-Client)。

## IP 地域过滤

### Q: 如何更新 GeoIP 数据库？

下载最新的 `Country.mmdb` 文件放入服务端 `conf/` 目录：

- [MaxMind GeoLite2](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data)
- [Loyalsoldier/geoip](https://github.com/Loyalsoldier/geoip/releases)
- [Dreamacro/maxmind-geoip](https://github.com/Dreamacro/maxmind-geoip/releases)

### Q: ipFilterCountry 配置后某些合法 IP 被拒绝？

GeoIP 数据库可能不够准确。可以通过查询 IP 归属确认：

```bash
curl https://ipinfo.io/1.2.3.4
```

如果确认 IP 合法但被过滤，建议更新 `Country.mmdb` 到最新版本。`ipFilterCountry` 为逗号分隔的国家 ISO 码（如 `CN,HK`），留空则关闭过滤。

## Docker

### Q: Docker 容器如何指定配置？

通过 volume 挂载 `conf/` 目录：

```bash
docker run -d \
  -v /opt/rpt/conf:/home/rpt/conf \
  --restart=always \
  --name rpt-client \
  promptness/rpt-client:2.8.0
```

将 `client.yml`、`ca.crt`、`client.crt`、`pkcs8_client.key` 放入 `/opt/rpt/conf/`。

### Q: Docker 内客户端如何访问宿主机服务？

`localIp` 使用 `host.docker.internal`（Docker Desktop）或宿主机的内网 IP：

```yaml
config:
  - proxyType: TCP
    localIp: host.docker.internal    # 或 172.17.0.1
    localPort: 3389
    remotePort: 4389
```
