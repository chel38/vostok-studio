# Files and servers

Project author: chel38.

Version: 0.1.0-dev, development build. No public release yet. [Feature status](features.md).

[Русский](../ru/tools.md) | [All guides](README.md)

Use a separate empty test folder and a server with authorized access. These tools operate independently of the layout.

## SA-MP servers and nickname

1. Choose **Tools → SA-MP servers and nickname**. Leave the nickname blank or enter 3–24 ASCII letters, digits or `_[]()$.=@`.
2. Enter an address such as `127.0.0.1:7777`. Click **Add**. To edit, select a row, change the address and click **Replace**. The list holds up to 100 unique servers.
3. Select a row and click **Save**. Server, player and rule prompts will use that address. The nickname and list stay on this computer. Queries do not send the nickname or start the game.

![Selected server and nickname in settings](../images/server-profile-en.png)

Server window in build `0.1.0-dev`, English interface.

## Create and edit a queue

1. To start with an empty list, choose **Tools → New download queue…** and select a destination folder.
2. Enter the desired HTTPS URL following the pattern `https://example.invalid/client.zip`. Optionally add a space and SHA-256. Click **Add** or **Replace** before changing rows or the edit will be lost. If disabled, check the URL, checksum and duplicate file names.
3. Reorder the selected row using the arrows. Choose 1–4 concurrent downloads. Choose 1 to run in sequence.
4. **Save list…** writes ordered URLs and checksums to TXT. URLs can contain access parameters. Keep such lists private. Comments and download progress are omitted.
5. Click **Start downloads**. Other files continue if one fails. **Cancel** stops active and pending transfers. Completed files remain in the folder. To recover, reopen the queue for the same folder, review the list and click Start downloads.

On supported Windows versions the taskbar shows actual progress for the current file or the number of finished items in a parallel queue. If file size is unknown, the indicator is indeterminate. The previous taskbar state is restored when the window closes.

## Other tools

1. **Check SA-MP folder…** Choose a folder containing GTA San Andreas and SA-MP. The report shows whether required `gta_sa.exe`, `samp.exe`, `samp.dll` and recommended `data\gta.dat`, `models\gta3.img` exist, metadata versions and the compatibility policy result (`0.3.7`/`0.3DL`). `Unverified` does not mean supported; game files are not copied or modified.
2. **Query SA-MP server…** The prompt is prefilled from **Settings → Last server**; enter `host:port`, for example `127.0.0.1:7777`. A syntactically valid address is saved for the next query. Studio sends one UDP info request and shows server name, players/max, ping, gamemode, language and password flag. IPv4 only, 5-second timeout. Network access is required; RCON is not supported yet.
3. **SA-MP server players…** The prompt is also prefilled from Last server and a valid endpoint is saved. Studio sends one UDP player-list request (5-second timeout) and shows the player count plus up to 100 rows "#id · name · score · ping"; larger lists add "…and N more". An empty list may mean the server does not expose players.
4. **SA-MP server rules…** The prompt is also prefilled from Last server. Studio sends one UDP rules request (5-second timeout) and shows the rule count plus up to 100 rows "name = value"; larger lists add "…and N more". An empty list gets its own note. RCON is not supported yet.
5. **Extract archive…** Choose a `.zip`, `.7z`, `.tar`, `.gz` or `.tgz` archive and a destination folder. Entries with unsafe paths, links, encryption, duplicate names or exceeded limits are rejected before writing; existing files are not overwritten, and files created during a failure are removed. This is local extraction only, not an internet download.
6. **Verify file integrity…** Choose a JSON verification manifest and a folder. Full SHA-256 verification runs and the report shows file count and failing paths. Automatic repair and backup are not triggered from this menu yet.
7. **Download file…** Enter an absolute HTTPS URL, then an optional expected SHA-256 (leave empty for no hash verification) and choose the save path. The file downloads with resume support and length/hash verification. A progress window shows received/total bytes, percent, speed, attempt and remaining time when the size is known, or received bytes, speed and attempt otherwise. **Cancel** or closing the window cancels the download: the `.part` data remains for a later resume, the destination is not committed and the status bar shows "Download cancelled". A result dialog appears after completion. For multiple files choose **New download queue…**. An existing valid target can be reused without the network, and checksum failures remove staged data per the downloader rules.
8. **Download file list…** Choose a UTF-8 text file (`.txt`) and a destination folder. Put one absolute HTTPS URL on each non-empty line; append an optional expected SHA-256 (64 hex chars) after whitespace; lines starting with `#` are comments. Up to 50 URLs; file names are derived from URLs and duplicate names are rejected. Review the URLs in the queue window and click **Start downloads**. See “Create and edit a queue”.
9. **Repair file integrity from folder…** Choose a JSON manifest, the target folder and a folder with verified source copies. Studio first runs full verification, then replaces only problem entries whose stream matches the expected size and SHA-256; the existing file is backed up first and the backup directory is shown in the result. Excluded files and user-preserved entries are never overwritten. Missing source copies leave the target unchanged. Network repair is available as a separate tool. Select a trusted manifest with specified HTTPS sources and the target folder.


![Download queue window](../images/download-queue-en.png)

`0.1.0-dev`, local path hidden. Addresses shown are examples.

10. **Generate file manifest…** Choose a reference folder, enter an identifier and version, and save JSON outside the folder.
11. **Repair files over HTTPS…** Choose a trusted manifest with source URLs and the target folder, then confirm the sources. A hash failure does not replace an existing file.

12. **Launch SA-MP client…** Select the installed game, enter the endpoint and nickname, review compatibility and confirm launch. Real client validation remains pending.
13. In Inspector, configure buttons with Download files, Repair files and Launch game. Confirm the action test to open the corresponding tool. External effects in the exported EXE require a configured host.
