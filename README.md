# Iuran Warga TDI

Aplikasi manajemen iuran dan kas warga RT berbasis CodeIgniter 4 dan MySQL/MariaDB.

## Fitur Utama

- Manajemen data warga (`/warga`)
- Pencatatan iuran warga bulanan (`/iuran`)
- Laporan kas dan rekap iuran (`/laporan`)

## Struktur Direktori

- `aplikasikas/` — Aplikasi web CodeIgniter 4
- `kas_rt.sql` — Skema database `kas_rt` (tabel `iuran`, `warga`, dll.)

## Cara Menjalankan

1. Buat database MySQL/MariaDB bernama `kas_rt` dan impor `kas_rt.sql`.
2. Konfigurasi koneksi database di `aplikasikas/.env`.
3. Jalankan server pengembangan dari direktori `aplikasikas/`:

```bash
cd aplikasikas
php spark serve --host 127.0.0.1 --port 8080
```

Akses aplikasi melalui `http://127.0.0.1:8080`.
