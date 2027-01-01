# Workspace

Project author: chel38. Guide source version: 0.1.0-dev. Verified pre-release: [Preview 9](https://github.com/chel38/vostok-studio/releases/tag/v0.1.0-preview.9), 00.01.94c6df968bb9.0250. Stable release is not yet ready. [Русский](../ru/workspace.md) | [Contents](README.md)

Studio has its own title bar: its buttons minimize, maximize and restore, and close the window. Full screen is available from the View menu. Drag the free title-bar area to move the window, use edges and corners to resize, and double-click the title bar to maximize. `F11` toggles Studio full screen and `Esc` exits it. Maximized mode leaves room for the taskbar; Studio asks before closing with unsaved changes. The generated launcher's window is configured separately.

![Studio custom frame](../images/studio-frame-en.png)

On startup Studio checks for two local libraries and built-in RU/EN help; the screen shows the component and the fraction of checks completed. An error identifies a missing component. An installed copy also verifies the file checksums. Network checks run after the window opens, if enabled. See [component checks](installation.md).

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

## Quick actions and panels

The Studio menu is in the title bar; drag its free space to move the window. The toolbar provides Open, Save, Undo and Redo on the left, Design, Code editor and Blueprint in the center, and Preview and Build EXE on the right. Preview and Build retain the normal saved-project requirements; unavailable actions are disabled.

The project panel now shows pages and the current page's layers together. Use + to add a page, search by layer name, or open the full-height layer view from its header icon. The project and selected element names remain visible, with full names and paths in tooltips. When multiple elements are selected, the inspector shows their count. Panel position and scale can still be changed and saved.

![Project and layers together](../images/studio-project-layers-en.png)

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

The Pen button on the canvas is highlighted while drawing is enabled. Press it again to turn drawing off. Checkboxes and switches show the selected value clearly. An outline marks the currently focused input without moving its text. Unavailable actions are dimmed. Sliders can be moved with the mouse or arrow keys. To turn off smooth reactions, enable Reduce motion.

![Selected pen, checkboxes, fields and dropdown](../images/studio-pen-en.png)

**Visual effects** enable translucent panel materials, a soft shadow and real blur of Studio’s decorative background layer. Text, the canvas, code and controls are not blurred; menus and dropdowns remain opaque. The Windows desktop behind the window is not blurred. The setting persists; high contrast and unsupported graphics automatically use the opaque fallback.

**Reduce motion** disables short transitions for scenes, panels, tabs, the drop-down list and status line and persists after restart. Disabling visual effects or Windows animations also disables transitions; input is not delayed.

![Dark theme with effects](../images/material-dark-en.png)

![Light theme without effects](../images/material-light-off-en.png)

The document tab and selection list show a keyboard-focus outline. If a color in the appearance dialog is invalid, Studio displays an error and disables Apply and Export until it is corrected.

![Appearance error in dark theme](../images/controls-invalid-dark-en.png)

![Pressed button in light theme](../images/controls-pressed-light-en.png)

By default Studio buttons and fields use 8 device-independent units of rounding; cards and panels have larger corners. Primary buttons use a gentle gradient derived from the chosen accent and keep readable text. Apply and Cancel stay at the bottom of the appearance dialog while the settings scroll. The created launcher’s components keep the styling specified in the project.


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

The User guide button on the start screen opens the built-in reference. The start screen describes available actions; update settings are in Help. The official pre-release installer is available from [Installation](installation.md).

## Component catalog

Open Components on the left. Available elements are grouped into text, controls, input fields, shapes and lines, images, containers, and data and progress. Expand a group or search using Russian or English names and purposes, such as download. The star adds an element to Favorites. Choose All, Favorites or Recent above the list. Collapsed groups and favorites are saved on this computer rather than in the project. Double-click an element or drag it to the canvas. For an image, choose a file in its image properties.

![Component catalog and favorites](../images/component-palette-en.png)

## My components

1. Select one component or a complete group on the canvas.
2. In My components, choose Save selection as block and enter its name.
3. Select a saved block and click Add to canvas. Edit copies with the usual tools.
4. Select a complete linked instance and choose Update original to propagate values that other copies have not overridden.
5. Create variant saves another appearance of the same parts. Select it and choose Apply variant on a linked instance.
6. Reset local changes restores the selected variant's defaults. Detach from original makes the instance independent.

A .vcomponent file stores the block appearance and variants. Use system fonts or embedded images and remove project-specific data source links before exporting a portable block. Blocks retain supported shapes, images, properties, text and ordinary actions, but not user scripts or Blueprint connections. Configure these separately in the project. Library links are editor-only; a built launcher receives the resolved appearance.

![Reusable blocks and variants](../images/reusable-components-en.png)

## Help

![Studio help in dark theme](../images/guide-scene-dark-en.png)

![Studio help in light theme](../images/guide-scene-light-en.png)

Help → Documentation opens the offline Wiki inside Studio. The sidebar lists all 20 articles in the selected language, including installation, first projects, layout, components, Blueprint, C#, SDK and other tools. Search above the list looks through all articles. Follow internal links and use Back and Forward to return to earlier articles. Tables, code examples and actual screenshots are displayed in each article. A separate button opens the web version if needed.

Theme examples: ![Dark theme](../images/studio-theme-dark-en.png) ![Light theme](../images/studio-theme-light-en.png)

## Grid and multi-page workspace

The grid button opens the grid editor. X and Y steps can differ; choose minor and major lines, dots, colors, thickness, opacity, origin and snap distance. The dialog offers a live sample and named presets. Changing the grid does not move existing objects; snapping applies to future moves and resizing.

![Grid editor](../images/grid-editor-en.png)

Select **All pages** above the canvas. Wheel zoom follows the pointer; middle mouse or Space with the mouse pans. Drag a page header to reposition the frame. Origins are saved to the project, not the launcher. Fit all and Fit selected page change the view; click the minimap to navigate. Rulers show world coordinates and Measure shows horizontal, vertical and direct distances. Nearby pages use the actual editor; at very distant zoom levels, overview frames replace heavy editors. Select objects, a destination page and Copy or Move. Incompatible links block a transfer; undo the operation as one edit.

![Multi-page workspace (Russian UI)](../images/all-pages-workspace.png)

## Basic and advanced settings

The Advanced settings checkbox at the top of the Inspector hides or restores extra tools. Basic mode provides steps to create a page and button, save, preview and build. Existing objects, styles and logic are never removed.

![First launcher guide](../images/beginner-guide-en.png)

## Live preview

Select Live preview on the page strip. One window opens and layout changes arrive after a short delay, without saving or rebuilding an EXE. Refresh preview sends the layout manually; Stop preview closes that window. Network actions, processes and project code are not executed in this mode. Compatible ordinary input values are kept by stable ID; passwords are not transferred. Changes to window settings require stopping and reopening the preview. Standard preview and export remain separate.

![Live preview after a layout change](../images/live-preview-updated.png)


## Project check and preview X-Ray

Choose File → Project and accessibility check. The checker inspects authored pages, missing links and assets, small targets, off-page elements and text readability. Warnings do not stop a build. Select a row and choose Go to item to open the corresponding page and select it. Contrast is sampled at 81 points; glass, gradients and complex masks are approximate.

![Project check](../images/layout-audit-ru.png)

Save the project and choose Preview diagnostics (X-Ray). The actual launcher and a separate diagnostic window open. Search or filter components. See measured DIP bounds, Z-order, opacity, focus, actions, Blueprint links, resource presence, binding status and clipping warnings. Hidden items have no rendered bounds. X-Ray samples the center and 25 grid points using actual hit tests: green hits the selected item, red does not. This is a sample, not proof for every pixel. The outline does not intercept the mouse or change the project.

![Preview X-Ray and measured resources](../images/preview-xray-en.png)

| Metric | Meaning |
|---|---|
| CPU | Share of processor capacity used by the preview process |
| RAM and private memory | Actual process working set and private bytes |
| GC | Managed live memory, lifetime allocated bytes and collection counts |
| Frame interval | Measured WPF frame interval, not a hardware GPU counter |
| Safe failure test | Isolated connector failure, timeout, missing file, invalid response, cancellation and success |

The last 120 samples are retained. Save samples writes a CSV at the chosen path; Reset samples clears the trend. GPU counters are unavailable in this panel. Memory growth alone does not establish a leak. Safe scenarios do not crash Windows, start a game or change project files. The developer tool is absent from ordinary exported launchers.

## Project Time Machine

Version: 0.1.0-dev. Status: local history, branch, comparison and restoration checks passed; final acceptance is pending.

Choose “Project Time Machine” from the project menu. This separate history storage captures pages, settings, used assets and the project's C# source. Identical files are stored once. Repositories, access keys and unrelated files are not copied. Checkpoints never send anything online.

1. Enter a checkpoint name and optional description. Select “Save checkpoint”.
2. Change the launcher and save a second checkpoint. Select the first in the version graph and the second in “Compare against version”. Select “Show changes”.
3. “Side-by-side Preview” opens both saved variants. This is safe preview, not execution of a game or custom C#.
4. Select an earlier checkpoint and “Create branch”. Choose a name and a parent folder. Studio creates a new subfolder; the original project remains unchanged. Select the branch on the left and “Open branch” to switch.

![Version graph, branches and comparison](../images/time-machine-compare-en.png)

### Restore a component

Select a version and “Restore / merge component”. Choose the component. To restore the old object in full, enable the corresponding checkbox. Leave it off to merge fields. Select “Calculate”. If both versions changed the same property, choose “Keep current” or “Take incoming” for that field, then calculate again. Unresolved dependencies, shared resource conflicts or unverified code references block the transfer. Review the result with “Preview”; select “Apply” only after reviewing. Studio creates a backup checkpoint before transferring. Save the project; Undo and Redo remain available in the editor.

![Restoring an individual component](../images/time-machine-restore-en.png)

| Action | Result |
|---|---|
| Archive branch | Remove it from active work; the folder and project files remain. The main and currently open branches cannot be archived. |
| Delete leaf version | Only a checkpoint without descendants or active branch references. Only unused history content is removed. |
| Storage limit | Choose from 512 to 4096 MB. At capacity, a new checkpoint is refused; older versions are not removed automatically. |

This is local history independent from Git or a full PC backup. It does not replace an external backup. History is excluded from compiled launchers.

## Git for launcher projects

Author: chel38. Version 0.1.0-dev. Status: local repository and mocked provider checks. A real user's account requires their access and confirmation.

Git stores a sequence of recorded changes. It does not replace ordinary file saving or require an internet connection. Open “Launcher project Git” from the project menu. Git for Windows must be installed. Studio does not operate Git on its own source code or include build outputs in project commits.

![Project Git: local commit and history](../images/project-git-en.png)

### Starting from scratch

1. Open or create a launcher project and save it.
2. Enter the Git author name and email and choose Initialize. This creates a local `.git` directory and exclusion rules only.
3. Select changed files with Ctrl or Shift. Choose Show diff to inspect differences. Stage a new file first to see its staged diff.
4. Choose Stage, enter a clear message such as `feat: add news page`, and select Commit. Files stay on the PC. Unstage removes a file from the next commit, not from disk.

| Term | Meaning |
|---|---|
| Repository | Project folder with change history |
| Commit | Named, recorded group of changes |
| Branch | Independent sequence of commits |
| Diff | Difference between previous and current file contents |
| Origin | Remote repository address |
| Tag | Label for a specific version |

### Branches and conflicts

Enter a branch name in Latin letters, numbers or hyphens, create it, and select Switch. Studio refuses to replace uncommitted changes. Experiment separately, or use Project Time Machine for a visual local history.

Merge combines the selected branch with the current one and leaves the result for a review and manual commit. If two versions changed the same lines, a file is marked as conflicted. Select a file and Keep ours or Take incoming; confirm the choice. After all conflicts are resolved, commit. Abort merge returns to the pre-merge state and discards conflict-resolution edits after confirmation. The window cannot close while a merge is pending.

### Sending and receiving

Enter the actual HTTPS or SSH address of a repository you own, without credentials in the address. GitHub, GitLab, Bitbucket and compatible servers support common Git commands. Authentication uses Git Credential Manager or SSH if configured. Studio saves no access credentials in the project.

- Fetch updates local information about remote branches.
- Fast-forward pull updates a clean local copy only if its history can advance directly. Diverging histories stop without overwriting local work.
- Push branch requires the remote address and confirmation of who can read the repository. History, including later-deleted files, is checked before pushing. Known secret markers, Studio source, unsupported paths and links are refused. This is a conservative check, not a guarantee of detecting every secret.
- Clone project from Git in the File menu creates a new directory. Its remote must contain a valid launcher project. Existing folders are not replaced.

### Automatic local versions

Choose 0 (off), 1, 5, 10 or 30 minutes. After a successful project save and a pause, Studio commits allowed changes locally. Nearby edits are grouped. An existing manual index or pending merge prevents automatic commit; normal files remain saved. Nothing is pushed automatically. Enable ordinary Studio autosave to save files during editing.

### Publishing a new version

![Release form, test address only, no network publication](../images/project-release-en.png)

Create a tag such as `v1.0.0` or `v1.0.0-beta.1` and push it after reviewing the audience. Build your launcher in Release with an installer or portable ZIP. Choose Prepare release. GitHub and GitLab have a separate form; other services use the Git tag and the provider's release page.

| Field | What to provide |
|---|---|
| Access token | Permission for only the selected repository and release. It is not stored after the window closes. |
| Visibility check | Provider returns actual visibility; a change blocks publication. |
| Export folder | Studio build output. Project ID, version, sizes, SHA-256 and ZIP contents are checked; Studio source is excluded. Windows checks installer signature. |
| Tag | Previously pushed tag; remote commit must equal the reviewed local commit. |
| Notes | Clear changes in Russian and English. |
| Prerelease | GitHub sets its prerelease field; GitLab uses a Preview title, not a fictitious provider flag. |

GitHub creates a draft, uploads verified files, then publishes. GitLab uploads files to the package registry before creating the release record with links. An error may leave a draft or partial package; review the provider before retrying. Do not treat a release as complete until the provider confirms it. Unsigned installers are clearly identified; digital signatures and hashes do not replace application safety checks.

Official references: [GitHub Releases](https://docs.github.com/en/rest/releases/releases), [GitHub release assets](https://docs.github.com/en/rest/releases/assets), [GitLab releases](https://docs.gitlab.com/api/releases/), [GitLab packages](https://docs.gitlab.com/user/packages/generic_packages/).

## Studio appearance

Open Settings and select Appearance. Choose the theme, accent, canvas backdrop and font. Enable or disable visual effects, adjust glass intensity from 0 to 100%, and rounding of the main native Studio controls from 50 to 150% of the default. At 0% glass the background is opaque. Reduce motion removes animated transitions independently of intensity. Use the sample controls to try focus, presses, typing and checking without changing the project.

Apply saves preferences, Cancel keeps the previous ones, and Reset restores the default draft in the dialog before applying. Launcher project settings are unchanged.

![Studio appearance settings](../images/studio-appearance-new-en.png)
