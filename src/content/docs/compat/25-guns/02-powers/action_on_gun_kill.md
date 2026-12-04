---
title: "Action On Gun Kill (Power Type)"
description: "Runs actions on each entity the holder kills with a gun."
navigation_title: "Action On Gun Kill"
---

Runs a bi-entity action on each entity the holder kills with a gun, with the holder as the actor and the entity that died as the target. It runs on the server.

Type ID: `apoli:action_on_gun_kill`

> [!NOTE]
> This type needs [Vic's Point Blank](https://modrinth.com/mod/vics-point-blank) or [Timeless and Classics Zero](https://modrinth.com/mod/timeless-and-classics-zero) and doesn't exist without one of them.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gun` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Guns to match. For Point Blank this is the gun's item ID, such as `pointblank:glock17`, and for TACZ the gun ID from its gun pack, such as `tacz:ak47`. Without it, every gun matches. |
| `gun_type` | [String](/docs/datapack/data-types/string) or [Array](/docs/datapack/data-types/array) of Strings | _optional_ | Gun types to match: `pistol` or `rifle` for Point Blank, and the type from the gun pack for TACZ, such as `pistol`, `rifle` or `sniper`. Without it, every type matches. |
| `headshot` | [Boolean](/docs/datapack/data-types/boolean) | _optional_ | `true` only counts headshots and `false` only body shots. Without it, both count. |
| `bientity_action` | [Bi-entity Action Type](/docs/datapack/bientity-actions) | _optional_ | Runs with the holder as the actor and the entity as the target. |
| `bientity_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | The action only runs when this passes, with the same actor and target. |

## Examples

```json
{
  "type": "apoli:action_on_gun_kill",
  "bientity_action": {
    "type": "apoli:actor_action",
    "action": { "type": "apoli:refill_ammo", "amount": 2 }
  }
}
```

Every gun kill loads two rounds back into the holder's gun.
