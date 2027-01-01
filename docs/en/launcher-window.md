# Launcher size and frame

Project author: chel38. Guide source version: 0.1.0-dev. Verified pre-release: [Preview 11](https://github.com/chel38/vostok-studio/releases/tag/v0.1.0-preview.11), 00.01.6bb0c898b7ef.0254. Stable release is not yet ready. [Русский](../ru/launcher-window.md) | [Contents](README.md)

![Launcher window settings](../images/launcher-settings-en.png)

Open Tools → Launcher window…. Studio's own window size is separate from the launcher.

| Setting | Purpose |
|---|---|
| Width / height | Initial size: 320–7680 wide and 240–4320 high |
| Allow resizing | Let the player resize the window |
| Start fullscreen | Preview and exported EXE open on the entire current monitor |
| Fit | Scale the layout proportionally |
| Shrink only | Reduce layout but do not enlarge beyond original |
| Custom frame | Use launcher styling instead of the standard Windows frame |
| Minimize | Allow minimization |
| Maximize | Allow maximization |
| Close | Allow closing |
| Drag | Allow dragging the window by its designated area |

Example: enter 960×540, allow resizing and save. Open File → Preview saved layout. Increase and decrease window size and check readability. Build and launch the exported application, then repeat. `F11` toggles fullscreen and `Esc` exits it. The previous frame, position, dimensions and maximized state are restored. You can exit even with a fixed size and hidden caption buttons. Physical input and monitor/DPI combinations remain for final verification.

## How a page adjusts to its window

Select the page and find **Page mode** in the inspector on the right.

| Mode | What happens when the window is resized |
|---|---|
| Fit to window | Scales the entire layout proportionally. |
| Responsive | Moves and resizes components using their horizontal and vertical constraints. |
| Vertical, horizontal or both scrolling | Preserves item dimensions; the scroll extent is at least the designed page size on enabled axes. |
| Responsive + scroll | Applies constraints and preserves the design extent as a minimum on scrolling axes. |

Example: create a 1000×800 page and set the launcher window to 640×480. Select **Responsive + both**, save and scroll in preview. Switch to **Responsive**, set a component's horizontal constraint to **Stretch**, and try a narrow window. Editor locks do not prevent runtime reflow. Input controls are not rebuilt when the window is resized. Repeat in the exported EXE.

### Cards that wrap to a new row

Select a panel and its cards. Under panel layout select **Wrap to next row** and set the preferred card width, for example 180. Enable a responsive page and stretch the panel horizontally. Cards move to the next row as the window narrows and return to one row as space increases. Save, and check in Preview and the exported EXE.

![Test launcher: three cards over two rows](../images/launcher-wrap-en.png)

For precise layout, enable **Separate spacing** in the panel layout controls. Configure left, top, right and bottom padding plus column and row gaps, from 0 to 1024. Disable it to return to the common gap. If a panel becomes very small, spacing shrinks to keep item dimensions valid.

### Scrollable panel within a page

Select a panel and its contents. Under panel layout choose **Free scrollable panel**, then a scroll direction. Dropping a new component inside the panel adds it to the panel; select an individual component in the layer tree and set its position/size, including beyond the visible area. A news feed usually needs vertical scrolling. Enable scrollbar appearance: track/thumb colors, thickness 4–48, corner radius 0–24, automatic/always/hidden visibility. Hidden bars still allow scrolling. Page-level settings are separate. Save and test Preview/EXE.

![Test scrollable news feed with custom scrollbars](../images/launcher-scroll-panel-en.png)

### Breakpoints and pinned elements

Select a component and use **Rules for window sizes → +**. Enter a maximum window width (for example 640), visibility and optional X/Y/width/height, panel order or grid columns. Add up to 16 unique limits. The closest matching maximum applies; wider windows keep the normal appearance. Empty fields keep the normal rule. Enable a responsive page mode. For a fixed heading or panel on a scrollable page, enable **Pin to window**; it remains in place as content scrolls, using the visible viewport for its position. Save and test several window sizes in Preview and EXE.

### Sizing and alignment within a panel

Select a component and enable **Detailed sizing**. Minimum/maximum width and height constrain responsive resizing. For auto-layout cells choose **Fill**, **Fixed size**, or **Hug panel contents** for an automatic panel itself. Hug derives size from child minimum/fixed dimensions and spacing. Choose cell alignment: start, center or end. If a panel maximum is smaller than the required space, enable clipping or adjust the layout; the maximum is not silently enlarged. Breakpoint **Panel order** changes cell placement in an automatic container. Use X/Y for free positioning.
## A fully custom window

Enable the custom frame and Hide built-in title bar in window settings. Add four buttons to the canvas. Choose the respective click actions: window minimize, maximize or restore, full screen, and close. Edit text, image, color and shape like any button. Add a panel or label and enable Drag the window by this element; dragging must be allowed in the window settings. Other application windows are unaffected. If resizing is enabled, the standard window edges still work. F11 toggles full screen and Alt+F4 closes the window even without a custom close button.

![Custom window controls in built EXE](../images/own-window-controls.png)

No custom buttons are generated automatically. The author adds the desired components and assigns their actions; the four buttons in the example are optional.

## Elements beyond the window

Enable the custom frame and hide the built-in title bar. In Elements beyond the window, set transparent outer insets up to 512 units on each side. These extend only the transparent window shell, not the authored canvas. Select an image, shape or other component and enable Allow beyond window bounds. Negative X and Y move it to the left or top of the canvas. Other components are clipped to the logical window. On scrollable pages, pinned elements may protrude while scrolling content remains clipped. Transparent areas outside the frame pass clicks through to other windows. Fullscreen temporarily removes the outer insets. Check the appearance and actions in Preview and the exported EXE.

![Image and tower extending beyond the logical window](../images/window-overflow-runtime.png)

## Window shape

Open Window shape in launcher window settings. Choose a standard rectangle, rounded shape, cut corners, ellipse or custom polygon. In custom mode, add points by clicking, drag them and remove unwanted ones from the list. At least four points and a visible area are required. A custom silhouette enables a headerless custom frame; the author defines controls and drag areas.

![Window shape editor (Russian UI)](../images/window-shape-editor.png)

Windows does not intercept clicks in cut-out areas. The shape scales with the window; maximize and fullscreen use a rectangular area, and restoration returns the silhouette. Separately authorized protruding artwork can use its transparent overflow area. Before distribution, check edges, DPI, monitors and close actions by hand.
