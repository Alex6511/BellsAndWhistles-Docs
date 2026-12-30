---
title: Valve gear reference
description: "The details behind the valve gear quick start: recording and export choices, import settings, the companion's messages, throw settings and in-game checks in Bells and Whistles 0.4.1."
editUrl: false
---

**Needs Bells and Whistles (B&W) 0.4.1 or later.** To set up valve gear on a finished locomotive, follow the two-part guide: [Part 1 · Export the takes in Blender](/BellsAndWhistles-Docs/0.4.1/valve-gear-quick-start/) · [Part 2 · Connect the takes in Unity](/BellsAndWhistles-Docs/0.4.1/valve-gear-a19/)

Use this reference to find a setting or diagnose a problem with the valve gear on an existing locomotive.

| What you see | Where to look |
| --- | --- |
| The companion reports a problem | [Find the warning and its fix](#fix-a-check-the-companion-reports) |
| The wheels turn but the reverser has no effect | [Check why ordinary gear is still active](#if-the-locomotive-stays-on-ordinary-gear) |
| The exported motion differs from Blender | [Check the rig and recording choices](#1-prepare-your-model-and-record-the-takes) |
| Two or more sets of driving wheels turn independently | [Map the engine sections](#articulated-locomotives) |

Each **take** records one wheel turn at a fixed reverser position. In the Railroader Asset Development Kit (ADK), assign the three takes to the engine section. Wheel rotation selects the point in each take. The reverser controls the blend. Preview both inputs before you build.

| You need | Details |
| --- | --- |
| Bells and Whistles | **0.4.1 or later** in the game |
| Railroader | **0.6.3 or later**. B&W 0.4.1 was checked on the experimental build 26740326. |
| Unity project | [Official ADK revision dc2bd82](https://github.com/giraffelab/railroader-adk/tree/dc2bd82) with **Unity 6000.3.28f1** |
| Blender add-on, optional | **Blender 4.2 or later**. The add-on was checked in 4.2, 4.3, 4.4, 4.5 and 5.3. |
| Locomotive | A conventional steam locomotive, or an articulated one with separate engine sections |
| From you | Three takes for each engine section, and its existing ordinary driver animation |
| From players | Your locomotive pack and B&W. Players don't install the Unity companion or the Blender add-on. |

<span id="kits-and-versions"></span>

## Files and versions

The [B&W 0.4.1 download](https://www.nexusmods.com/railroader/mods/2742) is one file, `BellsAndWhistles-v0.4.1.zip`. Its `bells-and-whistles` folder is the mod that runs in Railroader. Its `For authors` folder holds these parts for 0.4.1:

| Task | What to use |
| --- | --- |
| [Export the three takes in Blender](/BellsAndWhistles-Docs/0.4.1/valve-gear-quick-start/#install-valve-gear-takes) | `Blender add-on/bw_valve_gear_takes`, the add-on Valve Gear Takes **1.1.4** |
| [Set up and preview your loco in Unity](/BellsAndWhistles-Docs/0.4.1/valve-gear-a19/#open-valve-gear-in-unity) | `Companion/com.alex6511.bells-and-whistles.valve-gear`, the Unity companion. Its own version number still reads `0.4.1-preview.4`. It is the right companion for 0.4.1. |
| Try the optional Blender lesson with an editable project | `Author Starter`. For Blender 4.2.0 there is also `Blender 4.2.0/ValveGearPractice.blend`. |
| [Practise rigging in Blender](/BellsAndWhistles-Docs/0.4.1/valve-gear-rig/) | `ValveGear-Rig-Practice.blend` and `ValveGear-Rig-Practice-2.blend` |
| Try variable gear in Railroader without a model of your own | `Practice Locomotives` |

**Used an earlier version?** Keep your takes and profiles, and [follow the upgrade steps](/BellsAndWhistles-Docs/0.4.1/valve-gear-quick-start/#you-used-an-earlier-version). Use the companion and the mod for the same B&W version.

<span id="before-you-start-the-preview"></span>

## Before you start

**Try the practice locomotives.** The practice pack contains a conventional locomotive and an articulated one, both with working valve gear.

1. Extract `BellsAndWhistles-v0.4.1.zip`. Copy its `bells-and-whistles` folder into the game home's `Mods` folder. Keep one copy of B&W.
2. Copy `bw-valve-gear-practice` from `For authors/Practice Locomotives` into the same `Mods` folder.
3. B&W uses a dynamic-link library (DLL). For trusted mods, enable **Preferences → Features → Experimental → Allow DLL Mods**, restart Railroader and enable the packs.

**Got an older pack?** Railroader 0.6.3 removed a startup lookup that older exports used. Open your editable pack with the companion. Check the clips and click **Validate and preview → Review and apply valve gear → Apply**. Build the pack again. You can keep your takes.

**Which game version does the pack ask for?** In a pack that also loads without B&W, Apply sets the minimum game version to `rr/game >=0.6.3` or keeps a stricter one. If the pack pins an older game, Apply stops and quotes the entry. In a pack that requires B&W, Apply leaves the game requirement alone, so check it in `Info.json` yourself.

**Does your pack require B&W?** Check `dependencies.required` in `Info.json`. Keep the requirement if another feature or Relay import needs it. The companion then turns the valve gear on in the definition and writes no startup code. Write the entry as `alex6511/bells-and-whistles >=0.4.1`, because earlier versions have no valve gear. [Check what your pack needs](#bw-parts-in-this-pack).

### Choose your starting point

**First locomotive.** Use the Author Starter to build a single-engine practice pack from one wheel action. Keep the starter outside your Unity project. You’ll also need the Unity companion. To export takes with the add-on, [install Valve Gear Takes](/BellsAndWhistles-Docs/0.4.1/valve-gear-quick-start/#install-valve-gear-takes) too.

**Using Blender 4.2.0?** This version can crash when it opens the starter's `ValveGearPractice.blend`. Open the copy in the `Blender 4.2.0` folder instead. Blender 4.2.23 LTS opened the starter's file and exported all three takes.

The manual export steps use Blender 5.3.1. Other menu names on this page follow Blender 4.5 LTS.

**Already have baked takes?** You don't have to make them again only because they were baked. The takes in the author starter were made with **Bake Action** too, and the companion accepts them. Assign yours and click **Validate and preview**. If a part sits away from its place there, export the takes again [by hand](#export-the-takes-by-hand), from a copy of the file that still has your rig.

**Existing locomotive:** start with an editable ADK pack whose ordinary wheels already animate. If you have in-game definition edits, [bring those into the ADK first](#3-configure-the-adk-companion). Use your own pack, prefab and ordinary clip at the checkpoint below. Then follow [Prepare your model and record the takes](#1-prepare-your-model-and-record-the-takes).

1. Open a fresh copy of the [official Railroader ADK at revision dc2bd82](https://github.com/giraffelab/railroader-adk/tree/dc2bd82) in the Unity editor named in its `ProjectSettings/ProjectVersion.txt`. Then [install the companion](/BellsAndWhistles-Docs/0.4.1/valve-gear-a19/#open-valve-gear-in-unity).
2. For the starter, create `Assets/AssetPacks` if necessary. Copy `ADK/bw-blender-import-practice` **and its adjacent `.meta` file** from the starter into that folder. If the destination pack already exists, keep it and use a fresh project. Unity needs the supplied metadata to resolve the prefab and its ordinary clip.
3. Open **Railroader → Bells and Whistles → Valve Gear**, click **Refresh packs** and select **bw-blender-import-practice → Blender Valve Gear Practice**. **Ordinary driver** must show `OrdinaryDrivers` and a clip name. With your own pack, select its locomotive and confirm its existing driver resolves. If it shows **not in the AnimationMap**, fix the ordinary clip on the prefab before you export the takes. A locomotive with one engine section is always configured. An articulated locomotive shows a **Configure** box for each section; tick the sections you want to set up.
4. For the starter, the `Takes` folder already holds three finished takes: go on with [Assign and build one locomotive](#assign-and-build-one-locomotive). To make them yourself, open `Blender/ValveGearPractice.blend` and follow [Part 1 in Blender](/BellsAndWhistles-Docs/0.4.1/valve-gear-quick-start/#part-1-export-the-three-takes-from-blender), or [Export the takes by hand](#export-the-takes-by-hand). On this model, **Reverser → Rotation X** is −25° for reverse, 0° for neutral and +25° for forward.

## What worked on the A-19

In the [A-19 walkthrough](/BellsAndWhistles-Docs/0.4.1/valve-gear-a19/#try-it-in-railroader), we built the base **Lunar Locomotive Works (LLW) 440-19 American** in Unity and checked it in Railroader with LLW Volume 2 **0.5.3**. With the loco stopped, the short arm ahead of the first big wheel changed angle at reverse, neutral and forward. The two preview clips come from Unity. The last clip shows No. 22 rolling in Railroader.

### What the practice pack verified in the ADK

These checks ran in the official ADK at `dc2bd82` with Unity 6000.3.28f1 during the work on 0.4.1.

| Checked with | Result |
| --- | --- |
| Conventional and articulated practice locomotives | 1,836 section poses checked across preview, export and cleanup |
| Blender starter | 366 preview poses checked. The built bundle kept the ordinary, reverse, neutral and forward clips. |
| Startup scripts of exported packs | Passed with B&W absent, older, disabled, unavailable and ready |
| Takes with a missing closing frame, a missing or extra part, Loop Time off, a wrong rig type or a conflict with another animation | Each message named the file or the part and gave the fix |

These checks used practice locomotives. Check your own model [in the preview](#4-preview-both-inputs-before-exporting) and in the game.

## Starting with one wheel animation

A **clip** is a recording of how parts move. If you already have one working wheel animation and a reverser control in Blender, you have the starting material. For the A-19 demonstration, the author supplied that original rig. The three takes used by the demonstration were made afterwards.

Imagine filming the same side of the engine three times. Leave the wheels at the same starting angle for each take. Put the reverser in reverse, turn the wheels once, and record the wheels and rods together. Repeat with the reverser in the middle, then in forward. Blender's FBX export saves the positions and rotations from each take so the game can play it. You animate the wheels once and reuse that wheel action for all three takes. Keep the original wheel animation as well.

| What you already have | What you make in Blender | What you choose in the ADK |
| --- | --- | --- |
| One wheel revolution and a way to set the exterior gear | Three takes of that revolution, each at a different gear setting | Drag each take to its matching **Reverse**, **Neutral**, or **Forward** box |
| A working ordinary driver clip | Keep that clip in your locomotive | The tool reads **Ordinary driver** from the pack automatically |

If you only have the original imported wheel clip in Unity, go back to the source rig. A clip with the gear fixed in one position does not show what your linkage does at the other two settings. You can reuse three finished clips from a sister locomotive if they line up on its model through a whole turn.

**What players need.** Players need the locomotive pack and B&W 0.4.1 or later for variable valve gear. They don’t need the Unity companion. Only a pack set to **Also loads without Bells and Whistles** can fall back to its ordinary wheel and rod animation when B&W is missing.

<a id="what-the-three-cycles-mean"></a>

## What the three takes mean

<a id="bake-drivers-and-valve-gear-together"></a>

### Record drivers and valve gear together

**Each of the three exported clips contains both the driver rotation and the valve gear motion for one complete revolution.** Reuse the same driver rotation in all three, with the reverser held at a different setting for each take.

The wheels, rods, and valve gear can remain separate meshes or bones in your source rig. “Together” means their motion is recorded in the same clip; you do not need to join the objects, build three rigs, or hand-animate the wheel rotation three times. Separate actions or controls in your source project are fine if each take contains the complete assembly.

| Exported clip | Driver motion to include | Valve gear motion to include |
| --- | --- | --- |
| Forward | One complete revolution | Motion with the reverser held at full forward |
| Neutral | The same complete revolution | Motion with the reverser held centered |
| Reverse | The same complete revolution | Motion with the reverser held at full reverse |

For example, at 25% of the turn, each driver must be at the **same crank angle in all three clips**, preserving the model's left/right quartering. The reverser-dependent valve gear poses differ. That alignment lets the blend change the gear setting while keeping the wheels aligned.

**The Neutral take moves too.** Wheels and connected rods must turn when the locomotive rolls in neutral. Forward, neutral, and reverse name the **reverser setting**, not the direction or speed of clip playback. Record all three with the same reference direction of wheel rotation; the locomotive's actual wheel motion determines whether they are sampled forwards or backwards.

<a id="how-the-cycles-would-be-used"></a><span id="how-the-takes-would-be-used"></span>

### How the takes are used

For example, with the reverser halfway toward forward and no [throw settings](#throw-settings), B&W blends neutral and forward equally. All clips are sampled at the same wheel phase:

| Reverser | Reverse weight | Neutral weight | Forward weight |
| --- | --- | --- | --- |
| -1 | 1 | 0 | 0 |
| -0.5 | 0.5 | 0.5 | 0 |
| 0 | 0 | 1 | 0 |
| 0.5 | 0 | 0.5 | 0.5 |
| 1 | 0 | 0 | 1 |

A section with `takeThrow` blends at its position, (`neutralOffset` + reverser × `throwLimit`) / `takeThrow`, instead of at the reverser. Read the first column as that position.

The valve gear follows the cab reverser lever. At 60 frames a second, the lever takes about a quarter of a second to reach a new setting. Steam physics uses the new setting immediately.

Every engine section on an articulated locomotive follows the same lever. Driven Animations with input `reverser` use that value too. If the cab is unloaded or the lever is unreadable, the gear still moves to the new setting at the same rate.

Wheel phase and reverser position are independent inputs: **wheel motion chooses the point in the turn; the reverser chooses the blend between the takes**. Moving the reverser while stopped repositions the gear at the current wheel angle. When the locomotive rolls backwards with the reverser forward, the gear follows the wheels' actual motion.

While the valve gear is active, the blended takes animate the complete driver assembly. B&W keeps the ordinary driver clip for fallback and doesn't play it over the same bones. Don't set up a drivers-only animation and a separate valve-gear animation that compete over those bones.

<a id="1-prepare-and-bake-your-model"></a>

## 1. Prepare your model and record the takes

### Connect a lubricator or another moving link

Start with the part that drives the link on your locomotive. For example, a rod may connect the valve gear to a lever on a lubricator. When changing the reverser changes that rod’s stroke, include the linkage in all three takes.

1. **Follow both pins.** In Blender, pick one wheel frame. Find the pin on the moving gear and the pin on the lever it drives. Move the reverser while watching both. Then scrub the wheel through one full turn.
2. **Connect the moving parts.** For a rigid attachment, parent it to the moving part that carries it. For a rod between two moving pins, use a joint or constraint that keeps each end on its pin. If you animate the parts directly, key their positions and rotations at each setting instead. Use the pivots and axes from your model.
3. **Record the visible motion.** Export the wheels, rod and lever together at full reverse, neutral and full forward. Use the same wheel angle on the first frame of every take. Include any moving parent that carries a child mesh. Blender's export records constrained parts where their constraints put them.
4. **Check the exported clips.** Play each take on the intended model. Pause at the same crank angle and compare the lever position. Try a second angle, then watch both rod ends for a whole revolution. Check that they stay on their pins, including where the loop restarts.

B&W blends the poses in those takes. The control names, parenting and constraints you use in Blender can differ from the A-19 example below. Keep your ordinary wheel clip. If your pack can load without B&W, players who disable B&W will see this clip.

For a second locomotive variant, select its own definition and model in the companion. Reuse clips only after checking all three on that variant. A shared clip name can still point to parts with different pivots or proportions.

### Check the parenting in Blender

**Starting without a rig?** [Valve gear: rig it in Blender](/BellsAndWhistles-Docs/0.4.1/valve-gear-rig/) builds one, one action at a time. This section shows how a real locomotive is put together.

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

On the A-19 the reverser empty and lift shaft are **siblings**. Their origins lie along the same transverse shaft axis at different positions across the locomotive. Rotating the empty carries its yoke with it. The hanger pivots inherit rotation from the other sibling. We kept those parents and made the lift shaft take the chosen reverser angle during the bake. In the source rig, each hanger armature’s two eccentric rods already had inverse kinematics (IK) targets at pins on the driving axle. That gives a rod one end carried by the linkage and a target for its wheel end. We preserved this arrangement and baked the resulting rod poses.

On a new object rig, put the shaft’s origin on its physical bearing. Place a hanger pivot at each lift-arm pin. To attach a loose pivot, select it first in Object Mode, Shift-select the shaft last, then use **Ctrl-P → Object (Keep Transform)**. Repeat on the other side. Locate each wheel-side target at its crank pin and parent it to the rotating wheel or eccentric. Aim or constrain the rod bones to those targets. If your rig already makes these parts follow the correct pins, keep its parents and constraints. [Blender object parenting](https://docs.blender.org/manual/en/4.5/scene_layout/object/editing/parent.html)

**Check your own rig at a fixed wheel frame.** Move the reverser between its endpoints and watch a hanger pivot on each side. Then hold the reverser and scrub the drivers through a turn. The crank pins should orbit the axle, the hangers should carry the links, and the rod ends should meet their pins throughout. If only the cab handle or upper reversing arm responds, follow the Outliner to the parent that actually carries the exterior pivots.

If the shaft already inherits rotation from its parent, a second rotation can double its travel. When a shaft needs a control and the local axes line up, try **Copy Rotation** on the shaft. Target the reverser empty, enable only the shaft axis and choose **Replace**.

| Rig | Target space | Shaft space |
| --- | --- | --- |
| A-19 with a parented reverser and shaft | **Local Space** | **Local Space** |
| Axis-aligned practice rig with an unparented reverser | **World Space** | **Local Space** |

On the practice rig, using local space for both left the shaft still. Pause on one wheel frame and check the pivot, neutral position and direction on your rig. Keep the original hierarchy so the ordinary driver clip and all three takes use the same paths. See [Blender Copy Rotation options](https://docs.blender.org/manual/en/4.5/animation/constraints/transform/copy_rotation.html).

### The Blender add-on

The [quick start](/BellsAndWhistles-Docs/0.4.1/valve-gear-quick-start/#part-1-export-the-three-takes-from-blender) exports the takes with the Blender add-on, Valve Gear Takes. Here are its details.

**You have an earlier version of the add-on?** Close Blender, delete the old `bw_valve_gear_takes` folder and copy the new one, as in [Install Valve Gear Takes](/BellsAndWhistles-Docs/0.4.1/valve-gear-quick-start/#install-valve-gear-takes). The add-on stays switched on.

**What goes into the takes.** **Select Moving Parts** plays a wheel turn at each of the three positions and switches on **Only Selected Parts**. Before you export, check the list under **Selected Parts**, below the export button. You can scroll and search it.

| What Blender finds | What to check |
| --- | --- |
| Visible moving parts | The selection includes their parents up to the model root. Remove parts moved by unrelated animations, such as truck wheels. |
| An armature that drives a mesh | The whole armature goes in, including every bone. |
| An empty or armature without a mesh | Select it by hand if you need it, even if it turns with the wheels. An empty that displays a collection containing a mesh goes in automatically. |
| Moving curves and text | The panel names them. The exporter leaves them out. |

If you turn off **Only Selected Parts**, the exporter chooses all moving parts automatically.

**Your model's export settings.** The takes must use the same scale, axes and bone settings as your model's own FBX. The add-on uses the settings of Railroader's Blender guide. If your model used others, open **Model Export Settings** at the bottom of the panel and set the same values there.

**The settings that the add-on uses:**

| Setting in Blender's FBX export | Value |
| --- | --- |
| **Limit to** | **Selected Objects** (the add-on gives it the parts) |
| **Object Types** | **Empty**, **Armature**, **Mesh** |
| **Scale** | 1.00 |
| **Apply Scalings** | **FBX Units Scale** |
| **Forward** | **Y Forward** |
| **Up** | **Z Up** |
| **Apply Transform** | off |
| **Primary Bone Axis** | **Y Axis** |
| **Secondary Bone Axis** | **X Axis** |
| **Only Deform Bones** | off |
| **Add Leaf Bones** | off |
| **Animation** | on |
| **Key All Bones** | on |
| **NLA Strips** | off |
| **All Actions** | off |
| **Force Start/End Keying** | on |
| **Sampling Rate** | 1 |
| **Simplify** | 0 |

**What the panel can say.** Problems stand right under **Export Three Takes**, below **Fix this first:**. After an export, the names of the files stand there, below **Last export:**. Notes don't stop the export. They stand further down, under **Notes from the last check**; a line in **4. Moving Parts** says how many there are.

| The panel says | What to do |
| --- | --- |
| It has keyframes of its own. The export holds it at each stored position. | Nothing. The reverser's animation stays in your file. |
| "…" does not stay where you stored it | Something else sets this part, for example a driver. Choose the part or bone that sets it as the reverser. If there is none, for example because a slider sets it, work in a copy of your file and remove the driver there. Then turn the part by hand. |
| Not stored yet: … | Move the reverser there and press that **Store** button. |
| Two positions "are the same position, so their takes would be the same" | Turn the reverser to the right place and press its **Store** button again. |
| Choose a folder for the three files, or save your Blender file first. | Do either one. An empty **Folder** means beside your Blender file. |
| No moving part is selected | Press **Select Moving Parts**. |
| These parents of the selected parts are not selected: … | Press **Select Parents**. |
| Only carries moving parts: … | Nothing. Moving parts hang on these, so the takes need them. |
| Helpers at the last check: … | Nothing. These are helpers of your rig without a mesh, and the game does not need them. |
| Selected, but does not move: … | Take the part out of the selection, unless the valve gear has to hold it still. The export works either way. |
| These parts move and are not selected: … | Export stops here. Click **Select Moving Parts** to bring them back. If another clip handles them, check the names and click **Leave Them Out**. Then export again. |
| Moves, but is not selected: … | The same parts, listed under **Selected Parts** before you export. |
| You left out: … | Nothing, if you meant to. To bring a part back, select it and export with **Only Selected Parts** on. |
| These parents of moving parts are hidden: … | Show them in the Outliner. |
| These parts move but are hidden, so the takes leave them out: … | Show them in the Outliner if the takes should move them. |
| These parts move but are not meshes, so the takes leave them out: … | Curves and texts stay out of the takes. Turn them into meshes in your model if players should see them move. |
| These joints open while the wheels turn: … by … mm. Check that the pivots and bone tips lie at the same depth. | The export works, but joints open. Press **Open the Repair**. |
| These joints open while the wheels turn: … by … mm. Check that each pivot or bone tip lines up with its pin and can reach all three stored positions. | The export works, but an end comes off its pin. Is the reverser stored too far? Press **Open the Repair**. |
| These joints open while the wheels turn: … by … mm, with another instruction | Do what the note says for the bone, empty or constraint it names. |
| … leaves …, in which it slides, by … mm while the wheels turn. | The export works, but the sliding part leaves its guide. Do what the rest of the note says, then press **Select Moving Parts** to check again. |
| … and … have circle centres within 2 mm in side view on the first frame at Neutral. | The add-on can't tell whether these two parts share a pin. If they do, follow the check in the note. If they only pass each other, no repair is needed. |
| These parts hang on something that is not in the takes: … | Nothing, when your model was exported with **Object Types** Empty, Armature and Mesh. If it was exported with all types, export it again with these three. |
| These parts hang on something that an FBX leaves out: … | Only with a **Top Part**. Turn a curve or a text into a mesh with **Object → Convert → Mesh**. Hang what a light or a camera carries on its own parent. Then export your model again. |
| This version of Blender cannot export one engine section. | Export with Blender’s built-in FBX exporter in Blender 4.2 to 5.3. |
| The top part "…" moves itself | Choose the part above it that stands still. |
| No part below "…" moves | Choose the top part of one engine section, or clear **Top Part**. |
| Apply Transform does not work with a top part | Turn **Apply Transform** off in **Model Export Settings** and in your model's own export. |
| Export incomplete. Written: … Not replaced: … | Close the program that uses the file, and check that you can write to the folder. Then press **Export Three Takes** again before you use these files. |
| Blender could not write … The old files are unchanged. | Read what Blender says at the end of the message. Correct it, then export again. |
| In the written takes, … differed from the rig by up to … | Check the motion of that part and its export settings, then export again. |
| The written takes are missing … | Check the selection and export again. |
| Files written. Comparison skipped because Apply Transform changes the axes. | Nothing. The files are there, but the add-on did not compare them with the rig. For the comparison, turn **Apply Transform** off for both the model and the takes, then export both again. |
| Files written. Comparison unavailable. | Check that the three files can be read, then export again. |
| These parts would stand wrong in the takes: …, by up to … mm | Something is stretched, or a part above has an uneven scale. An FBX cannot hold either. For the scale, select that part, choose **Object → Apply → Scale**, and export your model again. For something stretched, let the part follow two bones with **Inverse Kinematics**, as in [Valve gear: rig it in Blender](/BellsAndWhistles-Docs/0.4.1/valve-gear-rig/), or give the part itself the **Stretch To** constraint, along its own length. |
| These parts have shape keys: … | In a copy of your file, open the part's **Data** properties, then **Shape Keys**, and choose **Apply All** (Blender 4.5: **Apply All Shape Keys**) from the menu beside the list. |
| The takes have to hold one turn of the wheels. At frame … the wheels have made one turn, but the last frame is … | Set **End** to the frame that the panel names. |
| The takes have to hold one turn of the wheels. The wheels stand until frame … and have made one turn at frame … | Set **Start** and **End** to the two frames that the panel names. |
| The takes have to hold one turn of the wheels, and it has to take a whole number of frames. | Change the keyframes of the wheels so that they make one turn between the two frames that the panel names: the rotation at the second one differs by 360 degrees from that at the first. Are these wheels your model's own animation? Then export its ordinary clip again as well. |
| The takes have to hold one turn of the wheels. From frame … to frame … the wheels make less than one. | Set **Start** and **End** to one full turn. |
| The turn has to end as it began. At frame … these parts are not back where they were at frame …: … | Set **Start** and **End** to one full turn. Are the wheels back where they were? Then check the constraints of the parts that it names. |
| These parts use the same animation as "…": … The export holds it, so they would stand still in the takes. | Select these parts in **Object Mode** and choose **Object → Relations → Make Single User → Object Animation**. |
| These parts use the same animation strip as "…": … The export holds it, so they would stand still in the takes. | In the **Nonlinear Animation** editor, select the strips of these parts and choose **Strip → Make Single User**. Are the strips inside meta strips? Then select those first and choose **Strip → Remove Meta**. |
| Show these in the Outliner first: … | Some of the parts are hidden. Click their eye in the Outliner, then do what the rest of the message says. |
| No part moves between two frames | Set **Start** and **End** to one full turn of the wheels. |
| No other part in the takes moves with "…" | The reverser part you chose doesn't move the valve gear. Choose the part that does. |

**A locomotive with two engine sections** needs three takes for each section:

1. In the panel, choose the first section's top part under **Top Part**: the object that has the **AnimationMap** in Unity.
2. Press **Select Moving Parts**, then **Export Three Takes**. The files go into a folder named after the top part.
3. Choose the other section's top part and do step 2 again. The three reverser positions stay stored.
4. In Unity, assign each folder's takes to its own section. Then click **Set import settings**, which turns **Preserve Hierarchy** on for these six files where the model needs it. By hand, turn it on in each file's **Model** tab.

<a id="bake-your-first-three-takes"></a><a id="bake-one-wheel-revolution-at-each-reverser-setting"></a>

### Export the takes by hand

You can make the same three files without the add-on. The names are those of Blender 5.3.1.

1. **Open a copy of your Blender file.** Your original stays as it is.
2. **Set the timeline to one full turn.** Set **Start** and **End** to the frames of one full wheel turn, for example 0 and 60. Use the same turn as in your existing wheel animation. Jump between the first and the last frame: nothing may move.
3. **Put the reverser at full reverse.** This is the end of its travel for backing up. Write down its rotation: full forward is usually the same number with the other sign.
4. **Check that it stays there.** Drag through the timeline: the wheels turn, and the reverser stands still. If it jumps back, its own animation moves it: mute its track in the **Nonlinear Animation** editor, or right-click its **Rotation** and choose **Clear Keyframes**.
5. **Select the moving parts.** In the Outliner, hold **Ctrl** and click every part that the wheels or the reverser move, on both sides, and each parent above them up to the top of the model. Empties and armatures count as parts when your model has them. Select the reverser too if a moving part hangs below it in the Outliner; if nothing hangs below it, leave it out.
6. **Open the export.** Choose **File → Export → FBX (.fbx)**. Use the settings you used for your model. You don't remember them? Railroader's guide uses **Forward** Y Forward, **Up** Z Up and **Apply Scalings** FBX Units Scale.
7. **Change four settings.** Under **Include**, set **Limit to** to **Selected Objects**. Turn **Animation** on, and inside it set **Simplify** to 0 and turn **NLA Strips** and **All Actions** off.
8. **Export the first take.** Choose your pack's folder under `Assets/AssetPacks`, type `Reverse.fbx` and click **Export FBX**. Nothing needs a bake first.
9. **Export the second take.** Put the reverser in the middle. Select the same parts again, check the settings, and export `Neutral.fbx`.
10. **Export the third take.** Put the reverser at full forward. Select the same parts again, check the settings, and export `Forward.fbx`.

Then go on with [Part 2 in Unity](/BellsAndWhistles-Docs/0.4.1/valve-gear-a19/).

### Export without a bake

Blender's FBX export records each selected part as it stands at each frame, after constraints, inverse kinematics and parenting. So a rig that plays correctly in Blender can be exported as it is, at each of the three reverser settings. The [quick start](/BellsAndWhistles-Docs/0.4.1/valve-gear-quick-start/#part-1-export-the-three-takes-from-blender) does this. Use [Route 2](#keep-still-parts-out-of-the-takes), **Selected Objects** with **Simplify 0**, and turn off **NLA Strips** and **All Actions**.

We compared such takes with the live rig in Blender 5.3.1 at all 61 frames. On the starter, every part was within 0.002 mm of the rig and of the supplied takes. On a second rig, with inverse kinematics, a part parented to a bone and objects parented with **Keep Transform**, the parts were within 0.002 mm as well.

**Rods that stretch.** An FBX holds a place, a rotation and a size for each part, but no slant. So don't let a stretched helper carry a rod whose own axes point another way: the rod looks right in Blender and comes out wrong in the take. Two bones with **Inverse Kinematics**, as in [Valve gear: rig it in Blender](/BellsAndWhistles-Docs/0.4.1/valve-gear-rig/), keep the rod's length.

**The wheels stand still?** In Blender 5, an action in an NLA strip plays only through the strip's **Slot**. If the slot belongs to another object, the part stands still, and the export records it standing still without a message. Set the strip's slot to the part's own slot, or assign the action directly. Then drag through the timeline again before you export.

### Export the three takes

For a rig with several armatures or separately animated objects, a simple route is **one animation FBX per setting**. Put the reverser at the setting and export the same section root, parent chain and output names using the same FBX axis and unit settings as the ordinary model. Set the scene range to the single revolution. In **File → Export → FBX → Animation**, enable animation and turn off **NLA Strips** and **All Actions** so the scene exports as one take. For an animation-only export, include the wheels, rods and gear for this section and their required parent hierarchy. Keep the same names and parent paths as the ordinary clip. **Sampling Rate 1** and **Simplify 0** retain the held gear position as well as the wheel motion.

#### Keep still parts out of the takes

**What belongs in a take?** Only the parts that the valve gear and the drivers move or hold, and their parents. Delete nothing from the model: what you select for the export decides what goes into the take. Your other animations keep their own tracks and their own exports. Before you record a take, mute the reverser's own track, so that the reverser stands still.

With **Simplify 0**, Blender's FBX export writes keys for **every exported object and every exported bone**. This includes parts you never animated, such as the boiler, the cab, a truck or a valve. With **Key All Bones** on, which is Blender's default, it also writes keys for every bone of an exported armature at any Simplify value. [Blender 4.5 FBX exporter](https://github.com/blender/blender/blob/v4.5.0/scripts/addons_core/io_scene_fbx/fbx_utils.py#L1175-L1204)

So a take exported from the whole locomotive at **Simplify 0** keys parts that it never moves. Two things can then go wrong:

- Another animation of your locomotive moves one of those parts, for example a truck's wheels or a cab control. The companion reports [Another animation moves the same part](#another-animation-moves-the-same-part).
- The take holds a still part in a different place than the model has it, for example after an origin was moved in Blender. The companion reports [Still parts sit in a different pose than on the model](#still-parts-sit-in-a-different-pose-than-on-the-model).

There are two routes that keep still parts out. Start with Route 1 **only if every part the reverser holds still is a bone and no separate animation moves bones of an exported armature**. A plain object that must stay in a particular pose, even during just one take, needs Route 2. Another animation's armature must also be excluded with Route 2.

**Route 1: the whole locomotive with Simplify 0.1.** This is the value that [Railroader’s Blender and FBX workflow](https://docs.railroadergame.com/modding/blender-workflow/) uses.

1. Check the two conditions above, then export each take from the whole locomotive with **Simplify 0.1**. Leave **Key All Bones** on.
2. Export your other animations, such as truck wheels or a valve, with **Simplify 0.1** and **Key All Bones** off. If one must hold a part still, use **Selected Objects** with **Simplify 0**, including only its own parts and their parents.
3. In Unity, set **Animation Compression** to **Off** on every FBX.

Above 0, Blender leaves out constant object channels; **Key All Bones** keeps the bones. This works per channel: a plain object can keep its changing rotation while losing the constant position that the reverser holds away from the model's pose. Plain boiler, cab and truck objects can drop out altogether. The exporter keeps the first and last sample of each retained channel, but that does not prove that the authored endpoints match. Run **Validate and preview** and watch the full turn at all three settings.

On our practice rig, Blender **4.5.16** exported keys for **7, 6 and 7 of 21 parts** in reverse, neutral and forward at Simplify 0.1. Blender readback at 61 samples differed from Simplify 0 by at most **0.001 mm**, with **0.000°** measured rotation difference. Unity **6000.3.28f1**, with compression off, checked **241 samples per turn**: retained motion differed by at most **0.0003 mm** and **0.000°**. The loops closed within **0.5 mm and 0.2°**. These figures describe retained motion; they do not include the deliberately omitted held parts below.

Do not use **Simplify 1.0**, Blender's default. Our Blender 4.5.16 readback at 61 samples found a 1.6434 mm crosshead error, a 0.2341° link error and a 4.2989 mm error in a separate control animation against Simplify 0. These errors occur **within the turn**. The loops still closed, so the companion's loop check alone cannot detect them.

Route 1 drops a plain object in these two cases. Check your rig for them:

| Your rig has | What Simplify 0.1 does | What you see |
| --- | --- | --- |
| An **object that is not a bone** and that the reverser holds in place: still during the turn, in a different place for each reverser setting. A reach rod or a lift arm built as an empty is an example. | It leaves the object out of all three takes. | **No message.** The object stays where the model has it at every reverser setting. |
| An object that moves in forward and reverse and stands still in neutral | It leaves the object out of the neutral take only. | The companion reports [The takes do not key the same parts](#the-takes-do-not-key-the-same-parts). |

A **bone** held in the same way is retained while **Key All Bones** is on. Turning that option off on the valve-gear takes can silently drop the held bone, just as with the first object case.

Unity confirmed the silent loss: the held plain object was **120 mm** from its intended position in reverse and forward. With **Key All Bones off**, the held bone also lost **20°**. No message named either omitted part. A passing check cannot recover motion that was never exported.

**Key All Bones** has two sides. It keeps the bones that the reverser holds, which the takes need. It also keys every bone of every exported armature. Other animations can then conflict with the takes even when they never move the valve-gear bones. Turning **Key All Bones off on another animation** is suitable only when that other animation does not need held poses; otherwise export only its own parts with **Selected Objects** and **Simplify 0**. Keep **Key All Bones on for the valve-gear takes** in Route 1.

The reverse conflict also occurs: whole-locomotive takes key a separate armature that another animation moves. A Blender **4.5.16** fixture with a separate cab-control armature keyed both cab bones in every take at Simplify 0.1 with Key All Bones on. Unity **6000.3.28f1** reported a cab-control conflict on each of the three takes. Exporting only the valve-gear parts and their parents with **Selected Objects and Simplify 0** excluded the cab armature and passed the check.

**Route 2: Selected Objects with Simplify 0.** Use it for either plain-object case above or when another animation moves bones in an armature that Route 1 would include. It keys everything you select, so nothing is dropped.

1. In Blender, select only the parts the valve gear moves or holds: the armatures and the animated empties or objects.
2. Also select each parent that carries them, up to the top of the model, for example the main empty. The paths in the take then match the model.
3. Do not select the boiler, cab, trucks or any other part that the valve gear does not move.
4. Export each take with **Selected Objects** on and **Simplify 0**. Keep the other FBX settings the same as for the model.
5. Export your other animations with **Selected Objects** on and **Simplify 0**, and only the parts that animation moves or holds and their parents selected. Leave out armatures that the animation does not move.

A selected parent that stays still is harmless only when the take holds it where the model has it.

If the cab, brakes or opposite engine share the same armature, **Selected Objects** includes that entire armature and every bone in it. Move such bones to their own armature in the animation-only copy, or exclude that branch. Then check the three clips in the ADK. Keep the original model intact.

If your rig stores each complete setting in a single armature action, you can instead export one FBX with three named NLA strips. Use Railroader’s multi-clip settings and keep each strip to the same revolution. [Railroader’s Blender and FBX workflow](https://docs.railroadergame.com/modding/blender-workflow/)

On import, check that each take plays on the **original prefab** as a Generic looping clip. Watch both sides and check the clip’s animated properties. FBX export can add keys to uninvolved objects and bones.

**A take exported with Selected Objects holds only part of the locomotive.** Expect to see just the selected parts in that FBX. Use **Validate and preview** in the companion to see the take on the whole locomotive. Resolve any overlap with cab or brake tracks before you map the clips. Repeat for each independently driven section of an articulated locomotive.

**If still parts move out of place**, check which export supplied the model. In our Blender 2.91 test, each take’s first frame matched the model in the same FBX across all axis, **Apply Transform** and **Apply Scalings** settings we tried. We saw the problem only when playing a take on a model from a different export.

### Keep control animations separate

Review any existing cab reverser, power-reverser, brake, or [Driven Animation](/BellsAndWhistles-Docs/0.4.1/driven-animation/) clip that touches the same mechanism. A separate animation must not compete for properties owned by the blend of the three takes.

A cab lever can keep its own animation when it moves separate bones. If an existing clip also keys the valve gear, separate those tracks during authoring and check the resulting ordinary fallback animation too. The companion [names each conflict and the parts](#another-animation-moves-the-same-part). It deletes no curves. Railroader documents this overlap limitation in its [PropertyAnimation guidance](https://docs.railroadergame.com/modding/components/propertyanimation/).

<!-- The companion opens this address. Keep it beside the heading. -->

<a id="2-import-the-cycles-and-map-engine-sections"></a>

## 2. Import the takes and map engine sections

1. Drag your animation FBX files into your pack’s folder in the Unity **Project** window. The companion can do most of the next step: assign the takes, then click **Set import settings**. To do it by hand, select an FBX file. In its **Inspector**, open **Rig**, set **Animation Type** to **Generic**, then click **Apply**.
2. Open the **Animation** tab and enable **Import Animation**. In **Clips**, select the take for your wheel revolution, give it a recognizable name, and enable **Loop Time**. Repeat for any other takes in that FBX, then click **Apply**. Repeat these import settings for each animation FBX. [Unity animation import settings](https://docs.unity.com/en-us/engine/6000.3/manual/assets-and-media/asset-types/models/importing/class-animation-clip)
3. In the **Project** window, click the small arrow next to the FBX. Find the **animation clip** with the name you just set. That child asset is what you drag to **Reverse**, **Neutral** or **Forward** in the companion window. The practice pack supplies these clips as separate assets that you can drag directly.

**Assign the clip inside the FBX, not a copy.** A clip copied out of the FBX into its own `.anim` file, for example with **Edit → Duplicate**, is a separate asset. It does not change when you export the take again and Unity imports the FBX again, so the companion and the pack keep the old motion. The copy keeps the **Loop Time** setting the clip had when you copied it. If you assigned a copy, assign the clip inside the FBX instead, and check **Loop Time** on its **Animation** tab.

**Importing your own FBXs?** For the tested loose-FBX workflow, enable **Preserve Hierarchy**, turn off **Bake Axis Conversion** and **Optimize Game Objects**, and set **Animation Compression** to **Off**. Use matching import settings on all four takes of the practice mechanism. The starter supplies its tested settings in the Unity `.meta` files.

Leave **Resample Curves** on in the **Animation** tab. It’s on by default. The companion reads rotations the way Unity plays them, whether Unity stores angles or a quaternion, so the setting can differ between files. Keep **Anim. Compression** at **Off**.

Keep compression off even if validation passes. In the practice test, both **Keyframe Reduction** and **Optimal** changed retained motion by up to **10.8075 mm and 0.4942°** against the uncompressed Simplify 0 reference. Those loops still closed; validation is not a comparison against the original Blender motion.

On your own model, compare the ordinary driver's animated transform paths and properties with the three imported takes. Each take must include every property the ordinary driver moves or holds away from the model's pose. The companion allows an omitted position, rotation or scale channel only when the ordinary driver holds that channel at the model's pose. All three takes must key the same properties as each other. If validation reports a missing binding, compare the named path and property on the original prefab before you export again.

The companion finds the ordinary driver clip in the section’s existing `AnimationMap`. A map pairs a name with an animation clip, and the paths recorded by the clip start at the object carrying that map and its Animator. When you review your three assignments and click **Apply** in the companion, it writes the new map entries for you. Leave the working ordinary entry in place. [Railroader AnimationMap placement](https://docs.railroadergame.com/modding/asset-maps/)

The companion names the entries after your locomotive. For a locomotive with the identifier `yourname/ls-460-a1`, the map holds these names after **Apply**:

| Purpose | Map name |
| --- | --- |
| Existing ordinary driver animation | Your own name, for example `Drivers` |
| Forward take | `ValveGear.ls-460-a1.Forward` |
| Neutral take | `ValveGear.ls-460-a1.Neutral` |
| Reverse take | `ValveGear.ls-460-a1.Reverse` |

If you assign another clip where the map already uses the name, the companion adds a number, such as `ValveGear.ls-460-a1.Forward.2`. You can choose other names under [AnimationMap names (optional)](#animation-map-names). The ordinary wheel animation reference stays `Drivers`, so the pack keeps its fallback.

### Articulated locomotives

Think of the rear and front as two locomotives sharing one reverser handle. The handle tells both which gear setting to use. Each set of wheels tells **only its own rods** where they are in the revolution. Make three takes for the rear, then three for the front, using each section’s original wheel action.

The companion's articulated practice locomotive gives a concrete example. [Make it from the menu](#try-the-companions-practice-locomotives) and look at its prefab.

| Engine | Body in the model | Object with the AnimationMap | Ordinary wheel clip to keep | Takes you assign |
| --- | --- | --- | --- | --- |
| Rear engine, shown in the tool as **Main body** | `Body` | `Body` | `RearOrdinary` | `RearReverse`, `RearNeutral`, `RearForward` |
| Front engine, shown in the tool as `low_pressure` | `Front` | `Motion`, a child of `Front` | `FrontOrdinary` | `FrontReverse`, `FrontNeutral`, `FrontForward` |

Each map holds its ordinary wheel clip under the same name, `OrdinaryDrivers`.

Keep each engine’s wheels, rods and gear under its existing section in Blender. Use that engine’s ordinary driver clip to find its animation root (the object from which Unity reads the clip’s paths).

1. Expand the front engine's body in the Unity Hierarchy. Find the object with the Animator and AnimationMap that play its ordinary wheel clip. If it’s a child of the body, like `Motion` here, that child is the root.
2. Export the front takes with the same paths relative to that root. Keep its name, parent and working map.
3. Find the root separately for each remaining section. Each section has its own clip list, so the same map name can point to different takes.

The tool reads `low_pressure` from the locomotive definition. See [Railroader’s articulated locomotive structure](https://docs.railroadergame.com/modding/definitions/articulatedsteamlocomotive/).

**Try this in preview.** Tick **Configure** for both sections and click **Validate and preview**. Set the rear **Wheel speed (RPM)** to 0 revolutions per minute and the front speed to 12. Press **Play** and watch the rear crank pins while the front wheels and rods turn. Swap the speeds, then try two different speeds together. With both speeds at zero, move the reverser. The gear on each section should change setting while its wheels stay parked. Keep the wheel quartering in the original wheel animation. Railroader supplies the section’s phase offset.

If your pack can load without B&W, disable B&W and check both sections. Each should play its own ordinary wheel clip. With B&W enabled, a bad clip assignment affects only that section. It plays its ordinary clip while the other section keeps working.

## 3. Configure the ADK companion

Use the **Unity companion** for 0.4.1. [Install it](/BellsAndWhistles-Docs/0.4.1/valve-gear-a19/#open-valve-gear-in-unity) if you haven't yet.

### If the companion stops on an empty setting

An earlier companion can show this message when it opens a loco definition.

```text
Cannot access child value on Newtonsoft.Json.Linq.JValue
```

It happens when the locomotive’s definition holds an empty value (`null`) where the companion expects a group of settings. A component with `"parent": null` is one example. Your takes and your pack are not at fault. The companion for 0.4.1 reads such a group as if it weren't there.

1. [Install the companion](/BellsAndWhistles-Docs/0.4.1/valve-gear-a19/#open-valve-gear-in-unity) for 0.4.1. It takes the place of the one you have.
2. Reopen the valve gear window and click **Refresh packs**.

Your clip assignments and saved profiles stay in the project.

**Updating a pack you already have?** If you changed the locomotive in Railroader’s Definition Editor since the last ADK build, bring those edits into Unity first. Open **Railroader → Asset Packs**, select your pack and review the listed differences. Click **Pull** to bring the in-game edits into your project. Then open the valve gear window and click **Refresh packs** so you configure the latest locomotive definition. [Railroader’s pack workflow](https://docs.railroadergame.com/modding/adk/#asset-pack-workflow)

### Assign and build one locomotive

The companion finds the takes by itself. It looks in the pack's folder and its subfolders for a file or a clip named **Reverse**, **Neutral** or **Forward**, and also for names that hold the word, such as `RearReverse`. It offers only a clip that moves a part of this engine section. **Use these 3 takes** fills the empty boxes; the number on the button is the number of takes found. If more than one fits, the window names them, and you drag the right one into its box.

Check **Ordinary driver** as well as all three takes. If the window has no **Set import settings** button, there is nothing to change. Otherwise read the list above the button, click it and confirm with **Set**. **Undo won’t put these settings back.**

For the takes, Unity may need **Animation Type** set to **Generic**, **Loop Time** on, **Anim. Compression** off, and **Preserve Hierarchy** and **Bake Axis Conversion** matched to the model. The companion can also turn off compression on the ordinary driver FBX. File settings affect every clip in that FBX. After **Apply**, **Open Asset Packs** opens the window that builds.

1. Keep the same locomotive selected through **Apply** and **Build**. In the Valve Gear window, confirm the ordinary driver. On an articulated locomotive, tick **Configure** for each section you want to set up first. For the Blender starter, expand **Reverse**, **Neutral** and **Forward** under `Assets/AssetPacks/bw-blender-import-practice/Takes`. Drag each child clip to the matching **Reverse**, **Neutral** or **Forward** slot. With your own pack, use the folder that holds your takes.
2. Verify the source of each assignment. Click the assigned clip in its object field to locate it in the Project window. For the starter, all three paths must lead into **Takes**.
3. Click **Validate and preview**. Play a wheel revolution, park the wheel, and move the reverser. Use **Compare ordinary driver** at the same wheel position. If a part is missing, check the selected prefab and clip path. If the window lists problems instead of opening the preview, see [Fix a check the companion reports](#fix-a-check-the-companion-reports).
4. Save a copy of the editable pack before its first export. Choose **Review and apply valve gear**. The review opens in the window and changes nothing yet. Check the locomotive, ordinary driver, three takes and every listed file. The prefab appears if it changes. Click **Apply** to write the pack and its prefab’s AnimationMap, or **Cancel** to leave everything as it is. Check the mappings on any variant that shares this prefab.

   **Save profile** is optional. It remembers your editor selections: the ticked sections, the takes, the map names and the throw settings. **Restore profile** brings them back. If you close the window with unapplied throw settings, choose **Save** at the prompt to keep them in each changed locomotive’s profile. If a profile fails to save or its engine section is missing from the pack, the window stays open and identifies the problem.
5. [Build and zip this pack](#6-build-test-and-distribute) before selecting another locomotive. For the Blender starter the built folder is `bw-blender-import-practice`. Open its `Definitions.json` and check that the wheelset still names `OrdinaryDrivers` and the valve gear component names three distinct clips. The built folder also contains `Bundle`, `Info.json` and `Scripts/Data.rl`.

### Try the companion’s practice locomotives

For a shortcut using finished clips, choose **Railroader → Bells and Whistles → Create Valve Gear Practice Pack**. Refresh the pack list, select `bw-valve-gear-practice` and choose **Valve Gear Practice – Single**. Click **Use these 3 takes**, or assign **RearReverse**, **RearNeutral** and **RearForward** yourself. Finish the validation, Apply and Build steps above for this locomotive.

If the project already has a practice pack, the menu asks: **Make it again** moves the old folder, with everything you changed in it, to the Recycle Bin and makes a new one. **Keep it** leaves it alone.

After that build, select **Valve Gear Practice – Articulated**. Tick both **Configure** boxes. Set up **Main body** with the three **Rear** clips and **low_pressure** with the three **Front** clips. [Test the two section speeds independently](#articulated-locomotives), then validate, apply and rebuild the pack to include both configured locomotives.

**Updating an articulated locomotive.** Each **Configure** box selects a section for the current validation and export. If you already exported both sections, clearing the front box leaves its declaration and activation in place. Apply still writes that section's throw settings.

To return to rear-only gear, follow these steps.

1. Open a copy of the revision you saved before the first export. Carry over any unrelated edits you made later.
2. Configure and apply valve gear for the rear section only. Build from that copy.
3. Check that only the rear has a valve gear declaration and activation. The front should still use its ordinary driver clip.

For a second locomotive that shares the first model’s rig, preview its motion before reusing the same clips.

## 4. Preview both inputs before exporting

**Validate and preview** opens the preview in the window. It uses a disposable copy of the model, so your prefab stays untouched. It follows the same phase and blend rules as the game.

| Control | What it does |
| --- | --- |
| **Compare ordinary driver** | Shows the ordinary wheel clip instead of the blended takes |
| **Reverser** | A slider from −1, full reverse, to 1, full forward |
| **Reverse**, **Neutral**, **Forward** | Set the reverser to −1, 0 or 1 |
| **Main body wheel phase**, and one for each other section | The point in the wheel turn, from 0 to 1 |
| **Wheel speed (RPM)** | How fast that section turns while the preview plays. Minus is backward. |
| **Play** or **Pause** | Turns the wheels or parks them |

Drag in the picture to turn the model. Use the mouse wheel to zoom. If a section has [throw settings](#throw-settings), a line under the reverser buttons shows where its gear stands.

Use these scenarios to inspect your work:

| Preview check | What to look for |
| --- | --- |
| A complete revolution at each endpoint | Correct crank alignment, connected rods, and a clean loop seam |
| A complete revolution at intermediate settings | Joint separation, unexpected rod length changes, clipping, or a discontinuity near neutral |
| Fixed wheel phase while moving the reverser | Gear movement without rotating the wheels |
| Negative RPM with a forward reverser setting | Wheels and gear follow the wheel rotation rather than reversing because of the control setting |
| Articulated sections at different phases/speeds | Each mechanism follows its own drivers |
| Ordinary animation comparison | A usable fallback when the feature is unavailable |

:::note[Blending is an approximation]

**Check both ends of each link** through a full wheel turn at half forward and half reverse. Repeat on both sides in the game. Blending can pull a rod end away from its pin between the three recorded positions, even when it fits at all three.

| Mechanism | What we found at half gear |
| --- | --- |
| One-sided Blender practice rig | The link met both pins at reverse, neutral and forward. At half gear the largest measured gaps were **22.8 mm at the hanger** and **15.1 mm at the crank**. |
| An earlier set of A-19 takes | Offline sampling predicted a gap of up to about 8 mm. |

These figures describe those two mechanisms. Use your own preview to judge the fit.

:::

## Fix a check the companion reports

**Validate and preview** and **Review and apply valve gear** check your three takes first. If a check fails, the companion changes nothing and lists what to fix.

If your message looks different, check which companion you have. The window shows its version beside **Refresh packs**. The companion for 0.4.1 shows **Companion 0.4.1-preview.4** with a short code in brackets after it.

### Mistakes that are easy to make

| What happened | What the check says | What to do |
| --- | --- | --- |
| **Preserve Hierarchy** is off for the takes and on for the model | `The parts of the Reverse, Neutral and Forward takes are not found on the model, because Unity dropped the top part "Mechanism". Preserve Hierarchy is off for the files below and on for the model's file "…".` | Click **Set import settings** in the **Valve Gear** window. By hand: select each file in the **Project** window, turn **Preserve Hierarchy** on in its **Model** tab, and click **Apply**. Some checks wait until this is fixed, so more messages may follow. |
| No import setting was changed | The message above, and `Loop Time is off for this clip.` | Click **Set import settings**. |
| **Anim. Compression** is not **Off** | The check passes. The window says `Import settings to change: Anim. Compression`. | Click **Set import settings**. Compression changes the motion within the turn. |
| A part that the model does not have is in the takes, such as the reverser | `This take animates 1 part that the model does not have …`, with the name of the part | Take that part out of the selection in Blender and export the three takes again. |
| A parent was left out of the export | `The model has them below "…". The take was probably exported without that parent.` | Select that parent too and export the three takes again. |
| The takes were exported with other axes or another scale than the model | `100 times its size on the model`, or a part turned by a quarter or a half turn | Export the takes again with your model's **Forward**, **Up** and **Apply Scalings**. With the add-on, set them under **Model Export Settings**. |
| **Bake Axis Conversion** differs between the takes and the model | `The FBX … of this take and the model's FBX … are imported with different settings.` | Click **Set import settings**. By hand, set **Bake Axis Conversion** the same on both files and click **Apply**. |
| A wheel or a rod stands still in a take | `This take keys 1 part that the ordinary driver clip … moves, but holds it still.` | Play the timeline in Blender and find out why the part stands still. If an action strip moves it, its **Action Slot** must belong to that part. Then export again. |
| A copied clip is assigned instead of the clip inside the FBX | A note: `This take is the file …, a copy of the clip … inside …` | If you did not change the copy on purpose, assign the clip inside the FBX. |
| The model prefab moves a part away from its place in the FBX | `The model prefab moves this part from where the model FBX … has it …` | Open the model prefab, select the part, right-click the **Transform** header and choose **Modified Component → Revert**. |

When one of these causes explains a whole take, the check names only the cause. Other messages can follow once it is fixed.

### Read the list

The window groups problems by engine section and take, by the affected path, under **Apply** for files left changed after a failed restore or a failed reload after Apply, or under **Authoring** when the problem applies to the pack as a whole. File, profile and setup problems use the same list as clip checks. Each problem has these parts when they apply:

- **What is wrong**, with the measurement and the limit.
- **Where**: up to three parts, each with its path below the section's AnimationMap object. `Mechanism/ValveSlide: position Z` means the Z position of the object `ValveSlide` inside `Mechanism`.
- **Fix**: the step to take in Blender, Unity or the named file.

Below each problem, a **Guide** link opens the matching heading on this page.

**The message tells you to bake?** Some of the companion's fixes name **Bake Action**. You don't need it: export the take again, as the fix on this page says.

The summary says **Nothing was changed.** for validation and file-reading failures before Apply, and when a failed Apply restored the files. If files could not be restored, the **Apply** problem lists them instead. If Apply succeeded but the companion could not reload the pack, the message says that the pack **was applied**.

Click **Copy report** to copy the full list as text. The text holds up to 40 parts for each problem, not only the first three. It also names the companion version, the Unity version, your pack, your locomotive, its model prefab and each assigned clip with its length. It also includes a **Details** block for the error. Keep that block when you paste the report into your message to ask for help. It tells more than a screenshot.

### The take does not return to its starting pose

A take must loop. On its last frame, every part must be back where it was on the first frame. The companion compares the two frames for each part.

| Movement | Limit |
| --- | --- |
| Position | 0.5 mm, measured on the model |
| Rotation | 0.2° |
| Scale | Absolute difference of 0.0005 on each keyed axis |

**Most moving parts differ.** The message reads like this:

```text
This take does not return to its starting pose. 3 of 3 moving parts end in a different pose than they start. The largest gap is at Mechanism/LeadAxle: rotation ends 6.00° from its start (limit 0.2°). The take is 59 frames long at 60 frames per second. The ordinary driver clip is 60 frames long at 60 frames per second. The take probably lacks its closing frame.
```

The take probably lacks its closing frame. A 60-frame revolution needs frames 0 to 60. Frame 60 shows the same pose as frame 0. An export of frames 0 to 59 stops one frame short, so the wheels end 6° before a full turn.

Fix: In Blender, set the timeline's **Start** and **End** to a range whose last frame shows the same pose as the first, for example 0 to 60 for a 60-frame revolution. Then press **Export Three Takes** in [the add-on](#the-blender-add-on), or export the take again [by hand](#export-the-takes-by-hand).

**Only a few parts differ.** The message names them:

```text
1 of 3 moving parts does not return to its starting pose. The other parts do, so the frame range looks right.
  - Mechanism/ValveSlide: position Z ends 12.0 mm from its start (limit 0.5 mm)
```

Fix: In Blender, look at each part listed. Check its constraint or driver on the first and the last frame. Correct it there, so that the part ends where it starts. Then press **Export Three Takes** in [the add-on](#the-blender-add-on), or export the take again [by hand](#export-the-takes-by-hand).

**The position limit.** The companion measures the gap on the model. It includes each parent’s scale and rotation. For a parent that changes size or turns during the take, it uses the first frame. Even a small gap can exceed the limit if a parent scales it up.

### The takes do not key the same parts

All three takes must hold keys for the same parts and the same kinds of movement. The companion compares Neutral and Forward with Reverse. If Reverse itself has a problem that explains its curves, it compares with the next take instead.

```text
The three takes must key the same parts. Neutral lacks 4 curves on 1 part that Reverse keys.
  - Mechanism/RearAxle: rotation. Keyed in Reverse and Forward. Not keyed in Neutral.
```

Each line says which takes key the part and which do not. A rotation has four curves when Unity stores it as a quaternion, with **Resample Curves** on. It has three when Unity stores Euler angles, with **Resample Curves** off. A position or a scale has three.

**Resample Curves** is on by default. The companion compares the rotation as one movement, whichever way Unity stores it.

This often happens to a part that stays still at one reverser setting. The export leaves it out of that take.

Fix: In [the add-on](#the-blender-add-on), press **Select Moving Parts**, then **Export Three Takes**: all three takes then hold the same parts. When you export [by hand](#export-the-takes-by-hand), select the same parts for all three takes, including parts that stay still at this setting. Export every take with **Selected Objects** and **Simplify 0**, including their parents. A **Simplify** above 0 drops an object from a take in which it stands still. In Unity, set **Animation Compression** to **Off** on all three FBX files. Leave a part that should not follow the valve gear out of all three takes. See [Route 2](#keep-still-parts-out-of-the-takes).

### The take lacks parts of the ordinary driver clip

Each take replaces the ordinary driver clip while B&W runs. So each take must move everything that clip moves, or the wheels and rods would stop.

```text
This take lacks 4 curves on 1 part that the ordinary driver clip "RearOrdinary" keys.
  - Mechanism/RearAxle: rotation. Keyed in the ordinary driver clip. Not keyed in Neutral.
```

Fix: In [the add-on](#the-blender-add-on), press **Select Moving Parts**, select the listed parts as well, then press **Export Three Takes**. When you export [by hand](#export-the-takes-by-hand), select those parts too and use **Selected Objects** and **Simplify 0**, including their parents. See [Record drivers and valve gear together](#record-drivers-and-valve-gear-together).

**The take holds a part still that the ordinary driver clip moves.** In Blender, put the reverser at this take's setting, play the timeline and watch the part. If it stands still, find out what should move it. An action in an NLA strip plays only when the strip's **Action Slot** belongs to that part. Then press **Export Three Takes** in [the add-on](#the-blender-add-on), or export the take again [by hand](#export-the-takes-by-hand).

You can leave out a channel if the ordinary driver holds it at the model’s original position, rotation or scale. Each is checked separately. For example, **Simplify 0.1** can drop the position keys on a part that only turns.

For a held scale, the companion compares each axis with the model's scale on that axis. It accepts a ratio within 0.0005 of 1 (0.05%). For example, a model axis at 100 held at 100.001 counts as unchanged; an axis at 0.0001 held at 0.0002 does not. If the model axis has a magnitude below 0.000001, it compares the absolute difference with 0.0005 instead. An axis at 0 held at 1 is therefore a change; one held at 0 is unchanged. Keep a channel that shows or hides a part by changing its scale in every take that must hold it.

### Loop Time is off

The clip does not have **Loop Time** enabled.

Fix: Click **Set import settings** in the **Valve Gear** window. Or, in Unity, select the FBX and open the **Animation** tab. Under **Clips**, select the clip, enable **Loop Time** and click **Apply**. The message names the FBX and the clip. For a clip that is its own `.anim` file, select it in the Project window and enable **Loop Time** in the Inspector.

### The rig is not Generic

The FBX imports its rig as Humanoid, Legacy or None. The companion needs **Generic**.

Fix: Click **Set import settings** in the **Valve Gear** window. Or, in Unity, select that FBX, open the **Rig** tab, set **Animation Type** to **Generic** and click **Apply**. Do the same for the other takes.

### Another animation moves the same part

Two animations cannot move the same part. The message names the other animation of your locomotive and the parts both move.

```text
The animation "CabLever" of this locomotive and this take both move 2 parts. Two animations cannot move the same part.
  - Mechanism/LeadAxle: rotation
  - Mechanism/ValveSlide: position
```

Fix: Decide which animation owns each part listed. Either take the part out of the selection before you export the three takes, with [the add-on](#the-blender-add-on) or [by hand](#export-the-takes-by-hand), or remove it from the other animation. Cab controls, brakes and other wheelsets keep their own animations. See [Keep control animations separate](#keep-control-animations-separate).

**Parts you never animated.** The companion marks a part that one side keys but never moves:

```text
The animation "PilotWheels" of this locomotive and this take both key 1 part. Two animations cannot move the same part. The three takes never move it. Blender's FBX export keys every exported object when Simplify is 0, and every bone of an exported armature while Key All Bones is on. So a file exported from the whole locomotive keys parts it never moves.
  - MainEmpty/PilotTruck: rotation. Still in all three takes.
```

**Still in all three takes** means your takes hold keys for the part but never move it. The takes came from an export that included the part.

Fix: Export each take with **Selected Objects** and **Simplify 0**. Select every part that the wheels or the reverser move, together with the parents that carry them. Leave out everything else, such as armatures that only other animations move. In [the add-on](#the-blender-add-on), press **Select Moving Parts**, then **Export Three Takes**. Keep **Animation Compression Off** in Unity. If you prefer to export the whole locomotive, check the two conditions of [Route 1](#keep-still-parts-out-of-the-takes) first.

**Still in "PilotWheels"** means the other animation holds keys for the part but never moves it. This is common for bones: Blender keys every bone of an exported armature.

Fix: In Blender, export that animation with **Simplify 0.1** and **Key All Bones** off. If it must hold a part still, export with **Selected Objects** and **Simplify 0** instead, including only its own parts and their parents. Leave out armatures it does not move.

See [Keep still parts out of the takes](#keep-still-parts-out-of-the-takes).

### Still parts sit in a different pose than on the model

The companion looks at parts that the takes key but never move. If the takes hold such a part in a different place, rotation or size than the model has it, the part would jump when the valve gear plays. The limits are 0.5 mm, 0.2° and, on each scale axis, a size ratio within 0.0005 of 1 (0.05%). The size report cannot form a ratio for a model axis whose magnitude is below 0.000001; that axis contributes a ratio of 1. It therefore does not report a size change on that axis alone. This report limitation does not exempt the channel from the [ordinary driver check](#the-take-lacks-parts-of-the-ordinary-driver-clip) above.

```text
The three takes hold 4 still parts in a different pose than the model has them. The takes key these parts but never move them, so they would jump when the valve gear plays. The largest gap is at MainEmpty/Frame: held 2000 mm from its place on the model (limit 0.5 mm). Only the place differs. Size and rotation match. That points at an origin or a parent that changed in Blender after the model was exported. Blender's FBX export keys every exported object when Simplify is 0, and every bone of an exported armature while Key All Bones is on. So a file exported from the whole locomotive keys parts it never moves.
  - MainEmpty/Frame: held 2000 mm from its place on the model (limit 0.5 mm)
  - MainEmpty/Boiler: held 1616 mm from its place on the model (limit 0.5 mm)
  - MainEmpty/Cab: held 900 mm from its place on the model (limit 0.5 mm)
  - MainEmpty/PilotTruck: held 400 mm from its place on the model (limit 0.5 mm)
```

A size is compared on each axis using the ratio of the held size to the model's size. A part held at another size along one axis only is listed as, for example, `1, 2 and 1 times its size on the model along X, Y and Z`. Below a moving parent, the same scale rule applies and the text says `on its parent`.

Each distance is measured on the whole model, so a part that only follows a moved parent is not listed. Below a parent that the takes move, the line says **from its place on its parent**.

The message is reported once for the engine section, not once for each take. Where the difference shows a likely cause, the message names it:

| The message says | Likely cause | Fix |
| --- | --- | --- |
| The model prefab moves these parts from where the model FBX "…" has them | The prefab has an override, and the takes hold the parts where the FBX has them. | Open the model prefab and select each part listed. In the **Inspector**, right-click the **Transform** header and choose **Modified Component → Revert**. Or, in Blender, move the parts by the same offset as the prefab does and export the takes again. |
| Only the place differs | An origin or a parent changed in Blender after the model was exported. | In Blender, compare the origin and the parent of each part listed with the file the model was exported from. Then export the model and the takes again from one file. Or [keep the still parts out of the takes](#keep-still-parts-out-of-the-takes) with one of the two routes. |
| The parts are turned by a quarter turn or a half turn | The axis settings differ between the model and the takes. | In Unity, select the FBX of each take and the FBX of the model. On the **Model** tab, set **Bake Axis Conversion** the same on all of them. In Blender, export the takes with the same **Forward**, **Up** and **Apply Transform** settings as the model. |
| The parts are 100 times larger, or 100 times smaller | **Apply Scalings** differs between the model and the takes. | In Blender, export the takes with the same **Apply Scalings**, **Forward** and **Up** settings as the model. This guide uses **FBX Units Scale**, **Y Forward** and **Z Up** for both. |
| No cause named | The difference fits none of these patterns. | Export the model and the takes from one Blender file with the same FBX export settings, and import them in Unity with the same settings. Or [keep the still parts out of the takes](#keep-still-parts-out-of-the-takes). |

The companion does not check a part that a take moves, a part held in a different pose in each take, or a part that the ordinary driver clip holds in the same pose as the takes.

**Some parts have a prefab offset and others don't.** The companion compares the takes with the prefab, not with the model FBX. It names the prefab override only when every part listed has one. In a mixed list it can say **Only the place differs**, even if you never changed an origin or a parent in Blender. Check each object’s **Position** in the model prefab against the FBX.

If the ordinary driver clip holds the object where the takes do, you get no warning. You can also [keep the object out of the takes](#keep-still-parts-out-of-the-takes).

The companion reads the held pose the way Unity plays it. If an edited clip keys only some axes, Unity uses 0 on the other position axes and 1 on the other scale axes. That can move a part away from its pose on the model.

### The take holds more than part movement

A take may only key the position, rotation and scale of parts that the model has. The companion reports these cases.

| The message says | Fix |
| --- | --- |
| The take animates parts that the model does not have below the section's AnimationMap | In Blender, export each take with the same parent chain and the same object and bone names as the model. In Unity, enable **Preserve Hierarchy** on the FBX. Parts of another engine section belong in that section's own takes. If the model has most of those parts below one parent, the companion names that parent: the take was probably exported with **Selected Objects** and without it. Select that parent together with the parts and export again. |
| `The take has one part more than the model: "…".`, or several parts | In Blender, leave the named parts out of the selection and export the three takes again. If your locomotive needs them in the game, select them and export the model's FBX again instead. |
| `The model's FBX "…" is older than "…".` | If you changed a parent or a name in Blender, export the model's FBX again too. |
| The take holds curves that do not move a part | Remove those tracks from the take, for example shape keys, visibility or material tracks. Then export it again. |
| The take holds tracks that swap objects | Remove those tracks from the take and export it again. |
| The take holds animation events | In Unity, select the FBX and open the **Animation** tab. Select the clip, open **Events**, delete each event and click **Apply**. |

### The clip cannot be used

| The message says | Fix |
| --- | --- |
| No take is assigned for a setting | Assign one take to each of **Reverse**, **Neutral** and **Forward**. |
| One clip is assigned to two settings | Assign a different take to each setting. Each take is recorded with the reverser held at that setting. |
| The clip is not saved in the project, is a Legacy or Humanoid clip, or is 0 frames long | Choose a clip imported from your FBX with **Rig** set to **Generic**. The take must cover one full wheel revolution, for example frames 0 to 60. |
| The clip has no animation curves | In [the add-on](#the-blender-add-on), press **Select Moving Parts**, then **Export Three Takes**. Or export the take again [by hand](#export-the-takes-by-hand), with **Animation** turned on. In Unity, enable **Import Animation** on the FBX's **Animation** tab. |
| The rotation of a part lacks one or more of its four curves | In [the add-on](#the-blender-add-on), press **Export Three Takes**. Or export the take again [by hand](#export-the-takes-by-hand), with **Simplify 0**. In Unity, set **Animation Compression** to **Off**. |
| The rotation of a part lacks one or more of its three curves. Each line names the axes the take keys, such as `rotation has X and Y of X, Y and Z`. | The same fix as for four curves. This is a rotation stored as Euler angles. Unity plays 0 on an axis the take does not key, so the part would turn. |
| Unity cannot read some curves | In Unity, right-click the FBX and choose **Reimport**. If the message stays, press **Export Three Takes** in [the add-on](#the-blender-add-on), or export the take again [by hand](#export-the-takes-by-hand). |
| Unity did not keep these import settings | Check that the file and the `.meta` file beside it are not read-only. Then choose **Set import settings** again, or set them in the **Inspector**. |

### Animation map names

The companion stores each take in the model's AnimationMap under a name. The three names must differ. None may be the name of the ordinary driver clip or a name that another clip already uses.

Open **AnimationMap names (optional)** and give each take its own name. Keep the ordinary driver entry. Packs that can load without B&W use this clip when B&W is missing.

### The model or section setup

These messages are about the prefab or `Definitions.json`, not about a take. The companion shows the first setup problem for a section. Fix it and check again; a later problem may then appear. For example, an earlier Animator is reported before a disabled Animator on the AnimationMap.

| The message says | Fix |
| --- | --- |
| The model prefab must be a `.prefab` file directly in the pack folder | In **Model prefab**, choose the pack's own editable prefab, not the FBX. |
| The prefab has another name than the definition's `modelIdentifier` | Choose the prefab with that name, or correct `modelIdentifier` in `Definitions.json`. |
| The model prefab has no direct child with the name in `bodyTransform`, or has several | Check that the right model prefab is selected. Give each section body its own name directly below the prefab root, and use that name as the `bodyTransform` path. |
| Two engine sections use the same `bodyTransform` or share one AnimationMap | Give each engine section its own body and its own AnimationMap below that body. |
| There is no AnimationMap on or below the section body | Open the model prefab and add the ADK AnimationMap component to the object that holds the section's animated parts. Add the ordinary driver clip to it. |
| The AnimationMap object, one of its parents or its Animator is switched off | Open the model prefab and enable it. |
| The game animates the drivers through another Animator | Put the AnimationMap with the ordinary driver clip on the object that has that Animator, or remove the extra Animator. |
| The AnimationMap has no clip under the ordinary driver's name, or the definition names none | Add the ordinary wheel clip to the AnimationMap under that name, or correct the animation `clipName` of the driver wheelset in `Definitions.json`. |
| No engine section is selected | On an articulated locomotive, tick **Configure** for at least one engine section. |

### Pack files cannot be read or written

The companion names the affected path when a file or folder cannot be read or written, is missing, is in use or has a path that is too long. This also covers the pack list and saved profiles. Profiles live under `ProjectSettings/BellsAndWhistles/ValveGear/` in the Unity project, outside the pack folder.

| The message says | Fix |
| --- | --- |
| The file or folder could not be read, with an access error | Check that your account has permission to read this file or folder, and close any program blocking access. Then choose the button again. |
| The file or folder could not be written, with an access error | Clear the file’s Read-only setting, or check it out in your version control. Close any other program that has it open. Then choose the button again. |
| The file or folder is missing | Check the path and restore any missing file or folder, then try the button again. |
| Another program is using the file | Close the program that has this file open, such as a text editor or a sync client, then try the button again. |
| The path is too long | Move the Unity project to a shorter path, reopen it, then try the button again. |
| `Info.json` or `Definitions.json` is not valid JavaScript Object Notation (JSON) | Correct the file at the reported line, then choose **Refresh packs**. This also applies when the error is found during Review. |
| A saved profile is not valid JSON | Correct the file at the reported line, then choose **Restore profile**. |
| The pack was applied, but the companion could not reload it | Resolve the file or setup problem shown here, then choose Refresh packs and select the locomotive again. |
| The file no longer lists exactly one locomotive with the selected identifier | Restore one entry for that locomotive in Definitions.json, then choose Refresh packs. |
| A named temporary file could not be removed after writing a pack file | Close the program that has the temporary file open, delete that temporary file, then choose Review and apply valve gear again. |
| An earlier Apply did not finish with this file. Kept file: … | Follow **Couldn’t restore a file?** below with the kept file, then choose the button again. |
| The file changed or went missing after you reviewed it | Check the file on disk and restore it if needed. Then review again. |

A JSON value of the wrong kind names the file, the field and the required kind: an object in braces, a list in square brackets, text in quotes, a whole number without a decimal point, a number the game can read, or `true` or `false`. An array entry includes its field and index, such as `dependencies.required[1]` or `bodyTransform.path[0]`. Correct that field in the named JSON file. This includes saved profiles as well as pack files.

Use plain decimal numbers in the definition. The companion checks how the game’s JavaScript Object Notation (JSON) reader will interpret them.

| Field | What to write |
| --- | --- |
| Index | Write `0`, `1` or `100`. The game requires a whole number without a decimal point. The companion flags `0.0`, `1.0` and `1e2`. |
| Quoted values | The reader accepts a quoted integer such as `"1"` and a quoted phase such as `"0.25"`. Use a decimal point even if Windows uses a comma. The game can read a comma as a thousands separator. |
| Missing index or phase | Omit the field to use zero. An explicit `null` fails validation. |

Avoid unsigned hexadecimal and octal literals above the integer range. The game wraps them to negative numbers. The companion does not apply that conversion.

**This is not a finite number.** A `phaseOffset` of `NaN`, `Infinity` or a value too large for a phase, such as `1e39`, stops **Validate and preview** and **Review and apply valve gear**. No preview starts and no file changes.

**Fix: Set phaseOffset in Definitions.json to a finite number between 0 and 1, such as 0 or 0.25.**

Use the locomotive, section and value in the message to find the entry in `Definitions.json`. Review checks unselected sections too because their values would remain in the file. If the file uses only carriage returns (CR) for line endings, the report may show the parsed value (`1E+39`) in place of the original spelling (`1e39`).

If a profile holds no sections, **Restore profile** names the profile and says **No authoring assignments were restored. Save the profile again from the current assignments.** Your assignments stay as they were. A profile with an invalid field also leaves the current assignments in place. A shortened `names` or `clips` list restores the supplied entries and leaves the missing entries empty; check the take assignments before previewing or reviewing.

Other unexpected file errors still ask you to use **Copy report** when requesting help. The report keeps the error details.

**Apply failed?** Click **Copy report** first. If the companion says **Nothing was changed**, fix the problem it names and follow the retry step.

**Couldn’t restore a file?** Stop before you click Apply again.

1. Close any program holding the files open.
2. Open the pack folder in File Explorer. Unity doesn't show the kept copies; their names end in `.old.tmp`. Compare each one with the current file. Save a separate copy of anything already at the original path before replacing it.
3. If the original is missing, put the kept copy you chose back under the original name.
4. Check the pack and your latest edits. Follow the retry step in the report. If it calls for **Review and apply valve gear**, check the list again before clicking **Apply**.

**Changed a file while the review was open?** Click **Refresh packs**, pick the loco again and check the changes. Open a fresh review before you hit **Apply**. Switching to Play Mode also clears the review. Switch back to **Edit Mode** to import or apply. Use **Play** in the Valve Gear window to spin the wheels.

**Applied, but couldn’t reload?** The changes are already on disk. Fix the problem in the report, click **Refresh packs** and pick your loco again.

### Apply removes or rewrites an entry that holds comments

Apply writes its entries into your own `Definitions.json` and `Info.json` and keeps every other character, comments included. Before anything is written, the review lists each place where it cannot keep a comment, and names it by its key, its component, its locomotive and its line.

| The review says | What happens |
| --- | --- |
| **Apply removes** … **so the comments in it are lost** | An entry the companion takes away goes with the comments inside it, after its colon or inside its value. A comment on its own line above it or after it stays. |
| **Apply rewrites** … **as a whole, so the comments in it are lost** | A list that gets shorter, or a value that changes kind, is written again in full, without the comments inside it. |
| **The companion cannot keep the layout of** the file | The file holds something the companion does not edit, such as a constructor value. Apply writes the file in a standard layout, with two-space indent, your line ends and no comments. |

Choose **Apply** to write the file this way, or **Cancel** to keep the file as it is. To keep the comments, move them out of that entry first.

<span id="5-review-the-proposed-exported-configuration"></span>

## 5. Review the exported configuration

The companion checks valve gear when you open a pack, review your assignments and apply them. If a check fails, the message names `Definitions.json`, the loco and the component.

| The message says | What to check |
| --- | --- |
| `schemaVersion must be the integer 1.` | Write the JSON integer `1`, without quotes or a decimal point. `1.0` is not a schema version. |
| `Set engineSetIdentifier to the exact engine-set identifier, or an empty string for the main body.` | Use `""` for the main engine, or the exact engine-set identifier, with the same capital letters. Leading or trailing spaces are reported rather than trimmed. Correct the engine-set identifier and the matching declaration together. |
| `forward, neutral and reverse must each name an AnimationMap clip.` | Supply all three values as non-empty text in quotes. Use each clip's AnimationMap name. |
| `forward, neutral and reverse must name three distinct AnimationMap clips.` | Give each take its own AnimationMap name. |
| `Duplicate valve gear declarations for the same engine section: …` | Keep one valve gear component per engine section; the message lists the component names. |

Fix: Correct the named valve gear entries and engine-set identifiers in Definitions.json, keeping one entry per engine section, then choose Refresh packs and review again.

Engine set identifiers match exactly, letter case included, wherever a locomotive's parts name them: `engineSetIdentifier` here, `@engineSet:` in a [flexible connector](/BellsAndWhistles-Docs/0.4.1/flexible-connectors/#parts-on-an-articulated-locomotives-engine-set), and a steam plant's engine set binding. When a name differs from exactly one engine set of the locomotive only in letter case, the message goes on with a sentence that names that engine set, for example `"Low_Pressure" differs from the engine set "low_pressure" only in letter case. Engine set names must match exactly: write "low_pressure".`

Parameter names are case-sensitive. For example, `Component "gear": key "Forward" is not read. Use "forward".` points out a misspelt key in a rejected declaration. An extra `Forward` key does not replace a valid `forward` key. Opening a pack does not silently rename identifiers or parameter keys.

**Read-only example.** If you used **Apply**, you can skip this example. The companion writes the entries for you and keeps the ordinary driver assignment. The example shows what the two engine sections of an articulated locomotive with the identifier `yourname/articulated-engine` look like inside `definition.components`, in a pack that also loads without B&W.

```json
{
  "bw-valve-gear-main": {
    "kind": "Script",
    "enabled": false,
    "scriptAsset": "alex6511/ValveGear",
    "parameters": {
      "schemaVersion": 1,
      "engineSetIdentifier": "",
      "forward": "ValveGear.articulated-engine.Forward",
      "neutral": "ValveGear.articulated-engine.Neutral",
      "reverse": "ValveGear.articulated-engine.Reverse"
    }
  },
  "bw-valve-gear-section-66726f6e74": {
    "kind": "Script",
    "enabled": false,
    "scriptAsset": "alex6511/ValveGear",
    "parameters": {
      "schemaVersion": 1,
      "engineSetIdentifier": "front",
      "forward": "ValveGear.articulated-engine.Forward",
      "neutral": "ValveGear.articulated-engine.Neutral",
      "reverse": "ValveGear.articulated-engine.Reverse"
    }
  }
}
```

- A conventional locomotive uses only `bw-valve-gear-main`. The articulated example has an additional section actually named `front`.
- The last part of `bw-valve-gear-section-66726f6e74` is the section's identifier, `front`, in hexadecimal. If you write a component by hand, you can choose another key.
- Write one declaration for each section. Each one finds its clip names in that section's own map, so both sections can use the same names.
- `enabled` is `false` here because `Scripts/Data.rl` [switches the component on](#optional-activation-and-ordinary-fallback). In a pack that requires B&W, the companion writes `true`.

### Throw settings

A section's valve gear component takes three optional parameters, in degrees. With them you export the takes once with a generous throw, then tune the throw without exporting again. `schemaVersion` stays 1. Without them, the reverser chooses the blend as in [How the takes are used](#how-the-takes-would-be-used). Set them in the companion, write them in `Definitions.json`, or type them in [the game's editor](#edit-the-valve-gear-in-the-games-editor).

| Parameter | Unset means | Valid when set | Meaning |
| --- | --- | --- | --- |
| `takeThrow` | No throw settings. The reverser chooses the blend. | 0.1 to 90. Needed when either of the other two is set. | How far the Reverse take and the Forward take each sit from the Neutral take, as recorded. It describes your takes and moves nothing by itself. |
| `neutralOffset` | 0 | Between −`takeThrow` and +`takeThrow`, not at either end | Where this section's neutral sits, measured from the Neutral take. Positive is toward the Forward take. |
| `throwLimit` | As far as the takes allow: `takeThrow` minus the size of `neutralOffset` | Above 0. The size of `neutralOffset` plus `throwLimit` is at most `takeThrow`. | How far this section moves from its neutral at full reverse and at full forward. |

For the cab reverser, from −1 at full reverse to +1 at full forward, the section works out:

```text
angle    = neutralOffset + reverser × throwLimit   (degrees from the Neutral take)
position = angle / takeThrow                       (from −1 to +1 within the takes)
```

The blend then uses the position in place of the reverser. At position 0.5, for example, it shows half the Neutral take and half the Forward take. The reverser is the value the cab lever shows.

For a section whose takes are recorded at −30°, 0° and +30° (`takeThrow` 30):

| Settings | Full reverse | Neutral | Full forward |
| --- | --- | --- | --- |
| `takeThrow` 30 only | −30°, the Reverse take | 0°, the Neutral take | +30°, the Forward take |
| `takeThrow` 30, `throwLimit` 20 | −20°, position −0.667 | 0° | +20°, position 0.667 |
| `takeThrow` 30, `neutralOffset` 6, `throwLimit` 20 | −14°, position −0.467 | +6°, position 0.2 | +26°, position 0.867 |
| `takeThrow` 30, `neutralOffset` 6 | −18°, position −0.6 | +6°, position 0.2 | +30°, position 1 |

The third row in `Definitions.json`:

```json
"parameters": {
  "schemaVersion": 1,
  "engineSetIdentifier": "front",
  "forward": "ValveGear.articulated-engine.Forward",
  "neutral": "ValveGear.articulated-engine.Neutral",
  "reverse": "ValveGear.articulated-engine.Reverse",
  "takeThrow": 30,
  "neutralOffset": 6,
  "throwLimit": 20
}
```

Use the settings to lower the throw until nothing clips, or to move a section's neutral by a few degrees. Leave `throwLimit` unset to keep the largest throw around a moved neutral. What they cannot do:

- Show a pose outside the recorded takes. B&W blends the three recorded poses and cannot add an angle to them. A section whose neutral plus throw reaches past its takes needs takes recorded further out, or recorded around its own neutral.
- Make an in-between pose exact. Between two takes the gear shows a blend, not a recorded pose. Takes recorded far apart are less exact in between: a rod or a link can look shorter or pass through a part near the middle. Check half gear in the preview.
- Give a different throw forward and backward. One `throwLimit` applies to both.

**To move the takes further out or closer:** in [the add-on](#the-blender-add-on), turn the reverser to the new angle, the same to both sides of neutral, press **Store Reverse** and **Store Forward**, then **Export Three Takes**. Or export the takes [by hand](#export-the-takes-by-hand) at the new angles. Then set `takeThrow` to the new angle.

A section with a refused value is not driven: it plays its ordinary wheel animation, and its valve gear does not follow the reverser. The other sections of the locomotive run on. One warning names the section, the values and the ways out. It stands in `Player.log` and in the game's **Log** window. Change the values as the message says, build the pack again and install that build:

| The message says | What to check |
| --- | --- |
| `takeThrow must be a number of degrees.` (the same for the other two) | Write a JSON number, without quotes. |
| `neutralOffset and throwLimit need takeThrow: set takeThrow to the angle from the Neutral take to the Forward take, as baked, in degrees.` | Set `takeThrow`, or remove the other two. |
| `takeThrow 0.05 degrees is below the smallest it may be, 0.1 degrees: set it to the angle from the Neutral take to the Forward take, as baked.` | Set `takeThrow` to the angle you turned the reverser by, from 0.1 to 90. |
| `takeThrow 120 degrees is above the largest it may be, 90 degrees: set it to the angle from the Neutral take to the Forward take, as baked, or bake the Reverse and Forward takes closer to the Neutral take.` | Set `takeThrow` to the angle you turned the reverser by, or export the Reverse and Forward takes closer to the Neutral take. |
| `neutralOffset 31 degrees lies at or past the Forward take at 30 degrees (takeThrow), which leaves no throw. Set it from -20 degrees to 20 degrees, or bake the Reverse and Forward takes further out and raise takeThrow.` | Set `neutralOffset` inside the range the message gives, or export the takes further out and raise `takeThrow`. |
| `throwLimit 0 degrees is not above 0. Set it above 0 degrees and at most 24 degrees, or leave throwLimit unset to throw as far as the takes allow (24 degrees).` | Set `throwLimit` inside the range, or remove it. |
| `neutralOffset 8 degrees and throwLimit 25 degrees reach 33 degrees from the Neutral take toward the Forward take, but the takes are at 30 degrees (takeThrow). Set throwLimit above 0 degrees and at most 22 degrees, or set neutralOffset from -5 degrees to 5 degrees, or leave throwLimit unset to throw as far as the takes allow, or bake the Reverse and Forward takes further out and raise takeThrow.` | Follow one of the choices the message gives. Without `neutralOffset`, the message begins `throwLimit 35 degrees reaches 35 degrees from the Neutral take`. |

The figures in each message come from your own values.

**In the companion.** Each section has the three settings under its takes. Open **Throw settings (optional, as baked)**; once a setting has a value, the title reads **Throw settings**.

1. Enter **Take throw** first. Or choose **Measure take throw**, then the button **Use** with the angle beside the reverser's own part, such as its reverse shaft.
2. Type **Neutral offset** and **Throw limit**, or move their sliders. You can use a decimal point or a comma. To unset a value, empty its field.
3. Watch the preview. It follows every change.
4. Choose **Review and apply valve gear** to write the values.

In the window, the messages above name the settings **Take throw**, **Neutral offset** and **Throw limit**.

| The companion says | What to do |
| --- | --- |
| One of the messages above, after **Validate and preview** or **Review and apply valve gear** | Open **Throw settings** under that section and change the values until the red message under them is gone. Then choose the button again. |
| `The pack … no longer has this locomotive, so its throw settings cannot be saved. This window no longer keeps them. They were: …` | If you renamed the locomotive, select it and enter the values from the message again. |

### Edit the valve gear in the game's editor

In the game's editor, a Script component with Script Asset `alex6511/ValveGear` shows its settings as fields: **Engine Set Identifier**, **Forward**, **Neutral**, **Reverse**, **Take Throw**, **Neutral Offset** and **Throw Limit**. Other keys are listed under **OtherParameters** with their types and values. See [Fields for the B&W Script Assets](/BellsAndWhistles-Docs/0.4.1/editor-authoring/#fields-for-the-bw-script-assets) for what is saved and for the [throw settings](/BellsAndWhistles-Docs/0.4.1/editor-authoring/#valve-gear-fields).

#### Testing in the in-game editor

The game’s editor doesn’t run `Data.rl`, so optional gear stays switched off there. Don’t tick **Enabled** to work around it. Saving it that way can break the pack for players without B&W.

If your pack has a `Data.rl`, the editor's preview shows the valve gear even though `Definitions.json` has it off, and a line above its **Enabled** box says so. You don't need to switch it on by hand to see it. Saving keeps it off. If your `Data.rl` adds the valve gear with `definitions.merge` instead, it isn't in `Definitions.json`, and the editor doesn't show it. See [Optional parts in the editor's preview](/BellsAndWhistles-Docs/0.4.1/editor-authoring/#optional-parts-in-the-editors-preview).

To check the gear with the drivers and the cab reverser, build the pack and test it in the game, as [If the locomotive stays on ordinary gear](#if-the-locomotive-stays-on-ordinary-gear) describes.

If you change the valve gear in the game's editor, bring the edits into Unity with **Pull** before you run the companion again, as [Updating a pack you already have](#if-the-companion-stops-on-an-empty-setting) describes.

### Optional activation and ordinary fallback

This fallback works for packs that can run without B&W. For an oil or wood burner, go straight to [B&W parts in this pack](#bw-parts-in-this-pack).

`Scripts/Data.rl` is a file Railroader reads as it loads your pack. **Apply** creates it if needed. If the pack already has a startup function, the companion adds a check there for compatible B&W support and keeps the pack’s other instructions. Players without that support get the ordinary driver animation. The companion adds one call there to its generated block, which switches each part on only when Bells and Whistles has loaded that part's feature.

If **Apply** stops with a message about `Data.rl`, keep the original file. Send the exact message, the pack name and the locomotive name to whoever maintains your pack’s script, or [report it](#feedback-requested-from-modders). The review stops before changing the pack when it cannot safely add the check.

| Installation or configuration | Result |
| --- | --- |
| B&W 0.4.1 or later and a valid setup | Variable valve gear follows the wheels and the reverser |
| B&W absent, or too old to have valve gear | The ordinary animation plays. The game logs no unresolved valve gear Script error. |
| Invalid clips, or a game version in which B&W can't drive the gear | `Player.log` holds the reason, and the ordinary animation plays |

### B&W parts in this pack

Under the selected pack, the companion says whether the pack loads without Bells and Whistles. It lists each B&W part in `Definitions.json` with its state, under **Parts**. This section is for the whole pack, not only for valve gear. If it reports nothing, you can leave it alone.

**Burning oil or wood?** When the companion spots the burner, it shows **Requires Bells and Whistles**. Without B&W the game looks for coal. Put one burner on the engine. Check the slots on its tender. If the engine carries its own fuel, give it exactly two slots.

- **Oil** needs `toolshed/bunker-c` in gallons. **Wood** needs `rr/pulpwood` in pounds in Railroader 0.6.3.
- Give **water** its own `rr/water` slot in gallons.
- The companion flags a missing, duplicate or mismatched slot. Fix it in [the fuel car's definition](/BellsAndWhistles-Docs/0.4.1/alternative-firing/#configure-the-fuel-car), then choose **Refresh packs**. Check tenders in other packs and changes made by scripts yourself. Apply leaves the slots alone.

Choose **Review pack changes**. If you see changes, read the list and choose **Apply**.

- **Also loads without Bells and Whistles** is available for packs without oil or wood firing. Each part is switched off in `Definitions.json`. A component kind such as `alex6511.DrivenAnimation` becomes a Script component with the same settings under `parameters`. One generated block in `Scripts/Data.rl` switches each part on when Bells and Whistles has loaded its feature. In `Info.json`, `alex6511/bells-and-whistles` leaves `dependencies.required`. If the block switches at least one part on, `load.after` gets `alex6511/bells-and-whistles` and the game requirement becomes `rr/game >=0.6.3` or stays stricter.
- **Requires Bells and Whistles.** The parts are switched on, the generated block is removed, and `alex6511/bells-and-whistles` is added to `dependencies.required`. The added entry has no version. For a pack with valve gear, change it to `alex6511/bells-and-whistles >=0.4.1`. The companion keeps an entry you wrote yourself.

Good to know:

- The horn selector stays switched off in both: Bells and Whistles reads it while it is off.
- Check your own `Data.rl` by hand. The companion can spot a quoted `scriptAsset` name or simple strings joined with `+`. If your script builds the name some other way, check the line the companion flags. Use a quoted name to get the optional choice back if the pack has no burner.
- The companion leaves your own script outside the generated block alone. A line inside `if definitions._getDefinition("<marker>") != null { }` for its own feature runs only when Bells and Whistles has loaded that feature. For a line without it, the companion shows the `if` line to put around it.
- Lines you write inside the generated block go when the companion writes the block again. The review names them first, here and in the valve gear step.
- Changing from **Requires** to **Also loads without** and back does not give the same bytes: parts keep `"enabled": true`, converted components keep the Script form, and `load.after` keeps its entry. The pack reads the same in the game.

**Seeing “This pack does not load without Bells and Whistles”?** Choose **Cancel** and check the named parts. For example, the game needs B&W to read `alex6511.DrivenAnimation` even when the part is off. If your pack can run without B&W, choose **Also loads without Bells and Whistles** to convert that part. Otherwise choose **Requires Bells and Whistles**.

Build the pack again in **Railroader → Asset Packs**.

### If the locomotive stays on ordinary gear

The Unity preview shows the clips you assigned. To check what the game can play, start with the [dependency setting](#bw-parts-in-this-pack) you chose.

| Pack setting | What happens when B&W is missing |
| --- | --- |
| **Also loads without Bells and Whistles** | The startup script leaves valve gear off. You see the ordinary wheel animation. The log has no valve gear message. |
| **Requires Bells and Whistles** | The pack needs B&W to load. Install B&W 0.4.1 or later before testing the gear. |

After **Apply**, check these five things before you try your loco.

1. Build the pack again in **Railroader → Asset Packs** and install that build. A build from before **Apply** has no valve gear in it.
2. The game has **Bells and Whistles 0.4.1 or later**. Earlier public versions don't provide valve gear. Check `"version"` in `Info.json`, inside the `bells-and-whistles` folder in the game's `Mods` folder. The companion's own list calls it the runtime from the valve gear developer kit.
3. The game's `Mods` folder holds **only one copy** of Bells and Whistles. Remove an earlier one before you install 0.4.1.
4. In Railroader, **Preferences → Features → Experimental → Allow DLL Mods** is on. The companion's own list calls it **Allow Unsafe DLL Mods**. Restart the game after you change it.
5. Enable **Bells and Whistles** and the **locomotive pack** under **Mods** on the main menu.

**Check `Player.log`.** Start the game, load a save, place the locomotive and close the game. On Windows, open `%USERPROFILE%\AppData\LocalLow\Giraffe Lab LLC\Railroader\Player.log` (you can paste that path into File Explorer). Search for `Bells and Whistles`, for `Valve gear` with a space and for `ValveGear` as one word. The lines use both spellings.

| You find | It means | Do this |
| --- | --- | --- |
| No line beginning `Bells and Whistles <version> loaded.` in the current session's log | Runtime startup is not confirmed. The log may be from another session, or startup may have failed. | Check the session, earlier load errors, the installed mod and **Preferences → Features → Experimental → Allow DLL Mods**. Restart after fixing installation or settings. |
| `Bells and Whistles <version> loaded.` | The runtime reached its startup message. This alone does not confirm valve gear is available. | Check that the version is 0.4.1 or later, and look for the missing-feature message below. |
| `Bells and Whistles is running without: valve gear` (the line may name other parts too) | The runtime loaded, but its valve gear part did not. An earlier line, `Could not load valve gear: ...`, gives the reason. | [Report the problem](#feedback-requested-from-modders) with both lines. |
| `pack <pack>, definition <locomotive>, ValveGear components [<ids>], section '<name>': <error>` | The runtime found your valve gear and could not use it. The error names the clip or the section. `main` is the main engine. | Fix what the error names, run **Apply** again and build the pack again. |
| `Cab reverser lever: Field not found: '<name>'. The valve gear and Driven Animations with input reverser follow the reverser by themselves instead of the cab lever.` | The runtime could not read the cab lever in this game version. The gear still works. It eases to each new setting at the lever's rate, without reading the lever. | [Report the problem](#feedback-requested-from-modders) with the line and the game version. |
| `pack <pack>, definition <locomotive>, ValveGear components [<ids>], component '<id>': unknown engine section '<name>'.` | The component names an engine section that the locomotive does not have. When the name differs from one engine set only in letter case, the line goes on with a sentence that names that engine set and the spelling to write. | Correct `engineSetIdentifier` in that component to the engine set's exact identifier, or remove the component. Then build the pack again. Running **Apply** alone does not fix it: the companion matches the identifier exactly, so it writes a second valve gear component beside the old one. |
| `RolloutPlantBuilder: <locomotive> is articulated; only its primary engine set is modelled, so tractive effort is understated.` | This is the game's own line, not one of Bells and Whistles. When the game's automatic engineer plans its driving, it counts only the first engine set. The locomotive still pulls with all its engines. | Nothing. It is not a fault of your pack. |
| `Valve gear is off on "<locomotive>" (component "<id>"): the locomotive runs normally, and its valve gear plays the ordinary animation. …` | The pack's valve gear component stayed switched off. After **For the author:** the line names each cause that is sure. It comes once for each kind of locomotive after you load a save. It also stands in the game's **Log** window, which does not open by itself for it. | See [the causes](#valve-gear-is-off-on-a-locomotive) below. |
| B&W 0.4.1 loaded, and there is **no line with `Valve gear` or `ValveGear`** | There is no valve gear diagnostic. Working gear and a locomotive whose model has not been loaded are silent. | If the gear does not move, check the three files below from the installed pack. Then use the [runtime check](#check-which-animation-is-running) below to distinguish waiting, invalid and active sections. |

The runtime does not write a line when valve gear works. So an empty search does not prove that it works.

#### Valve gear is off on a locomotive

An optional pack ships its valve gear component switched off, and its `Scripts/Data.rl` switches it on when Bells and Whistles is there. When it stays off, B&W writes the line `Valve gear is off on …`. If you only installed the pack, tell its author. The line can name more than one cause; correct each of them.

| After "For the author:" the line says | What to do |
| --- | --- |
| `nothing in the pack's Scripts/Data.rl switches component "<id>" on`, or `the pack has no Scripts/Data.rl, so nothing switches component "<id>" on` | In Unity, open **Railroader → Bells and Whistles → Valve Gear** and choose **Review pack changes** under **B&W parts in this pack**. The log line calls this button **Review and apply**. Read the changes and choose **Apply** if offered. Then build the pack again and install that build. |
| `the game loads this pack before Bells and Whistles, so its script finds no valve gear support`, or `…, which is too early for valve gear` | Follow the same steps. For optional packs, the companion adds Bells and Whistles to `load.after` in `Info.json`. |
| `the game stopped the pack's Scripts/Data.rl with the error …, which may be the reason` | Correct the script at the line that the error names. Did the companion write that line? Then do the same as above instead. |
| `the game also stopped the pack's Scripts/Data.rl with the error …` | Correct the script, and do the same as above. |
| `a script of this pack or of another one added component "<id>" or switched it off` | Search the `Scripts/Data.rl` of this pack, and of your other packs that change this locomotive, for the component's name. |
| `the reason is not known` | Search `Player.log` for lines about this pack's `Scripts/Data.rl`. |

The **Log** window opens by itself only for a warning or an error. When a pack's script stops, the game reports its own error and opens the window for that.

Did you switch the component off on purpose? Then ignore the line. The game's editor does not write it.

**If B&W is optional**, check these three files from the same build. When B&W or its marker is missing, the locomotive uses its ordinary driver.

| Built file | What to look for |
| --- | --- |
| `Definitions.json` | The valve gear Script starts with `enabled: false`. |
| `Info.json` | **Apply** adds `alex6511/bells-and-whistles` to `load.after`. |
| `Scripts/Data.rl` | The generated startup hook checks `definitions._getDefinition("alex6511/valve-gear-api-v1")`. It enables the selected component identifiers (IDs) only if that marker exists. |

Keep unconditional B&W imports out of the startup script. If you set `"enabled": true` by hand on a component the script activates, the game logs an error for that component when B&W is absent.

For an optional pack the companion writes one block for its B&W parts, between `// BEGIN B&W generated parts v1` and `// END B&W generated parts v1`. If an earlier companion wrote a valve gear block, the next **Apply** replaces it. In a pack that requires B&W, **Apply** writes the component with `enabled: true`, and there is no block.

The companion updates only the entries it writes in `Definitions.json` and `Info.json`. It leaves the rest of each file alone, including the layout, comments and line endings. If you apply the same assignments again, it leaves both files alone.

### Check which animation is running

If you need to confirm that B&W is driving the rods, use the runtime check below. With the locomotive stopped, look for `active`, a steady wheel phase and changing weights as you move the reverser.

For a closer look, use a **separate runtime script** in a pack that requires `alex6511/bells-and-whistles >=0.4.1`. Import `alex6511/BWAnimation` as `animation`. With a loaded car object, read:

```text
let support = animation.capabilities()
let gear = animation.valveGear(car)
```

1. Read `support["valveGearAvailable"]`. If false, inspect `support["valveGearError"]` for the reason.
2. Check `gear["ok"]` before reading its value. On failure, inspect `gear["code"]` and `gear["message"]`. On success, read `gear["value"]["sections"]`. An empty list means the query found no enabled valve gear declarations on that car. Recheck the activation marker and component IDs.
3. Find your `engineSetIdentifier` in the returned rows. The main engine uses an empty identifier.

| Section status | What it means |
| --- | --- |
| `waiting-for-model` | The section has no active driver yet. |
| `invalid` | Read `error` and check the named section or clip. When a missing section differs from the engine set only in letter case, the message names the engine set too. |
| `unavailable` | B&W can't drive valve gear in this game version. Read `error` for the reason. |
| `active` | Read the sampled phase, reverser and blend weights. |

The `reverser` value follows the cab lever. It can take about a quarter of a second to reach a new setting. The row’s `position` (where the section sits within the takes) and `angle` (degrees from the Neutral take) follow that displayed value. Without [throw settings](#throw-settings), `position` equals `reverser` and `angle` is null.

Use `animation.observeValveGear(car, callback)` to follow changes as the model loads. The ordinary `animation.snapshot(car)` call inspects Driven Animation, a separate feature.

## 6. Build, test, and distribute

1. After **Apply**, open **Railroader → Asset Packs**. On the first build, set **Paths → ModDev** to `Documents/Railroader/ModDev`.
2. Click your pack in the list, then click **Build**. **Build ADK Packs**, which stands there before you choose a pack, builds every pack of the project. If Unity warns that you would overwrite newer work from the game, cancel. Use **Pull**, refresh the pack and check your assignments before applying again.
3. Test the built pack in Railroader as well as in the preview. Use the checks below.
4. Zip **only the built folder for your pack** from `ModDev`. Keep its contents together. Keep the editable source, companion, authoring profile and Blender project in your own project.
5. Tell players to extract that folder into `Documents/Railroader/Mods`. If your pack requires B&W, list Bells and Whistles 0.4.1 or later in your requirements. For an optional pack, explain that players need B&W to see variable valve gear.

See [Railroader’s build and distribution instructions](https://docs.railroadergame.com/modding/adk/).

- Forward and reverse travel, coasting, wheelslip, and stationary reverser changes.
- Both endpoint and intermediate reverser settings.
- Independent articulated engine movement.
- Model reloads and returning to a previously unseen locomotive.
- An optional pack still loads and plays the ordinary wheel animation when B&W is missing. A required pack should report the missing dependency.
- Cab controls, brakes, other animations, and multiplayer client appearance.

A successful ADK build alone does not complete those checks.

<span id="feedback-requested-from-modders"></span>

## Report a problem

Post on the [Nexus Mods page](https://www.nexusmods.com/railroader/mods/2742), or [open an issue](https://github.com/Alex6511/BellsAndWhistles-Docs/issues/new) if this guide is wrong or unclear. Name the section of this page you used. For a problem in Unity, paste the text from **Copy report**. For a motion that looks wrong, name the mechanism, the wheel phase and the reverser setting. For a problem in the game, add the lines from `Player.log` and your B&W and Railroader versions.
