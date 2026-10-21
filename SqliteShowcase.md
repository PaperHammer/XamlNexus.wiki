# SqliteShowcase: example migration / 示例迁移

旧 SqliteShowcase 示例已由当前 Gallery 和独立业务工作流替代。保留此页供旧链接跳转；当前仓库不再包含 `samples/SqliteShowcase`，旧构建命令与路径不再适用。

The former SqliteShowcase has been replaced by the Gallery and standalone business workflow. This page preserves older links; the current repository no longer contains `samples/SqliteShowcase`, so its old build commands and paths no longer apply.

| 目标 / Goal | 当前入口 / Current guide |
|---|---|
| 交互演示、SQLite CRUD、备份与恢复 / Interactive examples, SQLite CRUD, backup and restore | [Gallery](Gallery) |
| 生成应用的订单流程、持久化及升级验收 / Generated-app order workflow, persistence and upgrade acceptance | [BusinessWorkflow](BusinessWorkflow) |
| SQLite Recipe 数据层接入 / SQLite Recipe integration | [English](SQLite) · [简体中文](SQLite.zh-CN) |

Gallery 的业务界面、备份恢复界面为示例应用自己的实现，不会随安装 SQLite Recipe 自动生成。Gallery 不包含托盘；应用需要托盘时可参考[托盘组件](System-Tray.zh-CN)。

The Gallery's business and backup/restore UI is application-owned demonstration code, not generated SQLite Recipe UI. Gallery has no tray; applications that need it can use the [tray Recipe](System-Tray).
