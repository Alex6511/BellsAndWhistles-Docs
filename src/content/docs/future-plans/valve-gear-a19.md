---
title: "B&W valve gear · Part 2 · Set up the locomotive in Unity"
description: "Assign the three takes in the B&W companion, compare them at a fixed wheel angle, apply the setup and test the reverser in Railroader."
---

<span id="get-the-three-takes-out-of-blender"></span>

**B&W 0.4.1 Preview 4 · Unreleased** · [← Part 1 · Export the takes in Blender](/BellsAndWhistles-Docs/future-plans/valve-gear-quick-start/)

Start here with your pack’s **Reverse**, **Neutral** and **Forward** clips and its existing wheel animation. You can use the three finished takes in the kit’s `ValveGear-Author-Starter` to follow along. The example below uses the LLW 440-19 American (A-19).

## Open Valve Gear in Unity

With Unity closed, copy **`com.alex6511.bells-and-whistles.valve-gear`** from the kit’s `Companion` folder into your [ADK project](https://github.com/giraffelab/railroader-adk/tree/dc2bd82) under `Packages`. Replace the previous companion when upgrading. Check that `package.json` sits directly inside the copied folder.

[![The B&W companion folder goes directly under Packages in the ADK project.](/BellsAndWhistles-Docs/valve-gear/a19/install.webp)](/BellsAndWhistles-Docs/valve-gear/a19/install.webp)

If an older `.tgz` package reappears after you remove the companion folder, remove that old package in **Package Manager** too.

Reopen the project in **Unity 6000.3.28f1**. If you edited this pack in Railroader, review the changes under **Railroader → Asset Packs** and use **Pull** first. Open **Railroader → Bells and Whistles → Valve Gear**.

[![Open the B&W Valve Gear window and use Refresh packs if your pack is missing.](/BellsAndWhistles-Docs/valve-gear/a19/menu.webp)](/BellsAndWhistles-Docs/valve-gear/a19/menu.webp)

## Pick your loco and clips

1. Choose **Pack** and **Locomotive**. Confirm **Model prefab** belongs to that locomotive. For the A-19 we chose `a19` and **LLW 440-19 American**.
2. Check **Ordinary driver**. This is the wheel clip B&W uses for timing. Keep the original clip, `Drivers` on this engine. If the field says **not in the AnimationMap**, [check the prefab’s driver entry](/BellsAndWhistles-Docs/future-plans/valve-gear/#the-model-or-section-setup).
3. Review the three names under the engine section you’re configuring. Click **Use these 3 takes** to fill the empty slots. If several clips match, drag the correct clip from the Project window into each slot. Verify the existing assignments too.

[![The A-19 retains Drivers in Ordinary driver. Reverse, Neutral and Forward each have their own clip.](/BellsAndWhistles-Docs/valve-gear/a19/pick.webp)](/BellsAndWhistles-Docs/valve-gear/a19/pick.webp)

<span id="sort-out-the-import-settings"></span>

## Check the four clips in the companion

Stay in **Edit Mode**. Check **Ordinary driver** and all three takes. If all four are ready, go straight to [Validate and preview](#give-it-a-spin).

<details>
<summary>The companion lists clip settings to change</summary>

Click **Set import settings**. Review the affected files before you confirm with **Set**. Other clips in the same FBX can be affected, and **Undo cannot restore these changes**. Wait for Unity to finish and check the four rows again.

[![The companion lists the affected files and the changes for each clip before you confirm.](/BellsAndWhistles-Docs/valve-gear/a19/import.webp)](/BellsAndWhistles-Docs/valve-gear/a19/import.webp)

</details>

<span id="give-it-a-spin"></span>

## Preview the blend at a fixed wheel angle

Click **Validate and preview**. Once you see **Check passed**, use **Play** inside **Valve Gear**. Stay in Unity’s Edit Mode.

[![Validate and preview checks the assignments and opens a preview for this locomotive.](/BellsAndWhistles-Docs/valve-gear/a19/validate.webp)](/BellsAndWhistles-Docs/valve-gear/a19/validate.webp)

<span id="cab-lever"></span>

<details>
<summary>“Two animations cannot move the same part” on the A-19</summary>

Click **Copy report** to identify the overlapping paths. Our first three takes shared 16 parts with the old **Reverser** clip. We gave the cab lever to that clip and the outside gear to B&W.

[![The validation report identifies the old Reverser clip and the parts it shares with each take.](/BellsAndWhistles-Docs/valve-gear/a19/overlap.webp)](/BellsAndWhistles-Docs/valve-gear/a19/overlap.webp)

In a copy of **Reverser**, we kept only the curves for `Main/Empty.175`. We assigned that copy to **Reverser** in the prefab’s **AnimationMap**. Its child `JBar.001` follows the lever.

In the [Blender selection](/BellsAndWhistles-Docs/future-plans/valve-gear-quick-start/#8-let-it-find-the-moving-parts), we excluded `Empty.175` and `JBar.001` from the takes. Use the paths from your own report. Export again and repeat **Validate and preview**.

[![Leave the two cab parts out of the takes and keep the external linkage selected.](/BellsAndWhistles-Docs/valve-gear/a19/cab.webp)](/BellsAndWhistles-Docs/valve-gear/a19/cab.webp)

</details>

[![Play turns the wheels in the companion. Drag Reverser to change the valve stroke.](/BellsAndWhistles-Docs/valve-gear/a19/preview.webp)](/BellsAndWhistles-Docs/valve-gear/a19/preview.webp)

**With the wheels turning**, move **Reverser** through neutral. The wheel should keep turning smoothly while the valve stem’s travel changes.

<details>
<summary>Watch one turn in the Unity preview</summary>

![The gold marker follows the crankpin. The teal marker follows the valve stem.](/BellsAndWhistles-Docs/valve-gear/a19/turn.gif)

</details>

**Pause and set Wheel phase to 0.25.** Move the reverser from reverse through neutral to forward. The linkage should change position while the crankpin stays put. Try half reverse and half forward too. A joint can line up at all three saved stops and still separate between them.

Toggle **Compare ordinary driver**. If the wheel jumps, compare the starting angle and direction of your takes with the original wheel clip before applying.

[![Compare ordinary driver switches between the original clip and B&W at the same wheel position.](/BellsAndWhistles-Docs/valve-gear/a19/compare.webp)](/BellsAndWhistles-Docs/valve-gear/a19/compare.webp)

The A-19’s stem traveled **75 mm** over a full turn at either end of the reverser and **11 mm** in neutral. A little movement in neutral is normal for this locomotive.

[![The A-19 stem pin at the same wheel angle in each take, with full-turn travel underneath.](/BellsAndWhistles-Docs/valve-gear/a19/unity-phase.webp)](/BellsAndWhistles-Docs/valve-gear/a19/unity-phase.webp)

<details>
<summary>Watch all three takes at the same wheel phase</summary>

![At matching wheel angles, the outside pins travel in opposite directions and the center pin moves only a little.](/BellsAndWhistles-Docs/valve-gear/a19/takes.gif)

</details>

<span id="write-it-to-the-pack"></span>

## Apply the setup to your pack

Click **Review and apply valve gear**. Check the locomotive, engine section, assignments and files in the review. Choose **Apply** and look for **Applied to the ADK source pack**.

[![Confirm the target locomotive and affected files before applying the setup.](/BellsAndWhistles-Docs/valve-gear/a19/apply.webp)](/BellsAndWhistles-Docs/valve-gear/a19/apply.webp)

If the files changed during review, click **Refresh packs**, select the locomotive again and review the current values. If Apply reports a problem, read the result before retrying. **Nothing was changed** means the files are intact. Restore any files the **Apply** message lists as unrestored. If it says the pack **was applied** but could not reload, refresh and verify the saved setup first.

## Build your pack

Click **Open Asset Packs**, select the pack you just changed and click **Build**. Wait for **Built … → ModDev**. If you need to set the destination, choose **Paths → ModDev** and select `Documents/Railroader/ModDev`.

[![Select the A-19 pack to build just that pack into ModDev.](/BellsAndWhistles-Docs/valve-gear/a19/build.webp)](/BellsAndWhistles-Docs/valve-gear/a19/build.webp)

## Try it in Railroader

<details>
<summary>Enable B&W and the locomotive pack in Railroader 0.6.3</summary>

Extract the kit’s `BellsAndWhistles-0.4.1-preview.4.zip`. Keep one `bells-and-whistles` folder in `Documents/Railroader/Mods`. Leave your own build in `ModDev`.

Open **Preferences → Features → Experimental → Allow DLL Mods**. Only allow mods you trust. Choose **Allow**, restart Railroader, open **Mods**, enable **Bells and Whistles** and the locomotive pack, then click **Apply**. The A-19 example also uses LLW Volume 2.

[![Enable the runtime and your locomotive pack after restarting Railroader.](/BellsAndWhistles-Docs/valve-gear/a19/game-setup.webp)](/BellsAndWhistles-Docs/valve-gear/a19/game-setup.webp)

</details>

**With the locomotive stopped**, move the reverser through all three positions. On No. 22, follow the short arm just ahead of the first driving wheel. As the reverser moves forward, the upper pin shifts to the right. The lower pin and the wheel stay put.

[![Follow the upper pin marked 1 and use the lower pin marked 2 as the fixed reference.](/BellsAndWhistles-Docs/valve-gear/a19/trackside.webp)](/BellsAndWhistles-Docs/valve-gear/a19/trackside.webp)

[![With the wheels stationary, the short arm tips from reverse through neutral to forward.](/BellsAndWhistles-Docs/valve-gear/a19/game-poses.webp)](/BellsAndWhistles-Docs/valve-gear/a19/game-poses.webp)

**Ease ahead.** Watch the crankpin through a full turn. The rods should stay on their pins as the gear follows the moving wheel.

<details>
<summary>Watch No. 22 roll in Railroader</summary>

![The crankpin turns with the leading driver and carries the connected rod through the wheel cycle.](/BellsAndWhistles-Docs/valve-gear/a19/rolling.gif)

</details>

The shadows in the game footage were brightened for visibility. [Still seeing only the original wheel animation?](/BellsAndWhistles-Docs/future-plans/valve-gear/#if-the-locomotive-stays-on-ordinary-gear) · [Distribute your pack](/BellsAndWhistles-Docs/future-plans/valve-gear/#6-build-test-and-distribute)
