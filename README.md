# Onurlu Retail Platform

The in-house platform of **Onurlu Group**, a family business group in Yalova, Türkiye. One Next.js application runs four business lines and the group's public face:

- **Appliances**: authorised Bosch stores plus a consignment branch
- **Furniture**: İstikbal and Mondi stores
- **Housewares**: the Karaca business
- **Construction**: residential projects (Onurlukent, 240 units; OnurluSemt, 58 units)
- **Public**: the group website [onurlugrup.com](https://www.onurlugrup.com), the project pages and the sales-office showroom

Store consultants, store managers, warehouse and installation teams, site staff, finance and management use it every day.

I designed and shipped it while serving as the group's general manager, and I run it in production.

> **The source code is private.** It contains the company's business rules and customer data model. This repository documents what the system does and how it is built. Screenshots are from production with customer and staff data blurred.

![Module selection](screens/module-select.jpg)

## At a glance

| | |
|---|---|
| Business lines | Appliances · Furniture · Housewares · Construction, plus shared group modules |
| Screens | 180+ pages (ERP, sales showroom, public website) |
| API | 400+ route handlers, 17 scheduled jobs |
| Code | ~300k lines of TypeScript |
| Database | Supabase Postgres, 290+ ordered SQL migrations |
| Users | Staff in 10+ stores, the warehouse, finance, management and the site office |

## Appliances (Bosch stores)

The group's oldest and largest line: five authorised Bosch stores, two warehouses and a consignment branch. This was the first part of the business moved off spreadsheets and onto the platform.

### Selling

- **Orders and campaigns:**
  - Bosch campaigns and bundle (set) offers are detected automatically from the basket.
  - The manufacturer's share and the store's share of each bundle discount are split per line.
  - If the basket changes after a set was applied, the set is checked again before the order is saved.
- **Payments:**
  - card POS with per-bank, per-instalment commission rates
  - consumer credit through a partner bank
  - in-store instalments: a plan split to the cent, a collection screen with overdue badges, and promissory notes printed three to an A4 page in the official layout
- **Order flow:** an order moves from *payment in progress* to *paid* automatically when the balance closes. It only becomes *ready for delivery* once it has a Bosch campaign-registration number (or a recorded exemption) and a revenue date.
- **Revenue ledger:** revenue is written only when a manager approves the sale. Withdrawing the approval or cancelling the order writes a reversal. An upgrade before delivery keeps the original revenue on its first day and writes only the difference on the day of the change.
- **Day to day:**
  - saved multi-product baskets that a consultant and a manager can open on the same screen
  - follow-up lists for customers who left without buying
  - a product lookup modelled on the Bosch dealer portal: stock by warehouse, reserved units and price per payment option

![Bosch product lookup](screens/bosch-product-lookup.jpg)

### Pricing

- **Bosch price lists:** two files are imported together (the sales list and the monthly price-difference list), with a row-by-row preview before saving.
- **Price-difference rules:** a difference applies by the month of sale, within the day window and per-customer quantity limit that each Bosch circular sets.
- **Store prices:** two in-store price levels per product, each the higher of *cost × margin factor* and *list price × (1 − maximum discount)*.
- **Price suggestions:** a nightly job proposes new prices for every product in stock. A manager approves or rejects them on a review screen; nothing changes automatically.
- **Price watcher:** a second job reads Bosch's public product pages twice a day and lists the products whose price differs.
- **Sale-time prices:** the list price, cost and rebates are frozen on each sale. Profit uses one formula everywhere: frozen cost − price-difference rebates − campaign support + payment commissions.

### Stock, purchasing and delivery

- **Purchase planner:** for each product it shows warehouse stock, confirmed and unconfirmed Bosch orders, sellable stock, reserved units and average monthly sales. From these it calculates months of cover before and after the new order, colour-coded so gaps stand out. Bosch's open-order report can be uploaded straight into it.
- **Stock control:**
  - a reservation engine ties units to orders, and the stock movement log records every change
  - transfers between stores, warehouses and the showroom
  - physical counts from an Excel template with a difference report
  - a monthly phone-first stock check where differences need an explanation and a manager's approval
- **Delivery:** a delivery picks a source warehouse per unit and locks the stock row, so the same unit can never leave twice. One delivery sheet is printed per order and can be reprinted. Daily dispatches can be reversed unit by unit, and a reversal can only happen once.

![Bosch purchase planner](screens/bosch-purchase-planner.jpg)

### Claims, online sales and control

- **Bosch claims:**
  - a monthly report of the price differences and campaign support Bosch owes the dealer, with the VAT breakdown and CSV export
  - a campaign-registration report showing what still needs registering, which claims are close to Bosch's deadline, and what was paid, pending or lost
  - Bosch's payment reports reconciled against the system's own expectation
- **Online sales:**
  - Trendyol and Hepsiburada orders are pulled in every five minutes, and admins get a notification for each new one
  - an e-commerce screen finds which stock can be sold online at a profit after marketplace commission, shipping and fixed fees
- **Paper receipts:** consultants write paper receipts from numbered 50-sheet books. The system finds skipped receipt numbers per book and sends finance a monthly summary.
- **Bonuses:** a store's daily revenue crossing a colour-coded threshold earns a bonus for everyone working that day. Monthly targets and a staff report sit alongside.

## Furniture (İstikbal & Mondi)

- **Orders from SAP PDFs:** consultants upload the supplier's SAP order-form PDF. A parser reads line items, discounts, payment plans and the delivery address. It checks that the lines add up to the order total before anything is saved. Re-uploading the same order shows a change diff instead of creating a duplicate.
- **Delivery planning:** a pool of orders waiting to be scheduled and a drag-and-drop weekly programme per installation team. A day-lock stops a finished day from being edited by accident. An installer payout report is calculated from completed deliveries.
- **After-sales:** warranty and service tracking (claim → product → part) and a returns module that follows SAP's separate return documents.
- **Costs and access:** a cost-to-margin chain built on supplier price-list imports. Store groups let the two Mondi stores see each other's orders while İstikbal stays separate.

![Furniture overview](screens/furniture-overview.jpg)

![Delivery planning](screens/delivery-planning.jpg)

## Housewares (Karaca)

Karaca is sold in two Karaca stores, a consignment branch and inside the Bosch stores. The module replaces the monthly sales spreadsheet the business used to run on.

- **Sales screen:**
  - works on a PC with a barcode scanner or on a phone as an installed app
  - scanning the same barcode again increases the quantity
  - items that are not in the catalog can be sold as free lines
  - one person can enter a whole day's sales and pick the salesperson for each sale
  - sales are reported by channel (each Karaca store, the consignment branch, the Bosch stores), so a Karaca sale made in a Bosch store is never lost; internal transfers to group companies are kept out of revenue totals
- **Catalog:** about 57,000 products, searched on the server by name, item code or barcode.
  - The supplier's catalog file is read in the browser and sent in chunks, so a 5 MB+ list never hits the upload limit.
  - The header row is found automatically even when two supplier files put it on different rows or order the columns differently.
  - A preview shows new products, price changes, unusual prices and conflicts before anything is saved. Missing columns never wipe existing values.
- **Not-found barcodes:** barcodes that were scanned but not found are collected in one list, and a manager can add the product by hand.
- **Stock:**
  - stock per product and location, with corrections that require a note and leave a movement record
  - stock can be loaded by pasting barcode and quantity, from Excel, or straight from the supplier's e-invoice XML, matched by item code and checked for duplicates
- **Stock counting:** sessions per store or warehouse with a barcode scanner or the phone camera. Several sessions can run at the same time, shelf by shelf or in different warehouses.
- **Shelf labels:** scan or search products, choose a style and size, and print on plain A4 from an exact preview. A one-off price change for a print never touches the catalog.
- **Returns and exchanges:** refunds, exchanges and document numbers. The limits are checked again in the database under a lock, so a sale cannot be refunded twice.
- **Month close:**
  - a closed month cannot be edited, using the same lock logic as the furniture line
  - a check finds payments or cheques still attached to cancelled sales
  - reports by channel, salesperson, payment and commission, cheques and returns, with Excel export
- **Franchise transfer:** the franchise moved between two group companies during the year. The old company's account was archived read-only, and sales continued in the new structure.

![Karaca shelf labels](screens/karaca-labels.jpg)

## Construction

- **Pricing engine:** pure functions shared by the server and the live preview. Coefficients cover floor, facade and view. A premium panel shows what each coefficient is worth per m² and what one step up or down changes in TL.
- **Cost engine:** construction cost is spread over the whole building, while revenue comes only from the developer's share of the units. The real cost per m² is calculated from that.
- **Payment plans:** a payment-plan builder replaced the old balloon-payment spreadsheet and outputs a PDF for the customer. Alternatives are compared by net present value.
- **Offers:** saved offers are snapshots. A quote given to a customer never changes silently when list prices move. Offer follow-up and deposit marking show which units are reserved.
- **Site office:** purchase requests, site expenses and frozen price lists.

### Sales showroom

A full-screen presentation used in the sales office: choose a project, tap a block on the aerial site plan, then a floor and a unit to see its plan and price. Customer-facing screens use the area terms buyers expect; management screens keep the title-deed terms. One small module translates between the two.

![Showroom: project selection](screens/showroom-projects.jpg)

![Showroom: site plan](screens/showroom-site-plan.jpg)

### Floor-plan pipeline

A separate Python tool turns the architects' DXF drawings into plan data. It extracts about 70% automatically; corrections are made in JSON. It then redraws every floor plan in the group's own visual style. The output is deterministic: the same input gives a bit-for-bit identical result.

## Public website: onurlugrup.com

The same application serves the group website on its own domain:

- **Pages:** a home page, sector pages (automotive, furniture, appliances, construction, housewares, car rental, second-hand), about, careers and contact.
- **Locations:** 15 store locations with opening hours and schema.org structured data.
- **Live content:** second-hand listings synced from the group's marketplace store, and a news section fed from the group's Instagram account. Contact-form messages land in the ERP.
- **Project pages:** public pages for the housing projects, without prices. Visitors pick a unit from the list and see its block on the site plan and its position on the floor plan.

![Website home](screens/website-home.jpg)

![Project page](screens/project-page.jpg)

![Unit picker on the project page](screens/project-plan-picker.jpg)

## Shared group modules

- **Customers & CRM:** one customer record across all business lines, including customers imported from the group's car dealership. SMS campaigns track the opt-in status registered with Türkiye's commercial-message consent system (İYS), and a WhatsApp Cloud API webhook receives messages.
- **Money:**
  - payroll for three business lines with different pay rules, plus personnel cards and leave tracking
  - commission tables and a payments calendar
  - collection reconciliation: supplier collection reports are checked against the system's own records, and Bosch collection e-mails are parsed automatically
- **Incoming invoices:** e-invoices are pulled from the accounting provider every 30 minutes, archived and read line by line.
- **Reports:** reports across business lines, monthly targets, and reminders.
- **Management cockpit:**
  - daily revenue by store and consultant, targets and a bonus-tier calendar
  - an iPhone-installable PWA for managers
  - a desktop cockpit window unlocked by per-device keys
- **Notifications:** web push, e.g. a weekday bank-check reminder and a monthly check of missing paper receipts.

![Daily revenue](screens/daily-revenue.jpg)

## How it is built

```mermaid
flowchart LR
    U["ERP users<br/>stores · warehouse · finance · site office"] --> M["Next.js middleware<br/>auth · sector wall · device gate · country filter"]
    V["Public visitors<br/>onurlugrup.com · project pages"] --> M
    M --> P["Pages (App Router)<br/>ERP · showroom · website"]
    M --> A["API routes<br/>400+ endpoints"]
    C["17 scheduled jobs"] --> A
    A --> X["Permission matrix<br/>role × page × action, single source"]
    A --> DB[("Supabase Postgres<br/>RLS deny-all · audit log")]
    A --> I["Integrations"]
```

- **Stack:** Next.js 14 (App Router), TypeScript, React, Tailwind CSS, Supabase (Postgres, Auth, Storage), Vercel. Python for the floor-plan pipeline.
- **Integrations:**
  - SAP order PDFs
  - e-invoice provider (Luca)
  - Bosch collection e-mails
  - Trendyol and Hepsiburada
  - SMS (Netgsm) and WhatsApp Cloud API
  - Instagram
  - Web Push
- **Data access:** every table is row-level-security *deny-all*. The browser never queries the database directly; all reads and writes go through server API routes that check the permission matrix first.
- **Access control:**
  - one permission matrix (role × page × action) is the single source for menus, page guards and API guards
  - business lines are walled off from each other, and store groups decide which stores a person sees
  - a read-only management role is blocked from every write on the server, not only in the UI
- **Migrations:** dated, ordered SQL files per business line, applied manually and confirmed before dependent code is merged.

## Quality gate

Nothing reaches `main` (which deploys automatically) unless one command, `npm run kapi`, is green. It picks the right set of checks for the change:

1. TypeScript type check.
2. **12 regression suites with more than 8,000 checks**: order-PDF parsing, security, permissions, dashboards, reconciliation, construction and website, and more. Each production incident leaves a named check behind so it cannot come back.
3. Production build.
4. A headless-Chromium smoke test that logs in as every role and compares the menu each one sees against a reviewed golden list, so a permission change can never silently hide or expose a page. Website-only changes skip this step.

## Ops office

![Ops office](screens/ops-office.jpg)

Staff report bugs and requests from a support button on every page. Each item lands on a board with an owner by area (appliances, furniture, housewares, construction, finance, website…). Finished work waits in a single review branch, and goes live only after the owner approves it and the quality gate passes.

## History

- **2019:** first version, *Onurlu Denetim*: Node.js, Express, MongoDB, server-rendered views for stock, orders and delivery.
- **2026:** rebuilt from scratch as this platform and moved store by store from spreadsheets into the system:
  1. appliances
  2. furniture
  3. Karaca and the management dashboards
  4. construction, the sales showroom and the public website
