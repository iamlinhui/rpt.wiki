# 快速开始

5 分钟从零到运行。

---

## 前置条件

| 组件 | 要求 |
|------|------|
| 公网服务器 | 一台具有公网 IP 的服务器 |
| 服务端 | JDK/JRE 8+ |
| Java 客户端 | JDK/JRE 8+ |
| Go 客户端 | 无需额外环境（独立二进制） |

## 第一步：下载

从 [GitHub Releases](https://github.com/iamlinhui/rpt/releases) 下载最新版本，或自行编译：

```bash
git clone https://github.com/iamlinhui/rpt.git
cd rpt
mvn clean package -Dmaven.test.skip=true
```

## 第二步：部署服务端

将以下文件上传到公网服务器：

```
rpt-server-2.7.0.jar
conf/
├── server.yml
├── ca.crt
├── server.crt
└── pkcs8_server.key
```

编辑 `server.yml`：

```yaml
serverIp: 0.0.0.0
serverPort: 6167
token:
  - clientKey: b0cc39c7-1b78-4ff6-9486-020399f569e9
    minPort: 4000
    maxPort: 8000
```

启动：

```bash
java -jar rpt-server-2.7.0.jar -c conf/server.yml
```

## 第三步：启动客户端

编辑 `client.yml`：

```yaml
serverIp: 你的公网服务器IP
serverPort: 6167
clientKey: b0cc39c7-1b78-4ff6-9486-020399f569e9

config:
  - proxyType: TCP
    localIp: 127.0.0.1
    localPort: 3389
    remotePort: 4389
    description: rdp
```

**Java 客户端：**

```bash
java -jar rpt-client-2.7.0.jar -c conf/client.yml
```

**Go 客户端：**

```bash
./rpt-client-go -c client.yml
```

> Go 客户端支持 `-config` 与 `-c` 两种参数写法，默认查找 `conf/client.yml`，不存在时回退到 `client.yml`。

## 第四步：验证

通过 `公网IP:4389` 即可访问内网 3389 端口（如远程桌面）。

## 下一步

- 📝 [服务端配置详解](Server-Configuration)
- 📝 [客户端配置详解](Client-Configuration)
- 📦 [生产环境部署](Deployment-Guide)
