# Kopitera — Sistem Data Induk Menu dan Resep

Kopitera adalah aplikasi kustom di atas **Odoo 17 Community** dengan **PostgreSQL 16**, dijalankan melalui Docker Compose. Aplikasi mengelola katalog menu, bahan baku, komposisi resep, dan perubahan data secara terpusat. Pengajuan melewati pemeriksaan dan persetujuan sebelum dirilis, sehingga staf cabang menggunakan resep yang telah disahkan.

## Fitur

- **Katalog menu dan bahan baku** untuk divisi Bar dan Kitchen, yaitu mencatat kategori, alergen, ketersediaan, area penggunaan, serta satuan baku.
- **Resep per porsi** dengan komposisi bahan dan langkah penyiapan. Sistem memvalidasi divisi bahan, satuan yang sejenis, takaran positif, serta ketelitian takaran (Bar 0,1 g/ml, Kitchen bilangan bulat dalam g/ml).
- **Alur pengajuan resep:** Draf → Pemeriksaan → Persetujuan → Menunggu tanggal rilis → Berlaku. Pemeriksa harus berbeda dari pengaju dan pengajuan juga dapat dikembalikan untuk perbaikan atau ditolak.
- **Pengajuan perubahan menu dan bahan:** tambah, ubah, atau nonaktifkan melalui pemeriksaan, persetujuan, lalu rilis terjadwal.
- **Riwayat dan audit:** versi resep lama diarsipkan saat versi baru dirilis. Perubahan menyimpan snapshot sebelum/sesudah dan tersedia perbandingan gramasi dan pemulihan versi resep.
- **Akun dan hak akses** dikelola Manager Area. Notifikasi dalam aplikasi mengingatkan pengguna tentang tahap pengajuan.
- **Laporan** katalog menu, lembar resep (termasuk versi arsip), dan riwayat pembaruan dalam format PDF, Excel, atau CSV.
- **Migrasi awal dari Excel (.xlsx)** dengan lembar Menu, Bahan, dan Resep (wajib), serta Akun (opsional). Pratinjau menampilkan baris valid dan kesalahan sebelum impor, serta hasil dicatat di Log Migrasi.
- **Integrasi Manufacturing:** resep yang dirilis disinkronkan sebagai Bill of Materials (BoM) Odoo. BoM adalah salinan resep berlaku, bukan fitur pengelolaan stok atau pembelian.

## Peran pengguna

| Peran | Akses utama |
|---|---|
| Manager Area | Menyetujui/menolak dan merilis pengajuan kedua divisi, memulihkan versi resep, mengelola akun, serta membuat laporan. |
| Head Bar / Head Kitchen | Mengajukan dan memeriksa data divisinya, melihat riwayat serta membuat laporan. Pengaju tidak dapat memeriksa pengajuannya sendiri. |
| Staf Bar / Staf Kitchen | Membaca menu dan resep berlaku pada divisinya. |
| Head Floor | Membaca data berlaku semua divisi, menerima notifikasi rilis, dan membuat laporan. |
| Manager on Duty | Membaca data berlaku semua divisi. |
| Pengembang Eksternal | Mengimpor data awal dari Excel dan melihat Log Migrasi. |

Pembatasan peran diterapkan melalui grup, ACL, dan record rule Odoo. Resep dan gramasi yang belum dirilis tidak ditampilkan kepada peran baca-saja.

## Menjalankan aplikasi

### Prasyarat

- Docker Desktop (Windows/macOS) atau Docker Engine dan Docker Compose.
- Git untuk mengambil repository.
- Koneksi internet untuk mengunduh image Odoo dan PostgreSQL pada penggunaan pertama.

### Instalasi awal

Jalankan perintah dari folder repository:

```powershell
Copy-Item .env.example .env
```

Ubah `POSTGRES_PASSWORD` pada `.env`, lalu mulai layanan:

```powershell
docker compose up -d
```

Buka [http://localhost:8069](http://localhost:8069). Port dapat diubah lewat `ODOO_PORT` di `.env` (default `8069`). Pada database baru, masuk dengan akun administrator yang dibuat saat inisialisasi Odoo dan segera ganti kata sandinya.

### Memasang Kopitera

Setelah database Odoo tersedia, hentikan layanan web sementara dan pasang modul:

```powershell
docker compose stop web
docker compose run --rm web odoo -d odoo_app -i kopitera_master --stop-after-init --without-demo=all
docker compose up -d
```

Database default bernama `odoo_app`. Namun, jika `ODOO_DB_NAME` pada `.env` diubah, gunakan nama tersebut pada perintah Odoo. Modul membutuhkan `mail` dan `mrp` karena Odoo memasang dependensi ini bersama Kopitera.

### Perintah sehari-hari

```powershell
docker compose logs -f web
docker compose stop
docker compose up -d
```

Setelah mengubah kode modul, upgrade agar perubahan model dan data dimuat:

```powershell
docker compose stop web
docker compose run --rm web odoo -d odoo_app -u kopitera_master --stop-after-init --without-demo=all
docker compose up -d
```

Gunakan `docker compose down` untuk menghentikan layanan tanpa menghapus data. **Jangan gunakan `docker compose down -v` kecuali memang ingin menghapus database dan filestore.** Untuk backup/restore, lihat skrip di `scripts/`.

## Data dan batasan

Data menu dan bahan bernama “Contoh” pada XML hanya data fiktif untuk demonstrasi, bukan resep operasional. Akun dan kata sandi uji tidak disertakan dalam repository. Data yang akan dibagikan antarinstalasi sebaiknya dikelola melalui XML modul atau fitur migrasi, bukan dengan membagikan *dump* database.

Modul mengelola data induk resep dan menyinkronkan BoM ke Manufacturing. Modul ini tidak mengelola persediaan, transaksi penjualan, atau pembelian. Cabang dicatat pada profil akun, serta pembatasan data operasional berfokus pada divisi dan peran.

## Struktur repository

| Lokasi | Isi |
|---|---|
| `custom_addons/kopitera_master/` | Modul utama: model, alur persetujuan, keamanan, tampilan, laporan, dan data referensi. |
| `custom_addons/starter_cats/` | Addon contoh tutorial Odoo, bukan bagian dari aplikasi Kopitera. |
| `config/` | Konfigurasi Odoo untuk Docker. |
| `scripts/` | Pemeriksaan fitur serta skrip pendukung/backup. |
| `docs/` | Panduan uji coba dan dokumentasi fitur lebih lanjut. |

Untuk panduan langkah demi langkah, lihat [COBA-KOPITERA](docs/COBA-KOPITERA.md), [COBA-MENU-DAN-BAHAN](docs/COBA-MENU-DAN-BAHAN.md), dan [COBA-FITUR-LANJUTAN](docs/COBA-FITUR-LANJUTAN.md).