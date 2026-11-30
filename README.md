# Onurlu Retail Platform

The in-house ERP and operations platform of **Onurlu Group**, a regional retail group in Yalova, Türkiye. It runs the group's authorised Bosch appliance stores, its İstikbal and Mondi furniture stores and its Karaca housewares business. Store consultants, store managers, warehouse and delivery teams, finance and management all work in it every day.

I designed and shipped it while serving as the group's general manager, and I run it in production.

> **The source code is private** — it contains the company's business rules and customer data model. This repository documents what the system does and how it is built. Screenshots are from production with customer data blurred.

![Module selection](screens/module-select.jpg)

## What it does

| Area | What it covers |
|---|---|
| **Sales** | Appliance order entry with campaigns, payment channels (card POS, in-store instalments, consumer credit) and approval codes. Furniture orders are imported straight from the supplier's SAP order-form PDFs: a parser extracts lines, discounts and payment plans and validates that line items add up to the order total before anything is saved. |
| **Delivery & installation** | A pool of orders waiting to be scheduled, a drag-and-drop weekly programme per installation team, delay tracking, and a day-lock so a finished day cannot be edited by accident. |
| **Stock & pricing** | Multi-warehouse stock with transfers and counts, supplier price-list imports, and a cost-to-margin chain that keeps the cost a sale was made at. |
| **Money** | Commission and payout reports, payroll, instalment tracking, and reconciliation of supplier collection reports against the system's own records. |
| **Management** | Daily revenue by store and consultant, monthly targets, bonus-tier calendars, and an iPhone-installable PWA for managers. |
| **Customers** | Customer records shared across business lines, follow-up lists, and SMS campaigns with consent tracking. |
| **Ops office** | An in-app operations board: requests and bugs reported by staff become work items, are assigned to automated workers by area, and only go live after the owner reviews and approves them. |

![Furniture overview](screens/furniture-overview.jpg)

## How it is built

```mermaid
flowchart LR
    U["Browser / iPhone PWA<br/>staff · managers · warehouse"] --> M["Next.js middleware<br/>auth · sector wall · device gate"]
    M --> P["Pages (App Router)<br/>180+ screens"]
    M --> A["API routes<br/>400+ endpoints"]
    A --> X["Permission matrix<br/>role × page × action, single source"]
    A --> DB[("Supabase Postgres<br/>RLS deny-all · audit log")]
    A --> I["Integrations<br/>SAP order PDFs · supplier e-mails · SMS · marketplaces"]
```

- **Stack:** Next.js 14 (App Router), TypeScript, React, Tailwind CSS, Supabase (Postgres, Auth, Storage), Vercel.
- **Size:** roughly 300k lines of TypeScript, 180+ pages, 400+ API routes and 320+ SQL migrations.
- **Data access:** every table is row-level-security *deny-all*. The browser never queries the database directly; all reads and writes go through server API routes that check the permission matrix first.
- **Access control:** one permission matrix (role × page × action) is the single source for menus, page guards and API guards. Store groups decide which stores a person sees, and business lines are walled off from each other.
- **Migrations:** dated, ordered SQL files per business line, applied manually and confirmed before dependent code is merged.

![Delivery planning](screens/delivery-planning.jpg)

## Quality gate

Nothing reaches `main` (which deploys automatically) unless one command, `npm run kapi`, is green. It picks the right set of checks for the change:

1. TypeScript type check.
2. **12 regression suites with more than 8,000 checks**: order-PDF parsing, security, permissions, dashboards, reconciliation, construction module and more. Each production incident leaves a named check behind so it cannot come back.
3. Production build.
4. A headless-Chromium smoke test that logs in as every role and compares the menu each one sees against a reviewed golden list, so a permission change can never silently hide or expose a page.

![Daily revenue](screens/daily-revenue.jpg)

## Ops office

![Ops office](screens/ops-office.jpg)

Staff report bugs and requests from a support button on every page. Each item lands on a board with an owner by area (appliances, furniture, finance, website…). Finished work waits in a single review branch, and goes live only after the owner approves it and the quality gate passes.

## History

- **2019:** first version, *Onurlu Denetim*: Node.js, Express, MongoDB, server-rendered views for stock, orders and delivery.
- **2026:** rebuilt from scratch as this platform and moved store by store from spreadsheets into the system. Appliances went live first, then furniture, then Karaca and the management dashboards.
