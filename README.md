# Termux for Android 5 / 6 (arm64) — Legacy Bundle

Termux and all official Termux plugins, patched to install on
**Android 5.0–6.0 (API 21–23) arm64** devices that upstream Termux
no longer supports.

> Unofficial community bundle. Termux is an open source project
> (GPLv3): https://github.com/termux

## Downloads

See the [latest release](../../releases/latest). Every APK is signed
with the same key, so the app and plugins install together.

| App | Version | Notes |
|---|---|---|
| Termux | 0.119.0-beta.3 | Official `apt-android-5` arm64 build |
| Termux:API | 0.50.1 | Patched minSdk 24 → 21 |
| Termux:Boot | 0.8.1 | Official, already minSdk 21 |
| Termux:Widget | 0.15.0 | Patched minSdk 24 → 21 |
| Termux:Float | 0.17.0 | Patched minSdk 24 → 21 |
| Termux:Styling | 0.32.1 | Official, already minSdk 21 |
| Termux:Tasker | 0.9.0 | Official, already minSdk 21 |

## Install

1. Uninstall any Termux/plugin from Play Store or F-Droid first —
   different signing key, Android will refuse to mix them.
2. Install Termux, open it once and let the bootstrap finish.
3. Install the plugins you need.
4. For the API: inside Termux run `pkg install termux-api`,
   then test with `termux-battery-status`.

## Honest limitations

- The patch only lowers `minSdkVersion` in the manifest; no code
  was changed. Features that genuinely need Android 7+ may refuse
  or crash on Android 5/6.
- Packages inside Termux come from the legacy repository
  (`termux-main-21`), frozen since 2020. They install and work,
  but versions are old and receive no updates.
- The game/science/root legacy repositories have an expired GPG
  key. If apt refuses them, mark them trusted:
  `sed -i 's|^deb |deb [trusted=yes] |' $PREFIX/etc/apt/sources.list.d/*.list`
- Field-tested on an Oppo F1s (MT6750, Android 6.0). Android 5 is
  expected to work (minSdk 21) but not yet device-tested.
- arm64 only.

---

# Termux untuk Android 5 / 6 (arm64)

Bundel tidak resmi Termux + semua plugin resminya untuk HP
Android 5.0–6.0 arm64 yang sudah ditinggalkan Termux resmi.
Semua APK satu tanda tangan, bisa dipasang bersamaan.

Cara pasang: uninstall Termux/plugin dari Play Store/F-Droid dulu,
pasang Termux dan buka sekali, lalu pasang plugin yang dibutuhkan.
Untuk API jalankan `pkg install termux-api` di dalam Termux.

Catatan: patch hanya menurunkan minSdk di manifest, kode tidak
diubah; fitur yang butuh Android 7+ bisa menolak/crash. Paket di
dalam Termux dari repo legacy yang beku sejak 2020. Teruji di
Oppo F1s Android 6.0; Android 5 belum teruji di perangkat fisik.
