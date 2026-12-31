# Lesson 2. Launcher from a template

Project author: chel38.

[Русский](../ru/template-first.md) | [Contents](README.md) | [Versions](features.md)

Version: 0.1.0-dev, development build. No public release yet. [Feature status](features.md).

Goal: customize a starter layout and check navigation without programming.

![Sample layout in Studio](../images/studio-en-light.png)

| Step | Action | Expected result |
| --- | --- | --- |
| 1 | Create `TemplateLauncher` using an available template | A populated canvas opens |
| 2 | Change the project title and Home button text | Changes appear on the canvas |
| 3 | Choose backgrounds and button colors in Inspector | Appearance updates |
| 4 | Set a transition to another page and check it | Target page opens |
| 5 | Save and reopen the project | Text, colors and transitions persist |

The [practice course](practice.md) covers templates and reusable objects. Continue with the [from-scratch lesson](from-scratch.md).

## What a custom visual template retains

Master pages, content slots, themes and global styles, window shape, Morph routes and local overrides are saved with the template. Instantiation remaps references to fresh IDs; the source project is unchanged. Multi-page workspace positions remain editor-only and are not compiled into the launcher. Arbitrary user C# and full hybrid modules require separate project export.
