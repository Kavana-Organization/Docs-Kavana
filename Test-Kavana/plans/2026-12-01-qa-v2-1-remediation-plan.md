# Kavana QA ISO/IEC/IEEE 29119-3 v2.1 Remediation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Remediate all 11 Open incidents (`INC-010`..`INC-012`, `INC-015`..`INC-022`) and their 10 corresponding Failed test cases from `LAPORAN-QA-KAVANA-ISO-29119-3_v2.1.xlsx`, synchronize `Test-Kavana/docs/qa` to the v2.1 workbook schema with an `openpyxl` builder, and update verified results strictly within the report's scope.

**Architecture:** Fixes are isolated per subsystem repository (`Backend-Kavana`, `Frontend-Kavana`, `Infra-Kavana`, `Test-Kavana`) with dedicated unit/API/Playwright regression tests per incident. Frontend changes preserve byte-identical frozen files enforced by `ui-guard.mjs` and zero banned tokens enforced by `slop-check.mjs`. Finally, `Test-Kavana/docs/qa` is upgraded to generate `build.jsonl` and directly update `.xlsx` workbooks via `openpyxl` while preserving v2.1 Excel formulas, charts, and 69 unexecuted test cases untouched.

**Tech Stack:** Node.js >= 24, Express 5.3, MySQL 8 (`mysql2/promise`), Vitest + Supertest (`Backend-Kavana`), Next.js 16.4 (App Router) + React 19 + Playwright (`Frontend-Kavana`), Docker Compose + Bash (`Infra-Kavana`), Python 3 + `openpyxl` (`Test-Kavana/docs/qa`).

**Spec:** `d:\Kavana\Docs-Kavana\Test-Kavana\specs\2026-12-01-qa-v2-1-remediation-design.md`

## Global Constraints

- Scope is strictly **Option A**: remediate only the 11 `Open` incidents (`INC-010`, `INC-011`, `INC-012`, `INC-015`, `INC-016`, `INC-017`, `INC-018`, `INC-019`, `INC-020`, `INC-021`, `INC-022`) and 10 `Gagal` test cases (`TCC-FS1-08`, `TCC-FS1-10`, `TCC-FS2-04`, `TCC-FS4-01`, `TCC-FS10-05`, `TCC-FS16-02`, `TCC-FS17-03`, `TCC-FS18-06`, `TCC-FS19-01`, `TCC-FS19-05`), plus sync `Test-Kavana/docs/qa` to v2.1. Do **not** implement unrequested features (`TCC-FS14-07`) and do **not** alter the status of the 69 `Belum dieksekusi` test cases.
- Each directory (`Backend-Kavana`, `Frontend-Kavana`, `Infra-Kavana`, `Test-Kavana`, `Docs-Kavana`) is a standalone Git repository; run `git -C <repo>` commands inside the respective repository.
- Strictly frozen files in `Frontend-Kavana/scripts/ui-guard.mjs` must never be modified: `src/lib/alert.js`, `src/lib/api.js`, `src/lib/auth-tracker.js`, `src/lib/realtime.js`, `src/lib/utils.js`, `src/lib/validation.js`, `src/lib/validators.js`, `src/store/auth-store.js`, the `useEffect` hook and guard condition in `src/components/auth/auth-guard.jsx`, and `MENU_CONFIG` / `ROLE_LABEL` / `ROLE_DASHBOARD_ROUTE` in `src/lib/constants.js`.
- `Frontend-Kavana/scripts/slop-check.mjs` forbids raw hex literals (`/#[0-9a-fA-F]{3,8}\b/g`), `backdrop-blur`, `rounded-[`, `rounded-2xl`, `rounded-3xl`, `font-black`, `bg-gradient-to-`, `ctp-grid`, `ctp-noise`, `hover:-translate-y`, `shadow-[0_`, and `Ringkasan Halaman` across `src/**/*.{js,jsx,css}`.
- `C:\Program Files\ArtCraft\GridCraft\gridcraft-cli.exe` is not installed in this environment; `Test-Kavana/docs/qa/qa_build.py` must update `.xlsx` files via `openpyxl` fallback while still writing `build.jsonl`.
- Never touch or mutate the production database (`https://api.kavana.my.id`); follow ISO/IEC/IEEE 29119-3 tester ethics (Sheet `02-Kebijakan-Uji`) by recording actual verification scope honestly.

## Review Focus

1. **Oversized multipart stream & spoofed `.pdf` extension (`INC-016`, Task 5):** `parseMultipart` in `Backend-Kavana/middleware/upload.js` previously buffered unlimited chunks without size enforcement, and route checks inspected filename extension only. Task 5 enforces a `10 MB` byte cap (`413`) in `parseMultipart` and `%PDF-` magic-header validation (`400`) before `uploadFile`.
2. **Identifier normalization & campus NAT IP fairness in login rate limiting (`INC-019`, Task 2):** Mixed-case or padded emails (`" User@std.ulbi.ac.id "`) must map to the same account bucket (`identifier.trim().toLowerCase()`), and per-account throttling (`10` attempts / `15 min` per `(ip, identifier)` + `15` failed attempts / `15 min` per `identifier`) must trigger `429 RATE_LIMITED` on brute-force targets without locking out unrelated students on a higher IP ceiling (`30` / `15 min` per IP).
3. **Admin RBAC isolation vs read-only Kaprodi monitoring (`INC-011`, Task 3):** Removing the blanket `admin` shortcut in `middleware/role.js` must return `403` for `admin` on `/api/dosen/*`, `/api/koordinator/*`, `/api/penguji/*`, `/api/mahasiswa/*`, `/api/developer/*`, and `GET /api/kaprodi/profile`, while preserving explicit `requireRole('kaprodi', 'admin')` access on read-only program endpoints (`GET /api/kaprodi/stats`, `/activities`, `/mahasiswa`, `/dosen`, `/koordinator`, `/penguji`).
4. **Backward-compatible `repeat_access_scope` default vs strict enum validation (`INC-017`, Task 6):** Omitting `repeat_access_scope` in `POST/PUT /api/koordinator/jadwal` must default to `'same_jalur_only'`, while passing any unknown value (e.g., `'invalid_scope'`) must return HTTP `400`.
5. **Frontend visual & guard stability (`INC-012`, `INC-018`, `INC-021`, `INC-022`, Tasks 6–9):** Removing `zod`, `react-hook-form`, and `framer-motion` from `/login` and expanding `/register` `angkatan` options must keep DOM structure, `data-testid` attributes, and closed-dropdown appearance unchanged, and `npm run guard` must exit `0` after every Frontend task.

---

## File Structure

### `Backend-Kavana`
- **Modify:** `d:\Kavana\Backend-Kavana\controllers\authController.js` — Enforce `validateStrongPassword` in `changePassword` (`INC-015`) and validate `angkatan` bounds in `registerMahasiswa` (`INC-021`).
- **Modify:** `d:\Kavana\Backend-Kavana\controllers\otpController.js` — Validate `angkatan` bounds in `requestRegisterOTP` (`INC-021`).
- **Modify:** `d:\Kavana\Backend-Kavana\middleware\rateLimiter.js` — Export synchronous lazy-init limiter middlewares and login account+IP limiter (`INC-019`).
- **Modify:** `d:\Kavana\Backend-Kavana\index.js` — Register rate limiters synchronously **before** `/api/*` routes (`INC-019`).
- **Modify:** `d:\Kavana\Backend-Kavana\middleware\role.js` — Remove `admin` wildcard bypass to academic/dosen routes (`INC-011`).
- **Modify:** `d:\Kavana\Backend-Kavana\middleware\policyRole.js` — Restrict `ROLE_HIERARCHY.admin` to `['admin']` (`INC-011`).
- **Modify:** `d:\Kavana\Backend-Kavana\routes\kaprodiRoutes.js` — Explicitly allow `'admin'` only on read-only aggregate/list routes, keeping `/profile` and mutations restricted (`INC-011`).
- **Modify:** `d:\Kavana\Backend-Kavana\config\db.js` — Add `port`, fail-fast `connectTimeout`, TCP `keepAlive`, and idle pool config (`INC-010`).
- **Modify:** `d:\Kavana\Backend-Kavana\middleware\errorResponse.js` — Map transient MySQL connection errors to `503 DATABASE_UNAVAILABLE` (`INC-010`).
- **Modify:** `d:\Kavana\Backend-Kavana\routes\healthRoutes.js` — Include `database_latency_ms` on `GET /health` (`INC-010`).
- **Modify:** `d:\Kavana\Backend-Kavana\config\env.js` — Validate optional `STORAGE_DRIVER`, `UPLOAD_DIR`, `PUBLIC_BASE_URL`, `LOCAL_FILES_BASE_URL` (`INC-016`).
- **Modify:** `d:\Kavana\Backend-Kavana\Dockerfile` — Create `/app/uploads` owned by `kavana:nodejs` (`INC-016`).
- **Modify:** `d:\Kavana\Backend-Kavana\middleware\upload.js` — Enforce `10 MB` byte limit in `parseMultipart` and export `validatePdfUpload(file)` (`INC-016`).
- **Modify:** `d:\Kavana\Backend-Kavana\utils\storage.js` — Resolve `UPLOAD_DIR` and `LOCAL_PUBLIC_BASE` dynamically from `process.env` per call (`INC-016`).
- **Modify:** `d:\Kavana\Backend-Kavana\utils\driveLink.js` — Export `assertDocumentUrl(value, fieldLabel)` supporting Google Drive links plus configured local `/uploads/` and GCS URLs (`INC-016`).
- **Modify:** `d:\Kavana\Backend-Kavana\routes\proposalRoutes.js` — Validate PDF header/size and sync uploaded `fileUrl` to both `mahasiswa` and active `mahasiswa_track_enrollments` (`INC-016`).
- **Modify:** `d:\Kavana\Backend-Kavana\routes\reportRoutes.js` — Validate PDF header/size and persist uploaded `fileUrl` into `laporan_sidang` (`INC-016`).
- **Modify:** `d:\Kavana\Backend-Kavana\routes\sidangRoutes.js` — Validate PDF header via `validatePdfUpload` (`INC-016`).
- **Modify:** `d:\Kavana\Backend-Kavana\controllers\mahasiswaController.js` & `controllers\sidangController.js` — Use `assertDocumentUrl` for proposal and laporan submissions (`INC-016`).
- **Modify:** `d:\Kavana\Backend-Kavana\controllers\jadwalController.js` — Support and validate `repeat_access_scope` in `list`, `getActive`, `create`, and `update` (`INC-017`).
- **Create:** `d:\Kavana\Backend-Kavana\tests\unit\changePasswordPolicy.test.js` (`INC-015`)
- **Create:** `d:\Kavana\Backend-Kavana\tests\api\authRateLimit.test.js` (`INC-019`)
- **Create:** `d:\Kavana\Backend-Kavana\tests\unit\roleAuthorization.test.js` (`INC-011`)
- **Create:** `d:\Kavana\Backend-Kavana\tests\unit\dbErrorResilience.test.js` (`INC-010`)
- **Create:** `d:\Kavana\Backend-Kavana\tests\unit\storageUploadFlow.test.js` (`INC-016`)
- **Create:** `d:\Kavana\Backend-Kavana\tests\unit\jadwalRepeatScope.test.js` (`INC-017`)
- **Create:** `d:\Kavana\Backend-Kavana\tests\unit\registerAngkatan.test.js` (`INC-021`)

