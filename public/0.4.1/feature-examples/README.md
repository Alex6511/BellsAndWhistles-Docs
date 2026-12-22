# Native authoring examples — B&W 0.3.1 and later

Use these files to add Bells and Whistles (B&W) features to an equipment pack you already own.

| To add | Copy from `Definitions.json` |
| --- | --- |
| Geared steam | The coal or oil example, or the geared engine with custom sound |
| Oil or wood firing | The engine and its matching tender, or the oil tank engine |
| A fuel depot with a limited supply | The oil or wood facility and its storage and outlet components |

Copy only the components and load slots you need. Replace the `bwexample` identifiers and industry links with your own. Keep the rest of your definitions intact.

Supply the models, physics, load targets, textures, placement, native industries and audio. These templates contain no art or recordings. You can’t install them as playable equipment. All capacities are examples. Storage starts empty.

**Match each load to its slot.** Use `toolshed/bunker-c` for oil in gallons and `rr/pulpwood` for wood in the units from the installed Load definition. Give water its own `rr/water` slot in gallons. The game never relabels nonempty coal or unknown loads automatically.

**Choose your audio.** Export your own AudioClip as `author-gear` in the declaring pack’s Bundle and reference it as `./author-gear`. To silence the mechanical noise and keep physics and chuffs, omit `audio.asset`. For a reference such as `anotherauthor/gear`, list the exact supplying package in `dependencies.required`. These examples include no recording from the old provider.

| Script | When to use it |
| --- | --- |
| `Scripts/Inspector.rl` | This optional car Script (`bwexample/Inspector`) reads the public application programming interfaces (APIs). It releases observers when the object unloads. |
| `Main.rl` | Read available features when the world loads. |
| `Data.rl.example` | Patch one named component. Replace the definition identifier (ID) with your own before renaming the file to `Data.rl`. The editor skips `Data.rl`, so check the definitions directly in the editor too. |

**Connect a facility to industry storage.** Set up the receiving unloaders, stock, placement and geometry. Leave old Toolshed service components out of each B&W facility model. Outlets that share a storage ID draw from the same inventory. Each transfer debits it once.

## Build an oil loader or wood shed

The interchange supply patch and receiving helper require B&W 0.3.1 or later. They are not in the 0.3.0 ZIP.

1. In your map pack, create a receiving siding and a locomotive servicing position. Give the map area and each industry stable IDs. A receiving track is where freight cars unload; the prop outlet is where a locomotive or tender refuels.
2. Copy the oil and/or wood industry from `FuelLoaders.MapPatch.json`. Replace `bwexample/area` with an existing area ID, replace the two depot IDs consistently, set the industry's world position, and replace the `YOUR-...-TRACK` locations with real track locations in your map. Track locations use `segment|a-or-b|distance`. The spans must cover the receiving cars. Do not install the placeholder coordinates.
3. Copy the matching `finite-oil-facility` or `finite-wood-facility` prop from `Definitions.json` into your pack and supply its model. Its `FuelStorage.industry` must match the receiving industry. Place one instance at the service position with the native map editor or your map pack. Point `FuelOutlet.position` at the hose/chute in local metres, then set its reach and rate. Give every placed facility its own storage and outlet IDs.
4. Place `FuelLoaders.MapPatch.json` at your pack root and merge `Scripts/FuelLoaders.Data.rl.example` into your existing `Scripts/Data.rl`. Its JavaScript Object Notation (JSON) merge preserves unrelated dictionary entries but replaces arrays at the same path, so use your own component IDs. `Data.rl` runs when loading the map, not in the editor: author and inspect the prop directly there.
5. Buy Bunker-C using the game's native Buy destination on an empty or partly filled compatible tank car (`TM`) at an available interchange with a diesel supplier. B&W adds the oil seller alongside that supplier. The default price is $0.27/gallon, plus the native handling charge (currently $30/car); the game handles funds, off-map filling and return scheduling. Waybill the returned car to your depot's receiving component. Existing oil sellers are preserved.
6. For wood, collect `rr/pulpwood` from any native or modded pulpwood provider using a compatible freight car, then waybill it to the wood shed's receiving component. The native commodity accepts pulpwood flatcars and gondolas (`FP,GB`). Provider stock, contracts and progression still apply. No replacement wood commodity or automatic free supply is added.
7. Stop a compatible locomotive or tender at the outlet. Check that the native `LoadTarget` points to a fuel slot with matching fuel and units.
8. Enable the outlet for automatic filling. To choose one car, call `BWFuelService.start(outletId, car)` on the host.

### Check an outlet in a running game

`Scripts/Inspector.rl` checks cars. For the facility, import `alex6511/BWFuelService` in a runtime script, as `Scripts/Main.rl` does. Use your storage and outlet IDs and the car you want to fill. For each call, check `ok`. On failure, read `code` and `message`. On success, read `value`.

| Call | What to check in the result |
| --- | --- |
| `service.getStorage(storageId)` | Does the storage match your fuel? A finite supply needs stock. |
| `service.eligibility(outletId, car)` | If `eligible` is false, read `reason`. Check the filling point, fuel slot and speed. |
| `service.snapshot(outletId)` | Check `enabled`, `requestedCar` and `state`. A car can be eligible even when the outlet is off. |

Open the [fuel service guide](https://alex6511.github.io/BellsAndWhistles-Docs/fuel-services/#control-and-inspect-an-outlet) for the full list of results.

| Example | Storage capacity | Delivery per game day |
| --- | ---: | ---: |
| Oil | 16,000 gallons | 32,000 gallons |
| Wood | 120,000 pounds | 240,000 pounds |

**Check the time units.** The industry’s `carUnloadRate` measures deliveries per game day. The outlet’s `rate` measures transfers per simulated second.

Shared storage starts empty and persists in the save. For a depot you supply yourself, keep `storageConsumptionRate: 0`, `orderLoads: false`, `orderAwayEmpties: false` and `sharedStorage: true`. B&W tracks storage without consumption only while the finite facility is registered. You don’t need an industry process that consumes the fuel.

For a map you build entirely in Relay, `BWAuthoring.fuelReceiver(fuel, trackSpans, capacity, unloadPerDay)` constructs the same receiving component. It does not create a map, track, industry, prop or initial inventory. `BWAuthoring.addBunkerCInterchanges(map)` can run after a consumer pack adds its own diesel interchange; it is safe to call again and preserves authored oil suppliers. B&W runs it during its own map-data pass, so a later-added interchange must call it in the adding pack.

The published examples contain declarations and an adaptable native map patch, not scenery assets or a pre-positioned playable facility. Validate your finished map's receiving track, unloading, outlet alignment, depletion and save/reload in a disposable game. Coal towers still supply coal only.

See the settings/API coverage table for defaults, units, authority and persistence. Offline native serialization and Relay checks do not replace editor, save/reload and multiplayer acceptance of a finished pack.
