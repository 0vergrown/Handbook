---
title: "Action On Gun Block Hit (Power Type)"
description: "Runs actions where the holder's bullets hit a block."
navigation_title: "Action On Gun Block Hit"
---

Runs actions on the server where a bullet or projectile from one of the holder's guns hits a block.

Type ID: `apoli:action_on_gun_block_hit`

> [!NOTE]
> This type needs [Vic's Point Blank](https://modrinth.com/mod/vics-point-blank) or [Timeless and Classics Zero](https://modrinth.com/mod/timeless-and-classics-zero) and doesn't exist without one of them.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gun` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Guns to match. For Point Blank this is the gun's item ID, such as `pointblank:glock17`, and for TACZ the gun ID from its gun pack, such as `tacz:ak47`. Without it, every gun matches. |
| `gun_type` | [String](/docs/datapack/data-types/string) or [Array](/docs/datapack/data-types/array) of Strings | _optional_ | Gun types to match: `pistol` or `rifle` for Point Blank, and the type from the gun pack for TACZ, such as `pistol`, `rifle` or `sniper`. Without it, every type matches. |
| `block_action` | [Block Action Type](/docs/datapack/block-actions) | _optional_ | Runs on the block that was hit. |
| `entity_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the holder. |
| `block_condition` | [Block Condition Type](/docs/datapack/block-conditions) | _optional_ | The block must pass this for the actions to run. |

## Examples

```json
{
  "type": "apoli:action_on_gun_block_hit",
  "block_condition": { "type": "apoli:in_tag", "tag": "minecraft:impermeable" },
  "block_action": { "type": "apoli:break_block", "drop_loot": false }
}
```

The holder's bullets shatter glass and other glass-like blocks they hit.

```json
{
  "type": "apoli:action_on_gun_block_hit",
  "gun": "pointblank:m32mgl",
  "block_action": { "type": "apoli:explode", "power": 2, "destruction_type": "none" }
}
```

The holder's grenade launcher rounds go off with an extra blast that doesn't break blocks.
