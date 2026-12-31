---
title: Steam plants
description: Give a steam locomotive its own fire, boiler, cylinders and compound valves with one Script component. Every field, unit and limit, and what happens when a plant is refused.
---

A steam plant makes Bells and Whistles (B&W) calculate a locomotive's steam: the fire, the boiler, the steam chests, the receiver and the cylinders. For that locomotive it replaces Railroader's own tractive effort and its fuel and water use. You need **B&W 0.4.1 or later**.

The mod contains no plant for any locomotive. Each locomotive pack brings its own, in one `Script` component. For driving, see [Operating the simpling valve](/BellsAndWhistles-Docs/simpling-operation/).

<span id="what-you-would-supply"></span>

## What you supply

| You supply | B&W does |
| --- | --- |
| A normal Railroader steam locomotive with its tender, model, animations and load slots | Runs the plant for this locomotive only |
| Cylinder sizes, the wheels each group of cylinders drives, steam volumes, connections, boiler and fire data | Works out pressure, steam flow, water level, force at the wheels, and fuel and water use |
| The cab properties of the simpling handle and, if you want, of the injectors, stoker and valves | Moves the valves, and shows readings and controls under **Steam plant** in **Customize** |

You write no boiler code and no script that changes tractive effort. After the plant, Railroader still applies the locomotive's condition, its speed limit and wheel slip.

Know these limits before you start:

- One boiler for each locomotive. The fuel is coal, wood or Bunker-C.
- All cylinders use the same cutoff, taken from the reverser. You can't set a separate cutoff for the low-pressure cylinders.
- Nothing wears out or breaks. A boiler that ran dry can be filled again.
- Only three fields in the boiler, cylinder and pipe data have a default: `efficiency`, `clearance` and `exhaustAreaM2` of a cylinder bank. B&W doesn't guess any other missing number.

## 1. Prepare the locomotive and its evidence

Start with a locomotive that works in the game without a plant. Players without B&W keep driving that one, and Railroader still uses its definition for ratings, sounds and purchase.

Write a worksheet with the value, the original unit, the source and the conversion for each number.

| Area | What to look up | Where it goes |
| --- | --- | --- |
| Boiler | Working pressure, inner volume, normal water level, evaporating and superheating surface, heat loss | `generator` |
| Fire | Fuel and its heating value, how fast it can be fired, how long the bed lasts, ash | `generator` |
| Cylinders | Number, bore, stroke, driver diameter, and which wheels they drive | `cylinderBanks`, `drivenGroups` |
| Steam path | Steam chests, exhaust passages and receiver with their volumes, pipe and port areas, reducing and starting valves, cylinder cocks | `volumes`, `connections`, `interceptingValve` |
| Feed and auxiliaries | Injector capacity, and the steam that injectors, compressor, dynamo and other auxiliaries use | `generator`, `cab` |
| Railroader definition | Engine set identifiers, tender load slots and their units, property keys of the cab controls | `drivenGroups`, `generator`, `cab`, `simpling` |

Some historical data will be missing. Mark an estimate as an estimate, and try how much the result changes when you change it.

