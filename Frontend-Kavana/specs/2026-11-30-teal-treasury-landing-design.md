# Kavana Editorial Landing & Auth Design Specification

**Tanggal Pembaruan:** 30 November 2026  
**Referensi Arsitektur:** Adaptasi Domain Akademik D4TI ULBI dari *Teal Treasury Editorial System* + *Hyperiux Vault GSAP Timeline*  
**Cakupan Kode:**
- Landing Publik: `Frontend-Kavana/src/components/landing/*`, `Frontend-Kavana/src/components/ui/timeline.jsx`, `Frontend-Kavana/src/app/page.jsx`
- Autentikasi Terpadu: `Frontend-Kavana/src/components/auth/auth-editorial-shell.jsx`, `Frontend-Kavana/src/app/login/page.jsx`, `Frontend-Kavana/src/app/register/page.jsx`, `Frontend-Kavana/src/app/forgot-password/page.jsx`

---

## 1. Intent & Why

Menyatukan wajah publik Kavana (`/`) dan gerbang autentikasi (`/login`, `/register`, `/forgot-password`) dalam satu bahasa desain editorial akademik yang utuh: **Cool Slate, Paper White, ULBI Deep Navy, Sky-Sapphire, dan Academic Emerald** (**0% warna kuning/emas/krem hangat** dan **0% ungu/violet**). Seluruh elemen interaktif, tipografi, serta animasi GSAP dirancang dengan disiplin **mobile-first** dan mematuhi 100% kontrak `npm run guard` (`ui-guard.mjs` + `slop-check.mjs`) serta pengujian E2E & aksesibilitas WCAG AA.

---

## 2. Sistem Palet Warna Publik & Autentikasi (`KAVANA_TTL_PALETTE`)

Seluruh warna didefinisikan menggunakan notasi `hsl(...)` (tanpa literal `#hex` di dalam `src/` sesuai aturan `ENF-1` pada `scripts/slop-check.mjs`) dan bebas dari spektrum kuning/emas (`20°–60°`):

| Token CSS | Nilai (`hsl`) | Peran Visual |
| :--- | :--- | :--- |
| `--ttl-page` | `hsl(210 33% 98%)` | Kanvas halaman utama (*Cool Slate White*) |
| `--ttl-paper` | `hsl(0 0% 100%)` | Permukaan kartu terangkat, form autentikasi, navbar, & panel interaktif |
| `--ttl-ink` | `hsl(215 32% 12%)` | Tinta teks utama & judul (`> 15:1` kontras terhadap `--ttl-paper`) |
| `--ttl-muted` | `hsl(215 16% 38%)` | Teks sekunder, keterangan tahap, label metadata (`>= 4.5:1` WCAG AA) |
| `--ttl-rule` | `hsl(214 24% 88%)` | Garis pemisah struktural `1px`, tepi kartu, dan garis waktu dasar |
| `--ttl-deep` | `hsl(215 38% 14%)` | Permukaan blok kontras gelap (*ULBI Deep Navy* pada `#luaran`, Dial, Kartu Resource, & Panel Showcase Auth) |
| `--ttl-deep-ink` | `hsl(210 40% 98%)` | Teks utama di atas permukaan `--ttl-deep` |
| `--ttl-deep-muted` | `hsl(214 22% 75%)` | Teks sekunder di atas permukaan `--ttl-deep` |
| `--ttl-accent` | `hsl(213 45% 22%)` | Aksi primer dominan (tombol utama pill `Daftar Akun`, `Masuk`, tab aktif) |
| `--ttl-accent-ink` | `hsl(0 0% 100%)` | Teks kontras tinggi pada tombol utama |
| `--ttl-gold` *(alias historis)* | `hsl(213 65% 36%)` | Sorotan kata kunci editorial (*Sky-Sapphire*), garis progres, & indikator tahap aktif |
| `--ttl-gold-bright` *(alias)* | `hsl(204 82% 72%)` | Sorotan *Sky-Sapphire* terang di atas permukaan gelap `--ttl-deep` |
| `--ttl-lilac` *(alias historis)* | `hsl(212 36% 93%)` | Permukaan pill sekunder, tombol sekunder `Masuk Sistem`, & chip tahapan |
| `--ttl-lilac-ink` | `hsl(215 35% 16%)` | Teks pada permukaan `--ttl-lilac` |
| `--ttl-good` | `hsl(158 52% 30%)` | Status tervalidasi (`ACC`, tanda tangan QR aktif, syarat terpenuhi) |

> **Catatan Dukungan Tema Gelap pada Halaman Auth:** Pada `/login`, `/register`, dan `/forgot-password`, `AuthEditorialShell` menyediakan pasangan variabel permukaan yang otomatis beradaptasi saat kelas `.dark` aktif sehingga kontras teks dan input tetap lulus audit `@axe-core/playwright` baik pada tema terang maupun gelap.

