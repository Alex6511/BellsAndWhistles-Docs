---
title: Fuel storage and outlets
editUrl: false
---

A fuel service lets a nearby locomotive or tender take Bunker-C oil or wood from a supply you define in your pack. Bells and Whistles (B&W) introduced these services in **0.3.0**.

| Part | Job |
| --- | --- |
| Industry | Receives deliveries and holds the fuel for a finite supply. |
| Storage | Identifies the supply the outlet can draw from. |
| Outlet | Transfers fuel into a compatible car within reach. |

## Refill a locomotive or tender

1. Find an outlet for the right fuel. A finite supply needs [a delivery of oil or wood](#supplying-your-loader) before it can fill your car.
2. Stop with the filling point of the fuel car beside the outlet. On a tender engine, line up the tender.
3. Watch the fuel quantity. An enabled outlet normally fills the nearest compatible car automatically. The host updates the load about once per second of game time.

| If the quantity stays the same | What to check |
| --- | --- |
| Nothing fills | Check that the outlet is on and has stock. By default, the player must own the car. |
| Another car fills | Move it clear. The outlet can also be set to serve a particular car. |
| Your car is beside the outlet | Line up the filling point, leave room in the fuel slot and check for a different fuel already on board. A coal load won’t turn into oil or wood. |

## Set up a facility in your pack

Provide the model, its placement, the industry storage and the load targets. See the [oil facility](https://github.com/Alex6511/BellsAndWhistles-Docs/0.4.1/blob/77a6ee3f513be2a9ded2600bce2254b4004b28a5/public/feature-examples/Definitions.json#L180-L212) and [wood facility](https://github.com/Alex6511/BellsAndWhistles-Docs/0.4.1/blob/77a6ee3f513be2a9ded2600bce2254b4004b28a5/public/feature-examples/Definitions.json#L214-L246) examples.

Your pack must require B&W. Use `alex6511/bells-and-whistles >=0.3.1` for the supply features below. B&W 0.4.1 itself needs Railroader 0.6.3 or later. Give each facility an explicit storage and outlet setup. Names and distance alone won’t connect an existing facility.

<span id="supplying-your-loader-unreleased-follow-up"></span>
<span id="supplying-your-loader-031"></span>

## Supplying your loader

In **B&W 0.3.1 and later**, an interchange that has a diesel supplier when the map data script runs can also sell Bunker-C. B&W keeps any existing Bunker-C seller.

1. Send a compatible tank freight car (`TM`) to the interchange.
2. Choose **Buy Bunker C**. The interchange fills the car and schedules its return.
3. Check your funds. The default price is **$0.27 per gallon**, plus the game’s handling charge of $30 per car in the tested build.

Changing another pack’s diesel price won’t update it. The game’s usual rules for funds, partial fills, progression and return times apply.

Wood is ordinary **`rr/pulpwood`**. Collect it from any native or modded pulpwood provider in a compatible freight car, then deliver it to your wood shed. The native load uses pounds and the `FP,GB` car filter. Provider contracts, production and stock still apply.

Waybill the loaded freight car to the facility's native receiving unloader. That unloader fills persistent industry storage; B&W's outlet draws from the same stock to refuel the locomotive. A pulpwood provider does not need a B&W declaration to supply freight. A locomotive servicing outlet does need an explicit B&W declaration and compatible target.

Download the [receiving-industry map patch](/BellsAndWhistles-Docs/0.4.1/feature-examples/FuelLoaders.MapPatch.json), [Data.rl merge example](/BellsAndWhistles-Docs/0.4.1/feature-examples/Scripts/FuelLoaders.Data.rl.example), [oil/wood prop declarations](/BellsAndWhistles-Docs/0.4.1/feature-examples/Definitions.json), and [step-by-step adaptation notes](/BellsAndWhistles-Docs/0.4.1/feature-examples/README.md). Supply real track locations, models and placements before loading the example. It starts empty and does not recreate stock when a facility reloads.

The example oil receiver has 16,000 gallons capacity and receives 32,000 gallons/game day; wood has 120,000 pounds capacity and receives 240,000 pounds/game day. **Native receiving rates are per game day; B&W outlet rates are per simulated second.** A storage-only receiver uses `sharedStorage: true`, `storageConsumptionRate: 0`, `orderLoads: false`, and `orderAwayEmpties: false`. Keep the facility registered so its scoped storage-only accounting applies.

B&W 0.3.0 has none of these supply features. A pack adding diesel interchanges after B&W's pass can call `BWAuthoring.addBunkerCInterchanges(map)` after adding them; the helper is idempotent. Existing coal towers remain coal-only.

## Declare storage and an outlet

Put enabled `Script` components on a **prop**. Fuel facilities attached to cars are rejected. This example contains two entries for the prop's `definition.components`:

```json
{
  "oil-storage": {
    "kind": "Script",
    "scriptAsset": "alex6511/FuelStorage",
    "parameters": {
      "id": "example/yard-oil",
      "fuel": "bunker-c",
      "industry": "example/yard-oil-industry",
      "infinite": false
    }
  },
  "oil-outlet": {
    "kind": "Script",
    "scriptAsset": "alex6511/FuelOutlet",
    "parameters": {
      "id": "example/yard-oil-outlet",
      "storage": "example/yard-oil",
      "rate": 60,
      "radius": 3,
      "maxSpeedMph": 0.5,
      "position": [0, 0, 0],
      "enabled": true,
      "requireOwned": true
    }
  }
}
```

Replace every placeholder identifier (ID) such as `example/...`. The industry must actually exist and have storage for the chosen load. These declarations neither create an industry nor give it starting stock. Use the native [map authoring system](https://docs.railroadergame.com/modding/data-rl/#modifymap) for your facility.

IDs are unique across loaded facilities. Placing two instances that declare the same storage or outlet ID causes a duplicate-ID diagnostic. Give distinct facilities distinct IDs.

## Storage settings

| Parameter | Default | Meaning |
| --- | --- | --- |
| `id` | Required | Namespaced storage ID containing `/`. |
| `fuel` | Required | `bunker-c` (`toolshed/bunker-c`) or `wood` (`rr/pulpwood`). |
| `industry` | Required | Native industry ID for persistent controls and, with finite supply, stored fuel. |
| `infinite` | `false` | Explicitly allows unlimited supply. Do not use this for a finite facility. |

Finite stock and its persistence belong to the game's industry storage. Multiple outlets bound to the same storage draw from that same balance. Registering B&W's carrier does not reset or refill it.

B&W suppresses freight-delivery receivables only for explicitly bound finite storage-only unloaders with ordering off, negligible consumption and no active formula consuming that fuel. This does not disable revenue for every industry using the same load. A facility containing a Toolshed universal-service component is diagnosed as a provider conflict and B&W does not transfer from it or claim its accounting.

## Outlet settings

| Parameter | Default | Allowed values / units |
| --- | --- | --- |
| `id` | Required | Namespaced, unique outlet ID. |
| `storage` | Required | Storage ID, not the industry ID. |
| `rate` | 60 | 0.0001–100000 **native load units per simulated second**. Oil uses gallons; wood uses its load's native units. |
| `radius` | 3 | 0.01–50 metres. The target's own nonnegative radius is also included in the reach check. |
| `maxSpeedMph` | 0.5 | 0–5 mph. Cars moving faster are skipped. |
| `position` | `[0, 0, 0]` | Three finite coordinates, local to the carrier's transform. |
| `enabled` | `true` | Initial service state, inside `parameters`. The outer component's `enabled: false` prevents registration entirely. |
| `requireOwned` | `true` | Restrict service to player-owned cars. |

Parameter names of both parts are matched exactly: `maxSpeedMph`, not `MaxSpeedMph`. A name in the wrong case is not read. B&W 0.4.1 logs a warning that gives the name and the spelling that is read. B&W 0.3.0 and 0.3.1 skip it without a warning.

A `position` that is not a list counts as `[0, 0, 0]`, so the outlet sits at the carrier's origin. B&W 0.4.1 logs a warning that gives the value. B&W 0.3.0 and 0.3.1 use the origin without a warning. A list that does not hold three finite numbers is refused: the outlet is not registered, and the log says why.

An enabled outlet automatically chooses the nearest eligible fuel load target in reach. The car needs the matching load slot, matching units and spare capacity. A nonempty incompatible load is skipped. Transfer is limited by the rate, remaining capacity and available finite stock.

The outlet also finds load targets that sit outside the car's visual model, as the game's own `LoadTarget` components do. This needs B&W 0.3.1 or later.

The host performs transfers, approximately once per simulated second. A car does not need an AlternativeFiring carrier merely to receive a matching load: service eligibility is based on its load slot and target.

## Control and inspect an outlet

Import `alex6511/BWFuelService` in a runtime Relay script:

- `list()` returns snapshots of all registered outlets.
- `snapshot(outletId)` reads one outlet.
- `observe(outletId, callback)` watches for changes.
- `setEnabled(outletId, enabled)` enables or disables it.
- `listStorages()` and `getStorage(id)` read registered storage and its stock.
- `eligibility(outletId, car)` checks a car without starting a transfer.
- `start(outletId, car)` checks eligibility, then enables it and restricts it to that car.
- `stop(outletId)` disables it and clears the requested car.

Only the host can send commands, transfer fuel and write the service state. Clients can read the values the host shares.

- The industry stores the enabled state, the requested car and the service state. Defaults apply only until the first value is stored.
- After `start`, disabling and enabling the outlet keeps the requested car. Call `stop` to clear it.
- Every supply needs an industry binding. An infinite supply leaves the industry’s stock untouched. Rebuilding a facility never adds fuel.

Snapshots include `id`, `config`, `enabled`, `state`, `requestedCar`, `fuelId`, `units`, `infinite`, `stock`, `capacity`, `industry` and `providerConflict`. Infinite or unavailable stock/capacity can be `null`; do not treat it as zero. `provider-conflict` is also a service state and eligibility failure.

An eligibility result contains `eligible`, `reason`, `slot`, `enabled`, `carId` and `outletId`. `reason` is `eligible` or one of `outlet-unavailable`, `missing-storage`, `provider-conflict`, `missing-industry`, `model-unavailable`, `not-owned`, `moving`, `incompatible-slot`, `incompatible-saved-load`, `full`, `empty` and `out-of-reach`. An outlet whose prop is inactive gives `outlet-unavailable`. Eligibility does not require the outlet to be enabled; `start` can enable an eligible outlet. An eligible result does not promise a transfer: the outlet can be off, reserved for another car or filling a nearer one.

Common states are `off`, `feeding`, `empty`, `missing-storage`, `missing-industry`, `no-compatible-target` and `error`. A new outlet starts as `ready`; `full` can occur when no transferable capacity remains during a transfer. See [Relay results and observers](/BellsAndWhistles-Docs/0.4.1/relay-api/#results-and-observers).