### `Frontend-Kavana`
- **Modify:** `d:\Kavana\Frontend-Kavana\src\app\dashboard\profile\page.jsx` — Validate new password with `checkPassword` (`8+` chars, uppercase, digit) in `handleChangePw` (`INC-015`).
- **Modify:** `d:\Kavana\Frontend-Kavana\src\app\dashboard\koordinator\kelola-periode\page.jsx` — Add `repeat_access_scope` field + table display (`INC-017`) and replace `"Angkatan"` schedule naming placeholder with semester/academic-year naming (`INC-022`).
- **Create:** `d:\Kavana\Frontend-Kavana\src\app\dashboard\developer\layout.jsx` — Wrap `/dashboard/developer/*` (including `ui-kit`) with `<AuthGuard allowedRoles={['developer']}>` (`INC-018`).
- **Create:** `d:\Kavana\Frontend-Kavana\src\lib\angkatan.js` — Pure helper `getRegisterAngkatanOptions(referenceDate)` returning 8 consecutive cohorts (`newestAngkatan` .. `newestAngkatan - 7`) (`INC-021`).
- **Modify:** `d:\Kavana\Frontend-Kavana\src\app\register\page.jsx` — Consume `getRegisterAngkatanOptions` (`INC-021`).
- **Modify:** `d:\Kavana\Frontend-Kavana\src\app\login\page.jsx` — Replace `zod`, `@hookform/resolvers/zod`, `react-hook-form`, and `framer-motion` with lightweight state validation (`validateEmail`/`validateNPM`) and CSS entry transition while keeping identical markup (`INC-012`).
- **Create:** `d:\Kavana\Frontend-Kavana\src\app\dashboard\kaprodi\kaprodi-angkatan-chart.jsx` — Isolated Recharts bar chart component (`INC-012`).
- **Modify:** `d:\Kavana\Frontend-Kavana\src\app\dashboard\kaprodi\page.jsx` — Load `KaprodiAngkatanChart` via `next/dynamic(..., { ssr: false })` (`INC-012`).
- **Modify:** `d:\Kavana\Frontend-Kavana\next.config.mjs` — Add `experimental.optimizePackageImports` for `lucide-react`, `recharts`, and `framer-motion` (`INC-012`).
- **Create:** `d:\Kavana\Frontend-Kavana\tests\unit\qa-v2-1-fixes.spec.js` — Unit/structural tests covering `getRegisterAngkatanOptions`, `developer/layout.jsx` guard, `kelola-periode` repeat scope & naming, and `/login` zero-zod/framer-motion imports.

### `Infra-Kavana`
- **Modify:** `d:\Kavana\Infra-Kavana\docker-compose.test.yml` — Configure `STORAGE_DRIVER=local`, `UPLOAD_DIR=/app/uploads`, `PUBLIC_BASE_URL=http://localhost:3200`, volume `uploads-test:/app/uploads`, and default build context `${BACKEND_CONTEXT:-../Backend-Kavana}` (`INC-016`).
- **Create:** `d:\Kavana\Infra-Kavana\.env.test.example` — Template env for `docker-compose.test.yml` (`INC-016`).
- **Modify:** `d:\Kavana\Infra-Kavana\.env.docker.example` — Document `STORAGE_DRIVER`, `UPLOAD_DIR`, `PUBLIC_BASE_URL`, and backup retention env vars (`INC-016`, `INC-020`).
- **Create:** `d:\Kavana\Infra-Kavana\scripts\db-backup.sh` — Daily `mysqldump` gzip backup + `.sha256` + retention pruning (`INC-020`).
- **Create:** `d:\Kavana\Infra-Kavana\scripts\db-restore-verify.sh` — Automated restore verification against an isolated scratch schema (`INC-020`).
- **Modify:** `d:\Kavana\Infra-Kavana\docker-compose.backend.yml` — Add `db-backup` scheduled service under `profiles: ["backup"]` and configurable `${BACKEND_CONTEXT:-../Backend-Kavana}` (`INC-020`).
- **Modify:** `d:\Kavana\Infra-Kavana\Makefile` — Add `db-backup` and `db-restore-test` targets (`INC-020`).

### `Test-Kavana` & Root Workbook
- **Modify:** `d:\Kavana\Test-Kavana\docs\qa\qa_data.py`, `qa_data2.py`, `qa_data3.py`, `qa_build.py`, `README.md` — Sync v2.1 structure, add `openpyxl` workbook updater/builder, and update verified status/notes for the 11 remediated incidents & 10 test cases.
- **Create:** `d:\Kavana\Test-Kavana\docs\qa\test_qa_workbook.py` — Automated verification script checking formula cells, incident counts, and invariant preservation of the 69 `Belum dieksekusi` rows.
- **Modify:** `d:\Kavana\Test-Kavana\docs\qa\LAPORAN-QA-KAVANA-ISO-29119-3.xlsx` & `d:\Kavana\LAPORAN-QA-KAVANA-ISO-29119-3_v2.1.xlsx` — Regenerated/updated workbooks.

---

### Task 1: Kebijakan Sandi pada Ganti Sandi Mandiri (`INC-015` / `TCC-FS1-10`)

**Files:**
- Modify: `d:\Kavana\Backend-Kavana\controllers\authController.js:417-464`
- Modify: `d:\Kavana\Frontend-Kavana\src\app\dashboard\profile\page.jsx:180-203`
- Create: `d:\Kavana\Backend-Kavana\tests\unit\changePasswordPolicy.test.js`

**Interfaces:**
- Consumes: `validateStrongPassword(password)` from `Backend-Kavana/utils/passwordPolicy.js`; `checkPassword(password)` from `Frontend-Kavana/src/lib/credentials.js`
- Produces: `POST /api/auth/change-password` rejects passwords failing `< 8` chars, missing `[A-Z]`, or missing `[0-9]` with HTTP `400` and `{ message: "Password harus ...", failed: string[] }`.

- [ ] **Step 1: Write the failing test in `Backend-Kavana/tests/unit/changePasswordPolicy.test.js`**

```javascript
import { describe, it, expect, vi } from 'vitest';
import authController from '../../controllers/authController.js';

function mockRes() {
  const res = {};
  res.status = vi.fn().mockReturnValue(res);
  res.json = vi.fn().mockReturnValue(res);
  return res;
}

describe('authController.changePassword strong password policy (INC-015)', () => {
  it('rejects 6-char lowercase password without querying DB', async () => {
    const req = {
      user: { id: 'MHS-001', role: 'mahasiswa' },
      body: { old_password: 'OldPassword1', new_password: 'abcdef' },
    };
    const res = mockRes();
    await authController.changePassword(req, res, vi.fn());
    expect(res.status).toHaveBeenCalledWith(400);
    expect(res.json).toHaveBeenCalledWith(
      expect.objectContaining({
        message: expect.stringContaining('minimal 8 karakter'),
        failed: expect.arrayContaining(['minimal 8 karakter', 'mengandung huruf besar', 'mengandung angka']),
      })
    );
  });

  it('rejects 8-char password missing uppercase or digit', async () => {
    const req = {
      user: { id: 'DSN-001', role: 'dosen' },
      body: { old_password: 'OldPassword1', new_password: 'abcdefgh' },
    };
    const res = mockRes();
    await authController.changePassword(req, res, vi.fn());
    expect(res.status).toHaveBeenCalledWith(400);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd d:\Kavana\Backend-Kavana; npx vitest run tests/unit/changePasswordPolicy.test.js`
