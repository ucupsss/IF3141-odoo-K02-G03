# Kopitera — Sistem Data Induk Menu dan Resep

Tugas Besar **IF3141 Sistem Informasi** · **Kelompok 03 (G03)** · **Kelas K02** · 2026

| NIM | Nama |
|---|---|
| 13524011 | Muhammad Iqbal Raihan |
| 13524014 | Yusuf Faishal Listyardi |
| 13524095 | Jingglang Galih Rinenggan |
| 13524098 | Reva Natania Sitohang |
| 13524104 | Valentino Daniel Kusumo |

- **Perusahaan:** Kopitera, kedai kopi dengan beberapa cabang
- **Sistem:** Sistem Pengelolaan Data Induk Menu, Resep, dan Gramasi Terpusat

## Deskripsi

Sebelum sistem ini, resep dan gramasi hasil pengembangan menu oleh Head Bar dan Head Kitchen disimpan di berkas Excel, lalu waktu rilis dan penyebarannya ke cabang ditangani Manager Area. Format data belum seragam dan tidak ada pemeriksaan oleh pihak lain sebelum resep dipakai, sehingga kesalahan input dapat langsung terbawa ke seluruh cabang.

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

### Membuat akun uji dan data contoh

Akun pengguna untuk setiap peran dibuat oleh skrip, bukan disimpan di repository. Skrip mengakses Odoo di `http://127.0.0.1:8070`, jadi isi `ODOO_PORT=8070` pada `.env` lalu jalankan `docker compose up -d` sebelum menjalankan skrip.

1. Pasang Python 3.9 atau lebih baru, lalu jalankan `pip install tzdata`.
2. Buat file `AKSES-LOKAL.txt` di folder repository berisi tiga baris: `Database: odoo_app`, `Login: admin`, dan `Password: ` diikuti kata sandi administrator Odoo. File ini diabaikan Git.
3. Jalankan skrip berikut. Skrip membuat sepuluh akun uji beserta kata sandi acak, menyimpannya di `AKUN-UJI-LOKAL.txt` (juga diabaikan Git), lalu membuat resep contoh yang sudah berlaku.

```powershell
python scripts\setup_kopitera_demo.py
```

![Halaman login Kopitera](docs/screenshots/m4/L01_login.png)

### Akun per peran

Kata sandi setiap akun ada di `AKUN-UJI-LOKAL.txt` hasil skrip di atas dan berbeda pada setiap instalasi.

| Peran | Login |
|---|---|
| Manager Area | `manager.kopitera` |
| Head Bar (pengaju) | `headbar.kopitera` |
| Head Bar (pemeriksa) | `reviewerbar.kopitera` |
| Head Kitchen (pengaju) | `headkitchen.kopitera` |
| Head Kitchen (pemeriksa) | `reviewerkitchen.kopitera` |
| Staf Bar | `stafbar.kopitera` |
| Staf Kitchen | `stafkitchen.kopitera` |
| Head Floor | `headfloor.kopitera` |
| Manager on Duty | `mod.kopitera` |
| Pengembang Eksternal | `dev.kopitera` |

Setelah masuk, menu yang tampil mengikuti peran. Contohnya, Manager Area melihat Katalog Menu beserta menu Pengajuan, Riwayat, Laporan, Notifikasi, dan Administrasi.

![Katalog menu](docs/screenshots/m4/L02_katalog_menu.png)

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
| `docs/screenshots/` | Screenshot tampilan sistem. |

## Kesimpulan dan saran

Sistem ini memindahkan pengelolaan menu, bahan baku, dan resep Kopitera dari berkas Excel ke satu sumber data di Odoo 17. Setiap perubahan melewati pengajuan, pemeriksaan oleh Head Department, persetujuan Manager Area, dan rilis terjadwal, sehingga staf di semua cabang memakai versi resep yang sama dan setiap perubahan dapat ditelusuri serta dipulihkan.

Saran pengembangan berikutnya:

- Menjalankan uji coba di satu cabang terlebih dahulu dan memberi pelatihan kepada Head Department dan staf sebelum dipakai di semua cabang.
- Memindahkan aplikasi ke server dengan konfigurasi produksi (lihat `config/odoo.prod.conf.example`) dan backup database terjadwal.
- Menghubungkan data resep dengan persediaan bahan baku dan data penjualan dari POS agar kebutuhan bahan dapat dihitung otomatis.
