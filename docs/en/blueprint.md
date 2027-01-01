# Blueprint: logic without writing code

Project author: chel38. Guide source version: 0.1.0-dev. Verified pre-release: [Preview 9](https://github.com/chel38/vostok-studio/releases/tag/v0.1.0-preview.9), 00.01.94c6df968bb9.0250. Stable release is not yet ready. [Русский](../ru/blueprint.md) | [Contents](README.md)

**Verification status:** the Blueprint window is integrated in the local candidate. Core graph operations, preview and export were checked locally; Not every node has been fully checked yet.

Blueprint is a diagram of actions. Instead of writing a long script, connect blocks (nodes) that perform individual actions.

![Blueprint editor](../images/blueprint-dark-en.png)

## Connection colors and graph validation

A solid yellow line controls the order of actions. A dashed blue link carries text, orange carries a number, and green carries a yes/no value. Colored dots identify input and output types; a legend is available at the bottom of the canvas.

Select Validate logic to see the number of detected problems. A red badge on a block means something needs fixing; hover over it to see the explanation. Double-click a problem to select and reveal its block. Validate again after repairing the connection. Validation does not launch a game or download files.

![Graph validation](../images/blueprint-diagnostic-en.png)

## Editor controls

| Button | Purpose |
|---|---|
| Add node | Choose a block |
| Undo / redo | Reverse or repeat an edit |
| Delete | Remove selected node |
| Group / ungroup | Organize nodes visually |
| True | A yes/true condition |
| Apply parameters | Save selected node parameters |
| Save | Save graph |
| Cancel | Close without saving |

## Example: check before acting

Create a training project with a button and save it. Open Blueprint from Tools. Choose the button event, then add a condition and actions from the available list. Connect the event output to the condition input, connect the true branch to a success action and the other to error handling. Save and run the Blueprint preview. Use fixture values instead of a live server address.

```mermaid
flowchart TD
    A["Button click"] --> B{"Condition satisfied?"}
    B -->|Yes| C["Action"]
    B -->|No| D["Show a message"]
```

![Execution trace](../images/blueprint-trace-dark-en.png)

Inspect which node ran and where it failed. Close the trace, change the condition and repeat. Node color and position help navigate; inspect values as well as appearance.

Hybrid mode combines graphs and C# in the user project. Contracts are described in [C# and SDK](code-and-build.md). Do not run unknown code. The complete node library, advanced loops and error handling, hybrid debugging and real-game tests still require acceptance. This example is not a guarantee of public release availability.

## Debugging

The Blueprint palette is grouped by purpose. Search for a node or a category. Blueprint Preview opens the launcher and a debugger. Select a node and set a breakpoint. When reached, execution pauses; the current node is highlighted and the panel shows computed inputs, outputs, variables and a journal. Step advances one node, Continue runs to the next pause, and Stop ends the session. Protected field values must not enter the journal. Preview does not automatically grant access to live game clients or external actions.

## Overlay forms

1. Add a panel and put normal components inside it, such as a heading, text and close button.
2. In panel properties enable Overlay form. Optionally show it initially and block input behind the form.
3. Select any component, choose Show form as its click action and select the panel. Assign Hide form to the close button, or use Toggle form.
4. In Preview check both actions, blocked underlying input and retained input after closing.

## Notifications

Show notification is available for components. Set the title, message, severity (information, success, warning, error), duration 500–30000 ms, background and text colors, and a local library sound. Up to four notifications are displayed at once, with timed expiration or manual close. In Blueprint, pass the text from another node and handle success or failure. Notifications remain inside the launcher.

## Application states

Open Launcher states in project properties. Add, for example, Ready, Installing and Ready to play. Choose the initial state. For each state set an optional target page, page background and entry sound. For individual components set text, visibility, enabled state, position/size, colors, opacity, action, media and animation disable. Assign Set state to a component. The selected state has a separate Preview. Automatic transitions may depend on bound values, request results or launcher language, with priority among competing matches. The same condition does not cause an endless chain. An Installing state by itself does not download any files: connect real validated actions and data.

## Functions and variables

Add a Function node, supply a name, then open Inputs and outputs. Define up to eight named values in each direction using Latin letters, digits and underscore. Types are text, number and Boolean. The call node selects a function and exposes its ports; Return from function takes the calculated outputs. A function with numeric input amount, local accumulator (10) and output total returns 14 for input 4. Local variables are reset on each call; globals persist across launcher events. Validation detects missing inputs, type mismatch, scope violations and recursion. Return is required for declared outputs. A Timeline marker can select a function with no input parameters. Markers do not execute in the editor scrubber or when motion is disabled. Real Blueprint Preview and EXE use the same local logic without additional external grants.

![Debugger](../images/blueprint-debug-en.png)

![Function parameters](../images/blueprint-signature-en.png)

![States](../images/application-state-editor-en.png)

![Notification settings](../images/notification-editor-en.png)

![Installation state](../images/launcher-state-install-en.png)

![Modal overlay](../images/launcher-overlay-en.png)

![Notification](../images/launcher-notice-en.png)

![Function result and Timeline event](../images/launcher-function-marker-en.png)

A visual template retains its state configuration and required media. Full portable code and Blueprint project templates are covered by the ready-project library. Save the project normally to keep all logic.

## Action results and local settings

Download files, Verify and repair files, Launch configured game and Select theme have `success` and `failure` execution outputs. `status` explains the result. Connect failure to a message rather than the Play button. The existing UI actions retain their legacy `next` success output. Execute the action before reading its result.

| status | Meaning |
|---|---|
| Success | Completed |
| Denied | Not permitted |
| NotFound | Item or value missing |
| InvalidRequest | Invalid parameters |
| Unsupported | Not supported |
| Failed / Timeout | Failed / timed out |

Nodes use configured launcher profiles and host permissions. Preview without permission does not download real files or launch a game. Separate nodes read the active theme and completion percentage. Math includes rounding (midpoints away from zero), minimum, maximum and clamping.

![New nodes in the editor](../images/blueprint-typed-nodes-en.png)

### Example: remember volume

1. Open Tools → Local settings. Enable storage, add the Number key `volume`, then save.
2. Add Write number setting in Blueprint, choose `volume` and connect the slider value to the number input. Connect execution to the change event.
3. On startup, use Read number setting; apply its value to the slider **only on success**. On failure, use a default such as 50. A reset node removes only the selected setting.
4. Save the project. Test temporary values in Preview. Build the standalone EXE, change the value, close and reopen it. The saved value survives restarts; different projects use separate settings.

Up to 64 declared text, number or boolean keys. Never store passwords, tokens, payment details or secrets. Preview values are temporary. Remove Blueprint references before deleting a used key. A corrupt settings file reports failure instead of being overwritten.

![Setting keys](../images/blueprint-storage-en.png)

![Standalone test EXE: second run displays the saved number](../images/blueprint-storage-launch.png)


## Multi-parameter C# and Blueprint (SDK API 1.2)

Add C# function with parameters, name it `combine` and choose version `1`. Open Function parameters. Inputs: `amount` (Number), `label` (Text). Outputs: `total` (Number), `caption` (Text). The version and ordered signature match C#. Connect both `success` and `failure`. Consume returned values only after success; `status` explains failure.

![Function parameters](../images/hybrid-signature-en.png)

```csharp
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;
using Vostok.SDK;

public sealed class Combine : ILauncherScript, ILauncherBlueprintTypedFunction
{
    public string Name => "combine";
    public int Version => 1;
    public IReadOnlyList<BlueprintCallPort> Inputs =>
        new BlueprintCallPort[] { new("amount", BlueprintValueType.Number),
                                  new("label", BlueprintValueType.Text) };
    public IReadOnlyList<BlueprintCallPort> Outputs =>
        new BlueprintCallPort[] { new("total", BlueprintValueType.Number),
                                  new("caption", BlueprintValueType.Text) };
    public Task StartAsync(ILauncherContext c, CancellationToken t) => Task.CompletedTask;
    public Task StopAsync(CancellationToken t) => Task.CompletedTask;
    public Task<IReadOnlyDictionary<string, BlueprintValue>> InvokeAsync(
        ILauncherContext c, IReadOnlyDictionary<string, BlueprintValue> input, CancellationToken t)
    {
        t.ThrowIfCancellationRequested();
        IReadOnlyDictionary<string, BlueprintValue> result =
            new Dictionary<string, BlueprintValue> {
                ["total"] = BlueprintValue.FromNumber(input["amount"].Number!.Value + 1),
                ["caption"] = BlueprintValue.FromText(input["label"].Text + "!")
            };
        return Task.FromResult(result);
    }
}
```

From C#, call a named graph function using `ILauncherBlueprintTypedFunctions.CallBlueprintAsync`. Supply the input dictionary, check `result.Outcome == LauncherOperationOutcome.Success`, then read `result.Outputs`. Reentering an active graph is denied. Up to eight inputs and eight outputs. Safe Preview does not run user C#: the node returns Unsupported, not fake success. Build and launch the trusted standalone EXE.

![Both directions in the actual EXE](../images/hybrid-typed-exe.png)

![Denial in safe Preview](../images/hybrid-typed-preview.png)

## Project servers (API 1.3)

Select server, set nickname, read state, query, launch and process checks share the [configured server directory](platforms.md). The success branch does not prove a player joined a server. Check the outcome and grants.

## Read sources (4.3)

The field-read node uses a permitted source by ID, including HTTP/HTTPS, JSON/CSV and custom C# providers. Success requires a validated response and matching field. See [Data sources](data-sources.md) for connection testing.

## Typed source reads

Read source field, Read source number and Read source boolean share source and field selection, a field picker from the tested response, and separate success/failure outputs. Connect a number to progress, a boolean to a toggle or condition. A wrong type follows the failure branch. Additional outputs: HTTP status with a separate presence flag, failure reason, attempts, elapsed read time and cache flag. Use the value after success; zero or false on failure is not a received value. Port captions are localized; connection IDs remain unchanged.

![Numeric node and response status](../images/data-mapping-blueprint-en.png)

[Configure and test a source](data-sources.md).


## Account operations (SDK 1.5)

Execute service operation has success and failure branches, an authenticated flag and HTTP status. [Set up the service](data-sources.md).

![Operation](../images/service-blueprint-en.png)


## Signed game files

Verify files without replacement checks the signed list and SHA-256 without modifying game files. Download and repair use the same list; a separate node cancels the current operation. [Prepare a package](tools.md).

![Result branch](../images/package-launcher-blueprint-en.png)


## Moving a function to another project

A function with typed inputs and outputs can be placed in a module file. On import, enter a prefix such as `sample`, then select `sample_calculate` in a call node. References to old project fields and automatic events are not copied. [Moving modules](template-first.md#modules-for-several-launchers).

## Changing materials after an action

Save a named preset, e.g. `Sky`, in the library. Add the Set component material node and select the page and supported component. Pass its preset name or ID into the text input. Use Set background material for a page. Success continues the flow; Failure can display a readable message if the material or component is missing. An empty name restores the original material.

## Checkout through your backend

Open checkout and Check payment receive an offer ID. Both nodes expose success/failure flow and a status. CheckoutReady does not mean payment; only the backend credits funds after provider verification. [Configuration and example](data-sources.md#checkout-through-your-own-backend).