Expected: FAIL (`abcdef` previously passed `< 6` check and attempted DB query / returned wrong error).

- [ ] **Step 3: Implement `validateStrongPassword` in `authController.js` and `checkPassword` in `profile/page.jsx`**

In `Backend-Kavana/controllers/authController.js`: import `{ validateStrongPassword } from '../utils/passwordPolicy.js'` and replace `if (new_password.length < 6)` (lines 427–429) with:
```javascript
const passwordCheck = validateStrongPassword(new_password);
if (!passwordCheck.ok) {
  return res.status(400).json({ message: passwordCheck.message, failed: passwordCheck.failed });
}
```
In `Frontend-Kavana/src/app/dashboard/profile/page.jsx`: import `{ checkPassword } from '@/lib/credentials'` and replace `if (newPw.length < 6) { toast.error('Password minimal 6 karakter'); return; }` (line 185) with `const pwCheck = checkPassword(newPw); if (!pwCheck.ok) { toast.error('Password minimal 8 karakter, mengandung huruf besar dan angka'); return; }`.

- [ ] **Step 4: Run Backend tests and Frontend guard**

Run: `cd d:\Kavana\Backend-Kavana; npm test` and `cd d:\Kavana\Frontend-Kavana; npm run guard`
Expected: All Vitest suites PASS; `ui-guard` and `slop-check` PASS with 0 hits.

- [ ] **Step 5: Commit**

```powershell
git -C d:\Kavana\Backend-Kavana add controllers/authController.js tests/unit/changePasswordPolicy.test.js
git -C d:\Kavana\Backend-Kavana commit -m "fix(auth): enforce strong password policy on self-service password change (INC-015)"
git -C d:\Kavana\Frontend-Kavana add src/app/dashboard/profile/page.jsx
git -C d:\Kavana\Frontend-Kavana commit -m "fix(profile): align self-service password validation with 8-char policy (INC-015)"
```

---

### Task 2: Pembatasan Percobaan Login Sinkron per IP & Akun (`INC-019` / `TCC-FS18-06`)

**Files:**
- Modify: `d:\Kavana\Backend-Kavana\middleware\rateLimiter.js:1-146`
- Modify: `d:\Kavana\Backend-Kavana\index.js:43,163-189,259-278`
- Create: `d:\Kavana\Backend-Kavana\tests\api\authRateLimit.test.js`

**Interfaces:**
- Produces from `middleware/rateLimiter.js`:
  - `createLazyLimiter(factoryFn)`: synchronous Express `(req, res, next)` middleware that initializes `factoryFn()` once on first call and awaits it before `next()`, guaranteeing execution before route handlers.
  - `createLoginAttemptLimiter({ ipMax = 30, accountIpMax = 10, accountMax = 15, windowMs = 15 * 60 * 1000 })`: tracks normalized `identifier = String(req.body?.email || '').trim().toLowerCase()` + `req.ip`; blocks with `429` `{ error: { code: 'RATE_LIMITED', message, request_id } }` when any bucket exceeds its limit, and resets `(ip, identifier)` counter on HTTP `200` login response (`res.on('finish')`).

- [ ] **Step 1: Write the failing test in `Backend-Kavana/tests/api/authRateLimit.test.js`**

```javascript
import { describe, it, expect, beforeAll } from 'vitest';
import request from 'supertest';

let app;

beforeAll(async () => {
  process.env.NODE_ENV = 'development';
  process.env.JWT_SECRET ||= 'test-jwt-secret-kavana-32-characters';
  process.env.TURNSTILE_ENABLED = 'false';
  const mod = await import('../../index.js');
  app = mod.default;
});

describe('POST /api/auth/login brute-force rate limiting (INC-019)', () => {
  it('returns 429 RATE_LIMITED within 20 repeated failed attempts even with mixed-case email', async () => {
    const statuses = [];
    for (let i = 0; i < 20; i += 1) {
      const email = i % 2 === 0 ? 'BruteTarget@std.ulbi.ac.id' : ' brutetarget@std.ulbi.ac.id ';
      const res = await request(app)
        .post('/api/auth/login')
        .set('X-Forwarded-For', '203.0.113.50')
        .send({ email, password: 'WrongPassword123' });
      statuses.push(res.status);
    }
    expect(statuses).toContain(429);
  });

  it('does not lock out a different account from the same campus NAT IP after 10 failures on target A', async () => {
    for (let i = 0; i < 11; i += 1) {
      await request(app)
        .post('/api/auth/login')
        .set('X-Forwarded-For', '198.51.100.77')
        .send({ email: 'victimA@std.ulbi.ac.id', password: 'bad' });
    }
    const blockedA = await request(app)
      .post('/api/auth/login')
      .set('X-Forwarded-For', '198.51.100.77')
      .send({ email: 'victimA@std.ulbi.ac.id', password: 'bad' });
    const otherB = await request(app)
      .post('/api/auth/login')
      .set('X-Forwarded-For', '198.51.100.77')
      .send({ email: '' }); // reaches controller validation (400), not 429
    expect(blockedA.status).toBe(429);
    expect(otherB.status).toBe(400);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd d:\Kavana\Backend-Kavana; npx vitest run tests/api/authRateLimit.test.js`
Expected: FAIL (`statuses` contains no `429` because the async IIFE in `index.js` registered `authLimiter` after `authRoutes`).

- [ ] **Step 3: Implement `createLazyLimiter` & `createLoginAttemptLimiter` and mount synchronously in `index.js`**

In `Backend-Kavana/middleware/rateLimiter.js`: implement `createLazyLimiter(factory)` (memoizes the promise from `factory()`) and `createLoginAttemptLimiter()` using Redis sliding window when `isRedisAvailable()` is true or bounded TTL `Map` fallback in memory (keying `ip:${ip}` at limit `30`, `acct_ip:${ip}:${identifier}` at limit `10`, and `acct:${identifier}` at limit `15` per 15 minutes; setting `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset` headers; clearing `acct_ip` on `res.statusCode === 200`).
In `Backend-Kavana/index.js`: replace the `(async () => { ... })()` block (lines 164–188) with synchronous `app.use(...)` calls using `createLazyLimiter(createLoginAttemptLimiter)` on `/api/auth/login`, `createLazyLimiter(createAuthLimiter)` on `/api/auth/register`, `/api/auth/request-otp`, `/api/auth/verify-otp`, `/api/auth/reset-password`, `/api/auth/request-register-otp`, `/api/auth/verify-register-otp`, `createLazyLimiter(createAdminLimiter)` on `/api/admin` and `/api/developer`, and `createLazyLimiter(createGeneralLimiter)` on `/api/` — all placed **above** `app.use('/api/auth', authRoutes)`.

- [ ] **Step 4: Run Backend test suite**

Run: `cd d:\Kavana\Backend-Kavana; npm test`
Expected: PASS including `authRateLimit.test.js` and `app.test.js`.

- [ ] **Step 5: Commit**

```powershell
git -C d:\Kavana\Backend-Kavana add middleware/rateLimiter.js index.js tests/api/authRateLimit.test.js
git -C d:\Kavana\Backend-Kavana commit -m "fix(security): mount auth rate limiters before routes and throttle per account+IP (INC-019)"
```

---

### Task 3: Penutupan Jalan Pintas Otorisasi Admin pada Rute Dosen & Akademik (`INC-011` / `TCC-FS2-04`)

**Files:**
- Modify: `d:\Kavana\Backend-Kavana\middleware\role.js:6-49`
- Modify: `d:\Kavana\Backend-Kavana\middleware\policyRole.js:17-25`
- Modify: `d:\Kavana\Backend-Kavana\routes\kaprodiRoutes.js:9-21`
- Create: `d:\Kavana\Backend-Kavana\tests\unit\roleAuthorization.test.js`

**Interfaces:**
- Produces:
  - `requireRole(...roles)` in `middleware/role.js`: `developer` still passes all routes; `admin` ONLY passes when `'admin'` is explicitly listed in `roles` (no implicit inheritance to `dosen`, `koordinator`, `kaprodi`, `penguji`, or `mahasiswa`).
  - `ROLE_HIERARCHY.admin` in `middleware/policyRole.js`: `['admin']`.
  - `routes/kaprodiRoutes.js`: `GET /profile` remains `requireRole('kaprodi')`; read-only aggregate routes (`GET /stats`, `/activities`, `/mahasiswa`, `/dosen`, `/koordinator`, `/penguji`) explicitly declare `requireRole('kaprodi', 'admin')`.

- [ ] **Step 1: Write the failing test in `Backend-Kavana/tests/unit/roleAuthorization.test.js`**

