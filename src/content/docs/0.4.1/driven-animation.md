---
title: "Driven Animation"
editUrl: false
---

Driven Animation plays a clip as a car’s speed or a locomotive’s throttle, reverser, fuel use or water use changes. It updates every frame. Use it for a lubricator arm or a stoker screw.

| Should the pack load without Bells and Whistles (B&W)? | Choose this setup |
| --- | --- |
| No | Use `alex6511.DrivenAnimation` and list `alex6511/bells-and-whistles` under `dependencies.required` in `Info.json`. |
| Yes | Use the native `Script` form below. Start with it switched off and enable it from `Data.rl` when the feature is available. |

Without B&W the game cannot read the custom kind in `Definitions.json`. Even a disabled component of that kind prevents all definitions in the pack from loading.

[Keep the animation optional](#keep-the-animation-optional) shows the second setup step by step.

## What the model needs

The built-in **Script** form stores its settings under `parameters`. The custom kind stores the same settings directly on the component. Both use the same clip on your model.

Use the `Script` form with B&W 0.3.1 or later. B&W creates the component once the model’s animation map exists and recreates it when the model reloads. B&W 0.3.0 doesn't do this.

Call `BWAnimation.snapshot(car)` to read the active settings and loaded instances. Use `setEnabled(car, enabled)` to control what players see through the car’s normal property system.

- The clip must be in the **AnimationMap** of the model part the component is on, the same as for the game's PropertyAnimation and ToggleAnimation components.
- For continuous motion (Speed mode), set the clip to loop in Unity. Bells and Whistles only sets how fast the clip plays; a clip that doesn't loop stops at its last frame.

In the in-game editor of B&W 0.4.1, a Script component with Script Asset `alex6511/DrivenAnimation` shows the settings below as fields, the same as the component kind. See [Fields for the B&W Script Assets](/BellsAndWhistles-Docs/0.4.1/editor-authoring/#fields-for-the-bw-script-assets).

The **Animation** field lists the clips of the model. If the clip named in `Definitions.json` isn't one of them, the field shows `<None>`, or `Loading...` until the model's clips are loaded, but the file keeps the name you wrote until you choose an entry. Check that the name matches a clip in the model's AnimationMap.

A driven animation in the `Script` form that is off in `Definitions.json` still plays in the editor's preview when your pack has a `Data.rl`. A line above its **Enabled** box says so, and saving keeps it off. See [Optional parts in the editor's preview](/BellsAndWhistles-Docs/0.4.1/editor-authoring/#optional-parts-in-the-editors-preview).

## Keep the animation optional

Use this setup for a pack that should still load without B&W. A **marker** is a definition that tells your pack a feature is available.

1. Add this entry inside `definition.components` in `Definitions.json`. Replace `Lubricator` with your clip name.

```json
"lubricator": {
  "kind": "Script",
  "scriptAsset": "alex6511/DrivenAnimation",
  "enabled": false,
  "parameters": {
    "animation": { "clipName": "Lubricator" },
    "mode": "speed",
    "input": "speed",
    "keyframes": [
      { "input": 0, "output": 0 },
      { "input": 60, "output": 2 }
    ]
  }
}
```

2. Add the [load-order hint](/BellsAndWhistles-Docs/0.4.1/authors/#set-up-your-packs-infojson) to `Info.json` so B&W loads first when installed.
3. In `Scripts/Data.rl`, turn the component on when the marker `alex6511/driven-animation-api-v1` exists. Use your own locomotive’s identifier.

```text title="Scripts/Data.rl"
func modifyDefinitions(definitions) {
    if definitions._getDefinition("alex6511/driven-animation-api-v1") != null {
        definitions.merge("yourname/your-locomotive", {
            "definition": { "components": { "lubricator": { "enabled": true } } }
        })
    }
}
```

4. Choose the oldest B&W version you support. The marker above needs B&W 0.4.1, so on 0.3.1 the animation stays off. To support 0.3.1 as well, check `alex6511/aux-tender-api-v1` instead: 0.3.1 has only that marker, and 0.4.1 has it too. See [Make B&W parts optional](/BellsAndWhistles-Docs/0.4.1/authors/#make-bw-parts-optional).
5. Try the car in a running game. With B&W, this clip plays at normal speed at 30 mph. Without B&W, the car should load with the animation off.

Keep the script disabled in `Definitions.json`: only `Data.rl` turns it on. Importing `BWAuthoring` would make B&W a required dependency.

## Add a Driven Animation component

For a pack that requires B&W, you can also call `BWAuthoring.drivenAnimation(parameters)` in `Data.rl` to build a Script component.

In the editor, choose **Add Component → Driven Animation (pack needs B&W)**. B&W 0.3.1 calls the entry **Driven Animation**. In `Definitions.json`, add a component with `"kind": "alex6511.DrivenAnimation"`. A pack that uses this kind does not load without Bells and Whistles, even when the component is switched off. For a pack that must also load without it, use the Script form above, and see [Make B&W parts optional](/BellsAndWhistles-Docs/0.4.1/authors/#make-bw-parts-optional).

```json
"lubricator": {
  "kind": "alex6511.DrivenAnimation",
  "name": "Lubricator",
  "animation": { "clipName": "Lubricator" },
  "mode": "speed",
  "input": "speed",
  "keyframes": [
    { "input": 0, "output": 0 },
    { "input": 60, "output": 2 }
  ]
}
```

Here `"mode": "speed"` means that the output sets how fast the clip plays. `"input": "speed"` means that the car's speed in mph drives it.

This plays the lubricator clip at normal speed at 30 mph and twice as fast at 60 mph. It stands still when the car stands still.

Moving the reverser at the same speed leaves this example’s stroke unchanged. If a rod takes motion from the valve gear, its stroke may depend on both wheel angle and reverser position. The [valve gear guide](/BellsAndWhistles-Docs/0.4.1/valve-gear/#connect-a-lubricator-or-another-moving-link) shows how to record that motion in the valve gear’s three clips.

## Settings

| Setting | Default | Meaning |
| --- | --- | --- |
| `animation` | none | The clip to play, as `{ "clipName": "..." }`. |
| `mode` | `speed` | `speed` (0): the output is how fast the clip plays. `time` (1): the output is a point in the clip, in seconds, that the part moves to. |
| `input` | `speed` | What drives the animation. See the next table. |
| `source` | `self` | `self` (0) reads the car this component is on. `locomotive` (1) reads the locomotive this car belongs to: the car itself if it's a locomotive, otherwise the locomotive found through its coupled tenders. |
| `keyframes` | none | A list of `{ "input": ..., "output": ... }` pairs. |
| `extrapolate` | `false` | Below the first keyframe or above the last, `false` keeps that keyframe's output. `true` continues the slope of the end segment. |
| `mirrorNegative` | `false` | `true` reads a negative input as positive and negates the output, so reversing plays the same motion backwards. |
| `timeTolerance` | `0.01` | Time mode only: how close, in seconds, the clip must get to its target before it stops. B&W 0.4.1 doesn't use it for input `reverser` on a steam locomotive. |

`mode`, `input` and `source` can be written as names (`"fuelConsumption"`) or as numbers. The table above gives the numbers for `mode` and `source`, and the [Inputs](#inputs) table gives them for `input`. The editor saves all three as names.

### Inputs

| Input | Number | Value |
| --- | --- | --- |
| `speed` | 0 | Speed in mph. Never negative. |
| `velocity` | 1 | Speed in mph, positive when the car moves toward its F end and negative toward its R end. |
| `throttle` | 2 | Throttle from 0 to 1. On a steam engine this is the regulator; on a diesel, the notch divided by 8. |
| `reverser` | 3 | Reverser from -1 to 1. On a steam locomotive, B&W 0.4.1 reads the value the cab reverser lever shows, so a part moves with the lever and the valve gear. |
| `fuelConsumption` | 4 | The steam engine's coal-equivalent demand rate, or the diesel prime mover's fuel rate. This is not an oil/wood load debit. |
| `waterConsumption` | 5 | How fast a steam engine is using water. |

`throttle`, `reverser`, `fuelConsumption` and `waterConsumption` read 0 when the source car isn't a locomotive. For a part on a tender, set `source` to `locomotive`.

The component reads the engine's native consumption-rate values directly, before B&W's alternative-fuel conversion and fuel-consumption multiplier. Use the firing application programming interface (API) when you need oil/wood load units consumed per second; animation keyframes should be tuned for the input actually read.

Start with a keyframe at input 0, such as `{ "input": 0, "output": 0 }`. Then adjust the keyframes by eye in the game.

## How the output is worked out

1. Bells and Whistles reads the input.
2. It finds the two keyframes on either side of that input and draws a straight line between them. Keyframes are sorted by input, so their order in the list doesn't matter. If two keyframes share an input, the later one wins.
3. In Speed mode, the result is how fast the clip plays: `1` is normal speed, `2` is twice as fast, `0` is stopped, and a negative number plays it backwards.
4. In Time mode, the result is a point in the clip, in seconds. The part plays at normal speed, forwards or backwards, until it's within `timeTolerance` of that point, then stops. Points before the start or after the end of the clip are moved to the start or end.

On steam locomotives, `reverser` follows the lever you see in the cab. The lever takes about a quarter of a second to reach its new position.

- **Time mode** moves the part to the point for the lever’s current position on every frame, instead of playing the clip toward it. You can’t use this mode to slow the part below the lever’s speed.
- **Speed mode** adjusts playback speed smoothly as the lever moves.

This is new in B&W 0.4.1. In 0.3.1 and earlier, `reverser` jumps to the new setting at once, and a Time mode part plays toward it at normal speed. The diesel reverser and all other inputs work the same in both versions.

## Performance and multiplayer

The driver reads inputs and adjusts playback while the car is visible. It reads existing game state and introduces no separate animation-state network messages.

## Examples

A stoker on a tender, driven by the locomotive's coal use:

```json
"stoker": {
  "kind": "alex6511.DrivenAnimation",
  "name": "Stoker",
  "animation": { "clipName": "Stoker" },
  "mode": "speed",
  "input": "fuelConsumption",
  "source": "locomotive",
  "keyframes": [
    { "input": 0, "output": 0 },
    { "input": 1, "output": 1 }
  ],
  "extrapolate": true
}
```

A cab indicator that follows the reverser. Its clip is 2 seconds long: the start shows full reverse, the middle shows mid gear and the end shows full forward. On a steam locomotive, the indicator moves with the cab lever, so a full change takes about a quarter of a second.

```json
"cutoff-indicator": {
  "kind": "alex6511.DrivenAnimation",
  "name": "Cutoff Indicator",
  "animation": { "clipName": "CutoffIndicator" },
  "mode": "time",
  "input": "reverser",
  "keyframes": [
    { "input": -1, "output": 0 },
    { "input": 1, "output": 2 }
  ]
}
```

## Converting from Better Rolling Stock

Driven Animation does the same job as Better Rolling Stock's `CustomAnimationControllerComponent`, with the same inputs, keyframes and modes. Its numbers for `input` and the mode are the same, so they carry over unchanged. To convert an entry:

| Better Rolling Stock | Driven Animation |
| --- | --- |
| `"kind": "CustomAnimationControllerComponent"` | `"kind": "alex6511.DrivenAnimation"` |
| `animation` | `animation`, unchanged |
| `animationType` (0 speed, 1 time) | `mode` |
| `input` (0 to 5) | `input`, unchanged |
| `keyframes` | `keyframes`, unchanged |
| `continueKeyframes` | `extrapolate` |
| `invertSpeed` | `mirrorNegative` |
| `timeThreshold` | `timeTolerance` |
| | `source`: leave it out to read the car itself, as Better Rolling Stock does |

Before:

```json
{
  "kind": "CustomAnimationControllerComponent",
  "name": "Lubricator",
  "animation": { "clipName": "Lubricator" },
  "animationType": 0,
  "input": 0,
  "keyframes": [ { "input": 0, "output": 0 }, { "input": 60, "output": 2 } ],
  "continueKeyframes": false,
  "invertSpeed": true,
  "timeThreshold": 0.01
}
```

After:

```json
{
  "kind": "alex6511.DrivenAnimation",
  "name": "Lubricator",
  "animation": { "clipName": "Lubricator" },
  "mode": 0,
  "input": 0,
  "keyframes": [ { "input": 0, "output": 0 }, { "input": 60, "output": 2 } ],
  "extrapolate": false,
  "mirrorNegative": true,
  "timeTolerance": 0.01
}
```

Then add `alex6511/bells-and-whistles` to `dependencies.required` in `Info.json`. Remove `legotrainman/better-rolling-stock` only if nothing else in the pack uses it, such as `CustomTruckComponent` or `CouplerMoverCompnent`. `CouplerMoverCompnent` is spelled this way in Better Rolling Stock.

A few things work differently:

- `throttle` and `reverser` on a car that isn't a locomotive read 0 instead of failing.
- In Time mode, targets outside the clip are moved to its start or end, so the clip never keeps running past them.
- A Time mode part driven by a steam locomotive's `reverser` follows the cab lever instead of playing at normal speed. See [How the output is worked out](#how-the-output-is-worked-out).
- `source: "locomotive"` is new. It lets a part on a tender follow the locomotive's throttle, reverser, fuel or water use.
