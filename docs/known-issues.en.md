# Known issues and limitations

Current as of 2026-12-27. This is an early technical foundation; the first-release criteria are not met.

## Not implemented yet

Hybrid code editing, multi-file code workspace, quick fixes, conflict-aware/multi-file UI rename and workspace-wide reference search in the editor, Live Preview, visual action editor, game launch, download queue/parallel downloads, data sources, Git, launcher compilation, installer editor/generator, uninstaller, updates, extensions, editable/importable template library beyond the three built-in starters, showcase launcher, interactive lessons, offline documentation viewer and public SDK. Menu entries and rail sections for these are intentionally absent.

The **Tools** menu already provides a first **Code editor** for one project-owned `src/Scripts.cs` in a separate window: local Monaco syntax highlighting in WebView2, Roslyn diagnostics with a list/double-click goto, basic completion after dot/Ctrl+Space, hover with XML summary, same-file definition via F12, find-references in the current file via Shift+F12 (declaration and resolved identifier usages, strings/comments excluded; tests cover cross-file scans but the UI passes one file), signature help for calls/object creation with overloads and active parameter (no parameter-specific docs or indexer signatures), same-file F2 rename (no conflict analysis; strings/comments untouched), basic Shift+Alt+F whitespace formatting (skipped on syntax errors), Save/Ctrl+S and a dirty-close prompt. It requires the installed WebView2 Runtime (not bundled), is not a central multi-file editor, does not do hybrid editing and does not execute code. It also provides SA-MP folder inspection by file presence and metadata versions (without launching the game), an SA-MP UDP server info query, local ZIP/7z/TAR/GZIP extraction, and full SHA-256 verification of an integrity manifest. **Tools → Download file…** also downloads one HTTPS file (absolute URL, optional expected SHA-256, Save path, resumable and hash/length verified) in a modal progress window showing bytes/total/percent/speed/attempt/ETA (or received bytes/speed/attempt when total is unknown). Cancel or closing cancels, leaves `.part` for resume and sets the cancelled status; successful completion shows a result dialog. There is no queue or parallel downloads, and the progress/dialog flows were not manually clicked through. **Tools → Repair file integrity from folder…** verifies the manifest/target and repairs problem entries from a user-selected local folder of verified copies, backing up existing files; missing sources leave targets unchanged and excluded/user-preserved files are never overwritten. There is no automatic source discovery/download-based repair. New projects offer three built-in starter layouts (Blank, Launcher starter with 10 items, News and updates with 7 items) with English placeholder text; they are ordinary editable pages. There is no user-editable/importable template library, variables or code generator; the template picker has not been manually clicked through. There is no game launch, no server/nick management UI, no player/rules query, no download queue/progress/cancel or action engine yet.

## Current editor limitations

- Seven basic components. No grouping/nesting, responsive layout, comments, distance labels, complete style/state/animation model, resource manager, custom fonts or actions.
- Resize handles are available only for one unlocked element; a multi-selection can be moved, aligned, distributed and copied. Handle cursors do not account for rotation.
- Inspector commits on focus loss. Invalid input shows a red border without a detailed explanation. Unlock a locked item in Layers before editing its properties.
- Optional auto-save is off by default; when enabled it writes the changed project after a 1.5 s pause (failures only update status text). Independently, a dirty edit writes one local recovery snapshot after 0.5 s; reopening a project offers Yes/No restore (restored pages are unsaved), and save/discard/clean close deletes it. The restore prompt was not manually clicked through. No history of snapshots, automatic backup retention, encryption or cleanup timer. Each file write is atomic, but a multi-file save is not one transaction.
- Panels can be resized, hidden and restored, not moved/docked. No custom themes, shortcut remapping, multiple workspaces, zoom-to-fit or pan tool.
- No application icon. Native title-bar behaviour and palette drag-drop still need a manual desktop check: desktop automation access was not granted in the first session.

## Installation and updates

There is no public installer. Clean install, uninstall, update and rollback checks on real Windows have not been performed. No signing certificate or timestamp configuration exists; signed manifests and release checksums are not available.

## Reporting

Use the GitHub Issues forms. Include the build version from the status bar, reproduction steps, expected/actual result and Windows version. Do not attach secrets, tokens or personal data. Report vulnerabilities privately as described in [SECURITY.md](../SECURITY.md).
