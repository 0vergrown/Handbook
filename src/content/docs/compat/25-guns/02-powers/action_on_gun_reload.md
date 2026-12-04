---
title: "Action On Gun Reload (Power Type)"
description: "Runs actions when the holder starts or finishes reloading."
navigation_title: "Action On Gun Reload"
---

Runs actions when the holder starts or finishes reloading one of the matching guns. It runs on the server.

Type ID: `apoli:action_on_gun_reload`

> [!NOTE]
> This type needs [Vic's Point Blank](https://modrinth.com/mod/vics-point-blank) or [Timeless and Classics Zero](https://modrinth.com/mod/timeless-and-classics-zero) and doesn't exist without one of them.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gun` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Guns to match. For Point Blank this is the gun's item ID, such as `pointblank:glock17`, and for TACZ the gun ID from its gun pack, such as `tacz:ak47`. Without it, every gun matches. |
| `gun_type` | [String](/docs/datapack/data-types/string) or [Array](/docs/datapack/data-types/array) of Strings | _optional_ | Gun types to match: `pistol` or `rifle` for Point Blank, and the type from the gun pack for TACZ, such as `pistol`, `rifle` or `sniper`. Without it, every type matches. |
| `when` | [String](/docs/datapack/data-types/string) | `"start"` | `start` runs when the reload begins, and `finish` when it ends with rounds loaded. A reload that's cut short doesn't finish. |
| `entity_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the holder. |
| `item_action` | [Item Action Type](/docs/datapack/item-actions) | _optional_ | Runs on the gun. |

## Examples

```json
{
  "type": "apoli:action_on_gun_reload",
  "when": "finish",
  "entity_action": { "type": "apoli:apply_effect", "effect": { "effect": "minecraft:speed", "duration": 60, "amplifier": 1 } }
}
```

Each finished reload gives the holder three seconds of Speed II.
