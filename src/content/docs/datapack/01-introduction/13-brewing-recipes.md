---
title: Brewing recipes
description: Add brewing stand recipes and fuels in a data pack, including potions that grant powers, in the format newer Minecraft versions use.
---

A data pack can add brewing stand recipes with the `minecraft:brewing` recipe type and new brewing stand fuels with the `minecraft:brewing_fuel` component. Apoli reads them in the format that newer Minecraft versions have built in, so the same files keep working when the pack moves to one of those versions. Recipes work in placed brewing stands, through hoppers, and in the [apoli:brewing_stand](/docs/datapack/powers/brewing_stand) power.

## Defining a recipe

A recipe is a file in `data/<namespace>/recipe/<name>.json`, on 1.20.1 as well.

```json title="data/example/recipe/frenzy_potion.json"
{
    "type": "minecraft:brewing",
    "input": {
        "item": "minecraft:potion",
        "potion_contents": {
            "potions": "minecraft:awkward"
        }
    },
    "reagent": {
        "item": "minecraft:blaze_rod"
    },
    "output": {
        "id": "minecraft:potion",
        "components": {
            "minecraft:potion_contents": {
                "custom_color": 14427686,
                "custom_effects": [
                    {
                        "id": "example:frenzy",
                        "duration": 1200
                    }
                ]
            }
        }
    }
}
```

This brews an awkward potion and a blaze rod into a red potion of `example:frenzy` that lasts one minute.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `input` | [Object](/docs/datapack/data-types/object) | _required_ | What a bottle slot has to hold, with the fields below. Each of the three bottles is checked on its own. |
| `reagent` | [Object](/docs/datapack/data-types/object) | _required_ | What the top slot has to hold, with the same fields as `input`. One reagent is used up for each brew. |
| `output` | [Identifier](/docs/datapack/data-types/identifier) or [Object](/docs/datapack/data-types/object) | _required_ | What each matching bottle becomes: an item ID, or an object with the fields below. |

