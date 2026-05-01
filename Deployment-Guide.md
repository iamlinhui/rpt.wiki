# 部署指南

多种部署方式，适合不同环境。

---

## 方式一：直接运行

最简单的方式，适合快速体验和测试。

```bash
# 服务端
java -jar rpt-server-2.6.1.jar -c server.yml

# Java 客户端
java -jar rpt-client-2.6.1.jar -c client.yml

# Go 客户端
./rpt-client-go -config client.yml
```

## 方式二：生产环境部署（Java）

在 jar 包的当前目录下新建 `conf` 文件夹，将配置文件和证书放入其中。

### 目录结构

**服务端：**

```
/opt/rpt-server/
├── rpt-server-2.6.1.jar
├── conf/
│   ├── server.yml
│   ├── ca.crt
│   ├── server.crt
│   ├── pkcs8_server.key
│   ├── domain.crt          # HTTPS 域名证书（可选）
│   ├── pkcs8_domain.key    # HTTPS 域名私钥（可选）
│   └── Country.mmdb        # GeoIP 数据库（可选）
└── logs/
```

**客户端：**

```
/opt/rpt-client/
├── rpt-client-2.6.1.jar
├── conf/
│   ├── client.yml
│   ├── ca.crt
│   ├── client.crt
│   └── pkcs8_client.key
└── logs/
```

### 启动脚本

**`start.sh`：**

```bash
#!/bin/bash
cd "$(dirname "$0")"
java -server -d64 -XX:+UseG1GC -XX:MaxGCPauseMillis=200 \
     -Dnetworkaddress.cache.ttl=600 \
     -Djava.security.egd=file:/dev/./urandom \
     -Djava.awt.headless=true \
     -Duser.timezone=Asia/Shanghai \
     -Duser.country=CN \
     -Dclient.encoding.override=UTF-8 \
     -Dfile.encoding=UTF-8 \
     -Xbootclasspath/a:./conf \
     -jar rpt*.jar > /dev/null 2>&1 & echo $! > pid.file &
echo "Started, PID: $(cat pid.file)"
```

**`stop.sh`：**

```bash
#!/bin/bash
kill $(cat pid.file) && rm pid.file
echo "Stopped"
```

### JVM 参数说明

| 参数 | 说明 |
|------|------|
| `-XX:+UseG1GC` | 使用 G1 垃圾收集器 |
| `-XX:MaxGCPauseMillis=200` | GC 最大停顿目标 200ms |
| `-Dnetworkaddress.cache.ttl=600` | DNS 缓存 10 分钟 |
| `-Djava.security.egd=file:/dev/./urandom` | 加速 SSL 随机数生成 |
| `-Xbootclasspath/a:./conf` | 将 conf 目录加入 classpath |

## 方式三：Docker 部署

### rpt-server

```bash
# 1. 构建镜像
cd rpt-server
mvn clean package -Dmaven.test.skip=true
docker build -f Dockerfile -t rpt-server .

# 2. 准备配置文件目录
mkdir -p /opt/rpt/conf
# 将 server.yml、ca.crt、server.crt、pkcs8_server.key 放入 /opt/rpt/conf/
# 如需 HTTPS: 放入 domain.crt、pkcs8_domain.key
# 如需 IP 过滤: 放入 Country.mmdb

# 3. 启动容器 (host 网络模式，直接暴露所有端口)
docker run -d \
  --network host \
  -v /opt/rpt/conf:/home/rpt/conf \
  --restart=always \
  --name rpt-server \
  rpt-server

# 或者指定端口映射
docker run -d \
  -p 6167:6167 \
  -p 80:80 \
  -p 443:443 \
  -p 8000:8000 \
  -p 4000-9999:4000-9999 \
  -v /opt/rpt/conf:/home/rpt/conf \
  --restart=always \
  --name rpt-server \
  rpt-server
```

### rpt-client (Java)

```bash
# 1. 构建镜像
cd rpt-client
mvn clean package -Dmaven.test.skip=true
docker build -f Dockerfile -t rpt-client .

# 2. 准备配置文件目录
mkdir -p /opt/rpt/conf
# 将 client.yml、ca.crt、client.crt、pkcs8_client.key 放入 /opt/rpt/conf/

# 3. 启动容器
docker run -d \
  --network host \
  -v /opt/rpt/conf:/home/rpt/conf \
  --restart=always \
  --name rpt-client \
  rpt-client
```

### rpt-client-go

```bash
# 1. 构建镜像
cd rpt-client-go
docker build -f Dockerfile -t rpt-client-go .

# 2. 准备配置文件目录
mkdir -p /opt/rpt/conf
# 将 client.yml、ca.crt、client.crt、pkcs8_client.key 放入 /opt/rpt/conf/

# 3. 启动容器
docker run -d \
  --network host \
  -v /opt/rpt/conf:/home/rpt/conf \
  --restart=always \
  --name rpt-client-go \
  rpt-client-go
```

> **提示**：客户端使用 `--network host` 模式时可直接访问宿主机的本地服务（如 127.0.0.1:3389）。若不使用 host 模式，`localIp` 需改为宿主机的 Docker 网桥 IP（通常为 `172.17.0.1`）或使用 `host.docker.internal`。

