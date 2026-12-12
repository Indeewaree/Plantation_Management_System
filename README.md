> **Portfolio Case Study & Intellectual Property Notice:** Published with written client permission as a sanitized engineering case study. Production source code, cloud hosting, and database infrastructure are privately owned by the client. No proprietary source code, credentials, or client data are included.

# Plantation Management System — Full-Stack Bilingual Financial PWA

![React](https://img.shields.io/badge/React-18-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?style=flat&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=flat&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-4169E1?style=flat&logo=postgresql&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-Workbox-15803D?style=flat&logo=pwa&logoColor=white)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare_Pages-%240%2Fmo-F38020?style=flat&logo=cloudflarepages&logoColor=white)
![Vitest](https://img.shields.io/badge/Tests-110%20Passing-16A34A?style=flat&logo=vitest&logoColor=white)

An **owner-only, mobile-first bilingual (Sinhala & English) Progressive Web App** designed, built, tested, deployed, and handed over to replace paper ledgers for real-world agricultural estate operations and financial record-keeping—engineered to run at **$0/month recurring hosting cost** and tuned for entry-level low-RAM Android smartphones.

---

## My Role

**Sole Full-Stack Software Engineer** — Responsible end-to-end for requirements analysis, PostgreSQL schema & security architecture, frontend engineering, financial calculation integrity, bilingual localization, automated & SQL testing, production deployment, pre-handover cleanup, and full client ownership transfer (GitHub, Cloudflare Pages, Supabase Organization & Auth login).

---

## Real-World Business Problem

Agricultural estate owners commonly track crop sales, fluctuating market prices, worker attendance, daily/hourly/piece-rate wages, partial cash disbursements, operating expenses, and personal household drawings in paper notebooks. Existing SaaS accounting tools were either too complex, English-only, poorly suited to low-memory Android phones, or carried recurring monthly subscription fees.

The client required a focused, mobile-first system that:
- Works seamlessly in **Sinhala (default)** and **English** on entry-level Android devices (`320px–430px` screens, `>= 44px` tap targets).
- Enforces **exact decimal financial accounting** with zero floating-point drift, zero labor double-counting, and strict separation of personal vs. estate finances.
- Operates at **$0 recurring cloud cost** while maintaining enterprise-grade PostgreSQL Row Level Security and immutable financial auditability.
- Transfers cleanly to **100% client ownership** with zero developer lock-in.

---

## System Architecture

```mermaid
flowchart LR
    Owner["Owner Android PWA / Desktop\n(React 18 · TypeScript · Tailwind · i18next)"]
    CF["Cloudflare Pages Free Tier\n(Static SPA · Workbox SW · Strict CSP/HSTS)"]
    Auth["Supabase Auth\n(PKCE Magic Link / Password)"]
    API["Supabase PostgREST\n(HTTPS · sb_publishable_ Key)"]
    DB[("Supabase PostgreSQL\n21 Tables · 100% Forced RLS\nAudit Triggers · Reporting RPCs")]
    Cron["pg_cron Daily Job\n(02:00 Asia/Colombo\n14-Day Voided Retention)"]

    Owner -->|"HTTPS (Cached Static Shell)"| CF
    Owner -->|"NetworkOnly Auth"| Auth
    Owner -->|"NetworkOnly API (JWT + RLS)"| API
    Auth --> DB
    API --> DB
    Cron -->|"Bounded Batch Purge +\nSystem Purge Log"| DB
```

---

## Implemented Features

- **Owner Auth & Local PIN Lock**: Supabase Auth (public signup disabled, active `owner_profiles` allow-list) paired with a device-local salted `PBKDF2-SHA256` 4-digit unlock PIN.
- **100% Bilingual UX (`si` / `en`)**: `740` Sinhala and `740` English translation keys verified by automated parity tests, explicit Gregorian Sinhala month names (`ජනවාරි`–`දෙසැම්බර්`), and `Asia/Colombo` (`UTC+05:30`) business dates.
- **Dynamic Master Data & Plant Counts**: User-managed crops, varieties, measurement units, and plant counts with atomic adjustment history (`SECURITY DEFINER` RPC preventing negative totals).
- **Variable-Price Income & Estate Attribution**: Independent per-sale unit prices, configurable estate attribution (`income_plantations`) preserving unassigned historical sales, and read-only crop price history with unit-separated quantity-weighted averages.
- **Scoped Plantation & Household Expenses**: Strict database-enforced category separation (`plantation` vs `household`) and mandatory household funding source (`plantation_funds` vs `personal_funds`).
- **Workers, Attendance, 4 Wage Methods & Actual Payments**: Daily attendance (unique per worker/date), 2×2 responsive earned wage calculator (**Per Kg**, **Per Task**, fractional **Per Day**, fractional **Per Hour**), actual cash disbursements, and unpaid balance ledger.
- **Manager Profile & Owner-Decided Payments**: Database partial unique index enforcing at most one active manager per workspace while preserving historical records.
- **Live Dashboard, Monthly Reports & Immutable Audit History**: Authoritative PostgreSQL `SECURITY INVOKER` summaries, lazy-loaded Recharts visualizations, read-only audit log viewer (`INSERT`/`UPDATE`/`VOID`), safe voiding with mandatory reason, and automated 14-day `pg_cron` voided-record retention.

---

## Verified Engineering Metrics

| Category | Verified Result |
| --- | --- |
| **Delivery Timeline** | `12` structured milestone commits (`2026-12-06` – `2026-12-12`) |
| **Application Codebase** | `117` TypeScript/TSX files (`26,678` lines, `strict: true`, `0` lint warnings) |
| **Database Architecture** | `13` forward-only SQL migrations (`2,739` LOC), `21` tables (`100%` forced RLS) |
| **Automated Test Suite** | **`110` passing tests across `20` Vitest suites** |
| **SQL Runtime Verification** | `8` rollback-only transactional PostgreSQL test suites + `5` diagnostic scripts |
| **Localization Parity** | `740` Sinhala + `740` English keys (`100%` automated parity) |
| **Hosting Cost** | **$0/month** (Cloudflare Pages Free Tier + Supabase Free Tier) |

---

## Security & Financial Integrity Highlights

- **100% Forced RLS & Least Privilege**: Every one of the `21` `public` tables enforces `ENABLE` + `FORCE ROW LEVEL SECURITY`; `PUBLIC`/`anon` have zero grants; `authenticated` has zero `DELETE` grants on financial tables.
- **Zero Floating-Point Accounting**: PostgreSQL `NUMERIC(14,2)`/`NUMERIC(14,3)` stored generated columns + client-side `decimal.js` prevent rounding drift across all calculations.
- **Immutable Audit & Safe Voiding**: Append-only `financial_audit_logs` protected by `BEFORE UPDATE OR DELETE` triggers; shared `prevent_voided_mutation()` trigger rejects whitespace-only reasons (`\S`), blocks simultaneous field mutations while safely excluding stored generated columns, and locks voided records permanently.
- **Modern Publishable Key Only**: Production frontend uses solely `VITE_SUPABASE_PUBLISHABLE_KEY` (`sb_publishable_`) and rejects secret/service-role keys at startup.
- **Hardened HTTP Headers**: Strict CSP, HSTS, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, and `no-cache` service worker headers.

---

## Screenshot Gallery (Demonstration Data Only)

> *Placeholders below will be populated strictly with synthetic demonstration data screenshots once written client permission to publish is confirmed.*

| Mobile Dashboard (Sinhala) | Add Earned Wage (2×2 Grid) |
| :---: | :---: |
| *`screenshots/01-dashboard-mobile-si.png` (Pending demo capture)* | *`screenshots/02-wage-basis-mobile-si.png` (Pending demo capture)* |

| Income & Estate Attribution | Monthly Reports & Charts |
| :---: | :---: |
| *`screenshots/03-income-attribution.png` (Pending demo capture)* | *`screenshots/04-monthly-reports.png` (Pending demo capture)* |

---

## Deep-Dive Documentation

- [Project Case Study](./docs/PROJECT_CASE_STUDY.md) — Business requirements, engineering challenges, and delivery outcomes
- [Technical Architecture](./docs/TECHNICAL_ARCHITECTURE.md) — Full-stack design, ER diagram, financial formulas & security flows
- [Implemented Features](./docs/FEATURES.md) — Module-by-module functional specification
- [Testing & Quality Assurance](./docs/TESTING_AND_QUALITY.md) — Vitest suites, transactional SQL tests & Android PWA QA
- [Development Evidence](./docs/DEVELOPMENT_EVIDENCE.md) — Sanitized commit milestones, codebase metrics & handover record

---

## Key Lessons Learned

1. **PostgreSQL Trigger vs. Generated Column Timing**: `BEFORE UPDATE` triggers run *before* PostgreSQL recomputes stored generated columns—explicitly excluding generated columns from JSONB mutation diffs while comparing their source columns prevented subtle runtime failures during financial voiding.
2. **Database-First Financial Boundaries**: Keeping accrued obligations (`worker_wage_entries`) and actual cash disbursements (`worker_payments`) in separate tables eliminated an entire class of double-counting bugs before reporting was even built.
3. **Designing for Ownership Transfer from Day 1**: Keeping zero hardcoded emails/keys, using `sb_publishable_` keys, and linking all data to `auth.users.id` made transferring the live Supabase Organization, Cloudflare deployment, GitHub repo, and Auth login (`updateUserById`) clean and zero-downtime.

---

## Ownership & Licensing Notice

This project was developed under a private client engagement. All production source code, database assets, and cloud infrastructure are owned exclusively by the client and are not licensed under an open-source license.
