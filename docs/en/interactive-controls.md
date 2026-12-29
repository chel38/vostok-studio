# Interactive controls and data bindings

Version: 0.1.0-dev. The features below apply to the development build; do not assume they are available in Demo 2. [Feature matrix](features.md).

[Русский](../ru/interactive-controls.md) | [All guides](README.md)

Checkboxes and sliders are suitable for launcher settings. Defaults are saved in the layout and changes during EXE use live in the current session.

## Checkbox and slider

1. Open a page and choose **Components → Checkbox** or **Slider**, or add them from the palette.
2. For a checkbox, enter the caption and select **Checked by default**. For a slider, set the minimum, maximum, initial value and step.
3. Adjust the size, fill and border, then save the project. Undo/Redo removes and restores each edit. The controls are interactive in saved-layout preview and the EXE.

![Checkbox and slider on the canvas with range settings, Russian interface](../images/interactive-controls-ru.png)

A cropped capture from development build `0.1.0-dev`. Range 0–20, value 12, step 2.

## Bind data without C#

Add a local source named `status` with path `status.json` using the [Data sources guide](data-sources.md). Save this in a test directory:

```json
{"title":"Ready","enabled":true,"volume":4,"progress":72}
```

1. Add text, a checkbox, a slider and a progress bar to a page. Select the text and click **Data binding…** in the inspector.
2. Select the `status` source and enter the path `title`. For a text control, configure loading, empty and error messages.
3. Bind the checkbox to `enabled`, slider to `volume` and progress bar to `progress`. The slider range must include the JSON value.
4. Add a separate **Refresh** button. In the inspector, choose the **Refresh page data** action. Save the project and [build the EXE](code-and-build.md).
5. Start the EXE, select the test directory and approve the file read. The JSON values appear on the first page visit. Edit the file and click **Refresh**.

![Scalar slider binding configuration, Russian interface](../images/data-binding-ru.png)

The `players` path in this capture belongs to a separate test JSON configured in the source settings. For nested fields use `status.players`; for arrays use `0.title`. Text accepts scalar values, checkbox accepts `true/false`, slider and progress accept a number in range. Numeric and boolean controls retain their previous value on failure; a tooltip shows binding status. Saved-layout preview without grants does not read sources.

## C# events

Create `src/InputFeedback.cs`. This script changes a checkbox caption when it is toggled.

```csharp
using System.Threading;
using System.Threading.Tasks;
using Vostok.SDK;

public sealed class InputFeedback : ILauncherScript, ILauncherInputHandler
{
    public Task StartAsync(ILauncherContext context, CancellationToken token)
        => Task.CompletedTask;

    public Task StopAsync(CancellationToken token) => Task.CompletedTask;

    public async Task OnInputChangedAsync(ILauncherContext context,
        LauncherInputChange change, CancellationToken token)
    {
        if (change.Checked is bool enabled)
            await context.SetComponentTextAsync(change.PageId, change.ComponentId,
                enabled ? "Enabled" : "Disabled", token);
    }
}
```

For a slider, `change.SliderValue` contains the new number. Use `ILauncherInputState.GetToggleAsync`, `SetToggleAsync`, `GetSliderAsync` and `SetSliderAsync` to read or change current state. Programmatic updates refresh the control without a user callback. Rapid pending changes for one control may be coalesced. `ILauncherDataBindings.RefreshBindingsAsync` refreshes a page from a script and `GetBindingStatus` returns its component status.

Dynamic lists, custom expressions and caching remain under development.
