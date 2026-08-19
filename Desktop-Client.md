# 桌面客户端

基于 [Wails](https://wails.io/) (Go + Web 前端) 的图形界面客户端，无需手动编辑配置文件。

> 项目中只有这一个桌面客户端（基于 Wails v2）；不存在 JavaFX 版本的桌面客户端。源码位于 `rpt-desktop-go/`，产品版本 2.7.0。

---

## 截图

| 界面 | 截图 |
|------|------|
| 主界面 | ![main](https://raw.githubusercontent.com/iamlinhui/rpt/master/doc/desktop/start.png) |
| 系统配置 | ![config](https://raw.githubusercontent.com/iamlinhui/rpt/master/doc/desktop/config.png) |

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
- 可视化添加 / 删除 TCP、UDP、HTTP、SOCKS5 映射
- 实时控制台日志输出
- 系统托盘运行
- 配置持久化

## 支持平台

| 平台 | 支持 |
|------|------|
| Windows | ✅ |
| macOS | ✅ |
| Linux | ✅ |
