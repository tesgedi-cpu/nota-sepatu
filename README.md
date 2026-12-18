# Nota Sepatu – versi baru
Aplikasi PWA offline-first sederhana untuk Android 10+ melalui browser yang mendukung PWA.

## Menjalankan
Unggah seluruh isi folder ini ke hosting HTTPS (misalnya GitHub Pages). Buka alamatnya di Chrome Android, lalu pilih menu **Tambahkan ke layar utama / Install app**.

## Fitur
- Dashboard ringkasan, transaksi dan pelanggan
- Satu nota dapat memuat beberapa sepatu, masing-masing dengan paket dan harga sendiri
- Paket layanan dapat ditambah, diubah, dan dihapus
- Catatan pembayaran, sisa tagihan, dan pengeluaran
- Ekspor transaksi CSV yang dapat dibuka di Excel
- Backup dan restore JSON
- Cetak melalui dialog cetak Android dan pesan WhatsApp dengan teks terisi
- Penyimpanan lokal dan cache PWA

## Catatan penting
- Data disimpan pada perangkat/browser yang digunakan. Lakukan backup berkala; data tidak otomatis tersinkron antarperangkat.
- Ekspor saat ini berupa CSV kompatibel Excel, bukan file XLSX asli.
- Tombol cetak membuka dialog cetak Android; koneksi Bluetooth langsung ke RPP02N/RawBT belum diimplementasikan atau diuji pada paket ini.
- WhatsApp dibuka dengan pesan siap kirim; pengiriman otomatis memerlukan integrasi resmi WhatsApp Business Platform.
- Paket ini adalah PWA, belum APK. APK dapat dibuat setelah PWA diuji dan URL hosting final ditentukan.
