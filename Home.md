# XamlNexus Wiki

[English](Home) | [简体中文](Home.zh-CN)

XamlNexus is a .NET CLI for creating Windows desktop applications. Choose a pure WinUI 3 application or a WinUI 3 frontend with a WPF background host. You own and can edit the generated source.

## Start here

1. [Install XamlNexus](Install-Guide) on Windows with the .NET 8 SDK and a WinUI build environment.
2. Create and run an app:

   ```powershell
   xamlnexus new MyApp
   cd MyApp
   xamlnexus run
   ```

3. Press **Ctrl+C** to stop it. Edit `MyApp.MainPanel/MainPage.xaml` or [add a page](Page-Development).

The [Wiki documentation](Documentation) describes the current source and may include features not yet in the published NuGet package. Check `xamlnexus --help` for your installed version.

## Choose a path

| Goal | Read |
|---|---|
| Create a single-process WinUI app | [WinUI 3 template](Template%E2%80%90Winui3) |
| Use a WPF background host | [WinUI 3 + WPF template](Template%E2%80%90Wpf-&-Winui3) |
| Learn commands, pages, and components | [User guide](User-Guide) |
| Understand architecture and modules | [Technical documentation](Technical-Guide) |
| Update an existing project | [Project upgrade](Project-Upgrade) |

## Help and contribution

[Command reference](Commands) · [Diagnostics](Doctor) · [Releases](https://github.com/PaperHammer/XamlNexus/releases) · [Issues](https://github.com/PaperHammer/XamlNexus/issues) · [Pull requests](https://github.com/PaperHammer/XamlNexus/pulls)
