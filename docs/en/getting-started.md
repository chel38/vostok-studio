# First project

Project author: chel38.

Guide source version: 0.1.0-dev. Verified pre-release: [Preview 11](https://github.com/chel38/vostok-studio/releases/tag/v0.1.0-preview.11), 00.01.6bb0c898b7ef.0254. Stable release is not yet ready. [Feature status](features.md).

[Русский](../ru/getting-started.md) | [All guides](README.md)

## 1. Start Studio

Studio pre-release setup is available. See [installation and first launch](installation.md). Real game clients, updates from an external server and clean Windows still require acceptance testing. Both authored launcher and Studio installers have passed isolated verification.

![Early Studio start screen, Russian interface](../images/studio-start-ru.png)

Start screen from an earlier Russian-language `0.1.0-dev` build. See [limitations](known-issues.md) for current features.

## 2. Create a project

1. Click **New project**.
2. Choose a parent folder, such as Documents. Studio creates a separate project folder inside it.
3. Enter `MyLauncher` and choose **Blank project**. A 1280 × 720 page opens.
4. If a non-empty folder with that name exists, choose another name.

## 3. Workspace

![Selected button in the editor](../images/studio-en-light.png)

Explorer and pages on the left, canvas in the middle, Inspector on the right. `0.1.0-dev` screenshot with the local path hidden.

| Area | Purpose |
| --- | --- |
| Left | Explorer, layers, components |
| Center | Canvas |
| Right | Inspector |
| Bottom | Status, problems and zoom |

The canvas is where the launcher screen is designed. A component is a button, label or other object on it. The Inspector contains the selected object's properties.

## 4. Create a button

1. Open **Components** on the left and double-click **Button**.
2. Select the button. In Inspector, enter `Play` in Text.
3. Under Layout set X = 100, Y = 100, width 240 and height 48. Press Tab after each entry.
4. Under Appearance set the background to `#FFD43B` and the text color to `#151515` in text settings.
5. Drag the button, then press Ctrl+Z to undo the move.
6. Press Ctrl+S. Reopen using **Open project**, selecting the MyLauncher folder containing `vostok.project.json`. Check its text, color and position.

The button is saved in the layout. It does not launch a game yet. Rename it Servers for the first transition. Next, [connect pages](practice.md).


## Verify the first transition

Add a second page. Select the button on the first page, set its action to Next page, then check the transition using Inspector. Save and reopen the project. The button and transition should persist. Next: [launcher from a template](template-first.md).

## 5. First working EXE

The goal is to open your own launcher in 10 minutes after Studio and the .NET SDK are prepared. This is a learning target, not a guaranteed duration: initial compilation and component installation may take longer. A first-time user's timed test is still pending. No server, game or account is required.

| Minutes | Action | Expected result |
|---|---|---|
| 0–2 | Create MyLauncher, add a MyLauncher heading and a Servers button | Button appears on the canvas |
| 2–4 | Add a page named `Servers`, set the Home button to Next page | Check transition opens Servers |
| 4–5 | On Servers add a Back button with Home page action, Ctrl+S | Navigation works both ways |
| 5–10 | File → Build launcher… → new folder outside the project → Build. Open `app/Vostok.Launcher.exe` | A separate window opens, both buttons navigate |

Check the requirements in [Launcher build](code-and-build.md#build-a-first-exe) before exporting. If setup reports a missing SDK, install the specified version from the official .NET website; do not count dependency installation as a completed exercise. On build failure, read details, fix the indicated problem and build into a new empty folder. Do not copy just the executable without the remaining files in app.

Keep the MyLauncher folder. The [next exercise](from-scratch.md) can extend this exact project with settings, data and custom logic. Keep the first working build.


![First independently launched EXE](../images/learning-route-exe-en.png)

On a prepared PC the scripted route took 10.6 seconds from project creation to the separate EXE launch; this is not a first-time user measurement. The screenshot is the actual training EXE, not a finished game launcher.