Published ratings give you a target. For example, the [historical 2-10-10-2 articles and tables](https://wx4.org/to/foam/past/less_traveled2017/pdfs/ATSF%26Virgn2-10-10-2s_opt.pdf) list these values for the Virginian Class AE on pages 12–14.

| Measurement | Historical value |
| --- | --- |
| High-pressure (HP) cylinders | 30 × 32 inches |
| Low-pressure (LP) cylinders | 48 × 32 inches |
| Rated tractive effort, compound | 147,200 pounds-force (lbf) |
| Rated tractive effort, simple | 176,600 lbf |

Ratings like these help you calibrate. They don't describe the whole plant, and they aren't drawbar pull. An [archive's diagram catalog](https://www.nwhs.org/archivesdb/detail.php?ID=125037) can lead you to the drawing. Take dimensions only from the drawing itself.

### Convert to the units B&W reads

| From | To | Calculation |
| --- | --- | --- |
| Inches | Metres | × 0.0254 |
| Square feet | Square metres | × 0.09290304 |
| Boiler gauge pressure in psi | Absolute pascals (`workingPressurePa`) | × 6894.757, then + 101325 |
| Receiver or reducing-valve gauge pressure in psi | Gauge pascals (`reducedGaugePa`, `openBelowPa`, `closeAbovePa`) | × 6894.757 |
| Pounds per hour | Kilograms per second | × 0.000125998 |
| Btu per pound | Joules per kilogram | × 2326 |

## 2. Write the plant

This is a complete plant for a two-engine Mallet. It has every section. It fits a locomotive with one additional engine set, called `low_pressure`.

:::caution[Placeholder numbers]

Every number and property key below is a made-up placeholder. It is not a real locomotive and not a recommendation. Replace each value with one from your worksheet.

:::

```json title="Definitions.json, one entry in the locomotive's components"
"bw-steam-plant": {
  "kind": "Script",
  "scriptAsset": "alex6511/SteamPlant",
  "enabled": false,
  "parameters": {
    "profile": {
      "schemaVersion": 1,
      "revision": "example-1",
      "drivenGroups": [
        { "id": "rear", "engineSet": { "kind": "main" } },
        { "id": "front", "engineSet": { "kind": "additional", "identifier": "low_pressure" } }
      ],
      "cylinderBanks": [
        { "drivenGroup": "rear", "inlet": "hp-chest", "exhaust": "hp-exhaust", "cylinders": 2,
          "boreM": 0.56, "strokeM": 0.76, "driverDiameterM": 1.42, "expansionExponent": 1.25 },
        { "drivenGroup": "front", "inlet": "lp-chest", "exhaust": "stack", "cylinders": 2,
          "boreM": 0.89, "strokeM": 0.76, "driverDiameterM": 1.42, "expansionExponent": 1.25 }
      ],
      "volumes": [
        { "id": "hp-chest", "volumeM3": 1.0, "initialPa": 101325, "initialK": 390 },
        { "id": "hp-exhaust", "volumeM3": 0.7, "initialPa": 101325, "initialK": 390 },
        { "id": "receiver", "volumeM3": 2.5, "initialPa": 101325, "initialK": 390 },
        { "id": "lp-chest", "volumeM3": 0.8, "initialPa": 101325, "initialK": 390 }
      ],
      "connections": [
        { "from": "boiler", "to": "hp-chest", "control": "regulator", "effectiveAreaM2": 0.03 },
        { "from": "hp-exhaust", "to": "receiver", "control": "receiverExhaust", "effectiveAreaM2": 0.05 },
        { "from": "receiver", "to": "lp-chest", "control": "receiverExhaust", "effectiveAreaM2": 0.05 },
        { "from": "hp-exhaust", "to": "stack", "control": "separateExhaust", "effectiveAreaM2": 0.05 },
        { "from": "hp-chest", "to": "lp-chest", "control": "simple", "effectiveAreaM2": 0.04, "reducedGaugePa": 350000 },
        { "from": "hp-chest", "to": "stack", "control": "cocks", "effectiveAreaM2": 0.0005 },
        { "from": "lp-chest", "to": "stack", "control": "cocks", "effectiveAreaM2": 0.0005 }
      ],
      "simpling": { "propertyKey": "ExampleSimplingValve", "simpleWhen": true },
      "interceptingValve": {
        "travelSeconds": 0.5,
        "automatic": { "senseVolume": "receiver", "openBelowPa": 50000, "closeAbovePa": 200000 }
      },
      "generator": {
        "fuel": "coal",
        "fuelLoadId": "rr/coal",
        "fuelKgPerUnit": 0.45359237,
        "waterKgPerUnit": 3.785411784,
        "shellM3": 18,
        "workingPressurePa": 1480000,
        "targetFill": 0.7,
        "maxFuelKgS": 1.3,
        "maxFeedKgS": 8,
        "fuelHeatingValueJKg": 20000000,
        "ashFraction": 0.1,
        "bedResidenceS": 300,
        "initialBedKg": 200,
        "evaporatorM2": 280,
        "superheaterM2": 60,
        "heatTransferWM2K": 90,
        "shellLossWK": 400,
        "stackTemperatureK": 800,
        "feedTemperatureK": 290,
        "safetyPortM2": 0.008,
        "atomizerKgPerKg": 0,
        "injectorKgPerKg": 0.08,
        "maxAuxiliaryKgS": 0.3
      },
      "cab": {
        "feed": [
          { "command": { "key": "ExampleInjectorRight", "openWhen": true },
            "isolation": [ { "key": "ExampleTurretRight", "openWhen": false } ] },
          { "command": { "key": "ExampleInjectorLeft", "openWhen": true },
            "isolation": [ { "key": "ExampleTurretLeft", "openWhen": false } ] }
        ],
        "cocks": [ { "command": { "key": "ExampleCylinderCocks", "openWhen": true } } ],
        "compressor": [ { "isolation": [ { "key": "ExampleAirPumpValve", "openWhen": false } ] } ]
      },
      "instruments": { "boilerPressureGauges": true, "boilerSightGlasses": true }
    }
  }
}
```

`enabled` is `false` on purpose. [Attach the component](#attach-the-component) shows how to switch it on.

### Rules for all fields

- `profile` is an object inside `parameters`. It isn't a file name.
- B&W matches field names exactly, including capital letters.
- A required field with the wrong name is reported as missing. **An optional field with the wrong name is ignored without a message.** Check the spelling of `cab`, `instruments`, `automatic`, `reducedGaugePa`, `efficiency`, `clearance`, `exhaustAreaM2` and the names inside `cab` and `instruments`.
- Write numbers as numbers, not as text. Write `cylinders` as a whole number without a decimal point.
- B&W ignores fields it doesn't know, for example an `id` you add to a cylinder bank as a label.

| Top-level field | Needed | Contents |
| --- | --- | --- |
| `schemaVersion` | Yes | The number `1` |
| `revision` | Yes | Your name for this version of the plant. [Changing it affects saves](#keep-saves-working). |
| `drivenGroups`, `cylinderBanks` | Yes | [Wheels and cylinders](#describe-cylinder-banks-and-driven-groups) |
| `volumes`, `connections` | Yes. Either list can be empty. | [The steam path](#connect-the-steam-path) |
| `simpling`, `interceptingValve` | Yes, also on a simple engine | [The simpling request and valve](#set-up-the-simpling-valve) |
| `generator` | Yes | [Boiler and fire](#describe-the-boiler-and-fire) |
| `cab` | No | [Cab controls](#bind-the-cab-controls) |
| `instruments` | No | [Gauges and sight glasses](#show-boiler-pressure-and-water-level) |

<span id="2-describe-cylinder-banks-separately-from-driven-groups"></span>

## Describe cylinder banks and driven groups

A **cylinder bank** is a set of equal cylinders that take steam from one place and exhaust to one place. A **driven group** is the set of wheels a bank turns. Several banks can drive one group.

**`drivenGroups`** connects your names to the locomotive's engine sets.

| Field | Value |
| --- | --- |
| `id` | Your name for the group. Each name can appear once. `/bwte` shows it if it has at most 12 characters. |
| `engineSet.kind` | `main` for the locomotive's main drivers, `additional` for an extra engine set |
| `engineSet.identifier` | Only for `additional`: the engine set's `identifier` from the locomotive definition, with the same capital letters |

Bind the main engine and every additional engine set exactly once. A locomotive without additional engine sets has one group with `"kind": "main"`.

**`cylinderBanks`** lists the cylinders. All fields except the last three are required.

| Field | Unit | Allowed | Meaning |
| --- | --- | --- | --- |
| `drivenGroup` | | An `id` from `drivenGroups` | The wheels this bank turns. Every group needs at least one bank. |
| `inlet` | | A volume `id`, or `boiler` | Where the steam comes from |
| `exhaust` | | A volume `id`, or `stack` | Where the steam goes |
| `cylinders` | | Whole number, 1 or more | Number of cylinders in the bank. B&W counts each as double-acting. |
| `boreM`, `strokeM` | Metres | Above 0 | Cylinder bore and stroke |
| `driverDiameterM` | Metres | Above 0 | Diameter of the wheels the bank turns |
| `expansionExponent` | | 1 to 2 | How fast pressure falls as the steam expands after cutoff. A higher number gives less work. |
| `efficiency` | | Optional, above 0 and at most 1. Default 1. | **Development builds only.** The share of the cylinder work that reaches the wheel rim. The rest is lost in pipes, valves and machinery. The bank uses the same steam at any value. |
| `clearance` | | Optional, 0 or more and below 1. Default 0. | **Development builds only.** The space at each end of the cylinder that the piston doesn't sweep, as a share of the space it does. Every stroke fills it with steam, so the bank uses more steam, most of all at a short cutoff. |
| `exhaustAreaM2` | Square metres | Optional, above 0. Left out, the exhaust costs no pressure. | **Development builds only.** Flow area of the exhaust nozzle. The more steam leaves, the more the exhaust pushes back, so the pull falls with speed, most of all at a long cutoff. Use it on a bank whose `exhaust` is `stack`. If your nozzle is already a volume with a connection to the stack, leave this field out, or the plant counts the nozzle twice. |

The reverser sets the cutoff for all banks: none below 10% reverser, then 15% to 85%.

The force B&W calculates is the cylinder work at the wheel rim. Without `efficiency` nothing is lost on the way, so a bank that takes steam straight from the boiler starts with about 98% of the pull that full boiler pressure would give. Published ratings usually count on 85%. [Match a published rating](#match-a-published-rating) shows the value to use.

Without `clearance` and `exhaustAreaM2` a plant uses less steam than a real locomotive and pulls too hard when it runs fast with a long cutoff. [Match the pull at speed](#match-the-pull-at-speed) shows the values to start with.

B&W 0.4.1 ignores these three fields. It calculates with an `efficiency` of 1 and without the other two.

<span id="3-define-what-the-valves-actually-connect"></span>

## Connect the steam path

**`volumes`** lists the spaces that hold steam between the boiler and the stack: steam chests, exhaust passages and receivers.

| Field | Unit | Allowed | Meaning |
| --- | --- | --- | --- |
| `id` | | Text, each name once, not `boiler` or `stack` | The name you use in `connections`, `inlet` and `exhaust` |
| `volumeM3` | Cubic metres | Above 0 | Size of the space |
| `initialPa` | **Absolute** pascals | Above 0 | Pressure in a new plant. `101325` is atmospheric. |
| `initialK` | Kelvin | Above 0 | Steam temperature in a new plant |

**`connections`** lists the ports and pipes. Steam flows only from `from` to `to`, and only while the pressure at `from` is higher.

| Field | Unit | Allowed | Meaning |
| --- | --- | --- | --- |
| `from` | | `boiler` or a volume `id` | Source. It can't be `stack`. |
| `to` | | A volume `id` or `stack` | Destination. It can't be `boiler` or the same as `from`. |
| `control` | | One value from the next table | What opens the connection |
| `effectiveAreaM2` | Square metres | Above 0 | Flow area when fully open, with the discharge loss already taken off |
| `reducedGaugePa` | **Gauge** pascals | Optional, above 0 | Makes this a reducing valve. It closes as the pressure at `to` rises to this value. In development builds [the throttle can lower the value](#what-the-throttle-does). |

| `control` | Open while |
| --- | --- |
| `open` | Always |
| `regulator` | The throttle is open. [What the throttle does](#what-the-throttle-does) differs between development builds and B&W 0.4.1. |
| `simple` | The simpling valve is open, by request **or** by automatic starting |
| `compound` | The simpling valve is closed. The opposite of `simple`. |
| `separateExhaust` | Simple working is requested. Automatic starting doesn't open it. |
| `receiverExhaust` | Simple working isn't requested. The opposite of `separateExhaust`. |
| `cocks` | The cylinder cocks are open |

### What the throttle does

**In development builds** the throttle sets a pressure. A `regulator` connection opens fully and closes as the pressure at `to` rises to the handle's share of the boiler's gauge pressure. At 50% throttle the chest holds about half of that pressure, so the locomotive pulls about half as hard. At 100% nothing is held back. A larger `effectiveAreaM2` fills the chest faster and keeps the pull up at speed. It doesn't change what the handle does. If a bank has an `exhaustAreaM2`, a part opening gives more than its share at speed with a long cutoff, because the nozzle holds a full pull back more than a small one.

A reducing valve that draws from a volume, such as a steam chest, follows the throttle too. At 50% throttle, one with a `reducedGaugePa` of 355,000 closes at about half of that. A reducing valve that draws straight from the `boiler` keeps its own pressure, unless its `control` is `regulator`.

**In B&W 0.4.1** the throttle sets an area. The first quarter of the handle opens a pilot valve to 4% of `effectiveAreaM2`. The rest opens the main valve in a straight line to the full area. At low speed any opening fills the chest to boiler pressure.

You don't need to change a profile that you made for 0.4.1.

### What the valve states do

In the example, these controls give three states:

| State | HP exhaust goes to | LP chest gets |
| --- | --- | --- |
| Compound | The receiver | Steam from the receiver |
| Automatic starting | The receiver | Reduced live steam as well |
| Simple requested | The stack | Reduced live steam only |

This is one arrangement, not a rule for every Mallet. [Period descriptions of Mallet locomotives](https://www.gutenberg.org/files/17783/17783-h/17783-h.htm) explain intercepting, reducing and starting valves. Find out which of them your locomotive had, and connect only those.

<span id="how-this-stays-generic"></span>

### Other arrangements

| Locomotive | What to change |
| --- | --- |
| Several low-pressure groups | Add a driven group and a bank for each. They can share one chest and one receiver. Don't add the receiver twice. |
| Several banks on the same wheels | Give the banks the same `drivenGroup` and their own `inlet` and `exhaust`. |
| Simple engine | Connect `boiler` to a chest with `regulator`, and let the banks exhaust to `stack`. |
| No steam chest at all | Set the bank's `inlet` to `boiler`. Admission pressure then follows the throttle in a straight line. |

A simple engine still needs `simpling` and `interceptingValve`. Use a property key that nothing else uses, leave out `automatic`, and don't use the four simpling controls in `connections`. The **Simpling valve** menu still appears in **Customize**, but it changes nothing.

## Set up the simpling valve

| Field | Unit | Allowed | Meaning |
| --- | --- | --- | --- |
| `simpling.propertyKey` | | Text. It can't start with `alex6511.bw.steam.` | The car property that holds the player's request. Use the key of your cab handle if you have one. |
| `simpling.simpleWhen` | | `true` or `false` | The property value that means simple. Use `false` if your handle works the other way round. |
| `interceptingValve.travelSeconds` | Seconds | Above 0 | Time the valve takes from one end to the other |
| `interceptingValve.automatic` | | Optional | An automatic starting valve. Leave it out if the locomotive had none. |
| `automatic.senseVolume` | | A volume `id` | The space whose pressure the starting valve feels, usually the receiver |
| `automatic.openBelowPa` | **Gauge** pascals | 0 or more | The starting valve opens at or below this pressure. |
| `automatic.closeAbovePa` | **Gauge** pascals | Above `openBelowPa` | It stays open until the pressure reaches this value. |

The request is compound until the property holds the `simpleWhen` value. The property must hold `true` or `false`. A cab control that writes numbers doesn't work here.

The handle only makes a request. The valve then moves in `travelSeconds`, and automatic starting can hold it open after the player goes back to compound.

### Hear the separate exhaust

On a two-engine compound, B&W can add a second chuff for the main drivers while their exhaust goes straight to the stack. You don't set anything for it. It needs all of these:

- The locomotive's `articulationType` is compound, and it has exactly one additional engine set.
- Exactly one enabled `Chuff` component has its sound on, and it belongs to the additional engine set.
- The plant has two banks, one for each engine set. The bank of the additional set exhausts to `stack`.
- A `separateExhaust` connection runs from the main bank's `exhaust` to `stack`.

A locomotive that already has a chuff for each engine set keeps its own sounds.

## Describe the boiler and fire

All fields of `generator` are required.

| Field | Unit | Allowed | Meaning |
| --- | --- | --- | --- |
| `fuel` | | `coal`, `wood` or `bunker-c` | How the fire works. Coal and wood use the same rules, so the difference comes from your numbers. |
| `fuelLoadId` | | Text | The load in the tender's fuel slot |
| `fuelKgPerUnit`, `waterKgPerUnit` | Kilograms per load unit | Above 0 | See [Fuel and water slots](#fuel-and-water-slots) |
| `shellM3` | Cubic metres | Above 0 | Space inside the boiler for water and steam together |
| `workingPressurePa` | **Absolute** pascals | Above 101,325 and below 9,000,000 | Working pressure. The safety valves start to open here and are fully open 2% higher. |
| `targetFill` | Share of `shellM3` | Between 0 and 1 | Normal water level. A new plant starts with it, and **Assisted** feedwater keeps it. |
| `maxFuelKgS` | kg/s | Above 0 | Fuel fired at full firing rate |
| `maxFeedKgS` | kg/s | Above 0 | Water fed at full feed. The draft on the fire is also strongest when this much steam leaves through the stack. |
| `fuelHeatingValueJKg` | J/kg | Above 0 | Heat that the burnable part of the fuel brings into the boiler. Use less than the heating value in a table, because unburnt fuel and hot gas leave through the stack. For coal that is burnt hard, about 60% of it is right. |
| `ashFraction` | Share | 0 or more, below 1 | Part of the fuel that is ash |
| `bedResidenceS` | Seconds | Above 0 | How long fuel stays in the fire. Each second the fire burns the bed ÷ this time × (blower + draft). The draft comes from the exhaust steam and goes from 0 to 1. The blower adds 0.2 at full firing. Without firing, a bed of coal or wood rests and gets 0.01. An oil flame always gets 0.2. |
| `initialBedKg` | Kilograms | 0 or more | Fuel on the grate in a new plant |
| `evaporatorM2` | Square metres | Above 0 | Surface that heats the water |
| `superheaterM2` | Square metres | 0 or more | Surface that superheats the steam. `0` means saturated steam. |
| `heatTransferWM2K` | W/(m²·K) | Above 0 | Heat passed through these surfaces |
| `shellLossWK` | W/K | 0 or more | Heat the boiler loses for each kelvin above 20 °C |
| `stackTemperatureK` | Kelvin | Above the boiling point at working pressure | Gas temperature that limits heating and superheat |
| `feedTemperatureK` | Kelvin | 273.15 or more, below 373.15 | Temperature of the feedwater |
| `safetyPortM2` | Square metres | Above 0 | Effective area of the open safety valves |
| `atomizerKgPerKg` | kg steam per kg fuel | 0 or more | Steam that atomizes the oil. Only `bunker-c` uses it. |
| `injectorKgPerKg` | kg steam per kg water | 0 or more | Steam the injector needs |
| `maxAuxiliaryKgS` | kg/s | 0 or more | Steam for all auxiliaries together at full demand |

Choose a `targetFill` well inside these levels, all given as a share of `shellM3`:

| Water level | What happens |
| --- | --- |
| Below 0.15 | The boiler takes up less and less heat. An oil flame fades too. |
| 0.05 or more below `targetFill` | **Assisted** feedwater asks for full feed. |
| Above 0.90 | Water leaves with the steam and reduces the throttle's effect. |
| Above 0.92 | Feedwater starts to run to the overflow. |

**Assisted** firing asks for full fire up to 95% of `workingPressurePa`, then less, and none from `workingPressurePa` on. So a standing locomotive takes no more fuel from its tender than it needs to stay hot and to feed its auxiliaries.

B&W 0.4.1 fires differently. Its bed always gets 0.2 from the blower. **Assisted** asks for full fire up to about 89% and for none at 102%, so a standing locomotive burns more fuel and blows steam off through its safety valves.

<span id="6-check-resources-and-compatibility"></span>

### Fuel and water slots

The plant takes fuel and water from the tender, or from the locomotive if it carries its own. It looks for one slot whose required load is `fuelLoadId` and one for `rr/water`. The slot's units must be the load's own units.

| Load | Unit in Railroader 0.6.3 | Kilograms per unit |
| --- | --- | --- |
| `rr/coal`, `rr/pulpwood` | Pounds | 0.45359237 |
| `toolshed/bunker-c` | Gallons | About 3.7595 |
| `rr/water` | Gallons | 3.785411784 |

If the slot is missing, appears twice or has other units, the plant finds no fuel or water there. It gives no error: the fire just burns out. Check this first when a new plant loses pressure.

**In development builds** the log warns you if `fuelLoadId` holds another fuel than `fuel` names, for example `"fuel": "bunker-c"` with `"fuelLoadId": "rr/coal"`. The plant still runs with what you wrote. B&W knows `rr/coal`, `rr/pulpwood` and `toolshed/bunker-c`. For any other load it gives no warning.

Fuel facilities and [auxiliary tenders](/BellsAndWhistles-Docs/aux-tender/) fill these slots as usual.

**Weight.** Give the locomotive its weight in working order, with water and fire. B&W adds or subtracts only the difference between the current contents and a new plant's contents.

<span id="5-bind-the-cab-and-expose-missing-controls"></span>

## Bind the cab controls

`cab` is optional. Players always get **Firing**, **Feedwater**, **Cylinder cocks** and **Auxiliaries** under **Steam plant** in **Customize**, so don't invent a cab control only to fill this section.

`cab` can contain five lists:

| List | What it controls |
| --- | --- |
| `firing` | Firing rate, up to `maxFuelKgS` |
| `feed` | Feedwater, up to `maxFeedKgS` |
| `cocks` | Every connection with `"control": "cocks"` |
| `auxiliary` | Auxiliary steam, up to `maxAuxiliaryKgS` |
| `compressor` | Whether the air compressor gets steam. It follows the player's **Auxiliaries** setting. |

Each entry in a list is one steam or fuel line, for example one injector. Two entries share the capacity, so each gives half.

| Field | Meaning |
| --- | --- |
| `command` | Optional. The switch that starts this line. |
| `isolation` | Optional list. Valves in series on this line. If one is closed, the line gives nothing in **every** setting, also in **Assisted**. |
| `key` | The car property of the switch or valve. It can't start with `alex6511.bw.steam.` |
| `openWhen` | `true` or `false`: the property value that means on or open. Always required. |

- The property must hold `true` or `false`. B&W ignores a number, so a sliding valve can't be bound.
- An isolation valve whose property was never set counts as `false`. With `"openWhen": false` it starts open.
- A `command` whose property was never set follows the assisted level.
- When a player moves a bound `command`, its setting changes to **Cab**. It stays there until the player chooses another setting.

Check which position of your cab handle writes `true` before you choose `openWhen` or `simpleWhen`.

### Show boiler pressure and water level

| Field in `instruments` | Unit | Default | Meaning |
| --- | --- | --- | --- |
| `boilerPressureGauges` | | `false` | `true` makes the cab's boiler pressure gauge show the plant's pressure. |
| `boilerSightGlasses` | | `false` | `true` makes the locomotive's sight glasses show the boiler's water level. |
| `glassLongitudinalOffsetM` | Metres | None | Distance from the middle of the water to the glass. Positive is toward the front. The reading then changes on a grade. |
| `waterSpaceDepthM` | Metres, above 0 | None | Depth of the water the glass covers. Required with `glassLongitudinalOffsetM`. |

All sight glasses of a locomotive show the same level.

In B&W 0.4.1, a grade can move the reading the wrong way. It depends on which way the locomotive faces in its train. This is fixed in development builds.

<span id="4-attach-the-proposed-carrier-safely"></span>

## Attach the component

Decide first whether your pack needs B&W.

| Your pack | Do this |
| --- | --- |
| Also works without B&W | Switch the component on from `Scripts/Data.rl` only when B&W's steam plant marker exists. Players without B&W get Railroader's ordinary physics. |
| Needs the plant | List `alex6511/bells-and-whistles >=0.4.1` as `required` in `Info.json`. You can then write `"enabled": true` and leave out the marker check. |

The marker is the definition `alex6511/steam-plant-api-v1`. It exists only after B&W's steam plant part has loaded. B&W 0.3.1 and earlier don't have it. [Make B&W parts optional](/BellsAndWhistles-Docs/authors/#make-bw-parts-optional) explains the pattern.

### In your own locomotive pack

1. Put the component in `Definitions.json` with `"enabled": false`, as in the example.
2. Switch it on in `Scripts/Data.rl`. If you already have a `modifyDefinitions` function, add only the `if` block.

    ```text title="Scripts/Data.rl"
    func modifyDefinitions(definitions) {
        if definitions._getDefinition("alex6511/steam-plant-api-v1") != null {
            definitions.merge("example/compound-locomotive", {
                "definition": { "components": { "bw-steam-plant": { "enabled": true } } }
            })
        }

        // Your pack's other changes stay outside the if block.
    }
    ```

3. Make your pack load after B&W, so the marker is there in time.

    ```json title="Info.json"
    "load": {
      "after": ["alex6511/bells-and-whistles"]
    }
    ```

In the game's editor, a plant that is off in `Definitions.json` stays off, because the editor doesn't run `Data.rl`.

### For a locomotive from another pack

Make a small pack of your own that adds the plant. Leave the other pack's files alone. This gives you no right to share that pack's models or files, so ask its author before you include any.

1. In `Info.json`, require the locomotive's pack and load after B&W.

    ```json title="Info.json"
    {
      "identifier": "yourname/compound-steam-plant",
      "name": "Steam plant for the example compound",
      "version": "1.0.0",
      "author": "yourname",
      "dependencies": {
        "required": ["rr/game >=0.6.3", "example/compound-pack"]
      },
      "load": {
        "after": ["alex6511/bells-and-whistles"]
      }
    }
    ```

2. In `Scripts/Data.rl`, add the whole component. Relay, Railroader's scripting language, reads a JSON object as it is, so you can paste your profile after `return`.

    ```text title="Scripts/Data.rl"
    func modifyDefinitions(definitions) {
        let hasPlants = definitions._getDefinition("alex6511/steam-plant-api-v1") != null
        let hasEngine = definitions._getDefinition("example/compound-locomotive") != null
        if hasPlants && hasEngine {
            definitions.merge("example/compound-locomotive", {
                "definition": { "components": { "bw-steam-plant": {
                    "kind": "Script",
                    "scriptAsset": "alex6511/SteamPlant",
                    "enabled": true,
                    "parameters": { "profile": plantProfile() }
                } } }
            })
        }
    }

    func plantProfile() {
        // Replace this object with your complete profile.
        return { "schemaVersion": 1 }
    }
    ```

`merge` stops your script with an error if the locomotive isn't installed. The second check prevents that. The identifier is the locomotive's own definition ID, not the ID of its pack.

If the other pack already has a plant, use the same component key. A second key gives the locomotive two plants, and then neither runs. `merge` combines objects such as `generator` field by field, but it replaces a list such as `connections` as a whole.

If your pack requires B&W, the `BWAuthoring` helper can write the component for you:

```text title="Scripts/Data.rl in a pack that requires B&W 0.4.1"
import "alex6511/BWAuthoring" as bw

func modifyDefinitions(definitions) {
    bw.add(definitions, "example/compound-locomotive", "bw-steam-plant",
        bw.steamPlant({ "profile": plantProfile() }))
}
```

`bw.steamPlant` doesn't check the profile. B&W checks it when the locomotive appears in the world. An unconditional import makes B&W a requirement, even if you only use it inside an `if`.

### One system for each locomotive

Only one part can own a locomotive's steam. If the locomotive has a [`GearedSteam`](/BellsAndWhistles-Docs/geared-steam/) or [`AlternativeFiring`](/BellsAndWhistles-Docs/alternative-firing/) component, the plant doesn't run, **even if that component is switched off**. Take it out of the definition. From `Data.rl`, `merge` removes a component when you set its key to `null`.

An oil-burning plant needs no `AlternativeFiring` component. Set `fuel` to `bunker-c`, and give the tender a `toolshed/bunker-c` slot.

## What players see

**Steam plant** appears in **Customize**. It shows boiler pressure, water level, the starting valve and valve travel, and it has menus for the simpling valve, firing, feedwater, cylinder cocks and auxiliaries. [Operating the simpling valve](/BellsAndWhistles-Docs/simpling-operation/) explains them.

A locomotive that has no saved plant starts ready to work: working pressure, water at `targetFill` and `initialBedKg` on the grate. After that, the save keeps the boiler, fire, steam and valve positions.

Auto Engineer plans with the force the plant can give. It doesn't move the simpling valve. Automatic starting still works while it drives.

### Keep saves working

Every saved plant carries your `revision` and the names of your volumes. B&W refuses a saved plant that doesn't match, and it can't convert one.

- Keep `revision` the same when you only tune numbers, such as port areas, firing rates or cylinder sizes.
- Be careful with a much smaller `shellM3`. The save holds kilograms of water, and B&W refuses a saved plant whose water no longer fits the boiler.
- Don't rename, add or remove a volume after you release the plant.
- Change `revision` only if old saves must not be used with the new plant. Tell your players, because their saved locomotives then have no power until they go back to the earlier pack version.

In multiplayer, the host and every other player need the same plant. B&W compares the whole profile.

## When a plant is refused

B&W checks the whole profile when the locomotive appears. If something is wrong, **Customize** shows **Steam plant** with **Unavailable** and the reason. `Player.log` has the same text with the pack, the locomotive and the component.

| Problem | How the locomotive runs |
| --- | --- |
| The profile is not valid | It has **no power**. The compressor stops, and Auto Engineer gives its empty-tender warning. It doesn't fall back to ordinary physics. |
| The saved plant doesn't fit the profile | The same. The save keeps the old plant. |
| Two enabled `SteamPlant` components | Railroader's ordinary physics |
| A `GearedSteam` or `AlternativeFiring` component on the same locomotive | That part runs it. If that part is off or didn't load, ordinary physics does. |
| B&W is missing, and the component is off | Ordinary physics, with no message |

Correct the file and restart the game to check it again.

| Message | What to do |
| --- | --- |
| `Missing SteamPlant profile.` | Put the plant in an object named `profile` inside `parameters`. |
| `Unsupported SteamPlant schema.` | Set `schemaVersion` to `1`. |
| `Missing number …`, `Missing text …`, `Missing object …`, `Missing array …` | Add the field, or correct its spelling or type. A number in quotes counts as missing. |
| `… must be positive.` | Give this field a value above 0. |
| `Specified argument was out of the range of valid values.` | Correct the field named at the end of the message, for example an `expansionExponent` above 2 or an `efficiency` above 1. |
| `No engine set … for this binding` | Use the engine set's `identifier` from the locomotive. If only capital letters differ, the message gives the exact spelling. |
| `Engine set … is bound twice`, `The main engine is bound twice` | Keep one driven group for each engine set. |
| `Every driven engine set must be bound.` | Add a driven group for each engine set of the locomotive. |
| `Driven group without cylinders.` | Add a cylinder bank for that group. |
| `Unknown steam node …` | Use `boiler`, `stack` or the `id` of a volume. |
| `Unknown port control.` | Use one of the seven `control` values. |
| `Invalid circuit route 2 to 0.` | Correct a connection or bank with an impossible direction. `0` is the boiler, `1` is the stack, and your volumes follow from `2` in the order you listed them. |
| `Invalid cylinder count.` | Write `cylinders` as a whole number, such as `2`, not `2.0`. |
| `Starting thresholds must be finite and strictly ordered.` | Set `openBelowPa` to 0 or more and `closeAbovePa` above it. |
| `Unknown fuel.` | Use `coal`, `wood` or `bunker-c`. |
| `Missing positive steam-generator parameter.` | A `generator` field that must be above 0 isn't. |
| `Invalid steam-generator load or surface.` | A `generator` field that must be 0 or more is negative. |
| `Invalid service pressure, water level, fuel or temperature.` | Check `workingPressurePa`, `targetFill`, `ashFraction`, `feedTemperatureK` and `stackTemperatureK` against the table. Use absolute pressure. |
| `Reserved cab key.`, `Invalid cab switch key.` | Choose a key that isn't empty and doesn't start with `alex6511.bw.steam.` |
| `Cab switches require explicit polarity.`, `Missing simpleWhen.` | Add `openWhen` or `simpleWhen` with `true` or `false`. |
| `Duplicate SteamPlant declarations: …` | Keep one of the named components. |

If the names of two groups or two volumes are the same, or a volume is called `boiler` or `stack`, the message speaks of a key that was already added.

<span id="7-calibrate-and-review-the-pack"></span>

## 3. Calibrate and review the pack

Use [`/bwte`](/BellsAndWhistles-Docs/simpling-operation/#watch-live-tractive-effort) to compare your plant with a published rating. **Rated TE** is a fixed test of your profile: a new plant, full throttle, 85% cutoff, 60% firing and no feedwater, after one minute at 2.24 mph (1 m/s). It gives one value for each engine set and mode. The window shows **Unavailable** if the simpling valve hasn't reached the end of its travel by then, for example because automatic starting still holds it open.

B&W 0.4.1 measures after 10 seconds. The receiver of a compound is still filling then, so 0.4.1 shows more for the high-pressure engine and less for the low-pressure engine than they settle at.

For every comparison, write down fuel, pressure, water level, throttle, cutoff, speed, grade, load and settings.

| Check | What you should see |
| --- | --- |
| Without B&W | The locomotive loads and drives as an ordinary one, if your pack allows that. |
| Wheels | Each bank drives the right wheels. The engine set names in `/bwte` match. |
| Compound start | Receiver pressure builds up from the high-pressure exhaust. |
| Simple and back | Request, valve travel, exhaust, effort and steam use change together. |
| Long climb | Pressure, water and fuel follow the firing, feed, cutoff and auxiliaries you set. |
| Cab | Each bound control works, and a closed isolation valve stops its line, also in **Assisted**. |
| Save and load | Pressure, water, fire and valve positions come back. |

Keep cylinder force at the rim, force after wheel slip and drawbar pull apart. A match with the rated effort at low speed doesn't prove the steam use or the boiler's endurance.

### Match a published rating

The usual formula for a simple locomotive's starting pull, in pounds, uses 85% of the boiler pressure:

`0.85 × boiler psi × bore² × stroke ÷ driver diameter`, with bore, stroke and diameter in inches, for two cylinders.

These steps need a development build. B&W 0.4.1 ignores `efficiency`, so a pack that you match this way pulls too hard there.

1. Set `"efficiency": 0.86` on each bank that takes its steam from the boiler through the regulator. While such a bank exhausts to the stack, its **Rated TE** is close to this formula. On a compound with a separate exhaust, select simple to see it. In compound, the rating of the high-pressure engine is much lower, because the receiver pushes back. That is correct, so keep 0.86.
2. On a compound, compare the compound rating of **All sets** next. If it is too high, lower `efficiency` on the low-pressure bank too.
3. Compare the simple rating of **All sets** last. If it is too low, raise `reducedGaugePa` of the valve that feeds the low-pressure cylinders. If it is too high, lower it. This doesn't change the compound rating.
4. Look at **FoA** of each engine set, for simple and for compound. Below about 3.2 the set can slip on dry rail when you start with full throttle. If one set is well below the other, it pulls more than its share.

### Match the pull at speed

These steps need a development build too. Drive at a steady speed on a constant grade with full throttle. At each speed, use the cutoff that gives the most pull while the boiler pressure holds. If you leave the reverser at full travel, the pressure falls at higher speeds and the pull drops below the curve. Compare the live **Rim TE** of **All sets** in `/bwte` with a published curve of the tractive effort. A locomotive with one engine set has no **All sets** row, so use its only row.

A drawbar pull counts only what is left behind the tender. Before you compare, add what the engine and tender take for themselves: about 25 pounds for each ton on the drivers, and 20 pounds for each ton of engine and tender and each percent of grade. A ton here is 2,000 pounds. A tonnage rating in tons is the weight of a train, not a force, so you can't compare it directly.

1. Set `clearance` on each bank. In 1917 the American Locomotive Company used 0.09 for the cylinders of a simple locomotive. For a compound in road service it used 0.14 for the high-pressure and 0.09 for the low-pressure cylinders. These figures are for superheated steam. Use the figure of your locomotive if you have it.
2. Set `exhaustAreaM2` on each bank that exhausts to the stack. Start with 0.004 for each kilogram of steam that goes through this bank in a second at full power. If all the steam of the locomotive leaves through one bank, that is 0.04 for 10 kg/s, or about 80,000 pounds an hour. If two equal banks exhaust to the stack, each gets half of that. If the pull at speed is too high with a long cutoff, use a smaller area.
3. Set `maxFuelKgS` to what the fireman or the stoker could fire. A stoker often gave 10,000 to 15,000 pounds an hour, which is 1.3 to 1.9 kg/s.
4. Set `fuelHeatingValueJKg`. For a coal burner that is worked hard, 20,000,000 is a good start. If the locomotive uses too much coal for its work, raise the value. If it uses too little, lower it.
5. Repeat [Match a published rating](#match-a-published-rating), because the clearance changes the compound rating a little.

### Change an estimate

Five estimates usually change the result most. Change one at a time.

- **Starting pull:** `efficiency` of the cylinder banks.
- **Simple effort:** `reducedGaugePa` limits the steam the low-pressure cylinders get.
- **Pull at speed:** `exhaustAreaM2` of the cylinder banks, and the `effectiveAreaM2` of the regulator and exhaust connections.
- **Steam use:** `clearance` of the cylinder banks.
- **Endurance:** `maxFuelKgS`, `heatTransferWM2K` and the two heating surfaces.

## Read and control the plant from a script

Import the runtime module `alex6511/BWSteamPlant` in a runtime script. Your pack must require `alex6511/bells-and-whistles >=0.4.1`. The module isn't available in `Data.rl`.

```text
import "alex6511/BWSteamPlant" as steamPlant
import log

var subscription = null

func onObjectLoad(car) {
    subscription?.dispose()
    subscription = steamPlant.observe(car, (result) => {
        if !result["ok"] {
            log.warning(result["message"])
            return
        }
        let state = result["value"]
        if state["supported"] {
            log.info("Simple valve travel: \(state["valveTravel"])")
        }
    })
}

func onObjectUnload(car) {
    subscription?.dispose()
    subscription = null
}
```

| Function | Result |
| --- | --- |
| `capabilities()` | A plain object without `ok` and `value`: `apiVersion`, `packageVersion`, `worldLoaded`, `providerConflict`, `definitionMutation`, `localAudio`, `features`, `valveGearAvailable` and `valveGearError`. |
| `snapshot(car)` | `{ "ok": true, "value": … }` with the fields below, or `{ "ok": false, "code": …, "message": … }`. |
| `observe(car, callback)` | A subscription you must dispose. It calls `callback` at once, then checks for changes about four times a second. The callback gets the same result as `snapshot`. |
| `setSimple(car, simple)` | Requests simple (`true`) or compound (`false`). On success it returns `{ "ok": true, "value": simple }`. |

`setSimple` returns `ok: false` with the code `unsupported` if the car has no working plant, and `invalid-request` if `simple` isn't `true` or `false`. It writes your simpling property with your polarity, so the game's own permission check applies. A write the game denies can raise a Relay error. [Results and observers](/BellsAndWhistles-Docs/relay-api/#results-and-observers) covers both cases.

There is no function that changes pressure, water or force. A script or gauge reads the plant; it never sets it.

### Snapshot fields

A car without a working plant gives `{ "supported": false }`. The object can also hold `error` with a message, or `waitingForHost: true` for a player who hasn't received the host's readings yet.

A working plant gives these fields:

| Field | Meaning |
| --- | --- |
| `supported` | `true` |
| `revision` | The profile's `revision` |
| `simplingKey`, `simpleWhen` | The simpling property and the value that means simple |
| `requestedSimple` | Whether the player asks for simple working |
| `valveTravel` | Travel of the simpling valve, 0 to 1 |
| `automaticStart` | `true` while the automatic starting valve is open |
| `separateExhaustTravel` | Travel of the separate exhaust, 0 to 1 |
| `boilerPressureGauges`, `boilerSightGlasses` | The two switches from `instruments` |
| `weightOffsetLb` | Weight of the boiler's contents and fire compared with a new plant, in pounds |
| `compressorAvailable` | Whether the air compressor gets steam |
| `glassFraction` | Sight glass reading, 0 to 1, with the effect of a grade |
| `boilerPa` | Boiler pressure in absolute pascals |
| `waterFraction` | Water in the boiler as a share of `shellM3` |
| `volumePressurePa` | An object with the absolute pressure of each volume, by its `id` |
| `engineForceLbf` | A list with the rim force of each engine set in pounds-force. The main engine comes first, then the additional sets in the order of the definition. Negative in reverse. |

### Car property keys

These keys start with `alex6511.bw.steam.`, and only B&W may define keys with that beginning.

| Key | Who writes it | Value |
| --- | --- | --- |
| `alex6511.bw.steam.firing` | Players | A number from 0 to 1, `"auto"` for **Assisted** or `"cab"` for **Cab** |
| `alex6511.bw.steam.feed` | Players | The same |
| `alex6511.bw.steam.cocks` | Players | The same |
| `alex6511.bw.steam.aux` | Players | The same |
| `alex6511.bw.steam.state` | Host only | The saved plant. Don't write it. |
| `alex6511.bw.steam.view` | Host only | The readings the host sends to other players. Use `snapshot(car)` instead. |

An unset key means `"auto"`. B&W treats any other value as `"auto"` too and logs a warning once.

<span id="questions-for-modders"></span>

## Ask a question or report a gap

[Open a documentation issue](https://github.com/Alex6511/BellsAndWhistles-Docs/issues) if you can't describe your locomotive with these fields. Name the valve or exhaust arrangement that is missing, and link the drawing if you may share it.
