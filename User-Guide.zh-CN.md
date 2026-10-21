# 用户手册

[English](User-Guide) | [简体中文](User-Guide.zh-CN)

## 首次开发

1. [快速开始](Quickstart.zh-CN)：安装 → 创建 → 运行 → 修改首页 → 添加页面 → 添加组件。
2. [页面开发](Page-Development.zh-CN)：普通 Page、ViewModel、依赖注入与页面生命周期。
3. [设置](Settings.zh-CN)与[多语言](Localization.zh-CN)：配置持久化、恢复、主题与运行时语言切换。
4. [AI 开发指导：内置 CLI skills 与生成应用的架构和规范。](AI-Guidance.zh-CN)

## 按需添加能力

| 能力 | 文档 |
|---|---|
| SQLite 与数据访问 | [SQLite](SQLite.zh-CN) |
| 托盘、菜单和通知 | [系统托盘](System-Tray.zh-CN) |
| 更新检查和安装流程 | [在线更新](App-Update.zh-CN) |

使用 `xamlnexus recipes` 查看当前工具提供的组件，使用 `xamlnexus list` 查看项目已安装的模块。`settings` 的添加方式见快速开始；`editorconfig` 用于添加编辑器配置。

## 常用命令

完整参数、默认值、适用范围和退出码见[命令详解](Commands.zh-CN)。

| 任务 | 示例 |
|---|---|
| 创建默认项目 | `xamlnexus new MyApp` |
| 开发运行 | `xamlnexus run` |
| 添加普通页面 | `xamlnexus page add Orders` |
| 添加详情/表单页面 | `xamlnexus page add OrderDetails --kind details` |
| 添加能力 | `xamlnexus add sqlite` |
| 预览组件移除 | `xamlnexus remove sqlite --dry-run` |
| 预览组件更新 | `xamlnexus update sqlite --dry-run` |
| 预览全部组件更新 | `xamlnexus update --all --dry-run` |
| 预览脚手架升级 | `xamlnexus upgrade --dry-run` |
| 检查项目 | `xamlnexus validate` |
| 查看项目维护状态 | `xamlnexus status` |
| 诊断环境与集成 | `xamlnexus doctor` |
| 查看帮助 | `xamlnexus --help` |

项目命令在生成项目目录执行，或通过 `--project` 指定路径。`run` 当前使用 Debug／x64／非打包模式；不提供 watch 或热重载。

## 维护与交付

- [PR 流程与校验开关](PR-Checks.zh-CN)：自动检查的触发条件、合并限制，以及开启、关闭和调整方式。

- [变更预览和 JSON 输出](Change-Plans.zh-CN)：先检查自动修改计划，再应用变更。
- [项目升级](Project-Upgrade.zh-CN)：区分组件 `update` 与整体脚手架 `upgrade`，处理本地定制和合并冲突。
- [环境与项目诊断](Doctor.zh-CN)：定位 SDK、工程引用和能力接入问题。
- [生成项目发布说明](Application-Release)：安装器、签名和更新资产的准备。实际使用时以生成项目自己的 `RELEASING.md` 与 `eng/publishing/release.json` 为准。

生成的源码和配置都可以修改。内容差异会产生提示；自动移除或升级可能覆盖用户修改时，会报告冲突并停止写入。详情见[产品模型](Product-Model.zh-CN)。

[列表页面模板](List-Page.zh-CN)：搜索、异步加载、取消与替换数据源。

业务参数导航与未保存保护见[业务页面](Page-Development.zh-CN#从启动参数打开业务记录)；单实例与安全退出见[应用激活](Application-Activation.zh-CN)和[混合宿主关闭保护](Hybrid-Close.zh-CN)。
