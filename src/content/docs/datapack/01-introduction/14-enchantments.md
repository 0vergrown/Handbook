---
title: Enchantments
description: Write enchantments as data files on 1.21.1 and 1.20.1, use the effects newer Minecraft versions added, grant powers from an enchantment, and move item powers onto items with enchanted books.
---

Enchantments are files in `data/<namespace>/enchantment/<name>.json`, in the format Minecraft 1.21.1 reads. Apoli reads the same files on 1.20.1, and adds the effect types and fields that newer Minecraft versions added to the format, so an enchantment written for one of those versions loads on both. The `apoli:powers` effect component grants powers while the enchanted item is worn or held, and an enchanted book can carry item powers onto another item in an anvil.

## Effects from newer versions

These effect types load and work on 1.21.1 and 1.20.1:

| Type | Kind | What it does |
|------|------|--------------|
| `minecraft:apply_exhaustion` | Entity effect | Adds `amount` to the affected player's exhaustion, which drains their food bar. Entities that aren't players are skipped. |
| `minecraft:apply_impulse` | Entity effect | Pushes the affected entity. `direction` is turned to face where the entity is looking, multiplied axis by axis by `coordinate_scale`, and then multiplied by `magnitude`. |
| `minecraft:change_item_damage` | Entity effect | Damages the enchanted item by `amount`. Items without durability are skipped. |
| `minecraft:exponential` | Value effect | Multiplies the value by `base` raised to the power of `exponent`. |
| `minecraft:exponent` | Level-based value | `base` raised to the power of `power`. |

`amount`, `magnitude`, `base`, `exponent` and `power` are level-based values, so each one is a number or a value that changes with the level, such as `minecraft:linear`. The three entity effects also work where Minecraft takes a location-based effect, such as in `minecraft:location_changed`.

The `minecraft:post_piercing_attack` effect component loads, so an enchantment that uses it doesn't fail, but its effects never run, because neither version has piercing attacks.

Two vanilla effects also take their newer fields:

- `minecraft:play_sound` takes an array of 1 to 255 sounds in `sound` as well as a single sound. Level I plays the first, level II the second, and every level past the end of the array plays the last one.
- `minecraft:explode` doesn't need `small_particle`, `large_particle` or `sound`. Leaving one out shows no particles of that size, or plays no sound. `block_particles` is read and ignored, because explosions on these versions don't throw block particles.

```json title="data/example/enchantment/uppercut.json"
{
    "description": "Uppercut",
    "supported_items": "#minecraft:enchantable/weapon",
    "weight": 2,
    "max_level": 2,
    "min_cost": {
        "base": 5,
        "per_level_above_first": 10
    },
    "max_cost": {
        "base": 25,
        "per_level_above_first": 10
    },
    "anvil_cost": 2,
    "slots": [
        "mainhand"
    ],
    "effects": {
        "minecraft:post_attack": [
            {
                "enchanted": "attacker",
                "affected": "victim",
                "effect": {
                    "type": "minecraft:apply_impulse",
                    "direction": [0, 1, 0],
                    "coordinate_scale": [1, 1, 1],
                    "magnitude": {
                        "type": "minecraft:linear",
                        "base": 0.8,
                        "per_level_above_first": 0.4
                    }
                }
            },
            {
                "enchanted": "attacker",
                "affected": "attacker",
                "effect": {
                    "type": "minecraft:apply_exhaustion",
                    "amount": 1
                }
            }
        ]
    }
}
```

Each hit with an Uppercut weapon pushes the target up along its own up direction, harder at level II, and costs the attacker a little food.

## Granting powers

The `apoli:powers` effect component grants powers to whoever has the enchanted item in one of the enchantment's `slots`, mobs and armor stands included. Apoli checks the main hand, the off hand and the four armor slots. The powers are removed when the item leaves those slots or loses the enchantment.

It takes an array of power IDs, or an object:

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `powers` | [Array](/docs/datapack/data-types/array) of [Identifier](/docs/datapack/data-types/identifier) | `[]` | The powers granted at every level. |
| `level_powers` | [Object](/docs/datapack/data-types/object) | _optional_ | Powers that take the place of `powers` from a given level upwards. Each key is a level from `"1"` to `"255"` written as a string, and each value is an [Array](/docs/datapack/data-types/array) of [Identifier](/docs/datapack/data-types/identifier). |

At each level the holder gets the list under the highest key that isn't above that level, and `powers` below the lowest key. Each list replaces `powers` for its levels, so repeat any power that the higher levels should keep.