### 使用 Docker Hub 镜像（免构建）

```bash
# rpt-server
docker run -d --network host -v /opt/rpt/conf:/home/rpt/conf --restart=always --name rpt-server promptness/rpt-server:2.6.1

# rpt-client (Java)
docker run -d --network host -v /opt/rpt/conf:/home/rpt/conf --restart=always --name rpt-client promptness/rpt-client:2.6.1

# rpt-client-go
docker run -d --network host -v /opt/rpt/conf:/home/rpt/conf --restart=always --name rpt-client-go promptness/rpt-client-go:2.6.1
```

Docker Hub 镜像地址：
- https://hub.docker.com/r/promptness/rpt-server
- https://hub.docker.com/r/promptness/rpt-client
- https://hub.docker.com/r/promptness/rpt-client-go

## 方式四：Systemd 服务（Linux）

### Go 客户端

创建 `/etc/systemd/system/rpt-client-go.service`：

```ini
[Unit]
Description=RPT Client Go
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/rpt
ExecStart=/opt/rpt/rpt-client-go -config client.yml
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### Java 客户端

创建 `/etc/systemd/system/rpt-client.service`：

```ini
[Unit]
Description=RPT Client Java
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/rpt-client
ExecStart=/usr/bin/java -server -XX:+UseG1GC -XX:MaxGCPauseMillis=200 -Dnetworkaddress.cache.ttl=600 -Djava.security.egd=file:/dev/./urandom -Djava.awt.headless=true -Duser.timezone=Asia/Shanghai -Dclient.encoding.override=UTF-8 -Dfile.encoding=UTF-8 -Xbootclasspath/a:./conf -jar rpt-client-2.6.1.jar
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### Java 服务端

创建 `/etc/systemd/system/rpt-server.service`：

```ini
[Unit]
Description=RPT Server
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/rpt-server
ExecStart=/usr/bin/java -server -XX:+UseG1GC -XX:MaxGCPauseMillis=200 -Dnetworkaddress.cache.ttl=600 -Djava.security.egd=file:/dev/./urandom -Djava.awt.headless=true -Duser.timezone=Asia/Shanghai -Dclient.encoding.override=UTF-8 -Dfile.encoding=UTF-8 -Xbootclasspath/a:./conf -jar rpt-server-2.6.1.jar
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### 管理命令

```bash
# 加载配置
sudo systemctl daemon-reload

# 启用开机自启
sudo systemctl enable rpt-client-go

# 启动 / 停止 / 重启 / 状态
sudo systemctl start rpt-client-go
sudo systemctl stop rpt-client-go
sudo systemctl restart rpt-client-go
sudo systemctl status rpt-client-go

# 查看日志
journalctl -u rpt-client-go -f
```

## 方式五：Windows 服务

使用 [WinSW](https://github.com/winsw/winsw/releases) 注册 Windows 服务。

### 步骤

1. 下载 `WinSW-x64.exe`，重命名为 `rpt-client.exe`
2. 与 `rpt-client.jar` 放在同一目录
3. 创建 `rpt-client.xml`：

```xml
<service>
    <id>rpt-client</id>
    <name>RPT Client</name>
    <description>RPT Client - Reverse Proxy Tool</description>
    <executable>java</executable>
    <arguments>-server -d64 -XX:+UseG1GC -XX:MaxGCPauseMillis=200 -Dnetworkaddress.cache.ttl=600 -Djava.security.egd=file:/dev/./urandom -Djava.awt.headless=true -Duser.timezone=Asia/Shanghai -Duser.country=CN -Dclient.encoding.override=UTF-8 -Dfile.encoding=UTF-8 -Xbootclasspath/a:./conf -jar rpt-client.jar</arguments>
    <log mode="roll-by-size">
        <sizeThreshold>10240</sizeThreshold>
        <keepFiles>3</keepFiles>
    </log>
</service>
```

4. 管理服务：

```cmd
rpt-client.exe install    # 安装服务
rpt-client.exe start      # 启动
rpt-client.exe stop       # 停止
rpt-client.exe uninstall  # 卸载
```

## 防火墙配置

### 服务端需要开放的端口

| 端口 | 协议 | 用途 | 必须 |
|------|------|------|------|
| 6167 | TCP | 客户端通讯 | ✅ |
| 80 | TCP | HTTP 代理 | 可选 |
| 443 | TCP | HTTPS 代理 | 可选 |
| 8000 | TCP | Dashboard | 可选 |
| 4000-8000 | TCP/UDP | 暴露端口范围 | 按需 |

### Linux 防火墙

```bash
# iptables
iptables -A INPUT -p tcp --dport 6167 -j ACCEPT
iptables -A INPUT -p tcp --dport 4000:8000 -j ACCEPT
iptables -A INPUT -p udp --dport 4000:8000 -j ACCEPT

# firewalld
firewall-cmd --permanent --add-port=6167/tcp
firewall-cmd --permanent --add-port=4000-8000/tcp
firewall-cmd --permanent --add-port=4000-8000/udp
firewall-cmd --reload
```

### 云服务器安全组

在云控制台的安全组中添加入站规则，开放对应端口。

