# Install and first run

[English](Install-Guide) | [简体中文](Install-Guide.zh-CN)

## Requirements

- Windows with the .NET 8 SDK.
- Visual Studio 2022 or Build Tools configured to build WinUI 3 applications. Run `dotnet --info` to inspect the selected SDK.

## Install the CLI

```powershell
dotnet tool install --global XamlNexus
xamlnexus --version
xamlnexus --help
xamlnexus doctor --environment
```

If the command is unavailable in a new terminal, ensure the global .NET tools directory is on your PATH. The published package can lag behind the repository documentation; check the installed help before using a newer command.

This guide describes the 1.0.5 source. `doctor --environment` checks the local environment before project creation; it does not replace building and launching an app. Explore the [Gallery](Gallery), or run `xamlnexus gallery` for the version matching an official tool package.

## Create and run

From the directory where you want the project:

```powershell
xamlnexus new MyApp
cd MyApp
xamlnexus run
```

Running `xamlnexus` with no arguments opens an interactive creator. `run` builds and launches the app in Debug/x64/unpackaged mode. Press **Ctrl+C** before editing or running another command. It does not watch files or provide hot reload. If creation chose a suffixed directory because `MyApp` already existed, use the path in its completion message.

## Next steps

- Edit `MyApp.MainPanel/MainPage.xaml` and `MyApp.MainPanel/ViewModels/MainViewModel.cs`.
- Add a page: `xamlnexus page add Workspace --dry-run`, then `xamlnexus page add Workspace`.
- Inspect components with `xamlnexus recipes` and add one, for example `xamlnexus add sqlite`.
- If the build fails, run `xamlnexus doctor` and read the build output.

See the [full quickstart](Quickstart) and [command reference](Commands).

## Update or uninstall

```powershell
dotnet tool update --global XamlNexus
dotnet tool uninstall --global XamlNexus
```

Updating the CLI does not automatically update projects you already generated. See [project upgrade](Project-Upgrade).
