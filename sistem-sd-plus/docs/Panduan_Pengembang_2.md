# Panduan Mencoba Aplikasi untuk Pengembang 2

Panduan ini untuk menjalankan aplikasi versi terbaru di laptop sendiri dengan **data demo**, lalu mencoba semua modul.
Datanya fiktif (siswa, orang tua, transaksi), jadi bebas dicoba: klik, setujui, tolak, apa saja.

## 1. Yang berubah sejak PR #5 (Jadwal Guru)

Sejak modul Jadwal Guru masuk ke `main`, ada beberapa perubahan yang ikut menyentuh modul itu:

- **Auto-scheduling (FR-5) dihapus dari cakupan.** Penjadwalan tetap manual dengan seret-lepas di Pembagian Jadwal (PRD Ringkasan #52).
- **Menu:** sidebar internal "Modul Jadwal Guru" di tiap halaman diganti kelompok menu **Jadwal Guru** di sidebar aplikasi. Menu ini muncul untuk Waka Kurikulum dan Kepala Sekolah.
- **Pesan berhasil/gagal** tampil sebagai toast (`Inertia::flash('toast')`), sama seperti modul lain. Sebelumnya pesan `->with('success')` tidak pernah tampil karena `flash` tidak dibagikan ke halaman.
- **Mata pelajaran nonaktif** tidak lagi muncul sebagai pilihan di Kisi-Kisi Tugas (PRD #47).
- **Desain:** seluruh aplikasi, termasuk halaman Jadwal Guru, sekarang memakai palet sekolah krem-cokelat dari `docs/komponen-referensi.html`. Detailnya:
  - token tema ada di `resources/css/app.css`;
  - warna kategori: KBM/utama biru, istirahat/damping kuning-cokelat, upacara/piket terakota;
  - font Fira Sans dan logo sekolah;
  - mode gelap versi cokelat, dengan bawaan mode Terang (PRD #55–#56).
- **Ditambahkan:**
  - test Pest `tests/Feature/JadwalGuru`;
  - seeder `DataContohJadwalGuruSeeder` (64 kisi-kisi, 130 jadwal contoh);
  - perapian `tsconfig.json` dan lint.
- **Jurnal Guru** (modul baru) membaca `jadwal_mengajar` untuk halaman **Jadwal Saya** milik guru.

Daftar lengkap keputusan ada di `docs/PRD_V1_11.md` (Ringkasan v1.11 #47, #52, #55, #56).

## 2. Persiapan (sekali saja)

| Kebutuhan | Keterangan |
|---|---|
| PHP 8.4 | Ekstensi aktif: `pdo_pgsql`, `pgsql`, `zip`, `mbstring`, `fileinfo`, `openssl`, `intl`. Cek dengan `php -m`. **`zip` wajib** (impor/ekspor Excel); bila belum aktif, hapus `;` di depan `extension=zip` di `php.ini` |
| Composer | versi 2 |
| Node.js | 22 LTS atau lebih baru (Vite 8) |
| Database | **Project Supabase milikmu sendiri** (koneksi Session pooler, port 5432). Database dev tidak dibagi, jadi isi ulang di database-mu tidak memengaruhi Pengembang 1 |

## 3. Ambil kode terbaru dan pasang

```powershell
git checkout main
git pull
cd sistem-sd-plus
composer install
npm install
```

Bila belum punya `.env`, salin dari `.env.example` lalu buat kuncinya:

```powershell
copy .env.example .env
php artisan key:generate
```

Lalu isi `.env`:

- `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`: dari project Supabase-mu (Connect → Session pooler).
- `DEMO_ORTU_*` **biarkan kosong**. Akun orang tua demo menjadi akun fiktif `081200000100` / `password`.
- Opsional, supaya halaman pembayaran orang tua lengkap: isi `REKENING_BANK`, `REKENING_NOMOR`, `REKENING_ATAS_NAMA` (boleh rekening contoh) dan `WA_TU`.

## 4. Isi data demo

> **Perhatian:** perintah ini **mengosongkan seluruh database Supabase-mu**, termasuk data Jadwal Guru yang pernah diisi manual, lalu mengisinya ulang dengan data demo. Bila ada data yang masih perlu, simpan dulu.

```powershell
php artisan migrate:fresh --seed --seeder=DataDemoSeeder
```

- Lamanya **±25–30 menit** di Supabase, karena ada ±24.000 query ke server di Singapura. Tunggu sampai muncul "Data demo selesai dibuat" beserta tabel ringkasannya.
- Seeder ini **hanya bisa dijalankan 24 November – 22 Desember 2026**, karena data demo dibuat seolah-olah hari ini berada di periode laporan Desember. Di luar tanggal itu seeder berhenti dengan pesan.
- **Bila sudah lewat 22 Desember**, untuk mencoba Jadwal Guru saja cukup:

  ```powershell
  php artisan migrate:fresh --seed
  php artisan db:seed --class=DataContohJadwalGuruSeeder
  ```

  Data master (guru, kelas, mapel, waktu pelajaran) dan jadwal contoh akan terisi, tetapi modul Les & Ekskul kosong.

Isi data demo:
- 135 siswa fiktif dan kegiatan ekskul lengkap;
- riwayat pembayaran Agustus sampai hari ini, beserta tutup buku dan honor;
- jadwal guru contoh dan percakapan Forum Guru;
- tahun ajaran 2027/2028 yang belum aktif.

Rinciannya ada di `docs/Panduan_Demo.md` bagian 3.

## 5. Jalankan aplikasi

```powershell
composer run dev
```

Perintah ini menjalankan server Laravel, Vite, dan queue sekaligus. Buka **http://127.0.0.1:8000** lalu masuk dengan salah satu akun di bawah. Hentikan dengan `Ctrl+C`.

## 6. Akun untuk mencoba

Semua password: `password`.

| Peran | Login | Yang bisa dicoba |
|---|---|---|
| **Waka Kurikulum** + Bendahara + guru | `a@sdplus.test` (Angela) | **Jadwal Guru**: Waktu Pelajaran, Kisi-Kisi Tugas, Pembagian Jadwal, Hasil Jadwal; juga Laporan Harian dan tutup buku |
| Kepala Sekolah | `kepsek@sdplus.test` | Jadwal Guru, Rekap Honor, Laporan Kas, Forum Guru, Tahun Ajaran, Akun Guru & Staf |
| Tata Usaha | `serafina@sdplus.test` | Transaksi, Catat Pembayaran, Laporan Harian, Rekap Iuran, Data Siswa, Impor Siswa |
| Guru | `lyd@sdplus.test`, `rb@sdplus.test` (kode guru huruf kecil + `@sdplus.test`) | **Jadwal Saya** (dari jadwal mengajar) dan Forum Guru |
| Orang tua | `081200000100` (no HP) | Anak, Tagihan, "Saya sudah bayar", daftar kegiatan |
| Orang tua lain | `081200000101` s.d. `081200000104` | Lihat `docs/Panduan_Demo.md` bagian 2 |

Tips: pakai jendela penyamaran (incognito) atau browser lain untuk peran kedua, supaya tidak perlu keluar-masuk akun.

## 7. Saran urutan mencoba

1. **Modul Jadwal Guru** (`a@sdplus.test`):
   - coba tambah atau ubah waktu pelajaran dan kisi-kisi;
   - seret kartu di Pembagian Jadwal, termasuk mencoba bentrok guru, slot terpakai, dan sisa jam habis (harus muncul toast merah);
   - lihat Hasil Jadwal per kelas dan per guru, serta Cetak/Simpan PDF.
2. **Jadwal Saya** (masuk sebagai guru, mis. `lyd@sdplus.test`): jadwal yang tadi diubah ikut tampil di sini.
3. **Modul Les & Ekskul dan Jurnal Guru:** ikuti skenario per peran di `docs/Panduan_Demo.md` bagian 4, dengan urutan orang tua → TU → Bendahara → Kepala Sekolah → forum guru.

Hindari tombol **"Aktifkan 2027/2028"** di halaman Tahun Ajaran. Seluruh aplikasi akan pindah ke tahun ajaran yang belum berisi siswa dan kegiatan. Bila terlanjur, jalankan ulang perintah di bagian 4.

## 8. Menjalankan test (opsional)

Test memakai **Postgres lokal**, bukan Supabase. Siapkan dulu:

1. Buat database `sdplus_test` di Postgres lokal.
2. Buat file `.env.testing` (tidak ikut di repository) berisi salinan `.env` dengan `DB_HOST=127.0.0.1`, `DB_DATABASE=sdplus_test`, serta user/password Postgres lokal.
3. Jalankan:

```powershell
php artisan migrate --env=testing
php artisan test
```

Hasil terakhir di laptop Pengembang 1: **247 lulus, 3 dilewati** (tes bawaan login dua langkah yang memang tidak diaktifkan).

## 9. Bila ada masalah

| Gejala | Penyebab & solusi |
|---|---|
| `Class "ZipArchive" not found` / gagal impor-ekspor Excel | Ekstensi `zip` belum aktif di `php.ini`; aktifkan lalu jalankan ulang `composer run dev` |
| `could not find driver` saat migrate | Ekstensi `pdo_pgsql` belum aktif |
| Halaman putih / `Vite manifest not found` | Vite belum jalan: pastikan memakai `composer run dev` (bukan hanya `php artisan serve`) |
| Seeder berhenti: "dirancang untuk dijalankan 24 November – 22 Desember 2026" | Sudah lewat tanggalnya; pakai cara alternatif di bagian 4 |
| Login berhasil tetapi menu Jadwal Guru tidak ada | Akun tidak punya peran Waka Kurikulum / Kepala Sekolah; pakai `a@sdplus.test` atau `kepsek@sdplus.test` |

Temuan bug atau masukan: catat **halaman, akun yang dipakai, langkah, dan screenshot**, lalu kirim ke Pengembang 1.

Aturan kerja bersama tetap berlaku (PRD A5):
- jangan commit `.env`, `.env.testing`, atau file Excel data sekolah;
- perubahan pada file milik Pengembang 1 dibicarakan dulu;
- branch baru untuk modul Jadwal Guru diawali `jadwal/...`.
