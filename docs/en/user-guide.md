# Vostok Studio — user guide (technical build)

> Status: early technical build `0.1.0-dev`. There is no public EXE installer yet. This guide covers only features that actually work. The Tools menu opens a single-file code editor for `src/Scripts.cs`, checks an SA-MP folder, queries a server, its player list and rules, extracts archives, verifies file integrity, repairs integrity from a chosen local source folder, and downloads one HTTPS file or a text-list queue. Hybrid editing, broader quick fixes beyond the minimal cases, Live Preview, game launch, download queue, installer build and updates are not connected. See [known issues](../known-issues.en.md) for the complete limitation list.

## 1. Launch and start screen

Start `Vostok.Studio.exe` from the build output (a developer can produce it with `eng/verify.ps1`; users will receive an installer in a later release). The start screen offers **New project**, **Open project** and recent projects.

![Vostok Studio start screen](../images/studio-start-ru.png)

The milestone note on the start screen states the real scope of this build. Settings are stored locally in `%LOCALAPPDATA%\Vostok Studio\settings.json`.

## 2. Create a project

1. Choose **New project** (or `Ctrl+N`).
2. Select the **parent** folder. Studio creates a subfolder named after the project inside it.
3. Enter a name, for example `My launcher`, and choose **OK**. Then choose a template in the picker: **Blank project**, **Launcher starter**, **News and updates**, **Server browser**, **Profile and settings** or **Showcase launcher**. Cancelling the picker aborts creation. Invalid folder characters are replaced; reserved Windows device names receive a `_` prefix.
4. If that project folder already exists and is non-empty, an error is shown. Existing files are never overwritten; choose another name or parent folder.

Except for Showcase launcher, the project starts with one page, `Home`, at 1280×720 with background `#151515`. **Blank project** leaves it empty; **Launcher starter** adds 10 editable items (panel, heading, Play button, nickname input, status, content/news panel, heading, text, updates button); **News and updates** adds 7 editable items (heading, intro, news card, headings, text, Read more button); **Server browser** adds 13 items (heading, intro, search input, Refresh button, two server cards with heading/details/Connect button, footer hint); **Profile and settings** adds 10 items (heading, intro, card panel, nickname/language labels+inputs, Save profile/Cancel buttons, footer). **Showcase launcher** is the only multi-page starter: it creates Home (10 items: hero and news panels), Features (14: four feature cards) and About (9: a Try-it-yourself checklist and footer), 33 editable items in total, each page with a short page note. Its buttons are visual placeholders with no actions, like the other templates. Template placeholder text is English and ordinary elements can be edited or deleted. **Project → Save project as template…** saves the current pages, notes and items as a local custom template that also appears in this picker; **Project → Delete a custom template…** removes one after confirmation; **Project → Rename a custom template…** changes its name without changing its pages or notes. **Project → Rename project…** changes only the manifest display name (trimmed, non-empty, at most 128 characters, no control characters); the folder and ids stay unchanged, the recent-list name still follows the folder, and you must save to persist the new name. Local template files live under `%LOCALAPPDATA%\Vostok Studio\templates`. **Project → Export a custom template…** saves a chosen template to a `*.vostok-template.json` file; **Project → Import template from file…** validates a template file and adds it as a new local template (same pages/notes/items, new local id). ZIP/sharing bundles and a template editor are not available; these dialogs were not manually checked. On disk:

```text
My launcher/
  vostok.project.json
  project/pages/page-<12hex>.json
```

Page and item ids are stable and independent of display names.

## 3. Workspace

- **Top strip**: custom title bar with minimise/maximise/close and menus `File`, `Edit`, `View`, `Project`, `Components`, `Tools`, `Help`.
- **Left rail**: Explorer, Components, Pages, Layers, Settings. Sections that are not implemented are not shown.
- **Centre**: open-page tabs and the visual canvas, with `−`, percentage, `+` zoom buttons. Zoom also responds to `Ctrl` + mouse wheel within 10–400 %. New keyboard shortcuts `Ctrl+=` (zoom in), `Ctrl+-` (zoom out) and `Ctrl+0` (reset to 100%) are registered in the window and shown in the View menu; their bindings are smoke-checked but the keys were not pressed manually/automatically.
- **Right**: Inspector.
- **Bottom**: Problems (N) and the status bar (project, active page, saved state, errors, zoom, mode, build version, message).

![Editor with a sample composition](../images/studio-ru-dark.png)

Drag the dividers to resize the left, right or bottom panel. Toggle visibility under **View**. **View → Reset panel layout** restores defaults. Panel sizes/visibility, theme, language and grid settings persist between runs.

