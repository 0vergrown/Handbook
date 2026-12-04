---
title: "Prevent Gun Melee (Power Type)"
description: "Stops the holder's melee attacks with TACZ guns."
navigation_title: "Prevent Gun Melee"
---

Stops the holder from making melee attacks with the matching guns, such as a bayonet thrust or a stock bash.

Type ID: `apoli:prevent_gun_melee`

> [!NOTE]
> This type needs [Timeless and Classics Zero](https://modrinth.com/mod/timeless-and-classics-zero) and doesn't exist without it. Point Blank guns have no melee attack Apoli can hook, so it only covers TACZ guns.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gun` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Guns to match. For Point Blank this is the gun's item ID, such as `pointblank:glock17`, and for TACZ the gun ID from its gun pack, such as `tacz:ak47`. Without it, every gun matches. |
| `gun_type` | [String](/docs/datapack/data-types/string) or [Array](/docs/datapack/data-types/array) of Strings | _optional_ | Gun types to match: `pistol` or `rifle` for Point Blank, and the type from the gun pack for TACZ, such as `pistol`, `rifle` or `sniper`. Without it, every type matches. |
| `message` | [Text Component](/docs/datapack/data-types/text-component) | _optional_ | Shown above the hotbar each time the power stops the holder. |

## Examples

```json
{
  "type": "apoli:prevent_gun_melee",
  "gun_type": "sniper"
}
```

The holder can't make melee attacks with sniper rifles.
