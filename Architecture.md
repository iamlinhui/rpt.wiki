# 架构设计

RPT 的协议设计、网络模型和核心技术细节。

---

## 整体架构

```mermaid
graph TB
    subgraph "公网服务器 rpt-server"
        SA["ServerApplication<br/>:serverPort mTLS"]
        HA["HttpApplication<br/>:httpPort HTTP"]
        DA["DashboardApplication<br/>:dashboardPort Web"]
        RE["RegisterExecutor<br/>TCP/UDP/SOCKS5 动态端口"]
        SCC["ServerChannelCache<br/>连接/域名状态"]
        TSC["TrafficStatsCache<br/>流量/流速统计"]

        SA --- RE
        SA --- SCC
        SA --- TSC
        HA --- SCC
        DA --- SCC
        DA --- TSC
    end

    subgraph "SSL 加密隧道"
        TUN["🔒 mTLS 加密通道<br/>Protostuff / JSON 序列化"]
    end

    subgraph "内网环境 rpt-client"
        CC["控制连接<br/>注册/心跳/通知"]
        PP["代理连接池<br/>TLS 连接复用"]
        LC["本地连接"]

        PP --> RDP["RDP<br/>:3389"]
        PP --> SSH["SSH<br/>:22"]
        PP --> WEB["Web<br/>:8080"]
        PP --> DB["DB<br/>:3306"]
    end

    SA <--> TUN
    TUN <--> CC
    TUN <--> PP
```

服务端由三个独立的 Netty 应用组成，均由 `ServerApplication.main` 启动：

- `ServerApplication` — 控制平面，监听 `serverPort`，与客户端建立 mTLS 隧道
- `HttpApplication` — 明文 HTTP 反向代理，监听 `httpPort`（为 0 不启动），按 Host 域名路由
- `DashboardApplication` — Web 管理面板，监听 `dashboardPort`（为 0 不启动）

## 连接模型

```mermaid
graph LR
    subgraph "Client → Server 连接"
        CTRL["控制连接<br/>单条 mTLS"]
        P1["代理连接 1<br/>独立 TLS"]
        P2["代理连接 2<br/>独立 TLS"]
        P3["代理连接 3<br/>独立 TLS"]
    end

    CTRL -->|"REGISTER / AUTH<br/>CONNECTED / DISCONNECTED<br/>KEEPALIVE"| S["rpt-server"]
    P1 -->|"DATA (session A)"| S
    P2 -->|"DATA (session B)"| S
    P3 -->|"DATA (session C)"| S
```

每个代理会话一条独立 TLS 连接，完全隔离，一个会话故障不影响其他。

## 协议设计

### 消息帧格式

```mermaid
graph LR
    A["帧长度<br/>4 Bytes"] --> B["messageType<br/>4 Bytes"]
    B --> C["serializationType<br/>4 Bytes"]
    C --> D["metaLength<br/>4 Bytes"]
    D --> E["meta<br/>变长"]
    E --> F["data<br/>变长, 零拷贝 ByteBuf"]

    style A fill:#e3f2fd,stroke:#1565c0
    style B fill:#e3f2fd,stroke:#1565c0
    style C fill:#e3f2fd,stroke:#1565c0
    style D fill:#e3f2fd,stroke:#1565c0
    style E fill:#fff3e0,stroke:#e65100
    style F fill:#e8f5e9,stroke:#2e7d32
```

- **帧长度**：`LengthFieldBasedFrameDecoder` / `LengthFieldPrepender` 处理，最大 16MB
- **messageType**：消息类型枚举（见下表）
- **serializationType**：序列化方式（Protostuff / JSON）
- **meta**：控制信息（channelId、serverId、remoteConfig 等）
- **data**：业务数据载荷（ByteBuf 零拷贝引用）

### 消息类型

| 类型 | 方向 | 说明 |
|------|------|------|
| `TYPE_REGISTER` | Client → Server | 客户端注册，上报端口映射配置 |
| `TYPE_AUTH` | Server → Client | 注册结果（成功/失败 + 端口绑定结果） |
| `TYPE_CONNECTED` | Server → Client | 外部连接已到达，通知客户端建立代理 |
| `TYPE_DISCONNECTED` | 双向 | 连接断开通知 |
| `TYPE_KEEPALIVE` | 双向 | 心跳保活 |
| `TYPE_DATA` | 双向 | 业务数据转发 |

## 安全模型

