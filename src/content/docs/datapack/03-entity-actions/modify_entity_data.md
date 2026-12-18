---
title: "Modify Entity Data (Entity Action Type)"
description: "Changes one piece of an entity's data, such as whether it has gravity, its name or its variant."
navigation_title: "Modify Entity Data"
aliases: ["set_entity_data", "change_entity_data", "set_no_gravity", "set_gravity"]
---

Changes one piece of an entity's data, such as whether it has gravity, what it's called, or which coat or color it has. It works on any entity, living or not.

Type ID: `apoli:modify_entity_data`

> [!NOTE]
> `apoli:set_entity_data` and `apoli:change_entity_data` are plain renames of this action. `apoli:set_no_gravity` and `apoli:set_gravity` are shortcuts that fill in `data: no_gravity`, so you only give (or leave out) `value`.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | [String](/docs/datapack/data-types/string) | _required_ | Which property to change (see the list below). |
| `value` | [Boolean](/docs/datapack/data-types/boolean), [Float](/docs/datapack/data-types/float), [String](/docs/datapack/data-types/string) or [Text Component](/docs/datapack/data-types/text-component) | _optional_ | The new value. For a boolean property, leaving `value` out flips the current state. For a number property, `variant` or `color`, leaving it out does nothing, and for `custom_name` it removes the name. |

## `data` values

| `data` | Type | Property |
| --- | --- | --- |
| `no_gravity` | boolean | Whether the entity ignores gravity. |
| `invulnerable` | boolean | Whether the entity is invulnerable. |
| `silent` | boolean | Whether the entity is silent. |
| `glowing` | boolean | Whether the entity has the glowing outline. |
| `invisible` | boolean | Whether the entity is invisible. |
| `custom_name_visible` | boolean | Whether the entity's custom name is always shown. |
| `no_ai` | boolean | Whether the mob's AI is turned off (mobs only). |
| `fall_distance` | number | The fall distance built up so far. |
| `air` | number | Remaining air, in ticks. |
| `fire_ticks` | number | Remaining fire, in ticks. |
| `custom_name` | text | The entity's custom name, as a [Text Component](/docs/datapack/data-types/text-component). A villager's custom name is also the title of its trading screen. |
| `variant` | string | The look of an entity that comes in variants: axolotls, cats, foxes, frogs, horses, llamas, mooshrooms, parrots, rabbits, tropical fish, villagers and zombie villagers (their biome type), wolves, shulkers, paintings and boats. |
| `color` | string | A sheep's wool, the collar of a wolf or cat, or a shulker's shell. |

`variant` and `color` take `"next"` or `"previous"` to step through the options in order, `"random"` for a different option at random, or the name of one option, such as `"tabby"` or `"minecraft:tabby"` for a cat, `"snow"` for a fox, `"desert"` for a villager or `"light_blue"` for a sheep. Entities without the property are left alone. A few entities have extra rules:

- Paintings only switch between motifs of the same size, so they keep fitting their wall.
- Rabbits skip the killer bunny when stepping or picking at random. Name it with `"evil"` to get it.
- Shulkers accept `color` and `variant` alike, and `"none"` gives back the default shell.

The `entity_data` field of [apoli:modify_entity_render](/docs/datapack/powers/modify_entity_render) takes the same `data` and `value` fields to set how an entity looks to one player, without changing the real entity.

## Examples

```json
"entity_action": {
    "type": "apoli:modify_entity_data",
    "data": "no_gravity",
    "value": true
}
```

This makes the entity ignore gravity. With the `apoli:set_no_gravity` alias, the same thing is:

```json
"entity_action": {
   "type":"apoli:set_no_gravity",
   "value":true
}
```

Leave `value` out and it toggles gravity instead.

```json
"entity_action": {
    "type": "apoli:modify_entity_data",
    "data": "fire_ticks",
    "value": 100
}
```

This sets the entity on fire for 5 seconds.

```json
"bientity_action": {
    "type": "apoli:target_action",
    "action": {
        "type": "apoli:modify_entity_data",
        "data": "variant",
        "value": "next"
    }
}
```

Each run moves the target on to its next variant, so hitting a cat again and again cycles it through every coat.

```json
"entity_action": {
    "type": "apoli:modify_entity_data",
    "data": "color",
    "value": "random"
}
```

A sheep gets a random new wool color, never the one it already has.

```json
"entity_action": {
    "type": "apoli:modify_entity_data",
    "data": "custom_name",
    "value": {
        "translate": "entity.example.wandmaker",
        "color": "gold"
    }
}
```

This gives the entity a translated name in gold. On a villager, its trading screen shows the same name.
