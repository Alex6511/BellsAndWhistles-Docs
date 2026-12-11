---
title: Operating the simpling valve in B&W 0.4.1 development
description: How a compound locomotive routes steam, how to request simple operation, and how to inspect valve travel.
---

A compound locomotive uses steam twice. Its high-pressure cylinders take steam from the boiler and exhaust into a receiver. Its low-pressure cylinders draw from that receiver. With a simpling valve, the driver can divert the high-pressure exhaust to the stack and admit reduced-pressure fresh steam to the low-pressure cylinders. This can help start a heavy train. Returning to compound operation lets the low-pressure group use the high-pressure group's exhaust again.

## Trying the development build

Use a locomotive whose pack explicitly enables the steam plant. The Virginian AE development integration requires the Virginian AE pack and B&W 0.4.1 development. From the 0.4.1-preview.3 combined kit on, the integration requires that pack under its corrected identifier, `eilelwen/vgn-ae-210102`. A copy of the pack with the earlier identifier `eilelwen/vng-ae-210102` no longer satisfies it. The integration applies to the AE through a separate definition patch. Existing rolling stock keeps its authored setup unless a pack opts it in.

The **standalone 0.4.1 simpling tester** contains the runtime and the AE integration. The **0.4.1-preview.4 combined developer kit** also supports valve gear and includes the Unity companion and practice locomotives. It replaces the 0.4.1-preview.3 combined kit (and the earlier 0.4.1-preview.1 combined kit of December 3, 2026). Choose one runtime per test profile. Both kits use the same cab procedure. The behaviour this page ties to the 0.4.1-preview.4 combined kit needs that kit. The [valve-gear walkthrough](../valve-gear/) covers the combined kit’s authoring tools.

Open the car inspector and expand **Steam plant**. On the AE, the simpling handle in the cab and the inspector's **Simpling valve** control request the same position. Select **Simple** and watch the travel rise toward 1. Select **Compound** to release the manual request. The automatic starting apparatus can still hold the valve open while its sensed pressure is low. Valve travel takes time, and steam still needs an open regulator and a reverser setting to produce sustained effort. In the 0.4.1-preview.4 combined kit, the regulator port uses a two-stage opening: the first quarter of handle travel opens a small pilot valve (reaching about 4% of full effective port area when fully open), and the main valve follows linearly to full area at `1.0`. At low rolling speeds small openings give graded effort rather than jumping straight to near-full force, and from a standstill a small opening builds chest pressure over several seconds. At small openings, open cylinder cocks take a large share of the steam and noticeably reduce effort until the cocks close or the handle is opened further. At full regulator (`1.0`), the full effective port area is open (with wet-steam carryover scaling applied after the curve when priming).

**Boiler (kPa absolute)** includes atmospheric pressure. A cab gauge reading zero psi corresponds to about 101 kPa absolute at the reference atmosphere. The two cylinder groups can develop different forces as their inlet and exhaust pressures change.

**Firing**, **Feedwater**, and **Auxiliaries** each offer an assisted setting and manual levels. Choose **Assisted** on an individual control to return that function to assistance. Water transfers from the tender when the injector feeds the boiler. After a tender runs empty the steam already in the boiler can still do work. Watch boiler pressure and water level before demanding more power.

## Firing, feeding and shutdown

The AE's fireman-side stoker lever can take over firing. Its turret valve must admit steam. Each injector has a starter, local valves and a turret cutoff. Open the supply path on the side you intend to use. A closed isolation valve blocks feed even when the inspector requests full feed. Moving a bound cab command selects **Cab** for that subsystem. Choose **Assisted** to hand it back. The fireman's stoker lever and the engineer's injector starter have different authored switch polarities.

Open **Cylinder cocks** to drain the chests. Watch the boiler gauge for pressure and the glasses for water level. The rearward glass can show a different level on a grade. The air-pump turret and boiler pressure govern compressor steam availability while the game's brake equipment continues to control the reservoirs. In the 0.4.1-preview.4 combined kit, Auto Engineer's empty-tender warning follows tender fuel and water independently of compressor steam availability: closing the air-pump turret removes compressor steam availability without triggering an empty-tender warning and no longer stops stack smoke, cylinder-cock steam or the dynamo, while losing boiler pressure removes compressor steam availability without triggering an empty-tender warning, and emptying either fuel or water triggers Auto Engineer's warning even while boiler pressure remains. A steam plant fault also stops Auto Engineer with the same empty-tender message.

