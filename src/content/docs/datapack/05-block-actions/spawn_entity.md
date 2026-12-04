---
title: "Spawn Entity (Block Action Type)"
description: "Spawns an entity at the block's position."
navigation_title: "Spawn Entity"
---

Spawns an entity at the block's position, or at an offset from it.

Type ID: `apoli:spawn_entity`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `entity_type` | [Identifier](/docs/datapack/data-types/identifier) | _required_ | The ID of the entity type to spawn. |
| `tag` | [NBT](/docs/datapack/data-types/nbt) | _optional_ | NBT data applied to the spawned entity. |
| `entity_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the spawned entity. |
| `offset` | [Vector](/docs/datapack/data-types/vector) | `{"x": 0, "y": 0, "z": 0}` | Moves the spawn point away from the bottom centre of the block by this much, in world axes. |

> [!NOTE]
> The action runs on any spawned entity, living or not, including markers, arrows, item frames and armour stands.

> [!NOTE]
> With a `tag`, a mob skips the random setup it would get from a natural spawn, the same as `/summon` with NBT. A slime keeps the `Size` from the tag instead of rolling its own, and a skeleton gets no bow unless the tag gives it `HandItems`. Without a `tag`, or with an empty one, the mob gets that setup. Entities in the tag's `Passengers` list spawn riding the new entity.

## Examples

```json
"block_action": {
	"type": "apoli:spawn_entity",
	"entity_type": "minecraft:vex",
	"entity_action": {
		"type": "apoli:grant_power",
		"power": "apoli:arcane_skin",
		"source": "*:*"
	}
}
```

This summons a vex at the block's position and grants it the `apoli:arcane_skin` power, with the ID of the power the action is written in as the source.

```json
"block_action": {
	"type": "apoli:spawn_entity",
	"entity_type": "minecraft:lightning_bolt",
	"offset": { "y": 1 }
}
```

This strikes lightning on top of the block instead of inside it.
