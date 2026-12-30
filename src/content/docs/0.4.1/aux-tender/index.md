---
title: "Auxiliary Tenders"
editUrl: false
---

An auxiliary tender is a water car that can refill the locomotive’s tender while the two cars are coupled.

| Player setup | What the auxiliary car does |
| --- | --- |
| Bells and Whistles (B&W) installed and the feature enabled | Transfers water into the locomotive’s tender |
| B&W absent and the pack uses the optional setup below | Loads as an ordinary water car without warnings |

As the car author, use `alex6511/AuxTender` to enable the transfer. B&W supplies this script in Relay, the language Railroader uses for `.rl` files.

## What players see

1. Fill the auxiliary car at a water column. Couple it behind the locomotive’s tender.
2. Open **Customize** on the auxiliary car and find **Auxiliary Tender**.
3. Turn on **Feed Tender**. Check **Status** to see whether water is moving.
4. To start before the water level drops below the usual threshold, click **Top Off Tender Now**.

A separate tender can refill from empty. A tank locomotive with a completely empty water slot needs some water first. [See the limits](#limitations).

| Control | Default | What it does |
| --- | --- | --- |
| Feed Tender | On | Turns the transfer on or off for this car. |
| Start Refill Below | 95% | Refilling starts when the tender drops below this level and stops when it is full. |
| Transfer Rate | 1,000 gal/min | How fast water moves, in game time. |
| Top Off Tender Now | (button) | Starts filling the tender now, whatever its level, and keeps going at the transfer rate until it is full. |

The section starts with a **Status** line. An aux car is *linked* when it has found a tender, or a locomotive that carries the water itself. The line shows one of these:

| Status | Meaning |
| --- | --- |
| Feeding the tender | Water is moving into the tender now. |
| Ready, tender needs no water | Linked, but the tender needs no water yet. |
| Empty | Linked, but the aux car has no water left. |
| Off | Linked, but **Feed Tender** is off. |
| Not coupled toward an engine | Not linked: no tender found, and no locomotive that carries the water itself. |

In the train strip at the bottom left of the screen, an aux car that is linked is drawn in these colours instead of the usual brake colours:

| Colour | Meaning |
| --- | --- |
| Bright blue | Feeding the tender right now. |
| Light blue | Linked and holding water; the tender doesn't need any yet. |
| Grey | Linked, but empty or switched off. |

The tint fades toward the normal brake colour as its brakes apply. Derailed and handbrake colours are shown as usual, and an aux car that isn't linked looks like any other car.

## How water moves

- The aux car feeds the car on the locomotive side: the locomotive's tender, or a locomotive that carries the load itself.
- Aux cars in a row pass water toward the tender, never back. The search looks at most eight cars away. A car in between that isn't an aux car for the same load ends the chain.
- With a tender at each end of the chain, each aux car feeds toward the nearest one. At equal distances, B&W always picks the same tender, also after you turn the aux car round.
- A transfer changes only the two slots that take part, and keeps where each load came from.
- Transfer continues while the train is out of view.
- If you save while the pump is feeding, it goes on feeding after you load the save, until the tender is full.
- In multiplayer, only the host moves water.

<span id="unreleased-changes"></span>

## Upgrading from 0.3.1

B&W 0.4.1 saves the settings of an aux car under new names. You don't need to do anything. When you load a save from 0.3.0 or 0.3.1, the host copies each saved value to its new name, replacing any value there, and clears the old one. Other players get the new values from the host.

| Version | Saved car properties |
| --- | --- |
| 0.4.1 | `alex6511.bw.aux.equipped`, `alex6511.bw.aux.enabled`, `alex6511.bw.aux.start-below`, `alex6511.bw.aux.rate`, `alex6511.bw.aux.top-off`, `alex6511.bw.aux.state` |
| 0.3.0 and 0.3.1 | The same names, beginning with `alex6511.aux.` |

If you go back to 0.3.1 after saving with 0.4.1, 0.3.1 starts from its defaults. The settings you then change and save in 0.3.1 carry over the next time you update.

## Opt a car in

You need three small changes in your own pack. Nothing references Bells and Whistles in a way that fails when it is missing.

### 1. Add a disabled Script component to the aux car

In `Definitions.json`, add this to the aux car's `components`:

```json
"aux-tender": {
  "kind": "Script",
  "scriptAsset": "alex6511/AuxTender",
  "scriptInline": null,
  "parameters": {
    "load": "rr/water"
  },
  "name": "Aux Tender",
  "transform": {
    "position": [0.0, 0.0, 0.0],
    "rotation": [0.0, 0.0, 0.0, 1.0],
    "scale": [1.0, 1.0, 1.0]
  },
  "parent": null,
  "enabled": false
}
```

It must stay `"enabled": false` here. The game never builds a disabled component, so it never looks for the Bells and Whistles script and never warns when that mod is absent.

Give each aux car exactly one of these components. Switching it off or removing it stops the pump and hides the controls. If two are switched on, the pump does not run and the **Auxiliary Tender** section stays hidden. The mod's log names both components, and `BWAuxTender.snapshot` fails with `unavailable` and the same message.

`load` is optional and defaults to `rr/water`. The script can transfer another shared load, but its Customize panel labels rates in gallons per minute; the quantity arithmetic uses that load's native units. Both cars need compatible slots.

The parameter name is matched exactly: `load`, not `Load`. A name in the wrong case is not read, so the car shares `rr/water`. B&W 0.4.1 logs a warning once per definition that gives the name and the spelling that is read. B&W 0.3.0 and 0.3.1 skip it without a warning.

The aux car itself needs a load slot for that load, for example:

```json
"loadSlots": [
  { "maximumCapacity": 20000.0, "loadUnits": "Gallons", "requiredLoadIdentifier": "rr/water" }
]
```

Point the car's water `LoadTarget` and `LoadAnimation` components at that slot with `slotIndex`. Slot indexes count from 0, so a car whose only slot is water uses `0`. If `slotIndex` points past the last slot, water columns can't fill the car.

Do not give the aux car a `carType` starting with `LT`; the game treats those as locomotive tenders.

**To let players buy the car,** three things must be right in its definition, because the game offers a car for sale only then:

- `basePrice` is above 0.
- `visibleInPlacer` is not `false`. It is on when you leave it out.
- `carType` does not start with `LT`. Use `AUX`, for example. A type that starts with `X`, `H`, `T`, `F` or `G` makes the game count the car as a freight car.

:::tip[Use the in-game editor]

You can make these changes in Railroader's in-game car editor instead of editing `Definitions.json`. Follow [Aux tender](/BellsAndWhistles-Docs/0.4.1/editor-authoring/#aux-tender) in the in-game editor guide.

:::

### 2. Load after Bells and Whistles

In your pack's `Info.json`, add:

```json
"load": {
  "after": ["alex6511/bells-and-whistles"]
}
```

This is only an ordering hint. When Bells and Whistles is not installed, the game skips it silently. This standalone optional water-car pattern needs no B&W dependency. If the same pack imports B&W modules or uses features that require it, declare the required dependency as shown in [For content authors](/BellsAndWhistles-Docs/0.4.1/authors/#set-up-your-packs-infojson).

### 3. Turn the component on from Data.rl

If your pack has no `Scripts/Data.rl`, add this file:

```text title="Scripts/Data.rl"
func modifyDefinitions(definitions) {
    if definitions._getDefinition("alex6511/aux-tender-api-v1") != null {
        definitions.merge("your-domain/your-aux-car", {
            "definition": { "components": { "aux-tender": { "enabled": true } } }
        })
    }
}
```

If `modifyDefinitions` already exists, copy just the `if` block into it. Keep unrelated changes outside that block so they run even when B&W is missing.

Replace `your-domain/your-aux-car` with your aux car's identifier. Repeat the `definitions.merge` call for each aux car or livery in your pack. Keep those calls inside the block.

Use `alex6511/aux-tender-api-v1` to check whether the transfer script is available. Only B&W defines this marker. It’s an empty texture that never appears in the game menus. A missing marker returns no result and creates no log entry.

In B&W 0.4.1, the marker exists only when the auxiliary tender feature has loaded. Flexible connectors, driven animations and the other optional parts have markers of their own. See [Make B&W parts optional](/BellsAndWhistles-Docs/0.4.1/authors/#make-bw-parts-optional).

Write the lookup as `_getDefinition`, with the leading underscore. Railroader 0.6.3 has no `getDefinition`. A `Data.rl` that calls it stops with an error in the game's **Log** window, and the component stays off even when Bells and Whistles is installed. If you copied an earlier form of this example, change that one name.

For a complete example for one car, see [the Virginian Class AE auxiliary tender example](/BellsAndWhistles-Docs/0.4.1/aux-tender/example/).

## Version 1 contract

The current contract consists of the script name `alex6511/AuxTender`, the marker `alex6511/aux-tender-api-v1`, and the `load` parameter. Keep this marker check tied to that script contract. Use the [versioned docs](/BellsAndWhistles-Docs/0.4.1/versions/) when targeting a particular release.

## Limitations

- A tank locomotive whose water slot is completely empty is not refilled. While it is empty the game can't confirm it has a water slot, and writing anyway could put water into the wrong slot. Tenders are always refilled, even from empty.
- The settings are saved on the aux car as `alex6511.bw.aux.*` properties. They stay in a save if Bells and Whistles is removed later, and are simply ignored.
- The train-strip tint follows the `alex6511.bw.aux.state` property, which Bells and Whistles keeps up to date.

<span id="empty-tenders-in-the-development-build"></span>

## Empty tenders

An auxiliary tender can begin filling an empty, compatible slot at its transfer rate. It reads the slot's capacity before it moves water. If it can't work out a capacity, both cars keep what they have.
