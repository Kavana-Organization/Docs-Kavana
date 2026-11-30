# Kavana Teal Treasury Landing Page Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement the complete `teal-treasury-landing` (21st.dev) design, GSAP `ScrollTrigger` choreography, and interactive widgets on the Kavana public landing page (`/`), fully adapted to the D4 Teknik Informatika ULBI academic domain while preserving all guardrails and Playwright contracts.

**Architecture:** We install `gsap` in `Frontend-Kavana`, extract the scoped `.ttl-*` stylesheet and `rgb()` palette tokens into a dedicated module (`src/components/landing/teal-treasury-styles.js`) so `scripts/slop-check.mjs` passes with zero `#hex` or banned class hits, split the 2,735-line mockup into focused domain-adapted subcomponents under `src/components/landing/`, and compose them in `src/components/landing/landing-page.jsx`.

**Tech Stack:** Next.js 16 (App Router), React 19, GSAP (`gsap` + `gsap/ScrollTrigger`), Radix UI Tabs (`@/components/ui/tabs`), Next Image/Link, Playwright.

**Spec:** `Docs-Kavana/Frontend-Kavana/specs/2026-11-30-teal-treasury-landing-design.md`

## Global Constraints

- Frozen files enforced by `scripts/ui-guard.mjs` must not be modified: `src/lib/alert.js`, `src/lib/api.js`, `src/lib/auth-tracker.js`, `src/lib/realtime.js`, `src/lib/utils.js`, `src/lib/validation.js`, `src/lib/validators.js`, `src/store/auth-store.js`, `src/components/auth/auth-guard.jsx` (`useEffect` block), and `MENU_CONFIG` / `ROLE_LABEL` / `ROLE_DASHBOARD_ROUTE` in `src/lib/constants.js`.
- `scripts/slop-check.mjs` scans all files under `src/` and forbids raw hex literals (`/#[0-9a-fA-F]{3,8}\b/g`), `backdrop-blur`, `rounded-[`, `rounded-2xl`, `rounded-3xl`, `font-black`, `bg-gradient-to-`, `ctp-grid`, `ctp-noise`, `hover:-translate-y`, and `shadow-[0_`. All colors in `src/components/landing/*` must use `rgb(...)` or `hsl(...)`, and anchor hashes must never consist solely of hex characters `[0-9a-fA-F]{3,8}`.
- All UI copy must be in Bahasa Indonesia (KBBI & ULBI academic terminology); no leftover fintech copy (`Vaultline`, `FDIC`, `Money market`, `$5k`, `Wire`) may appear.
- Every existing assertion in `tests/ui/landing.spec.js`, `tests/ui/responsive.spec.js`, and `tests/ui/shell-topbar.spec.js` (including `FloatingWhatsApp` visibility on `/`) must continue to pass.
- Under `prefers-reduced-motion: reduce`, GSAP scroll-linked scrub animations are bypassed and animated numbers settle immediately.

## Review Focus

1. **`slop-check.mjs` hex regex false positives on anchor hashes or SVG attributes:** Ensure no `#ffffff`, `#000`, `#1b1f22`, or hex-only `#id` strings exist anywhere in `src/components/landing/*`; use `rgb(...)` for all colors and non-hex section IDs (`#top`, `#alur`, `#peran`, `#luaran`, `#faq`, `#kontak`, `#mulai`).
2. **Playwright `#peran` tabpanel contract:** `tests/ui/landing.spec.js` asserts that `#peran` contains `role="tab"` triggers for `Mahasiswa`, `Dosen`, and `Pengelola Prodi`, and that the active `role="tabpanel"` contains the corresponding `/landing/*.png` image and **exactly 4 `<li>` elements** (`await expect(caps).toHaveCount(4)`). Do not place extra `<li>` elements inside the active `role="tabpanel"`.
3. **Hero screenshot & CTA visibility before scroll:** `tests/ui/landing.spec.js` checks that `h1` (`/proposal, bimbingan, sidang, dan revisi d4 teknik informatika dalam satu alur/i`), `Daftar Akun` (`href="/register"`), `Masuk Sistem` (`href="/login"`), and `img[src*="mahasiswa.png"]` are visible immediately on `page.goto('/')` without scrolling.
4. **WCAG AA contrast on cream & deep-teal surfaces (`tests/ui/accessibility.spec.js`):** `--ttl-muted` (`rgb(82 96 93)`) on `--ttl-page` (`rgb(245 244 238)`) and `--ttl-gold` (`rgb(118 98 28)`) on `--ttl-page` / `--ttl-paper` must maintain >= 4.5:1 contrast ratio so `axe-core` passes with zero violations on `/`.
5. **Zero horizontal overflow at `320px` and `375px` (`tests/ui/responsive.spec.js`):** The 3D device bezel (`.ttl-device-wrap`), floating cards (`.ttl-floats`), 500-dot matrix (`.ttl-dots`), and giant footer wordmark (`.ttl-bigmark`) must stay clipped within `.ttl-root` (`overflow-x: clip`) so `document.documentElement.scrollWidth <= document.documentElement.clientWidth + 1` at all viewports.

