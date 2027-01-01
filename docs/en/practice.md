# Practice course: three launcher pages

Project author: chel38.

Guide source version: 0.1.0-dev. Verified pre-release: [Preview 10](https://github.com/chel38/vostok-studio/releases/tag/v0.1.0-preview.10), 00.01.974c3fabe5a3.0252. Stable release is not yet ready. [Feature status](features.md).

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

```text
Home ---- View features ----> Features
Home <------- Back ----------- Features
Home ------- About ----------> About
Home <----- Make it yours ---- About
```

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
