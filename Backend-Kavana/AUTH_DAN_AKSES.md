# Autentikasi dan akses

Backend memakai JWT lama dan Better Auth. [index.js](../../nggk-tau-ini-apa/index.js) memasang handler `/api/auth/better/*` sebelum parser JSON. Untuk perubahan pada rute tertentu, baca middleware yang dipasang rute tersebut. Sumber utama ada di [konfigurasi Better Auth](../../nggk-tau-ini-apa/config/auth.js), [middleware JWT](../../nggk-tau-ini-apa/middleware/auth.js), dan [middleware autentikasi terpadu](../../nggk-tau-ini-apa/middleware/unifiedAuth.js).

## Aturan akses

| Pemeriksaan | Akses yang berlaku |
| --- | --- |
| `requireRole(...roles)` | `developer` lolos. `admin` harus tercantum dalam daftar role rute. `koordinator`, `kaprodi`, dan `penguji` mewarisi akses rute `dosen`. `kaprodi` juga lolos pemeriksaan rute `koordinator`. Role lain harus tercantum dalam daftar. |
| `kaprodiOnly()` | `kaprodi` dan `developer`. |
| Scope data akademik | Pemeriksaan role dilanjutkan dengan pemeriksaan data pada alur yang bersangkutan, misalnya penugasan track/semester koordinator atau hak pengguna terhadap record yang diminta. |
| Login developer | Jalur login developer memeriksa perangkat terdaftar. |

Role tambahan dosen disimpan di `dosen_role`. Saat mengubah endpoint, periksa rute, middleware, dan query untuk memastikan akses hanya mencakup data pengguna atau penugasan yang sah. Untuk aturan bisnis gunakan [PRD](../../prd.md). Untuk perilaku aktual lihat [middleware role](../../nggk-tau-ini-apa/middleware/role.js), [helper role](../../nggk-tau-ini-apa/utils/roleHelper.js), dan [controller login](../../nggk-tau-ini-apa/controllers/authController.js).
