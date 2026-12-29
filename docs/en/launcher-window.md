# Launcher size and frame

Project author: chel38. Version 0.1.0-dev, development build. [Русский](../ru/launcher-window.md) | [Contents](README.md)

![Launcher window settings](../images/launcher-settings-en.png)

Open Tools → Launcher window…. Studio's own window size is separate from the launcher.

| Setting | Purpose |
|---|---|
| Width / height | Initial size: 320–7680 wide and 240–4320 high |
| Allow resizing | Let the player resize the window |
| Start fullscreen | Preview and exported EXE open on the entire current monitor |
| Fit | Scale the layout proportionally |
| Shrink only | Reduce layout but do not enlarge beyond original |
| Custom frame | Use launcher styling instead of the standard Windows frame |
| Minimize | Allow minimization |
| Maximize | Allow maximization |
| Close | Allow closing |
| Drag | Allow dragging the window by its designated area |

Example: enter 960×540, allow resizing and save. Open File → Preview saved layout. Increase and decrease window size and check readability. Build and launch the exported application, then repeat. `F11` toggles fullscreen and `Esc` exits it. The previous frame, position, dimensions and maximized state are restored. You can exit even with a fixed size and hidden caption buttons. Physical input and monitor/DPI combinations remain for final verification.
