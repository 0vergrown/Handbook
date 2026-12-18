---
title: "Looking At Moon (Entity Condition Type)"
description: "Checks whether the entity is looking at the moon with nothing solid in the way."
navigation_title: "Looking At Moon"
---

Checks whether the entity is looking at the moon. The moon has to be above the horizon, close to the centre of the entity's view, and not hidden behind a block.

Type ID: `apoli:looking_at_moon`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `cone_angle` | [Float](/docs/datapack/data-types/float) | `6.0` | The largest angle, in degrees, between the direction the entity looks and the direction of the moon. It accepts `0` to `180`. |

`threshold` is accepted as an older way to set the cone. It is the lowest dot product between the direction the entity looks and the direction of the moon, from `-1` to `1`, so `0.995` is about 5.7 degrees. When both fields are given, `cone_angle` is used.

The moon is always opposite the sun, so the condition is false during the day, when the moon is below the horizon, and always false in a dimension without a sky, such as the Nether and the End. Every phase counts, including the new moon. Blocks hide the moon the same way they hide the sun for [apoli:looking_at_sun](/docs/datapack/entity-conditions/looking_at_sun): a block with a solid collision shape does, while glass, glass panes, iron bars, powder snow, water and blocks you can walk through don't.

## Examples

```json
"condition": {
    "type": "apoli:looking_at_moon",
    "cone_angle": 10
}
```

This checks whether the moon is within 10 degrees of the centre of the entity's view.
