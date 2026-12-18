---
title: "Execute Towards Moon (Entity Action Type)"
description: "Runs a command as the entity, turned to face the moon."
navigation_title: "Execute Towards Moon"
---

Runs a command as the entity, turned towards the moon, with local coordinates (`^ ^ ^`) starting at the entity's eyes. Anything in the command that reads the rotation aims at the moon. It is [apoli:execute_command](/docs/datapack/entity-actions/execute_command) with `facing` set to `moon`.

Type ID: `apoli:execute_towards_moon`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | [String](/docs/datapack/data-types/string) | _required_ | The command to run. It can contain [`${}` text](/docs/datapack/data-types/string-expression). |
| `arguments` | Macro Arguments | _optional_ | Values for `$(key)` placeholders in `command`, the same as on [apoli:execute_command](/docs/datapack/entity-actions/execute_command#macro-arguments). |
| `facing` | [String](/docs/datapack/data-types/string) | `"moon"` | `sun` or `moon`. Set it to `sun` to face the sun instead, as [apoli:execute_towards_sun](/docs/datapack/entity-actions/execute_towards_sun) does. |

The command still runs with the entity as `@s`, and `~ ~ ~` is still the entity's feet. The moon is always opposite the sun, so at midnight it is straight up, and during the day it is below the horizon and the command faces into the ground. The moon's phase makes no difference.

## Examples

```json
"entity_action": {
    "type": "apoli:execute_towards_moon",
    "command": "particle minecraft:end_rod ^ ^ ^2 0 0 0 0 1"
}
```

This shows a single particle two blocks in front of the entity's eyes, in the direction of the moon.
