# Limitations and troubleshooting

[Русский](known-issues.ru.md) · [Manual](README.en.md)

Version `0.1.0-dev`, 2026-12-28.

| Task | Availability |
| --- | --- |
| Design, save and reopen a project | Available |
| Navigate pages using buttons in the editor | Available |
| Use custom templates, colors and images | Available |
| Check SA-MP servers and game folders | Available as separate tools |
| Queue 50 files and download 1–4 concurrently | Available |
| Launch a game, create a finished EXE or installer | Pending |
| Restore a queue after restart or update a launcher automatically | Pending |

## Troubleshooting

| Symptom | Action |
| --- | --- |
| Cannot create a project | Choose a new name or another folder. |
| Red outline in Inspector | Check the value. Use `#RRGGBB` for colors and 0–1 for opacity. Press Tab. |
| Cannot move an item | Unlock it in Layers. |
| An item disappeared | Check the eye icon, position and zoom. |
| A button does not navigate | Select an action in Inspector, click Test navigation and add a second page. |
| Workspace does not fit | Restore panel layout from View. Adjust canvas zoom. |
| Server does not respond | Check the address, port, network and server availability. |
| Download rejected | Check the HTTPS URL, filename and checksum. |
| Archive extraction fails | Choose an empty folder. Check the format and make sure it has no password. |

The editor currently has seven component types. Rotation and groups have limitations: resize handles do not rotate, and all group members must be unlocked before resizing. In-app help displays plain text; images are available in the browser.

A public installer is unavailable. Installation, removal, updates, real game client checks and some interface checks are still pending.

[Report a problem](../SUPPORT.md)
