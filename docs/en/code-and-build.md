# Preview and launcher build

Project author: chel38.

Guide source version: 0.1.0-dev. Verified pre-release: [Preview 11](https://github.com/chel38/vostok-studio/releases/tag/v0.1.0-preview.11), 00.01.6bb0c898b7ef.0254. Stable release is not yet ready. [Feature status](features.md).

[Русский](../ru/code-and-build.md) | [Manual](README.md)

```text
Visual layout + Blueprint → Preview → EXE build → Installer
```

## Preview without building

Save the layout and choose **File → Preview saved layout…**. A separate window opens with the launcher appearance, progress bars and page navigation. Preview requires the .NET 10 Desktop Runtime. User C# is not loaded or compiled and external actions are disabled. After editing in Studio, save the layout, close the preview window and open it again.
## Build a first EXE

1. Install the .NET 10 SDK x64, version `10.0.405` or a later patch in the same `10.0.4xx` feature band. Running the application requires the .NET 10 Desktop Runtime.
2. Create and save a layout. Configure page navigation.
3. Choose **File → Build launcher…**. Select a new folder outside the project. The window shows the current stage and number of completed stages; cancellation is available. Supported Windows taskbars reflect the fraction of stages completed, and errors appear with details.
4. Click **Build** and wait for completion. `app` contains the application. To also get your own editable project, enable “Include launcher source project (without Studio source)” before building. Keep the entire `app` folder together.
5. Run the selected EXE in `app` (default Vostok.Launcher.exe) and test navigation. Choose a new output directory for subsequent builds.

SHA256SUMS.txt lists file checksums. The verified prior Studio installer is available on GitHub Releases. Game actions require a configured client and handlers.

![Exported launcher window](../images/launcher-showcase-en.png)

Actual test-build showcase EXE, with a progress bar clipped by a panel near the bottom.

## Build errors

| Symptom | Action |
| --- | --- |
| SDK unavailable | Install a compatible .NET 10 SDK x64. |
| Output directory already exists | Choose an unused directory outside the source project. |
| A game button does not launch a client | External effects in an exported launcher require separately configured host handlers. |

Existing source files are preserved; legacy scripts may execute in a separately built EXE. Review project provenance before build and launch.

## Two build outputs

![Choose whether to export the launcher source project](../images/export-source-choice-en.png)

| Setting | Result |
| --- | --- |
| Source project off | app contains the EXE, resources and required compiled libraries. No C# source is delivered. |
| Source project on | The same app plus a separate source folder: pages, Blueprint, saved visual project data, generated IDs and compiled libraries. |

README.txt in source contains the rebuild command for the .NET 10 SDK x64. Studio source is not included in the exported launcher project. Compiled libraries are separate dependencies; executable code cannot be made absolutely impossible to inspect or decompile. Never include passwords or private keys in launcher code.


## Application name, version and icon

The build window includes Windows file properties:

| Field | What to enter |
| --- | --- |
| Product name | Application name, defaults to the project name. |
| Publisher | Author or company name; optional. |
| EXE name without extension | For example, Vostok Launcher. The .exe extension is added automatically. |
| Major and minor versions | Two numbers from 0 to 99. The build number and checksum-derived version are allocated automatically. |
| ICO icon | A .ico file up to 1 MB, dimensions up to 256 × 256. The icon appears in Explorer and the taskbar. |

Launch the named EXE in app. If no name was chosen, it is Vostok.Launcher.exe. export-info.json records the product name, publisher, actual executable path and version. SHA256SUMS.txt lists checksums for every application file.

Rebuilding the optional source project retains the icon and file properties. build-options.txt records the requested executable name; rename only the EXE, not its DLL. Keep the adjacent files together.

## Build size, contents and optimization

The build only omits fonts and media proven unused by default. The original project stays unchanged. All assets are retained when legacy source might reference them. Select “Keep unused assets” to include everything.

After a successful build, select “Build size and contents”. The file table shows actual size, version and SHA-256. Matching content hashes are summarized without automatically deleting files. The build-analysis.json report is saved beside the application.

![Build size and contents](../images/build-analysis-en.png)

## Opening the launcher again

By default, the same launcher runs as one instance. Running it again restores the existing window. Other projects run independently. Enable “Allow multiple launcher instances” in window settings only when needed. Switching pages still works in one window.

## Several launcher variants in one project

A project may contain multiple variants. Shared pages and logic are edited once; only selected properties change in each variant.

| Variant | Purpose |
|---|---|
| Standard | Inherits base appearance and effects. |
| Lite | Reduces shadows, transparency effects and pointer motion, retaining logic, navigation and data. |
| Ultra | Retains the complete effects authored in the base. |
| Developer | Local diagnostics via F12: process ID, memory, active page. Other variants do not expose this command. |
| Custom | Independent name, branding and settings. |

Lite is not a guaranteed speedup. Measurements depend on project complexity and hardware; a small fixture did not establish a memory or speed advantage.

1. Open Launcher variants and select a preset or add a custom variant.
2. Set an independent product name, EXE name, publisher, version, theme, default server or window dimensions. Empty values inherit the common settings. Overriding dimensions retains the base's other window settings.
3. Select a page, component and property, for example color `#FFD43B`, new text or size. Apply the property. Select images and media from the project library. Reset a listed component override to inherit it again.
4. Preview the variant or compare it side by side with the base. Safe preview never starts custom C# or external actions. Build an EXE to verify complete behavior.
5. Save variants and the project. Select one or multiple variants in the build window. Each output has its own folder, executable, version metadata, identity and checksums; the base project is preserved.

![Variant configuration](../images/variant-editor-en.png)

![Component overrides](../images/variant-overrides-en.png)

![Select build profiles](../images/variant-build-en.png)

### Lossless portable archive

Select Create lossless portable ZIP. The build produces portable.zip and its SHA-256. The archive contains the unchanged application files and the checksum list. Images, animations, sounds, video and logic retain exact bytes. When several profiles are built, each output report can be selected. ZIP size is reported separately from extracted app size. Extract the entire archive and launch the selected EXE inside app. Checksums are encoded as UTF-8, including Cyrillic names.

## Launcher installer

1. Open Build and select a new folder. Create setup EXE and uninstaller is selected by default. Set product name, version, publisher and icon.
2. Building setup requires the official Inno Setup 6.7.3 compiler. A missing component message is not a successful build. Install it from the [official site](https://jrsoftware.org/isinfo.php) when needed, or deselect setup for portable development.
3. The `installer` folder contains setup EXE, `install-info.json` and checksums. The `app` folder is the portable application. Setup contains the authored launcher files, not Studio source.
4. Select a new empty directory or the existing installation of this exact launcher. Unrelated occupied directories are rejected. Setup checks .NET Desktop Runtime 10 x64. If absent it downloads the verified Microsoft component and prompts for the standard Windows permission when required.
5. Remove the launcher through Installed apps or `unins*.exe`. Separately created user files should remain. Keep important data outside the application directory. Test install and uninstall on clean Windows before distribution.

![Build with installer](../images/launcher-setup-options-en.png)

### Update the launcher itself

Application updates are separate from game files. Verify signature first, then download and check setup. Updates are disabled by default in new projects.

| Setting | Meaning |
| --- | --- |
| Enable | Allows checking via F10, a button or Blueprint. |
| Check on startup | Checks for a newer release; offline use retains the current launcher. |
| Automatic install | Only an installed launcher, after both author permission and player opt-in. Portable copies always use the normal setup dialog. |
| Channel | Stable or preview, separate signed manifest per channel and profile. |
| Address and public key | HTTPS manifest address and RSA public key. Keep the private key outside the project. |

1. Open Launcher updates and create a key with a strong password. Save the private PEM in a separate protected location; only the public key belongs in the project.
2. Enter the HTTPS manifest address and save. Build a newer version and confirm it installs and runs.
3. Enter the setup URL on the same HTTPS origin. Sign the manifest: choose `installer/install-info.json`, the private key and new JSON filename. Check the checksums.
4. Upload the signed JSON and exact setup to your own server. Studio never publishes automatically. Address checks are performed after confirmation.
5. Check launcher update button or Blueprint node checks the signed release. Cancel launcher update cancels checking or downloading. The `launcher-update-status` data source at `current` provides state, percent, versions and speed. Preview does not install updates; test the built EXE.

![Launcher update settings](../images/launcher-update-settings-en.png)

![Generate key and sign setup](../images/launcher-update-sign-en.png)

![Update dialog with a test manifest](../images/launcher-update-runtime-en.png)

Author-signed manifests are not Windows Authenticode signatures. Setup remains unsigned by Windows unless a code-signing certificate has been configured. Do not bypass Windows warnings.


## Existing projects

New launchers use visual design and Blueprint. The user code editor, text layout editor and trusted code preview are retired. Existing source files are preserved. Back up the project, replace legacy custom nodes and sources with visual blocks, run ordinary Preview and test a separate build. Do not execute unreviewed legacy scripts. Ordinary Preview does not execute them. If a behavior cannot be expressed with available blocks, retain the original project and report the missing block.
