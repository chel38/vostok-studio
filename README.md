# Vostok Studio

**Vostok Studio** is a Windows development environment for game launchers. Design custom interfaces, configure game file downloads, connect game servers, edit source code, and build ready-to-distribute installers in a single application. Author: **chel38**. Initial game platform: SA-MP.

> **Development status.** Vostok Studio is at an early foundation stage. **No installer or public build is available yet.** The current internal build has a visual editor foundation: projects, canvas, selection, move/resize, snapping, layers, inspector, undo/redo, pages, dark/light themes and Russian/English UI. Its Tools menu opens a first single-file code editor (`src/Scripts.cs`) with locally bundled Monaco syntax highlighting, Roslyn diagnostics, basic completion/hover/definition providers, signature help with overloads and active parameter, same-file rename (`F2`) and basic whitespace formatting (`Shift+Alt+F`), save and dirty-close prompt, and can check an SA-MP folder, query an SA-MP server over UDP, extract local ZIP/7z/TAR/GZIP archives and verify a Vostok integrity manifest (SHA-256). It can also download one HTTPS file with optional SHA-256 verification via Tools → Download file (single modal progress/cancel window; no queue/parallel downloads; window not manually clicked through). It can also repair integrity from a chosen local source folder, backing up existing files before verified replacement. Hybrid code editing, broader semantic/organize-usings/disambiguation quick fixes beyond the semicolon/brace and first-match add-using cases, Live Preview, game launch, parallel downloads or an editable/reorderable/persistent download queue (only a sequential text-list queue exists), launcher builds, installer generation and updates are not implemented yet. Only capabilities listed in the [current status](docs/README.en.md) are present.

## Documentation

- [Documentation index](docs/README.en.md) / [Документация на русском](docs/README.ru.md)
- [User guide — English](docs/en/user-guide.md) / [Руководство пользователя — русский](docs/ru/user-guide.md)
- [Known issues — English](docs/known-issues.en.md) / [Известные проблемы — русский](docs/known-issues.ru.md)

Actual screenshots of the current interface:

![Vostok Studio start screen](docs/images/studio-start-ru.png)

![Vostok Studio editor with a sample composition](docs/images/studio-ru-dark.png)

## Feedback

- Use [GitHub Issues](https://github.com/chel38/vostok-studio/issues) and the provided forms for bugs, installation, build, update, documentation and compatibility reports.
- Use [GitHub Discussions](https://github.com/chel38/vostok-studio/discussions) for questions and examples.
- Report security issues privately as described in [SECURITY.md](SECURITY.md).
- This public repository contains product documentation, screenshots, examples and release files only. The studio source code is private.

## Language

[Русская версия описания](README.ru.md)
