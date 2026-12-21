---
title: Operating the simpling valve in B&W 0.4.1 development
description: How a compound locomotive routes steam, how to request simple operation, and how to inspect valve travel.
---

Use the simpling valve to help start a heavy compound locomotive, then return to compound operation to use the steam twice.

| Mode | High-pressure cylinders | Low-pressure cylinders |
| --- | --- | --- |
| Compound | Take boiler steam and exhaust into the receiver, the passage between cylinder groups | Use steam from the receiver |
| Simple | Send exhaust to the stack | Take fresh steam at reduced pressure |

## Trying the development build

To try this on the Virginian Class AE, you need the locomotive pack, the separate AE integration that adds the steam plant and **one** compatible B&W runtime. Other locomotives keep their usual physics unless their packs include a plant.

For the AE you need the Virginian AE pack and a development build of Bells and Whistles (B&W) 0.4.1. Starting with `0.4.1-preview.3`, the pack identifier must be `eilelwen/vgn-ae-210102`. The older spelling `eilelwen/vng-ae-210102` won’t work.

**B&W 0.4.1 Preview 4 is still in development.** The planned kit combines simpling and [valve gear](../valve-gear/) with the Unity companion and practice locomotives. If you have the standalone simpling tester, use one runtime at a time. The cab steps are the same.

Open the car inspector and expand **Steam plant**. On the AE, the cab handle and the inspector’s **Simpling valve** request the same position.

1. Select **Simple**. Watch valve travel rise toward 1.
2. Set the reverser and open the regulator to sustain pulling force. Allow time for the valve to move.
3. Select **Compound** to release your request. If the automatic starting system still senses low pressure, it can hold the valve open.

**Regulator response in `0.4.1-preview.4`**

| Handle travel | What happens |
| --- | --- |
| First quarter | A small pilot valve opens to about 4% of the full effective port area. At rest, chest pressure can take several seconds to build. |
| Remaining travel | The main valve increases the opening linearly to full area at `1.0`. If the boiler is priming, the simulation adjusts for water carried with the steam after applying this curve. |

Small openings let you increase pulling force gradually at low speeds. Open cylinder cocks use much of the steam at those settings. Close them or open the regulator further to increase effort.

**Boiler (kPa absolute)** includes atmospheric pressure. A cab gauge reading zero psi corresponds to about 101 kPa absolute at the reference atmosphere. The two cylinder groups can develop different forces as their inlet and exhaust pressures change.

**Firing**, **Feedwater**, and **Auxiliaries** each offer an assisted setting and manual levels. Choose **Assisted** on an individual control to return that function to assistance. Water transfers from the tender when the injector feeds the boiler. After a tender runs empty the steam already in the boiler can still do work. Watch boiler pressure and water level before demanding more power.

### Watch live tractive effort

**B&W 0.4.1 Preview 5 RC3 (in development)** shows tractive effort for the whole locomotive and each engine set in the **B&W Tractive Effort** window. If Railroader says the command is unknown, check that you installed RC3 and enabled Bells and Whistles. RC1 doesn’t include the command.

1. Select the locomotive itself. If you select the tender, the window asks you to select a locomotive.
2. Enter `/bwte` in the Railroader console. You can close the console and keep driving.
3. Watch **Total TE** and **Speed**. The window follows your selection if you switch locomotives.
4. Close the window or enter `/bwte` again.

**Total TE** is the pulling force the selected locomotive delivers after wheel slip, in pounds-force (lbf). The sign shows the direction. On the AE, the number combines both engine sets. It excludes other locomotives in the train. A dash means there’s no reading.

#### Check each engine set

In **RC3**, look below **Speed** for **Live forces** and **Starting ratings**. If you see only the locomotive, total effort and speed, you’re using the original RC2.

On the AE, watch the **rear** and **front** rows. If one set shows **Yes** under **Slip**, ease the throttle. The other set can still have grip to spare.

