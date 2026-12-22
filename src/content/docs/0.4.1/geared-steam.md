---
title: Geared Steam
editUrl: false
---

Geared Steam lets authors set how a steam locomotive pulls, responds to the controls and sounds. Bells and Whistles (B&W) has had it since **0.3.0**.

| You want to change | Where to start |
| --- | --- |
| Pulling force, response or top speed | [Configure the locomotive profile](#profile-settings) |
| Chuff timing or gear sound | [Compare the coal example](https://github.com/Alex6511/BellsAndWhistles-Docs/0.4.1/blob/77a6ee3f513be2a9ded2600bce2254b4004b28a5/public/feature-examples/Definitions.json#L4-L33) with the [custom audio example](https://github.com/Alex6511/BellsAndWhistles-Docs/0.4.1/blob/77a6ee3f513be2a9ded2600bce2254b4004b28a5/public/feature-examples/Definitions.json#L248-L280) |
| How loud the gears sound for you | [Change the gear volume](#change-the-gear-volume) |

This changes locomotive behavior. Require `alex6511/bells-and-whistles >=0.3.0` in your pack. B&W 0.4.1 itself needs Railroader 0.6.3 or later. See [migration](/BellsAndWhistles-Docs/0.4.1/migration/) before replacing a standalone Geared Steam provider.

## Change the gear volume

1. Open **Customize** on a locomotive that uses Geared Steam.
2. Under **Geared Steam**, move **Gear noise volume**. The sound changes as you move the slider. **0%** mutes the gears.
3. To return to the original level, click **Reset to 100%**.

B&W saves the setting for this locomotive on your computer. Other players keep their own settings.

If the slider is missing, check that the locomotive uses a geared profile and that gear noise is enabled. If you hear chuffs but no gears, check the volume and whether the pack includes [a gear recording](#supply-mechanical-audio).

## Declare a geared locomotive

Add one enabled `Script` component to the locomotive's `definition.components`:

```json
"geared-steam": {
  "kind": "Script",
  "scriptAsset": "alex6511/GearedSteam",
  "parameters": {
    "assetPack": "example/geared-engine",
    "profile": {
      "schemaVersion": "1.1",
      "identity": {
        "definitionId": "example/shay",
        "type": "Shay",
        "displayName": "Example Shay"
      },
      "historical": {
        "publishedStartingTractiveEffortLbf": 25000,
        "numberOfCylinders": 3,
        "maximumBoilerPressurePsi": 180,
        "maximumSpeedMph": 15
      },
      "chuffTiming": {
        "mode": "EngineBased",
        "gearRatioToWheels": 2.6,
        "beatsPerEngineRevolution": 3
      }
    }
  }
}
```

The numbers are an authoring example, not a historical specification. Replace them with values appropriate to your locomotive. The profile is fixed by the definition; there is no runtime application programming interface (API) for swapping its type or rewriting its tuning.

`profile` is required. A supplied `identity.definitionId` must match the locomotive receiving the component; when omitted, the carrier reader fills in that definition’s identifier (ID). Types are `Shay`, `Heisler`, `Climax` and `OtherGeared`. Do not add several GearedSteam carriers to one definition.

Don't combine Geared Steam with a [steam plant](/BellsAndWhistles-Docs/0.4.1/steam-plants/) on one locomotive. The steam plant leaves alone any locomotive that has a GearedSteam component, even one that is switched off.

The carrier's two parameter names, `profile` and `assetPack`, are matched exactly: `assetPack`, not `AssetPack`. A name in the wrong case is not read. B&W 0.4.1 logs a warning that gives the name and the spelling that is read. B&W 0.3.0 and 0.3.1 skip it without a warning.

## Profile settings

The nested profile accepts schema `1.0` and `1.1`. Use `1.1` for new declarations with the native audio asset field.

| Section | Active settings and units |
| --- | --- |
| `historical` | Starting tractive effort in pounds-force, cylinder count, boiler pressure in psi and maximum speed in mph. Supply locomotive-specific values. |
| `tractiveEffort` | `effectiveUsageFactor` (default 0.82), `lowSpeedPullBias` (1), `speedCurveHalfVelocityMph` (4), `speedCurveExponent` (3.25), or `tractiveEffortCurve` points with `speedMph` and `effortFactor`. |
| `response` | `powerRampUpRate` (0.7), `powerRampDownRate` (0.9), `torqueResponseSpeed` (0.8), `loadResponseLag` (0.5) and `minimumOperationalSpeedMph` (0.25). These tune the response, rather than directly setting cab controls. |
| `mechanical` | `mechanicalEfficiency` (1) and `gearLossFactor` (0) affect delivered effort. |
| `chuffTiming` | `mode` is `Stock` by default or `EngineBased`. Engine-based timing uses `gearRatioToWheels` (2.6), `beatsPerEngineRevolution` (3), optional positive `beatSpacingPattern` values, `phaseOffset` (0), `minimumChuffSpeedMph` (0.15) and `maxChuffsPerSecond` (18). |
| `audio` | Chuff and mechanical-loop settings described below. |
| `consumption` | Optional coal-equivalent and water tuning. Its runtime switch, `EnableConsumptionTuning`, defaults to **false**. Supplying this section alone does not turn it on. |

Consumption fields include `coalConsumptionMultiplier` and `waterConsumptionMultiplier` (both 1), `lowSpeedSteamDemandBias` and `highEffortConsumptionBias` (both 0), `idleCoalBurnPerHour` and `idleWaterUseGallonsPerHour` (both 0), and `consumptionUsesPublishedTEReference` (true). Fuel-type conversion is a separate [Alternative Firing](/BellsAndWhistles-Docs/0.4.1/alternative-firing/) declaration.

Values are normalized to the implementation's allowed ranges before the profile is used. For example, historical maximum speed is clamped to 4–40 mph and cylinder count to 1–8. An explicit tractive-effort curve needs at least two points with strictly ascending, distinct speeds.

B&W 0.4.1 logs a warning for each setting that it doesn't use as written, so check the log after editing. The profile still loads, with the same values as in 0.3.1. Each warning names the profile's source, the setting, and the value used. Bells and Whistles warns about:

- A number outside its allowed range. The warning gives the range.
- A `chuffTiming.mode` other than `Stock` or `EngineBased`. Stock is used.
- An `audio.gearRolloffMode` other than `Linear` or `Logarithmic`. Logarithmic is used.
- An `audio.gearMaxPitch` that isn't more than 0.01 above `audio.gearMinPitch`. The minimum plus 0.05 is used.

A value that isn't a number makes the whole profile unusable. The log names that setting.

### Retained fields that do not change behavior

These fields remain readable for profile compatibility but are **inactive**:

- `adhesion.*`: the game's native adhesion and wheel-slip behavior remains authoritative.
- `audio.exhaustIntensity` and `audio.exhaustSharpness`.
- `mechanical.rollingResistanceFactor` and `mechanical.gradePerformanceBias`.

The [Relay API](/BellsAndWhistles-Docs/0.4.1/relay-api/) exposes this list as `inertSettings`.

## Supply mechanical audio

B&W does not bundle the original Geared Steam gear-noise recording. To add a mechanical loop, supply an AudioClip in your own native asset pack and add:

```json
"audio": {
  "asset": "./gear-loop",
  "gearNoiseFactor": 1,
  "gearOutputGain": 1,
  "gearMinPitch": 0.55,
  "gearMaxPitch": 1.55
}
```

This is the `audio` section inside `profile`.

- `./gear-loop` is relative to the pack named by the carrier's `assetPack`. Use your actual pack identifier, especially when your `Data.rl` modifies another pack's locomotive.
- If `assetPack` is omitted, ownership is inferred from the locomotive definition.
- A qualified reference such as `example/gear-loop` must resolve to exactly one provider among that owner and its **required** dependencies.
- Use native asset identifiers. Filesystem paths, web addresses (URLs) and traversal paths are not supported.
- Omitted, missing or invalid audio disables the mechanical loop; it does not remove the geared profile or the chuff feature.

Additional audio defaults are `chuffRateMultiplier: 1`, `chuffSmoothness: 1`, `chuffVolumeMultiplier: 1`, `gearResponsiveness: 1`, `gearFullVolumeSpeedFraction: 0.85`, `gearMatchStockChuffAudio: true`, `gearSpatialBlend: 1`, `gearMinDistance: 12`, `gearMaxDistance: 220`, `gearDopplerLevel: 0.2` and `gearRolloffMode: "Linear"`. Distances are metres; pitch, gain and volume values are multipliers. Rolloff also accepts `Logarithmic`.

The slider covers **0% to 300%**. Relay scripts use a value from **0 to 3**, with **1** for normal volume. The multiplayer save doesn’t store this preference.

B&W stores the setting in `ModSettings\bells-and-whistles-geared.json` under your selected Railroader home. The usual home is `Documents\Railroader`. If neither this file nor its backup exists, B&W imports compatible settings from `geared-steam.json` in the same `ModSettings` folder. It leaves the old file intact. B&W 0.3.0 always uses the normal Documents path.

## Existing profiles

Enabled native packs can still supply `*.gearedsteam.json` sidecars, including the older flat format. A sidecar discovered in a content pack must describe a definition owned by that pack. A native GearedSteam declaration takes precedence over a legacy profile. An invalid explicit declaration is diagnosed rather than silently replaced by a legacy profile.

Use [BWAuthoring](/BellsAndWhistles-Docs/0.4.1/relay-api/#definition-time-helpers) to generate declarations in `Data.rl`, and [BWGeared](/BellsAndWhistles-Docs/0.4.1/relay-api/#runtime-modules) to read state or change local volume.

<span id="local-settings-recovery-in-the-development-build"></span>

## If the settings file is damaged

When B&W 0.4.1 can't read `bells-and-whistles-geared.json`, it uses the last backup, `bells-and-whistles-geared.json.bak`, in the same folder. If it can't read the backup either, the session starts with defaults. Loading or closing that session leaves both files as they are. When you next change a setting, B&W keeps the damaged file under a name that contains `.damaged-` and writes a new one.
