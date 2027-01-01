# Features, versions and progress

Project author: chel38. [Русский](../ru/features.md) | [Contents](README.md)

## Reading the status

No public build is available. All 0.1.0-dev rows refer to development. “Present” means a screen or action exists; “checked” means a separate local check, not a released feature. Pending acceptance is stated explicitly.

| Feature | Version | State | Instructions |
|---|---|---|---|
| Author-backend checkout | 0.1.0-dev | Form, Blueprint, SDK and mock backend verified locally; no live payment or Studio commission enabled | [Data sources](data-sources.md) |
| Project Git: history, branches, tags and releases | 0.1.0-dev | Local Git and mocked API checks passed; real remote account requires access | [Project Git](workspace.md#git-for-launcher-projects) |
| Project Time Machine, branches and component restoration | 0.1.0-dev | Targeted local checks passed; final acceptance pending | [Workspace](workspace.md#project-time-machine) |
| Blueprint debugger, overlays, notifications, states and functions | 0.1.0-dev | Targeted local Preview/EXE checks passed; physical acceptance pending | [Blueprint](blueprint.md) |
| Editor window, Russian/English, themes, panels | 0.1.0-dev | Automated acceptance passed; hands-on checks pending | [Workspace](workspace.md) |
| Launcher themes, variables and palette | 0.1.0-dev | Local automated checks; hands-on acceptance pending | [Appearance](appearance.md) |
| Images and extensible icon packs | 0.1.0-dev | Nine formats tested locally; WebP/AVIF depend on Windows codecs | [Appearance](appearance.md) |
| New Studio application design (glass, motion, gradients, forms, states and progress) | 0.1.0-dev, in development | Palette, materials, panels, windows, fields, menus and hints checked locally; hands-on acceptance pending | [Workspace](workspace.md) |
| Create, open, save, copy, history | 0.1.0-dev | Automated acceptance passed: creation, saving, history and recovery | [First project](getting-started.md) |
| Pages, layers, groups, grid, navigation | 0.1.0-dev | Pages: automated acceptance passed, including Undo/Redo; layers, groups and navigation are checked separately | [From scratch](from-scratch.md) |
| Text, heading, button, rectangle, ellipse, panel, progress, input, checkbox, slider | 0.1.0-dev | Present in editor | [Components](user-guide.md) |
| Gradients, opacity, borders, fonts, images | 0.1.0-dev | Present in editor | [Appearance](appearance.md) |
| Window size, frame and fullscreen | 0.1.0-dev | Automated acceptance passed in RU/EN Preview and EXE; hands-on checks pending | [Window](launcher-window.md) |
| Checkboxes, sliders, local JSON/CSV and bindings | 0.1.0-dev | Training-data checks | [Data](data-sources.md) |
| Custom templates, text parameters, ZIP/JSON exchange | 0.1.0-dev | Local import and two independent Preview/EXE checks passed; physical acceptance pending | [Templates](template-first.md) |
| Portable modules, components and Blueprint functions | 0.1.0-dev / SDK 1.7 | Local compatibility, permission, two EXEs and undo checks; manual acceptance pending | [Modules](template-first.md) |
| Eight editable layouts, connected downloads, news and servers | 0.1.0-dev after Preview 7 | In development: isolated native scenarios verified; animations, wizard and final acceptance remain | [Template](template-first.md) |
| C# diagnostics and EXE build | 0.1.0-dev | Project diagnostics, API 1.0, ID suggestions, rename, test compilation and EXE; not release | [Code](code-and-build.md) |
| Blueprint and C# hybrid | 0.1.0-dev | Editor, connections, saving, preview and export checked; full logic acceptance pending | [Blueprint](blueprint.md) |
| Typed Blueprint actions and local settings | 0.1.0-dev / API 1.1 | Local node, denied action, standalone EXE and persistence checks; physical acceptance pending | [Blueprint](blueprint.md) |
| 3.4 Hybrid functions, code layout, part editing and dependency map | 0.1.0-dev / API 1.2 | Local editor, EXE, layout and reference checks; physical acceptance pending | [Blueprint](blueprint.md), [Tools](tools.md) |
| C# preview | 0.1.0-dev | Separate trusted process, cancellation, temporary copy and denied SDK effects verified locally; not a sandbox | [Code](code-and-build.md) |
| Game platform catalog and custom profile | 0.1.0-dev | 18 entries, separate arguments and game folder, tested UDP fixture; real clients not accepted | [Platforms](platforms.md) |
| Server directory, nickname, Cfx status, client inspection | 0.1.0-dev / API 1.3 | Local tests and standalone EXE with fixture adapter; live games pending | [Platforms](platforms.md) |
| HTTP/HTTPS, JSON/CSV, custom C#, connection test | 0.1.0-dev / API 1.4 | Local response, retry, cache, Preview and EXE checks; live service acceptance by author | [Sources](data-sources.md) |
| Field picker, typed Blueprint, automatic refresh | 0.1.0-dev | Local examples, actual EXE timer; physical acceptance pending | [Data](data-sources.md), [Blueprint](blueprint.md) |
| Server queries, archives, download and integrity | 0.1.0-dev | Tools present; acceptance pending | [Files and servers](tools.md) |
| Editable vectors, Pen, compound shapes and masks | 0.1.0-dev | Preview/EXE checks passed locally; hands-on acceptance pending | [Appearance](appearance.md) |
| Launcher glass, backdrop blur and shadows | 0.1.0-dev | Checked in Preview/EXE, solid fallback available | [Appearance](appearance.md) |
| Installed and project TTF/OTF fonts, typography | 0.1.0-dev | Local development checks for export and fallback | [Appearance](appearance.md) |
| Video and audio library, event sounds | 0.1.0-dev | MP4/WAV tested in Preview and EXE. Other codecs depend on Windows; notifications in the logic stage | [Appearance](appearance.md) |
| Timeline, transitions, pointer response and custom cursors | 0.1.0-dev | Preview/EXE test scenarios; marker actions are connected separately | [Appearance](appearance.md) |
| Custom window buttons and protruding elements | 0.1.0-dev | Checked locally in Preview/EXE: custom frame, transparency, resizing, responsive and scroll modes; hands-on acceptance pending | [Window](launcher-window.md) |
| Editable blocks, manual lists, tabs, menus, tables and charts | 0.1.0-dev | Checked locally; general events remain separate work | [Components](user-guide.md) |
| Typed data, dynamic rows, launcher languages and conditional layout | 0.1.0-dev | Local Preview/EXE and dialog checks; hands-on acceptance pending | [Data](data-sources.md) |
| Custom grid and multi-page workspace | 0.1.0-dev | Local grid, frame edits, history and 27-page checks | [Workspace](workspace.md) |
| Global styles and master page | 0.1.0-dev | Studio, Preview and EXE checks; hands-on acceptance pending | [Appearance](appearance.md), [Shared page](interactive-controls.md) |
| Live preview and basic settings | 0.1.0-dev | Development build; layout without code execution | [Workspace](workspace.md) |
| Custom window shape and Morph | 0.1.0-dev | Local Preview and EXE; hands-on acceptance pending | [Window](launcher-window.md), [Morph](appearance.md) |
| X-Ray, project check and resource metrics | 0.1.0-dev | Local diagnostics, 25 hit samples; GPU unavailable | [Workspace](workspace.md) |
| Large training RP project | 0.1.0-dev | 5 pages, 284 items; test data, not a real game | [Practice](practice.md) |
| Built-in help and Wiki | 0.1.0-dev | All 40 articles embedded; local development build, not a public release | [Contents](README.md) |
| Launcher variants and ZIP | 0.1.0-dev | Five distinct verified EXEs, shared logic and exact checksums | [Build](code-and-build.md) |
| Authored launcher setup and removal | 0.1.0-dev | Local install, launch, upgrade and removal verified; clean Windows pending | [Build](code-and-build.md) |
| Authored launcher self-update | 0.1.0-dev | Signed fixture manifest and actual install verified; external server pending | [Build](code-and-build.md) |
| Studio installer, integrity checks and updates | 0.1.0-dev | Local installation, cancellation, restoration and signature checks verified; public release and clean Windows pending | [Installation](installation.md) |
| Real game client launch | Future release | Final acceptance pending | [Platforms](platforms.md) |


## Studio distribution

The startup screen checks components and shows progress. Updates are checked only when enabled, and installation requires confirmation. A valid Studio installation works offline. A public release still requires final clean Windows testing and installer signing.

## Development build

A feature present in this build does not imply a stable release. Current limitations are listed in the feature table and known issues. Real game and installation checks remain separate before distribution.

[Releases](https://github.com/chel38/vostok-studio/releases) | [Limitations](known-issues.md)
