# Lesson 2. Launcher from a template

Project author: chel38.

[Русский](../ru/template-first.md) | [Contents](README.md) | [Versions](features.md)

Version: 0.1.0-dev, development build. This article covers verified [Preview 9](https://github.com/chel38/vostok-studio/releases/tag/v0.1.0-preview.9). [Feature status](features.md).

Goal: customize a starter layout and check navigation without programming.

![Sample layout in Studio](../images/studio-en-light.png)

| Step | Action | Expected result |
| --- | --- | --- |
| 1 | Create `TemplateLauncher` using an available template | A populated canvas opens |
| 2 | Change the project title and Home button text | Changes appear on the canvas |
| 3 | Choose backgrounds and button colors in Inspector | Appearance updates |
| 4 | Set a transition to another page and check it | Target page opens |
| 5 | Save and reopen the project | Text, colors and transitions persist |
| 6 | File → Build launcher… → new folder → Build | Open app/Vostok.Launcher.exe and check transitions |

The [practice course](practice.md) covers templates and reusable objects. Continue with the [from-scratch lesson](from-scratch.md).

## What a custom visual template retains

Master pages, content slots, themes and global styles, window shape, Morph routes and local overrides are saved with the template. Instantiation remaps references to fresh IDs; the source project is unchanged. Multi-page workspace positions remain editor-only and are not compiled into the launcher. Arbitrary user C# and full hybrid modules require separate project export.

## Configure text for multiple launchers

One template can be reused for several servers without editing every label again.

1. Select a text component and enter `{{param:ServerName}}` instead of the server name.
2. Save the layout as a custom template. In Template parameters, enter a clear label and a default value, such as Server name and East RP.
3. Create a project from that template and enter a new name. It appears wherever the parameter is used.
4. To change the default, open Template parameters in the menu, select the saved template and edit its row. Existing projects and original template text remain unchanged.

| Component text | Value in the new project |
| --- | --- |
| `{{param:ServerName}}` | Server name entered during creation |
| `Welcome to {{param:ServerName}}!` | Welcome to East RP! |
| `{{ProjectName}}` | New project name |
| `{{TemplateName}}` | Template name |
| `{{PageName}}` | Page name |

Up to 32 named parameters are supported. Keys start with a Latin letter and may contain letters, digits and underscores. Values contain up to 512 characters. Some target fields have a shorter limit; for example, an input hint holds up to 256 characters including the surrounding text. Substitution applies to component text, input hints, choice labels and translation values. Page names are not substituted in shared translation values because they can be used on multiple pages. Parameters do not run code or replace download URLs, file paths or server settings. Verify those settings separately.

When sharing templates, Studio validates ZIP and JSON files before saving. Parameters travel with the template, while each created project receives its own values. Transfer complete projects with data sources and arbitrary code as projects, not merely visual templates.

![Saved template defaults](../images/template-parameters-en.png)

![Value for the new project](../images/template-values-en.png)

## Modules for several launchers

A module is a portable `.vmodule` file. It can contain reusable components and a Blueprint function with its dependencies, such as a server status card and a percentage formula. Modules contain no installers, Studio code or access keys.

| Action | Where to do it |
| --- | --- |
| Make a reusable component | Select canvas objects and save a component to the library |
| Make a function | Open Blueprint, create a function with inputs and outputs, and connect its nodes |
| Create a module file | Project → Create module; enter name, author and version and select components and a function |
| Move the module | Open another project, choose Add module and select the `.vmodule` file |
| Review operations | The window lists the operations and required SDK version. Confirm only operations you understand |
| Use | Components appear in the library and functions in Blueprint. Place a component on the canvas or call a function |

When importing a function, enter a prefix to avoid matching existing names. For example, `calculate` becomes `sample_calculate`. Choose a different prefix when adding it again. Undo restores both the library and graph. Adding a file does not download or launch anything. Configure file and game actions separately in the target project.

Portable calculations, text, conditions, local function variables and notifications are supported. Arbitrary C#, passwords, a previous project's service API references or file references, third-party DLLs and automatic events are not transferred. Copy the full project when its data sources, media and code are needed. Legacy `.vcomponent` files can be reviewed and imported in the same way; they do not carry author or version metadata.

![Creating the module file](../images/portable-module-export-en.png)

![Checking operations before import](../images/portable-module-review-en.png)

The example transfers a button and a calculation function. Calling the function in the new launcher with 8 and adding 10 produces 18. The declared author is not a digital signature.

## Layout gallery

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

### Animation in new layouts

Buttons now react smoothly to hovering, pressing, keyboard focus, and disabled actions. Customize or turn off these effects:

1. Select a button on the canvas. Open Component states in the inspector, choose a state, and change opacity, outline, or transition duration. New buttons have a 180 ms transition; earlier projects retain their settings.
2. Select a page and open Page transition. New pages fade in over 240 ms by default. Choose a different effect or duration, or disable it.
3. Select a logo or illustration and open Timeline and animation. The applicable layers have a 420 ms one-shot fade. The locked backdrop remains fixed.
4. Save the project, open Preview and compare it with a standalone EXE. When Windows animation is disabled, these effects show their final state immediately.

![Intermediate frame of the running Barrio RP demo page fade](../images/gallery-motion-transition.png)

![Pressed state in the running demo](../images/gallery-motion-pressed.png)

The screenshots show the Russian-language offline demonstration before connecting an owned service. All eight new layouts were tested in Preview and standalone EXEs. The online count is not a response from a live game server.

## Projects from the previous catalog

The new project dialog hides previous built-in layouts. The examples below apply to previously saved projects. Their pages, fields, buttons and data bindings remain editable.

| Layout | Level | Pages | Components |
|---|---|---:|---:|
| Minimal Connect | Beginner | 1 | 20 |
| Night City | Intermediate | 3 | 111 |
| RP Portal | Advanced | 5 | 83 |
| Cinematic Launch | Intermediate | 2 | 36 |
| Event Hub | Advanced | 3 | 49 |
| Clean Modern | Beginner | 2 | 36 |
| Download Center | Intermediate | 2 | 37 |
| Custom Platform | Advanced | 3 | 43 |

1. Create a new project and select a layout.
2. Enter your own name and first page name.
3. Open the server list and replace the sample local addresses with your project endpoints.
4. Configure the game client profile, nickname and actions. The sample contains no real game files.
5. Review the pages in Preview and build a standalone EXE.

Layouts provide two languages, custom window controls and navigation for multi-page projects. File checks in the download center require a configured signed package; no invented progress is displayed without one. The template-library stage is still in development; media, extended scenarios and final acceptance follow separately.

![Minimal Connect](../images/catalog-minimal-connect-en.png)

![Night City](../images/catalog-night-city-en.png)

![RP Portal](../images/catalog-rp-portal-en.png)

![Cinematic Launch](../images/catalog-cinematic-launch-en.png)

![Event Hub](../images/catalog-event-hub-en.png)

![Clean Modern](../images/catalog-clean-modern-en.png)

![Download Center](../images/catalog-download-center-en.png)

![Custom Platform](../images/catalog-custom-platform-en.png)

## Images, vector masks and video

Four layouts contain original background illustrations: a night skyline, a green district, mountain scenery and a seasonal landscape. They are separate Image components linked to the project library. RP Portal and Event Hub use an editable vector mask. Text, buttons, scrims and glass panels remain separate elements.

1. Select the image on the canvas. Adjust position, size, corners or mask in its properties. Replace the picture in the library.
2. Open Cinematic Launch and go to its Connect page. It contains a separate six-second silent sample clip. Press Play, then Pause or Stop. Autoplay is off.
3. In video properties, select your own file and change playback and controls. Images and media stay local. If a file is damaged or a suitable codec is missing, the launcher shows a message and disables playback; check the format and replace the file.
4. Save the project and check the exported EXE. Changes do not affect the built-in layout.

![Video in a separate layout](../images/catalog-video-en.png)

![Missing-file fallback message](../images/catalog-video-fallback-en.png)

## Window sizing and navigation

Every page of the eight layouts was checked at three window sizes: 1200×720, 960×600 and 760×480. Seven layouts use proportional scaling to preserve their composition. In Minimal Connect, the content stacks vertically at narrow widths and the window controls stay pinned. Scroll down to reach the connection controls. The scrollbar color and width are editable page properties.

In multi-page layouts, the selected navigation entry matches the open page rather than the last link clicked. Select a server in the list. Play remains disabled until a server and valid nickname are provided; Status becomes available when a server is selected. Sample endpoints are local. Real data connections and game launches are documented separately.

![Compact window, top of page](../images/catalog-compact-top-en.png)

![Scroll to connection and nickname validation](../images/catalog-compact-bottom-en.png)

![RP Portal servers page](../images/catalog-portal-compact-en.png)

## Download, verification and repair

RP Portal and Download Center include four commands and a connected status area. To configure your game package:

1. Open [game file settings](tools.md) and specify your signed manifest URL and trusted public key. The layout has no external URL or key by default.
2. Create and sign the list of permitted files and host the files and manifest on your HTTPS service.
3. Build a standalone EXE. The player chooses a folder and confirms the source and writes. Download starts the transfer; Cancel stops it; pressing Download again allows a retry.
4. Verify checks file hashes. Repair obtains only necessary files after signature verification. Network or signature errors remain visible, and writing is blocked.

Percentage, phase, speed and transferred bytes come from the operation, not a timer. Preview without permission does not download files. Screenshots show a standalone fixture EXE using a small signed test file, not a real game package.

![Verifying and repairing the test file](../images/catalog-transfer-en.png)

![Rejected manifest signature](../images/catalog-transfer-error-en.png)

## News and server list

RP Portal already includes news cards, the `news` source and a refresh button.

1. Open Tools → Data sources and select `news`. A new project's `examples` folder contains sample `news.json` and `news.en.json`. To read the local source, choose that folder in the built launcher and select the appropriate filename.
2. For your site, change the source to RSS/Atom or compatible JSON, then map fields as described in [Data sources](data-sources.md). In the exported EXE, authorize only your own endpoint.
3. Press Refresh. Cards display retrieved titles and descriptions. If the source is unavailable, inspect its request journal rather than substituting invented content.
4. Configure servers and the [client profile](platforms.md). Select a server and press Status: player count appears only after a successful query. Play requires a selected server and valid nickname.

![News retrieved by a separate fixture EXE](../images/catalog-news-en.png)

![Fixture server result and Play control](../images/catalog-roster-en.png)

Screenshots use a local training feed and a fixture adapter. External websites and actual game clients were not tested in this example.

## Make a launcher from the gallery without code

1. Create a new project and specify its name and folder. Search the gallery by name or description, select a layout and inspect the preview on the right.
2. Press Continue. In the layout setup window, enter the launcher brand, choose your own logo and a main button color. All fields are optional; leave them empty to retain the original design.
3. Layouts with a nickname or example server also allow changing the sample nickname and first server name. These are training values, not connection addresses.
4. Press Create project. Inspect the canvas, open Preview, save and reopen the project. Its logo, text and color are stored in the project.
5. To reuse the design, save it as a custom visual template and export ZIP. Import that ZIP into the gallery and create a separate project. Changes to the new project do not affect the original.

| Field | What changes |
| --- | --- |
| Launcher brand | Text displayed in the launcher, not the project filename |
| Custom logo | Image in the logo layer, embedded in the project |
| Main button color | Main actions, with readable contrasting text |
| Character name | Sample nickname, editable later |
| First server name | Example name, not a real server address |

If the color is invalid, correct it or select a preset. If the image cannot be read, select another file. Cancel does not create a new project. Configure the actual server and file downloads separately using [Platforms](platforms.md) and [Tools](tools.md).

![Training launcher setup window](../images/gallery-wizard-en.png)

![Separate EXE with a new brand and accent](../images/gallery-wizard-result-en.png)


## Training server: from Blueprint to C# code

In the Barrio RP layout, the setup window includes a Learning example selector. The first option retains the ordinary visual layout; the second adds a no-code data request; the third adds the same graph with a separate C# node. No real game is launched.

1. Select Blueprint: read server data. Create a project and open Tools → Data sources. The project already contains the `gallery-players` source, Local JSON, file `server-status.json`.
2. In the project's `examples` folder, open the sample file in a text editor:

```json
{"success": true, "players": "42/500"}
```

3. Open the graph. The round refresh button triggers a read of `players`. The Success flow updates the first server card; Failure writes a dash. Values are training data until your own service is configured.
4. Build and launch the EXE. When asked for the data directory, select your `examples` folder and authorize reading the file. Refresh: the first card displays `42/500`. Change `success` to `false` and refresh: a dash replaces the old value. Restore `true`, change the value and retry.

### C# variant

The third option includes `src/User.cs`, which defines the user-owned `FormatPopulation` class implementing `ILauncherBlueprintCustomNode`: name `formatPopulation`, version 1, Text type. The node receives a string and returns formatted text; invalid values return a dash. Blueprint remains responsible for navigation and validating the response.

![Blueprint with a versioned C# node](../images/gallery-learning-hybrid-en.png)

![User C# source in the code editor](../images/gallery-learning-hybrid-code.png)

![Formatted value in a standalone EXE](../images/gallery-learning-hybrid-result-en.png)

![Rejected response clears the previous count](../images/gallery-learning-hybrid-error-en.png)

Ordinary Preview does not execute user C# or grant access to external files. Use Trusted Preview only for your own reviewed code, or build a separate EXE. See [Blueprint](blueprint.md), [code and build](code-and-build.md) and [data sources](data-sources.md).

### Extend an existing project without starting over

Save a backup. Add a separate source to your existing project with a unique ID, required text field `players` and required success flag `success`. In your existing graph select a refresh button and data card, connect the nodes as shown above and retain existing navigation and files. To extend it with C#, create a separate source file with unique class and node names, choose the node's version and type, and connect its value to Set text. Compile, build and test the EXE before replacing the sample source with your service. Transfer the whole project including user source when needed; visual ZIP is not a full hybrid-project export.


## Language and window size checks

Choose Russian or English in Customize template before creating the project. Russian is the default. Translations can be edited in the project's localization settings. The creator's own title, logo, nickname and server names are preserved. Text painted into an illustration is not automatically translated: replace that illustration or add a text component.

1. Create a template, open Preview and check both languages.
2. Resize the window to 960 × 540, 1280 × 720 and 1440 × 810. Check that the buttons and fields fit.
3. Build a standalone EXE, repeat navigation and language changes. Keep the training project separate from a real project.
4. The "Example data" and "Download simulation" labels in Barrio and Volga identify simulation. They are editable text. Replace them with actual status messages only after configuring your own data, real downloads and error handling. Do not display stale player counts as current when a server or file is unavailable.

Each template is designed to teach the editor. It includes no game client, game files or rights to third-party logos. Use artwork you own or have permission to use.


![Volga in Russian, 1280 × 720](../images/gallery-language-volga-ru.png)

![Volga in English, 960 × 540](../images/gallery-language-volga-en.png)

![Sunset Coast in Russian](../images/gallery-language-sunset-ru.png)

![Sunset Coast in English](../images/gallery-language-sunset-en.png)
