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
        TUN["🔒 mTLS 加密通道 × n<br/>k 个会话复用 n 条隧道"]
    end

    subgraph "内网环境 rpt-client"
        CC["控制连接<br/>注册/心跳/通知"]
        TP["TunnelPool<br/>n 条共享隧道"]
        LC["本地连接"]

        LC --> RDP["RDP<br/>:3389"]
        LC --> SSH["SSH<br/>:22"]
        LC --> WEB["Web<br/>:8080"]
        LC --> DB["DB<br/>:3306"]
    end

    SA <--> TUN
    TUN <--> CC
    TUN <--> TP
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
        T1["隧道 1<br/>共享 TLS"]
        T2["隧道 2<br/>共享 TLS"]
    end

    CTRL -->|"REGISTER / AUTH<br/>CONNECTED / DISCONNECTED<br/>TUNNEL / KEEPALIVE"| S["rpt-server"]
    T1 -->|"DATA (ch A, ch B)"| S
    T2 -->|"DATA (ch C, ch D)"| S
```

k 个代理会话复用 n 条共享 TLS 隧道，按 `channelId` 路由。隧道池轮询分配，断线自动补连。每条隧道上的会话通过 `STREAM_SET` 反向索引管理。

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
| `TYPE_TUNNEL` | Client → Server | 共享数据隧道注册（携带 clientKey + serverId） |
| `TYPE_PAUSE` | 双向 | 通道级背压：缓冲区达高水位，通知对端暂停读取 |
| `TYPE_RESUME` | 双向 | 通道级背压：缓冲区排空至低水位，通知对端恢复读取 |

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
graph TD
    subgraph "隧道级（已有）"
        TN_W["隧道写缓冲区满"] -->|setAutoRead false| ALL["隧道上所有通道"]
        TN_W2["隧道写缓冲区恢复"] -->|setAutoRead true| SKIP["跳过 PAUSED=true 的通道"]
    end
    subgraph "通道级（新增）"
        CH_W["单通道缓冲区达高水位"] -->|TYPE_PAUSE| ONE["仅该通道"]
        CH_W2["单通道缓冲区排空"] -->|TYPE_RESUME| ONE2["仅该通道"]
    end
    SKIP -.->|PAUSED 标记保护| ONE
```

| 层级 | 触发条件 | 粒度 | 机制 |
|------|----------|------|------|
| **隧道级** | 隧道 TCP 写缓冲区满 | 所有通道 | `channelWritabilityChanged` → `setAutoRead` |
| **通道级** | 单通道缓冲区达高/低水位 | 单个通道 | `ChannelBuffer` → `onPause/onResume` 回调 → `TYPE_PAUSE/RESUME` |

### ChannelBuffer 工作流程

```mermaid
graph TD
    WRITE["write(data)"] --> FAST{"快路径:<br/>!paused && 队列空 && 可写?"}
    FAST -->|是| DIRECT["直接 writeAndFlush，绕开队列"]
    FAST -->|否| QUEUE["入队, 检查水位"]
    QUEUE -->|"bytes≥highWater && !paused"| PAUSE["onPause() → TYPE_PAUSE"]
    QUEUE --> DRAIN["doDrain(): 排空"]
    DRAIN -->|"bytes≤lowWater && paused"| RESUME["onResume() → TYPE_RESUME"]
```

- **快路径**：队列空 + 可写 + 未暂停 → 直接写出，绕开队列和水位线
- **水位线**：高水位(256KB)穿越发 PAUSE，低水位(64KB)穿越发 RESUME，`paused` 标记保证一次 PAUSE 只对应一次 RESUME
- **硬上限**：积压超过 capacity(4MB) 说明对端没遵守背压，关闭该通道（不丢数据）
- **PAUSED 标记**：接收方收到 PAUSE 后设 `PAUSED=true`，隧道级恢复时跳过该通道，防止误覆盖

> 详见 [MUX 技术方案](https://github.com/iamlinhui/rpt/blob/tunnel_new/doc/MUX.md)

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

    C->>C: 从 TunnelPool 轮询取隧道
    C->>L: 连接 localIp:localPort
    C->>S: TYPE_CONNECTED (回复, 经隧道)

    S->>S: 绑定 tunnel ↔ externalChannel<br/>autoRead=true

    loop 数据双向转发
        U->>S: 数据
        S->>C: TYPE_DATA (经共享隧道)
        C->>L: 转发
        L->>C: 响应
        C->>S: TYPE_DATA (经共享隧道)
        S->>U: 响应
    end

    U->>S: 断开
    S->>C: TYPE_DISCONNECTED
    C->>L: 关闭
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
    C->>S: TYPE_CONNECTED (回复, 经隧道)

    S->>S: 绑定 tunnel ↔ externalChannel<br/>autoRead=true

    loop 数据双向转发
        U->>S: 数据
        S->>C: TYPE_DATA (经共享隧道)
        C->>L: 转发
        L->>C: 响应
        C->>S: TYPE_DATA (经共享隧道)
        S->>U: 响应
    end

    U->>S: 断开
    S->>C: TYPE_DISCONNECTED
    C->>L: 关闭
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

## 隧道池与多路复用

```mermaid
graph LR
    subgraph "TunnelPool (Java/Go)"
        INIT["Init()<br/>建立 n 条隧道"] --> T1["隧道 1"]
        INIT --> T2["隧道 2"]
        INIT --> T3["隧道 3"]
    end

    PICK["Pick()"] -->|"轮询选取<br/>承载新会话"| T2
    T1 -.->|"断线自动补连<br/>指数退避"| T1
```

- 客户端认证成功后建立 n 条共享数据隧道（`TYPE_TUNNEL` 注册）
- 每个外部会话通过 `channelId` 在隧道上路由，k 个会话复用 n 条隧道
- `STREAM_SET` 反向索引：隧道断开时按索引清理其上所有会话
- `Pick()` 轮询分配，负载均衡
- 隧道断线自动补连（指数退避，上限 30s），不影响控制通道和其他隧道
