# Kavana Demo untuk pameran

Frontend demo memakai proyek Vercel tersendiri dari repo Frontend-Kavana. API demo memakai image Backend-Kavana dan stack Compose `kavana-demo`. MySQL demo hanya ada di jaringan internal Docker dan tidak dipublikasikan ke host. Host API lokal memakai port 3150. Domain target adalah `demo.kavana.my.id` dan `api-demo.kavana.my.id`.

## Audit dan urutan implementasi

1. Audit rute frontend, middleware RBAC, sesi bearer dan Better Auth, integrasi eksternal, serta Compose dan migrasi SQL. Gunakan middleware dan controller akademik yang sama untuk demo.
2. Siapkan MySQL demo dan impor DDL saja dari snapshot QA di Infra. Terapkan migrasi yang belum tercakup snapshot sampai 040. Seeder membuat identitas fiktif, akun dosen dan mahasiswa, periode, enrollment, bimbingan, luaran, sidang, dan jejak aktivitas baru saat sesi dimulai.
3. Hubungkan pemilihan role ke API demo dan jalankan uji lintas role, dua sesi terpisah, serta build frontend biasa dan demo.
4. Setelah hasil verifikasi lokal ditinjau, siapkan proyek Vercel, DNS dan rute tunnel demo. Lakukan uji akhir melalui QR dari jaringan pameran.

## Konfigurasi

Salin `.env.demo.example` di Infra-Kavana ke `.env.demo`. Buat lima nilai acak independen dari pengelola secret. Simpan file lokal dengan akses terbatas.

| Konfigurasi | Penggunaan |
| --- | --- |
| `DEMO_MYSQL_ROOT_PASSWORD`, `DEMO_DB_PASSWORD` | Akun MySQL demo. Root dipakai saat inisialisasi container. |
| `DEMO_JWT_SECRET`, `DEMO_BETTER_AUTH_SECRET` | Rahasia terpisah dengan minimal 32 karakter per nilai. Login demo menerbitkan bearer melalui utilitas JWT Kavana. |
| `DEMO_OPERATOR_TOKEN` | Token acak minimal 32 karakter untuk menguras dan membersihkan sesi demo. |
| `DEMO_API_URL`, `DEMO_FRONTEND_URL` | URL API dan origin CORS demo. Untuk uji lokal gunakan `http://localhost:3150` dan `http://localhost:3180`. |
| `DEMO_API_PORT`, `DEMO_BACKEND_IMAGE` | Port bind loopback dan tag image backend demo. |
| `DEMO_LOGIN_ENABLED`, `DEMO_MAX_WORKSPACES`, `DEMO_SESSION_MINUTES` | Sakelar login, jumlah sesi pengunjung, dan masa berlaku sesi. Default delapan sesi dengan durasi 40 menit. |
| `DEMO_LOGIN_RATE_LIMIT_MAX` | Kuota permintaan login per menit per IP. Default 30. |
| `DEMO_DB_CPUS`, `DEMO_DB_MEMORY`, `DEMO_BACKEND_CPUS`, `DEMO_BACKEND_MEMORY` | Batas sumber daya container. Default gabungan 2,5 CPU dan 1,5 GiB RAM. |
| `NEXT_PUBLIC_DEMO_MODE=true`, `NEXT_PUBLIC_API_BASE_URL` | Khusus proyek Vercel demo atau shell frontend lokal. Isi base URL dengan API demo yang cocok. |

Compose menetapkan `APP_ENV=demo`, database template `kavana_demo_template`, storage lokal, dan mematikan email, QStash, backup terjadwal, dan Swagger. Redis memakai fallback memori proses demo. Better Auth berbasis cookie, login biasa, OTP, admin, developer, pekerjaan latar melalui API, dan dukungan eksternal dibatasi di demo. Unggahan maksimal 2 MB per berkas dan 30 MB per sesi. Gunakan dokumen contoh pada halaman demo untuk menghindari berkas pribadi.

## Start, migrasi, dan verifikasi lokal

Dari checkout Backend-Kavana, buat image dari revisi Demo yang akan dijalankan.

