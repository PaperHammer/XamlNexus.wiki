# Technical documentation

[English](Technical-Guide) | [简体中文](Technical-Guide.zh-CN)

This section explains the scaffolding implementation and how to extend generated applications. For command usage, see the [user guide](User-Guide).

| Document | Questions covered |
|---|---|
| [Architecture and key flows](Architecture) | How the CLI generates projects, how each process architecture runs, and how automatic changes protect user code |
| [Module lifecycle](Module-Lifecycle) | Service registration, initialization order, page injection, and resource ownership |
| [Navigation contract](Navigation) | Page registration and integration with standard or custom windows |
| [Recipe contract](Recipe-Contract) | Component metadata, file plans, project operations, updates, and removal |
| [Project manifest](Project-Manifest) | Module origins, file hashes, baselines, and compatibility boundaries |

After changing core mechanisms, run `dotnet test src/XamlNexus.TemplateTests/XamlNexus.TemplateTests.csproj`. For generated-project dependencies, templates, or build configuration, also run the [generated-project acceptance script](https://github.com/PaperHammer/XamlNexus/blob/main/eng/Test-GeneratedProjects.ps1). Automated tests check code and generated structure. WinUI builds check compilation. GUI behavior and installation upgrades require separate runtime checks.