```mermaid
graph TB
    REQ["外部请求"] --> L1

    subgraph "多层安全防护"
        L1["🔒 传输层<br/>强制 mTLS"]
        L2["🔑 身份层<br/>clientKey UUID 授权"]
        L3["🌍 网络层<br/>IP 地域过滤 (GeoIP)"]
        L4["🚪 端口层<br/>minPort ~ maxPort 范围授权"]
        L5["🔐 应用层<br/>HTTP / SOCKS5 账密认证"]
        L6["📏 帧层<br/>16MB 上限"]

        L1 --> L2 --> L3 --> L4 --> L5 --> L6
    end

    L6 --> OK["✅ 允许通过"]
```

| 层级 | 机制 | 说明 |
|------|------|------|
| 传输层 | **强制 mTLS** | 双向证书验证，控制通道全程加密 |
| 身份层 | **clientKey** | UUID 密钥授权 |
| 网络层 | **IP 地域过滤** | MaxMind GeoIP，国家级 IP 过滤（`ipFilterCountry`） |
| 端口层 | **范围授权** | 每个 clientKey 限制 minPort~maxPort |
| 应用层 | **HTTP / SOCKS5 认证** | HTTP 代理可选 Cookie 会话验证（`token: user:pass`，复用 Dashboard 的 `AuthGuard`）；SOCKS5 代理可选账密认证 |
| 帧层 | **16MB 上限** | 防止恶意超大帧导致 OOM |

## 零拷贝传输

```mermaid
graph LR
    A["网卡接收"] --> B["TLS 解密"]
    B --> C["LengthFieldBasedFrameDecoder"]
    C --> D["MessageDecoder<br/>retainedSlice()"]
    D --> E["Message.dataBuf<br/>ByteBuf 引用"]
    E --> F["MessageEncoder<br/>writeBytes(dataBuf)"]
    F --> G["TLS 加密"]
    G --> H["网卡发送"]

    style D fill:#e8f5e9,stroke:#2e7d32
    style E fill:#e8f5e9,stroke:#2e7d32
    style F fill:#e8f5e9,stroke:#2e7d32
```

关键方法：
- `retainedSlice()` — 创建共享内存视图，不复制底层数据
- `buf.retain()` — 增加引用计数，传递 ByteBuf 所有权
- 数据始终在 **Netty Direct Memory（堆外内存）** 中流转

## 背压流控

```mermaid
sequenceDiagram
    participant E as 外部连接
    participant T as TcpHandler
    participant P as ProxyChannel

    Note over E,P: 正常流转
    E->>T: 数据
    T->>P: 转发

    Note over E,P: 下游写满
    P-->>T: isWritable() = false
    T-->>E: setAutoRead(false) 暂停读取
    Note over E: 停止读取，TCP 窗口通知对方减速

    Note over E,P: 下游恢复
    P-->>T: isWritable() = true
    T-->>E: setAutoRead(true) 恢复读取
```

## TCP 代理流程

```mermaid
sequenceDiagram
    participant U as 🌐 外部用户
    participant S as 🖥️ rpt-server
    participant C as 💻 rpt-client
    participant L as 🏠 本地服务

    U->>S: TCP 连接 (remotePort)
    S->>S: TcpHandler.channelActive()<br/>autoRead=false
    S->>C: TYPE_CONNECTED (channelId)

    C->>C: 从连接池取 proxyConn
    C->>L: 连接 localIp:localPort
    C->>S: TYPE_CONNECTED (回复)

    S->>S: 绑定 proxyChannel ↔ externalChannel<br/>autoRead=true

    loop 数据双向转发
        U->>S: 数据
        S->>C: TYPE_DATA
        C->>L: 转发
        L->>C: 响应
        C->>S: TYPE_DATA
        S->>U: 响应
    end

    U->>S: 断开
    S->>C: TYPE_DISCONNECTED
    C->>L: 关闭
    C->>C: proxyConn 归还连接池
```

## HTTP 代理流程

```mermaid
sequenceDiagram
    participant U as 🌐 浏览器
    participant S as 🖥️ rpt-server
    participant C as 💻 rpt-client
    participant L as 🏠 Web 服务

    U->>S: HTTP 请求 (Host: test.domain.com)
    S->>S: HttpServerCodec 解析
    S->>S: 域名路由查找
    S->>S: Cookie 会话验证 (可选, token: user:pass)
    S->>S: 暂存请求, autoRead=false
    S->>C: TYPE_CONNECTED

    C->>L: 连接 localIp:localPort
    C->>S: TYPE_CONNECTED (回复)

    S->>S: 🔑 移除 HttpServerCodec<br/>🔑 移除 HttpObjectAggregator
    S->>S: 重新编码暂存请求为原始字节
    S->>C: TYPE_DATA (HTTP 请求)
    C->>L: 转发

    Note over S,L: 之后退化为原始 TCP 透传<br/>支持 WebSocket / HTTP2 升级

    L->>C: HTTP 响应
    C->>S: TYPE_DATA
    S->>U: HTTP 响应
```

