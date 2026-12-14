# Menjalankan QA Kavana

Gunakan target lokal atau lingkungan QA yang ditetapkan untuk skenario dengan perubahan data. Isi `FRONTEND_URL` dan `BACKEND_URL` secara eksplisit sebelum menjalankan suite karena konfigurasi bawaan dapat mengarah ke layanan publik. Siapkan akun uji sesuai skenario tanpa memakai data mahasiswa dari produksi.

| Suite | Direktori dan perintah | Kegunaan |
| --- | --- | --- |
| Runner Selenium | `Test-Kavana/`, `npm test` atau `npm run test:headless` | Menjalankan runner suite |
| Kasus individual | `Test-Kavana/`, misalnya `npm run test:ui:login`, `npm run test:api:auth`, atau `npm run test:api:rbac` | Menjalankan satu file. `test:ui` dan `test:api` adalah alias untuk login dan auth |
| Pemeriksaan keamanan dasar | `Test-Kavana/`, `npm run test:security` | Menjalankan file RBAC, auth protection, dan validasi |
| Playwright | `New-Frontend/`, `npm run test:e2e` | Project `unit`, `api`, `e2e-desktop`, dan `e2e-mobile`. Pilih satu dengan `npm run test:e2e -- --project=unit` atau nama project lain |

1. Siapkan layanan lewat [onboarding lokal](../ONBOARDING_LOKAL.md), atau gunakan [Compose QA](../../Infra-Kavana/docker-compose.test.yml) untuk basis data dan backend terisolasi dengan seed QA. Siapkan frontend tersendiri untuk tes UI pada stack QA tersebut.
2. Jalankan `npm ci` dari repo suite yang dipilih. Isi `Test-Kavana/.env` dari [template Selenium](../../Test-Kavana/.env.example) atau `New-Frontend/.env` dari [template frontend](../../New-Frontend/.env.example). Untuk Playwright berbasis browser, instal Chromium dengan `npx playwright install chromium`. Playwright dapat otomatis menjalankan dev server untuk URL lokal. Jika memakai port 3001, jalankan frontend di port itu terlebih dahulu agar dapat digunakan ulang.
3. Untuk Playwright, lihat `New-Frontend/playwright-report/` dan `New-Frontend/test-results/`. Snapshot di [direktori tes UI](../../New-Frontend/tests/ui/) adalah baseline pembanding. Untuk reproduksi laporan QA, lihat [indeks artefak](../../Test-Kavana/docs/qa/README.md) dan [otomasi QA](../../Test-Kavana/qa-automation/README.md).

Rujukan perintah dan cakupan tersedia di [manifest Selenium](../../Test-Kavana/package.json), [konfigurasi Playwright](../../New-Frontend/playwright.config.js), dan [peta migrasi QA](../../Test-Kavana/MIGRASI_KE_PLAYWRIGHT.md).