| Reading | What it tells you |
| --- | --- |
| **Rim TE** | The force the B&W steam plant asks that set to produce before Railroader applies condition and wheel slip. |
| **Grip** | An estimate of how much force the drivers can put on the rail at their current wheel speed. Grip drops when the set slips. |
| **Max TE** | Railroader’s starting effort rating for that set. This rating stays the same when you switch modes. |
| **FoA** | The factor of adhesion. Divide the weight on that set’s drivers by its **Max TE**. |
| **Live FoA** | The same calculation using the size of the current **Rim TE**. A lower number means more demand for the same weight. At zero effort you’ll see a dash. |

The **All sets** row uses the combined driver weight and combined effort. Watch **Slip** for each set to tell when the wheels lose grip. There’s no fixed FoA at which every engine slips.

A throttle setting of 10% can still give you a strong start. At low speed, steam has time to build pressure. Each engine set can slip independently. To compare **Simple** and **Compound**, keep speed, boiler pressure, throttle and reverser as close as possible. Check valve travel each time. Automatic starting can keep the valve open even after you select **Compound**.

#### Compare the two modes in RC3-AE

The **RC3-AE tester build** adds the selected mode to `/bwte`. If you see **Automatic start**, the front cylinders are getting help from fresh steam. Wait for **Valve moving** to disappear before you compare readings.

On an AE with the B&W steam plant, **Rated TE** and **FoA** now change with the selected mode. The rating uses a fresh boiler, full throttle and 85% cutoff after 10 seconds at 2.24 mph. Live effort can exceed that reference. Locomotives without a B&W plant still show Railroader’s fixed ratings.

1. Compare **Boiler** with each set’s **inlet** pressure in gauge psi. At low speed, even a small throttle opening can bring the rear inlet close to boiler pressure.
2. Compare **Wheel mph** with **Speed**. A faster wheel reading and **Slip** set to **Yes** tell you which drivers are spinning.
3. If you report a slip, capture the whole window so the throttle, reverser, locomotive brake, grade and pressures are visible together.

In **Simple**, **Separate exhaust** reaches 100%. Listen for the rear and front drivers making separate beats. In **Compound**, it returns to 0% and only the front set exhausts to the stack. Automatic starting alone keeps the rear exhaust routed to the receiver.

**Preview 5 (in development).** The **Steam plant** readings in **Customize** now update in place so the menus stay put as the values change.

## Firing, feeding and shutdown

The AE's fireman-side stoker lever can take over firing. Its turret valve must admit steam. Each injector has a starter, local valves and a turret cutoff. Open the supply path on the side you intend to use. A closed isolation valve blocks feed even when the inspector requests full feed. Moving a bound cab command selects **Cab** for that subsystem. Choose **Assisted** to hand it back. The fireman's stoker lever and the engineer's injector starter have different authored switch polarities.

Open **Cylinder cocks** to drain the steam chests. Read pressure on the boiler gauge and water level in the gauge glasses. On a grade, the rear glass can show a different level.

In `0.4.1-preview.4`, the air-pump turret and boiler pressure control steam to the compressor. The game’s brake equipment controls the reservoirs. Use these clues to check Auto Engineer’s empty-tender warning.

| Condition | What to expect |
| --- | --- |
| Air-pump turret closed | The compressor loses steam. Stack smoke, cylinder-cock steam and the dynamo can continue. Closing the turret alone won’t trigger the warning. |
| Boiler loses pressure | The compressor loses steam. Pressure loss alone won’t trigger the warning. |
| Tender runs out of fuel or water | Auto Engineer warns you even if the boiler still has pressure. |
| Steam plant fault | Auto Engineer stops with the same message. If both supplies are present, check the plant. |

**Shut down the fire.** Close the regulator and set firing to **Off**. Coal on the grate continues to burn. As the boiler loses heat, pressure falls.

**Restart a cold locomotive.** Check for fuel and water first.

| Firing setup | How to start |
| --- | --- |
| Solid fuel | Select a firing level. Wait for boiler pressure to recover before using the injector or opening the regulator. |
| Bunker-C oil, **Assisted** in `0.4.1-preview.4` | Start the steam plant. It requests fire automatically. |
| Bunker-C oil, manual levels or **Cab** in `0.4.1-preview.4` | Open the feed or atomizing path if fitted. Request a firing rate above zero. |

