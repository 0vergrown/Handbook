---
title: "GUI Open (Entity Condition Type)"
description: "Checks whether the player has an apoli:gui menu open."
navigation_title: "GUI Open"
---

Checks whether the player has an [apoli:gui](/docs/datapack/powers/gui) menu open.

Type ID: `apoli:gui_open`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gui` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | Only this menu counts, by the GUI power's ID or its `id`. Without it, any GUI menu does. |

## Examples

```json
"condition": {
  "type": "apoli:gui_open",
  "gui": "example:spellbook"
}
```

This passes while the player has the `example:spellbook` menu open.
