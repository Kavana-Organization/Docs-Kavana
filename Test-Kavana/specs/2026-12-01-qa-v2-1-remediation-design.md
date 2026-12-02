# Spesifikasi Desain Tindak Lanjut Laporan QA Kavana ISO/IEC/IEEE 29119-3 v2.1 (Opsi A)

**Tanggal:** 2026-12-01  
**Sumber Acuan:** `d:\Kavana\LAPORAN-QA-KAVANA-ISO-29119-3_v2.1.xlsx` (`QA-KAVANA-29119-3-002` revisi 2.1)  
**Cakupan Repositori:** `Backend-Kavana`, `Frontend-Kavana`, `Infra-Kavana`, `Test-Kavana`, dan workbook root `LAPORAN-QA-KAVANA-ISO-29119-3_v2.1.xlsx`

---

## 1. Intent & Why

Laporan QA Kavana versi 2.1 mencatat **162 kasus uji** (**83 Lulus, 10 Gagal, 69 Belum dieksekusi**) dan **22 insiden** (**11 Closed, 11 Open**: 2 Severity 1, 6 Severity 2, 3 Severity 3), serta masih berstatus *Draf menunggu persetujuan* karena kriteria penyelesaian pada Sheet `14-Penyelesaian` belum terpenuhi akibat insiden terbuka. Selain itu, generator Python di `Test-Kavana/docs/qa/` masih berada pada struktur versi 2.0 sehingga belum sinkron dengan perubahan struktural revisi 2.1 (rumus otomatis Dashboard, kolom bukti berkas, kolom stempel waktu, dan pemetaan peran).

Pekerjaan ini bertujuan menuntaskan **tepat dan hanya** temuan aktif yang dilaporkan pada `LAPORAN-QA-KAVANA-ISO-29119-3_v2.1.xlsx` (Opsi A) — tidak melebihi dan tidak mengurangi cakupan laporan.

---

## 2. Goals, Non-Goals, & Anti-Goals

### Goals
1. Menuntaskan seluruh **11 insiden berstatus `Open`** (`INC-010`, `INC-011`, `INC-012`, `INC-015`, `INC-016`, `INC-017`, `INC-018`, `INC-019`, `INC-020`, `INC-021`, `INC-022`) beserta **10 kasus uji berstatus `Gagal`** yang berkorespondensi langsung dengannya (`TCC-FS1-08`, `TCC-FS1-10`, `TCC-FS2-04`, `TCC-FS4-01`, `TCC-FS10-05`, `TCC-FS16-02`, `TCC-FS17-03`, `TCC-FS18-06`, `TCC-FS19-01`, `TCC-FS19-05`).
2. Menyelaraskan generator Python di `Test-Kavana/docs/qa/` (`qa_data.py`, `qa_data2.py`, `qa_data3.py`, `qa_build.py`) ke skema revisi 2.1 serta menambahkan pembangun berbasis `openpyxl` agar workbook tetap dapat diperbarui secara deterministik meskipun `gridcraft-cli.exe` tidak terpasang.
3. Memperbarui status insiden, hasil aktual kasus uji yang diuji ulang, dan ringkasan metrik pada workbook `Test-Kavana/docs/qa/LAPORAN-QA-KAVANA-ISO-29119-3.xlsx` serta `d:\Kavana\LAPORAN-QA-KAVANA-ISO-29119-3_v2.1.xlsx` sesuai bukti pengujian nyata.

### Non-Goals
1. **Tidak** membangun fitur baru yang tidak tercatat sebagai insiden (mis. `TCC-FS14-07` *Preferensi notifikasi pengguna — Belum ada di produk*).
2. **Tidak** mengeksekusi atau mengubah status **69 kasus `Belum dieksekusi`** yang menunggu ketersediaan data akademik nyata dari prodi (berkas/nilai sidang `FS7–FS9`, mahasiswa RPL `TD-12`, penyedia email lupa sandi `TCC-FS1-09`, dll.).
3. **Tidak** menyentuh atau memodifikasi basis data produksi `https://api.kavana.my.id`.