## 4. Add components

1. Open **Components** from the left rail.
2. Search by name or use the list: `Text`, `Heading`, `Button`, `Rectangle`, `Ellipse`, `Panel`, `Input field`.
3. Add a component by dragging its row onto the canvas (the future item is centred on the drop point and snaps to the grid if enabled), by double-clicking the row (adds at page centre), or with the **Components** menu.

New items are selected immediately. Rename them and edit their text in the Inspector.

## 5. Select, move, resize and rotate

- Click an element on the canvas or in **Layers** to select it. Hold `Ctrl` or `Shift` for multiple selection. **Edit → Select all** (`Ctrl+A` outside text fields) selects every item on the page; **Edit → Clear selection** (`Esc` when not moving/resizing) clears the selection. Selection changes are not undo steps. The canvas toolbar shows the selected count. A multi-selection can be moved, aligned and distributed; resize handles appear only for a single unlocked element. The new commands are smoke-invoked; the keyboard shortcuts were not manually checked.
- Drag selected items to move them. Edit → Cut/Copy/Paste/Duplicate/Delete operates on the selection; pasted/duplicated copies are offset by 16 design units.
- Drag one of the eight yellow handles to resize. Minimum size is 8×8. Deltas for rotated items are converted into the item's local axes.
- Edit **Rotation, °** in the Inspector to rotate around the element centre.
- While moving, items snap to the grid, page and neighbour edges/centres and show dashed yellow guides. Configure **Show grid**, **Snap to grid**, **Snap to objects** and grid step (2–256) under **Settings → Canvas**.
- In **Layers**, the lock button prevents moves/property edits; the eye button hides an element on the canvas while keeping it in the layer list. Unlock before editing. Use **Edit → Layer order** (Bring forward / Send backward / Bring to front / Send to back) to change paint order: later list items paint above earlier ones, locked items are not moved, a multi-selection moves together, and each change is one undo step. The commands are also not manually clicked through; their bindings and movement helper are automated. With an element selected and focus outside text boxes/lists/combos, arrow keys nudge the unlocked selection by 1 px (Shift+arrow: 10 px), clamped to the page; each press is a separate undo step. Keyboard nudging was not manually/automatically exercised; the movement helper is unit-tested.

## 6. Inspector

The Inspector always shows active page properties: name, background, width, height and a multiline **Page notes** field (plain text, up to 2000 characters; committed on focus loss and one undo step; saved with the page). Page notes are not canvas comments or rich text. With a selected element it adds name, multiline text; X, Y, width, height, rotation, opacity (0–1); background, text colour, font size, corner radius; **Italic** and **Underline** checkboxes for the four text-bearing components (Text, Heading, Button, Input field; both participate in normal undo); border colour/thickness. The checkboxes were not manually clicked and italic/underline rendering is not pixel-asserted; the property JSON round-trips are tested.

Values commit on `Tab` or when focus leaves the field. Colours accept `Transparent`, `#RGB`, `#RRGGBB`, `#AARRGGBB`. Invalid input highlights the field red and is not saved. Locked items disable fields and show a hint. The remaining future property groups are not present until implemented.

## 7. Pages and tabs

Open **Pages** on the left. `+` adds `Page N`; rename it in the Inspector. **Project → Duplicate page** inserts a copy right after the active page with a `copy` suffix and fresh page/item identities, preserving all element positions and styles; repeated copies get numbers. Arrow buttons reorder the selected page; the bin deletes it after confirmation. The last page cannot be deleted. Clicking a page in Explorer, Pages, or its tab activates it. The tab close button closes only the tab; the page can be opened again. The project remembers page order on save; unsaved pages show a yellow dot.

## 8. Undo, redo and save

- **Undo** `Ctrl+Z`; **Redo** `Ctrl+Y`; the history keeps up to 200 entries. A completed pointer move or resize is one history entry; `Esc` during a move/resize cancels it.
- **Save** `Ctrl+S`. Page files are written atomically, the manifest last. The status bar shows Saved and the time.
- **Save a copy as…** File → Save a copy as… Choose a new empty folder (the current folder, a child of it, a non-empty folder or a file is rejected). The current state is written to the copy with the same project/page ids; Studio switches to that folder and adds it to recent projects. The original folder is not changed. No history entry is created in the new folder, the project name/id are unchanged, and there is no undo. The dialog was not manually checked.
- **Open project** `Ctrl+O`, then choose a folder containing `vostok.project.json`. Recent projects appear on the start screen; missing folders are disabled. Each recent entry has a small ✕ button to remove it from the list, and the Recent header has **Clear** (no confirmation). Both change only the recent list/settings and never delete project files; saving the settings is automatic.
- Closing a project or the app with unsaved changes asks Save / Don't save / Cancel. Auto-save can be enabled under Settings (off by default): after a 1.5 s pause changes are written to the project. In addition, Studio writes one local recovery snapshot 0.5 s after an edit; the next time the project is opened after a crash it asks whether to restore unsaved changes. Saving, declining recovery or a normal clean close removes the snapshot. Before each project save, Studio appends the previously saved state to a local project history (up to 10 snapshots per project). **Project → Project history…** lets you pick a snapshot and restore it; unsaved current changes first get the usual Save / Don't save / Cancel prompt. Restored data is marked unsaved. Automatic backups and history branching are still not implemented.

