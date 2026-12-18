---
title: "Set Health (Entity Action Type)"
description: "Sets the entity's health to an exact amount."
navigation_title: "Set Health"
---

Sets the entity's health to an exact amount. The amount is capped at the entity's maximum health, and an amount of `0` or less kills the entity.

Type ID: `apoli:set_health`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `health` | [Expression](/docs/datapack/data-types/expression) | _required_ | The health to set, in health points, where two points make one heart. The expression is evaluated against the entity. |

An amount of `0` or less kills the entity with generic damage, so a totem of undying still saves it and a player in creative mode takes no damage. Entities without health, such as items and arrows, are left alone, and so is an entity that is already dying. Use [apoli:heal](/docs/datapack/entity-actions/heal) or [apoli:damage](/docs/datapack/entity-actions/damage) to change health by an amount instead of setting it.

## Examples

```json
"entity_action": {
    "type": "apoli:set_health",
    "health": 10
}
```

This sets the entity's health to 10 points, which is five hearts.

```json
"entity_action": {
    "type": "apoli:set_health",
    "health": "max_health / 2"
}
```

This sets the entity's health to half of its maximum health.
