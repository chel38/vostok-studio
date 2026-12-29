# Data sources

Version: 0.1.0-dev. The features below apply to the development build; do not assume they are available in Demo 2. [Feature matrix](features.md).

[Русский](../ru/data-sources.md) | [All guides](README.md)

A launcher can read JSON over HTTPS, local JSON and CSV. Configure a source in Studio and approve access when starting the exported EXE.

## Configure a source

1. Open a project and choose **Tools → Data sources…**.
2. Click **Add**. Enter the ID, kind and URL or path. The ID is the unique name used in C#.
3. For JSON, enter required fields such as `players=Number`. If the response contains a separate boolean success flag, enter its name in **Success field**. It must be `true`.
4. Click **Save**, then save the project.

![Local JSON configuration in Studio, Russian interface](../images/data-sources-ru.png)

Source dialog in development build `0.1.0-dev`, Russian interface.

| Kind | URL or path | Parameters |
| --- | --- | --- |
| `https-json` | For example, the project's HTTPS API endpoint | GET. Timeout 1–60 s. JSON object or array of objects. |
| `local-json` | `status.json` | Relative path inside the directory selected by the user. |
| `local-csv` | `news.csv` | UTF-8, first row contains unique field names. Delimiter `,`, `;` or `tab`. Fields are returned as strings. |

Input data is limited to 1 MiB. Keep API keys and passwords out of URLs. Saved-layout preview receives no source access.

## Example with a local JSON file and a button

Create a test directory outside the project, containing `status.json`:

```json
{"players":12}
```

Add a source named `status`, kind `local-json`, path `status.json`, field `players=Number`. Add a button to a page. Create `src/SourceFeedback.cs` and insert the code. It handles any button that invokes the script and changes its caption.

```csharp
using System.Threading;
using System.Threading.Tasks;
using Vostok.SDK;

public sealed class SourceFeedback : ILauncherScript, ILauncherButtonHandler
{
    public Task StartAsync(ILauncherContext context, CancellationToken token)
        => Task.CompletedTask;

    public Task StopAsync(CancellationToken token) => Task.CompletedTask;

    public async Task<bool> OnButtonAsync(ILauncherContext context,
        string pageId, string componentId, CancellationToken token)
    {
        if (context is not ILauncherDataSources sources) return false;
        var result = await sources.ReadDataAsync("status", token);
        string label = result.Outcome == LauncherDataOutcome.Success &&
            result.Data is { } data && data.TryGetProperty("players", out var players) &&
            players.TryGetInt32(out int count)
            ? $"Players: {count}" : result.Outcome.ToString();
        await context.SetComponentTextAsync(pageId, componentId, label, token);
        return true;
    }
}
```

Save the C# file and project, then [build the EXE](code-and-build.md). Start the EXE, choose the test directory and approve the file read. Clicking the button should display `Players: 12`. If permission is refused, it displays `Denied`. Returning `true` suppresses the button's configured action.

## Results and errors

| Outcome | Meaning |
| --- | --- |
| `Success` | Validated data is available |
| `Empty` | Source is empty or the server returned 204 |
| `Denied` | Permission was refused or the path is prohibited |
| `InvalidResponse` | Invalid JSON/CSV, schema, field type or size |
| `Unavailable` | File missing, connection failed or HTTP response unsupported |
| `Timeout` | HTTPS request exceeded its deadline |

Caller cancellation via `CancellationToken` propagates. [Scalar visual bindings](interactive-controls.md) are available for text, checkbox, slider and progress. Dynamic lists, caching and additional REST methods remain under development.
