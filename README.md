# Teloka Sales (Android, Kotlin + Jetpack Compose)

Aplikasi sales untuk TelokaAccounting. Versi 0.4.0 (mode kasir ditambahkan; isi di bawah): tampilan kartu, kategori barang, pratinjau struk, dan **antrean offline** (transaksi disimpan di HP lebih dulu, dikirim otomatis saat ada sinyal lewat WorkManager).

Fitur: pengaturan alamat server + kode cabang (tes koneksi), masuk (token disimpan terenkripsi di Android Keystore), unduh master barang/pelanggan berhash (dipakai juga saat offline untuk mencari barang), keranjang dengan harga/diskon/pajak dari server (`/cart/quote`), pilih pelanggan, bayar (Tunai/Transfer/QRIS/Tempo sesuai izin server), kirim lewat `sync/push` dengan `client_uuid` (aman dari transaksi ganda), cetak struk Bluetooth langsung dari HP (ESC/POS).

Kontrak server: `docs/MOBILE_API.md` di TelokaAccounting. 
## Offline
- Transaksi selalu masuk antrean SQLite di HP dulu, lalu dikirim ke server (`sync/push`, idempotent lewat `client_uuid`).
- Tanpa koneksi, total dihitung dari harga tersimpan (perkiraan; diskon belum didukung offline). Server menghitung ulang: bila beda, transaksi berstatus NEEDS_REVIEW dan menunggu keputusan di layar Aktivitas ("Pakai total server" atau "Buang").
- Status: PENDING_SYNC, SYNCING, NEEDS_REVIEW, SYNCED, REJECTED. Yang belum sampai ke server tidak bisa dibuang.
- Struk saat offline: struk sementara (teks dari keranjang); struk resmi dicetak ulang dari Aktivitas setelah terkirim.
- Stok lokal belum dikurangi otomatis oleh penjualan offline (diperbarui saat sinkron).

## Mode kasir (pengganti peramban)
Akun yang punya izin buka shift (KASIR) otomatis masuk mode kasir saat login: pilih terminal dan isi uang awal (buka shift), jual dengan harga eceran/tingkat pelanggan, semua metode bayar aktif, struk dicetak lewat Bluetooth, lalu tutup shift dari Pengaturan (isi uang di laci; selisih dihitung server, laporan bisa dicetak). Mode kasir butuh koneksi ke server; belum ada diskon, tunda/panggil, void, dan hitung per pecahan uang (pakai peramban untuk itu).

## Build
Tidak ada Android SDK di sandbox pembuat, jadi **kode ini belum pernah dikompilasi**. Cara membangun APK:
- Android Studio: File > Open folder ini, Sync, Run.
- Atau unggah folder ke repositori GitHub: workflow `.github/workflows/android.yml` membuat `app-debug.apk` (tab Actions > Artifacts).

## Koneksi
- Jaringan lokal/WireGuard: `http://IP:8080`. Cleartext diizinkan.
- HTTPS Caddy `tls internal`: pasang sertifikat CA Caddy di HP (sertifikat pengguna dipercaya, lihat `network_security_config.xml`).

## Build APK with GitHub Actions

This repository uses GitHub-hosted Ubuntu, JDK 17, Gradle 8.9, and Android
SDK Platform 35 / Build Tools 35.0.0.

The workflow intentionally runs the installed Gradle command (`gradle
assembleDebug`) rather than `./gradlew`. This source archive does not include
Gradle Wrapper bootstrap files, so no `gradlew` or `gradle-wrapper.jar` is
required for this workflow.

1. Push the project to the `main` branch, or open Actions and run
   **TelokaSales Android Build** manually.
2. Wait for the **Build Android APK** job to finish.
3. Download the `TelokaSales-v0.4.0-debug` artifact from the completed run.

The APK is generated at:
`app/build/outputs/apk/debug/app-debug.apk`
