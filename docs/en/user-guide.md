# Vostok Studio user guide

Project author: chel38. [All Wiki chapters](https://github.com/chel38/vostok-studio/blob/main/docs/en/README.md).

Guide source version: 0.1.0-dev. Verified pre-release: [Preview 9](https://github.com/chel38/vostok-studio/releases/tag/v0.1.0-preview.9), 00.01.94c6df968bb9.0250. Stable release is not yet ready. [Installation](installation.md).

[Русский](../ru/user-guide.md)

Start with an empty project or a built-in template.


## 1. Workspace

Right-click the canvas, a component, layer, project, page, tab or text field for its context menu. Existing commands apply to the selected object, and unavailable actions are disabled. On a keyboard-focusable object use Shift+F10 or the menu key, arrow keys and Esc. Right-clicking an item within a multi-selection preserves that selection. The applicable edge/center alignment, equal distribution and group commands appear for multiple items; a single item offers visibility, lock and style copy/paste. Style transfer preserves text, name, identity and action. Layer order and duplication use the same menu.

Studio's main window has its own title bar: its buttons minimize, maximize and restore, and close the window. Full screen is available from the View menu. Drag the free title-bar area to move the window, or drag an edge or corner to resize it; double-click the title bar to maximize or restore. `F11` toggles Studio full screen and `Esc` exits it. A maximized window leaves room for the taskbar; full screen occupies the monitor. Studio asks what to do before closing with unsaved changes. These controls affect Studio itself, not the generated launcher's window.

At startup Studio shows the component being checked and the fraction of completed local checks: the presence of the Core and ProjectSystem libraries and built-in RU/EN help. A missing component produces an error. This is not an authenticity or update check and requires no network; updates belong to a separate development stage. Supported Windows taskbars also show this progress.

File downloads show actual bytes received; the indicator remains indeterminate if the total size is unknown. Use Cancel to request cancellation. Launcher builds show completed stages, the current status and errors, rather than an estimated percentage of elapsed work; supported Windows taskbars also show operation progress.

![Studio start screen, Russian interface](../images/studio-start-ru.png)

![Studio editor layout, Russian interface](../images/studio-ru-dark.png)

Development build 0.1.0-dev. Pages and layers are on the left, canvas in the center, Inspector on the right. The + button beside the tabs creates and opens a page; creation supports undo and redo.

![SA-MP server profile](../images/server-profile-en.png)

Actual English-language development build. Further screenshots and full tutorials are available on GitHub; built-in help renders a limited set of images and basic formatting.

## Project templates

In **File → New project**, choose a blank canvas, one of eight built-in layouts or a saved custom template. The built-in layouts contain 14 pages.

| Layout | Pages | What to try |
| --- | ---: | --- |
| Mountain Pass | 1 | Edit the call sign on the glass panel and press Play |
| Red Lighthouse | 1 | Browse five entries and open an article |
| Shift | 1 | Choose a racing mode and toggle sound |
| Thornbloom | 1 | Select a chapter from three illustrations |
| Kvartal RP | 1 | Change language and volume, then save or reset session settings |
| Barrio RP · SA-MP | 3 | Find a server, mark it as a favorite, enter a nickname and review the connection screen |
| Volga · CRMP | 3 | Select components, start a download, cancel it and retry through verification |
| Sunset Coast | 3 | Select a mode, switch profiles and review the launch summary |

**The demo runs locally.** Server details, player counts, file checks and game launch are simulated. The layouts do not contact servers, download files or start games. Selections made in the demo last until the window closes.

To customize a button, select its layer and assign an action or edit its Blueprint handler. The three multi-page layouts already link to their destination pages. Replace sample data with your own, save the project and check both Preview and the exported EXE. Titles and illustrations are part of the artwork. When you edit a button caption, Studio draws the new text in the selected font.

To reuse a layout, choose **Project → Save project as template…**. Use template export and import for sharing and Update custom template pages to replace pages. Projects saved from the previous catalog still open.

### Exchange templates and insert variables

Choose **Project → Template text editor…**, select a template, page and item, edit its text and confirm. To change geometry, create a project from a template, edit the layout and update its template pages. Export supports JSON and ZIP; ZIP holds a single template file up to 64 MiB. Import adds a new local template. Use `{{ProjectName}}`, `{{TemplateName}}`, `{{PageName}}` in template text, then confirm substitution when creating a project.
New layouts use smooth button states, page fade and timelines on applicable illustrations. Adjust effects in the inspector. When Windows animations are off, effects complete immediately. [Example and screenshots](template-first.md#animation-in-new-layouts).

## Add components

1. Open **Components** from the left rail.
2. Search by name or use the list: `Text`, `Heading`, `Button`, `Rectangle`, `Ellipse`, `Panel`, `Input field`, `Progress bar`.
3. Add a component by dragging its row onto the canvas (the future item is centred on the drop point and snaps to the grid if enabled), by double-clicking the row (adds at page centre), or with the **Components** menu.

New items are selected immediately. Rename them and edit their text in the Inspector.

## Select, move, resize and rotate

- Click an element on the canvas or in **Layers** to select it. Hold `Ctrl` or `Shift` for multiple selection. **Edit → Select all** (`Ctrl+A` outside text fields) selects every item on the page; **Edit → Clear selection** (`Esc` when not moving/resizing) clears the selection. Selection changes are not undo steps. The canvas toolbar shows the selected count. A multi-selection can be moved, aligned and distributed; resize handles appear only for a single unlocked element.
- Drag selected items to move them. Edit → Cut/Copy/Paste/Duplicate/Delete operates on the selection; pasted/duplicated copies are offset by 16 design units.
- Drag one of the eight yellow handles to resize. Minimum size is 8×8. Deltas for rotated items are converted into the item's local axes.
- Edit **Rotation, °** in the Inspector to rotate around the element centre.
- While moving, items snap to the grid, page and neighbour edges/centres and show dashed yellow guides. Configure **Show grid**, **Snap to grid**, **Snap to objects** and grid step (2–256) under **Settings → Canvas**.
- In **Layers**, the lock button prevents moves and property edits; the eye button hides an element while keeping it in the layer list. A locked item can still be selected and unlocked: it shows the normal cursor, has no resize handles, and dragging it does not move the selection. In a mixed selection, arrow keys move only unlocked items. Use **Edit → Layer order** (Bring forward / Send backward / Bring to front / Send to back) to change paint order: later list items paint above earlier ones, locked items are not moved, a multi-selection moves together, and each change is one undo step. With focus outside text boxes/lists/combos, arrow keys nudge unlocked items by 1 px (Shift+arrow: 10 px), clamped to the page; each press is a separate undo step.
- **Hover highlight**: canvas settings let you enable or disable it and set its `#RRGGBB` color and thickness from 0.5 to 6. Selection remains outlined when hover highlighting is off. These settings apply only to Studio and are not included in the launcher.
- **Text on the canvas**: double-click a text component or select it and press F2. Enter saves, Esc cancels and Ctrl+Enter inserts a line; an unfinished edit is cancelled when focus leaves. If the component has a binding, the fallback text changes and the binding remains intact.
- **Page size**: clear the selection and drag the right, bottom or bottom-right page handle. Width and height are shown while dragging; enabled grid and object snapping apply. Esc cancels the drag, and a completed resize is one undo step.
- **Layer search**: enter part of a name in the field above **Layers**. Search filters only the list; it does not hide canvas components or clear selection. Clear the field to see all layers again.

### Canvas comments

Click the speech bubble beside the zoom controls and choose a point on the page. Escape cancels placement. Enter up to 2,000 characters and click **Save**. Each page holds up to 500 comments.

Click a numbered pin to edit, toggle **Resolved** or delete. Click the count beside the bubble to access overlapping pins or hide the markers. Changes support undo and redo. Pins keep their relative positions when the page is resized. Comment text is stored in the page file and visible to anyone who receives the project.

## Inspector

Select a button and set **On click** to the next, previous, first, last or home page. Next and previous wrap around at the ends. Home uses the project default. **Back in preview** returns to the last page left using a button. The preview remembers up to 100 transitions until the project is closed or reloaded. Switching tabs does not add a transition. Click **Test navigation** or Alt-click the canvas button to open the destination in Studio. A normal click selects the button. With a single button selected on the canvas, press Alt+Enter to preview its action. Choose **No action** to remove navigation. Setting changes support undo and redo. Page navigation can also be tested after building the launcher.



Inspector detail, Russian interface, `0.1.0-dev`.


Under Appearance, click **Copy style** on one component, select another component in this project and click **Paste style**. This transfers fill, opacity, border and corner radius. Typography transfers between text-bearing components. Content, position and actions stay unchanged. Ctrl+Z reverses the paste in one step.

Select a component and click **Choose image** under Appearance. Source files up to 16 MiB and 4096 pixels per side are supported; the stored copy is optimized to 1024 pixels. See [appearance](appearance.md) for supported formats and limitations. Studio saves the pixels in the page. Under **Image sizing**, choose **Cover (crop edges)** (default), **Fit entire image** to preserve proportions without cropping, or **Stretch** to fill both dimensions independently. The source file can be moved after saving. Choose another image to replace it or click **Remove image** to restore the previous fill. Both support undo and redo. Paste and duplicate are disabled when copies would exceed the page budget of 4,194,304 pixels. Embedded images increase the size of projects, copies and history.

To reuse an image on other pages, select a component with a PNG and open **Project images**. Enter a name, click **Add fill**, then **Done**. Select another component, open the library, select a row and click **Apply**. Ctrl+Z undoes application on the page. Use ↑ and ↓ to reorder the selected entry, then click **Done**. Renaming or deleting an entry preserves placed copies. **Cancel** discards dialog edits. Save the project with Ctrl+S.

The library stores up to 128 entries totaling 4,194,304 pixels. Names are unique ignoring case and limited to 48 characters. Library entries are stored separately from placed copies.

Click the palette icon beside a page background, fill, gradient end, text or border color. In **Project colors**, enter a name and a color and click **Add**. Each project holds up to 128 swatches with unique case-insensitive names of up to 48 characters.

Select a row, edit the fields and click **Update** to rename or recolor it. **Done** accepts palette changes. **Apply** also copies the selected value to the inspector. **Cancel** discards the dialog changes. Save the project with Ctrl+S. Ctrl+Z undoes color application on the page. Palette edits are separate and leave existing designs intact.

Open **Page colors**, select a swatch, enter a new color and click **Replace color**. Counts include the page background, fills, active gradient ends, text colors and nonzero borders. Hidden layers are included and locked layers are skipped. Equivalent shorthand and full color codes share one row. Ctrl+Z undoes the entire replacement in one step.

The Inspector shows the active page name, background, width, height and multiline **Page notes**. Notes are plain text up to 2000 characters, saved with the page. Select a layer to edit its name, content, position, dimensions, rotation, opacity, background, corners and border. Choose a direction under **Fill** for a two-color gradient. **Background** sets the start color. **End color** sets the other stop. Switching to **Solid** retains the end color. Text and Heading now display any previously configured background, border and corner radius.

For Text, Heading, Button and Input, open **Typography** to set font family, colour, size, weight, italic and underline. Long text can wrap or end with an ellipsis. Text and Heading wrap by default. Button and Input use an ellipsis. Windows may substitute missing fonts. Alignment positions lines horizontally. Position moves text vertically inside the component. To restore the original style choose Default for font family, long text, weight and alignment and Center for position. Headings are bold and button labels are semibold and centered by default. Ctrl+Z undoes one change. Use an updated Studio to open projects with new style overrides.

Values commit on `Tab` or when focus leaves the field. Colours accept `Transparent`, `#RGB`, `#RRGGBB`, `#AARRGGBB`. Invalid input highlights the field red and is not saved. Locked items disable fields and show a hint. The remaining future property groups are not present until implemented.

## Pages and tabs

Open **Pages** on the left. `+` adds `Page N`; rename it in the Inspector. **Project → Duplicate page** inserts a copy right after the active page with a `copy` suffix and fresh page/item identities, preserving all element positions and styles; repeated copies get numbers. Arrow buttons reorder the selected page; the bin deletes it after confirmation. The last page cannot be deleted. Clicking a page in Explorer, Pages, or its tab activates it. The tab close button closes only the tab; the page can be opened again. The project remembers page order on save; unsaved pages show a yellow dot.

## Undo, redo and save

- **Undo** `Ctrl+Z`; **Redo** `Ctrl+Y`. Project-wide history keeps up to 200 entries, including adding, duplicating, deleting and reordering pages and edits within pages. Undo and redo restore page order, identifiers and the active page. A new edit after undo clears the redo branch. Reopening the project starts a fresh history. A completed pointer move or resize is one history entry; `Esc` during a move/resize cancels it.
- **Save** `Ctrl+S`. Page files are written atomically, the manifest last. The status bar shows Saved and the time.
- **Save a copy as…** File → Save a copy as… Choose a new empty folder (the current folder, a child of it, a non-empty folder or a file is rejected). The current state is written to the copy with the same project/page ids; Studio switches to that folder and adds it to recent projects. The original folder is not changed. No history entry is created in the new folder, the project name/id are unchanged, and there is no undo. Subsequent edits are saved in the copy. Copy external resources separately if needed in the new project.
- If a page is edited during a save, the newer edit remains marked as unsaved. Save again or wait for auto-save. Closing waits for pending writes.
- **Open project** `Ctrl+O`, then choose a folder containing `vostok.project.json`. Recent projects appear on the start screen; missing folders are disabled. Each recent entry has a small ✕ button to remove it from the list, and the Recent header has **Clear** (no confirmation). Both change only the recent list/settings and never delete project files; saving the settings is automatic.
- Closing a project or the app with unsaved changes asks Save / Don't save / Cancel. Auto-save can be enabled under Settings (off by default): after a 1.5 s pause changes are written to the project. In addition, Studio writes one local recovery snapshot 0.5 s after an edit; the next time the project is opened after a crash it asks whether to restore unsaved changes. Saving, declining recovery or a normal clean close removes the snapshot. Before each project save, Studio appends the previously saved state to a local project history (10 snapshots per project by default). **Project → Project history…** allows selecting and restoring a snapshot; unsaved current changes first get the usual Save / Don't save / Cancel prompt. Restored data is marked unsaved. Review changes before restoring. Page markers indicate additions (+), removals (−) and edits (~). **Save a copy…** writes the selected manifest and pages to an empty folder while keeping the open project untouched. External files are excluded. Settings offers limits of 1, 5, 10, 20, 50 or 100 snapshots. The next save prunes older snapshots beyond the limit. Cancel or close the recovery dialog to leave the snapshot intact and stop opening the project. Saving a restored draft puts the previous disk version in history subject to the selected limit.

## Launcher window and fullscreen

Choose **Tools → Launcher window** to set the window size and frame. **Start fullscreen** opens the saved Preview and exported EXE on the entire current monitor. In either application, `F11` switches between windowed and fullscreen modes and `Esc` returns to windowed mode. Exiting fullscreen restores the previous position, size, frame and maximized state. Content follows the selected Fit or Shrink only scaling policy. Save the project before previewing or exporting.

The Studio code editor follows the workspace light or dark theme; changing themes does not alter source files.

## Blueprint

Open a saved project and choose **Tools → Blueprint…**. Find and add a node, then connect compatible ports; right-click a port to disconnect it. **Save** applies the graph to the open project; save the project afterwards. **File → Blueprint preview…** previews the saved graph: F5 resumes execution and closing the preview opens the trace. Preview does not compile user C# or grant external effects. Full acceptance of every node and physical device is pending.

## Settings, themes, language

**Visual effects** in Settings enable a translucent gradient on the sidebar and a soft shadow. Turn them off for an opaque panel; the choice persists after restart. Windows high contrast or unavailable hardware rendering automatically uses the opaque fallback. This is layered WPF styling; it does not blur content behind the window.

**Reduce motion** disables short transitions for scenes, panels, tabs, the drop-down list and status line; the choice persists. Transitions are also disabled when visual effects or Windows animations are off. Input is not delayed.

Keyboard focus is outlined on the current document tab and selection list. In the appearance form, an invalid color shows an error message and disables Apply and Export until corrected.

Accent button text is chosen for contrast, and keyboard focus in shared controls has a visible outline.

Under **Settings** switch **Dark/Light** theme and **Русский/English** interface language immediately. **Accent color** offers five fixed presets (Gold, Blue, Green, Orange, Violet), applied immediately to selections/buttons/active elements and saved locally. Hover over a swatch for its name. The selected color code appears below the swatches. For a custom color open **Settings → Appearance**. Use RGB sliders or enter #RRGGBB. Pick a font and an optional canvas surround color. Clear the background field to use the default. **Apply** saves the theme for this layout. **Import** previews a theme and **Export** writes the displayed values to `*.vostok-theme.json`. Cancel keeps the current appearance. The project page color stays unchanged. The **"Auto-save changes after 1.5 s"** checkbox enables periodic writes of the changed project (off by default). Grid/snap changes apply to all open pages. The **Last server** field stores one `host:port` (default `127.0.0.1:7777`, up to 300 chars) used to prefill the SA-MP server query; it is not used to launch the game and stores no nickname or password. Reset layout restores panel defaults. Changing theme/language does not rewrite project files.


The code editor follows Studio language and theme. The right-click menu has its own readable background. Changing the language preserves unsaved text; C# syntax stays unchanged.

![Code editor context menu in English](../images/editor-context-menu-light-en.png)

## Rulers and guides

The top and left rulers show canvas units. Ticks follow view zoom and scroll; zero stays at the page boundary. Hold the middle mouse button and drag to pan the view without moving its elements.

| Action | How |
|---|---|
| Horizontal guide | Drag with the left mouse button from the top ruler onto the page. |
| Vertical guide | Drag from the left ruler onto the page. |
| Move a guide | Drag its dashed line. The X or Y coordinate is shown while dragging. |
| Remove one | Right-click the line → Remove guide, or drag outside the page. |
| Remove all | Right-click a ruler → Clear all guides. |
| Snap | Enable object snapping; nearby edges or centers of moved objects snap to a guide. |

Esc cancels an unfinished drag. Ctrl+Z and Ctrl+Y undo and redo additions, moves and removals. Guides are stored in the project but are not rendered in Preview or the built launcher. Shrinking a page hides out-of-bounds guides; expanding reveals them again.

![Canvas rulers and guides](../images/canvas-guides-en-dark.png)

### Smart spacing

The Spacing control above the canvas shows gaps from selected bounds to the nearest visible neighbor along each axis. If no suitable neighbor exists, it shows the gap to the page edge. Values account for rotated bounds, update during movement and zoom and represent design units rather than physical screen pixels. In the screenshot the buttons are 70 px apart. The option is independent of the grid and persists between launches; measurements do not appear in the built launcher.

![Smart gap between two components](../images/canvas-spacing-en-dark.png)

Use current Studio when opening projects with new guides and settings.

## Layer groups

Ctrl-click or Shift-click multiple unlocked items on the canvas and choose **Edit → Group**. Add another item and group again to nest. Layers shows a tree: Group 1 contains nested Group 1.2 and individual layers. Use the arrow to expand or collapse a group. Search expands the path to a matching layer and restores the previous expansion when cleared. Numbers follow layer order.

![Nested layer groups](../images/layer-tree-en-dark.png)

Selecting a member selects the outer group. Move, align and lock operate on the entire outer group. The eye on a group row hides or shows only its descendants; the lock affects the entire outer group so its members cannot move independently. Right-click a group for the same actions. Ctrl+Z undoes a change, and Ctrl+Y redoes it. The inspector edits the primary item. **Edit → Ungroup** removes one level. Pasted groups are independent. Update older Studio installations before opening grouped projects.

### Resizing a group

Select a group or multiple unlocked items. Drag a corner of the dashed outline to resize both axes or the middle of an edge for one axis. A rotation other than a multiple of 180° keeps scaling proportional across the selection. Font sizes and border widths stay fixed. A locked member hides the handles.

Escape cancels the drag. Releasing commits one undo step. Saving mid-drag writes the last committed version.

### When the page resizes

Select items and choose horizontal and vertical rules in the inspector. For a bottom-right button choose Right and Bottom, then change the page dimensions.

- Left and Top preserve coordinates.
- Center keeps the offset from the page center.
- Right and Bottom preserve the trailing margin.
- Stretch preserves both margins until the size reaches one unit.
- Scale changes the position and size in proportion to the page.

Each selected unlocked layer receives the rule independently. A dash indicates mixed values. Undo restores the page and its layers in one step per axis. Use an updated Studio to open projects with non-default rules.

### Panel layout

1. Ctrl-click one Panel and one or more non-panel components, or select a flat group containing them. Unlock all members first.
2. In Panel layout choose Row, Column or Grid. Studio groups the selected layers and places the panel behind them.
3. Enter spacing from 0 to 1024 and, for grids, 1 to 64 columns. Press Tab. Spacing applies between cells and along the edges.

Cells follow layer order. Hidden items retain their slots. Unselected items keep their positions even if they overlap the panel. When space is tight the gap shrinks to fit cells of at least one unit.

Resize using the canvas handles. Choose Free to retain the group and current geometry while resuming manual placement. Edit → Ungroup releases the members. Use Ctrl+Z immediately after applying layout to recover the original arrangement.

### Nested panels

Configure an inner panel first, for example a two-column grid. Create a free panel and Ctrl-click the existing grid to add it to the selection. Add other items or configured panels if needed, then choose Row, Column or Grid for the outer panel. Each inner panel takes one cell.

Under Panel layout, select a panel by name and layer number. The dropdown below the radio buttons changes only its layout. Each panel keeps its own spacing and column count. Ungroup the outer level before releasing an inner panel. Its settings survive ungrouping.

The depth limit is 16 including ordinary groups. As space runs out, gaps shrink and the minimum panel size accounts for all inner cells.

Select a panel in the inspector and enable **Clip to panel bounds**. The mask follows panel rotation and rounded corners. Nested content is visible only inside all enabled ancestor masks. Hidden areas do not respond to pointer clicks. Clipping is off by default and leaves layer geometry unchanged.

### Recent projects

Clearing the recent projects list persists across rapid settings edits. Project files stay on disk.

Studio retries a briefly blocked settings replacement. If the file stays locked, the previous settings remain on disk and the status bar reports the error.

## Progress bar

Choose **Components → Progress bar**. Set a value from 0 to 100 and fill color in Inspector. Undo and redo are supported. Launcher scripts can set progress through `ILauncherProgress`. Build and C#.



Actual Russian-language workspace at 72%; the panel containing the local path is cropped out.

## In-app help

**Help → Documentation** opens the Wiki inside Studio. Search all articles above the contents. To search the current article, enter a query in Find in guide and press Enter; F3 and Shift+F3 move between matches. Search switches to Copyable text. Mark completed exercises in Practice tasks; the counter lasts until the window closes. Open online opens the browser manual. The Studio version is in the status bar and About.


Files and servers | Known issues | C# and building

## Ready-made blocks and manual data

Open Components → Ready-made blocks. Choose a card, news, servers, tabs, side menu, dialog layout, table or chart layout; click Add block. This is a group of ordinary elements. Move it as a group, open it to edit individual parts or save it in My components. One undo removes the insertion. The blocks contain no real servers, live metrics or predefined actions.

![News group with independently editable parts](../images/ready-blocks-en.png)

## Lists, tabs, menus, tables and charts

Separate List, Tabs, Menu, Table and Chart components are in the catalog. Set manual data in the Contents inspector. Put one option on each line. Choose the initial option, disable an option and optionally set the page to open on click. Without a target page, only the selection changes. Configure selected background and text colors, row height and spacing. For tables, put column headings on the first line and values on subsequent lines, separated by a vertical bar:

    Server | Players
    East | 120
    North | 85

For charts, enter a label and number on each line:

    Mon | 120
    Tue | 85
    Wed | 214

Use vertical/horizontal bars or a line; set the series color and toggle labels and values. Negative values are drawn relative to zero. This mode uses author-entered data; live data, events and showing/hiding dialogs are separate functions. Assign actions and check in Preview before building.

![List, tabs, menu, table and chart in the test EXE](../images/manual-controls-en.png)

To remove an assigned transition, select the option and click Remove page action. If the target page is deleted, that option is unavailable until corrected.
