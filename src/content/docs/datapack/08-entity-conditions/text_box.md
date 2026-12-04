---
title: "Text Box (Entity Condition Type)"
description: "Checks the text the player typed in a text box of an apoli:gui menu."
navigation_title: "Text Box"
---

Checks the text the player typed in a [text box](/docs/datapack/data-types/gui-text-box) of an [apoli:gui](/docs/datapack/powers/gui) menu. It reads the open menu, or the saved text while the menu is closed.

Type ID: `apoli:text_box`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gui` | [Identifier](/docs/datapack/data-types/identifier) | _required_ | The GUI power, by its ID or its `id`. |
| `text_box` | [String](/docs/datapack/data-types/string) | _required_ | The `id` of the text box. |
| `text` | [String](/docs/datapack/data-types/string) or [Array](/docs/datapack/data-types/array) of Strings | _optional_ | Passes only when the text is exactly one of these. |
| `pattern` | [String](/docs/datapack/data-types/string) | _optional_ | A regular expression the whole text must match. |
| `comparison` | [Comparison](/docs/datapack/data-types/comparison) | _optional_ | Reads the text as a number and compares it with `compare_to`. Text that isn't a number reads as `0`. |
| `compare_to` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | `0` | The number to compare with. |

With none of `text`, `pattern` and `comparison`, the condition passes when the box isn't empty. When several are set, all of them must pass.

## Examples

```json
"condition": {
  "type": "apoli:text_box",
  "gui": "example:vault",
  "text_box": "code",
  "text": "1234"
}
```

This passes when the player has typed `1234` in the `code` box.

```json
"condition": {
  "type": "apoli:text_box",
  "gui": "example:shop",
  "text_box": "amount",
  "comparison": "<=",
  "compare_to": "resource(example:coins)"
}
```

This passes when the number in the `amount` box is no more than the player's coins.
