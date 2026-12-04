---
title: "Milk Immunity (Power Type)"
description: "Keeps chosen status effects on the holder when they drink milk."
navigation_title: "Milk Immunity"
---

Keeps status effects on the holder when they drink milk. The effects the power covers stay and the rest are cleared as usual. It also covers modded items that clear effects the way milk does.

Type ID: `apoli:milk_immunity`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `effect` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | An effect that stays. |
| `effects` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | `[]` | Effects that stay. |
| `effect_type` | [String](/docs/datapack/data-types/string) or [Array](/docs/datapack/data-types/array) of Strings | _optional_ | Every effect of these categories stays: `beneficial`, `harmful` or `neutral`. |
| `inverted` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Turns the list around, so the effects it names are cleared and every other effect stays. |

With none of `effect`, `effects` and `effect_type`, milk clears nothing, and with `inverted` as well it clears everything, as it does without the power.

> [!NOTE]
> Only milk is affected. `/effect clear`, [apoli:clear_effect](/docs/datapack/entity-actions/clear_effect) and effects running out work as usual.

## Examples

```json
{
  "type": "apoli:milk_immunity"
}
```

Milk doesn't clear any of the holder's effects.

```json
{
  "type": "apoli:milk_immunity",
  "effect_type": "harmful"
}
```

Milk can't cure the holder of harmful effects such as Poison and Wither, but it still clears the others.

```json
{
  "type": "apoli:milk_immunity",
  "effects": ["minecraft:strength", "minecraft:speed"],
  "inverted": true
}
```

Milk only takes away Strength and Speed, and every other effect stays.
