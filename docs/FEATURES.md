> **Portfolio Feature Overview:** Published with written client permission. Generic capability summary; contains no confidential client data or estate names.

# Implemented Features Summary

## 1. Authentication, Device Lock & Bilingual Shell
- **Owner-Only Access**: Supabase Auth (PKCE Magic Link / Password) gated by an active `owner_profiles` allow-list (public self-signup disabled).
- **4-Digit Local PIN Convenience Lock**: Salted `PBKDF2-SHA256` local unlock PIN on activated devices with PIN recovery via fresh Magic Link sign-in.
- **Full Sinhala (`si`) & English (`en`) Support**: Sinhala default on first load; instant switching on Login and Settings screens, persisted locally and synced to `app_settings`; `740` centralized translation keys with 100% parity.
- **Mobile-First PWA**: Installable Android/desktop PWA (`320px–430px` responsive layouts, `>= 44px` touch targets, `Asia/Colombo` Gregorian dates, `LKR` formatting).

## 2. Dynamic Master Data & Plant Count Tracking
- **Measurement Units, Crops & Crop Varieties**: Fully user-managed (zero hardcoded crops or units), cross-field duplicate detection, safe permanent deletion when unreferenced, and soft-archival preserving historical transaction labels.
- **Plant Count Management**: Tracks initial and current plant counts with optional productive/immature/damaged breakdowns; every total change requires a dated adjustment record (`plant_count_adjustments`) via an atomic `SECURITY DEFINER` RPC preventing negative totals.

## 3. Variable-Price Income Management & Price History
- **Independent Variable Pricing**: Every sale captures its own quantity (up to 3 decimals) and unit selling price (`LKR`) with automatic `decimal.js` preview matching PostgreSQL's stored generated `total_amount_lkr`.
- **Estate / Plantation Attribution**: Configurable `income_plantations` selector required for new income records, displayed on income history cards/details, and filterable across Income History and Monthly Income Reports while preserving unassigned historical records.
- **Read-Only Crop Price History**: Chronological (latest-first) sales history with minimum, latest, and quantity-weighted average selling prices computed strictly per compatible measurement unit (never mixing incompatible units) and excluding voided sales.

## 4. Scoped Plantation & Household Expense Management
- **Scoped Custom Expense Categories**: Strict database-enforced separation between `plantation` and `household` categories, with duplicate prevention and safe archival/restore.
- **Plantation Operating Expenses**: Tracks operating costs with optional crop linkage, period/category/crop/search filters, active totals across all matching records, optimistic concurrency, and safe voiding.
- **Visually Secondary Household Expenses**: Distinct non-operating styling with mandatory funding source (`plantation_funds` vs. `personal_funds`), split summary totals, and clear separation so personal-funded household spending never reduces plantation surplus or cash flow.

## 5. Worker Management, Attendance, Variable Wages & Actual Payments
- **Workforce Profiles**: Casual and permanent workers with active/inactive lifecycle preserving historical records.
- **Daily Attendance**: Present, Half Day, and Absent statuses with hours worked (`0–24`), database-enforced daily uniqueness per worker, and summary metrics.
- **4 Variable Earned Wage Methods**: Responsive 2×2 selector supporting **Per Kilogram**, **Per Task**, **Per Day** (fractional days), and **Per Hour** (fractional hours) with dynamic bilingual labels and exact decimal calculation.
- **Actual Worker Payments & Balance Ledger**: Strictly separates accrued earned wages from actual cash disbursements; supports partial/multiple payments and computes exact unpaid earned balances per worker.

## 6. Manager Profile & Owner-Decided Manager Payments
- **Single Active Manager Enforcement**: Database partial unique index ensures at most one active manager per workspace while preserving historical inactive managers and their payment history.
- **Owner-Decided Payments**: Variable cash disbursements with no fixed salaries, commissions, or payroll deductions—counted once in operating outflows.

## 7. Financial Dashboard, Monthly Reports & Immutable Audit History
- **Live Dashboard**: Current-month `Asia/Colombo` KPIs clearly separating Operating Outflows, Operating Surplus, Net Cash Flow, Personal Household Spend, Earned Wages, Unpaid Worker Balances, and Crop/Plant counts.
- **Monthly Financial Reports**: Historical month/year selector, crop-wise income breakdown (with estate filter), category/labor outflows breakdown, 6-month trend comparisons, and lazy-loaded Recharts visualizations.
- **Read-Only Financial Audit History & Safe Voiding**: Filterable viewer over append-only `financial_audit_logs` (`INSERT`, `UPDATE`, `VOID`), mandatory non-whitespace void reasons, 14-day scheduled removal notices on voided records, and automated daily `02:00 Asia/Colombo` `pg_cron` retention cleanup.
