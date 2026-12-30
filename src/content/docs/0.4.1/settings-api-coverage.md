---
title: Settings and API coverage
editUrl: false
---


Use the Bells and Whistles (B&W) application programming interface (API) to see which settings a script can read or change.

| Where | What happens |
| --- | --- |
| Content pack | Set the built-in `Script` parameters in the editor or edit `Definitions.json`. The editor skips `Data.rl`. Use `BWAuthoring` in that file for changes that run when the game loads the pack. |
| Definition load | The game reads those settings. They remain read-only during play. |
| Running game | Use the feature’s `snapshot` to read the values in effect. The host controls simulation and inventory changes. The game checks permissions for car controls. |
| Model load and unload | Visual effects follow the model’s lifetime. |

API version 1 runs in Relay, Railroader’s scripting language. A pack that uses it needs `alex6511/bells-and-whistles` version 0.3.0 or later. The steam plant and valve gear rows need 0.4.1 or later, which runs on Railroader 0.6.3 or later. Your pack needs no separate dynamic-link library (DLL).

## Runtime settings

A **snapshot** is a reading of a feature’s current state. In the table, `BWGeared.snapshot(car).value.localVolume` means you call `snapshot(car)`, check `ok` and read `result["value"]["localVolume"]` from the successful result. Check `supported` first if the result includes it. The [Relay guide](/BellsAndWhistles-Docs/0.4.1/relay-api/#results-and-observers) shows how to handle errors.

| Setting | Units/default | Read / control | Persistence and authority |
| --- | --- | --- | --- |
| Gear volume per car | 0–3, default 1 ([100% in Customize](/BellsAndWhistles-Docs/0.4.1/geared-steam/#change-the-gear-volume)) | `BWGeared.snapshot(car).value.localVolume` / `setLocalVolume` | Local settings file; never replicated. |
| Geared profile and operating state | See tables below and the [operating values](/BellsAndWhistles-Docs/0.4.1/relay-api/#geared-operating-values) | `BWGeared.snapshot(car).value.config`, `operating`, `audioStatus` and `inertSettings` are also in `value` | Pack definition; runtime profile switching is unsupported. |
| Alternative firing type, slots, fuel car, quantities, rates, diagnostic | Oil gallons, wood native units, water gallons; rates per simulated second | `BWFiring.snapshot` | Type fixed at load; native save quantities; host debits. |
| Outlet enabled | Boolean / true | `BWFuelService.snapshot(outletId).value.enabled` / `setEnabled` | Native industry properties; host writes. |
| Outlet requested car | Car identifier (ID) / empty (automatic nearest eligible target) | `snapshot(outletId).value.requestedCar` / `start`, `stop` | Native industry properties; host writes. |
| Source stock | Native load units / existing inventory | `listStorages`, `getStorage` | Native industry storage; never initialized by B&W. |
| Eligibility and service state | Named reasons/state | `eligibility`, `snapshot`, `list` | Read-only; host state replicated through industry properties. |
| Connector presentation | Boolean / true | `BWConnectors.snapshot` / `setEnabled` | Native car property; permission-aware. |
| Bell control | Boolean / native control default | `BWBells.snapshot` / `setLocomotiveBell` | Native locomotive control; native permissions. Tender routing reads that locomotive. |
| Auxiliary transfer enabled | Boolean / true | `BWAuxTender.snapshot` / `setEnabled` | Native car properties; host transfers while models are unloaded too. |
| Auxiliary start threshold | Capacity fraction / 0.95 | `snapshot` / `setOptions` | Native car property; valid range 0–1. |
| Auxiliary rate | Water gallons per simulated minute / 1000 | `snapshot` / `setOptions` | Native car property; greater than zero, at most 100000. |
| Auxiliary top-off | Boolean / false | `snapshot` / `setOptions` | Native request property; cleared when completed. |
| Driven animation enabled | Boolean / true | `BWAnimation.snapshot` / `setEnabled` | Native car property; presentation only. |
| Horn/whistle selection | `horn` or `whistle` / pack default, then engine type | `BWHornWhistle.snapshot` / `select` | Native car property; permission-aware. |
| Horn/whistle control | Fraction 0–1 / native control default | `snapshot` / `setControl` | Native control; permission-aware. |
| Steam plant simpling request | Boolean / the default of the pack's own property | `BWSteamPlant.snapshot(car).value.requestedSimple` / `setSimple` | The pack's own car property; permission-aware. |
| Steam plant firing, feedwater, cylinder cocks and auxiliaries | A level 0–1, `"auto"` (**Assisted**) or `"cab"` (**Cab**) / Assisted | The car properties `alex6511.bw.steam.firing`, `feed`, `cocks` and `aux`; see [their values](/BellsAndWhistles-Docs/0.4.1/steam-plants/#car-property-keys). `BWSteamPlant` has no function for them. | Native car properties; permission-aware. The host runs the plant. |
| Steam plant state | Pressures in absolute pascals, forces in pounds-force; see the [snapshot fields](/BellsAndWhistles-Docs/0.4.1/steam-plants/#snapshot-fields) | `BWSteamPlant.snapshot(car).value` | Read-only; the host simulates it, saves it with the car and sends it to other players. |
| Valve gear state | Clip names, wheel phase, reverser −1 to 1, clip weights; see [valve gear sections](/BellsAndWhistles-Docs/0.4.1/relay-api/#valve-gear-sections) | `BWAnimation.valveGear(car).value.sections` | Read-only; presentation only. |

Every runtime module exports `capabilities`, `snapshot` and disposable `observe` (fuel service also exposes source queries). Observers send changed snapshots at most four times per unscaled second; they are not a physics telemetry channel. Dispose them when finished. World unload and owning ScriptInstance disposal remove subscriptions. Invalid/unavailable/host-only calls return explicit failures; native property permission failures can throw.

## Geared definition settings

Read these through `BWGeared.snapshot(car).value.config`. All are pack-owned and fixed at definition load. Author with `BWAuthoring.geared` or the `GearedSteam` carrier. Schema 1.0 and legacy flat readers remain; use schema 1.1 for author-supplied audio. The values below are defaults before validation/normalization, not recommended historical specifications.

| Setting | Units | Default |
| --- | --- | --- |
| `schemaVersion` | Schema string | `1.0`; authoring helper emits `1.1` |
| `assetPack` | Declaring pack ID | Definition's owning pack |
| `identity.definitionId` | Qualified definition ID | Filled from the declaration's definition |
| `identity.modelIdentifier`, `identity.displayName` | Strings | Empty |
| `identity.type` | Enum name | `Shay` |
| `historical.publishedStartingTractiveEffortLbf` | Pounds-force | 25830 |
| `historical.numberOfCylinders` | Count | 3 |
| `historical.maximumBoilerPressurePsi` | psi | 0 (unspecified) |
| `historical.maximumSpeedMph` | mph | 11 |
| `tractiveEffort.effectiveUsageFactor` | Ratio | 0.82 |
| `tractiveEffort.lowSpeedPullBias` | Ratio | 1 |
| `tractiveEffort.speedCurveHalfVelocityMph` | mph | 4 |
| `tractiveEffort.speedCurveExponent` | Exponent | 3.25 |
| `tractiveEffort.tractiveEffortCurve` | `speedMph`, `effortFactor` pairs | Empty; uses calculated curve |
| `response.powerRampUpRate`, `powerRampDownRate` | Response rates | 0.7, 0.9 |
| `response.torqueResponseSpeed`, `loadResponseLag` | Response tuning factors | 0.8, 0.5 |
| `response.minimumOperationalSpeedMph` | mph | 0.25 |
| `mechanical.mechanicalEfficiency`, `gearLossFactor` | Ratios | 1, 0 |
| `chuffTiming.mode` | `Stock` / `EngineBased` | `Stock` |
| `chuffTiming.gearRatioToWheels`, `beatsPerEngineRevolution` | Ratio / count | 2.6, 3 |
| `chuffTiming.beatSpacingPattern` | Positive relative spacings | Empty |
| `chuffTiming.phaseOffset` | Beat phase | 0 |
| `chuffTiming.minimumChuffSpeedMph` | mph | 0.15 |
| `chuffTiming.maxChuffsPerSecond` | Hz | 18 |
| `audio.asset` | Native asset identifier | Empty: silent mechanical loop |
| `audio.chuffRateMultiplier`, `chuffSmoothness`, `chuffVolumeMultiplier` | Multipliers | 1 each |
| `audio.gearNoiseFactor`, `gearOutputGain`, `gearResponsiveness` | Multipliers | 1 each |
| `audio.gearMinPitch`, `gearMaxPitch` | Pitch multipliers | 0.55, 1.55 |
| `audio.gearFullVolumeSpeedFraction` | Maximum-speed fraction | 0.85 |
| `audio.gearMatchStockChuffAudio` | Boolean | true |
| `audio.gearSpatialBlend` | Fraction | 1 |
| `audio.gearMinDistance`, `gearMaxDistance` | Metres | 12, 220 |
| `audio.gearDopplerLevel` | Multiplier | 0.2 |
| `audio.gearRolloffMode` | `Linear` / `Logarithmic` | `Linear` |
| `consumption.coalConsumptionMultiplier`, `waterConsumptionMultiplier` | Ratios | 1 each |
| `consumption.lowSpeedSteamDemandBias`, `highEffortConsumptionBias` | Bias factors | 0 each |
| `consumption.idleCoalBurnPerHour` | Coal-equivalent pounds/hour | 0 |
| `consumption.idleWaterUseGallonsPerHour` | Gallons/hour | 0 |
| `consumption.consumptionUsesPublishedTEReference` | Boolean | true |
| `meta.author`, `meta.notes` | Strings | Empty |

Accepted but inactive legacy tuning remains visible in `inertSettings`: all `adhesion` fields (`adhesionMultiplier` 1.15, `slipToleranceMultiplier` 1.2, `slipSeverityMultiplier` 0.85, `slipOnsetCurveExponent` 1.5, `stallResistance` 0.2); `mechanical.rollingResistanceFactor` 1 and `gradePerformanceBias` 0; `audio.exhaustIntensity` and `exhaustSharpness` 1. Native adhesion remains authoritative. These fields do not acquire new behavior through migration.

Read the local geared settings through `BWGeared.snapshot(car).value.settings`. To change a startup setting, edit the settings file and reload. Relay can read these settings but cannot change them.

| Default | Startup settings |
| --- | --- |
| True | `Enabled`, `EnableCustomChuffAudio`, `EnableGearNoise`, `NormalizeAudioToStock`, `EnableControlDiagnostics`, `EnableChuffFaultContainment` |
| False | `VerboseLogging`, `EnableWheelAnimatorPatch`, `EnableConsumptionTuning`, `EnableDebugOverlay`, `EnableRuntimeSummaryLogs`, `EnableAudioOutputDiagnostics`, `EnableChuffBoundaryRecording` |

`AudioDiagnosticSettingsRevision` tracks migration. `setLocalVolume` changes the local per-car map, `GearNoiseVolumeByCar`. Turning off geared consumption tuning leaves fuel conversion and the game’s consumption multipliers in effect.

In B&W 0.4.1 and later, `EnableChuffFaultContainment` guards every running chuff source, stock or geared, from the first time its filter runs. It mutes a source whose output is invalid or extremely loud, and passes ordinary sound unchanged. It does not wait for the source to be found near the listener, and it works with `EnableDebugOverlay` and `EnableAudioOutputDiagnostics` on or off.

## Other definition settings

| Carrier | Settings, units and defaults | Query / authoring |
| --- | --- | --- |
| AlternativeFiring | `fuel` required (`wood` / `bunker-c`); `fuelCarDefinition` empty/unrestricted; `fuelPerCoalPound` 1.8 wood pounds or 0.043 oil gallons per coal-equivalent pound | `BWFiring.snapshot(car).value.config`; `BWAuthoring.firing`, or `component` for custom conversion |
| FuelStorage | Namespaced `id`, `fuel`, `industry` required; `infinite` false. Oil/wood load identities are fixed. | `BWFuelService.getStorage(storageId).value`; `BWAuthoring.storage` |
| FuelOutlet | `id`, `storage` required; `rate` 60 native units/second; `radius` 3 metres; `maxSpeedMph` 0.5; `position` [0,0,0] local metres; `enabled` and `requireOwned` true | `BWFuelService.snapshot(outletId).value.config`; `BWAuthoring.outlet` |
| FlexibleConnector | Endpoints/rotations, preset, length, radius, slack, segments, sides, stiffness, damping, gravity, bend limit, solver iterations, color, material, curve and smoothing. Check [which values the preset supplies](/BellsAndWhistles-Docs/0.4.1/flexible-connectors/#leave-a-parameter-to-the-preset) and the [valid ranges](/BellsAndWhistles-Docs/0.4.1/flexible-connectors/#ranges). | `BWConnectors.snapshot(car).value.config`; `BWAuthoring.connector` |
| TenderBell | `routing` mirror; optional headlightDirection; `enabled` true | `BWBells.snapshot(car).value.config`; `BWAuthoring.bell` |
| AuxTender | `load` defaults to `rr/water`; enablement, threshold and rate are native car properties, not Script parameters. Existing optional marker discovery remains supported. | `BWAuxTender.snapshot`; `BWAuthoring.auxTender` |
| DrivenAnimation | `animation.clipName` required; `mode` speed; `input` speed (mph); `source` self; `keyframes` empty; `extrapolate` and `mirrorNegative` false; `timeTolerance` 0.01 seconds. Time outputs are clip seconds; speed outputs are playback multipliers. | `BWAnimation.snapshot`; `BWAuthoring.drivenAnimation` |
| HornSelector | `default` horn/whistle; omission uses engine type. Disabled carriers can still provide this default. | `BWHornWhistle.snapshot(car).value.config`; `BWAuthoring.hornSelector` |
| ValveGear (0.4.1) | `schemaVersion` 1 and `engineSetIdentifier` required, empty for the main engine; `forward`, `neutral` and `reverse` required, three different clip names; optional throw settings in degrees: `takeThrow` 0.1–90, `neutralOffset` 0, `throwLimit` as far as the takes allow. See [Throw settings](/BellsAndWhistles-Docs/0.4.1/valve-gear/#throw-settings). | `BWAnimation.valveGear`; `BWAuthoring.valveGear`, which returns the carrier switched off |
| SteamPlant (0.4.1) | `profile` required, with `schemaVersion` 1 and a `revision`. See [Steam plants](/BellsAndWhistles-Docs/0.4.1/steam-plants/). | `BWSteamPlant.snapshot(car).value` gives `revision`, `simplingKey` and `simpleWhen`; `BWAuthoring.steamPlant` |

Author facility models, geometry, source industries and inventory separately. Coal towers do not supply alternative fuel. Shared storage is debited once, finite supply is the default, and incompatible nonempty saved loads are never relabeled.

<span id="native-fuel-supply-unreleased-follow-up"></span>

## Native fuel supply (0.3.1)

| Setting | Units / default | Mutability, persistence and authority | Relay surface |
| --- | --- | --- | --- |
| Bunker-C purchase price | $0.27/native gallon; native handling currently $30/car | Definition-time load price; native host purchasing debits company funds. B&W has no runtime price setter. | Native Buy destination; map setup through `BWAuthoring.addBunkerCInterchanges(map)` |
| Receiver `maxStorage` / `carUnloadRate` | Required positive commodity capacity / units per game day | Map-time settings; native host unloading writes persistent industry stock. | `BWAuthoring.fuelReceiver(fuel, trackSpans, capacity, unloadPerDay)`; stock via `BWFuelService.getStorage` |
| Receiver load and freight filter | Oil `toolshed/bunker-c`, `TM`; wood `rr/pulpwood`, `FP,GB` | Fixed native commodity identities; preserves existing supply providers. | `fuelReceiver`; facility `snapshot` / `getStorage` |
| Receiver storage behavior | Shared storage; consumption 0; ordering and order-away false | Native persistent stock; no automatic replenishment. Scoped B&W accounting requires the explicitly authored facility. | `fuelReceiver`; servicing and observations through `BWFuelService` |

These map settings are distinct from the outlet settings above. The [loader examples](/BellsAndWhistles-Docs/0.4.1/feature-examples/) cover both sides of the supply chain.
