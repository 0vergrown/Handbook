---
title: "Set String Resource (Entity Action Type)"
description: "Sets the text stored in a string resource power."
navigation_title: "Set String Resource"
---

Sets the text stored in a power that uses the [String Resource power type](/docs/datapack/powers/string_resource).

Type ID: `apoli:set_string_resource`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `resource` | [Identifier](/docs/datapack/data-types/identifier) | _required_ | The ID of the string resource power. |
| `value` | [String Expression](/docs/datapack/data-types/string-expression) | _required_ | The new text, worked out from the entity when the action runs. |

The action does nothing if the entity doesn't have the power. The power's `min_length` and `max_length` still apply: a text that is too short is refused and runs `on_invalid`, and a text that is too long is cut. `on_change` runs only when the stored text actually changes. If `on_change` sets the same resource again, Apoli follows that chain 64 sets deep and ignores any further set.

## Examples

```json
"entity_action": {
    "type": "apoli:set_string_resource",
    "resource": "example:title",
    "value": "Dragonslayer"
}
```

This sets the `example:title` string resource to `Dragonslayer`.

```json
"entity_action": {
    "type": "apoli:set_string_resource",
    "resource": "example:last_held",
    "value": "${mainhand_name}"
}
```

This stores the name of the item in the entity's main hand, keeping its formatting.

```json
"entity_action": {
    "type": "apoli:set_string_resource",
    "resource": "example:title",
    "value": {
        "expression": "upper(example:title)"
    }
}
```

This turns the stored title into capitals. The object form takes the expression without `${` and `}`.
