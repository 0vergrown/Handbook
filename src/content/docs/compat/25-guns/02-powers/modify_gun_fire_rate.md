---
title: "Modify Gun Fire Rate (Power Type)"
description: "Changes how fast the holder's guns fire."
navigation_title: "Modify Gun Fire Rate"
---

Changes the rounds per minute of the guns the holder fires. On TACZ the change applies to the time between shots on both the client and the server, and on Point Blank to the timing the client uses.

Type ID: `apoli:modify_gun_fire_rate`

> [!NOTE]
> This type needs [Vic's Point Blank](https://modrinth.com/mod/vics-point-blank) or [Timeless and Classics Zero](https://modrinth.com/mod/timeless-and-classics-zero) and doesn't exist without one of them.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gun` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Guns to match. For Point Blank this is the gun's item ID, such as `pointblank:glock17`, and for TACZ the gun ID from its gun pack, such as `tacz:ak47`. Without it, every gun matches. |
| `gun_type` | [String](/docs/datapack/data-types/string) or [Array](/docs/datapack/data-types/array) of Strings | _optional_ | Gun types to match: `pistol` or `rifle` for Point Blank, and the type from the gun pack for TACZ, such as `pistol`, `rifle` or `sniper`. Without it, every type matches. |
| `modifier` | [Attribute Modifier](/docs/datapack/data-types/attribute-modifier) | _optional_ | A modifier to apply. |
| `modifiers` | [Array](/docs/datapack/data-types/array) of [Attribute Modifiers](/docs/datapack/data-types/attribute-modifier) | _optional_ | Modifiers to apply. |

## Examples

```json
{
  "type": "apoli:modify_gun_fire_rate",
  "modifier": { "operation": "multiply_base_multiplicative", "value": 0.5 }
}
```

The holder's guns fire half again as fast.

```json
{
  "type": "apoli:modify_gun_fire_rate",
  "condition": { "type": "apoli:resource", "resource": "my_pack:adrenaline", "comparison": ">", "compare_to": 0 },
  "modifiers": [
    { "operation": "multiply_base_multiplicative", "value": 1 },
    { "operation": "max_base", "value": 900 }
  ]
}
```

While the holder has adrenaline, their guns fire twice as fast, up to 900 rounds per minute.
