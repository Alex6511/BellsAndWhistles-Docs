---
title: "Horn and Whistle"
editUrl: false
---

Bells and Whistles (B&W) lets you choose which instrument the **Whistle/Horn** control plays on a locomotive with both a horn and a whistle, such as the Southern Pacific GS-4.

| On a locomotive with both `Horn` and `Whistle` | What you get |
| --- | --- |
| In **Customize** | A sound section for each instrument |
| Using the control without B&W | The instrument that finished loading last |
| Using the control with B&W | The instrument you selected |

## What players get

1. On a locomotive with both instruments, open **Customize**.
2. Under **Horn and Whistle**, set **Whistle/Horn Plays** to **Horn** or **Whistle**.
3. Use the **Whistle/Horn** control. Listen for the instrument you picked.

- The Whistle/Horn key, the cab controls and anything else that sounds the horn play the instrument you picked. The other one stays silent.
- At crossings, Auto Engineer shapes its signal for the instrument that plays, as the game does for an ordinary diesel or steam engine.
- A steam locomotive starts on its whistle, and any other locomotive starts on its horn. The locomotive's pack can [choose another starting instrument](#choose-the-starting-instrument).
- While the horn plays, the whistle's steam plume stays off.
- If the instrument you picked is switched off, for example by a paint scheme, the other one plays. The section then says so.
- The game's own **Whistle** and **Horn** sections still choose what each instrument sounds like.

The choice is stored on the locomotive, so it's saved with your game. In multiplayer, it's shared with the other players. It uses the game's car-property system and its permissions.

**For script authors**

In Relay, Railroader’s scripting language, import `alex6511/BWHornWhistle`. The [inspector example](https://github.com/Alex6511/BellsAndWhistles-Docs/0.4.1/blob/77a6ee3f513be2a9ded2600bce2254b4004b28a5/public/feature-examples/Scripts/Inspector.rl#L1-L24) shows the import and how to observe changes.

- Call `snapshot(car)` to see which instrument is selected and which is playing.
- Use `select(car, "horn")` or `select(car, "whistle")` to set the selection.
- Use `setControl(car, value)` to operate the horn control with a value from 0 to 1.

The game checks permissions for these writes. When you finish, dispose of each observer returned by `observe(car, callback)`.

<span id="unreleased-changes"></span>

## Upgrading from 0.3.1

Players keep the instrument they chose. B&W 0.4.1 stores the choice on the locomotive as `alex6511.bw.horn.selected`. B&W 0.3.0 and 0.3.1 use `alex6511.horn.selected`. When a save loads, the host copies a choice from the old key to the new one, replacing any choice there, then clears the old key. In multiplayer, the other players receive the choice from the host.

If you go back to B&W 0.3.1 after saving with 0.4.1, the locomotive starts with its default instrument. If you then select an instrument and save in 0.3.1, that choice carries over when you update again.

## Give a locomotive both instruments

Add a `Whistle` component and a `Horn` component to the locomotive's definition. Both are the game's own component kinds.

```json
"components": {
  "whistle": {
    "kind": "Whistle",
    "name": "Whistle",
    "defaultWhistleIdentifier": "rr/wh-5-drg-st"
  },
  "horn": {
    "kind": "Horn",
    "name": "Horn",
    "defaultHornIdentifier": "rr/horn-leslie-rs5t"
  }
}
```

This example uses the 0.6.0 object form of `components`. [Object and array forms of components](/BellsAndWhistles-Docs/0.4.1/authors/#object-and-array-forms-of-components) explains both.

`defaultWhistleIdentifier` and `defaultHornIdentifier` set the sound each instrument starts with. Set both explicitly to the sounds your pack needs. Players can pick other sounds in **Customize**.

Either component can start switched off with `"enabled": false`. A Relay script can switch it on or off later, for example with `car.components["horn"].enabled = true`. Paint-scheme visibility follows the game's normal component rules.

The locomotive still gets the **Horn and Whistle** section. While the chosen instrument is switched off, the other one plays.

If a locomotive has two horns or two whistles, only one of them plays, as in the game without Bells and Whistles.

## Choose the starting instrument

You don't need to set anything. Without a setting, a steam locomotive starts on its whistle and any other locomotive on its horn.

To start on the other instrument, add a `HornSelector` [carrier](/BellsAndWhistles-Docs/0.4.1/authors/#what-a-carrier-is) to the locomotive. It is a `Script` component, and its `parameters` hold the setting.

```json
"horn-selector": {
  "kind": "Script",
  "name": "Horn Selector",
  "scriptAsset": "alex6511/HornSelector",
  "parameters": { "default": "horn" },
  "enabled": false
}
```

| Parameter | Default | Meaning |
| --- | --- | --- |
| `default` | `whistle` on a steam locomotive, `horn` on any other | The instrument the Whistle/Horn control plays until a player picks one: `whistle` or `horn`, in any letter case. Bells and Whistles logs any other value and ignores it. |

A player's choice in **Customize** always wins over `default`.

Ship the carrier with `"enabled": false`, as in the example. Bells and Whistles reads it either way. The game never runs a disabled component, so players without Bells and Whistles get no script error.

This differs from the other carriers. Bells and Whistles ignores a `TenderBell` or `FlexibleConnector` carrier that is disabled.

:::tip[Use the in-game editor]

You can add both instruments and the carrier in Railroader's in-game car editor. [Horn selector](/BellsAndWhistles-Docs/0.4.1/editor-authoring/#horn-selector) gives the steps.

:::

## Add Bells and Whistles to `Info.json`

List `alex6511/bells-and-whistles` under `dependencies.optional` in your pack's `Info.json`. [Set up your pack's `Info.json`](/BellsAndWhistles-Docs/0.4.1/authors/#set-up-your-packs-infojson) shows the entry.

Without the mod, your locomotive still loads, but only one of its two instruments sounds. A `HornSelector` carrier shipped disabled adds nothing to the log.
