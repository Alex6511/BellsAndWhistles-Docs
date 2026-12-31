---
title: Operating the simpling valve
description: Drive a compound locomotive with a B&W steam plant. Switch between simple and compound, read live tractive effort, and look after the fire, water and steam.
---

Use the simpling valve to help start a heavy compound locomotive. Then return to compound working, which uses the same steam twice.

| Mode | High-pressure cylinders | Low-pressure cylinders |
| --- | --- | --- |
| Compound | Take boiler steam and exhaust into the receiver, the passage between the cylinder groups | Use steam from the receiver |
| Simple | Send their exhaust to the stack | Take fresh steam at reduced pressure |

Simple working gives more pulling force at low speed and uses more steam. Some locomotives also have an automatic starting valve. It lets fresh steam into the low-pressure cylinders while the receiver pressure is low.

<span id="trying-the-development-build"></span>

## Before you start

You need Bells and Whistles (B&W) 0.4.1 and a locomotive whose pack includes a steam plant. B&W doesn't add a plant to any locomotive by itself. Other locomotives keep Railroader's usual physics.

To check, open the locomotive's car inspector, choose the **Equipment** tab and then **Customize**. A locomotive with a working plant has a **Steam plant** section there. If it shows **Unavailable**, see [If the plant is unavailable](#if-the-plant-is-unavailable).

## Switch between simple and compound

1. In **Customize**, set **Simpling valve** to **Simple**. If the cab has a simpling handle, you can use that. Both ask for the same thing.
2. Watch **Simple valve travel** rise from 0 to 1. The valve needs a moment to move.
3. Set the reverser and open the throttle.
4. Once the train is rolling, choose **Compound**. Valve travel goes back to 0.

If **Automatic starting valve** shows `true`, the valve can stay open after you choose **Compound**. It closes by itself when the receiver has enough pressure.

### The readings

| Reading | Meaning |
| --- | --- |
| **Boiler (kPa absolute)** | Boiler pressure in kilopascals, counted from a vacuum. A cab gauge at zero psi is about 101 kPa here. |
| **Boiler water fraction** | How much of the boiler is filled with water, from 0 to 1. The normal level depends on the locomotive. |
| **Automatic starting valve** | `true` while the starting valve is open |
| **Simple valve travel** | Where the valve really is, from 0 (compound) to 1 (simple) |

### The controls

**Firing**, **Feedwater**, **Cylinder cocks** and **Auxiliaries** each have the same choices.

| Setting | What it does |
| --- | --- |
| **Assisted** | B&W runs this control for you. This is the normal setting. |
| **Cab** | The cab's own controls run it. If the pack connected none, it works like **Assisted**. |
| **Off**, **Low**, **Half**, **Full** | A fixed level of 0, 25, 50 or 100% |

In **Assisted**:

- **Firing** keeps the boiler near its working pressure.
- **Feedwater** keeps the water at its normal level.
- **Cylinder cocks** stay closed.
- **Auxiliaries** get all the steam they ask for.

When you move a connected cab control, its setting changes to **Cab**. Choose **Assisted** to hand it back. A closed supply valve in the cab blocks its line in every setting.

### Open the throttle gently

The throttle works differently in development builds and in B&W 0.4.1.

**In development builds** the pull follows the handle, also at a standstill. The throttle sets the steam pressure that reaches the cylinders.

| Throttle | Pull, compared with full throttle at the same speed |
| --- | --- |
| 10% | About a tenth |
| 20% | About a fifth |
| 50% | About half |
| 100% | All of it |

At speed with a long cutoff, a part opening can give more than this. On some locomotives, 20% throttle gives about 30% of the full pull at 30 mph.

To start a heavy train, open the throttle until the train moves. If the drivers slip, ease it until they grip.

Steam that is already in the steam chests stays there until the wheels turn. If you ease the throttle while the locomotive stands still, the pull stays until it moves.

**In B&W 0.4.1** the throttle sets the size of the steam opening. At low speed the steam has time to build pressure behind any opening. Even 10% throttle can then give almost the full pull and make the drivers slip. Open the throttle a little and close it again before the drivers slip. Open cylinder cocks use up much of the steam at small openings.

<span id="check-the-pulling-force"></span>

## Watch live tractive effort

The **B&W Tractive Effort** window shows how hard the selected locomotive pulls. It works on every locomotive, with or without a steam plant.

