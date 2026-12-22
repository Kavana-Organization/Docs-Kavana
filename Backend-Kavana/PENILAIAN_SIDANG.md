# Penilaian dan revisi sidang per luaran

Panduan 22 Desember 2026 untuk sidang yang terhubung ke periode melalui migrasi 041. Acuan perilaku adalah Backend-Kavana `d0c07d8` dan Frontend-Kavana `2d2b553` dari tim pada 21 Desember. Sidang lama yang sudah diputuskan tetap memakai riwayat sebelumnya.

## Persiapan koordinator

Sebelum menjadwalkan sidang, periksa kelayakan setiap peserta. Diperlukan minimal delapan bimbingan yang disetujui, laporan yang disetujui dan persetujuan seluruh luaran wajib aktif. Penilai dapat meminta revisi atas luaran aktif pada periode sidang, termasuk luaran opsional.

1. Buka **Luaran Proyek**, pilih periode dan periksa luaran aktif serta jenis pengumpulannya. Daftar ini menentukan pilihan revisi penilai.
2. Pada **Bobot penilaian sidang**, isikan persentase penguji utama berupa bilangan bulat 1–99, lalu pilih **Simpan bobot**. Perubahan berlaku untuk seluruh periode. Nilai pertama yang tersimpan pada sesi mana pun mengunci bobot periode.
3. Di **Jadwal Sidang**, tentukan penguji utama, tanggal, jam dan ruangan. Pastikan pembimbing sudah ditugaskan. Setiap penilai dalam satu sesi harus merupakan orang yang berbeda.
4. Gunakan **Rekap Nilai & Revisi** untuk memantau nilai setiap penilai dan kemajuan revisi sesuai cakupan akses. Selesaikan pemeriksaan sebelum menutup periode. Periode berstatus `completed` mengunci bobot, penilaian, pengiriman dan pemeriksaan revisi.

## Pembagian nilai

| Track | Peserta dalam satu sesi | Penilai dan bobot bawaan |
| --- | --- | --- |
| Proyek 1–3 | Satu kelompok | Penguji utama 60%, pembimbing 40% |
| Internship 1–2 | Satu mahasiswa | Penguji utama 60%, pembimbing pertama 20%, pembimbing kedua 20% |

Untuk bobot penguji utama `b` persen, nilai akhir setiap mahasiswa adalah `(b × nilai penguji utama + (100 − b) × rata-rata nilai pembimbing) / 100`. Hasil dibulatkan ke dua angka desimal setelah penggabungan. Bobot pembimbing Internship dibagi sama rata, termasuk jika sisa bobot ganjil.

- **Proyek dengan bobot 70%**. Penguji memberi 85 dan 80 kepada dua anggota. Pembimbing memberi 90 dan 70. Masing-masing mahasiswa memperoleh 86,50 dan 77,00.
- **Internship dengan bobot 60%**. Penguji memberi 85 dan kedua pembimbing memberi 90 serta 70. Mahasiswa memperoleh 83,00.

## Penilaian dan keputusan

Setelah waktu mulai sidang (WIB) pada periode aktif, setiap dosen yang ditugaskan membuka **Sidang & Penilaian**. Penguji utama juga dapat membuka panel di halaman sidangnya.

1. Masukkan satu nilai 0–100 per mahasiswa, maksimal dua angka desimal. Isi seluruh anggota, termasuk yang mendapat nilai nol.
2. Centang hanya luaran yang perlu diperbaiki dan tulis arahan untuk setiap pilihan. Simpan nilai dan catatan. Setiap penilai dapat memperbarui formulir sendiri sampai hasil difinalisasi.
3. Setelah seluruh formulir lengkap, **penguji utama** memeriksa gabungan permintaan dan memilih **Finalisasi hasil sidang**. Tersimpannya nilai terakhir belum menerbitkan hasil.

| Keputusan | Syarat | Dampak bagi mahasiswa |
| --- | --- | --- |
| Lulus | Tidak ada permintaan revisi | Nilai pribadi langsung tampil di **Nilai & Hasil Akhir** |
| Lulus dengan Revisi | Sedikitnya satu luaran diminta penilai | Daftar perbaikan tampil di **Revisi Sidang**. Nilai masih disembunyikan |
| Tidak Lulus | Alasan wajib diisi | Hasil dan catatan tersedia. Tidak ada tugas revisi atau nilai gabungan yang diterbitkan |

Koordinator dan kaprodi hanya dapat mengisi nilai, memfinalisasi atau meninjau bila mereka sendiri mendapat penugasan yang sesuai pada sesi tersebut. Dalam tampilan penilai, masing-masing melihat angka yang ia isi. Penguji utama juga melihat permintaan revisi dari penilai lain. Mahasiswa hanya melihat nilai akhir miliknya setelah lulus.

## Pengiriman dan persetujuan revisi

Mahasiswa membuka **Revisi Sidang** dan mengikuti catatan di setiap luaran yang diminta. Jika beberapa dosen memilih luaran yang sama, mahasiswa mengirim satu perbaikan bersama. Untuk Proyek, satu anggota dapat mengirim atas nama kelompok.

| Jenis asal | Cara mengirim |
| --- | --- |
| `file` | PDF, DOCX, XLSX, PPTX, ZIP, JPG/JPEG atau PNG, maksimal 10 MB |
| `video` | MP4, maksimal 10 MB |
| `link` | Tautan HTTP atau HTTPS yang valid |
| `teks` | Teks berisi 1–4.000 karakter setelah spasi tepi dibuang |
| `konfirmasi` | Centang konfirmasi sehingga nilai yang dikirim adalah `Ya` |

