# Nota Sepatu – Versi modern dengan fitur lama dipertahankan

## Fitur
- Nomor nota otomatis bulanan, pelanggan dan nomor WhatsApp.
- Pilih kontak Android (dukungan browser bergantung pada Chrome/perangkat) dan simpan kontak VCF.
- Beberapa sepatu per nota, paket layanan dapat diatur, layanan custom, harga per sepatu.
- Pembayaran LUNAS di awal atau BAYAR SAAT JADI, diskon, metode Tunai/QRIS/Transfer, hitung kembalian.
- Pratinjau struk, kertas 58/80 mm, 1 atau 2 rangkap, cetak dialog atau kirim ke RawBT.
- Riwayat, pencarian/filter status pembayaran dan cucian, pelunasan, ubah status, cetak ulang, WhatsApp, hapus.
- Data pelanggan, pengeluaran, ringkasan keuangan dan laporan periode.
- Ekspor laporan `.xlsx` dengan dua lembar (Transaksi dan Pengeluaran) saat pustaka Excel tersedia melalui internet; jika offline, tersedia cadangan `.xls` kompatibel. Backup dan restore JSON. Backup lama `posSepatuV1` tetap dapat dipulihkan.
- PWA dan mode offline setelah pertama kali dibuka.

## Instalasi
Unggah seluruh isi ZIP ke hosting HTTPS (misalnya GitHub Pages). Buka alamatnya di Chrome Android, lalu pilih **Tambahkan ke layar utama** / **Install app**.

## Data lama
Aplikasi menggunakan kunci penyimpanan `posSepatuV1` yang sama agar data lokal pada origin lama tetap terbaca bila aplikasi diperbarui di origin yang sama. Jika alamat hosting berubah, ekspor backup JSON dari aplikasi lama lalu pulihkan dari menu Riwayat pada aplikasi baru.

## Printer RPP02N / RawBT
Pilih Pengaturan → Metode Cetak → RawBT (Android), pasangkan printer Bluetooth RPP02N di pengaturan Android, lalu cetak. Integrasi mengirim teks melalui skema RawBT. Keberhasilan cetak berulang tetap harus diuji pada perangkat dan printer fisik karena bergantung pada versi RawBT, browser/PWA, dan koneksi Bluetooth. Dialog Print tetap tersedia sebagai alternatif.

## Nota sebagai gambar (tanpa printer)
Tombol **Simpan & Kirim Gambar** (Buat Nota) atau 🖼️ (Riwayat) membuat nota berformat PNG dan membuka menu Bagikan Android; pilih WhatsApp lalu kontak pelanggan. Jika browser tidak mendukung berbagi file, gambar diunduh dan chat WhatsApp pelanggan dibuka untuk dilampiri manual.

## Cetak langsung via Bluetooth (tanpa RawBT)
Pilih Pengaturan → Metode Cetak → **Bluetooth Langsung (Chrome Android)**, simpan, lalu tekan **Hubungkan & Tes Printer Bluetooth** dan pilih printer. Setelah itu tombol **Simpan & Cetak** mengirim struk langsung ke printer (ESC/POS teks). Catatan: memakai Web Bluetooth, jadi hanya jalan di Chrome Android/desktop dengan HTTPS, tidak di iOS, dan hanya untuk printer yang mendukung Bluetooth LE. Pilihan printer harus diulang setelah aplikasi ditutup. Jika printer tidak muncul atau gagal, pakai RawBT atau Dialog Print.

## APK
ZIP ini adalah PWA, belum APK. Setelah hosting HTTPS aktif, gunakan PWABuilder untuk membungkus PWA menjadi APK/AAB Android 10 ke atas.

## Catatan ekspor
Ekspor membuat workbook `.xlsx` dua lembar saat pustaka SheetJS dapat dimuat. Jika perangkat sedang offline dan pustaka belum tersimpan, aplikasi mengunduh cadangan `.xls` berbasis CSV yang tetap dapat dibuka di Excel/Google Sheets.
