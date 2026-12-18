---
title: "Modify Loot Table (Power Type)"
description: "Changes loot tables rolled for the entity: adds pools, changes or removes the pools and entries a table has, or swaps in another table."
navigation_title: "Modify Loot Table"
aliases: ["replace_loot_table"]
---

Changes a loot table when it rolls for the entity with the power. The power can add pools, change or remove the pools and entries the table already has, or swap in a different table, and everything it leaves alone rolls as before.

Type ID: `apoli:modify_loot_table` (alias: `apoli:replace_loot_table`)

`loot_table` names the tables to change. Each ID in it can also be a regular expression, which has to match the whole ID (`minecraft:entities/pig`, not just `pig`), so `minecraft:entities/.*` changes the loot of every vanilla mob. [Wikipedia's regular expression page](https://en.wikipedia.org/wiki/Regular_expression) explains the syntax, and [RegExr](https://regexr.com/) can test an expression online.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `loot_table` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _required_ | The loot tables to change, by ID or regular expression. Only a power whose `replace` is an object works without it. |
| `replace` | [Identifier](/docs/datapack/data-types/identifier) or [Object](/docs/datapack/data-types/object) | _optional_ | A loot table to roll in place of the original. The other fields then change this table. A table that doesn't exist is skipped with a warning in the log, and the other fields change the original. The object form is described [below](#the-replace-object). |
| `add_pools` | [Array](/docs/datapack/data-types/array) of [loot pools](https://minecraft.wiki/w/Loot_table) | `[]` | Pools to add after the table's own. Each one rolls by itself, like any other pool. |
| `modify_pools` | [Array](/docs/datapack/data-types/array) of [Objects](/docs/datapack/data-types/object) | `[]` | Changes to pools the table already has. Each one is described below. |
| `remove_pools` | [Array](/docs/datapack/data-types/array) of [Integers](/docs/datapack/data-types/integer) and [Objects](/docs/datapack/data-types/object) | `[]` | Pools to take out, by index or by [entry matcher](#entry-matchers). A matcher removes every pool that has a matching entry. |
| `add_functions` | [Array](/docs/datapack/data-types/array) of [item functions](https://minecraft.wiki/w/Item_modifier) | `[]` | Item functions to run on everything the table drops, after its own. |
| `bientity_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | If set, tables are only changed when the actor and target pass this condition. |
| `block_condition` | [Block Condition Type](/docs/datapack/block-conditions) | _optional_ | If set, tables are only changed when the block at the loot's position passes this condition: the broken block, the opened chest, or where the entity died or the bobber landed. Bartering has no position, so a power with a `block_condition` never changes bartering loot. |
| `item_condition` | [Item Condition Type](/docs/datapack/item-conditions) | _optional_ | If set, tables are only changed when the item used for the loot passes this condition: the tool that broke the block, or the fishing rod. Loot without such an item, like entity drops and chests, tests an empty item. To check what the actor is holding in those cases, use the power's `condition` with an [apoli:equipped_item](/docs/datapack/entity-conditions/equipped_item) condition, as in the creeper example below. |
| `priority` | [Integer](/docs/datapack/data-types/integer) | `0` | When several of the actor's powers change the same table, they apply from the lowest priority to the highest, and each one changes what the ones before it left. |

Every array field also takes a single value in place of an array of one.

Each pool change in `modify_pools` is an object with these fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `pool` | [Integer](/docs/datapack/data-types/integer) or [Object](/docs/datapack/data-types/object) | _required_ | The pool to change, by index, or an [entry matcher](#entry-matchers) that picks every pool with a matching entry. |
| `rolls` | [Float](/docs/datapack/data-types/float) or [Object](/docs/datapack/data-types/object) | _optional_ | The pool's new number of rolls: a number, or a number provider such as `{"type": "minecraft:uniform", "min": 1, "max": 3}`. |
| `bonus_rolls` | [Float](/docs/datapack/data-types/float) or [Object](/docs/datapack/data-types/object) | _optional_ | The pool's new bonus rolls, which are multiplied by luck and added to `rolls`. |
| `add_entries` | [Array](/docs/datapack/data-types/array) of [loot entries](https://minecraft.wiki/w/Loot_table) | `[]` | Entries to add after the pool's own. They share the pool's rolls, and each roll picks one entry out of all of them by weight. |
| `remove_entries` | [Array](/docs/datapack/data-types/array) of [Integers](/docs/datapack/data-types/integer) and [Objects](/docs/datapack/data-types/object) | `[]` | Entries to take out, by index or by [entry matcher](#entry-matchers). |
| `modify_entries` | [Array](/docs/datapack/data-types/array) of [Objects](/docs/datapack/data-types/object) | `[]` | Changes to entries the pool already has. Each one is described below. |
| `add_conditions` | [Array](/docs/datapack/data-types/array) of [loot conditions](https://minecraft.wiki/w/Predicate) | `[]` | Loot conditions to add to the pool's own. The pool only rolls when all of them pass. |
| `add_functions` | [Array](/docs/datapack/data-types/array) of [item functions](https://minecraft.wiki/w/Item_modifier) | `[]` | Item functions to run on everything the pool drops, after its own. |

A pool change needs at least one field besides `pool`.

Each entry change in `modify_entries` is an object with these fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | [Integer](/docs/datapack/data-types/integer) or [Object](/docs/datapack/data-types/object) | _required_ | The entry to change, by index, or an [entry matcher](#entry-matchers) that picks every matching entry. |
| `replace` | [Loot entry](https://minecraft.wiki/w/Loot_table) | _optional_ | An entry to put in its place. The other fields then change this new entry. |
| `weight` | [Integer](/docs/datapack/data-types/integer) | _optional_ | The entry's new weight. Each roll picks an entry with a chance in proportion to its weight. |
| `quality` | [Integer](/docs/datapack/data-types/integer) | _optional_ | The entry's new quality, which is multiplied by luck and added to its weight. |
| `add_conditions` | [Array](/docs/datapack/data-types/array) of [loot conditions](https://minecraft.wiki/w/Predicate) | `[]` | Loot conditions to add to the entry's own. The entry can only be picked when all of them pass. |
| `add_functions` | [Array](/docs/datapack/data-types/array) of [item functions](https://minecraft.wiki/w/Item_modifier) | `[]` | Item functions to run on what the entry drops, after its own. |

An entry change needs at least one field besides `entry`.

## Indexes and entry matchers

An index counts from 0 in the order the file lists things: pool `0` is the table's first pool, and entry `0` is the first entry in a pool's `entries`. Indexes always count the table as it was before the power changed it (or the `replace` table, when there is one), so removing pool 0 doesn't turn pool 1 into pool 0. An index past the end is skipped with a warning in the log.

### Entry matchers

An entry matcher picks entries by what they drop. An entry matches when it passes every field the matcher sets, and a matcher needs at least one field. Matchers also find entries inside `minecraft:alternatives`, `minecraft:group` and `minecraft:sequence` entries, where indexes can't reach, so `{"item": "minecraft:raw_iron"}` finds the raw iron that iron ore drops without Silk Touch.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `item` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | Matches `minecraft:item` entries for this item. Put `#` in front to name an item tag, which matches the entries for every item in it. |
| `tag` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | Matches `minecraft:tag` entries for this item tag. |
| `loot_table` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | Matches `minecraft:loot_table` entries that roll this loot table. |
| `type` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | Matches entries of this entry type, such as `minecraft:alternatives` or `minecraft:empty`. |

## How the changes apply

`replace` swaps in its table first. `remove_pools` and `modify_pools` then change the pools of that table, `add_pools` adds pools after them, and `add_functions` applies to the whole table. Inside a pool change, `remove_entries` runs first, then `modify_entries`, then `add_entries`.

Loot tables rolled from inside other loot tables are changed too. A white sheep drops from `minecraft:entities/sheep/white` (its wool), which rolls `minecraft:entities/sheep` (its mutton), so a change to `minecraft:entities/sheep` changes the mutton and keeps the wool. A pattern like `minecraft:entities/.*` matches both tables, so a pool it adds rolls twice for a white sheep.

Apoli builds each changed table the first time it rolls and reuses it until the next reload. While no entity has the power, loot tables roll with no extra work.

## Rolling the original table

A `minecraft:loot_table` entry that rolls `apoli:replaced_loot_table` rolls the table as it was before the power changed it. It works in the table `replace` names and in the pools and entries the power adds, so a pool in `add_pools` can roll the whole original table a second time. Anywhere else, including the tables those roll by ID, it rolls nothing. When several powers change the same table, it stands for the table as the lower priority powers left it.

> [!NOTE]
> On 1.20.1, loot table files go in `loot_tables/`, and a `minecraft:loot_table` entry names its table with `name` instead of `value`. Pools, entries, loot conditions and item functions in the power use the loot table format of the Minecraft version the pack runs on.

## The replace object

`replace` can also be an object that maps regular expressions to loot table IDs. A table whose ID matches a key rolls that key's table in its place, and the first key that matches is used. In the table ID, `$1`, `$2` and so on stand for the groups the key captured. A power whose `replace` is an object doesn't need `loot_table`. When it has one, its other fields change the tables `loot_table` names, after the object has replaced them.

## Actors and targets

The actor is the entity whose powers are used, and the target depends on the kind of loot being rolled. The power's `condition` is checked on the actor.

| Loot type | Actor | Target |
|-----------|-------|--------|
| Barter | The nearest player the piglin can see, or the piglin itself if there is none. | The piglin that was bartered with. |
| Block | The entity that broke the block. | The actor. |
| Chest | The entity that opened the chest. | The actor. |
| Entity | The entity that killed it, or the entity that died if nothing killed it. | The entity that died. |
| Fishing | The owner of the fishing bobber. | The fishing bobber. |

Loot rolled without an entity, such as a loot chest emptied by a hopper, is never changed.

## Examples

```json title="data/example/powers/night_hunter.json"
{
    "type": "apoli:modify_loot_table",
    "loot_table": "minecraft:entities/spider",
    "add_pools": [
        {
            "rolls": 1,
            "entries": [
                {
                    "type": "minecraft:loot_table",
                    "value": "example:entities/spider_bonus"
                }
            ]
        }
    ],
    "condition": {
        "type": "apoli:daytime",
        "inverted": true
    }
}
```

At night, a spider the holder kills drops its usual loot plus one roll of the `example:entities/spider_bonus` loot table.

```json title="data/example/powers/zombie_gold.json"
{
    "type": "apoli:modify_loot_table",
    "loot_table": "minecraft:entities/zombie",
    "modify_pools": [
        {
            "pool": {
                "item": "minecraft:iron_ingot"
            },
            "add_entries": [
                {
                    "type": "minecraft:item",
                    "name": "minecraft:gold_ingot"
                }
            ]
        }
    ]
}
```

The zombie's rare drop pool, the one with the iron ingot, gets a gold ingot as a fourth choice, so a rare drop is gold one time in four while rare drops come as often as before.

```json title="data/example/powers/treasure_angler.json"
{
    "type": "apoli:modify_loot_table",
    "loot_table": "minecraft:gameplay/fishing",
    "modify_pools": [
        {
            "pool": 0,
            "remove_entries": [
                {
                    "loot_table": "minecraft:gameplay/fishing/junk"
                }
            ],
            "modify_entries": [
                {
                    "entry": {
                        "loot_table": "minecraft:gameplay/fishing/treasure"
                    },
                    "weight": 20
                }
            ]
        }
    ]
}
```

The holder never fishes up junk, and treasure's weight goes from 5 to 20 against the fish's 85, so about one catch in five in open water is treasure.

```json title="data/example/powers/lucky_butcher.json"
{
    "type": "apoli:modify_loot_table",
    "loot_table": [
        "minecraft:entities/cow",
        "minecraft:entities/pig",
        "minecraft:entities/chicken"
    ],
    "add_pools": [
        {
            "rolls": 1,
            "conditions": [
                {
                    "condition": "minecraft:random_chance",
                    "chance": 0.1
                }
            ],
            "entries": [
                {
                    "type": "minecraft:loot_table",
                    "value": "apoli:replaced_loot_table"
                }
            ]
        }
    ]
}
```

One time in ten, a cow, pig or chicken the holder kills drops all of its loot a second time.

```json title="data/example/loot_table/entities/custom_creeper_loot.json"
{
    "type": "minecraft:entity",
    "pools": [
        {
            "rolls": 1,
            "entries": [
                {
                    "type": "minecraft:tag",
                    "name": "minecraft:creeper_drop_music_discs",
                    "expand": true
                }
            ]
        }
    ]
}
```

```json title="data/example/powers/creeper_discs.json"
{
    "type": "apoli:modify_loot_table",
    "loot_table": "minecraft:entities/creeper",
    "replace": "example:entities/custom_creeper_loot",
    "condition": {
        "type": "apoli:equipped_item",
        "equipment_slot": "mainhand",
        "item_condition": {
            "type": "apoli:ingredient",
            "ingredient": {
                "item": "minecraft:wooden_sword"
            }
        }
    }
}
```

A creeper the holder kills with a wooden sword in hand drops a random music disc from the `#minecraft:creeper_drop_music_discs` item tag in place of its gunpowder.

```json title="data/example/powers/double_ores.json"
{
    "type": "apoli:modify_loot_table",
    "loot_table": ".*:blocks/(?!.*diamond).*_ore",
    "modify_pools": [
        {
            "pool": 0,
            "rolls": 2
        }
    ]
}
```

Every ore block except diamond ore rolls its loot twice, Silk Touch drops included, in vanilla and in mods that name their ore tables the same way.
