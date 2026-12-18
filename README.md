# Bells and Whistles documentation

**All rights reserved.** See [rights and practice files](LICENSE.md) for the Creative Commons Zero (CC0) 1.0 exceptions and third-party notices.

[Read the documentation](https://alex6511.github.io/BellsAndWhistles-Docs/).

This repository publishes the player guides, author guides and examples for Bells and Whistles (B&W). The mod itself lives in a separate private repository.

| If you want to | Start here |
| --- | --- |
| Use the mod | [Installation](src/content/docs/installing.md) |
| Build a content pack | [Author guide](src/content/docs/authors.mdx) |
| Set up valve gear in the unreleased Preview 4 kit | [Part 1 in Blender](https://alex6511.github.io/BellsAndWhistles-Docs/future-plans/valve-gear-quick-start/) or [Part 2 in Unity](https://alex6511.github.io/BellsAndWhistles-Docs/future-plans/valve-gear-a19/) |
| Edit this site | [Contributor guide](src/content/docs/development.md) |

The site uses **Astro and Starlight**, matching the framework used by the official Railroader documentation. Starlight Versions adds release-specific navigation and search.

## Development

Use Node 24 (or Node 22.23.4+):

```sh
npm ci
npm run dev
```

Before opening a pull request:

```sh
npm run check:audit
npm run build
```

The build verifies frozen archive hashes, internal links and anchors, version navigation, and search assets. GitHub Actions builds every pull request (PR), publishes `main` to GitHub Pages, and audits the site weekly.

## Versions and maintenance

The development pages describe **B&W 0.3.1**. Check the game version separately. The [version manifest](public/versions.json) lists the minimum Railroader version and the build used for testing.

Use the version selector for the frozen 0.3.1, 0.3.0, 0.2.1 and 0.2.0 guides or the earlier Tender Bells 1.0.0 guide. Each archive keeps that release’s examples and interfaces. The maintainer confirmed in-game testing of 0.3.0.

- [Maintenance and versioning guide](src/content/docs/versions.md)
- [Contributor guide](src/content/docs/development.md)
- [Repository instructions](AGENTS.md)
- [Machine-readable versions](public/versions.json)
- [Latest maintenance audit](public/maintenance.json)

Every release gets a frozen snapshot before the mod is tagged. Routine updates affect development docs; archive corrections require an explicit, recorded erratum. A documented review is due at least every 30 days and after relevant mod or game changes.
