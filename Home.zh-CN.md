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

[Wiki 文档](Documentation.zh-CN)对应 1.0.5 源码。使用 `xamlnexus --version` 与 `xamlnexus --help` 核对本机工具；若发行包尚未包含某项功能，可按[快速开始](Quickstart.zh-CN)从源码构建。

## 按任务查找

| 目标 | 阅读 |
|---|---|
| 创建单进程 WinUI 应用 | [WinUI 3 模板](Template%E2%80%90Winui3.zh-CN) |
| 使用 WPF 后台宿主 | [WinUI 3 + WPF 模板](Template%E2%80%90Wpf-&-Winui3.zh-CN) |
| 了解命令、页面和可选组件 | [用户手册](User-Guide.zh-CN) |
| 理解架构与模块 | [技术说明](Technical-Guide.zh-CN) |
| 升级已生成项目 | [项目升级](Project-Upgrade.zh-CN) |
| 体验匹配版本的示例与离线源码 | [Gallery](Gallery) |
| 开发列表、详情和表单页面 | [页面开发](Page-Development.zh-CN) · [列表模板](List-Page.zh-CN) |
| 处理业务激活和未保存内容 | [应用激活](Application-Activation.zh-CN) · [导航保护](Navigation.zh-CN) · [混合关闭](Hybrid-Close.zh-CN) |
| 使用 AI 编码工具协作 | [AI 开发指导](AI-Guidance.zh-CN) |
| 验证真实数据与升级流程 | [独立业务样例](BusinessWorkflow) |

Wiki 使用独立 Git 仓库维护。本文档对应源码能力，正式工具发布仍需按[工具发布流程](Tool-Release)执行；生成应用的安装器与签名另见[应用发布](Application-Release.zh-CN)。

源码链接固定到 [1.0.5 源码提交](https://github.com/PaperHammer/XamlNexus/commit/965a0e87e51491346895fed0d3b7a943aed0f900)，无需等待 `main` 合入即可查看对应实现。

## 获取帮助和参与项目

[命令详解](Commands.zh-CN) · [环境诊断](Doctor.zh-CN) · [发布版本](https://github.com/PaperHammer/XamlNexus/releases) · [反馈问题](https://github.com/PaperHammer/XamlNexus/issues) · [提交拉取请求](https://github.com/PaperHammer/XamlNexus/pulls)
