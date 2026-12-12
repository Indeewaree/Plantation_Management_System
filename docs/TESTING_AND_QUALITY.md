> **Portfolio Quality & Testing Record:** Published with written client permission. Reflects verified automated and manual QA results using synthetic/demonstration fixtures only.

# Testing Methodology & Quality Assurance

## 1. Automated Verification Gate (Final Release `25bb55d`)

Every phase and final release commit passed the complete local verification gate before merging to `main`:

| Quality Gate | Tool / Command | Verified Result |
| --- | --- | --- |
| **Static Type Safety** | `npm run typecheck` (`tsc --noEmit`, `strict: true`) | **PASS** — `0` errors |
| **Code Quality & Linting** | `npm run lint` (`eslint .`) | **PASS** — `0` errors, `0` warnings |
| **Automated Unit & UI Tests** | `npm test` (`vitest run`) | **PASS** — **`20` test files, `110` tests passed** |
| **Production Bundle & PWA** | `npm run build` (`tsc -b && vite build`) | **PASS** — Built in `4.89s`; `38` precached assets (`1533.06 KiB`) |
| **Whitespace & Diff Hygiene** | `git diff --check` | **PASS** — `0` issues |

---

## 2. Automated Test Suite Coverage (`20` Suites / `110` Tests)

- **Financial Math & Reconciliation (`currency.test.ts`, `financialReconciliation.test.ts`, `incomeCalculations.test.ts`, `expensesCalculations.test.ts`, `workersCalculations.test.ts`, `managersCalculations.test.ts`)**:
  - Verifies exact `decimal.js` arithmetic with zero floating-point drift across fractional quantities (up to 3 decimals) and LKR currency amounts (2 decimals).
  - Reconciles deterministic multi-module fixtures confirming:
    - Operating Outflows = Plantation Expenses + Actual Worker Payments + Actual Manager Payments
    - Operating Surplus = Plantation Income − Operating Outflows
    - Net Cash Flow = Operating Surplus − Household Expenses (`plantation_funds`)
    - Personal-funded household expenses and unpaid earned wages never distort operating outflows or cash flow.
- **Module Integration & Concurrency (`income.test.tsx`, `priceHistory.test.tsx`, `expenses.test.tsx`, `workers.test.tsx`, `managers.test.tsx`, `crops.test.tsx`, `reports.test.tsx`, `audit.test.tsx`)**:
  - Tests CRUD workflows, rapid double-tap duplicate prevention, optimistic concurrency conflict handling (`updated_at`), safe voiding with mandatory reason validation, archived master-data preservation, and estate-based income filtering.
- **Security, Auth & Localization (`auth.test.tsx`, `pinCrypto.test.ts`, `supabase.test.ts`, `i18n.test.ts`, `date.test.ts`, `app.test.tsx`)**:
  - Verifies `PBKDF2-SHA256` salted PIN hashing, rejection of `sb_secret_` / `service_role` keys in browser config, `100%` key parity across `740` Sinhala and `740` English keys, `Asia/Colombo` Gregorian date formatting (zero lunar month names), `>= 44px` tap targets, and lazy-loaded routing.
- **SQL Static Safety (`migrations.test.ts`)**:
  - Statically verifies all `13` migrations enforce `ENABLE` + `FORCE ROW LEVEL SECURITY` on all `21` tables, prohibit floating-point SQL types (`REAL`/`FLOAT`/`DOUBLE PRECISION`), prohibit `DELETE` grants on financial tables, and wrap migrations atomically in `BEGIN ... COMMIT`.

---

## 3. Transactional PostgreSQL Runtime Verification (`8` Suites)

All critical database invariants were verified directly on PostgreSQL inside isolated `BEGIN; ... RESET ROLE; ROLLBACK;` transactions (leaving zero residual rows):
1. `verify_schema_rls_audit.sql` — Cross-owner isolation, RLS enforcement, and immutable audit logging.
2. `verify_phase3_corrections.sql` — Cross-field uniqueness, plant count adjustment history, and referenced-record deletion rejection.
3. `verify_phase4_income.sql` — Ordinary voiding across all 6 financial tables (including tables with stored generated columns), whitespace-only void reason rejection, and post-void mutation lock.
4. `verify_phase4_voided_retention.sql` — 14-day retention boundary conditions (active rows untouched, `<14d` voided retained, `>=14d` purged, audit logs preserved, unauthorized RPC invocation rejected).
5. `verify_phase9_single_active_manager.sql` — Partial unique index allowing multiple historical inactive managers while rejecting a second simultaneous active manager.
6. `verify_migration12_wage_basis.sql` — `per_kg`, `per_task`, fractional `per_day`, fractional `per_hour`, generated totals, and invalid basis rejection.
7. `verify_migration13_income_plantations.sql` — Forced RLS, duplicate rejection, nullable historical income preservation, composite FK rejection, and voiding lock on estate attribution.
8. `post_test_verify_clean.sql` — 19 read-only cleanliness assertions confirming zero synthetic test artifacts.

---

## 4. Physical Device & Production Acceptance QA

- Verified on physical Android mobile devices (portrait `320px–430px` widths), desktop browsers, and installed PWA standalone mode.
- Confirmed Sinhala and English switching, Gregorian date rendering, bottom-nav safe-area clearance (`env(safe-area-inset-bottom)`), Workbox `autoUpdate` service worker refresh, and zero horizontal overflow on every screen.
