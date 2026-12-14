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

## Tambahan untuk ERD

[ERD lama](../../SQL/kavana_erd.drawio) memberi konteks relasi inti. Tabel berikut melengkapi cakupannya.

| Tabel | Fungsi | Sumber |
| --- | --- | --- |
| `proyek_luaran` | Definisi luaran proyek | [Migrasi 032](../../nggk-tau-ini-apa/migrations/032_luaran_proyek.sql) |
| `proyek_luaran_submission` | Pengumpulan luaran proyek | [Migrasi 032](../../nggk-tau-ini-apa/migrations/032_luaran_proyek.sql) |
| `kelompok_undangan` | Undangan partner dan statusnya | [Migrasi 033](../../nggk-tau-ini-apa/migrations/033_kelompok_undangan.sql) |

Gunakan SQL migrasi untuk melihat kolom dan foreign key. Untuk tabel terdaftar di [customId.js](../../nggk-tau-ini-apa/utils/customId.js), gunakan helper pembuat ID saat menambah baris dari aplikasi.
