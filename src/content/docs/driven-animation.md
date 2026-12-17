---
title: "Driven Animation"
---

A **Driven Animation** component plays an animation clip. A car's speed or a locomotive's throttle, reverser, fuel use or water use drives the clip. It updates every frame, so the motion is smooth.

Use it for parts that move with the locomotive, such as a mechanical lubricator's ratchet arm or a stoker's screw.

The component is built into Bells and Whistles; its kind is `alex6511.DrivenAnimation`.

Without Bells and Whistles, the game can't read a `Definitions.json` that uses this kind, even when the component is switched off. So none of that pack's definitions load. List `alex6511/bells-and-whistles` under `dependencies.required` in your `Info.json`. For a pack that must also load without Bells and Whistles, use the `Script` form described below, switched off, and switch it on from the pack's `Data.rl`. See [Make B&W parts optional](/BellsAndWhistles-Docs/authors/#make-bw-parts-optional). **Unreleased:** in development builds after 0.3.1, check `alex6511/driven-animation-api-v1` there. It exists only while driven animation has loaded.

## What the model needs

The standard Script authoring surface is also available: use `"kind": "Script"`, `"scriptAsset": "alex6511/DrivenAnimation"` and place the settings below in `parameters`. `BWAuthoring.drivenAnimation(parameters)` constructs that declaration in `Data.rl`. Both surfaces use the same model builder. The [0.3.1 lifetime fix](/BellsAndWhistles-Docs/runtime-validation/) creates the Script carrier when the model's animation map exists and rebuilds it after model reload; this corrected Script behavior is not in the published 0.3.0 DLL. `BWAnimation.snapshot(car)` reads effective declarations and loaded instances; `setEnabled(car, enabled)` controls presentation through a normal car property.

- The clip must be in the **AnimationMap** of the model part the component is on, the same as for the game's PropertyAnimation and ToggleAnimation components.
- For continuous motion (Speed mode), set the clip to loop in Unity. Bells and Whistles only sets how fast the clip plays; a clip that doesn't loop stops at its last frame.

**Unreleased.** In the in-game editor of development builds after 0.3.1, a Script component with Script Asset `alex6511/DrivenAnimation` shows the settings below as fields, the same as the component kind. See [Fields for the B&W Script Assets](/BellsAndWhistles-Docs/editor-authoring/#fields-for-the-bw-script-assets).

The **Animation** field lists the clips of the model. If the clip named in `Definitions.json` isn't one of them, the field shows `<None>`, or `Loading...` until the model's clips are loaded, but the file keeps the name you wrote until you choose an entry. Check that the name matches a clip in the model's AnimationMap.

A driven animation that is off in `Definitions.json` is built in the editor's preview when your pack has a `Data.rl`, and it follows its input there. A line above its **Enabled** box says so, and saving keeps it off.

## Add a Driven Animation component

In the editor, choose **Add Component → Driven Animation**. In development builds after 0.3.1, the entry is called **Driven Animation (pack needs B&W)**. In `Definitions.json`, add a component with `"kind": "alex6511.DrivenAnimation"`. A pack that uses this kind does not load without Bells and Whistles, even when the component is switched off. For a pack that must also load without it, use the Script form above, and see [Make B&W parts optional](/BellsAndWhistles-Docs/authors/#make-bw-parts-optional).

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

Moving the reverser at the same speed leaves this example’s stroke unchanged. If a rod takes motion from the valve gear, its stroke may depend on both wheel angle and reverser position. The [development valve gear guide](/BellsAndWhistles-Docs/future-plans/valve-gear/#connect-a-lubricator-or-another-moving-link) shows how to record that motion for the proposed three-clip feature.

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
| `timeTolerance` | `0.01` | Time mode only: how close, in seconds, the clip must get to its target before it stops. Unreleased: not used for input `reverser` on a steam locomotive. |

`mode`, `input` and `source` can be written as names (`"fuelConsumption"`) or as numbers. The table above gives the numbers for `mode` and `source`, and the [Inputs](#inputs) table gives them for `input`. The editor saves all three as names.

### Inputs

| Input | Number | Value |
| --- | --- | --- |
| `speed` | 0 | Speed in mph. Never negative. |
| `velocity` | 1 | Speed in mph, positive when the car moves toward its F end and negative toward its R end. |
| `throttle` | 2 | Throttle from 0 to 1. On a steam engine this is the regulator; on a diesel, the notch divided by 8. |
| `reverser` | 3 | Reverser from -1 to 1. Unreleased: on a steam locomotive, this is the value the cab reverser lever shows, so a part moves with the lever and the valve gear. |
| `fuelConsumption` | 4 | The steam engine's coal-equivalent demand rate, or the diesel prime mover's fuel rate. This is not an oil/wood load debit. |
| `waterConsumption` | 5 | How fast a steam engine is using water. |

`throttle`, `reverser`, `fuelConsumption` and `waterConsumption` read 0 when the source car isn't a locomotive. For a part on a tender, set `source` to `locomotive`.

The component reads the engine's native consumption-rate values directly, before B&W's alternative-fuel conversion and fuel-consumption multiplier. Use the firing API when you need oil/wood load units consumed per second; animation keyframes should be tuned for the input actually read.

Start with a keyframe at input 0, such as `{ "input": 0, "output": 0 }`. Then adjust the keyframes by eye in the game.

## How the output is worked out

1. Bells and Whistles reads the input.
2. It finds the two keyframes on either side of that input and draws a straight line between them. Keyframes are sorted by input, so their order in the list doesn't matter. If two keyframes share an input, the later one wins.
3. In Speed mode, the result is how fast the clip plays: `1` is normal speed, `2` is twice as fast, `0` is stopped, and a negative number plays it backwards.
4. In Time mode, the result is a point in the clip, in seconds. The part plays at normal speed, forwards or backwards, until it's within `timeTolerance` of that point, then stops. Points before the start or after the end of the clip are moved to the start or end.

**Unreleased.** In development builds after 0.3.1, a steam locomotive's `reverser` input is the value the cab reverser lever shows. The game eases the lever to a new setting over about a quarter of a second, and the input follows it. With input `reverser` on a steam locomotive, a Time mode part therefore goes to its point at once in every frame instead of playing toward it at normal speed. Time mode cannot make such a part move more slowly than the lever. In Speed mode, the playback speed follows the eased input, so it changes smoothly. Every other input, and the reverser of a diesel, is read as before.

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

A cab indicator that follows the reverser. Its clip is 2 seconds long: the start shows full reverse, the middle shows mid gear and the end shows full forward. Unreleased: on a steam locomotive, the indicator moves with the cab lever, so a full change takes about a quarter of a second.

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
- Unreleased: a Time mode part driven by a steam locomotive's `reverser` follows the cab lever instead of playing at normal speed. See [How the output is worked out](#how-the-output-is-worked-out).
- `source: "locomotive"` is new. It lets a part on a tender follow the locomotive's throttle, reverser, fuel or water use.
