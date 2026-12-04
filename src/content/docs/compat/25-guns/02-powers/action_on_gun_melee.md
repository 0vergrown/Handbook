---
title: "Action On Gun Melee (Power Type)"
description: "Runs actions on the holder's melee attacks with TACZ guns."
navigation_title: "Action On Gun Melee"
---

Runs actions each time the holder makes a melee attack with one of the matching guns. It runs on the server.

Type ID: `apoli:action_on_gun_melee`

> [!NOTE]
> This type needs [Timeless and Classics Zero](https://modrinth.com/mod/timeless-and-classics-zero) and doesn't exist without it. Point Blank guns have no melee attack Apoli can hook, so it only covers TACZ guns.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gun` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Guns to match. For Point Blank this is the gun's item ID, such as `pointblank:glock17`, and for TACZ the gun ID from its gun pack, such as `tacz:ak47`. Without it, every gun matches. |
| `gun_type` | [String](/docs/datapack/data-types/string) or [Array](/docs/datapack/data-types/array) of Strings | _optional_ | Gun types to match: `pistol` or `rifle` for Point Blank, and the type from the gun pack for TACZ, such as `pistol`, `rifle` or `sniper`. Without it, every type matches. |
| `entity_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the holder. |
| `item_action` | [Item Action Type](/docs/datapack/item-actions) | _optional_ | Runs on the gun. |

## Examples

```json
{
  "type": "apoli:action_on_gun_melee",
  "entity_action": { "type": "apoli:play_sound", "sound": "minecraft:entity.player.attack.strong" }
}
```

Every melee attack with a gun plays the strong attack sound.
