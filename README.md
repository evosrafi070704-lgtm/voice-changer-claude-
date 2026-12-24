# Voice Changer

Aplikasi pengubah suara untuk Android, buatan **Rafi Dev**.

Versi 0.1 masih tahap awal. APK-nya baru menampilkan layar pembuka dan **belum bisa mengubah suara**.

[Download APK di halaman Releases](https://github.com/evosrafi070704-lgtm/voice-changer-claude-/releases)

## Info APK

| Item | Keterangan |
|---|---|
| Nama aplikasi | Voice Changer |
| Nama file | `voice-changer-debug.apk` |
| Package | `com.rafidev.voicechanger` |
| Versi | 0.1 (versionCode 1) |
| Jenis build | Debug |
| Minimal Android | 9 (API 28) |
| Target SDK | 35 |
| Izin | Belum meminta izin apa pun |

## Status fitur

| Tahap | Fitur | Di APK sekarang |
|---|---|---|
| 1 | Struktur project dan layar awal | Ada |
| 2 | Mesin audio Rust: pitch, formant, EQ, reverb, echo | Belum (baru fungsi volume di source) |
| 3 | Jembatan JNI | Belum |
| 4 | Mikrofon real-time | Belum |
| 5 | 30 preset suara | Belum |
| 6 | Mixer dan editor suara | Belum |
| 7 | Floating bubble | Belum |
| 8 | Shizuku dan cek kompatibilitas | Belum |
| 9 | Tampilan liquid glass | Belum |
| 10 | Test lengkap dan APK rilis | Belum |

## Cara install

1. Ambil `voice-changer-debug.apk` dari Releases.
2. Izinkan pemasangan dari sumber tidak dikenal.
3. Kalau gagal menimpa versi lama, hapus dulu aplikasinya. Tanda tangan APK debug bisa berbeda di tiap build.

## Build otomatis

Setiap push menjalankan `.github/workflows/release.yml`: ekstrak ZIP, tes kode Rust, build APK, lalu membuat Release `v0.1-N`.

| Komponen | Versi |
|---|---|
| JDK | 17 |
| Gradle | 8.10.2 |
| Android Gradle Plugin | 8.7.3 |
| Kotlin | 2.0.21 |
| Android SDK | 35 |
| Rust | stable |

## Isi repo

| File | Fungsi |
|---|---|
| `voice-changer-stage1.zip` | Source code tahap 1 |
| `.github/workflows/release.yml` | Build dan release otomatis |
| `LICENSE` | Lisensi |

## Batasan Android

- Aplikasi biasa, juga dengan Shizuku, tidak bisa mengganti suara mikrofon di WhatsApp, Telegram, atau Discord.
- Blur asli baru tersedia di Android 12 ke atas. Android 9 sampai 11 memakai panel tembus pandang.

## Link

| | |
|---|---|
| Saluran WhatsApp | https://whatsapp.com/channel/0029VbEQ4kaFi8xjYX3xbx2V |
| YouTube | https://youtube.com/@subscribe_akun_baru?si=4BSQ-aIILQ0I1wUx |
| Dukungan | https://sociabuzz.com/rapi_sja/tribe |
| Source code | https://github.com/evosrafi070704-lgtm/voice-changer-claude- |

## Lisensi

Apache License 2.0, lihat file `LICENSE`.
