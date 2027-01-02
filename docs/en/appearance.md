# Properties and appearance

Project author: chel38. Guide source version: 0.1.0-dev. Verified pre-release: [Preview 11](https://github.com/chel38/vostok-studio/releases/tag/v0.1.0-preview.11), 00.01.6bb0c898b7ef.0254. Stable release is not yet ready. [Русский](../ru/appearance.md) | [Contents](README.md)

Select an element on the canvas. Its properties appear on the right. Change one value at a time and observe the result. Numbers set position and size; colors can use #RRGGBB, for example #FFC83D.

| Property | Example | Player sees |
|---|---|---|
| X, Y | 24, 40 | Position from the top left |
| Width, height | 220, 48 | Button size |
| Opacity | 1 or 0.5 | Solid or translucent element |
| Fill | solid or gradient | One color or color transition |
| Border and radius | element settings | Border and rounded corners |
| Font | Segoe UI, 16 | Text size and style |
| Alignment | center | Centered label |
| Wrap or ellipsis | long label | Multiple lines or shortened text |
| Images | PNG, JPEG, BMP, GIF, TIFF, ICO, SVG (simple paths), WebP/AVIF if decoder is available | Element image |
| Cover, contain, stretch | same image | Cropping, proportions or distortion |

![Panel and grid settings](../images/panel-grid-crop.png)

A panel contains elements. Free layout leaves positions independent, row places them horizontally, column vertically, grid in cells. Clipping children prevents overflow beyond the panel. Anchors and stretch determine placement when the window changes size. Save and check two window sizes.

![Image library](../images/asset-library-ru.png)

Rename, reorder, delete and apply project images. Before deleting an image in use, check all elements that reference it. Use images you have permission to use.

Page and project colors help reuse styling. Copy and paste style transfer appearance, not necessarily all logic. Glass and shadows passed local checks; extended media formats and complete animation tooling have not passed acceptance. See [status](features.md).

## Vector lines and shapes

Choose **Line**, **Polyline**, **Bézier curve** or **Polygon** from the component library. In the inspector enable **Edit points on canvas**. Square anchors mark segment endpoints; circular handles control curvature. Drag a point; Esc cancels an active drag. Choose the segment and its type, edit coordinates as percentages of the shape width/height; + appends a segment, ÷ splits it in half, − removes the selected segment. Customize stroke color/thickness, dash, cap and join; closed contours support fill. Use **Pen** on the toolbar to draw a free path; hold Shift on release to close it. Save and test Preview and the exported EXE.

### Compound shapes and masks

Select two or more unlocked closed shapes. In the context menu choose union, subtract, intersect or exclude. Subtraction cuts the bottom shape using the upper shape. One editable shape can contain holes; select the contour number in the inspector and edit its points. Undo restores the original shapes. For a mask, place a closed shape above the target, select both and apply the mask: only the interior area is visible and the top shape is hidden in the layer tree. Clear the mask to restore the visible area. Check rotation, size, Preview and EXE. Physical mouse verification remains pending.

## Glass and shadows

![Glass, background blur and shadows in a built EXE](../images/materials-glass-runtime.png)

Select a supported component, open **Glass** in the inspector and enable the translucent material. Lower layers are blurred within the shape; the component's own labels remain sharp. The effect samples launcher content, not other Windows applications.

| Property | Outcome |
| --- | --- |
| Tint and density 0–1 | Color and intensity of the translucent layer |
| Backdrop blur 0–40 | Softness of lower layers |
| Highlight/bright edge 0–1 | Surface and edge illumination |
| Optical magnification 0–1 | Slight enlargement of the underlying image |
| Reduce transparency | Solid fallback color for readability |
| Outer / inner shadow | Color, opacity, X/Y offsets and blur |
| Reset settings | Restore defaults; Undo restores the previous settings |

Supports rectangular and circular components and closed vector contours. Open lines do not support inset shadows. On unsupported graphics mode or Windows high contrast, glass automatically falls back to a solid color. This is Studio's glass-style implementation, not Apple's proprietary technology. Save and test the window at different sizes.

## Fonts and typography

![Font, gradient and spacing examples in a built EXE](../images/typography-runtime.png)

Select a label, button or input. In the inspector choose a preset, search fonts installed on the current computer, or select a project font. Refresh the installed list as needed. The sample shows Cyrillic and Latin letters. System fonts are not silently copied into the launcher; a missing font on another PC uses the preset fallback.

For a portable project select **Add TTF or OTF**, choose a file up to 4 MB and confirm the right to embed and distribute it. Studio checks the file structure and embedding flags; that does not replace the author's license review. Each file is stored once in the project; only referenced fonts are included in the exported launcher. The app loads the font privately rather than installing it into Windows. An unavailable font falls back to the preset, with an author-facing warning.

| Setting | Effect |
| --- | --- |
| Size and weight | Letter size and weight |
| Italic, underline | Text style |
| Line height | Space between lines; 0 = automatic |
| Letter spacing | −8 to 40 design units |
| Text outline | Width 0–16 and stroke color |
| Fill | Solid color or directional gradient |
| Reset | Restore default face; Undo reverts the change |

Tracking and outlines apply to labels and appropriate display text; normal editable input retains native editing. For text over 4096 characters, tracking and outline are disabled to protect performance. Check readability in Preview and the exported EXE.
## Rounded corners

Rectangular elements (buttons, images and panels, for example) have a common corner radius and four individual values in the inspector. To edit a corner on the canvas, select one unlocked element and drag the round handle inside that corner. Hold Shift to change all corners together. The radius in pixels is displayed during the drag. Escape cancels the gesture and Ctrl+Z undoes a completed change. Small elements at low zoom can still be edited in the inspector. Ellipses and freeform curves have their own shape controls.

![Individual corner handles](../images/corner-handles-en.png)

## Component states

Select an object, expand Component states in the inspector and choose a preview: normal, hover, pressed, keyboard focus, disabled, loading, success or error. Enable Override appearance only for desired states. Empty fields retain the normal appearance; disabling the override restores normal styling. Configure fill, text color, outline, outline width and opacity from 0 to 1. The ordinary object properties define its normal appearance.

Choose fade, left-to-right, right-to-left, top-to-bottom, bottom-to-top or center filling. Set a duration in milliseconds, for example 180, and easing. Zero disables motion; the system reduced-motion setting is respected. The normal style returns when the state changes. Input validation retains its own error feedback.

States do not assign actions. Loading, success and error are driven by actual data bindings, not arbitrary delays. Check behavior in Preview and the standalone EXE. Physical pointer behavior is verified separately.

![Seven configurable states and normal appearance in the test EXE](../images/component-states-en.png)

## Choosing readable text over a photo

Select text, a heading or a button; click Readable color advisor near page colors. Studio samples the authored footprint, including transparent images, gradients and lower layers. It uses a 9×9 sampled grid rather than averaging the whole image; the displayed sample is the worst contrast area. Rotation, complex masks, shadows and glass are approximate, so check Preview.

Keep the chosen text color and request a translucent backing or allow a readable light/dark replacement. The target is 4.5:1 for ordinary text and optionally 3:1 for large text. Enable application of the backing if needed. The advisor does not overwrite image, gradient or glass materials with a backing. Apply as one undoable operation. No images are sent outside the PC.

![Keeping white text and proposing a readable backing](../images/contrast-advisor-en.png)

Capture 2027-01-02, EN, dark theme; local 0.1.0-dev verification build from Preview 11 source.

## Launcher themes and shared colors

Open the theme editor in the inspector. Light and dark themes are starting examples. Add custom themes, name them, choose the default and decide whether to remember the player's selection.

1. Choose a theme, then create or select a variable. It is a shared value, such as a button color or text size.
2. Set its value for every theme. A variable can be a color, number, text or true/false. It can refer to another variable of the same type; circular references are not allowed.
3. Select an item on the canvas, open theme bindings and choose a property and a matching variable. Unbound properties keep their manual values. Removing a binding restores the base value.
4. Choose a theme in the Preview selector and open Preview. To switch in the exported launcher, create a button yourself and assign Next theme or Set theme. Studio does not add buttons automatically.

| Example | Bindable properties |
|---|---|
| Appearance color | Page background, fill, text, border |
| Size | Width, height, font, corner radius, opacity, container spacing |
| Text and visibility | Captions, show or hide an item |

The palette tool takes two opaque colors: accent and background. It proposes nine colors for text, background, surfaces, emphasis and states. The old color is on the left and the proposal is on the right. Uncheck colors to keep, then apply. Use the separate local contrast tool above for photos. Settings stay in the project; no network is involved. Data-bound text and passwords cannot be replaced with a text variable. Hands-on acceptance remains part of the final stage.

![Theme editor](../images/theme-editor-en.png)

Capture 2027-01-02, EN, dark theme; local 0.1.0-dev verification build from Preview 11 source.

![Palette suggestions with selectable colors](../images/theme-palette-en.png)

Capture 2027-01-02, EN, dark theme; local 0.1.0-dev verification build from Preview 11 source.

![Exported launcher: dark theme](../images/launcher-theme-dark.png)

![Same EXE: light theme](../images/launcher-theme-light.png)

![Same EXE: custom theme](../images/launcher-theme-ocean.png)

## Project images

1. Select an item and open Project images under Appearance.
2. Click Import files or drag files into the list. Give the group a meaningful name, such as News or Servers. Search matches names and groups.
3. Choose an image and click Apply. Studio stores a copy and links the item to the resource. The original file is no longer needed.
4. To change the image in every linked item, select the resource and click Replace file. The dialog shows the use count; replacement is a single undo operation. Used resources cannot be removed. Open the list of uses and jump to a canvas item. Images picked directly without the library are not linked to a resource.

| Format | Image handling |
|---|---|
| PNG, JPEG, BMP | Static image; PNG preserves alpha |
| GIF, TIFF | First frame/page |
| ICO | Largest stored image |
| WebP, AVIF | Requires a compatible Windows decoder |
| SVG | Safe simple path contours with solid fills and strokes; not the entire SVG specification |

File size up to 16 MiB, source up to 4096 pixels per side and 16 million pixels. Studio stores a long side of at most 1024 pixels. A page may contain 4,194,304 pixels; the library allows 128 images and 16,777,216 pixels. Reduce images or spread content across pages if necessary. Unused library resources do not ship with the exported launcher.

![Project image library with search and groups](../images/asset-library-ru.png)

## Launcher icons

Under the selected item's Appearance settings, open Icon library. There are 36 original icons in nine categories: navigation, window controls, games, servers, files, network, account, notifications and settings.

| Setting | Purpose |
|---|---|
| Search and categories | Search by Russian or English name or tags |
| Favorites | Quickly return to chosen icons |
| Color | Vector color, or retain text/original colors |
| Size and stroke | Adjust vector size and stroke, PNG keeps its original colors |
| Position | Before text, after text or icon only; text fields retain their text |
| Gap | Space between the icon and text |

To make a custom close control, add a regular button, choose Close in the icon library, then assign the close action separately. The icon does not close anything by itself. Minimize, fullscreen, launch, download and navigation work the same way. On lists, tabs and menus the component's icon is the default for its options. Separate buttons can each have different icons.

Import your own SVG or PNG with its author and license. A `*.vicons.zip` pack contains icon data only, no code or external references. Update an existing pack while retaining every used icon ID. Disabling hides a pack from the catalog without removing placed icons. Only unused custom packs may be removed. Use assets you have permission to use. The export includes only icons used on pages, together with their license information.

![Icon catalog](../images/icon-gallery-en.png)

![Icon styling controls](../images/icon-library-en.png)

Capture 2027-01-02, EN, dark theme; local 0.1.0-dev verification build from Preview 11 source.

![Icons in an actual exported EXE](../images/icon-gallery-runtime.png)

## Video and audio

Choose Video or Audio in the component list. Place it on the canvas, then select Video and audio library in its properties. Import files or drop them into the list. Set a group, search, preview playback and select Apply. Studio copies the resource into the project; the original file can be removed after import without affecting the saved project.

| Setting | Purpose |
|---|---|
| Start automatically | Play when the page opens |
| Repeat | Restart when playback ends |
| Mute | Silence video or audio |
| Volume | 0 to 100% |
| Speed | 0.25 to 4 times normal speed |
| Show controls | Play, pause, stop and the seek bar |
| Contain / cover / stretch | Fit the video into the component |

MP4 and WAV have been tested with real training files on Windows. MOV, MKV and MP3 also opened on the test Windows installation. WebM and OGG import successfully, but the available Windows decoder reported an error. Playback depends on the codec inside a file and an installed Windows decoder. Studio displays a playback error when the decoder cannot open a file. For compatibility, convert your own video to MP4 (H.264), or audio to WAV (PCM). Import and playback verify the format, size and checksum. Limits: 128 MB per file, 128 library entries and 1 GB of unique project media. Portable project templates include up to 24 MB of used media. Unused files are excluded from the launcher build.

Replacing a file in the library retains links to every component. The usage list shows the page and component; the jump button selects it. Removing a used resource is blocked until its links are cleared. Project history retains earlier copies. For a portable component containing media, use a project template rather than a single-component package.

![Video and audio library](../images/media-library-en.png)

## Component sounds

Select a component and open Component sounds. Choose an event and an existing audio file or import your own. Set volume, start/end times and fades. Select Listen, then Assign and Save. Remove clears the selected sound; save the change. Test the result in Preview before building.

| Event | When it plays |
|---|---|
| Hover | The pointer enters an enabled item |
| Click | The item is clicked |
| Request success / error | When an actual data request finishes |
| Notification | The selected sound when a notification appears in the launcher |

A single short event sound channel avoids overlap and rapid repetition. Each excerpt is limited to 30 seconds; zero volume is silent. Mute all launcher event sounds applies across the project. The launcher author is responsible for obtaining the necessary rights to distribute media.

![Component sound settings](../images/sound-editor-en.png)

Capture 2027-01-02, EN, dark theme; local 0.1.0-dev verification build from Preview 11 source.

## Timeline and motion

Select a component and open Timeline and motion. Choose a property track, enter a time in milliseconds and a value, then add a key. Give the next key a different time. Studio calculates the intermediate values. Drag a key along the track, copy and paste it at the playhead, zoom the timeline and add markers. The 50 ms snap helps align keys. Play, Pause and Stop preview the sample; the time slider shows any frame. Save, then verify the complete launcher in Preview.

| Track | Example |
|---|---|
| Offset X/Y | 0 at the start, 100 after one second |
| Scale X/Y | 1 is normal, 1.2 is 20% larger |
| Rotation | 0° at the start, 15° after one second |
| Opacity | 1 is visible, 0 is hidden |
| Easing | Linear, ease in, ease out, ease in and out |

Auto play runs the motion on page entry; Repeat starts from the beginning. Maximum duration is 120 seconds, with up to 128 keys per track. Markers flag times; wiring actions into visual logic is developed separately. Playback does not change saved coordinates or sizes. Cancel retains the earlier version. System reduced motion disables visual effects.

![Timeline](../images/motion-timeline-en.png)

Actual Timeline playback was recorded on 2027-01-02 as GIF in both languages and the dark theme. In the [product repository](https://github.com/chel38/vostok-studio), after the documentation update, open README → Training projects → Timeline recording. Built-in help renders PNG; GIF requires separate viewer support.

Capture 2027-01-02, EN, dark theme; local 0.1.0-dev verification build from Preview 11 source.

## Pointer response

In component properties, open Pointer response and light. Choose the response area (component or page), parallax depth, offset, rotation, tilt, scale, smoothing and return. Enable a dynamic highlight separately and set its color, radius and intensity. Move the pointer over the sample, then test the whole launcher in Preview. The highlight does not intercept clicks. Motion affects the visual layer rather than saved layout; the pointer outside the window is not tracked.

![Pointer response and light](../images/pointer-options-en.png)

Capture 2027-01-02, EN, dark theme; local 0.1.0-dev verification build from Preview 11 source.

## Page transitions

In page properties, open Page transition. Choose fade, slide in one of four directions, zoom or no transition. Set duration up to 3000 ms and easing. The transition runs when entering that page; navigation logic is unchanged.

![Page transition](../images/transition-options-en.png)

Capture 2027-01-02, EN, dark theme; local 0.1.0-dev verification build from Preview 11 source.

## Custom cursor

In page properties open Launcher cursor for a shared style, or Component cursor in component properties to set its hover pointer. Import PNG, a safe simple SVG or a single 32-bit CUR image. Images larger than 128×128 are resized. Enter the X and Y hotspot inside the frame and Apply. Up to 16 frames create animation with an interval of 80–1000 ms; use Up and Down to order frames. Move the pointer into the preview area. Standard cursor resets the pointer. Reduced motion uses the first frame. Windows cursor settings outside the launcher are unchanged.

![Launcher cursor](../images/cursor-editor-en.png)

Capture 2027-01-02, EN, dark theme; local 0.1.0-dev verification build from Preview 11 source.

## Global styles and inheritance

Open Global styles in the Inspector. Create a style, choose a component type and add properties: background, text, border, system font family and size, rounding, opacity, spacing, and applicable shadow/glass parameters. Values can be fixed or reference theme variables. Child styles inherit parent values and override selected properties. Cycles and incompatible values are rejected.

![Global style library](../images/global-styles-en.png)

Select an object, then Apply style. Library changes update linked objects across pages. Individual property edits are retained; reset an override or detach the object without changing its appearance. Export and import named style files. Custom project font files remain available through the font library.

## Morph transitions

Open Morph transitions in the page Inspector. Select two pages or two states on the same page, link corresponding objects, and choose duration, easing and path. Scrub to inspect the intermediate frame. A card can grow, an avatar move, and a button transform into a progress element. Compatible objects interpolate position, size, color, rounding, opacity and content; text fades between values. Runtime uses real intermediate frames, not a screenshot of the old page. Enable reverse transitions; an interrupted transition resumes from the visible geometry. System reduced motion skips the animation. Actual input and actions remain on the original components.

![Morph settings (Russian UI)](../images/morph-editor.png)

![Actual intermediate launcher frame](../images/morph-intermediate.png)

## Procedural materials

Studio draws a pattern from settings, without downloading an image. Select a canvas component, such as a rectangle or button, and open Procedural materials from the menu. If no component is selected, the material applies to the page background.

| Pattern | Example use |
| --- | --- |
| Carbon | Technical panels and game launcher background |
| Waves | Gentle background movement |
| Stars | Night background |
| Metal | Subtle cards and buttons |
| Mosaic | Geometric background |
| Energy | Highlighted rings and accents |

Choose a pattern, set three colours, scale, detail and opacity. The seed number controls variation: identical settings produce the same pattern. Motion is optional. Save to library gives the material a name. A linked library material is shared, with independent scale, opacity, angle and motion overrides. Other properties can be changed in the shared preset or an independent copy. Apply saves the settings; Close leaves the project unchanged.

![Material editor](../images/procedural-materials-en.png)

![Materials in the exported launcher](../images/procedural-launcher.png)

When motion is disabled, patterns remain still. The launcher limits animation to 12 procedural materials per page; extra materials remain still. Import normal images for photographs.

## Initial component dimensions

Double-click a component in the palette to add it, then select it on the canvas. The Inspector shows its size and applicable properties. These are initial values in layout units; ready-made templates may override them. Font size, corner radius and border apply only to components that support them.

| Component | Width × height | Font | Radius | Border |
| --- | --- | --- | --- | --- |
| List (`component.choice-list`) | 230 × 160 | 14 | 6 | 0 |
| Tabs (`component.tabs`) | 320 × 58 | 14 | 6 | 0 |
| Menu (`component.menu`) | 180 × 180 | 14 | 6 | 0 |
| Table (`component.table`) | 360 × 180 | 14 | 6 | 0 |
| Chart (`component.chart`) | 320 × 180 | 14 | 6 | 0 |
| Video (`component.video`) | 400 × 225 | 14 | 6 | 0 |
| Audio (`component.audio`) | 280 × 64 | 14 | 6 | 0 |
| Text (`component.text`) | 180 × 32 | 16 | 0 | 0 |
| Heading (`component.heading`) | 320 × 48 | 30 | 0 | 0 |
| Button (`component.button`) | 160 × 44 | 15 | 4 | 0 |
| Rectangle (`component.rectangle`) | 160 × 100 | 16 | 0 | 1 |
| Ellipse (`component.ellipse`) | 96 × 96 | 16 | 0 | 1 |
| Line (`component.line`) | 180 × 40 | 16 | 0 | 2 |
| Polyline (`component.polyline`) | 180 × 100 | 16 | 0 | 2 |
| Bézier curve (`component.vector`) | 180 × 100 | 16 | 0 | 3 |
| Polygon (`component.polygon`) | 120 × 100 | 16 | 0 | 2 |
| Image (`component.image`) | 240 × 160 | 16 | 0 | 0 |
| Panel (`component.panel`) | 320 × 200 | 16 | 0 | 1 |
| Progress bar (`component.progress`) | 240 × 24 | 16 | 0 | 1 |
| Input field (`component.input`) | 240 × 42 | 15 | 4 | 1 |
| Checkbox (`component.toggle`) | 220 × 42 | 16 | 4 | 1 |
| Slider (`component.slider`) | 240 × 36 | 16 | 4 | 1 |

### Using the components

| Component | Purpose | Configure and verify |
| --- | --- | --- |
| List | Server or news list | Add manual rows or bind a source array; configure empty state. |
| Tabs | Tab selectors | Add options and an initial selection; compare behavior in Preview. |
| Menu | Navigation menu | Set entries and their actions; check selection and navigation. |
| Table | Data rows and columns | Configure headings and rows; test narrow width. |
| Chart | Comparison of numerical values | Add labels and numeric values; check range and legibility. |
| Video | Video in the layout | Choose a local resource, playback mode and fallback image. |
| Audio | Local audio control | Choose a media library resource; configure volume and playback. |
| Text | Short caption or server status | Set typography, color and text; optionally bind a source string. |
| Heading | Page heading | Set font size, color and alignment; check wrapping in a narrow window. |
| Button | Command or navigation | Set caption, appearance, state and click action; test navigation. |
| Rectangle | Backing or frame | Set color/gradient, border, opacity, radius and dimensions. |
| Ellipse | Round indicator | Use equal width and height for a circle; configure fill and border. |
| Line | Divider | Choose stroke color and width; configure endpoints. |
| Polyline | Polyline | Configure points and stroke width; check shape bounds. |
| Bézier curve | Custom vector path | Use vector point tools; check scale and shape. |
| Polygon | Closed shape | Set points, fill and stroke; check corners. |
| Image | Logo or illustration | Select a library image, fit or cover mode, and check clipping. |
| Panel | Container for multiple objects | Configure layout mode, spacing, clipping and child items. |
| Progress bar | Numeric indicator, 0–100 | Set a training value of 50; bind a number or update it with Blueprint. |
| Input field | Nickname or other text field | Set hint and input rules; check valid and invalid input. |
| Checkbox | Settings checkbox | Choose initial state and caption; connect its change event in Blueprint. |
| Slider | Numeric setting | Set minimum, maximum, step and initial value; check extremes. |

[Interactive components](interactive-controls.md) | [Command reference](controls.md)
