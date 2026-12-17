---
title: "Valve gear: from your locomotive to the game"
description: "Quick start for locomotive authors: export three takes from Blender, set them up in Unity, and see the valve gear follow the reverser in Railroader. Development documentation, subject to change."
---

:::caution[B&W 0.4.1 Preview 4 is still in development. It hasn’t been released.]
:::

You record one full turn of the wheels three times: with the reverser at full reverse, in the middle, and at full forward. Each recording is called a **take**. In the game, Bells and Whistles blends the three takes to match the reverser.

1. [In Blender](#part-1-export-the-three-takes-from-blender): 10 steps. You show the add-on three positions of your reverser, and it exports the takes.
2. [In Unity](#part-2-set-up-the-valve-gear-in-unity): 9 steps. The companion puts the takes into your pack, and you build it.
3. [In the game](#part-3-see-it-in-the-game): 4 steps. You move the reverser, and the valve gear follows.

**Prefer pictures?** [Follow the numbered Unity screenshots and watch the A-19 in motion](/BellsAndWhistles-Docs/future-plans/valve-gear-a19/).

**You used an earlier kit?** Read [what to do first](#you-used-an-earlier-kit), then come back.

## What you need

- Railroader 0.6.3 or later.
- The [Railroader ADK](https://github.com/giraffelab/railroader-adk/tree/dc2bd82) with Unity 6000.3.28f1.
- Your locomotive's pack, open in the ADK. Its wheels and rods already turn in the game. If you changed it in the game's editor since, open **Railroader → Asset Packs**, choose the pack and click **Pull** first. No **Pull** button? Then there is nothing to fetch.
- Your locomotive's Blender file, with a **rigged valve gear**: you turn one part, and the rods and levers of the valve gear move with it. That part is called the **reverser** here. It can be the lift shaft, a bone, or an empty that you named `Reverser`.
- Blender. The pictures show Blender 5.3.1.
- The developer kit, unzipped. You don't have one? [Ask for preview access](https://github.com/Alex6511/BellsAndWhistles-Docs/issues/new?title=Valve+gear+preview+access).

**No rigged valve gear yet?** Wheels and rods that only play a recorded animation are not enough. Start with [Valve gear: rig it in Blender](/BellsAndWhistles-Docs/future-plans/valve-gear-rig/). It is 22 short steps for the first rod and 16 for each further one, 10 for a side rod and 17 for a part that slides. You do it once for each locomotive. Then come back here.

These steps are for a locomotive with one set of drivers. For two or more, read [Articulated locomotives](/BellsAndWhistles-Docs/future-plans/valve-gear/#articulated-locomotives) as well.

**Want to see it work first?** The kit holds a small practice model with finished takes. Unzip the file that begins with `ValveGear-Author-Starter` and follow the `Practice steps.txt` in it. Then come back here with your own locomotive.

## Part 1: Export the three takes from Blender

The kit's Blender add-on does this with you. It needs no bake, and your parts and their animation stay as they are. Prefer to do it yourself? See [Export the takes by hand](/BellsAndWhistles-Docs/future-plans/valve-gear/#export-the-takes-by-hand).

### 1. Install the add-on

In Blender, open **Edit → Preferences → Add-ons**. Click the arrow at the top right, choose **Install from Disk** and pick `bw_valve_gear_takes.zip` from the kit. Don't unzip it. The add-on is now in the list with a tick, and you can close the window. You do this once.

![The Add-ons page with Bells and Whistles Valve Gear Takes ticked](/BellsAndWhistles-Docs/valve-gear/blender-add-on-installed.png)

### 2. Open the Valve Gear tab

Open your locomotive's Blender file. With the mouse over the 3D view, press **N**, then click the **Valve Gear** tab at the right edge.

![The practice model with the Valve Gear Takes panel beside it](/BellsAndWhistles-Docs/valve-gear/blender-panel-opened.png)

### 3. Show it your reverser

Click your reverser: the part that moves the valve gear when you turn it. If it is a bone, click it in **Pose Mode**. Then press **Use "…" as Reverser**; the button shows the name of your part.

Does its name already stand under **1. Reverser Part**? Then go on with step 4.

![The empty Reverser selected, and the button Use Reverser as Reverser in the panel](/BellsAndWhistles-Docs/valve-gear/blender-reverser-clicked.png)

### 4. Store full reverse

In the panel, under the reverser's name, change **Rotation X** until the reverser stands at the end of its travel for backing up: where the valve gear reaches its stop, or the reverser lever the end of its quadrant. On the practice model that is -10°. For axles along Y, it is **Rotation Y**. Press **Store Reverse**.

![The practice model at full reverse: the lift shaft is turned, and the rod and the lever follow](/BellsAndWhistles-Docs/valve-gear/blender-turn-reverser.png)

**Does your reverser slide instead of turn?** Then change its **Location** in the **Item** tab, and go back to the **Valve Gear** tab for the button.

Not sure which end is reverse? Take one. If the valve gear later stands at reverse when you drive forward, store the two ends the other way round and export again.

### 5. Store the middle

In the same field, turn the reverser to the middle (neutral). Press **Store Neutral**.

![The practice model with the reverser in the middle](/BellsAndWhistles-Docs/valve-gear/blender-middle.png)

### 6. Store full forward

Turn the reverser to the other end; that is usually the same angle with the other sign. Press **Store Forward**. With **Show** you can look at each position again. Save your file: the three positions are saved with it.

![The practice model at full forward](/BellsAndWhistles-Docs/valve-gear/blender-full-forward.png)

### 7. Set the timeline to one full turn

In the timeline, set **Start** and **End** to the frames of one full wheel turn, for example 0 and 60. Use the same turn as in your existing wheel animation. On the last frame, the wheels stand as on the first. The add-on checks this for you before it exports, and it names the right frames if **Start** or **End** is wrong.

![The timeline with Start 0 and End 60](/BellsAndWhistles-Docs/valve-gear/blender-timeline.png)

### 8. Let it find the moving parts

Press **Select Moving Parts**. The add-on selects every part of your model that the wheels or the reverser move, and the parts that these hang on, such as `Main` in the picture. If it took a part that has another animation, such as a truck's wheels, hold **Ctrl** and click it in the Outliner to take it out. Leave **Only Selected Parts** on.

![The moving parts of the practice model selected and named, with Main at the bottom](/BellsAndWhistles-Docs/valve-gear/blender-moving-parts.png)

**When the panel says, for example, "2 notes below", read them under Notes before you export.**

- It left out your helpers, such as `Reverser` and `Rod pin`: that is right, the game doesn't need them.
- A part leans or leaves its pin: press **Open the Repair**. The export works either way, but the joints open in the game.

Further down, under **Selected Parts**, the panel lists every selected part. Parts without motion are in the list when moving parts hang on them.

The reverser now stands at full forward. Look at the joints while the wheels turn, as in [steps 19 to 21 of the rig page](/BellsAndWhistles-Docs/future-plans/valve-gear-rig/#19-turn-the-wheels).

### 9. Choose your pack's folder

Click the folder beside **Folder**. In the ADK project, under `Assets/AssetPacks`, open your pack's folder with a double click, then press **Select Directory**.

![The panel with the pack's folder under Folder](/BellsAndWhistles-Docs/valve-gear/blender-folder.png)

### 10. Export

Press **Export Three Takes**. If it stops to flag missing parts, check the list.

- Missed a part? Click **Select Moving Parts**.
- Another clip handles those parts? Click **Leave Them Out**. The add-on remembers that choice for this setup.

Export again. To bring an excluded part back later, select it and finish a successful export with **Only Selected Parts** on.

The panel names the three files it wrote: `Reverse.fbx`, `Neutral.fbx` and `Forward.fbx`. If it names a problem instead, follow what it says and press the button again.

![The panel after the export, with the three file names](/BellsAndWhistles-Docs/valve-gear/blender-exported.png)

**Your model used other export settings?** The add-on uses **Y Forward**, **Z Up** and **FBX Units Scale**, as in Railroader's guide. Go on with them if you don't remember yours: the check in step 16 tells you if they differ. You change them under **Model Export Settings**.

## Part 2: Set up the valve gear in Unity

### 11. Install the companion

The companion is the kit's Unity tool. It is a folder that you copy.

1. Close Unity.
2. Copy the folder `com.alex6511.bells-and-whistles.valve-gear` from the kit's folder `Companion` into the folder `Packages` of your ADK project. When Windows asks, replace the files. `package.json` lies directly in that folder.
3. Open the project again.

[Picture · Where the companion folder goes](/BellsAndWhistles-Docs/future-plans/valve-gear-a19/#open-valve-gear-in-unity)

Upgrading from a tarball? Copying the folder is enough. If you later delete that folder and the old package comes back, remove it in Unity’s **Package Manager** too.

### 12. Open the companion

Choose **Railroader → Bells and Whistles → Valve Gear**. The **Valve Gear** window opens.

[Picture · Where to find Valve Gear](/BellsAndWhistles-Docs/future-plans/valve-gear-a19/#open-valve-gear-in-unity)

### 13. Choose your locomotive

Choose your pack under **Pack** and your locomotive under **Locomotive**. The line **Ordinary driver** shows the wheel animation you already have. If it says **not in the AnimationMap**, see [The model or section setup](/BellsAndWhistles-Docs/future-plans/valve-gear/#the-model-or-section-setup).

[Picture · Check the pack, loco and ordinary driver](/BellsAndWhistles-Docs/future-plans/valve-gear-a19/#pick-your-loco-and-clips)

### 14. Assign the takes

The window lists the takes that it found in your pack. Click **Use these 3 takes**.

[Picture · Match all three takes](/BellsAndWhistles-Docs/future-plans/valve-gear-a19/#pick-your-loco-and-clips)

### 15. Set the import settings

Stay in **Edit Mode**. Check **Ordinary driver** and all three takes. No changes listed? Go to step 16. Otherwise click **Set import settings** and check the files. These changes can affect other clips in the same FBX. **Undo won’t put them back.** Click **Set**, let Unity reimport and check the list again.

[Picture · Check the import changes](/BellsAndWhistles-Docs/future-plans/valve-gear-a19/#sort-out-the-import-settings)

### 16. Check the takes

Click **Validate and preview**. The window says that the check passed, and a preview of your locomotive opens. If it lists problems: [Mistakes that are easy to make](/BellsAndWhistles-Docs/future-plans/valve-gear/#mistakes-that-are-easy-to-make).

[Picture · Find the check result](/BellsAndWhistles-Docs/future-plans/valve-gear-a19/#give-it-a-spin)

### 17. Watch it move

Click **Play** inside **Valve Gear**. Leave Unity’s big Play button alone. Drag **Reverser** from one end to the other. The wheels keep turning, and the valve gear changes its stroke. Drag in the preview to turn it, and use the mouse wheel to zoom.

[Picture · Compare reverse and forward](/BellsAndWhistles-Docs/future-plans/valve-gear-a19/#give-it-a-spin)

### 18. Write it into your pack

Click **Review and apply valve gear**. Check the locomotive and the list of files in the window, then click **Apply**. The window then says **Applied to the ADK source pack**.

File changed since you opened the review? Click **Refresh packs**, pick your loco and check the new values before you try again. If you hit Unity’s Play button, go back to Edit Mode and open a fresh review.

[Picture · Review the files before you hit Apply](/BellsAndWhistles-Docs/future-plans/valve-gear-a19/#write-it-to-the-pack)

### 19. Build your pack

Click **Open Asset Packs**. Click your pack in the list, then click **Build**. The button **Build ADK Packs**, which stands there before you choose, builds every pack of the project. If Unity asks for a ModDev path, click **Paths**, set **ModDev** to `Documents/Railroader/ModDev`, and build again. The first build can take several minutes; the line at the bottom then says **Built … -> ModDev**.

![The Asset Packs window with the line Built bwpractice/bw-blender-import-practice to ModDev at the bottom](/BellsAndWhistles-Docs/valve-gear/unity-asset-packs-built.png)

## Part 3: See it in the game

### 20. Install Bells and Whistles

Unzip the kit's file that begins with `BellsAndWhistles-`. Copy its `bells-and-whistles` folder into `Documents/Railroader/Mods`. If an older copy is there, remove that first.

### 21. Allow the mod

Open **Preferences → Features**. Under **Experimental**, turn on **Allow DLL Mods**. Only allow mods you trust. Choose **Allow**, then restart Railroader.

### 22. Switch on both mods

On the main menu, open **Mods**. Enable **Bells and Whistles** and your locomotive pack, then hit **Apply**. The game finds your pack in `ModDev` by itself, so you don't copy it.

### 23. Move the reverser

Load a save and place your locomotive. Move the reverser: the valve gear moves with it. If it stays still: [If the locomotive stays on ordinary gear](/BellsAndWhistles-Docs/future-plans/valve-gear/#if-the-locomotive-stays-on-ordinary-gear).

## You used an earlier kit

Do these first, then go on with [step 1](#1-install-the-add-on).

1. **In the game:** delete the old `bells-and-whistles` folder from `Documents/Railroader/Mods`. If you have an old `bw-valve-gear-practice` folder there, delete that too.
2. **In Unity:** replace the companion that you have, whatever its number. [Step 11](#11-install-the-companion) shows how. Your clip assignments, profiles and pack files stay.
3. **A pack you already set up:** open it in the companion and do steps 16 to 19 again. You can keep your takes. Older exports may need this step before the gear will move in Railroader 0.6.3.

The [A-19 walkthrough](/BellsAndWhistles-Docs/future-plans/valve-gear-a19/) uses a separate example pack. The kit does not include the LLW locomotive.

## It moves. What next?

- [Look at it at half gear](/BellsAndWhistles-Docs/future-plans/valve-gear/#4-preview-both-inputs-before-exporting), and at other settings between the takes.
- [Set up an articulated locomotive](/BellsAndWhistles-Docs/future-plans/valve-gear/#articulated-locomotives), with three takes for each set of drivers.
- [Share your pack](/BellsAndWhistles-Docs/future-plans/valve-gear/#6-build-test-and-distribute) with players. Choose there whether it also loads [without Bells and Whistles](/BellsAndWhistles-Docs/future-plans/valve-gear/#bw-parts-in-this-pack).