```json
{
    "description": "Ember",
    "supported_items": "#minecraft:enchantable/weapon",
    "weight": 1,
    "max_level": 3,
    "min_cost": {
        "base": 10,
        "per_level_above_first": 10
    },
    "max_cost": {
        "base": 40,
        "per_level_above_first": 10
    },
    "anvil_cost": 4,
    "slots": [
        "mainhand"
    ],
    "effects": {
        "apoli:powers": {
            "powers": [
                "example:ember_aura"
            ],
            "level_powers": {
                "3": [
                    "example:ember_aura",
                    "example:fire_immunity"
                ]
            }
        }
    }
}
```

Holding an Ember I or II weapon grants `example:ember_aura`, and Ember III grants `example:fire_immunity` as well.

An enchanted book doesn't grant the powers of the enchantments stored in it. They start working once the book's enchantment is on an item.

## Item powers on enchanted books

An enchanted book can carry item powers, written in the same `Powers` list that the `apoli:add_power` item modifier and the [powers on a recipe result](/docs/datapack/powers/recipe#granting-powers-with-the-crafted-item) write. The book doesn't grant them while someone holds it. Combine an item with the book in an anvil, and the item gets the book's item powers along with its enchantments, while the book is used up.

```mcfunction
give @s minecraft:enchanted_book[minecraft:custom_data={Powers:[{Id:"example:ember_aura",Slot:"mainhand"}]}]
```

This gives a book that moves `example:ember_aura` onto an item, granted while that item is in the main hand.

In the anvil:

- Each power the item gains adds 1 level to the cost, on top of what the enchantments cost.
- A power the item already has for the same slot isn't added again. When the book would add nothing at all, the anvil shows no result.
- A book with item powers and no enchantments still works.
- Combining two of the same item moves the second item's item powers onto the first in the same way. Repairing an item with its repair material doesn't move any.

The `apoli:add_power` item modifier puts item powers on a book from a loot table or with `/item modify`:

```json
{
    "function": "apoli:add_power",
    "power": "example:ember_aura",
    "slot": [
        "mainhand"
    ]
}
```

This adds `example:ember_aura` to the item for the main hand.

## On 1.20.1

1.20.1 reads enchantment files, enchantment tags in `tags/enchantment` and enchantment providers in `enchantment_provider` in the same format as 1.21.1. Apoli ships the 1.21.1 file of every vanilla enchantment that 1.20.1 has, so vanilla enchantments behave as they do on 1.21.1, and a data pack changes one by replacing its file. Breach, Density and Wind Burst are left out because 1.20.1 has no mace. Setting `enabled` to `false` in `config/apoli-enchantments.json` turns all of this off and brings back 1.20.1's own enchantments.

Sweeping Edge is `minecraft:sweeping` on 1.20.1. `minecraft:sweeping_edge` works too, in files, tags, commands and item NBT, so a 1.21.1 data pack's `sweeping_edge.json` replaces it. When a pack has both files, `sweeping.json` wins.

An enchantment from another mod with no file keeps running its own code. Enchanting tables, trades, loot and mob equipment still offer it, deciding by its own treasure, trade and curse settings.

Apoli ships the entity type tags that 1.21.1 added, such as `#minecraft:undead` and `#minecraft:sensitive_to_smite`. Inside enchantment files they also match mobs from other mods by their 1.20.1 mob type, even when no tag lists them:

| Mob type | Tags |
|----------|------|
| Undead | `#minecraft:undead`, `#minecraft:sensitive_to_smite` |
| Arthropod | `#minecraft:arthropod`, `#minecraft:sensitive_to_bane_of_arthropods` |
| Water | `#minecraft:aquatic`, `#minecraft:sensitive_to_impaling` |
| Illager | `#minecraft:illager` |

Where 1.21.1 writes something differently from 1.20.1, enchantment files take the 1.21.1 form, and the 1.20.1 form still works:

- Value providers such as `minecraft:uniform` with their fields inline. 1.20.1 puts those fields under `value`.
- Particles with `block_state` or `item`, and `dust_color_transition` with `from_color` and `to_color`.
- The `minecraft:unobstructed` block predicate and the `#minecraft:air` block tag.
- The attributes 1.21.1 added, such as `minecraft:player.mining_efficiency` and `minecraft:generic.burning_time`. Apoli adds them as `apoli:player.mining_efficiency` and so on, and either ID works.

The `#minecraft:tooltip_order` tag loads, but tooltips keep listing enchantments in the order they were applied.

Item powers on enchanted books work the same way on 1.20.1, with the `Powers` list in the book's NBT:

```mcfunction
give @s minecraft:enchanted_book{Powers:[{Id:"example:ember_aura",Slot:"mainhand"}]}
```

This gives the same book on 1.20.1.
