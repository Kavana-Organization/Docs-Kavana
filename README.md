# Docs-Kavana

## Panduan aktif

- [Menjalankan Kavana secara lokal](ONBOARDING_LOKAL.md)
- [Skema dan migrasi MySQL](Backend-Kavana/SKEMA_DAN_MIGRASI.md)
- [Penilaian dan revisi sidang per luaran](Backend-Kavana/PENILAIAN_SIDANG.md)
- [Autentikasi dan akses](Backend-Kavana/AUTH_DAN_AKSES.md)
- [Menjalankan QA Kavana](Test-Kavana/QA_WORKFLOW.md)
- [Deployment dan pemulihan](Infra-Kavana/DEPLOYMENT_DAN_PEMULIHAN.md)

[PRD di root workspace](../prd.md) adalah acuan bisnis. Manifest, konfigurasi, dan kode menjadi acuan perilaku yang berjalan.

## Referensi dan arsip

Rencana fitur di root, kompilasi dokumentasi, wireframe, audit, dan laporan QA merekam keadaan pada saat penyusunan. Gunakan panduan aktif di atas untuk perintah dan konfigurasi saat ini. Untuk relasi baru sejak ERD awal, lihat [tambahan ERD](Backend-Kavana/SKEMA_DAN_MIGRASI.md#tambahan-untuk-erd).

Ini adalah repositori terpusat untuk **Dokumentasi** seluruh proyek Kavana.
Fungsi utama dari direktori ini adalah:
1. Menyimpan semua file Markdown (`.md`) yang sebelumnya tersebar di berbagai repositori.
2. Memisahkan dokumentasi dari source-code untuk mempermudah manajemen pengetahuan (knowledge management) dan pencarian panduan.
3. Struktur di dalam folder ini mencerminkan asal repositori dokumen tersebut:
   - `Backend-Kavana/`: Dokumentasi API, database, dan proses bisnis.
   - `Frontend-Kavana/`: Dokumentasi UI/UX, Playwright reports, dan komponen.
   - `Infra-Kavana/`: Dokumentasi Docker, deployment, dan jaringan.
   - `Test-Kavana/`: Dokumentasi hasil QA, setup Selenium, dan laporan verifikasi.
