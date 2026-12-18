---
title: "Prevent Feature Render (Power Type)"
description: "Hides feature layers, such as a sheep's wool or worn armor, on the entity that has the power."
navigation_title: "Prevent Feature Render"
---

Hides one or more of the vanilla feature renderers on the entity that has the power. Feature renderers draw the extra layers on top of an entity's base model, like worn armor, a held item, a cape or a sheep's wool.

Type ID: `apoli:prevent_feature_render`

## Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `feature` | [String](/docs/datapack/data-types/string) | _optional_ | A single feature name to hide, merged into `features`. |
| `features` | [Array](/docs/datapack/data-types/array) of [String](/docs/datapack/data-types/string) | _optional_ | The feature names to hide. Leave out both fields to hide every feature layer. |
| `bientity_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | If set, the layers are only hidden from viewers that pass this condition. The actor is the viewer, and the target is the entity that has the power. |

## Feature names

A name matches its class and every subclass, so `held_item` also covers the player's own item layer, and `eyes` covers spider, enderman, phantom and breeze eyes at once.

| Name | Hides |
|------|-------|
| `armor` | worn armor on humanoid mobs and players |
| `armor_head` | the worn helmet only, leaving other head items to `head` |
| `armor_chest` | the worn chestplate |
| `armor_legs` | the worn leggings |
| `armor_feet` | the worn boots |
| `cape` | the player cape (and the elytra texture slot) |
| `cat_collar` | a tamed cat's collar |
| `creeper_power` | the charged creeper swirl |
| `deadmau5` | the deadmau5 ears easter egg |
| `dolphin_held_item` | an item a dolphin is carrying |
| `drowned_overlay` | the drowned's outer layer |
| `elytra` | worn elytra wings |
| `enderman_block` | the block an enderman is carrying |
| `energy_swirl_overlay` | charged and powered swirl overlays |
| `eyes` | glowing eye overlays (spider, enderman, phantom, breeze, warden) |
| `fox_held_item` | an item a fox is carrying |
| `head` | anything worn in the head slot (skulls, pumpkins, blocks) |
| `held_item` | items held in either hand |
| `horse_armor` | horse armor |
| `horse_marking` | a horse's coat markings |
| `iron_golem_crack` | iron golem damage cracks |
| `iron_golem_flower` | the poppy an iron golem holds |
| `llama_decor` | a llama's carpet |
| `mooshroom_mushroom` | mooshroom mushrooms |
| `panda_held_item` | an item a panda is holding |
| `saddle` | saddles |
| `sheep_wool` | a sheep's wool coat |
| `shoulder_parrot` | parrots sitting on a player's shoulders |
| `shulker_head` | the shulker head |
| `skeleton_clothing` | the stray's icy overlay |
| `slime_overlay` | the slime's translucent outer cube |
| `snowman_pumpkin` | the snow golem's pumpkin |
| `stuck_arrows` | arrows stuck in the entity |
| `stuck_objects` | anything stuck in the entity (arrows and bee stingers) |
| `stuck_stingers` | bee stingers stuck in the entity |
| `trident_riptide` | the riptide spin attack swirl |
| `tropical_fish_color` | tropical fish patterns |
| `villager_clothing` | villager profession clothing |
| `villager_held_item` | an item a villager is holding |
| `witch_item` | the potion a witch holds |
| `wither_armor` | the wither's armor |
| `wolf_armor` | wolf armor |
| `wolf_collar` | a tamed wolf's collar |
| `breeze_wind` | the breeze's wind body |

> [!NOTE]
> A name the game doesn't recognise never matches anything, and the power still loads. If a layer won't disappear, check the spelling against this table.

## Examples

Hide the worn armor, the held item and the elytra:

```json
{
    "type": "apoli:prevent_feature_render",
    "features": [
        "armor",
        "held_item",
        "elytra"
    ]
}
```

Hide the armor and held item from everyone except scoreboard teammates:

```json
{
    "type": "apoli:prevent_feature_render",
    "features": [
        "armor",
        "held_item"
    ],
    "bientity_condition": {
        "type": "apoli:same_team",
        "inverted": true
    }
}
```

Hide every feature layer while sneaking, leaving only the bare model:

```json
{
    "type": "apoli:prevent_feature_render",
    "condition": {
        "type": "apoli:sneaking"
    }
}
```