## SOCKS5 代理流程

```mermaid
sequenceDiagram
    participant U as 🌐 SOCKS5 客户端
    participant S as 🖥️ rpt-server
    participant C as 💻 rpt-client
    participant L as 🏠 目标服务

    U->>S: TCP 连接 (remotePort, SOCKS5)
    S->>S: Socks5Handler 握手<br/>可选账密认证 (token: user:pass)
    U->>S: SOCKS5 请求 (目标 IP:Port)
    S->>S: 暂存目标地址, autoRead=false
    S->>C: TYPE_CONNECTED (channelId + 目标地址)

    C->>L: 连接目标 IP:Port (动态指定)
    C->>S: TYPE_CONNECTED (回复)

    S->>S: 绑定 proxyChannel ↔ externalChannel<br/>autoRead=true

    loop 数据双向转发
        U->>S: 数据
        S->>C: TYPE_DATA
        C->>L: 转发
        L->>C: 响应
        C->>S: TYPE_DATA
        S->>U: 响应
    end

    U->>S: 断开
    S->>C: TYPE_DISCONNECTED
    C->>L: 关闭
    C->>C: proxyConn 归还连接池
```

> SOCKS5 与 TCP 的核心区别：目标 `IP:Port` 不在 `client.yml` 预配置，而是由 SOCKS5 客户端在每个连接的握手阶段动态指定，再经 SSL 隧道交由内网客户端代为连接。

## UDP 代理流程

```mermaid
sequenceDiagram
    participant U as 🌐 UDP 客户端
    participant S as 🖥️ rpt-server
    participant C as 💻 rpt-client
    participant L as 🏠 UDP 服务

    U->>S: UDP 数据报
    S->>S: channelId = sender IP:Port
    S->>S: 缓冲数据 (最多64包)
    S->>C: TYPE_CONNECTED

    C->>L: 连接本地 UDP 服务
    C->>S: TYPE_CONNECTED (回复)
    S->>S: bindProxy() + 刷新缓冲

    loop 数据转发
        U->>S: UDP 数据报
        S->>S: 更新 lastActiveMap
        S->>C: TYPE_DATA
        C->>L: 转发
        L->>C: 响应
        C->>S: TYPE_DATA
        S->>U: UDP 数据报
    end

    Note over S: 60s 无活动
    S->>S: cleanIdleSessions()
    S->>C: TYPE_DISCONNECTED
    C->>L: 关闭
```

## 心跳保活

```mermaid
sequenceDiagram
    participant C as rpt-client
    participant S as rpt-server

    loop 周期性
        C->>S: TYPE_KEEPALIVE
        Note over S: 重置读超时计时器
    end

    Note over S: 读空闲超时未收到任何数据
    S->>S: 判定客户端已断开
    S->>S: 关闭连接, 释放资源
```

| 端 | 机制 | 间隔 |
|----|------|------|
| 服务端 | Netty `IdleCheckHandler`：60s 读空闲 / 40s 写空闲 | 40s 写 / 60s 读 |
| Java 客户端 | `IdleCheckHandler(60, 30, 0)` | 30s 写 / 60s 读 |
| Go 客户端 | 应用层 keepalive goroutine：15s 检查，30s 写空闲发送心跳，90s 读超时判定断开 | 30s 写 / 90s 读 |

## 连接池（Go 客户端）

```mermaid
graph LR
    subgraph "连接池 Pool"
        Q["chan *Conn<br/>缓冲通道"]
        C1["TLS Conn 1"]
        C2["TLS Conn 2"]
        C3["TLS Conn 3"]
        Q --- C1
        Q --- C2
        Q --- C3
    end

    INIT["Init()"] -->|"预热 3 条"| Q
    GET["Get()"] -->|"优先从池取<br/>池空则新建"| Q
    PUT["Put()"] -->|"归还<br/>池满则关闭"| Q

    C1 -.->|"keepalive goroutine<br/>30s 心跳"| C1
```

- `Init()` 时预热 3 条 TLS 连接（`corePoolSize`）
- `Get()` 优先从池中取，池空时同步新建
- `Put()` 归还连接到池，池满则关闭
- 每条连接内置 keepalive goroutine
- 最大连接数 16（`maxPoolSize`）
