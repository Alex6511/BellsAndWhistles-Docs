---
title: "0.3.1 changes and native features"
---

Bells and Whistles (B&W) 0.3.1 adds fuel supply options and fixes how the mod handles settings, scripts and reloaded models.

| Check | Version |
| --- | --- |
| Minimum game version | Railroader 0.6.2, using the native mod system introduced for B&W in 0.3.0 |
| Tested game build | Railroader 0.6.3 experimental build 26740326, including support for a relocated game home |

The maintainer confirmed earlier in-game testing of 0.3.0. [Runtime validation](/BellsAndWhistles-Docs/runtime-validation/) separates those results from the final 0.3.1 checks. Testing with multiple players remains open.

If you play Railroader 2025.1, the combined package won’t work with that version.

| Your situation | Next step |
| --- | --- |
| First installation | [Install B&W and check a feature](/BellsAndWhistles-Docs/installing/#install-the-mod) |
| Replacing an older mod | [Protect your save and check pack requirements](/BellsAndWhistles-Docs/migration/#before-you-change-mods) |
| Adding an oil or wood supply | [Adapt the 0.3.1 examples](/BellsAndWhistles-Docs/feature-examples/) |

## Native authoring

- **Native pack:** the package identifier (ID) is `alex6511/bells-and-whistles`. B&W no longer uses Unity Mod Manager or requires Library of Stuff.
- **Script carriers:** connectors, tender-bell settings and other feature declarations use the game's native Script component and its parameters.
- **Legacy connector kind:** `kind: "FlexibleConnector"` remains supported, including older array-form component data. Packs using that custom kind must require B&W.
- **Legacy bell routing:** the `[BellsAndWhistles:HeadlightDirection]` and `[TenderBells:HeadlightDirection]` tokens remain recognized.

## Features in 0.3.0

- [Driven Animation](/BellsAndWhistles-Docs/driven-animation/) drives clips from car speed or locomotive controls and native demand rates. Its guide includes the Better Rolling Stock field mapping.
- [Horn and Whistle](/BellsAndWhistles-Docs/horn-and-whistle/) lets a locomotive carry both instruments, choose one in Customize and use that selection for Auto Engineer crossing signals.
- [Auxiliary Tenders](/BellsAndWhistles-Docs/aux-tender/) transfer water toward the locomotive, with host-owned transfers, player controls and train-strip status colors.
- [Custom component kinds](/BellsAndWhistles-Docs/component-kinds/) give pack-owned Relay scripts typed fields and editor entries.

## Combined integrations in 0.3.0

- [Geared Steam](/BellsAndWhistles-Docs/geared-steam/) adds definition-bound geared profiles, performance and response tuning, chuff timing, native mechanical-audio references and per-car local volume. Retained but inactive settings are identified in the guide.
- [Oil and wood firing](/BellsAndWhistles-Docs/alternative-firing/) adds fixed Bunker-C or wood declarations, distinct fuel/water accounting and guarded migration of known compatible legacy load IDs.
- [Fuel storage and outlets](/BellsAndWhistles-Docs/fuel-services/) connect authored props to finite industry stock or explicitly infinite supplies. They respect stock, target capacity, rate, reach, speed and ownership settings.
- [Relay application programming interfaces (APIs)](/BellsAndWhistles-Docs/relay-api/) provide definition helpers, state queries, disposable observers, local audio volume and supported car/facility controls.

The mechanical loop uses an author-supplied AudioClip; the original Geared Steam recording is not bundled. Coal towers do not become oil or wood outlets. Runtime application programming interfaces (APIs) do not switch profiles or firing types.

## Changes in 0.3.1

B&W reads your gear preferences from the game home selected in Railroader 0.6.3. It falls back to the older way of locating the folder when necessary.

The final 0.3.1 dynamic-link library (DLL) passed 8,518 offline tests, 13 executable integration checks and 430 in-game checks on build 26740326. The offline suite skipped 16 existing cases. In-game tests covered the moving Climax’s sound, custom clips, world and model reloads, Relay scripts, firing, finite facilities, fuel supply and the editor operations listed in the test record.

The follow-up also adds Bunker-C purchase destinations alongside native diesel interchange suppliers, with a default $0.27/gallon price and native handling/return behavior. [Oil and wood loader examples](/BellsAndWhistles-Docs/fuel-services/#supplying-your-loader-unreleased-follow-up) show freight receiving, finite storage and locomotive outlets. Wood uses existing `rr/pulpwood` providers. New data-only Relay helpers support receiving declarations and later-authored interchanges.

Version 0.3.1 fixes relocated-home geared settings, inline Relay imports in dependent packs, native fuel-target discovery, Driven Animation Script lifetime, and connector/bell detachment when couplers open. These fixes are not in the 0.3.0 download. See [runtime validation](/BellsAndWhistles-Docs/runtime-validation/) for the scope and limits of these results.

## Upgrade content

Follow [Migrating to 0.3.1](/BellsAndWhistles-Docs/migration/) for provider replacement, dependencies, saved loads and audio references. A native Script carrier may still require B&W for its intended gameplay behavior. Unconditional imports of B&W modules require it too.

Use [Installing](/BellsAndWhistles-Docs/installing/) for player setup and [Versions and audits](/BellsAndWhistles-Docs/versions/) for the frozen documentation attached to a release.
