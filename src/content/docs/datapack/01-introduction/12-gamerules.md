---
title: Data pack gamerules
description: "A data pack can add its own gamerules, which /gamerule sets and conditions and expressions read."
---

A data pack can add its own gamerules. Each one is a JSON file, and once the pack is loaded the rule works like a vanilla one: `/gamerule` reads and sets it, the value is saved with the world, and powers read it with the [apoli:gamerule](/docs/datapack/meta-conditions/gamerule) condition or the `gamerule(...)` expression function.

## The file

A rule lives at `data/<namespace>/gamerules/<name>.json`, and its ID is `<namespace>:<name>`.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | [String](/docs/datapack/data-types/string) | _required_ | `boolean` for an on/off rule, or `integer` for a number. |
| `default` | [Integer](/docs/datapack/data-types/integer) or [Boolean](/docs/datapack/data-types/boolean) | `0` | The value a world starts with. An on/off rule takes `true` or `false`. |
| `min` | [Integer](/docs/datapack/data-types/integer) | _optional_ | The lowest value a number rule accepts. |
| `max` | [Integer](/docs/datapack/data-types/integer) | _optional_ | The highest value a number rule accepts. A rule whose `min` is above its `max` fails to load. |

```json title="data/example/gamerules/mana_regen.json"
{
  "type": "integer",
  "default": 1,
  "min": 0,
  "max": 10
}
```

This adds `example:mana_regen`, a number from 0 to 10 that starts at 1.

```json title="data/example/gamerules/allow_flight.json"
{
  "type": "boolean",
  "default": true
}
```

This adds `example:allow_flight`, an on/off rule that starts on.

## Setting a rule

`/gamerule example:mana_regen 3` sets the rule and `/gamerule example:mana_regen` prints it. Both need permission level 2, like the vanilla rules, and the command only takes values between `min` and `max`. Functions can use the command as well, a pack's own `load` function included.

The value is saved with the world. When the pack that defines a rule is removed, the saved value stays, and the rule picks it up again if the pack comes back. A saved value that falls outside a new `min` and `max` reads as the nearest value they allow.

## Reading a rule

The [apoli:gamerule](/docs/datapack/meta-conditions/gamerule) condition compares a rule in any kind of condition. In an [Expression](/docs/datapack/data-types/expression), `gamerule(example:mana_regen)` is the rule's value, and an on/off rule reads as `1` or `0`.

```json title="data/example/powers/mana_regen.json"
{
  "type": "apoli:action_over_time",
  "interval": 20,
  "entity_action": {
    "type": "apoli:change_resource",
    "resource": "example:mana",
    "change": "gamerule(example:mana_regen)"
  }
}
```

Every second, the holder gains as much mana as the rule is set to.

Every player gets the values when they join and whenever one changes, so a check that runs on the player's client reads the same value as the server.
