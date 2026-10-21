# XamlNexus documentation

[English](Documentation) | [简体中文](Documentation.zh-CN)

XamlNexus generates runnable, customizable Windows desktop prototypes. Start with the quickstart, or use the categories below to find implementation details and usage guides.

These documents describe the 1.0.5 source. Check the installed tool with `xamlnexus --version`; updating the CLI does not automatically update generated applications. Use `update <id>` for an installed component or `upgrade --dry-run` to review scaffold changes.

| Category | Contents | Start here |
|---|---|---|
| Introduction | Goals, profiles, capability boundaries, and repository layout | [Introduction](Introduction) |
| Technical documentation | Architecture, modules, navigation, Recipes, and manifests | [Technical documentation](Technical-Guide) |
| User guide | Installation, creation, development, components, upgrades, and diagnostics | [User guide](User-Guide) |

## Suggested reading order

- First-time users: [Quickstart](Quickstart) → [Page development](Page-Development) → add components as needed.
- Understanding the design: [Product model](Product-Model) → [Architecture](Architecture).
- Building custom capabilities: [Module lifecycle](Module-Lifecycle) → [Recipe contract](Recipe-Contract) → [Change previews](Change-Plans).
- Maintaining generated projects: [Diagnostics](Doctor) → [Project upgrades](Project-Upgrade).
- Business navigation and shutdown: [Application activation](Application-Activation) → [Navigation guards and rollback](Navigation) → [Hybrid shutdown](Hybrid-Close).
- End-to-end business example: [BusinessWorkflow](BusinessWorkflow), with SQLite persistence and headless upgrade acceptance.
