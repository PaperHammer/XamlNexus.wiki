# WinUI 3 application

[English](Template%E2%80%90Winui3) | [简体中文](Template%E2%80%90Winui3.zh-CN)

The default `winui` preset creates a single-process WinUI 3 application. Choose it when the UI and application services can run together.

## Create

```powershell
xamlnexus new MyApp --preset winui
cd MyApp
xamlnexus run
```

`--preset winui` is the default and can be omitted. The `standard` profile includes the settings panel. Use `--profile basic` to start without that panel while retaining theme, localization, navigation, DI, configuration, and logging foundations.

## Where to work

| Task | Generated location |
|---|---|
| Home page layout | `MyApp.MainPanel/MainPage.xaml` |
| Home page state and logic | `MyApp.MainPanel/ViewModels/MainViewModel.cs` |
| Main window | `MyApp.UI/MainWindow.xaml` |
| Navigation registration | `MyApp.UI/Navigation/` |
| Service registration | `MyApp.UI/Modules/` |

Use `xamlnexus page add Workspace` for a page and ViewModel. The default is a blank page; `--kind list|details|form` adds list, details, or form templates whose data sources you connect to business services. [Page development](Page-Development) explains the generated files and navigation integration.

## Optional capabilities

```powershell
xamlnexus recipes
xamlnexus add sqlite --dry-run
xamlnexus add sqlite
```

For pure WinUI, `settings`, `sqlite`, `tray`, `updater`, and `editorconfig` are available as appropriate. `updater` depends on `settings` and requires your own update source. Read the [product model](Product-Model) for profiles and component boundaries, and the [architecture guide](Architecture) for runtime design.

## Activation and shutdown

Launch arguments can open registered business pages. Leave guards protect unsaved changes, synchronous page-entry failures roll back framework navigation state, and application shutdown awaits asynchronous service cleanup. See [application activation](Application-Activation), [navigation lifecycle](Navigation), and [module cleanup](Module-Lifecycle).