```javascript
import { describe, it, expect, vi } from 'vitest';
import requireRole from '../../middleware/role.js';
import policyRequireRole, { getEffectiveRoles } from '../../middleware/policyRole.js';

function runMiddleware(mw, role) {
  const req = { user: { id: 0, role }, auth: { activeRole: role }, requestId: 'req-1' };
  const res = { status: vi.fn().mockReturnThis(), json: vi.fn().mockReturnThis() };
  const next = vi.fn();
  mw(req, res, next);
  return { res, next };
}

describe('Admin role boundary enforcement (INC-011)', () => {
  it('blocks admin from dosen, koordinator, penguji, mahasiswa, and developer routes', () => {
    for (const target of [
      ['dosen', 'koordinator', 'kaprodi'],
      ['koordinator'],
      ['penguji'],
      ['mahasiswa'],
      ['developer'],
      ['kaprodi'],
    ]) {
      const { res, next } = runMiddleware(requireRole(...target), 'admin');
      expect(next).not.toHaveBeenCalled();
      expect(res.status).toHaveBeenCalledWith(403);
    }
  });

  it('allows admin when explicitly listed in requireRole("kaprodi", "admin") or requireRole("admin")', () => {
    expect(runMiddleware(requireRole('admin'), 'admin').next).toHaveBeenCalledOnce();
    expect(runMiddleware(requireRole('kaprodi', 'admin'), 'admin').next).toHaveBeenCalledOnce();
  });

  it('restricts policyRole effective roles for admin to ["admin"]', () => {
    expect(getEffectiveRoles('admin')).toEqual(['admin']);
    expect(runMiddleware(policyRequireRole('dosen'), 'admin').res.status).toHaveBeenCalledWith(403);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd d:\Kavana\Backend-Kavana; npx vitest run tests/unit/roleAuthorization.test.js`
Expected: FAIL (`admin` previously bypassed `requireRole('dosen', 'koordinator', 'kaprodi')` and `ROLE_HIERARCHY.admin` contained 6 roles).

- [ ] **Step 3: Update `middleware/role.js`, `middleware/policyRole.js`, and `routes/kaprodiRoutes.js`**

In `Backend-Kavana/middleware/role.js`: delete lines 17–19 (`if (req.user.role === 'admin' && !roles.includes('developer')) { return next(); }`) and update top comment to reflect explicit `admin` scoping.
In `Backend-Kavana/middleware/policyRole.js`: change `admin: ['admin']` in `ROLE_HIERARCHY`.
In `Backend-Kavana/routes/kaprodiRoutes.js`: keep `GET /profile` as `requireRole('kaprodi')` (update comment) and set `requireRole('kaprodi', 'admin')` on `GET /stats`, `/activities`, `/mahasiswa`, `/dosen`, `/koordinator`, `/penguji`.

- [ ] **Step 4: Run Backend test suite**

Run: `cd d:\Kavana\Backend-Kavana; npm test`
Expected: All tests PASS.

- [ ] **Step 5: Commit**

```powershell
git -C d:\Kavana\Backend-Kavana add middleware/role.js middleware/policyRole.js routes/kaprodiRoutes.js tests/unit/roleAuthorization.test.js
git -C d:\Kavana\Backend-Kavana commit -m "fix(rbac): remove admin shortcut to dosen, koordinator, and mahasiswa routes (INC-011)"
```

---

### Task 4: Ketahanan Pool Koneksi MySQL & Respons Gagal-Cepat (`INC-010` / `TCC-FS19-01`)

**Files:**
- Modify: `d:\Kavana\Backend-Kavana\config\db.js:1-16`
- Modify: `d:\Kavana\Backend-Kavana\middleware\errorResponse.js:9-80`
- Modify: `d:\Kavana\Backend-Kavana\routes\healthRoutes.js:16-54`
- Create: `d:\Kavana\Backend-Kavana\tests\unit\dbErrorResilience.test.js`

**Interfaces:**
- Produces:
  - `ERROR_CODES.DATABASE_UNAVAILABLE = 'DATABASE_UNAVAILABLE'` and `isDatabaseUnavailableError(err)` in `middleware/errorResponse.js` matching `err.code` in `['ECONNREFUSED', 'ETIMEDOUT', 'PROTOCOL_CONNECTION_LOST', 'PROTOCOL_ENQUEUE_AFTER_FATAL_ERROR', 'EHOSTUNREACH', 'ENETUNREACH', 'ENOTFOUND', 'ER_CON_COUNT_ERROR']`, returning HTTP `503` `{ error: { code: 'DATABASE_UNAVAILABLE', message: 'Layanan basis data sedang tidak tersedia, silakan coba beberapa saat lagi', request_id } }`.
  - `POOL_CONFIG` exported from `config/db.js` with `port: Number(process.env.DB_PORT) || 3306`, `connectTimeout: Number(process.env.DB_CONNECT_TIMEOUT_MS) || 5000`, `enableKeepAlive: true`, `keepAliveInitialDelay: 10000`, `maxIdle: 10`, `idleTimeout: 60000`.
  - `GET /health` includes `checks.database_latency_ms` (`number | null`).

- [ ] **Step 1: Write the failing test in `Backend-Kavana/tests/unit/dbErrorResilience.test.js`**

```javascript
import { describe, it, expect, vi } from 'vitest';
import { globalErrorHandler, ERROR_CODES } from '../../middleware/errorResponse.js';
import { POOL_CONFIG } from '../../config/db.js';

describe('Database fail-fast configuration & 503 error mapping (INC-010)', () => {
  it('configures fail-fast connectTimeout and TCP keepAlive on MySQL pool', () => {
    expect(POOL_CONFIG.connectTimeout).toBeLessThanOrEqual(5000);
    expect(POOL_CONFIG.enableKeepAlive).toBe(true);
    expect(POOL_CONFIG.port).toBe(3306);
  });

  it('maps ECONNREFUSED and PROTOCOL_CONNECTION_LOST to 503 DATABASE_UNAVAILABLE without leaking internals', () => {
    for (const code of ['ECONNREFUSED', 'ETIMEDOUT', 'PROTOCOL_CONNECTION_LOST']) {
      const err = Object.assign(new Error(`connect ${code} 43.106.25.105:3306`), { code });
      const req = { requestId: 'req-db-1', method: 'GET', originalUrl: '/api/kaprodi/stats' };
      const res = { status: vi.fn().mockReturnThis(), json: vi.fn().mockReturnThis() };
      globalErrorHandler(err, req, res, vi.fn());
      expect(res.status).toHaveBeenCalledWith(503);
      expect(res.json).toHaveBeenCalledWith({
        error: {
          code: ERROR_CODES.DATABASE_UNAVAILABLE,
          message: 'Layanan basis data sedang tidak tersedia, silakan coba beberapa saat lagi',
          request_id: 'req-db-1',
        },
      });
    }
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd d:\Kavana\Backend-Kavana; npx vitest run tests/unit/dbErrorResilience.test.js`
Expected: FAIL (`POOL_CONFIG` is undefined and `globalErrorHandler` returns `500 INTERNAL_ERROR`).

- [ ] **Step 3: Implement `POOL_CONFIG` in `config/db.js`, `DATABASE_UNAVAILABLE` in `errorResponse.js`, and latency timing in `healthRoutes.js`**

Export `POOL_CONFIG` and pass it to `mysql.createPool(POOL_CONFIG)` in `Backend-Kavana/config/db.js`. Add `DATABASE_UNAVAILABLE` detection in `Backend-Kavana/middleware/errorResponse.js` (returning `503` with the standardized Indonesian message in all environments so host IPs never leak). Add `const dbStart = Date.now()` around `SELECT 1` in `Backend-Kavana/routes/healthRoutes.js` to set `checks.checks.database_latency_ms`.

- [ ] **Step 4: Run Backend test suite**

Run: `cd d:\Kavana\Backend-Kavana; npm test`
Expected: All tests PASS.

- [ ] **Step 5: Commit**

```powershell
git -C d:\Kavana\Backend-Kavana add config/db.js middleware/errorResponse.js routes/healthRoutes.js tests/unit/dbErrorResilience.test.js
git -C d:\Kavana\Backend-Kavana commit -m "fix(db): add fail-fast pool timeouts, TCP keep-alive, and 503 DB error mapping (INC-010)"
```

---

### Task 5: Konsistensi Penyimpanan Unggahan Berkas Proposal, Laporan, & Sidang (`INC-016` / `TCC-FS4-01`)

**Files:**
- Modify: `d:\Kavana\Backend-Kavana\config\env.js:67-88,152-168`
- Modify: `d:\Kavana\Backend-Kavana\Dockerfile:57-73`
- Modify: `d:\Kavana\Backend-Kavana\middleware\upload.js:1-69`
- Modify: `d:\Kavana\Backend-Kavana\utils\storage.js:14-43`
- Modify: `d:\Kavana\Backend-Kavana\utils\driveLink.js:1-20`
- Modify: `d:\Kavana\Backend-Kavana\routes\proposalRoutes.js:12-83`
- Modify: `d:\Kavana\Backend-Kavana\routes\reportRoutes.js:12-79`
- Modify: `d:\Kavana\Backend-Kavana\routes\sidangRoutes.js:30-66`
- Modify: `d:\Kavana\Backend-Kavana\controllers\mahasiswaController.js:16,303-306`
- Modify: `d:\Kavana\Backend-Kavana\controllers\sidangController.js:16,22-28,50-53`
- Modify: `d:\Kavana\Infra-Kavana\docker-compose.test.yml:46-72`
- Create: `d:\Kavana\Infra-Kavana\.env.test.example`
- Modify: `d:\Kavana\Infra-Kavana\.env.docker.example:48-54`
- Create: `d:\Kavana\Backend-Kavana\tests\unit\storageUploadFlow.test.js`

