# Freight ERP

ERP, CRM and freight system for a sea and air cargo company that consolidates goods from warehouses in China and delivers them to customers in Indonesia. It replaced a set of spreadsheets that every team edited by hand. It runs on a plain PHP and MariaDB shared hosting account. The code is private; this page describes it.

![Owner dashboard: one card per division with what is late](screenshots/dash.jpg)

## At a glance

- **What it is:** ERP, CRM and freight system for a China to Indonesia sea and air cargo company, replacing hand-edited spreadsheets.
- **Stack:** PHP 8.3 (no framework), MariaDB 11, vanilla JS single-page app, WhatsApp (sending gateway and Cloud API), Anthropic Claude API, Meta Marketing API, Web Push, SSH deploy scripts.
- **My role:** lead developer in a team of two: 887 of 1,541 commits are mine.
- **How it was built:** 1,514 of 1,541 commits were made with Claude Code and carry its co-author tag. Requirements, review, testing and releases stayed with the two developers.
- **Period:** Aug – Nov 2026.

## How the business works

This section describes the business as the code and the internal flow documents model it. Industry terms are explained where they first appear.

### Services

The code knows three service types:

| Service | What it is | Billed by |
|---|---|---|
| LCL by sea | Less than container load: goods from many customers share one container | CBM (cubic metres) |
| By air | Air freight for small or urgent goods | Chargeable kg |
| Purchase | A deal type that requires an assigned purchasing staff member; its goods then move as sea receipts | CBM, as sea receipts |

Full container load (FCL, one customer per container) was requested as a separate module and put on hold before it was built. The service is door-to-door: from the supplier's handover at the China warehouse to the customer's address in Indonesia.

### The flow of goods

1. **Lead and deal.** Leads come from social media, ads and referrals. Customer service answers questions, quotes price and transit, and logs the deal. On a deal a WhatsApp group is opened with the customer, their marketing person and the packing list admin.
2. **Marking code.** Marketing registers the customer and gives them a marking code plus the address of the China warehouse. The marking code is a short label the customer's suppliers write on every carton. It is the only way the warehouse knows whose goods a box belongs to. A suffix tells the mode, for example `ABC-SEA`.
3. **Receiving in China.** The company works with agent warehouses in two cities in China. The agent's system exports each day's arrivals: agent warehouse number, marking, cartons, CBM, weight, item names in English and Chinese, courier tracking number, date in. Each arrival becomes one **warehouse receipt** in the ERP. Goods received at the second warehouse can be moved and loaded into a container from the first.
4. **Packing list.** The packing list admin asks the customer for item details and the goods' invoice, fills them in per receipt, and attaches photos. A receipt is "NOT DONE" until the fields marketing and the packing list admin own are complete, including the agreed freight price.
5. **Consolidation.** The import admin decides which receipts go into which container. A 40-foot high-cube container is planned for about 68 CBM. Receipts waiting for a container sit in a holding list per warehouse.
6. **Customs check.** All receipts in a container are merged into one packing list per container with item details and goods value. The shipping admin checks it with customs before loading. Goods are categorised by type, including two restricted categories for goods under Indonesian import restrictions ("lartas"). The ERP exports the customs sheets in the exact bilingual (English and Chinese) templates the customs team used.
7. **Shipping.** The shipping admin books the vessel and container and keeps the timeline: loading date, departure, ETA, actual arrival, start of customs clearance, completion. Ports of loading in the demo data are two major Chinese ports; port of discharge is Jakarta. The ETA shown to customers is the actual arrival plus a buffer of N days set per container.
8. **Arrival and unloading.** When the container is complete, the Jakarta warehouse checks each marking: cartons received against cartons on the packing list, condition, and at least one photo. Marketing separately confirms each customer's receipt data and delivery preferences.
9. **Invoice.** Finance bills each customer for their receipts in the container.
10. **Delivery note and last mile.** A delivery note releases goods from the warehouse. Delivery options in the code: company vehicle (free or charged to the customer), onward freight forwarder (expedition) for customers outside the city, app-based van rental, pickup at the office or warehouse. Drivers take photos before leaving and at handover.

