# Deployment dan pemulihan

| Mode | Definisi dalam checkout |
| --- | --- |
| Full stack lokal | [Compose utama](../../Infra-Kavana/docker-compose.yml) dan [Compose dev](../../Infra-Kavana/docker-compose.dev.yml) |
| Backend dan Cloudflare Tunnel | [Compose backend](../../Infra-Kavana/docker-compose.backend.yml) dengan profil tunnel. Ikuti [runbook serah terima](../../Infra-Kavana/docs/SERAH-TERIMA-TUNNEL.md) untuk pergantian mesin aktif dan volume unggahan |
| QA terisolasi | [Compose QA](../../Infra-Kavana/docker-compose.test.yml) untuk backend dan basis data uji |
| Entrypoint serverless | [index.js](../../nggk-tau-ini-apa/index.js) mendaftarkan fungsi HTTP, dan [api/index.js](../../nggk-tau-ini-apa/api/index.js) menyediakan wrapper Vercel. Cek konfigurasi lingkungan tujuan sebelum rilis |

## Pemeriksaan rilis dan rollback

Catat revisi backend/frontend, image atau artefak, migrasi yang diterapkan, serta target layanan. Setelah rilis, cek status dan log layanan, respons `/health` pada API target, dan akses halaman frontend. Pada full stack lokal, `make health` memakai port 3000 dan 3001. Jalankan smoke test terhadap lingkungan yang baru dirilis.

Jika rilis gagal, cek kompatibilitas artefak sebelumnya dengan skema yang sekarang. Jika kompatibel, deploy kembali revisi atau image sebelumnya lalu ulangi pemeriksaan. Jika perubahan skema menghalangi rollback aplikasi, uji jalur perbaikan skema atau pemulihan backup di lingkungan terisolasi sebelum penggantian data. Simpan catatan hasil pemulihan.

## Backup dan latihan restore

Dari `Infra-Kavana/`, `make db-backup` menjalankan backup sekali via profil backup pada Compose backend. Periksa tujuan koneksi dan log sebelum mengandalkan cadangan tersebut. `make db-restore-test` menjalankan pemeriksaan arsip dan restore ke skema sementara pada MySQL QA. Lihat [Makefile](../../Infra-Kavana/Makefile), [skrip backup](../../Infra-Kavana/scripts/db-backup.sh), dan [skrip verifikasi restore](../../Infra-Kavana/scripts/db-restore-verify.sh). Untuk unggahan pada volume lokal, ikuti prosedur ekspor dan pemulihan terpisah di runbook tunnel.
