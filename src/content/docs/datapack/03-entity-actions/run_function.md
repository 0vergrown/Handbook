---
title: "Run Function (Entity Action Type)"
description: "Runs an apoli:function power by ID, with arguments."
navigation_title: "Run Function"
---

Runs an [`apoli:function`](/docs/datapack/powers/function) power by ID and passes it arguments.

Type ID: `apoli:run_function`

The entity doesn't need to hold the function power. The ID is looked up in the loaded powers, so one function serves every power in the pack.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `function` | [Identifier](/docs/datapack/data-types/identifier) | _required_ | The `apoli:function` power to run. |
| `arguments` | [Object](/docs/datapack/data-types/object) | `{}` | One entry per parameter the function declares. A value can be any JSON the target field accepts. |
| `use_expressions` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Reads every string in `arguments` as an [Expression](/docs/datapack/data-types/expression) and passes the number it works out to, evaluated on the entity each time the action runs. A whole number is passed as an integer. Numbers, booleans and objects pass through as they are. |

> [!WARNING]
> With `use_expressions`, a string argument that isn't an expression stops the power from loading, and an ID such as `minecraft:diamond` reads as a resource and turns into a number. Pass text arguments from a separate `apoli:run_function` without `use_expressions`.

## Examples

```json
{
  "type": "apoli:run_function",
  "function": "example:hurt",
  "arguments": {
    "amount": 3
  }
}
```

With values worked out when it runs:

```json
{
  "type": "apoli:run_function",
  "function": "example:hurt",
  "use_expressions": true,
  "arguments": {
    "amount": "health / 4"
  }
}
```

This passes a quarter of the entity's current health as `amount`.

Without arguments:

```json
{
  "type": "apoli:run_function",
  "function": "example:launch"
}
```

## Notes

> [!NOTE]
> The function's own `condition` is checked before it runs, so a function can gate itself for every caller at once.

> [!NOTE]
> A missing power, a power that isn't an `apoli:function`, a missing argument, or going past the cap of 16 nested calls each log a warning once per function ID per data pack load, then do nothing. None of them interrupt the surrounding action list.
