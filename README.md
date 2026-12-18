# Nota Sepatu 2.0

Aplikasi web/PWA sederhana untuk toko laundry/perawatan sepatu.

## Menjalankan
- Buka `index.html` untuk uji coba di komputer.
- Untuk pemasangan PWA di Android, unggah folder ini ke hosting HTTPS (misalnya GitHub Pages), lalu buka alamatnya di Chrome Android dan pilih **Tambahkan ke layar utama**.
- APK Android dapat dibuat pada tahap berikutnya menggunakan pembungkus WebView/Capacitor.

## Fitur awal
- Dashboard, transaksi nota, pelanggan otomatis dari transaksi
- DP, pelunasan, status pengerjaan, pencetakan nota 58mm melalui dialog cetak Android
- Tombol WhatsApp dengan pesan terisi
- Pencatatan pengeluaran dan laporan rentang tanggal
- Ekspor CSV (offline) dan XLSX (memerlukan internet saat memuat SheetJS)
- Backup dan restore JSON
- Penyimpanan lokal browser

## Catatan penting
Data disimpan di penyimpanan browser/perangkat yang digunakan. Hapus data browser atau uninstall aplikasi dapat menghapus data. Lakukan backup berkala. Versi ini belum menyinkronkan data antarperangkat dan belum mengirim WhatsApp otomatis. Pengiriman WhatsApp membuka aplikasi/halaman WhatsApp untuk dikirim oleh pengguna.
