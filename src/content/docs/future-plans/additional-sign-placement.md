---
title: Additional Sign Placement API
description: Coming soon in B&W 0.4.2. Add your own sign types to Railroader’s Place Sign menu with Relay or C#.
---

:::caution[Coming soon in B&W 0.4.2]

This development guide describes the planned sign API for **Bells and Whistles 0.4.2**. The target game version is **Railroader 0.6.3**. The API can change before release. B&W 0.4.1 doesn’t include it.

:::

Register a type once, then let players choose it in **Place Sign**. Railroader handles placement permissions, the preview, moving, editing and deletion. Registration alone places nothing on a railroad.

Both examples add a fictional **Valley Yard** entry. Its face reads **YARD**, and Auto Engineer (AE) warns the crew on approach. Use **one** example per sign. Both interfaces share the same IDs.

## Declare the dependency

Include these requirements in your pack’s `Info.json` when you target the 0.4.2 release. Keep any other dependencies your pack needs.

```json
{
  "dependencies": {
    "required": [
      "rr/game >=0.6.3",
      "alex6511/bells-and-whistles >=0.4.2"
    ]
  }
}
```

## Register with Relay

Put this in your runtime `Scripts/Main.rl`. If you already have an `onWorldLoad` function, add the import at the top of the file and put the registration inside that function. The module requires a full runtime interpreter. It’s unavailable in `Data.rl`.

```text
import "alex6511/BWSigns" as signs

func onWorldLoad(ctx) {
    let result = signs.register({
        "id": "valley/yard",
        "label": "Valley Yard",
        "text": "YARD",
        "color": "#F4D64D",
        "behavior": "warn"
    })
    if !result["ok"] { throw result["message"] }
}
```

- `signs.capabilities()["signApiVersion"]` reports the sign API version, initially `1`.
- `signs.register(definition)` returns the registered ID. `signs.list()` returns the available IDs.
- `signs.unregister("valley/yard")` removes your registration and returns its ID. A script can remove only its own entries. B&W clears Relay registrations when their script or world unloads.

Except for `capabilities()`, these functions return a dictionary. On success, `ok` is true and `value` contains the result. On failure, `ok` is false. Read `code` and `message` for the reason.

## Register with C#

Reference the 0.4.2 game build of `BellsAndWhistles.dll` and Railroader’s modding assembly. Keep B&W as a separate dependency. Run registration and disposal on the game thread.

```csharp
using System;
using BellsAndWhistles.Signs;
using Railroader.Modding;

public sealed class ValleySigns : IModEntryPoint
{
    private IDisposable registration;

    public void OnModLoad(IModContext context)
    {
        registration = SignRegistry.Register(
            "valley/yard", "Valley Yard", "YARD", "#F4D64D", SignBehavior.Warn);
    }

    public void OnModUnload()
    {
        registration?.Dispose();
        registration = null;
    }
}
```

Keep the returned `IDisposable` for the life of the registration. Disposing it twice is safe. `SignRegistry.List()` returns a snapshot of available IDs. Invalid arguments raise `ArgumentException`. Reusing a registered ID raises `InvalidOperationException`.

## Choose the sign fields

Use these Relay keys or C# parameter names in the order shown.

| Field | Meaning |
| --- | --- |
| `id` | Required. A stable `domain/name` of up to 32 characters, including the slash. Each part starts with a lowercase letter or digit and may also contain dots, underscores and hyphens. The domains `bw` and `rr` are reserved. |
| `label` | Required. The menu name, 1–48 characters. |
| `text` | Required. The short face text, 1–16 characters. Keep it short enough to read at a distance. |
| `color` | Optional. Face color as `#RRGGBB`. Defaults to white, `#FFFFFF`. |
| `behavior` | Optional. Use a Relay string or a C# `SignBehavior` value from the table below. Defaults to display only. |
| `prop` | Optional. A loaded `domain/name` prop definition for display-only signs. Its model replaces the standard face. If the definition is missing, the menu omits the entry. |

Use plain text without markup for the label and face. A saved sign keeps its ID. Changing the ID after release breaks the link to existing placements.

| Relay | C# | AE response |
| --- | --- | --- |
| `"display"` | `Display` | No change. |
| `"warn"` | `Warn` | Announce the label once on approach. |
| `"whistle"` | `Whistle` | Request the game’s crossing sequence when the train reaches the sign. Normal game signal settings apply. |
| `"stop"` | `Stop` | Stop short and wait for **Pass Stop Board** in that train’s AE orders. Permission applies to one pass. |
| `"speed"` | `Speed` | Let the player choose a speed in mph. The number replaces the face text. AE plans to slow before reaching the sign. |
| `"resume"` | `Resume` | End the temporary limit. Lower track limits, train orders and other restrictions still apply. |

## Check your registration

1. In **Library of Stuff → Bells and Whistles**, leave **Additional Sign Placement** on. It defaults to on.
2. Open the track menu on completed track your railroad owns. Select **Place Sign** and find **Valley Yard** under **Type**.
3. Press **Space** to flip the preview. Face the sign toward approaching trains and click to place it.
4. Right-click the sign and select **Edit Sign** to move or delete it.

If the entry is missing, reopen **Place Sign** after registration, check the returned ID and check that any required prop has loaded. In multiplayer, use matching registrations on the host and clients. The host plans AE movements.

The development checks cover registration, ownership and the Relay import. Confirm display, placement and AE behavior in your target game build before distributing a pack.