### Pricing

- **Sea cargo is priced per CBM.** Each receipt carries an agreed price per m³ (the "freight deal"). Earlier versions fell back to a customer default and then to a price per goods category with dated price history; since October 2026 an empty freight deal blocks billing for that receipt instead of guessing.
- **Minimum charge.** Each receipt is billed at least a small minimum CBM.
- **Overweight surcharge.** Dense cargo pays extra per kg above a threshold of kg per CBM. The default threshold is 500 kg per m³; it can be negotiated per customer or per receipt.
- **Air freight is priced per chargeable kg.** Volumetric weight is L × W × H ÷ 6000. Chargeable weight has a 1 kg minimum and rounds up per 0.5 kg. Air receipts are re-measured in Jakarta and the Jakarta measurement wins. Consolidated air shipments carry a consolidation fee, and China local shipping can be added.
- **Invoice lines,** in the order finance reads them: freight, overweight, local charges China, packaging fee, tax refund, local charges Indonesia, discount, total.
- **Payment terms per customer:** CASH (pay before delivery) or TOP (terms of payment) from H+3 to H+30 days after the invoice date.

### Statuses

| Object | Statuses |
|---|---|
| Warehouse receipt (sea) | Waiting in China warehouse → Loading → Departed → Arrived in Jakarta → Customs → Out for delivery → Done (plus Return and Void) |
| Container | Waiting → Loading → Departed → Arrived → Start Customs → Complete |
| Air receipt | Waiting → Ready → Shipping → Customs → Complete |
| Invoice | Draft → Sent → Paid (or Cancelled), with ageing buckets for overdue |
| Delivery note | Ready to Ship → Scheduled → On Delivery → Delivered |

An air receipt moves to Ready only when it has a price per kg and a shipping type, and to Complete only with an arrival date, a photo and the Jakarta re-measurement. A delivery note moves to Scheduled when the delivery details are complete, and to On Delivery only from the driver's screen after the "before" photos are uploaded.

### Who does what

| Who | What they do in the app |
|---|---|
| Customer service | Logs deals on a kanban board, daily chat counts, and the WhatsApp inbox of the customer service number |
| Marketing | CRM per marking code, customer radar (who has gone quiet), packing-list and customs confirmations, own targets and receivables |
| China warehouse | Imports the agent's warehouse export (XML, CSV, XLSX), fixes marking codes, uploads photos per receipt |
| Packing list and import admin | Fills item data per receipt, assigns receipts to containers, exports customs sheets |
| Shipping | Container timeline from Waiting to Complete, status blasts to every customer in a container |
| Jakarta warehouse and drivers | Unloading check per marking with photos, stock still in the warehouse, delivery calendar, delivery notes, proof of delivery |
| Finance | Invoices from container data, payments, corrections, refunds, commissions, receivables reports, WhatsApp billing blasts |
| Owner | A control room across all divisions, approvals, user and permission management, "log in as" another user |
| Customers | A client portal (marking code and PIN) and a public tracking page per receipt number |

### Recurring problems and how the system answers them

