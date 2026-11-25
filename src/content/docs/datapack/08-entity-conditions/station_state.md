---
title: "Station State (Entity Condition Type)"
description: "Checks what one of the player's furnace or brewing stand powers is doing."
navigation_title: "Station State"
---

Checks what one of the player's [apoli:furnace](/docs/datapack/powers/furnace) or [apoli:brewing_stand](/docs/datapack/powers/brewing_stand) powers is doing, such as whether it is burning or has finished items waiting.

Type ID: `apoli:station_state`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `power` | [Identifier](/docs/datapack/data-types/identifier) | _required_ | The station power to check. |
| `state` | [String](/docs/datapack/data-types/string) | `"lit"` | What to check: `lit`, `working`, `has_input`, `has_fuel` or `has_output`. |

| `state` | Furnace | Brewing stand |
| --- | --- | --- |
| `lit` | It is burning. | It has brews of fuel left. |
| `working` | An item is cooking. | A brew is in progress. |
| `has_input` | The input slot holds something. | The ingredient slot holds something. |
| `has_fuel` | The fuel slot holds something. | The fuel slot holds something. |
| `has_output` | The result slot holds something. | At least one bottle slot holds something. |

The condition is false for entities that aren't players and for a power the player doesn't have. A station's state only exists on the server, so the condition is also false where the client checks it, such as on an overlay or a model.

## Example

```json
"condition": {
    "type": "apoli:station_state",
    "power": "example:pocket_furnace",
    "state": "has_output"
}
```

Passes while the player's `example:pocket_furnace` has cooked items waiting in its result slot.
