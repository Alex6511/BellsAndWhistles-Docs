---
title: Versions and documentation audits
editUrl: false
---

Choose the Bells and Whistles (B&W) version you installed from the menu at the top of the page.

| If you need | Choose |
| --- | --- |
| The guides for B&W 0.4.1, the current version, on Railroader 0.6.3 or later | The entry that begins with **0.4.1** |
| The instructions and examples for an older download | The matching release |
| The original standalone bell mod | **Tender Bells 1.0.0**, which predates the combined mod |

Check the game version separately. [Runtime validation](/BellsAndWhistles-Docs/0.4.1/runtime-validation/) lists what was checked for B&W 0.4.1, with the earlier results below it. The maintainer confirmed in-game testing of 0.3.0. Versions 0.2.1 and 0.2.0 were prereleases. The first archives reproduce the guides from their release tags.

## When to audit

Review affected guides, release notes, installation steps, compatibility statements, configuration fields, defaults, examples, and troubleshooting:

- In every code pull request (PR) that changes user-facing or author-facing behavior.
- Before every mod release, including prereleases and patch releases.
- After a supported Railroader update, dependency change, or reported documentation defect.
- At least every 30 days, even if no release is planned.

The weekly Docs workflow checks the build, archive integrity, links, search output and review date. Investigate failed runs. Compare the instructions with the actual behavior and record the evidence in `public/maintenance.json` before changing its date.

GitHub can disable scheduled runs when a public repository is inactive. After a period of inactivity, check that the schedule is on and run the workflow manually.

## Future plans

**Future plans** holds [proposals for features that no release has yet](/BellsAndWhistles-Docs/future-plans/). For example, the Additional Sign Placement API is planned for **B&W 0.4.2**. B&W 0.4.1 doesn’t include it. The proposed features, interfaces and release dates can change.

The snapshot command excludes `future-plans/` content and its navigation from release archives. Before documenting a delivered feature, review its implemented behavior and validation evidence, then move the accepted guide into the appropriate authoring documentation. Preserve existing archived versions.

## Prepare a release snapshot

1. Finish the current guides and examples for the intended B&W version. Review compatibility and testing evidence, including maintainer reports; retain confirmed limitations. Check the actual release package's version, minimum game version and exported application programming interfaces (APIs) against the docs, and finish the integrations described as development before freezing them.
2. Set `current.version` and its development label in `public/versions.json` to the version being prepared. Update the maintenance audit with actual evidence.
3. Freeze the reviewed content. For example:

```sh
npm run version:snapshot -- 0.4.1 prerelease "Railroader >=0.6.3" "Tested in-game; confirmed by the maintainer"
```

This creates a separate content tree, sidebar, and copy of downloadable assets. Internal links point into that version. It refuses to overwrite an existing archive and records a SHA-256 digest of the snapshot. Use the actual compatibility and validation evidence, not the example text blindly.

4. Review the snapshot as its own release documentation, including development or installation notices. Run `npm run check:audit` and `npm run build`. If a correction is required after creation, record an erratum as below rather than silently changing the digest.
5. Open a documentation PR, merge after checks, and verify the deployed web address (URL) for that version and [version manifest](/BellsAndWhistles-Docs/versions.json).
6. In the private code repo, record the public docs PR and URL, run its release-documentation gate, and only then tag/publish the mod. The snapshot can be published ahead of the mod; its presence alone is not proof that a mod binary has been released.
7. Add the actual release date to the manifest after publication. Advance the development version when work on the next version starts. Preserve all prior snapshots and URLs.

## Correcting an archive

Routine changes go into development docs. An archive correction must fix documentation for that same release, not backport a later feature or imply retesting. State the reason in a dedicated PR and run:

```sh
npm run version:erratum -- 0.2.1 "Correct the documented field name to match this release"
```

The command increments the archive revision and records the previous digest, correction reason, and date. Reviewers must verify the change against that release. The build fails if snapshot content changes without a corresponding recorded revision. Git history retains the earlier text and metadata.

For a compatibility or testing correction, append `--railroader "corrected compatibility"` or `--validation "corrected evidence"` to the erratum command. A metadata-only correction increments the revision and retains the content digest.

## Publication boundary

The docs site is built entirely from this public repository. Release gates in the private code repository read the public manifest and deployed archive; the public workflow has no private repository token. Keep private code PR links and implementation evidence in the private code PR. Public documentation should describe supported behavior and public validation limits.


## Rights and practice files

**Bells and Whistles. All rights reserved.** This includes the mod, Blender add-on, Unity companion and original guides and illustrations.

The following practice assets are dedicated under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

- The two teaching rigs, `ValveGear-Rig-Practice.blend` and `ValveGear-Rig-Practice-2.blend`.
- The original bench model, `ValveGearPractice.blend`, and its four matching exports, `Ordinary.fbx`, `Reverse.fbx`, `Neutral.fbx` and `Forward.fbx`.

Existing practice packs and starter assets marked CC0 1.0 keep that dedication. It excludes the tools that create them and other models or exports with the same filenames.

Third-party works retain their own terms and notices. The A-19 and other Lunar Locomotive Works (LLW) assets belong to their respective owners. Showing them in the tutorial grants no rights to those assets.