`input` and `reagent` take these fields:

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `item` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) | _required_ | The items that match: one item ID, an item tag written as `#namespace:path`, or an array of item IDs. |
| `potion_contents` | [Object](/docs/datapack/data-types/object) | _optional_ | Also checks the potion the item holds, described in [Matching potions](#matching-potions). An item that holds no potion doesn't match while this is set. |

An object `output` takes these fields:

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `id` | [Identifier](/docs/datapack/data-types/identifier) | _required_ | The item to make. It can't be `minecraft:air`. |
| `count` | [Integer](/docs/datapack/data-types/integer) | `1` | How many to make, from `1` to `99`, and no more than the item stacks to. |
| `components` | [Object](/docs/datapack/data-types/object) | _optional_ | Item components for the result, written as in the `components` of an item stack. The [1.20.1](#on-1201) section lists what that version reads. |

> [!WARNING]
> Every component in `components` has to exist in the Minecraft version the pack runs on. A component that only newer versions have stops the recipe from loading, and the log names it. `minecraft:potion_contents` ignores its newer `custom_name` field, so name the potion with `minecraft:custom_name` or `minecraft:item_name`.

Recipes are checked before the vanilla potion mixes, so a recipe can replace what a vanilla combination brews. When two recipes match the same bottle and reagent, the one used is the one whose ID sorts first, comparing the path after the colon before the namespace.

The bottle slots take the items in the `#minecraft:brewing_potion_inputs` item tag (potions, splash potions, lingering potions and glass bottles) and any item that a recipe's `input` lists, so a recipe that brews from a honey bottle also lets honey bottles into those slots.

## Matching potions

`potion_contents` checks the potion an item holds. Every field you write has to match.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `potions` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) | _optional_ | The potion types that match: one potion ID such as `minecraft:awkward`, a potion tag written as `#namespace:path`, or an array of potion IDs. A potion that only has custom effects has no potion type, so it never matches this field. |
| `effects` | [Object](/docs/datapack/data-types/object) | _optional_ | Checks the potion's effects, both the ones its potion type gives and its custom effects, with the fields below. |

`effects` takes these fields:

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `contains` | [Array](/docs/datapack/data-types/array) of effect tests | _optional_ | Every test in the array has to match at least one of the effects. |
| `count` | [Array](/docs/datapack/data-types/array) of [Object](/docs/datapack/data-types/object) | _optional_ | Each object has a `test` (an effect test) and a `count` (an [Integer](/docs/datapack/data-types/integer), or an object with `min` and `max`). The number of effects that pass `test` has to fall within `count`. |
| `size` | [Integer](/docs/datapack/data-types/integer) or [Object](/docs/datapack/data-types/object) | _optional_ | How many effects the potion has in total, as one number or an object with `min` and `max`. |

An effect test is an object with status effect IDs as its keys. An effect passes when its ID is one of the keys and it meets that key's conditions:

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `amplifier` | [Integer](/docs/datapack/data-types/integer) or [Object](/docs/datapack/data-types/object) | _optional_ | The effect's amplifier, where `0` is level I, as one number or an object with `min` and `max`. |
| `duration` | [Integer](/docs/datapack/data-types/integer) or [Object](/docs/datapack/data-types/object) | _optional_ | The duration in ticks, as one number or an object with `min` and `max`. |
| `ambient` | [Boolean](/docs/datapack/data-types/boolean) | _optional_ | Whether the effect has to be ambient. |
| `visible` | [Boolean](/docs/datapack/data-types/boolean) | _optional_ | Whether the effect has to show its particles. |

```json
{
    "type": "minecraft:brewing",
    "input": {
        "item": "minecraft:potion",
        "potion_contents": {
            "effects": {
                "contains": [
                    {
                        "example:frenzy": {
                            "amplifier": 0
                        }
                    }
                ],
                "size": 1
            }
        }
    },
    "reagent": {
        "item": "minecraft:glowstone_dust"
    },
    "output": {
        "id": "minecraft:potion",
        "components": {
            "minecraft:potion_contents": {
                "custom_color": 14427686,
                "custom_effects": [
                    {
                        "id": "example:frenzy",
                        "amplifier": 1,
                        "duration": 600
                    }
                ]
            }
        }
    }
}
```

This turns a potion whose only effect is Frenzy I into a potion of Frenzy II that lasts 30 seconds.

## Potions that grant powers

A potion grants powers through a [custom status effect](/docs/datapack/introduction/custom-status-effects). Define the effect with the powers in its `powers` list, then brew a potion that lists the effect in `custom_effects`, as the first example on this page does. Whoever drinks it holds the powers while the effect lasts, and loses them when it ends.

Splash and lingering potions work the way they do for any effect, so every entity the splash or the cloud reaches gets the effect and its powers, mobs included.

Gunpowder and dragon's breath keep working on these potions. Gunpowder turns any potion into a splash potion, and dragon's breath turns a splash potion into a lingering one. The custom effects, the colour, the name and any other data on the bottle stay on the new one, including [item powers](/docs/datapack/introduction/enchantments#item-powers-on-enchanted-books).

> [!NOTE]
> Redstone, glowstone and fermented spider eyes only change a potion type, such as swiftness into long swiftness. They leave custom effects as they are, and a potion with only custom effects doesn't react to them at all. For a longer or stronger version of a custom effect, add a recipe for it, like the Frenzy II recipe in [Matching potions](#matching-potions).

## Brewing fuel

An item is brewing fuel when it has the `minecraft:brewing_fuel` component. Blaze powder has it by default. The fuel slot and hoppers take any item with the component and turn away items without it.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `uses` | [Integer](/docs/datapack/data-types/integer) or [Identifier](/docs/datapack/data-types/identifier) | _required_ | How many brews one item fuels, or the ID of a [context number](#context-numbers) that holds it. |
| `speed_multiplier` | [Float](/docs/datapack/data-types/float) or [Identifier](/docs/datapack/data-types/identifier) | _required_ | How fast those brews go, or the ID of a context number that holds it. A brew takes 20 seconds divided by this, so `2` finishes in 10 seconds. A value of `0` or less counts as `1`. |

```mcfunction
give @s minecraft:coal[minecraft:brewing_fuel={uses:5,speed_multiplier:2}]
```

This gives a piece of coal that fuels five brews, each done in 10 seconds.

A fuel item with a crafting remainder leaves the remainder behind. It takes the fuel's place in the slot when the last item is used up, and otherwise drops on the brewing stand. To stop blaze powder from being fuel, remove the component with `!minecraft:brewing_fuel` in the item's components.

## Context numbers

A context number is a named number that a fuel can refer to instead of writing the value itself. Whole numbers go in `data/<namespace>/context_int_provider/<name>.json` and decimals in `data/<namespace>/context_float_provider/<name>.json`, and the file's path is the ID. The file holds the number on its own, or an object:

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `type` | [Identifier](/docs/datapack/data-types/identifier) | _required_ | Always `minecraft:constant`. |
| `value` | [Integer](/docs/datapack/data-types/integer) or [Float](/docs/datapack/data-types/float) | _required_ | The number. |

Blaze powder reads `minecraft:brewing/uses_default` (20 brews) and `minecraft:brewing/speed_default` (a speed of 1). A data pack can replace either one:

```json title="data/minecraft/context_int_provider/brewing/uses_default.json"
40
```

With this file, each blaze powder fuels 40 brews.

A fuel that refers to an ID nothing defines counts as 0 brews and a speed of 1, so the brewing stand uses up the item without brewing anything. Context numbers reload with `/reload`.

> [!NOTE]
> Newer Minecraft versions have other context number types, which depend on where the number is used. Apoli only reads `minecraft:constant` and plain numbers. A file with another type is skipped with a warning in the log, as if it weren't there.

## On 1.20.1

1.20.1 stores item data as NBT instead of components, so these parts work differently there:

- Item tags go in `data/<namespace>/tags/items/`. Recipes can stay in `recipe/`, since Apoli reads that folder on 1.20.1 alongside vanilla's `recipes/`.
- The `components` of a recipe's `output` are turned into the item's NBT. Apoli reads `minecraft:custom_data`, `minecraft:potion_contents`, `minecraft:custom_name`, `minecraft:item_name`, `minecraft:lore`, `minecraft:enchantments`, `minecraft:stored_enchantments`, `minecraft:brewing_fuel`, `minecraft:damage`, `minecraft:repair_cost`, `minecraft:unbreakable`, `minecraft:dyed_color` and `minecraft:custom_model_data`. Any other component is left out of the item instead of stopping the recipe, with one warning per recipe that names them.
- The fuel is a `BrewingFuel` compound in the item's NBT, with the same `uses` and `speed_multiplier` fields. Blaze powder without one is fuel with the defaults above, and an empty `BrewingFuel` compound stops an item from being fuel.

```mcfunction
give @s minecraft:coal{BrewingFuel:{uses:5,speed_multiplier:2}}
```

This gives the same five-brew coal on 1.20.1.
