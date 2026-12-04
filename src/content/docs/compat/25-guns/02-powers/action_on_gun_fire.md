---
title: "Action On Gun Fire (Power Type)"
description: "Runs actions on each shot the holder fires."
navigation_title: "Action On Gun Fire"
---

Runs actions on the server each time the holder fires one of the matching guns, once per shot. A shotgun blast counts as one shot, however many pellets it fires.

Type ID: `apoli:action_on_gun_fire`

> [!NOTE]
> This type needs [Vic's Point Blank](https://modrinth.com/mod/vics-point-blank) or [Timeless and Classics Zero](https://modrinth.com/mod/timeless-and-classics-zero) and doesn't exist without one of them.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gun` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Guns to match. For Point Blank this is the gun's item ID, such as `pointblank:glock17`, and for TACZ the gun ID from its gun pack, such as `tacz:ak47`. Without it, every gun matches. |
| `gun_type` | [String](/docs/datapack/data-types/string) or [Array](/docs/datapack/data-types/array) of Strings | _optional_ | Gun types to match: `pistol` or `rifle` for Point Blank, and the type from the gun pack for TACZ, such as `pistol`, `rifle` or `sniper`. Without it, every type matches. |
| `entity_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the holder. |
| `item_action` | [Item Action Type](/docs/datapack/item-actions) | _optional_ | Runs on the gun that fired. |

## Examples

```json
{
  "type": "apoli:action_on_gun_fire",
  "entity_action": {
    "type": "apoli:change_resource",
    "resource": "my_pack:heat",
    "change": 1
  }
}
```

Each shot adds a point of heat to the holder.

```json
{
  "type": "apoli:action_on_gun_fire",
  "gun": "tacz:m870",
  "entity_action": {
    "type": "apoli:add_velocity",
    "vector": "look * -0.4"
  }
}
```

Each shotgun blast pushes the holder backwards, away from where they aim.
