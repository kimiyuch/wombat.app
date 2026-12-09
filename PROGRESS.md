# Wombat: progress

Notes for continuing work on Wombat (formerly DiskLens). Committed, so both Macs have them.

Last updated: 2026-10-15.

## What exists

| | |
|---|---|
| App | `~/Jamon.digital/Webroot/wombat.app` → github.com/kimiyuch/wombat.app (public, pushed 2026-10-15) |
| Website | `~/Jamon.digital/Webroot/wombat.web` → github.com/kimiyuch/wombat.web (public, pushed) |
| Local site | https://wombat.web.test (Herd, secured) |
| Live site | https://wombat.kimiyu.ch, deployed 2026-10-15 (`./deploy.sh` in wombat.web). Server `.env` and `public/.htaccess` (`Use php-fpm php83`) were created by hand from Joey's, with a new APP_KEY; deploys never touch them |
| Releases | v0.1 (first release, 2026-10-15), https://github.com/kimiyuch/wombat.app/releases. GPLv3 (`LICENSE`) |

Git identity in both repos: `kimiyu <340246951+kimiyuch@users.noreply.github.com>`, same as Joey. Set it as local
config here before the next commit (`git config user.name kimiyu` / `user.email …`); the initial commit used it already.
The GitHub CLI is logged in as **kimiyuch**.

## The app

A small native SwiftUI app that shows where the disk space goes and helps free it. Swift Package, no Xcode project,
no third-party dependencies.

- `Sources/DiskLens/DiskScanner.swift`: scanning (`du -sk` in parallel batches, `find` for node_modules/vendor,
  `diskutil apfs list -plist` for simulator runtimes) and all cleanup actions.
- `Sources/DiskLens/Views.swift`: cards, tiles, bar lists, usage bar, cleanup list, folder picker, banners.
- `Sources/DiskLens/DiskLensApp.swift`: the app, the single `Window` scene, the main `ContentView`.
- `Sources/DiskLens/Models.swift`: `Area`, `UsageSlice`, `FolderSize`, `Risk`, `CleanupItem`, `CleanupAction`.
- `Sources/DiskLens/Shell.swift`: running CLI tools off the main thread, `fmt()` byte formatting, `reveal()`.
- `build.sh`: `swift build -c release`, assembles `build/DiskLens.app`, makes the .icns from `Resources/icon.png`,
  ad-hoc signs. Requirements today: macOS 14+ (`Package.swift`), builds arm64 only on this Mac.
- Never connects to the internet. Deletes only after a confirmation dialog.

### Polish done on 2026-10-15 (already in the code)

- Docker cleanup no longer uses `--volumes` (it deleted databases) and is now "Check first".
- `CleanupItem.upTo`: sizes that are only an upper bound (Docker data, unavailable simulators) show "up to X"
  and are left out of "Safe to free" / "Free after the safe steps".
- `CleanupItem.command`: the CLI equivalent is shown separately in monospace; descriptions are prose.
- Deletion errors are reported (app caches, node_modules/vendor); folders that failed stay in the list.
- Free space uses `volumeAvailableCapacityForImportantUsage` (matches Finder); byte format allows TB.
- Single `Window` instead of `WindowGroup`, quits when the window closes, Rescan disabled while scanning.

## Name and brand

- Name: **Wombat** (kimiyu studio: Australian animals, see Joey, Bilby, Wallaby). Picked 2026-10-15.
- Icon: a wombat peeking over an aluminium Mac drive with the kimiyu bear debossed in greys where the Apple logo
  would be (reference was the macOS internal drive icon). Drawn in code like the siblings:
  `node scripts/make-icon.mjs` writes SVG sources and PNGs into `artwork/` with headless Chrome, no npm packages.
  Proportions are `wombatScale` / `driveScale` / `artShift` at the top of the drawing code; the bear greys are the
  `greys` table. `artwork/kimiyu-bear.svg` is a copy from kimiyu.web. The user approved the current version.
- Palette (used on the website): `burrow`, the icon's dusky indigo (`#6d66a8` → `#1d1b31`), plus the usage-bar
  colours `#4287ff` home, `#a865f0` ~/Library, `#ffa040` apps, `#96959e` system.

