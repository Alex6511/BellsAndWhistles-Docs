---
title: "B&W valve gear · Part 1 · Export the takes in Blender"
description: "Record one wheel turn in reverse, neutral and forward so Bells and Whistles can move the valve gear as you move the reverser."
editUrl: false
---

**For Bells and Whistles (B&W) 0.4.1 and later**

Your locomotive already has a wheel animation. Now you’ll give B&W three ways to move the valve gear as the wheels turn.

Record one full wheel turn in reverse, one in neutral and one in forward. Each recording is a **take**. B&W uses the wheel angle to find the same moment in all three takes. When you move the reverser between stops, B&W blends the two nearest takes.

[Already have all three takes? Go to Part 2 in Unity →](/BellsAndWhistles-Docs/0.4.1/valve-gear-a19/)

## What you need

- A working locomotive pack in the [Railroader Asset Development Kit (ADK)](https://github.com/giraffelab/railroader-adk/tree/dc2bd82). In the matching Blender file, the wheels should turn and the reverser should move the valve gear.
- **`BellsAndWhistles-v0.4.1.zip`** from the [Nexus Mods page](https://www.nexusmods.com/railroader/mods/2742). Extract it. Its `For authors` folder holds the Blender add-on **Bells and Whistles Valve Gear Takes**, the Unity companion and the practice files. Players don’t need that folder. You can also [export the takes by hand](/BellsAndWhistles-Docs/0.4.1/valve-gear/#export-the-takes-by-hand).
- **Blender 4.2 or later**.

The pictures show Blender 5.3.1 and the Lunar Locomotive Works (LLW) 440-19 American, called the A-19 here. Use your own locomotive. You don’t need the A-19.

**Want to practise first?** In `For authors`, open `Author Starter/Blender/ValveGearPractice.blend`. That file can crash Blender 4.2.0. For that version, open the copy in the `Blender 4.2.0` folder.

[Updating from an earlier version?](#you-used-an-earlier-version)

<span id="part-1-export-the-three-takes-from-blender"></span>
<span id="1-install-the-add-on"></span>

## Install Valve Gear Takes

The add-on is a folder that you copy into Blender’s own `addons` folder.

1. Close Blender. Press **Windows+R**, enter `%APPDATA%\Blender Foundation\Blender` and open the folder with your Blender version, such as `4.5`.
2. Open `scripts`, then `addons`. Make these folders if they are missing.
3. If `addons` already has a `bw_valve_gear_takes` folder, delete that folder.
4. In `For authors`, open `Blender add-on`. Copy the `bw_valve_gear_takes` folder into `addons`.
5. Start Blender. Open **Edit → Preferences → Add-ons** and search for `Valve Gear`. Make sure the box beside **Bells and Whistles Valve Gear Takes** is checked. After an update, it already is.
6. Expand the entry. The version should be **1.1.4**.

**Can’t find the add-on in the list?** Open `addons`, then `bw_valve_gear_takes`. You should see `__init__.py` right inside it. If you see a second folder with the same name, move that inner folder up one level and start Blender again.

**No folder for your version, or a portable Blender?** Let Blender show you its `addons` folder. Start Blender, open the **Scripting** workspace and enter this line in the **Python Console**. Blender makes the folder if it is missing.

```python
print(bpy.utils.user_resource('SCRIPTS', path="addons", create=True))
```

Close Blender and use that folder in steps 3 and 4.

**Have an earlier version of the add-on?** Follow the same steps. The reverser positions you saved in your Blender files still work.

**Blender says `'folder' StringProperty could not register`?** You have an earlier version that can’t start in Blender 4.2 to 4.4. Replace it with **1.1.4** by the steps above. You can keep your model and your Blender version.

[![The checked box shows that Valve Gear Takes is on.](/BellsAndWhistles-Docs/0.4.1/valve-gear/blender-add-on-installed.png)](/BellsAndWhistles-Docs/0.4.1/valve-gear/blender-add-on-installed.png)

<span id="2-open-the-valve-gear-tab"></span>
<span id="3-show-it-your-reverser"></span>

## Store the three reverser positions

1. Open a copy of your Blender file. In the 3D view, press **N** and open **Valve Gear**.
2. Select the control that moves your valve gear. If it’s a bone, select it in **Pose Mode**.
3. Click **Use “…” as Reverser**. Look for the control’s name under **Reverser Part**.

<span id="4-store-full-reverse"></span>
<span id="5-store-the-middle"></span>
<span id="6-store-full-forward"></span>

Keep the wheel still. Rotate the control to each position below and click the matching button. If the control slides, change **Item → Location** instead. Use the angles for your own engine.

| Reverser position | Button | A-19 example |
| --- | --- | --- |
| Full reverse | **Store Reverse** | −25° |
| Middle | **Store Neutral** | 0° |
| Full forward | **Store Forward** | +25° |

Click **Show** beside each position. The linkage should move while the wheel stays still. Save the Blender file to keep these positions.

[![The A-19 panel shows the reverser, its three saved angles and the frame range for one turn.](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/blender.webp)](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/blender.webp)

<span id="7-set-the-timeline-to-one-full-turn"></span>
<span id="8-let-it-find-the-moving-parts"></span>

## Choose one wheel turn and the parts B&W will drive

1. On the timeline, set **Start** and **End** to one full wheel turn. The A-19 uses frames **0 to 60**. Watch the pin that joins the rod to the wheel. This **crankpin** should end where it started.
2. Click **Select Moving Parts**. Keep **Only Selected Parts** on.
3. Check **Selected Parts** and **Notes from the last check** at the bottom of the panel. Include the rods, the outside gear and the parts that carry them.
4. If a separate animation moves the cab lever, Ctrl-click its parts in the Outliner to deselect them. [See the A-19 cab example](/BellsAndWhistles-Docs/0.4.1/valve-gear-a19/#cab-lever).

Use the same starting angle and direction for all three takes as in the original wheel animation.

<span id="9-choose-your-packs-folder"></span>
<span id="10-export"></span>

## Export the takes to your pack

1. Under **Folder**, choose the `Takes` folder in your ADK pack. For the A-19, that’s `Assets/AssetPacks/a19/Takes`. If your pack has no `Takes` folder, make one first.
2. Click **Export Three Takes**. If the folder already holds takes, Blender asks first. Click **Replace** to write the new ones.
3. Under **Last export**, look for `Reverse.fbx`, `Neutral.fbx` and `Forward.fbx`.

[![Last export lists all three FBX files in the pack’s Takes folder.](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/export.webp)](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/export.webp)

<details>
<summary>Blender warns that you left some parts out</summary>

Read the names. Select any parts you missed. Choose **Leave Them Out** only if you meant to skip every part on the list. Click **Export Three Takes** again.

To add a part back later, select it and export again with **Only Selected Parts** on.

</details>

For an [articulated locomotive](/BellsAndWhistles-Docs/0.4.1/valve-gear/#articulated-locomotives), export three takes for each engine section. Choose the section under **Top Part** before you click **Select Moving Parts**.

<span id="you-used-an-earlier-kit"></span>

## You used an earlier version

Back up your pack and takes. Saved profiles are in the Unity project under `ProjectSettings/BellsAndWhistles/ValveGear/`, outside your pack. Keep a copy of that folder too.

If you also use the steam plant, [check what resets in a save from an earlier version](/BellsAndWhistles-Docs/0.4.1/simpling-operation/#upgrading-a-steam-plant-save) before you open one.

1. If you use Valve Gear Takes, [update the Blender add-on](#install-valve-gear-takes) to **1.1.4**.
2. [Replace the Unity companion](/BellsAndWhistles-Docs/0.4.1/valve-gear-a19/#open-valve-gear-in-unity) and keep your existing profiles.
3. Replace the old `bells-and-whistles` folder in the game’s `Mods` folder with the one from `BellsAndWhistles-v0.4.1.zip`. If you installed the optional practice pack, replace `bw-valve-gear-practice` with the one from `For authors/Practice Locomotives`. Keep one copy of each.
4. Open your pack and [check the clips in Unity](/BellsAndWhistles-Docs/0.4.1/valve-gear-a19/#give-it-a-spin).
5. Apply the setup and build the pack again for Railroader 0.6.3 or later.

<span id="part-2-set-up-the-valve-gear-in-unity"></span>
<span id="11-install-the-companion"></span>
<span id="12-open-the-companion"></span>
<span id="13-choose-your-locomotive"></span>
<span id="14-assign-the-takes"></span>
<span id="15-set-the-import-settings"></span>
<span id="16-check-the-takes"></span>
<span id="17-watch-it-move"></span>
<span id="18-write-it-into-your-pack"></span>
<span id="19-build-your-pack"></span>
<span id="part-3-see-it-in-the-game"></span>
<span id="20-install-bells-and-whistles"></span>
<span id="21-allow-the-mod"></span>
<span id="22-switch-on-both-mods"></span>
<span id="23-move-the-reverser"></span>
<span id="it-moves-what-next"></span>

**[Continue to Part 2 · Connect the takes in Unity and test in Railroader →](/BellsAndWhistles-Docs/0.4.1/valve-gear-a19/)**
