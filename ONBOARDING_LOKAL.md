# Menjalankan Kavana secara lokal

Siapkan Git dan Docker Desktop dengan Compose v2. Untuk menjalankan aplikasi langsung, siapkan Node.js 24, npm, dan MySQL. Buka workspace yang memuat `nggk-tau-ini-apa/`, `New-Frontend/`, dan `Infra-Kavana/` sebagai folder sejajar.

## Docker Compose dengan hot reload

Dari `Infra-Kavana/`, salin [.env.docker.example](../Infra-Kavana/.env.docker.example) ke `.env.docker`. Untuk MySQL bawaan Compose, isi `DB_HOST=db` dan `DB_PORT=3306`. Cocokkan nama basis data dan kredensial aplikasi dengan pengaturan layanan `db`. Tetapkan `NEXT_PUBLIC_API_BASE_URL=http://localhost:3000` dan izinkan `http://localhost:3001` di `CORS_ORIGINS`. Gunakan kredensial lokal.

```powershell
docker compose --env-file .env.docker -f docker-compose.dev.yml up --build
```

Buka frontend di `http://localhost:3001` dan periksa respons backend di `http://localhost:3000/health`. Jika gagal, jalankan kembali awalan Compose yang sama dengan subperintah `ps` dan `logs backend db`. Untuk menghentikan stack, gunakan subperintah `down`.

## Menjalankan aplikasi langsung

1. Siapkan MySQL sesuai [panduan skema](Backend-Kavana/SKEMA_DAN_MIGRASI.md).
2. Di backend, salin [.env.example](../nggk-tau-ini-apa/.env.example) menjadi `.env` dan isi koneksi MySQL serta konfigurasi aplikasi. Jalankan `npm ci` lalu `npm run dev`.
3. Di frontend, salin [.env.example](../New-Frontend/.env.example) menjadi `.env`, arahkan `NEXT_PUBLIC_API_BASE_URL` ke backend lokal, dan jalankan `npm ci` lalu `npm run dev -- --port 3001`.
4. Periksa kedua alamat lokal. Untuk pengujian otomatis, ikuti [panduan QA](Test-Kavana/QA_WORKFLOW.md).
