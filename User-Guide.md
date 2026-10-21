# User guide

[English](User-Guide) | [简体中文](User-Guide.zh-CN)

## First development session

1. [Quickstart](Quickstart): install → create → run → edit the home page → add pages → add components.
2. [Page development](Page-Development): ordinary Pages, ViewModels, dependency injection, and page lifecycle.
3. [Settings](Settings) and [localization](Localization): persistence, recovery, themes, and live language switching.
4. [AI development guidance: bundled CLI skills and application architecture/rules.](AI-Guidance)

## Add capabilities as needed

| Capability | Guide |
|---|---|
| SQLite and data access | [SQLite](SQLite) |
| Tray icon, menus, and notifications | [System tray](System-Tray) |
| Update checks and installation | [App updates](App-Update) |

Use `xamlnexus recipes` to inspect available components and `xamlnexus list` for installed modules. Settings installation is covered in the quickstart; `editorconfig` adds editor configuration.

## Common commands

See the [command reference](Commands) for all options, defaults, supported combinations, and exit codes.

| Task | Example |
|---|---|
| Create a default project | `xamlnexus new MyApp` |
| Run for development | `xamlnexus run` |
| Add an ordinary page | `xamlnexus page add Orders` |
| Add a details/form page | `xamlnexus page add OrderDetails --kind details` |
| Add a capability | `xamlnexus add sqlite` |
| Preview component removal | `xamlnexus remove sqlite --dry-run` |
| Preview a component update | `xamlnexus update sqlite --dry-run` |
| Preview all component updates | `xamlnexus update --all --dry-run` |
| Preview a scaffold upgrade | `xamlnexus upgrade --dry-run` |
| Validate the project | `xamlnexus validate` |
| Show maintenance status | `xamlnexus status` |
| Diagnose the environment and integration | `xamlnexus doctor` |
| Read help | `xamlnexus --help` |

Run project commands inside the generated project, or supply `--project`. Development running currently uses Debug/x64/unpackaged mode, without watch or hot reload.

## Maintenance and distribution

- [PR workflows and check settings](PR-Checks): triggers, merge requirements, and how to enable, disable, or customize checks.

- [Change previews and JSON output](Change-Plans): inspect automatic changes before applying them.
- [Project upgrades](Project-Upgrade): distinguish component `update` from scaffold `upgrade`, and handle local changes and conflicts.
- [Diagnostics](Doctor): investigate SDK, project reference, and integration problems.
- [Generated-project release instructions](Application-Release): prepare installers, signing, and update assets. Use your generated project's own `RELEASING.md` and `eng/publishing/release.json` when publishing.

All generated source and configuration can be customized. Content differences produce warnings; automatic removal or upgrades stop with a conflict when they cannot protect user changes. See the [product model](Product-Model).

[List page template](List-Page): search, asynchronous loading, cancellation and replacing the data source.

For business activation and unsaved-work guards, see [business pages](Page-Development#open-a-record-from-launch-arguments). Runtime details are in [application activation](Application-Activation) and [hybrid close protection](Hybrid-Close).