**Interfaces:**
- Produces:
  - `MAX_UPLOAD_BYTES = 10 * 1024 * 1024` and `validatePdfUpload(file) -> { ok: boolean, status?: number, message?: string }` in `middleware/upload.js` (checks non-empty buffer, `size <= MAX_UPLOAD_BYTES`, `.pdf` / `application/pdf`, and `%PDF-` header bytes `0x25 0x50 0x44 0x46 0x2D`).
  - `parseMultipart` aborts stream and returns `413` `{ message: 'Ukuran berkas melebihi batas maksimal 10 MB' }` when incoming file bytes exceed `MAX_UPLOAD_BYTES`.
  - `isValidUploadedStorageUrl(value)` and `assertDocumentUrl(value, fieldLabel)` in `utils/driveLink.js`: accepts valid `https://drive.google.com/drive...` links OR local `/uploads/...` / `${PUBLIC_BASE_URL}/uploads/...` URLs (when `STORAGE_DRIVER=local`) OR `https://storage.googleapis.com/${GCS_BUCKET_NAME}/...` URLs; keeps `assertGoogleDriveLink` alias delegating to `assertDocumentUrl` for backward compatibility with `tests/unit/driveLink.test.js` when `STORAGE_DRIVER` is unset.
  - `proposalRoutes.js` updates both `mahasiswa.file_proposal` and active `mahasiswa_track_enrollments.file_proposal`; `reportRoutes.js` updates existing `laporan_sidang` row or inserts a `submitted` row via `insertWithCustomId` when none exists yet.

- [ ] **Step 1: Write the failing test in `Backend-Kavana/tests/unit/storageUploadFlow.test.js`**

```javascript
import { describe, it, expect, beforeEach, afterEach } from 'vitest';
import os from 'os';
import path from 'path';
import fs from 'fs/promises';
import { uploadFile } from '../../utils/storage.js';
import { validatePdfUpload } from '../../middleware/upload.js';
import { assertDocumentUrl } from '../../utils/driveLink.js';

describe('Consistent local PDF storage & validation (INC-016)', () => {
  let tempDir;
  beforeEach(async () => {
    tempDir = await fs.mkdtemp(path.join(os.tmpdir(), 'kavana-upload-'));
    process.env.STORAGE_DRIVER = 'local';
    process.env.UPLOAD_DIR = tempDir;
    process.env.PUBLIC_BASE_URL = 'http://localhost:3200';
  });
  afterEach(async () => {
    delete process.env.STORAGE_DRIVER;
    delete process.env.UPLOAD_DIR;
    delete process.env.PUBLIC_BASE_URL;
    await fs.rm(tempDir, { recursive: true, force: true });
  });

  it('rejects non-PDF buffer disguised as .pdf and oversized files', () => {
    const fakePdf = { originalname: 'exploit.pdf', mimetype: 'application/pdf', buffer: Buffer.from('MZ-exe'), size: 6 };
    expect(validatePdfUpload(fakePdf)).toEqual(expect.objectContaining({ ok: false, status: 400 }));

    const tooBig = { originalname: 'huge.pdf', mimetype: 'application/pdf', buffer: Buffer.from('%PDF-1.7'), size: 11 * 1024 * 1024 };
    expect(validatePdfUpload(tooBig)).toEqual(expect.objectContaining({ ok: false, status: 413 }));

    const validPdf = { originalname: 'proposal.pdf', mimetype: 'application/pdf', buffer: Buffer.from('%PDF-1.7\n%%EOF'), size: 14 };
    expect(validatePdfUpload(validPdf).ok).toBe(true);
  });

  it('stores PDF locally and accepts generated URL in assertDocumentUrl', async () => {
    const validPdf = { originalname: 'proposal.pdf', mimetype: 'application/pdf', buffer: Buffer.from('%PDF-1.7\n%%EOF'), size: 14 };
    const url = await uploadFile(validPdf, 'proposals/MHS-001/proposal-1.pdf');
    expect(url).toBe('http://localhost:3200/uploads/proposals/MHS-001/proposal-1.pdf');
    expect(assertDocumentUrl(url, 'Link proposal')).toBeNull();
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd d:\Kavana\Backend-Kavana; npx vitest run tests/unit/storageUploadFlow.test.js`
Expected: FAIL (`validatePdfUpload` and `assertDocumentUrl` are not exported).

- [ ] **Step 3: Implement storage validation, route persistence, Dockerfile permissions, and `docker-compose.test.yml` local driver**

1. Update `Backend-Kavana/middleware/upload.js` (`MAX_UPLOAD_BYTES`, stream byte limit in `parseMultipart`, `validatePdfUpload`).
2. Update `Backend-Kavana/utils/storage.js` so `UPLOAD_DIR` and `LOCAL_PUBLIC_BASE` read `process.env` dynamically per call (not frozen at module load) so env changes in tests/containers take effect reliably.
3. Update `Backend-Kavana/utils/driveLink.js` (`assertDocumentUrl` allowing Google Drive + local `/uploads/` when `isLocalStorage()` + `https://storage.googleapis.com/${GCS_BUCKET_NAME}/...`), and wire `mahasiswaController.js` & `sidangController.js` to `assertDocumentUrl`.
4. Update `Backend-Kavana/routes/proposalRoutes.js`, `reportRoutes.js`, and `sidangRoutes.js` to call `validatePdfUpload(req.file)` and persist `fileUrl` cleanly (`mahasiswa` + active `mahasiswa_track_enrollments` in `proposalRoutes.js`; `UPDATE` or `insertWithCustomId('laporan_sidang', ...)` in `reportRoutes.js`).
5. Add optional `STORAGE_DRIVER`, `UPLOAD_DIR`, `PUBLIC_BASE_URL`, `LOCAL_FILES_BASE_URL` to `Backend-Kavana/config/env.js` and pre-create `RUN mkdir -p /app/uploads && chown -R kavana:nodejs /app/uploads` before `USER kavana` in `Backend-Kavana/Dockerfile`.
6. In `Infra-Kavana/docker-compose.test.yml`: set `context: ${BACKEND_CONTEXT:-../Backend-Kavana}`, `env_file` `required: false`, add `STORAGE_DRIVER=local`, `UPLOAD_DIR=/app/uploads`, `PUBLIC_BASE_URL=http://localhost:3200`, `JWT_SECRET`, `BETTER_AUTH_SECRET`, `TURNSTILE_ENABLED=false`, and mount `uploads-test:/app/uploads`; create `Infra-Kavana/.env.test.example` and document storage vars in `Infra-Kavana/.env.docker.example`.

- [ ] **Step 4: Run Backend tests and validate Compose config**

Run: `cd d:\Kavana\Backend-Kavana; npm test` and `docker compose -f d:\Kavana\Infra-Kavana\docker-compose.test.yml config --quiet`
Expected: All Vitest tests (including `driveLink.test.js` and `storageUploadFlow.test.js`) PASS; `docker compose config` exits `0`.

- [ ] **Step 5: Commit**

```powershell
git -C d:\Kavana\Backend-Kavana add config/env.js Dockerfile middleware/upload.js utils/storage.js utils/driveLink.js routes/proposalRoutes.js routes/reportRoutes.js routes/sidangRoutes.js controllers/mahasiswaController.js controllers/sidangController.js tests/unit/storageUploadFlow.test.js
git -C d:\Kavana\Backend-Kavana commit -m "fix(storage): unify local/GCS PDF upload validation and DB persistence (INC-016)"
git -C d:\Kavana\Infra-Kavana add docker-compose.test.yml .env.test.example .env.docker.example
git -C d:\Kavana\Infra-Kavana commit -m "fix(test-stack): configure consistent local file storage on backend-test (INC-016)"
```

---

### Task 6: Pengaturan `repeat_access_scope` & Penamaan Jadwal Proyek (`INC-017` & `INC-022` / `TCC-FS10-05` & `TCC-FS10-04`)

**Files:**
- Modify: `d:\Kavana\Backend-Kavana\controllers\jadwalController.js:6-254`
- Modify: `d:\Kavana\Frontend-Kavana\src\app\dashboard\koordinator\kelola-periode\page.jsx:30-560`
- Create: `d:\Kavana\Backend-Kavana\tests\unit\jadwalRepeatScope.test.js`

**Interfaces:**
- Produces in `controllers/jadwalController.js`:
  - `VALID_REPEAT_ACCESS_SCOPES = ['none', 'same_jalur_only', 'cross_jalur_allowed']`
  - `resolveRepeatAccessScope(value) -> { ok: boolean, value?: string, message?: string }`: `undefined | null | ''` defaults to `'same_jalur_only'`; valid enum returns `{ ok: true, value }`; anything else returns `{ ok: false, message: 'repeat_access_scope harus none, same_jalur_only, atau cross_jalur_allowed' }` (`400` in `create` & `update`).
  - `list` and `getActive` include `repeat_access_scope` in `SELECT`; `create` and `update` persist `repeat_access_scope`.
- Produces in `kelola-periode/page.jsx`:
  - `REPEAT_SCOPE_OPTIONS` (`same_jalur_only`: `'Jalur yang sama saja'`, `cross_jalur_allowed`: `'Lintas jalur (Regular ke RPL)'`, `none`: `'Tidak menerima mengulang'`), table column/sub-label, form `<select name="repeat_access_scope">`, and schedule name placeholder `"Contoh: Proyek 1 Semester Ganjil 2026/2027"` + hint clarifying schedule scope is based on `semester` & `jalur` (no `"Angkatan"` wording).

- [ ] **Step 1: Write the failing test in `Backend-Kavana/tests/unit/jadwalRepeatScope.test.js`**