```powershell
docker build --target production -t kavana-backend:demo .
```

Kemudian jalankan dari Infra-Kavana.

```powershell
docker compose --env-file .env.demo -f docker-compose.demo.yml up -d --no-build --wait
docker compose --env-file .env.demo -f docker-compose.demo.yml ps
node scripts/demo-smoke.mjs
```

Bootstrap memakai volume kosong `kavana-demo_demo-db`, mengabaikan bagian `INSERT` dari dump QA, menjalankan migrasi yang tercantum di skrip init, lalu menulis marker versi. Health check MySQL menunggu marker tersebut. Login pertama tiap pengunjung mengkloning struktur, indeks, constraint, dan trigger, lalu mengisi data simulasi baru dalam transaksi. Pada uji awal, kolom, indeks, dan foreign key template cocok dengan metadata skema produksi. Jalankan satu replika backend demo karena lease dan event sesi disimpan di memori proses tersebut.

Dari frontend untuk uji lokal, jalankan berikut di PowerShell.

```powershell
$env:NEXT_PUBLIC_DEMO_MODE = 'true'
$env:NEXT_PUBLIC_API_BASE_URL = 'http://localhost:3150'
npm run dev -- --port 3180
```

## Skenario di stan

Mulai sebagai mahasiswa, pilih skenario, lalu buka menu yang sesuai. Gunakan **Ganti peran** pada banner agar role berikutnya melihat data pada ruang demo yang sama.

| Skenario | Langkah |
| --- | --- |
| Proposal | Pilih **Ajukan proposal** lalu kirim tautan dokumen simulasi. Sebagai koordinator, validasi proposal dan tugaskan pembimbing. |
| Bimbingan | Pilih **Catat logbook bimbingan**. Data dimulai dengan tujuh sesi disetujui dan satu menunggu. Sebagai pembimbing, setujui sesi terakhir dan cek progres delapan sesi. |
| Luaran dan jadwal | Pilih **Kirim laporan akhir**. Kirim luaran laporan, tinjau sebagai pembimbing, lalu jadwalkan sidang sebagai koordinator. |
| Hasil dan revisi | Sebagai penguji, catat hasil sidang untuk jadwal simulasi yang telah lewat. Sebagai mahasiswa, pilih **Kirim revisi sidang** untuk mencoba unggah revisi dari kasus yang sudah berstatus lulus dengan revisi. |
| Pemantauan | Masuk sebagai Kaprodi dan lihat rekap serta aktivitas akademik simulasi. |

Seeder mencakup lima track. Skenario interaktif utama berada di Proyek 3, sesuai lingkup akun koordinator demo. Penilaian menunjukkan pencatatan hasil sidang yang tersedia di aplikasi.

## Vercel dan Cloudflare

