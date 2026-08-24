# Go 客户端

轻量级 Go 实现，功能与 Java 客户端一致，适合不便安装 JVM 的环境。

---

## 特性

- 单二进制文件，无需运行时环境
- 交叉编译支持 Linux / Windows / macOS / ARM
- TLS 双向认证
- 隧道多路复用（k 通道复用 n 条隧道）
- 通道级背压（ChannelBuf 水位线 + PAUSE/RESUME）
- 心跳保活 + 自动重连
- TCP / UDP / HTTP / SOCKS5 代理

## 配置

与 Java 客户端共用同一份 `client.yml`，参数完全相同。详见 [客户端配置](Client-Configuration)。

### 命令行参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `-config` | `conf/client.yml` 或 `client.yml` | 配置文件路径 |
| `-c` | 同上 | `-config` 的简写 |

> 默认查找 `conf/client.yml`，不存在时回退到 `client.yml`。证书路径在 `client.yml` 中配置（`clientCaPath`、`clientCertPath`、`clientKeyPath`），不配置则使用默认值。

## 编译

```bash
cd rpt-client-go
go build -o rpt-client-go
```

## 交叉编译

```bash
# Linux amd64
GOOS=linux GOARCH=amd64 go build -o rpt-client-go

# Linux arm64（树莓派等）
GOOS=linux GOARCH=arm64 go build -o rpt-client-go

# Windows
GOOS=windows GOARCH=amd64 go build -o rpt-client-go.exe

# macOS Intel
GOOS=darwin GOARCH=amd64 go build -o rpt-client-go

# macOS Apple Silicon
GOOS=darwin GOARCH=arm64 go build -o rpt-client-go
```

## 运行

```bash
./rpt-client-go -c client.yml
```

## 注册为系统服务

详见 [部署指南 - Systemd 服务](Deployment-Guide#go-客户端)。

## 代码结构

```
rpt-client-go/
├── main.go              # 入口，解析参数，启动客户端
├── client/
│   └── client.go        # 客户端核心逻辑：注册、消息分发、重连
├── config/
│   └── config.go        # YAML 配置解析
├── protocol/
│   ├── codec.go         # TLS 连接封装、心跳保活
│   └── message.go       # 协议消息编解码
├── tunnel/
│   └── pool.go          # 隧道池（n 条隧道，轮询 + 自动补连）
├── mux/
│   └── channel.go       # ChannelBuf（带水位线的阻塞队列）
├── client.yml           # 配置文件（示例）
├── ca.crt               # CA 证书
├── client.crt           # 客户端证书
└── pkcs8_client.key     # 客户端私钥
```

## 与 Java 客户端的差异

| 特性 | Go 客户端 | Java 客户端 |
|------|----------|------------|
| 运行环境 | 无需（独立二进制） | JDK/JRE 8+ |
| 内存占用 | ~10MB | ~100MB |
| 隧道池 | n 条共享隧道，轮询分配 | n 条共享隧道，轮询分配 |
| 通道缓冲 | ChannelBuf（mutex + cond 阻塞队列） | ChannelBuffer（eventLoop + ArrayDeque） |
| 背压暂停 | SetReadDeadline 打断 Read + resumeCh 唤醒 | setAutoRead(false) |
| 序列化 | JSON | Protostuff |
| ProxyType | 字符串字面量比较 (TCP/HTTP/UDP/SOCKS5) | 枚举 (TCP/HTTP/UDP/SOCKS5) |
| 心跳 | 应用层 keepalive（15s 检查 / 30s 写空闲 / 90s 读超时） | Netty IdleCheckHandler(60s 读 / 30s 写) |
| 帧长度限制 | 16MB | 16MB |