```javascript
import { describe, it, expect, vi } from 'vitest';
import jadwalController, { resolveRepeatAccessScope } from '../../controllers/jadwalController.js';

describe('jadwalController repeat_access_scope validation (INC-017)', () => {
  it('defaults omitted repeat_access_scope to same_jalur_only and rejects invalid enum', () => {
    expect(resolveRepeatAccessScope(undefined)).toEqual({ ok: true, value: 'same_jalur_only' });
    expect(resolveRepeatAccessScope('none')).toEqual({ ok: true, value: 'none' });
    expect(resolveRepeatAccessScope('cross_jalur_allowed')).toEqual({ ok: true, value: 'cross_jalur_allowed' });
    expect(resolveRepeatAccessScope('all').ok).toBe(false);
  });

  it('returns 400 from create and update when repeat_access_scope is invalid', async () => {
    const res = { status: vi.fn().mockReturnThis(), json: vi.fn().mockReturnThis() };
    await jadwalController.create(
      {
        user: { id: 'DSN-001' },
        body: {
          nama: 'Proyek 1 Semester Genap 2026/2027',
          tipe: 'proyek',
          semester: 2,
          jalur_scope: 'both',
          repeat_access_scope: 'invalid_scope',
          start_date: '2026-09-01',
          end_date: '2026-12-31',
        },
      },
      res,
      vi.fn()
    );
    expect(res.status).toHaveBeenCalledWith(400);
    expect(res.json).toHaveBeenCalledWith(
      expect.objectContaining({ message: 'repeat_access_scope harus none, same_jalur_only, atau cross_jalur_allowed' })
    );
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd d:\Kavana\Backend-Kavana; npx vitest run tests/unit/jadwalRepeatScope.test.js`
Expected: FAIL (`resolveRepeatAccessScope` is not exported and `jadwalController.create` ignores `repeat_access_scope`).

- [ ] **Step 3: Implement `repeat_access_scope` in `jadwalController.js` and `kelola-periode/page.jsx` (plus `INC-022` naming fix)**

Update `Backend-Kavana/controllers/jadwalController.js` (`SELECT` columns in `list` & `getActive`, validation + `INSERT` in `create`, validation + `UPDATE` in `update`).
Update `Frontend-Kavana/src/app/dashboard/koordinator/kelola-periode/page.jsx`: add `repeat_access_scope: 'same_jalur_only'` to `EMPTY_FORM`, `normalizePeriode`, `openEditModal`, `handleSubmit` payload, table display, and modal `<Field label="Akses Mengulang">`; replace `placeholder="Contoh: Proyek 1 Angkatan 24"` (line 440) with `placeholder="Contoh: Proyek 1 Semester Ganjil 2026/2027"` and add `hint="Gunakan nama berbasis proyek/internship dan tahun akademik (cakupan mahasiswa ditentukan oleh Semester dan Jalur, bukan angkatan)."` on `Nama Periode`.

- [ ] **Step 4: Run Backend tests and Frontend guard**

Run: `cd d:\Kavana\Backend-Kavana; npm test` and `cd d:\Kavana\Frontend-Kavana; npm run guard`
Expected: All Backend tests PASS; Frontend `guard` exits `0`.

- [ ] **Step 5: Commit**

```powershell
git -C d:\Kavana\Backend-Kavana add controllers/jadwalController.js tests/unit/jadwalRepeatScope.test.js
git -C d:\Kavana\Backend-Kavana commit -m "feat(jadwal): validate and persist repeat_access_scope on jadwal_proyek (INC-017)"
git -C d:\Kavana\Frontend-Kavana add src/app/dashboard/koordinator/kelola-periode/page.jsx
git -C d:\Kavana\Frontend-Kavana commit -m "fix(periode): add repeat_access_scope control and clarify semester-based naming (INC-017, INC-022)"
```

---

### Task 7: Proteksi Peran Developer pada `/dashboard/developer/*` Termasuk `ui-kit` (`INC-018` / `TCC-FS16-02`)

**Files:**
- Create: `d:\Kavana\Frontend-Kavana\src\app\dashboard\developer\layout.jsx`
- Create: `d:\Kavana\Frontend-Kavana\tests\unit\qa-v2-1-fixes.spec.js`

**Interfaces:**
- Consumes: `AuthGuard` from `@/components/auth/auth-guard` (without modifying `auth-guard.jsx`!).
- Produces: `DeveloperSectionLayout({ children })` in `src/app/dashboard/developer/layout.jsx` rendering `<AuthGuard allowedRoles={['developer']}>{children}</AuthGuard>`, redirecting any authenticated non-`developer` role (`mahasiswa`, `dosen`, `koordinator`, `kaprodi`, `admin`, `penguji`) to `ROLE_DASHBOARD_ROUTE[role]` before accessing `/dashboard/developer/ui-kit` or any sibling developer page.

- [ ] **Step 1: Write the failing Playwright unit test in `Frontend-Kavana/tests/unit/qa-v2-1-fixes.spec.js`**

```javascript
const { test, expect } = require('@playwright/test');
const fs = require('node:fs');
const path = require('node:path');

const ROOT = path.resolve(__dirname, '../..');

test.describe('QA v2.1 Remediations — Structural & Unit Contracts', () => {
  test('INC-018: /dashboard/developer/layout.jsx enforces AuthGuard allowedRoles for developer only', () => {
    const layoutPath = path.join(ROOT, 'src/app/dashboard/developer/layout.jsx');
    expect(fs.existsSync(layoutPath)).toBe(true);
    const source = fs.readFileSync(layoutPath, 'utf8');
    expect(source).toContain('AuthGuard');
    expect(source).toContain("'developer'");
    expect(source).toMatch(/allowedRoles=\{(?:DEVELOPER_ROLES|\['developer'\])\}/);
  });

  test('INC-017 & INC-022: kelola-periode exposes repeat_access_scope and drops Angkatan placeholder', () => {
    const pagePath = path.join(ROOT, 'src/app/dashboard/koordinator/kelola-periode/page.jsx');
    const source = fs.readFileSync(pagePath, 'utf8');
    expect(source).toContain('repeat_access_scope');
    expect(source).toContain('cross_jalur_allowed');
    expect(source).not.toContain('Proyek 1 Angkatan 24');
  });
});
```

- [ ] **Step 2: Run Playwright unit test to verify it fails**

Run: `cd d:\Kavana\Frontend-Kavana; npx playwright test tests/unit/qa-v2-1-fixes.spec.js --project=unit`
Expected: FAIL (`src/app/dashboard/developer/layout.jsx` does not exist).

- [ ] **Step 3: Create `Frontend-Kavana/src/app/dashboard/developer/layout.jsx`**

```jsx
import { AuthGuard } from '@/components/auth/auth-guard';

const DEVELOPER_ROLES = ['developer'];

export default function DeveloperSectionLayout({ children }) {
  return <AuthGuard allowedRoles={DEVELOPER_ROLES}>{children}</AuthGuard>;
}
```

- [ ] **Step 4: Run Playwright unit test and `npm run guard`**

Run: `cd d:\Kavana\Frontend-Kavana; npm run guard; npx playwright test tests/unit/qa-v2-1-fixes.spec.js --project=unit`
Expected: PASS with 0 guard/slop violations.

- [ ] **Step 5: Commit**

```powershell
git -C d:\Kavana\Frontend-Kavana add src/app/dashboard/developer/layout.jsx tests/unit/qa-v2-1-fixes.spec.js
git -C d:\Kavana\Frontend-Kavana commit -m "fix(auth): restrict /dashboard/developer/* routes including ui-kit to developer role (INC-018)"
```

---

### Task 8: Perluasan Rentang Angkatan pada Registrasi Mahasiswa (`INC-021` / `TCC-FS1-08`)

**Files:**
- Create: `d:\Kavana\Frontend-Kavana\src\lib\angkatan.js`
- Modify: `d:\Kavana\Frontend-Kavana\src\app\register\page.jsx:38-45,149-160,213`
- Modify: `d:\Kavana\Frontend-Kavana\tests\unit\qa-v2-1-fixes.spec.js`
- Modify: `d:\Kavana\Backend-Kavana\controllers\authController.js:43-76`
- Modify: `d:\Kavana\Backend-Kavana\controllers\otpController.js:146-175`
- Create: `d:\Kavana\Backend-Kavana\tests\unit\registerAngkatan.test.js`

**Interfaces:**
- Produces in `Frontend-Kavana/src/lib/angkatan.js`:
  - `REGISTER_ANGKATAN_SPAN = 8` (8 consecutive cohorts: `newestAngkatan` down to `newestAngkatan - 7`, where `newestAngkatan = month >= 10 ? year : year - 1`)
  - `getRegisterAngkatanOptions(now = new Date()) -> string[]`
- Produces in `Backend-Kavana/controllers/authController.js` & `otpController.js`:
  - `validateRegisterAngkatan(angkatan, now = new Date()) -> { ok: boolean, value: number | null, message?: string }`: accepts integer years in `[currentYear - 10, currentYear + 1]`; rejects out-of-range or non-numeric strings with HTTP `400`.

- [ ] **Step 1: Write failing tests in `Backend-Kavana/tests/unit/registerAngkatan.test.js` and `Frontend-Kavana/tests/unit/qa-v2-1-fixes.spec.js`**