---

## File Structure

- **Modify:** `d:\Kavana\Frontend-Kavana\package.json` — Add `gsap` dependency.
- **Create:** `d:\Kavana\Frontend-Kavana\src\components\landing\teal-treasury-styles.js` — Exports `KAVANA_TTL_PALETTE` (using `rgb()` values with WCAG AA >= 4.5:1 contrast), `TTL_CSS` (complete scoped `.ttl-*` stylesheet converted from `teal-treasury-landing.tsx` with zero `#hex` literals), `TTL_ICONS`, and pure helper functions (`clamp`, `easeOutCubic`, `percentages`, `sparkPath`, `markedWords`, `useReduced`, `useTween`, `useSeen`).
- **Create:** `d:\Kavana\Frontend-Kavana\src\components\landing\ttl-hero-dashboard.jsx` — Exports `TtlHeroDashboard` (interactive 3-view Kavana Academic Dashboard inside the 3D bezel: `Ringkasan`, `Simulasi Logbook`, `Riwayat Aktivitas`, plus the real `/landing/mahasiswa.png` preview frame) and `TtlFlowCard` (floating cards for *Simulasi Pengajuan Logbook* and *Penetapan Jadwal Sidang*).
- **Create:** `d:\Kavana\Frontend-Kavana\src\components\landing\ttl-feature-scenes.jsx` — Exports the 3 interactive sticky stage scenes adapted to Kavana (`ScenePersiapanTrack`, `SceneMobileApproval`, `SceneMonitoringProdi`) and the `TtlRoleStageSection` (`#peran`) combining the sticky 3-scene stage with the 3 role tabs (`Mahasiswa`, `Dosen`, `Pengelola Prodi`, each rendering its `/landing/*.png` screenshot and 4 `<li>` capabilities).
- **Create:** `d:\Kavana\Frontend-Kavana\src\components\landing\ttl-sections.jsx` — Exports:
  - `TtlPipelineCoverageSection` (`#alur`): 8 academic stages (`Registrasi` .. `Revisi`) + interactive **Simulator Kelayakan Sidang** slider & dot matrix.
  - `TtlTrackStandardsSection` (`#luaran`): Deep-teal block (`8 Sesi` minimum standard, deliverable checklist with animated SVG checkmarks, expandable add-on, and interactive group/cohort comparison stepper).
  - `TtlFaqSection` (`#faq`): Split layout FAQ accordion + `/faq-sistem` CTA button.
  - `TtlCtaSection` (`#mulai`): Pointer-lit glow CTA card with morphing quick-start input and `/register` & `/login` actions.
  - `TtlOperatingDialSection`: Deep-teal card with the scroll-rotating 72-tick SVG `Dial` illustrating synchronized academic periods.
  - `TtlResourcesSection`: 4 drawn-SVG resource cards linking to `/luaran-proyek-1`, `/luaran-proyek-2`, `/luaran-proyek-3`, and `/panduan-pengguna`.
- **Modify:** `d:\Kavana\Frontend-Kavana\src\components\landing\landing-page.jsx` — Main `LandingPage` component orchestrating the sticky `TtlNav` (with scroll-progress hairline and fold-out panel), Hero + 3D Bezel, word-by-word ink-in Benefits & Stats, `#alur`, `#peran`, `#luaran`, `#faq`, `#mulai`, Operating Dial, Resources, `footer#kontak` (with `CAMPUS_CONTACT`, all 7 resource links, and giant rising `KAVANA` wordmark), and the scoped GSAP `ScrollTrigger` `matchMedia` lifecycle.
- **Modify:** `d:\Kavana\Frontend-Kavana\tests\ui\landing.spec.js` — Keep all 8 existing tests intact and add tests verifying the new Teal Treasury interactive bezel simulator, sticky stage scenes, session eligibility slider, track comparison stepper, and GSAP/reduced-motion attributes.

---

### Task 1: Install GSAP & Create `teal-treasury-styles.js` (Palette, Helpers, & Guard-Clean CSS)