---

## 3. Arsitektur 10 Seksi Landing Page (`/`) — Mobile-First

1. **Sticky Editorial Navbar (`.ttl-nav`):**
   - Tinggi `68px` di desktop dan `60px` di mobile (`<= 900px`), permukaan solid `color-mix(in srgb, var(--ttl-page) 94%, var(--ttl-paper))` dengan garis progres baca `.ttl-progress` (`2px` Sky-Sapphire) di tepi bawah.
   - Menampilkan logo resmi `/D4TI.png` + `Kavana` (`Sistem Bimbingan Online` tetap satu baris tanpa terpotong), menu lipat *Eksplorasi* di desktop, tombol pill satu baris `Masuk Sistem` (`.ttl-nav-login`), CTA `Daftar Akun`, dan menu sheet mobile dengan grid aksi 2 kolom.
2. **Hero & 3D Interactive Bezel Dashboard (`.ttl-hero`, `TtlHeroDashboard`):**
   - Badge status `Portal Akademik D4 Teknik Informatika ULBI`, judul utama `Public Sans` dengan *line-mask word reveal* dan sorotan Sky-Sapphire (`*Proposal, bimbingan,* sidang, dan revisi D4 Teknik Informatika dalam satu alur.`), serta 2 CTA utama (`Daftar Akun` -> `/register`, `Masuk Sistem` -> `/login`) yang sejajar 2 kolom di mobile di atas *fold*.
   - **Interactive Academic Bezel (`data-testid="ttl-hero-dashboard"`):** Menyediakan 3 tampilan interaktif tanpa backend call: `Ringkasan` (progres `7 / 8 Sesi ACC`, sparkline `1B/3B/1S`, kartu tahapan, aktivitas terbaru, dan screenshot asli `/landing/mahasiswa.png`), `Simulasi Logbook` (simulasi perpindahan sesi yang memperbarui metrik dan kartu alur secara *real-time*), serta `Riwayat Aktivitas` (buku besar berfilter `Semua`, `Disetujui (ACC)`, `Menunggu`). Pada layar sentuh `< 900px`, kemiringan perspektif 3D `rotateX` dinonaktifkan agar *hit-testing* sentuh presisi 1:1.
3. **Pernyataan Tata Kelola & Statistik Kurikulum (`.ttl-benefits`):**
   - Teks editorial yang terisi kata demi kata (*word-by-word ink-in* `.ttl-bword`) saat digulir, diikuti 3 ubin fakta kurikulum nyata: **`8 Sesi`** (syarat minimal bimbingan sidang), **`8 Tahap`** (registrasi s.d. revisi), dan **`5 Jalur`** (Proyek 1–3 & Internship 1–2).
4. **Alur Akademik 8 Tahap & Simulator Kelayakan Sidang (`#alur`, `Timeline` + `TtlPipelineCoverageSection`):**
   - **Horizontal Scroll-Pinned 2-Row Timeline (`src/components/ui/timeline.jsx`):** Menggunakan GSAP `ScrollTrigger` + `SplitText` dengan kartu pengantar visual (`/landing/mahasiswa.png`), garis progres tengah `.journey-line`, baris atas (`Tahap 01 Registrasi`, `Tahap 03 Proposal`, `Tahap 05 Bimbingan 8 sesi`, `Tahap 07 Sidang`), dan baris bawah (`Tahap 02 Track`, `Tahap 04 Validasi`, `Tahap 06 Laporan`, `Tahap 08 Revisi`).
   - **Disiplin Anti-Clipping Mobile & Desktop:** Viewport sticky terkunci tepat di bawah navbar (`top-[68px] h-[calc(100svh-68px)]` di desktop, `max-md:top-[60px] max-md:h-[calc(100svh-60px)]` di mobile), menggunakan kontainer `w-max shrink-0` serta lebar kolom pengantar identik pada baris atas dan bawah sehingga kartu tidak pernah saling bertumpuk di desktop dan tidak terpotong di tepi layar mobile.
   - **Simulator Pemenuhan Syarat Logbook (`data-testid="ttl-eligibility-simulator"`):** Slider interaktif `1–16` sesi bimbingan dengan matriks `160` titik progres dan kalkulasi kesiapan maju sidang.
5. **Peran Pengguna & Sticky 3-Scene Stage (`#peran`, `TtlRoleStageSection`):**
   - Panggung interaktif 3 adegan (*Persiapan Akademik*, *Approval & Paraf QR Mobile*, *Rekap Monitoring Prodi*) yang tampil *sticky* di desktop dan *inline* proporsional (`height: auto; min-height: 360px`) di mobile.
   - Dilengkapi Radix `Tabs` (`Mahasiswa`, `Dosen`, `Pengelola Prodi` dengan `grid-cols-3` penuh di mobile) yang menampilkan tangkapan layar asli (`/landing/mahasiswa.png`, `/landing/dosen.png`, `/landing/koordinator.png`) dan 4 kapabilitas operasional per peran.
