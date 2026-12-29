# Properties and appearance

Project author: chel38. Version 0.1.0-dev, development build. [Русский](../ru/appearance.md) | [Contents](README.md)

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
| PNG | up to 512×512 and 2 MB for PNG picker | Element image |
| Cover, contain, stretch | same PNG | Cropping, proportions or distortion |

![Panel and grid settings](../images/panel-grid-crop.png)

A panel contains elements. Free layout leaves positions independent, row places them horizontally, column vertically, grid in cells. Clipping children prevents overflow beyond the panel. Anchors and stretch determine placement when the window changes size. Save and check two window sizes.

![Image library](../images/image-library.png)

Rename, reorder, delete and apply project images. Before deleting an image in use, check all elements that reference it. Use images you have permission to use.

Page and project colors help reuse styling. Copy and paste style transfer appearance, not necessarily all logic. Liquid Glass, extended media formats and complete animation tooling have not passed acceptance. See [status](features.md).
