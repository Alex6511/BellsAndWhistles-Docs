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

B&W 0.3.1 passed isolated single-player, editor, reload and audio checks on Railroader 0.6.3 experimental build 26740326. Testing with multiple players remains open. Check the manifest and release notes for your build. This site provides instructions and examples. Get the mod files from the release package.

If you play Railroader 2025.1, this version isn't for you. Bells and Whistles 0.3.0 has no Unity Mod Manager build.

:::

## What you need

Check your game build against the release notes. Meeting the minimum version alone does not guarantee support for a later update. B&W works without Unity Mod Manager or Library of Stuff.

## Install the mod

1. **Allow compiled mods.** B&W contains a dynamic-link library (DLL). Enable this only for mods you trust. In Railroader 0.6.3, open **Preferences → Features → Experimental → Allow DLL Mods**, choose **Allow** and restart. If your version labels the setting **Allow Unsafe DLL Mods**, use that option in **Preferences**.
2. **Back up the old package.** Keep your `ModSettings` folder. If you have an earlier B&W folder under another name, move that old copy out of `Mods`.
3. **Extract the supplied `bells-and-whistles` folder** into `Documents\Railroader\Mods\`. If you moved the game home, use its `Mods` folder instead. Keep only one enabled copy of this pack.
4. **Enable the mod.** On the main menu, open **Mods**, enable **Bells and Whistles** and apply your changes.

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
