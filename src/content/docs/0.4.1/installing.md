---
title: "Installing Bells and Whistles"
editUrl: false
---

Install Bells and Whistles (B&W) 0.4.1 when a content pack needs its features.

| Check | What you need |
| --- | --- |
| Game | **Railroader 0.6.3 or later** |
| Mod | `BellsAndWhistles-v0.4.1.zip` from the [Nexus Mods page](https://www.nexusmods.com/railroader/mods/2742) |
| Equipment | The content pack you want to use |

:::note[About this version]

B&W 0.4.1 is a prerelease. It was checked on Railroader 0.6.3 experimental build 26740326. [Runtime validation](/BellsAndWhistles-Docs/0.4.1/runtime-validation/) lists the checks. Testing with multiple players remains open.

:::

## What you need

B&W uses Railroader’s built-in mod system. You don’t need Unity Mod Manager or Library of Stuff. B&W 0.4.1 won’t work with Railroader 2025.1 or with 0.6.2.

A later game update can break a mod even if the version number is high enough. If B&W stops working after an update, look for a newer version on its Nexus page.

### What is in each download

| Download | Who needs it |
| --- | --- |
| `BellsAndWhistles-v0.4.1.zip` | Everyone who plays with a pack that uses B&W |
| `BellsAndWhistles-v0.4.1-Developer-Kit.zip` | Authors who set up valve gear on a locomotive |
| `bw_valve_gear_takes.zip` | Authors who export valve gear takes from Blender 4.2 or later. This is the add-on Valve Gear Takes 1.1.4. [Install it in Blender](/BellsAndWhistles-Docs/0.4.1/valve-gear-quick-start/#install-valve-gear-takes). |

Nexus Mods can add numbers to the name of a file you download. The contents are the same.

**The mod ZIP**

| Item | Use |
| --- | --- |
| `bells-and-whistles` | The mod. This is the only folder that goes into `Mods`. |
| `author-examples` | [Templates for pack authors](/BellsAndWhistles-Docs/0.4.1/feature-examples/). Players don’t need them. |
| `README.txt`, `LICENSE.md`, `Notices` | Short instructions, the project’s rights and third-party notices |
| `Manifest.json` | The list of files in the ZIP with their checksums |

**The Developer Kit**

| Item | Use |
| --- | --- |
| `Start here.txt` and `Changes.txt` | Where to begin and what changed |
| `Companion/com.alex6511.bells-and-whistles.valve-gear` | The Unity companion. Its `package.json` reads `0.4.1-preview.4`, which is the right one for 0.4.1. [Open it in Unity](/BellsAndWhistles-Docs/0.4.1/valve-gear-a19/#open-valve-gear-in-unity). |
| `Author Starter` | A practice project with an editable Blender file and finished takes |
| `Blender 4.2.0/ValveGearPractice.blend` | The starter’s Blender file for Blender 4.2.0 |
| `Practice Locomotives/bw-valve-gear-practice` | Two finished practice locomotives for the game, one conventional and one articulated |
| `ValveGear-Rig-Practice.blend` and `ValveGear-Rig-Practice-2.blend` | Files for the [rigging practice](/BellsAndWhistles-Docs/0.4.1/valve-gear-rig/), for Blender 4.5 or later |
| `LICENSE.md` | The project’s rights and the practice files released under CC0 1.0 |
| `SHA256SUMS.txt` | Checksums of the files in the kit |

## Install the mod

If you use standalone Geared Steam or firing mods, [check your packs and back up your save](/BellsAndWhistles-Docs/0.4.1/migration/#before-you-change-mods) before you enable B&W.

1. Close Railroader. Back up any existing B&W folder and move it out of `Mods` so only one copy loads. Keep `ModSettings`.
2. Download `BellsAndWhistles-v0.4.1.zip` from the [Nexus Mods page](https://www.nexusmods.com/railroader/mods/2742).
3. Extract its `bells-and-whistles` folder into `Documents\Railroader\Mods\`. If you moved the game home, use the `Mods` folder there.
4. Check that `Info.json` sits directly inside `bells-and-whistles`. If you see a second folder with the same name, move that inner folder up one level.
5. Start Railroader and open **Preferences → Features → Experimental → Allow DLL Mods**. A dynamic-link library (DLL) runs code on your computer. Only allow mods you trust.
6. Choose **Allow** and restart Railroader.
7. Open **Mods** on the main menu. Enable **Bells and Whistles** and the compatible content pack you want to use.
8. Click **Apply**.

### Check that it works

Open **Mods** again and check that both entries are enabled. Then try a feature on equipment that supports it.

| Equipment | Where to look |
| --- | --- |
| Any locomotive | Select it and enter `/bwte` in the console. The [**B&W Tractive Effort** window](/BellsAndWhistles-Docs/0.4.1/simpling-operation/#watch-live-tractive-effort) opens. |
| A locomotive with both instruments | In **Customize**, look for [Horn and Whistle](/BellsAndWhistles-Docs/0.4.1/horn-and-whistle/#what-players-get). |
| A water car set up to feed a tender | In **Customize**, look for [Auxiliary Tender](/BellsAndWhistles-Docs/0.4.1/aux-tender/#what-players-see). |
| A locomotive with a B&W steam plant | In **Customize**, look for [Steam plant](/BellsAndWhistles-Docs/0.4.1/simpling-operation/). |

If B&W is missing from **Mods**, check the folder and the DLL setting. If just one control is missing, check the pack’s requirements. Installing B&W alone doesn’t add equipment to your roster.

If you still can’t tell whether B&W loaded, close the game. In Windows File Explorer, open `%USERPROFILE%\AppData\LocalLow\Giraffe Lab LLC\Railroader\Player.log`. Search the latest session for `Bells and Whistles` and read any error next to the mod name.

If a feature can’t start, the rest of B&W still runs. The log then says `Bells and Whistles is running without:` and names each missing feature. The error that stopped it is above that line.

Railroader's [installing mods guide](https://docs.railroadergame.com/modding/installing-mods/) describes native mod installation.

## Replacing standalone geared or firing mods

Check that your content packs now list B&W as their dependency. Then disable the old standalone mods.

If an old geared or firing DLL mod is still loaded, B&W switches off its own geared steam, its oil and wood firing and its fuel outlets, and runs no steam plant. The log then tells you to remove the old DLL.

Installing B&W alone leaves older pack dependencies and saved loads unchanged.

See [Migrating to 0.4.1](/BellsAndWhistles-Docs/0.4.1/migration/) for the steps. B&W includes no automatic coal-to-oil or coal-to-wood save conversion.

## Multiplayer

The package uses native `scope: "unscoped"`, so everyone in a multiplayer game needs the same B&W package and version. See Railroader's [scope reference](https://docs.railroadergame.com/modding/info-json/#scope-optional). Local gear-volume preferences remain personal.

## Next steps

Players can follow the feature guides for available controls. Content authors should start with [For content authors](/BellsAndWhistles-Docs/0.4.1/authors/).
