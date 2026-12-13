<p align="center">
  <img src="docs/branding/banner.png" alt="SALL Launcher — Minecraft Java Edition untuk Android" width="100%">
</p>

<h1 align="center">SALL Launcher</h1>

<p align="center">
  <b>Minecraft: Java Edition di Android.</b><br>
  Tampilan gelap yang rapi, alur versi yang jelas, dan pemasangan mod langsung ke instance.
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Unduh APK" src="https://img.shields.io/badge/UNDUH-APK-4A8DFF?style=for-the-badge&logo=android&logoColor=white"></a>
  <img alt="Android 8.0+" src="https://img.shields.io/badge/ANDROID-8.0%2B-131F31?style=for-the-badge&logo=android&logoColor=white">
  <img alt="Lisensi GPL-3.0" src="https://img.shields.io/badge/LISENSI-GPL--3.0-34D399?style=for-the-badge">
  <a href="https://github.com/gensYT778"><img alt="Owner gensYT778" src="https://img.shields.io/badge/OWNER-gensYT778-4A8DFF?style=for-the-badge&logo=github&logoColor=white"></a>
</p>

<p align="center">
  <a href="https://gensyt778.github.io/SALL-Launcher/"><b>Lihat preview interaktif UI →</b></a>
</p>

---

## Daftar Isi

