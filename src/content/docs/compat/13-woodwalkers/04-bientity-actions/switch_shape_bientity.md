---
title: "Switch Shape (Bi-Entity Action Type)"
description: "Changes the actor's WoodWalkers shape, copying the target when no shape is named."
navigation_title: "Switch Shape"
aliases: ["change_shape", "morph", "shappoli:switch_shape"]
---

Changes the actor's shape. With no `shape`, the actor copies the target: its entity type, and its NBT unless `nbt` is set, so a black cat turns the actor into a black cat. The [entity action](/docs/compat/woodwalkers/switch_shape) of the same name changes one entity's shape without a target.

Type ID: `apoli:switch_shape` (aliases `apoli:change_shape`, `apoli:morph`, `shappoli:switch_shape`)

> [!NOTE]
> This type needs [WoodWalkers](/docs/compat/woodwalkers/overview) and doesn't exist without it, so a pack that uses it must depend on the mod.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `shape` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | The entity type the actor becomes. Leave it out to copy the target. |
| `nbt` | [NBT](/docs/datapack/data-types/nbt) | _optional_ | Extra NBT for the shape entity. When the shape is copied from the target and this is left out, the target's own NBT is used. |
| `action_on_success` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the actor only if the shape actually changed. WoodWalkers refuses entity types on its blacklist, and an [`apoli:prevent_shape_change`](/docs/compat/woodwalkers/prevent_shape_change) power can refuse too. |

Only a player actor can take a shape. A target that isn't a living entity, such as a boat or an item frame, has no shape to copy, so with no `shape` the actor's shape is cleared.

## Examples

```json
{
  "type": "apoli:action_on_kill",
  "bientity_action": {
    "type": "apoli:switch_shape"
  }
}
```

The player becomes whatever they kill, with its variant.

```json
{
  "type": "apoli:action_on_kill",
  "bientity_action": {
    "type": "apoli:switch_shape",
    "nbt": {},
    "action_on_success": {
      "type": "apoli:play_sound",
      "sound": "minecraft:entity.illusioner.mirror_move"
    }
  }
}
```

This copies the mob's type but not its NBT, so every cat the player kills gives them the same default cat, and a sound plays when the shape changes.
