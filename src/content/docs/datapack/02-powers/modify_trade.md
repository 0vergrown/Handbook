---
title: "Modify Trade (Power Type)"
description: "Changes the trades a merchant offers to the player with the power, or to everyone who trades with a merchant that has it."
navigation_title: "Modify Trade"
aliases: ["extra_trades"]
---

Changes the trades a villager or wandering trader offers. The power can hide some or all of the merchant's own trades and add new ones. On a player, only that player sees the change. On a merchant, every player who trades with it does, so the power also works in a [global power set](/docs/datapack/introduction/powers#global-powers).

Type ID: `apoli:modify_trade` (alias: `apoli:extra_trades`)

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `trades` | [Array](/docs/datapack/data-types/array) of [Objects](/docs/datapack/data-types/object) | `[]` | Trades to add after the merchant's own, in order. Each one is described below. |
| `replace` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Whether to hide the merchant's own trades that match `sell_condition` and `buy_condition`. With neither condition set, every own trade is hidden and the merchant only offers `trades`. |
| `sell_condition` | [Item Condition Type](/docs/datapack/item-conditions) | _optional_ | Limits `replace` to own trades whose result passes this condition. |
| `buy_condition` | [Item Condition Type](/docs/datapack/item-conditions) | _optional_ | Limits `replace` to own trades whose first price item passes this condition. |
| `bientity_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | The power only applies when this passes. The actor is always the trading player and the target is always the merchant, whichever of the two holds the power. |
| `restock` | [String](/docs/datapack/data-types/string) or [Object](/docs/datapack/data-types/object) | `"job_site"` | When the added trades refill. A string sets the mode on its own, and the object described below adds an interval, a condition and rerolling. |

`apoli:extra_trades` is the same type with `replace` defaulting to `false`, so a power written with that ID adds its trades and keeps all of the merchant's own.

Each trade is an object with these fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `buy` | [Item Stack](/docs/datapack/data-types/item-stack) or loot table object | _required_ | What the merchant wants. |
| `buy_b` | [Item Stack](/docs/datapack/data-types/item-stack) or loot table object | _optional_ | A second item the merchant wants as well. |
| `sell` | [Item Stack](/docs/datapack/data-types/item-stack) or loot table object | _required_ | What the merchant gives. |
| `max_uses` | [Integer](/docs/datapack/data-types/integer) | `12` | How many times the trade can be used before it sells out. |
| `xp` | [Integer](/docs/datapack/data-types/integer) | `1` | The trading experience the merchant earns each time. |
| `price_multiplier` | [Float](/docs/datapack/data-types/float) | `0.05` | How strongly demand raises the price of `buy` when the merchant restocks. |

The `restock` object has these fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `mode` | [String](/docs/datapack/data-types/string) | `"interval"` when `interval` is set, otherwise `"job_site"` | `"job_site"` refills the trades whenever the villager restocks at its workstation. `"interval"` refills them once `interval` ticks have passed since the last refill. `"never"` lets them sell out for good. |
| `interval` | [Integer](/docs/datapack/data-types/integer) | `24000` | The ticks between refills in `"interval"` mode. `24000` is one Minecraft day. |
| `condition` | [Entity Condition Type](/docs/datapack/entity-conditions) | _optional_ | Checked on the merchant when a refill is due. Refills only happen while it passes. |
| `reroll` | [Boolean](/docs/datapack/data-types/boolean) | `false` | With `true`, a refill rolls the trades again, so a trade with a loot table object can come back with a different price or item. |

A loot table object is `{"loot_table": "<id>"}`. The loot table is rolled once, when the trade is rolled, and the first item it gives is used, so a table with `set_count` or an enchantment function makes a random price or a random item. A trade whose `buy` or `sell` rolls nothing is left out.

## How it behaves

- Each power rolls its trades once per merchant, the first time it applies to someone trading with that merchant, and the merchant saves them. Every player the power applies to sees the same trades and shares their stock.
- Hidden trades stay in the merchant's own list. Players the power doesn't apply to still see and use them.
- With the default `"job_site"` restock, added trades refill when a villager restocks at its workstation, and demand raises their price the same way. Nitwits and wandering traders never work at a workstation, so their added trades only refill with `"interval"`.
- An `"interval"` refill happens the next time the trades are shown after the interval has passed, so a merchant nobody visits costs nothing. The interval counts world time and keeps running while the merchant's chunk is unloaded.
- A villager with no trades of its own, such as an unemployed villager or a nitwit, opens its trading screen when it holds a power that gives the player at least one trade. A power on the player doesn't make such a villager trade.
- Gossip discounts and Hero of the Village only lower the prices of the merchant's own trades.
- When several powers apply, an own trade is hidden if any of them hides it. The merchant's powers add their trades first, then the player's.
- Changing `trades` in the data pack doesn't change trades a merchant has already rolled.

## Examples

```json
{
    "type": "apoli:modify_trade",
    "sell_condition": {
        "type": "apoli:ingredient",
        "ingredient": {
            "item": "minecraft:enchanted_book"
        }
    }
}
```

Villagers hide every trade that sells an enchanted book from the player with this power. Other players still see those trades.

```json
{
    "type": "apoli:modify_trade",
    "trades": [
        {
            "buy": {
                "item": "minecraft:emerald"
            },
            "sell": {
                "item": "minecraft:bread",
                "amount": 6
            }
        },
        {
            "buy": {
                "item": "minecraft:emerald",
                "amount": 3
            },
            "sell": {
                "item": "minecraft:cake"
            },
            "max_uses": 4,
            "xp": 5
        }
    ]
}
```

Granted to a villager with [`/power grant`](/docs/datapack/commands/power), this turns it into a bakery for everyone who trades with it. Its own trades are hidden, and an unemployed villager starts trading as well.

```json
{
    "type": "apoli:extra_trades",
    "bientity_condition": {
        "type": "apoli:target_condition",
        "condition": {
            "type": "apoli:entity_type",
            "entity_type": "minecraft:wandering_trader"
        }
    },
    "trades": [
        {
            "buy": {
                "loot_table": "example:charisma/price"
            },
            "sell": {
                "loot_table": "example:charisma/rare_item"
            },
            "max_uses": 1,
            "xp": 5
        }
    ]
}
```

Wandering traders offer the player one more trade after their own, with a price and an item rolled from two loot tables in the data pack. It can be bought once.

```json
{
    "type": "apoli:modify_trade",
    "replace": false,
    "restock": {
        "interval": 24000,
        "reroll": true
    },
    "trades": [
        {
            "buy": {
                "loot_table": "example:curios/price"
            },
            "sell": {
                "loot_table": "example:curios/item"
            },
            "max_uses": 2
        }
    ]
}
```

Granted to a nitwit, this adds a curio trade that rolls a new price and item once a day, even though nitwits never visit a workstation.
