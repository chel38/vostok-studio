# Features, versions and progress

Project author: chel38. [Русский](../ru/features.md) | [Contents](README.md)

## Reading the status

[Preview 9](https://github.com/chel38/vostok-studio/releases/tag/v0.1.0-preview.9) (00.01.94c6df968bb9.0250) is published. The table identifies the pre-release that contains each feature, not its first introduction date. “Present” means a screen or action exists; “checked” describes specific evidence. Physical acceptance, live game clients and external services remain separate. A stable release is not yet ready.

| Feature | Version | State | Instructions |
|---|---|---|---|
| Author-backend checkout | Preview 9 | Form, Blueprint, SDK and mock backend verified locally; no live payment or Studio commission enabled | [Data sources](data-sources.md) |
| Project Git: history, branches, tags and releases | Preview 9 | Local Git and mocked API checks passed; real remote account requires access | [Project Git](workspace.md#git-for-launcher-projects) |
| Project Time Machine, branches and component restoration | Preview 9 | Targeted local checks passed; final acceptance pending | [Workspace](workspace.md#project-time-machine) |
| Blueprint debugger, overlays, notifications, states and functions | Preview 9 | Targeted local Preview/EXE checks passed; physical acceptance pending | [Blueprint](blueprint.md) |
| Editor window, Russian/English, themes, panels | Preview 9 | Automated acceptance passed; hands-on checks pending | [Workspace](workspace.md) |
| Launcher themes, variables and palette | Preview 9 | Local automated checks; hands-on acceptance pending | [Appearance](appearance.md) |
| Images and extensible icon packs | Preview 9 | Nine formats tested locally; WebP/AVIF depend on Windows codecs | [Appearance](appearance.md) |
| New Studio application design (glass, motion, gradients, forms, states and progress) | Preview 9 | Palette, materials, panels, windows, fields, menus and hints checked locally; hands-on acceptance pending | [Workspace](workspace.md) |
| Create, open, save, copy, history | Preview 9 | Automated acceptance passed: creation, saving, history and recovery | [First project](getting-started.md) |
| Pages, layers, groups, grid, navigation | Preview 9 | Pages: automated acceptance passed, including Undo/Redo; layers, groups and navigation are checked separately | [From scratch](from-scratch.md) |
| Text, heading, button, rectangle, ellipse, panel, progress, input, checkbox, slider | Preview 9 | Present in editor | [Components](user-guide.md) |
| Gradients, opacity, borders, fonts, images | Preview 9 | Present in editor | [Appearance](appearance.md) |
| Window size, frame and fullscreen | Preview 9 | Automated acceptance passed in RU/EN Preview and EXE; hands-on checks pending | [Window](launcher-window.md) |
| Checkboxes, sliders, local JSON/CSV and bindings | Preview 9 | Training-data checks | [Data](data-sources.md) |
| Custom templates, text parameters, ZIP/JSON exchange | Preview 9 | Local import and two independent Preview/EXE checks passed; physical acceptance pending | [Templates](template-first.md) |
| Portable modules, components and Blueprint functions | Preview 9 / SDK 1.7 | Local compatibility, permission, two EXEs and undo checks; manual acceptance pending | [Modules](template-first.md) |
| Eight editable layouts, connected downloads, news and servers | Preview 9 | Wizard, animations, 14 pages and separate EXEs verified; hands-on acceptance pending | [Template](template-first.md) |
| C# diagnostics and EXE build | Preview 9 | Project diagnostics, API 1.0, ID suggestions, rename, test compilation and separate EXE; hands-on acceptance pending | [Code](code-and-build.md) |
| Blueprint and C# hybrid | Preview 9 | Editor, connections, saving, preview and export checked; full logic acceptance pending | [Blueprint](blueprint.md) |
| Typed Blueprint actions and local settings | Preview 9 / API 1.1 | Local node, denied action, standalone EXE and persistence checks; physical acceptance pending | [Blueprint](blueprint.md) |
| Hybrid functions, code layout, part editing and dependency map | Preview 9 / API 1.2 | Local editor, EXE, layout and reference checks; physical acceptance pending | [Blueprint](blueprint.md), [Tools](tools.md) |
| C# preview | Preview 9 | Separate trusted process, cancellation, temporary copy and denied SDK effects verified locally; not a sandbox | [Code](code-and-build.md) |
| Game platform catalog and custom profile | Preview 9 | 18 entries, separate arguments and game folder, tested UDP fixture; real clients not accepted | [Platforms](platforms.md) |
| Server directory, nickname, Cfx status, client inspection | Preview 9 / API 1.3 | Local tests and standalone EXE with fixture adapter; live games pending | [Platforms](platforms.md) |
| HTTP/HTTPS, JSON/CSV, custom C#, connection test | Preview 9 / API 1.4 | Local response, retry, cache, Preview and EXE checks; live service acceptance by author | [Sources](data-sources.md) |
| Field picker, typed Blueprint, automatic refresh | Preview 9 | Local examples, actual EXE timer; physical acceptance pending | [Data](data-sources.md), [Blueprint](blueprint.md) |
| Server queries, archives, download and integrity | Preview 9 | Tools present; acceptance pending | [Files and servers](tools.md) |
| Editable vectors, Pen, compound shapes and masks | Preview 9 | Preview/EXE checks passed locally; hands-on acceptance pending | [Appearance](appearance.md) |
| Launcher glass, backdrop blur and shadows | Preview 9 | Checked in Preview/EXE, solid fallback available | [Appearance](appearance.md) |
| Installed and project TTF/OTF fonts, typography | Preview 9 | Local development checks for export and fallback | [Appearance](appearance.md) |
| Video and audio library, event sounds | Preview 9 | MP4/WAV tested in Preview and EXE. Other codecs depend on Windows; notification sounds have separate settings | [Appearance](appearance.md) |
| Timeline, transitions, pointer response and custom cursors | Preview 9 | Preview/EXE test scenarios; marker actions are connected separately | [Appearance](appearance.md) |
| Custom window buttons and protruding elements | Preview 9 | Checked locally in Preview/EXE: custom frame, transparency, resizing, responsive and scroll modes; hands-on acceptance pending | [Window](launcher-window.md) |
| Editable blocks, manual lists, tabs, menus, tables and charts | Preview 9 | Checked locally; general events remain separate work | [Components](user-guide.md) |
| Typed data, dynamic rows, launcher languages and conditional layout | Preview 9 | Local Preview/EXE and dialog checks; hands-on acceptance pending | [Data](data-sources.md) |
| Custom grid and multi-page workspace | Preview 9 | Local grid, frame edits, history and 27-page checks | [Workspace](workspace.md) |
| Global styles and master page | Preview 9 | Studio, Preview and EXE checks; hands-on acceptance pending | [Appearance](appearance.md), [Shared page](interactive-controls.md) |
| Live preview and basic settings | Preview 9 | Development build; layout without code execution | [Workspace](workspace.md) |
| Custom window shape and Morph | Preview 9 | Local Preview and EXE; hands-on acceptance pending | [Window](launcher-window.md), [Morph](appearance.md) |
| X-Ray, project check and resource metrics | Preview 9 | Local diagnostics, 25 hit samples; GPU unavailable | [Workspace](workspace.md) |
| Large training RP project | Preview 9 | 5 pages, 284 items; test data, not a real game | [Practice](practice.md) |
| Built-in help and Wiki | Preview 9 | 40 articles embedded in Preview 9; full help acceptance pending | [Contents](README.md) |
| Launcher variants and ZIP | Preview 9 | Five distinct verified EXEs, shared logic and exact checksums | [Build](code-and-build.md) |
| Authored launcher setup and removal | Preview 9 | Local install, launch, upgrade and removal verified; clean Windows pending | [Build](code-and-build.md) |
| Authored launcher self-update | Preview 9 | Signed fixture manifest and actual install verified; external server pending | [Build](code-and-build.md) |
| Studio installer, integrity checks and updates | Preview 9 | Local installation, cancellation, restoration and signature checks verified; Preview 9 published; clean Windows and Authenticode pending | [Installation](installation.md) |
| Real game client launch | Future release | Final acceptance pending | [Platforms](platforms.md) |


## Studio distribution

The startup screen checks components and shows progress. Updates are checked only when enabled, and installation requires confirmation. A valid Studio installation works offline. A stable release still requires final clean Windows testing and installer signing.

## Development build

A feature present in this build does not imply a stable release. Current limitations are listed in the feature table and known issues. Real game and installation checks remain separate before distribution.

[Releases](https://github.com/chel38/vostok-studio/releases) | [Limitations](known-issues.md)
