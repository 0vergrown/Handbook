---
title: "Prevent Gun Reload (Power Type)"
description: "Stops the holder from reloading."
navigation_title: "Prevent Gun Reload"
---

Stops the holder from reloading the matching guns. TACZ cancels its reload event, and Point Blank refuses the reload on the client and on the server.

Type ID: `apoli:prevent_gun_reload`

> [!NOTE]
> This type needs [Vic's Point Blank](https://modrinth.com/mod/vics-point-blank) or [Timeless and Classics Zero](https://modrinth.com/mod/timeless-and-classics-zero) and doesn't exist without one of them.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gun` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Guns to match. For Point Blank this is the gun's item ID, such as `pointblank:glock17`, and for TACZ the gun ID from its gun pack, such as `tacz:ak47`. Without it, every gun matches. |
| `gun_type` | [String](/docs/datapack/data-types/string) or [Array](/docs/datapack/data-types/array) of Strings | _optional_ | Gun types to match: `pistol` or `rifle` for Point Blank, and the type from the gun pack for TACZ, such as `pistol`, `rifle` or `sniper`. Without it, every type matches. |
| `message` | [Text Component](/docs/datapack/data-types/text-component) | _optional_ | Shown above the hotbar each time the power stops the holder. |

## Examples

```json
{
  "type": "apoli:prevent_gun_reload",
  "condition": { "type": "apoli:sprinting" },
  "message": { "text": "Stop running to reload", "color": "gray" }
}
```

The holder can't reload while sprinting, and is told so when they try.
