# Workspace

Project author: chel38. Version 0.1.0-dev, development build. [Русский](../ru/workspace.md) | [Contents](README.md)

Studio has its own title bar: its buttons minimize, maximize and restore, and close the window. Full screen is available from the View menu. Drag the free title-bar area to move the window, use edges and corners to resize, and double-click the title bar to maximize. `F11` toggles Studio full screen and `Esc` exits it. Maximized mode leaves room for the taskbar; Studio asks before closing with unsaved changes. The generated launcher's window is configured separately.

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

The + button beside the tabs creates and opens a page; creation supports undo and redo.

Right-click the canvas, a component, layer, project, page, tab or text field for its context menu. Existing commands apply to the selected object, and unavailable actions are disabled. On a keyboard-focusable object use Shift+F10 or the menu key, arrow keys and Esc. Right-clicking an item within a multi-selection preserves that selection.

![Canvas context menu in a development build](../images/studio-context-en.png)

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

**Visual effects** enable translucent panel materials, a soft shadow and real blur of Studio’s decorative background layer. Text, the canvas, code and controls are not blurred; menus and dropdowns remain opaque. The Windows desktop behind the window is not blurred. The setting persists; high contrast and unsupported graphics automatically use the opaque fallback.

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

## Saved workspace layouts

In Settings → Workspace layouts, save the current panel arrangement under a name, apply an earlier one or delete one you no longer need. Up to 20 layouts are supported. For debugging, widen the Inspector; for designing, leave more room for the canvas.

Studio panel scale offers 80%–125% and changes panel content without changing the size or zoom of the launcher being created. Reset layout restores default sizes and 100%; saved layouts are not deleted.

![Example of an applied workspace layout](../images/named-layout-applied.png)


### Moving panels

Open View → Move panel and choose Navigation, Properties or Project checks. Select Left, Right, Top, Bottom or Original position. Panels in the same position share tabs. Drag the divider to resize the group. Reset layout returns to the original arrangement.

To move a panel with the mouse, first dock it using the menu. Drag its tab header towards another edge of the workspace: the highlight shows the new position. Drop it on another tab to change the order. The tab context menu collapses the group, reorders tabs or opens the panel as a floating window. Expand group restores its contents without changing its saved size. Floating panels remember their size and position. If a monitor is disconnected, the window moves to a reachable area.

In View → Panel scale, choose a separate scale for Navigation, Properties or Project checks. Use workspace scale restores the shared setting. The size and zoom of the launcher being created stay unchanged.


### Windows and confirmations

Studio windows share the same frame. The close button closes the current window; resizable windows also support maximize and restore. When closing a modified project, the confirmation offers Save, Discard changes and Cancel. Closing the confirmation does not discard unsaved work. The Windows file and folder pickers retain their system appearance.

When the window becomes smaller, panels keep their own scrolling. Input fields retain readable dimensions; long labels are shortened neatly when space is limited. The canvas zoom does not change.

![Narrow window, dark theme](../images/spacing-narrow-en-dark.png)

![Narrow window, light theme](../images/spacing-narrow-en-light.png)

### Hover hints

Point to a button, field or menu item to read its explanation. When an action is unavailable, the hint explains what to do first. If a label does not fit in the panel, point to it to read the full name.

In Settings, clear **Hover hints** to hide ordinary explanations. Full names of shortened labels remain available. In the code editor this option turns off hover popups; code completion and error checks remain available. The setting is remembered after Studio closes.

![Hover hints switch in Settings](../images/studio-hints-en.png)

The User guide button on the start screen opens the built-in reference. The start screen describes available actions; the installer and automatic updates are not part of the verified release yet.

## Help

![Studio help in dark theme](../images/guide-scene-dark-en.png)

![Studio help in light theme](../images/guide-scene-light-en.png)

Help → Documentation opens the offline Wiki inside Studio. The sidebar lists all 20 articles in the selected language, including installation, first projects, layout, components, Blueprint, C#, SDK and other tools. Search above the list looks through all articles. Follow internal links and use Back and Forward to return to earlier articles. Tables, code examples and actual screenshots are displayed in each article. A separate button opens the web version if needed.

Theme examples: ![Dark theme](../images/studio-theme-dark-en.png) ![Light theme](../images/studio-theme-light-en.png)
