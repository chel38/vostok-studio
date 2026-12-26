# Security policy

Vostok Studio is at an early foundation stage. There is no public installer, updater, game adapter or network client yet. Do not assume capabilities that are not listed in [current status](docs/README.en.md).

## Reporting a vulnerability

Please use **GitHub private vulnerability reporting** through the repository Security tab (Security → Report a vulnerability). Do not publish exploit details in a public issue or discussion. Include the affected build version, Windows version, reproduction steps and impact. Do not send tokens, passwords or unrelated personal data.

Security issues in downloadable release artifacts should include the file name and SHA-256. We will acknowledge the report in the GitHub advisory thread; no response-time guarantee is made.

## Current security-relevant behaviour

- The internal foundation build stores project files in user-selected folders and small settings in `%LOCALAPPDATA%\Vostok Studio`.
- It has no telemetry, advertising, automatic network requests, updater or administrator-privilege request.
- Help → Documentation opens a public GitHub page only when the user selects it.
- Project input is structurally validated; writes are atomic per file. See the user guide and known issues for limitations.

Never ask users to disable antivirus or add exclusions. Only use virus-scanning services that the user chooses explicitly; do not upload files automatically.
