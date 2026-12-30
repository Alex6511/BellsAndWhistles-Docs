---
title: Feature examples
editUrl: false
---

Use these Bells and Whistles (B&W) templates to add components or scripts to a pack you already own.

| Task | Start with |
| --- | --- |
| Set the game and mod dependencies | [Required packages](https://github.com/Alex6511/BellsAndWhistles-Docs/blob/77a6ee3f513be2a9ded2600bce2254b4004b28a5/public/feature-examples/Info.json#L1-L10) |
| Add wood firing with Relay, Railroader’s scripting language | [Data script](https://github.com/Alex6511/BellsAndWhistles-Docs/blob/77a6ee3f513be2a9ded2600bce2254b4004b28a5/public/feature-examples/Scripts/Data.rl.example#L1-L5) |
| Inspect a car in a running game | [Inspector script](https://github.com/Alex6511/BellsAndWhistles-Docs/blob/77a6ee3f513be2a9ded2600bce2254b4004b28a5/public/feature-examples/Scripts/Inspector.rl#L1-L24) |

The downloadable pack requires **B&W 0.3.1 or later**. If you use 0.3.0, open its frozen guide in the version menu. The templates need your own models, locomotive data, load targets, industries and audio.

**Download the files**

You already have them if you extracted `BellsAndWhistles-v0.4.1.zip`: they are in `For authors/Examples`.

- [Pack manifest](/BellsAndWhistles-Docs/0.4.1/feature-examples/Info.json)
- [Nine native definition templates](/BellsAndWhistles-Docs/0.4.1/feature-examples/Definitions.json)
- [Runtime Main.rl](/BellsAndWhistles-Docs/0.4.1/feature-examples/Scripts/Main.rl)
- [Disposable Relay inspector](/BellsAndWhistles-Docs/0.4.1/feature-examples/Scripts/Inspector.rl)
- [Data.rl patch example](/BellsAndWhistles-Docs/0.4.1/feature-examples/Scripts/Data.rl.example)
- [Oil/wood receiving industry map patch](/BellsAndWhistles-Docs/0.4.1/feature-examples/FuelLoaders.MapPatch.json)
- [Receiving map Data.rl example](/BellsAndWhistles-Docs/0.4.1/feature-examples/Scripts/FuelLoaders.Data.rl.example)
- [Template notes](/BellsAndWhistles-Docs/0.4.1/feature-examples/README.md)

The definitions cover geared coal, geared oil with a separate tender, wood with a separate tender, an oil tank engine, finite oil and wood facilities, and author-supplied audio. The inspector covers geared, firing, connectors, bells, auxiliary tenders, Driven Animation and Horn/Whistle. Facility inspection uses `BWFuelService`; see the [settings and application programming interface (API) coverage table](/BellsAndWhistles-Docs/0.4.1/settings-api-coverage/).

The receiving examples connect interchange-bought `toolshed/bunker-c` and provider-sourced `rr/pulpwood` to finite native stock. The [adaptation notes](/BellsAndWhistles-Docs/0.4.1/feature-examples/README.md) cover track locations, freight waybills, separate prop placement, capacities, day-versus-second rates and outlet servicing. The oil purchase path requires B&W 0.3.1 or later.

These templates don't include valve gear or a steam plant, which need B&W 0.4.1. Start with the [valve gear guide](/BellsAndWhistles-Docs/0.4.1/valve-gear-quick-start/) or [Steam plants](/BellsAndWhistles-Docs/0.4.1/steam-plants/).

The game’s definition reader loaded the templates. Its Relay interpreter parsed the scripts. Separate tests called the exported functions from Main, file and inline scripts. They also ran the authoring helpers in an interpreter limited to data scripts.

Unity tests covered simultaneous curve updates, immediate reloads and custom audio. Two generated clips loaded together. Both relative and declared cross-pack references worked. The tests also checked limits on invalid assets, cache cleanup, cancellation and reload. They used no original locomotive recording.

See [runtime validation](/BellsAndWhistles-Docs/0.4.1/runtime-validation/) for gameplay, editor and reload results and the remaining multiplayer limitation. These checks cover the tools and scripts. You still need to test the finished equipment.
