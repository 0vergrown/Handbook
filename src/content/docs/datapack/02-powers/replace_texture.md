---
title: "Replace Texture (Power Type)"
description: "Swaps textures for others, on what the holder sees or on how the holder looks to everyone."
navigation_title: "Replace Texture"
---

Swaps textures for other textures while the power applies. It works on anything drawn from a texture: blocks in the world, items, entities, particles and GUI sprites. By default only the holder sees the change, so two players can look at the same block and see different things.

Type ID: `apoli:replace_texture`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `textures` | [Object](/docs/datapack/data-types/object) | _optional_ | Swaps that always apply. Each key says what to replace and each value says what to use instead, as described under [Keys and values](#keys-and-values). |
| `rules` | [Array](/docs/datapack/data-types/array) of [Objects](/docs/datapack/data-types/object) | _optional_ | Swaps that only apply to some things. Each rule is described below. |
| `seen_by` | [String](/docs/datapack/data-types/string) | `"holder"` | `holder` changes what the holder sees, everywhere. `everyone` changes how the holder looks to every player: the holder itself and the items it holds or wears. Blocks in the world only change for `holder`. |
| `priority` | [Integer](/docs/datapack/data-types/integer) | `0` | When several of these powers change the same texture, the one with the highest priority wins. |
| `overlay` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Draws the new texture over the old one instead of replacing it, so the old texture shows wherever the new one is transparent. |
| `see_through` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Whether you can see through a solid block where its new texture is transparent, as you can with glass. With `false`, those pixels show as a solid colour, usually black. |

The power needs `textures`, `rules` or both.

Each rule is an object with these fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `textures` | [Object](/docs/datapack/data-types/object) | _required_ | The swaps, written the same way as the top-level `textures`. |
| `item_condition` | [Item Condition Type](/docs/datapack/item-conditions) | _optional_ | The swaps only apply to items that pass. |
| `block_condition` | [Block Condition Type](/docs/datapack/block-conditions) | _optional_ | The swaps only apply to blocks that pass. It can't be used together with the other two conditions. |
| `bientity_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | The swaps only apply to entities that pass, and to the items they hold or wear. The actor is the holder and the target is the entity being drawn. |

## Keys and values

A key can be one of four things:

| Key | Example | What it replaces |
| --- | --- | --- |
| A block or item ID | `minecraft:oak_log` | Every texture of that block's or item's model. |
| A tag | `#minecraft:wool` | Every texture of every block or item in the tag. |
| A texture ID | `minecraft:block/oak_planks` | That one texture, wherever it is drawn. A texture ID has a `/` in its path, which is how it differs from a block or item ID. |
| A pattern | `block/(.*)_planks` | Every texture whose ID matches the regular expression. Without a namespace, the pattern is matched under `minecraft:`. |

A key counts as a pattern as soon as it has one of these characters in it: `\ ^ $ | ? * + ( ) [ ] { }`. A dot doesn't count, since IDs can have dots in them.

A value is a texture ID. For a pattern, it can use `$1`, `$2` and so on for the parts the pattern captured. For a block, item or tag key, the value can also be an object that maps the model's texture names, such as `all`, `side`, `top` or `layer0`, to their own textures. Texture IDs leave out `textures/` and `.png`, though both are accepted.

> [!NOTE]
> Blocks, items, particles and GUI sprites are drawn from texture atlases, and a replacement has to be in the same atlas as the texture it replaces. Block and item textures share an atlas, so a block can wear an item texture, but a particle texture can only become another particle texture. A replacement that isn't in the right atlas is skipped and logged once.

## Examples

```json
{
    "type": "apoli:replace_texture",
    "textures": {
        "block/(.*)_planks": "block/$1_log"
    }
}
```

The holder sees each kind of planks with the bark of its log, so oak planks look like oak logs. Crimson, warped and bamboo planks have no `_log` texture to match, so they keep their own. Other players still see planks.

```json
{
    "type": "apoli:replace_texture",
    "textures": {
        "#minecraft:wool": {
            "all": "minecraft:block/black_wool"
        },
        "minecraft:diamond_ore": "minecraft:block/stone"
    }
}
```

The holder sees all wool as black wool, and diamond ore looks like plain stone to them.

```json
{
    "type": "apoli:replace_texture",
    "rules": [
        {
            "block_condition": {
                "type": "apoli:height",
                "comparison": "<",
                "compare_to": 0
            },
            "textures": {
                "minecraft:block/stone": "minecraft:block/deepslate"
            }
        }
    ]
}
```

Below Y 0, the holder sees stone blocks with the deepslate texture. Stone higher up looks normal.

```json
{
    "type": "apoli:replace_texture",
    "seen_by": "everyone",
    "textures": {
        "minecraft:item/wooden_sword": "minecraft:item/blaze_rod"
    }
}
```

Every player, the holder included, sees a wooden sword in the holder's hand as a blaze rod. Wooden swords anywhere else look normal.
