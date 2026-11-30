# Kavana Teal Treasury Landing Page — Design Specification

**Tanggal:** 30 November 2026  
**Referensi Mockup:** `d:\Kavana\teal-treasury-landing\components\teal-treasury-landing\teal-treasury-landing.tsx`  
**Target Aplikasi:** `d:\Kavana\Frontend-Kavana\src\components\landing\*` & `src\app\page.jsx`

---

## 1. Intent & Why

Mengimplementasikan mockup **Teal Treasury Landing** (21st.dev) secara penuh ke landing page publik Kavana (`/`), dengan mempertahankan seluruh estetika editorial (*cream paper, deep-teal ink, olive-gold accent, soft secondary*), animasi GSAP `ScrollTrigger`, dan interaksi mikro dari mockup asli, namun mengadaptasi 100% domain, data simulasi, dan terminologinya ke **Sistem Bimbingan Online D4 Teknik Informatika ULBI (Kavana)** tanpa melanggar guardrail `npm run guard` maupun kontrak pengujian Playwright yang sudah ada.

---

## 2. Goals, Non-Goals, & Anti-Goals

### Goals
- Mengadopsi arsitektur 10-seksi `teal-treasury-landing` beserta seluruh animasi GSAP `ScrollTrigger` (scroll progress hairline, line-mask hero words, 3D perspective device bezel tilt, floating flow cards, word-by-word ink-in statement, sticky 3-scene stage, dot-matrix/slider simulator, deep-teal track comparison block, accordion FAQ, pointer-lit CTA card, rotating 72-tick SVG dial card, drawn-SVG resource cards, dan giant rising footer wordmark `KAVANA`).
- Mengadaptasi seluruh simulasi interaktif ke domain akademik Kavana:
  1. **Nav (`.ttl-nav`):** Logo `/D4TI.png` + `Kavana`, panel fold-out *Alur & Peran*, tautan navigasi (`#alur`, `#peran`, `#luaran`, `#faq`, `#kontak`), tombol `Masuk Sistem` (`/login`) dan `Daftar Akun` (`/register`), mobile sheet, serta *gold scroll-progress hairline*.
  2. **Hero + 3D Interactive Bezel Dashboard (`.ttl-hero`):**
     - Badge `Portal Akademik D4 Teknik Informatika ULBI`.
     - Headline dengan *line-mask reveal* & aksen emas (`*Proposal, bimbingan,* sidang, dan revisi D4 Teknik Informatika dalam satu alur.`).
     - Dua CTA utama: `Daftar Akun` (`/register`) dan `Masuk Sistem` (`/login`).
     - **Interactive Kavana Academic Bezel (`.ttl-device`):** Memiliki 3 tab interaktif:
       - `Ringkasan` (*Overview*): Kuota & progres bimbingan lintas 3 jalur (*Logbook Bimbingan 8 Sesi*, *Validasi Proposal & Laporan*, *Sidang & Revisi*), grafik sparkline aktivitas semester (`1B`, `3B`, `1S`), daftar aktivitas akademik terbaru, bar komposisi tahapan, serta pratinjau tangkapan layar asli `/landing/mahasiswa.png`.
       - `Simulasi Logbook` (*Move/Submit Session*): Form interaktif untuk mensimulasikan pengajuan sesi bimbingan dari tahap *Draft Mahasiswa* ke *Review Dosen Pembimbing* / *Siap Sidang* (mengubah angka progres, bar komposisi, riwayat aktivitas, dan kartu mengambang *Status Bimbingan* secara *real-time*).
       - `Riwayat Aktivitas` (*Activity Ledger*): Buku besar logbook & validasi yang dapat difilter (`Semua`, `Disetujui / ACC`, `Menunggu / Revisi`).
     - **Floating Flow Cards (`.ttl-floats`):** Dua kartu mengambang yang bergerak dengan kecepatan paralaks berbeda (*Pengajuan Logbook Bimbingan* dan *Validasi Jadwal Sidang*).
  3. **Benefits & Statistik Kurikulum (`.ttl-benefits`):**
     - Paragraf pernyataan akademik yang terisi kata demi kata (*word-by-word ink-in* `.ttl-bword`) saat di-scroll.
     - 3 kartu metrik kurikulum nyata dengan garis `.ttl-stat-rule`: `8 Sesi` (Syarat minimal bimbingan resmi sebelum sidang), `8 Tahap` (Alur akademik terukur dari registrasi hingga revisi), dan `5 Jalur` (Track Proyek 1–3 & Internship 1–2 D4TI ULBI).
  4. **Alur Akademik 8 Tahap + Simulator Kelayakan Sidang (`#alur`, `.ttl-cov`):**
     - Menampilkan ke-8 kartu tahapan akademik resmi (`Registrasi`, `Track`, `Proposal`, `Validasi`, `Bimbingan 8 sesi`, `Laporan`, `Sidang`, `Revisi`) lengkap dengan `Peran Pelaksana` masing-masing.
     - Dilengkapi **Simulator Progres Bimbingan & Kelayakan Sidang** (adaptasi dari `Coverage` slider & dot matrix): slider interaktif `1..12` sesi bimbingan yang menyalakan matriks indikator kelayakan, menghitung *Sesi Tervalidasi (ACC)*, *Persentase Syarat Sidang*, dan *Sesi TambahanPengayaan*.
  5. **Sticky 3-Scene Feature Stage & Peran Sivitas Akademika (`#peran`, `.ttl-feats`):**
     - Menggabungkan *Sticky Stage* 3-scene interaktif (`SceneSetup` -> *Persiapan Track & Proposal*, `ScenePhone` -> *Approval & QR Bimbingan Mobile*, `SceneReport` -> *Monitoring Kohort & Sidang*) dengan **Tab Peran Pengguna (`Mahasiswa`, `Dosen`, `Pengelola Prodi`)** yang menampilkan screenshot asli (`/landing/mahasiswa.png`, `/landing/dosen.png`, `/landing/koordinator.png`) beserta 4 kapabilitas spesifik per peran.
  6. **Deep-Teal Block — Standar Luaran Track Proyek & Internship (`#luaran`, `.ttl-price`):**
     - Adaptasi dari blok gelap `Pricing`: menampilkan **`8 Sesi` syarat utama bimbingan** + daftar artefak wajib kurikulum D4TI ULBI (dengan animasi centang SVG `.ttl-price-check`), akordion detail luaran tambahan, dan **Kalkulator Beban & Artefak Track** (stepper interaktif 1–8 kelompok/mahasiswa yang membandingkan pengelolaan manual terpisah vs terpusat di Kavana).
  7. **FAQ Sistem (`#faq`, `.ttl-faq`):**
     - Split layout dengan akordion `+` yang halus untuk pertanyaan akademik utama serta tombol/tautan langsung ke `/faq-sistem` (`Lihat Semua Pertanyaan di FAQ Sistem`) dan email kontak `CAMPUS_CONTACT.email`.
  8. **Pointer-Lit CTA Card (`#get-started`, `.ttl-cta-sec`):**
     - Kartu CTA dengan *pointer-tracking glows* yang mengarahkan mahasiswa/dosen untuk memulai di `/register` atau `/login`, serta fitur *quick NPM/Email check* interaktif yang langsung mengarahkan ke halaman registrasi/login.
  9. **Kartu Kalender & Periode Akademik dengan Rotating Dial (`.ttl-op-sec`):**
     - Kartu *deep-teal* dengan **SVG Dial 72-tick** yang berputar mengikuti scroll halaman, menjelaskan sinkronisasi periode akademik, kuota pembimbing, dan jadwal sidang oleh Koordinator & Kaprodi.
  10. **Informasi & Luaran Proyek (`#resources`, `.ttl-res`) + Footer (`footer#kontak`, `.ttl-foot`):**
      - 4 kartu *Resources* dengan ilustrasi SVG/CSS (`dashboard`, `report`, `line`, `multi`) yang menaut langsung ke `/luaran-proyek-1`, `/luaran-proyek-2`, `/luaran-proyek-3`, dan `/panduan-pengguna`.
      - Footer lengkap dengan informasi `CAMPUS_CONTACT` (Jl. Sariasih No.54, `support@kavana.my.id`, `+62 851 7993 5117`, jam layanan), seluruh tautan akses portal & 7 halaman publik, serta **Giant Rising Wordmark `KAVANA`** yang muncul huruf demi huruf saat scroll mencapai bawah halaman.

