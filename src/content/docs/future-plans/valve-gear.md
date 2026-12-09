---
title: Valve gear authoring proposal
description: Review the proposed three-cycle valve gear workflow and Railroader ADK companion planned for Bells and Whistles 0.4.0, subject to change.
---

:::caution[Planned for 0.4.0 — always subject to change]

This is an **author-review proposal for Bells and Whistles 0.4.0**. All future plans are subject to change, including the target version, scope, field names, menu names, and timing.

The valve-gear developer kit pairs **B&W 0.4.0-preview.1** with the **0.4.0-preview.3 editor companion**. The walkthrough below also applies to the **0.4.1-preview.2 combined kit**, which includes the 0.4.0-preview.5 editor companion, starter 1.0.2 and practice locomotives 1.0.1. It replaces the 0.4.1-preview.1 combined kit, which included the preview.3 companion. Use the runtime packaged with your kit.

**Editor companion 0.4.0-preview.5 replaces preview.3 and preview.4.** Preview.4 fixed one error in the Unity companion. See [If the companion stops on an empty setting](#if-the-companion-stops-on-an-empty-setting). Preview.5 keeps that fix and explains each clip check: what is wrong, where, and how to fix it. See [Fix a check the companion reports](#fix-a-check-the-companion-reports). Every step on this page applies to all three versions. The older companions run the same checks with shorter messages.

:::

The proposed feature would let you animate valve gear from both **driver rotation** and **reverser position**. You would bake three complete cycles, assign them in a companion ADK window, and preview the blend before building your locomotive pack.

| Target | Proposal |
| --- | --- |
| B&W release | **0.4.0**, subject to change |
| Railroader | **0.6.3 or later**. The tester runtime was checked against Steam build 26740326. |
| Authoring environment | [Official ADK revision dc2bd82](https://github.com/giraffelab/railroader-adk/tree/dc2bd82) with **Unity 6000.3.28f1**. |
| Model types | Conventional steam locomotives and separate engine sections on articulated locomotives |
| Author input | Three baked cycles per engine section and its existing ordinary driver animation |
| Players | The locomotive pack; B&W would enable variable valve gear when available. Players would not install the editor companion. |

## Before you start the preview

Ask your preview contact for `BellsAndWhistles-0.4.0-preview.1-Developer-Kit.zip`, or [request valve gear preview access](https://github.com/Alex6511/BellsAndWhistles-Docs/issues/new?title=Valve+gear+preview+access). Unzip the kit and choose the file for your task.

| Task | File |
| --- | --- |
| Configure and preview your locomotive in the ADK | `com.alex6511.bells-and-whistles.valve-gear-0.4.0-preview.3.tgz`, or the preview.4 or preview.5 tarball if you were sent one |
| Try the optional Blender lesson with an editable project | `ValveGear-Author-Starter-1.0.2.zip` |
| Try variable gear in Railroader with an equipped locomotive | `BellsAndWhistles-0.4.0-preview.1.zip` |

For a ready-built conventional and articulated locomotive, extract `ValveGear-Practice-Locomotives-1.0.1.zip` into the game home's `Mods` folder. To enable variable gear, install the kit runtime in the same `Mods` folder, keep one copy of B&W, enable **Allow Unsafe DLL Mods**, restart Railroader and enable the packs. The native manifest shows **0.4.0**. See the runtime's `Build.json` for the **preview.1** revision. Install the companion tarball only in Unity.

**Already exported with preview.2 or earlier?** Railroader 0.6.3 removed the startup lookup used by older exports. Install the **preview.3, preview.4 or preview.5** companion, reopen the editable locomotive pack, and restore or reselect its clips. Run **Validate and preview → Review and apply to pack → Apply**, build the pack again, and distribute that new build. Apply writes the current lookup and updates the minimum game dependency to `rr/game >=0.6.3` or preserves a compatible stricter requirement. If Apply flags a conflicting game pin, review it before changing support for your pack. The recordings can be reused.

**Check existing packs before baking.** Open your pack's `Info.json` and look in `dependencies.required`. If it already requires `alex6511/bells-and-whistles`, the companion stops at **Review and apply to pack**. Keep the dependency when another feature or Relay import needs it. Use the included practice pack to try the workflow. Automatic export in this preview supports packs that can load with B&W absent.

### Choose your starting point

**First locomotive:** use the Author Starter to build a single-engine practice pack from one wheel action. You need Blender 4.5, the starter ZIP and the editor companion tarball listed above. Unzip the starter outside Unity. Follow the steps below in order.

**Existing locomotive:** start with an editable ADK pack whose ordinary wheels already animate. If you have in-game definition edits, [bring those into the ADK first](#3-configure-the-adk-companion). Use your own pack, prefab and ordinary clip at the checkpoint below. Then follow [Prepare and bake your model](#1-prepare-and-bake-your-model).

1. Open a fresh copy of the [official Railroader ADK used for this kit](https://github.com/giraffelab/railroader-adk/tree/dc2bd82) in the Unity editor named in its `ProjectSettings/ProjectVersion.txt`. In **Window → Package Management → Package Manager**, choose **+ → Install package from tarball** and select the companion `.tgz`.
2. For the starter, create `Assets/AssetPacks` if necessary. Copy `ADK/bw-blender-import-practice` **and its adjacent `.meta` file** from the starter into that folder. If the destination pack already exists, keep it and use a fresh project. Unity needs the supplied metadata to resolve the prefab and its ordinary clip.
3. Open **Railroader → Bells and Whistles → Valve Gear**, click **Refresh packs**, select **bw-blender-import-practice → Blender Valve Gear Practice**, and check **Configure Main body**. **Ordinary driver** must resolve to `OrdinaryDrivers`. With your own pack, select its locomotive and confirm its existing driver resolves. If it shows **missing from map**, fix the ordinary clip on the prefab before baking.
4. For the starter, continue with [Bake your first three takes](#bake-your-first-three-takes). The `Takes` folder includes finished recordings for comparison. The exercise below builds with your own exports.

### Bake your first three takes

1. Open `Blender/ValveGearPractice.blend`. On the object **Driver**, the **Drivers** action turns the wheel once from frame **0** to **60**. Scrub to frame **15**. In Object Mode select **Reverser** and open **N → Item → Transform**. Changing its X rotation should move the hanger while the wheel stays at that frame.
2. Work in a disposable copy. Set **Reverser → Rotation X** to **−25°** for reverse. Select **Driver**, **CrankPin**, **LiftShaft**, **HangerPivot** and **EccentricLink**. Press **F3 → Bake Action**. Choose **Object**, frames **0–60**, **Frame Step 1**, **Visual Keying**, and the **Location**, **Rotation** and **Scale** channels. Enable **Clear Constraints** in this copy. Leave **Clear Parents**, **Overwrite Current Action** and **Clean Curves** off.
3. Select **Mechanism** and those five descendants. Export **FBX** with **Selected Objects**, **Y Forward**, **Z Up**, **FBX Units Scale** and **Apply Transform** off. Enable animation, set **Sampling Rate 1** and **Simplify 0**, and turn off **NLA Strips** and **All Actions**. Save as `Reverse.fbx` in a new folder outside the starter.
4. Reopen the original blend for each remaining take. Repeat at **0°** for `Neutral.fbx` and **+25°** for `Forward.fbx`. These angles belong to this rig. Keep the same frames and wheel direction in all three.
5. In the Unity Project window create `Fresh` inside `Assets/AssetPacks/bw-blender-import-practice`. Drag your three new FBXs there. [Import the cycles](#2-import-the-cycles-and-map-engine-sections), naming each clip **Reverse**, **Neutral** or **Forward** to match its file. Keep the supplied ordinary driver in place. Then [assign the clips and build your first pack](#assign-and-build-one-locomotive).

## What worked on the A-19

The model author confirmed in-game that variable valve gear worked on the **LLW 440-19 American** with a separate prototype for Railroader **0.6.2**, LLW Volume 2 **0.5.3** and B&W **0.3.0**. The add-on supplied the three baked clips and blended them at the locomotive’s existing driver animation input. Wheel position selected the point in each cycle. The reverser selected the blend. The ordinary driver clip remained available for fallback.

### What the practice pack verified in the ADK

**Current kit, December 3, 2026.** The preview.3 companion and preview.1 runtime were checked with the official ADK at `dc2bd82` and Unity 6000.3.28f1.

| Check | Result |
| --- | --- |
| Conventional and articulated authoring | 1,836 section poses checked across preview, export and cleanup. |
| Blender starter 1.0.2 | 366 preview poses checked. The built bundle retained the ordinary, reverse, neutral and forward clips. |
| Production animation driver in Unity | 911 section poses, 16 reattachments and eight external graph destructions checked, including rollback and cleanup. |
| Exported startup scripts | The fresh practice, companion-authored and starter packs each passed with the provider absent, older, disabled, unavailable and ready. |

First-time human usability, live gameplay and multiplayer acceptance remain open for this kit.

**Companion preview.4, December 9, 2026.** Automated batch tests ran the preview.4 companion in clean copies of the official ADK at `dc2bd82` with Unity 6000.3.28f1.

| Check | Result |
| --- | --- |
| A tester’s locomotive definition that stopped preview.3 | Loaded. All 19 of its other animation references were kept. |
| Empty body, component parent and driver animation settings | Each case loaded. A missing driver animation stays unassigned, so validation reports it. |
| Conventional and articulated authoring | 1,836 section poses checked across preview, export and cleanup. |
| Blender starter 1.0.2 | Passed from the delivered starter and again from its four loose FBX files. |

The production animation driver and exported startup script checks above were not repeated for preview.4. The runtime in the kit is unchanged. The tester’s own Unity project was not available, so the test used that locomotive’s definition file. First-time human usability, live gameplay and multiplayer acceptance remain open.

**Companion preview.5, December 9, 2026.** Automated batch tests ran the preview.5 companion the same way, with clips broken on purpose.

| Check | Result |
| --- | --- |
| A take with no closing frame | Reported once for the take, with the part count, the largest gap and the frame range to bake. |
| One drifting part | The part is named with its gap. The message does not suggest a missing closing frame. |
| A take that lacks a part, or keys an extra one | The message says which takes key the part and which do not. |
| Loop Time off, a rig that is not Generic, a part missing from the ordinary driver clip, a conflict with another animation | Each message names the file or part and gives the fix. |
| Same result as preview.4 | Each of these cases passed or failed exactly as it did under the preview.4 check. |
| Position limit below a scaled parent | With parent scales of 1, 0.01 and 100, a 0.3 mm gap on the model passed and a 1 mm gap failed. |
| The tester’s locomotive definition, authoring and Blender starter checks | Repeated with the same results as preview.4. |

The window itself was not opened on screen in these tests. The test read the problem list and the **Copy report** text from the window’s data. The position limit was tested with scaled parents built in Unity, not with an FBX exported in centimetres. No author’s own takes were available. The production animation driver and exported startup script checks were not repeated; the runtime in the kit is unchanged.

**Earlier authoring evidence (November 2026).** The following results used the preview.2 companion and the earlier ADK.

An automated headless editor test in a clean official Railroader ADK (Unity **6000.3.26f1**) previewed one complete wheel turn on both original practice locomotives at full reverse, half reverse, neutral, half forward and full forward. It checked independent front and rear wheel speeds on the articulated engine and compared each section with its ordinary driver animation. The ADK built both locomotives into one player pack. The test reopened the pack and checked each section’s exported clips.

A second test started with a one-sided Blender practice rig with one wheel action (`Drivers`) and one control empty (`Reverser`). Blender **4.5.16** reopened the ordinary, reverse, neutral and forward FBXs and checked every frame of the wheel turn. The same four FBXs went into a clean official ADK with Unity **6000.3.26f1**. The companion previewed **366 poses** without changing the source prefab. The ADK built the player pack and the test reopened its bundle to check the exported clips.

The model-author gameplay report covers the separate A-19 prototype. Testing on the actual Virginian AE also remains open.

## Starting with one wheel animation

A **clip** is a recording of how parts move. If you already have one working wheel animation and a reverser control in Blender, you have the starting material. For the A-19 demonstration, the author supplied that original rig. The three recordings used by the demonstration were made afterwards.

Imagine filming the same side of the engine three times. Leave the wheels at the same starting angle for each take. Put the reverser in reverse, turn the wheels once, and record the wheels and rods together. Repeat with the reverser in the middle, then in forward. In Blender, **baking** saves the positions and rotations from each take so the game can play it. You animate the wheels once and reuse that wheel action for all three recordings. Keep the original wheel animation as well.

| What you already have | What you make in Blender | What you choose in the ADK |
| --- | --- | --- |
| One wheel revolution and a way to set the exterior gear | Three complete recordings of that revolution, each at a different gear setting | Drag each recording to its matching **Reverse**, **Neutral**, or **Forward** box |
| A working ordinary driver clip | Keep that clip in your locomotive | The tool reads **Ordinary driver** from the pack automatically |

If you only have the original imported wheel clip in Unity, go back to the source rig. A clip with the gear fixed in one position contains no recording of what your linkage does at the other two settings. You can reuse three finished clips from a sister locomotive if they line up on its model through a whole turn.

**Players use one pack.** A player with compatible B&W can see the variable gear. A player without it should see the same locomotive with its ordinary wheel and rod animation. The companion is an authoring tool. Players should never need it.

## What the three cycles mean

### Bake drivers and valve gear together

**Each of the three exported clips would contain both the driver rotation and the valve gear motion for one complete revolution.** You would reuse the same driver rotation in all three, with the reverser held at a different setting for each bake.

The wheels, rods, and valve gear can remain separate meshes or bones in your source rig. “Together” means their motion is recorded in the same clip; you do not need to join the objects, build three rigs, or hand-animate the wheel rotation three times. Separate actions or controls in your source project are fine if each final bake contains the complete assembly.

| Exported clip | Driver motion to include | Valve gear motion to include |
| --- | --- | --- |
| Forward | One complete revolution | Motion with the reverser held at full forward |
| Neutral | The same complete revolution | Motion with the reverser held centered |
| Reverse | The same complete revolution | Motion with the reverser held at full reverse |

For example, at 25% of the cycle, each driver must be at the **same crank angle in all three clips**, preserving the model's left/right quartering. The reverser-dependent valve gear poses would differ. That alignment lets the blend change the gear setting while keeping the wheels aligned.

**Neutral is still a moving cycle.** Wheels and connected rods must turn when the locomotive rolls in neutral. Forward, neutral, and reverse name the **reverser setting**, not the direction or speed of clip playback. Bake all three with the same reference direction of wheel rotation; the locomotive's actual wheel motion would determine whether they are sampled forwards or backwards.

### How the cycles would be used

For example, with the reverser halfway toward forward, the proposal blends neutral and forward equally. All clips are sampled at the same wheel phase:

| Reverser | Reverse weight | Neutral weight | Forward weight |
| --- | --- | --- | --- |
| -1 | 1 | 0 | 0 |
| -0.5 | 0.5 | 0.5 | 0 |
| 0 | 0 | 1 | 0 |
| 0.5 | 0 | 0.5 | 0.5 |
| 1 | 0 | 0 | 1 |

Wheel phase and reverser position are independent inputs: **wheel motion chooses the point in the cycle; the reverser chooses the blend between cycles**. Moving the reverser while stopped should reposition the gear at the current wheel angle. Rolling backwards with the reverser forward should follow the wheels' actual motion.

While the feature is active, the blended cycles would animate the complete driver assembly. The existing ordinary driver clip would be retained for fallback, rather than playing over the same bones at the same time. You would not set up a drivers-only animation and a separate valve-gear animation to compete over those bones.

## 1. Prepare and bake your model

### Connect a lubricator or another moving link

Start with the part that drives the link on your locomotive. For example, a rod may connect the valve gear to a lever on a lubricator. When changing the reverser changes that rod’s stroke, include the linkage in all three wheel recordings.

1. **Follow both pins.** In Blender, pick one wheel frame. Find the pin on the moving gear and the pin on the lever it drives. Move the reverser while watching both. Then scrub the wheel through one full turn.
2. **Connect the moving parts.** For a rigid attachment, parent it to the moving part that carries it. For a rod between two moving pins, use a joint or constraint that keeps each end on its pin. If you animate the parts directly, key their positions and rotations at each setting instead. Use the pivots and axes from your model.
3. **Record the visible motion.** Bake the wheels, rod and lever together at full reverse, neutral and full forward. Use the same wheel angle on the first frame of every take. Include any moving parent that carries a child mesh. For constrained parts, record the motion *after* Blender evaluates the constraints.
4. **Check the exported clips.** Play each take on the intended model. Pause at the same crank angle and compare the lever position. Try a second angle, then watch both rod ends for a whole revolution. Check that they stay on their pins, including where the loop restarts.

B&W blends the poses in those recordings. The control names, parenting and constraints you use in Blender can differ from the A-19 example below. Keep your ordinary wheel clip so players can still see the original motion with B&W disabled.

For a second locomotive variant, select its own definition and model in the companion. Reuse clips only after checking all three on that variant. A shared clip name can still point to parts with different pivots or proportions.

### Check the parenting in Blender

Open a working copy of the `.blend`. In the Outliner, expand the engine section and trace two paths. Starting at a driving wheel, find the crank pins that turn with it. Starting at the exterior lift shaft, find the pins that carry the valve-gear hangers. Turning the reverser should lift or lower those hangers while the axle stays put. The rods that span moving pins usually need a constraint or a rigged joint to keep both ends connected.

Here is the relevant part of the **LLW 440-19 American** Outliner. Indentation means *is a child of*. The names identify parts on this model only.

```text
Main
├── Driver1                      driving axle
│   └── axle and eccentric pins  turn with the wheel
├── Reverser                     control empty
│   ├── Reversing Yoke.001
│   └── Cylinder.094
└── Cylinder.090                 exterior lift shaft
    ├── Empty.019                hanger pivot on one side
    │   └── Armature.002
    └── Empty.032                hanger pivot on the other side
        └── Armature.005
```

On the A-19 the reverser empty and lift shaft are **siblings**. Their origins lie along the same transverse shaft axis at different positions across the locomotive. Rotating the empty carries its yoke with it. The hanger pivots inherit rotation from the other sibling. For the prototype we kept those parents and made the lift shaft take the chosen reverser angle during the bake. In the source rig, each hanger armature’s two eccentric rods already had inverse kinematics (IK) targets at pins on the driving axle. That gives a rod one end carried by the linkage and a target for its wheel end. We preserved this arrangement and baked the resulting rod poses.

On a new object rig, put the shaft’s origin on its physical bearing. Place a hanger pivot at each lift-arm pin. To attach a loose pivot, select it first in Object Mode, Shift-select the shaft last, then use **Ctrl-P → Object (Keep Transform)**. Repeat on the other side. Locate each wheel-side target at its crank pin and parent it to the rotating wheel or eccentric. Aim or constrain the rod bones to those targets. If your rig already makes these parts follow the correct pins, keep its parents and constraints. [Blender object parenting](https://docs.blender.org/manual/en/4.5/scene_layout/object/editing/parent.html)

**Check your own rig at a fixed wheel frame.** Move the reverser between its endpoints and watch a hanger pivot on each side. Then hold the reverser and scrub the drivers through a turn. The crank pins should orbit the axle, the hangers should carry the links, and the rod ends should meet their pins throughout. If only the cab handle or upper reversing arm responds, follow the Outliner to the parent that actually carries the exterior pivots.

If that shaft needs a control, one Blender option for aligned local axes is a **Copy Rotation** constraint on the shaft. Target the reverser empty, enable the shaft axis only, and choose **Replace**. Check the constraint at a fixed wheel frame. On the A-19, the parented reverser and shaft can use **Local Space** for both target and owner. On the axis-aligned Blender practice rig, the reverser empty has no parent. Using Local Space for both left the shaft still. **World Space** for that target and **Local Space** for the shaft made the hanger follow the reverser. Verify the pivot, neutral position and direction on your own rig. A shaft already parented to a rotating control inherits its rotation. Adding the same rotation a second time can double its travel. Keep the established output hierarchy so the ordinary driver clip and all three new clips bind to the same paths. [Blender Copy Rotation options](https://docs.blender.org/manual/en/4.5/animation/constraints/transform/copy_rotation.html)

### Bake one wheel revolution at each reverser setting

1. **Protect the ordinary driver action.** Save a working copy for the bake. Find one complete revolution of the existing drivers, including the matching end pose. For a cycle on frames 0–60, frames 0 and 60 show the same crank position after one full turn. Keep the frame rate, range, starting crank angle, rotation direction and left/right quartering for all three passes.
2. **Hold the reverser while the drivers play.** Use the rig’s full-forward position. If a separate action animates the reverser empty, sample its endpoint, then mute its rotation curve or strip in the working copy and set the empty to that local angle. Leave the driver action and linkage constraints active. Scrub from start to end and verify that the setting holds. On the A-19 the three local X settings were **+25° forward, 0° neutral and −25° reverse**. Determine direction from your own rig and control mapping.
3. **Bake the moving parts on both sides.** In Pose Mode, select the bones that move the wheels and gear. Use **F3 → Bake Action**, choose **Pose** and **Only Selected Bones**, and enable **Visual Keying** to record the motion produced by constraints. Set the start and end of your revolution and **Frame Step 1**. Include the transform channels your linkage uses, including scale for rods that stretch. Leave **Clear Parents** and **Overwrite Current Action** off.

   If separate objects or empties also carry motion, bake them in a second pass. Switch to **Object Mode**, select those objects, and choose **Object** as the only **Bake Data** option. Use the same held angle, frame range and Visual Keying. Blender 4.5’s selected-bone bake skips separate empties even if you also tick Object. If the first bake changes how the rig moves, make the second pass from the intact working copy and use both sets of baked actions together for this setting. [Blender Bake Action](https://docs.blender.org/manual/en/4.5/editors/nla/editing/strip.html#bake-action)
4. **Repeat from the same source rig.** Make fresh passes at neutral and full reverse. Starting each from the intact source keeps the previous bake from driving the next one. Bake every ordinary driver property and the same exterior gear properties in each pass, including properties held constant for that setting. Cab controls and brakes keep their own tracks.
5. **Play each bake by itself.** In a disposable export copy, isolate the baked actions and disable source drivers, constraints or NLA tracks that would apply the same motion again. Scrub through a full turn and across the loop seam. Compare forward, neutral and reverse at the same quarter-turn frame. The crank pins should coincide across the three takes, while the gear should show the three settings. In neutral the rods should still move through a revolution.

### Export the three takes

For a rig with several armatures or separately animated objects, a simple route is **one animation FBX per setting**. In each export copy, use the baked actions for that setting across all its animated objects. Export the same section root, parent chain and output names using the same FBX axis and unit settings as the ordinary model. Set the scene range to the single revolution. In **File → Export → FBX → Animation**, enable animation and turn off **NLA Strips** and **All Actions** so the scene exports as one take. For an animation-only export, include the wheels, rods and gear for this section and their required parent hierarchy. Keep the same names and parent paths as the ordinary clip. In this copy, **Sampling Rate 1** and **Simplify 0** retain the held gear position as well as the wheel motion.

If the cab, brakes or opposite engine share the same armature, **Selected Objects** includes that entire armature. With **Simplify 0**, the FBX can contain keys for every exported bone, including stationary cab controls. Exclude unrelated branches in the animation-only copy, then check the three clips in the ADK. Keep the original model intact. [Blender 4.5 FBX exporter](https://github.com/blender/blender/blob/v4.5.0/scripts/addons_core/io_scene_fbx/fbx_utils.py#L1175-L1204)

If your rig stores each complete setting in a single armature action, you can instead export one FBX with three named NLA strips. Use Railroader’s multi-clip settings and keep each strip to the same revolution. [Railroader’s Blender and FBX workflow](https://docs.railroadergame.com/modding/blender-workflow/)

On import, check that each take plays on the **original prefab** as a Generic looping clip. Watch both sides and check the clip’s animated properties. FBX export can add keys to uninvolved bones. Resolve overlaps with cab or brake tracks in the export setup before mapping the clips. For an articulated locomotive, repeat the process for each independently driven section.

### Keep control animations separate

Review any existing cab reverser, power-reverser, brake, or [Driven Animation](/BellsAndWhistles-Docs/driven-animation/) clip that touches the same mechanism. A separate animation must not compete for properties owned by the three-cycle blend.

A cab lever can keep its own animation when it moves separate bones. If an existing clip also keys the valve gear, separate those tracks during authoring and check the resulting ordinary fallback animation too. The proposed importer would identify conflicts, not silently delete curves. Railroader documents this overlap limitation in its [PropertyAnimation guidance](https://docs.railroadergame.com/modding/components/propertyanimation/).

## 2. Import the cycles and map engine sections

1. Drag your animation FBX files into your pack’s folder in the Unity **Project** window. Select an FBX file. In its **Inspector**, open **Rig**, set **Animation Type** to **Generic**, then click **Apply**.
2. Open the **Animation** tab and enable **Import Animation**. In **Clips**, select the take for your wheel revolution, give it a recognizable name, and enable **Loop Time**. Repeat for any other takes in that FBX, then click **Apply**. Repeat these import settings for each animation FBX. [Unity animation import settings](https://docs.unity.com/en-us/engine/6000.3/manual/assets-and-media/asset-types/models/importing/class-animation-clip)
3. In the **Project** window, click the small arrow next to the FBX. Find the **animation clip** with the name you just set. That child asset is what you drag to **Reverse**, **Neutral** or **Forward** in the companion window. The practice pack supplies these clips as separate assets that you can drag directly.

**Importing your own FBXs?** For the tested loose-FBX workflow, enable **Preserve Hierarchy**, turn off **Bake Axis Conversion** and **Optimize Game Objects**, and set **Animation Compression** to **Off**. Use matching import settings on all four takes of the practice mechanism. The starter supplies its tested settings in the Unity `.meta` files.

On your own model, compare the ordinary driver's animated transform paths and properties with the three imported takes. Each take must include every ordinary driver binding. All three must key the same properties as each other. If validation reports a missing binding, compare the named path and property on the original prefab before rebaking.

The companion finds the ordinary driver clip in the section’s existing `AnimationMap`. A map pairs a name with an animation clip, and the paths recorded by the clip start at the object carrying that map and its Animator. When you review your three assignments and click **Apply** in the companion, it writes the new map entries for you. Leave the working ordinary entry in place. [Railroader AnimationMap placement](https://docs.railroadergame.com/modding/asset-maps/)

A conventional locomotive might have these names in its map.

| Purpose | Example map name |
| --- | --- |
| Existing ordinary driver animation | `Drivers` |
| Forward cycle | `ValveGear.Forward` |
| Neutral cycle | `ValveGear.Neutral` |
| Reverse cycle | `ValveGear.Reverse` |

The ordinary wheel animation reference would remain `Drivers`; adding this feature should not replace the pack's fallback setup.

### Articulated locomotives

Think of the rear and front as two locomotives sharing one reverser handle. The handle tells both which gear setting to use. Each set of wheels tells **only its own rods** where they are in the revolution. Make three takes for the rear, then three for the front, using each section’s original wheel action.

The installed **Virginian Class AE** gives a concrete example. The names below come from its locomotive definition. Its source rig and six finished takes still need author review.

| Which part you are recording | Model part | Ordinary wheel clip to keep | Takes you assign |
| --- | --- | --- | --- |
| Rear engine under the main body | `Main` | `Back-Drivers` | Rear reverse, rear neutral, rear forward |
| Front engine, shown in the tool as `low_pressure` | `Front` | `Front-Drivers` | Front reverse, front neutral, front forward |

In Blender, leave each engine’s wheels, rods and gear under their existing section. For each engine, use the same animation root as its ordinary driver clip. For example, expand `Front` in the Unity Hierarchy. If a child inside `Front` has the Animator and AnimationMap that play `Front-Drivers`, that child is the animation root. Bake the front takes with the same paths relative to that child. Leave the working map on that object and keep its name and parent. The tool reads `low_pressure` from the locomotive definition. Each section has its own list of clips, and the same map name can refer to a different recording in each list. [Railroader’s articulated locomotive structure](https://docs.railroadergame.com/modding/definitions/articulatedsteamlocomotive/)

**Try this in preview.** Select both sections. Set rear speed to 0 RPM and the front to 12 RPM. Press **Play** and watch the rear crank pins while the front wheels and rods turn. Swap the speeds, then try two different speeds together. With both speeds at zero, move the reverser. The gear on each section should change setting while its wheels stay parked. Keep the wheel quartering in the original wheel animation. Railroader supplies the section’s phase offset.

With B&W unavailable the rear should play `Back-Drivers` and the front should play `Front-Drivers`. With B&W available, a bad clip assignment on one section should fall back on that section; the correctly configured section should keep working.

## 3. Configure the ADK companion

These steps use the **editor companion** from the developer kit: preview.3, preview.4 or preview.5.

### If the companion stops on an empty setting

Preview.3 can stop with this message while it reads a locomotive’s definition:

```text
Cannot access child value on Newtonsoft.Json.Linq.JValue
```

It happens when the locomotive’s definition holds an empty value (`null`) where the companion expects a group of settings. A component with `"parent": null` is one example. Your recordings and your pack are not at fault.

1. Ask your preview contact for the **0.4.0-preview.5** companion tarball. Preview.4 has the same fix.
2. In Unity, open the Package Manager, choose **+ → Install package from tarball** and select it. It replaces the companion you have.
3. Reopen the valve gear window and click **Refresh packs**.

Your clip assignments and saved profiles stay in the project. Keep the runtime from your kit. If preview.3 works on your locomotive, you can keep using it.

**Updating a pack you already have?** If you changed the locomotive in Railroader’s Definition Editor since the last ADK build, bring those edits into Unity first. Open **Railroader → Asset Packs**, select your pack and review the listed differences. Click **Pull** to bring the in-game edits into your project. Then open the valve gear window and click **Refresh packs** so you configure the latest locomotive definition. [Railroader’s pack workflow](https://docs.railroadergame.com/modding/adk/#asset-pack-workflow)

### Assign and build one locomotive

1. Keep the same locomotive selected through **Apply** and **Build**. In the Valve Gear window, check **Configure Main body** and confirm the ordinary driver. For the Blender starter, expand the three FBXs under `Assets/AssetPacks/bw-blender-import-practice/Fresh`. Drag each child clip to the matching **Reverse**, **Neutral** or **Forward** slot. With your own pack, use the folder where you imported your bakes.
2. Verify the source of each assignment. Click the assigned clip in its object field to locate it in the Project window. For the starter, all three paths must lead into **Fresh**. The same names under **Takes** identify the reference recordings.
3. Click **Validate and preview**. Play a wheel revolution, park the wheel, and move the reverser. Use **Compare ordinary driver** at the same wheel position. If a part is missing, check the selected prefab and clip path. If the window lists problems instead of opening the preview, see [Fix a check the companion reports](#fix-a-check-the-companion-reports).
4. Save a copy of the editable pack before its first export. Choose **Review and apply to pack**. Review the locomotive, ordinary driver, three clip assignments and listed data or script changes. **Click Apply** to write the pack and its prefab’s AnimationMap. The dialog’s file list omits the prefab. Check the mappings on any variant sharing that prefab. **Save profile** is optional and remembers your editor selections.
5. [Build and zip this pack](#6-build-test-and-distribute) before selecting another locomotive. For the Blender starter the built folder is `bw-blender-import-practice`. Open its `Definitions.json` and check that the wheelset still names `OrdinaryDrivers` and the valve gear component names three distinct clips. The built folder also contains `Bundle`, `Info.json` and `Scripts/Data.rl`.

### Try the companion’s practice locomotives

For a shortcut using finished clips, choose **Railroader → Bells and Whistles → Create Valve Gear Practice Pack**. Refresh the pack list, select `bw-valve-gear-practice` and choose **Valve Gear Practice – Single**. Assign **RearReverse**, **RearNeutral** and **RearForward** to **Main body**. Finish the validation, Apply and Build steps above for this locomotive.

After that build, select **Valve Gear Practice – Articulated**. Configure **Main body** with the three **Rear** clips and **low_pressure** with the three **Front** clips. [Test the two section speeds independently](#articulated-locomotives), then validate, apply and rebuild the pack to include both configured locomotives.

**Updating an articulated locomotive.** Each **Configure** box selects a section for this validation and export. Clearing the front box after exporting both sections retains its previous declaration and activation. To return to rear-only gear, open a copy of the revision saved before the first export. Configure and apply only the rear section there and build from that copy. Preserve any later unrelated edits when reconciling the revisions. In the rebuilt pack, check that only the rear has a valve gear declaration and activation, and that the front retains its ordinary driver clip.

For a second locomotive that shares the first model’s rig, preview its motion before reusing the same clips.

## 4. Preview both inputs before exporting

The proposed preview would use a disposable copy of the model, leaving the source prefab untouched. It would share the runtime's phase and blend calculations.

Planned controls include wheel-phase scrubbing, signed RPM playback, a reverser slider, full-forward/neutral/full-reverse shortcuts, and comparison with the ordinary animation. Articulated previews would allow separate section phases and speeds as well as a combined view.

Use these scenarios to inspect your work:

| Preview check | What to look for |
| --- | --- |
| A complete revolution at each endpoint | Correct crank alignment, connected rods, and a clean loop seam |
| A complete revolution at intermediate settings | Joint separation, unexpected rod length changes, clipping, or a discontinuity near neutral |
| Fixed wheel phase while moving the reverser | Gear movement without rotating the wheels |
| Negative RPM with a forward reverser setting | Wheels and gear follow actual rotation rather than reversing because of the control setting |
| Articulated sections at different phases/speeds | Each mechanism follows its own drivers |
| Ordinary animation comparison | A usable fallback when the feature is unavailable |

:::note[Blending is an approximation]

At intermediate reverser settings, blending the three clips can pull a rod end away from its pin even when each baked cycle fits. On the one-sided Blender practice mechanism, the link met both pins at reverse, neutral and forward. At half gear, the largest measured gap was **22.8 mm at the hanger** and **15.1 mm at the crank**. These measurements describe that practice rig only. On the separate A-19 prototype, offline sampling predicted a gap of up to about 8 mm at half gear. In your preview, follow **both ends** of each link through a full turn at half forward and half reverse, then check each side in-game.

:::

## Fix a check the companion reports

**Validate and preview** and **Review and apply to pack** check your three takes first. If a check fails, the companion changes nothing and lists what to fix.

This section uses the words of the **0.4.0-preview.5** companion. Preview.3 and preview.4 run the same checks and show shorter messages. One check differs: see [the position limit](#the-take-does-not-return-to-its-starting-pose).

### Read the list

The window groups the problems by engine section and take. Each problem has three parts:

- **What is wrong**, with the measurement and the limit.
- **Where**: up to three parts, each with its path below the section's AnimationMap object. `Mechanism/ValveSlide: position Z` means the Z position of the object `ValveSlide` inside `Mechanism`.
- **Fix**: the step to take in Blender or Unity.

Below each problem, a **Guide** link opens the matching heading on this page.

Click **Copy report** to copy the full list as text. The text holds up to 40 parts for each problem, not only the first three. It also names the companion version, the Unity version, your pack, your locomotive and each assigned clip with its length. Paste it into your message when you ask for help. It tells more than a screenshot.

### The take does not return to its starting pose

A take must loop. On its last frame, every part must be back where it was on the first frame. The companion compares the two frames for each part.

| Movement | Limit |
| --- | --- |
| Position | 0.5 mm, measured on the model |
| Rotation | 0.2° |
| Scale | 0.0005 |

**Most moving parts differ.** The message reads like this:

```text
This take does not return to its starting pose. 3 of 3 moving parts end in a different pose than they start. The largest gap is at Mechanism/LeadAxle: rotation ends 6.00° from its start (limit 0.2°). The take is 59 frames long at 60 frames per second. The ordinary driver clip is 60 frames long at 60 frames per second. The take probably lacks its closing frame.
```

The take probably lacks its closing frame. A 60-frame revolution needs frames 0 to 60. Frame 60 shows the same pose as frame 0. A bake or export of frames 0 to 59 stops one frame short, so the wheels end 6° before a full turn.

Fix: in Blender, bake and export a range whose last frame shows the same pose as the first, for example 0 to 60 for a 60-frame revolution. Use that range in **Bake Action** and as the scene range of the FBX export, with **Sampling Rate 1** and **Simplify 0**. See [Bake one wheel revolution at each reverser setting](#bake-one-wheel-revolution-at-each-reverser-setting) for the matching end pose.

**Only a few parts differ.** The message names them:

```text
1 of 3 moving parts does not return to its starting pose. The other parts do, so the frame range looks right.
  - Mechanism/ValveSlide: position Z ends 12.0 mm from its start (limit 0.5 mm)
```

Fix: in Blender, look at each part listed. Check its constraint or driver on the first and the last frame. Then bake it again with **Bake Action** and **Visual Keying** over the same frames as the other parts, so it has a matching end pose.

**The position limit.** Preview.5 measures the position gap on the model. Preview.3 and preview.4 compared the part's own position values with 0.0005, whatever the scale of its parent. Below a parent scaled by 100, that allowed a gap of 50 mm. Below a parent scaled by 0.01, it allowed only 0.005 mm. A model exported from Blender without **FBX Units Scale** can have such a parent. If your parts sit below an unscaled parent, the result is the same in all three versions.

### The takes do not key the same parts

All three takes must hold keys for the same parts and the same kinds of movement. The companion compares Neutral and Forward with Reverse.

```text
The three takes must key the same parts. Neutral lacks 4 curves on 1 part that Reverse keys.
  - Mechanism/RearAxle: rotation. Keyed in Reverse and Forward. Not keyed in Neutral.
```

Each line says which takes key the part and which do not. A rotation has four curves, and a position or a scale has three.

This often happens to a part that stays still at one reverser setting. The bake or the export leaves it out of that take.

Fix: in Blender, bake the same parts in all three takes, including parts that stay still at that setting. Select the same bones and objects for every **Bake Action** and export every take with **Simplify 0**. In Unity, set **Animation Compression** to **Off** on all three FBX files. Leave a part that should not follow the valve gear out of all three takes.

### The take lacks parts of the ordinary driver clip

Each take replaces the ordinary driver clip while B&W runs. So each take must move everything that clip moves, or the wheels and rods would stop.

```text
This take lacks 4 curves on 1 part that the ordinary driver clip "RearOrdinary" keys.
  - Mechanism/RearAxle: rotation. Keyed in the ordinary driver clip. Not keyed in Neutral.
```

Fix: in Blender, select those parts too in **Bake Action**, then export with **Simplify 0**. See [Bake drivers and valve gear together](#bake-drivers-and-valve-gear-together).

### Loop Time is off

The clip does not have **Loop Time** enabled.

Fix: in Unity, select the FBX and open the **Animation** tab. Under **Clips**, select the clip, enable **Loop Time** and click **Apply**. The message names the FBX and the clip. For a clip that is its own `.anim` file, select it in the Project window and enable **Loop Time** in the Inspector.

### The rig is not Generic

The FBX imports its rig as Humanoid, Legacy or None. The companion needs **Generic**.

Fix: in Unity, select that FBX. Open the **Rig** tab, set **Animation Type** to **Generic** and click **Apply**. Do the same for the other takes.

### Another animation moves the same part

Two animations cannot move the same part. The message names the other animation of your locomotive and the parts both move.

```text
The animation "CabLever" of this locomotive and this take both move 2 parts. Two animations cannot move the same part.
  - Mechanism/LeadAxle: rotation
  - Mechanism/ValveSlide: position
```

Fix: decide which animation owns each part listed. Either leave the part out of the bake and export of all three takes, or remove it from the other animation. Cab controls, brakes and other wheelsets keep their own animations. See [Keep control animations separate](#keep-control-animations-separate).

### The take holds more than part movement

A take may only key the position, rotation and scale of parts that the model has. The companion reports four cases.

| The message says | Fix |
| --- | --- |
| The take animates parts that the model does not have below the section's AnimationMap | In Blender, export each take with the same parent chain and the same object and bone names as the model. In Unity, enable **Preserve Hierarchy** on the FBX. Parts of another engine section belong in that section's own takes. |
| The take holds curves that do not move a part | Remove those tracks from the take, for example shape keys, visibility or material tracks. Then export it again. |
| The take holds tracks that swap objects | Remove those tracks from the take and export it again. |
| The take holds animation events | In Unity, select the FBX and open the **Animation** tab. Select the clip, open **Events**, delete each event and click **Apply**. |

### The clip cannot be used

| The message says | Fix |
| --- | --- |
| No take is assigned for a setting | Assign one baked take to each of **Reverse**, **Neutral** and **Forward**. |
| One clip is assigned to two settings | Assign a different take to each setting. Each take is baked with the reverser held at that setting. |
| The clip is not saved in the project, is a Legacy or Humanoid clip, or is 0 frames long | Choose a clip imported from your FBX with **Rig** set to **Generic**. The take must cover one full wheel revolution, for example frames 0 to 60. |
| The clip has no animation curves | In Blender, bake the moving parts with **Bake Action** and export the FBX with animation enabled. In Unity, enable **Import Animation** on the FBX's **Animation** tab. |
| The rotation of a part lacks one or more of its four curves | In Blender, bake the **Rotation** channel of each part listed again and export with **Simplify 0**. In Unity, set **Animation Compression** to **Off**. |
| Unity cannot read some curves | In Unity, right-click the FBX and choose **Reimport**. If the message stays, bake and export the take again. |

### Animation map names

The companion stores each take in the model's AnimationMap under a name. The three names must differ. None may be the name of the ordinary driver clip or a name that another clip already uses.

Fix: open **AnimationMap names (optional)** in the window and give each take its own name. Leave the ordinary driver entry as it is, so the locomotive still animates without B&W.

### The model or section setup

These messages are about the prefab or `Definitions.json`, not about a take.

| The message says | Fix |
| --- | --- |
| The model prefab has no direct child with the name in `bodyTransform`, or has several | Check that the right model prefab is selected. Give each section body its own name directly below the prefab root, and use that name as the `bodyTransform` path. |
| Two engine sections use the same `bodyTransform` or share one AnimationMap | Give each engine section its own body and its own AnimationMap below that body. |
| There is no AnimationMap on or below the section body | Open the model prefab and add the ADK AnimationMap component to the object that holds the section's animated parts. Add the ordinary driver clip to it. |
| The AnimationMap object, one of its parents or its Animator is switched off | Open the model prefab and enable it. |
| The game animates the drivers through another Animator | Put the AnimationMap with the ordinary driver clip on the object that has that Animator, or remove the extra Animator. |
| The AnimationMap has no clip under the ordinary driver's name, or the definition names none | Add the ordinary wheel clip to the AnimationMap under that name, or correct the animation `clipName` of the driver wheelset in `Definitions.json`. |
| No engine section is selected | Tick **Configure** for at least one engine section. |

## 5. Review the proposed exported configuration

**Read-only example.** If you used **Apply**, you can skip this section. The companion writes the entries for you and keeps the ordinary driver assignment. The example shows what an articulated locomotive’s two engine sections look like inside `definition.components`. These fields are planned for 0.4.0 and may change.

```json
{
  "valve-gear-main": {
    "kind": "Script",
    "name": "Main engine valve gear",
    "enabled": false,
    "scriptAsset": "alex6511/ValveGear",
    "parameters": {
      "schemaVersion": 1,
      "engineSetIdentifier": "",
      "forward": "ValveGear.Forward",
      "neutral": "ValveGear.Neutral",
      "reverse": "ValveGear.Reverse"
    }
  },
  "valve-gear-front": {
    "kind": "Script",
    "name": "Front engine valve gear",
    "enabled": false,
    "scriptAsset": "alex6511/ValveGear",
    "parameters": {
      "schemaVersion": 1,
      "engineSetIdentifier": "front",
      "forward": "ValveGear.Forward",
      "neutral": "ValveGear.Neutral",
      "reverse": "ValveGear.Reverse"
    }
  }
}
```

A conventional locomotive would use only `valve-gear-main`. The articulated example assumes an additional section actually named `front`. One declaration per section is intended; each resolves its clip names in that section's map.

### Optional activation and ordinary fallback

`Scripts/Data.rl` is a file Railroader reads as it loads your pack. **Apply** creates it if needed. If the pack already has a startup function, the companion adds a check there for compatible B&W support and keeps the pack’s other instructions. Players without that support get the ordinary driver animation.

If **Apply** stops with a message about `Data.rl`, keep the original file. Send the exact message, the pack name and the locomotive name to whoever maintains your pack’s script or to the companion maintainer. The review stops before changing the pack when it cannot safely add the check.

The intended results are:

| Installation or configuration | Intended result |
| --- | --- |
| Compatible B&W and a valid setup | Variable valve gear follows driver phase and reverser |
| B&W absent or too old to provide this feature | Ordinary animation; no unresolved valve gear Script errors |
| Invalid clips or unsupported runtime integration | A useful diagnostic and ordinary animation retained |

### If the locomotive stays on ordinary gear

Inspect the **built locomotive pack**. In `Definitions.json` the valve gear Script starts with `enabled: false`. In `Info.json`, **Apply** adds `alex6511/bells-and-whistles` to `load.after`. In `Scripts/Data.rl`, the generated startup hook checks `definitions._getDefinition("alex6511/valve-gear-api-v1")` and enables the selected component IDs only when that marker exists. Check all three files from the same build. A missing provider or marker leaves the ordinary driver in use. Keep unconditional B&W imports out of an optional pack's startup script.

For a closer look, use a **separate runtime script that requires the preview provider**. Import `alex6511/BWAnimation` as `animation`. With a loaded car object, read:

```text
let support = animation.capabilities()
let gear = animation.valveGear(car)
```

1. Read `support["valveGearAvailable"]`. If false, inspect `support["valveGearError"]` for the provider diagnostic.
2. Check `gear["ok"]` before reading its value. On failure, inspect `gear["code"]` and `gear["message"]`. On success, read `gear["value"]["sections"]`. An empty list means the query found no enabled valve gear declarations on that car. Recheck the activation marker and component IDs.
3. Find the row for the intended `engineSetIdentifier` (empty for the main engine). A section marked `waiting-for-model` has no active driver yet. For `invalid`, read its `error` and check the named section or clip. An `unavailable` row reports a provider integration failure. An `active` row includes its sampled phase, reverser and blend weights.

Use `animation.observeValveGear(car, callback)` to follow changes as the model loads. The ordinary `animation.snapshot(car)` call inspects Driven Animation, a separate feature.

## 6. Build, test, and distribute

1. After **Apply**, open **Railroader → Asset Packs**, select your pack and click **Build**. If this is your first build, set **Paths → ModDev** to `Documents/Railroader/ModDev` first. If Build reports that it would overwrite newer in-game work, cancel and follow the **Pull** step above. Refresh the pack and recheck your assignments before applying again.
2. Open the ModDev folder you selected. Zip **only your pack’s built folder** there, with its contents together. Players extract that folder into `Documents/Railroader/Mods`. The editor companion, authoring profile and Blender project stay with the author. Players can install compatible B&W separately to turn on variable valve gear. [Railroader’s build and distribution instructions](https://docs.railroadergame.com/modding/adk/)

Keep the editable source pack and authoring profile in your own project.

For the planned general workflow, check the exported pack in-game as well as in the preview.

- Forward and reverse travel, coasting, wheelslip, and stationary reverser changes.
- Both endpoint and intermediate reverser settings.
- Independent articulated engine movement.
- Model reloads and returning to a previously unseen locomotive.
- Ordinary animation with B&W missing or disabled.
- Cab controls, brakes, other animations, and multiplayer client appearance.

A successful ADK build alone would not complete those checks.

## Feedback requested from modders

Please [open a documentation issue](https://github.com/Alex6511/BellsAndWhistles-Docs/issues/new) and link this page. Useful review topics include:

- Can your existing rig produce three complete, phase-aligned cycles with matching bindings?
- Which parts currently share tracks with cab or power-reverser animations?
- Does the engine-section mapping fit your articulated model hierarchy?
- Which preview controls or diagnostics would make a failed import easier to fix?
- Would the proposed Data.rl integration preserve your pack's current scripting workflow?
- Where would three-cycle blending produce unacceptable linkage movement?

Include the mechanism and the phase/reverser setting involved when describing a visual problem. Procedural rigging with empties or joints, automatic mechanism construction, and changes to steam physics are outside this proposal.

The intended first delivery includes conventional and articulated examples to exercise the workflow. The **0.4.0 target and all details remain subject to change** as author feedback and validation inform the implementation.
