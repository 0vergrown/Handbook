---
title: "Brewing Stand (Power Type)"
description: "Gives the player a portable brewing stand that keeps its bottles and keeps brewing."
navigation_title: "Brewing Stand"
---

Gives the player their own brewing stand, which opens with a key or with [apoli:open_station](/docs/datapack/entity-actions/open_station). It uses the vanilla screen and the world's brewing recipes, [data pack recipes](/docs/datapack/introduction/brewing-recipes) included, and it keeps brewing while the screen is closed.

Type ID: `apoli:brewing_stand`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | [Text Component](/docs/datapack/data-types/text-component) | _the brewing stand's name_ | The title shown on the screen. |
| `key` | [Key](/docs/datapack/data-types/key) | `key.apoli.primary_active` | The key that opens the screen. |
| `cook_speed` | [Float](/docs/datapack/data-types/float) | `1.0` | Multiplies brewing speed. A brew takes 20 seconds divided by this, and with `items` also divided by the fuel's `speed_multiplier`. |
| `fuel_efficiency` | [Float](/docs/datapack/data-types/float) | `1.0` | Multiplies the brews each fuel gives. A fuel item gives its `uses` times this, so blaze powder gives 20 times this, and a `hunger` or `resource` payment gives this many brews. Either way it gives at least one. |
| `fuel` | [String](/docs/datapack/data-types/string) | `"items"` | What pays for brewing: `items` (a [brewing fuel](/docs/datapack/introduction/brewing-recipes#brewing-fuel) in the fuel slot, as in vanilla), `none` (nothing), `hunger` (exhaustion) or `resource` (a resource power). |
| `fuel_cost` | [Float](/docs/datapack/data-types/float) | `1.0` | With `hunger`, the exhaustion each payment costs. With `resource`, the amount each payment takes from `fuel_resource`. |
| `fuel_resource` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | The power that pays when `fuel` is `resource`, usually an [apoli:resource](/docs/datapack/powers/resource). A payment fails while it holds less than `fuel_cost`. |
| `fuel_burn_time` | [Integer](/docs/datapack/data-types/integer) | `200` | Read like on [apoli:furnace](/docs/datapack/powers/furnace), but a brewing stand counts brews instead of burn time, so it has no effect here. |
| `tick_while_closed` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Whether the brewing stand keeps working while its screen is closed. With `false` it only works while the player has it open. |
| `finish_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the player each time a brew finishes. |
| `drop_on_death` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Whether the brewing stand's items drop where the player dies. |
| `drop_on_death_filter` | [Item Condition Type](/docs/datapack/item-conditions) | _optional_ | With `drop_on_death`, only items that pass this condition drop. |
| `recoverable` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Whether the items go back into the player's inventory when the power is removed. With `false` they are lost. |

Each player has one brewing stand per power, saved with the player, so its bottles and progress survive logging out. `hunger` is free for a player in creative mode, and it can't pay once their food bar is empty.

## Example

```json
{
    "type": "apoli:brewing_stand",
    "fuel": "none",
    "cook_speed": 2.0
}
```

A brewing stand that needs no fuel and finishes each brew in ten seconds.