| Problem (from the code and the internal notes) | What the system does |
|---|---|
| Suppliers write marking codes wrong, or the agent uses its own alias | Unknown markings are mapped once and remembered. Dash and underscore spellings are read as the same marking. An unknown marking creates a bare customer record to fill in later, so no receipt is dropped. |
| The same warehouse export is imported twice | Receipts are matched on the agent's warehouse number, so a re-import creates nothing new. A correction import never blanks a field the file does not carry. |
| Warehouse files change layout | One warehouse once swapped its weight and volume labels. The importer reads by column position and recognises the volume column from the numbers (volume per carton × cartons); if nothing matches, the file is rejected instead of guessed. |
| Customers dispute CBM or weight | Each receipt keeps two numbers: the packing list figure from the warehouse and the billed figure. Finance proposes a change with a reason, operations approves it, and the original stays for comparison. |
| Dense cargo fills weight before volume | Overweight surcharge above a negotiable kg-per-CBM threshold, printed on the invoice with the kg it is based on. |
| Invoices go out before the data is final | An invoice cannot be printed or sent until marketing has confirmed every receipt in it and the Jakarta warehouse has checked every marking. A carton shortfall or damage moves the invoice to manual sending. |
| Goods leave before payment | CASH customers need a payment before a delivery note can be issued. TOP customers do not, unless they have an overdue invoice; then a team leader must approve, once, per invoice. |
| Customers ask on WhatsApp where their goods are | Container status changes go to every customer in the container by WhatsApp. The client portal shows each receipt's stage, with push notifications for stage changes, new invoices (without amounts) and deliveries. A public tracking page works per receipt number. |
| Proof of delivery photos are reused | Each photo carries its original EXIF time and device, read before the browser resizes it. A photo taken more than 30 minutes before upload is flagged. Time, device, uploader and delivery note number are stamped on the image. |
| Billing blasts double-charge customers | See "One WhatsApp message per request" under Technical decisions. |
| Customers pay by sending a screenshot | The Claude API reads the transfer receipt and suggests the matching invoice; finance confirms. |

## Main features

- **Container management sheet (CMS) in the browser.** One row per warehouse receipt with filters, saved column layouts per group and per person, bulk edit, and an Excel export in the template the customs team used.
- **Agent import with dedup** for three source formats, including one warehouse whose files put several carton sizes of one receipt on separate rows.
- **Invoices built from receipts,** held until marketing confirmation and the unloading check are both done.
- **Delivery notes gated by payment terms,** with a separate approval when a TOP customer has an overdue invoice.
- **WhatsApp everywhere.** Billing, delivery schedules and container status updates go out through a WhatsApp sending gateway; the customer service inbox uses the WhatsApp Cloud API. With no token configured every send is a dry run.
- **AI reading of transfer receipts** with a manual queue when no API key is set.
- **Per-division analytics** with a shared period picker (day, week, month, year, custom) and comparison to the previous period. Each number opens the rows behind it, and tests check that the two always match.
- **Air freight module** with its own status chain, volumetric weight and re-measurement in Jakarta.
- **Commissions per container** for marketing staff, the marketing team leader and tele-marketing, frozen when marked paid.
- **Case handling:** marketing files a cargo problem with the affected receipts, a team leader analyses it, the owner decides, finance records any refund transfer.
- **Operations tooling:** error log with an id in every error message, a process monitor for the shared host's PHP process limit, audit log on every write.

| Container list | Invoices (finance view) |
|---|---|
| ![Container list](screenshots/cont.jpg) | ![Invoice list](screenshots/inv.jpg) |

![CMS list as seen by a marketing user](screenshots/cms.jpg)

Screenshots come from a local demo database filled by a script. All names, marking codes, numbers and amounts in it are made up. The brand mark, real first names and an internal feature name were painted over for this repository.

## Shipment flow end to end

```mermaid
flowchart LR
    CS[Customer service<br/>deal board] --> MKT[Marketing<br/>CRM + marking code]
    MKT --> WHCN[China warehouse<br/>agent import]
    WHCN --> PL[Packing list<br/>item data, photos]
    PL --> CONT[Container<br/>Waiting to Complete]
    CONT --> KONF[Marketing confirmation<br/>+ unloading check]
    KONF --> INV[Invoice<br/>finance]
    INV -->|CASH: paid<br/>TOP: no overdue| SJ[Delivery note]
    SJ --> DRV[Driver<br/>photos before and after]
    DRV --> DONE[Delivered]
    CONT -. status updates .-> WA[(WhatsApp)]
    INV -. billing blast .-> WA
    SJ -. schedule .-> WA
    CONT -. tracking .-> PORTAL[Client portal<br/>+ public tracking]
```

