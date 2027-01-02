# Practice course: three launcher pages

Project author: chel38.

Guide source version: 0.1.0-dev. Verified pre-release: [Preview 11](https://github.com/chel38/vostok-studio/releases/tag/v0.1.0-preview.11), 00.01.6bb0c898b7ef.0254. Stable release is not yet ready. [Feature status](features.md).

[Русский](../ru/practice.md) | [User guide](user-guide.md)

For build `0.1.0-dev`. Complete the exercises in a new practice project named `PracticeLauncher`, in a separate folder. The exercises produce an editable layout with navigation between pages inside Studio. After saving, [build an EXE](code-and-build.md). Check each result against the right-hand column.

## Layout and navigation

| Lesson | Action | Check the result |
| --- | --- | --- |
| 1. Create | File → New project, name `PracticeLauncher`, template “Showcase launcher”. | The project has Home, Features and About pages. |
| 2. Help | Help → User guide in app…, enter `Inspector`, choose Find next, then Find previous. | The matching text is selected and the match count is visible. |
| 3. Layers | Open Home and select Showcase heading in Layers. | The heading is selected on the canvas. |
| 4. Text | In the Inspector, enter `My launcher` in Text and press Tab. | The heading changes. |
| 5. Component | In Components, double-click Button. | A new button is added and selected. |
| 6. Position | In the new button's Inspector set X=864, Y=344, width 240, height 48. | The button sits to the right of the main panel. |
| 7. Style | Set text to `About`, background to `#FFD43B`, and text color to `#151515`. | A readable caption on a yellow button. |
| 8. Undo | Edit → Undo, then Edit → Redo. | The last change is undone and restored. |
| 9. Lock | In Layers, click the lock beside the new button, then unlock it. | Properties are disabled while locked and available after unlocking. |
| 10. Visibility | Click the eye beside the new button and click it again. | The button disappears and returns. |
| 11. Navigation | For View features on Home, choose On click → Next page and click Test navigation. | Features opens. |
| 12. Return | On Features add a button in a free area, label it `Back`, choose Back in preview and test navigation. | Home opens. |
| 13. Go to About | On Home set `About` to Last page and test navigation. | About opens. |
| 14. Home | On About set Make it yours to Home page and test navigation. | Home opens. |
| 15. Save | File → Save; close and reopen the project. | Button text and actions are preserved. |

![Navigation among three pages](../images/preview11-diagram-practice-en.png)

Navigation works in the editor. A regular click selects the button. To test it use the Inspector command or Alt+Enter with the button selected. Studio shows a message if the return history is empty. Physical mouse and keyboard checks are still deferred.

## Styling and reuse

| Lesson | Action | Check the result |
| --- | --- | --- |
| 16. Note | On Home change Page notes and move focus to another field. | The note text changes. |
| 17. Comment | Click the message icon near zoom, select a point, and save `Check caption`. | A marker appears on the canvas. |
| 18. Style | For `About` click Copy style, select View features, and click Paste style. | Colors change while text and navigation remain intact. |
| 19. Project color | Via the palette icon beside a color field, create swatch `Accent` with `#FFD43B`, click Add, then Done. | The swatch is available in the palette. |
| 20. Theme | In Studio settings switch to Light, then restore the previous theme. | Studio appearance changes; the page background remains the same. |
| 21. Copy | Save the project, then File → Save a copy as… into a new empty folder. | Studio switches to the copy and the original layout is preserved. Copy external files separately. |
| 22. Template | In the copy replace the heading text with `{{ProjectName}}`. Project → Save project as template…, name it `Practice template`. | The local template appears in the new-project picker. |
| 23. Substitution | Create a new project `PracticeTwo` from `Practice template` and confirm substitution. | The heading contains `PracticeTwo`. |
| 24. Update | Change the heading text to `{{ProjectName}}` and edit the button. Project → Update custom template pages…, select `Practice template`. Confirm replacement. | A new project from the template receives the updated layout; existing projects are preserved. |

![Template update picker](../images/template-update-ru.png)

Actual Russian-language dialog from a development build, `0.1.0-dev`. Smoke template is the test project name. In lesson 24 select Practice template.


Next: [files and servers](tools.md).


## Larger training RP project

The local development fixture starts with an empty project: five pages, 284 editable items, three test servers, manual and local JSON news, nickname, game folder, video, glass, custom window controls and download states. Save/reopen, undo/redo, Preview and standalone EXE were checked at 1200×720, 960×600 and 700×480 in both languages.

![English news page](../images/rp-integrated-news-en.png)
![Compact window](../images/rp-integrated-small-ru.png)
![Play state without external grant](../images/rp-integrated-play-ru.png)

Download, Verify and Play states are tested separately from live external effects. The downloader writes training bytes and validates SHA-256 through an isolated test source. A test platform adapter accepts only the fixture connection. External effects remain disabled without grants. Real server downloads and game launch need configuration and later acceptance.

In Studio open Help → Documentation → Practice tasks. Check the eight tasks after completing them, and follow each lesson link. Checks remain manual and reset when the window closes.

## Course B. Styled launcher with news and a server

The goal is a working training EXE with a ready-made design, local news and verifiable button outcomes. Prepare Studio Preview 11, the SDK from the [build chapter](code-and-build.md), and separate project and output folders. The exercise requires no live game server.

1. Create a new `GalleryPractice` project from Barrio RP · SA-MP. In layout setup select the Blueprint server data reading training example, enter `Vostok Practice` and select the main color. [Gallery setup walkthrough](template-first.md#training-server-visual-blueprint).
2. Open Tools → Data sources and check `gallery-players`. Open the generated `examples/server-status.json`, change the string `"players":"42/500"` to `"players":"12/500"` and save. Grant access only to the training folder when testing reads.
3. Open the RP portal news page or add a separate list and `news` source. Use the template's `examples/news.json` and `news.en.json` if present. If the selected layout has no news feed, create a local source using the [news example](data-sources.md#site-news-and-request-history) and its schema fields.
4. Open Tools → Blueprint. Inspect the read graph with success and failure branches and save it. Success displays the player count, failure displays a separate message. Temporarily rename only the training JSON, repeat and restore it afterwards.
5. On the connection page check an empty nickname, then enter `Practice_01` and select a training server. The launch button should remain unavailable until project conditions are met. Check both cases in Preview. External launch is disabled here.
6. As a separate exercise create `TransferPractice` from Volga · CRMP. Open the download page, start the demonstration, cancel and repeat through verification. This is a visual demonstration. Download a real permitted file and verify SHA-256 using the [file tools](tools.md) with an authorized test source. Without one, real downloading remains unverified.
7. Save GalleryPractice, build into a new folder and launch the EXE from app. Check the title, news, navigation and both read outcomes. Verify missing nickname, server or ready files do not result in a game launch.

The result is two projects with distinct purposes and a standalone working EXE. The gallery generates example files itself; avoid replacing them with personal account data. Record any untested external action separately and keep it disabled in the practice project.

## Course C. Shared shell and larger visual logic

The goal is to extend the PracticeLauncher project from the first 24 lessons while retaining the previous working build. Use a separate copy.

| Step | Action | Check |
| --- | --- | --- |
| 1 | File → Save copy as…; name it `PortalPractice`. Add `News`, `Settings` and `Shell` pages. | The new project has three additional pages and the original opens separately. |
| 2 | Add a panel, heading and Home, News, Settings buttons to Shell. Configure navigation in the Inspector. Make Shell the shared page and enable it on regular pages. [Shared page](interactive-controls.md#shared-page-for-menus-and-shells). | Editing the Shell title updates linked pages; Shell does not become home. |
| 3 | Create light and dark palettes in the theme editor, assign a common color to headings and buttons. Add a theme switch on Settings using an action or Blueprint. | The launcher appearance changes independently of Studio. [Themes](appearance.md#launcher-themes-and-shared-colors). |
| 4 | Add a list, caption and refresh button to News. Prepare local JSON using the [source example](data-sources.md); select your own test folder. | Data appears after permitted reading. Invalid data shows an error or empty state and stale counts are not treated as fresh. |
| 5 | Open Blueprint. Connect the button event to a source field read. Connect success to text or numeric progress update and failure to a notification. Use matching port types and Validate logic. | A valid file shows the expected value; a missing file produces the notification. |
| 6 | Open Timeline and animation for the heading in the Inspector, add opacity keys 0 and 1 at 0 and 500 ms. Save; open Preview. | The caption fades in on page entry. With reduced motion the static layout remains legible. |
| 7 | Create a checkpoint in Project Time Machine. Change a color, compare and restore only the selected property. | The previous value returns and other pages are preserved. |
| 8 | Build a standalone EXE, fill in name and publisher, then select installer in build settings. | app contains EXE and dependencies and the output includes checksums. |
| 9 | Check both themes, all pages, navigation, source failure and sizes 1200×720, 960×600, 700×480. | Record each result and correct errors before the next build. |
| 10 | In a test copy follow [Launcher update](code-and-build.md#update-the-launcher-itself) with a separate test key and test release. | Invalid signatures are rejected and the previous version remains available. Leave update disabled if no test server is available. |

Keep private keys and live website data away from the training copy. Installation on another Windows system and real game tests remain separate. This route is based on available tools; a complete rerun of the new course in one project is still pending.

## Training project files

Open the [product repository](https://github.com/chel38/vostok-studio), then README → Training projects after the updated documentation is published. The examples folder contains ZIP projects for each language: course-a (2 pages), course-b (3 pages, training read), course-b-transfer (3 pages with download demonstration) and course-c (5 pages, shared shell, themes, animation and JSON reading). Each archive contains only the project model, pages and sample files. Verify SHA-256 using the list beside the archives. Extract into a new folder and choose Open project. Select its examples folder for local JSON reads. On News in C, press Refresh, check data, then temporarily rename news.json and repeat to test the failure branch. Each project model has been saved and reopened with Studio services and graphs validated; complete external conditions and course walkthrough remain in the verification list.

On 2027-01-02 all eight training builds and standalone EXE smoke runs passed. The larger `course-c-large-rp.zip` project (5 pages, 284 items, RU/EN) separately passed save, Preview, standalone EXEs and actual test-byte downloading through an isolated handler with matching SHA-256. Live servers and complete hands-on B/C routes remain separate checks.