**Files:**

- Modify: `d:\Kavana\Frontend-Kavana\package.json`
- Create: `d:\Kavana\Frontend-Kavana\src\components\landing\teal-treasury-styles.js`
- Test: `d:\Kavana\Frontend-Kavana\tests\unit\slop-guard.spec.js`

**Interfaces:**

- Produces from `src/components/landing/teal-treasury-styles.js`:
  - `KAVANA_TTL_PALETTE`: `{ page, paper, ink, muted, rule, deep, deepInk, deepMuted, gold, lilac, lilacInk, accent, accentInk, good, chart: [string, string, string], glow: [string, string, string] }` (all `rgb(...)` strings, zero `#hex`)
  - `TTL_CSS`: `string` (complete `.ttl-*` CSS rules using `rgb(...)` and `var(--ttl-*)`)
  - `I`: `{ check, plus, arrow, down, close, menu, network, vault, wire, shield, grid, swap, list, doc, building }`
  - `Icon({ d, size, stroke, className })`, `KavanaMark({ size })`, `Marked({ text, wordClass })`
  - `clamp(v, a, b)`, `easeOutCubic(t)`, `percentages(values)`, `series(seed, n, vol, drift)`, `sparkPath(values, w, h, pad)`, `markedWords(text)`
  - `useIso`, `useReduced()`, `useTween(target, reduced, ms)`, `useSeen(ref, margin)`

- [ ] **Step 1: Install `gsap` in `d:\Kavana\Frontend-Kavana`**

Run: `cd d:\Kavana\Frontend-Kavana; npm install gsap`
Expected: `gsap` added to `package.json` dependencies.

- [ ] **Step 2: Create `src/components/landing/teal-treasury-styles.js`**

Port the helper functions, hooks (`useReduced`, `useTween`, `useSeen`), SVG `Icon` / `Marked` components, `KAVANA_TTL_PALETTE`, and `TTL_CSS` from `d:\Kavana\teal-treasury-landing\components\teal-treasury-landing\teal-treasury-landing.tsx`. Convert every `#hex` color in `KAVANA_TTL_PALETTE` and `TTL_CSS` to `rgb(...)` with WCAG AA contrast (`muted: "rgb(78 92 89)"`, `gold: "rgb(115 96 24)"`, `deepMuted: "rgb(176 198 194)"`).

- [ ] **Step 3: Verify `npm run guard` and unit tests pass**

Run: `cd d:\Kavana\Frontend-Kavana; npm run guard; npx playwright test tests/unit/slop-guard.spec.js --project=unit`
Expected: `Total slop hits: 0` and all unit tests PASS.

---

### Task 2: Build Interactive 3D Hero Dashboard & Floating Cards (`ttl-hero-dashboard.jsx`)

**Files:**

- Create: `d:\Kavana\Frontend-Kavana\src\components\landing\ttl-hero-dashboard.jsx`
- Test: `d:\Kavana\Frontend-Kavana\tests\ui\landing.spec.js`

**Interfaces:**

- Consumes: `I`, `Icon`, `clamp`, `percentages`, `series`, `sparkPath`, `useTween` from `@/components/landing/teal-treasury-styles`
- Produces:
  - `DEFAULT_KAVANA_TRACKS`: 3 interactive buckets (`{ id: 'draft', name: 'Logbook Terjadwal', kind: 'Rencana sesi & draf catatan', count: 2 }`, `{ id: 'review', name: 'Verifikasi Pembimbing', kind: 'Menunggu review & paraf QR', count: 2 }`, `{ id: 'acc', name: 'Bimbingan Disetujui (ACC)', kind: 'Tersimpan di kartu kendali sidang', count: 6 }`)
  - `DEFAULT_KAVANA_ACTIVITY`: 5 realistic Bahasa Indonesia academic log entries
  - `TtlHeroDashboard({ brand, cohort, tracks, activity, colors, reduced, onSimulateMove })`: Interactive dashboard inside `.ttl-device-bezel` with 3 views (`overview` / Ringkasan + embedded `/landing/mahasiswa.png` preview card, `move` / Simulasi Catat & ACC Logbook between buckets, `activity` / Riwayat Aktivitas filterable by `Semua`, `ACC`, `Review`)
  - `TtlFlowCard({ title, badge, note, from, to, flash })`: Floating parallax status card

- [ ] **Step 1: Create `src/components/landing/ttl-hero-dashboard.jsx`**

