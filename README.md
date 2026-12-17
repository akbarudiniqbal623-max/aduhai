# NusaPay — APK Android

Project ini membungkus web app NusaPay (`www/index.html`) menjadi aplikasi Android memakai [Capacitor](https://capacitorjs.com). Isi `www/` otomatis masuk ke dalam APK.

## Opsi 1 — Build APK di GitHub (tanpa install apa pun)

1. Buat repository baru di GitHub, lalu upload seluruh isi folder ini (kecuali `node_modules/`).
2. Buka tab **Actions** → pilih **Build APK** → **Run workflow**.
3. Setelah selesai (sekitar 5–10 menit), buka run tersebut dan unduh artifact **nusapay-debug-apk**.
4. Ekstrak zip, lalu pindahkan `app-debug.apk` ke ponsel.
5. Buka file APK di ponsel. Jika diminta, izinkan **Instal dari sumber tidak dikenal** untuk aplikasi pengelola file Anda.

## Opsi 2 — Build di komputer dengan Android Studio

1. Install [Android Studio](https://developer.android.com/studio) (sudah termasuk JDK 21 dan Android SDK).
2. **File → Open** → pilih folder `android/` dari project ini.
3. Tunggu sampai Gradle selesai sinkronisasi.
4. **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Hasilnya ada di `android/app/build/outputs/apk/debug/app-debug.apk`.

## Mengubah isi aplikasi

1. Edit file di `www/` (misalnya `www/index.html`).
2. Jalankan:
   ```bash
   npm install
   npx cap sync android
   ```
3. Build ulang APK dengan salah satu opsi di atas.

## Catatan penting

- **Debug APK** ditandatangani dengan kunci debug. Cocok untuk instalasi pribadi, tetapi tidak bisa diunggah ke Google Play. Untuk distribusi publik, buat release keystore dan build `assembleRelease`.
- **Ini aplikasi simulasi.** Saldo, transaksi, dan top-up hanya tersimpan di perangkat (localStorage). Tidak ada uang sungguhan yang berpindah. Tampilannya menyerupai e-wallet sungguhan, jadi beri tahu penerima APK ini agar tidak dianggap layanan pembayaran asli.
- **PIN default** adalah `123456`. Ganti sebelum membagikan APK.
- **Tombol "Cek" penerima** di menu Transfer hanya menampilkan status "Terverifikasi" tanpa memeriksa ke server mana pun.
- **Scan kamera QRIS** membutuhkan izin kamera yang diminta saat aplikasi pertama dibuka. Fitur ini belum diuji di perangkat Android nyata. Jika kamera tidak berfungsi, gunakan tab **Unggah** atau **Sampel**.
- **Service worker** (`sw.js`) sengaja dihapus dari build APK. Aset sudah ada di dalam APK, dan cache service worker bisa membuat halaman lama tetap tampil setelah update.
- Ikon dan splash screen dibuat dari warna hijau NusaPay (`#059669`). Sumbernya ada di folder `resources/`.