## 9. Settings, themes, language

Under **Settings** switch **Dark/Light** theme and **Русский/English** interface language immediately. **Accent color** offers five fixed presets (Gold, Blue, Green, Orange, Violet), applied immediately to selections/buttons/active elements and saved locally; it is not an arbitrary color picker. The **"Auto-save changes after 1.5 s"** checkbox enables periodic writes of the changed project (off by default). Grid/snap changes apply to all open pages. The **Last server** field stores one `host:port` (default `127.0.0.1:7777`, up to 300 chars) used to prefill the SA-MP server query; it is not used to launch the game and stores no nickname or password. Reset layout restores panel defaults. Changing theme/language does not rewrite project files.

The main window remembers its width, height and maximized state on close and restores them at startup (no position or monitor recovery; a saved size may exceed a smaller screen). **Reset settings…** asks for confirmation and restores the defaults listed above: Dark theme, Gold accent, Russian language, grid/snap on, Auto-save off, grid 8, default panel sizes/visibility and default Last server. Recent projects, project files and any open project are untouched. Reset cannot be undone; the dialog was not manually clicked. **Help → User guide in app…** opens an embedded offline copy of this guide for the current UI language as readable plain text (unformatted Markdown). Above the text, enter a query in **Find in guide** and press Enter or **Find next**; **Find previous** and F3 / Shift+F3 move next or back. Search is case-insensitive, wraps once in either direction, selects and scrolls to the match and reports its match count (or “not found”); empty input asks for text. No regex or whole-word option; formatting, images and links remain available only in the browser copy. **Open online** opens the public version in a browser. The search widgets were not manually clicked; its Core helper has unit tests. **Help → About** shows the current version and scope. **Documentation** opens this guide in the default browser. The development build shows `0.1.0-dev`; in an extracted candidate archive with `build-manifest.json` beside the EXE, About shows the version computed from that manifest; a candidate produced by the build script also carries the planned numeric `FileVersion`/`AssemblyVersion` and assembly version metadata. These values are unsigned.

## 10. Tools menu

Most commands work without an open project; the code editor requires an open project.

1. **Code editor…** Open a project and choose this Tools command. A separate Monaco window opens `src/Scripts.cs`; if the file does not exist yet, a small starter template is created. The companion **Code editor: open file…** item lets you choose another existing `.cs` file inside the project's `src` folder and opens it in its own separate window; files outside `src` or non-`.cs` files are rejected. Each window still analyzes only its own file; there are no tabs or cross-file rename/references. This new picker was not manually clicked through; path validation is unit-tested. This is user code and the visual editor does not overwrite it. After editing, Roslyn shows errors/warnings as squiggles and in the list at the bottom; double-clicking a row moves the caret there. **Analyze** runs the check immediately; **Save** or `Ctrl+S` atomically writes the file; closing with changes asks whether to save. The editor does not compile or execute code. Basic Roslyn providers are also connected: after a dot or with `Ctrl+Space` Monaco lists available symbols and type members; typing `(` or `,` opens signature help with overload candidates and the active parameter; hovering shows the symbol signature and XML summary; `F12` goes to a definition in the current file; `Shift+F12` (Monaco Find All References) lists the declaration and resolved usages in the current file, excluding strings and comments; Monaco's Outline side panel shows a syntactic structure of namespaces, types and their members (local functions, using directives and top-level statements are omitted); `F2` renames a symbol in the current file (no conflict analysis; strings and comments are not changed); `Shift+Alt+F` normalises whitespace and indentation but skips files with syntax errors. A Monaco Quick Fix supports three minimal cases: `CS1002` inserts the missing `;`; `CS1513` adds the missing `}` at the end of the file; an unresolved name (`CS0103`/`CS0246`) gets `Add 'using …;'` at the file start when its simple name matches a public type in the referenced assemblies. Only the first namespace found is chosen (no alternative list, aliases, nested types, organize/remove-usings or other fixes yet). A fix is offered only when re-analysis lowers the error count. Only one file and a separate window are supported so far; parameter-specific docs and indexer signatures, quick fixes and hybrid mode are not connected. The installed WebView2 Runtime is required; if it is missing, the status line shows an error. When the file is corrupt or contains an error, Roslyn shows diagnostics instead of hiding them.

   ![Monaco code editor with Roslyn diagnostics](../images/code-editor-ru.png)

