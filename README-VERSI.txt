Pesona Mart v3.9.2

Perbaikan:
- Memperbaiki kesalahan sintaks JavaScript pada perhitungan kas harian yang membuat seluruh aplikasi gagal menjalankan script.
- Service worker memakai strategi network-first untuk halaman utama agar pembaruan dari GitHub Pages tidak tertahan cache lama.
- URL registrasi service worker diberi penanda versi baru dan updateViaCache none.
- Cache tetap digunakan untuk aset lain dan sebagai cadangan ketika offline.

Data transaksi, barang, dan pengaturan tetap menggunakan localStorage dengan kunci aplikasi yang sama. Jangan menghapus data situs atau melakukan reset saat memasang pembaruan.

Unggah isi folder warung-kasir-barcode ke root repository GitHub, timpa file dengan nama sama, lalu Commit changes. Tunggu deployment GitHub Pages selesai, kemudian buka ulang aplikasi.
