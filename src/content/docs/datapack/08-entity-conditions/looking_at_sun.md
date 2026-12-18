---
title: "Looking At Sun (Entity Condition Type)"
description: "Checks whether the entity is looking at the sun with nothing solid in the way."
navigation_title: "Looking At Sun"
---

Checks whether the entity is looking at the sun. The sun has to be above the horizon, close to the centre of the entity's view, and not hidden behind a block.

Type ID: `apoli:looking_at_sun`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `cone_angle` | [Float](/docs/datapack/data-types/float) | `6.0` | The largest angle, in degrees, between the direction the entity looks and the direction of the sun. It accepts `0` to `180`. |

`threshold` is accepted as an older way to set the cone. It is the lowest dot product between the direction the entity looks and the direction of the sun, from `-1` to `1`, so `0.995` is about 5.7 degrees. When both fields are given, `cone_angle` is used.

The condition is always false in a dimension without a sky, such as the Nether and the End, and at night, when the sun is below the horizon. A block with a solid collision shape on the line from the entity's eyes towards the sun hides it, up to the top of the world or 256 blocks away. Glass of every kind, glass panes, iron bars, powder snow and blocks you can walk through, such as tall grass and torches, don't. Water, rain and clouds don't hide it either.

## Examples

```json
"condition": {
    "type": "apoli:looking_at_sun"
}
```

This checks whether the entity is looking straight at the sun.

```json
"condition": {
    "type": "apoli:looking_at_sun",
    "cone_angle": 30
}
```

This also passes while the sun is anywhere within 30 degrees of the centre of the entity's view.