In `Backend-Kavana/tests/unit/registerAngkatan.test.js`: assert `registerMahasiswa` accepts legacy cohort `2020` (within 10-year window) up to email/DB check and rejects `1990` or `'abc'` with `400`.
In `Frontend-Kavana/tests/unit/qa-v2-1-fixes.spec.js`: import `getRegisterAngkatanOptions` from `../../src/lib/angkatan.js` and assert `getRegisterAngkatanOptions(new Date('2026-12-01'))` returns `['2026', '2025', '2024', '2023', '2022', '2021', '2020', '2019']` (8 cohorts instead of 4).

- [ ] **Step 2: Run tests to verify they fail**

Run: `cd d:\Kavana\Backend-Kavana; npx vitest run tests/unit/registerAngkatan.test.js` and `cd d:\Kavana\Frontend-Kavana; npx playwright test tests/unit/qa-v2-1-fixes.spec.js --project=unit`
Expected: FAIL (`src/lib/angkatan.js` does not exist; `registerMahasiswa` does not validate `angkatan` bounds).

- [ ] **Step 3: Implement `src/lib/angkatan.js`, wire `register/page.jsx`, and validate `angkatan` in `authController.js` & `otpController.js`**

Create `Frontend-Kavana/src/lib/angkatan.js` (CommonJS/ESM compatible ESM export `export const REGISTER_ANGKATAN_SPAN = 8; export function getRegisterAngkatanOptions(now = new Date()) { ... }`), replace local `getAngkatanOptions` in `Frontend-Kavana/src/app/register/page.jsx` with `getRegisterAngkatanOptions`, and add `validateRegisterAngkatan` check in `Backend-Kavana/controllers/authController.js` (`registerMahasiswa`) and `Backend-Kavana/controllers/otpController.js` (`requestRegisterOTP`).

- [ ] **Step 4: Run Backend tests, Frontend guard, and Playwright unit tests**

Run: `cd d:\Kavana\Backend-Kavana; npm test` and `cd d:\Kavana\Frontend-Kavana; npm run guard; npx playwright test tests/unit/qa-v2-1-fixes.spec.js --project=unit`
Expected: All PASS.

- [ ] **Step 5: Commit**

```powershell
git -C d:\Kavana\Backend-Kavana add controllers/authController.js controllers/otpController.js tests/unit/registerAngkatan.test.js
git -C d:\Kavana\Backend-Kavana commit -m "fix(auth): validate expanded angkatan range on student registration (INC-021)"
git -C d:\Kavana\Frontend-Kavana add src/lib/angkatan.js src/app/register/page.jsx tests/unit/qa-v2-1-fixes.spec.js
git -C d:\Kavana\Frontend-Kavana commit -m "fix(register): expand angkatan selector to 8 academic cohorts for senior students (INC-021)"
```

---

### Task 9: Optimasi Ukuran Bundel JavaScript Halaman Login & Dashboard Kaprodi (`INC-012` / `TCC-FS17-03`)

**Files:**
- Modify: `d:\Kavana\Frontend-Kavana\next.config.mjs:1-14`
- Modify: `d:\Kavana\Frontend-Kavana\src\app\login\page.jsx:1-536`
- Create: `d:\Kavana\Frontend-Kavana\src\app\dashboard\kaprodi\kaprodi-angkatan-chart.jsx`
- Modify: `d:\Kavana\Frontend-Kavana\src\app\dashboard\kaprodi\page.jsx:7-16,178-198`
- Modify: `d:\Kavana\Frontend-Kavana\tests\unit\qa-v2-1-fixes.spec.js`

**Interfaces:**
- Produces:
  - `src/app/login/page.jsx`: zero imports of `zod`, `@hookform/resolvers/zod`, `react-hook-form`, or `framer-motion`; preserves identical DOM tags, CSS classes, `data-testid="login-email"`, `data-testid="login-password"`, `data-testid="login-submit"`, `data-testid="developer-device-section"`, `data-testid="turnstile-fallback"`, and exact Indonesian validation messages (`'Email atau NPM wajib diisi'`, `'Masukkan email yang valid atau NPM (angka)'`, `'Password wajib diisi'`).
  - `src/app/dashboard/kaprodi/kaprodi-angkatan-chart.jsx`: default export `KaprodiAngkatanChart({ data })` rendering the exact 240px `ResponsiveContainer` + `BarChart` previously inline at `kaprodi/page.jsx:178-197`, loaded via `dynamic(() => import('./kaprodi-angkatan-chart'), { ssr: false })` in `kaprodi/page.jsx`.
  - `next.config.mjs`: `experimental: { optimizePackageImports: ['lucide-react', 'recharts', 'framer-motion'] }`.

- [ ] **Step 1: Add bundle-hygiene assertions to `Frontend-Kavana/tests/unit/qa-v2-1-fixes.spec.js`**

Add tests asserting that `src/app/login/page.jsx` does not import `zod`, `@hookform/resolvers`, `react-hook-form`, or `framer-motion`, and that `src/app/dashboard/kaprodi/page.jsx` does not directly import `recharts` (uses `next/dynamic` instead).

- [ ] **Step 2: Run Playwright unit test to verify it fails**

Run: `cd d:\Kavana\Frontend-Kavana; npx playwright test tests/unit/qa-v2-1-fixes.spec.js --project=unit`
Expected: FAIL (`login/page.jsx` imports `zod`, `react-hook-form`, `framer-motion`; `kaprodi/page.jsx` imports `recharts` statically).

- [ ] **Step 3: Refactor `login/page.jsx`, split `kaprodi-angkatan-chart.jsx` with `next/dynamic`, and update `next.config.mjs`**

1. In `Frontend-Kavana/src/app/login/page.jsx`: replace `useForm`/`zodResolver`/`loginSchema` with controlled `values` (`{ identifier: '', password: '' }`), `touched`, and `fieldErrors` validated via `validateEmail` & `validateNPM` from `@/lib/validators` (on blur when touched, on change after touched, and on submit), and replace `<motion.div initial={{ opacity: 0, y: 12 }} animate={{ opacity: 1, y: 0 }}>` with a standard `<div>` preserving layout and reduced-motion safety.
2. Create `Frontend-Kavana/src/app/dashboard/kaprodi/kaprodi-angkatan-chart.jsx` and load it via `next/dynamic` (`ssr: false`, lightweight `<div className="h-[240px] w-full animate-pulse rounded-lg bg-[var(--surface-sunken)]" />` fallback) in `kaprodi/page.jsx` while keeping the `data-testid="kaprodi-cohort-companion-table"` table rendered synchronously below it.
3. Add `experimental: { optimizePackageImports: ['lucide-react', 'recharts', 'framer-motion'] }` in `Frontend-Kavana/next.config.mjs`.

- [ ] **Step 4: Run `npm run guard`, Playwright unit tests, and `npm run build` to verify JS chunk reduction**

Run: `cd d:\Kavana\Frontend-Kavana; npm run guard; npx playwright test --project=unit; npm run build`
Expected: `guard` exits `0`, all unit tests PASS, `next build` succeeds, and inspect `.next` route chunks for `/login` and `/dashboard/kaprodi` to record the exact post-optimization KB figures for Sheet 07/11/12.

- [ ] **Step 5: Commit**

```powershell
git -C d:\Kavana\Frontend-Kavana add next.config.mjs src/app/login/page.jsx src/app/dashboard/kaprodi/kaprodi-angkatan-chart.jsx src/app/dashboard/kaprodi/page.jsx tests/unit/qa-v2-1-fixes.spec.js
git -C d:\Kavana\Frontend-Kavana commit -m "perf(bundle): drop zod/rhf/motion from login and lazy-load kaprodi recharts (INC-012)"
```

---

### Task 10: Otomasi Cadangan Basis Data Harian & Uji Restore (`INC-020` / `TCC-FS19-05`)

**Files:**
- Create: `d:\Kavana\Infra-Kavana\scripts\db-backup.sh`
- Create: `d:\Kavana\Infra-Kavana\scripts\db-restore-verify.sh`
- Modify: `d:\Kavana\Infra-Kavana\docker-compose.backend.yml:20-68`
- Modify: `d:\Kavana\Infra-Kavana\Makefile:1-110`
- Modify: `d:\Kavana\Infra-Kavana\.env.docker.example`

**Interfaces:**
- Produces:
  - `Infra-Kavana/scripts/db-backup.sh`: POSIX `sh`/`bash` script reading `DB_HOST`, `DB_PORT` (`3306`), `DB_USER`, `DB_PASSWORD`, `DB_NAME` (`bimbingan_online`), `BACKUP_DIR` (`/backups`), `BACKUP_RETENTION_DAYS` (`14`); runs `mysqldump --single-transaction --routines --triggers --events --set-gtid-purged=OFF`, compresses to `kavana_${DB_NAME}_YYYYMMDD_HHMMSS.sql.gz`, writes `.sha256` checksum, verifies non-empty gzip integrity (`gzip -t`), and prunes backups older than `BACKUP_RETENTION_DAYS`.
  - `Infra-Kavana/scripts/db-restore-verify.sh`: verifies `.sha256` + `gzip -t`, creates temporary schema `${VERIFY_DB_NAME:-bimbingan_online_restore_check}` on target test/staging MySQL (`DB_VERIFY_HOST` defaulting to `127.0.0.1` port `3307` — refuses production host unless `ALLOW_RESTORE_ON_HOST=1`), streams `gunzip -c` into `mysql`, asserts table count `>= 25` and `SELECT COUNT(*) FROM role` succeeds, then drops the scratch schema cleanly.
  - `docker-compose.backend.yml`: adds `db-backup` service (`mysql:8.0`, `profiles: ["backup"]`, mounts `./scripts:/scripts:ro` and `db-backups:/backups`, runs daily cron `BACKUP_CRON_SCHEDULE` default `0 2 * * *`), plus updates `backend.build.context` to `${BACKEND_CONTEXT:-../Backend-Kavana}`.
  - `Makefile`: adds `db-backup` and `db-restore-test` phony targets.

