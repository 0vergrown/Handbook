---
title: "String (Entity Condition Type)"
description: "Compares a piece of text worked out from the entity, such as a string resource or the entity's name."
navigation_title: "String"
---

Compares a piece of text worked out from the entity, such as the text of a [string resource](/docs/datapack/powers/string_resource), the entity's name or the item it holds, with other text.

Type ID: `apoli:string`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | [String Expression](/docs/datapack/data-types/string-expression) | _required_ | The text to test. |
| `comparison` | [String](/docs/datapack/data-types/string) | `"equals"` | How to compare `value` with `compare_to`: `equals`, `not_equals`, `contains`, `starts_with`, `ends_with`, `matches`, `empty` or `not_empty`. |
| `compare_to` | [String Expression](/docs/datapack/data-types/string-expression) | `""` | The text to compare with. `matches` reads it as a Java regular expression that has to match the whole of `value`, and `empty` and `not_empty` ignore it. |
| `ignore_case` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Whether capital and small letters count as the same. |

Both texts are compared without their formatting, so a coloured item name equals the same name typed plainly.

## Examples

```json
"condition": {
    "type": "apoli:string",
    "value": "${example:title}",
    "compare_to": "Dragonslayer"
}
```

This checks whether the `example:title` string resource holds `Dragonslayer`.

```json
"condition": {
    "type": "apoli:string",
    "value": "${mainhand_name}",
    "comparison": "contains",
    "compare_to": "excalibur",
    "ignore_case": true
}
```

This checks whether the name of the item in the entity's main hand contains `excalibur`, in any mix of capitals.

```json
"condition": {
    "type": "apoli:string",
    "value": "${name}",
    "comparison": "matches",
    "compare_to": "[A-Z].*"
}
```

This checks whether the entity's name starts with a capital letter.
