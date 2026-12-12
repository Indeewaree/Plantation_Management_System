> **Portfolio Case Study:** Published with written client permission. All client names, estate names, emails, financial figures, and production identifiers are omitted.

# Project Case Study: Plantation Management System

## 1. Executive Summary

A private agricultural estate owner needed a reliable, simple, bilingual mobile application to track crop sales, plantation operating expenses, worker attendance, variable wages, actual cash payments, manager payments, and household drawings—replacing fragmented manual notebooks without incurring monthly SaaS or server costs.

As the sole full-stack engineer, I led the project from requirements engineering through database design, phased full-stack implementation, security hardening, live acceptance testing, production cleanup, and full GitHub/Cloudflare/Supabase ownership handover to the client.

---

## 2. Client Context & Constraints

- **User Profile:** Single estate owner (non-technical, primarily using Sinhala on an Android smartphone).
- **Hardware & Network Constraints:** Must run smoothly on entry-level low-RAM Android devices (Android 11 Go Edition, `320px–430px` widths) over variable mobile connections, with `>= 44px` touch targets and zero horizontal overflow.
- **Cost Constraint:** Strictly **$0/month** recurring hosting and database cost.
- **Domain & Accounting Constraints:**
  - Crop selling prices fluctuate per sale—fixed prices or automated price overrides are strictly prohibited.
  - Earned worker wages (accrued obligations) must never be conflated with actual cash payments.
  - Household expenses paid from personal funds must never distort plantation operating surplus or plantation cash flow.
  - Zero banking details, payment-method fields, payroll deductions, or loan tracking (strict manual financial record-keeping scope).
  - Standard Gregorian Sinhala month names (`ජනවාරි`–`දෙසැම්බර්`) and `Asia/Colombo` (`UTC+05:30`) date boundaries.

---

## 3. Key Engineering Challenges & Solutions

### Challenge 1: Financial Precision & Anti-Double-Counting Integrity
- **Risk:** JavaScript floating-point math (`0.1 + 0.2 !== 0.3`) and naive aggregations cause cent-level discrepancies, double-counted labor (counting both accrued wages and cash payments), or truncated totals when API responses hit row limits.
- **Solution:**
  - Enforced PostgreSQL `NUMERIC(14,2)` for currency and `NUMERIC(14,3)` for quantities, with stored generated columns (`total_amount_lkr`, `earned_amount_lkr`) as database truth.
  - Built a centralized `decimal.js` calculation layer on the frontend and deterministic multi-page fetching (failing closed on partial page errors so incomplete totals are never shown).
  - Implemented `SECURITY INVOKER` PostgreSQL reporting RPCs (`get_monthly_financial_summary`, `get_worker_wage_balances`) as the single authoritative aggregation source.

### Challenge 2: Safe Voiding, Audit Immutability & 14-Day Retention
- **Risk:** Hard-deleting financial records destroys auditability, while keeping mistaken voided entries forever clutters daily operational lists.
- **Solution:**
  - Revoked all `DELETE` grants on financial tables for application roles (`authenticated` / `anon`).
  - Engineered a shared `BEFORE UPDATE` trigger (`prevent_voided_mutation`) across all 6 financial tables that requires a non-whitespace void reason (`\S`), sets database-authoritative `voided_at = now()`, blocks simultaneous mutation of financial fields during voiding (safely excluding stored generated columns computed after `BEFORE` triggers), and permanently locks voided rows.
  - Built an append-only `financial_audit_logs` table populated via `SECURITY DEFINER` triggers on every `INSERT`, `UPDATE`, and `VOID`.
  - Implemented a daily `pg_cron` job (`02:00 Asia/Colombo`) that purges only expired voided records (`voided_at <= now() - interval '14 days'`) in bounded batches while logging system-attributed purge snapshots in `voided_record_purge_logs` and leaving `financial_audit_logs` permanently intact.

### Challenge 3: Iterative Client Feedback Without Breaking Production Schema
- **Scenario:** During final acceptance review, the client requested two high-value enhancements:
  1. Adding **Per Day** and **Per Hour** worker wage calculation methods (with fractional quantities and specific Sinhala labels) alongside existing Per Kg and Per Task methods.
  2. Attributing crop income records to specific client estates while preserving all existing historical sales without retroactive guessing and without complicating unrelated modules.
- **Solution:**
  - Delivered forward-only **Migration 12** (extending the `worker_wage_entries.basis` constraint cleanly) and **Migration 13** (a dedicated RLS-enforced `income_plantations` master table + nullable composite FK on `income_records`, preserving historical rows as unassigned while requiring selection for new income entries).
  - Verified both migrations with rollback-only transactional SQL test suites before deploying the frontend release.

### Challenge 4: Clean Privacy-First Production Handover
- **Scenario:** Transferring full ownership of the live database, application login, Cloudflare Pages deployment, and GitHub repository to the client without downtime or data leakage.
- **Solution:**
  - Performed native read-only `pg_dump` backups with `pg_restore --list` validation and SHA-256 checksums prior to every high-risk step.
  - Built atomic, lock-protected (`SET LOCAL lock_timeout = '5s'`), UUID-scoped dry-run (`ROLLBACK`) and execution (`COMMIT`) SQL cleanup scripts with byte-for-byte MD5 content digest checks to clear demo records while proving master data remained untouched.
  - Transferred the Supabase project to the client's organization, updated the existing `auth.users` login email via the official Auth Admin API (`updateUserById`)—preserving the owner UUID and all foreign keys—revoked prior sessions, audited legacy API key independence (`sb_publishable_` only), and transferred GitHub repository ownership.

---

## 4. Outcomes

- **100% of Confirmed MVP Requirements (FR-01 through FR-17)** plus post-review client enhancements delivered on schedule.
- **Zero recurring infrastructure cost** on Cloudflare Pages + Supabase Free Tier.
- **110 automated tests (20 suites)** and **8 transactional SQL verification suites** passing with zero lint warnings or TypeScript errors.
- **Full client sovereignty** over GitHub, Cloudflare Pages, Supabase Organization, and application login with zero developer lock-in.
