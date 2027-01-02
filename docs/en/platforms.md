# Game platforms

Project author: chel38.

Guide source version: 0.1.0-dev. Verified pre-release: [Preview 11](https://github.com/chel38/vostok-studio/releases/tag/v0.1.0-preview.11), 00.01.6bb0c898b7ef.0254. Stable release is not yet ready. [Feature status](features.md).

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
| Profile ID | `samp`, unique name for Blueprint |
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

1. In Platform profiles create a training profile `fixture`. Choose a custom launch method, EXE `where.exe`, an empty required file list, argument `/?`, and disable server queries. This is a Windows system utility; no game is required.
2. Add a launch button to a new page and open Blueprint. Add Component clicked for that button and Launch client using the `fixture` profile. Connect the action to the launch node input.
3. Connect address, port and nickname values `127.0.0.1`, `7777` and `Practice_01` using Text, Number and Text nodes. Connect success and failure branches to notifications; validate the graph and save.
4. [Build the EXE](code-and-build.md), launch it and choose the system utility folder (usually `C:\Windows\System32`). Click the button and review the EXE name and arguments in confirmation. `where.exe` runs after approval; refusal should trigger the failure branch. Use a separate training project.

## Query status

Add Query server in Blueprint, select the `samp` profile, then connect a text address and numeric port for your authorized server. Connect name and player count to Set text nodes (convert the number to text first), and failure to a notification. Queries need player permission in the finished EXE. `Success` means status received, `Timeout` means the time elapsed, `Denied` means refused, `InvalidRequest` means invalid input, and `Failed` means another error.

Launch client checks required files and requests consent. `Success` indicates process startup. `ManualConnectionRequired` means the client opened and the player must use its game menu to connect manually. `Unsupported` indicates an unavailable operation. Real clients and protocols need separate checks. [Data sources](data-sources.md) support HTTP/HTTPS, JSON and CSV.

## Server directory and nickname without code

1. Create platform profiles, then open **Tools → Launcher servers**. Add servers with a unique ID, visible name, platform, address, game port and optional separate query port. The initial selection is optional.
2. Add a choice list on the canvas. Enable the project server list option in its properties. Rows come from the project directory rather than manually typed choices.
3. Add a single-line input and enable the player nickname option. When a nickname is required, launch is available only for a selected server and valid nickname. SA-MP accepts 3–20 permitted characters.
4. Assign query and launch selected-server actions to buttons. Bind text to the selected server name, address, query result, player count, capacity, launch result or process state.
5. Check Preview. Real requests and launches require player grants in the exported launcher. Switching servers clears the previous result. `Running` is the state of the opened client process, not proof of joining the server.

![Server directory](../images/server-directory-en.png)

Capture 2027-01-02, EN, dark theme; local 0.1.0-dev verification build from Preview 11 source, fixture data.

![Design with a shared directory](../images/server-directory-design-en.png)

![Example launcher with selected server](../images/server-directory-runtime-en.png)

Capture 2027-01-02, EN, dark theme; local 0.1.0-dev verification build from Preview 11 source, fixture data.

## Installed game inspection

Open file verification in the platform editor. Additional verification is disabled by default. When enabled, enter an EXE version prefix, relative names of selected files and expected SHA-256 hashes. Choose whether a mismatch warns or blocks launch. The test button lets the author select a test folder and view the result without opening the game. Test folders are not saved to the project. Missing mandatory launch files block launch regardless of optional verification. Matching versions or hashes do not establish ownership. Ownership checks require an authorized official service.

![File inspection result](../images/platform-verify-en.png)

Capture 2027-01-02, EN, dark theme; local 0.1.0-dev verification build from Preview 11 source, fixture data.

## FiveM: public server status

Choose Cfx HTTP or HTTPS in the platform profile. A separate query port overrides the game port. The adapter requests public `dynamic.json` without credentials or redirects, with normal HTTPS certificate validation. Unavailable metadata becomes an error rather than invented player counts. [Cfx documentation](https://docs.fivem.net/docs/server-manual/proxy-setup/). Checked against a local test endpoint, not a live game project.

## Shared Blueprint server directory

In Blueprint, check the launch result and process state; denial, timeout and missing files are not successful connections.

In Blueprint, check the launch result and process state; denial, timeout and missing files are not successful connections.
