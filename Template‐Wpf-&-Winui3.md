# WinUI 3 frontend + WPF host

[English](Template%E2%80%90Wpf-&-Winui3) | [简体中文](Template%E2%80%90Wpf-&-Winui3.zh-CN)

The `hybrid` preset pairs a WinUI 3 frontend with a WPF background host. Choose it when background services, data, or tray lifetime belong outside the frontend process.

## Create

```powershell
xamlnexus new HybridApp --preset hybrid
cd HybridApp
xamlnexus run
```

`run` starts the WPF host, which manages the frontend. Stop it with **Ctrl+C** before changing the project. `--profile basic` omits the full settings panel but does not remove the hybrid host's built-in tray and update capabilities.

## How the projects fit together

| Part | Responsibility |
|---|---|
| `HybridApp.MainPanel` | Shared WinUI pages and ViewModels |
| `HybridApp.UI` | WinUI frontend and navigation |
| `HybridApp` | WPF host, service lifetime, tray, and backend modules |
| Frontend ↔ host | Named-pipe gRPC/Protobuf communication |

For hybrid SQLite, data access and migrations run in the host. The Recipe supplies an AppState RPC example, but custom business RPC contracts remain your work. `page add` creates a frontend page and navigation entry; it does not create a backend protocol.

## Next steps

```powershell
xamlnexus page add Workspace --dry-run
xamlnexus page add Workspace
xamlnexus add sqlite --dry-run
```

See [page development](Page-Development), [SQLite](SQLite), and the [architecture guide](Architecture).

## Secondary activation and guarded shutdown

Subsequent launches forward arguments to the running host and then to UI business navigation. Shutdown or restart waits for UI approval and exit; canceling close retains the host and edits. A queue receipt does not mean a business operation has completed. See [application activation](Application-Activation), [hybrid close protection](Hybrid-Close), and [module cleanup](Module-Lifecycle).
