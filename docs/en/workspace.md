# Workspace

Project author: chel38. Version 0.1.0-dev, development build. [Русский](../ru/workspace.md) | [Contents](README.md)

Studio has its own title bar: its buttons minimize, maximize and restore, enter full screen and close the window. Drag the free title-bar area to move the window, use edges and corners to resize, and double-click the title bar to maximize. `F11` toggles Studio full screen and `Esc` exits it. Maximized mode leaves room for the taskbar; Studio asks before closing with unsaved changes. The generated launcher's window is configured separately.

![Studio custom frame](../images/studio-frame-en.png)

On startup Studio checks for two local libraries and built-in RU/EN help; the screen shows the component and the fraction of checks completed. An error identifies a missing component. The checks do not use the network or verify authenticity or updates.

![Studio local component checks](../images/startup-check-en.png)

![Editor](../images/studio-en-light.png)

| Area | Purpose | Example |
|---|---|---|
| Top menu | Projects, editing, tools | File → Save |
| Left rail | Switch sections | Open layers |
| Page list | Launcher screens | Add Settings |
| Canvas | Future window | Drag a button |
| Inspector | Selected element properties | Change width |
| Bottom panel | Code and messages | Check C# errors |

## Project and pages

1. Create a project and save with Ctrl+S.
2. Add a page from the page list or Project menu.
3. Select and style a page. Duplicating creates another page; verify its links.
4. Before deleting, check which buttons lead to it. Deleting is not the same as hiding.
5. Open layers. The eye hides an object; the lock prevents moving it. Hidden layers are not deleted.

Ctrl+Z undoes adding, duplicating, deleting and reordering pages, and Ctrl+Y repeats the action. These operations share a history with element edits. A restored page retains its identifiers and contents. A new edit clears the previous redo branch.

## Settings

![Studio settings](../images/settings-en.png)

Light and dark themes change the editor, not the finished launcher. Accent button text is selected for contrast, and keyboard focus in shared controls has an outline. The accent highlights editor controls. Autosave waits about 1.5 seconds after edits to an already saved project. The grid helps place elements; snapping to the grid and objects helps align them. Reset the layout if panels are lost. Reset all affects a wider set of settings.

**Visual effects** enable a translucent gradient backing and soft shadow on the sidebar. The choice persists after restart; Windows high contrast and unavailable hardware WPF rendering automatically use an opaque fallback. The backing does not blur content behind the window.

**Reduce motion** disables short transitions for scenes, panels, tabs, the drop-down list and status line and persists after restart. Disabling visual effects or Windows animations also disables transitions; input is not delayed.

![Dark theme with effects](../images/material-dark-en.png)

![Light theme without effects](../images/material-light-off-en.png)

The document tab and selection list show a keyboard-focus outline. If a color in the appearance dialog is invalid, Studio displays an error and disables Apply and Export until it is corrected.

![Appearance error in dark theme](../images/controls-invalid-dark-en.png)

![Pressed button in light theme](../images/controls-pressed-light-en.png)

Studio buttons use subtle 4 DIP rounding; the created launcher’s components keep the styling specified in the project.

![Pressed Studio button](../images/buttons-4dip-light-en.png)

![Keyboard shortcuts](../images/keyboard-shortcuts.png)

Shortcuts can be changed. Enter a preferred combination, apply it and check for conflicts. Restore defaults to reset combinations.

## History and comments

![Project history](../images/history-preview.png)

Check the date and layout before restoring. Save a copy keeps the current state separately. A comment is a note on the canvas, not necessarily text shown to players. Add a note, open its marker, mark it resolved or delete it.

## Help

![Studio help in dark theme](../images/guide-scene-dark-en.png)

![Studio help in light theme](../images/guide-scene-light-en.png)

Open the guide from Help. Enter a search term and select Find next or Find previous. Tabs contain basic formatting, source text and practical exercises. The full Wiki is on GitHub.

Development theme verification screenshots: ![Dark theme](../images/studio-theme-dark-en.png) ![Light theme](../images/studio-theme-light-en.png)
