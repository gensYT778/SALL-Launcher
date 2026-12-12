# SALL Launcher — Build Report

- Build date: 2026-12-12
- Application: SALL Launcher
- Package: `id.sall.launcher`
- Version: `1.0.0-beta` (versionCode `1000000`)
- ABI: `arm64-v8a`
- minSdk 26 / targetSdk 28 / compileSdk 35
- APK: `SALL-Launcher-1.0.0-beta-arm64-v8a.apk`
- APK size: 192,674,146 bytes (about 183.75 MiB)
- SHA-256: `32AC25B5A4BF76C9ECA8921F40E37E97DC7F9D0731FFECE302DBA6332A33B5EC`
- ZIP entries: 998

## Base and build environment

- Base: Pojav Glow Worm tag `100001689`, release `20260116`,
  commit `4b6118931051fbe91a65cc1b8915d8072ce9066f`
  (https://github.com/Vera-Firefly/Pojav-Glow-Worm)
- Java: Eclipse Temurin JDK 17
- Gradle: 8.13
- Android Gradle Plugin: 8.12.3
- Kotlin: 2.0.21 (app plugin)
- Android SDK: compileSdk 35, build-tools 35.0.0
- Native build disabled for this fork; official arm64 GL4ES/JRE/native payload from
  the base release is packaged unchanged (44 `.so` files, 138,906,000 bytes).
- Runtime asset payload from the base release is packaged unchanged
  (85 files, 242,417,281 bytes).

Build command:

```
gradle assembleRelease -Darch=arm64
```

`externalNativeBuild`, `ndkVersion` and `prefab` were removed from
`app/build.gradle.kts`; the official prebuilt native libraries and assets are used
instead.

## Signing

- Key: `sall-release.jks`, alias `sall` (local, not shipped in this package)
- Certificate DN: `CN=SALL Launcher, OU=Development, O=SALL, L=Jakarta,
  ST=DKI Jakarta, C=ID`
- Certificate SHA-256: `d120656659adc897b3dbd3cfbbcd2cb3378c39782b8347a2d5a770bca84712cd`
- Signature scheme: APK Signature Scheme v2 (verified with `apksigner verify`)

## Verification performed

- `aapt2 dump badging` — package/version/label/ABI/launchable activity correct:
  - `package: name='id.sall.launcher' versionCode='1000000' versionName='1.0.0-beta'`
  - `application-label:'SALL Launcher'`
  - `launchable-activity: net.kdt.pojavlaunch.firefly.TestStorageActivity`
    (upstream storage-permission gate, which then opens `LauncherActivity`)
  - `native-code: 'arm64-v8a'`
- `aapt2 dump xmltree` — `screenOrientation=6` (`sensorLandscape`) present on the
  launcher entry activities; game/control activities already landscape upstream.
- `apksigner verify --print-certs` — signature valid (see digest above).
- `zipalign -c -v 4` — verification successful.
- APK ZIP payload — 998 entries; 44 native libraries and 85 assets present;
  `classes.dex` + `classes2.dex` present.
- Resource linking and Java compilation completed without errors.
- `assembleRelease` completed successfully (including `lintVitalRelease`).
- Final static UI review completed for the dashboard, Versions, Mods, Files,
  Settings, account screens, profile creation/editor and control import screens.

## Final UI shell

- Persistent SALL sidebar: Home, Versions, Mods, Files, Settings; version label at
  the bottom and About reached from the dashboard footer.
- Persistent top bar: page title/greeting and one account chip. The chip is the only
  account entry point; its dropdown includes **Add account**.
- Dashboard: hero with the selected profile, version selector, Play, and real Mod
  Loader / Java / Renderer facts; three quick actions (Terminal, Share logs, Install
  JAR); storage strip; compact developer / About footer. Sized for a roughly
  360dp-tall landscape viewport.
- Versions: full prototype-aligned page with filter chips (Installed, Release,
  Snapshot, Fabric, Forge), real profile rows with loader/runtime/renderer metadata,
  selection and **+ New instance**. The dashboard's centered version picker remains
  available for quick switching.
- Mods: Modrinth, CurseForge and Installed tabs. Modrinth search opens a file-version
  picker, then an instance picker filtered for compatibility; the chosen primary file
  is downloaded with SHA-1 verification into the instance's `mods` folder and
  installed through the normal launcher progress UI. Installed jars can be enabled,
  disabled or deleted. CurseForge embeds the upstream modpack browser.
- Settings: quick SALL overview with renderer chips, Java runtime, RAM, resolution,
  controls, gyro and haptic toggles, plus **All settings** for the complete upstream
  preference tree, and shortcuts into the full Java and control editor screens.
- Auth, local login, profile-type chooser, profile editor, modpack browser, file
  manager and control-import screens use the same dark SALL surface, blue accent,
  rounded fields and buttons.
- `LauncherActivity` requests immersive fullscreen; system bars are hidden with the
  upstream immersive-sticky helper.

## Functional verification status

No Android device or emulator was available in this environment. The following
were therefore **not exercised at runtime**:

- First-run storage permission flow and asset/JRE unpacking.
- Account login (Microsoft, local and third-party auth).
- Version download/installation and game launch with GL4ES / NG GL4ES / Zink /
  VirGL / Freedreno / Panfrost / MobileGlues renderers.
- Custom controls, terminal, file manager.
- Modrinth search, version/instance selection and automatic `mods` folder install.
- CurseForge modpack search (the build's CurseForge API key is empty, matching the
  base configuration).

Static checks, resource linking, compilation and APK metadata/signature validation
all pass. Runtime behavior should be validated on an arm64 Android device before
distribution.

## Lint notes

`lintVitalRelease` reports only the inherited Google Play `targetSdk 28` notice
(`app/build.gradle.kts:189`), required by this base. The duplicate
`@+id/textView6` and unused zh-rCN translation from the base release were fixed in
this fork.

## Fork-specific changes

See `FORK-NOTICE.md`. The most important behavioral change: the upstream Glow Worm
self-updater is disabled and its settings row removed, because it would download
and try to install upstream Pojav Glow Worm APKs over this fork.

## Not shipped

The earlier Zalith-based SALL Launcher APK (1.4.1.4) is superseded. It is not part
of this package and must not be distributed as the current build.