Setiap peminta membuka **Approve Revisi Sidang**, lalu menyetujui atau mengembalikan versi terakhir dengan alasan. Hanya peminta luaran tersebut yang dapat memeriksanya. Ia dapat memberikan satu keputusan per versi kiriman.

Jika satu peminta mengembalikan luaran, mahasiswa dapat mengirim versi baru. Semua peminta luaran itu harus memeriksa ulang. Persetujuan luaran lain tetap berlaku. Setelah seluruh peminta menyetujui versi terakhir setiap luaran, sistem mengubah hasil menjadi **Lulus**, menyelesaikan pendaftaran track dan menerbitkan nilai tanpa finalisasi kedua.

## Kontrak API

Awalan seluruh rute adalah `/api/sidang/penilaian`. Gunakan autentikasi aplikasi. `:periode` merujuk `jadwal_proyek.id` dan `:slot` merujuk `sidang.slot_id` yang dikembalikan sebagai `id` sesi. Satu kelompok menggunakan satu slot.

| Metode dan rute | Pengguna dan isi |
| --- | --- |
| `GET /bobot/:periode` | Koordinator atau kaprodi sesuai cakupan. Mengembalikan `bobot` dan `terkunci` |
| `PATCH /bobot/:periode` | Akses yang sama, dengan `{"bobot":70}` |
| `GET /dosen` | Dosen yang ditugaskan. Menyertakan anggota dan luaran aktif dari periode sesi |
| `GET /rekap` | Koordinator atau kaprodi sesuai cakupan track. Termasuk nilai masing-masing penilai |
| `GET /mahasiswa` | Sesi mahasiswa sendiri, permintaan setelah keputusan dan `akhir` yang kosong sampai lulus |
| `POST /:slot/nilai` | Penilai. Kirim `versi`, daftar lengkap `nilai` serta `permintaan` yang dapat berupa `[]` |
| `POST /:slot/final` | Penguji utama. Kirim `versi`, `hasil` berupa `lulus`, `lulus_revisi` atau `tidak_lulus`, dan `catatan` |
| `POST /:slot/kirim` | Anggota sesi. Kirim `multipart/form-data` berisi `versi`, `luaran` (ID) dan `file` atau `isi` |
| `POST /:slot/review` | Peminta. Kirim `versi`, `luaran` (ID), boolean `setuju` serta `catatan` yang wajib saat pengembalian |

Contoh formulir Proyek dari satu penilai untuk dua mahasiswa

```json
{
  "versi": 0,
  "nilai": [{"id": "A", "angka": 85}, {"id": "B", "angka": 80}],
  "permintaan": [{"id": "L", "catatan": "Tambahkan hasil pengujian pada laporan."}]
}
```

`versi` dimulai dari 0 dan bertambah pada setiap perubahan slot, termasuk tindakan dosen atau anggota lain. Sesudah menyimpan, ambil ulang sesi. Respons 409 dapat berarti versi usang, periode terkunci, waktu belum tiba atau tahap belum sesuai. Muat ulang dan periksa pesan sebelum mencoba kembali. Respons 400 menandakan data tidak valid dan 403 menandakan akses di luar kewenangan.

## Penerapan dan pengujian

Terapkan [migrasi 041](SKEMA_DAN_MIGRASI.md#migrasi-041-untuk-penilaian-sidang) sebelum mengaktifkan versi aplikasi ini. Pada finalisasi, status jadwal sidang menjadi `completed`, sedangkan pendaftaran track baru selesai saat hasilnya `lulus`.

- **Backend**. Dari Backend-Kavana, jalankan `node node_modules/vitest/vitest.mjs run tests/unit/penilaianSidang.test.js tests/api/penilaianSidang.test.js`. Untuk menyertakan tes API, siapkan MySQL 8 lokal khusus pengujian di 127.0.0.1. Tetapkan `KAVANA_SIDANG_TEST_PORT` dan, bila diperlukan, `KAVANA_SIDANG_TEST_PASSWORD` untuk akun root lokal melalui lingkungan proses. Tanpa port, tes API dilewati.
- Tes API membuat lalu menghapus basis data sementara bernama acak. Tes menggunakan skema minimal, migrasi 041, router dan perhitungan asli. Penyimpanan berkas dan notifikasi disimulasikan. Jangan arahkan pengujian ke basis data bersama.
- **Frontend**. Dari Frontend-Kavana, arahkan `FRONTEND_URL` ke server lokal. Jalankan `node node_modules/@playwright/test/cli.js test tests/ui/dosen-penguji-pages.spec.js tests/unit/menu-groups.spec.js --project=unit --project=e2e-desktop --project=e2e-mobile`. Tes antarmuka menyimulasikan respons API.
- **Sebelum rilis**. Periksa pemetaan jadwal lama, pengiriman berkas ke penyimpanan tujuan dan penerimaan notifikasi dengan akun QA. Uji pengembalian satu dari dua luaran dan pastikan nilai mahasiswa baru tampil setelah versi terakhir disetujui seluruh peminta.

Rujukan kode backend ada di `migrations/041_penilaian_sidang.sql`, `controllers/sidangController.js`, `services/sidangEligibilityService.js`, `routes/penilaianRoutes.js`, `services/penilaianSidang.js`, `middleware/upload.js` dan `utils/mimeLuaran.js`. Rujukan tampilan frontend ada di `src/components/shared/penilaian-sidang.jsx`, `src/lib/constants.js` dan `src/lib/menu-groups.js`.
