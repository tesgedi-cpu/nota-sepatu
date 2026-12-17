# Panduan: Nota Cuci Sepatu -> APK (tanpa Play Store)

## A. Upload ke GitHub Pages (gratis, HTTPS)
1. Buat akun di github.com, klik **New repository**, beri nama `nota-sepatu`, pilih **Public**.
2. Klik **uploading an existing file**, upload semua file: `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`. Klik **Commit changes**.
3. Buka **Settings -> Pages**, pada *Branch* pilih `main` dan folder `/ (root)`, lalu **Save**.
4. Tunggu 1-2 menit. URL Anda: `https://USERNAME.github.io/nota-sepatu/`

## B. Tes di HP
1. Buka URL di Chrome Android. Pilih menu titik tiga -> **Tambahkan ke layar utama / Instal aplikasi**.
2. Aplikasi harus tetap terbuka saat mode pesawat.

## C. Buat APK
1. Buka **pwabuilder.com**, tempel URL, klik **Start**.
2. Klik **Package for Stores -> Android**. Isi:
   - Package ID: `com.tokosepatu.nota`
   - App name: Nota Cuci Sepatu
   - Pilih format **APK** (bukan AAB), signing key: *Create new*
3. **Download**, ekstrak zip. File `.apk` ada di dalamnya.
4. SIMPAN file signing key + password-nya. Wajib untuk update.

## D. Pasang di HP
1. Kirim `.apk` ke HP (WhatsApp/Drive/USB), buka file, izinkan **Install dari sumber tidak dikenal**.
2. Jika Play Protect memperingatkan, pilih **Install saja**.

## E. Printer thermal (cetak langsung tanpa dialog)
1. Pairing printer Bluetooth di Pengaturan HP.
2. Pasang aplikasi **RawBT** dari Play Store, buka, pilih printer Anda, lalu tes cetak.
3. Di aplikasi nota: **Pengaturan -> Metode Cetak -> RawBT**, atur lebar kertas (58/80mm) di pratinjau struk, lalu **Simpan Pengaturan**.
4. Tombol "Simpan & Cetak" kini langsung mengirim struk ke RawBT.

## F. Update aplikasi
- Ubah isi `index.html` di GitHub lalu commit. Aplikasi ikut terbarui otomatis saat dibuka dengan internet.
- Jika mengubah cache, naikkan versi nama cache (saat ini `nota-sepatu-v4`) di `sw.js`.

## G. Data
- Data tersimpan di HP (per perangkat). Rutin pakai **Riwayat -> Backup (JSON)**.
