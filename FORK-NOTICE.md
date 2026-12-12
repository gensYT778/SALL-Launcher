# SALL Launcher — Fork Notice

SALL Launcher is a modified fork of **Pojav Glow Worm**, which itself is a fork of
**PojavLauncher** (Minecraft Java Edition launcher for Android).

## Upstream base

- Project: Pojav Glow Worm
- Upstream repository: https://github.com/Vera-Firefly/Pojav-Glow-Worm
- Release tag: `100001689`
- Release build: `20260116`
- Commit: `4b6118931051fbe91a65cc1b8915d8072ce9066f`
- Official artifact used as reference payload: `Pojav-Glow-Worm-20260116-arm64-v8a.apk`

## Fork identity

- Application name: **SALL Launcher**
- Package name: `id.sall.launcher`
- Version: `1.0.0-beta` (versionCode `1000000`)
- Maintainer: gens / gensYT778 — https://github.com/gensYT778
- License: GNU General Public License v3.0 (see the GPL-3.0 license text included
  with this distribution)
- Modification date: 2026-12-12

## Modifications in this build

1. **Branding** — SALL Launcher name, SALL logo, wordmark, adaptive launcher icon,
   dark blue palette, typography and spacing.
2. **Package and version** — `applicationId` changed from the upstream package to
   `id.sall.launcher`; version changed to `1.0.0-beta`.
3. **Landscape lock** — `sensorLandscape` set on the launcher entry activities
   (`MissingStorageActivity`, `TestStorageActivity`, `LauncherActivity`). Game,
   control editor and Java GUI activities were already landscape upstream.
4. **New launcher shell** — persistent left sidebar (Home, Versions, Mods, Files,
   Settings) with the version label at the bottom, plus a top bar with a greeting
   and one account chip. Separate Accounts and Controls entries were removed:
   accounts are switched from the chip, and Controls remain in Settings.
5. **New dashboard** (`fragment_launcher.xml`, `MainMenuFragment`) — hero card with
   the real selected profile, version selector, Play action and detected mod
   loader / Java runtime / renderer; three unique quick actions (Terminal, Share
   logs, Install JAR); real storage usage; compact developer and About footer. The
   old duplicate Files, About, Edit profile, Quick Settings and recent-versions
   tiles were removed, and the layout is sized for a compact landscape viewport.
6. **Versions screen and picker** — a centered SALL dialog lists the real profiles
   with edit and close actions for quick switching. The sidebar Versions item opens
   a full SALL page with release/snapshot/loader filters, real profile rows showing
   version, loader, Java and renderer, per-row selection and a **+ New instance**
   entry point into the upstream vanilla/loader/modpack creation flows.
7. **Single account switcher** — the top-bar chip shows the real account and
   skin/fallback icon. Its dropdown includes **Add account** and refreshes the
   dashboard after adding, switching or deleting an account.
8. **New About page** — SALL identity, package, version, GPL-3.0 notice, list of
   modifications and retained upstream/community credits. It is reached from the
   dashboard footer; there is no duplicate About entry in the sidebar.
9. **Real-data wiring** — dashboard observes the real `mcAccountSpinner`
   selection; the version dialog reuses the real `mcVersionSpinner` profile data;
   Files reuses the upstream storage-permission flow and
   `ProfilePathManagerFragment`.
10. **Updater disabled** — the upstream self-updater downloads Pojav Glow Worm APKs
    from `Vera-Firefly/Pojav-Glow-Worm`. Installing those would replace this fork
    with a differently-signed application. Auto-check and the "check for updates"
    settings row were removed in this fork. See `UpdateLauncher.checkForUpdates`.
11. **Removed dependency on Material Components** — the SALL layouts use framework
    views plus SALL drawables, matching the libraries actually present in the base.
12. **Visible messages rebranded** — crash, storage, notification and
    foreground-service strings now say SALL Launcher, and the upstream startup
    toast was removed in favour of the dashboard greeting.
13. **Mods screen** — new SALL page with Modrinth, CurseForge and Installed tabs.
    Modrinth uses the public v2 API (`ModrinthClient`) to search projects, list
    files and download the selected primary file with SHA-1 verification directly
    into the chosen instance's `mods` folder (`ModsRepository`). The instance picker
    filters incompatible Minecraft versions/loaders. Installed jars can be enabled,
    disabled or deleted. CurseForge embeds the upstream modpack browser.
14. **Quick Settings** — prototype-aligned overview for renderer, Java runtime, RAM,
    resolution, controls, gyro and haptics, with **All settings** opening the full
    upstream preference tree and shortcuts to the Java/control editors.
15. **Remaining screens reskinned** — account method chooser, local login,
    profile-type chooser, profile editor, modpack browser, file manager and control
    import now share the SALL surface, blue accent, rounded fields and buttons;
    `MineButton`/`MineEditText` were updated accordingly.
16. **Fullscreen and titles** — the launcher shell requests immersive fullscreen and
    the persistent top bar shows the current page title; the dashboard restores the
    greeting after leaving other pages.

All game functionality (accounts, version management, downloads, JRE/runtime
management, renderers, custom controls, mods/modpacks, terminal, file management,
settings and game launch) is the upstream implementation and remains available.

## Native libraries and assets

This build reuses the prebuilt `arm64-v8a` native libraries and the runtime asset
payload from the official Pojav Glow Worm `100001689` / `20260116` arm64 release.
Those components are covered by the same GPL-3.0 license; their corresponding
source is the upstream repository at the commit listed above. The Android
application source, resources and build configuration for this fork are distributed
separately from this presentation repository.

## Licensing and attribution

SALL Launcher is free software: you can redistribute it and/or modify it under the
terms of the GNU General Public License as published by the Free Software
Foundation, either version 3 of the License, or (at your option) any later version.
It is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY;
without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR
PURPOSE. See the GPL-3.0 license text included with this distribution for the full
text.

Upstream copyright notices and the GPL-3.0 license are retained in the source distribution.
SALL Launcher is not affiliated with, endorsed by, or sponsored by Mojang Studios or
Microsoft. Minecraft is a trademark of Mojang Synergies AB.