## Architecture

```mermaid
flowchart TB
    subgraph Browser
        SPA["Staff SPA<br/>vanilla JS, no build"]
        PORTAL["Client portal PWA<br/>service worker, push"]
    end
    subgraph Host["Shared hosting (PHP 8.3, MariaDB)"]
        IDX["Front controller"]
        ROUTER["Router<br/>one route table, auth, CSRF, CSP"]
        API["API handlers<br/>265 files, 286 routes"]
        LIB["Business rules<br/>invoice, delivery note, RBAC, blast"]
        CRON["Scheduler<br/>cron every 5 min"]
        DB[(MariaDB<br/>86 tables)]
    end
    EXT["WhatsApp gateway, WhatsApp Cloud API,<br/>Claude API, Meta Ads, SMTP, Web Push"]
    SPA --> IDX
    PORTAL --> IDX
    IDX --> ROUTER --> API --> LIB --> DB
    CRON --> LIB
    LIB --> EXT
```

- One front controller serves the app shell or passes `?r=<route>` to the router.
- One route table holds all 286 routes, each with a method, a handler file and flags (public, upload). 24 are public: login, tracking, webhooks, client portal.
- Roles and permissions live in the database, are seeded from code, and the owner edits them in the UI. Roles without money access never receive price or amount fields from the API.
- A cron job every five minutes runs billing reminders, the WhatsApp queue and push notifications. Page requests do not run jobs while the cron is alive.

## Data model

137 numbered SQL migrations build 86 tables. The core entities:

```mermaid
erDiagram
    customers ||--o{ shipments : "owns (marking code)"
    customers ||--o{ agent_aliases : "agent marking aliases"
    containers ||--o{ shipments : carries
    goods_types ||--o{ shipments : "category"
    shipments ||--o{ shipment_items : "carton sizes"
    customers ||--o{ invoices : billed
    invoices ||--o{ invoice_lines : lines
    shipments ||--o{ invoice_lines : "billed in"
    invoices ||--o{ payments : paid
    invoices ||--o{ payment_corrections : "refund or top-up"
    customers ||--o{ delivery_notes : receives
    delivery_notes ||--o{ delivery_note_lines : lines
    shipments ||--o{ delivery_note_lines : "delivered in"
    containers ||--o{ unloading_checks : "per marking"
    customers ||--o{ unloading_checks : "per marking"
    users ||--o{ user_roles : has
    roles ||--o{ user_roles : grants
```

Entity names are translated to English here; the real tables use Indonesian names for some of them.

| Entity | Holds |
|---|---|
| Customer | Marking code (unique), billing and delivery contacts, payment term, marketing owner, overweight threshold, portal PIN hash |
| Shipment (warehouse receipt) | Agent warehouse number (unique, used for dedup), tracking number, cartons, CBM, kg, billed CBM and kg, goods type, freight deal, status, container, invoice, delivery note |
| Container | Batch code, physical container number, ports, dates for each stage, ETA shown to customers |
| Invoice, lines, payments, corrections | Header with discount, local cost and correction; lines per receipt; payments (a negative row voids a wrong entry); refunds and top-ups |
| Delivery note | Vehicle and driver, recipient, timestamps for each status, proof photos |
| Unloading check, marketing confirmation | One row per marking per container; both gate invoicing |
| Files | Photos and attachments for every module, with EXIF time and device for proof photos |
| Audit log, error log, process log | Every write, every server error with an id, and per-request timing |

## Integrations

