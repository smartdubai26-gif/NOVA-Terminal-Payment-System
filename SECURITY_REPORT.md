# NOVA Terminal Payment System (NTPS) — Security Audit Report
# تقرير الفحص الأمني

**Date / التاريخ:** 2026-12-31
**Scope / النطاق:** Frontend (React/Vite), Supabase schema + migrations + edge functions, TRON withdrawal worker (`ntps-tron-worker`), CI/CD, deployment configuration.
**Branch used for fixes / الفرع المستخدم للإصلاحات:** `security-audit-hardening`

---

## 1) Executive Summary / الملخص التنفيذي

The system shows a **strong overall security posture** for a crypto payment platform: Row-Level Security on every table, server-side RBAC, server-side TOTP 2FA with lockout, AES-256-GCM encrypted hot-wallet key handling, fail-closed AML screening, destination-trust (TOCTOU) gates, and duplicate-payout guards.

نظام له **مناعة أمنية قوية بشكل عام**: كل الجداول محمية بـ RLS، صلاحيات إدارية على الخادم (RBAC)، تحقق 2FA (TOTP) على الخادم مع قفل بعد 5 محاولات، مفتاح المحفظة الساخنة مشفر AES-256-GCM، فلترة AML تغلق عند الفشل (fail-closed)، بوابات ثقة الوجهة، وحماية من دفع مزدوج.

**Issues found & fixed in this audit: 2 (1 fixed now, 1 hardened in CI). No critical vulnerabilities found.**

| # | Severity | Finding | Status |
|---|----------|---------|--------|
| 1 | **High** | 5 known vulnerabilities in worker dependencies (`ws` ×4 high DoS, `axios` high prototype-pollution/SSRF-redirect, `semver` moderate ReDoS — all reached via `tronweb → ethers → ws/axios`) | ✅ **Fixed** — versions overridden to patched releases; all 13 worker security tests + build pass |
| 2 | **Medium (process)** | No automated dependency-vulnerability gate in CI — vulnerable packages could be reintroduced silently | ✅ **Fixed** — `npm audit --audit-level=high` now runs in both CI jobs and blocks PRs |

---

## 2) Detailed Findings / التفاصيل

### 🔴 Finding 1 — Vulnerable transitive dependencies in the TRON worker (FIXED)

**What was wrong:** `npm audit` reported **5 vulnerabilities (4 high, 1 moderate)** in `ntps-tron-worker`:

| Package | Range affected | Severity | Issue |
|---------|---------------|----------|-------|
| `ws` | 8.0.0 – 8.23.3 | High ×4 | Memory-exhaustion DoS (unbounded pongs, retained buffers), uncaught TypeError on frame parse, event-loop blocking |
| `axios` (via tronweb) | 1.0.0 – 1.21.1 | High | Prototype-pollution DoS + `allowAbsoluteUrls` bypass (request redirection) |
| `semver` (via tronweb) | 7.0.0 – 7.8.5 | Moderate | ReDoS in range parsing |

Dependency chain: `tronweb@6.5.2 → ethers@6.17.0 → ws@8.21.0`, and `tronweb → axios@1.21.1`.

**Fix applied** (`ntps-tron-worker/package.json`):
- Bumped `tronweb` to `^6.5.3`.
- Added npm `overrides` pinning patched transitive versions:
  ```json
  "overrides": {
    "ws": "^8.23.4",
    "axios": "^1.23.0",
    "semver": "^7.8.6"
  }
  ```
- Result: `npm audit` → **0 vulnerabilities**. Full worker test suite (unit + AML fail-closed staging, 13 checks) and TypeScript build pass after the update.

**Why it matters:** the worker holds the TRON hot-wallet private key and broadcasts real USDT transfers. A DoS against the polling loop could delay withdrawal processing/reconciliation; the axios redirect bug could theoretically misdirect API calls.

---

### 🟠 Finding 2 — No supply-chain security gate in CI (FIXED)

**What was wrong:** `.github/workflows/worker-ci.yml` ran tests and builds but never checked dependencies for known CVEs. A future `npm install` could silently reintroduce a vulnerable package.

**Fix applied:** added a `Dependency vulnerability audit (supply-chain gate)` step (`npm audit --omit=dev --audit-level=high`) to **both** the worker and frontend CI jobs. Any PR introducing a high/critical known vulnerability now fails CI.

---

## 3) Controls Verified as Secure / الضوابط التي تم التحقق منها وأنها سليمة

