# ZarixLauncher_API

The public configuration and download repository of **Zarix Launcher**, the PC launcher for
Career City (GTA San Andreas multiplayer). It holds no code: every installed launcher reads
`launcher.json` from this repository at start-up and downloads its files from this repository's
releases. The launcher's source code is kept separately.

State as of 2026-12-01: the live launcher is **v1.2.5** (Tauri build), one server row
(**Career City**).

## Contents

| Path | What it is |
|---|---|
| `launcher.json` | Everything the launcher shows and does: the launcher's own release (`launcherUrl` + `launcherSha256`, launchers self-update by that hash), Discord / Facebook links, and the `servers` rows. A row carries the server's name, logo, banners and news, the PC game depot (`manifestUrl`, `manifestId`, `manifestSha256`, `installSize`), the UI set, the phone downloads (Android APK and depot, iOS links) and the optional addons catalog |
| `assets/career/` | Career City pictures used by the launcher (logo, cover, slides and news art) and the official ENB preset files offered as an addon |
| `assets/zarix/` | The Zarix logo (also used for Discord presence) |

The file is edited by the launcher's publish scripts, not by hand; each publish is one commit
here ("depot Career City: ...", "launcher tauri125: ...", "Addons ..."). Launchers fetch it
through raw.githubusercontent.com, so a change reaches players within a few minutes and needs no
launcher build.

## Releases

| Tag | What it holds |
|---|---|
| `vX.Y.Z` | Launcher releases: `ZarixLauncher.exe` and, for new players, `ZarixLauncherSetup.exe` (installer). The release marked **Latest** is the one linked as `releases/latest/download/ZarixLauncherSetup.exe` |
| `depot-Career-City-Career-City-<time>` | PC game depots: a manifest plus compressed chunk packs. The launcher downloads only the chunks that changed and checks every file by SHA-256 |
| `depot-mobile-Career-City-<time>` | The same depot format for the Android game files |
| `apk-career-<build>` | Android app (`CareerCity.apk`) releases |
| `addons-*` | Addon packs and their preview pictures that are hosted here (ENB / graphics presets, low-end texture packs). Addons whose licence does not allow re-hosting are not here: the launcher downloads them from the author's own page at install time, pinned by SHA-256 |

Depot, APK and addon releases are marked as pre-releases so that **Latest** always stays on the
launcher.

## License

No licence file is included. The pictures and game files are Career City's; third-party addon
content belongs to its authors under their own terms.
