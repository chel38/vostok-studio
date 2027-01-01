# Game platforms

Project author: chel38.

Guide source version: 0.1.0-dev. Verified pre-release: [Preview 9](https://github.com/chel38/vostok-studio/releases/tag/v0.1.0-preview.9), 00.01.94c6df968bb9.0250. Stable release is not yet ready. [Feature status](features.md).

[Русский](../ru/platforms.md) | [All guides](README.md)

A platform profile describes a client, required files and arguments. A project can contain multiple profiles. The user of the exported EXE selects the installed client directory.

## Configure a profile

1. Open **Tools → Game platforms…**.
2. Choose a catalog entry and select Add from catalog, or select Custom platform.
3. Fill in the fields. Each file and argument occupies one line. Select Check to see separate arguments with an example address and nickname; nothing is launched.
4. Save the profile, window and project. Select a profile and Configure profile to edit it. Advanced fields show JSON for developers; ordinary setup does not require JSON.

![Platform profiles](../images/platform-profiles-en.png)

### Catalog

| Platform | Current configuration |
|---|---|
| SA-MP | Preset and tested local UDP query; real game client untested. [Protocol](https://open.mp/docs/tutorials/QueryMechanism) |
| open.mp | Documented arguments for address, nickname and separately approved game directory. [CLI documentation](https://open.mp/docs/client/ClientOnLinux) |
| MTA:SA | Documented connection address passed as one argument to selected client EXE. [Client source](https://github.com/multitheftauto/mtasa-blue/blob/master/Client/loader/MainFunctions.cpp) |
| FiveM Legacy | Documented protocol link passed as a client argument. [Source documentation](https://github.com/citizenfx/fivem/blob/master/code/components/glue/src/LinkProtocolIPC.h) |
| FiveM Enhanced, RedM, CRMP | Manual profile for the specific installed client. For Cfx see [connection command](https://docs.fivem.net/docs/client-manual/console-commands/). CRMP contracts depend on the selected client. |
| Minecraft Java / Bedrock | Manual profile: open the selected client and join from the game menu. [Guide](https://www.minecraft.net/en-us/article/how-play-minecraft-server) |
| CS2, TF2, Garry's Mod, Rust, DayZ, ARK, Unturned, Terraria, Valheim | Manual profiles; author selects client and arguments. Not every Steam game supports a common direct connection method. [Steam launch options](https://help.steampowered.com/en/faqs/view/7D01-D2DD-D75E-2955) |
| Custom platform | Any permitted client EXE, required files, separate arguments, address and port. |

The catalog has 18 entries. Documented means the parameter format is known, not that a real client has been tested. Unverified clients use manual connection. Studio does not replace official game authentication or bypass platform restrictions. IPv4, hostnames and unscoped IPv6 are supported for generic profiles; format an IPv6 endpoint as `[::1]:7777`. SA-MP uses IPv4.

| Field | Example and purpose |
|---|---|
| Profile ID | `samp`, unique name for Blueprint and C# |
| Name, version | `SA-MP`, `0.3.7`. Version is declared metadata, not client validation. |
| Client executable | `samp.exe`, relative to the folder selected by the player |
| Client files | `gta_sa.exe`, `samp.dll`, one per line |
| Separate game folder files | `gta_sa.exe` for open.mp, a separate folder selected by the player |
| Connection mode | Direct client launch or join from game menu |
| Launch arguments | `{endpoint}`, `-n`, `{nickname}` on individual lines |
| Status query | No query, SA-MP/open.mp or Cfx HTTP/HTTPS |
| Query port | Blank uses game port, or set a separate 1–65535 |
| Nickname required | Optional, required, or SA-MP rules |
| Timeout | 1–60 seconds for status query |

Fields: `{host}` is IP/hostname, `{port}` is game port, `{endpoint}` is address with port, `{nickname}` is nickname, `{gameRoot}` is a separately approved game directory. Each line is one argument even with spaces. Shells and paths outside the approved folder are blocked. Empty lines are skipped. Studio's test checks formatting, not connection.

![open.mp parameters and sample](../images/platform-openmp-en.png)

![Custom client without code](../images/platform-custom-en.png)

![Manual connection](../images/platform-manual-en.png)

## Test launch without a game

For a practice test, create a profile named `fixture`, EXE `where.exe`, empty file list, argument `/?` on one line, status query disabled, nickname required. This is a Windows system utility requiring no game. Add a button and the file `src/PlatformFeedback.cs`:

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

`LaunchPlatformAsync` validates required files and confirms each launch. `Success` means the process started. `ManualConnectionRequired` means the client opened and the player joins manually in the game menu. `Unsupported` means the operation is not offered. Additional protocols and actual game-client acceptance remain under development. Blueprint and C# use the same contract. [Data sources](data-sources.md) support configurable HTTPS/JSON and CSV.

## Server directory and nickname without code

1. Create platform profiles, then open **Tools → Launcher servers**. Add servers with a unique ID, visible name, platform, address, game port and optional separate query port. The initial selection is optional.
2. Add a choice list on the canvas. Enable the project server list option in its properties. Rows come from the project directory rather than manually typed choices.
3. Add a single-line input and enable the player nickname option. When a nickname is required, launch is available only for a selected server and valid nickname. SA-MP accepts 3–20 permitted characters.
4. Assign query and launch selected-server actions to buttons. Bind text to the selected server name, address, query result, player count, capacity, launch result or process state.
5. Check Preview. Real requests and launches require player grants in the exported launcher. Switching servers clears the previous result. `Running` is the state of the opened client process, not proof of joining the server.

![Server directory](../images/server-directory-en.png)

![Design with a shared directory](../images/server-directory-design-en.png)

![Example launcher with selected server](../images/server-directory-runtime-en.png)

## Installed game inspection

Open file verification in the platform editor. Additional verification is disabled by default. When enabled, enter an EXE version prefix, relative names of selected files and expected SHA-256 hashes. Choose whether a mismatch warns or blocks launch. The test button lets the author select a test folder and view the result without opening the game. Test folders are not saved to the project. Missing mandatory launch files block launch regardless of optional verification. Matching versions or hashes do not establish ownership. Ownership checks require an authorized official service.

![File inspection result](../images/platform-verify-en.png)

## FiveM: public server status

Choose Cfx HTTP or HTTPS in the platform profile. A separate query port overrides the game port. The adapter requests public `dynamic.json` without credentials or redirects, with normal HTTPS certificate validation. Unavailable metadata becomes an error rather than invented player counts. [Cfx documentation](https://docs.fivem.net/docs/server-manual/proxy-setup/). Checked against a local test endpoint, not a live game project.

## Shared Blueprint and C# directory (API 1.3)

Blueprint exposes selection, nickname, current state, query, launch and process checks. Code uses the same selection. For example, inside a handler after checking `context is ILauncherServerDirectory servers`:

```csharp
if (servers.SelectServer("main"))
{
    servers.SetServerNickname("Player_1");
    var result = await servers.QuerySelectedServerAsync(token);
    // Check result.Outcome before reading result.Status.
}
```

`ILauncherPlatformProcessStatus.GetPlatformProcessState` reports the adapter's own process. `MissingFiles`, `VerificationFailed`, `AlreadyRunning`, `Denied`, `Timeout` and other outcomes are not successful connections. Physical acceptance with live clients and game servers remains outstanding.
