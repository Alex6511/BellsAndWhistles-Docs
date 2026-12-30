---
title: "Example: Virginian AE aux tender"
editUrl: false
---

Use this example to let an auxiliary water car refill the Virginian Class AE 2-10-10-2’s tender.

| Check in your installed pack | Value in this example |
| --- | --- |
| Pack and version | `eilelwen/vgn-ae-210102`, version 1.0.0 |
| Auxiliary car | `eilelwen/vgn-ae-at` |
| Water storage | One 20,000-gallon `rr/water` slot at index `0` |

Check the identifiers and slot before editing. A later pack may use different values or already include the fix. If it does, [check the result](#check-the-result) before adding anything.

## Make the changes

1. **Fix the water slot index.** Set `slotIndex` to `0` on the `lt-water` LoadTarget and the `la-water` LoadAnimation. You can do this in the editor or in `Definitions.json`.

    If these components have `"slotIndex": 1` while the aux car has only one water slot, they point past the end of its slot list. Set both to 0 for that layout.

    Water columns skip a target whose slot index is past the last slot, so the car can't be filled. The game logs `target LoadTarget Water index 1 is out of range`.

2. **Add the Script component.** In `Definitions.json`, find the `components` of `eilelwen/vgn-ae-at`. Add the `aux-tender` entry from [aux-tender-component.json](/BellsAndWhistles-Docs/0.4.1/aux-tender/example/aux-tender-component.json), next to the existing `ctrl-bodytext` components. Keep `"enabled": false`.

    In the editor: Add Component → Script, identifier (ID) `aux-tender`, Script Asset `alex6511/AuxTender`, Enabled unticked. See the [in-game editor guide](/BellsAndWhistles-Docs/0.4.1/editor-authoring/#aux-tender).

3. **Add the load-order hint.** In `Info.json`, add `"load": { "after": ["alex6511/bells-and-whistles"] }`.

4. **Add Scripts/Data.rl.** Add this file to the pack. The pack's existing `Scripts/Main.rl` is unchanged.

    If you already have `Data.rl`, keep it. Copy the whole `if` block into your existing `modifyDefinitions` function. Keep your other changes outside the block, so they also run for players without B&W.

    ```text title="Scripts/Data.rl"
    // Turns on the aux tender script only when Bells and Whistles provides it, so the car still
    // loads cleanly, with no warnings, for players who don't have that mod.
    func modifyDefinitions(definitions) {
        if definitions._getDefinition("alex6511/aux-tender-api-v1") != null {
            definitions.merge("eilelwen/vgn-ae-at", {
                "definition": { "components": { "aux-tender": { "enabled": true } } }
            })
        }
    }
    ```

    <a href="/BellsAndWhistles-Docs/0.4.1/aux-tender/example/Scripts/Data.rl" download="Data.rl">Download Data.rl</a>

    Keep the leading underscore in `_getDefinition`. Railroader 0.6.3 has no `getDefinition`, and a script that calls it stops with an error.

    **Did you copy this file from an earlier guide?** Two lines are worth checking:

    - `getDefinition` without the underscore stops the script, as above.
    - `== null { return }` at the top leaves the function early when B&W is missing. In a file that holds only the water car change, that does no harm. In a longer `modifyDefinitions`, players without B&W lose every change below that line. Use the `if` block above instead.

## Check the result

1. Load a game without Bells and Whistles. The aux car should appear and work as a normal water car, with nothing new in the game's **Log** window.
2. Install and enable Bells and Whistles. On the auxiliary car, open **Customize → Auxiliary Tender**.
3. Couple the filled car behind the AE’s tender. If the tender has room, click **Top Off Tender Now**. Look for **Feeding the tender** and check that water leaves the auxiliary car as the tender fills.
