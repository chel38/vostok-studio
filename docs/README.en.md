# Vostok Studio documentation

## Current status

Early technical foundation, version label `0.1.0-dev`. No installer or public EXE release exists yet.

Implemented in the internal build and described by the user guide: create/open/save projects; recent projects; visual canvas with seven basic elements (Text, Heading, Button, Rectangle, Ellipse, Panel, Input field); palette search, drag-drop and double-click add; single and modifier multi-selection; move; rotated resize with eight handles; snapping to grid/page/objects with guides; zoom 10–400 %; undo/redo; copy/cut/paste/duplicate/delete; alignment/distribution; visibility and lock; rotation; inspector page/item properties; multi-page projects and tabs; dark/light themes; Russian/English interface; locally persisted settings and resizable/hideable panels. An optional 1.5 s debounced auto-save can be enabled in Settings (off by default; failures only appear in the status bar). Independently, a single debounced (0.5 s) local recovery snapshot per project is written for unsaved edits; after a crash the next project open asks Yes/No to restore it (restored pages are marked unsaved); save, decline or clean close deletes it. No snapshot history, automatic backups or encryption; the restore prompt was not manually clicked through. New projects offer three built-in starter layouts — Blank (empty page), Launcher starter (10 editable items) and News and updates (7 items) — with English placeholder text; they are ordinary editable pages, not a code generator or editable template library.

The **Tools** menu provides seven real operations: a first code editor for one project-owned `src/Scripts.cs` in a separate window (local Monaco syntax highlighting, Roslyn diagnostics with list/double-click goto, basic completion after dot/Ctrl+Space, hover with XML summary, same-file definition with F12, signature help for calls/object creation with overloads and active parameter, same-file rename (F2; no conflict analysis, strings/comments untouched), basic whitespace formatting (Shift+Alt+F; skipped on syntax errors), Save/Ctrl+S, dirty-close prompt; installed WebView2 Runtime required); read-only SA-MP installation folder inspection; an SA-MP UDP server info query; local extraction of ZIP, 7z, TAR, GZIP and TAR.GZ archives with path/link/encryption/limit checks and no-overwrite policy; full SHA-256 verification of a Vostok.Integrity JSON manifest. The sixth operation is **Tools → Download file…**: prompts for an absolute HTTPS URL, optional expected SHA-256 and a Save path, then uses the resumable single-file downloader with retry/range/hash/atomic replacement and shows a localized modal result. It has no progress/cancel/queue UI and needs manual dialog verification. **Tools → Repair file integrity from folder…** verifies a manifest against a target, then repairs problem entries from a user-selected folder of verified copies with backups; excluded/user-preserved files are never overwritten. No automatic source discovery/download-based repair. The code editor is not hybrid editing and does not compile/execute code; parameter-specific signature docs/indexers, quick fixes, conflict-aware/multi-file UI rename and reference search are not provided yet. Download queue/progress/cancel, guided archive/manifest creation, automatic source discovery/download-based repair, game launch and server management UI are not present yet.

Not implemented yet: hybrid code editing, multi-file code workspace, quick fixes, Live Preview, visual actions, download queue/progress/cancel, game launch, launch-argument handling, data sources, Git, launcher compilation, installer editor/generator, uninstaller, updater, extensions, full template library, showcase launcher, interactive lessons, offline documentation viewer and public SDK.

See [Known issues](known-issues.en.md) for UI-specific limitations.

## Guides

- [User guide — English](en/user-guide.md)
- [User guide — Russian](ru/user-guide.md)
- [Известные проблемы — русский](known-issues.ru.md)

This public repository has no source code. Source, internal architecture and build configuration are kept private.
