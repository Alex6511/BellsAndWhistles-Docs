---
title: "Installing Bells and Whistles"
---

Install Bells and Whistles (B&W) 0.3.1 when a content pack needs its features.

| Check | What you need |
| --- | --- |
| Game | **Railroader 0.6.2 or later** with the native mod system |
| Mod | A B&W build with the identifier `alex6511/bells-and-whistles` |
| Equipment | The content pack you want to use |

:::note[About this version]

B&W 0.3.1 passed isolated single-player, editor, reload and audio checks on Railroader 0.6.3 experimental build 26740326. Testing with multiple players remains open. Check the manifest and release notes for your build. This site provides instructions and examples. Follow your content pack’s download instructions to get the B&W release it needs. If the pack doesn’t say where to get B&W, ask the pack author.

The combined package won’t work with Railroader 2025.1. It uses Railroader’s built-in mod system.

:::

## What you need

Check your game build against the release notes. Meeting the minimum version alone does not guarantee support for a later update. B&W works without Unity Mod Manager or Library of Stuff.

## Install the mod

If you use standalone Geared Steam or firing mods, [check your packs and back up your save](/BellsAndWhistles-Docs/migration/#before-you-change-mods) before you enable B&W.

1. Back up any existing B&W folder. Keep `ModSettings`. Move the old mod folder out of `Mods` so only one copy will load.
2. Extract the `bells-and-whistles` folder from the release package into `Documents\Railroader\Mods\`. If you moved the game home, use the `Mods` folder there.
3. Check that `Info.json` sits directly inside `bells-and-whistles`. If you see a second folder with the same name, move that inner folder up one level.
4. In Railroader 0.6.3, open **Preferences → Features → Experimental → Allow DLL Mods**. Some versions call this setting **Allow Unsafe DLL Mods**. A dynamic-link library (DLL) runs code on your computer. Only allow mods you trust.
5. Choose **Allow** and restart Railroader.
6. Open **Mods** on the main menu. Enable **Bells and Whistles** and the compatible content pack you want to use.
7. Click **Apply**.

### Check that it works

Open **Mods** again and check that both entries are enabled. Then try a feature on equipment that supports it.

| Equipment | Where to look |
| --- | --- |
| A locomotive with both instruments | In **Customize**, look for [Horn and Whistle](/BellsAndWhistles-Docs/horn-and-whistle/#what-players-get). |
| A water car set up to feed a tender | In **Customize**, look for [Auxiliary Tender](/BellsAndWhistles-Docs/aux-tender/#what-players-see). |

If B&W is missing from **Mods**, check the folder and the DLL setting. If just one control is missing, check the pack’s requirements. Installing B&W alone doesn’t add equipment to your roster.

If you still can’t tell whether B&W loaded, close the game. In Windows File Explorer, open `%USERPROFILE%\AppData\LocalLow\Giraffe Lab LLC\Railroader\Player.log`. Search the latest session for `Bells and Whistles` and read any error next to the mod name.

Railroader's [installing mods guide](https://docs.railroadergame.com/modding/installing-mods/) describes native mod installation.

**Unreleased.** In development builds after 0.3.1, a feature that cannot start no longer stops the rest of the mod. The mod's log names each feature it is running without, below the error that stopped it. B&W 0.3.0 and 0.3.1 do not load at all when one feature cannot start.

## Replacing standalone geared or firing mods

Check that your content packs now list B&W as their dependency. Disable the old standalone mods. If B&W detects another mod handling the same feature, B&W switches off its own copy of that feature.

Installing B&W alone leaves older pack dependencies and saved loads unchanged.

See [Migrating to 0.3.1](/BellsAndWhistles-Docs/migration/) for the steps. B&W includes no automatic coal-to-oil or coal-to-wood save conversion.

## Multiplayer

The combined package uses native `scope: "unscoped"`, so the package and version must match across multiplayer peers. See Railroader's [scope reference](https://docs.railroadergame.com/modding/info-json/#scope-optional). Local gear-volume preferences remain personal.

## Next steps

Players can follow the feature guides for available controls. Content authors should start with [For content authors](/BellsAndWhistles-Docs/authors/).
