---
title: "String Resource (Power Type)"
description: "Stores a piece of text on the entity, such as a chosen title or the last command word, and runs actions when it changes."
navigation_title: "String Resource"
---

Stores a piece of text on the entity that has the power, the way [apoli:resource](/docs/datapack/powers/resource) stores a number. The text is saved with the entity, so it survives the entity unloading and the server restarting.

Type ID: `apoli:string_resource`

Change the text with [apoli:set_string_resource](/docs/datapack/entity-actions/set_string_resource) and test it with the [apoli:string](/docs/datapack/entity-conditions/string) entity condition. Inside any [String Expression](/docs/datapack/data-types/string-expression), the power's ID reads the text, so `${example:title}` shows it.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `start_value` | [String Expression](/docs/datapack/data-types/string-expression) | `""` | The text when the entity first gets the power. It is worked out once, from the entity, at that moment. |
| `min_length` | [Integer](/docs/datapack/data-types/integer) | `0` | The fewest characters the text can have. A shorter new text is refused, the old text stays, and `on_invalid` runs. |
| `max_length` | [Integer](/docs/datapack/data-types/integer) | _no limit_ | The most characters the text can have. A longer new text is cut to this length. |
| `on_change` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the entity each time the text changes. Setting the same text again doesn't count. |
| `on_invalid` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the entity when a new text is refused for being shorter than `min_length`. |

The text can be at most 21845 characters long, whatever `max_length` says. Formatted text, such as an item's name or `display_name`, keeps its colours unless it has to be cut. When the entity loses the power, the text is deleted, and getting the power again starts over from `start_value`.

> [!NOTE]
> A player's own string resources are sent to their client, so client-side powers can read them for that player. The string resources of other players and of mobs stay on the server, and on a client their IDs read the way a missing resource does.

## Examples

```json
{
    "type": "apoli:string_resource",
    "start_value": "Wanderer",
    "max_length": 24,
    "on_change": {
        "type": "apoli:execute_command",
        "command": "tellraw @s \"You are now known as ${example:title}\""
    }
}
```

Saved as `data/example/powers/title.json`, this stores a title that starts as `Wanderer`, is never longer than 24 characters, and tells the player each time it changes.
