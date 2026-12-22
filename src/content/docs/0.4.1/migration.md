---
title: Migrating to 0.4.1
editUrl: false
---

Use this guide to move to **Bells and Whistles (B&W) 0.4.1** as a player or as a pack author. It requires **Railroader 0.6.3 or later**.

| Starting point | What to do |
| --- | --- |
| B&W 0.3.0 or 0.3.1 | [Replace the mod and keep your settings](#updating-native-030-packs). |
| A 0.4.x preview build | [Replace every part of the preview kit](#moving-from-a-preview-build). |
| Standalone Geared Steam or firing mod | [Back up your save and check your packs](#before-you-change-mods) before enabling B&W. |
| A save with fuel or water on board | [Keep the original save and compare loads on a copy](#before-you-change-mods). |

Use the [version menu](/BellsAndWhistles-Docs/0.4.1/versions/) to find the guide for an older release.

## Before you change mods

1. Back up the save, your current mods and your `ModSettings` folder.
2. Check the requirements of every pack you use. If a pack still requires a standalone mod, get an updated pack from its author before removing that mod.
3. Once all affected packs support B&W, disable the standalone mods they replace. [Install B&W](/BellsAndWhistles-Docs/0.4.1/installing/#install-the-mod).
4. Open a copy of your save. Compare the fuel type, fuel quantity and water level with the original.

If a load is missing or the fuel has changed, keep the original save. Ask the pack author how to migrate it. Changing the name of a coal load won’t convert it to oil or wood.

<span id="updating-native-030-packs"></span>

## Moving from 0.3.0 or 0.3.1

Update Railroader to 0.6.3 or later, then [replace the mod folder](/BellsAndWhistles-Docs/0.4.1/installing/#install-the-mod). Keep `ModSettings`. Your saves need no conversion.

- **Horn choice and auxiliary tender settings** carry over. B&W 0.4.1 stores them under new names. In multiplayer, the host moves them when the save loads.
- **Gear volume** stays in the `ModSettings` folder of the game home you use.
- **Going back to 0.3.1** after saving with 0.4.1 resets the horn choice and the auxiliary tender settings to their defaults. Restore the backup of your save if you want the old settings.

### What to change in your pack

Most packs need no change. Check these if your pack uses them.

| Your pack | What to do for 0.4.1 |
| --- | --- |
| Uses a feature that is new in 0.4.1 | Raise the B&W version in `Info.json`. [Choose the version](#choose-the-version-your-pack-requires) |
| Calls `getDefinition` in `Data.rl` | Write `_getDefinition`, with the underscore. Railroader 0.6.3 has no `getDefinition`, and the script stops with an error. [Example](/BellsAndWhistles-Docs/0.4.1/authors/#make-bw-parts-optional) |
| Has zero or negative values in a connector `Script` component | Check its shape. B&W 0.4.1 reads them as “leave this to the preset”, as it always did for the older `FlexibleConnector` kind. A zero for `stiffness`, `damping`, `gravity` or `maxBendDegrees` still counts. [Which values](/BellsAndWhistles-Docs/0.4.1/flexible-connectors/#leave-a-parameter-to-the-preset) |
| Has more than one `AuxTender` component on a car | Switch on exactly one. With two on, the pump doesn’t run. [Opt a car in](/BellsAndWhistles-Docs/0.4.1/aux-tender/#opt-a-car-in) |
| Reads or writes `alex6511.aux.*` or `alex6511.horn.selected` car properties in a script | Use the [Relay modules](/BellsAndWhistles-Docs/0.4.1/relay-api/#runtime-modules) or the [new auxiliary tender](/BellsAndWhistles-Docs/0.4.1/aux-tender/#upgrading-from-031) and [horn](/BellsAndWhistles-Docs/0.4.1/horn-and-whistle/#upgrading-from-031) names. |
| Reads `operating` for a geared locomotive in a script | Read only the [fourteen documented values](/BellsAndWhistles-Docs/0.4.1/relay-api/#geared-operating-values). 0.4.1 returns no others. |
| Tests the error codes of a Relay call | Expect `unavailable` for every failure that isn’t one of the [documented cases](/BellsAndWhistles-Docs/0.4.1/relay-api/#results-and-observers). |
| Uses the `reverser` input of a driven animation on a steam locomotive | Watch the part move. It now [follows the cab lever](/BellsAndWhistles-Docs/0.4.1/driven-animation/#how-the-output-is-worked-out) instead of jumping to the new setting. |

An empty setting (`null` or blank text) in a connector means the same as leaving it out. You don’t need to remove it.

After you update, open the game’s **Log** window once with your pack enabled. B&W 0.4.1 warns about settings it can’t use as written and about parameter names in the wrong letter case. Earlier versions skipped most of these silently.

### Choose the version your pack requires

| Your pack uses | Dependency |
| --- | --- |
| Features that came with 0.3.0 | `alex6511/bells-and-whistles >=0.3.0` |
| Bunker-C interchanges, the receiving helpers or the [0.3.1 fixes](/BellsAndWhistles-Docs/0.4.1/whats-new/#changes-in-031) | `alex6511/bells-and-whistles >=0.3.1` |
| Valve gear, a steam plant, `BWSteamPlant`, or a connector end with `@engineSet:` | `alex6511/bells-and-whistles >=0.4.1` and `rr/game >=0.6.3` |

If your pack must also load without B&W, don’t list B&W as required. Switch each part on from `Data.rl` when its marker exists. 0.3.1 has only the `alex6511/aux-tender-api-v1` marker; 0.4.1 has [one for each optional part](/BellsAndWhistles-Docs/0.4.1/authors/#make-bw-parts-optional).

## Moving from a preview build

A 0.4.1 preview gives the game the same version number as the release, **0.4.1**. Replace the files even if the version looks right, and in multiplayer make sure everyone uses the release. To check yours, search the log for `Bells and Whistles 0.4.1`. For a preview, `-preview` follows the number.

1. Back up your saves, packs and valve gear takes.
2. Replace the `bells-and-whistles` folder in `Mods` with the one from `BellsAndWhistles-v0.4.1.zip`. Keep one copy.
3. If you author valve gear, [update the Blender add-on, the Unity companion and the practice pack](/BellsAndWhistles-Docs/0.4.1/valve-gear-quick-start/#you-used-an-earlier-kit). Your takes and saved profiles stay usable.
4. If you use a steam plant, [check what happens to its save](/BellsAndWhistles-Docs/0.4.1/simpling-operation/#upgrading-a-steam-plant-save). A save from `0.4.1-preview.1` or `0.4.1-preview.2` starts the boiler and fire fresh once.
5. If your pack requires B&W, set the dependency to `alex6511/bells-and-whistles >=0.4.1`.

**Did the companion stop with `Cannot access child value on Newtonsoft.Json.Linq.JValue`?** A preview companion could not read an empty setting such as `"parent": null` in a locomotive’s definition. The companion in the 0.4.1 Developer Kit reads it. Leave the setting as it is and [replace the companion](/BellsAndWhistles-Docs/0.4.1/valve-gear/#if-the-companion-stops-on-an-empty-setting).

## Existing B&W content

- Native TenderBell and FlexibleConnector carriers keep their settings under `parameters`.
- Legacy `kind: "FlexibleConnector"` still needs B&W as a required dependency; a carrier can be optional when the pack works without its visual effect.
- The Driven Animation component kind and pack-defined component kinds require B&W.
- The optional aux-water-car pattern uses a disabled AuxTender carrier, a load-order hint and a marker check. That pattern does not make unconditional B&W module imports optional.
- Tender bells with real Bell components and locomotives with both horn and whistle can receive their default behavior without an extra configuration carrier.

Use [the dependency table](/BellsAndWhistles-Docs/0.4.1/authors/#set-up-your-packs-infojson) for the combination of features your pack actually uses.

## Geared Steam and firing providers

Follow these steps to move a pack from a standalone Geared Steam or firing mod to B&W.

1. Require B&W in place of the standalone mod. [Choose the version](#choose-the-version-your-pack-requires).
2. Remove the old mod from the pack’s dependencies when nothing else in the pack uses it. B&W does not publish replacement packages under the old identifiers (IDs), so an old required ID can still block loading.
3. Use [GearedSteam](/BellsAndWhistles-Docs/0.4.1/geared-steam/) and [AlternativeFiring](/BellsAndWhistles-Docs/0.4.1/alternative-firing/) carriers for new definitions. B&W still reads existing geared sidecar files and configured oil bindings.
4. Supply your own native mechanical AudioClip if you want gear-loop audio. B&W does not distribute the original gear-noise recording.
5. Disable the old standalone DLL mods. While one is loaded, B&W runs neither its geared steam nor its oil and wood firing, for any locomotive. Its fuel outlets and steam plants stop too. The log asks you to remove the old DLL.
6. Check the game's **Log** window for duplicate declarations, invalid profiles, missing dependencies or assets, and incompatible fuel loads.

A `Data.rl` patch can add a native declaration to another pack's locomotive. Set the geared carrier's `assetPack` to the pack providing the audio, and require both the target content pack and any external audio provider.

A steam plant never runs on a locomotive that also declares GearedSteam or AlternativeFiring, even when that part is switched off. Remove the part before you add a plant.

## Preserve loads and preferences

Keep fuel and water in distinct slots, and keep the load IDs, slot indexes and units consistent. Do not turn an existing coal quantity into oil or wood by changing its ID alone. B&W reads the older load IDs `bunker-c` and `pulpwood` as the current fuel only when both definitions use the fuel’s own unit and the same weight per unit. Other saved loads need an explicit migration.

B&W keeps geared preferences in `bells-and-whistles-geared.json` in `ModSettings`. If neither this file nor its backup exists, B&W imports compatible settings from `geared-steam.json` and leaves that file in place. Per-car gear volume remains local to each player.

B&W's finite fuel outlets use native industry stock. They do not refill storage when a carrier or world reloads. Outlet enabled state and requested target persist in the bound industry's native properties. Every storage binding, including infinite supply, therefore needs an industry ID.

## Multiplayer and release checks

The B&W package uses native `scope: "unscoped"`: its package and version take part in multiplayer matching. An author pack's optional dependency does not turn the B&W package into a client-only cosmetic mod. See Railroader's [scope and dependency reference](https://docs.railroadergame.com/modding/info-json/#scope-optional).

Before distributing a converted pack, check its dependency resolution, carrier parameters, saved load units, author audio resolution and behavior with the B&W version it requires. Tell your players which version you checked.
