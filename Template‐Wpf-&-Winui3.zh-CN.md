# WinUI 3 前端 + WPF 后台宿主

[English](Template%E2%80%90Wpf-&-Winui3) | [简体中文](Template%E2%80%90Wpf-&-Winui3.zh-CN)

`hybrid` 预设让 WinUI 3 前端配合 WPF 后台宿主。需要将后台服务、数据或托盘生命周期放在前端进程之外时，可选择此模板。

## 创建

```powershell
xamlnexus new HybridApp --preset hybrid
cd HybridApp
xamlnexus run
```

`run` 启动 WPF 宿主，由宿主管理前端。修改项目之前先按 **Ctrl+C** 停止运行。`--profile basic` 会省去完整设置面板，但不会移除混合架构内置的托盘和更新能力。

## 工程分工

| 部分 | 职责 |
|---|---|
| `HybridApp.MainPanel` | WinUI 页面与 ViewModel |
| `HybridApp.UI` | WinUI 前端与导航 |
| `HybridApp` | WPF 宿主、服务生命周期、托盘和后台模块 |
| 前端 ↔ 宿主 | 命名管道上的 gRPC/Protobuf 通信 |

混合架构中，SQLite 数据访问与迁移在宿主运行。Recipe 会提供 AppState RPC 示例，但自定义业务 RPC 协议需要自行编写。`page add` 只生成前端页面和导航入口，不生成后台协议。

## 下一步

```powershell
xamlnexus page add Workspace --dry-run
xamlnexus page add Workspace
xamlnexus add sqlite --dry-run
```

继续阅读[页面开发](Page-Development.zh-CN)、[SQLite](SQLite.zh-CN)和[架构说明](Architecture.zh-CN)。

## 二次激活与关闭保护

再次启动时，宿主把参数转交给已有实例，再投递到 UI 的业务导航；关闭或重启需等待 UI 同意并退出，取消关闭会保留宿主和编辑内容。队列回执不等于业务操作已完成。详见[应用激活](Application-Activation.zh-CN)、[混合关闭保护](Hybrid-Close.zh-CN)和[模块清理](Module-Lifecycle.zh-CN)。