To run down the fire, close the regulator and set firing to **Off**. Coal already on the grate continues to burn. Heat loss then lowers pressure. In a cooled solid-fuel locomotive, provide fuel, select a firing level, and wait for the boiler to regain pressure before working an injector or opening the regulator. In the 0.4.1-preview.4 combined kit, a cooled oil-fired (Bunker-C) boiler can also be lit from cold once fuel and water are present: **Assisted** firing requests fire automatically as soon as the plant runs, while manual levels and **Cab** control require an open feed or atomizing path where applicable and a firing request above zero. It fires at a slow cold-start rate without drawing boiler steam until pressure builds, then hands atomizing over to boiler steam as pressure rises. An oil burner never burns faster than its rated firing rate, so a fire built up while standing does not flare when the regulator opens. While a cold boiler warms up, fire and firebox glow appear first, the cab boiler gauge stays at zero until pressure approaches atmospheric (the inspector shows absolute kPa throughout), and steam effects and compressor steam availability follow once boiler pressure builds above its threshold. Warm-up duration depends on the boiler, firing setting, cab valves and steam demand; as one example, an 18 m³ oil-fired boiler warming at rest from 20 °C ambient in **Assisted** mode takes about 38 minutes of simulation time to reach working pressure, which is only an example for that boiler and not a fixed time across locomotives. From the 0.4.1-preview.3 combined kit on, a dry boiler refills slowly from the tender once tender water is present and feed is requested. In the 0.4.1-preview.4 combined kit, an oil burner fades and stays unlit while its boiler is dry, and it can light again after the refill. An injector still needs steam to feed at its full rate. The boiler and firebed are saved per locomotive. An empty tender cannot refill the boiler.

## Author bindings

Supply the plant profile from the integration pack's data phase. Bind cylinder banks to driven groups, and map each group to the main engine set or to the exact identifier of an additional engine set. Give each receiver and chest its own volume identifier. Connections refer to these identifiers or the boundary names `boiler` and `stack`. Port areas are in square metres, cylinder and wheel dimensions in metres, and node pressures in absolute pascals. The reducing and automatic-valve thresholds use gauge pascals. For a connection with `"control": "regulator"`, `effectiveAreaM2` is the full-open effective area at regulator `1.0`. In the 0.4.1-preview.4 combined kit, partial handle positions apply a built-in two-stage characteristic (the pilot valve opens linearly to 4% of full area across the first 25% of handle travel, then the main valve opens linearly to 100% at `1.0`, with wet-steam carryover applied after the curve) with no profile schema change; direct boiler-to-cylinder admission without an intermediate chest scales the admission pressure linearly with the handle instead.

