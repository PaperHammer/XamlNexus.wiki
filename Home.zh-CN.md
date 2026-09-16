# XamlNexus Wiki

[English](Home) | [简体中文](Home.zh-CN)

XamlNexus 是用于创建 Windows 桌面应用的 .NET 命令行脚手架。可选择纯 WinUI 3 应用，或 WinUI 3 前端加 WPF 后台宿主。生成后的源码可以自由修改。

## 从这里开始

1. 在 Windows 上准备 .NET 8 SDK 和 WinUI 构建环境，然后[安装 XamlNexus](Install-Guide.zh-CN)。
2. 创建并运行应用：

   ```powershell
   xamlnexus new MyApp
   cd MyApp
   xamlnexus run
   ```

3. 按 **Ctrl+C** 停止应用。修改 `MyApp.MainPanel/MainPage.xaml`，或[添加页面](Page-Development.zh-CN)。

[Wiki 文档](Documentation.zh-CN)以当前源码为准，可能包含尚未发布到 NuGet 的功能。请用 `xamlnexus --help` 确认本机版本支持的命令。

## 按任务查找

| 目标 | 阅读 |
|---|---|
| 创建单进程 WinUI 应用 | [WinUI 3 模板](Template%E2%80%90Winui3.zh-CN) |
| 使用 WPF 后台宿主 | [WinUI 3 + WPF 模板](Template%E2%80%90Wpf-&-Winui3.zh-CN) |
| 了解命令、页面和可选组件 | [用户手册](User-Guide.zh-CN) |
| 理解架构与模块 | [技术说明](Technical-Guide.zh-CN) |
| 升级已生成项目 | [项目升级](Project-Upgrade.zh-CN) |

## 获取帮助和参与项目

[命令详解](Commands.zh-CN) · [环境诊断](Doctor.zh-CN) · [发布版本](https://github.com/PaperHammer/XamlNexus/releases) · [反馈问题](https://github.com/PaperHammer/XamlNexus/issues) · [提交拉取请求](https://github.com/PaperHammer/XamlNexus/pulls)
