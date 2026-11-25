---
title: "Furnace (Power Type)"
description: "Gives the player a portable furnace, blast furnace or smoker that keeps its items and keeps cooking."
navigation_title: "Furnace"
---

Gives the player their own furnace, blast furnace or smoker, which opens with a key or with [apoli:open_station](/docs/datapack/entity-actions/open_station). It uses the vanilla screen, cooking recipes and fuels, and it keeps cooking while the screen is closed.

Type ID: `apoli:furnace`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `furnace_type` | [String](/docs/datapack/data-types/string) | `"furnace"` | `furnace`, `blast_furnace` or `smoker`. Each uses its own recipe type and screen, and the blast furnace and smoker burn fuel items twice as fast, as in vanilla. |
| `title` | [Text Component](/docs/datapack/data-types/text-component) | _the furnace's name_ | The title shown on the screen. |
| `key` | [Key](/docs/datapack/data-types/key) | `key.apoli.primary_active` | The key that opens the screen. |
| `cook_speed` | [Float](/docs/datapack/data-types/float) | `1.0` | Multiplies cooking speed, so `2.0` cooks every item in half the time. |
| `fuel_efficiency` | [Float](/docs/datapack/data-types/float) | `1.0` | Multiplies how long each fuel item or payment burns. |
| `fuel` | [String](/docs/datapack/data-types/string) | `"items"` | What pays for burning: `items` (the fuel slot, as in vanilla), `none` (nothing, it burns for free), `hunger` (exhaustion) or `resource` (a resource power). |
| `fuel_cost` | [Float](/docs/datapack/data-types/float) | `1.0` | With `hunger`, the exhaustion each payment costs. With `resource`, the amount each payment takes from `fuel_resource`. |
| `fuel_resource` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | The power that pays when `fuel` is `resource`, usually an [apoli:resource](/docs/datapack/powers/resource). A payment fails while it holds less than `fuel_cost`. |
| `fuel_burn_time` | [Integer](/docs/datapack/data-types/integer) | `200` | How many ticks one payment burns for with `none`, `hunger` or `resource`, before `fuel_efficiency` is applied. |
| `tick_while_closed` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Whether the furnace keeps working while its screen is closed. With `false` it only works while the player has it open. |
| `finish_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the player each time an item finishes cooking. |
| `drop_on_death` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Whether the furnace's items drop where the player dies. |
| `drop_on_death_filter` | [Item Condition Type](/docs/datapack/item-conditions) | _optional_ | With `drop_on_death`, only items that pass this condition drop. |
| `recoverable` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Whether the items go back into the player's inventory when the power is removed. With `false` they are lost. |

Each player has one furnace per power, saved with the player, so its items and progress survive logging out. Taking cooked items out of the result slot gives the recipe's experience, as a furnace block does. `hunger` is free for a player in creative mode, and it can't pay once their food bar is empty.

## Examples

```json
{
    "type": "apoli:furnace",
    "furnace_type": "smoker",
    "key": "key.apoli.secondary_active",
    "fuel": "hunger",
    "fuel_cost": 2.0
}
```

A smoker that opens with the secondary key and runs on the player's hunger instead of fuel items.

```json
{
    "type": "apoli:furnace",
    "fuel": "resource",
    "fuel_resource": "example:heat",
    "fuel_cost": 5,
    "cook_speed": 2.0,
    "drop_on_death": true
}
```

A furnace that cooks twice as fast, takes 5 from the `example:heat` resource every time it lights, and spills its items where the player dies.
