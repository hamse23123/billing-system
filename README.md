# PulseBill — Subscriber Billing System

A self-contained, single-file (`index.html`) billing prototype built following [AGENT_PLAYBOOK.md](AGENT_PLAYBOOK.md).

## How to open

1. Double-click `index.html` to open it in any modern browser (Chrome, Edge, Firefox, or Safari). No server, `npm`, or build step is required.
2. Use the **Role Switcher** in the sidebar/header to toggle between **Admin** and **Subscriber** views (including choosing which demo subscriber to preview).

## Key capabilities (v1.2 — Level 1 Prototype)

- **Admin:** View billing KPIs and charts, manage subscribers, manually generate invoices with line items, view all generated invoices, accept/record payments (full or partial), cancel invoices, and configure settings.
- **Subscriber:** View own balance, open invoices, invoice details, and payment history/receipts, and submit simulated online payments.
- **CSV export:** On **Invoices** or **Payments & Receipts**, click **Export CSV** to download the currently filtered, role-scoped rows. Cells are spreadsheet-safe (UTF-8 BOM, quoted, formula-injection escaped).
- **Activity Log:** Visit `#/activity` to audit invoice generation, payments, and cancellations. Admins see all events; Subscribers see only activity for their own account. Filter by type, actor, subscriber (Admin only), or free text.
- **Self-tests:** Visit `#/__tests` in the browser to run built-in unit tests for validation schemas, billing rules, CSV escaping, and activity scoping without touching stored data.

## Data storage & reset

- At **Level 1 (Prototype)**, all data is fake seed data stored locally in your browser's `localStorage` under the `pulsebill:` prefix. Existing v1 demo data is upgraded to schema v2 automatically, preserving saved records and adding an empty activity log (or seed history on reset).
- To restore the initial demo dataset at any time, go to **Settings → Reset demo data**; this replaces subscribers, invoices, payments, and activity events together.
