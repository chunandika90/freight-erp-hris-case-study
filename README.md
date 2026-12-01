# Freight ERP and HRIS: case study

Two internal systems built for one company: a sea and air cargo business that consolidates goods from warehouses in China and delivers them to customers in Indonesia, with about 30 staff. This repository describes what the systems do and how they were built. The application code and all real data stay private.

- [`erp/`](erp/README.md): ERP, CRM and freight system that replaced a set of hand-edited spreadsheets.
- [`hris/`](hris/README.md): HR and payroll system that replaced a hosted payroll service.

How the problems were found, what came first and what was left out: [PROBLEM-DISCOVERY.md](PROBLEM-DISCOVERY.md).

![Owner dashboard of the ERP, demo data](erp/screenshots/dash.jpg)

## At a glance

- **What they are:** an ERP for the whole shipment chain (sales, China warehouse, packing list, containers, invoices, delivery notes, client portal) and an HRIS (GPS and selfie attendance, leave, reimbursement, formula-based salary components, payroll, PDF payslips).
- **Stack:** plain PHP 8 without a framework, MariaDB (ERP) and SQLite or MySQL (HRIS), vanilla JavaScript single-page apps with no build step on the server, shared PHP hosting.
- **My role:** ERP: lead developer in a team of two, 887 of 1,541 commits. HRIS: built alone, from requirements with HR and finance to rollout.
- **How they were built:** with Claude Code, Anthropic's AI coding agent. ERP: 1,514 of 1,541 commits carry its co-author tag. HRIS: 372 of 482 commits carry it, and 94 more are automated CI builds. Requirements, review, testing and releases stayed with the developers.
- **Period:** ERP Aug – Nov 2026. HRIS Sep – Nov 2026.

## The business problem

A shipment passes through many hands: customer service closes the deal, marketing registers the customer's marking code, the China warehouse receives the boxes, packing list admins collect item data, shipping books the container, finance bills, and the Jakarta warehouse delivers. Before the ERP, each step lived in its own spreadsheet. Numbers drifted between sheets, invoices were built by hand, nobody could see which customer was waiting on which team, and customers asked by WhatsApp where their goods were.

Payroll had a similar gap. Attendance was exported every month and matched to salaries with spreadsheet lookups, and salary rules lived in cell formulas. Payroll itself ran on a hosted payroll service. The HRIS replaced that service with one web app that keeps attendance, requests and salary rules in the same database.

## Outcomes

Owner's estimates as of December 2026, from day-to-day use. They are not measured from system logs; the "how to measure" column says what would confirm each one.

| System | Before | After | How to measure |
|---|---|---|---|
| ERP: making one invoice | 5–10 minutes, mostly re-typing goods and payments from sheets | under 5 minutes | time from "receipts arrived" to invoice sent, from invoice timestamps |
| ERP: "where are my goods?" | only the few people who knew the right Google Sheet could answer | any user (10–20 active users, 4–5 per division) can look up a shipment; customers have a tracking portal | count of tracking lookups per week vs WhatsApp status questions |
| HRIS: payroll close | a paid hosted payroll service | one click to calculate, about one day to check, then ready to pay out | days from period end to payout |
| HRIS: cost | hosted payroll service at about IDR 15–18 million a year | about IDR 5 million one-off to build, no subscription | yearly invoices before vs hosting cost after |

## How the business works

The company sells door-to-door LCL cargo (less than container load: many customers share one container) from China to Indonesia, plus air freight and a purchasing service. In short:

1. A customer gets a **marking code**, a short label written on every carton so the China warehouse can tell whose goods they are.
2. The customer's suppliers send goods to the company's warehouses in China. Each arrival becomes a **warehouse receipt** with cartons, CBM (cubic metres) and weight.
3. Receipts from many customers are **consolidated** into one container. A 40-foot high-cube container is loaded when it nears about 68 CBM.
4. A packing list per container, with goods value, is checked for **customs** before loading. The container moves through Waiting, Loading, Departed, Arrived, Start Customs and Complete.
5. After arrival and unloading in Jakarta, each customer is billed **per CBM**, with a surcharge for dense cargo above a kg-per-CBM threshold. Air freight is billed per chargeable kg.
6. Goods leave the warehouse with a **delivery note** (last mile): company truck, onward freight forwarder, app-based van, or pickup.

