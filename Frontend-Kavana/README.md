# Frontend Kavana

> README awal dari template Next.js. Mulai dari [onboarding lokal](../ONBOARDING_LOKAL.md) untuk menjalankan frontend Kavana.

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://github.com/vercel/next.js/tree/canary/packages/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.js`. The page auto-updates as you edit the file.

## Environment

Frontend membutuhkan environment berikut:

```bash
NEXT_PUBLIC_API_BASE_URL=https://asia-southeast2-renzip-478811.cloudfunctions.net/kavana
NEXT_PUBLIC_TURNSTILE_SITE_KEY=your_cloudflare_turnstile_site_key
```

`NEXT_PUBLIC_TURNSTILE_SITE_KEY` wajib diisi jika backend mengaktifkan `TURNSTILE_ENABLED=true`, karena login akan mengirim `turnstile_token` ke backend.

Proyek ini menggunakan [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) untuk memuat **Public Sans** dan **JetBrains Mono** secara lokal.

## Dokumentasi Desain & UI/UX

- [Sistem Desain & Arsitektur UI/UX (`DESIGN.md`)](./DESIGN.md) — Spesifikasi token desain, dashboard 7 peran, dan sistem editorial publik & autentikasi.
- [Spesifikasi Desain Editorial Landing & Auth](./specs/2026-11-30-teal-treasury-landing-design.md) — Dokumentasi lengkap palet Cool Slate + ULBI Deep Navy (`KAVANA_TTL_PALETTE`), arsitektur 10 seksi mobile-first, Horizontal GSAP `<Timeline />`, dan `AuthEditorialShell`.
- [Laporan Implementasi PRD v1.2](./LAPORAN_IMPLEMENTASI_PRD_v1.2.md) — Bukti kepatuhan Fase 1–6 dan addendum penyelarasan publik/auth.
- [Spesifikasi Wireframe Lo-Fi (Paper Sketch)](./WIREFRAME_LOFI_KAVANA.md)
- [Visual Wireframe Interaktif](./kavana_lofi_wireframes.html)
- [Audit UI/UX Lengkap](./UI_UX_AUDIT.md)
- [Audit UI/UX Ringkas](./UI_UX_AUDIT_RINGKAS.md)

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
