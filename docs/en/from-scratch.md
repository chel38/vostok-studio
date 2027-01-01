# Lesson 3. Launcher from scratch

Project author: chel38.

[Русский](../ru/from-scratch.md) | [Contents](README.md) | [Versions](features.md)

Guide source version: 0.1.0-dev. Verified pre-release: [Preview 9](https://github.com/chel38/vostok-studio/releases/tag/v0.1.0-preview.9), 00.01.94c6df968bb9.0250. Stable release is not yet ready. [Feature status](features.md).

| Page | Components | Action |
| --- | --- | --- |
| Home | Title, background, Play and Settings buttons | Open Servers / Settings |
| Servers | Two static server cards, Back button | Return to Home |
| Settings | Nickname label, input or placeholder text, Home button | Return to Home |

1. Create a blank project named `ThreePageLauncher`. Keep the initial page size.
2. Name its first page Home. Place a title, background and two buttons.
3. Add Servers and Settings via the page panel. Compose cards using panels, labels and buttons. Use demonstration data.
4. Configure button actions in Inspector. Check each direction using Studio.
5. Save, reopen and check object positions and navigation in the saved layout.
6. In the development build with the export feature, follow the [build guide](code-and-build.md). Check EXE launch and page transitions; do not launch a real client until its logic is configured and verified.

![Page transition example](../images/navigation-ru.png)

Actual development layout screenshot in Russian, showing a navigation setting. It does not depict the exact result of this lesson.

Continue with [servers](tools.md), [data sources](data-sources.md) and [user C#](code-and-build.md). Features marked 0.1.0-dev require the matching build.
