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

The [Wiki documentation](Documentation) describes the 1.0.5 source. Check `xamlnexus --version` and `xamlnexus --help` against your installed tool. If its published package lacks a feature, follow the [quickstart](Quickstart) to build from source.

## Choose a path

| Goal | Read |
|---|---|
| Create a single-process WinUI app | [WinUI 3 template](Template%E2%80%90Winui3) |
| Use a WPF background host | [WinUI 3 + WPF template](Template%E2%80%90Wpf-&-Winui3) |
| Learn commands, pages, and components | [User guide](User-Guide) |
| Understand architecture and modules | [Technical documentation](Technical-Guide) |
| Update an existing project | [Project upgrade](Project-Upgrade) |
| Explore matching examples and offline source | [Gallery](Gallery) |
| Build list, details, and form pages | [Page development](Page-Development) · [List template](List-Page) |
| Handle activation and unsaved work | [Application activation](Application-Activation) · [Navigation guards](Navigation) · [Hybrid shutdown](Hybrid-Close) |
| Work with AI coding tools | [AI development guidance](AI-Guidance) |
| Verify persistence and upgrades | [Standalone business sample](BusinessWorkflow) |

The Wiki is maintained in its own Git repository. It documents source capabilities; publishing the official tool follows the [tool release policy](Tool-Release). Generated-app installers and signing are covered separately in [application release setup](Application-Release).

Source links are pinned to [the 1.0.5 source commit](https://github.com/PaperHammer/XamlNexus/commit/965a0e87e51491346895fed0d3b7a943aed0f900); they do not depend on whether `main` has merged the release.

## Help and contribution

[Command reference](Commands) · [Diagnostics](Doctor) · [Releases](https://github.com/PaperHammer/XamlNexus/releases) · [Issues](https://github.com/PaperHammer/XamlNexus/issues) · [Pull requests](https://github.com/PaperHammer/XamlNexus/pulls)
