---
title: Contributing to the documentation
---

Build the guides and examples from the public [BellsAndWhistles-Docs repository](https://github.com/Alex6511/BellsAndWhistles-Docs). You can do this without a copy of Railroader or the private mod source.

| Task | Check |
| --- | --- |
| Edit a current page | Preview the result and follow the examples. |
| Change a release page | Follow the [archive correction process](/BellsAndWhistles-Docs/versions/#correcting-an-archive). |
| Publish a change | Run the checks below and review the deployed page. |

## Preview and edit

Install Node 24, then run:

```sh
npm ci
npm run dev
```

Open the local address printed by Astro. Edit Markdown or MDX in `src/content/docs/`; navigation is in `config/sidebar.mjs`. Downloadable examples live in `public/`.

Use Starlight callouts and components. Local site links include the `/BellsAndWhistles-Docs/` base path. Preserve public web addresses (URLs) when reorganizing content.

## Verify

```sh
npm run check:audit
npm run build
```

The build verifies frozen version hashes, all local page and asset links, section anchors, version navigation, and search output. Generated files go in `dist/`. The maintenance check fails when a substantive review is overdue.

Base testing claims on recorded results or maintainer reports. The maintainer confirmed in-game testing of Bells and Whistles (B&W) 0.3.0. The current guides cover B&W 0.3.1 and target Railroader 0.6.2 or later. [Runtime validation](/BellsAndWhistles-Docs/runtime-validation/) lists the exact tests and the remaining multiplayer checks. Keep each claim with the version it covers.

## Publish

Open a normal pull request. The Docs workflow runs the checks before changes reach `main`, then publishes the site to GitHub Pages. Manual runs publish only from `main`; weekly scheduled runs audit without redeploying.

Publishing uses this public repository's own workflow token and requires no private source access. Review imported pages and examples before publishing; exclude implementation files, binaries, credentials, internal paths, and private history.

Read [Versions and audits](/BellsAndWhistles-Docs/versions/) before preparing a release or correcting an archive.
