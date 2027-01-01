# Limitations and troubleshooting

Project author: chel38.

Guide source version: 0.1.0-dev. Verified pre-release: [Preview 11](https://github.com/chel38/vostok-studio/releases/tag/v0.1.0-preview.11), 00.01.6bb0c898b7ef.0254. Stable release is not yet ready. [Feature status](features.md).

[Русский](../ru/known-issues.md) | [Manual](README.md)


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

The editor has ten main component types including a progress bar. Rotation and groups have limitations: resize handles do not rotate, and all group members must be unlocked before resizing. In-app help contains basic Markdown formatting, images and search.

Studio pre-release setup is available. See [installation and first launch](installation.md). Real game clients, updates from an external server and clean Windows still require acceptance testing. Both authored launcher and Studio installers have passed isolated verification.

[Report a problem](https://github.com/chel38/vostok-studio/issues)

### Video or sound does not open

Test the file in Video and audio library. A filename extension does not guarantee that Windows has the required decoder. Try MP4 H.264 or WAV PCM. If a project file is damaged, import the original again and replace the asset. Do not disable Windows protection or install unknown codec packs.


X-Ray samples 25 points, not a complete pixel map. Contrast is approximate. GPU counters are unavailable. The training RP project does not start a real game; fixture states and adapter do not grant external effects.