### Non-Goals
- Tidak mengubah halaman dashboard internal (`/dashboard/*`), halaman autentikasi (`/login`, `/register`, `/forgot-password`), atau modul API/store yang dibekukan oleh `scripts/ui-guard.mjs`.

### Anti-Goals
- Tidak boleh menyisakan teks bahasa Inggris bertema *fintech/venture banking* (`Vaultline`, `FDIC coverage`, `Money market fund`, `$5k annual fee`, `Wire transfer`) di UI Kavana.
- Tidak boleh memicu pelanggaran `npm run guard` (`scripts/ui-guard.mjs` & `scripts/slop-check.mjs`).

---

## 3. Constraints & Guardrail Compliance

1. **Zero Raw `#hex` in `src/` (`ENF-1` / `scripts/slop-check.mjs`):**
   - `scripts/slop-check.mjs` memindai seluruh file `.js/.jsx/.css` di dalam `src/` dengan regex `/#[0-9a-fA-F]{3,8}\b/g`.
   - Oleh karena itu, seluruh warna palet `teal-treasury-landing` (`PALETTES.teal`) dan aturan CSS `.ttl-*` wajib ditulis menggunakan notasi `rgb(...)` / `hsl(...)` (misal `#f5f4ee` -> `rgb(245 244 238)`, `#10292d` -> `rgb(16 41 45)`, `#0c2f35` -> `rgb(12 47 53)`, `#8c7b33` -> `rgb(140 123 51)`), dan tautan anchor `#top` / `#alur` yang hanya berupa `#` + huruf non-hex (`#alur`, `#peran`, `#kontak`, `#luaran`, `#mulai`) aman, sedangkan `#faq` (`f-a-q`, huruf `q` bukan hex) dan `#top` (`t-o-p`, bukan hex) juga 100% aman dari regex `/#[0-9a-fA-F]{3,8}\b/g`! (Catatan: hindari anchor yang hanya terdiri dari huruf `a-f` dan angka `0-9` sepanjang 3–8 karakter).
