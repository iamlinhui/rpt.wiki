# 架构设计

RPT 的协议设计、网络模型和核心技术细节。

---

## 整体架构

```
┌──────────────────────────────────────────────────┐
│                  rpt-server (公网)                 │
│                                                    │
│  ServerApplication (:6167)  ←── mTLS 客户端通讯     │
│  HttpApplication   (:80)    ←── HTTP 域名路由       │
│  HttpsApplication  (:443)   ←── HTTPS 域名路由      │
│  DashboardApp      (:8000)  ←── Web 管理面板        │
│  RegisterExecutor           ←── TCP/UDP 动态端口绑定 │
│                                                    │
│  ServerChannelCache         ←── 连接/域名/流量状态    │
│  TrafficStatsCache          ←── 流量统计 + 流速计算   │
└──────────────────────────────────────────────────┘
                    ↕ SSL 加密隧道
┌──────────────────────────────────────────────────┐
│               rpt-client (内网)                    │
│                                                    │
│  控制连接 ←── 注册/心跳/连接通知                      │
│  代理连接池 ←── 数据转发（TLS 连接复用）               │
│  本地连接 ←── 连接内网服务                            │
└──────────────────────────────────────────────────┘
```

## 协议设计

### 消息帧格式

```
┌──────────┬──────────────────┬───────────────────────┬────────────┬──────────┬─────────┐
│ 帧长度(4B)│ messageType(4B) │ serializationType(4B) │ metaLen(4B)│ meta(变长)│ data(变长)│
└──────────┴──────────────────┴───────────────────────┴────────────┴──────────┴─────────┘
```

- **帧长度**：`LengthFieldBasedFrameDecoder` / `LengthFieldPrepender` 处理，最大 16MB
- **messageType**：消息类型枚举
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

### 连接模型

```
控制连接（单条 mTLS）── REGISTER / AUTH / CONNECTED / DISCONNECTED / KEEPALIVE
代理连接1（独立 TLS）── DATA (session A)
代理连接2（独立 TLS）── DATA (session B)
代理连接3（独立 TLS）── DATA (session C)
```

每个代理会话一条独立 TLS 连接，完全隔离，一个会话故障不影响其他。

## 安全模型

RPT 实现了 **5 层安全防护**：

| 层级 | 机制 | 说明 |
|------|------|------|
| 传输层 | **强制 mTLS** | OpenSSL Provider，双向证书验证 |
| 身份层 | **clientKey** | UUID 密钥授权 |
| 网络层 | **IP 地域过滤** | MaxMind GeoIP，国家级 IP 过滤 |
| 端口层 | **范围授权** | 每个 clientKey 限制 minPort~maxPort |
| 应用层 | **HTTP Basic Auth** | 域名级 HTTP 认证 |
| 帧层 | **16MB 上限** | 防止恶意超大帧导致 OOM |

## 零拷贝传输

数据转发全链路零拷贝：

```
接收 → TLS 解密 → LengthFieldBasedFrameDecoder
  → MessageDecoder: byteBuf.retainedSlice()   ← 不复制，共享内存
  → Message.dataBuf (ByteBuf 引用)
  → MessageEncoder: out.writeBytes(dataBuf)    ← 直接写入
  → TLS 加密 → 发送
```

关键方法：
- `retainedSlice()` — 创建共享内存视图，不复制底层数据
- `buf.retain()` — 增加引用计数，传递 ByteBuf 所有权
- 数据始终在 **Netty Direct Memory（堆外内存）** 中流转

## 背压流控

通过 Netty 的 `channelWritabilityChanged` + `autoRead` 实现：

```java
// TcpHandler.java
public void channelWritabilityChanged(ChannelHandlerContext ctx) {
    Channel proxyChannel = ctx.channel().attr(Server.PROXY).get();
    if (proxyChannel != null) {
        proxyChannel.config().setAutoRead(ctx.channel().isWritable());
    }
}
```

当下游写缓冲区满（`isWritable() = false`）时，暂停上游读取，防止 OOM。写缓冲区释放后自动恢复。

## TCP 代理流程

```
1. 外部连接 → TcpHandler.channelActive()
   → 暂停读取 (autoRead=false)
   → 向客户端发送 TYPE_CONNECTED

2. 客户端收到 TYPE_CONNECTED
   → 从连接池取 proxyConn
   → 连接本地服务 (localIp:localPort)
   → 回复 TYPE_CONNECTED

3. 服务端收到 TYPE_CONNECTED
   → 绑定 proxyChannel ↔ externalChannel
   → 恢复读取 (autoRead=true)

4. 数据双向转发
   外部 → TcpHandler → TYPE_DATA → 客户端 → 本地服务
   本地服务 → 客户端 → TYPE_DATA → DataExecutor → 外部
```

## HTTP 代理流程

```
1. 外部 HTTP 请求 → HttpServerCodec → HttpObjectAggregator → RequestHandler

2. RequestHandler.channelRead0()
   → 解析 Host 头获取域名
   → 查找 ServerDomainChannelMap
   → Basic Auth 验证（如果配置了 token）
   → 暂存请求，暂停读取
   → 向客户端发送 TYPE_CONNECTED

3. 客户端回复 TYPE_CONNECTED
   → ConnectedExecutor 绑定 proxyChannel ↔ localChannel
   → 触发 userEventTriggered(ProxyType.HTTP)

4. RequestHandler.userEventTriggered()
   → 移除 HttpServerCodec + HttpObjectAggregator  ← 关键！
   → 重新编码暂存的请求为原始字节，发送
   → 之后退化为原始 TCP 透传（支持 WebSocket）
```

## UDP 代理流程

```
1. 外部 UDP 数据报 → UdpHandler.channelRead0()
   → 以 sender IP:Port 作为虚拟 channelId
   → 检查 lastActiveMap 更新活跃时间

2. 首次：
   → 缓冲数据到 channelBufferMap（最多 64 个包）
   → 向客户端发送 TYPE_CONNECTED

3. 客户端回复 TYPE_CONNECTED
   → bindProxy() 绑定 proxyChannel
   → 刷新缓冲数据

4. 后续：直接通过 proxyChannel 发送 TYPE_DATA

5. 超时回收：
   → cleanIdleSessions() 每 30 秒检查一次
   → 超过 60 秒未活跃的会话自动 removeSession()
```

## 心跳保活

| 端 | 机制 | 间隔 |
|----|------|------|
| 服务端 | Netty `IdleStateHandler`：60s 读空闲 / 30s 写空闲 | 30s 写 / 60s 读 |
| Java 客户端 | 同上 | 同上 |
| Go 客户端 | 应用层 keepalive goroutine：15s 检查，30s 写空闲发送 | 30s 写 / 90s 读 |

服务端 60s 内未收到任何数据（包括心跳）则认为客户端已断开，关闭连接。

## 连接池（Go 客户端）

```go
Pool {
    coreSize: 3        // 预热连接数
    maxSize:  128      // 最大连接数
    queue:    chan *Conn // 缓冲通道
}
```

- `Init()` 时预热 3 条 TLS 连接
- `Get()` 优先从池中取，池空时同步新建
- `Put()` 归还连接到池，池满则关闭
- 每条连接内置 keepalive goroutine

