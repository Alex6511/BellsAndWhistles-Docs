---
title: Hook up your loco’s valve gear in Unity
description: Start with a finished loco. Follow the A-19 through the Valve Gear window, build the pack and check it in Railroader.
---

**B&W 0.4.1 Preview 4 · Unreleased** · [Get the kit and ADK](/BellsAndWhistles-Docs/future-plans/valve-gear-quick-start/#what-you-need) · [Upgrading?](/BellsAndWhistles-Docs/future-plans/valve-gear-quick-start/#you-used-an-earlier-kit)

Wheels already turning? Let’s hook up the reverser. We’ll use the **LLW 440-19 American**. Tap any picture to zoom.

[Got the three FBXs? Jump to Unity](#open-valve-gear-in-unity) · [Companion installed? Pick your clips](#pick-your-loco-and-clips)

## Get the three takes out of Blender

Work on a copy. With the [add-on installed](/BellsAndWhistles-Docs/future-plans/valve-gear-quick-start/#1-install-the-add-on), hit **N → Valve Gear**.

[![Pick the reverser. Store reverse, neutral and forward. Set one turn, then click Select Moving Parts.](/BellsAndWhistles-Docs/valve-gear/a19/blender.webp)](/BellsAndWhistles-Docs/valve-gear/a19/blender.webp)

<details>
<summary>What we changed on the A-19</summary>

[![Both Drivers tracks stay on. Cylinder.090 copies the reverser’s local X rotation with Replace and both spaces set to Local Space.](/BellsAndWhistles-Docs/valve-gear/a19/tracks.webp)](/BellsAndWhistles-Docs/valve-gear/a19/tracks.webp)

We muted the other tracks. This shaft needed **Copy Rotation** so it would follow the lever. Already moves with yours? Skip that bit.

</details>

[![Use the Takes folder inside your pack. Hit Export Three Takes and look for Reverse.fbx, Neutral.fbx and Forward.fbx.](/BellsAndWhistles-Docs/valve-gear/a19/export.webp)](/BellsAndWhistles-Docs/valve-gear/a19/export.webp)

Check the notes. Watch the stem slide through its guide at all three settings.

## Open Valve Gear in Unity

Close Unity. Copy the **whole folder** from the kit’s `Companion` into your project’s `Packages`.

[![Open com.alex6511.bells-and-whistles.valve-gear inside Packages. Look for package.json right there.](/BellsAndWhistles-Docs/valve-gear/a19/install.webp)](/BellsAndWhistles-Docs/valve-gear/a19/install.webp)

[![The A-19 pack has its prefab, the old cab clip and a Takes folder with the three FBXs.](/BellsAndWhistles-Docs/valve-gear/a19/ready.webp)](/BellsAndWhistles-Docs/valve-gear/a19/ready.webp)

Reopen Unity. Go to **Railroader → Bells and Whistles → Valve Gear**.

[![Hit Refresh packs if you just added yours. On the A-19, look for LLW 440-19 American under Locomotive.](/BellsAndWhistles-Docs/valve-gear/a19/menu.webp)](/BellsAndWhistles-Docs/valve-gear/a19/menu.webp)

## Pick your loco and clips

[![Match the pack, loco and prefab. Keep Drivers as the ordinary driver, check the three filenames and click Use these 3 takes.](/BellsAndWhistles-Docs/valve-gear/a19/pick.webp)](/BellsAndWhistles-Docs/valve-gear/a19/pick.webp)

**Ordinary driver** is your old wheel clip. [Missing?](/BellsAndWhistles-Docs/future-plans/valve-gear/#the-model-or-section-setup) Empty take slot? Drag the matching clip onto it.

## Sort out the import settings

[![Check the file names, look over the changes, then choose Set import settings and confirm with Set.](/BellsAndWhistles-Docs/valve-gear/a19/import.webp)](/BellsAndWhistles-Docs/valve-gear/a19/import.webp)

Check **Ordinary driver** too. Skip this step only if there’s nothing to change. Check every file before you hit **Set**. **Undo won’t put these settings back.**

## Give it a spin

[![Each take says Import settings ready. Choose Validate and preview, then look for Check passed.](/BellsAndWhistles-Docs/valve-gear/a19/validate.webp)](/BellsAndWhistles-Docs/valve-gear/a19/validate.webp)

<details>
<summary>Got “Two animations cannot move the same part”?</summary>

[![The first A-19 export shared 16 parts with the old Reverser clip. Copy report lists the parts.](/BellsAndWhistles-Docs/valve-gear/a19/overlap.webp)](/BellsAndWhistles-Docs/valve-gear/a19/overlap.webp)

We copied the old **Reverser** clip, kept only the curves for `Main/Empty.175` and used that copy for **Reverser** in the prefab’s **AnimationMap**. Its child `JBar.001` follows along.

[![In Blender, Ctrl+click Empty.175 and JBar.001 to leave 69 selected. Hit Export Three Takes, check the names, choose Leave Them Out, then export again.](/BellsAndWhistles-Docs/valve-gear/a19/cab.webp)](/BellsAndWhistles-Docs/valve-gear/a19/cab.webp)

The old clip gets the cab lever. The takes get the outside rods. **Both changes matter.** Your parts may have different names. Back in Unity, validate again.

[Other warnings](/BellsAndWhistles-Docs/future-plans/valve-gear/#mistakes-that-are-easy-to-make)

</details>

[![Use Play inside Valve Gear and drag Reverser. Try reverse, neutral and forward.](/BellsAndWhistles-Docs/valve-gear/a19/preview.webp)](/BellsAndWhistles-Docs/valve-gear/a19/preview.webp)

<details>
<summary>Watch one turn in the Unity preview</summary>

![Gold tracks the crankpin around the wheel. Teal tracks the pin sliding back and forth on the valve stem.](/BellsAndWhistles-Docs/valve-gear/a19/turn.gif)

</details>

[![Pause at a quarter turn. Tick Compare ordinary driver for the old clip and untick it for your takes.](/BellsAndWhistles-Docs/valve-gear/a19/compare.webp)](/BellsAndWhistles-Docs/valve-gear/a19/compare.webp)

[![At the same wheel position, the stem pin on the A-19 travels 75 mm in reverse, 11 mm in neutral and 75 mm in forward over a full turn.](/BellsAndWhistles-Docs/valve-gear/a19/unity-phase.webp)](/BellsAndWhistles-Docs/valve-gear/a19/unity-phase.webp)

<details>
<summary>Watch the three A-19 takes side by side</summary>

![All three wheels are at the same point in the turn. The outside pins move in opposite directions while the middle pin barely moves.](/BellsAndWhistles-Docs/valve-gear/a19/takes.gif)

</details>

White boiler in Unity? The A-19 gets its paint, stack and headlight in Railroader. The little wheels up front load separately, too.

Try halfway, too. We saw the little lubricator arm miss its pin by up to **2.2 mm** there. It stayed within **0.019 mm** at the three saved stops.

## Write it to the pack

[![Choose Review and apply valve gear. Check the loco and the files before clicking Apply. Cancel backs out.](/BellsAndWhistles-Docs/valve-gear/a19/apply.webp)](/BellsAndWhistles-Docs/valve-gear/a19/apply.webp)

Stay in **Edit Mode**. If a file changed, hit **Refresh packs**, pick your loco and check the new numbers before you hit **Apply** again.

## Build your pack

[![After Apply, open Asset Packs. Click your pack under ADK, then Build. Build ADK Packs builds everything.](/BellsAndWhistles-Docs/valve-gear/a19/build.webp)](/BellsAndWhistles-Docs/valve-gear/a19/build.webp)

Wait for **Built … → ModDev**. [Need to set the path?](/BellsAndWhistles-Docs/future-plans/valve-gear-quick-start/#19-build-your-pack)

## Try it in Railroader

[![Install the kit runtime in Mods, allow trusted DLL mods, restart and enable Bells and Whistles and your loco pack.](/BellsAndWhistles-Docs/valve-gear/a19/game-setup.webp)](/BellsAndWhistles-Docs/valve-gear/a19/game-setup.webp)

In **Preferences → Features**, look under **Experimental**. Turn on **Allow DLL Mods** for trusted mods, choose **Allow** and restart. Open **Mods**, tick both packs and hit **Apply**.

The game picks up your pack from **ModDev**. This A-19 also needs **LLW Volume 2** for the tender and fittings.

Place your loco and keep it still. On the A-19, zoom in just ahead of the first big wheel.

[![The A-19 in Railroader. Check the paint and both pairs of wheels on the lead truck, then zoom in on the rods.](/BellsAndWhistles-Docs/valve-gear/a19/daylight.webp)](/BellsAndWhistles-Docs/valve-gear/a19/daylight.webp)

**Missing the little wheels up front?** Check the wheelsets on the lead truck. In this A-19 export, the scale on PilotTruck went from 100 to 1. The wheels kept their old scale. They came out a hundred times too small. Match the wheel size to your original pack.

[![Find the short arm ahead of the wheel. Follow the top pin marked 1 and use the lower pin marked 2 as a reference.](/BellsAndWhistles-Docs/valve-gear/a19/trackside.webp)](/BellsAndWhistles-Docs/valve-gear/a19/trackside.webp)

Go **reverse → neutral → forward**. Watch the top pin move while the bottom one stays put.

[![Three close-ups from the same spot. The top pin shifts right as the short arm straightens up. The lower pin stays put.](/BellsAndWhistles-Docs/valve-gear/a19/game-poses.webp)](/BellsAndWhistles-Docs/valve-gear/a19/game-poses.webp)

Now ease ahead. Follow the pin on the big wheel for a full turn. Watch where the rods meet it.

<details>
<summary>Watch No. 22 roll in Railroader</summary>

![The A-19 creeps ahead. The rods ride around with the crankpin while both small wheels stay on the rail.](/BellsAndWhistles-Docs/valve-gear/a19/rolling.gif)

</details>

We brightened the shadows in these game shots. [Still getting the old motion?](/BellsAndWhistles-Docs/future-plans/valve-gear/#if-the-locomotive-stays-on-ordinary-gear)
