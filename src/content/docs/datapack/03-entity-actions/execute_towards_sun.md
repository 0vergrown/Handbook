---
title: "Execute Towards Sun (Entity Action Type)"
description: "Runs a command as the entity, turned to face the sun."
navigation_title: "Execute Towards Sun"
---

Runs a command as the entity, turned towards the sun, with local coordinates (`^ ^ ^`) starting at the entity's eyes. Anything in the command that reads the rotation aims at the sun. It is [apoli:execute_command](/docs/datapack/entity-actions/execute_command) with `facing` set to `sun`.

Type ID: `apoli:execute_towards_sun`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | [String](/docs/datapack/data-types/string) | _required_ | The command to run. It can contain [`${}` text](/docs/datapack/data-types/string-expression). |
| `arguments` | Macro Arguments | _optional_ | Values for `$(key)` placeholders in `command`, the same as on [apoli:execute_command](/docs/datapack/entity-actions/execute_command#macro-arguments). |
| `facing` | [String](/docs/datapack/data-types/string) | `"sun"` | `sun` or `moon`. Set it to `moon` to face the moon instead, as [apoli:execute_towards_moon](/docs/datapack/entity-actions/execute_towards_moon) does. |

The command still runs with the entity as `@s`, and `~ ~ ~` is still the entity's feet. The rotation follows the time of day: at noon the sun is straight up, and at night it is below the horizon, so the command faces into the ground. In a dimension with a fixed time, such as the Nether, the rotation comes from that fixed time.

## Examples

```json
"entity_action": {
    "type": "apoli:execute_towards_sun",
    "command": "summon minecraft:marker ^ ^ ^10 {Tags:[\"sun_marker\"]}"
}
```

This places a marker ten blocks from the entity's eyes in the direction of the sun, tagged `sun_marker` so that other commands can find it.
