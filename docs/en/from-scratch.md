# Lesson 3. Launcher from scratch

Project author: chel38.

[Русский](../ru/from-scratch.md) | [Contents](README.md) | [Versions](features.md)

Guide source version: 0.1.0-dev. Verified pre-release: [Preview 9](https://github.com/chel38/vostok-studio/releases/tag/v0.1.0-preview.9), 00.01.94c6df968bb9.0250. Stable release is not yet ready. [Feature status](features.md).

| Page | Components | Action |
| --- | --- | --- |
| Home | Title, background, Play and Settings buttons | Open Servers / Settings |
| Servers | Two static server cards, Back button | Return to Home |
| Settings | Nickname label, input or placeholder text, Home button | Return to Home |

1. Open MyLauncher from the [first exercise](getting-started.md) or create a blank project named `ThreePageLauncher`. If Home and Servers already exist, keep them and add only Settings. Keep the initial page size.
2. Name its first page Home. Place a title, background and two buttons.
3. Add Servers and Settings via the page panel. Compose cards using panels, labels and buttons. Use demonstration data.
4. Configure button actions in Inspector. Check each direction using Studio.
5. Save, reopen and check object positions and navigation in the saved layout.
6. Follow the [build guide](code-and-build.md). Check EXE launch and page transitions; do not launch a real client until its logic is configured and verified.

![Page transition example](../images/navigation-ru.png)

Actual development layout screenshot in Russian, showing a navigation setting. It does not depict the exact result of this lesson.

Continue with [servers](tools.md), [data sources](data-sources.md) and [user C#](code-and-build.md). Features marked 0.1.0-dev require the matching build.

## Extend the same project

| Exercise | Action | Check |
|---|---|---|
| Simple logic | Add a heading `Waiting` to Settings, open [Blueprint](blueprint.md), connect On start, a Boolean value, Branch and two Set text actions | Logic validation is clear; both branches respond to test values |
| Data binding | Configure local JSON `status.json` using the [source example](data-sources.md), select `players` | A valid file shows the result; missing or invalid data shows an error |
| Hybrid | Add a separate Refresh button in the same project; use [C# and SDK](code-and-build.md), keep the existing graph and pages | Trial build passes; the separate EXE runs the script and page navigation remains |
| Game platform | Configure the [training profile without a real game](platforms.md); check nickname and address requirements | Invalid input does not start a connection; real clients are tested separately |
| Final | Build into a new folder, open the EXE, repeat every check | The first build is unchanged and the second has the added logic |

Save the project at each checkpoint. Do not include keys or passwords in training data. For an actual service, check the response and error handling, then separately test the launch on an authorized server.

### Graph for the training heading

Add the On start event and connect its flow output to Branch. Add a Boolean value, enable True, and connect it to the condition input. Add two Set text nodes: in both select Settings and the Waiting heading. Connect the True and False branches to the respective actions. Add two Text values, `Blueprint ready` and `Blueprint error`, and connect them to the text inputs. Validate, save, open Blueprint Preview and navigate to Settings. With True disabled, expect the second caption; when enabled, expect the first. To check with a particular button, replace On start with Component clicked for that button.

```text
On start → Branch ── true ──→ Set text ← Blueprint ready
           ↑      false ─→ Set text ← Blueprint error
      True / False
```

![Actual training project graph](../images/learning-route-graph-en.png)

Two separate exported EXEs verified both branches: `Blueprint ready` and `Blueprint error`. User C# read the actual heading value; the original first build remained unchanged. Source and platform exercises run separately; no real game was launched.
