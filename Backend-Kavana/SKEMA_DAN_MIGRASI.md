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

| Tabel | Primary key baku | Migrasi |
| --- | --- | --- |
| `mahasiswa` | `id_mahasiswa` | 037 |
| `app_notifications` | `id_notifikasi` | 038 |
| `audit_logs` | `id_log_audit` | 038 |
| `auth_trackers` | `id_pelacakan_auth` | 038 |
| `bimbingan` | `id_bimbingan` | 038 |
| `bimbingan_signature` | `id_tanda_tangan_bimbingan` | 038 |
| `developer_devices` | `id_perangkat_developer` | 038 |
| `dosen` | `id_dosen` | 038 |
| `dosen_pembimbing` | `id_dosen_pembimbing` | 038 |
| `dosen_role` | `id_peran_dosen` | 038 |
| `email_log` | `id_log_email` | 038 |
| `jadwal_proyek` | `id_jadwal_proyek` | 038 |
| `kelompok` | `id_kelompok` | 038 |
| `kelompok_undangan` | `id_undangan_kelompok` | 038 |
| `koordinator` | `id_koordinator` | 038 |
| `laporan_sidang` | `id_laporan_sidang` | 038 |
| `mahasiswa_track_enrollments` | `id_enrollment` | 038 |
| `otp_codes` | `id_otp` | 038 |
| `penilaian_sidang` | `id_penilaian_sidang` | 041 |
| `penguji` | `id_penguji` | 038 |
| `proyek_luaran` | `id_luaran` | 038 |
| `proyek_luaran_submission` | `id_pengumpulan_luaran` | 038 |
| `revisi_sidang` | `id_revisi_sidang` | 038 |
| `role` | `id_peran` | 038 |
| `sidang` | `id_sidang` | 038 |
| `sidang_penguji` | `id_penugasan_penguji` | 038 |
| `user_profile_photos` | `id_foto_profil` | 038 |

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

### Migrasi 038 untuk tabel Kavana lainnya

[Migrasi 038](../../nggk-tau-ini-apa/migrations/038_normalisasi_primary_key_kavana.sql) mengganti primary key 25 tabel pada daftar di atas. Empat tabel adapter Better Auth memakai nama primary key sesuai kontrak library. Foreign key MySQL otomatis mengikuti primary key yang diganti. Nama kolom FK pada tabel anak dan properti API tetap kompatibel. Kolom virtual `id` berindeks melayani query lama sampai pemakainya dipindahkan ke nama baru.

1. Pastikan skema 037 aktif, deploy backend yang menerima kedua versi skema, dan buat backup yang mencakup trigger. Cocokkan sebelas definisi trigger pada skema produksi dengan skema yang diuji, terutama trigger sinkronisasi dosen.
2. Jeda semua klien aplikasi selama migrasi. Jalankan 038 lewat klien `mysql` dengan akun yang dapat menjalankan DDL, membuat dan menghapus routine migrasi, serta membuat trigger Kavana.
3. Periksa 26 primary key yang sudah dinormalisasi, foreign key tujuan, alias, dan trigger. Uji penulisan dosen dan penugasan koordinator di lingkungan uji untuk memastikan tabel mirror tersinkronisasi.
4. Jika satu DDL gagal, periksa skema dan ulangi migrasi dengan trafik tetap dijeda. Jika perlu kembali ke skema sebelum 038, gunakan [skrip rollback 038](../../nggk-tau-ini-apa/migrations/rollback/038_normalisasi_primary_key_kavana.sql) dalam jendela yang sama, lalu verifikasi trigger dan foreign key sebelum membuka trafik.

Untuk backup yang dapat dipulihkan, gunakan `mysqldump` melalui runbook infra. Kolom virtual seperti alias `id` dan `aktif_pengundang` boleh ada di definisi tabel dan harus dikeluarkan dari daftar kolom `INSERT`. Jika export HeidiSQL memasukkan nilai eksplisit pada kolom virtual, buat export baru memakai jalur backup yang diuji.

### Migrasi 041 untuk penilaian sidang

Gunakan `Backend-Kavana/migrations/041_penilaian_sidang.sql` pada MySQL 8 setelah migrasi 040. Skrip ini dijalankan **sekali**. Sebelum menjalankannya, periksa apakah `jadwal_proyek.bobot_penguji`, `sidang.slot_id` atau tabel `penilaian_sidang` sudah ada. Jika hanya sebagian yang ada, periksa riwayat DDL dan pulihkan kondisi yang konsisten sebelum melanjutkan.

1. Siapkan cadangan, uji pemulihan dan jeda penulisan jadwal sidang.
2. Jalankan skrip pada basis data yang dituju. Periksa bobot bawaan 60 dan kolom baru `slot_id`, `jadwal_id` serta `pembimbing_kedua_id` pada tabel `sidang`.
3. Skrip memetakan sidang `scheduled` atau `ongoing` yang memiliki satu pendaftaran aktif dengan periode untuk pasangan mahasiswa dan track. Baris anggota kelompok yang satu sesi berbagi `slot_id`. Keputusan sidang lama tetap pada alur lama.
4. Periksa seluruh ID dalam keluaran `perlu_pemeriksaan`. Cocokkan periode, keanggotaan Proyek, penugasan pembimbing kedua Internship dan identitas penilai yang berbeda. Selesaikan ketidakjelasan sebelum membuka penilaian.
5. Aktifkan backend dan frontend yang sesuai. Verifikasi akses penilai dan mahasiswa dengan [panduan penilaian sidang](PENILAIAN_SIDANG.md).

## Tambahan untuk ERD

[ERD lama](../../SQL/kavana_erd.drawio) memberi konteks relasi inti. Tabel berikut melengkapi cakupannya.

| Tabel | Fungsi | Sumber |
| --- | --- | --- |
| `proyek_luaran` | Definisi luaran proyek | [Migrasi 032](../../nggk-tau-ini-apa/migrations/032_luaran_proyek.sql) |
| `proyek_luaran_submission` | Pengumpulan luaran proyek | [Migrasi 032](../../nggk-tau-ini-apa/migrations/032_luaran_proyek.sql) |
| `kelompok_undangan` | Undangan partner dan statusnya | [Migrasi 033](../../nggk-tau-ini-apa/migrations/033_kelompok_undangan.sql) |
| `penilaian_sidang` | Satu dokumen JSON nilai, keputusan dan riwayat revisi per `slot_id` unik. Kolom `versi` mencegah perubahan memakai data usang | `041_penilaian_sidang.sql` |

Gunakan SQL migrasi untuk melihat kolom dan foreign key. Untuk tabel terdaftar di [customId.js](../../nggk-tau-ini-apa/utils/customId.js), gunakan helper pembuat ID saat menambah baris dari aplikasi.
