# Blueprint: logic without writing code

Project author: chel38. Version 0.1.0-dev, development build. [Русский](../ru/blueprint.md) | [Contents](README.md)

**Verification status:** the Blueprint editor window is absent from the currently verified development base. The screen actions and screenshots below are not verified for that base; acceptance remains open.

Blueprint is a diagram of actions. Instead of writing a long script, connect blocks (nodes) that perform individual actions.

![Blueprint editor](../images/blueprint-editor-ru.png)

## Editor controls

| Button | Purpose |
|---|---|
| Add node | Choose a block |
| Undo / redo | Reverse or repeat an edit |
| Delete | Remove selected node |
| Group / ungroup | Organize nodes visually |
| True | A yes/true condition |
| Apply parameters | Save selected node parameters |
| Save | Save graph |
| Cancel | Close without saving |

## Example: check before acting

Create a training project with a button and save it. Open Blueprint from Tools. Choose the button event, then add a condition and actions from the available list. Connect the event output to the condition input, connect the true branch to a success action and the other to error handling. Save and run the Blueprint preview. Use fixture values instead of a live server address.

```mermaid
flowchart TD
    A["Button click"] --> B{"Condition satisfied?"}
    B -->|Yes| C["Action"]
    B -->|No| D["Show a message"]
```

![Execution trace](../images/blueprint-trace-ru.png)

Inspect which node ran and where it failed. Close the trace, change the condition and repeat. Node color and position help navigate; inspect values as well as appearance.

Hybrid mode combines graphs and C# in the user project. Contracts are described in [C# and SDK](code-and-build.md). Do not run unknown code. The complete node library, advanced loops and error handling, hybrid debugging and real-game tests still require acceptance. This example is not a guarantee of public release availability.
