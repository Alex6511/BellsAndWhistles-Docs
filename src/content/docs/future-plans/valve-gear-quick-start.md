---
title: "B&W valve gear · Part 1 · Export the takes in Blender"
description: "Use the Blender add-on in the Preview 4 developer kit to record three reverser settings on your finished locomotive."
---

**Bells and Whistles (B&W) 0.4.1 Preview 4 · Unreleased** · [Already have the three takes? Start with Part 2 in Unity](/BellsAndWhistles-Docs/future-plans/valve-gear-a19/)

Record your existing valve gear for one wheel turn at three reverser positions. Each recording is a **take**.

| Input | What B&W does in the game |
| --- | --- |
| Wheel angle | Finds the same point in all three takes. |
| Reverser position | Chooses how much of each take to show. At half forward, the default settings blend neutral and forward equally. |

## What you need

- A working locomotive pack in the [Railroader Asset Development Kit (ADK)](https://github.com/giraffelab/railroader-adk/tree/dc2bd82) and the matching Blender file. The driving wheels should already turn. Moving the reverser should move the valve gear.
- The **B&W Preview 4 Developer Kit**. It includes **Bells and Whistles Valve Gear Takes**, an optional Blender add-on for authors. Players don’t need it. You can also [export the takes by hand](/BellsAndWhistles-Docs/future-plans/valve-gear/#export-the-takes-by-hand).

The pictures use Blender 5.3.1 and the Lunar Locomotive Works (LLW) 440-19 American, or A-19. Use your own locomotive’s values. The kit includes practice files. You won’t need the separate LLW locomotive to follow along. [Request preview access](https://github.com/Alex6511/BellsAndWhistles-Docs/issues/new?title=Valve+gear+preview+access) · [Updating an earlier kit](#you-used-an-earlier-kit)

<span id="part-1-export-the-three-takes-from-blender"></span>
<span id="1-install-the-add-on"></span>

## Install Valve Gear Takes

Unzip the developer kit. **Keep `bw_valve_gear_takes.zip` zipped.** In Blender, open **Edit → Preferences → Add-ons**, open the menu at the top right and choose **Install from Disk**. Select that ZIP and check that **Bells and Whistles Valve Gear Takes** is enabled.

[![Bells and Whistles Valve Gear Takes enabled in Blender’s Add-ons list.](/BellsAndWhistles-Docs/valve-gear/blender-add-on-installed.png)](/BellsAndWhistles-Docs/valve-gear/blender-add-on-installed.png)

<span id="2-open-the-valve-gear-tab"></span>
<span id="3-show-it-your-reverser"></span>

## Store the three reverser positions

Open a working copy of your locomotive. In the 3D view press **N** and open **Valve Gear**. Select the control that moves the valve gear. For a bone, select it in **Pose Mode**. Click **Use “…” as Reverser** and check the name under **Reverser Part**.

<span id="4-store-full-reverse"></span>
<span id="5-store-the-middle"></span>
<span id="6-store-full-forward"></span>

Hold the wheel at one frame while you set the three stops. Change the control’s rotation on its working axis. For a sliding control, use **Item → Location**.

| Move the control to | Click | A-19 example |
| --- | --- | --- |
| Full reverse | **Store Reverse** | −25° |
| Mid gear | **Store Neutral** | 0° |
| Full forward | **Store Forward** | +25° |

Click **Show** for each stop. With the wheel still, the linkage should move between the three positions. Save the file to keep them.

[![The A-19 uses the Reverser control, three stored angles and frames 0 through 60 for one turn.](/BellsAndWhistles-Docs/valve-gear/a19/blender.webp)](/BellsAndWhistles-Docs/valve-gear/a19/blender.webp)

<span id="7-set-the-timeline-to-one-full-turn"></span>
<span id="8-let-it-find-the-moving-parts"></span>

## Choose one wheel turn and the parts B&W will drive

Set **Start** and **End** to one complete revolution of your ordinary driver animation. On the A-19 that’s frames **0–60**. The crankpin must finish where it started. All three takes need the same starting angle and direction.

Click **Select Moving Parts**. Leave **Only Selected Parts** on. Check **Selected Parts** and **Notes** before exporting.

- Keep the outside gear, the rods and the parents that carry them.
- If a separate clip drives the cab lever, leave those cab parts to that clip. Ctrl-click them in the Outliner to deselect them. [See how we split the A-19 cab and outside gear](/BellsAndWhistles-Docs/future-plans/valve-gear-a19/#cab-lever).
- If the panel flags a part you missed, select it. Choose **Leave Them Out** only for parts you intentionally excluded. To restore a part later, select it and complete another export with **Only Selected Parts** on.

<span id="9-choose-your-packs-folder"></span>
<span id="10-export"></span>

## Export the takes to your pack

Choose **Folder** and select the `Takes` folder inside your ADK pack. For the A-19 we used `Assets/AssetPacks/a19/Takes`. Click **Export Three Takes**. If the add-on asks about omitted parts, review the names, confirm your choice and export again.

[![The Last export list shows the three takes in the A-19 pack’s Takes folder.](/BellsAndWhistles-Docs/valve-gear/a19/export.webp)](/BellsAndWhistles-Docs/valve-gear/a19/export.webp)

Check **Last export** for **`Reverse.fbx`**, **`Neutral.fbx`** and **`Forward.fbx`**. For an [articulated locomotive](/BellsAndWhistles-Docs/future-plans/valve-gear/#articulated-locomotives), each engine section needs its own three takes.

## You used an earlier kit

Keep your takes and profiles. Replace the Unity companion with the copy from this kit.

1. Remove the old `bells-and-whistles` and `bw-valve-gear-practice` folders from the game’s `Mods` folder before installing their replacements.
2. Open your pack in the updated companion and [validate the assignments](/BellsAndWhistles-Docs/future-plans/valve-gear-a19/#give-it-a-spin).
3. Apply the setup and rebuild the pack for Railroader 0.6.3.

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

**[Continue to Part 2 · Assign the takes in Unity and test in Railroader →](/BellsAndWhistles-Docs/future-plans/valve-gear-a19/)**
