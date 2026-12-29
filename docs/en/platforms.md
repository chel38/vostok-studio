# Game platforms

Version: 0.1.0-dev. The features below apply to the development build; do not assume they are available in Demo 2. [Feature matrix](features.md).

[Русский](../ru/platforms.md) | [All guides](README.md)

A platform profile describes a client, required files and arguments. A project can contain multiple profiles. The user of the exported EXE selects the installed client directory.

## Configure a profile

1. Open **Tools → Game platforms…**.
2. Click **Add** for a custom client or **SA-MP preset** for the standard configuration.
3. Complete the row and save the dialog, then save the project.

![Studio game platforms, Russian interface](../images/platform-profiles-ru.png)

SA-MP profile in development build `0.1.0-dev`, Russian interface.

| Field | Example and purpose |
| --- | --- |
| ID | `samp`, unique name used in C# |
| Name, version | `SA-MP`, `0.3.7`. Version is declared profile metadata. |
| EXE | `samp.exe`, relative client path |
| Files | `["gta_sa.exe","samp.dll"]`, relative required paths as JSON |
| Arguments | `["{endpoint}","-n","{nickname}"]`, each element is passed separately |
| Protocol | `none` for launch without a network query, `samp` for SA-MP UDP status |
| Nickname rule | `generic` up to 64 characters without control characters or `samp` for the standard SA-MP nickname |
| Timeout | 1–60 seconds for the status query |

Argument variables are `{host}` (IP/domain), `{port}` (port), `{endpoint}` (address with port) and `{nickname}` (nickname). Use a JSON string array, including `[]` for no arguments or additional files. Known command interpreters are prohibited.

## Test launch without a game

For a practice test, create a profile named `fixture`, EXE `where.exe`, files `[]`, arguments `["/?"]`, protocol `none`, nickname rule `generic`. This is a Windows system utility requiring no game. Add a button and the file `src/PlatformFeedback.cs`:

```csharp
using System.Threading;
using System.Threading.Tasks;
using Vostok.SDK;

public sealed class PlatformFeedback : ILauncherScript, ILauncherButtonHandler
{
    public Task StartAsync(ILauncherContext context, CancellationToken token)
        => Task.CompletedTask;

    public Task StopAsync(CancellationToken token) => Task.CompletedTask;

    public async Task<bool> OnButtonAsync(ILauncherContext context,
        string pageId, string componentId, CancellationToken token)
    {
        if (context is not ILauncherPlatforms platforms) return false;
        var endpoint = new PlatformEndpoint("127.0.0.1", 7777);
        var result = await platforms.LaunchPlatformAsync("fixture",
            new PlatformLaunchRequest(endpoint, "Player_1"), token);
        await context.SetComponentTextAsync(pageId, componentId, result.ToString(), token);
        return true;
    }
}
```

[Build the EXE](code-and-build.md), start it and choose the system utility directory (usually `C:\Windows\System32`). Click the button and review the displayed EXE and arguments. `where.exe` starts only after confirmation. The button displays `Success` when the process starts or `Denied` when permission is refused. The script handles every button, so use a separate test layout.

## Query status

In a script with profile ID `samp` and protocol `samp`, call `QueryPlatformAsync("samp", new PlatformEndpoint(host, port), token)`. Querying requires a separate permission at launch. `Success` contains the server name, player count and capacity in `Status`. An exceeded deadline returns `Timeout`, refusal returns `Denied`, invalid input returns `InvalidRequest`, and another failure returns `Failed`.

`LaunchPlatformAsync` validates required files and confirms each launch. `Success` means the process started. Other protocols, visual button-to-profile assignment and real game-client acceptance remain under development. [Data sources](data-sources.md) support configurable HTTPS/JSON and CSV.
