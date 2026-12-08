# Morak Agent

**Morak Agent** adalah pengelola akun Muse untuk Android — banyak akun Muse
dalam satu aplikasi, dengan chat grup, proxy per akun, dan tampilan ala Telegram.
Bahasa antarmuka: Bahasa Indonesia (default) dan English.

> Fork dari [叠号 (multi-agent-account-manager)](https://github.com/ldjx7/multi-agent-account-manager)
> karya ldjx7 (Apache-2.0). Lihat `NOTICE` untuk daftar perubahan fork ini.

## Fitur utama

- **Banyak akun Muse** — tiap akun punya sesi WebView dan cookie sendiri,
  tidak saling bocor. Tambah akun lewat login web atau impor cookie.
- **Chat grup** — beberapa akun Muse dalam satu grup, dengan satu akun Admin
  yang membagi peran, mengatur giliran, dan mengunci karakter.
- **Galeri + ACC** — hasil kerja member dikumpulkan di galeri per grup;
  admin menyetujui (ACC) atau meminta revisi.
- **Proxy per akun** — proxy manual (host/port/user/pass), pool otomatis
  (US / Meksiko), plus daftar proxy gratis bawaan dengan peringatan risiko.
- **Tambah Web** — simpan sesi login situs apa pun (YouTube, X, Facebook, …)
  seperti akun biasa.
- **Pantau sosmed** — dashboard sesi web, jalan pintas analitik,
  pengingat posting, dan statistik manual.
- **Kuota** — cincin kuota di avatar, saran akun, pengingat kuota,
  batas harian/mingguan, dan ganti akun otomatis saat kuota habis.
- **Kunci aplikasi** (PIN / sidik jari), cadangan manual, mode hemat &
  mode mendalam, perintah suara, perintah cepat & perintah `/`.

## Persyaratan

- Android 7.0+ (minSdk 24), 64-bit (arm64-v8a) direkomendasikan.
- Akun Muse yang sudah login (lewat web atau impor cookie).

## Build APK (GitHub Actions)

APK tidak dibangun di mesin lokal — build berjalan di GitHub Actions:

1. Buat repositori GitHub baru dan push kode ini ke branch `main`.
2. Untuk build **debug** (tanpa keystore): buka tab **Actions** →
   **Build Morak Agent APK** → **Run workflow** → pilih `debug`.
   APK `morak-agent-debug.apk` muncul di artefak workflow.
3. Untuk build **release** (bertanda tangan): buat keystore dan tambahkan
   4 secret ke repositori — panduan lengkap di
   [`docs/KEYSTORE-GUIDE.md`](docs/KEYSTORE-GUIDE.md). Lalu jalankan workflow
   dengan varian `release`, atau push tag `v*` untuk membuat GitHub Release.

> APK release Morak Agent memakai keystore sendiri — **tidak bisa**
> menimpa instalasi aplikasi asli 叠号 (dan sebaliknya).

## Pengembangan lokal

```sh
npm ci
npm run dev        # jalankan UI web saja
```

Pemeriksaan kode (tanpa build APK):

```sh
npm run build
cargo check --target aarch64-linux-android --manifest-path src-tauri/Cargo.toml
```

Build APK lokal tidak didukung di sandbox ini (Gradle butuh akses jaringan);
gunakan GitHub Actions seperti di atas.

## Lisensi

Apache License 2.0 — lihat `LICENSE`. Kredit karya asli dan daftar perubahan
fork ada di `NOTICE`.
