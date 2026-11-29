# PulseBill — Subscriber Billing System
- Version: v1.2 · Level: 1 Prototype · Updated: 2026-11-29
- File: index.html · Working style: Pair · Git: local Git

## Idea and users
A single-file SaaS subscriber billing application where **Admins** manage subscribers, manually generate invoices, view all generated invoices, and accept/record payments, while **Subscribers** view their own invoices, track balances, and pay invoices online (simulated checkout).

Roles (via Demo Role Switcher at Level 1):
- **Admin**: Full access to all subscribers, invoice generation, all generated invoices, payment acceptance/recording, dashboard, and settings.
- **Subscriber**: Scoped to the active demo subscriber account; views own dashboard, own invoices, payment history/receipts, activity affecting their account, and pays open invoices.

## Main journey
1. Admin selects a subscriber (or adds one) and manually generates an invoice with line items and a due date.
2. Subscriber switches to their view, sees the new open invoice on their dashboard/invoices list, opens it, and submits a full or partial payment via simulated checkout (or Admin accepts and records a counter/bank/cash/card/ACH payment).
3. Payment generates a unique receipt (`RCT-YYYY-NNNNNN`), updates invoice paid amount and status (`Unpaid` → `Partially paid` → `Paid`), and recalculates dashboard KPIs and charts.

## Screens and routes
| Screen | Hash route | Roles |
| ------ | ---------- | ----- |
| Dashboard | `#/dashboard` | Admin, Subscriber (role-scoped) |
| Invoices List | `#/invoices` | Admin (all), Subscriber (own) |
| Invoice Detail | `#/invoices/:id` | Admin (all), Subscriber (own) |
| Generate Invoice | `#/invoices/new` | Admin |
| Payments & Receipts | `#/payments` | Admin (all), Subscriber (own) |
| Receipt Detail | `#/receipts/:id` | Admin (all), Subscriber (own) |
| Subscribers List | `#/subscribers` | Admin |
| Subscriber Detail / Edit | `#/subscribers/:id` | Admin |
| Activity Log | `#/activity` | Admin (all), Subscriber (own) |
| Settings | `#/settings` | Admin |
| Self-Tests | `#/__tests` | Admin, Subscriber |

## Data model
| Entity | Fields (type) | Notes |
| ------ | ------------- | ----- |
| `Subscriber` | `id` (uuid), `name` (string), `email` (string), `plan` (string), `status` (`active` \| `paused` \| `cancelled`), `createdAt`, `updatedAt` | Demo subscriber identity used when switching to Subscriber role |
| `Invoice` | `id` (uuid), `number` (string), `subscriberId` (uuid), `issueDate` (ISO), `dueDate` (ISO), `lineItems` (`{ description, qty, unitPriceCents }[]`), `notes` (string), `cancelledAt` (ISO\|null), `createdAt`, `updatedAt` | Total, paid, balance, and status (`Unpaid`, `Partially paid`, `Paid`, `Overdue`, `Cancelled`) are derived in `SERVICE` |
| `Payment` | `id` (uuid), `receiptNumber` (string), `invoiceId` (uuid), `subscriberId` (uuid), `amountCents` (int), `method` (`card` \| `bank_transfer` \| `cash` \| `ach`), `reference` (string), `recordedBy` (`admin` \| `subscriber`), `paidAt` (ISO), `createdAt`, `updatedAt` | Integer cents; payment cannot exceed invoice remaining balance |
| `ActivityEvent` | `id` (uuid), `type` (`invoice.generated` \| `payment.recorded` \| `invoice.cancelled`), `invoiceId` (uuid), `subscriberId` (uuid), `actorRole` (`admin` \| `subscriber`), `actorLabel` (string), `summary` (string), `createdAt` (ISO), optional `paymentId`, `amountCents`, `method` | Append-only demo audit trail; no real identity or tamper-proof guarantee at Level 1 |
| `Settings` | `businessName` (string), `currency` (string), `invoicePrefix` (string), `receiptPrefix` (string), `defaultDueDays` (int), `schemaVersion` (int) | Stored under `pulsebill:` key prefix in `localStorage`; database schema is v2 |

## Key figures
| Figure | Formula | Period |
| ------ | ------- | ------ |
| Total Billed (Admin) | Sum of `computeInvoiceTotalCents(inv)` for non-cancelled invoices | All time |
| Collected (Admin) | Sum of `payment.amountCents` | All time |
| Outstanding Balance (Admin) | Sum of `max(0, total - paid)` for non-cancelled invoices | Current |
| Collection Rate (Admin) | `round((Collected / Total Billed) * 100, 1)` % (0% if Total Billed is 0) | All time |
| Overdue Invoices (Admin) | Count and total balance of non-cancelled invoices with `balance > 0` and `dueDate < today` | Current |
| Balance Due (Subscriber) | Sum of remaining balance across own open invoices | Current |
| Paid to Date (Subscriber) | Sum of own payment `amountCents` | All time |
| Next Due Date (Subscriber) | Earliest `dueDate` among own open invoices | Upcoming |