### 3.1 Secrets & key management (الأسرار وإدارة المفاتيح) ✅
- **No secrets committed**: scanned working tree **and full git history** — no private keys, service-role keys, JWTs, or passwords (only zero-address placeholders and fake test fixtures).
- `.gitignore` correctly excludes `.env*` (with `!.env.example` exception).
- Hot-wallet key (`ntps-tron-worker/src/cryptoKey.ts`):
  - AES-256-GCM envelope with random 16-byte salt + 12-byte IV + 16-byte auth tag.
  - Key derivation: **scrypt N=131072 (2^17), r=8, p=1** with a minimum 32-char passphrase (v2). Legacy v1 (N=16384) is read-only and warns on use.
  - Plaintext keys are **refused in production** unless `ALLOW_PLAINTEXT_KEY=true` (with loud warnings); `PLAIN_HOT_WALLET_PRIVATE_KEY` env var is blocked entirely in the encryption tool to avoid shell-history leakage; key-file mode warns on permissive file permissions and suggests `chmod 600`.
  - Key material is zeroized after use (`aesKey.fill(0)`) and never logged; all error paths sanitized via `sanitizeErrorMessage(..., privateKey)`.

### 3.2 Database security — Supabase / RLS ✅
- **RLS enabled on all 11 core tables** (terminals, wallets, journal_entries, ledger_postings, transactions, whitelist_addresses, invoices, trading_accounts, audit_logs, deposit_addresses, withdrawal_requests) with per-owner `*_select_own` policies.
- Migration `001_harden_rls` drops overly-permissive client INSERT/UPDATE policies; `audit_logs` is **append-only via service_role/RPC only**.
- Sensitive columns (`encrypted_secret`, `failed_attempts`, `locked_until` in `user_totp_factors`) are granted to **service_role only** — encrypted TOTP secrets never leave the server.
- All privileged operations are SECURITY DEFINER RPCs with explicit `service_role` / admin-role checks (`claim_approved_withdrawal_for_broadcast`, `acquire_worker_lease`, `refresh_asset_rates`, `append_worker_audit_log`, …).
- Admin actions (`review_withdrawal_request`, `update_terminal_status_admin`, `review_kyc_submission`) require an active admin role from `app_admins` (RBAC, migration 005) with roles `ops` / `compliance` / `super_admin`.
- KYC system (migrations 010–012): server-enforced age ≥18, cross-document identity uniqueness, privileged-review gating, `is_user_kyc_approved` restricted to service_role, and withdrawal/sub-terminal gates blocked until KYC approval.
- Worker lease guard (migration 008) prevents split-brain double-processing across replicas.

### 3.3 Withdrawal pipeline (خط أنابيب السحب) ✅
Defense-in-depth before any on-chain broadcast:
1. **Duplicate-payout guard** — never rebroadcasts if `tx_hash`/`tx_hash_candidate` exists or tx is `completed`.
2. **Destination trust & TOCTOU gate (W-01)** — destination must match a verified whitelist entry and the request's `destination_snapshot`; fail-closed.
3. **Terminal policy guard (W-04)** — status, per-transaction and 24h rolling USD limits, allowed assets.
4. **Fail-closed AML screening (W-03/W-22)** — DB blocklist + builtin burn addresses + env list; if screening is unavailable the payout is **held for review, never broadcast**; `AML_ALLOW_DEGRADED_MODE` documented as "never enable in production".
5. **Atomic claim** via RPC with state-conditional update (`approved → broadcast`) preventing race double-spends.
6. **3-attempt exponential backoff** with jitter; stale-broadcast reconciler returns orphaned `broadcast` rows to manual review instead of silently retrying.
7. Hot-wallet TRX fee-reserve check before payouts.

### 3.4 Authentication & 2FA ✅
- Supabase Auth (email/password) with session persistence; all data access scoped by `auth.uid()` via RLS.
- TOTP enrollment/verification happens **server-side** (`enroll_user_totp`, `verify_user_totp` RPCs): secrets encrypted at rest (AES key in `ntps_internal.vault_keys`), ±1-step (30 s) drift window, **5 failed attempts → 15-minute lockout** enforced in the database.
- Local Demo Mode is a **sandboxed in-memory/localStorage simulation** — it cannot read or write the production database (all mutations route through `isLiveSupabaseMode()`); admin RPCs additionally enforce RBAC server-side, so a toggled demo session cannot perform real admin actions.