6. **Standar Kurikulum & Luaran (`#luaran`, `TtlTrackStandardsSection`):**
   - Blok *ULBI Deep Navy* (`--ttl-deep`) yang memuat penegasan **`8 Sesi` syarat utama bimbingan**, daftar artefak wajib Proyek 1–3 & Internship 1–2, akordion verifikasi QR kriptografis, serta stepper perbandingan beban administrasi (`data-testid="ttl-cohort-stepper"`).
7. **FAQ Sistem (`#faq`, `TtlFaqSection`):**
   - Akordion tanya-jawab utama dengan transisi tinggi baris halus dan tautan ke `/faq-sistem` serta email resmi prodi.
8. **Pointer-Lit CTA Card (`#mulai`, `TtlCtaSection`):**
   - Kartu ajakan bertindak dengan pendaran halus mengikuti kursor (nonaktif saat `prefers-reduced-motion: reduce`) dan 3 tombol aksi (`Daftar Akun Mahasiswa`, `Masuk Sistem`, `Baca Panduan Pengguna`) yang tersusun penuh ke bawah pada mobile.
9. **Sinkronisasi Kalender Periode & Rotating Dial (`TtlOperatingDialSection`):**
   - Kartu *ULBI Deep Navy* dengan ilustrasi SVG Dial `72-tick` yang berputar mengikuti posisi scroll untuk menggambarkan sinkronisasi kalender periode & kuota pembimbing.
10. **Referensi Luaran (`#resources`) & Footer Resmi (`footer#kontak`):**
    - 4 kartu referensi ke `/luaran-proyek-1..3` dan `/panduan-pengguna`, diikuti footer berisi `CAMPUS_CONTACT`, 7 tautan halaman publik, dan *giant rising wordmark* **`KAVANA`** (`data-testid="ttl-footer-wordmark"`).

---

## 4. Penyelarasan Halaman Autentikasi (`/login`, `/register`, `/forgot-password`)

Agar perpindahan pengguna dari Landing Page ke autentikasi terasa satu sistem produk yang sama (tanpa mengubah satu baris pun kode backend atau kontrak API):

1. **Shared `AuthEditorialShell` (`src/components/auth/auth-editorial-shell.jsx`):**
   - **Top Bar Ringan:** Menampilkan logo `/D4TI.png` + `Kavana — Sistem Bimbingan Online` di kiri dan tombol pill `Kembali ke Beranda` (atau `Kembali ke Login` pada `/forgot-password`) dengan target sentuh `>= 44px`.
   - **Panel Kiri *ULBI Deep Navy* (Desktop `lg:`):** Menggunakan permukaan `--ttl-deep` (`hsl(215 38% 14%)`) yang selaras dengan blok `#luaran` dan Dial di Landing Page, menampilkan badge `Portal Akademik D4TI ULBI`, ringkasan alur akademik nyata (8 tahap kurikulum & syarat minimal 8 sesi logbook berparaf QR), serta informasi kontak layanan kampus — menggantikan ikon dekoratif `<Sparkles />` dan penyebutan nama lama `"Kavanahub"`.
   - **Kartu Form Editorial:** Permukaan kertas putih bersih (`hsl(0 0% 100%)` di mode terang, permukaan slate gelap kontras tinggi di mode `.dark`), radius `12px` (`rounded-xl`), border `1px` tajam, input `44px` (`h-11 rounded-lg`), dan tombol submit utama berbentuk **pill (`rounded-full`)** berwarna *ULBI Deep Navy* (`hsl(213 45% 22%)`) persis seperti CTA utama di Landing Page.
2. **Pelestarian Penuh Kontrak Fungsional & Aksesibilitas:**
   - **Login (`/login`):** Mempertahankan validasi Zod Email/NPM, urutan fokus keyboard (`login-email` -> `Lupa password?` -> `login-password` -> toggle visibilitas -> `login-submit`), indikator `developer-device-section`, dan widget Cloudflare Turnstile beserta fallback `turnstile-fallback` (`aria-live="polite"`).
   - **Registrasi (`/register`):** Mempertahankan 3 tahap (`form` -> `otp` 6 digit `one-time-code` -> `success`), pilihan Angkatan & Jalur (`Regular` / `RPL`), indikator kekuatan password, dan tautan persetujuan `/syarat-layanan` serta `/kebijakan-privasi`.
   - **Lupa Password (`/forgot-password`):** Mempertahankan alur 4 langkah (`Email` -> `OTP` -> `Password Baru` -> `Selesai`) dengan `StepIndicator` yang diselaraskan ke palet Sky-Sapphire & Emerald serta penghapusan spinner `<Sparkles />` dan teks lama `"KavanaHub"`.