1. Select the locomotive itself, not its tender.
2. Enter `/bwte` in the console. You can close the console and keep driving. The window follows your selection.
3. Enter `/bwte` again to close the window.

| Reading | Meaning |
| --- | --- |
| **Locomotive** | The selected locomotive, or **Select a locomotive** |
| **Total TE** | The pulling force of all its engine sets after wheel slip, in pounds-force (lbf). It is negative in reverse. Other locomotives in the train don't count. |
| **Speed** | Speed in mph, never negative |

A dash means there is no reading.

### Steam plant readings

These lines appear only on a locomotive with a working plant.

| Reading | Meaning |
| --- | --- |
| **Selected Simple** or **Selected Compound** | The mode you asked for |
| **Automatic start** | You asked for compound, but the starting valve is open. |
| **Valve moving** | The valve hasn't reached its end position. Wait before you compare readings. |
| **Separate exhaust** | How far the valve sends the high-pressure exhaust to the stack: 100% in simple, 0% in compound. Only on a two-engine compound with this exhaust. |
| **Boiler** | Boiler pressure in psi, as on a cab gauge |
| *Set* **inlet** | Steam pressure at that engine set's cylinders, in psi. It is left out if the set has no single steam chest. |
| **Throttle** | From 0 to 100% |
| **Loco brake** | 0% when released. A full application or a set handbrake can read above 100%. |
| **Reverser** | Up to 100% forward and -100% in reverse |
| **Grade** | In percent. In development builds, a plus means the front of the locomotive points uphill, whichever way you drive, and a minus means it points downhill. B&W 0.4.1 shows the signs the other way round. |

In simple working, a two-engine compound with a separate exhaust can give you two chuffs, one from each engine set.

### Check each engine set

**Live forces (lbf)** has one row for each engine set. If one set shows **Yes** under **Slip**, ease the throttle. The other set can still have grip to spare.

| Column | Meaning |
| --- | --- |
| **Rim TE** | The force the steam plant gives this set before Railroader applies the locomotive's condition and wheel slip, in lbf. Negative in reverse. A dash on a locomotive without a plant. |
| **Live FoA** | The factor of adhesion now: the weight on the set's drivers divided by the size of **Rim TE**. A lower number means the wheels are closer to slipping. |
| **Grip** | About how much force the drivers can put on dry rail at their present wheel speed, in lbf. It drops while they slip. |
| **Slip** | **Yes** while the wheels slip |
| **Wheel mph** | Speed at the wheel rim, never negative. If it is above **Speed**, the wheels are spinning. |

The **starting ratings** below don't change while you drive.

| Column | Meaning |
| --- | --- |
| **Rated TE** | The starting effort of this set in lbf |
| **FoA** | Driver weight divided by **Rated TE** |
| **Driver weight (lb)** | The weight on this set's drivers |

- **With a steam plant,** the heading reads **Simple starting ratings (lbf at 2.24 mph)** or **Compound starting ratings (lbf at 2.24 mph)**, for the mode you selected. B&W works them out for a boiler ready to work, full throttle and 85% cutoff, one minute after the start. Live effort can be higher or lower. **Calculating** disappears after a moment. **Unavailable** usually means the valve doesn't settle within that minute. B&W 0.4.1 uses 10 seconds instead of one minute, so its ratings for a compound differ.
- **Without a plant,** the heading reads **Railroader starting ratings (lbf)**. These are the game's own ratings.

**All sets** adds the sets together. It appears if the locomotive has more than one. Use the **Slip** column of each set, not a fixed FoA, to see when wheels lose their grip.

<span id="compare-the-two-modes-in-rc3-ae"></span>

### Compare the two modes

1. Keep speed, boiler pressure, throttle and reverser as close as you can.
2. Choose a mode, and wait until **Valve moving** and **Automatic start** are gone.
3. Compare **Boiler** with each **inlet** pressure, and the **Rim TE** of each set.
4. Compare **Wheel mph** with **Speed** to see which drivers spin.

To report a slip problem, take a picture of the whole window. It shows throttle, reverser, brake, grade, pressures and forces together.

## Firing, feeding and shutdown

You can leave everything on **Assisted**. The fire burns fuel from the tender, and the injectors feed its water to the boiler. When the tender is empty, the steam in the boiler still works for a while. Watch boiler pressure and water before you ask for more power.

If you fire or feed from the cab, open the whole line. An injector gives water only when its supply valve is open too.

Open **Cylinder cocks** to drain the steam chests.