- [Tentang](#tentang)
- [Fitur](#fitur)
- [Pratinjau](#pratinjau)
- [Unduh APK](#unduh-apk)
- [Dari Mana APK Ini?](#dari-mana-apk-ini)
- [Pemasangan](#pemasangan)
- [Lisensi](#lisensi)
- [Kredit](#kredit)
- [Developer](#developer)

## Tentang

**SALL Launcher** adalah launcher **Minecraft: Java Edition** untuk Android yang dibangun
dari **Pojav Glow Worm 100001689**, turunan **PojavLauncher**. Fokusnya bukan membuat
launcher baru dari nol, tetapi merapikan pengalaman Pojav ke dalam antarmuka landscape
yang modern dan konsisten tanpa menghilangkan fitur aslinya.

Seluruh fungsi inti tetap menggunakan implementasi upstream: akun Microsoft dan lokal,
pemasangan versi Minecraft, runtime Java, renderer OpenGL/Vulkan, kontrol kustom, modpack,
terminal, file manager, dan peluncuran game.

> Repository ini adalah halaman presentasi resmi SALL Launcher. Isinya: README, aset
> branding, dokumentasi build, dan preview UI. Source code Android lengkap tidak
> disertakan di sini; APK resmi hanya ada di tab **Releases**.

## Fitur

| Fitur | Yang bisa dilakukan |
| :--- | :--- |
| **Dashboard** | Profil aktif, versi Minecraft, mod loader, Java, renderer, storage, dan tombol Play dalam satu layar. |
| **Versions** | Filter Release/Snapshot/Fabric/Forge, daftar profil nyata, pemilihan instance, dan tombol **+ New instance**. |
| **Mods** | Tab **Modrinth**, **Resource Packs**, **Modpacks**, dan **Installed** dalam satu halaman. |
| **Instal mod ala Zalith** | Pilih versi file → pilih instance → file diunduh, diverifikasi SHA-1, lalu masuk ke folder `mods` atau `resourcepacks` instance tersebut. |
| **Modpack** | Browser modpack lewat tab **Modpacks**; setiap modpack mendapat instance sendiri. |
| **Quick Settings** | Renderer, Java, RAM, resolusi, kontrol, gyro, dan haptic dalam satu ringkasan. Ada tombol **All settings** untuk pengaturan lengkap. |
| **Tampilan konsisten** | Sidebar, top bar, dialog, login, profile editor, file manager, dan control import memakai bahasa visual SALL yang sama. |
| **Fullscreen landscape** | Antarmuka dirancang untuk layar landscape dan tampil immersive tanpa system bar. |

## Pratinjau

<p align="center">
  <img src="docs/branding/ui-preview.png" alt="Pratinjau antarmuka SALL Launcher" width="100%">
  <br>
  <sub>Screenshot dari preview interaktif. Build aplikasi mengikuti arah desain ini.</sub>
</p>

<p align="center">
  <a href="https://gensyt778.github.io/SALL-Launcher/"><b>Buka preview interaktif →</b></a>
</p>

## Unduh APK

APK resmi **hanya** tersedia di tab **[Releases](../../releases/latest)**. Jangan mengunduh
dari pihak ketiga yang tidak mencantumkan checksum.

| Detail | Nilai |
| :--- | :--- |
| Paket | `id.sall.launcher` |
| Versi | `1.0.0-beta` |
| Android | 8.0+ (API 26) |
| Arsitektur | `arm64-v8a` |
| Ukuran | ±183,76 MiB |

Cocokkan checksum sebelum memasang:

```text
522AD930BEE3D8EDAF4ECC5EDAC61955ACA3616863BE0EEF8C10A1C9A95B1CD3
```

## Dari Mana APK Ini?

APK SALL Launcher **tidak disimpan di repository ini**. File APK hanya diunggah ke
**GitHub Releases** setelah proses build release selesai.

Cara APK dibuat:

1. **Source** — dibangun dari **Pojav Glow Worm `100001689`** (rilis `20260116`,
   commit `4b6118931051fbe91a65cc1b8915d8072ce9066f`), turunan PojavLauncher.
2. **Modifikasi SALL** — branding, sidebar, dashboard, Versions, Mods/Modrinth,
   Quick Settings, dan penyesuaian tampilan lainnya.
3. **Build** — Gradle 8.13, JDK 17, Android SDK 35, `assembleRelease -Darch=arm64`.
4. **Signing** — release key SALL (alias `sall`); key dan password tidak dibagikan.
5. **Verifikasi** — APK Signature Scheme v2, zipalign, dan SHA-256.
6. **Distribusi** — hanya lewat GitHub Releases, lengkap dengan checksum.

Kenapa tidak di repo? Ukuran APK sekitar **184 MiB**. Repository sebaiknya menyimpan
dokumentasi dan aset, sedangkan binary besar masuk ke Releases.

Detail build dan daftar modifikasi ada di:

- [`BUILD-REPORT.md`](BUILD-REPORT.md)
- [`FORK-NOTICE.md`](FORK-NOTICE.md)

> Ini adalah build **beta**. Pengujian runtime di perangkat arm64 masih disarankan untuk
> alur login, unduhan versi, peluncuran game, dan pemasangan mod.

## Pemasangan

1. Unduh APK dari tab **Releases**.
2. Izinkan instalasi dari sumber tidak dikenal jika diminta.
3. Buka **SALL Launcher** dan izinkan akses storage.
4. Tambahkan akun dari chip akun di kanan atas.
5. Buka **Versions → + New instance** untuk memasang Minecraft, Fabric, Quilt, Forge,
   NeoForge, atau modpack.
6. Buka **Mods → Modrinth** untuk menambah mod, atau **Mods → Resource Packs** untuk memasang texture pack.

## Lisensi

SALL Launcher adalah **perangkat lunak bebas** di bawah
**[GNU General Public License v3.0](LICENSE)**.

Kamu bebas menggunakan, mempelajari, memodifikasi, dan mendistribusikan ulang selama
source code tetap tersedia dan atribusi dipertahankan.

- [Teks lengkap GPL-3.0](LICENSE)
- [Fork notice dan daftar modifikasi](FORK-NOTICE.md)
- [Build report](BUILD-REPORT.md)
- Source upstream: [Pojav Glow Worm `100001689`](https://github.com/Vera-Firefly/Pojav-Glow-Worm/tree/100001689)

> Source code modifikasi SALL untuk build ini disediakan terpisah dari repository
> presentasi. Permintaan source dapat dibuka melalui [GitHub Issues](../../issues)
> sesuai ketentuan GPL-3.0.

## Kredit

- **PojavLauncher** — PojavLauncherTeam
- **Pojav Glow Worm** — Vera-Firefly
- **Zalith Launcher** — MovTery, sebagai inspirasi alur versi dan pemasangan mod
- **Modrinth** — API dan katalog mod
- Seluruh kontributor upstream dan komunitas Minecraft: Java Edition di Android

Terima kasih kepada semua proyek dan kontributor yang membuat launcher ini mungkin.

## Developer

<p align="center">
  <a href="https://github.com/gensYT778">
    <img src="docs/branding/logo.png" width="80" alt="Logo SALL Launcher"><br>
    <b>gensYT778</b>
  </a><br>
  <sub>Owner &amp; Developer SALL Launcher</sub>
</p>

SALL Launcher dibuat dan dirawat secara independen. Saran, laporan bug, dan kontribusi
sangat diterima lewat [GitHub Issues](../../issues).

## Catatan

SALL Launcher tidak berafiliasi dengan, tidak didukung oleh, dan tidak disponsori oleh
Mojang Studios atau Microsoft. Minecraft adalah merek dagang Mojang Synergies AB.

---

<p align="center">
  <img src="docs/branding/logo.png" width="64" alt="Logo SALL Launcher"><br>
  <sub>Dibuat dengan ❤️ oleh <a href="https://github.com/gensYT778">gensYT778</a></sub><br>
  <sub>© 2026 SALL Launcher · GNU GPL v3.0</sub>
</p>
