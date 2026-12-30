---
title: "B&W valve gear · Part 2 · Set up the locomotive in Unity"
description: "Connect the three takes to the reverser in Unity. Check that the rods stay on their pins, then build your pack and try it in Railroader."
editUrl: false
---

<span id="get-the-three-takes-out-of-blender"></span>

**For Bells and Whistles (B&W) 0.4.1 and later** · [← Part 1 · Export the takes in Blender](/BellsAndWhistles-Docs/0.4.1/valve-gear-quick-start/)

Keep your original wheel animation. It tells B&W where the wheel is in each turn. You’ll connect the three takes to the reverser and check that the valve gear moves without making the wheel jump.

Start with your pack in the [Railroader Asset Development Kit (ADK)](https://github.com/giraffelab/railroader-adk/tree/dc2bd82) and the three FBX files from Part 1. Each file contains an animation clip. To practice with finished takes, use the `Author Starter` folder in the [author files](/BellsAndWhistles-Docs/0.4.1/authors/#get-the-author-files). The pictures show the Lunar Locomotive Works (LLW) 440-19 American, or A-19.

## Open Valve Gear in Unity

1. Close Unity. If you haven’t yet, download `BellsAndWhistles-v0.4.1.zip` from the [Nexus Mods page](https://www.nexusmods.com/railroader/mods/2742) and extract it. Open `For authors`, then `Companion`.
2. Copy the whole `com.alex6511.bells-and-whistles.valve-gear` folder into your ADK project’s `Packages` folder. Replace any earlier copy.
3. Open the folder you copied. You should see `package.json` right inside it. It gives the version as `0.4.1-preview.4`. That’s the right companion for B&W 0.4.1.

[![The companion folder sits directly inside Packages. Open it to find package.json.](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/install.webp)](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/install.webp)

**Did an earlier version give you a `.tgz` package?** The new folder takes its place.

4. Reopen the project in **Unity 6000.3.28f1**. If you edited your pack in Railroader, review those changes under **Railroader → Asset Packs** and click **Pull** first.
5. Back up your pack. In **Edit Mode**, open **Railroader → Bells and Whistles → Valve Gear**.

[![The Valve Gear window lists the pack, locomotive and model prefab. Click Refresh packs if yours is missing.](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/menu.webp)](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/menu.webp)

## Pick your loco and clips

1. Choose your **Pack** and **Locomotive**. Check that **Model prefab** shows the right model. If the pack is missing, click **Refresh packs**.
2. Keep the original wheel clip in **Ordinary driver**. The A-19 uses `Drivers`. The **AnimationMap** is the model’s list of named clips. If you see **not in the AnimationMap**, [check the prefab’s driver entry](/BellsAndWhistles-Docs/0.4.1/valve-gear/#the-model-or-section-setup).
3. If you see a **Configure** box for an engine section, check it for each section you want to set up.
4. Check the suggested clips for that section. Click **Use these 3 takes** to fill its empty slots. The button shows how many takes Unity found.
5. Match **Reverse**, **Neutral** and **Forward** to their clips. Check any slots that were already filled. If several clips match, drag the right one from the Project window into the slot.

[![The A-19 keeps Drivers for wheel timing. The three slots below it take the three new clips.](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/pick.webp)](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/pick.webp)

<span id="sort-out-the-import-settings"></span>

## Check the four clips in the companion

Look below **Reverse**, **Neutral** and **Forward** for **Import settings: ready**. **Ordinary driver** shows a line only if its settings need a change. If Unity lists nothing to change, [start the preview](#give-it-a-spin).

<details>
<summary>Unity lists settings to change</summary>

**Unity’s Undo cannot restore these settings.** A change can affect other clips in the same FBX file.

1. Read the files and changes above **Set import settings**.
2. Click **Set import settings**. Click **Set** only if you want all the changes.
3. Wait for Unity to finish. Check all four clips again.

[![The list above Set import settings shows which clips need changes.](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/import.webp)](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/import.webp)

</details>

<span id="give-it-a-spin"></span>

## Preview the blend at a fixed wheel angle

Stay in Unity’s **Edit Mode**. Click **Validate and preview**. Look for **Check passed**.

[![After all four clips are ready, Validate and preview checks whether B&W can play them together.](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/validate.webp)](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/validate.webp)

<span id="cab-lever"></span>

<details>
<summary>“Two animations cannot move the same part”</summary>

Click **Copy report**. Find the parts that both animations try to move. On the A-19, the old **Reverser** clip and the takes shared 16 parts. We kept the cab lever in **Reverser** and gave B&W the outside gear.

[![The report names the parts that the Reverser clip shares with the takes.](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/overlap.webp)](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/overlap.webp)

Use the names from your report. Here’s how we fixed the A-19.

1. Make a copy of **Reverser**. Keep only the animation curves for the cab lever, `Main/Empty.175`. Its child, `JBar.001`, follows it.
2. In the prefab’s **AnimationMap**, assign the copy to **Reverser**.
3. In [Blender’s Outliner](/BellsAndWhistles-Docs/0.4.1/valve-gear-quick-start/#8-let-it-find-the-moving-parts), deselect `Empty.175` and `JBar.001`. Keep the outside gear selected.
4. Export the three takes again. In Unity, click **Validate and preview**.

[![Blender lists the two cab parts you left out. Check both names before you choose Leave Them Out.](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/cab.webp)](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/cab.webp)

</details>

**First, turn the wheels.** Click **Play** inside **Valve Gear**. Drag **Reverser** from reverse through neutral to forward. The valve stem should change how far it moves while the wheels keep turning smoothly.

[![Play turns the wheels. Drag Reverser to change how far the valve stem moves.](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/preview.webp)](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/preview.webp)

<details>
<summary>Watch one wheel turn in Unity</summary>

![The gold circle follows the crankpin on the wheel. The teal circle follows the valve stem.](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/turn.gif)

</details>

**Now hold the wheel still.**

1. Click **Pause**. Set **Main body wheel phase** to **0.25**, a quarter turn. An articulated locomotive has a wheel phase for each engine section.
2. Move **Reverser** through all three stops. The linkage should move while the crankpin stays still.
3. Try halfway between neutral and each end. Watch for gaps where the rods meet the pins. A joint can fit at all three stops and still pull apart between them.
4. Turn **Compare ordinary driver** on to see the original clip. Turn it off to see B&W. If the wheel jumps, check that all three takes start at the original angle and turn the same way.

[![With playback paused, switch between the original clip and B&W. The crankpin should stay in place.](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/compare.webp)](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/compare.webp)

On the A-19, the valve stem moves **75 mm** over a full wheel turn in reverse or forward. It still moves **11 mm** in neutral. Your engine may differ.

[![The circles mark the stem pin at one wheel angle. The bars show how far it moves over a full turn.](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/unity-phase.webp)](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/unity-phase.webp)

<details>
<summary>Compare all three takes as the wheels turn</summary>

![The stem pins in reverse and forward move in opposite directions. The pin in neutral moves much less.](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/takes.gif)

</details>

<span id="write-it-to-the-pack"></span>

## Apply the setup to your pack

1. Click **Review and apply valve gear**.
2. Check the locomotive, engine section, clips and files. If anything looks wrong, click **Cancel**.
3. Click **Apply**. Look for **Applied to the ADK source pack**.

[![The review lists the files Unity will change and the clips it will use.](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/apply.webp)](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/apply.webp)

<details>
<summary>Apply stopped or the pack failed to reload</summary>

| What happened | What to do |
| --- | --- |
| The files changed during review. | Click **Refresh packs**. Select the locomotive and check the new values before trying again. |
| The message says **Nothing was changed**. | Your files are intact. Fix the problem in the message and try again. |
| The message names **Kept file** beside a file Unity couldn’t put back. | The kept file is the old version. It’s in your pack folder, and Unity doesn’t show it. [Put the right version back](/BellsAndWhistles-Docs/0.4.1/valve-gear/#pack-files-cannot-be-read-or-written) before trying again. |
| Unity applied the changes but couldn’t reload the pack. | Your changes are saved. Fix the problem in the message. Then click **Refresh packs** and select the locomotive again. |

</details>

## Build your pack

1. Click **Open Asset Packs** and select the pack you just changed.
2. If you need to set the output folder, choose **Paths → ModDev** and select `Documents/Railroader/ModDev`.
3. Click **Build**. Wait for **Built … → ModDev**.

[![Select your locomotive pack and click Build to send that pack to ModDev.](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/build.webp)](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/build.webp)

## Try it in Railroader

<details>
<summary>Turn on B&W and your pack in Railroader 0.6.3</summary>

1. Copy the `bells-and-whistles` folder from `BellsAndWhistles-v0.4.1.zip` into `Documents/Railroader/Mods`. Keep one copy there. Leave your own build in `ModDev`.
2. B&W uses a dynamic-link library (DLL) to run code. Only allow mods you trust. Open **Preferences → Features → Experimental → Allow DLL Mods**. The message in Unity calls this setting **Allow Unsafe DLL Mods**.
3. Choose **Allow** and restart Railroader.
4. Open **Mods**. Enable **Bells and Whistles** and your locomotive pack. The A-19 also needs LLW Volume 2. Click **Apply**.

[![Keep B&W in Mods and your build in ModDev. Restart the game before enabling both.](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/game-setup.webp)](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/game-setup.webp)

</details>

**At a stop**, move the reverser from reverse through neutral to forward. The wheels should stay still. On No. 22, find the short arm just ahead of the first driving wheel.

[![Pin 1 is at the top of the arm. Watch it move relative to pin 2 at the bottom.](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/trackside.webp)](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/trackside.webp)

From this side, the upper pin moves to the right. The lower pin stays still.

[![In reverse the upper pin sits left of the lower pin. In forward it sits almost directly above it.](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/game-poses.webp)](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/game-poses.webp)

**Ease ahead.** Follow the crankpin for one full turn. The rods should stay on their pins.

If you need to tell which animation is running, [check the wheel angle and the blend in the game](/BellsAndWhistles-Docs/0.4.1/valve-gear/#check-which-animation-is-running).

<details>
<summary>Watch No. 22 roll in Railroader</summary>

![The crankpin turns with the first driving wheel. The rod stays on the pin through the turn.](/BellsAndWhistles-Docs/0.4.1/valve-gear/a19/rolling.gif)

</details>

We brightened the shadows in the game footage so you can see the gear.

[Only the original wheel animation plays](/BellsAndWhistles-Docs/0.4.1/valve-gear/#if-the-locomotive-stays-on-ordinary-gear) · [Distribute your pack](/BellsAndWhistles-Docs/0.4.1/valve-gear/#6-build-test-and-distribute)
