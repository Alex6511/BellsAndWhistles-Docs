---
title: "Set up Bells and Whistles features in the in-game editor"
---

You can set up the bell, connector, horn and auxiliary-tender features below in Railroader's car editor, without editing `Definitions.json` by hand. The features in the table below use the game's own **Script** component. The editor can't create the small `Data.rl` file that the aux tender uses, so this page gives it below.

| Feature | Goes on | Script Asset |
| --- | --- | --- |
| Tender bell routing | The tender | `alex6511/TenderBell` |
| Flexible connector (hoses, cables, pipes) | Either car that the connector joins. Set `start` and `end` relative to that car. | `alex6511/FlexibleConnector` |
| Horn selector (which instrument a locomotive with a horn and a whistle starts on) | The locomotive | `alex6511/HornSelector` |
| Aux tender (water car that keeps the tender topped up) | The aux car | `alex6511/AuxTender` |

Driven Animation plays an animation clip driven by a car's speed or a locomotive's throttle, reverser, fuel use or water use. It has both an editor component kind and a standard Script carrier (`alex6511/DrivenAnimation`).

Add Driven Animation with **Add Component → Driven Animation**. In development builds after 0.3.1, the entry is called **Driven Animation (pack needs B&W)**. [Driven Animation](/BellsAndWhistles-Docs/driven-animation/) explains its settings. A pack that uses that component kind doesn't load without Bells and Whistles. For a pack that must also load without it, add a Script component with Script Asset `alex6511/DrivenAnimation` instead, and see [Make B&W parts optional](/BellsAndWhistles-Docs/authors/#make-bw-parts-optional).

