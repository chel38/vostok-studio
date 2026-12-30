# Features, versions and progress

Project author: chel38. [Русский](../ru/features.md) | [Contents](README.md)

## Reading the status

No public build is available. All 0.1.0-dev rows refer to development. “Present” means a screen or action exists; “checked” means a separate local check, not a released feature. Pending acceptance is stated explicitly.

| Feature | Version | State | Instructions |
|---|---|---|---|
| Editor window, Russian/English, themes, panels | 0.1.0-dev | Automated acceptance passed; hands-on checks pending | [Workspace](workspace.md) |
| New Studio application design (glass, motion, gradients, forms, states and progress) | 0.1.0-dev, in development | Palette, shared controls, main screens, reduced motion and startup/operation progress passed automated checks; hands-on checks and remaining features are pending | [Workspace](workspace.md) |
| Create, open, save, copy, history | 0.1.0-dev | Automated acceptance passed: creation, saving, history and recovery | [First project](getting-started.md) |
| Pages, layers, groups, grid, navigation | 0.1.0-dev | Pages: automated acceptance passed, including Undo/Redo; layers, groups and navigation are checked separately | [From scratch](from-scratch.md) |
| Text, heading, button, rectangle, ellipse, panel, progress, input, checkbox, slider | 0.1.0-dev | Present in editor | [Components](user-guide.md) |
| Gradients, opacity, borders, fonts, PNG | 0.1.0-dev | Present in editor | [Appearance](appearance.md) |
| Window size, frame and fullscreen | 0.1.0-dev | Automated acceptance passed in RU/EN Preview and EXE; hands-on checks pending | [Window](launcher-window.md) |
| Checkboxes, sliders, local JSON/CSV and bindings | 0.1.0-dev | Training-data checks | [Data](data-sources.md) |
| Design templates and import/export | 0.1.0-dev | Present; acceptance pending | [Templates](template-first.md) |
| Library of eight or more fully editable launcher designs with original backgrounds, pages, animations and working logic | Future version | Separate planned stage; beginner to advanced | [Templates](template-first.md) |
| C# diagnostics and EXE build | 0.1.0-dev | Development checks, not release | [Code](code-and-build.md) |
| Blueprint and C# hybrid | 0.1.0-dev | Editor, connections, saving, preview and export checked; full logic acceptance pending | [Blueprint](blueprint.md) |
| Platform profiles and SA-MP | 0.1.0-dev | Fixture test, not verified live game | [Platforms](platforms.md) |
| Server queries, archives, download and integrity | 0.1.0-dev | Tools present; acceptance pending | [Files and servers](tools.md) |
| Liquid Glass, advanced vector, video and animation | Future version | Planned, not promised in this build | [Appearance](appearance.md) |
| Built-in help and Wiki | 0.1.0-dev | Basic help and checked materials; full offline navigation pending | [Contents](README.md) |
| Online installer, signatures, updates and removal | Future release | Separate verification pending | [Installation](installation.md) |
| Real game client launch | Future release | Final acceptance pending | [Platforms](platforms.md) |


## Visual editor expansion (planned)

These features are not part of the confirmed current build. Planned expansion includes a professional canvas and responsive layout, scrolling containers, custom composite components and frameless windows with custom controls, hover highlighting and outlines, configurable materials and typography, custom themes, asset library, individual component and page animations, dynamic news and lists, visual interactions and exported EXE validation. A separate Studio startup screen will show real component-check progress and check for updates only when enabled; a valid installation works offline.

## Required acceptance checks, 30 December 2026

The figures are the share of fully accepted requirements in the new plan, not the percentage of code written. Zero means the full acceptance criteria are not yet proven. The visual editor, for example, already exists but its complete acceptance remains pending.

| Stage | Accepted / total | Share |
|---|---:|---:|
| Foundation and control | 2 / 2 | 100% |
| Workspace | 4 / 4 | 100% |
| Studio design | 6 / 8 | 75% |
| Visual editor | 0 / 14 | 0% |
| Code, Blueprint, SDK | 0 / 5 | 0% |
| Platforms and data | 0 / 5 | 0% |
| Launcher build | 0 / 3 | 0% |
| Studio distribution | 0 / 3 | 0% |
| Advanced features | 0 / 3 | 0% |
| Ready-to-use launcher designs | 0 / 8 | 0% |
| Documentation | 0 / 4 | 0% |
| Release | 0 / 6 | 0% |
| Total | 12 / 65 | 18.5% |

Latest full clean-build verification: 455 of 455 tests passed, without build errors or warnings. Startup, download and build progress, failure and cancellation passed checks in RU/EN and both themes; physical taskbar testing remains pending. Short transitions and reduced motion passed checks in RU/EN and both themes; the preference was restored on restart. Two launches with saved settings, menus and shortcuts in Russian and English passed automated checks. Project creation, reopening, copying, renaming, recent projects, history and recovery from a test snapshot passed in Russian and English. Sizes, frames, fullscreen, F11/Esc, movement and window restoration passed in Preview and exported EXE. Hands-on testing remains required before a stable release. This does not replace full acceptance or mean a downloadable build exists.

[Releases](https://github.com/chel38/vostok-studio/releases) | [Limitations](known-issues.md)