| Integration | What it does |
|---|---|
| WhatsApp sending gateway | Invoices with PDF, billing reminders, delivery schedules, container status updates, commission and refund notices to staff. Two channels (finance and delivery) with separate tokens and no fallback between them. Empty tokens mean dry run. |
| WhatsApp Cloud API | Customer service inbox for the official number, running alongside the WhatsApp Business app on the phone (Coexistence). A signed webhook stores incoming messages and replies sent from the phone; the inbox tracks response time per chat. Phase 1 sends nothing. |
| Claude API | Reads a customer's transfer screenshot: whether it is a transfer, amount, date, destination account. The server then matches the amount against the customer's open invoices itself (within 1 percent or a small fixed amount) instead of trusting the model's pick. Finance makes the final call. Without an API key the receipt goes to a manual queue. |
| Meta Marketing API | Pulls daily spend, impressions, clicks, lead forms and started WhatsApp chats per campaign into an ads pipeline screen with a funnel, a daily chart and cost per lead per campaign. The pull runs on the scheduler. Token and account id live in settings, not in git. |
| Web Push (VAPID) | Notifications to the client portal: receipt stage changes, new promotions, new invoices (never with amounts), delivery notes leaving and arriving. A cron pass computes events per subscribed customer and sends only ones not yet logged, so nothing is sent twice. |

## Technical decisions and why

- **No framework, no Node on the server.** The host offers PHP and MySQL only, so the app is plain PHP with a hand-written router and a JS frontend that needs no build.
- **One route table.** Every endpoint is one line with its method and flags, so the attack surface can be read in one place. All POSTs must be JSON and carry a CSRF header; a cross-site HTML form cannot send that without a preflight.
- **Session lock released on GET.** PHP holds the session file lock for the whole request. Parallel dashboard calls used to queue for up to 4.4 seconds in production; read handlers now release the lock early.
- **One WhatsApp message per request.** The host cuts requests after about a minute without logging anything. A 50-invoice blast once died halfway and the retry billed 8 customers twice. Blasts now run as a client-driven loop, one message per request, behind a database lock. A send whose outcome is unknown is stored as "uncertain" and skipped on retry.
- **A single date validator.** Production MariaDB runs without strict SQL mode, so an invalid date is saved silently as `0000-00-00`. Every date from outside goes through one validator, and a test fails if the old patterns come back.
- **Money hidden at the API.** Roles without money access get responses with price and amount fields removed. Smoke tests log in as each role and check the JSON.
- **Open tabs reload themselves after a deploy.** The asset version is the newest modification time of the JS and CSS files. The API returns it in a header and the SPA reloads when it changes, but not while a dialog or unsaved form is open.
- **Errors always return JSON with an id.** Uncaught exceptions and fatal errors are logged and the user sees an error number with the route. Known causes get a fix suggestion in the log.
- **Strict CSP.** `script-src 'self'` with no inline scripts; a test checks the tutorial pages too.
- **Computed, not stored.** Deal closing, warehouse stock and "invoice ready to bill" are derived when read, so they cannot drift from the receipts they describe.

## What I decided, what the agent did

Five moments from the shared work journal and commit messages, after I joined on 9 Sep 2026. Customer codes, staff names and amounts tied to a customer are removed. How the problems were found is in [PROBLEM-DISCOVERY.md](../PROBLEM-DISCOVERY.md).

**15 Sep 2026: FCL module put on hold (scope cut).**
- Request: a new module for full container load and for internal finance, sent as a short note on 14 Sep.
- Decision: hold it before writing any code.
- Why: the note did not say how FCL is billed (per container or per CBM), which documents it needs, or whether "internal finance" meant cost per container or office cash.
- Agent: wrote the four open questions into the pending list.
- Source: commit 2026-09-15, pending list.

**29 Sep and 12 Oct 2026: where the freight price comes from (design changed twice).**
- Question: should a standing freight price per customer fill in a receipt that has none?
- Decision on 29 Sep: show the customer price as a suggestion only, never lock it in. Production data showed one customer with six prices in 30 days, so an automatic default would bill wrong amounts.
- Decision on 12 Oct: drop the customer and category fallbacks completely. A receipt with no freight price cannot be billed and stays "NOT DONE".
- Why: the customer price had already left the form, but 36 customers still held old prices that showed in grey on screen and were used in billing.
- Agent: checked production before the change (no invoiced receipt lacked a price, 41 receipts not yet invoiced did), changed the billing function and added tests.
- Source: project journal 2026-09-29, commit 2026-10-12.