2. **Playwright Contract Preservation (`tests/ui/landing.spec.js`, `accessibility.spec.js`, `responsive.spec.js`, `shell-topbar.spec.js`):**
   - Headline `h1` tetap memuat teks `/proposal, bimbingan, sidang, dan revisi d4 teknik informatika dalam satu alur/i`.
   - CTA link `Daftar Akun` (`href="/register"`) dan `Masuk Sistem` (`href="/login"`) tetap tersedia.
   - Gambar hero `img[src*="mahasiswa.png"]` tetap tampil dan terlihat di dalam stage hero.
   - Seksi `#alur` menampilkan 8 `h3` tahapan (`Registrasi`, `Track`, `Proposal`, `Validasi`, `Bimbingan 8 sesi`, `Laporan`, `Sidang`, `Revisi`) dan teks peran pelaksananya.
   - Seksi `#peran` memiliki `role="tab"` (`Mahasiswa`, `Dosen`, `Pengelola Prodi`) dan `role="tabpanel"` yang merender `img[src*="mahasiswa.png"]`, `img[src*="dosen.png"]`, `img[src*="koordinator.png"]`, serta tepat 4 elemen `<li>` kapabilitas per tab.
   - Seksi `#faq` memiliki tautan ke `/faq-sistem` dengan nama `/faq sistem/i`.
   - Elemen `footer#kontak` memuat detail `CAMPUS_CONTACT` dan ke-7 tautan resource publik (`/panduan-pengguna`, `/faq-sistem`, `/kebijakan-privasi`, `/syarat-layanan`, `/luaran-proyek-1`, `/luaran-proyek-2`, `/luaran-proyek-3`).
   - Zero horizontal overflow (`scrollWidth <= clientWidth + 1`) dari `320px` hingga `1920px`, dan 0 pelanggaran `axe-core` WCAG AA pada `/`.
