# Limitations and troubleshooting

See the [feature matrix](features.md) for Demo 2 and 0.1.0-dev availability. Development screenshots illustrate the interface.

[Русский](../ru/known-issues.md) | [Manual](README.md)

Versions: public Demo 2 and development 0.1.0-dev. See the [feature matrix](features.md) for precise version and status.

Feature-specific status and version are listed in the [feature matrix](features.md). The development file queue supports up to 50 entries and 4 concurrent downloads. After restart, reopen the queue for the same folder, review the list and start the queue.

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

The editor has eight component types including a progress bar. Rotation and groups have limitations: resize handles do not rotate, and all group members must be unlocked before resizing. In-app help contains basic Markdown formatting, images and search.

The [Demo 2 installer](installation.md) is published. Install and uninstall with prerequisites present were verified. Clean Windows, updates, real game launch and physical UI checks remain pending.

[Report a problem](../../SUPPORT.md)