## The website (wombat.web)

Built from joey.web (Laravel 13, Tailwind 4, same layout, fonts, deploy and download counting). See its README.
It promises things the app must deliver, so keep them in sync:

- "Free · Apple Silicon · macOS 14 or later", "About 1 MB", "Never connects to the internet".
- "Doesn't update itself yet: new versions show up in the changelog". Change this if Sparkle is added.
- Download link `…/wombat.app/releases/latest/download/Wombat.dmg`; changelog from
  `…/releases/latest/download/CHANGELOG.md` (format like Joey's: `## 0.1 (2026-10-15)` sections of bullets,
  an optional bold first sentence becomes the release title).
- The legal page names the GPLv3 (warranty section), like Joey's.

## Done on 2026-10-15 (second session, not committed yet)

- Renamed DiskLens → Wombat everywhere (`Sources/Wombat/`, `WombatApp`, bundle ID `ch.kimiyu.Wombat`, version 0.1).
- New icon in `Resources/icon.png` and `docs/icon.png` (README header like Joey's).
- Release tooling: `CHANGELOG.md` (0.1 section), `make-dmg.sh`, `release.sh` + `release.env` (Joey's, minus Sparkle).
  DMG is ~860 KB, app 1.8 MB, so "About 1 MB" on the website holds.
- **Redesign to match the website** (the user disliked the old serif/grey look): `Theme.swift` has the burrow
  palette, Figtree (`Resources/Fonts/*.woff2`, copied from wombat.web's build, OFL in `OFL.txt`; CoreText loads
  woff2 directly, PostScript names `FigtreeLight-SemiBold` / `-Medium`), pill buttons and ring cards. Hidden title
  bar; dark burrow hero with free space, stats, usage bar and "Dig again"; "Cleanup" and "Breakdown" sections
  with eyebrow + Figtree heading; Safe / Check first as two cards like the website. Dark mode supported.
- **Scans only on request**, with three kinds (`ScanKind`): Disk overview, Projects (the slow node_modules/vendor
  `find`), Everything. Welcome screen to choose when there's no saved scan; popover from "Dig again"; ⌘R repeats
  the last kind; File menu has all three.
- **Last scan is saved** to `~/Library/Application Support/Wombat/last-scan.json` (also after each cleanup) and
  loaded on launch. Durations per kind are shown ("took 48 s last time").
- Screenshots: the terminal has no Screen Recording permission, so `screencapture` fails. What worked: a temporary
  hook that renders the app's own window with `cacheDisplay` into a PNG (removed again).

## Next steps

1. **Add Wombat to kimiyu.ch** (kimiyu.web lists each app with its colour; Wombat's is burrow `#6d66a8`).
2. Before the next release: review the hard-coded personal cleanup items (see below), and consider Sparkle so
   the app can update itself (then change the website's "Doesn't update itself yet" line).

## Things to know

- **The old folder name ended in `.app`** (`Disklens.app`) and carried a quarantine flag from a download, so
  Gatekeeper treated the whole project as a damaged app and offered to move it to the Trash, which happened
  once. `wombat.app` follows the studio's naming and has no quarantine flag (checked with `xattr -l .`). If the
  "is damaged" dialog ever shows up for the folder, click Cancel and run `xattr -dr com.apple.quarantine .`.
- Ad-hoc signing: macOS may ask for Full Disk Access again after a rebuild. The first "Empty the Trash" asks for
  permission to control Finder.
- Hard-coded personal cleanup items in `buildCleanup()`: Box Sync, Try Omarchy, CrossOver, `~/.phpls`, Ollama.
  They only appear above 50 MB, so they're harmless elsewhere, but review them before a public release.
- Known rough edges: `du` with many arguments counts hard-linked files once across the batch (can undercount
  pnpm-style node_modules); after a cleanup only the volume numbers refresh, the folder lists stay stale until
  ⌘R; there are no tests. Idea: show each project's last-modified date in the node_modules/vendor picker.
- Claude's memory for this project was stored under the old `Disklens.app` path; a session started in
  `wombat.app` won't see it. This file replaces it.
