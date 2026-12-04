---
title: "Modify Spell (Power Type)"
description: "Changes the cast time, cooldown and range of the holder's spells."
navigation_title: "Modify Spell"
---

Changes the cast time, cooldown and range of the holder's spells. The changes apply to the value Spell Engine has already worked out, so they come after spell haste.

Type ID: `apoli:modify_spell`

> [!NOTE]
> This type needs [Spell Engine](https://modrinth.com/mod/spell-engine) and doesn't exist without it, so a pack that uses it must depend on the mod.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `spell` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Spell IDs to match. Put `#` in front of an ID to name a spell tag. Without it, every spell matches. |
| `school` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Spell schools to match, such as `spell_power:fire`. Without it, every school matches. |
| `cast_time` | [Attribute Modifier](/docs/datapack/data-types/attribute-modifier) or [Array](/docs/datapack/data-types/array) of them | _optional_ | Changes the cast time, in seconds. |
| `cooldown` | [Attribute Modifier](/docs/datapack/data-types/attribute-modifier) or [Array](/docs/datapack/data-types/array) of them | _optional_ | Changes the cooldown, in seconds. |
| `range` | [Attribute Modifier](/docs/datapack/data-types/attribute-modifier) or [Array](/docs/datapack/data-types/array) of them | _optional_ | Changes the range, in blocks. |

A spell is changed when it matches both `spell` and `school`. The `add` operations take seconds or blocks, and the `multiply` operations take a fraction, so `-0.5` with `multiply_total_multiplicative` halves the value. When several powers match the same spell, their modifiers are applied together in operation order. A result below zero becomes zero.

The cast bar and the target search read the new values on the holder's own game, so the power is resolved on the client as well as on the server.

## Examples

```json
{
  "type": "apoli:modify_spell",
  "school": "spell_power:fire",
  "cast_time": {
    "operation": "multiply_total_multiplicative",
    "value": -0.5
  },
  "cooldown": {
    "operation": "add_base_early",
    "value": -2
  }
}
```

Fire spells cast twice as fast and come back two seconds sooner.

```json
{
  "type": "apoli:modify_spell",
  "range": {
    "operation": "add_base_early",
    "value": 8
  },
  "condition": {
    "type": "apoli:sneaking"
  }
}
```

Every spell reaches eight blocks further while the holder sneaks.