1. Impor Frontend-Kavana sebagai proyek tersendiri bernama `kavana-demo` di Vercel. Untuk uji rilis awal, pilih branch fitur demo sebagai branch production proyek demo. Setelah fitur masuk ke `main`, kedua proyek dapat memakai branch yang sama dengan konfigurasi lingkungan masing-masing. Isi kedua variabel `NEXT_PUBLIC_…` pada tabel, lalu tambahkan `demo.kavana.my.id` ke proyek demo. Terapkan record DNS yang Vercel tampilkan. [Vercel Git deployments](https://vercel.com/docs/git) · [Vercel domains](https://vercel.com/docs/domains/working-with-domains/assign-domain-to-a-git-branch)
2. Setelah perubahan pada tunnel bersama disetujui, hubungkan connector `kavana-tunnel` yang aktif ke jaringan `kavana-demo-ingress` dengan `docker network connect kavana-demo-ingress kavana-tunnel`. Tambahkan hanya published application `api-demo.kavana.my.id` pada tunnel yang sudah ada dengan service `http://kavana-demo-backend:3000`. Jika connector diganti, sambungkan connector baru ke jaringan demo lagi. [Cloudflare Tunnel published applications](https://developers.cloudflare.com/tunnel/get-started/#publish-an-application)
3. Verifikasi health API demo dan produksi, lalu buka QR dari ponsel memakai jaringan seluler. Coba dua browser terpisah agar dua pengunjung terverifikasi mempunyai ruang yang berbeda.

### Konfigurasi publik yang dipasang

| Endpoint | Konfigurasi |
| --- | --- |
| [demo.kavana.my.id](https://demo.kavana.my.id) | Proyek Vercel [`kavana-demo`](https://vercel.com/renzips-projects/kavana-demo), repo Frontend-Kavana, branch `feat/kavana-demo`. Cloudflare DNS-only CNAME `demo` menuju `ee0b0fab937ad7f0.vercel-dns-017.com` sesuai instruksi proyek. |
| [api-demo.kavana.my.id](https://api-demo.kavana.my.id/health) | CNAME proksi ke tunnel **Kavana Backend**, dengan service tujuan `http://kavana-demo-backend:3000`. Connector aktif terhubung ke `kavana-demo-ingress` di samping jaringan asalnya. |

Jika resolver masih menyimpan jawaban negatif setelah record dibuat, bandingkan dengan resolver publik sebelum mengubah DNS lagi. Permintaan preflight ke API harus mengembalikan `Access-Control-Allow-Origin: https://demo.kavana.my.id`.

## Reset, pembaruan, dan rollback

- **Akhiri sesi** atau logout menutup ruang pengunjung itu. Sesi kedaluwarsa otomatis sesuai timer. Cleanup berjalan setiap menit dan menunggu request yang sedang berjalan sebelum menghapus basis data dan direktori unggahan sesi.
- Pengelola bisa POST `/api/demo/cleanup` dengan bearer operator serta JSON `{"drain":true}` melalui API loopback. Respons memuat jumlah sesi aktif. Mode drain menahan sesi baru dan masih mengizinkan sesi yang ada berganti peran. Setelah `active: 0`, update image, reset volume demo jika perubahan skema memang memerlukannya, atau gunakan `{"drain":false}` untuk menerima sesi lagi.
- Untuk update simpan tag image demo per commit, ubah `DEMO_BACKEND_IMAGE`, dan jalankan `up -d --no-build --wait backend-demo` dengan file Compose demo. Untuk rollback pilih kembali tag demo sebelumnya dan pulihkan versi proyek Vercel demo. Bootstrap basis data demo hanya berjalan pada volume baru. Untuk rebuild skema, siapkan volume demo baru dalam jendela pemeliharaan setelah drain dan uji ulang smoke. Restart backend demo mengakhiri sesi yang tersisa dan menghapus workspace lama saat login berikutnya.

## Troubleshooting dan kesiapan pameran

- MySQL tidak healthy. Periksa log `kavana-demo-db` untuk kegagalan migrasi pada bootstrap. Jangan arahkan Compose ke basis data eksternal.
- API demo memberikan 503 saat login. Periksa mode drain dan kapasitas workspace. Uji beban menggunakan jaringan acara sebelum menaikkan kapasitas.
- Browser menolak CORS. Cocokkan origin proyek Vercel demo dengan `DEMO_FRONTEND_URL`, termasuk skema HTTPS.
- Tunnel memberi 502. Cek `kavana-demo-backend` sehat, connector aktif tersambung ke jaringan demo, dan origin rute demo menunjuk service yang benar.
- Siapkan host dengan sekurangnya sekitar 2 GiB RAM tersedia khusus demo dan 3 GiB ruang disk awal. Ukur bersama container produksi dan QA serta sediakan ruang tambahan untuk image dan file.

- [ ] Health kedua layanan dan dokumen PDF simulasi dapat dibuka.
- [ ] Lima role masuk dari QR pada desktop dan ponsel.
- [ ] Alur proposal, pembimbing, bimbingan, laporan, sidang dan revisi berjalan pada skema demo.
- [ ] Dua sesi paralel terisolasi dan reset satu sesi tidak menutup sesi lain.
- [ ] Pengujian menolak role admin/developer dan endpoint demo pada API produksi.
- [ ] Hard limit resource, TTL, dan kapasitas sesuai hasil latihan pameran.
