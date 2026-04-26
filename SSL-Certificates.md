# SSL 证书

RPT 使用 SSL 双向认证（mTLS）确保通讯安全。项目自带测试用证书，**生产环境请务必替换**。

---

## 证书体系

```
CA 根证书 (ca.crt / ca.key)
├── 服务端证书 (server.crt / pkcs8_server.key)
└── 客户端证书 (client.crt / pkcs8_client.key)
```

Server 和 Client 必须由**同一个 CA** 签发。

## 证书生成

### 1. 安装 OpenSSL

| 平台 | 命令 |
|------|------|
| Ubuntu/Debian | `apt install openssl` |
| CentOS/RHEL | `yum install openssl` |
| macOS | `brew install openssl` |
| Windows | 下载 [Win32OpenSSL](http://slproweb.com/products/Win32OpenSSL.html) |

### 2. 创建 CA 根证书

```bash
openssl req -new -x509 -keyout ca.key -out ca.crt -days 36500
```

按提示输入密码（记住，后续签发需要）和证书信息。

### 3. 生成服务端证书

```bash
# 生成私钥
openssl genrsa -des3 -out server.key 2048

# 生成 CSR
openssl req -new -key server.key -out server.csr

# CA 签发证书
openssl x509 -req -days 3650 -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out server.crt

# 转换为 PKCS#8 格式
openssl pkcs8 -topk8 -in server.key -out pkcs8_server.key -nocrypt
```

### 4. 生成客户端证书

```bash
# 生成私钥
openssl genrsa -des3 -out client.key 2048

# 生成 CSR
openssl req -new -key client.key -out client.csr

# CA 签发证书
openssl x509 -req -days 3650 -in client.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out client.crt

# 转换为 PKCS#8 格式
openssl pkcs8 -topk8 -in client.key -out pkcs8_client.key -nocrypt
```

> ⚠️ 如果生成 `server.csr` 后再生成 `client.csr` 提示错误，请关闭当前终端重新打开执行。

## 证书分发

| 端 | 所需文件 |
|----|----------|
| **Server** | `ca.crt`、`server.crt`、`pkcs8_server.key` |
| **Client** | `ca.crt`、`client.crt`、`pkcs8_client.key` |

## 配置路径

### 服务端 server.yml

```yaml
serverCaPath: ca.crt              # 默认
serverCertPath: server.crt        # 默认
serverKeyPath: pkcs8_server.key   # 默认
```

### 客户端 client.yml

```yaml
clientCaPath: ca.crt              # 默认
clientCertPath: client.crt        # 默认
clientKeyPath: pkcs8_client.key   # 默认
```

### 生产环境

将证书放入 `conf/` 目录，Java 通过 `-Xbootclasspath/a:./conf` 加载。Go 客户端直接指定相对/绝对路径。

```yaml
# Go 客户端指定 conf 目录下的证书
clientCaPath: conf/ca.crt
clientCertPath: conf/client.crt
clientKeyPath: conf/pkcs8_client.key
```

## HTTPS 域名证书

如果开启了 `httpsPort`，还需要配置域名 SSL 证书：

```yaml
httpsPort: 443
domainCert: domain.crt
domainKey: pkcs8_domain.key
```

域名证书可以从以下途径获取：
- [Let's Encrypt](https://letsencrypt.org/)（免费）
- 云厂商 SSL 证书服务
- 自签证书

获取后转换为 PKCS#8 格式：

```bash
openssl pkcs8 -topk8 -in domain.key -out pkcs8_domain.key -nocrypt
```

## 认证流程

```
Client                          Server
  │                                │
  │──── ClientHello ──────────────>│
  │<─── ServerHello + ServerCert ──│
  │                                │
  │  验证 ServerCert 是否由 CA 签发   │
  │                                │
  │──── ClientCert ───────────────>│
  │                                │
  │     验证 ClientCert 是否由 CA 签发│
  │                                │
  │<─── Handshake Complete ────────│
  │                                │
  │  SSL 加密通道建立                 │
```

双向认证确保：
1. **客户端验证服务端**：防止连接到伪造的服务端
2. **服务端验证客户端**：只有持有合法证书的客户端才能连接

## 常见问题

### 证书过期

默认证书有效期 10 年（3650 天）。如果遇到 SSL 握手失败，检查证书是否过期：

```bash
openssl x509 -in server.crt -noout -dates
```

### 多客户端共用证书

所有客户端可以共用同一套 `client.crt` + `pkcs8_client.key`。不同客户端通过 `clientKey`（UUID）区分身份，而非证书。

### 生成多套客户端证书

如果需要每个客户端使用独立证书（更安全），重复第 4 步即可，使用不同文件名。

