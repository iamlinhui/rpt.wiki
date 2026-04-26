# 桌面客户端

基于 Wails 的图形界面客户端，无需手动编辑配置文件。

---

## 截图

| 界面 | 截图 |
|------|------|
| 主界面 | ![main](https://raw.githubusercontent.com/iamlinhui/rpt/master/doc/desktop/go/main.png) |
| 系统配置 | ![config](https://raw.githubusercontent.com/iamlinhui/rpt/master/doc/desktop/go/config.png) |
| TCP 映射 | ![tcp](https://raw.githubusercontent.com/iamlinhui/rpt/master/doc/desktop/go/tcp.png) |
| HTTP 映射 | ![http](https://raw.githubusercontent.com/iamlinhui/rpt/master/doc/desktop/go/http.png) |
| 删除映射 | ![delete](https://raw.githubusercontent.com/iamlinhui/rpt/master/doc/desktop/go/delete.png) |
| 控制台 | ![start](https://raw.githubusercontent.com/iamlinhui/rpt/master/doc/desktop/go/start.png) |

## 编译

### 前置条件

- Go 1.20+
- [Wails CLI](https://wails.io/docs/gettingstarted/installation)
- 前端构建工具（Node.js）

### 编译步骤

```bash
cd rpt-desktop-go
wails build
```

编译后的可执行文件在 `build/bin/` 目录下。

### 开发模式

```bash
cd rpt-desktop-go
wails dev
```

## 功能

- 可视化配置服务端连接信息
- 可视化添加 / 删除 TCP、UDP、HTTP 映射
- 实时控制台日志输出
- 系统托盘运行
- 配置持久化

## 支持平台

| 平台 | 支持 |
|------|------|
| Windows | ✅ |
| macOS | ✅ |
| Linux | ✅ |

