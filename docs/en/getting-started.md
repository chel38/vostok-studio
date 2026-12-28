# Your first project

[Русский](../ru/getting-started.md) · [All guides](../README.en.md)

## 1. Start Studio

You need a Vostok Studio test build and Windows x64. The public installer will be listed in [Releases](https://github.com/chel38/vostok-studio/releases) when released. If you already have a build, extract the entire folder and open `Vostok.Studio.exe`.

![Start screen with New project and Open project buttons](../images/studio-start-ru.png)

Start screen from an earlier Russian-language `0.1.0-dev` build. See [limitations](../known-issues.en.md) for current features.

## 2. Create a project

1. Click **New project**.
2. Choose a parent folder, such as Documents. Studio creates a separate project folder inside it.
3. Enter `MyLauncher` and choose **Blank project**. A 1280 × 720 page opens.
4. If a non-empty folder with that name exists, choose another name.

## 3. Workspace

![Selected button in the editor](../images/studio-en-light.png)

Explorer and pages on the left, canvas in the middle, Inspector on the right. `0.1.0-dev` screenshot with the local path hidden.

```text
┌──────────────────── Menu ────────────────────┐
│ Pages and  │ Canvas: future │ Inspector:    │
│ components │ launcher UI   │ item properties│
│ Layers     │               │                │
├────────────┴───────────────┴────────────────┤
│ Problems, save status, zoom                 │
└─────────────────────────────────────────────┘
```

The canvas is where you design the launcher screen. A component is a button, label or other object on it. The Inspector contains the selected object's properties.

## 4. Create a button

1. Open **Components** on the left and double-click **Button**.
2. Select the button. In Inspector, enter `Play` in Text.
3. Under Layout set X = 100, Y = 100, width 240 and height 48. Press Tab after each entry.
4. Under Appearance set the background to `#FFD43B` and the text color to `#151515` in text settings.
5. Drag the button, then press Ctrl+Z to undo the move.
6. Press Ctrl+S. Reopen using **Open project**, selecting the MyLauncher folder containing `vostok.project.json`. Check its text, color and position.

The button is saved in the layout. Launching the game from it is currently unavailable. Next, [connect pages](practice.md).