### Anti-Goals
1. Mengubah status kasus uji atau insiden pada workbook menjadi `Lulus` / `Closed` tanpa bukti pengujian otomatis atau verifikasi nyata (melanggar etika penguji Sheet `02-Kebijakan-Uji`).
2. Melanggar kontrak berkas beku `Frontend-Kavana/scripts/ui-guard.mjs` atau aturan pola terlarang `Frontend-Kavana/scripts/slop-check.mjs`.
3. Merusak tata letak visual halaman `/login` dan `/register` yang dijaga oleh snapshot Playwright.

---

## 3. Constraints

- **Frontend Guardrails (`npm run guard`):**
  - Berkas beku mutlak (`STRICTLY_FROZEN`): `src/lib/alert.js`, `src/lib/api.js`, `src/lib/auth-tracker.js`, `src/lib/realtime.js`, `src/lib/utils.js`, `src/lib/validation.js`, `src/lib/validators.js`, `src/store/auth-store.js`.
  - Blok `useEffect` dan ekspresi kondisi guard di `src/components/auth/auth-guard.jsx`, serta ekspor `MENU_CONFIG`, `ROLE_LABEL`, `ROLE_DASHBOARD_ROUTE` di `src/lib/constants.js` wajib identik byte-for-byte terhadap `main`.
  - Seluruh berkas `src/**/*.{js,jsx,css}` bebas dari literal `#hex`, `backdrop-blur`, `rounded-[`, `rounded-2xl`, `rounded-3xl`, `font-black`, `bg-gradient-to-`, `ctp-grid`, `ctp-noise`, `hover:-translate-y`, `shadow-[0_`, dan frase `Ringkasan Halaman`.
- **Backend Runtime & Test:** Node.js >= 24, Express 5.3, MySQL (`mysql2/promise`), Vitest + Supertest (`npm test`).
- **QA Workbook Tooling:** `gridcraft-cli.exe` tidak tersedia di mesin lokal, sehingga pembaruan `.xlsx` wajib bekerja murni dengan Python + `openpyxl` sambil tetap menghasilkan `build.jsonl` yang kompatibel dengan GridCraft.

---

## 4. Approaches Considered

1. **Pendekatan 1 (Dipilih — Opsi A): Remediasi Terfokus per Insiden Terbuka + Sinkronisasi Generator QA Dual-Engine (`openpyxl` + `build.jsonl`).**
   - Setiap insiden `Open` diperbaiki tepat pada akar penyebabnya dengan unit/API/UI test yang mengunci perilaku baru, lalu generator `Test-Kavana/docs/qa` diselaraskan ke struktur v2.1 dan memperbarui sel data workbook tanpa merusak rumus, chart, maupun format cetak A4.
   - *Trade-off:* 69 kasus `Belum dieksekusi` tetap berstatus `Belum dieksekusi` sesuai ketersediaan data uji pada Sheet 09, namun 100% patuh pada instruksi *"sesuai scope hasil laporan saja, tidak melebihi dan mengurangi"*.
2. **Pendekatan 2 (Ditolak — Opsi B): Remediasi + Seed Sintetis Penuh untuk 69 Kasus `Belum dieksekusi`.**
   - Melebihi scope tindak lanjut insiden yang dilaporkan dan mencampurkan data sintetis pada kasus yang di Sheet 09/14 dinyatakan menunggu data akademik prodi.
3. **Pendekatan 3 (Ditolak — Opsi C): Hanya Pembaruan Dokumen tanpa Perbaikan Kode.**
   - Membiarkan 11 insiden terbuka tetap rusak di kode aplikasi.

---

## 5. Keputusan Desain Teknis per Insiden

