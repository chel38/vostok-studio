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