The full flow, pricing rules, statuses, roles and the recurring problems are in [erp/README.md](erp/README.md#how-the-business-works).

## What was built

| | ERP | HRIS |
|---|---|---|
| Users | Customer service, marketing, China warehouse, packing list, shipping, Jakarta warehouse, drivers, finance, owner, and customers through a portal | Employees, supervisors, HR admin, finance |
| Core | Warehouse receipts, containers, invoices, payments, delivery notes, commissions, analytics per division | Attendance, requests and approvals, leave ledger, salary components, payroll per closing period, payslips |
| Integrations | WhatsApp (sending and a customer service inbox), Claude API for transfer receipts, Meta Ads reporting, Web Push to the client portal | Email and WhatsApp for payslips, face matching in the browser |
| Details | [erp/README.md](erp/README.md) | [hris/README.md](hris/README.md) |

## Numbers from the private repositories

All figures come from the private repositories' READMEs and from local test runs recorded on 1 December 2026. Sources are listed in the last column.

| Figure | Value | Source |
|---|---|---|
| ERP commits (mine / total) | 887 / 1,541 | ERP README "At a glance" |
| ERP commits with Claude Code co-author tag | 1,514 | ERP README "At a glance" |
| ERP database | 137 migrations build 86 tables on an empty database | ERP README "Data model", local run |
| ERP API | 286 routes, 265 handler files, 24 public routes | ERP README "Architecture" |
| ERP unit checks | 324 checks: 321 passed, 1 failed, 2 skipped | ERP README "Tests" |
| ERP HTTP smoke checks (roles and money fields) | 55 checks, 0 failed, against the demo database | ERP README "Tests" |
| ERP per-module smoke test files | 110 more, not all run | ERP README "Tests" |
| HRIS commits with Claude Code co-author tag | 372 of 482 (94 automated CI builds) | HRIS README "At a glance" |
| HRIS master branch | 257 commits, 29 Sep – 30 Nov 2026 | HRIS README |
| HRIS fast test tier | 102 steps, 1,931 assertions, 0 failures, about 2 minutes | HRIS README "Tests" |
| HRIS code size | about 19,800 lines of JavaScript in one source file, about 9,200 lines of PHP in 22 files | HRIS README "Stack" |

The one failing ERP check expects a warehouse receipt that only exists in a copy of production data. The two skipped checks need an agent export file that contains customer data and is not in the repository. The HRIS full test tier (HTTP suites and Playwright) needs a cleaned copy of the production database and was not run.

## Working with Claude Code

Both systems were written with Claude Code doing most of the typing. The split of work:

- The developers wrote requirements with the people who use each screen, decided business rules, reviewed each change, ran the tests and shipped.
- Claude Code wrote code, tests and migrations, under rules kept in the repository: one shared route table, a single date validator, money fields filtered at the API, tests that fail if an old bug pattern comes back.
- In the ERP, two developers worked from two computers with a shared work journal in the repository, file ownership by area, and a deploy script that refuses to run if the live version is not part of the local history.

## Why the code is private

- The code belongs to the client company. It carries their business rules, pricing logic and internal workflow.
- The repositories' history contains real operational data: customer marking codes and names, staff names, item lists and spreadsheets from before the ERP, and production server details. Removing files in a new commit does not remove them from history.
- Both systems are built for one company and are not products. Publishing them would show internals without giving anyone a reusable tool.

This repository holds no application code and no real data. Screenshots come from local demo databases filled with made-up names and amounts, and brand marks and real first names were painted over. Diagrams were redrawn for this repository.

## Repository map

| Path | Contents |
|---|---|
| `PROBLEM-DISCOVERY.md` | How the problems were found, what came first, what was not built |
| `erp/README.md` | ERP: business flow, modules, architecture, data model, integrations, decisions, lessons |
| `hris/README.md` | HRIS: modules, payroll engine, architecture, data model, decisions, lessons |
| `erp/screenshots/`, `hris/screenshots/` | Screenshots from demo data |
| `index.html` | One-page summary for GitHub Pages |