### 3.5 Frontend hardening ✅
- **No XSS vectors**: zero uses of `dangerouslySetInnerHTML`, `innerHTML`, `eval()`, or `document.write`.
- Strong CSP (`script-src 'self'`, no `unsafe-eval`, `frame-ancestors 'none'`, `object-src 'none'`, `upgrade-insecure-requests`) plus HSTS (2-year, preload), `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, strict `Referrer-Policy`, restrictive `Permissions-Policy` (camera/mic/geolocation/payment/usb disabled).
- `index.html` contains no inline scripts (CSP-clean).
- Frontend uses only the **anon key**; no service-role or wallet keys in any `VITE_*` variable (`.env.example` explicitly forbids it).
- Only public data exposed to `anon`: `public_system_info` view and `asset_rates` (public prices).
- Demo OTP codes are cryptographically random (`crypto.getRandomValues` with rejection sampling — no modulo bias).
- `npm audit` on frontend: **0 vulnerabilities**. TypeScript strict check passes; all 6 KYC/security tests pass.

### 3.6 Edge Function (`refresh-asset-rates`) ✅
- Bearer secret compared **timing-safe** (SHA-256 + constant-time loop).
- Fails closed if `RATE_REFRESH_SECRET` or service credentials are missing.
- Validates upstream price payload (finite, > 0) before writing; writes only through the `service_role`-gated `refresh_asset_rates` RPC.

### 3.7 Deployment ✅
- The Vercel deployment (`nova-medo-d3df.vercel.app`) is behind **Vercel Authentication** (verified: unauthenticated requests get the login page) — good practice for an internal terminal dashboard.
- Worker refuses to load `.env` in production (secrets must come from the runtime/secret manager).

---

## 4) Informational Notes (لا تحتاج إصلاح فوري)

1. **MD5 usage** — used only to derive short human-readable reference numbers (`NTX-…`, `NTPS-…`), not for security/integrity. Acceptable; consider `sha256(...).slice(0,6)` if you want uniformity.
2. **TOTP uses SHA-1** — this is the RFC 6238 standard (all authenticator apps support it); SHA-1 is not broken in this context.
3. **Demo-mode toggle visible in the auth gate UI** — harmless (sandboxed), but consider hiding it behind a `VITE_ENABLE_DEMO_MODE` flag in production to avoid operator confusion.
4. **Bundle size warning** (>500 kB chunk) — performance-only, not security. Code-splitting recommended later.
5. **`ethers` advisory is transitive-only** — `tronweb` pins `ethers@6.17.0`; the `ws` override fully mitigates it. Re-check when `tronweb` releases with `ethers ≥ 6.18`.

---

## 5) Operational Recommendations / توصيات تشغيلية

These are outside the code but important for protecting funds:

1. **Secret rotation** — if the hot wallet or Supabase service key was ever shared/stored outside a secret manager, rotate: re-encrypt the key with `npm run encrypt-key` (v2 envelope) and rotate `SUPABASE_SERVICE_ROLE_KEY` + `RATE_REFRESH_SECRET`.
2. **Hot/cold wallet separation** — keep only operating funds in the hot wallet; the worker's TRX-reserve floor (`MIN_HOT_WALLET_TRX`) is a good start. Sweep USDT to cold storage on a schedule.
3. **Supabase Auth hardening** (dashboard): enable CAPTCHA on login/signup, enable leaky-password protection, consider MFA for admin accounts, and review the redirect/allow-list URLs.
4. **Least privilege for TronGrid/API keys** — scope keys to read-only where possible; rotate `TRONGRID_API_KEY` periodically.
5. **Monitoring** — wire `ALERT_WEBHOOK_URL` / `ALERT_EDGE_FUNCTION_URL` to a channel ops actually watches (the worker already emits critical alerts for AML blocks, untrusted destinations, low TRX reserve, broadcast exhaustion).
6. **Single-replica deployment** — run exactly one worker instance (the DB lease guard protects you, but one replica keeps reconciliation simplest).
7. **Backups** — enable Supabase PITR/backups; the double-entry ledger + hash-chained `audit_logs` give you tamper evidence, and `verify_ledger_invariant` should be run regularly from the admin panel.
8. **Keep Vercel Authentication ON** for the dashboard (currently enabled — good).

---

## 6) Verification Results / نتائج التحقق بعد الإصلاحات

| Check | Result |
|-------|--------|
| `npm audit` (frontend) | ✅ 0 vulnerabilities |
| `npm audit` (worker, after overrides) | ✅ 0 vulnerabilities (was 5) |
| Worker unit + security tests (`npm test`) | ✅ All pass |
| W-03 AML fail-closed staging suite | ✅ 13/13 pass |
| Frontend TypeScript check (`npm run lint`) | ✅ Clean |
| Frontend KYC security tests (`npm test`) | ✅ 6/6 pass |
| Production build (`npm run build`) | ✅ Succeeds |
| Secret scan (working tree + git history) | ✅ No leaked secrets |

---

*Report generated during security audit on branch `security-audit-hardening`. Changed files: `ntps-tron-worker/package.json`, `ntps-tron-worker/package-lock.json`, `.github/workflows/worker-ci.yml`, `SECURITY_REPORT.md`.*
