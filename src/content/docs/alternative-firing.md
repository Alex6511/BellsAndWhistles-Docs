---
title: Oil and wood firing
---

Bells and Whistles (B&W) lets a locomotive burn Bunker-C oil or wood in place of coal. The game’s steam demand determines how much fuel and water the locomotive uses.

| Fuel | Set up in the pack | How players obtain it |
| --- | --- | --- |
| Oil | [Oil burner and tender](https://github.com/Alex6511/BellsAndWhistles-Docs/blob/77a6ee3f513be2a9ded2600bce2254b4004b28a5/public/feature-examples/Definitions.json#L62-L99) | Buy Bunker-C at a qualifying interchange in B&W 0.3.1 |
| Wood | [Wood burner and tender](https://github.com/Alex6511/BellsAndWhistles-Docs/blob/77a6ee3f513be2a9ded2600bce2254b4004b28a5/public/feature-examples/Definitions.json#L101-L143) | Haul `rr/pulpwood` from a pulpwood supplier |

B&W introduced both firing types in **0.3.0**.

This page describes the 0.3.0 interface. Require `alex6511/bells-and-whistles >=0.3.0` and `rr/game >=0.6.2`. See [migration](/BellsAndWhistles-Docs/migration/) for existing provider dependencies and saved loads.

Haul the fuel to a receiving facility and use its outlet to refill the locomotive. See [fuel supply and loader examples](/BellsAndWhistles-Docs/fuel-services/#supplying-your-loader-unreleased-follow-up). The new interchange sellers appear alongside diesel suppliers in 0.3.1. The published 0.3.0 ZIP lacks those sellers.

**Make B&W a required dependency.** Without it, the game looks for coal. Turning off the firing script leaves the same fuel slots on the engine or tender.

**Unreleased Unity companion.** In the [companion window](/BellsAndWhistles-Docs/future-plans/valve-gear/#bw-parts-in-this-pack), open **B&W parts in this pack** and look for **Requires Bells and Whistles**. Choose **Review pack changes**, then **Apply** if you see changes. Check the version in `Info.json` yourself. The companion adds the mod identifier (ID) without a minimum version. Check the slots below before you build.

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

**Unreleased.** Parameter names are matched exactly, in every version: `fuelPerCoalPound`, not `FuelPerCoalPound`. A name in the wrong case is not read. Development builds after 0.3.1 log a warning that gives the name and the spelling that is read. B&W 0.3.0 and 0.3.1 skip it without a warning.

For wood, change `fuel` to `wood` and supply the appropriate fuel-car ID. This is a fixed author setting. The application programming interface (API) reads firing state during play. It cannot switch a locomotive between coal, oil and wood.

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

Known legacy `bunker-c` or `pulpwood` load IDs can be normalized to their qualified IDs while retaining the quantity only when their units are compatible. Unknown loads and coal are not converted by relabeling their quantities. An incompatible saved load requires an explicit migration; changing the definition alone does not convert it.

Existing configured oil bindings remain a fallback. An explicit AlternativeFiring carrier wins. A malformed or duplicate explicit declaration is diagnosed and prevents fuel use rather than silently selecting the old binding.

[The Relay reference](/BellsAndWhistles-Docs/relay-api/) describes firing snapshots, including fuel ID, fuel car, slot indexes, quantities, capacities, consumption rates, availability and diagnostics.

## Saved loads in the development build

The gauge and the Relay script’s `snapshot` count only usable fuel and water. If the wrong commodity or an invalid quantity occupies a slot, the snapshot reports the problem. The host leaves the saved load intact.

An older fuel definition can count as the current commodity only if its units and weight per unit match the tested definition.
