# Skema dan migrasi MySQL

| Lingkungan | Sumber inisialisasi |
| --- | --- |
| Compose utama dan development | [bimbingan_online.sql](../../nggk-tau-ini-apa/bimbingan_online.sql), dimuat MySQL saat volume data baru diinisialisasi |
| Compose QA | [00_kavana_seed.sql](../../Infra-Kavana/seed/00_kavana_seed.sql), kemudian [99_test_accounts.sql](../../Infra-Kavana/seed/99_test_accounts.sql) |
| Basis data yang sudah berjalan | Periksa tabel, kolom, indeks, dan riwayat perubahan sebelum menentukan migrasi yang masih diperlukan |

Untuk instalasi tanpa Docker, buat basis data lokal sesuai `DB_NAME`. Buka klien MySQL, pilih basis data tersebut, lalu impor `nggk-tau-ini-apa/bimbingan_online.sql` dengan perintah `SOURCE` dari klien MySQL.

## Menerapkan perubahan skema

1. Catat basis data target dan bandingkan skemanya dengan [direktori migrasi](../../nggk-tau-ini-apa/migrations/). Dump atau seed dapat sudah memuat perubahan tertentu.
2. Tentukan migrasi yang masih diperlukan berdasarkan nama lengkap dan dependensi SQL. Seri bernomor memakai urutan numerik sebagai titik awal. Prefix `010` dipakai oleh `010_better_auth_audit.sql` dan `010_support_multi_koordinator_assignment.sql`. Tinjau juga prasyarat skrip historis yang tidak bernomor.
3. Uji migrasi pada basis data terisolasi yang mewakili skema target. Siapkan backup yang dapat dipulihkan sebelum menerapkan perubahan ke lingkungan bersama. Catat nama lengkap file yang berhasil diterapkan.
4. Periksa tabel, kolom, serta indeks hasil migrasi. Jalankan tes yang mencakup fitur terdampak. Jika migrasi gagal sebagian, periksa keadaan skema sebelum mencoba ulang karena DDL MySQL bisa melakukan commit implisit.

## Penamaan kolom akademik

Gunakan `snake_case` dan sebutkan entitas pemilik ID. Primary key memakai `id_<entitas>`. Foreign key baru memakai nama yang sama bila hanya ada satu relasi ke entitas tersebut. Bila ada beberapa, tambahkan perannya, misalnya `id_dosen_pembimbing` dan `id_dosen_penguji`. Gunakan alias SQL saat mengembalikan nama lama yang sudah menjadi kontrak API. Pertahankan nama tabel dan kolom milik Better Auth sesuai kontrak adapter.

| Tabel | Primary key baku | Status |
| --- | --- | --- |
| `mahasiswa` | `id_mahasiswa` | Migrasi 037 |
| `dosen` | `id_dosen` | Perlu migrasi dan pembaruan dependensi |
| `kelompok` | `id_kelompok` | Perlu migrasi dan pembaruan dependensi |
| `jadwal_proyek` | `id_jadwal_proyek` | Perlu migrasi dan pembaruan dependensi |
| `mahasiswa_track_enrollments` | `id_enrollment` | Perlu migrasi dan pembaruan dependensi |
| `bimbingan` | `id_bimbingan` | Perlu migrasi dan pembaruan dependensi |
| `laporan_sidang` | `id_laporan_sidang` | Perlu migrasi dan pembaruan dependensi |
| `sidang` | `id_sidang` | Perlu migrasi dan pembaruan dependensi |
| `revisi_sidang` | `id_revisi_sidang` | Perlu migrasi dan pembaruan dependensi |
| `proyek_luaran` | `id_luaran` | Perlu migrasi dan pembaruan dependensi |
| `proyek_luaran_submission` | `id_pengumpulan_luaran` | Perlu migrasi dan pembaruan dependensi |

### Migrasi 037 untuk mahasiswa

[Migrasi 037](../../nggk-tau-ini-apa/migrations/037_normalisasi_id_mahasiswa.sql) mengganti nama primary key tanpa mengganti nilai ID. MySQL memperbarui kolom tujuan pada foreign key yang merujuk primary key itu. Kolom virtual `mahasiswa.id` berindeks dipakai sementara oleh pembaca lama. Untuk penulisan, gunakan `id_mahasiswa` setelah migrasi atau helper `insertWithCustomId` agar kode mendukung kedua versi skema.

Pasang backend yang mendukung kedua skema sebelum migrasi. Jalankan backup dan hentikan akses tulis dan baca yang bergantung pada skema ini selama DDL berlangsung. MySQL menjalankan rename, penambahan alias, dan penambahan indeks dalam tiga ALTER terpisah. Jika satu langkah gagal, periksa skema dan ulangi skrip dari keadaan terakhir yang berhasil. Verifikasi bahwa primary key dan kolom tujuan foreign key bernama `id_mahasiswa`, nilai alias sama dengan primary key, serta registrasi dan baca profil berfungsi.

Jika harus kembali ke backend yang masih menulis langsung ke `mahasiswa.id`, kembalikan skema dalam jendela pemeliharaan terlebih dahulu. Jalankan perintah berikut setelah memastikan migrasi 037 telah selesai.

```sql
ALTER TABLE mahasiswa DROP INDEX idx_mahasiswa_id_legacy;
ALTER TABLE mahasiswa DROP COLUMN id;
ALTER TABLE mahasiswa RENAME COLUMN id_mahasiswa TO id, ALGORITHM=INPLACE;
```

Sebelum menghapus alias pada tahap lanjutan, audit query, seed, skrip operasional, ekspor, dan integrasi yang membaca `mahasiswa.id`. Nama foreign key lama seperti `mahasiswa_id` tetap berlaku sampai migrasi untuk tabel pemiliknya siap.

## Tambahan untuk ERD

[ERD lama](../../SQL/kavana_erd.drawio) memberi konteks relasi inti. Tabel berikut melengkapi cakupannya.

| Tabel | Fungsi | Sumber |
| --- | --- | --- |
| `proyek_luaran` | Definisi luaran proyek | [Migrasi 032](../../nggk-tau-ini-apa/migrations/032_luaran_proyek.sql) |
| `proyek_luaran_submission` | Pengumpulan luaran proyek | [Migrasi 032](../../nggk-tau-ini-apa/migrations/032_luaran_proyek.sql) |
| `kelompok_undangan` | Undangan partner dan statusnya | [Migrasi 033](../../nggk-tau-ini-apa/migrations/033_kelompok_undangan.sql) |

Gunakan SQL migrasi untuk melihat kolom dan foreign key. Untuk tabel terdaftar di [customId.js](../../nggk-tau-ini-apa/utils/customId.js), gunakan helper pembuat ID saat menambah baris dari aplikasi.