**Shut down the fire.** Close the throttle and set **Firing** to **Off**. The fuel that is already in the fire burns on. In development builds a bed of coal or wood then rests and burns slowly, so the pressure of a large locomotive takes hours to fall. With **Auxiliaries** on **Off** it can stay up for several hours. In B&W 0.4.1 the bed burns out much sooner.

**Restart a cold locomotive.**

1. Check that the tender has fuel and water.
2. Leave **Firing** on **Assisted**, or choose a level. In **Cab**, turn on the firing control and open its valves.
3. Keep the throttle closed until the pressure is back.

An oil burner starts weakly, because its steam jet has no boiler steam yet. It gets stronger as the pressure rises.

You see the warm-up in this order:

1. The fire appears and the firebox glows.
2. The cab gauge stays at zero until the boiler is above atmospheric pressure. **Boiler (kPa absolute)** in **Customize** moves from the start.
3. At about 3 psi, steam effects appear and the compressor can run.

How long this takes depends on the boiler, the firing level and the steam in use. An 18 m³ oil-fired boiler that stands with **Firing** and **Feedwater** on **Assisted** and **Auxiliaries** on **Off** needs about 38 minutes of game time from 20 °C to working pressure.

**If the boiler runs dry,** put water in the tender and leave **Feedwater** on **Assisted** or choose a level. The boiler fills slowly until it makes steam again. An oil flame goes out while the boiler is dry and lights again after the refill.

### Compressor and Auto Engineer

The plant gives steam to the air compressor. The game's brakes still work as usual.

| Condition | What to expect |
| --- | --- |
| Air-pump valve in the cab closed, if the pack connected one | The compressor stops. Stack smoke, cylinder-cock steam and the dynamo can go on. Auto Engineer gives no warning. |
| Boiler almost without pressure | The compressor stops. Auto Engineer gives no warning for this alone. |
| Tender out of fuel or water | Auto Engineer stops with its empty-tender warning, even if the boiler still has pressure. |
| Fault in the steam plant | Auto Engineer stops with the same warning. If the tender has fuel and water, look under **Steam plant** in **Customize**. |

Auto Engineer doesn't move the simpling valve.

## If the plant is unavailable

**Customize** then shows **Steam plant**, **Unavailable** and a reason. In most cases the locomotive has no power until the cause is fixed and you restart the game.

| Reason shown | What to do |
| --- | --- |
| `Unsupported saved plant version or profile revision. Restore the matching pack.` | The locomotive's pack changed after you saved. Go back to the pack version you saved with. |
| `Host and client have different steam plant declarations.` | Install the same pack versions as the host. |
| `An old geared steam or firing mod is loaded, …` | Remove the old DLL mod. Until then the locomotive uses Railroader's own physics. |
| Another reason | Send the text and your `Player.log` to the author of the locomotive's pack. Authors find the reasons under [When a plant is refused](/BellsAndWhistles-Docs/steam-plants/#when-a-plant-is-refused). |

<span id="upgrading-a-steam-plant-save"></span>

## Saves

A save keeps each locomotive's boiler, fire, steam, valve positions and settings. A locomotive without a saved plant starts with full pressure, normal water and a fire.

**A save from an early test version** can hold the plant under names that B&W 0.4.1 doesn't read. Back up the save first. The plant then starts fresh once, and **Firing**, **Feedwater**, **Cylinder cocks** and **Auxiliaries** go back to **Assisted**. The simpling handle keeps its position. The next save uses the current names.

## Author bindings

[Steam plants](/BellsAndWhistles-Docs/steam-plants/) shows pack authors how to describe a boiler, its cylinders and valves, and how to [connect the cab controls](/BellsAndWhistles-Docs/steam-plants/#bind-the-cab-controls).

<span id="car-property-keys"></span>
<span id="bwsteamplant"></span>
<span id="snapshot-fields"></span>

## Script and property names

A script can read a plant and ask for simple or compound working with the Relay module `BWSteamPlant`.

| You want | See |
| --- | --- |
| The functions of `BWSteamPlant` | [Read and control the plant from a script](/BellsAndWhistles-Docs/steam-plants/#read-and-control-the-plant-from-a-script) |
| The values in a snapshot | [Snapshot fields](/BellsAndWhistles-Docs/steam-plants/#snapshot-fields) |
| The keys that hold the players' settings | [Car property keys](/BellsAndWhistles-Docs/steam-plants/#car-property-keys) |
