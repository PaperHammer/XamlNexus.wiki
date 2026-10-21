# WinUI 3 应用

[English](Template%E2%80%90Winui3) | [简体中文](Template%E2%80%90Winui3.zh-CN)

默认的 `winui` 预设生成单进程 WinUI 3 应用。界面和应用服务可以在同一进程运行时，可从此模板开始。

## 创建

```powershell
xamlnexus new MyApp --preset winui
cd MyApp
xamlnexus run
```

`--preset winui` 是默认值，可以省略。`standard` 配置包含设置面板；`--profile basic` 省去该面板，但保留主题、多语言、导航、依赖注入、配置和日志基础设施。

## 从哪里修改

| 任务 | 生成位置 |
|---|---|
| 首页布局 | `MyApp.MainPanel/MainPage.xaml` |
| 首页状态与逻辑 | `MyApp.MainPanel/ViewModels/MainViewModel.cs` |
| 主窗口 | `MyApp.UI/MainWindow.xaml` |
| 导航注册 | `MyApp.UI/Navigation/` |
| 服务注册 | `MyApp.UI/Modules/` |

使用 `xamlnexus page add Workspace` 生成页面和 ViewModel。默认生成普通页面；使用 `--kind list|details|form` 可生成列表、详情或表单，数据源仍需自行接入业务服务。[页面开发](Page-Development.zh-CN)介绍生成文件和导航接入。

## 可选能力

```powershell
xamlnexus recipes
xamlnexus add sqlite --dry-run
xamlnexus add sqlite
```

纯 WinUI 可按需使用 `settings`、`sqlite`、`tray`、`updater` 和 `editorconfig`。`updater` 依赖 `settings`，还需自行配置更新源。配置与组件边界见[产品模型](Product-Model.zh-CN)；运行结构见[架构说明](Architecture.zh-CN)。

## 激活与退出

启动参数可打开已注册业务页面；未保存内容通过离开拦截保护，页面同步进入失败会回滚框架导航状态。应用退出等待异步服务清理。详见[应用激活](Application-Activation.zh-CN)、[导航生命周期](Navigation.zh-CN)和[模块清理](Module-Lifecycle.zh-CN)。
