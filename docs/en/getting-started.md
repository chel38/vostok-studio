# First project

Project author: chel38.

Guide source version: 0.1.0-dev. Verified pre-release: [Preview 9](https://github.com/chel38/vostok-studio/releases/tag/v0.1.0-preview.9), 00.01.94c6df968bb9.0250. Stable release is not yet ready. [Feature status](features.md).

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

The button is saved in the layout. Launching the game from it is currently unavailable. Next, [connect pages](practice.md).


## Verify the first transition

Add a second page. Select the button on the first page, set its action to Next page, then check the transition using Inspector. Save and reopen the project. The button and transition should persist. Next: [launcher from a template](template-first.md).