The new 0.3.0 integrations use additional enabled Script carriers: [GearedSteam](/BellsAndWhistles-Docs/geared-steam/) and [AlternativeFiring](/BellsAndWhistles-Docs/alternative-firing/) on locomotives, and [FuelStorage/FuelOutlet](/BellsAndWhistles-Docs/fuel-services/) on props. Their guides give the nested parameters and prerequisites. [BWAuthoring](/BellsAndWhistles-Docs/relay-api/#definition-time-helpers) can construct these declarations in Data.rl.

## Before you start

1. Install Bells and Whistles. [Installing Bells and Whistles](/BellsAndWhistles-Docs/installing/) gives the steps.
2. Work on your own pack from `Documents\Railroader\ModDev`, because that is the folder the editor can save to.
3. Add Bells and Whistles to your pack's `Info.json`. [For content authors](/BellsAndWhistles-Docs/authors/#set-up-your-packs-infojson) shows the entry that each feature needs.

## Add a Script component

1. Open **Editor**, pick your mod, and select the car.
2. Choose **Add Component → Script**.
3. Give it a clear **Name**. Renaming doesn't change the component's ID. The editor set the ID from the default name when you added the component, so it starts as `script` (or `script-2`, …). If something refers to the component by ID, as the aux tender's `Data.rl` does, set the ID yourself in the component's ID field.
4. In **Script Asset**, type the asset from the table above exactly as shown. It is case-sensitive and needs the `alex6511/` part.
5. Under **Parameters**, add an entry for each setting you want, set its key, and choose its type (text, whole number, decimal, true/false, list or group). Leave out any setting where the default suits you.
6. Leave **Enabled** ticked, except for the horn selector and the aux tender (see below).
7. Save.

### Fields for the B&W Script Assets

**Unreleased.** In development builds after 0.3.1, the editor shows **Parameters** as fields for four Script Assets: `alex6511/FlexibleConnector`, `alex6511/DrivenAnimation`, `alex6511/AuxTender` and `alex6511/ValveGear`. You don't add entries or choose types for them. Each field shows the value that is written, or the default when nothing is written. Fill in the fields you need in step 5.

- A key that has no field, such as a connector's `name`, is listed under **OtherParameters** in the same group, with its key, type and value.
- When you save, the editor writes only the settings whose fields you changed. Every other key stays as it was written.
- If you change **Script Asset** to or from one of these four, the fields change with it.

If Bells and Whistles can't read a component's parameters as they are written, the editor shows its own list of keys, types and values for them. A line above the list says why. The line names the setting to fix and what it should be, for example `mode "bogus" is not one of speed, time.` Causes are, for example: a key in the wrong case, two keys that differ only in case, a value of the wrong type, a number written as `"NaN"` or `"Infinity"` (except in the valve gear's throw settings, below), or a spelling from before 0.3.0. Fix it in the list, and the fields come back.

If Bells and Whistles reads a value but uses another one instead, for example a stiffness above 1, the fields stay. A line above them says what is used. The line follows your edits: when you leave a field, it appears or goes with its cause.

A value you type into a field never takes the fields away. If its reader refuses or corrects it, for example a driven animation's **Time Tolerance** below 0, the fields stay and a line above them gives the reason, so you can correct it in the same field. A number field doesn't take a value that isn't a finite number: when you leave the field, it shows the earlier value again.

#### Valve gear fields

The first time you change a field of a valve gear Script component, the editor also saves `schemaVersion` 1 and `engineSetIdentifier` if they are missing. Bells and Whistles needs both to read the valve gear. `engineSetIdentifier` is saved empty, which means the locomotive's own drivers. While the valve gear's settings can't be read as written, a line above its fields, or above the list, gives the reason. The line changes when you leave a field.

A valve gear has three more fields, in degrees: **Take Throw**, **Neutral Offset** and **Throw Limit**. Each one is empty while `Definitions.json` doesn't have it, and emptying it takes it out of the file. Type the number with a point or a comma. Text that isn't a number isn't saved: when you leave the field, it shows the value the file keeps. A value that `Definitions.json` holds as text, such as `"30"` or `"NaN"`, is shown in quotes. The fields stay, and the line above them says which setting must be a number of degrees. Type the number to correct it.

Valve gear is a [future plan](/BellsAndWhistles-Docs/future-plans/valve-gear/). [Throw settings](/BellsAndWhistles-Docs/future-plans/valve-gear/#throw-settings) explains the three numbers.

## Tender bell

The tender needs a real `Bell` component whose animation clip exists in the tender model. Leave cab bell controls on the locomotive.

With that, Bells and Whistles already rings the tender bell with the locomotive's bell. You don't need any setup for that. Add a TenderBell Script component only to change the routing or to stop Bells and Whistles from driving the bell.

| Parameter | Type | Default | Meaning |
| --- | --- | --- | --- |
| `routing` | text | `mirror` | `mirror`: the tender bell rings whenever the locomotive bell is on. `headlightDirection`: with only the rear headlight on, the tender bell rings alone; in any other case, the locomotive bell rings alone. |
| `enabled` | true/false | true | `false` stops Bells and Whistles from driving this tender's bells. |

Set `enabled` under **Parameters**. Unticking the component's **Enabled** box doesn't do the same. Bells and Whistles then ignores the component, and the tender bell behaves as if the tender had no TenderBell component.

**Unreleased.** In the in-game editor of development builds after 0.3.1, a TenderBell component that is off in `Definitions.json` is shown in the preview when the pack that holds the tender's definition has a `Data.rl`.

## Flexible connector

**Unreleased.** In development builds after 0.3.1, these parameters are [fields](#fields-for-the-bw-script-assets): **Start** and **End** each have **Car**, a **Path** list, **Rotation** with X, Y and Z, and **Use Transform Rotation**. The table gives the types to choose in earlier versions.

| Parameter | Type | Meaning |
| --- | --- | --- |
| `start`, `end` | group, or text | Each end of the connector. As a group: `car` (text: `self`, `front`, `rear`, `a`, `b`, `tender` or `locomotive`), `path` (list of text: transform names from the car's main body), optional `rotation` (list of 3 decimals). As text: a path such as `Boiler/BranchPipeSocket_L` on the same car. |
| `preset` | text | `Hose`, `AirLine`, `Cable`, `RigidPipe`, `RigidSteamPipe` or `Chain`. |
| `curve` | text | `linear`, `bezier` or `none`. |
| `smoothing` | whole number | Render subdivisions per segment for `bezier`, 1 to 16. |
| `radius` | decimal | Tube radius in metres. |
| `length` / `slack` | decimal | Fixed length, or a multiple of the endpoint distance (at least 1.0). |
| `segments` / `axialSegments` | whole number | Simulated segments along the tube / faces around it. |
| `stiffness`, `damping` | decimal | 0.0 to 1.0. |
| `gravity`, `maxBendDegrees` | decimal | Downward pull; sharpest bend allowed between segments. |
| `solverIterations` | whole number | Constraint passes per frame. |
| `color` | text | `#rrggbb` or `#rrggbbaa`. |
| `material` | text | `generated` (default) or `airHose` to borrow the car's air-hose material. |

Every parameter except `start` and `end` is optional; the preset fills in the rest. [Flexible Connectors](/BellsAndWhistles-Docs/flexible-connectors/#parameters) explains each one in more detail.

**Unreleased.** A rotation you change while **Use Transform Rotation** isn't ticked is saved, with the box saved unticked. It isn't used until you tick the box. Set it back to zero and it is taken out again.

### A part on an articulated locomotive's engine set

**Unreleased.** This needs a development build after 0.3.1.

The editor has no list to pick a connector's transform from. You type `car` and each name of `path` yourself. To reach a part on an additional engine set, add `@engineSet:<identifier>` as the first entry of `path`, then the transform names from that engine set's body. `<identifier>` is the engine set's **Identifier** on the locomotive, typed exactly, with the same capital letters. If it differs from an engine set's identifier only in letter case, the warning that Bells and Whistles logs names the engine set and the spelling to write.

This is the text the game saves when you choose **EngineSet: …** in another component's **Parent Body** list. You can copy a path from such a component in `Definitions.json`.

Typing `@engineSet:<identifier>` into `car` also works, for an engine set on the car that has the component. See [Parts on an articulated locomotive's engine set](/BellsAndWhistles-Docs/flexible-connectors/#parts-on-an-articulated-locomotives-engine-set).

With Bells and Whistles installed, **Add Component** also lists **Flexible Connector**, in development builds after 0.3.1 as **Flexible Connector (pack needs B&W)**. That is the older component kind, with the settings as fields instead of parameters. A pack that uses it can't load its cars without Bells and Whistles, so use the Script component instead. In development builds after 0.3.1, the Script component has the same fields.

## Horn selector

The locomotive needs a whistle and a horn. Add them with **Add Component → Whistle** and **Add Component → Horn**. Players then get the **Horn and Whistle** section in Customize, with no other setup.

Add a HornSelector Script component only to change which instrument the locomotive starts on.

| Parameter | Type | Default | Meaning |
| --- | --- | --- | --- |
| `default` | text | `whistle` on a steam locomotive, `horn` on any other | `whistle` or `horn`: the instrument the Whistle/Horn control plays until a player picks one in Customize. |

Untick the HornSelector component's **Enabled** box. Bells and Whistles reads it anyway, and players without Bells and Whistles then get no script error.

[Horn and Whistle](/BellsAndWhistles-Docs/horn-and-whistle/) explains what players get.

## Aux tender

Put this on the aux water car, not on the locomotive's own tender.

| Parameter | Type | Default | Meaning |
| --- | --- | --- | --- |
| `load` | text | `rr/water` | The load to pass forward. The aux car and the receiving tender or locomotive must both carry it. |

Type the key as `load`, in lower case. The script matches the name exactly, so a `Load` entry is not read and the car shares `rr/water`. **Unreleased:** in development builds after 0.3.1, the **Load** field writes the key `load` for you. [Opt a car in](/BellsAndWhistles-Docs/aux-tender/#1-add-a-disabled-script-component-to-the-aux-car) says which versions warn about it.

The car also needs:

- A load slot for that load (for water, `requiredLoadIdentifier` `rr/water`).
- Its water **LoadTarget** and **LoadAnimation** components pointing at that slot. **Slot Index** counts from 0, so a car whose only slot is water uses 0. If it points past the last slot, water columns can't fill the car.
- A car type that does **not** start with `LT`, because the game treats `LT…` cars as locomotive tenders. `AUX` is one you can use.
- A `basePrice` above 0 in its definition, if players should be able to buy it. See [Opt a car in](/BellsAndWhistles-Docs/aux-tender/#1-add-a-disabled-script-component-to-the-aux-car).

### Finish the setup: turn the component on from Data.rl

Do all three steps. They also keep the car loading cleanly for players without Bells and Whistles.

1. Name the Script component **Aux Tender**, set its **ID** to `aux-tender`, and **untick Enabled**. The game never builds a disabled component, so players without Bells and Whistles get a plain water car and no warnings.
2. In your pack's `Info.json`, add a load-order hint. It is not a dependency, and it is skipped silently when Bells and Whistles isn't installed:

    ```json
    "load": { "after": ["alex6511/bells-and-whistles"] }
    ```

3. Add `Scripts/Data.rl` to your pack. If your pack already has `Scripts/Data.rl`, follow [Turn the component on from Data.rl](/BellsAndWhistles-Docs/aux-tender/#3-turn-the-component-on-from-datarl) instead.

    Use one `definitions.merge` call for each aux car or livery:

    ```text title="Scripts/Data.rl"
    func modifyDefinitions(definitions) {
        if definitions._getDefinition("alex6511/aux-tender-api-v1") == null { return }
        definitions.merge("your-domain/your-aux-car", {
            "definition": { "components": { "aux-tender": { "enabled": true } } }
        })
    }
    ```

    `alex6511/aux-tender-api-v1` only exists when Bells and Whistles is installed. So the component turns on exactly when the script is there to run it.

    Keep the leading underscore in `_getDefinition`. Railroader 0.6.3 has no `getDefinition`, and a script that calls it stops with an error.

    When you save in the editor, your `Definitions.json` keeps the component disabled. That is what you want: `Data.rl` turns it on each time the game loads definitions.

    The game doesn't run any pack's `Data.rl` in its editor. It logs `Data.rl doesn't run in the editor.` for each pack that has one. **Unreleased:** in development builds after 0.3.1, the editor's preview still shows the aux tender, because your pack has a `Data.rl`. See [Optional parts in the editor's preview](#optional-parts-in-the-editors-preview).

[Auxiliary Tenders](/BellsAndWhistles-Docs/aux-tender/) describes what players then get: an **Auxiliary Tender** section in Customize (status, feed on/off, refill threshold, transfer rate, top-off button) and blue tints in the train strip.

## Optional parts in the editor's preview

The game doesn't run any pack's `Data.rl` in its editor. A part that your `Data.rl` switches on is therefore off in the editor, and a part that `Data.rl` adds as a whole component isn't in the editor at all.

**Unreleased.** In development builds after 0.3.1, if your pack has a `Data.rl`, the editor's preview shows a valve gear, flexible connector, aux tender, driven animation or tender bell Script component that is off in `Definitions.json` as if it were on. It does so whether or not your `Data.rl` switches that part on, so check in the game that it switches on each part you expect. A line above the part's **Enabled** box reads: "Off in Definitions.json. The editor doesn't run this pack's Data.rl, which can switch it on, so the preview shows it. Saving keeps it off."

The part's **Enabled** box stays unticked, and saving keeps it off. Don't tick **Enabled** to see the part. If you save it ticked, players without Bells and Whistles get an error for it. See [Make B&W parts optional](/BellsAndWhistles-Docs/authors/#make-bw-parts-optional).

In a pack without a `Data.rl`, the preview shows these parts as `Definitions.json` has them: a part that is off stays off. If you add or remove `Data.rl` while the editor is open, the preview follows at your next edit or reload.
