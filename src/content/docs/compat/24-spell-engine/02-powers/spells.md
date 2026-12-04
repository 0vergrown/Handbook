---
title: "Spells (Power Type)"
description: "Gives the holder spells for as long as the power is active."
navigation_title: "Spells"
---

Gives the holder spells for as long as the power is active, the way a spell book does. The spells join the holder's other spell sources, so active spells are cast with a matching spell weapon, such as a staff, and passive spells work without one. With `always`, active spells can be cast whatever the holder has in hand.

Type ID: `apoli:spells`

> [!NOTE]
> This type needs [Spell Engine](https://modrinth.com/mod/spell-engine) and doesn't exist without it, so a pack that uses it must depend on the mod.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `spells` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _required_ | The IDs of the spells to give. |
| `always` | [Boolean](/docs/datapack/data-types/boolean) | `false` | With `true`, the granted active spells can be cast whatever the holder is holding. With `false`, Spell Engine only casts active spells from the spell item in the main hand. |

The `always` spells are kept apart from the other granted spells, so powers without the field are unaffected. When nothing the holder carries has spells, the `always` spells become the active container.

## Examples

```json
{
  "type": "apoli:spells",
  "spells": ["wizards:fireball", "wizards:fire_breath"]
}
```

The holder can cast Fireball and Fire Breath with any fire staff, without a spell book.

```json
{
  "type": "apoli:spells",
  "spells": ["wizards:fireball", "wizards:fire_breath"],
  "always": true
}
```

The holder can cast Fireball and Fire Breath with an empty hand or any other item, with no staff needed.

```json
{
  "type": "apoli:spells",
  "spells": "my_pack:moonlight_ward",
  "condition": { "type": "apoli:daytime", "inverted": true }
}
```

The holder only has the Moonlight Ward spell at night.

> [!NOTE]
> The power checks its `condition` twice a second, so a spell can take up to half a second to appear or go after the condition changes. Spell Engine sends the change to the player's client by itself.
