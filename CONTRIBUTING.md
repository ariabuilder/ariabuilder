# Working on a fork

Development of the desktop prototype has ended. We’re no longer reviewing issues or pull requests. The notes below describe the original development environment for anyone exploring the code.

Before distributing a fork, choose your own app identity and follow the [trademark guidelines](TRADEMARKS.md). Packaged builds check GitHub for updates. Review `build.publish` in `package.json` and `electron/updater.ts` so your builds use your own update source or disable update checks.

## Local setup

You need Node.js `>= 22.12.0` and npm. Native modules such as `node-pty` need
a compiler toolchain (Xcode Command Line Tools on macOS, `build-essential` on
Debian/Ubuntu, Visual Studio Build Tools on Windows).

```bash
npm ci
npm run dev
```

This starts Vite and opens the Electron shell against the local dev server.

When you open a project, Aria starts a localhost Astro dev server for that
folder, reports its lifecycle in the workspace, and stops it when the
session or app closes.

## Common commands

```bash
npm run test:fast
npm test
npm run build
```

Use `npm run test:fast` while you work (typecheck, unit tests, and project /
runtime / git smokes). `npm test` also packages for the host OS and runs
`smoke:packaged`.

Quit any running Aria before `smoke:packaged`. Electron’s single-instance lock
is process-wide.

Changes confined to the listed project documents and GitHub configuration
run documentation and workflow checks. All other changes require the full
Linux, macOS (arm64 and x64) and Windows jobs, including the production
dependency audit, packaging and installed app tests.

Other smokes, when you need them:

- `npm run smoke:project` — filesystem, scanner, recents, and symlink safety
- `npm run smoke:runtime` — Astro process startup, readiness, and shutdown
- `npm run smoke:git` — Git workspace smoke
- `npm run smoke:real-astro` — runtime smoke against `ARIA_SMOKE_ASTRO_PROJECT`.
  Not part of `npm test`.
- `npm run smoke:installed` — installed artifact smoke against the Astro
  fixture. Needs a package in `release/`.

`smoke:packaged` boots the packaged binary with an isolated `--user-data-dir`
and checks `window.aria` IPC for `getVersion` and `sessions.list`. It does not
open a project, scan files, or start Astro.

## Packaging

`npm run build` packages for the current host OS. Artifacts land under
`release/`.

| Command | Output |
| --- | --- |
| `npm run build` | Host platform package under `release/` |
| `npm run dist:mac` | macOS dmg + zip, arm64 and x64. Run on a Mac or in CI. |
| `npm run dist:mac:arm64` | macOS dmg + zip, arm64 only |
| `npm run dist:mac:x64` | macOS dmg + zip, x64 only |
| `npm run dist:linux` | Linux AppImage. Run on Linux or in CI. |
| `npm run dist:win` | Windows NSIS installer. Run on Windows or in CI. |

On Ubuntu 24.04+, running an AppImage typically needs libfuse2:

```bash
sudo apt install libfuse2t64
```

## Project boundaries

- Product UI lives in `src/`. It is unprivileged Vue. Talk to the OS only
  through `window.aria`.
- Privileged work lives in `electron/`: filesystem, processes, IPC handlers,
  Astro ownership, Git, terminal, and agent tools.
- Shared types and pure logic live in `shared/`. Do not put privileged Node
  APIs there.
- Build, dev, and smoke scripts live in `scripts/` and `tests/fixtures/`.
- Validate IPC and agent input at the boundary (Zod).
- Project writes go through path safety, an open session, and project trust
  (`electron/projectTrust.ts`). Trust is stored in `project-trust.json`, fails
  closed on a missing or corrupt store, and is never inferred from recents.
- Spawn child processes through `electron/processLaunch.ts` (`shell: false`).
  Do not add shell-invoking launches.
- One design system owns tokens, classes, breakpoints, fonts, and generated
  CSS — do not invent a second source of truth.
- Custom code, SVG, imports/exports, media, remote download, agent tools, and
  credential storage are security-sensitive — treat them that way.

## Distribution

The remaining CI workflow builds and tests the app without uploading installers. The preview and signed release workflows have been retired.

The legacy `npm run verify:release-signing` command is dormant. It only
works in a protected signing environment with `ARIA_RELEASE_SIGNING=1`,
signed artifacts in `release/`, and the fork’s own `CSC_LINK` and
`CSC_KEY_PASSWORD`. macOS also requires `APPLE_ID`,
`APPLE_APP_SPECIFIC_PASSWORD` and `APPLE_TEAM_ID`. Keep these credentials
in the fork’s secret store. Local builds and tests do not need them.

Keep the [license](LICENSE), [notice](NOTICE) and [third-party notices](THIRD_PARTY_NOTICES.txt) with the source. If you change bundled dependencies, review the [acknowledgements](acknowledgements.md) and run `npm run licenses:check`.