The oil burner starts slowly without using boiler steam. As pressure rises, boiler steam takes over atomizing the oil. The burner stays within its rated firing rate, even when you open the regulator after standing.

**Watch the warm-up in this order.**

1. The fire appears and the firebox glows.
2. The cab gauge stays at zero until pressure approaches atmospheric pressure. The inspector shows absolute pressure in kilopascals (kPa) throughout.
3. Steam effects appear and the compressor can use steam once pressure passes the threshold.

Warm-up time depends on the boiler, firing level, cab valves and steam demand. For example, an 18 m³ oil-fired boiler at rest in **Assisted** mode took about 38 minutes of simulation time to reach working pressure from 20 °C.

**If the boiler runs dry**, put water in the tender and request feed. Starting with `0.4.1-preview.3`, the boiler refills slowly this way. An empty tender cannot refill it. The injector still needs steam to deliver its full rate. In `0.4.1-preview.4` the oil flame fades and stays out while the boiler is dry. It can relight after the refill. The game saves the boiler and firebed for each locomotive.

## Author bindings

The integration pack supplies the locomotive’s full steam plant profile when the game loads its data. Use the units below. The [authoring proposal](/BellsAndWhistles-Docs/future-plans/steam-plants/) shows the layout of a circuit. Its incomplete sketches use different units.

1. Bind each cylinder bank to a driven group. Map that group to the main engine set or the exact identifier of an additional engine set.
2. Give each receiver and steam chest its own volume identifier. Connect the volumes using those identifiers and the boundary names `boiler` and `stack`.
3. Check the units before you test the controls.

| Quantity | Unit |
| --- | --- |
| Port area | Square metres |
| Cylinder and wheel dimensions | Metres |
| Pressure at a node | Absolute pascals |
| Reducing and automatic valve thresholds | Gauge pascals |

For `"control": "regulator"`, set `effectiveAreaM2` to the full opening at `1.0`. Preview 4 uses the same profile format. The first 25% of handle travel opens the pilot linearly to 4% of full area. The main valve then opens linearly to 100%. The simulation applies wet-steam carryover after that curve.

If steam flows directly from boiler to cylinder without a chest, admission pressure scales linearly with the handle instead.

The `simpling` object binds a Boolean car property. For example, `propertyKey` can be `SimplingValve` with `simpleWhen` set to `true`. An author can reverse the polarity for a cab with the opposite convention. `BWSteamPlant.snapshot(car)` reports the manual request, valve travel from 0 to 1, automatic starting state, pressures, and each engine set's rim force in pounds-force. The native property write carries the player's request to the host. [Script and property names](#script-and-property-names) lists the exact names.

To let a locomotive run with ordinary physics when B&W is missing, enable the plant only when the game finds the steam plant marker. In `Scripts/Data.rl`, test the capability before applying the declaration. For the AE, use the complete profile from its integration pack. For your own locomotive, supply the profile in `myLocomotiveProfile()`. If you already have a `modifyDefinitions` function, add only the `if` block to it. Other changes in the function will still run when the marker is missing.

```text
func modifyDefinitions(definitions) {
    if definitions._getDefinition("alex6511/steam-plant-api-v1") != null {
        let profile = myLocomotiveProfile()
        definitions.merge("example/compound", {
            "definition": {"components": {"steam-plant": {
                "kind": "Script", "scriptAsset": "alex6511/SteamPlant",
                "enabled": true, "parameters": {"profile": profile}
            }}}
        })
    }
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

<span id="upgrading-a-steam-plant-save"></span>

**Opening a save from 0.4.1-preview.1 or 0.4.1-preview.2**

Back up the original save before you open it with the newer runtime.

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

The 17 fields keep the names and values used in preview.1 and preview.2. Use only fields documented for the script application programming interface (API). A value the game copies between players may be internal.

This is development documentation. The historical AE rated-effort targets, operating range and multiplayer behavior have their own qualification checks. A single-player trial exercised the AE cab property, valve travel, engine-group binding and native saving using Railroader's native mod system. A development benchmark at full regulator, 85% cutoff and 1 m/s produced 146,608 lbf compound and 175,511 lbf simple at the wheel rims. Actual train performance also depends on speed, adhesion, locomotive condition and train resistance.
