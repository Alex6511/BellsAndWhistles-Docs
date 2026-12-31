---
title: "What's new in 0.4.1"
---

Bells and Whistles (B&W) 0.4.1 adds variable valve gear, simulated steam plants with a working simpling valve, and a live tractive effort window. It also improves hoses and pipes, the in-game editor and the Relay scripting tools.

| Check | Version |
| --- | --- |
| Minimum game version | Railroader 0.6.3. B&W 0.3.1 also accepted 0.6.2. |
| Game build it was checked on | Railroader 0.6.3 experimental build 26740326 |

[Runtime validation](/BellsAndWhistles-Docs/runtime-validation/) lists the checks. Testing with multiple players remains open.

| Your situation | Next step |
| --- | --- |
| First installation | [Install B&W and check a feature](/BellsAndWhistles-Docs/installing/#install-the-mod) |
| Moving from 0.3.x, a preview build or an older standalone mod | [Protect your save and check pack requirements](/BellsAndWhistles-Docs/migration/#before-you-change-mods) |
| Making or updating a pack | [Get the author files](/BellsAndWhistles-Docs/authors/#get-the-author-files) and [see what to change](/BellsAndWhistles-Docs/migration/#updating-native-030-packs) |

## New for players

Valve gear, steam plants and other equipment features come from your content packs. You see them on a locomotive whose pack includes them.

- **Valve gear that follows the reverser.** Move the reverser, and the rods change their motion between full reverse, mid-gear and full forward. You need only B&W and a locomotive pack that has the feature.
- **Steam plants and simpling.** B&W can simulate the boiler, fire, receivers and cylinders that a locomotive pack describes. In **Customize**, the **Steam plant** section shows live readings and lets you set the simpling valve, firing, feedwater, cylinder cocks and auxiliaries. If the plant has a separate high-pressure exhaust, each engine set has its own beat in simple working. [Operate the simpling valve](/BellsAndWhistles-Docs/simpling-operation/)
- **Live tractive effort.** Enter `/bwte` in the console to see the pulling force and wheel slip of the selected locomotive, with a row for each engine set. It works on locomotives without a B&W steam plant too. [Watch live tractive effort](/BellsAndWhistles-Docs/simpling-operation/#watch-live-tractive-effort)
- **Calmer hoses and pipes that cost less.** A connector comes to rest after its cars stop, and connectors farther from the camera are drawn with less detail. They hang the same at every frame rate and stay in place when a model reloads. [How a connector works](/BellsAndWhistles-Docs/flexible-connectors/#how-a-connector-works)
- **One failed feature no longer stops the mod.** If a feature can't start, the rest of B&W still runs. The mod's log names what is missing and why.
- **Safer gear volume settings.** If the settings file is damaged, B&W uses its last backup. [If the settings file is damaged](/BellsAndWhistles-Docs/geared-steam/#if-the-settings-file-is-damaged)

Your horn choice and auxiliary tender settings carry over from 0.3.x saves.

## New for pack authors

| Feature | What you can do | Guide |
| --- | --- | --- |
| Variable valve gear | Record three takes in Blender with the add-on, then assign, preview and apply them in Unity with the companion. Adjust the throw in the game's editor. | [Part 1 · Blender](/BellsAndWhistles-Docs/valve-gear-quick-start/), [Part 2 · Unity and Railroader](/BellsAndWhistles-Docs/valve-gear-a19/), [Reference](/BellsAndWhistles-Docs/valve-gear/) |
| Steam plants | Describe a boiler, its firing, receivers, valves and cylinders for your locomotive, including simpling and a separate high-pressure exhaust. | [Steam plants](/BellsAndWhistles-Docs/steam-plants/) |
| Simpling from a script | Read a plant and request simple or compound working. | [`BWSteamPlant`](/BellsAndWhistles-Docs/steam-plants/#read-and-control-the-plant-from-a-script) |
| Connectors on articulated locomotives | Attach an end to a part on an additional engine set with `@engineSet:<identifier>`. | [Parts on an articulated locomotive's engine set](/BellsAndWhistles-Docs/flexible-connectors/#parts-on-an-articulated-locomotives-engine-set) |
| Connector settings | Leave a value to the preset in either component form. The log names each setting that can't be used as written. | [Leave a parameter to the preset](/BellsAndWhistles-Docs/flexible-connectors/#leave-a-parameter-to-the-preset) |
| In-game editor | Fill in fields instead of typing parameter names for the flexible connector, driven animation, valve gear and auxiliary tender scripts. See parts that `Data.rl` switches on in the preview. | [Fields for the B&W Script Assets](/BellsAndWhistles-Docs/editor-authoring/#fields-for-the-bw-script-assets) |
| Optional parts | Check a marker for each feature, so your pack loads without B&W and logs no warnings. | [Make B&W parts optional](/BellsAndWhistles-Docs/authors/#make-bw-parts-optional) |
| Driven animations | The `reverser` input follows the cab lever on a steam locomotive, so parts move together with the lever and the valve gear. | [How the output is worked out](/BellsAndWhistles-Docs/driven-animation/#how-the-output-is-worked-out) |
| Relay | Build valve gear and steam plant declarations and observe valve gear. Every successful control now returns `value`, and failures use a fixed set of error codes. | [Relay APIs](/BellsAndWhistles-Docs/relay-api/) |

B&W now logs a warning when a parameter name of a geared, firing, fuel or auxiliary tender component is written in the wrong letter case. It isn't read in any version.

## Fixed after 0.4.1

These fixes are in development builds. They are not in a release yet.

- **Throttle on locomotives with a steam plant.** The pull now follows the throttle, also at low speed: 20% throttle gives about a fifth of the full pull. In 0.4.1 even a small opening gives almost the full pull at low speed and can make the drivers slip. Full throttle is unchanged. [Open the throttle gently](/BellsAndWhistles-Docs/simpling-operation/#open-the-throttle-gently)
- **Starting ratings in `/bwte`.** On a locomotive with a steam plant, they now show the pull after one minute instead of 10 seconds, when the receiver of a compound has filled. [Read the tractive effort window](/BellsAndWhistles-Docs/simpling-operation/#watch-live-tractive-effort)
- **Cylinder losses, for pack authors.** The new optional field `efficiency` says how much of a cylinder bank's work reaches the wheels. With it you can match the starting pull to a published rating, so that a high-pressure engine doesn't start with more pull than its drivers can hold. Profiles without the field work as before. [Match a published rating](/BellsAndWhistles-Docs/steam-plants/#match-a-published-rating)
- **Standing locomotives with a steam plant.** With **Firing** on **Assisted**, the fire now stops at the working pressure and rests. In 0.4.1 the fire goes on and the safety valves blow the steam off, so a large locomotive can burn over a ton of coal an hour while it stands.
- **Steam use and pull at speed, for pack authors.** A cylinder bank can have a `clearance` and an `exhaustAreaM2`. With them you can bring a plant's steam use close to that of a real locomotive, and its pull falls with speed as it should. Profiles without the fields work as before. [Match the pull at speed](/BellsAndWhistles-Docs/steam-plants/#match-the-pull-at-speed)
- **Sight glasses on a grade.** Where a pack makes the sight glass react to a grade, the water level now moves the right way, whichever way the locomotive faces in its train.
- **Grade in `/bwte`.** A plus now means the front of the locomotive points uphill. [Steam plant readings](/BellsAndWhistles-Docs/simpling-operation/#steam-plant-readings)
- **Older oil bindings.** `OilFiringBindings.json` in the mod folder now accepts oil burners only. In 0.4.1 a wood burner in that file burns wood at the rate for oil. Now it has no fuel available, and the log says how to declare it. [Existing saves and declarations](/BellsAndWhistles-Docs/alternative-firing/#existing-saves-and-declarations)
- **Fuel problems of oil and wood burners.** `BWFiring.snapshot` and the fuel display in the game's debug overlay now name the problem that stops the fuel as soon as it exists. If the game has no such fuel load, the snapshot says so instead of failing. [Saved loads that can't be used](/BellsAndWhistles-Docs/alternative-firing/#saved-loads-that-cant-be-used)
- **Fuel of a steam plant, for pack authors.** The log warns you if `fuelLoadId` holds another fuel than the plant burns. [Fuel and water slots](/BellsAndWhistles-Docs/steam-plants/#fuel-and-water-slots)
- **Connector rotation in the in-game editor.** If `useTransformRotation` is `null` in the file, it now stays off when you give that end a rotation.
- **Valve gear messages.** The companion's list after **Apply** and the `Valve gear is off on` line in the log name the current buttons and settings.
- **The mod's ZIP.** `README.txt` has the installation steps, and `Notices` lists the libraries inside `0Harmony.dll`.

## Changes in 0.3.1

- [Buy Bunker-C](/BellsAndWhistles-Docs/fuel-services/#supplying-your-loader) at interchanges that supply diesel. The default price is $0.27 a gallon. Loader examples show oil and wood receiving, storage and locomotive outlets.
- Gear preferences are read from the game home you selected in Railroader 0.6.3.
- Inline scripts in packs that require B&W can import its Relay modules.
- Fuel outlets find every native fuel target on a car.
- Driven Animation scripts keep working after the model reloads.
- Connectors and tender bells detach when a coupler opens.

## Features in 0.3.0

B&W 0.3.0 was the first version for Railroader's native mod system.

- [Driven Animation](/BellsAndWhistles-Docs/driven-animation/) plays clips from car speed, locomotive controls or consumption rates.
- [Horn and Whistle](/BellsAndWhistles-Docs/horn-and-whistle/) lets a locomotive carry both instruments. The one you choose also sounds the Auto Engineer's crossing signals.
- [Auxiliary Tenders](/BellsAndWhistles-Docs/aux-tender/) transfer water toward the locomotive.
- [Custom component kinds](/BellsAndWhistles-Docs/component-kinds/) give a pack's own Relay scripts typed fields in the editor.

## Combined integrations in 0.3.0

- [Geared Steam](/BellsAndWhistles-Docs/geared-steam/) sets performance, response, chuff timing and mechanical audio for a geared locomotive. You supply the gear recording.
- [Oil and wood firing](/BellsAndWhistles-Docs/alternative-firing/) lets a locomotive burn Bunker-C or wood.
- [Fuel storage and outlets](/BellsAndWhistles-Docs/fuel-services/) refill locomotives from industry stock or an infinite supply. Coal towers do not become oil or wood outlets.
- [Relay APIs](/BellsAndWhistles-Docs/relay-api/) read and control these features from a script.

## Native authoring

- **Package identifier:** `alex6511/bells-and-whistles`, since 0.3.0. B&W needs neither Unity Mod Manager nor Library of Stuff.
- **Script carriers:** feature declarations use the game's native Script component and its parameters.
- **Older connector kind:** `kind: "FlexibleConnector"` still works, including the older array form of components. A pack that uses it must require B&W.
- **Older bell tokens:** `[BellsAndWhistles:HeadlightDirection]` and `[TenderBells:HeadlightDirection]` in a bell's name still work.

## Upgrade content

[Migrating to 0.4.1](/BellsAndWhistles-Docs/migration/) covers dependencies, saved loads, replaced mods and the changes an existing pack may need. Use the version menu to open the guides for an older release.
