---
title: "Slider (Entity Condition Type)"
description: "Compares the value of a slider in one of the entity's apoli:gui menus."
navigation_title: "Slider"
---

Compares the value of a [slider](/docs/datapack/data-types/gui-slider) in one of the entity's [apoli:gui](/docs/datapack/powers/gui) menus with a number.

Type ID: `apoli:slider`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gui` | [Identifier](/docs/datapack/data-types/identifier) | _required_ | The GUI power's ID, or the `id` set on it. |
| `slider` | [String](/docs/datapack/data-types/string) | _required_ | The `id` of the slider in that menu. |
| `comparison` | [Comparison](/docs/datapack/data-types/comparison) | _required_ | How the slider's value is compared with `compare_to`. |
| `compare_to` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | _required_ | The number the value is compared with. |

While the menu is open, the condition reads the slider as the player is moving it. While it is closed, it reads the saved value if the menu's `memory` is on, and the slider's `start_value` otherwise. The condition fails when the entity doesn't have the GUI power or the menu has no slider with that `id`.

> [!NOTE]
> Saved values live on the server. On the client the condition only sees a menu the player has open, and reads `start_value` the rest of the time.

## Examples

```json
"condition": {
	"type": "apoli:slider",
	"gui": "example:settings",
	"slider": "volume",
	"comparison": ">=",
	"compare_to": 50
}
```

This passes while the `volume` slider in the `example:settings` menu is at 50 or more.
