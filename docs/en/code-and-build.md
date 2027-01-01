# C# and building a launcher

Project author: chel38.

Guide source version: 0.1.0-dev. Verified pre-release: [Preview 9](https://github.com/chel38/vostok-studio/releases/tag/v0.1.0-preview.9), 00.01.94c6df968bb9.0250. Stable release is not yet ready. [Feature status](features.md).

[Русский](../ru/code-and-build.md) | [Manual](README.md)

```mermaid
flowchart LR
    A[Saved layout] --> B[Preview]
    A --> C[Build]
    D[C# from src] --> C
    C --> E[Optional source project]
    C --> F[Application app]
```
## Code editor workspace

The active file tab is marked with a colored outline. Line numbers and a margin for hints are on the left; a compact file overview is on the right. Code colors follow the Studio light or dark theme. The area below displays actual project problems and save status. To see more lines, hide the main bottom panel through the View menu; the code editor's own diagnostics remain available.

## Preview without building

Save the layout and choose **File → Preview saved layout…**. A separate window opens with the launcher appearance, progress bars and page navigation. Preview requires the .NET 10 Desktop Runtime. User C# is not loaded or compiled and external actions are disabled. After editing in Studio, save the layout, close the preview window and open it again.
## Build a first EXE

1. Install the .NET 10 SDK x64, version `10.0.405` or a later patch in the same `10.0.4xx` feature band. Running the application requires the .NET 10 Desktop Runtime.
2. Create and save a layout. Configure page navigation.
3. Choose **File → Build launcher…**. Select a new folder outside the project. Save C# changes when prompted. The window shows the current stage and number of completed stages; cancellation is available. Supported Windows taskbars reflect the fraction of stages completed, and errors appear with details.
4. Click **Build** and wait for completion. `app` contains the application. To also get your own editable project, enable “Include launcher source project (without Studio source)” before building. Keep the entire `app` folder together.
5. Run the selected EXE in `app` (default Vostok.Launcher.exe) and test navigation. Choose a new output directory for subsequent builds.

SHA256SUMS.txt lists file checksums. A public Studio installer is not available yet. Game actions require a configured client and handlers.

![Exported launcher window](../images/launcher-showcase-en.png)

Actual test-build showcase EXE, with a progress bar clipped by a panel near the bottom.

## First user script

1. Add a button with no configured action to a page and save the project.
2. Choose **Tools → Code editor…**, open `src/Scripts.cs`, replace its content with the following example, and save.
3. Build the launcher. Run the EXE and click the button. Its label should change.

```csharp
using System.Threading;
using System.Threading.Tasks;
using Vostok.SDK;

public sealed class ClickFeedback : ILauncherScript, ILauncherButtonHandler
{
    public Task StartAsync(ILauncherContext context, CancellationToken token)
        => Task.CompletedTask;

    public Task StopAsync(CancellationToken token)
        => Task.CompletedTask;

    public async Task<bool> OnButtonAsync(ILauncherContext context,
        string pageId, string componentId, CancellationToken token)
    {
        await context.SetComponentTextAsync(pageId, componentId, "Done", token);
        return false;
    }
}
```

Returning `true` marks the event handled. To allow the configured action after the script, return `false`. Scripts are called in type-name order. Building does not execute scripts. When the EXE runs, the code has the current Windows account permissions. Run trusted source only.

The code workspace follows Studio’s light or dark theme; changing themes does not modify the file text.

## Use the code editor

| Task | Action |
| --- | --- |
| Open several C# files | Tools → Code editor: open file…; up to eight tabs |
| Save source | Ctrl+S or Save; Save all for every modified tab |
| Analyze source | Analyze project; double-click a diagnostic to open the file and error |
| Get suggestions | Ctrl+Space, type a dot or hover a symbol |
| Find usages | References in project sources; double-click a match |
| Switch between layout and code | Design and Code editor tabs above the central area |
| Rename a symbol or format | F2 for the current file; Rename in project for several files; Shift+Alt+F to format |

The code editor requires the installed WebView2 Runtime. Analysis includes all C# files under src, including closed tabs. Open buffers take precedence over disk. Test compilation emits only to memory; it does not run code, create an EXE or save sources. The real EXE build uses the saved project.
## SDK

| Capability | API |
| --- | --- |
| Startup and shutdown | `ILauncherScript.StartAsync`, `StopAsync` |
| Button event | `ILauncherButtonHandler.OnButtonAsync` |
| Current page and navigation | `ILauncherContext.ActivePageId`, `NavigateAsync` |
| Component text | `GetComponentTextAsync`, `SetComponentTextAsync` |
| Progress bar value | `ILauncherProgress.GetProgressAsync`, `SetProgressAsync` |
| Request a permitted effect | `ILauncherEffects.RequestEffectAsync` |

Page and component IDs are stable. When source export is enabled, `source/Generated/LayoutIds.g.cs` contains ID constants. The next export produces the file in a new build folder. Leave it generated. These constants are available during build; Studio does not yet generate them in the original project for its code analyzer. In the code workspace, generated files open read-only.

### Update a progress bar from a script

If the context implements `ILauncherProgress`, call `SetProgressAsync(pageId, componentId, 72, token)` with the stable IDs from the saved layout. The value is validated (0–100), and a visible progress bar updates even from an asynchronous call. Other pages display their current state when navigating to them.

The exported SDK is version 0.1.0, a development contract; retain the matching DLLs with the project. A public NuGet package is not released yet.
## Build errors

| Symptom | Action |
| --- | --- |
| SDK unavailable | Install a compatible .NET 10 SDK x64. |
| `CS...` error in the details | Fix the indicated C# file and line, save it and build into a new folder. |
| Output directory already exists | Choose an unused directory outside the source project. |
| A game button does not launch a client | External effects in an exported launcher require separately configured host handlers. |

Saved C# files under `src` are compiled, up to 128 files and 8 MiB. `bin` and `obj` directories are skipped. Arbitrary script isolation and actual game-client execution from the finished launcher remain under development.

## Diagnostic example

![Example error in training C#](../images/code-editor-en.png)

The fixture shows an undeclared name, missingName. Check the spelling or declare the variable before using it. Select Analyze again. Do not remove required behavior simply to eliminate a warning.

## Work across a project (0.1.0-dev)

1. Open a source file. Choose Analyze project: the list below shows the file, line and plain-language error. Double-click to open even a closed file.
2. F12 opens a definition in another source file. References in project sources finds all usages.
3. Put the cursor between quotes in `context.NavigateAsync("", token)` and press Ctrl+Space. Studio suggests actual page IDs. For methods with `componentId`, supply a page ID first; suggestions belong to that page. Unrelated methods and ordinary strings do not receive project IDs.
4. Place the cursor on a name, choose Rename in project, enter a new name, review affected files and confirm. Changes are made in tabs, not on disk. Undo project rename restores unchanged buffers; Save all writes them to disk.
5. Choose Test compilation. Success means C# compiles against the available SDK; it does not verify game launch.

![Error in a closed source file](../images/code-project-diagnostics.png)

![Actual project page ID completion](../images/code-project-id.png)

![Rename across tabs and test compilation](../images/code-project-rename.png)

![Code after rename](../images/code-project-rename-source.png)

Analysis stays under src, skips build folders and directory links, and is limited to 128 C# files, 512 folders and 8 MiB of text. Up to eight tabs can be opened at once. Rename does not rewrite generated files, string names, reflection references or external data; source conflicts are rejected. Full launcher builds and external effects are tested separately.


## SDK API 1.0: check the outcome

The current development build adds optional API 1.0 without breaking the legacy SDK 0.1.0 interfaces. Check support through `LauncherApi.GetActions`: null means that the host version does not support the requested contract. `ILauncherApiInfo.Catalog` lists IDs, names, operations, languages, themes, states and grants. It contains no passwords, locations, URLs or user data.

| Outcome | Meaning |
| --- | --- |
| Success | Completed. |
| InvalidRequest | Invalid value or empty ID. |
| NotFound | No such item or page. |
| Unsupported | This item or host does not offer the operation. |
| Denied | No grant or protected data. |
| Failed | A permitted operation failed. |
| Timeout | The host reported a timeout. |

Cancellation uses CancellationToken. Use `ReadTextAsync`, `ReadProgressAsync`, `WriteProgressAsync` (0–100), `WriteToggleAsync`, `WriteSliderAsync` and `WriteOverlayAsync`; check Outcome before Value. `SelectThemeAsync`, `SelectLanguageAsync` and `SelectStateAsync` select authored values. Subscribe to `PresentationStateChanged` for script lifetime and unsubscribe in StopAsync.

### Example: change a heading at startup

Create a page containing a heading, open C# and add this script. It finds the heading by type on the active page, checks API compatibility, writes the text and checks the result. Save source, test compile and build the EXE. Test compilation does not execute the script.

```csharp
using Vostok.SDK;
using System;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;

public sealed class Welcome : ILauncherScript
{
    public async Task StartAsync(ILauncherContext context, CancellationToken token)
    {
        if (context is not ILauncherApiInfo info ||
            LauncherApi.GetActions(context, new(1, 0)) is not { } api)
            return;

        var page = info.Catalog.Pages.FirstOrDefault(p => p.Id == context.ActivePageId);
        var heading = page?.Components.FirstOrDefault(c => c.Type == "heading");
        if (page is null || heading is null) return;

        var result = await api.WriteTextAsync(page.Id, heading.Id, "Welcome", token);
        if (result != LauncherOperationOutcome.Success)
            throw new InvalidOperationException(result.ToString());
    }

    public Task StopAsync(CancellationToken token) => Task.CompletedTask;
}
```

![Separate EXE showing actual SDK result](../images/sdk-api-launcher.png)

The complete fixture also checks navigation, events, progress and rejection of an ungranted action. Project ID suggestions include sources, platforms, themes, states and languages. An ID is not a network or launch grant.

![Completion of a configured source ID](../images/sdk-source-id.png)

Data and platform operations still return `LauncherDataOutcome` and `PlatformOutcome`; separately inspect the status and returned data. The host checks permission for `RequestEffectResultAsync`. The example does not download or launch anything. Programmatic project structure authoring and advanced Blueprint/C# integration have separate acceptance criteria. Trusted arbitrary C# in exported EXEs has current Windows user permissions, not a sandbox.

## SDK API 1.1: save a preference

Version 1.1 supports requests for 1.0; SDK assembly remains 0.1.0. Declare the Number key `volume` in local settings. Inside StartAsync, check the version, capability, permission and result. Preview values are temporary.

```csharp
if (context is ILauncherApiInfo info &&
    info.Catalog.Version.Supports(new(1, 1)) &&
    context is ILauncherSettings settings && settings.SettingsEnabled)
{
    var result = await settings.WriteSettingAsync(
        "volume", BlueprintValue.FromNumber(50), token);
    if (result != LauncherOperationOutcome.Success)
        throw new InvalidOperationException(result.ToString());
}
```


## Create layout from C# and JSON

Tools → Project layout (code) displays pages, components, styles, data and Blueprint in one JSON document. Edit fields, Validate and review added, removed and changed items. Apply. The canvas displays the result; Undo/Redo cover it as one operation. User C# remains separate. External code uses `Vostok.ProjectSystem.dll` and `Vostok.Core.dll` from the installed Studio. Example for a separate .NET 10 project referencing these libraries:

```csharp
using Vostok.ProjectSystem;

var draft = ProjectAuthoring.New("Launcher", "Home");
var page = draft.Pages[0];
var title = new DesignItem { Id = PageFactory.NewItemId(),
    ComponentType = "heading", Name = "Title", Text = "Welcome",
    X = 40, Y = 30, Width = 300, Height = 50 };
draft = draft.WithPages([page with { Items = [title] }], page.Id);
await ProjectAuthoring.SaveNewAsync(draft, args[0]);
```

Open the created folder in Studio. To edit an existing layout: `ProjectAuthoring.Capture(await new ProjectStore().LoadAsync(folder))`, edit the draft and `ProjectAuthoring.ApplyAsync(draft, folder)`. On conflict, preserve your draft and load the fresh layout. Do not edit the same folder concurrently with an unrelated editor that does not use this API. Use the external API for large projects; the JSON window is limited to 8 MB. For assets, create the project first, import the assets and declare their references.

![Layout in code](../images/authoring-layout-en.png)

![Result on the canvas](../images/authoring-canvas-en.png)


### Equivalent layout and logic check

One training layout was built in three ways: Blueprint, C# with external layout authoring, and hybrid. All three ran separately and displayed the same heading, number 83 and appearance. Source and project files remained unchanged during export and execution.

![Blueprint](../images/parity-visual.png)

![C#](../images/parity-code.png)

![Hybrid](../images/parity-hybrid.png)

On an interrupted checked save the previous layout bytes are restored. If restoration fails, a local recovery folder is retained; this does not guarantee recovery after power loss.

## Preview with C# (trusted code)

| Command | What happens |
|---|---|
| Preview saved layout | Appearance and navigation; user C# is not compiled or executed. |
| Blueprint preview | Runs the visual graph without user C#; external actions are not granted. |
| Preview with C# (trusted code) | Builds a temporary saved-project copy and runs C# with the graph in a separate process. |

1. Save the layout and source files. Open File → Preview with C# (trusted code).
2. Read the warning. Only for code you trust, select Run trusted C#. Studio is not a sandbox: arbitrary C# has the current Windows user's permissions. Ordinary preview does not run it.
3. Wait for the build. Studio displays the stage; compile errors appear in Details.
4. Check the layout and actions. SDK grants for external effects, real game or data source connections are not provided; local settings do not persist after exit. Direct Windows calls from arbitrary trusted C# are not restricted by SDK rules.
5. Close the separate launcher or select Stop. The temporary copy is removed after exit; Studio reports its location if cleanup fails. Maximum run time is 30 minutes. The original project and release build number remain unchanged.

![C# confirmation](../images/trusted-consent-en.png)

![Running preview](../images/trusted-running-en.png)

## API 1.3

`ILauncherServerDirectory` and `ILauncherPlatformProcessStatus`: [shared server directory and process status](platforms.md). Previous platform interfaces remain available.

## API 1.4

`LauncherDataResult` adds `HttpStatus`, `Failure`, `Attempts`, `ReadAtUtc`, `FromCache` and `ElapsedMilliseconds` to the earlier outcome. `ILauncherDataSourceProvider` and `LauncherDataProviderAttribute` allow a custom, permitted C# source. [Setup and example](data-sources.md).

## Two build outputs

![Choose whether to export the launcher source project](../images/export-source-choice-en.png)

| Setting | Result |
| --- | --- |
| Source project off | app contains the EXE, resources and required compiled libraries. No C# source is delivered. |
| Source project on | The same app plus a separate source folder: pages, Blueprint, author C# files, generated IDs and compiled libraries. |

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

The build only omits fonts and media proven unused by default. The original project stays unchanged. All assets are retained when custom C# might reference them. Select “Keep unused assets” to include everything.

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
