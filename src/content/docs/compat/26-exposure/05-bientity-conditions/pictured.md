---
title: "Pictured (Bi-Entity Condition Type)"
description: "Checks whether the target is in the Exposure picture the actor holds."
navigation_title: "Pictured"
---

Checks whether the target is in the picture the actor holds.

Type ID: `apoli:pictured`

> [!NOTE]
> This type needs [Exposure](https://modrinth.com/mod/exposure) and doesn't exist without it.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `slot` | [Item Slot](/docs/datapack/data-types/item-slot) | `"weapon.mainhand"` | The slot of the actor's picture, which can be a photograph, stacked photographs or developed film. Stacks use their first photograph and developed film its newest frame. |

## Examples

```json
"bientity_condition": {
  "type": "apoli:pictured"
}
```

This passes when the target appears in the photograph in the actor's main hand.
