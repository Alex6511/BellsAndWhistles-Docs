---
title: "Optional practice · Rigging the example valve gear"
description: "Make the valve gear of your locomotive follow a reverser in Blender, one action at a time, with the practice model as the example."
editUrl: false
---

This optional exercise shows how one control, the **reverser**, can move a locomotive’s rods and levers together. That link between the control and the moving parts is the **rig**.

| Your starting point | Where to begin |
| --- | --- |
| A locomotive with working valve gear | [Part 1 of Bells and Whistles (B&W) setup](/BellsAndWhistles-Docs/0.4.1/valve-gear-quick-start/) |
| A teaching rig from the author files | Follow the practice steps below. |

## What you need

Pick a starting file. The two practice files are in the `For authors` folder of `BellsAndWhistles-v0.4.1.zip`, which you get from the [Nexus Mods page](https://www.nexusmods.com/railroader/mods/2742). They open in **Blender 4.5 or later**. Save a copy before you edit a file.

| To practise | Open |
| --- | --- |
| The reverser, first rod and lever | `ValveGear-Rig-Practice.blend`. The wheels turn, but the outside gear still needs a rig. |
| The two joints in Part 3 | `ValveGear-Rig-Practice-2.blend`. Its first rod and lever already move. |
| The same steps on your own model | Your Blender file with turning wheels. Select each moving rod or lever in turn. Only the part you picked should light up. |

An **empty** marks a point without adding a visible part. A **bone** controls how a part moves. A **constraint** tells one part how to follow another. These helpers let you keep your original names, parents, origins and wheel animation.

The pictures show Blender 5.3.1.

## Part 1: The reverser

### 1. Open a copy of your file

1. Open your working copy. Go to a frame where every pin sits in its hole. This is usually the first frame.
2. Keep the timeline on that frame until step 19.
3. Press **Numpad 3** for the right side or **Ctrl+Numpad 3** for the left. Without a number pad, choose **View → Viewpoint**.

If the wheels look round in this view, your axles run along X as they do here. If they look round in **Numpad 1** instead, your axles run along Y. Swap **Numpad 1** and **Numpad 3** in the steps below and use Y where they say X.

**Keep the mouse over the 3D view whenever you press a key.** Over the Outliner, **Tab** does nothing.

![The practice model from the side, with the wheel, the rod, the lever and the lift shaft named](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-01-parts.png)

**On the left side your view is mirrored.** What lies right in a picture lies left for you. Up stays up.

![The practice model with the lift shaft turned by 10 degrees, seen from the right and from the left](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-01-left.png)

### 2. Put the 3D cursor in the lift shaft's bearing

The **lift shaft** is the shaft that raises and lowers the valve gear. Its bearing is the end that stays in place.

1. Click the lift shaft and press **Tab**.
2. Press **1**, so that a click takes points.
3. Zoom in until you see the edge of the bearing's hole.
4. Press **Alt+A** to select nothing.
5. Hold **Alt** and click that edge: the ring around the hole lights up. The near ring and the far one will both do.
6. Press **Shift+S** and choose **Cursor to Selected**.
7. Press **Tab** again.

No hole there? Any ring around the same middle will do. Does another part cover the hole? Look from the other side: **Ctrl+Numpad 3** shows the left, **Numpad 3** the right.

The red and white 3D cursor now stands in the middle of the hole. Use the same steps for each pin.

![The ring around the bearing's hole selected, and then the 3D cursor in its middle](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-02-bearing.png)

### 3. Add the reverser

Choose **Add → Empty → Arrows**. Press **F2** and name it `Reverser`.

![The empty Reverser on the bearing of the lift shaft](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-03-reverser.png)

### 4. Let the lift shaft follow it

Click the lift shaft in the Outliner. In the **Constraints** tab of the Properties editor, choose **Add Object Constraint → Child Of**. Set **Target** to `Reverser` and click **Set Inverse**. The part stays where it is.

![The Constraints tab's icon, Target and Set Inverse marked](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-04-child-of.png)

### 5. Try it

Click `Reverser` in the Outliner. In the **Object** tab, the orange square above **Constraints**, set **Rotation X** to 10: the lift shaft turns in its bearing, and the other parts do not follow yet. Set it back to 0.

![The lift shaft at minus 10 and at 10 degrees](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-05-try.png)

## Part 2: A rod and its lever

Most valve gears repeat one thing: a rod hangs on a pin that already moves, and swings a lever. You lay one bone along the lever and one along the rod, and the parts then follow their bones.

Take the rod that hangs on the wheel first. Its lever gets the first bone, the rod the second.

### 6. Add the first bone

Click the part that carries the lever, here the lift shaft. Put the 3D cursor in its hole that the lever swings on, as in step 2; here that is the hole at the other end. Then choose **Add → Armature**, press **F2** and name it `Lever rig`. One bone appears and points up. If you can't see its tip, press **Home**.

![One bone standing on the lever's pivot and pointing up](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-06-first-bone.png)

### 7. Put the cursor on the next pin

Put the 3D cursor in the hole where the lever and the rod meet. Click the rod, and go on as in step 2.

![The rod in Edit Mode, the ring around its hole selected, and the 3D cursor in the middle](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-07-joint.png)

### 8. Bring the bone's tip there

Click `Lever rig` in the Outliner, move the mouse over the 3D view and press **Tab**. Click the ball at the tip of the bone. Press **Shift+S**, choose **Selection to Cursor**, and press **Tab** again.

![The bone before and after its tip moved to the cursor](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-08-tip.png)

### 9. Put the cursor on the pin that drives the rod

Click the part that the pin belongs to, often the wheel, and go on as in step 2. Click the round edge of the pin's end in place of a hole. Any ring on it will do.

![The wheel in Edit Mode, a ring on the end of the pin selected, and the 3D cursor in the middle](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-09-wheel-pin.png)

### 10. Add the second bone

1. Click `Lever rig` in the Outliner, move the mouse over the 3D view, press **Tab**, and click the same tip again.
2. Press **E**, move the mouse a little, and click. A second bone appears.
3. Press **Shift+S** and choose **Selection to Cursor**. Stay in this mode until step 13.

![The second bone before and after its tip moved to the cursor](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-10-second-bone.png)

### 11. Bring both bones to one depth

The holes lie at different depths, so the bones lean. From the side you can't see that.

1. Press **Numpad 1** to look from the front.
2. Press **A** to select both bones.
3. Press the full stop key, the one among the letters and not on the number pad. Choose **Median Point**.
4. Press **S**, **X**, **0** and **Enter**. The bones now stand in one upright line.
5. Go back to the side view of step 1.

The bones may now lie beside your parts; that does no harm.

![Seen from the front: before, the bones lean; after, they stand in one line](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-11-one-depth.png)

### 12. Name the bones

Click the middle of the bone along the lever, press **F2** and type `Lever`. Do the same for the other one: `Rod`.

![The bone Rod selected, with its name at the top left](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-12-names.png)

### 13. Add `Rod pin`

1. Click the tip of the bone `Rod`, at the wheel. Press **Shift+S**, choose **Cursor to Selected**, and press **Tab**.
2. Choose **Add → Empty → Plain Axes**, press **F2** and name it `Rod pin`.

![The empty Rod pin on the tip of the bone Rod](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-13-mark.png)

### 14. Hang `Rod pin` on the part that carries the pin

In the Outliner, click `Rod pin`, then hold **Ctrl** and click the part that carries the pin, here the wheel. With the mouse over the 3D view, press **Ctrl+P** and choose **Object (Keep Transform)**. `Rod pin` now sits below the wheel: click the small arrow beside the wheel to see it.

![The small arrow beside Wheel marked, and Rod pin below it Wheel in the Outliner](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-14-outliner.png)

### 15. Let the rod hold its pin

1. Click `Lever rig` in the Outliner. Switch to **Pose Mode** in the menu at the top left of the 3D view, and click the bone `Rod`.
2. Open the **Bone Constraints** tab, the last icon, with a bone on it. Choose **Add Bone Constraint → Inverse Kinematics**.
3. Set **Target** to `Rod pin` and **Chain Length** to 2. The bone turns yellow.

The rod now always reaches its pin. You see it when the wheels turn, in step 19. Switch back to **Object Mode**.

![The yellow bone Rod, and the Bone Constraints tab with its icon, Target and Chain Length marked](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-15-inverse-kinematics.png)

### 16. Fasten the lever

Click the lever in the Outliner and add a **Child Of** constraint, as in step 4. Set **Target** to `Lever rig` and **Bone** to `Lever`. The lever jumps away; **Set Inverse** puts it back.

![The lever after Bone was set, and back in its place after Set Inverse](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-16-lever.png)

### 17. Fasten the rod

Do the same for the rod, with **Bone** set to `Rod`.

![The rod back in its place on its bone](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-17-rod.png)

### 18. Hang the pair on the lift shaft

Leave the reverser at 0. In the Outliner, click `Lever rig`, hold **Ctrl** and click the part that carries the lever's pivot, here the lift shaft. Press **Ctrl+P** and choose **Object (Keep Transform)**, as in step 14. `Lever rig` now sits below that part; the small arrow beside it shows it.

Does the pivot stay in place when the reverser turns? Then skip this step.

![The small arrow beside Lift shaft marked, and Lever rig below it in the Outliner](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-18-outliner.png)

## Part 3: Two other joints

Does your valve gear have neither of these two? Go on with [step 19](#19-turn-the-wheels). To practise them, open `ValveGear-Rig-Practice-2.blend` from `For authors`: parts 1 and 2 are done there.

Does it have yet another joint, such as a block in a curved link? [Tell us which one](https://github.com/Alex6511/BellsAndWhistles-Docs/issues/new).

For both lists: look from the side, set the reverser to 0 and go to the first frame.

### A rod between two pins that both move already

An example is the side rod between two wheels. Both pins move without the rod's help, and their distance stays the same.

1. Put the 3D cursor on one of the two pins, as in step 9. Either one will do.
2. Choose **Add → Empty → Plain Axes**, press **F2** and name it `Side rod 1`.
3. Hang it on the part that carries this pin, as in step 14.
4. Put the 3D cursor on the other pin.
5. Add another empty and name it `Side rod 2`.
6. Hang it on the part that carries that pin.
7. Click `Side rod 1` in the Outliner. In the **Constraints** tab, choose **Add Object Constraint → Locked Track** and set **Target** to `Side rod 2`.
8. Set **Track Axis** to **Z** and **Locked Axis** to **X**. For axles along Y, set **Locked Axis** to **Y**. `Side rod 1` turns; that is right.
9. Click the rod in the Outliner and add a **Child Of** constraint. Set **Target** to `Side rod 1` and click **Set Inverse**.
10. Go on with [step 19](#19-turn-the-wheels).

![A side rod between two wheels with its two empties, at frames 0 and 15](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-two-pins.png)

### A part that slides

An example is a valve stem that slides in its guide, pushed by a rod. The rod hangs on a pin that already moves.

Hide `Lever rig` with the eye beside it in the Outliner. Here is where the two new bones will lie.

![The bones Valve rod and Guide line on the valve rod and the valve stem, at frames 0 and 15](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-slide.png)

1. Click the sliding part and press **Tab**. Hold the middle mouse button and move the mouse until you see the part's free end.
2. Put the 3D cursor in the middle of that end: do the lines 2 to 7 of step 2, and click its round edge in place of a hole.

   ![The free end of the valve stem seen at an angle, its round edge selected, and the 3D cursor in the middle](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-slide-end.png)

3. Go back to the side view. The cursor is in place. Choose **Add → Armature**, press **F2** and name it `Stem rig`.
4. Click the red valve rod. Put the 3D cursor in the hole where it meets the stem, as in step 2.
5. Click `Stem rig` and bring the bone's tip there, as in step 8. The bone now lies along the line on which the part slides. As the stem slides towards its free end, the bone gets shorter. Leave enough length that the two ends never meet. If they meet, the rod can come off its pin in [step 19](#19-turn-the-wheels). See [An end comes off its pin](#an-end-comes-off-its-pin).
6. Click the green lever. Put the cursor on its pin at the other end of the red rod. Click `Stem rig` and add the second bone, as in step 10.
7. Bring both bones to one depth, as in step 11. These bones lie flat. From the front you see them end on, one behind the other.
8. Name the first bone `Guide line` and the second one `Valve rod`, as in step 12.
9. Add an empty on the tip of the bone `Valve rod`, as in step 13, and name it `Valve rod pin`. Hang it on the part that carries the pin, as in step 14.
10. Let the bone `Valve rod` hold its pin, as in step 15: click `Stem rig` first, and set **Target** to `Valve rod pin` and **Chain Length** to 2. The flat bone along the rod turns yellow. Stay in **Pose Mode**.
11. Click the bone `Guide line`. Switch from **Bone Constraints** in the picture of step 15 to **Bone** (the green bone). Open the **Inverse Kinematics** panel there and set **IK Stretch** to 1. Drag through the timeline. `Guide line` gets longer and shorter. It may still swing.
12. In the same panel tick **Lock IK X**, **Lock IK Y** and **Lock IK Z**. Drag again. The bone changes length but now stays on the line of the stem. Go back to the first frame and switch to **Object Mode**.
13. Click the rod in the Outliner and add a **Child Of** constraint. Set **Target** to `Stem rig` and **Bone** to `Valve rod`, and click **Set Inverse**.

    **Does the guide move when you turn the reverser?** If it does, skip lines 14 to 16 and use [the short list](#moving-guide). For a moving guide, if you already did line 14, select the sliding part and remove its **Child Of** targeting `Stem rig` with the **X** on the constraint. Keep the rod's constraint. If the guide stays still, as in the practice file, continue with line 14.

14. Click the sliding part in the Outliner and add a **Child Of** constraint. Set **Target** to `Stem rig` and **Bone** to `Valve rod` here too: the rod's end carries the part along its line. The part may jump away. The next line puts it back.
15. Switch off **X**, **Y** and **Z** beside **Rotation**, and the three beside **Scale**. Then click **Set Inverse**. If you forget to switch them off, the part swings with the rod.
16. Leave `Stem rig` where it is: the guide stands still. Don't hang it on the lift shaft.
17. Go on with [step 19](#19-turn-the-wheels).

#### Moving guide

Use this short list in place of lines 14 to 16. Here the lift shaft carries the guide. The cross marks the empty you will add at the joint.

![The guide turns with the lift shaft at minus and plus ten degrees. Stem pin stays at the joint between rod and stem.](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-moving-guide.svg)

1. Hang `Stem rig` on the part that carries the guide, here the lift shaft, as in step 18.
2. Hide `Stem rig` with its eye in the Outliner. Both bone ends disappear. Click the valve rod and put the cursor in its hole at the stem as in line 4. Show `Stem rig` again.
3. Choose **Add → Empty → Plain Axes** and name it `Stem pin`.
4. Hang `Stem pin` on `Stem rig`, as in step 14.
5. Click `Stem pin` in the Outliner and add the constraint **Copy Location**. Set **Target** to `Stem rig` and **Bone** to `Valve rod`. The empty may shift a little in depth to meet the bone. Leave it there.
6. Click the sliding part in the Outliner and add a **Child Of** constraint. Set **Target** to `Stem pin` and click **Set Inverse**. Leave **Rotation** and **Scale** on. Go on with [step 19](#19-turn-the-wheels).

## Part 4: Check it

### 19. Turn the wheels

In the Outliner, close the eye beside each rig still showing, including `Stem rig`. Zoom in on one end of the rod until its hole fills about a quarter of the view, and drag through the timeline. Do the same at its other end. Both ends stay on their pins for the whole turn, and a part that slides stays in its guide. A gap you can see at this zoom is too much. Does an end come off? See [An end comes off its pin](#an-end-comes-off-its-pin).

**For a sliding part**, watch the stem and the valve rod even if the add-on gives no warning. Return to the first frame with the reverser at 0 before changing anything.

- The stem swings with the rod on a fixed guide? Check the six switches in [line 15](#a-part-that-slides).
- It slips off the guide's line? Check the three locks in line 12. If it happens when you turn the reverser, check that the rig follows the guide's carrier and the stem has just one **Child Of**, targeting `Stem pin` on a [moving guide](#moving-guide).
- The stem stands still while the rod moves? In line 14 the bone must be `Valve rod`. On a moving guide check that same bone in **Copy Location** on `Stem pin`.
- A gap opens at either pin? Start with [An end comes off its pin](#an-end-comes-off-its-pin).

![The rod at frames 0, 15, 30 and 45 of one turn](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-19-side.png)

### 20. Look from the front

Press **Numpad 1**, zoom in on the lever or the stem and drag through the timeline again. The lever stays upright. The flat valve rod and stem start end on. Watch their ends as the wheels turn. Neither end should move sideways relative to the other. A lean shows best about half a turn from the first frame.

Do they lean? See [A rod or a lever leans](#a-rod-or-a-lever-leans).

![Frame 30 seen from the front, with an upright line beside the lever: right, the lever follows the line; wrong, it leans away from it](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-20-front.png)

### 21. Turn the reverser

Return to the side view from step 1. On either practice model, set **Rotation X** to −10°. Drag through the timeline. Repeat at +10°.

On your own model, use the two limits of travel. Stop where the gear meets its stop or the lever reaches the end of its quadrant. If neither applies, stop just before two parts touch.

With the timeline paused, moving `Reverser` should move the valve gear while the wheels stay still. Throughout the turn, both rod ends should stay on their pins.

![The same frame with the reverser at minus 10 and at 10 degrees](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-21-reverser.png)

### 22. Save, and go on with the next rod

Set the reverser back to 0, go to the first frame and save. For another rod and lever repeat steps 6 to 21. For another sliding part repeat [its list](#a-part-that-slides) and steps 19 to 21. Give each armature and empty its own name, such as `Stem rig 2`, `Valve rod pin 2` and `Stem pin 2`. Bone names such as `Guide line` can repeat in another armature. Its pin can sit on any part that already moves, also on a lever that you have just rigged.

For the other side of the locomotive, do step 4 with its lift shaft and the same `Reverser`, then steps 6 to 21. Add an L to each new name, such as `Lever rig L` and `Rod pin L`. Do both sides hang on one lift shaft? Then begin with step 6.

![The finished side with its bones](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-22-finished.png)

## Repairs

<!-- The Blender add-on opens the next two headings. Keep their words, so that their addresses stay. -->

### A rod or a lever leans

**For a sliding part**, use `Stem rig` for `Lever rig`, `Guide line` for the bone `Lever`, `Valve rod` for `Rod` and `Valve rod pin` for `Rod pin`. When you set the inverses, click the sliding part first, then the valve rod. Leave the green lever alone.

Seen from the front, a rod or a lever leans when its bones are not at one depth. Its joints then open while the wheels turn. The bone names here are those of this page: `Lever` along the lever, `Rod` along the rod. For axles along Y, see [step 1](#1-open-a-copy-of-your-file).

1. **Set the reverser to 0.**
2. **Go to the first frame.** Every pin must sit in its hole there. Leave both alone until the repair is done.
3. Show the rod's armature, here `Lever rig`, with its eye in the Outliner.
4. Click it in the Outliner.
5. Move the mouse over the 3D view and press **Numpad 3** for the side view, or **Ctrl+Numpad 3** for the left side.
6. Press **Tab**.
7. Press **Alt+A** to select nothing.
8. Click the middle of the bone `Rod`.
9. Hold **Shift** and click the middle of the bone `Lever`. Both are lit.

   ![Both bones lit, seen from the side](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-repair-1.png)

10. Press **Shift+H**. All other bones hide, also those of the other side. If the armature has only these two, nothing changes.
11. Press **Numpad 1** for the front view.
12. Press the full stop key, the one among the letters and not on the number pad. Choose **Median Point**.
13. Press **S**, **X**, **0** and **Enter**. The two bones now stand in one upright line. Flat bones line up end on.

    ![The two bones seen from the front, leaning before and upright after](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-repair-2.png)

14. Go back to the side view.
15. Click the tip of the bone `Rod`, at the pin that drives it.
16. Press **Shift+S** and choose **Cursor to Selected**.
17. Press **Alt+H** to show the other bones again.
18. Press **Tab**.
19. In the Outliner, click the empty that the rod reaches for, here `Rod pin`.
20. With the mouse over the 3D view, press **Shift+S** and choose **Selection to Cursor**.
21. Click the lever in the Outliner (for a sliding part, click the stem instead).
22. In its **Constraints** tab, click **Set Inverse**. A part that has jumped aside goes back to its place. Often you see nothing move; that is right too.
23. Do the same for the rod: click it in the Outliner, then click **Set Inverse**.
24. Press **Numpad 1** and drag through the timeline: check for sideways movement as in [step 20](#20-look-from-the-front).

**Came here from the add-on?** Press **Select Moving Parts** again: the note that these joints open is gone. Then export again.

### An end comes off its pin

**For a sliding part**, first check [lines 10 to 12](#a-part-that-slides). A missing **IK Stretch** can look like a rod that cannot reach. Check the stem's motion against [step 19](#19-turn-the-wheels) and try the whole turn again at both reverser settings after each fix.

If a gap remains, use `Stem rig` for `Lever rig`, `Guide line` for the bone `Lever`, `Valve rod` for `Rod` and `Valve rod pin` for `Rod pin`. Set the inverses on the stem and the valve rod. Leave the green lever alone.

Look at the bones:

1. **Set the reverser to 0.**
2. **Go to the first frame.** Every pin must sit in its hole there.
3. Show the rod's armature, here `Lever rig`, with its eye in the Outliner.
4. Move the mouse over the 3D view and press **Numpad 3** for the side view, or **Ctrl+Numpad 3** for the left side.
5. Zoom in on the bones. For a stem, `Guide line` runs from its free end to the eye, then `Valve rod` runs to the driving pin. For a lever, `Lever` must run from the hole that the lever swings on to the hole where it meets the rod. `Rod` must run from there to the pin that drives the rod.

The ball at a bone's end covers the hole. Check all three ends. For the start of `Guide line`, use the round edge at the far end of the stem as in [lines 1 and 2](#a-part-that-slides). Starting at the near edge can leave too little length when the stem slides towards that end.

1. Hide the armature with its eye.
2. Put the 3D cursor in the hole, or on the pin, where this end belongs, as in [step 2](#2-put-the-3d-cursor-in-the-lift-shafts-bearing).
3. Show the armature again and zoom in on that end. The cursor shows through the bone. Its cross must stand in the middle of the ball.

**The cross stands beside the middle?** Then the end is beside its hole. The 3D cursor already marks the right place. Bring the end there:

1. Click the armature in the Outliner.
2. With the mouse over the 3D view, press **Tab**.
3. Press **Alt+A** to select nothing.
4. Click the middle of the bone `Rod`.
5. Hold **Shift** and click the middle of the bone `Lever`. Both are lit.

   ![Both bones lit, seen from the side](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-repair-1.png)

6. Press **Shift+H**. All other bones hide, also those of the other side. If the armature has only these two, nothing changes.
7. Click the ball at the end that is beside its hole.
8. Press **Shift+S** and choose **Selection to Cursor**.
9. Press **A** to select the two bones again.
10. Press **Numpad 1** for the front view.
11. Press the full stop key, the one among the letters and not on the number pad. Choose **Median Point**.
12. Press **S**, **X**, **0** and **Enter**. The two bones now stand in one upright line. Flat bones line up end on.

    ![The two bones seen from the front, leaning before and upright after](/BellsAndWhistles-Docs/0.4.1/valve-gear/rig-repair-2.png)

13. Go back to the side view.
14. Click the tip of the bone `Rod`, at the pin that drives it.
15. Press **Shift+S** and choose **Cursor to Selected**.
16. Press **Alt+H** to show the other bones again.
17. Press **Tab**.
18. In the Outliner, click the empty that the rod reaches for, here `Rod pin`.
19. With the mouse over the 3D view, press **Shift+S** and choose **Selection to Cursor**.
20. Click the lever in the Outliner (for a sliding part, click the stem instead).
21. In its **Constraints** tab, click **Set Inverse**. A part that has jumped aside goes back to its place. Often you see nothing move; that is right too.
22. Do the same for the rod: click it in the Outliner, then click **Set Inverse**.
23. Press **Numpad 1** and drag through the timeline: check for sideways movement as in [step 20](#20-look-from-the-front).

**Does `Guide line` shrink to a point?** Move its start farther along the same line, beyond the free end if needed. In Edit Mode select just its starting ball and press **G** then **Y** for a stem along Y. Move away from the eye and click. Continue from line 9 above and check again at both ends of the reverser's travel.

**All ends are in their holes and the rig still cannot reach?** Try a smaller turn of the reverser:

1. Turn the reverser back a little from one end of its travel.
2. Drag through the whole turn. Do this until the ends stay on their pins.
3. Do the same at the other end of its travel.
4. Use these two places as the ends. With the add-on, press **Store Reverse** and **Store Forward** again there.

Does an end come off even with the reverser at 0? For a rod and lever, check their lengths and pin positions. For a stem, recheck the sliding part in [step 19](#19-turn-the-wheels) before changing the model.

**Came here from the add-on?** Press **Select Moving Parts** again and repeat steps 19 to 21. Export when the joints hold and the stem follows its guide.

## It moves. What next?

- [Export the takes with the B&W Blender add-on](/BellsAndWhistles-Docs/0.4.1/valve-gear-quick-start/).
- [See how a real locomotive is put together](/BellsAndWhistles-Docs/0.4.1/valve-gear/#check-the-parenting-in-blender), the Lunar Locomotive Works (LLW) 440-19 American.
- [Connect a lubricator or another moving link](/BellsAndWhistles-Docs/0.4.1/valve-gear/#connect-a-lubricator-or-another-moving-link) to the valve gear.
