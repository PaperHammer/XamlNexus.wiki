# 安装与首次运行

[English](Install-Guide) | [简体中文](Install-Guide.zh-CN)

## 环境要求

- Windows 和 .NET 8 SDK。
- 可编译 WinUI 3 应用的 Visual Studio 2022 或 Build Tools 环境。用 `dotnet --info` 检查当前选中的 SDK。

## 安装命令行工具

```powershell
dotnet tool install --global XamlNexus
xamlnexus --version
xamlnexus --help
xamlnexus doctor --environment
```

如果新终端中找不到命令，请检查全局 .NET 工具目录是否位于 PATH。已发布的 NuGet 包可能晚于仓库文档；使用新命令前先查看本机版本的帮助。

本文对应 1.0.5 源码。`doctor --environment` 可在创建项目前检查本地环境；它不代替构建与启动验收。示例体验见 [Gallery](Gallery)，也可执行 `xamlnexus gallery` 打开正式工具包匹配的版本。

## 创建并运行

在准备存放项目的目录中执行：

```powershell
xamlnexus new MyApp
cd MyApp
xamlnexus run
```

不带参数运行 `xamlnexus` 会进入交互式创建。`run` 以 Debug/x64/非打包模式构建并启动应用。编辑或再次运行命令前，按 **Ctrl+C** 停止应用。当前没有文件监听或热重载。如果 `MyApp` 已存在，创建器可能选择带后缀的目录；以完成提示中的路径为准。

## 下一步

- 修改 `MyApp.MainPanel/MainPage.xaml` 和 `MyApp.MainPanel/ViewModels/MainViewModel.cs`。
- 添加页面：先执行 `xamlnexus page add Workspace --dry-run`，再执行 `xamlnexus page add Workspace`。
- 用 `xamlnexus recipes` 查看组件，例如执行 `xamlnexus add sqlite`。
- 构建失败时运行 `xamlnexus doctor`，并查看构建输出。

更多示例见[完整快速开始](Quickstart.zh-CN)和[命令详解](Commands.zh-CN)。

## 更新或卸载

```powershell
dotnet tool update --global XamlNexus
dotnet tool uninstall --global XamlNexus
```

更新 CLI 不会自动更新已生成项目。参见[项目升级](Project-Upgrade.zh-CN)。