2. **Check SA-MP folder…** Choose a folder containing GTA San Andreas and SA-MP. The report shows whether required `gta_sa.exe`, `samp.exe`, `samp.dll` and recommended `data\gta.dat`, `models\gta3.img` exist, metadata versions and the compatibility policy result (`0.3.7`/`0.3DL`). `Unverified` does not mean supported; game files are not copied or modified.
3. **Query SA-MP server…** The prompt is prefilled from **Settings → Last server**; enter `host:port`, for example `127.0.0.1:7777`. A syntactically valid address is saved for the next query. Studio sends one UDP info request and shows server name, players/max, ping, gamemode, language and password flag. IPv4 only, 5-second timeout. Network access is required; RCON is not supported yet.
4. **SA-MP server players…** The prompt is also prefilled from Last server and a valid endpoint is saved. Studio sends one UDP player-list request (5-second timeout) and shows the player count plus up to 100 rows "#id · name · score · ping"; larger lists add "…and N more". An empty list may mean the server does not expose players.
5. **SA-MP server rules…** The prompt is also prefilled from Last server. Studio sends one UDP rules request (5-second timeout) and shows the rule count plus up to 100 rows "name = value"; larger lists add "…and N more". An empty list gets its own note. RCON is not supported yet.
6. **Extract archive…** Choose a `.zip`, `.7z`, `.tar`, `.gz` or `.tgz` archive and a destination folder. Entries with unsafe paths, links, encryption, duplicate names or exceeded limits are rejected before writing; existing files are not overwritten, and files created during a failure are removed. This is local extraction only, not an internet download.
7. **Verify file integrity…** Choose a Vostok.Integrity JSON manifest and a folder. Full SHA-256 verification runs and the report shows file count and failing paths. Automatic repair and backup are not triggered from this menu yet.
8. **Download file…** Enter an absolute HTTPS URL, then an optional expected SHA-256 (leave empty for no hash verification) and choose the save path. The file downloads with resume support and length/hash verification. A progress window shows received/total bytes, percent, speed, attempt and remaining time when the size is known, or received bytes, speed and attempt otherwise. **Cancel** or closing the window cancels the download: the `.part` data remains for a later resume, the destination is not committed and the status bar shows "Download cancelled". A result dialog appears after completion. There is no queue or parallel downloads; one file per command. An existing valid target can be reused without the network, and checksum failures remove staged data per the downloader rules.
9. **Download file list…** Choose a UTF-8 text file (`.txt`) and a destination folder. Put one absolute HTTPS URL on each non-empty line; append an optional expected SHA-256 (64 hex chars) after whitespace; lines starting with `#` are comments. Up to 50 URLs; file names are derived from URLs and duplicate names are rejected. Downloads run sequentially in one window with per-file status rows and current-file progress. Cancel or closing stops the current transfer and marks the remaining entries cancelled. A failed file does not stop later ones; the final summary lists counts and up to 5 errors. There are no parallel transfers, queue editing/reordering or pause.
10. **Repair file integrity from folder…** Choose a JSON manifest, the target folder and a folder with verified source copies. Studio first runs full verification, then replaces only problem entries whose stream matches the expected size and SHA-256; the existing file is backed up first and the backup directory is shown in the result. Excluded files and user-preserved entries are never overwritten. Missing source copies leave the target unchanged. There is no automatic source discovery or download-based repair.

## 11. Troubleshooting

| Symptom | Cause and action |
|---|---|
| Folder already exists and is not empty | Choose a different name or parent folder; existing files are protected. |
| Inspector field turns red | The value failed validation (width ≤ 0, malformed colour, opacity outside 0–1, etc.). Correct it. |
| Element cannot move or fields are disabled | Unlock it in Layers. |
| Added element is not visible | Check the eye toggle, position and zoom/scroll; it may be hidden by an ancestor panel or outside the current view. |
| Project fails to open | Missing/corrupt page, invalid structure or unsupported schema. The message lists code, path and issue. No automatic migration exists. |
| Build/Run/Repository menus are missing | Those features are not implemented; non-working menu entries were intentionally not added. |

## Related

- [Known issues](../known-issues.en.md)
- [Product description and status](../README.en.md)
