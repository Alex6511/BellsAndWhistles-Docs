---
title: "Set up Bells and Whistles features in the in-game editor"
editUrl: false
---

Use Railroader’s car editor to add these Bells and Whistles (B&W) features without editing `Definitions.json` by hand. Each uses the game’s **Script** component. The auxiliary tender also needs the short `Data.rl` file shown below. The editor cannot create that file.

| Feature | Goes on | Script Asset |
| --- | --- | --- |
| Tender bell routing | The tender | `alex6511/TenderBell` |
| Flexible connector (hoses, cables, pipes) | Either car that the connector joins. Set `start` and `end` relative to that car. | `alex6511/FlexibleConnector` |
| Horn selector (which instrument a locomotive with a horn and a whistle starts on) | The locomotive | `alex6511/HornSelector` |
| Aux tender (water car that keeps the tender topped up) | The aux car | `alex6511/AuxTender` |

Driven Animation can play a clip as speed, throttle, reverser position, fuel use or water use changes. Choose the form that matches your pack.

For a pack that requires B&W, use **Add Component → Driven Animation (pack needs B&W)**. In 0.3.1 and earlier, the entry is named **Driven Animation**. See [Driven Animation](/BellsAndWhistles-Docs/0.4.1/driven-animation/) for the settings.

If your pack needs to load without B&W, use a **Script** component with Script Asset `alex6511/DrivenAnimation` and follow [Keep the animation optional](/BellsAndWhistles-Docs/0.4.1/driven-animation/#keep-the-animation-optional).

Other features use enabled Script components too: [GearedSteam](/BellsAndWhistles-Docs/0.4.1/geared-steam/) and [AlternativeFiring](/BellsAndWhistles-Docs/0.4.1/alternative-firing/) on locomotives, [SteamPlant](/BellsAndWhistles-Docs/0.4.1/steam-plants/) on locomotives with B&W 0.4.1 or later, and [FuelStorage/FuelOutlet](/BellsAndWhistles-Docs/0.4.1/fuel-services/) on props. Their guides give the nested parameters and prerequisites. [BWAuthoring](/BellsAndWhistles-Docs/0.4.1/relay-api/#definition-time-helpers) can construct these declarations in Data.rl. For [valve gear](/BellsAndWhistles-Docs/0.4.1/valve-gear/), start with the Unity companion, then use the [valve gear fields](#valve-gear-fields) for changes.

## Before you start

1. Install Bells and Whistles. [Installing Bells and Whistles](/BellsAndWhistles-Docs/0.4.1/installing/) gives the steps.
2. Work on your own pack from `Documents\Railroader\ModDev`, because that is the folder the editor can save to.
3. Add Bells and Whistles to your pack's `Info.json`. [For content authors](/BellsAndWhistles-Docs/0.4.1/authors/#set-up-your-packs-infojson) shows the entry that each feature needs.

## Add a Script component

1. Open **Editor**, pick your mod, and select the car.
2. Choose **Add Component → Script**.
3. Give it a clear **Name**. Renaming preserves the component’s identifier (ID). The editor set the ID from the default name when you added the component, so it starts as `script` (or `script-2`, …). If something refers to the component by ID, as the aux tender's `Data.rl` does, set the ID yourself in the component's ID field.
4. In **Script Asset**, type the asset from the table above exactly as shown. It is case-sensitive and needs the `alex6511/` part.
5. Under **Parameters**, add an entry for each setting you want, set its key, and choose its type (text, whole number, decimal, true/false, list or group). Leave out any setting where the default suits you.
6. Leave **Enabled** checked for a script that should run immediately. Clear it for a disabled horn selector, an optional auxiliary tender or any script that `Data.rl` will turn on after a marker check.
7. Save.

### Fields for the B&W Script Assets

In B&W 0.4.1 and later, the editor shows **Parameters** as fields for four Script Assets: `alex6511/FlexibleConnector`, `alex6511/DrivenAnimation`, `alex6511/AuxTender` and `alex6511/ValveGear`. You don't add entries or choose types for them. Each field shows the value that is written, or the default when nothing is written. Fill in the fields you need in step 5.

- A key that has no field, such as a connector's `name`, is listed under **OtherParameters** in the same group, with its key, type and value.
- When you save, the editor writes only the settings whose fields you changed. Every other key stays as it was written.
- If you change **Script Asset** to or from one of these four, the fields change with it.

If B&W can’t read a parameter, the editor shows the raw keys, types and values. Read the message above the list. For example, `mode "bogus" is not one of speed, time.` tells you which setting failed and what it accepts.

Check the spelling and capitalization of each key. Look for duplicate keys that differ only in case, an old spelling from before 0.3.0 or a value of the wrong type. Also check for numbers written as `"NaN"` or `"Infinity"`. The valve gear throw settings below have a separate rule. Correct the value in the list to bring back the usual fields.

If B&W can read a value but limits it, the fields stay visible. For example, when stiffness exceeds 1, the message shows the value B&W uses. The message updates when you leave the field.

A value you type into a field never takes the fields away. If its reader refuses or corrects it, for example a driven animation's **Time Tolerance** below 0, the fields stay and a line above them gives the reason, so you can correct it in the same field. A number field doesn't take a value that isn't a finite number: when you leave the field, it shows the earlier value again.

#### Valve gear fields

The first time you change a field of a valve gear Script component, the editor also saves `schemaVersion` 1 and `engineSetIdentifier` if they are missing. Bells and Whistles needs both to read the valve gear. `engineSetIdentifier` is saved empty, which means the locomotive's own drivers. While the valve gear's settings can't be read as written, a line above its fields, or above the list, gives the reason. The line changes when you leave a field.

The three valve gear fields use degrees. Enter **Take Throw**, **Neutral Offset** and **Throw Limit** with a decimal point or comma.

| What you see | What it means |
| --- | --- |
| Empty field | The setting is absent from `Definitions.json`. Clear a field to remove the setting. |
| The old value returns when you leave a field | The editor could not save the text as a number. |
| A quoted value such as `"30"` or `"NaN"` | The file contains text. Read the message above the fields, then enter a number of degrees. |

[Throw settings](/BellsAndWhistles-Docs/0.4.1/valve-gear/#throw-settings) explains the three numbers. The [valve gear guide](/BellsAndWhistles-Docs/0.4.1/valve-gear/) explains the three takes that **Forward**, **Neutral** and **Reverse** name.

## Tender bell

The tender needs a real `Bell` component whose animation clip exists in the tender model. Leave cab bell controls on the locomotive.

With that, Bells and Whistles already rings the tender bell with the locomotive's bell. You don't need any setup for that. Add a TenderBell Script component only to change the routing or to stop Bells and Whistles from driving the bell.

| Parameter | Type | Default | Meaning |
| --- | --- | --- | --- |
| `routing` | text | `mirror` | `mirror`: the tender bell rings whenever the locomotive bell is on. `headlightDirection`: with only the rear headlight on, the tender bell rings alone; in any other case, the locomotive bell rings alone. |
| `enabled` | true/false | true | `false` stops Bells and Whistles from driving this tender's bells. |

Set `enabled` under **Parameters**. Unticking the component's **Enabled** box doesn't do the same. Bells and Whistles then ignores the component, and the tender bell behaves as if the tender had no TenderBell component.

In the in-game editor of B&W 0.4.1 and later, a TenderBell component that is off in `Definitions.json` is shown in the preview when the pack that holds the tender's definition has a `Data.rl`.

## Flexible connector

In B&W 0.4.1 and later, these parameters are [fields](#fields-for-the-bw-script-assets): **Start** and **End** each have **Car**, a **Path** list, **Rotation** with X, Y and Z, and **Use Transform Rotation**. The table gives the types to choose in earlier versions.

| Parameter | Type | Meaning |
| --- | --- | --- |
| `start`, `end` | group, or text | Each end of the connector. As a group: `car` (text: `self`, `front`, `rear`, `a`, `b`, `tender` or `locomotive`), `path` (list of text: transform names from the car's main body), optional `rotation` (list of 3 decimals), optional `useTransformRotation` (true/false). As text: a path such as `Boiler/BranchPipeSocket_L` on the same car. |
| `preset` | text | `Hose`, `AirLine`, `Cable`, `RigidPipe`, `RigidSteamPipe` or `Chain`. |
| `curve` | text | `linear`, `bezier` or `none`. |
| `smoothing` | whole number | Render subdivisions per segment for `bezier`, 1 to 16. |
| `radius` | decimal | Tube radius in metres. |
| `length` / `slack` | decimal | Fixed length, or a multiple of the endpoint distance (at least 1.0). |
| `segments` / `axialSegments` | whole number | Simulated segments along the tube / faces around it. |
| `stiffness`, `damping` | decimal | 0.0 to 1.0. |
| `gravity`, `maxBendDegrees` | decimal | Downward pull; sharpest bend allowed between segments. |
| `solverIterations` | whole number | Constraint passes per simulation step. |
| `color` | text | `#rrggbb` or `#rrggbbaa`. |
| `material` | text | `generated` (default) or `airHose` to borrow the car's air-hose material. |

Every parameter except `start` and `end` is optional; the preset fills in the rest. [Flexible Connectors](/BellsAndWhistles-Docs/0.4.1/flexible-connectors/#parameters) explains each one in more detail.

In B&W 0.4.1 and later, a rotation you change while **Use Transform Rotation** isn't ticked is saved, with the box saved unticked. It isn't used until you tick the box. Set it back to zero and it is taken out again.

### A part on an articulated locomotive's engine set

This needs B&W 0.4.1 or later.

Enter `car` and each name in `path` by hand. The editor has no transform picker.

For a part on another engine set, start `path` with `@engineSet:<identifier>`. Replace `<identifier>` with the exact **Identifier** from the locomotive definition. Then add the transform names starting at that engine set’s body. If only the capitalization differs, the B&W log shows the spelling to use.

This is the text the game saves when you choose **EngineSet: …** in another component's **Parent Body** list. You can copy a path from such a component in `Definitions.json`.

Typing `@engineSet:<identifier>` into `car` also works, for an engine set on the car that has the component. See [Parts on an articulated locomotive's engine set](/BellsAndWhistles-Docs/0.4.1/flexible-connectors/#parts-on-an-articulated-locomotives-engine-set).

With Bells and Whistles installed, **Add Component** also lists **Flexible Connector (pack needs B&W)**. In 0.3.1 and earlier, the entry is named **Flexible Connector**. That is the older component kind, with the settings as fields instead of parameters. A pack that uses it can't load its cars without Bells and Whistles, so use the Script component instead. In B&W 0.4.1 and later, the Script component has the same fields.

## Horn selector

The locomotive needs a whistle and a horn. Add them with **Add Component → Whistle** and **Add Component → Horn**. Players then get the **Horn and Whistle** section in Customize, with no other setup.

Add a HornSelector Script component only to change which instrument the locomotive starts on.

| Parameter | Type | Default | Meaning |
| --- | --- | --- | --- |
| `default` | text | `whistle` on a steam locomotive, `horn` on any other | `whistle` or `horn`: the instrument the Whistle/Horn control plays until a player picks one in Customize. |

Untick the HornSelector component's **Enabled** box. Bells and Whistles reads it anyway, and players without Bells and Whistles then get no script error.

[Horn and Whistle](/BellsAndWhistles-Docs/0.4.1/horn-and-whistle/) explains what players get.

## Aux tender

Put this on the aux water car, not on the locomotive's own tender.

| Parameter | Type | Default | Meaning |
| --- | --- | --- | --- |
| `load` | text | `rr/water` | The load to pass forward. The aux car and the receiving tender or locomotive must both carry it. |

Type the key as `load`, in lower case. The script matches the name exactly, so a `Load` entry is not read and the car shares `rr/water`. In B&W 0.4.1 and later, the **Load** field writes the key `load` for you. [Opt a car in](/BellsAndWhistles-Docs/0.4.1/aux-tender/#1-add-a-disabled-script-component-to-the-aux-car) says which versions warn about it.

The car also needs:

- A load slot for that load (for water, `requiredLoadIdentifier` `rr/water`).
- Its water **LoadTarget** and **LoadAnimation** components pointing at that slot. **Slot Index** counts from 0, so a car whose only slot is water uses 0. If it points past the last slot, water columns can't fill the car.
- A car type that does **not** start with `LT`, because the game treats `LT…` cars as locomotive tenders. `AUX` is one you can use.
- A `basePrice` above 0 in its definition, if players should be able to buy it. See [Opt a car in](/BellsAndWhistles-Docs/0.4.1/aux-tender/#1-add-a-disabled-script-component-to-the-aux-car).

### Finish the setup: turn the component on from Data.rl

Do all three steps. They also keep the car loading cleanly for players without Bells and Whistles.

1. Name the Script component **Aux Tender**, set its **ID** to `aux-tender`, and **untick Enabled**. The game never builds a disabled component, so players without Bells and Whistles get a plain water car and no warnings.
2. In your pack's `Info.json`, add a load-order hint. It is not a dependency, and it is skipped silently when Bells and Whistles isn't installed:

    ```json
    "load": { "after": ["alex6511/bells-and-whistles"] }
    ```

3. Add `Scripts/Data.rl` to your pack. If your pack already has `Scripts/Data.rl`, follow [Turn the component on from Data.rl](/BellsAndWhistles-Docs/0.4.1/aux-tender/#3-turn-the-component-on-from-datarl) instead.

    Use one `definitions.merge` call for each aux car or livery:

    ```text title="Scripts/Data.rl"
    func modifyDefinitions(definitions) {
        if definitions._getDefinition("alex6511/aux-tender-api-v1") != null {
            definitions.merge("your-domain/your-aux-car", {
                "definition": { "components": { "aux-tender": { "enabled": true } } }
            })
        }
    }
    ```

    `alex6511/aux-tender-api-v1` only exists when Bells and Whistles is installed. In B&W 0.4.1 and later, the auxiliary tender part must also have loaded. So the component turns on exactly when the script is there to run it.

    Keep the leading underscore in `_getDefinition`. Railroader 0.6.3 has no `getDefinition`, and a script that calls it stops with an error.

    When you save in the editor, your `Definitions.json` keeps the component disabled. That is what you want: `Data.rl` turns it on each time the game loads definitions.

    The game doesn't run any pack's `Data.rl` in its editor. It logs `Data.rl doesn't run in the editor.` for each pack that has one. In B&W 0.4.1 and later, the editor's preview still shows the aux tender, because your pack has a `Data.rl`. See [Optional parts in the editor's preview](#optional-parts-in-the-editors-preview).

[Auxiliary Tenders](/BellsAndWhistles-Docs/0.4.1/aux-tender/) describes what players then get: an **Auxiliary Tender** section in Customize (status, feed on/off, refill threshold, transfer rate, top-off button) and blue tints in the train strip.

## Optional parts in the editor's preview

The game doesn't run any pack's `Data.rl` in its editor. A part that your `Data.rl` switches on is therefore off in the editor, and a part that `Data.rl` adds as a whole component isn't in the editor at all.

In B&W 0.4.1 and later, if the pack contains `Data.rl`, the editor shows disabled valve gear, flexible connector, auxiliary tender, driven animation and tender bell scripts as active in the preview. Saving leaves them disabled in `Definitions.json`.

The editor never runs `Data.rl`. Check in the game that the script enables the parts you intended. The message above **Enabled** reads "Off in Definitions.json. The editor doesn't run this pack's Data.rl, which can switch it on, so the preview shows it. Saving keeps it off."

The part's **Enabled** box stays unticked, and saving keeps it off. Don't tick **Enabled** to see the part. If you save it ticked, players without Bells and Whistles get an error for it. See [Make B&W parts optional](/BellsAndWhistles-Docs/0.4.1/authors/#make-bw-parts-optional).

In a pack without a `Data.rl`, the preview shows these parts as `Definitions.json` has them: a part that is off stays off. If you add or remove `Data.rl` while the editor is open, the preview follows at your next edit or reload.