| Insiden | Kasus Uji | Akar Masalah di Kode Saat Ini | Desain Perbaikan |
| :--- | :--- | :--- | :--- |
| **INC-015** | `TCC-FS1-10` | `authController.changePassword` (`controllers/authController.js:427`) & `ProfilePage.handleChangePw` (`profile/page.jsx:185`) hanya memeriksa panjang `< 6`. | Gunakan `validateStrongPassword(new_password)` (`utils/passwordPolicy.js`: minimal 8 karakter, huruf besar, angka) di backend dan `checkPassword(newPw)` (`src/lib/credentials.js`) di halaman profil. |
| **INC-019** | `TCC-FS18-06` | `index.js:164-188` mendaftarkan `authLimiter` lewat *async IIFE* tanpa `await`, sehingga tereksekusi **setelah** `app.use('/api/auth', authRoutes)` dan tidak pernah mencegat `/api/auth/login`; belum ada pembatasan per akun. | Pasang wrapper middleware sinkron *lazy-init* sebelum rute `/api/*` didaftarkan, dan tambahkan pembatasan percobaan gagal per pasangan `(ip, identifier)` serta per `identifier` ternormalisasi pada `/api/auth/login` (HTTP `429 RATE_LIMITED`). |
| **INC-011** | `TCC-FS2-04` | `middleware/role.js:17` meloloskan `admin` ke seluruh rute non-`developer` (`/api/dosen/*`, `/api/koordinator/*`, `/api/mahasiswa/*`, `/api/penguji/*`); `policyRole.js:18` mewariskan semua peran akademik ke `admin`. | Hapus jalan pintas `admin` di `role.js` dan ubah `ROLE_HIERARCHY.admin = ['admin']` di `policyRole.js`. Untuk endpoint baca rekap tingkat prodi pada `kaprodiRoutes.js` (`GET /stats`, `/activities`, `/mahasiswa`, `/dosen`, `/koordinator`, `/penguji`), cantumkan `'admin'` secara eksplisit pada `requireRole('kaprodi', 'admin')`, sementara `GET /api/kaprodi/profile` dan seluruh rute `/api/dosen/*`, `/api/koordinator/*`, `/api/penguji/*`, `/api/mahasiswa/*`, `/api/developer/*` menolak `admin` dengan `403`. |
| **INC-010** | `TCC-FS19-01` | `config/db.js` tidak menyetel `port`, `connectTimeout`, maupun TCP `keepAlive`; kegagalan koneksi DB jatuh menjadi `500` generik lambat. | Konfigurasi `port: env.DB_PORT`, `connectTimeout: 5000`, `enableKeepAlive: true`, `keepAliveInitialDelay: 10000`, `maxIdle: 10`, `idleTimeout: 60000` di `config/db.js`; petakan kode galat koneksi DB (`ECONNREFUSED`, `ETIMEDOUT`, `PROTOCOL_CONNECTION_LOST`, `EHOSTUNREACH`, `ENOTFOUND`, `ER_CON_COUNT_ERROR`) ke HTTP `503` `DATABASE_UNAVAILABLE` di `errorResponse.js`; sertakan `database_latency_ms` pada `GET /health`. |
| **INC-016** | `TCC-FS4-01` | `docker-compose.test.yml` tidak menyetel `STORAGE_DRIVER=local` sehingga jatuh ke GCS dan gagal; `Dockerfile` belum menyiapkan `/app/uploads` milik `kavana:nodejs`; `parseMultipart` tidak membatasi ukuran 10 MB; `reportRoutes.js` tidak menyimpan `fileUrl` hasil unggah ke `laporan_sidang`; `driveLink.js` menolak URL `/uploads/...` hasil penyimpanan lokal. | Siapkan `/app/uploads` di `Dockerfile`, set `STORAGE_DRIVER=local`, `UPLOAD_DIR=/app/uploads`, `PUBLIC_BASE_URL=http://localhost:3200`, dan volume `uploads-test` di `docker-compose.test.yml` + `.env.test.example`; batasi 10 MB & validasi header `%PDF-` di `upload.js` + rute unggah; simpan `fileUrl` ke enrollment aktif & `mahasiswa` di `proposalRoutes.js` serta ke `laporan_sidang` di `reportRoutes.js`; izinkan URL penyimpanan internal (`/uploads/...` pada mode lokal & bucket GCS terkonfigurasi) di `driveLink.js`. |
| **INC-017 & INC-022** | `TCC-FS10-05`, `TCC-FS10-04` | `jadwalController.js` dan `kelola-periode/page.jsx` mengabaikan kolom `repeat_access_scope`; placeholder form jadwal menulis `"Contoh: Proyek 1 Angkatan 24"` padahal tabel berbasis `semester` & `jalur_scope`. | Tambahkan validasi dan CRUD `repeat_access_scope` (`none`, `same_jalur_only`, `cross_jalur_allowed`, default `same_jalur_only`) di `jadwalController.js`; tambahkan field pilih & tampilan tabel `Akses Mengulang` di `kelola-periode/page.jsx`; ganti contoh penamaan menjadi `"Contoh: Proyek 1 Semester Ganjil 2026/2027"`. |
| **INC-018** | `TCC-FS16-02` | Tidak ada guard peran pada `/dashboard/developer/*` sehingga `/dashboard/developer/ui-kit` dapat dibuka oleh mahasiswa/dosen yang sudah login. | Buat `Frontend-Kavana/src/app/dashboard/developer/layout.jsx` yang membungkus `children` dengan `<AuthGuard allowedRoles={['developer']}>` tanpa menyentuh `auth-guard.jsx` atau menduplikasi `DashboardLayout`. |
| **INC-021** | `TCC-FS1-08` | `getAngkatanOptions()` di `register/page.jsx:149` hanya menghasilkan 4 tahun (`newestAngkatan - 3`). | Perluas `getAngkatanOptions()` menjadi 8 tahun (`newestAngkatan` s.d. `newestAngkatan - 7`) dan tambahkan validasi tahun angkatan masuk akal di `authController.registerMahasiswa` serta `otpController.requestRegisterOTP`. |
| **INC-012** | `TCC-FS17-03` | `login/page.jsx` mengimpor `zod`, `@hookform/resolvers/zod`, `react-hook-form`, dan `framer-motion`; `kaprodi/page.jsx` mengimpor `recharts` secara statis pada bundel awal. | Lepas `zod`, `react-hook-form`, dan `framer-motion` dari `login/page.jsx` (gunakan state ringan + `validateEmail`/`validateNPM` dan animasi CSS hemat ukuran dengan struktur DOM identik); pindahkan grafik `recharts` di `kaprodi/page.jsx` ke komponen `next/dynamic(..., { ssr: false })`; aktifkan `experimental.optimizePackageImports` di `next.config.mjs`. |
| **INC-020** | `TCC-FS19-05` | Belum ada skrip cadangan basis data terjadwal maupun prosedur uji restore terotomatisasi di `Infra-Kavana`. | Buat `Infra-Kavana/scripts/db-backup.sh` (dump harian `.sql.gz` + checksum SHA-256 + retensi) dan `Infra-Kavana/scripts/db-restore-verify.sh` (restore ke DB verifikasi terisolasi + cek jumlah tabel & baris kunci), tambahkan service cron `db-backup` (profil `backup`) di `docker-compose.backend.yml` serta target `db-backup` & `db-restore-test` di `Makefile`. |
| **Sinkronisasi QA** | Sheet 00, 07, 11–15, 17 | `Test-Kavana/docs/qa` masih versi 2.0 dan memerlukan `gridcraft-cli.exe`. | Perbarui `qa_data*.py` dan `qa_build.py` ke skema v2.1 (rumus otomatis Dashboard, kolom bukti & waktu) dengan sinkronisasi `openpyxl` langsung ke workbook sehingga metrik dan status temuan yang selesai teruji tercatat akurat (dan kendala operasional produksi yang masih bergantung penyedia eksternal dicatat jujur sesuai bukti). |