- [ ] **Step 1: Verify `Infra-Kavana/scripts/db-backup.sh` and `db-restore-verify.sh` do not exist yet**

Run: `Test-Path d:\Kavana\Infra-Kavana\scripts\db-backup.sh`
Expected: `False`.

- [ ] **Step 2: Implement `scripts/db-backup.sh`, `scripts/db-restore-verify.sh`, `docker-compose.backend.yml` backup service, and `Makefile` targets**

Write `Infra-Kavana/scripts/db-backup.sh` and `Infra-Kavana/scripts/db-restore-verify.sh` with LF line endings (`\n`, critical for Linux containers on Windows!), update `Infra-Kavana/docker-compose.backend.yml`, `Makefile`, and `.env.docker.example`.

- [ ] **Step 3: Verify Compose config and execute live backup + restore drill on Docker `db-test` (if Docker daemon is running) or syntax/dry-run check**

Run:
1. `docker compose -f d:\Kavana\Infra-Kavana\docker-compose.backend.yml --env-file d:\Kavana\Infra-Kavana\.env.docker.example --profile backup config --quiet`
2. Check Docker availability (`docker info`); if running, boot `db-test` (`docker compose -f d:\Kavana\Infra-Kavana\docker-compose.test.yml up -d db-test`), run `db-backup.sh` and `db-restore-verify.sh` inside a `mysql:8.0` container against `db-test`, and record the exact table count & duration as evidence for `TCC-FS19-05` / `INC-020` (and also verify `backend-test` `/health` + upload for `TCC-FS4-01` & `TCC-FS19-01`!).

- [ ] **Step 4: Commit**

```powershell
git -C d:\Kavana\Infra-Kavana add scripts/db-backup.sh scripts/db-restore-verify.sh docker-compose.backend.yml Makefile .env.docker.example
git -C d:\Kavana\Infra-Kavana commit -m "feat(ops): add scheduled daily MySQL backup service and automated restore verification (INC-020)"
```

---

### Task 11: Sinkronisasi Generator `Test-Kavana/docs/qa` ke v2.1 & Pembaruan Hasil Verifikasi pada Workbook QA

**Files:**
- Modify: `d:\Kavana\Test-Kavana\docs\qa\qa_data.py`
- Modify: `d:\Kavana\Test-Kavana\docs\qa\qa_data2.py`
- Modify: `d:\Kavana\Test-Kavana\docs\qa\qa_data3.py`
- Modify: `d:\Kavana\Test-Kavana\docs\qa\qa_build.py`
- Modify: `d:\Kavana\Test-Kavana\docs\qa\README.md`
- Create: `d:\Kavana\Test-Kavana\docs\qa\test_qa_workbook.py`
- Modify: `d:\Kavana\Test-Kavana\docs\qa\LAPORAN-QA-KAVANA-ISO-29119-3.xlsx`
- Modify: `d:\Kavana\LAPORAN-QA-KAVANA-ISO-29119-3_v2.1.xlsx`

**Interfaces:**
- Produces:
  - `qa_data.py`, `qa_data2.py`, `qa_data3.py`: synced with all v2.1 structural additions (`00-Informasi Dokumen` sections 5 & 6 + version history entry `2.2` / `2.1` remediation update dated `2026-12-01`, `07-Kasus-Uji` 12th column `Bukti (berkas)`, `11-Log-Eksekusi` 6th column `Tanggal dan jam (isi)`, `12-Laporan-Insiden` 11th column `Tanggal ditemukan (isi)`), plus updated `Hasil aktual`, `Status`, `Bukti (berkas)`, and `Tindak lanjut` **exclusively** for the remediated incidents (`INC-010`..`INC-012`, `INC-015`..`INC-022`) and their 10 associated test cases (`TCC-FS1-08`, `TCC-FS1-10`, `TCC-FS2-04`, `TCC-FS4-01`, `TCC-FS10-05`, `TCC-FS16-02`, `TCC-FS17-03`, `TCC-FS18-06`, `TCC-FS19-01`, `TCC-FS19-05`), plus recalculated summary text in Sheets `10`, `11`, `13`, `14`, and `15`.
  - Honest ISO 29119-3 status rule: every code/config fix verified by automated test or local Docker drill transitions its test case to `Lulus` and incident to `Closed` with the exact test file / build measurement cited in `Bukti (berkas)` & `Tindak lanjut`; if Docker daemon is unavailable locally for live container execution on `INC-010`/`INC-020` or production cron activation remains pending on remote host `43.106.25.105`, record the exact automated test/script verification honestly in `Tindak lanjut` and `14-Penyelesaian` residual risks.
  - `qa_build.py`: generates `build.jsonl` with dynamic Excel formulas (`=COUNTIF(...)`, `=COUNTIFS(...)`, `=SUM(...)`, `=IF(...)`) on `17-Dashboard`, runs `gridcraft-cli.exe` when installed, and otherwise updates `LAPORAN-QA-KAVANA-ISO-29119-3_v2.1.xlsx` (as template preserving charts, styles, conditional formatting, freeze panes, and print layout) via `openpyxl` and writes both `Test-Kavana/docs/qa/LAPORAN-QA-KAVANA-ISO-29119-3.xlsx` and `d:\Kavana\LAPORAN-QA-KAVANA-ISO-29119-3_v2.1.xlsx`.

- [ ] **Step 1: Write the failing verification script `Test-Kavana/docs/qa/test_qa_workbook.py`**

Create `test_qa_workbook.py` asserting on both `d:\Kavana\LAPORAN-QA-KAVANA-ISO-29119-3_v2.1.xlsx` and `Test-Kavana/docs/qa/LAPORAN-QA-KAVANA-ISO-29119-3.xlsx`:
1. All 18 sheets exist in identical order.
2. `17-Dashboard` cells `B8:F30` and `B35:D37` contain live Excel formulas (`=COUNTIF`, `=COUNTIFS`, `=SUM`, `=IF`).
3. `07-Kasus-Uji` has 162 test cases (`R6..R167`), 12 columns (`L5 == 'Bukti (berkas)'`), and **exactly 69** rows with `Status == 'Belum dieksekusi'` (proving zero out-of-scope test cases were touched!).
4. Every code-remediated test case (`TCC-FS1-08`, `TCC-FS1-10`, `TCC-FS2-04`, `TCC-FS4-01`, `TCC-FS10-05`, `TCC-FS16-02`, `TCC-FS17-03`, `TCC-FS18-06`, `TCC-FS19-01`, `TCC-FS19-05`) has non-empty `Bukti (berkas)` and updated `Hasil aktual` matching real test results, and the two workbooks (`root` and `Test-Kavana/docs/qa`) have 0 cell diffs.

- [ ] **Step 2: Run `test_qa_workbook.py` to verify it fails**

Run: `python d:\Kavana\Test-Kavana\docs\qa\test_qa_workbook.py`
Expected: FAIL (`Test-Kavana/docs/qa/LAPORAN-QA-KAVANA-ISO-29119-3.xlsx` is still at v2.0 with 158+ cell diffs against `v2.1.xlsx`, and remediated cases still show `Gagal`).

- [ ] **Step 3: Update `qa_data.py`, `qa_data2.py`, `qa_data3.py`, `qa_build.py`, and `README.md`, then run `qa_build.py`**

Update the Python data modules with the exact verified outcomes and evidence paths from Tasks 1–10, add the `openpyxl` template-preserving sync builder to `qa_build.py`, and execute `python d:\Kavana\Test-Kavana\docs\qa\qa_build.py`.

- [ ] **Step 4: Run `test_qa_workbook.py` to verify 0 diffs and 100% formula/scope integrity**

Run: `python d:\Kavana\Test-Kavana\docs\qa\test_qa_workbook.py`
Expected: PASS (`0 cell diffs`, `162 total`, `69 Belum dieksekusi` preserved untouched, all `17-Dashboard` formulas intact, charts preserved).

- [ ] **Step 5: Commit in `Test-Kavana` and `Docs-Kavana`**

```powershell
git -C d:\Kavana\Test-Kavana add docs/qa/qa_data.py docs/qa/qa_data2.py docs/qa/qa_data3.py docs/qa/qa_build.py docs/qa/README.md docs/qa/test_qa_workbook.py docs/qa/LAPORAN-QA-KAVANA-ISO-29119-3.xlsx
git -C d:\Kavana\Test-Kavana commit -m "docs(qa): sync generator to v2.1 formulas and record verified remediation results"
git -C d:\Kavana\Docs-Kavana add Test-Kavana/specs/2026-12-01-qa-v2-1-remediation-design.md Test-Kavana/plans/2026-12-01-qa-v2-1-remediation-plan.md
git -C d:\Kavana\Docs-Kavana commit -m "docs(qa): add design spec and implementation plan for QA v2.1 remediation"
```