The `simpling` object binds a Boolean car property. For example, `propertyKey` can be `SimplingValve` with `simpleWhen` set to `true`. An author can reverse the polarity for a cab with the opposite convention. `BWSteamPlant.snapshot(car)` reports the manual request, valve travel from 0 to 1, automatic starting state, pressures, and each engine set's rim force in pounds-force. The native property write carries the player's request to the host. [Script and property names](#script-and-property-names) lists the exact names.

A data-only integration can keep its locomotive loadable with ordinary physics when the provider is absent. In `Scripts/Data.rl`, test the capability before applying the declaration. When `profile` contains your complete parameter set, the activation takes this form.

```relay
func modifyDefinitions(definitions) {
    if definitions._getDefinition("alex6511/steam-plant-api-v1") == null { return }
    let profile = myLocomotiveProfile()
    definitions.merge("example/compound", {
        "definition": {"components": {"steam-plant": {
            "kind": "Script", "scriptAsset": "alex6511/SteamPlant",
            "enabled": true, "parameters": {"profile": profile}
        }}}
    })
}
```

In this excerpt, `myLocomotiveProfile()` is the author's data function. For a Mallet, route the high-pressure bank's exhaust through the receiver to the low-pressure chest in compound, and open paths from the high-pressure exhaust to stack and from the regulated header to the low-pressure chest in simple. Give the latter path a `reducedGaugePa`. To add a second low-pressure group, add a bank referencing the same chest and map it to the other group's identifier. Two banks driving one group can use the same `drivenGroup`.

For a transition from another steam override, remove the old force and consumption bindings for this locomotive before enabling the plant. Keep the tender's native fuel and water slots. Check `fuelKgPerUnit` and `waterKgPerUnit` against those slots' units. Qualify each arrangement at a stated regulator, cutoff, wheel speed, boiler pressure and valve position. Compare published rated effort with rim effort, and measure adhesion-limited delivery and drawbar pull separately.

Give each operating profile a revision. Keep that revision stable across cosmetic changes. A saved inventory depends on the profile's topology and volumes. Changing the revision needs a compatible migration before existing saves can resume. A conflicting steam provider or an incompatible saved profile generates a diagnostic.

## Script and property names

These names are for B&W 0.4.1 development after the 0.4.1-preview.1 and 0.4.1-preview.2 kits. They are unreleased. The steam plant prefix is `alex6511.bw.steam.`, following the mod's `alex6511.bw.<feature>.<name>` naming rule. Railroader compatibility is separate: the development integration targets Railroader 0.6.x.

### Car property keys

Every steam plant key starts with `alex6511.bw.steam.`. The preview.1 and preview.2 kits used `bw.steam.`; all six suffixes stay the same.

| Key | Who writes it | Value |
| --- | --- | --- |
| `alex6511.bw.steam.firing` | Players | A level from 0 to 1, `"auto"` for **Assisted**, or `"cab"` for the cab controls. |
| `alex6511.bw.steam.feed` | Players | The same. |
| `alex6511.bw.steam.cocks` | Players | The same. |
| `alex6511.bw.steam.aux` | Players | The same. |
| `alex6511.bw.steam.state` | Host only | The saved boiler, fire and valve state. Don't write it. |
| `alex6511.bw.steam.view` | Host only | The state the host sends to other players. Don't read it from a script. Use `BWSteamPlant.snapshot(car)`. |

Your own keys, such as the simpling `propertyKey` and the cab switch keys in a profile, must not start with `alex6511.bw.steam.`. A profile that uses one is refused.

**Development save reset — preview.1 and preview.2:**

- A save made with **0.4.1-preview.1 or 0.4.1-preview.2 starts the steam plant fresh once**: the boiler, fire, steam inventories, valves and pending tender debits start from the profile's defaults. Old keys are ignored, left untouched and not migrated.
- **Firing**, **Feedwater**, **Cylinder cocks** and **Auxiliaries** return to their defaults. The simpling handle keeps its position, because it uses the pack's own property. After you save with this development build, the new steam state key is used on subsequent loads, so normal persistence resumes.
- If a script or a cab control of yours reads or writes a `bw.steam.` key, change it to the `alex6511.bw.steam.` key.

Use a disposable test save. This reset is intentional for these unreleased tester kits.

### `BWSteamPlant`

| Function | Result |
| --- | --- |
| `capabilities()` | An unwrapped object with `apiVersion`, `packageVersion`, `worldLoaded`, `providerConflict`, `definitionMutation`, `localAudio` and `features`. Unchanged. |
| `snapshot(car)` | `{ "ok": true, "value": snapshot }` or `{ "ok": false, "code": ..., "message": ... }`. The snapshot fields below are unchanged. |
| `observe(car, callback)` | A disposable subscription. Calls `callback` immediately and when the snapshot changes, with the same result shape as `snapshot`. Unchanged. |
| `setSimple(car, simple)` | Requests simple (`true`) or compound (`false`) working. |

`setSimple` returns `{ "ok": true, "value": simple }` when the request was written. It returns `{ "ok": false, "code": ..., "message": ... }` when the car has no working steam plant or `simple` is not a Boolean. In the preview.1 and preview.2 kits it returned a bare `true` or `false` and raised an error for a value that was not a Boolean. A script that tested the result directly must now test `result["ok"]`. No function names change.

`setSimple` writes the pack's own simpling property with the pack's polarity, so the game's permission checks for car properties apply. Denied property writes can still throw; handle Relay errors as well as the [result object](/BellsAndWhistles-Docs/relay-api/#results-and-observers).

### Snapshot fields

Inside a successful result's `value`, a car without a working plant gives `{ "supported": false }`. It can also carry `"error"` with a message, or `"waitingForHost": true` on a client that has not yet received the plant's state.

A working plant gives exactly these fields:

| Field | Meaning |
| --- | --- |
| `supported` | `true`. |
| `revision` | The profile's revision. |
| `simplingKey`, `simpleWhen` | The simpling property and the value that means simple, from the profile. |
| `requestedSimple` | Whether the manual request is for simple working. |
| `valveTravel` | Simple valve travel, from 0 to 1. |
| `automaticStart` | The automatic starting valve's state. |
| `separateExhaustTravel` | Travel of the separate exhaust, from 0 to 1. |
| `boilerPressureGauges`, `boilerSightGlasses` | Whether the plant drives the cab's boiler gauges and sight glasses. |
| `weightOffsetLb` | Weight of the boiler's contents compared with the ready-to-work state, in pounds. |
| `compressorAvailable` | Whether the air compressor has boiler steam and its switch is on. |
| `glassFraction` | The sight glass reading, from 0 to 1. It includes the effect of a grade. |
| `boilerPa` | Boiler pressure in absolute pascals. |
| `waterFraction` | Boiler water level as a fraction of the water space. |
| `volumePressurePa` | An object with the absolute pressure of each volume, by the profile's volume identifier. |
| `engineForceLbf` | A list with each engine set's rim force in pounds-force, main engine set first. |

All 17 fields retain their names and values from preview.1 and preview.2. Future public additions will be documented explicitly; values kept only for replication are not automatically script API.

This is development documentation. The historical AE rated-effort targets, operating range and multiplayer behavior have their own qualification checks. A single-player trial exercised the AE cab property, valve travel, engine-group binding and native saving using Railroader's native mod system. A development benchmark at full regulator, 85% cutoff and 1 m/s produced 146,608 lbf compound and 175,511 lbf simple at the wheel rims. Actual train performance also depends on speed, adhesion, locomotive condition and train resistance.
