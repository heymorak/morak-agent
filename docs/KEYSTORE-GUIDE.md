# Panduan Keystore & GitHub Secrets — Morak Agent

Panduan ini menjelaskan cara membuat keystore penandatangan (untuk build
**release**) dan cara memasang 4 secret yang dibutuhkan workflow GitHub Actions.
Ditulis untuk pengguna awam — ikuti langkah demi langkah.

> **Build debug tidak butuh keystore.** Kalau hanya ingin mencoba APK,
> jalankan workflow dengan varian `debug` (lihat `README.md`) — lewati
> panduan ini.

## 1. Apa itu keystore?

Keystore adalah file berisi kunci digital pribadi yang dipakai untuk
**menandatangani** APK release. Android memakai tanda tangan ini untuk
memastikan APK berasal dari pembuat yang sama:

- APK yang ditandatangani dengan keystore yang **sama** bisa menimpa
  (update) instalasi lama.
- APK dengan keystore yang **berbeda tidak bisa** menimpa instalasi lama —
  harus hapus dulu, baru instal.
- **Keystore Morak Agent berbeda dengan keystore aplikasi asli 叠号**,
  jadi APK Morak Agent tidak bisa menimpa instalasi 叠号 (dan sebaliknya).
- **Jangan pernah membagikan file keystore atau kata sandinya ke siapa pun.**
  Siapa pun yang memegang keystore bisa merilis update atas nama kamu.
  Simpan cadangannya di tempat aman (misal USB / pengelola kata sandi).
  Kalau keystore hilang, kamu tidak bisa lagi update aplikasi yang sudah
  terinstal — harus buat keystore baru dan pengguna harus instal ulang.

## 2. Membuat keystore (sekali saja)

Butuh **Java (JDK 17)** di komputer. Di Windows, instal dulu
[Eclipse Temurin 17](https://adoptium.net/temurin/releases/?version=17)
lalu buka **Command Prompt** / **PowerShell**. Di macOS/Linux, buka terminal.

Jalankan perintah ini (ganti kata sandi contoh dengan kata sandimu sendiri):

```sh
keytool -genkeypair -v \
  -keystore morak-agent-release.keystore \
  -alias morak-agent \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -storepass "KATA-SANDI-KEYSTORE-KAMU" \
  -keypass "KATA-SANDI-KEY-KAMU" \
  -dname "CN=Morak Agent, O=Morak Agent, C=ID"
```

Penjelasan isian:

| Isian | Arti |
|---|---|
| `-keystore morak-agent-release.keystore` | Nama file keystore yang dibuat |
| `-alias morak-agent` | Nama kunci di dalam keystore |
| `-storepass` | Kata sandi file keystore |
| `-keypass` | Kata sandi kunci (boleh sama dengan storepass) |
| `-validity 10000` | Masa berlaku kunci (10000 hari ≈ 27 tahun) |

Perintah akan membuat file `morak-agent-release.keystore` di folder saat ini.
Cek isinya (opsional):

```sh
keytool -list -v -keystore morak-agent-release.keystore -storepass "KATA-SANDI-KEYSTORE-KAMU"
```

## 3. Menyiapkan nilai Base64 keystore

GitHub Secrets hanya menyimpan teks, jadi file keystore harus diubah dulu
menjadi teks Base64 (satu baris panjang).

**Linux / macOS:**

```sh
base64 -w 0 morak-agent-release.keystore
```

**Windows (PowerShell):**

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("morak-agent-release.keystore"))
```

Salin seluruh hasil (satu baris panjang, tanpa spasi/baris baru) — itu nilai
untuk secret `ANDROID_KEYSTORE_BASE64`.

## 4. Menambahkan 4 secret ke repositori GitHub

1. Buka repositori Morak Agent di GitHub.
2. Klik **Settings** → **Secrets and variables** → **Actions** →
   **New repository secret**.
3. Buat 4 secret ini, satu per satu (nama harus sama persis):

| Nama secret | Isi |
|---|---|
| `ANDROID_KEYSTORE_BASE64` | Hasil Base64 dari langkah 3 (satu baris panjang) |
| `ANDROID_KEYSTORE_PASSWORD` | Kata sandi keystore (`-storepass` di langkah 2) |
| `ANDROID_KEY_ALIAS` | `morak-agent` (alias di langkah 2) |
| `ANDROID_KEY_PASSWORD` | Kata sandi kunci (`-keypass` di langkah 2) |

> Jangan menulis nilai secret di chat, issue, atau commit. Secret hanya
> dibaca oleh workflow saat build release dan tidak pernah ditampilkan
> di log.

## 5. Menjalankan build release

1. Buka tab **Actions** → **Build Morak Agent APK** → **Run workflow**.
2. Pilih `android_variant: release` (dan `publish_release` bila ingin
   langsung membuat GitHub Release).
3. Atau push tag, misal `git tag v0.5.1 && git push origin v0.5.1` —
   workflow otomatis build release dan membuat GitHub Release.
4. APK hasil build: `morak-agent-android-universal-release.apk`
   (di artefak workflow, atau di halaman Release).

## 6. Kalau keystore hilang / kata sandi lupa

- Tidak ada cara memulihkan keystore yang hilang atau kata sandi yang lupa.
- Buat keystore baru (ulangi langkah 2), ganti keempat secret, dan
  build ulang. Pengguna yang sudah instal versi lama harus **hapus
  dulu aplikasinya** sebelum instal versi baru, karena tanda tangannya
  berbeda.

## Ringkasan cepat

```
keytool ... (buat keystore, sekali saja)
base64 ...  (ubah keystore jadi teks)
GitHub → Settings → Secrets → tambah 4 secret
Actions → Run workflow → release
```
