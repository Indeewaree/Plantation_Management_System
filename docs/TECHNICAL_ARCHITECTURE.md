> **Portfolio Architecture Overview:** Published with written client permission. All production URLs, project references, UUIDs, and credentials are omitted.

# Technical Architecture & Security Design

## 1. System Architecture Overview

```mermaid
flowchart LR
    Owner["Owner Android PWA / Desktop Browser\n(React 18 + TypeScript + Tailwind + i18next)"]
    CF["Cloudflare Pages\n(Static SPA + Workbox SW + Security Headers)"]
    Auth["Supabase Auth\n(PKCE Magic Link / Password)"]
    API["Supabase PostgREST\n(HTTPS + sb_publishable_ Key)"]
    DB[("Supabase PostgreSQL\n21 Tables · 100% RLS Forced\nAudit Triggers · Reporting RPCs")]
    Cron["pg_cron Daily Job\n(02:00 Asia/Colombo\n14-Day Voided Retention)"]

    Owner -->|"HTTPS (Cached Static Shell)"| CF
    Owner -->|"NetworkOnly Auth"| Auth
    Owner -->|"NetworkOnly API (JWT + RLS)"| API
    Auth --> DB
    API --> DB
    Cron -->|"Bounded Batch Purge +\nSystem Purge Log"| DB
```

### Architectural Principles
1. **Online-Only PWA with Safe Caching**: Workbox (`registerType: 'autoUpdate'`, `skipWaiting`, `clientsClaim`) precaches only static app-shell assets (`js`, `css`, `html`, `svg`, `woff2`) and enforces `NetworkOnly` for all `*.supabase.co` requests so sensitive financial data is never cached in the service worker. `/index.html`, `/sw.js`, `/registerSW.js`, and `/manifest.webmanifest` are served with `Cache-Control: no-cache` for reliable mobile updates.
2. **Low-Memory Mobile Ergonomics**: Route-level code splitting (`React.lazy`) isolates secondary pages and Recharts bundles (`MonthlyReportCharts`), targeting `es2020` / `chrome87` for Android 11 Go Edition compatibility.
3. **Database as Authoritative Financial Engine**: Totals (`income_records.total_amount_lkr`, `worker_wage_entries.earned_amount_lkr`), timestamps (`voided_at`), audit snapshots, and monthly financial summaries are enforced at the PostgreSQL layer—never trusted solely from the client.

---

## 2. Database Schema & Financial Data Flow

```mermaid
erDiagram
    AUTH_USERS ||--|| OWNER_PROFILES : "1:1 allow-list"
    OWNER_PROFILES ||--o{ PLANTATIONS : "owns"
    OWNER_PROFILES ||--|| APP_SETTINGS : "preferences"
    PLANTATIONS ||--o{ INCOME_PLANTATIONS : "estates"
    PLANTATIONS ||--o{ MEASUREMENT_UNITS : "units"
    PLANTATIONS ||--o{ CROPS : "crops"
    CROPS ||--o{ CROP_VARIETIES : "varieties"
    CROPS ||--o{ PLANT_COUNTS : "tracks"
    PLANT_COUNTS ||--o{ PLANT_COUNT_ADJUSTMENTS : "history"
    PLANTATIONS ||--o{ EXPENSE_CATEGORIES : "scoped categories"
    PLANTATIONS ||--o{ WORKERS : "workforce"
    PLANTATIONS ||--o{ MANAGERS : "1 active per workspace"

    PLANTATIONS ||--o{ INCOME_RECORDS : "active/voided"
    INCOME_PLANTATIONS ||--o{ INCOME_RECORDS : "optional attribution"
    PLANTATIONS ||--o{ PLANTATION_EXPENSES : "operating"
    PLANTATIONS ||--o{ HOUSEHOLD_EXPENSES : "funding_source"
    WORKERS ||--o{ WORKER_ATTENDANCE : "daily unique"
    WORKERS ||--o{ WORKER_WAGE_ENTRIES : "earned obligation"
    WORKERS ||--o{ WORKER_PAYMENTS : "actual cash paid"
    MANAGERS ||--o{ MANAGER_PAYMENTS : "owner-decided cash"

    PLANTATIONS ||--o{ FINANCIAL_AUDIT_LOGS : "append-only"
    PLANTATIONS ||--o{ VOIDED_RECORD_PURGE_LOGS : "system purge log"
```

