---
title: Oil and wood firing
---

Bells and Whistles (B&W) lets a locomotive burn Bunker-C oil or wood in place of coal. The game’s steam demand determines how much fuel and water the locomotive uses.

| Fuel | Set up in the pack | How players obtain it |
| --- | --- | --- |
| Oil | [Oil burner and tender](https://github.com/Alex6511/BellsAndWhistles-Docs/blob/77a6ee3f513be2a9ded2600bce2254b4004b28a5/public/feature-examples/Definitions.json#L62-L99) | Buy Bunker-C at an interchange that also sells diesel |
| Wood | [Wood burner and tender](https://github.com/Alex6511/BellsAndWhistles-Docs/blob/77a6ee3f513be2a9ded2600bce2254b4004b28a5/public/feature-examples/Definitions.json#L101-L143) | Haul `rr/pulpwood` from a pulpwood supplier |

The firing settings are the same in every version since **0.3.0**. Require `alex6511/bells-and-whistles >=0.3.0`, or `>=0.3.1` if your players buy Bunker-C at an interchange. B&W 0.4.1 itself needs Railroader 0.6.3 or later. See [migration](/BellsAndWhistles-Docs/migration/) for existing provider dependencies and saved loads.

[Refill a locomotive or tender](/BellsAndWhistles-Docs/fuel-services/#refill-a-locomotive-or-tender) at an outlet that supplies the right fuel. If the outlet is empty, [deliver fuel to the receiving facility](/BellsAndWhistles-Docs/fuel-services/#supplying-your-loader).

**Make B&W a required dependency.** Without it, the game looks for coal. Turning off the firing script leaves the same fuel slots on the engine or tender.

**Using the Unity companion?** The [0.4.1 companion](/BellsAndWhistles-Docs/authors/#get-the-author-files) can write the dependency for you. In its window, go to [B&W parts in this pack](/BellsAndWhistles-Docs/valve-gear/#bw-parts-in-this-pack). For a pack with an oil or wood burner it offers **Requires Bells and Whistles** only. Choose **Review pack changes**, then **Apply** if you see changes. The companion adds the mod identifier (ID) without a minimum version, so add the version in `Info.json` yourself. It also reports a missing, duplicate or mismatched fuel or water slot. It leaves the slots alone.

## Declare the firing type

Add one enabled carrier to the **locomotive**, not its tender:

```json
"alternative-firing": {
  "kind": "Script",
  "scriptAsset": "alex6511/AlternativeFiring",
  "parameters": {
    "fuel": "bunker-c",
    "fuelCarDefinition": "example/oil-tender"
  }
}
```

| Parameter | Default | Meaning |
| --- | --- | --- |
| `fuel` | Required | Exactly `bunker-c` or `wood`. |
| `fuelCarDefinition` | Empty | When supplied, the resolved fuel car must have this qualified definition ID. Empty allows the fuel car selected by the game's locomotive/tender relationship. |
| `fuelPerCoalPound` | 0.043 for oil; 1.8 for wood | Oil **gallons** or wood **pounds** per pound of coal-equivalent demand. Must be positive and finite. |

Parameter names are matched exactly: `fuelPerCoalPound`, not `FuelPerCoalPound`. A name in the wrong case is not read. B&W 0.4.1 logs a warning that gives the name and the spelling that is read. B&W 0.3.0 and 0.3.1 skip it without a warning.

For wood, change `fuel` to `wood` and supply the appropriate fuel-car ID. This is a fixed author setting. The application programming interface (API) reads firing state during play. It cannot switch a locomotive between coal, oil and wood.

Don't combine this component with a [steam plant](/BellsAndWhistles-Docs/steam-plants/) on one locomotive. The steam plant leaves alone any locomotive that has an AlternativeFiring component, even one that is switched off.

## Configure the fuel car

The game resolves the fuel car, including a tender or a locomotive carrying its own fuel. If you set `fuelCarDefinition`, use the full ID, such as `example/oil-tender`. Leave it out if the engine can use several tenders. Check the slots on each one.

Give the car separate slots for fuel and water. If the engine carries its own fuel, keep just these two slots.

| Fuel | Required load ID | Slot units |
| --- | --- | --- |
| Bunker-C | `toolshed/bunker-c` | `Gallons` |
| Wood | `rr/pulpwood` | `Pounds` in Railroader 0.6.3. Check the load definition if you use another version. |
| Water | `rr/water` | `Gallons` |

An oil tender's slots could be:

```json
"loadSlots": [
  { "requiredLoadIdentifier": "toolshed/bunker-c", "loadUnits": "Gallons", "maximumCapacity": 3000 },
  { "requiredLoadIdentifier": "rr/water", "loadUnits": "Gallons", "maximumCapacity": 10000 }
]
```

Those capacities are examples. Set each `LoadTarget` and `LoadAnimation` to the correct `slotIndex`. A fuel outlet needs a matching fuel `LoadTarget`; a water target belongs to the water slot.

There must be one unambiguous slot for each required load, with matching units. Duplicate fuel slots, a wrong tender, missing loads, invalid quantities or incompatible saved loads prevent the bound locomotive from treating its fuel as available. Read the game's diagnostic message or `BWFiring.snapshot(locomotive)`.

Wood's conversion coefficient is expressed in pounds, but the runtime converts it to the native `rr/pulpwood` load units before debiting the slot. Do not assume one native load unit is one pound.

## Consumption and refilling

Only the host debits fuel and water. Consumption follows the locomotive's native rates and fuel-consumption multiplier, including the multiplier used by articulated locomotives. Oil and wood do not eliminate water use. Fuel and water quantities remain in the game's load state.

Coal towers do **not** dispense Bunker-C or wood through B&W. Authors provide [fuel storage and outlets](/BellsAndWhistles-Docs/fuel-services/) for these fuels.

This module supplies firing and service behavior, not a set of scenery models or a general replacement for Toolshed facilities.

## Existing saves and declarations

An older save can hold the fuel under the load ID `bunker-c` or `pulpwood`. B&W reads it as the current fuel and keeps the quantity, but only while the old and the current load definition use the fuel's own unit and the same weight per unit. Unknown loads and coal are not converted by relabeling their quantities. An incompatible saved load requires an explicit migration; changing the definition alone does not convert it.

Existing configured oil bindings remain a fallback. An explicit AlternativeFiring carrier wins. A malformed or duplicate explicit declaration is diagnosed and prevents fuel use rather than silently selecting the old binding.

The old bindings are in the file `OilFiringBindings.json` in the B&W mod folder. That file can only describe oil burners. It has one rate, `BunkerCGallonsPerCoalPound`, for all its entries.

| Entry in the file | Development builds | B&W 0.4.1 |
| --- | --- | --- |
| `Fuel` is `bunker-c` or left out | The locomotive burns oil | The same |
| `Fuel` is `wood` | Refused | The locomotive burns wood at the rate for oil, which is far too low |
| `Fuel` is any other name | Refused | The locomotive burns oil |
| The rate is zero or negative | Every entry is refused | The rate isn't checked |

A locomotive with a refused entry has no fuel available, so it doesn't run. The log and the snapshot's `diagnostic` give the reason. For a wood burner, delete the entry and [declare the firing type](#declare-the-firing-type) on the locomotive.

[The Relay reference](/BellsAndWhistles-Docs/relay-api/) describes firing snapshots, including fuel ID, fuel car, slot indexes, quantities, capacities, consumption rates, availability and diagnostics.

<span id="saved-loads-in-the-development-build"></span>

## Saved loads that can’t be used

In B&W 0.4.1, `BWFiring.snapshot` counts only usable fuel and water. If the wrong commodity or an invalid quantity occupies a slot, the locomotive has no fuel available. The log and the snapshot’s `diagnostic` name the problem. The host leaves the saved load intact.

**In development builds** the snapshot names the other problems as soon as they exist: no fuel car, the wrong tender, a missing fuel load, or a slot that is missing, doubled or in the wrong units. The fuel consumption display in the game's debug overlay shows the same reason. In B&W 0.4.1 the snapshot names such a problem only after the locomotive's next fuel update, a missing fuel load makes the snapshot fail, and the display gives no reason.