## Features
| ID | Feature | Status (Done / Next / Backlog) | Version |
| -- | ------- | ------------------------------ | ------- |
| F-01 | App shell, theme variables, light/dark toggle, demo role switcher (`Admin` / `Subscriber`), toast & dialog system, `Ctrl+K` quick jump | Done | v1.0 |
| F-02 | `SCHEMAS`, `SERVICE` pure billing math, `SEED` fake data, `STORE` (`localStorage` + schema migrations), Reset demo data | Done | v1.0 |
| F-03 | Role-aware Dashboard (Admin KPIs + SVG trend & status charts; Subscriber summary + open invoices) | Done | v1.0 |
| F-04 | Subscribers management (list, search, add/edit subscriber, view subscriber balance & invoices, preview as subscriber) | Done | v1.0 |
| F-05 | Manual Invoice Generation (pick subscriber, dynamic line items, plan preset fill, due date, notes, live total preview) | Done | v1.0 |
| F-06 | Invoices list & detail (search, status filter, subscriber filter, sort, pagination, URL hash state, role scoping, cancel invoice) | Done | v1.0 |
| F-07 | Accept & Record Payments (Admin records payment; Subscriber simulated checkout with decline toggle; partial/full; overpayment & double-submit guards; receipt view) | Done | v1.0 |
| F-08 | Settings screen & built-in self-tests (`#/__tests`) for `SCHEMAS` and `SERVICE` | Done | v1.0 |
| F-09 | CSV export of the currently filtered invoices and payments (role-scoped; BOM + RFC 4180 quoting + formula-injection escaping) | Done | v1.1 |
| F-10 | Activity & audit history log (who generated, paid, or cancelled; role-scoped, filterable, schema v2 migration) | Done | v1.2 |
| F-11 | Bulk / recurring invoice generation by plan | Backlog | v1.3 |
| F-12 | Level 2 upgrade: IndexedDB storage, JSON backup export/import, CSP | Backlog | v2.0 |

## Decisions
| Date | Decision | Reason |
| ---- | -------- | ------ |
| 2026-11-29 | Build as single self-contained `index.html` at Level 1 (Prototype) per `AGENT_PLAYBOOK.md` | Fastest path to clickable app with zero build tools; clean sections allow growing to Level 2/3 |
| 2026-11-29 | Leave pre-existing workspace files (`DESIGN.md`, `PRODUCT.md`, `practical.html`, etc.) untouched | Separate prior artifact/draft in folder; new app lives cleanly in `index.html` and `docs/APP.md` |
| 2026-11-29 | Store money as integer cents; allow partial payments; default currency `USD` | Avoids floating-point rounding bugs and supports real-world partial payment workflows |
| 2026-11-29 | Calm indigo/slate SaaS UI, light mode first with dark toggle, local Git | High readability for financial figures and full reversibility |
| 2026-11-29 | CSV export is read-only and derives from the current filtered view; no data shape change or migration | Exports cannot mutate stored records, and subscribers cannot escape their role scope via URL query |
| 2026-11-29 | F-10 scope 1 approved at Gate 2: full Activity Log for Admin and role-scoped Subscriber views | Product owner selected the complete option over admin-only or dashboard-feed alternatives |
| 2026-11-29 | Activity events are appended only inside successful billing actions and written in one `localStorage` commit | Failed validation, declined payments, duplicates, and invalid cancellations must not create audit entries |

## Versions
| Version | Date | Changes |
| ------- | ---- | ------- |
| v1.0 | 2026-11-29 | Built Version 1 in `index.html`: shell, `localStorage` store, Admin & Subscriber dashboards, subscribers CRUD, manual invoice generator, invoices list/detail, accept & pay payments with receipts, settings, and `#/__tests` |
| v1.0 (fix) | 2026-11-29 | Bug fix: `UTILS.formatDate` now formats stored dates in UTC so date-only invoice dates no longer shift a day in timezones behind UTC; regression test added to `#/__tests` |
| v1.1 | 2026-11-29 | Added F-09: **Export CSV** buttons on filtered Invoices and Payments tables; UTF-8 BOM, RFC 4180 quoting, and spreadsheet formula-injection escaping; shared role-scoped query helpers used by both tables and exports; self-tests extended |
| v1.2 | 2026-11-29 | Added F-10: **Activity Log** at `#/activity` with newest-first events, type/actor/subscriber filters, search, pagination, and links; schema v1→v2 migration adds `activity` without data loss; seed history derived from demo records; audit events written for invoice generation, payment recording, and cancellation; self-tests extended to 11 |

## Feedback and open questions
- ✅ Gate 3: v1.0 accepted by the product owner on 2026-11-29.
- ✅ Gate 4: committed locally as `7dbfeb9` (`feat(billing): build PulseBill v1.0 single-file prototype [v1.0]`). No remote is configured, so nothing was pushed.
- Local-only Git identity used for the commit: `OpenCode Agent <agent@localhost>` (no global Git config was changed).
- ✅ Gate 3: v1.1 (F-09, CSV export) accepted by the product owner on 2026-11-29.
- ✅ Gate 4: v1.1 committed locally with message `feat(export): add filtered CSV export [v1.1]` (no remote is configured, so nothing was pushed).
- ✅ Gate 2: F-10 / v1.2 scope 1 (full Activity Log for Admin + role-scoped Subscriber) approved by the product owner on 2026-11-29.
- ✅ Gate 3: v1.2 (F-10, Activity & audit history) accepted by the product owner on 2026-11-29.
- ✅ Gate 4: v1.2 committed locally with message `feat(activity): add role-scoped audit log [v1.2]` (no remote is configured, so nothing was pushed).