### Authoritative Financial Formulas

- **Total Plantation Operating Outflows** = `Plantation Expenses + Actual Worker Payments + Actual Manager Payments`
- **Plantation Operating Surplus** = `Plantation Income - Total Plantation Operating Outflows`
- **Plantation Net Cash Flow** = `Plantation Operating Surplus - Household Expenses (plantation_funds)`
- **Worker Unpaid Earned Balance** = `Total Active Earned Wages - Total Active Actual Worker Payments`
- **Strictly Excluded from Operating Outflows**: `Worker Earned Wages` (accrued until paid), `Household Expenses (personal_funds)`, and all `is_voided = true` records.

---

## 3. Defense-in-Depth Security Architecture

```mermaid
sequenceDiagram
    participant U as Owner Device
    participant PIN as Local PIN Lock (PBKDF2-SHA256)
    participant Auth as Supabase Auth (JWT)
    participant RLS as PostgreSQL RLS + Composite FKs
    participant Trg as Voiding & Audit Triggers

    U->>Auth: Magic Link / Password Sign-In
    Auth-->>U: Signed Session JWT
    U->>PIN: Set / Verify 4-Digit Device PIN (Local Convenience Lock)
    U->>RLS: Authenticated Request (JWT + sb_publishable_ Key)
    RLS->>RLS: Verify auth.uid() in active owner_profiles & owns_plantation()
    RLS->>Trg: Execute INSERT / UPDATE (No DELETE grant on financial tables)
    Trg->>Trg: Enforce non-whitespace void_reason & immutable voided rows
    Trg->>RLS: Append snapshot to immutable financial_audit_logs
```

### Security Controls Implemented
1. **Owner Allow-List + Forced RLS**: Public signup disabled; authentication alone never grants access unless `auth.uid()` matches an active row in `public.owner_profiles`. Every one of the `21` `public` tables has `ENABLE ROW LEVEL SECURITY` and `FORCE ROW LEVEL SECURITY`.
2. **Least-Privilege Grants**: `PUBLIC` and `anon` have zero table grants. `authenticated` has zero `DELETE` grants on financial tables and `SELECT`-only access on `financial_audit_logs` and `voided_record_purge_logs`.
3. **Database-Level Invariants**:
   - Composite foreign keys `(id, plantation_id, owner_id)` prevent cross-tenant linking.
   - `prevent_owner_id_change()` and `prevent_ownership_change()` block ownership tampering.
   - Partial unique index `uq_managers_single_active_per_plantation` enforces at most one active manager per workspace while preserving historical inactive managers.
   - `prevent_voided_mutation()` enforces non-whitespace void reasons (`\S`), database-authoritative `voided_at = now()`, immutable voided rows, and blocks mutating non-generated columns during voiding.
   - `prevent_audit_log_tampering()` blocks all `UPDATE` and `DELETE` operations on `financial_audit_logs` and `voided_record_purge_logs`.
4. **Device-Local PIN Convenience Lock**: 4-digit PIN is hashed locally using Web Crypto `PBKDF2-SHA256` with per-PIN random salt (never used as the Supabase password, never stored in plaintext, never a substitute for server-side Auth + RLS).
5. **HTTP Security Headers (`public/_headers`)**: Strict Content-Security-Policy (`default-src 'self'`, `connect-src 'self' https://*.supabase.co wss://*.supabase.co`), `Strict-Transport-Security`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, and restrictive `Permissions-Policy`.
6. **Modern Publishable Key Architecture**: Frontend uses only `VITE_SUPABASE_PUBLISHABLE_KEY` (`sb_publishable_`) and validates at startup that no secret or `service_role` key is ever passed to the browser bundle.