**1 Oct 2026: delivery fees that were never billed (requirement written before code).**
- Finding: the fee for delivering to the customer's address was recorded on 4 of 15 delivery notes in production and never billed. The invoice header already had a "local charges" field, and I kept the two apart: that field belongs to the freight bill, this fee belongs to the delivery note.
- Decision: a separate delivery-fee invoice, with a flag on each note saying whether the company or the customer pays. A unique key in the database, not only a check in code, so one delivery note can never be billed twice. Fees the company pays are never sent to the customer. The 4 old notes were not backfilled; only notes completed after the release count.
- Why: the fee was real money that no screen could bill.
- Agent: wrote the plan into the journal and asked for approval before coding, then built the migration, screens and PDF, and 42 new checks.
- Source: project journal 2026-10-01.

**1 Oct 2026: correction on a part-paid invoice (proposal rejected, then redesigned).**
- Finding: after release, the correction field was open on 5 production invoices. For part-paid ones, the screen offered a correction equal to the whole open balance, over Rp 100 million in one case. The agent flagged this and proposed a Rp 500,000 limit or owner-only approval.
- Decision: no amount limit and no owner-only rule. The one rule stays: a correction must bring the balance to exactly zero, checked on the server. The journal records the decision without a longer reason.
- Change the same afternoon: a correction no longer changes the invoice total or prints on the PDF. A negative correction means money returned. It is settled as its own refund or top-up record, and the receivables report reads it.
- Source: project journal 2026-10-01.

**1 Oct 2026: WhatsApp invoice blast billed customers twice (production bug).**
- What happened: at 15:13 and 15:29 a blast of about 50 invoices for one container ran in a single request. The host cuts requests after about a minute without logging anything. The screen showed "invalid response", the list did not reload, and the next blast sent again to customers who already had their invoice. At least 8 customers received it more than once.
- Fix one, live at 17:02: a check step that validates the whole selection without sending; sending in small parts; invoices already sent are skipped unless a resend is chosen; one blast at a time across users, behind a database lock; the list always reloads.
- Fix two, live at 23:40: one message per request. A send with no readable answer from the gateway is stored as "uncertain", not "failed", because the message may have arrived. Retries skip it. The same loop now covers delivery notes and delivery-fee invoices, which still had the old long request.
- Why: the remaining double-billing path was a timeout recorded as a failure and then sent again.
- Agent: wrote both fixes and a fake gateway to test normal, slow (30 seconds) and silent answers. The second commit lists my request for a longer wait on the gateway plus two findings from code review.
- Source: commits 2026-10-01, project journal 2026-10-01.

## What I learned

- **Shared hosting sets the architecture.** One PHP process limit is shared by the ERP, the HRIS, webhooks and cron. A burst of HTTP 503 errors looked like a code bug and turned out to be that limit. The answer was measurement first: a process monitor per request, an error log with ids, and moving long work out of page requests.
- **Anything that touches money must be idempotent.** The double-billing incident came from a timeout nobody logged. Recording "uncertain" as its own state, separate from failed, is what made retries safe.
- **Keep the warehouse's number and the billed number apart.** Overwriting the original figure lost the evidence needed when a customer disputed a bill.
- **Production differs from development in ways tests do not show.** Non-strict SQL mode, request time limits and an untouched old browser tab all caused bugs that only appeared live. Each now has a guard and a test.
- **Two developers and two AI sessions need written coordination.** A journal in the repository, file ownership by area and a deploy script that checks history prevented most overwrites.

## Limitations

- Built for one company. Business rules are hard-coded; it is not a multi-tenant product.
- UI, identifiers, comments and internal documents are in Indonesian.
- The main frontend file is about 13,500 lines.
- No Docker setup and no CI on the main branch.
- The tests need a running MariaDB and, for HTTP smoke tests, a running dev server. One unit test depends on production data.
