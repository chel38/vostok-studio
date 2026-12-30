# C# and building a launcher

Project author: chel38.

Version: 0.1.0-dev, development build. No public release yet. [Feature status](features.md).

[Русский](../ru/code-and-build.md) | [Manual](README.md)

```mermaid
flowchart LR
    A[Saved layout] --> B[Preview]
    A --> C[Build]
    D[C# from src] --> C
    C --> E[Editable source project]
    C --> F[Application app]
```
## Preview without building

Save the layout and choose **File → Preview saved layout…**. A separate window opens with the launcher appearance, progress bars and page navigation. Preview requires the .NET 10 Desktop Runtime. User C# is not loaded or compiled and external actions are disabled. After editing in Studio, save the layout, close the preview window and open it again.
## Build a first EXE

1. Install the .NET 10 SDK x64, version `10.0.405` or a later patch in the same `10.0.4xx` feature band. Running the application requires the .NET 10 Desktop Runtime.
2. Create and save a layout. Configure page navigation.
3. Choose **File → Build launcher…**. Select a new folder outside the project. Save C# changes when prompted. The window shows the current stage and number of completed stages; cancellation is available. Supported Windows taskbars reflect the fraction of stages completed, and errors appear with details.
4. Click **Build** and wait for completion. `source` contains editable WPF code and `app` contains the application. Keep the entire `app` folder together.
5. Run `app/Vostok.Launcher.exe` and test navigation. Choose a new output directory for subsequent builds.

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
| Analyze source | Analyze; double-click a diagnostic to jump to the error |
| Get suggestions | Ctrl+Space, type a dot or hover a symbol |
| Find usages | References in project sources; double-click a match |
| Switch between layout and code | Design and Code editor tabs above the central area |
| Rename a symbol or format | F2 and Shift+Alt+F; renames spanning several files are rejected |

The code editor requires the installed WebView2 Runtime. Roslyn analyzes open files and the build checks all saved C# files. If diagnostics differ, save all tabs, review the source files and compiler error.
## SDK

| Capability | API |
| --- | --- |
| Startup and shutdown | `ILauncherScript.StartAsync`, `StopAsync` |
| Button event | `ILauncherButtonHandler.OnButtonAsync` |
| Current page and navigation | `ILauncherContext.ActivePageId`, `NavigateAsync` |
| Component text | `GetComponentTextAsync`, `SetComponentTextAsync` |
| Progress bar value | `ILauncherProgress.GetProgressAsync`, `SetProgressAsync` |
| Request a permitted effect | `ILauncherEffects.RequestEffectAsync` |

Page and component IDs are stable. After export, `source/Generated/LayoutIds.g.cs` contains ID constants. The next export produces the file in a new build folder. Leave it generated. These constants are available during build; Studio does not yet generate them in the original project for its code analyzer. In the code workspace, generated files open read-only.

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

![Example error in training C#](../images/code-editor-ru.png)

The fixture shows an undeclared name, missingName. Check the spelling or declare the variable before using it. Select Analyze again. Do not remove required behavior simply to eliminate a warning.
