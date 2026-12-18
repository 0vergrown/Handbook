---
title: "Modify Entity Render (Power Type)"
description: "Shows other entities as a different entity, but only to the player that has the power."
navigation_title: "Modify Entity Render"
aliases: ["perceive_as"]
---

Shows other entities as a different entity, but only to the player that has the power. A creeper can look like a chicken to one player while everyone else still sees a creeper.

Type ID: `apoli:modify_entity_render` (alias `apoli:perceive_as`)

The shown entity copies the real one's position, rotation, walk animation, swings, hurt flash and fire. Only the look changes. The hitbox, sounds, name tag and behaviour all stay the real entity's, so a creeper shown as a chicken still hisses and explodes.

The look comes from vanilla entity data. `entity_type` picks the entity, and `nbt` and `entity_data` set how it looks, such as a horse's coat or a sheep's wool. `nbt` takes the same tag as `/summon`, and `entity_data` takes the `data` and `value` fields of [apoli:modify_entity_data](/docs/datapack/entity-actions/modify_entity_data). They're applied in that order.

`powers` lends render powers to the shown entity, so it can have a [custom model](/docs/datapack/powers/custom_model_render), a [color](/docs/datapack/powers/model_color) or [hidden model parts](/docs/datapack/powers/modify_model_parts). List the IDs of powers defined in any data pack. They don't have to be granted to anyone, and only the player with this power sees them. A lent power's `condition` is checked against the shown entity. Only powers that change how an entity is drawn do anything there.

In `bientity_condition`, the actor is the player with the power and the target is the entity being looked at. When several of these powers match the same entity, the first one wins.

> [!WARNING]
> `condition`, `entity_condition` and `bientity_condition` are checked on the client, once per tick for each entity on screen. Only conditions the client can answer work: the world and time, entity flags and pose, equipment, `apoli:power_active`, resources and cooldowns. `apoli:command`, `apoli:advancement`, `apoli:scoreboard`, `apoli:stat` and `apoli:predicate` read as `false` there.

> [!NOTE]
> The shown entity is built once, when an entity starts to match. Without `entity_type` it copies the real entity's data at that moment, so later changes such as shearing a sheep show up only after the entity stops matching and matches again. Nothing can be shown as a player, and a player matched by a power without `entity_type` looks unchanged.

## Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `entity_condition` | [Entity Condition Type](/docs/datapack/entity-conditions) | _optional_ | If set, only entities that pass this condition are changed. |
| `bientity_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | If set, an entity is only changed when this condition passes. The actor is the player with the power, and the target is the entity being looked at. |
| `entity_type` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | The entity to show instead, such as `minecraft:chicken`. If left out, the entity keeps its own type and copies its own data, which is useful with `powers` or `entity_data`. |
| `nbt` | [NBT](/docs/datapack/data-types/nbt) | _optional_ | Entity data merged into the shown entity, as with `/summon`. |
| `entity_data` | Object or array of objects | _optional_ | One or more changes in the shape of [apoli:modify_entity_data](/docs/datapack/entity-actions/modify_entity_data): a `data` field and a `value` field, such as `{"data": "variant", "value": "brown"}`. |
| `powers` | Array of [Identifiers](/docs/datapack/data-types/identifier) | _optional_ | IDs of render powers the shown entity has, as seen by the player with this power. |

## Examples

```json title="data/example/powers/chicken_creepers.json"
{
    "type": "apoli:modify_entity_render",
    "entity_condition": {
        "type": "apoli:entity_type",
        "entity_type": "minecraft:creeper"
    },
    "entity_type": "minecraft:chicken"
}
```

This makes every creeper look like a chicken to the player with the power.

```json title="data/example/powers/cow_horses.json"
{
    "type": "apoli:perceive_as",
    "entity_condition": {
        "type": "apoli:entity_type",
        "entity_type": "minecraft:cow"
    },
    "entity_type": "minecraft:horse",
    "entity_data": {
        "data": "variant",
        "value": "brown"
    }
}
```

This shows cows as brown horses. Without `entity_data` they'd be white, the default horse coat.

```json title="data/example/powers/blue_sheep.json"
{
    "type": "apoli:modify_entity_render",
    "entity_condition": {
        "type": "apoli:entity_type",
        "entity_type": "minecraft:zombie"
    },
    "entity_type": "minecraft:sheep",
    "nbt": {
        "Color": 11
    }
}
```

This shows zombies as blue sheep, setting the wool color with the same `Color` tag `/summon` uses.

```json title="data/example/powers/slime_pigs.json"
{
    "type": "apoli:modify_entity_render",
    "entity_condition": {
        "type": "apoli:entity_type",
        "entity_type": "minecraft:pig"
    },
    "powers": [
        "example:slime_model"
    ]
}
```

```json title="data/example/powers/slime_model.json"
{
    "type": "apoli:custom_model_render",
    "hidden": true,
    "mode": "geometry",
    "model_location": "example:slime",
    "texture_location": "example:textures/entity/slime.png"
}
```

The first power keeps pigs as pigs but lends them the second power, so the player with it sees each pig with the custom slime model. The second power is never granted, and `hidden` keeps it out of power lists.