Implement `TtlHeroDashboard` and `TtlFlowCard` using `.ttl-dash`, `.ttl-side`, `.ttl-main`, `.ttl-accs`, `.ttl-bar`, `.ttl-move`, `.ttl-act`, and `.ttl-flow` classes. Ensure `/landing/mahasiswa.png` is rendered visibly inside the overview pane so `page.locator('img[src*="mahasiswa.png"]').first()` is immediately visible on load.

- [ ] **Step 2: Verify `npm run guard` passes**

Run: `cd d:\Kavana\Frontend-Kavana; npm run guard`
Expected: `Total slop hits: 0`.

---

### Task 3: Build Sticky 3-Scene Feature Stage & Role Tabs (`ttl-feature-scenes.jsx`)

**Files:**

- Create: `d:\Kavana\Frontend-Kavana\src\components\landing\ttl-feature-scenes.jsx`
- Test: `d:\Kavana\Frontend-Kavana\tests\ui\landing.spec.js`

**Interfaces:**

- Consumes: `I`, `Icon`, `percentages`, `useTween` from `@/components/landing/teal-treasury-styles`, `Tabs`, `TabsList`, `TabsTrigger`, `TabsContent` from `@/components/ui/tabs`, `LANDING_CONTENT` from `@/lib/constants`
- Produces:
  - `ScenePersiapanTrack({ active, reduced })`: Interactive checklist scene (Track Proyek/Internship, Kelompok, Proposal, Pembimbing) with replay button (`Ulangi Simulasi`)
  - `SceneMobileApproval({ active, accCount })`: 3D perspective mobile phone scene showing QR Signature & bottom-sheet *Pengajuan Sidang* slider (`1..8` sesi)
  - `SceneMonitoringProdi({ active, tracks, colors, reduced })`: Consolidated prodi reporting scene switchable between `Per Tahap` and `Per Jalur Track`
  - `TtlRoleStageSection({ activeScene, tracks, colors, reduced })`: Renders `#peran` with the sticky 3-scene stage (`.ttl-feat-grid`) AND the interactive Radix `Tabs` (`Mahasiswa`, `Dosen`, `Pengelola Prodi`) with their `/landing/*.png` screenshots and exactly 4 `<li>` capabilities per tabpanel.

- [ ] **Step 1: Create `src/components/landing/ttl-feature-scenes.jsx`**

Implement the 3 interactive scenes and `TtlRoleStageSection` (`id="peran"`). Keep `<ul>` inside each `TabsContent` containing strictly the 4 `tab.capabilities` `<li>` elements so `tests/ui/landing.spec.js` line 86 (`await expect(caps).toHaveCount(4)`) passes.

- [ ] **Step 2: Verify `npm run guard` passes**

Run: `cd d:\Kavana\Frontend-Kavana; npm run guard`
Expected: `Total slop hits: 0`.

---

### Task 4: Build Pipeline Calculator, Deep-Teal Track Block, FAQ, CTA, Rotating Dial, & Resources (`ttl-sections.jsx`)

**Files:**

- Create: `d:\Kavana\Frontend-Kavana\src\components\landing\ttl-sections.jsx`
- Test: `d:\Kavana\Frontend-Kavana\tests\ui\landing.spec.js`

**Interfaces:**

- Consumes: `I`, `Icon`, `Marked`, `clamp`, `series`, `sparkPath`, `useTween`, `useSeen` from `@/components/landing/teal-treasury-styles`, `LANDING_CONTENT`, `CAMPUS_CONTACT` from `@/lib/constants`
- Produces:
  - `TtlPipelineCoverageSection({ reduced })` (`id="alur"`): Renders the 8 academic stages (`h3` for `Registrasi`, `Track`, `Proposal`, `Validasi`, `Bimbingan 8 sesi`, `Laporan`, `Sidang`, `Revisi` + `item.role`) AND the interactive **Simulator Kelayakan Sidang** slider (`1..16` sesi) with a 160-node progress matrix lighting up in waves.
  - `TtlTrackStandardsSection({ reduced })` (`id="luaran"`): Deep-teal `.ttl-price` block highlighting `8 Sesi` minimum standard, curriculum deliverables with animated `.ttl-price-check` SVG paths, expandable QR verification add-on, and interactive cohort stepper (`1..40` kelompok) comparing fragmented manual tracking vs integrated Kavana workflow.
  - `TtlFaqSection()` (`id="faq"`): Split layout FAQ accordion with `+` rotation, `CAMPUS_CONTACT.email`, and the required link to `/faq-sistem` (`Lihat Semua Pertanyaan di FAQ Sistem`).
  - `TtlCtaSection({ brand, openSignal, reduced, go })` (`id="mulai"`): Pointer-lit glow CTA card with morphing email/NPM quick-start input and direct `/register` & `/login` links.
  - `TtlOperatingDialSection({ go })`: Deep-teal card with the 72-tick scroll-rotating SVG `Dial`.
  - `TtlResourcesSection({ uid })`: 4 drawn-SVG resource cards linking directly to `/luaran-proyek-1`, `/luaran-proyek-2`, `/luaran-proyek-3`, and `/panduan-pengguna`.

