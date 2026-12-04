---
title: "Prevent Spell Cast (Power Type)"
description: "Stops the holder from casting spells."
navigation_title: "Prevent Spell Cast"
---

Stops the holder from casting the matching spells. The check runs whenever Spell Engine decides whether a cast may start, on the client before the request is sent and again on the server.

Type ID: `apoli:prevent_spell_cast`

> [!NOTE]
> This type needs [Spell Engine](https://modrinth.com/mod/spell-engine) and doesn't exist without it, so a pack that uses it must depend on the mod.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `spell` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Spell IDs to match. Put `#` in front of an ID to name a spell tag. Without it, every spell matches. |
| `school` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Spell schools to match, such as `spell_power:fire`. Without it, every school matches. |
| `message` | [Text Component](/docs/datapack/data-types/text-component) | _optional_ | Shown above the hotbar when a cast is blocked. Without it, nothing is shown. |

## Examples

```json
{
  "type": "apoli:prevent_spell_cast",
  "condition": { "type": "apoli:submerged_in", "fluid": "minecraft:water" }
}
```

The holder can't cast any spell while underwater.

```json
{
  "type": "apoli:prevent_spell_cast",
  "school": ["spell_power:soul", "spell_power:arcane"]
}
```

The holder can never cast soul or arcane spells, whatever item they hold.

```json
{
  "type": "apoli:prevent_spell_cast",
  "condition": { "type": "apoli:status_effect", "effect": "minecraft:weakness" },
  "message": { "text": "You're too weak to cast.", "color": "gray" }
}
```

While the holder has Weakness, casting is blocked and the message shows above the hotbar.
