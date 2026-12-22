---
title: Relay authoring and runtime APIs
editUrl: false
---

Use Relay, Railroader’s scripting language, to configure a pack or read and control a car in a running game. This page covers the Bells and Whistles (B&W) application programming interface (API) in **0.4.1**. If you use an older version, open the [0.3.1 guide](/BellsAndWhistles-Docs/0.3.1/relay-api/) or the [0.3.0 guide](/BellsAndWhistles-Docs/0.3.0/relay-api/).

| When | What to use | Example |
| --- | --- | --- |
| While the pack loads | `BWAuthoring` in a data script | [Add a wood burner](https://github.com/Alex6511/BellsAndWhistles-Docs/0.4.1/blob/77a6ee3f513be2a9ded2600bce2254b4004b28a5/public/feature-examples/Scripts/Data.rl.example#L1-L5) |
| During play | Feature modules that read state, send commands or report changes | [Observe car features](https://github.com/Alex6511/BellsAndWhistles-Docs/0.4.1/blob/77a6ee3f513be2a9ded2600bce2254b4004b28a5/public/feature-examples/Scripts/Inspector.rl#L1-L24) |

The [0.3.1 inline-script fix](/BellsAndWhistles-Docs/0.4.1/runtime-validation/#fixes-found-through-native-testing) lets an inline `Script` import B&W modules on the same terms as a script file. The declaring pack must list B&W as a required dependency. An optional dependency alone won’t work.

Require `alex6511/bells-and-whistles >=0.3.0` for the original modules. Use `>=0.3.1` for `fuelReceiver`, `addBunkerCInterchanges` or a setup that relies on the 0.3.1 fixes. Use `>=0.4.1` for `BWSteamPlant`, for the `steamPlant` and `valveGear` helpers, and for `BWAnimation.valveGear` and `observeValveGear`. An unconditional import does not become optional just because its functions are only called inside an `if`.

## Definition-time helpers

`alex6511/BWAuthoring` constructs ordinary native `Script` components. It contains data helpers and can be used in `Scripts/Data.rl`.

```text
import "alex6511/BWAuthoring" as bw

func modifyDefinitions(context) {
    bw.add(context, "example/oil-engine", "bw-firing",
        bw.firing("bunker-c", "example/oil-tender"))
}
```

The example changes a definition that your pack must supply or require. It does not create the engine, tender or their fuel slots. Railroader calls [modifyDefinitions](https://docs.railroadergame.com/modding/data-rl/#modifydefinitions) during definition loading.

| Helper | Result |
| --- | --- |
| `component(exportName, parameters)` | A Script declaration using `alex6511/<exportName>`. |
| `geared(definitionId, profile, assetPack)` | A GearedSteam carrier. Requires `profile.identity` and `profile.historical`; sets the identifier (ID) and schema `1.1`. |
| `firing(fuel, fuelCarDefinition)` | An AlternativeFiring carrier for `wood` or `bunker-c`. Use an empty fuel-car ID to leave that restriction unset. |
| `storage(id, fuel, industry, infinite)` | A FuelStorage carrier. All storage requires an industry ID for persistent controls; `infinite` only changes supply accounting. |
| `outlet(id, storageId, options)` | A FuelOutlet carrier with the supplied options. The first two arguments determine its ID and storage. |
| `connector(parameters)` | A FlexibleConnector carrier. |
| `bell(parameters)` | A TenderBell carrier. This configures routing; it does not create the visible bell. |
| `auxTender(parameters)` | An AuxTender carrier. |
| `drivenAnimation(parameters)` | A standard Script carrier for Driven Animation, using the same settings as its editor kind. |
| `steamPlant(parameters)` | **0.4.1** · A SteamPlant carrier. `parameters` holds the plant's `profile`; see [Steam plants](/BellsAndWhistles-Docs/0.4.1/steam-plants/). |
| `valveGear(parameters)` | **0.4.1** · A ValveGear carrier for one engine section, switched **off** (`"enabled": false`). Set `enabled` to `true` to use it; see [Valve gear](/BellsAndWhistles-Docs/0.4.1/valve-gear/#optional-activation-and-ordinary-fallback). |
| `hornSelector(instrument)` | A HornSelector carrier; `instrument` is `horn` or `whistle`. |
| `add(context, definitionId, componentId, declaration)` | Adds or replaces one named component in the definition's **object-form** component dictionary. Other component IDs are retained. |
| `fuelReceiver(fuel, trackSpans, capacity, unloadPerDay)` | **0.3.1** · Builds a native shared-storage `IndustryUnloader`, with consumption and automatic ordering off. Oil uses gallons and tank cars; wood uses pounds and the native pulpwood freight filters. Capacity and receiving rate must be positive; the span list must not be empty. |
| `addBunkerCInterchanges(map)` | **0.3.1** · Adds oil purchase components alongside diesel suppliers in `modifyMap`. Preserves existing oil sellers and other map content; repeated calls add no duplicates. A conflicting generated component ID throws a diagnostic without applying that map modification. |

These helpers do not replace the feature's validation. Their output still needs the required models, slots, IDs and settings described in the feature guides. `component` does not check that an export name exists. The carrier names are `TenderBell`, `FlexibleConnector`, `HornSelector`, `DrivenAnimation`, `ValveGear`, `AuxTender`, `SteamPlant`, `GearedSteam`, `AlternativeFiring`, `FuelStorage` and `FuelOutlet`.

The supply helpers run in data-only contexts and require B&W 0.3.1 or later. Receiving capacity is in the commodity's native units; `unloadPerDay` is per game day, unlike a B&W outlet's per-second rate. They neither seed stock nor place a model. B&W adds sellers during its own map pass. Call `addBunkerCInterchanges` after adding a diesel supplier in a later consumer pack to opt that supplier into oil purchases. See [loader examples](/BellsAndWhistles-Docs/0.4.1/fuel-services/#supplying-your-loader).

The helper-generated carriers are enabled by default, except the one from `valveGear`. For the optional aux-tender pattern, use the [disabled declaration and marker check](/BellsAndWhistles-Docs/0.4.1/aux-tender/#opt-a-car-in) instead of an unconditional BWAuthoring import.

## Runtime modules

Runtime modules use B&W's native bridge. They are available to full-capability runtime interpreters, including pack runtime scripts; they are not available to the restricted `Data.rl` interpreter. Import the public module for the feature you need:

```text
import "alex6511/BWGeared" as geared
import "alex6511/BWFiring" as firing
```

All nine runtime modules provide `capabilities()`. Car arguments below are game car objects, not definition IDs.

| Module | Reads | Controls |
| --- | --- | --- |
| `BWGeared` | `snapshot(car)`, `observe(car, callback)` | `setLocalVolume(car, volume)`: finite 0–3, local preference, default 1. |
| `BWFiring` | `snapshot(car)`, `observe(car, callback)` | None. Firing type is fixed by the definition. |
| `BWFuelService` | `list()`, `snapshot(outletId)`, `observe(outletId, callback)`, `listStorages()`, `getStorage(id)`, `eligibility(outletId, car)` | `setEnabled(outletId, enabled)`, `start(outletId, car)`, `stop(outletId)`; host only. |
| `BWConnectors` | `snapshot(car)`, `observe(car, callback)` | `setEnabled(car, enabled)`: boolean, controls the car's connectors together. |
| `BWBells` | `snapshot(car)`, `observe(car, callback)` | `setLocomotiveBell(locomotive, ringing)`: boolean, writes the locomotive's ordinary bell control. |
| `BWAuxTender` | `snapshot(car)`, `observe(car, callback)` | `setEnabled(car, enabled)`; `setOptions(car, startBelow, rate, topOff)`. |
| `BWAnimation` | Driven animations: `snapshot(car)`, `observe(car, callback)`. Valve gear (**0.4.1**): `valveGear(car)`, `observeValveGear(car, callback)`. | `setEnabled(car, enabled)`: controls the car's driven animations together through a native property. It does not switch valve gear. |
| `BWHornWhistle` | `snapshot(car)`, `observe(car, callback)` | `select(car, instrument)` chooses `horn` or `whistle`; `setControl(car, value)` writes the native horn control, 0–1. |
| `BWSteamPlant` (**0.4.1**) | `snapshot(car)`, `observe(car, callback)` | `setSimple(car, simple)`: boolean, requests simple (`true`) or compound (`false`) working through the pack's own simpling property. |

For `setOptions`, `startBelow` is a fraction from 0 to 1, `rate` is greater than 0 and at most 100000 load units per simulated minute (gallons for water), and `topOff` is boolean. The normal aux-tender defaults are 0.95 and 1000. The top-off flag is a request that the transfer script clears when finished. See [Results and observers](#results-and-observers) for the result returned on success.

Connector, bell, aux, driven animation, horn and steam plant controls write normal car properties. They use the game's property permissions and synchronization; they do not bypass them. The aux transfer itself still runs only on the host. Gear volume is a separate local preference. Fuel-outlet commands are host-only runtime changes; see [their persistence rules](/BellsAndWhistles-Docs/0.4.1/fuel-services/#control-and-inspect-an-outlet).

There is no runtime method for changing a geared profile, firing type, connector geometry, bell-routing declaration, facility definition, steam plant profile or valve gear section. Edit the definition and reload it.

## Results and observers

For a read, such as `BWGeared.snapshot(car)`, check `ok` before using the result.

| Result | Next step |
| --- | --- |
| `ok` is true | Read the data in `value`. If it includes `supported`, check that field before using the feature. |
| `ok` is false | Read `code` and `message`. Check that the world and the target car or outlet are available. |

A successful read has this form.

```json
{ "ok": true, "value": {} }
```

A failed read can look like this.

```json
{ "ok": false, "code": "unavailable", "message": "world-unavailable" }
```

Check `ok` first. Invalid calls and denied property writes can also throw a Relay error. Handle both kinds of failure.

| Result | What to check |
| --- | --- |
| `invalid-request` | Check the arguments. |
| `unsupported` | The object has no such control. |
| `unavailable` | Read `message`. Check that the world, object or facility exists. |
| `host-required` | Run this command on the host. |

Before a control writes a property, B&W checks the target and the value, and the game checks permissions. Horn control rejects nonnumeric, nonfinite and out-of-range values. For `setLocomotiveBell`, pass the locomotive. A tender’s `sourceCar` in the snapshot identifies that locomotive.

A control returns `value` on success too:

| Control | `value` |
| --- | --- |
| A control that writes car properties | The value you passed. `BWAuxTender.setOptions` returns `startBelow`, `rate` and `topOff`. |
| `BWGeared.setLocalVolume` | The volume. |
| `BWFuelService.setEnabled`, `start` and `stop` | The outlet's snapshot. |

In 0.3.0 and 0.3.1 some successful controls omit `value`.

`invalid-request`, `unsupported` and `host-required` are returned only for the cases above. Every other failure is `unavailable`. That includes a fault inside Bells and Whistles or the game, and a definition that cannot be read, such as a car that declares the `TenderBell` or `AuxTender` carrier twice. B&W 0.3.0 and 0.3.1 can report such a failure as `invalid-request` or `unsupported`, with the same `message`.

`observe` immediately calls the callback, then checks for changed snapshots about every 0.25 seconds of unscaled time. Its callback receives the same result shape. It returns a disposable; dispose it when your script stops using it. A callback error or an unavailable/error snapshot removes that subscription. Disposing the owning script or unloading the world clears its subscriptions; subscribe again in the next world.

```text
import "alex6511/BWGeared" as geared
import log

var subscription = null

func onObjectLoad(car) {
    subscription?.dispose()
    subscription = geared.observe(car, (result) => {
        if !result["ok"] {
            log.warning(result["message"])
            return
        }
        let state = result["value"]
        if state["supported"] {
            log.info("Gear audio: \(state["audioStatus"])")
        }
    })
}

func onObjectUnload(car) {
    subscription?.dispose()
    subscription = null
}
```

### Snapshot fields

| Feature | Contents of `value` |
| --- | --- |
| Geared | `supported`; for a matched engine, `config`, `operating`, `audioStatus`, `localVolume`, `settings`, `inertSettings`. Audio status is `omitted`, `unrequested`, `loading`, `ready` or `invalid`. See [the values in `operating`](#geared-operating-values). |
| Firing | `supported`; for a valid binding, `config`, `fuelId`, `fuelCarId`, `fuelSlot`, `waterSlot`, `units`, `quantity`, `capacity`, `waterGallons`, `waterCapacityGallons`, `available`, `fuelPerSecond`, `waterPerSecond`, `diagnostic`. Invalid declarations can return only support, availability and diagnostic fields. |
| Fuel service | The outlet fields listed in [Fuel storage and outlets](/BellsAndWhistles-Docs/0.4.1/fuel-services/). `list()` returns an array in `value`. Storage reads return `id`, `fuelId`, `industry`, `infinite`, `units` and `stock`. Eligibility reads return `eligible`, `reason`, `slot`, `enabled`, `carId` and `outletId`. |
| Connectors | `config`, `attachedCount`, `attachments`, `enabled`. Each attachment has `id`, `startAttached`, `endAttached`, `visible` and `inView`. |
| Bells | `config`, `attached`, `sourceCar`, `routing`, `controlPropertyKey`, `controlEnabled`, `ringing`. Routing follows the coupled locomotive, including headlight direction. A null config does not mean a real tender bell is unsupported: default routing needs no carrier. |
| Aux tender | `config`; `equipped`, which says whether the definition declares an aux tender; the raw properties `enabled`, `start-below`, `rate` and `top-off`; and `state`, which is `none` on a car without an aux tender. Unset properties may be null even when the transfer script uses its defaults. The controls write `alex6511.bw.aux.*` properties. In 0.3.0 and 0.3.1 they begin with `alex6511.aux.`. |
| Driven Animation | `config`, loaded model `instances` with clip/input/output/playing state, and `enabled`. An unloaded model has no instances; its declaration remains readable. For input `reverser` on a steam locomotive, an instance's input is the value the cab reverser lever shows. |
| Horn/Whistle | `supported`, `available`, `crossingSignals`, `config`, `selected`, `playing`, `propertyKey`, `controlPropertyKey`. Selection and the instrument currently available can differ. `propertyKey` is `alex6511.bw.horn.selected`. In B&W 0.3.0 and 0.3.1 it is `alex6511.horn.selected`. Scripts should take the key from a successful response at `snapshot(car).value.propertyKey` so they work with either spelling. |
| Steam plant | `supported`; for a working plant, the [fields in the steam plant guide](/BellsAndWhistles-Docs/0.4.1/steam-plants/#snapshot-fields), such as `requestedSimple`, `valveTravel`, `boilerPa`, `volumePressurePa` and `engineForceLbf`. When `supported` is false, `error` gives the reason if there is one, and `waitingForHost` is true on a client that has not received the plant's state yet. |
| Valve gear | `available` and `sections`, from `BWAnimation.valveGear(car)`. See [valve gear sections](#valve-gear-sections). |

A successful read can contain `supported: false`. Check that flag before assuming a car has geared or firing support. Fuel rates use native load units per second; water rates use gallons per second. An unresolved slot index is `-1`.

`capabilities()` returns a **plain object**, without the `ok/value` wrapper: `apiVersion`, `packageVersion`, `worldLoaded`, `providerConflict`, `definitionMutation`, `localAudio`, `features`, `valveGearAvailable` and `valveGearError`. The current API version is 1; definition mutation is false. Read the installed package's version from `packageVersion` instead of writing it into your script.

`features` lists `steamPlant`, `geared`, `firing`, `fuelService`, `connectors`, `bells`, `auxTender`, `drivenAnimation` and `hornWhistle`. It also lists `valveGear` when `valveGearAvailable` is true. If valve gear could not start, `valveGearError` gives the reason.

### Valve gear sections

`BWAnimation.valveGear(car)` returns `available` and a `sections` list. The list has one entry for each enabled valve gear component on the car. It is empty when there is none.

| Field | Meaning |
| --- | --- |
| `component`, `engineSetIdentifier` | The component's ID and the engine section it drives. The main engine's identifier is empty. |
| `status` | `waiting-for-model`, `active`, `invalid` or `unavailable`. See [Check which animation is running](/BellsAndWhistles-Docs/0.4.1/valve-gear/#check-which-animation-is-running). |
| `reverse`, `neutral`, `forward` | The names of the three clips. |
| `phase`, `reverser` | The wheel phase, and the reverser value the cab lever shows, from -1 to 1. |
| `position`, `angle` | Where the section sits within its takes, and its angle in degrees from the Neutral take. `angle` is null without [throw settings](/BellsAndWhistles-Docs/0.4.1/valve-gear/#throw-settings). |
| `weights` | The share of each clip in the blend: `reverse`, `neutral` and `forward`. |
| `error` | The reason for `invalid` or `unavailable`; otherwise empty. |

`phase`, `reverser`, `position`, `angle` and `weights` are null while the section is not driven.

### Geared operating values

`operating` reports what B&W last calculated for a matched engine. These fourteen values have the same names, types and meanings in B&W 0.3.0, 0.3.1 and 0.4.1.

| Field | Type | Meaning |
| --- | --- | --- |
| `forceHookActive` | boolean | B&W has calculated this engine's tractive effort at least once. |
| `audioHookActive` | boolean | B&W has set this engine's chuff rate. With `EngineBased` chuff timing it turns false again while the engine's sound is suspended or unloaded. |
| `consumptionHookActive` | boolean | B&W has applied the profile's consumption tuning at least once. Only the host does this, and only with `EnableConsumptionTuning` on. |
| `lastSpeedMph` | number | Speed in mph at the latest update. Never negative. |
| `lastWheelState` | number | The game's wheel state after the latest physics step: 0 tracking, 1 slipping, 2 locked. |
| `lastRequestedTractiveEffortLbf` | number | The force the profile called for at the latest physics step, in pounds-force. Negative when the reverser is in reverse. |
| `smoothedTractiveEffortLbf` | number | That force after the profile's response settings. B&W hands this to the game. Its size never exceeds the request's. |
| `lastDeliveredTractiveEffortLbf` | number | The size of the force the game applied after its own adhesion and condition limits. Never negative. |
| `lastTeFactor` | number | The size of the requested force divided by the profile's effective starting tractive effort. 1 before the first step. |
| `lastEffortRatio` | number | The load measure used by consumption tuning, from 0 to 1.5. 0 until tuning runs. |
| `lastCoalDepletionMultiplier` | number | The factor consumption tuning last applied to the game's coal-equivalent fuel rate, from 0.05 to 6. 1 until tuning runs. |
| `lastWaterDepletionMultiplier` | number | The same for the game's water rate. |
| `smoothedChuffEngineSpeed` | number | The chuff rate B&W last gave the game's chuff sound, after the profile's smoothing. 0 when the engine is stopped. |
| `smoothedChuffThrottle` | number | The smoothed throttle behind chuff loudness, from 0 to 1. It is -1 until the first chuff update. |

An observer reports changes about four times a second. Treat these values as status, not as a physics feed.

**Changed in 0.4.1.** In B&W 0.3.0 and 0.3.1, `operating` also returns other members of B&W's internal state. They were never part of this guide, and B&W 0.4.1 returns only the fourteen values above. A script that reads only those values works with all three versions.

The members that B&W 0.4.1 no longer returns are:

- `profile`, a second copy of the profile. Read `config` instead.
- `candidate` and `matchReason`.
- `simulationDeltaTime` and `inSimulationTick`.
- `diagnosticPhysicsSteps`, `diagnosticForceQueries` and `diagnosticPredictionQueries`.
- `lastAdhesionLimitLbf`, `lastResponseUpdateTime`, `lastChuffPatternUpdateTime` and `chuffPatternBeatProgress`. These never changed.
- `lastConsumptionVerboseLogTime`, `lastRuntimeSummaryLogTime` and every member whose name begins with `logged`.

<span id="presentation-queries-in-the-development-build"></span>

## Bells and driven animations in a snapshot

For bells, `controlEnabled` reports the locomotive control and `ringing` reports the bell playing on the queried car. A tender that opts out stays silent even with that control on. Rear-only headlights on a directionally routed consist can therefore give different ringing values on the locomotive and tender.

For driven animations, `playing` becomes false while a time-driven clip holds its target or a speed-driven clip has zero playback speed. A Time mode part with input `reverser` on a steam locomotive is at its point in every frame, so its `playing` stays false. Time mode lands on targets between frame positions when moving in either direction.