- [ ] **Step 1: Create `src/components/landing/ttl-sections.jsx`**

Implement all 6 sections in Bahasa Indonesia using the `.ttl-*` classes and `data-ttl-rise` hooks for GSAP `ScrollTrigger.batch`.

- [ ] **Step 2: Verify `npm run guard` passes**

Run: `cd d:\Kavana\Frontend-Kavana; npm run guard`
Expected: `Total slop hits: 0`.

---

### Task 5: Assemble `landing-page.jsx` with GSAP ScrollTrigger Choreography & Verify Playwright Suite

**Files:**

- Modify: `d:\Kavana\Frontend-Kavana\src\components\landing\landing-page.jsx`
- Modify: `d:\Kavana\Frontend-Kavana\tests\ui\landing.spec.js`

**Interfaces:**

- Consumes: All exports from `teal-treasury-styles.js`, `ttl-hero-dashboard.jsx`, `ttl-feature-scenes.jsx`, `ttl-sections.jsx`, plus `gsap` and `gsap/ScrollTrigger`.
- Produces: Default export `LandingPage` in `src/components/landing/landing-page.jsx`.

- [X] **Step 1: Update `tests/ui/landing.spec.js` to add assertions for the Teal Treasury interactive widgets**

Keep all 8 existing tests in `tests/ui/landing.spec.js` unchanged, and add a new test verifying:

1. Interactive hero dashboard bezel (`.ttl-device`) switches between `Ringkasan`, `Simulasi Logbook`, and `Riwayat Aktivitas`.
2. Simulator Kelayakan Sidang slider in `#alur` updates session count when adjusted.
3. Deep-teal `#luaran` sectionstepper increments/decrements cohort count.
4. Giant footer wordmark `.ttl-bigmark` renders `KAVANA`.

- [X] **Step 2: Rewrite `src/components/landing/landing-page.jsx` to integrate the Teal Treasury layout & GSAP `ScrollTrigger`**

Wire up:

- Sticky `.ttl-nav` with `/D4TI.png`, fold-out *Jelajahi Platform* panel, `#alur`, `#peran`, `#luaran`, `#faq`, `#kontak` links, `Masuk Sistem` (`/login`) & `Daftar Akun` (`/register`) CTAs, mobile sheet, and `.ttl-progress` gold scroll hairline.
- Hero section with line-mask words (`.ttl-hero-word`), `Daftar Akun` & `Masuk Sistem` CTAs, 3D `.ttl-device` holding `TtlHeroDashboard`, and 2 parallax `.ttl-float` cards.
- Benefits section with word-by-word ink-in `.ttl-bword` statement and 3 animated `StatTile` counters (`8 Sesi`, `8 Tahap`, `5 Jalur`).
- `TtlPipelineCoverageSection` (`#alur`), `TtlRoleStageSection` (`#peran`), `TtlTrackStandardsSection` (`#luaran`), `TtlFaqSection` (`#faq`), `TtlCtaSection` (`#mulai`), `TtlOperatingDialSection`, and `TtlResourcesSection`.
- `footer#kontak` (`.ttl-foot`) with `CAMPUS_CONTACT`, navigation links, portal links, all 7 public resource links (`/luaran-proyek-1..3`, `/panduan-pengguna`, `/faq-sistem`, `/kebijakan-privasi`, `/syarat-layanan`), and `.ttl-bigmark` (`KAVANA`).
- `useIso` GSAP `ScrollTrigger` timeline and `ResizeObserver` cleanup.

- [X] **Step 3: Run `npm run guard`, `landing.spec.js`, `responsive.spec.js`, `shell-topbar.spec.js`, and `npm run build`**

Run: `cd d:\Kavana\Frontend-Kavana; npm run guard; $env:FRONTEND_URL = 'http://localhost:3000'; npx playwright test tests/ui/landing.spec.js tests/ui/responsive.spec.js tests/ui/shell-topbar.spec.js --project=e2e-desktop --workers=1; npm run build`
Expected: `npm run guard` passes with 0 hits, all Playwright tests PASS, and `npm run build` succeeds.
