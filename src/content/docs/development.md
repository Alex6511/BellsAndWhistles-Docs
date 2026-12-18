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

Open the public documentation repository in a terminal. Use Node.js 24. Run the first command to install the project’s dependencies and the second to start the local site.

```sh
npm ci
npm run dev
```

Open the address Astro prints in the terminal.

| To change | Edit |
| --- | --- |
| Page text | The Markdown or MDX file in `src/content/docs/` |
| Navigation | `config/sidebar.mjs` |
| Downloads and images | Files in `public/` |

Check the page in the browser. Follow the instructions from the first step and open each file a reader needs.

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
