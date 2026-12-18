---
title: "Disguised (Entity Condition Type)"
description: "Checks whether the entity is disguised, and optionally what it is disguised as."
navigation_title: "Disguised"
aliases: ["disguised_as"]
---

Checks whether the entity is disguised, by [Disguise As](/docs/datapack/entity-actions/disguise_as) or by the [Disguise](/docs/datapack/bientity-actions/disguise) bi-entity action. With no fields it passes for any disguise, and each field narrows it to what the entity is disguised as. It was ported from the Sync mod.

Type ID: `apoli:disguised` (also `apoli:disguised_as`)

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `entity_type` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | The entity type of the disguise, or an entity type tag written with a leading `#`. A player disguise has the type `minecraft:player`. |
| `player_name` | [String](/docs/datapack/data-types/string) | _optional_ | The name of the player the entity is disguised as, ignoring case. A disguise as an entity never matches. |
| `player_uuid` | [String](/docs/datapack/data-types/string) | _optional_ | The UUID of the player the entity is disguised as, in the hyphenated form. A disguise as an entity never matches. |

Every field you give has to match. To check whether the entity is disguised as one particular entity in the world, use the [Disguised](/docs/datapack/bientity-conditions/disguised) bi-entity condition.

> [!NOTE]
> A Walkers or Woodwalkers shape counts as a disguise when only `entity_type` is given, since a shape is always a mob.

## Examples

```json
"condition": {
    "type": "apoli:disguised"
}
```

This passes while the entity is disguised as anything.

```json
"condition": {
    "type": "apoli:disguised_as",
    "entity_type": "#minecraft:skeletons"
}
```

This passes while the entity is disguised as any kind of skeleton.

```json
"condition": {
    "type": "apoli:disguised_as",
    "player_name": "Notch"
}
```

This passes while the entity is disguised as the player Notch.
